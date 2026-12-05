# Pendientes y limitaciones conocidas

Estado tras el PR #13 (2026-11-14). Fuentes: README (sección "Limitaciones
conocidas"), [ADR-0003](../docs/adr/0003-patrones-de-comportamiento.md).
Al resolver un punto, muévelo a "Resueltos" con fecha y referencia.

## Abiertos

- **Monitoreo/logging centralizado** (Prometheus + Grafana): requisito del curso, sin implementar.
- **Estado en memoria**: sesiones, bitácora de comandos y monitor IoT se pierden al reiniciar y no sirven con varios workers.
- **Sin rate limiting.**
- **Sin Alembic**: solo migración mínima en `src/shared/schema_migrations.py`.
- **Catálogo de vehículos en código**, no persistido.
- **No se valida que el `product_id`** de un evento exista en el catálogo de productos.
- **Bitácora de comandos global**: cualquier usuario puede deshacer la última operación de un producto.
- **`admin`/`admin123` se siembra siempre** al arrancar.
- **`/register` abierto** por defecto (`ALLOW_REGISTRATION=true`): "exigir sesión" equivale a "exigir una cuenta".
- **Pronóstico simulado** (nº de eventos × 12.5) cuando no hay historial de demanda; `trend` sigue saliendo del número de eventos.
- **Distancias en línea recta** (haversine) sobre 12 ciudades fijas, no por carretera.
- Los `[ABSTRACT FACTORY]` de la semana 4 usan `print` en vez de `logging`.
- La rama `develop` aparece en la CI y en el README, pero el trabajo reciente va directo a `main` vía PR (sin verificar si `develop` sigue en uso).
- **La etapa de un evento es texto libre en la API**: si se envía una etapa fuera del catálogo del frontend (p. ej. `bodega`), el mapa de etapas no marca ninguna. Desde la interfaz no pasa porque usa un selector.

## Resueltos

- Logout y sesión única → ADR-0003 (PR #13).
- JWT en `tracking`, `logistics`, `iot` → ADR-0003 (PR #13).
- Catálogo de productos (`POST/GET /products`) → PR #13.
- Frontend y Docker → PR #13.
- Usuarios persistidos en Postgres (adiós `FAKE_USER`) → PR #2.
