# Frontend

Fuentes: [`DESIGN.md`](../DESIGN.md), [`PRODUCT.md`](../PRODUCT.md), `frontend/src/`.

React + Vite + TypeScript + Tailwind en `frontend/`; habla con la API solo por
HTTP (`frontend/src/lib/api.ts`, `VITE_API_URL`). Token en `sessionStorage`
(`frontend/src/auth/AuthContext.tsx`).

## Pantallas (`frontend/src/pages/`)

Login, Panel, Productos, Seguimiento, Logística (Rutas, Corredores,
Optimización), Pronósticos, Monitoreo IoT y Patrones. Cada panel lleva
etiquetas azules (`PatternTag`) con los patrones que lo respaldan, que enlazan
a la página Patrones (datos en `frontend/src/data/patterns.ts`).

## Diseño

- Contexto: sustentación proyectada en aula → tema claro, texto base 17 px, alto contraste.
- Mundo visual: señalización vial. Tipografía Overpass / Overpass Mono; riel verde, amarillo de señal para la acción principal, azul para etiquetas de patrón.
- Firma: `StripMap` (mapa de línea) para etapas de producto, paradas de ruta y comparación de estrategias.
- Sin modales ni sombras; cada consulta con estados de carga, error con "Reintentar" y vacío.
- Tokens de color en `frontend/src/index.css`.

## Principios del producto

1. Lo que se muestra es lo que el backend hace; nada de datos decorativos.
2. El patrón se señala donde actúa.
3. Legible a distancia.
4. Cada pantalla se demuestra en menos de un minuto.

## Ajustes de móvil (2026-12-05)

- `StripMap`: cada parada mide al menos lo que su nombre (`flex-[1_0_auto]`, nombre en una línea) y dibuja medio tramo a cada lado, así la línea queda continua con anchos distintos. Si no cabe, se desplaza dentro del panel.
- Los `fieldset` llevan `min-w-0`: por defecto un `fieldset` no se encoge por debajo de su contenido y desbordaba la página en Corredores.
- `EventList`: en pantallas angostas la fecha va en su propia línea y el código de producto no se parte.
- Verificado sin desbordes horizontales en 320, 375 y 768 px.
