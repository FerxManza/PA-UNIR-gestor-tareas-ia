# Gestor Inteligente de Tareas (FastAPI + IA)

**Proyecto entregable (Módulos 2–6) — Programa Avanzado de Programación con IA (UNIR + DKS)**

- **Estudiante:** Fernando Román Aguilera
- **Repositorio público:** https://github.com/FerxManza/PA-UNIR-gestor-tareas-ia

Aplicación web evolutiva construida en 5 entregables sobre un único repositorio: desde una API REST CRUD con FastAPI y Pydantic hasta la integración de modelos de lenguaje, persistencia SQLModel/SQLite, interfaz web Jinja2, agente conversacional con RAG en ChromaDB, Docker y CI con GitHub Actions.

---

## Hoja de ruta de entregables

| Fase | Módulo | Alcance principal | Estado |
| :--- | :--- | :--- | :--- |
| **Fase 0** | Setup | Entorno `uv` (Python 3.13), flujo Git/GitHub y arnés multi-arnés SDD | Completada |
| **Entregable 1** | Módulo 2 | API REST CRUD de tareas con FastAPI, Pydantic v2 y persistencia en memoria/JSON | Pendiente |
| **Entregable 2** | Módulo 3 | Integración LLM (OpenAI / Azure), `.env`, generación de descripciones y tokens | Pendiente |
| **Entregable 3** | Módulo 4 | Persistencia SQLite con SQLModel, LangChain structured outputs e interfaz Jinja2 | Pendiente |
| **Entregable 4** | Módulo 5 | Agente LangChain (`create_agent`, `@tool`), RAG con ChromaDB y memoria (`thread_id`) | Pendiente |
| **Entregable 5** | Módulo 6 | `Dockerfile`, `docker-compose.yml` y CI con GitHub Actions | Pendiente |

---

## Stack técnico (base inicial)

- **Lenguaje:** Python 3.13 (`>=3.12,<3.14`, fijado en `.python-version`)
- **Framework web:** FastAPI (`fastapi[standard]`, incluye CLI `fastapi dev` / `fastapi run`)
- **Validación y esquemas:** Pydantic v2
- **Gestión de dependencias:** `uv` (`pyproject.toml` + `uv.lock`, más `requirements.txt` exportado para entrega)
- **Pruebas y calidad:** `pytest`, `httpx` (`TestClient`) y `ruff`

---

## Estructura del proyecto

```text
├── app/                                 # Código de producción (se puebla vía SDD desde E1)
│   ├── main.py                          # Instancia FastAPI y registro de routers
│   ├── models.py                        # Enums y modelos Pydantic (SQLModel en E3+)
│   ├── storage.py                       # Persistencia provisional JSON/memoria (E1–E2)
│   └── routers/                         # Endpoints REST (y vistas Jinja2 en E3+)
├── tests/                               # Suite pytest aislada (tmp_path / BD temporal / mocks)
├── docs/
│   └── specs/                           # Especificaciones SDD versionadas
├── AGENTS.md                            # Reglas del proyecto (fuente única multi-arnés)
├── CLAUDE.md                            # Importa @AGENTS.md para Claude Code
├── .mcp.json / opencode.json            # Configuración MCP (context7, sin secretos)
├── .agents/ / .claude/ / .opencode/     # Subagentes y skill crear-endpoint
├── .python-version                      # Fija Python 3.13
├── pyproject.toml                       # Dependencias, pytest y ruff
├── uv.lock                              # Lockfile reproducible de uv
└── requirements.txt                     # Dependencias exportadas para entrega
```

---

## Instalación y ejecución

### Opción A · Con `uv` (entorno del proyecto)

```bash
# 1. Instalar dependencias (descarga/usa Python 3.13 automáticamente)
uv sync

# 2. Arrancar la API en desarrollo (requiere app/main.py tras implementar E1)
uv run fastapi dev

# 3. Arrancar la API en producción
uv run fastapi run

# 4. Ejecutar suite de tests
uv run pytest -q

# 5. Comprobar linter
uv run ruff check .

# 6. Exportar requirements.txt al modificar dependencias
uv export --no-hashes --no-emit-project -o requirements.txt
```

### Opción B · Con `pip` y `requirements.txt`

```bash
python -m venv .venv
# Windows PowerShell: .venv\Scripts\Activate.ps1
# Linux/macOS:        source .venv/bin/activate

pip install -r requirements.txt
fastapi dev
```

---

## Flujo Git y empaquetado de entregas

- **Ramas:** `main` se mantiene siempre estable y en verde; cada entregable o funcionalidad se desarrolla en una rama corta (`feat/e<N>-<slug>`).
- **Commits:** convencionales (`feat:`, `test:`, `docs:`, `chore:`).
- **Tags:** una etiqueta por entrega cerrada (`v1.0-e1` … `v5.0-e5`).
- **Empaquetado `.zip` reproducible:** incluye todo el repositorio versionado (código, tests, `requirements.txt`, `README.md`, `docs/specs/` y el arnés de agentes), excluyendo automáticamente `.git/`, `.venv/`, cachés, `.env`, datos locales y enunciados ignorados:

```bash
git archive --format=zip --output=entregable_1_gestor_tareas_ia.zip HEAD
```

---

## Desarrollo con agentes de IA y flujo SDD

El proyecto aplica Spec Driven Development (SDD) y un arnés multi-arnés compatible con **Antigravity**, **Claude Code** y **OpenCode**:

- **Reglas del proyecto (`AGENTS.md` + `CLAUDE.md`)**: fuente única con stack, comandos reales, arquitectura y normas en tres niveles (*Siempre*, *Preguntar antes*, *Nunca*).
- **Orquestación secuencial**: `arquitecto` (spec en `docs/specs/`) → aprobación humana → `tester` (fase roja) → `desarrollador` (fase verde mínima) → `revisor` (auditoría en solo lectura).
- **Subagentes desacoplados**:
  - `arquitecto`: analiza requisitos y redacta specs comprobables en `docs/specs/`.
  - `tester`: traduce cada criterio de aceptación (`CA`) en tests aislados en `tests/` y verifica el fallo previo en rojo.
  - `desarrollador`: implementa únicamente en `app/` hasta poner `pytest` y `ruff` en verde sin alterar los tests ni la spec.
  - `revisor`: audita en solo lectura (`git status`, `git diff`, `git log`) frente a la spec y `AGENTS.md`.
- **Skills**: `crear-endpoint` en `.agents/skills/`, `.claude/skills/` y `.opencode/skills/` (mantener las tres copias sincronizadas).
- **MCP y seguridad**: únicamente se configura `context7` (Streamable HTTP público para documentación de librerías), sin secretos ni credenciales en el repositorio.

---

## Uso de asistentes de IA y prompts representativos

*Pendiente de completar al desarrollar el Entregable 1 (incluir asistente utilizado y 2–3 prompts representativos según la rúbrica).*
