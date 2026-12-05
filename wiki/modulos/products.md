# Módulo `products`

Catálogo de productos y resumen por producto. Creado en la semana 9 (PR #12).

## Patrones

- **Facade** (`application/product_overview_facade.py`): `ProductOverviewFacade` combina historial de `tracking` y reporte de `forecasting`, dependiendo de puertos (`TrackingEventRepository`, `ForecastReportService`).

## Endpoints

`POST /products`, `GET /products`, `GET /products/{product_id}/overview`.
El `code` del producto es el `product_id` que usan los demás módulos.

## Nota

Vive en paquete propio porque una fachada que combina dos módulos no
pertenece a ninguno. No incluye `logistics` (las rutas no tienen `product_id`).
