<html>
<body>
<!--StartFragment--><html><head></head><body><h1>📚 PuntoTech — Wiki Técnica</h1>
<blockquote>
<p>Documentación técnica del proyecto: arquitectura, patrones de diseño, diagramas y visión de escalabilidad.</p>
</blockquote>
<hr>
<h2>Tabla de contenidos</h2>
<ol>
<li><a href="https://claude.ai/chat/67e78df4-8406-4df5-b821-b13f73d71973#1-estructura-del-backend">Estructura del Backend</a></li>
<li><a href="https://claude.ai/chat/67e78df4-8406-4df5-b821-b13f73d71973#2-estructura-del-frontend">Estructura del Frontend</a></li>
<li><a href="https://claude.ai/chat/67e78df4-8406-4df5-b821-b13f73d71973#3-patrones-de-dise%C3%B1o-implementados">Patrones de diseño implementados</a></li>
<li><a href="https://claude.ai/chat/67e78df4-8406-4df5-b821-b13f73d71973#4-diagrama-de-secuencia--crear-pedido">Diagrama de secuencia — Crear Pedido</a></li>
<li><a href="https://claude.ai/chat/67e78df4-8406-4df5-b821-b13f73d71973#5-preparaci%C3%B3n-para-api-gateway">Preparación para API Gateway</a></li>
</ol>
<hr>
<h2>1. Estructura del Backend</h2>
<p>El backend sigue una <strong>Arquitectura en Capas (Layered Architecture)</strong> combinada con principios SOLID. Cada carpeta tiene una única responsabilidad, y las dependencias solo fluyen hacia abajo — ninguna capa inferior conoce a la que está por encima.</p>
<pre><code>backend/
├── api/
│   ├── application/
│   │   └── services.py        ← Toda la lógica de negocio
│   ├── domain/
│   │   └── Builder.py         ← Construcción validada de objetos
│   ├── infra/
│   │   ├── Email_mock.py      ← Notificaciones en DEV (consola)
│   │   ├── Email_real.py      ← Notificaciones en PROD (SMTP)
│   │   └── Factory.py         ← Decide qué implementación usar
│   ├── presentation/
│   │   ├── views.py           ← Recibe HTTP, llama servicio, responde
│   │   └── serializers.py     ← Valida formato de entrada/salida
│   ├── models.py              ← Esquema de base de datos
│   ├── admin.py
│   └── urls.py
└── config/
    ├── settings.py
    ├── urls.py                ← Enrutador raíz
    ├── asgi.py
    └── wsgi.py
</code></pre>
<h3>Flujo de dependencias</h3>
<pre><code>presentation/  →  application/  →  domain/  →  models.py
                                      ↘  infra/
</code></pre>
<h3>Justificación de cada capa</h3>

Carpeta | Responsabilidad | Archivos clave
-- | -- | --
presentation/ | Recibe requests HTTP, valida formato, devuelve responses. Sin lógica de negocio. | views.py, serializers.py
application/ | Toda la lógica de negocio del sistema. Corazón de la app. | services.py
domain/ | Objetos de negocio y reglas puras, independientes de frameworks. | Builder.py
infra/ | Servicios externos intercambiables sin tocar el negocio. | Email_mock.py, Email_real.py, Factory.py
models.py | Definición del esquema de base de datos. Solo estructura. | models.py
config/ | Configuración global de Django. | settings.py, urls.py


<hr>
<blockquote>
<p><strong>Conclusión:</strong> PuntoTech no es solo un monolito funcional — es un <strong>monolito modular</strong>. La arquitectura en capas, los servicios desacoplados y el patrón Factory crean los límites naturales que un API Gateway necesita para enrutar tráfico a microservicios independientes.</p>
</blockquote></body></html><!--EndFragment-->
</body>
</html># 📚 PuntoTech — Wiki Técnica

> Documentación técnica del proyecto: arquitectura, patrones de diseño, diagramas y visión de escalabilidad.

---

## Tabla de contenidos

