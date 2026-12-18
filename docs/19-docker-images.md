# 19 — Production Docker images

[← Roadmap](README.md) · [Next: 20 — AWS infrastructure →](20-aws-infrastructure.md)

**Goal:** every service has its own image, and the whole system runs from those images exactly as it will on the servers.

## One image per service
| Service | Image | Command | Port |
|---|---|---|---|
| api | `pulsecheck-api` | `uvicorn pulsecheck_api.main:app --host 0.0.0.0 --port 8000 --proxy-headers` | 8000 |
| worker | `pulsecheck-worker` | `celery -A pulsecheck_worker.tasks:celery_app worker -Q checks,exports -l info` | none |
| scheduler | `pulsecheck-scheduler` | `celery -A pulsecheck_scheduler.beat:celery_app beat -l info` (**exactly 1 container**) | none |
| notifier | `pulsecheck-notifier` | `celery -A pulsecheck_notifier.tasks:celery_app worker -Q alerts -l info` | none |
| status-page | `pulsecheck-status-page` | nginx's default | 80 |
| chaos | `pulsecheck-chaos` | `fastapi run .../pulsecheck_chaos/main.py --port 9000` | 9000 |

Migrations run as a one-off command with the api image (`alembic upgrade head`) before each deploy, so the api image also contains `alembic.ini` and `migrations/`.

## Dockerfile guidance (Python services)
- **The build context is the repo root**, so the Dockerfile can see `uv.lock` and `packages/core`: `docker build -f services/api/Dockerfile .`
- **Multi-stage build:**
  - The builder stage first copies only `uv.lock` and the `pyproject.toml` files, then runs `uv sync --frozen --no-dev --package pulsecheck-api --no-install-workspace`. That installs only the third-party dependencies, as a cached layer.
  - Then it copies `packages/core` and the service's `src/`, and runs the same command again without `--no-install-workspace`, adding `--no-editable`.
  - The final stage copies only `/app/.venv` and puts it on the `PATH`.
- `uv sync --package <name>` installs **only that service's** dependencies. The worker image has no FastAPI, and the API image has no httpx-based senders.
- Base image: `python:3.15-slim`. Copy the `uv` binary from the official uv image instead of pip-installing it.
- Run as a non-root user, and set `ENV PYTHONUNBUFFERED=1` so logs appear immediately.
- The Dockerfiles will look almost the same. That's fine; the differences are the package name, the command and extra files like the migrations.
- One `.dockerignore` at the root: `.venv`, `.git`, `**/tests`, `docs`, `infra`, `.env`, `__pycache__`

## Dockerfile guidance (status-page)
- Based on `nginx:alpine`. Copy in `index.html`, and the `nginx.conf` from doc 15 as `/etc/nginx/conf.d/default.conf`. It's the same setup you already run in dev.

## `deploy/compose.prod.yml` guidance
**Always running:** `caddy`, `api`, `worker`, `scheduler`, `notifier`, `status-page`, `redis`, `rabbitmq`

**Only when a profile is turned on:**
- `postgres` with the `local-db` profile (dev server only, because prod uses RDS)
- `chaos` with the `chaos` profile (dev server only)
- `flower` (optional, never exposed to the internet)

**For each service:**
- `image: <registry>/pulsecheck-<service>:${IMAGE_TAG}`, with **no `build:`**. Servers never build images; they only pull them. All services share one `IMAGE_TAG`, the git SHA (doc 23).
- `env_file: .env` (created on the server from SSM, doc 21)
- `restart: unless-stopped`
- `depends_on` with `condition: service_healthy`. On the `postgres` dependency also set `required: false`. Prod has no postgres service (no `local-db` profile), and without it Compose refuses to start (`depends on undefined service "postgres"`).
- the `awslogs` logging driver (log group `/pulsecheck/<env>`, stream prefix = service name), added once you're on AWS
- Only `caddy` publishes ports (80 and 443). Everything else stays on the internal Docker network.
- Named volumes for RabbitMQ, Postgres and Caddy's data

**Scaling:** `worker` and `notifier` can run several copies (`deploy.replicas`); `scheduler` never does.

## Tasks
- [ ] A Dockerfile for each of the 6 services, plus the root `.dockerignore`
- [ ] `deploy/compose.prod.yml`
- [ ] `deploy/Caddyfile`: write it now, following the Caddy section of [doc 21](21-first-deploy-domain-https.md), because Caddy routes `/api` and `/status`. Locally set `DOMAIN=:80` for plain HTTP.
- [ ] Add a `make images` shortcut that builds all six, tagged `local`
- [ ] Test it on your machine: run the compose file with `IMAGE_TAG=local`, `--profile local-db --profile chaos` and a local `.env`. Use plain HTTP on localhost for now; HTTPS comes in doc 21.
- [ ] Check the image sizes. The Python ones should be well under 300 MB.

## Done when
- The Phase 3 and 4 demos (chaos down → incident → Discord alert → red dot on the status page) work with every service in its own container, and no `uv run` on your machine
