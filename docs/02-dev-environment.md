# 02 — Dev environment

[← Roadmap](README.md) · [Next: 03 — App skeleton →](03-app-skeleton.md)

**Goal:** one command starts everything the app depends on.

During development, **your services run on your machine** with `uv run` (fast reload, easy debugging), one terminal per service, and **their dependencies run in Docker**. Each service gets its own container later, in doc 19.

## Services in `compose.yaml`
| Service | Image | Ports | Why |
|---|---|---|---|
| postgres | `postgres:17` | 5432 | main database |
| redis | `redis:7-alpine` (or `valkey/valkey:8-alpine`) | 6379 | cache, rate limits, pub/sub |
| rabbitmq | `rabbitmq:4-management` | 5672 (AMQP), 15672 (web UI) | Celery broker |
| mailpit | `axllent/mailpit` | 1025 (SMTP), 8025 (web UI) | catches every email sent in dev |

Your own Python services (api, worker, scheduler, notifier, chaos) join this list as containers in doc 19. The status page joins earlier, in doc 15, as an nginx container.

## Guidance
- Give Postgres a **named volume** so your data survives restarts.
- Add a `healthcheck` to each service (`pg_isready` for Postgres, `rabbitmq-diagnostics ping` for RabbitMQ, `redis-cli ping` for Redis). Later, your service containers will wait on these with `depends_on: condition: service_healthy`.
- Set credentials through env vars (`POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`, `RABBITMQ_DEFAULT_USER`, `RABBITMQ_DEFAULT_PASS`). Simple dev-only values are fine here.
- Tests don't use this database. They start their own containers (doc 05).

## Tasks
- [ ] Write `compose.yaml` with the 4 services
- [ ] Create `.env.example` (committed) listing every setting with dev values, and copy it to `.env` (git-ignored)
- [ ] Add a `Makefile` (or `justfile`) at the repo root with shortcuts: `make up`, `make down`, `make test`, `make lint`. Later docs add one shortcut per service (`make api`, `make worker`, `make beat`, `make notifier`, `make chaos`).
- [ ] Open the RabbitMQ UI (http://localhost:15672) and the Mailpit UI (http://localhost:8025)

## `.env.example` (starting point)
```
ENV=dev
DATABASE_URL=postgresql+psycopg://pulse:pulse@localhost:5432/pulsecheck
REDIS_URL=redis://localhost:6379/0
RABBITMQ_URL=amqp://pulse:pulse@localhost:5672//
SMTP_HOST=localhost
SMTP_PORT=1025
JWT_SECRET=change-me
```

## Done when
- `make up` starts all 4 services and `docker compose ps` shows them healthy
- Both web UIs open in your browser
