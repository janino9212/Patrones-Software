# CLAUDE.md — Instrucciones para Claude en este repositorio

Sistema de Gestión de Cadena de Suministro (SCM), proyecto académico de
Patrones de Diseño de Software (UTS). Backend FastAPI hexagonal en `src/`,
frontend React en `frontend/`, pruebas en `tests/`. Contexto completo en la
wiki: empieza siempre por [`wiki/index.md`](wiki/index.md).

## Regla principal: la wiki de Karpathy

Este repositorio mantiene una **wiki al estilo "LLM Wiki" de Andrej Karpathy**
en `wiki/`: una base de conocimiento en Markdown que escribe y mantiene el
LLM, no las personas. Las personas aportan fuentes y preguntas; Claude
resume, enlaza, actualiza y registra.

**Toda interacción debe quedar registrada en la wiki.** Concretamente:

1. **Al empezar** cualquier tarea, lee `wiki/index.md` y las páginas
   relevantes antes de explorar el código. La wiki es la memoria del proyecto.
2. **Al terminar** cualquier interacción (pregunta, cambio de código, revisión,
   decisión), agrega una entrada al final de `wiki/log.md` con el formato
   indicado abajo. Sin excepción, aunque la interacción haya sido solo una
   pregunta.
3. Si la interacción produjo conocimiento nuevo (un cambio de código, una
   decisión, un hallazgo, una respuesta que vale la pena conservar),
   **actualiza o crea las páginas afectadas** y el `wiki/index.md`.
4. Para tareas largas de mantenimiento de la wiki, delega en el subagente
   **`wiki-karpathy`** (`.claude/agents/wiki-karpathy.md`).

## Estructura de la wiki (esquema)

```
wiki/
├── index.md          # Catálogo: cada página con enlace y resumen de una línea
├── log.md            # Bitácora cronológica, solo se agrega al final
├── overview.md       # Qué es el proyecto, equipo, stack, cómo ejecutarlo
├── arquitectura.md   # Hexagonal, monolito modular, flujo entre módulos
├── patrones.md       # Los 23 GoF: estado, módulo, archivo, pantalla
├── decisiones.md     # Resumen de ADRs y decisiones tomadas en conversaciones
├── pendientes.md     # Limitaciones conocidas y trabajo por hacer
├── historial.md      # Línea de tiempo de entregas (semanas, PRs)
├── modulos/          # Una página por módulo: tracking, logistics, ...
└── consultas/        # Respuestas valiosas a preguntas, archivadas como páginas
```

Las **fuentes** (capa inmutable) son los archivos del propio repo: `README.md`,
`PRODUCT.md`, `DESIGN.md`, `docs/adr/`, `docs/uml/`, `docs/semana_*.docx`, el
código y el historial de git. La wiki las resume y enlaza; nunca las sustituye
ni las contradice sin decirlo.

### Formato de `wiki/log.md`

Cada entrada empieza con un encabezado parseable:

```
## [AAAA-MM-DD] <tipo> | <título corto>
- Quién: <persona o "Claude">
- Qué: <qué se pidió y qué se hizo, 1-4 viñetas>
- Archivos: <archivos tocados o "ninguno">
- Páginas wiki: <páginas creadas/actualizadas>
```

Tipos: `consulta`, `ingesta`, `cambio`, `revision`, `decision`, `lint`.

### Operaciones

- **Ingesta:** llega una fuente nueva (commit, PR, documento, ADR). Leerla,
  actualizar las páginas que toca (normalmente varias), actualizar `index.md`
  y registrar en `log.md`.
- **Consulta:** responder usando la wiki primero y el código después. Si la
  respuesta es reutilizable, archivarla en `wiki/consultas/`.
- **Lint:** revisar contradicciones entre páginas, datos obsoletos frente al
  código, páginas huérfanas y enlaces rotos.

### Convenciones de las páginas

- Español, tono técnico y breve.
- Enlaces relativos entre páginas (`[logistics](modulos/logistics.md)`) y a
  archivos del repo con ruta relativa (`../src/...`).
- Cita el archivo o ADR de donde sale cada afirmación importante.
- No inventar datos: si algo no está verificado, marcarlo como "sin verificar".

## Convenciones del proyecto

- Conventional Commits (`feat`, `fix`, `docs`, `test`, `refactor`, `chore`,
  `ci`, `build`). Ramas `feature/<modulo>-...`.
- Cada patrón GoF se aplica solo donde resuelve un problema real; si no
  aplica, se justifica en un ADR.
- Cobertura de pruebas ≥ 80 % (la CI falla por debajo).
- Pruebas: `pytest --cov=src --cov-report=term-missing` y
  `cd frontend && npm test`.
