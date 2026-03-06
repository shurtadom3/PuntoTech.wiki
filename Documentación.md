# PuntoTech — Wiki Técnica

# Documentación técnica del proyecto

---

## Tabla de contenidos

1. [Estructura del Backend](#1-estructura-del-backend)
2. [Estructura del Frontend](#2-estructura-del-frontend)
3. [Patrones de diseño implementados](#3-patrones-de-diseño-implementados)
4. [Diagrama de secuencia — Crear Pedido](#4-diagrama-de-secuencia--crear-pedido)
5. [Preparación para API Gateway](#5-preparación-para-api-gateway)

---

# 1. Estructura del Backend

El backend sigue una Arquitectura en Capas (Layered Architecture) combinada con principios SOLID.  

Cada carpeta tiene una única responsabilidad, y las dependencias fluyen solo hacia abajo.

</code></pre><p>backend/<br>├── api/<br>│ ├── application/<br>│ │ └── services.py ← Toda la lógica de negocio<br>│ ├── domain/<br>│ │ └── Builder.py ← Construcción validada de objetos<br>│ ├── infra/<br>│ │ ├── Email_mock.py ← Notificaciones en DEV (consola)<br>│ │ ├── Email_real.py ← Notificaciones en PROD (SMTP)<br>│ │ └── Factory.py ← Decide qué implementación usar<br>│ ├── presentation/<br>│ │ ├── views.py ← Recibe HTTP, llama servicio, responde<br>│ │ └── serializers.py ← Valida formato de entrada/salida<br>│ ├── models.py ← Esquema de base de datos<br>│ ├── admin.py<br>│ └── urls.py<br>└── config/<br>├── settings.py<br>├── urls.py ← Enrutador raíz<br>├── asgi.py<br>└── wsgi.py</p><pre><code>
## Flujo de dependencias

</code></pre><p>presentation/ → application/ → domain/ → models.py<br>↘<br>infra/</p><pre><code>
## Justificación de cada capa

| Carpeta | Responsabilidad | Archivos clave |
|--------|----------------|---------------|
| `presentation/` | Recibe requests HTTP, valida formato y devuelve responses | `views.py`, `serializers.py` |
| `application/` | Toda la lógica de negocio del sistema | `services.py` |
| `domain/` | Objetos de negocio y reglas independientes de frameworks | `Builder.py` |
| `infra/` | Servicios externos intercambiables | `Email_mock.py`, `Email_real.py`, `Factory.py` |
| `models.py` | Definición del esquema de base de datos | `models.py` |
| `config/` | Configuración global de Django | `settings.py`, `urls.py` |


 Si algo cambia, solo debe tocarse una carpeta.

- Cambiar proveedor de email → `infra/`
- Cambiar regla de negocio → `application/`
- Cambiar formato de la API → `presentation/`
- Cambiar base de datos → `models.py` y `settings.py`

---

# 2. Estructura del Frontend

El frontend está construido con React + Vite + TypeScript, organizado por responsabilidad de UI.

</code></pre><p>frontend/<br>├── public/<br>│ └── vite.svg<br>├── src/<br>│ ├── assets/ ← Imágenes y recursos estáticos<br>│ ├── components/ ← Componentes reutilizables<br>│ ├── pages/ ← Páginas/vistas de la app<br>│ │ ├── home.tsx ← Hero section con animaciones<br>│ │ ├── navbar.tsx ← Barra de navegación<br>│ │ ├── categories.tsx ← Sección de categorías<br>│ │ ├── products.tsx ← Listado de productos<br>│ │ ├── combo.tsx ← Combos (backend listo)<br>│ │ └── footer.tsx ← Pie de página<br>│ ├── type/ ← Tipos TypeScript<br>│ │ └── api.ts ← Interfaces de la API<br>│ ├── index.tsx ← Layout principal<br>│ ├── App.jsx ← Punto de entrada con rutas<br>│ ├── App.css<br>│ ├── index.css<br>│ └── main.jsx ← Monta la app en el DOM<br>├── index.html<br>├── vite.config.js<br>├── eslint.config.js<br>├── package.json<br>└── README.md</p><pre><code>
## Justificación de la estructura

| Carpeta | Responsabilidad |
|--------|----------------|
| `pages/` | Cada archivo representa una sección visible de la app |
| `components/` | Componentes reutilizables |
| `assets/` | Recursos estáticos |
| `type/` | Tipos TypeScript centralizados |


---

# 3. Patrones de diseño implementados

## Builder — `domain/Builder.py`

Construye un `Pedido` validado paso a paso.

```python
pedido = (
    PedidoBuilder()
    .para_usuario(usuario_id)
    .con_productos(productos)
    .con_direccion(direccion)
    .calcular_total()
    .build()
)
</code></pre><h3>Ventajas</h3><ul><li><p>Construcción paso a paso</p></li><li><p>Validación temprana</p></li><li><p>Código extensible</p></li></ul><hr><h2>Factory — <code inline="">infra/Factory.py</code></h2><p>Decide qué implementación de notificación usar según el entorno.</p><pre><code class="language-python">notificador = NotificadorFactory.crear()
</code></pre>
Entorno | Implementación
-- | --
DEV | EmailMock
PROD | EmailReal

<hr><blockquote><p><strong>Conclusión:</strong><br>PuntoTech no es solo un monolito funcional — es un <strong>monolito modular</strong>.<br>La arquitectura en capas, servicios desacoplados y el patrón Factory crean los límites naturales que permiten migrar fácilmente a <strong>microservicios con API Gateway</strong>.</p></blockquote><pre><code>
---