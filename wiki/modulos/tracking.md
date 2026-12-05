# Módulo `tracking`

Registro de eventos de seguimiento de productos (fabricante → cliente).
Dueño: Julián Niño.

## Flujo de registro

Datos crudos → **Chain of Responsibility** (validación de forma) →
**Factory Method** (crea `SensorTrackingEvent` o `StageChangeTrackingEvent`) →
**Abstract Factory** (familia validador + notificador por tipo, reglas de
negocio) → repositorio SQLAlchemy (`tracking_events`).

## Archivos clave

- `domain/validation_chain.py` — eslabones: campos requeridos → texto no vacío → id de producto → lectura finita. `MissingFieldError` hereda de `KeyError` para conservar el `422`.
- `domain/event_factory.py` — `TrackingEventCreator`, `SensorEventCreator`, `StageChangeEventCreator`.
- `domain/processing_ports.py` + `infrastructure/factories/` — Abstract Factory.
- `application/processing_factory_registry.py` — selector de fábrica por tipo.
- `application/register_event.py` — caso de uso.
- `interfaces/api.py`.

## Endpoints

`POST /tracking/events`, `GET /tracking/events/{product_id}`, `GET /tracking/events?limit=N`.

## Reglas notables

Temperatura < -50 con unidad `°C` o `C` → `400`. No valida que el producto exista.
