# Implementación del Patrón Creacional

## Modulo: Suscripción y acceso a métricas

**Problema**: la lógica de negocio para activar una suscripción y habilitar métricas podría terminar mezclada en la vista con validaciones y dependencias externas.

**Solucion Arquitectonica**:

- **Service Layer**: `SubscriptionService` orquesta el flujo.
- **Factory**: `NotifierFactory` decide la estrategia de notificación según `ENV_TYPE`.
- **Builder**: `SubscriptionBuilder` construye una suscripción valida con interfaz fluida.

## Interacción entre capas

```mermaid
flowchart LR
    V[CBV Django] --> S[SubscriptionService]
    S --> B[SubscriptionBuilder]
    S --> R[SubscriptionRepository]
    S --> F[NotifierFactory]
    F --> N1[MockNotifier]
    F --> N2[ConsoleNotifier]
    S --> M[SimulatedMetricsProvider]
```

## Snippet clave

```python
# application/services.py
subscription = (
    SubscriptionBuilder()
    .for_user(user_id)
    .with_plan(plan)
    .starts_now()
    .build()
)
repository.save(subscription)
notifier.send_subscription_activated(subscription)
```

## Justificación de diseño

- Se aplica **SRP** separando transporte HTTP, reglas de negocio y adaptadores de infraestructura.
- Se aplica **OCP**: es posible agregar nuevos planes, repositorios o notificaciones sin romper la vista.
- Se aplica **DIP**: el service depende de abstracciones (`ports`), no de implementaciones concretas.
- Se facilita testeo unitario y de integración ligera al mantener dependencias intercambiables.

