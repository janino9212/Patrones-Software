# Arquitectura

Fuente: [ADR-0001](../docs/adr/0001-arquitectura-y-stack.md), [`src/main.py`](../src/main.py).

## Monolito modular hexagonal

Una sola aplicación FastAPI con módulos independientes (bounded contexts).
Cada módulo sigue la misma estructura:

```
src/<modulo>/
├── domain/          # Entidades, value objects, puertos (interfaces)
├── application/     # Casos de uso
├── infrastructure/  # Adaptadores: SQLAlchemy, clientes simulados de fabricantes
└── interfaces/      # API REST (FastAPI) y esquemas Pydantic
```

Módulos: [`shared`](modulos/shared.md), [`tracking`](modulos/tracking.md),
[`logistics`](modulos/logistics.md), [`forecasting`](modulos/forecasting.md),
[`iot`](modulos/iot.md), [`products`](modulos/products.md).

Se eligió monolito modular en vez de microservicios reales por plazo y valor
pedagógico; cada `src/<modulo>` podría extraerse como servicio porque se
comunica a través de puertos.

## Dependencias entre módulos

- Todos usan `shared` para la sesión de BD (`get_db`, Singleton) y la
  autenticación (`current_user`).
- `forecasting` lee eventos de `tracking` a través de su puerto de repositorio
  (el reporte simulado = nº de eventos × 12.5).
- `iot` encadena Adapter → Factory Method + Abstract Factory de `tracking` →
  Bridge de notificación, y publica a los observadores.
- `products` (Facade) combina `tracking` y `forecasting`. No incluye
  `logistics` porque una ruta no guarda `product_id`.

## Persistencia

PostgreSQL vía SQLAlchemy. Sin Alembic: `create_all` crea tablas nuevas y
[`src/shared/schema_migrations.py`](../src/shared/schema_migrations.py)
agrega columnas faltantes al arrancar (p. ej. `distribution_routes.status`).

Estado en memoria del proceso (se pierde al reiniciar y no se comparte entre
workers): sesiones JWT activas, bitácora de comandos de pronóstico, monitor IoT.

## Seguridad

Todo exige `Authorization: Bearer <token>` salvo `/`, `/health`, `/login` y
`/register`. Ver [modulos/shared.md](modulos/shared.md).
