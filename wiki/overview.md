# Visión general

**Sistema de Gestión de Cadena de Suministro (SCM)**: seguimiento de productos
del fabricante al cliente final, optimización de rutas, predicción de demanda y
monitoreo IoT simulado. Proyecto de la asignatura Patrones de Diseño de
Software, Unidades Tecnológicas de Santander (UTS). Docente: Eliecer Montero
Ojeda, Ed.D. Fuente: [`README.md`](../README.md), [`PRODUCT.md`](../PRODUCT.md).

## Propósito y criterio de éxito

Que el evaluador vea el sistema operar de extremo a extremo y relacione cada
comportamiento con el patrón GoF que lo implementa. Requisitos del curso:
arquitectura hexagonal/microservicios, ≥ 8 patrones GoF (≥ 2 por categoría),
cobertura ≥ 80 %, CI/CD y monitoreo centralizado (este último sin hacer).

## Equipo

| Persona | Módulos a cargo |
|---|---|
| Brayan Martínez (`brayan17king`) | `logistics`, `iot` |
| Julián Niño (`janino9212`) | `tracking`, `forecasting` |

Repositorio: `github.com/janino9212/Patrones-Software`.

## Stack

- Backend: Python 3.11, FastAPI, SQLAlchemy, PostgreSQL, python-jose (JWT), bcrypt.
- Frontend: React + Vite + TypeScript + Tailwind ([frontend.md](frontend.md)).
- Pruebas: pytest + pytest-cov (≥ 80 % obligatorio en CI); Vitest en frontend.
- CI: GitHub Actions ([`.github/workflows/ci.yml`](../.github/workflows/ci.yml)) en `main` y `develop`.
- Contenedores: `Dockerfile`, `frontend/Dockerfile`, `docker-compose.yml` (db + api + web).
- Monitoreo Prometheus/Grafana: **pendiente**.

## Cómo ejecutar

- Todo junto: `docker compose up --build` → interfaz en `http://localhost:5173`, API en `http://localhost:8000/docs`.
- Local: venv + `pip install -r requirements.txt`, copiar `.env.example` a `.env`, `uvicorn src.main:app --reload`; en otra terminal `cd frontend && npm install && npm run dev`.
- Usuario sembrado: `admin` / `admin123` (solo para demostración).
- Variables: `DATABASE_URL`, `JWT_SECRET_KEY`, `JWT_ALGORITHM`, `JWT_EXPIRE_MINUTES`, `CORS_ORIGINS`, `ALLOW_REGISTRATION`.

## Cómo probar

```
pytest --cov=src --cov-report=term-missing
cd frontend && npm test
```

## Documentos entregables

`docs/semana_5.docx`, `docs/semana_10.docx`, `docs/semana_15.docx`; diagramas en
`docs/uml/` (`.puml` + `.png`); evidencias en `docs/images/`.
