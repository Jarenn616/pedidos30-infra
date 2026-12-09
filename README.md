# Pedidos360 - Infraestructura

Despliegue con Docker Compose: RabbitMQ (cluster de 2 nodos), Prometheus, Grafana, microservicios y BFF.

1. Copiar env.example a .env y completar los valores.
2. Colocar los jars (orders.jar, catalog.jar, admin.jar, bff.jar) junto al docker-compose.yml.
3. Ejecutar: docker compose up -d --build
4. El frontend compilado se sirve con Caddy (ver Caddyfile).
