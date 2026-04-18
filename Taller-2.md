<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Migración a Microservicios (Strangler Pattern)</h1>
<h2>1. Contexto</h2>
<p>PuntoTech es un e-commerce de tecnología construido sobre un monolito Django. Esta página documenta la primera extracción aplicando el <strong>Strangler Fig Pattern</strong>: un módulo de alto valor se mueve a un microservicio Flask independiente mientras el resto del sistema sigue operando sin cambios.</p>
<hr>
<h2>2. Matriz de Decisión</h2>
<p>Se evaluaron tres módulos del monolito usando los criterios definidos en el taller:</p>

Módulo | Frecuencia de cambio | Consumo de recursos | Acoplamiento con DB | Puntaje total
-- | -- | -- | -- | --
RecomendacionService | Alto — criterios cambian con A/B testing y ML | Medio-alto — puede escalar a modelos de ML con latencia elevada | Bajo — solo lectura de PerfilUsuario y Producto, sin escrituras críticas | 🥇 9/12
PedidoService | Bajo — flujo de negocio estable | Alto — transacciones, reservas de stock, notificaciones | Muy alto — orquesta 5 tablas con select_for_update | 5/12
CarritoService | Medio | Bajo | Alto — requiere Carrito, ItemCarrito, Stock en sync | 6/12


<hr>
<h2>7. Instrucciones de Ejecución</h2>
<pre><code class="language-bash"># Levantar todo el stack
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
</code></pre></body></html><!--EndFragment-->
</body>
</html>