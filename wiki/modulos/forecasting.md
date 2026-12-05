# Módulo `forecasting`

Predicción de demanda. Dueño: Julián Niño (Brayan implementó Proxy y los de comportamiento).

## Patrones

- **Decorator** (`domain/report_decorators.py`): `ConfidenceIntervalDecorator` (±10 %), `TrendAnnotationDecorator`, y origen del dato; apilables sobre `BaseForecastReport`.
- **Proxy de protección** (`application/authorized_forecast_report_proxy.py`): valida la sesión activa con `JWTManager` antes de delegar en `GenerateForecastReportUseCase`.
- **Template Method** (`domain/forecast_models.py`): `DemandForecastModel.forecast` fija los pasos; `MovingAverageModel`, `ExponentialSmoothingModel`, `LinearTrendModel`.
- **Command** (`application/forecast_commands.py`): `generate` / `recalculate` con undo; invoker con candado; receiver `ForecastPlanner` pasado en `execute`/`undo`.
- **Memento** (`domain/forecast_plan.py`): `create_memento()` / `restore()`; el caretaker es `RecalculateForecastCommand`.

## Endpoints

`GET /forecasting/reports/{product_id}` (campo `source`), `GET /forecasting/models`,
`POST /forecasting/demand`, `GET /forecasting/demand/{product_id}`,
`GET /forecasting/plans/{product_id}`, `POST /forecasting/commands`,
`POST /forecasting/commands/undo`, `GET /forecasting/commands`.

## Ojo

Sin historial de demanda, el reporte es simulado (nº de eventos × 12.5). La
bitácora de comandos vive en memoria y es global.
