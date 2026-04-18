# Migración a Microservicios (Strangler Pattern)
 
## 1. Contexto
 
PuntoTech es un e-commerce de tecnología construido sobre un monolito Django. Esta página documenta la primera extracción aplicando el **Strangler Fig Pattern**: un módulo de alto valor se mueve a un microservicio Flask independiente mientras el resto del sistema sigue operando sin cambios.
 
---
 
## 2. Matriz de Decisión
 
Se evaluaron tres módulos del monolito usando los criterios definidos en el taller:
 
| Módulo | Frecuencia de cambio | Consumo de recursos | Acoplamiento con DB | **Puntaje total** |
|---|---|---|---|---|
| **RecomendacionService** | Alto — criterios cambian con A/B testing y ML | Medio-alto — puede escalar a modelos de ML con latencia elevada | **Bajo** — solo lectura de `PerfilUsuario` y `Producto`, sin escrituras críticas | **🥇 9/12** |
| PedidoService | Bajo — flujo de negocio estable | Alto — transacciones, reservas de stock, notificaciones | Muy alto — orquesta 5 tablas con `select_for_update` | 5/12 |
| CarritoService | Medio | Bajo | Alto — requiere `Carrito`, `ItemCarrito`, `Stock` en sync | 6/12 |
 
### Justificación de la elección
 
`RecomendacionService` obtuvo el mayor puntaje por tres razones:
 
1. **Bajo acoplamiento**: solo lee `PerfilUsuario` y `Producto`. No escribe, no participa en transacciones. Puede recibir los datos como payload JSON sin acceso directo a la base de datos.
2. **Alta frecuencia de cambio potencial**: el módulo de recomendaciones es el candidato natural para incorporar modelos de ML (colaborativo, híbrido), A/B testing de algoritmos y personalización en tiempo real. Cada experimento requeriría un deploy del monolito completo si permanece allí.
3. **Consumo de recursos aislable**: un modelo de recomendación con embeddings puede consumir CPU/RAM significativa. Aislarlo permite escalarlo horizontalmente de forma independiente sin afectar el checkout ni el stock.
---
 
## 3. Separación Técnica
 
### 3.1 Antes (monolito Django)
 
```
GET /api/recomendaciones/{usuario_id}/
        │
        ▼
RecomendacionesView (Django)
        │
        ▼
RecomendacionService.generar_recomendacion()
        │  Lee PerfilUsuario + filtra Producto queryset
        ▼
Retorna lista de productos recomendados
```
 
### 3.2 Después (Strangler Pattern)
 
```
Cliente
   │
   ▼
Nginx (puerto 80)
   ├─ /api/*  ────────────────► Django :8000  (monolito)
   └─ /api/v2/recomendaciones/ ► Flask  :5000  (microservicio)
```
 
Django conserva el endpoint `/api/recomendaciones/{id}/` para compatibilidad hacia atrás. El nuevo endpoint canónico es `/api/v2/recomendaciones/{id}/` servido por Flask.
 
### 3.3 Contrato del microservicio Flask
 
**Endpoint:** `POST /api/v2/recomendaciones/{usuario_id}`
 
**Request body:**
```json
{
  "tipo_uso": "gaming",
  "marcas_preferidas": "Samsung,Sony",
  "presupuesto": 5000000,
  "productos": [
    { "id": "...", "nombre": "Galaxy S24", "marca": "Samsung", "precio": 4299000 }
  ]
}
```
 
**Response 200:**
```json
{
  "usuario_id": "abc-123",
  "criterio": "gaming",
  "recomendaciones": [ ... ],
  "total": 3
}
```
 
**Errores estructurados:**
- `400` — payload inválido o campo faltante
- `404` — ruta no encontrada
- `500` — error interno con detalle
---
 
## 4. Diagrama de la Nueva Arquitectura
 
```
┌─────────────────────────────────────────────────────┐
│                    Cliente / Frontend                │
│                  (React + Vite :5173)               │
└───────────────────────┬─────────────────────────────┘
                        │ HTTP :80
                        ▼
┌─────────────────────────────────────────────────────┐
│                   Nginx (Reverse Proxy)             │
│                                                     │
│  /api/*  ─────────────────────┐                     │
│                               ▼                     │
│                    ┌──────────────────┐             │
│                    │  Django :8000    │             │
│                    │  (Monolito)      │             │
│                    │                 │             │
│                    │  Usuarios        │             │
│                    │  Productos       │             │
│  /api/v2/          │  Carrito         │             │
│  recomendaciones/  │  Pedidos         │             │
│       │            └──────┬───────────┘             │
│       │                   │                         │
│       ▼                   ▼                         │
│  ┌──────────────┐   ┌─────────────────┐            │
│  │ Flask :5000  │   │  SQLite3        │            │
│  │ (Microsvicio)│   │  (db.sqlite3)   │            │
│  │              │   └─────────────────┘            │
│  │ Recomend.    │                                   │
│  └──────────────┘                                   │
└─────────────────────────────────────────────────────┘
```
 
```mermaid
graph TD
    Cliente["Cliente / Frontend"] -->|HTTP :80| Nginx
 
    Nginx -->|"/api/*"| Django["Django\n(Monolito)\n:8000"]
    Nginx -->|"/api/v2/recomendaciones/"| Flask["Flask\n(Microservicio)\n:5000"]
 
    Django --> DB[("SQLite3\ndb.sqlite3")]
 
    subgraph Docker Compose
        Django
        Flask
    end
```
 
---
 
## 5. Estructura del Proyecto
 
```
PuntoTech/
├── backend/                   ← Monolito Django
│   ├── api/
│   ├── config/
│   ├── db.sqlite3
│   ├── manage.py
│   ├── requirements.txt
│   └── Dockerfile
├── recomendation_service/     ← Microservicio Flask
│   ├── app.py
│   ├── requirements.txt
│   └── Dockerfile
├── frontend/                  ← React + Vite
├── nginx/
│   └── nginx.conf
└── docker-compose.yml
```
 
---
 
## 6. Impacto Esperado en el Sistema
 
| Dimensión | Antes | Después |
|---|---|---|
| Deploy de algoritmos de recomendación | Requiere re-deploy del monolito completo | Deploy independiente de Flask en segundos |
| Escalabilidad | Vertical (todo el monolito) | Horizontal solo del servicio de recomendaciones |
| Fallos de recomendaciones | Pueden bloquear hilos del monolito | Fallos aislados al microservicio; Django sigue operando |
| Testing A/B de algoritmos | Complejo, requiere feature flags en Django | Basta con versionar el contenedor Flask |
 
---
 
## 7. Instrucciones de Ejecución
 
```bash
# Levantar todo el stack
docker-compose up --build
 
# Verificar servicios
curl http://localhost/api/health/           # Django
curl http://localhost/flask/health          # Flask
 
# Llamar al microservicio de recomendaciones
curl -X POST http://localhost/api/v2/recomendaciones/usuario-123 \
  -H "Content-Type: application/json" \
  -d '{
    "tipo_uso": "gaming",
    "marcas_preferidas": "Samsung,Sony",
    "presupuesto": 5000000,
    "productos": [
      {"id": "1", "nombre": "Galaxy S24", "marca": "Samsung", "precio": 4299000},
      {"id": "2", "nombre": "WH-1000XM5", "marca": "Sony", "precio": 1499000}
    ]
  }'
```