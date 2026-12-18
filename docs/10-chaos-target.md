# 10 — Chaos target

[← Roadmap](README.md) · [Next: 11 — Queue & workers →](11-queue-and-workers.md)

**Goal:** a tiny fake website you control, so you can cause outages on demand and test the whole system.

## What it is
The `chaos` service (`services/chaos/`, package `pulsecheck-chaos`) is a very small FastAPI app. One file is enough. It keeps its state in memory and has no database and no auth. It doesn't depend on `core` either: it knows nothing about PulseCheck.

## Endpoints
| Path | Behavior |
|---|---|
| `GET /` | 200 normally, 503 while "down" |
| `GET /slow?ms=3000` | waits, then returns 200 (for testing timeouts) |
| `GET /status/{code}` | returns that status code |
| `GET /flaky?fail_rate=0.3` | fails at random, 30% of the time |
| `POST /admin/down` | makes `/` start returning 503 |
| `POST /admin/up` | back to normal |

## Tasks
- [ ] Add the dependency: `uv add --package pulsecheck-chaos "fastapi[standard]"`
- [ ] Write `services/chaos/src/pulsecheck_chaos/main.py`
- [ ] Add a `make chaos` shortcut: `uv run fastapi run services/chaos/src/pulsecheck_chaos/main.py --port 9000`
- [ ] Allow it through the SSRF check (doc 09) with `ALLOWED_INTERNAL_HOSTS`:
  - `localhost` while services run on your machine (monitor URL `http://localhost:9000/`)
  - `chaos` once everything runs in containers (monitor URL `http://chaos:9000/`, doc 19)
- [ ] Add `make chaos-down` and `make chaos-up` shortcuts that curl the admin endpoints

## Done when
- `curl localhost:9000/` returns 200, and after `make chaos-down` it returns 503
- You can create a monitor pointing at it

The chaos target is a dev and test tool. On AWS it runs on the **dev server only** (doc 19 uses a compose profile for that).
