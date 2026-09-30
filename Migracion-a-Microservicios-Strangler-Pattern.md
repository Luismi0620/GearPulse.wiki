# Migración a Microservicios (Strangler Pattern)

## Módulo estrangulado: métricas de salud

GearPulse conserva el monolito Django para los flujos transaccionales y extrae la generación de métricas de salud a un microservicio Flask. Esta decisión permite evolucionar la integración con wearables y las fórmulas de cálculo sin bloquear el registro de usuarios, las suscripciones ni los dispositivos.

## Matriz de decisión

| Módulo | Frecuencia de cambio | Consumo de recursos esperado | Acoplamiento | Decisión |
| --- | --- | --- | --- | --- |
| Cuentas y registro | Bajo | Bajo | Alto: identidad requerida por todos los módulos | Mantener en Django |
| Dispositivos y sesiones | Medio | Medio | Alto: depende de usuario y persistencia relacional | Mantener en Django |
| Suscripciones y planes | Medio | Bajo | Alto: controla activación y estado transaccional | Mantener en Django |
| Métricas de salud | Alto: nuevas fuentes y fórmulas | Alto/variable: lecturas, agregados y análisis | Bajo tras recibir `user_id` | **Estrangular a Flask** |

### Justificación

El módulo de métricas cambia con mayor frecuencia porque debe incorporar fuentes de telemetría y nuevas reglas de cálculo. Su carga puede crecer al agregar datos de wearables y agregaciones históricas. Al aislarlo, una carga alta o una caída de proveedor no afecta los flujos de registro, suscripción o emparejamiento. Flask recibe sólo `user_id` y devuelve JSON; por tanto no comparte modelos ni acceso directo a la base de datos Django. Durante la transición, la comprobación de suscripción activa continúa en la ruta legacy y podrá migrarse mediante un contrato de servicio en una fase posterior.

## Nueva arquitectura

```mermaid
flowchart LR
    C[Cliente] --> N[Nginx :8080]
    N -->|/api/v1/* y rutas actuales| D[Django monolito :8000]
    N -->|/api/v2/health-metrics/*| F[Flask métricas :5000]
    D --> DB[(PostgreSQL transaccional)]
    F --> W[Proveedor de wearables - futura integración]
```

Nginx bifurca el tráfico por URL. Las rutas bajo `/api/v1/` se reenvían a Django eliminando el prefijo para mantener las rutas actuales; la ruta `/api/v2/health-metrics/` conserva el URI completo y se reenvía a Flask. Compose incorpora PostgreSQL como servicio `db`; Django espera su health check antes de ejecutar migraciones y Nginx espera que Flask responda correctamente en `/health`. SQLite queda como configuración predeterminada únicamente para las pruebas locales sin Docker.

## Contratos

| Ruta pública | Destino | Propósito |
| --- | --- | --- |
| `GET /api/v1/subscription/<user_id>/metrics/` | Django | Ruta legacy conservada durante la migración. |
| `GET /api/v2/health-metrics/<user_id>/` | Flask | Ruta estrangulada. Responde `user_id`, métricas, fecha ISO 8601 y origen. |
| `POST /api/v2/health-metrics/` | Flask | Recibe JSON `{"user_id": "..."}` y devuelve las métricas; datos inválidos responden `400` JSON. |
| `GET /health` (red interna) | Flask | Health check del microservicio. |

El servicio Flask devuelve errores en JSON: las rutas inexistentes responden `404` con estructura `error` y `status`, y errores no controlados responden `500` sin revelar detalles internos.

## Ejecución y validación

```powershell
docker compose up --build -d
docker compose ps

# Ruta legacy en Django
Invoke-RestMethod http://localhost:8080/api/v1/plans/

# Nueva ruta Flask
Invoke-RestMethod http://localhost:8080/api/v2/health-metrics/user-123/

# Contrato JSON del microservicio
Invoke-RestMethod -Method Post `
  -Uri http://localhost:8080/api/v2/health-metrics/ `
  -ContentType 'application/json' `
  -Body '{"user_id":"user-123"}'

# Pruebas separadas por servicio
docker compose exec -T health_metrics_service python -m unittest flask_metrics_service.test_app
docker compose exec -T django_web python manage.py test accounts subscriptions devices
```

Las pruebas automatizadas cubren el contrato JSON de Flask y los flujos existentes de Django. Las
pruebas se ejecutan en contenedores distintos para conservar el aislamiento de dependencias entre
el monolito y el microservicio.
