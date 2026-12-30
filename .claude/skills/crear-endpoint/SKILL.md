---
name: crear-endpoint
description: Crea o amplía un endpoint REST en FastAPI dentro de app/ siguiendo
  el flujo SDD y la estructura del proyecto (spec, modelos Pydantic/SQLModel,
  capa de persistencia o servicio, router, registro en app/main.py y tests
  aislados). Úsala cuando se pida diseñar, añadir o exponer un endpoint nuevo.
---

# Crear endpoint en FastAPI (flujo SDD)

## Pasos
1. Verifica que existe una spec aprobada en `docs/specs/` para la funcionalidad. Si no existe, detente y pídela al subagente `arquitecto`.
2. Define los esquemas Pydantic de entrada, salida y enumeraciones necesarios en `app/models.py` (separando DTOs de entrada/actualización de los modelos de respuesta).
3. Añade las operaciones de acceso a datos en la capa de persistencia de `app/` (`app/storage.py` en E1–E2 o modelos/sesión SQLModel en E3+) manteniendo ruta o conexión configurable para aislar los tests. Si el endpoint integra servicios externos (LLM o RAG en E2–E4), encapsula esa lógica en su módulo de servicio dedicado.
4. Implementa las rutas HTTP y los códigos de estado esperados en `app/routers/` (traduciendo errores de negocio a códigos HTTP solo en esta capa).
5. Registra el router en `app/main.py` si es nuevo.
6. Asegura tests en `tests/` cubriendo cada criterio de aceptación con `TestClient` y aislamiento (`tmp_path`, BD temporal o dobles de prueba), verificados previamente en fase roja.
7. Ejecuta `uv run pytest -q` y `uv run ruff check .` y confirma que ambos pasan.

## Convenciones
- Validaciones estructurales en Pydantic (`Enum`, tipos estrictos, restricciones numéricas).
- Errores de recurso inexistente traducidos a `HTTPException(status_code=404)` en los routers.
- Nunca modificar ficheros de datos reales ni consumir APIs externas desde la suite de tests.

## Ejemplo
- Entrada: "Añadir `POST /tasks` y `GET /tasks/{id}`."
- Salida: esquemas `TaskCreate`/`Task` y enums en `app/models.py`, operaciones de guardado/lectura en `app/storage.py`, rutas en `app/routers/tasks.py`, registro en `app/main.py` y casos en `tests/test_tasks.py`.
