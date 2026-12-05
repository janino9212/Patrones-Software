# Patrones GoF en el proyecto

**19 de 23 aplicados** (4 creacionales, 7 estructurales, 8 de comportamiento).
Fuentes: [`README.md`](../README.md), ADR [0002](../docs/adr/0002-patrones-estructurales.md)
y [0003](../docs/adr/0003-patrones-de-comportamiento.md),
[`frontend/src/data/patterns.ts`](../frontend/src/data/patterns.ts) (catálogo
que muestra la página "Patrones" de la interfaz). UML en `docs/uml/`.

Regla del proyecto: aplicar un patrón solo donde resuelve un problema real;
si no aplica, justificarlo.

## Creacionales

| Patrón | Estado | Módulo | Archivo principal |
|---|---|---|---|
| Singleton | aplicado | shared | `src/shared/database.py`, `src/shared/security.py` |
| Factory Method | aplicado | tracking | `src/tracking/domain/event_factory.py` |
| Abstract Factory | aplicado | tracking | `src/tracking/domain/processing_ports.py`, `src/tracking/infrastructure/factories/` |
| Builder (+ Director) | aplicado | logistics | `src/logistics/domain/route_builder.py`, `route_director.py` |
| Prototype | descartado | — | Ninguna entidad se crea clonando otra |

## Estructurales

| Patrón | Estado | Módulo | Archivo principal |
|---|---|---|---|
| Adapter | aplicado | iot | `src/iot/infrastructure/sensor_adapters.py` |
| Bridge | aplicado | iot | `src/iot/domain/notification_dispatcher.py` |
| Composite | aplicado | logistics | `src/logistics/domain/route_corridor.py` |
| Decorator | aplicado | forecasting | `src/forecasting/domain/report_decorators.py` |
| Facade | aplicado | products | `src/products/application/product_overview_facade.py` |
| Flyweight | limitado | logistics | `src/logistics/domain/vehicle_type.py` |
| Proxy (protección) | aplicado | forecasting | `src/forecasting/application/authorized_forecast_report_proxy.py` |

## De comportamiento

| Patrón | Estado | Módulo | Archivo principal |
|---|---|---|---|
| Chain of Responsibility | aplicado | tracking | `src/tracking/domain/validation_chain.py` |
| Command | aplicado | forecasting | `src/forecasting/application/forecast_commands.py` |
| Iterator | limitado | logistics | `src/logistics/domain/route_corridor.py` (`RouteLeafIterator`) |
| Memento | aplicado | forecasting | `src/forecasting/domain/forecast_plan.py` |
| Observer | aplicado | iot | `src/iot/domain/sensor_observer.py`, `src/iot/application/monitoring.py` |
| State | aplicado | logistics | `src/logistics/domain/route_state.py` |
| Strategy | aplicado | logistics | `src/logistics/domain/route_optimization.py` |
| Template Method | aplicado | forecasting | `src/forecasting/domain/forecast_models.py` |
| Interpreter | descartado | — | No hay gramática que evaluar |
| Mediator | descartado | — | La coordinación ya está en casos de uso, Facade y Observer |
| Visitor | descartado | — | Jerarquía de eventos con solo dos subtipos |

"Limitado" = el patrón está implementado pero su beneficio es modesto en este
sistema (se dice así en la interfaz y en los ADR).

## Patrones planeados al inicio (8)

Builder, Factory Method, Adapter, Decorator, Strategy, Observer, Chain of
Responsibility, Command. Bridge y Composite no estaban planeados; se sumaron
en la semana 5.
