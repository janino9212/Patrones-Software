# Módulo `shared`

Servicios transversales: base de datos y autenticación. Responsable original:
Julián Niño (Singleton), ampliado por Brayan (env vars, usuarios reales, sesión).

## Archivos clave

- `src/shared/database.py` — **Singleton** `DatabaseConnection` (engine + sessionmaker, thread-safe con lock y doble chequeo); `get_db()`.
- `src/shared/security.py` — **Singleton** `JWTManager`: emite tokens con `jti`, guarda la sesión activa por usuario, `decode_active_token` rechaza tokens cerrados o reemplazados.
- `src/shared/auth.py`, `auth_dependencies.py` (`current_user`), `auth_schemas.py`.
- `src/shared/user_repository.py`, `models.py` (tabla `users`), `password_hashing.py` (bcrypt).
- `src/shared/health.py` — `GET /health` con `SELECT 1` real (no expone el error de BD).
- `src/shared/schema_migrations.py` — agrega columnas faltantes al arrancar.

## Endpoints

`POST /login`, `POST /logout`, `GET /me`, `POST /register` (403 si `ALLOW_REGISTRATION=false`), `GET /health`.

## Comportamiento de sesión

Un login nuevo reemplaza la sesión anterior. Las sesiones viven en memoria del
proceso. Ver [decisiones.md](../decisiones.md) (ADR-0003).
