# Proyecto

Gestor inteligente de tareas (5 entregables evolutivos, Programa Avanzado de Programación con IA — UNIR + DKS).
- Autor: Fernando Román Aguilera
- Repositorio: https://github.com/FerxManza/PA-UNIR-gestor-tareas-ia

## Stack

- Python 3.13 (`>=3.12,<3.14`), FastAPI (`fastapi[standard]`), Pydantic v2.
- Evolución prevista: E1 API REST CRUD + memoria/JSON -> E2 LLM + `.env` + tokens -> E3 SQLModel/SQLite + LangChain structured outputs + Jinja2 -> E4 Agente LangChain + `@tool` + ChromaDB RAG + `InMemorySaver` -> E5 Dockerfile + Docker Compose + GitHub Actions CI.
- Gestor de paquetes: `uv` (`pyproject.toml` + `uv.lock`; exportar `requirements.txt` para entrega).
- Tests con `pytest` y `TestClient` (`httpx`); lint y formato con `ruff`.

## Comandos

- Instalar dependencias: `uv sync`
- Arrancar en desarrollo: `uv run fastapi dev`
- Arrancar en producción: `uv run fastapi run`
- Ejecutar tests: `uv run pytest -q`
- Comprobar lint: `uv run ruff check .`
- Exportar `requirements.txt`: `uv export --no-hashes --no-emit-project -o requirements.txt` (en E5 Docker, usar `--no-dev` si se separan dependencias de producción)
- Empaquetar entrega `.zip`: `git archive --format=zip --output=<nombre>.zip HEAD`

## Arquitectura

- `app/main.py`: instancia de `FastAPI`, ciclo de vida y registro de routers (`fastapi dev`/`fastapi run` lo autodetectan).
- `app/models.py`: modelos Pydantic (y SQLModel desde E3), enums y DTOs de entrada/salida.
- `app/storage.py` (E1–E2) / capa de persistencia SQLite con SQLModel (E3+): acceso a datos con ruta/conexión configurable para aislar tests.
- `app/routers/`: endpoints REST (y vistas Jinja2 desde E3).
- Módulos evolutivos (E2–E4): servicios de IA (`app/ai_service.py`), agente y RAG (`app/agent.py`, `app/rag.py`), plantillas (`app/templates/`).
- `tests/`: suite `pytest` con `TestClient`, aislada con `tmp_path`, BD temporal o dobles de prueba (sin tocar ficheros reales ni llamar APIs externas).
- `docs/specs/`: especificaciones SDD versionadas (una por funcionalidad).

## Convenciones y flujo Git

- Modelos Pydantic de entrada/actualización separados de los modelos de salida.
- Contratos de endpoints, códigos HTTP y reglas de negocio se definen exclusivamente en `docs/specs/`.
- Secretos siempre en `.env` (ignorado en Git) y documentados en `.env.example` (versionado).
- Git: `main` siempre estable y en verde; ramas cortas por entregable/spec (`feat/e<N>-<slug>`); commits convencionales (`feat:`, `test:`, `docs:`, `chore:`); tag por entrega (`v<N>.0-e<N>`).

## Orquestación y subagentes

- Patrón **secuencial**: `arquitecto` -> aprobación humana -> `tester` (fase roja) -> `desarrollador` (fase verde) -> `revisor` (solo lectura).
- Definiciones estáticas en `.claude/agents/*.md` (Claude Code) y `.opencode/agents/*.md` (OpenCode).
- En **Antigravity**: antes de ejecutar un ciclo SDD, instanciar los subagentes en sesión leyendo su prompt desde `.claude/agents/<rol>.md` y aplicando sus restricciones de herramientas (solo lectura para `revisor`).
- Al crear o modificar una skill, mantener sincronizadas `.agents/skills/`, `.claude/skills/` y `.opencode/skills/`.

## Reglas

### Siempre
- **Flujo SDD obligatorio:** toda funcionalidad o cambio entra por una spec en `docs/specs/` redactada por `arquitecto` y aprobada por el humano antes de escribir tests o código. Seguir `Arquitecto -> Aprobación humana -> Tester (rojo verificado) -> Desarrollador (verde mínimo) -> Revisor`. Si surge algo no contemplado, detenerse y actualizar primero la spec.
- Modificar solo los ficheros implicados en la tarea.
- Ejecutar `uv run pytest -q` y `uv run ruff check .` antes de dar un cambio por terminado.
- Sincronizar `requirements.txt` cuando cambien dependencias en `pyproject.toml`.

### Preguntar antes
- Añadir dependencias a `pyproject.toml`.
- Cambiar contratos públicos de API o esquemas de persistencia.
- Borrar ficheros o alterar la estructura acordada.

### Nunca
- Escribir código de producción sin spec aprobada ni sin comprobar primero los tests en rojo.
- Modificar tests existentes para forzar que pasen.
- Hacer commit directo a `main` durante el desarrollo de features (trabajar en rama corta).
- Subir secretos, tokens, `.env` o credenciales al repositorio.
- Usar `# type: ignore`, `# noqa`, silenciar excepciones o refactorizar fuera del alcance de la tarea.