1. [[Estructura del Backend](https://claude.ai/chat/67e78df4-8406-4df5-b821-b13f73d71973#1-estructura-del-backend)](#1-estructura-del-backend)
2. [[Estructura del Frontend](https://claude.ai/chat/67e78df4-8406-4df5-b821-b13f73d71973#2-estructura-del-frontend)](#2-estructura-del-frontend)
3. [[Patrones de diseño implementados](https://claude.ai/chat/67e78df4-8406-4df5-b821-b13f73d71973#3-patrones-de-dise%C3%B1o-implementados)](#3-patrones-de-diseño-implementados)
4. [[Diagrama de secuencia — Crear Pedido](https://claude.ai/chat/67e78df4-8406-4df5-b821-b13f73d71973#4-diagrama-de-secuencia--crear-pedido)](#4-diagrama-de-secuencia--crear-pedido)
5. [[Preparación para API Gateway](https://claude.ai/chat/67e78df4-8406-4df5-b821-b13f73d71973#5-preparaci%C3%B3n-para-api-gateway)](#5-preparación-para-api-gateway)

---

## 1. Estructura del Backend

El backend sigue una **Arquitectura en Capas (Layered Architecture)** combinada con principios SOLID. Cada carpeta tiene una única responsabilidad, y las dependencias solo fluyen hacia abajo — ninguna capa inferior conoce a la que está por encima.

```
backend/
├── api/
│   ├── application/
│   │   └── services.py        ← Toda la lógica de negocio
│   ├── domain/
│   │   └── Builder.py         ← Construcción validada de objetos
│   ├── infra/
│   │   ├── Email_mock.py      ← Notificaciones en DEV (consola)
│   │   ├── Email_real.py      ← Notificaciones en PROD (SMTP)
│   │   └── Factory.py         ← Decide qué implementación usar
│   ├── presentation/
│   │   ├── views.py           ← Recibe HTTP, llama servicio, responde
│   │   └── serializers.py     ← Valida formato de entrada/salida
│   ├── models.py              ← Esquema de base de datos
│   ├── admin.py
│   └── urls.py
└── config/
    ├── settings.py
    ├── urls.py                ← Enrutador raíz
    ├── asgi.py
    └── wsgi.py
```

### Flujo de dependencias

```
presentation/  →  application/  →  domain/  →  models.py
                                      ↘  infra/
```

### Justificación de cada capa

| Carpeta | Responsabilidad | Archivos clave |
|---|---|---|
| `presentation/` | Recibe requests HTTP, valida formato, devuelve responses. Sin lógica de negocio. | `views.py`, `serializers.py` |
| `application/` | Toda la lógica de negocio del sistema. Corazón de la app. | `services.py` |
| `domain/` | Objetos de negocio y reglas puras, independientes de frameworks. | `Builder.py` |
| `infra/` | Servicios externos intercambiables sin tocar el negocio. | `Email_mock.py`, `Email_real.py`, `Factory.py` |
| `models.py` | Definición del esquema de base de datos. Solo estructura. | `models.py` |
| `config/` | Configuración global de Django. | `settings.py`, `urls.py` |

### Regla de oro

> Si algo cambia, solo debe tocarse **una** carpeta.
> - Cambiar proveedor de email → solo `infra/`
> - Cambiar una regla de negocio → solo `application/`
> - Cambiar el formato de la API → solo `presentation/`
> - Cambiar de SQLite a PostgreSQL → solo `models.py` y `settings.py`

---

## 2. Estructura del Frontend

El frontend está construido con **React + Vite + TypeScript**, organizado por responsabilidad de UI.

```
frontend/
├── public/
│   └── vite.svg
├── src/
│   ├── assets/                ← Imágenes y recursos estáticos
│   ├── components/            ← Componentes reutilizables
│   ├── pages/                 ← Páginas/vistas de la app
│   │   ├── home.tsx           ← Hero section con animaciones
│   │   ├── navbar.tsx         ← Barra de navegación
│   │   ├── categories.tsx     ← Sección de categorías
│   │   ├── products.tsx       ← Listado de productos
│   │   ├── combo.tsx          ← Combos (lógica backend lista, pendiente conectar)
│   │   └── footer.tsx         ← Pie de página
│   ├── type/                  ← Definiciones de tipos TypeScript
│   │   └── api.ts             ← Interfaces y tipos de la API
│   ├── index.tsx              ← Layout principal (compone todas las secciones)
│   ├── App.jsx                ← Punto de entrada con rutas
│   ├── App.css
│   ├── index.css
│   └── main.jsx               ← Monta la app en el DOM
├── index.html
├── vite.config.js
├── eslint.config.js
├── package.json
└── README.md
```

### Justificación de la estructura

| Carpeta | Responsabilidad |
|---|---|
| `pages/` | Cada archivo es una sección visible de la app. Orquestan componentes. |
| `components/` | Piezas de UI reutilizables entre páginas (botones, cards, modales). |
| `assets/` | Recursos estáticos que no cambian en runtime. |
| `type/` | Centraliza los tipos TypeScript de la API para consistencia en todo el front. |

### Estado actual de las páginas

| Página | Estado | Conectada al backend |
|---|---|---|
| `home.tsx` | ✅ Implementada | No (contenido estático) |
| `navbar.tsx` | ✅ Implementada | No |
| `categories.tsx` | ✅ Implementada | No |
| `products.tsx` | ✅ Implementada | Parcial |
| `combo.tsx` | 🔧 Implementada en backend | Pendiente |
| `footer.tsx` | ✅ Implementada | No |

---

## 3. Patrones de diseño implementados

### Builder — `domain/Builder.py`

Construye un `Pedido` validado paso a paso mediante una cadena fluente. Ningún paso toca la base de datos hasta que todos los anteriores sean válidos.

```python
pedido = (
    PedidoBuilder()
    .para_usuario(usuario_id)   # valida que exista usuario
    .con_productos(productos)   # valida que no esté vacío
    .con_direccion(direccion)   # valida longitud mínima
    .calcular_total()           # calcula y valida total > 0
    .build()                    # recién aquí persiste en BD
)
```

**¿Por qué?** Separa la construcción de la validación. Si el usuario es inválido, falla en `.para_usuario()` antes de calcular nada. Fácil de extender sin tocar los otros pasos.

---

### Factory — `infra/Factory.py`

Decide en tiempo de ejecución qué implementación de notificaciones usar, leyendo la variable de entorno `ENV_TYPE`.

```python
# DEV  → imprime en consola
# PROD → envía email real por SMTP
notificador = NotificadorFactory.crear()
```

**¿Por qué?** El resto del sistema nunca sabe si está usando email real o mock. Cambiar de Gmail a SendGrid no requiere tocar ningún servicio.

---

### Service Layer — `application/services.py`

Toda la lógica de negocio vive en servicios independientes. Las views solo orquestan, nunca calculan.

| Servicio | Responsabilidad |
|---|---|
| `UsuarioService` | Registro, creación de perfil y carrito |
| `ProductoService` | Listado por categoría, detalle |
| `StockService` | Validación, reserva atómica y confirmación de inventario |
| `CarritoService` | Agregar, eliminar, calcular total |
| `PedidoService` | Flujo completo de creación de pedido |
| `RecomendacionService` | Filtrado por presupuesto y marcas del perfil |

---

### Dependency Injection — `CarritoService` y `PedidoService`

Los servicios reciben sus dependencias en el constructor en lugar de crearlas internamente.

```python
class CarritoService:
    def __init__(self):
        self.stock_service = StockService()  # inyectado, no acoplado
```

**¿Por qué?** Facilita reemplazar `StockService` por un mock en tests sin modificar `CarritoService`.

---

## 4. Diagrama de secuencia — Crear Pedido

`POST /api/pedidos/crear/` es la funcionalidad más compleja del sistema. Coordina 5 componentes con manejo de errores, reserva atómica de stock y rollback automático.

```
Cliente          View           PedidoService      StockService      PedidoBuilder      DB
   |               |                  |                  |                  |             |
   |─── POST ─────►|                  |                  |                  |             |
   |               |── crear_pedido() ►|                  |                  |             |
   |               |                  |─── get carrito ──────────────────────────────────►|
   |               |                  |◄── carrito + ítems ──────────────────────────────|
   |               |                  |                  |                  |             |
   |               |      [si carrito vacío → ValueError → 409]            |             |
   |               |                  |                  |                  |             |
   |               |                  |── validar() ────►|                  |             |
   |               |                  |                  |── SELECT stock ─────────────► |
   |               |                  |      [si stock insuficiente → ValueError → 409]  |
   |               |                  |                  |                  |             |
   |               |                  |── reservar() ───►|                  |             |
   |               |                  |                  |── SELECT FOR UPDATE ─────────►|
   |               |                  |                  |── UPDATE stock ──────────────►|
   |               |                  |                  |                  |             |
   |               |                  |─────────────── build() ───────────►|             |
   |               |                  |                  |                  |── CREATE ──►|
   |               |                  |      [si falla → liberar() → rollback stock]     |
   |               |                  |                  |                  |             |
   |               |                  |── confirmar() ──►|                  |             |
   |               |                  |                  |── UPDATE stock ──────────────►|
   |               |                  |── delete items ──────────────────────────────── ►|
   |               |                  |── enviar_confirmacion()             |             |
   |               |                  |                  |                  |             |
   |◄── 201 ───────|                  |                  |                  |             |
```

### Pasos detallados

| # | Participantes | Acción |
|---|---|---|
| 1 | Cliente → View | `POST /api/pedidos/crear/` con `usuario_id` y `direccion_envio` |
| 2 | View | Valida serializer. Si falla → 400 Bad Request |
| 3 | PedidoService → DB | Obtiene carrito con `prefetch_related` |
| 3a | Alternativa | Carrito vacío o inexistente → 409 Conflict |
| 4 | PedidoService → StockService | `validar_disponibilidad()` por cada ítem |
| 4a | Alternativa | Stock insuficiente en algún producto → 409 Conflict |
| 5 | PedidoService → StockService | `reservar()` con `SELECT FOR UPDATE` (atómico) |
| 6 | PedidoService → PedidoBuilder | Cadena fluente: `para_usuario → con_productos → con_direccion → calcular_total → build()` |
| 6a | PedidoBuilder → DB | `Pedido.objects.create()` + `DetallePedido` por cada producto |
| 6b | Alternativa (rollback) | Si Builder falla → `StockService.liberar()` por cada ítem reservado |
| 7 | PedidoService → StockService | `confirmar_descuento()`: descuenta `cantidad_reservada` |
| 7a | StockService | Si `stock <= punto_reposicion` → alerta de stock bajo |
| 8 | PedidoService → DB | `carrito.items.all().delete()` — limpia el carrito |
| 9 | PedidoService → Factory | `NotificadorFactory.crear()` → EmailMock (DEV) / EmailReal (PROD) |
| 10 | Notificador | `enviar_confirmacion(pedido)` |
| 11 | View → Cliente | `201 Created` con `{id, total, estado: "pendiente"}` |

### Manejo de errores — 3 niveles

1. **Validación previa** — verifica disponibilidad de todos los productos antes de reservar ninguno
2. **Reserva atómica** — `SELECT FOR UPDATE` evita condiciones de carrera en concurrencia
3. **Rollback manual** — si el Builder falla, `StockService.liberar()` revierte cada reserva

---

## 5. Preparación para API Gateway

Aunque PuntoTech corre actualmente como un monolito Django, su arquitectura fue diseñada para facilitar la migración a microservicios detrás de un API Gateway.

### ¿Qué es un API Gateway?

Un punto de entrada único que recibe todas las peticiones del cliente y las enruta al microservicio correspondiente. Gestiona autenticación, rate limiting y logging de forma centralizada.

### URLs organizadas por dominio de negocio

Cada grupo de rutas corresponde exactamente a un futuro microservicio independiente:

| URL actual | Microservicio futuro | Responsabilidad |
|---|---|---|
| `/api/usuarios/*` | `users-service` | Registro, autenticación, perfiles |
| `/api/productos/*` | `catalog-service` | Catálogo, stock, categorías |
| `/api/carrito/*` | `cart-service` | Gestión del carrito por usuario |
| `/api/pedidos/*` | `orders-service` | Creación y seguimiento de pedidos |
| `/api/recomendaciones/*` | `recommendation-service` | Motor de recomendaciones por perfil |

### Por qué el código ya está listo

**Servicios desacoplados** — `UsuarioService` no llama a `PedidoService`, ni `CarritoService` a `RecomendacionService`. Cada servicio puede vivir en su propio proceso.

**Factory intercambiable** — reemplazar el notificador no requiere tocar ningún servicio:

```python
# Hoy (monolito)
NotificadorFactory  →  EmailMock | EmailReal

# Mañana (microservicios)
NotificadorFactory  →  RabbitMQPublisher | SQSPublisher
```

**Modelos sin lógica cruzada** — cada modelo puede migrar a su propia base de datos sin afectar a los demás.

### Arquitectura objetivo

```
         Cliente (React)
               │
        API Gateway
     (auth · routing · rate-limit)
        │        │        │        │
   users-svc  catalog  orders  reco-svc
   (Django)  (Django) (Django) (Django)
```

### Qué faltaría agregar

| Elemento | Descripción |
|---|---|
| **JWT / OAuth2** | Autenticación centralizada en el Gateway. Las rutas actuales no requieren token. |
| **Docker** | Cada servicio empaquetado en su propio contenedor. El desacoplamiento ya lo permite. |
| **Message broker** | RabbitMQ o AWS SQS para comunicación asíncrona entre servicios. |
| **Variables de entorno** | `DATABASE_URL`, `SMTP_*`, `ENV_TYPE` ya están preparadas en `settings.py` y `Factory.py`. |

---

> **Conclusión:** PuntoTech no es solo un monolito funcional — es un **monolito modular**. La arquitectura en capas, los servicios desacoplados y el patrón Factory crean los límites naturales que un API Gateway necesita para enrutar tráfico a microservicios independientes.