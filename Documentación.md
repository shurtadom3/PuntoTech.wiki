<html>
<body>
<!--StartFragment--><html><head></head><body><p>Aquí tienes el contenido <strong>limpio en Markdown</strong> para que lo pegues directamente en tu <strong>Wiki de GitHub</strong>. Mantiene títulos, tablas, código y diagramas correctamente formateados.</p><hr><h1>📚 PuntoTech — Wiki Técnica</h1><blockquote><p>Documentación técnica del proyecto: arquitectura, patrones de diseño, diagramas y visión de escalabilidad.</p></blockquote><hr><h1>Tabla de contenidos</h1><ol><li><p><a href="https://chatgpt.com/c/69aa60f2-3a00-8329-ab1d-876fa0f25ae2#1-estructura-del-backend">Estructura del Backend</a></p></li><li><p><a href="https://chatgpt.com/c/69aa60f2-3a00-8329-ab1d-876fa0f25ae2#2-estructura-del-frontend">Estructura del Frontend</a></p></li><li><p><a href="https://chatgpt.com/c/69aa60f2-3a00-8329-ab1d-876fa0f25ae2#3-patrones-de-dise%C3%B1o-implementados">Patrones de diseño implementados</a></p></li><li><p><a href="https://chatgpt.com/c/69aa60f2-3a00-8329-ab1d-876fa0f25ae2#4-diagrama-de-secuencia--crear-pedido">Diagrama de secuencia — Crear Pedido</a></p></li><li><p><a href="https://chatgpt.com/c/69aa60f2-3a00-8329-ab1d-876fa0f25ae2#5-preparaci%C3%B3n-para-api-gateway">Preparación para API Gateway</a></p></li></ol><hr><h1>1. Estructura del Backend</h1><p>El backend sigue una <strong>Arquitectura en Capas (Layered Architecture)</strong> combinada con principios <strong>SOLID</strong>.</p><p>Cada carpeta tiene una única responsabilidad y las dependencias fluyen <strong>solo hacia abajo</strong>.</p><pre><code>backend/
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
</code></pre><hr><h2>Flujo de dependencias</h2><pre><code>presentation/  →  application/  →  domain/  →  models.py
                                      ↘
                                      infra/
</code></pre><hr><h2>Justificación de cada capa</h2>
Carpeta | Responsabilidad | Archivos clave
-- | -- | --
presentation/ | Recibe requests HTTP, valida formato y devuelve responses | views.py, serializers.py
application/ | Lógica de negocio del sistema | services.py
domain/ | Objetos y reglas del dominio independientes de frameworks | Builder.py
infra/ | Integraciones externas intercambiables | Email_mock.py, Email_real.py, Factory.py
models.py | Definición del esquema de base de datos | models.py
config/ | Configuración global de Django | settings.py, urls.py

<hr><blockquote><p><strong>Conclusión:</strong><br>PuntoTech no es solo un monolito funcional — es un <strong>monolito modular</strong>.<br>La arquitectura en capas, servicios desacoplados y Factory permiten evolucionar fácilmente a <strong>microservicios con API Gateway</strong>.</p></blockquote><hr><p>💡 Si quieres, también puedo darte una <strong>versión mejorada para Wiki profesional (tipo GitHub + diagramas Mermaid)</strong> que se ve <strong>mucho más impresionante para profesores o portafolio</strong>.</p></body></html><!--EndFragment-->
</body>
</html>Aquí tienes el contenido **limpio en Markdown** para que lo pegues directamente en tu **Wiki de GitHub**. Mantiene títulos, tablas, código y diagramas correctamente formateados.

---

# 📚 PuntoTech — Wiki Técnica

> Documentación técnica del proyecto: arquitectura, patrones de diseño, diagramas y visión de escalabilidad.

---

# Tabla de contenidos

