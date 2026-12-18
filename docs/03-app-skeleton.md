# 03 — Core settings & API skeleton

[← Roadmap](README.md) · [Next: 04 — Database & migrations →](04-database-and-migrations.md)

**Goal:** shared, typed settings in `core`, and a running API service with health endpoints.

## Tasks
- [ ] Add dependencies: `uv add --package pulsecheck-core pydantic-settings redis kombu` and `uv add --package pulsecheck-api "fastapi[standard]"`. `redis` and `kombu` (Celery's messaging library) are for the readiness checks below.
- [ ] Now that pydantic is installed, add `plugins = ["pydantic.mypy"]` under `[tool.mypy]` in the root `pyproject.toml`
- [ ] `pulsecheck_core/config.py`: a `CoreSettings` class with the settings **every** service needs
- [ ] `pulsecheck_api/config.py`: an `ApiSettings(CoreSettings)` that adds the API-only settings
- [ ] `pulsecheck_api/main.py`: create the app, include the routers, and add a `lifespan` function for startup and shutdown
- [ ] `GET /healthz`: **liveness**. Returns 200 if the process is up, with no dependency checks.
- [ ] `GET /readyz`: **readiness**. Checks Redis (`PING`) and RabbitMQ (open a connection with kombu), and returns 503 if either fails. The Postgres check joins in doc 04, once the database code exists.
- [ ] Put all business endpoints under `/api/v1`. Health endpoints stay at the root.
- [ ] Add a `make api` shortcut: `uv run fastapi dev services/api/src/pulsecheck_api/main.py`
- [ ] Open http://localhost:8000/docs

## Settings snippet
```python
# packages/core/src/pulsecheck_core/config.py
class CoreSettings(BaseSettings):
    model_config = SettingsConfigDict(env_file=".env", extra="ignore")

    env: Literal["dev", "test", "prod"] = "dev"
    database_url: str
    redis_url: str
    rabbitmq_url: str


# services/api/src/pulsecheck_api/config.py
class ApiSettings(CoreSettings):
    jwt_secret: SecretStr
    # ... API-only settings, added as each doc needs them


@lru_cache
def get_settings() -> ApiSettings:
    return ApiSettings()
```
`extra="ignore"` matters here: every service reads the same `.env` but only uses its own fields. Each service has its own `get_settings()`, which also makes it easy to swap the settings in tests.

## Why two health endpoints?
- `/healthz` asks "is the process alive?" It's used to restart a stuck container.
- `/readyz` asks "can it serve traffic right now?" It's used by deploy smoke tests (doc 23) and by monitoring.

## Errors
Pick one JSON error shape and use it everywhere. FastAPI's default `{"detail": "..."}` is fine. The point is to be consistent.

## Tests (write them after doc 05)
- [ ] `/healthz` returns 200
- [ ] `/readyz` returns 503 when a dependency check fails (override the check in the test)

## Done when
- `make api` starts the API and Swagger UI loads at `/docs`
- `/readyz` returns 200 with `make up` running, and 503 after `docker compose stop redis`
