# Bitácora de interacciones

Registro cronológico, solo se agrega al final. Formato en [`../CLAUDE.md`](../CLAUDE.md).
Para ver las últimas entradas: `grep "^## \[" wiki/log.md | tail -5`.

## [2026-12-05] ingesta | Creación de la wiki y del agente wiki-karpathy
- Quién: Claude, a pedido del usuario.
- Qué: revisión completa del repo (README, PRODUCT, DESIGN, ADR 0001–0003, CI, docker-compose, catálogo de patrones del frontend, historial de git hasta PR #13). No existía wiki ni agente; se crearon. Se verificaron endpoints y nombres de clases contra `src/`.
- Archivos: `CLAUDE.md` (esquema y regla de registro), `.claude/agents/wiki-karpathy.md` (subagente; ojo: `.claude/` está en `.gitignore`, así que es local).
- Páginas wiki: index, log, overview, arquitectura, patrones, decisiones, pendientes, historial, frontend, modulos/{shared,tracking,logistics,forecasting,iot,products}.

## [2026-12-05] decision | El agente wiki-karpathy queda solo local
- Quién: el usuario.
- Qué: se decidió no versionar `.claude/agents/wiki-karpathy.md`; `.claude/` sigue en `.gitignore`. La wiki y `CLAUDE.md` sí se pueden versionar.
- Archivos: ninguno (fuera de la wiki).
- Páginas wiki: log, decisiones.

## [2026-12-05] revision | Pruebas completas y ajustes de móvil antes de la presentación
- Quién: Claude, a pedido del usuario (presentación el mismo día).
- Qué:
  - Repo al día: `main` = `origin/main` (022266e, PR #13); ninguna rama remota tiene commits fuera de `main`.
  - Backend: 301 pruebas OK, cobertura 98 %. Frontend: 7 pruebas OK, `tsc` y `vite build` OK.
  - Prueba de humo de 48 llamadas a la API (todos los módulos, incluidos 400/409/422/401 esperados): 0 fallos. Ejecutada con SQLite local (`DATABASE_URL=sqlite:///./scm_demo.db`) porque en esta máquina no hay Docker ni Postgres.
  - Recorrido en el navegador en 1440 px: 9 vistas, formularios de Productos, Seguimiento, Logística (State), IoT (Observer + alerta) y Pronósticos (Command). Sin errores en consola.
  - Móvil: corregido desborde horizontal en Logística › Corredores (`fieldset` sin `min-w-0`); mapa de línea (`StripMap`) con nombres de ciudades encimados; lista de eventos con código partido y fecha apretada. Verificado sin desbordes en 320, 375 y 768 px.
- Archivos: `frontend/src/pages/logistics/CorridorsView.tsx`, `frontend/src/pages/logistics/RoutesView.tsx`, `frontend/src/components/StopsEditor.tsx`, `frontend/src/components/StripMap.tsx`, `frontend/src/components/EventList.tsx`. Sin commit.
- Páginas wiki: log, frontend, pendientes.

## [2026-12-05] cambio | Commit de arreglos de móvil y wiki
- Quién: Claude, a pedido del usuario.
- Qué: rama `fix/movil-responsive-y-wiki` creada desde `main`, con dos commits: `fe01df6` (fix de móvil en el frontend) y `525252e` (wiki + `CLAUDE.md`). `scm_demo.db` (datos de prueba locales) quedó fuera. Sin push ni PR.
- Archivos: los de los commits.
- Páginas wiki: log.

## [2026-12-05] cambio | Intento de PR bloqueado por permisos
- Quién: Claude, a pedido del usuario.
- Qué: `git push` de `fix/movil-responsive-y-wiki` rechazado con 403: la cuenta `dataglobaldev4` no tiene permiso de escritura en `janino9212/Patrones-Software`. Además, `gh` no está instalado en esta máquina. No se abrió el PR.
- Archivos: ninguno.
- Páginas wiki: log.

## [2026-12-05] decision | Subir la rama con otra cuenta de GitHub
- Quién: el usuario.
- Qué: se eligió hacer push con otra cuenta del equipo en lugar de pedir acceso para `dataglobaldev4`. Se propone fijar el usuario solo en el remoto de este repo (`https://<usuario>@github.com/...`) para no tocar la credencial de `dataglobaldev4` que usan otros repos. El inicio de sesión lo hace el usuario.
- Archivos: ninguno.
- Páginas wiki: log.

## [2026-12-05] cambio | Credencial de git para github.com eliminada
- Quién: Claude, a pedido del usuario.
- Qué: se borraron del Administrador de credenciales de Windows `git:https://github.com` y `git:https://dataglobaldev4@github.com` (cuenta `dataglobaldev4`) para que el próximo push pida iniciar sesión con la cuenta correcta. Se conservaron las entradas de Visual Studio y de la API, que git no usa. Para volver a usar `dataglobaldev4` en otros repos basta con iniciar sesión de nuevo cuando git lo pida.
- Archivos: ninguno.
- Páginas wiki: log.

## [2026-12-05] cambio | Rama subida a GitHub
- Quién: Claude y el usuario (inicio de sesión con su cuenta en el navegador).
- Qué: `git push -u origin fix/movil-responsive-y-wiki` correcto (`1289d2a`). El PR no se abrió desde aquí: no hay `gh` y el navegador integrado no tiene sesión en GitHub; queda para abrirlo desde la web.
- Archivos: ninguno.
- Páginas wiki: log.
