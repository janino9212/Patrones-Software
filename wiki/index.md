# Índice de la wiki — SCM (Patrones de Diseño de Software)

Wiki mantenida por Claude al estilo "LLM Wiki" de Karpathy. Reglas y formato
en [`../CLAUDE.md`](../CLAUDE.md). Bitácora de interacciones en [log.md](log.md).

## Proyecto

| Página | Resumen |
|---|---|
| [overview.md](overview.md) | Qué es el SCM, equipo, stack, cómo ejecutarlo y probarlo |
| [arquitectura.md](arquitectura.md) | Monolito modular hexagonal, capas y dependencias entre módulos |
| [patrones.md](patrones.md) | Los 23 patrones GoF: 19 aplicados, 4 descartados, con archivo y pantalla |
| [decisiones.md](decisiones.md) | Resumen de ADR-0001 a 0003 y decisiones tomadas en conversaciones |
| [pendientes.md](pendientes.md) | Limitaciones conocidas y trabajo por hacer |
| [historial.md](historial.md) | Línea de tiempo de entregas por semana y PR |
| [frontend.md](frontend.md) | Interfaz React: pantallas, diseño y relación con los patrones |

## Módulos

| Página | Resumen |
|---|---|
| [modulos/shared.md](modulos/shared.md) | BD y autenticación JWT (Singleton), sesiones, migraciones |
| [modulos/tracking.md](modulos/tracking.md) | Eventos de seguimiento: Factory Method, Abstract Factory, Chain of Responsibility |
| [modulos/logistics.md](modulos/logistics.md) | Rutas: Builder, Composite, Flyweight, Strategy, State, Iterator |
| [modulos/forecasting.md](modulos/forecasting.md) | Pronósticos: Decorator, Proxy, Template Method, Command, Memento |
| [modulos/iot.md](modulos/iot.md) | Sensores simulados: Adapter, Bridge, Observer |
| [modulos/products.md](modulos/products.md) | Catálogo de productos y Facade de resumen |

## Consultas archivadas

_(vacío — las respuestas reutilizables se guardan en `consultas/`)_
