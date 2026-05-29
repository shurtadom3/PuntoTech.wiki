# PuntoTech — Wiki Técnica

> Documentación técnica del proyecto: 

---

## Tabla de contenidos

1. [Estructura del Backend](#1-estructura-del-backend)
2. [Estructura del Frontend](#2-estructura-del-frontend)
3. [Patrones de diseño implementados](#3-patrones-de-diseño-implementados)
4. [Diagrama de secuencia — Crear Pedido](#4-diagrama-de-secuencia--crear-pedido)
5. [Preparación para API Gateway](#5-preparación-para-api-gateway)

---

# 1. Estructura del Backend

El backend sigue una **Arquitectura en Capas (Layered Architecture)** combinada con principios **SOLID**.

Cada carpeta tiene una única responsabilidad y las dependencias fluyen solo hacia abajo.

```
backend/
├── api/
│   ├── application/
│   │   └── services.py
│   ├── domain/
│   │   └── Builder.py
│   ├── infra/
│   │   ├── Email_mock.py
│   │   ├── Email_real.py
│   │   └── Factory.py
│   ├── presentation/
│   │   ├── views.py
│   │   └── serializers.py
│   ├── models.py
│   ├── admin.py
│   └── urls.py
└── config/
    ├── settings.py
    ├── urls.py
    ├── asgi.py
    └── wsgi.py
```

## Flujo de dependencias

```
presentation → application → domain → models
                        ↘
                        infra
```

## Justificación de cada capa

| Carpeta      | Responsabilidad                           | Archivos clave           |
| ------------ | ----------------------------------------- | ------------------------ |
| presentation | Recibe requests HTTP y devuelve responses | views.py, serializers.py |
| application  | Lógica de negocio del sistema             | services.py              |
| domain       | Reglas de negocio puras                   | Builder.py               |
| infra        | Servicios externos intercambiables        | Email_mock, Email_real   |
| models       | Esquema de base de datos                  | models.py                |
| config       | Configuración global                      | settings.py              |


Si algo cambia, solo debe tocarse una carpeta.

* Cambiar proveedor de email → `infra`
* Cambiar lógica de negocio → `application`
* Cambiar API → `presentation`
* Cambiar base de datos → `models` y `settings`

---

# 2. Estructura del Frontend

El frontend está construido con React + Vite + TypeScript.

```
frontend/
├── public/
│   └── vite.svg
├── src/
│   ├── assets/
│   ├── components/
│   ├── pages/
│   │   ├── home.tsx
│   │   ├── navbar.tsx
│   │   ├── categories.tsx
│   │   ├── products.tsx
│   │   ├── combo.tsx
│   │   └── footer.tsx
│   ├── type/
│   │   └── api.ts
│   ├── index.tsx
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

## Justificación de la estructura

| Carpeta    | Responsabilidad              |
| ---------- | ---------------------------- |
| pages      | Secciones visibles de la app |
| components | Componentes reutilizables    |
| assets     | Imágenes y recursos          |
| type       | Tipos TypeScript de la API   |


---

# 3. Patrones de diseño implementados

## Builder — `domain/Builder.py`

Construye un pedido validado paso a paso.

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

Ventajas:

* Separa construcción y validación
* Permite extender fácilmente
* Evita estados inválidos

---

## Factory — `infra/Factory.py`

Decide qué notificador usar según el entorno.

```python
notificador = NotificadorFactory.crear()
```

* DEV → consola
* PROD → email SMTP

---

## Service Layer — `application/services.py`

Toda la lógica de negocio vive en servicios.

| Servicio             | Responsabilidad     |
| -------------------- | ------------------- |
| UsuarioService       | Registro y perfil   |
| ProductoService      | Catálogo            |
| StockService         | Inventario          |
| CarritoService       | Carrito             |
| PedidoService        | Creación de pedidos |
| RecomendacionService | Recomendaciones     |

---

## Dependency Injection

Los servicios reciben dependencias en el constructor.

```python
class CarritoService:

    def __init__(self):
        self.stock_service = StockService()
```

Esto permite **mockear dependencias en tests**.

---

# 4. Diagrama de secuencia — Crear Pedido

Endpoint principal:

```
POST /api/pedidos/crear/
```

```
Cliente → View → PedidoService → StockService → Builder → DB
```

Flujo simplificado:

1. Cliente envía request
2. View valida datos
3. PedidoService obtiene carrito
4. StockService valida inventario
5. StockService reserva stock
6. Builder crea pedido
7. StockService confirma descuento
8. Se limpia carrito
9. Se envía confirmación
10. Cliente recibe `201 Created`


<img width="1149" height="1500" alt="image" src="https://github.com/user-attachments/assets/dd402c6b-b99c-4264-9956-4ed026252d2a" />

---

# 5. Preparación para API Gateway

la arquitectura permite migrar a microservicios.

## URLs por dominio

| URL                  | Microservicio futuro   |
| -------------------- | ---------------------- |
| /api/usuarios        | users-service          |
| /api/productos       | catalog-service        |
| /api/carrito         | cart-service           |
| /api/pedidos         | orders-service         |
| /api/recomendaciones | recommendation-service |

---

## Arquitectura futura

```
Cliente React
      │
  API Gateway
      │
 ┌───────────────┬───────────────┬───────────────┐
 users-service  catalog-service  orders-service
```

---

## Qué faltaría agregar

| Elemento       | Descripción        |
| -------------- | ------------------ |
| JWT            | Autenticación      |
| Docker         | Contenedores       |
| Message Broker | RabbitMQ / SQS     |
| Env vars       | DATABASE_URL, SMTP |

---


PuntoTech esta preparado para escalar a microservicios gracias a:

* Arquitectura en capas
* Servicios desacoplados
* Patrones Builder, Factory y Service Layer

---
# Diagrama de Clases 
<img width="1600" height="1371" alt="image" src="https://github.com/user-attachments/assets/3d94aca5-751e-4a0e-9a94-1ce1e6015b89" />






