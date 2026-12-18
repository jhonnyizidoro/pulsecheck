# 05 — Testing setup

[← Roadmap](README.md) · [Next: 06 — CI with GitHub Actions →](06-ci-github-actions.md)

**Goal:** a test suite that runs against a real Postgres, with tests living next to each service.

## Where tests live
```
conftest.py                   # root: shared fixtures (containers, DB session)
packages/core/tests/          # tests for shared code
services/api/tests/           # API tests, plus conftest.py with the `client` fixture
services/worker/tests/
services/notifier/tests/
...
```
- `uv run pytest` at the root runs everything
- `uv run pytest services/api` runs one service's tests

## Tasks
- [ ] Add dev dependencies at the root: `uv add --dev pytest-asyncio pytest-cov "testcontainers[postgres,redis]" respx polyfactory time-machine`
- [ ] Configure pytest at the root (snippet below)
- [ ] Root `conftest.py`, shared by every service:
  - `postgres_url` (session scope): start Postgres with Testcontainers and run `alembic upgrade head` once
  - `session`: a per-test `AsyncSession` inside a transaction that is rolled back after the test, so tests never affect each other. Create it with `join_transaction_mode="create_savepoint"`: then a `commit()` in your code only closes a savepoint, and the final rollback still undoes everything.
  - `sync_session`: the same thing with a sync `Session`, for worker and notifier tests (they use sync sessions, doc 04)
  - `redis_url`: same idea as `postgres_url`
- [ ] `services/api/tests/conftest.py`: a `client` fixture, an `httpx.AsyncClient` using `ASGITransport(app=app)`, with `get_session` overridden to use the test session
- [ ] Mark the tests that need Docker with an `integration` marker
- [ ] Write the health check tests from doc 03

## Root `pyproject.toml` snippet
```toml
[tool.pytest.ini_options]
asyncio_mode = "auto"
asyncio_default_fixture_loop_scope = "session"
testpaths = ["packages", "services"]
markers = ["integration: needs Docker"]
# importlib mode avoids "import file mismatch" errors when two services
# both have a file like tests/test_health.py
addopts = "--import-mode=importlib --cov --cov-report=term-missing"
# later: add --cov-fail-under=80 once you have real code

[tool.coverage.run]
source = ["packages", "services"]
```

## Fixture snippet
```python
# conftest.py (root)
@pytest.fixture(scope="session")
def postgres_url() -> Iterator[str]:
    with PostgresContainer("postgres:17", driver="psycopg") as pg:
        url = pg.get_connection_url()
        run_migrations(url)  # your helper that calls alembic upgrade head
        yield url
```
If you see "attached to a different event loop" errors, create the async engine inside a function-scoped fixture.

**Rule: pass the session in.** Plain functions take the session as an argument, e.g. `run_check(session, monitor_id)`. Only the outer layer (the Celery task, or FastAPI's `get_session`) opens one. A function that opens its own session can't see the rows your test created, because the test's transaction never commits.

## Testing tools cheat sheet
| Need | Tool |
|---|---|
| Call the API | `httpx.AsyncClient` + `ASGITransport` |
| Real Postgres or Redis | Testcontainers |
| Fake external HTTP (monitored sites, Discord) | respx |
| Build test objects quickly | polyfactory |
| Control "now" | time-machine |
| Fake S3 | moto (doc 17) |
| Celery tasks | call the plain function the task wraps, passing the test session; no broker needed (doc 11) |

## Done when
- `make test` starts a Postgres container, runs the migrations, and the health tests pass
