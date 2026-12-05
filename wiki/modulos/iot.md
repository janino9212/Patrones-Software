# Módulo `iot`

Integración con sensores simulados (no hay hardware) y monitoreo. Dueño: Brayan Martínez.

## Patrones

- **Adapter** (`infrastructure/sensor_adapters.py`, `vendor_clients.py`): `VendorATemperatureAdapter` (vendor `a`, `a-faulty` simula -60 °C) y `VendorBHumidityAdapter` (vendor `b`) → `SensorReading` común (`domain/sensor_adapter_port.py`).
- **Bridge** (`domain/notification_dispatcher.py`, `domain/notification_channel.py`, `infrastructure/channels.py`): urgencia (`Urgent…`/`Routine…`) × canal (`MqttChannel`/`WebhookChannel`).
- **Observer** (`domain/sensor_observer.py`, `application/monitoring.py`): `LiveFeedObserver`, `ThresholdAlertObserver` (temp 2–30 °C, humedad 20–80 %), `DeviceRegistryObserver`. Un observador que falla no interrumpe a los demás; lecturas rechazadas no se publican.

## Flujo de ingesta

`application/ingest_sensor_reading.py`: Adapter → Factory Method + Abstract Factory de `tracking` → Bridge → observadores.

## Endpoints

`POST /iot/sensors/{vendor}/ingest` (acepta `simulated_value`),
`GET /iot/readings/recent`, `GET /iot/alerts`, `GET /iot/devices`, `GET /iot/vendors`.
