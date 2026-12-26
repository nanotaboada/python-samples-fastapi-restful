---
name: change-endpoint
description: Add a new endpoint or change an existing one (route, HTTP status codes, request/response shape) end to end across models, services, routes, caching, tests, and docs. Use for any API behavior change in this project.
---

# Change an endpoint

The API contract (endpoints, status codes, response shapes) is an invariant:
confirm the change with the user and make sure an issue exists before editing.

Paths below are repository-root paths.

1. **Model** — add or update a Pydantic model in `models/player_model.py`
   only if the request or response shape changes (model rules load from
   `.claude/rules/models.md`). A schema change also needs the `change-data`
   skill.
2. **Service** — add an `async def` function in `services/player_service.py`
   taking an `AsyncSession`; use SQLAlchemy 2.0 `select()`. Mutations catch
   `SQLAlchemyError`, log with `logger.exception`, call
   `await async_session.rollback()`, and return `None` or `False`.
3. **Route** — add the handler in `routes/player_route.py` with
   `async_session: Annotated[AsyncSession, Depends(generate_async_session)]`,
   `response_model`, `status_code`, `summary`, `tags`, and a `responses` map
   for every error status. Routes handle HTTP concerns only: per-operation
   checks (409 on POST, 400 on PUT mismatch) raise `HTTPException` here.
   Mutations use `squad_number` (the natural key), never the UUID.
4. **Cache** — mutating handlers call
   `await simple_memory_cache.clear(CACHE_KEY)`; GET-all sets the `X-Cache`
   header (`HIT`/`MISS`).
5. **Tests** — add cases to `tests/test_main.py` (conventions load from
   `.claude/rules/testing.md`).
6. **Docs** — update `rest/players.rest`, the endpoint table in `README.md`,
   and the module docstring of `routes/player_route.py`; add an ADR (see the
   `create-adr` skill) if the change alters an accepted decision such as
   status codes, PUT semantics, or the mutation key.
7. Run `/pre-commit`.