1. [[Estructura del Backend](https://chatgpt.com/c/69aa60f2-3a00-8329-ab1d-876fa0f25ae2#1-estructura-del-backend)](#1-estructura-del-backend)
2. [[Estructura del Frontend](https://chatgpt.com/c/69aa60f2-3a00-8329-ab1d-876fa0f25ae2#2-estructura-del-frontend)](#2-estructura-del-frontend)
3. [[Patrones de diseño implementados](https://chatgpt.com/c/69aa60f2-3a00-8329-ab1d-876fa0f25ae2#3-patrones-de-dise%C3%B1o-implementados)](#3-patrones-de-diseño-implementados)
4. [[Diagrama de secuencia — Crear Pedido](https://chatgpt.com/c/69aa60f2-3a00-8329-ab1d-876fa0f25ae2#4-diagrama-de-secuencia--crear-pedido)](#4-diagrama-de-secuencia--crear-pedido)
5. [[Preparación para API Gateway](https://chatgpt.com/c/69aa60f2-3a00-8329-ab1d-876fa0f25ae2#5-preparaci%C3%B3n-para-api-gateway)](#5-preparación-para-api-gateway)

---

# 1. Estructura del Backend

El backend sigue una **Arquitectura en Capas (Layered Architecture)** combinada con principios **SOLID**.

Cada carpeta tiene una única responsabilidad y las dependencias fluyen **solo hacia abajo**.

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

---

## Flujo de dependencias

```
presentation/  →  application/  →  domain/  →  models.py
                                      ↘
                                      infra/
```

---

## Justificación de cada capa

| Carpeta         | Responsabilidad                                           | Archivos clave                                 |
| --------------- | --------------------------------------------------------- | ---------------------------------------------- |
| `presentation/` | Recibe requests HTTP, valida formato y devuelve responses | `views.py`, `serializers.py`                   |
| `application/`  | Lógica de negocio del sistema                             | `services.py`                                  |
| `domain/`       | Objetos y reglas del dominio independientes de frameworks | `Builder.py`                                   |
| `infra/`        | Integraciones externas intercambiables                    | `Email_mock.py`, `Email_real.py`, `Factory.py` |
| `models.py`     | Definición del esquema de base de datos                   | `models.py`                                    |
| `config/`       | Configuración global de Django                            | `settings.py`, `urls.py`                       |

---

## Regla de oro

> Si algo cambia, **solo debe tocarse una carpeta**.

| Cambio                     | Carpeta                     |
| -------------------------- | --------------------------- |
| Cambiar proveedor de email | `infra/`                    |
| Cambiar regla de negocio   | `application/`              |
| Cambiar formato de la API  | `presentation/`             |
| Cambiar motor de BD        | `models.py` y `settings.py` |

---

# 2. Estructura del Frontend

El frontend está construido con:

* **React**
* **Vite**
* **TypeScript**

Organizado por responsabilidad de UI.

```
frontend/
├── public/
│   └── vite.svg
├── src/
│   ├── assets/                ← Imágenes y recursos estáticos
│   ├── components/            ← Componentes reutilizables
│   ├── pages/                 ← Páginas/vistas de la app
│   │   ├── home.tsx
│   │   ├── navbar.tsx
│   │   ├── categories.tsx
│   │   ├── products.tsx
│   │   ├── combo.tsx
│   │   └── footer.tsx
│   ├── type/
│   │   └── api.ts             ← Interfaces de la API
│   ├── index.tsx              ← Layout principal
│   ├── App.jsx
│   ├── App.css
│   ├── index.css
│   └── main.jsx
├── index.html
├── vite.config.js
├── eslint.config.js
├── package.json
└── README.md
```

---

## Justificación de la estructura

| Carpeta       | Responsabilidad                     |
| ------------- | ----------------------------------- |
| `pages/`      | Secciones visibles de la aplicación |
| `components/` | Componentes reutilizables           |
| `assets/`     | Recursos estáticos                  |
| `type/`       | Tipos TypeScript compartidos        |

---

## Estado actual de las páginas

| Página           | Estado           | Backend   |
| ---------------- | ---------------- | --------- |
| `home.tsx`       | ✅ Implementada   | No        |
| `navbar.tsx`     | ✅ Implementada   | No        |
| `categories.tsx` | ✅ Implementada   | No        |
| `products.tsx`   | ✅ Implementada   | Parcial   |
| `combo.tsx`      | 🔧 Backend listo | Pendiente |
| `footer.tsx`     | ✅ Implementada   | No        |

---

# 3. Patrones de diseño implementados

---

# Builder — `domain/Builder.py`

Construye un **Pedido validado paso a paso**.

```python
pedido = (
    PedidoBuilder()
    .para_usuario(usuario_id)
    .con_productos(productos)
    .con_direccion(direccion)
    .calcular_total()
    .build()
)
```

### Ventajas

* Construcción paso a paso
* Validación temprana
* Código extensible

---

# Factory — `infra/Factory.py`

Decide qué implementación de notificación usar según el entorno.

```python
notificador = NotificadorFactory.crear()
```

| Entorno | Implementación |
| ------- | -------------- |
| DEV     | EmailMock      |
| PROD    | EmailReal      |

---

# Service Layer — `application/services.py`

Toda la lógica de negocio vive en **servicios independientes**.

| Servicio               | Responsabilidad           |
| ---------------------- | ------------------------- |
| `UsuarioService`       | Registro y perfiles       |
| `ProductoService`      | Catálogo                  |
| `StockService`         | Validación y reserva      |
| `CarritoService`       | Gestión del carrito       |
| `PedidoService`        | Flujo completo de pedidos |
| `RecomendacionService` | Recomendaciones           |

---

# Dependency Injection

Los servicios reciben sus dependencias en el constructor.

```python
class CarritoService:
    def __init__(self):
        self.stock_service = StockService()
```

### Ventaja

Permite usar **mocks en tests** sin modificar el servicio.

---

# 4. Diagrama de secuencia — Crear Pedido

Endpoint principal:

```
POST /api/pedidos/crear/
```

Coordina múltiples componentes del sistema.

```
Cliente          View           PedidoService      StockService      PedidoBuilder      DB
   |               |                  |                  |                  |             |
   |─── POST ─────►|                  |                  |                  |             |
   |               |── crear_pedido() ►|                  |                  |             |
   |               |                  |─── get carrito ──────────────────────────────────►|
   |               |                  |◄── carrito + ítems ──────────────────────────────|
   |               |                  |                  |                  |             |
   |               |                  |── validar() ────►|                  |             |
   |               |                  |                  |── SELECT stock ─────────────► |
   |               |                  |── reservar() ───►|                  |             |
   |               |                  |                  |── SELECT FOR UPDATE ─────────►|
   |               |                  |                  |── UPDATE stock ──────────────►|
   |               |                  |──────── build() ───────────►|                   |
   |               |                  |                  |                  |── CREATE ──►|
   |               |                  |── confirmar() ──►|                  |             |
   |               |                  |                  |── UPDATE stock ──────────────►|
   |               |                  |── delete items ────────────────────────────────►|
   |               |                  |── enviar_confirmacion()                         |
   |◄── 201 ───────|                  |                  |                  |             |
```

---

# Manejo de errores

Tres niveles de seguridad:

### 1️⃣ Validación previa

Verifica disponibilidad antes de reservar stock.

### 2️⃣ Reserva atómica

Uso de:

```
SELECT FOR UPDATE
```

Evita condiciones de carrera.

### 3️⃣ Rollback manual

Si falla el builder:

```
StockService.liberar()
```

---

# 5. Preparación para API Gateway

Actualmente el sistema es un **monolito Django**, pero preparado para migrar a **microservicios**.

---

# ¿Qué es un API Gateway?

Un punto único de entrada que:

* autentica
* enruta peticiones
* controla rate limits
* centraliza logs

---

# URLs organizadas por dominio

| URL                      | Microservicio futuro   | Responsabilidad |
| ------------------------ | ---------------------- | --------------- |
| `/api/usuarios/*`        | users-service          | Usuarios        |
| `/api/productos/*`       | catalog-service        | Catálogo        |
| `/api/carrito/*`         | cart-service           | Carrito         |
| `/api/pedidos/*`         | orders-service         | Pedidos         |
| `/api/recomendaciones/*` | recommendation-service | Recomendaciones |

---

# Por qué el código ya está listo

### Servicios desacoplados

Cada servicio puede migrar a un microservicio independiente.

---

### Factory intercambiable

Hoy:

```
NotificadorFactory → EmailMock | EmailReal
```

Futuro:

```
NotificadorFactory → RabbitMQPublisher | SQSPublisher
```

---

### Modelos sin lógica cruzada

Permite que cada dominio tenga **su propia base de datos**.

---

# Arquitectura objetivo

```
Cliente (React)
      │
API Gateway
(auth · routing · rate-limit)
      │
 ├ users-service
 ├ catalog-service
 ├ orders-service
 └ recommendation-service
```

---

# Qué faltaría agregar

| Elemento             | Descripción                  |
| -------------------- | ---------------------------- |
| JWT / OAuth2         | Autenticación centralizada   |
| Docker               | Contenedores por servicio    |
| Message Broker       | RabbitMQ o AWS SQS           |
| Variables de entorno | DATABASE_URL, SMTP, ENV_TYPE |

---

> **Conclusión:**
> PuntoTech no es solo un monolito funcional — es un **monolito modular**.
> La arquitectura en capas, servicios desacoplados y Factory permiten evolucionar fácilmente a **microservicios con API Gateway**.

---

💡 Si quieres, también puedo darte una **versión mejorada para Wiki profesional (tipo GitHub + diagramas Mermaid)** que se ve **mucho más impresionante para profesores o portafolio**.