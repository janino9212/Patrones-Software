# Decisiones

Resumen de los ADR (fuente de verdad en `docs/adr/`) y de decisiones tomadas
en conversaciones con Claude. Las nuevas decisiones de conversación se agregan
al final con fecha.

## ADR-0001 — Arquitectura y stack ([fuente](../docs/adr/0001-arquitectura-y-stack.md))

Python 3.11 + FastAPI en monolito modular hexagonal. Se descartaron Spring
Boot y NestJS porque el framework aplica patrones de forma implícita y oculta
lo que se evalúa.

## ADR-0002 — Facade, Flyweight y Proxy ([fuente](../docs/adr/0002-patrones-estructurales.md))

- Facade en un paquete nuevo `products` (combina tracking + forecasting).
- Flyweight de `VehicleType`, aplicabilidad limitada; códigos fuera de catálogo no entran al pool.
- Proxy de protección JWT (se descartó el de caché).

## ADR-0003 — Comportamiento, sesión y frontend ([fuente](../docs/adr/0003-patrones-de-comportamiento.md))

- 8 patrones de comportamiento aplicados; Interpreter, Mediator y Visitor descartados con justificación.
- Login nuevo reemplaza la sesión anterior (antes `409`); cada token lleva `jti`; se agregan `/logout` y `/me`.
- Todos los routers de negocio exigen sesión.
- Frontend separado en `frontend/`, token en `sessionStorage` (riesgo XSS aceptado).
- Sin Alembic: migración mínima propia al arrancar.

## Prototype (README, semana 4)

Descartado: ninguna entidad nace de clonar otra. Candidato futuro si
`logistics` necesita rutas recurrentes a partir de plantillas.

## Decisiones de conversación

### [2026-12-05] Wiki de Karpathy como memoria del proyecto
Toda interacción con Claude se registra en `wiki/log.md`; la wiki es la
primera fuente de contexto. Se crea el subagente `wiki-karpathy` para
mantenerla. Reglas en [`../CLAUDE.md`](../CLAUDE.md).

### [2026-12-05] El agente wiki-karpathy no se versiona
Queda solo en la máquina local (`.claude/` está en `.gitignore`). Quien clone
el repo tiene la wiki y `CLAUDE.md`, pero no el subagente.
