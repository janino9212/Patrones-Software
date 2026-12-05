# Módulo `logistics`

Rutas de distribución, corredores y optimización. Dueño: Brayan Martínez.

## Patrones

- **Builder + Director** (`domain/route_builder.py`, `route_director.py`): rutas `standard`/`express` (Director) o `custom` (Builder directo). Valida vehículo, fecha y ≥ 2 paradas en `build()`.
- **Composite** (`route_component.py`, `route_leaf.py`, `route_corridor.py`): corredores que agrupan rutas y sub-corredores (hasta 4 niveles) y suman distancia.
- **Iterator** (limitado): `RouteLeafIterator` en `route_corridor.py`, recorrido en profundidad con pila propia.
- **Flyweight** (limitado): `VehicleType`/`VehicleTypeFactory` en `vehicle_type.py`; catálogo `camion_estandar`, `moto_express`, `furgon_refrigerado`.
- **Strategy** (`route_optimization.py`): `RoutePlanner` con `KeepOrderStrategy`, `NearestNeighborStrategy`, `TwoOptStrategy`. El origen nunca se mueve.
- **State** (`route_state.py`): `planned` → `in_transit` → `delivered`, o `cancelled`. Transición inválida → `409`. El `UPDATE` está condicionado al estado leído.

Catálogo de 12 ciudades colombianas en `location_catalog.py`; distancias haversine.

## Endpoints

`POST/GET /logistics/routes`, `GET /logistics/routes/{id}`,
`POST /logistics/routes/{id}/transition`, `POST /logistics/corridors`,
`POST /logistics/optimizations/compare`, `GET /logistics/locations`,
`GET /logistics/vehicle-types`.
