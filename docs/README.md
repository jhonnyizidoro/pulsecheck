# PulseCheck — Project roadmap

PulseCheck is an uptime and API monitoring service, like a small UptimeRobot:
- Users register URLs, and background workers check them on a schedule.
- When a URL keeps failing, an incident opens and alerts go out to Discord, email and webhooks.
- Each user gets a public status page that updates live.

This folder is the build plan. Each doc is one small task with a goal, a checklist, the tables it needs, the tests to write and a "Done when" section. Work through them in order. Every phase ends with something you can demo.

## Services
The repo is a **monorepo**: one folder and one container per service, plus a shared `core` package for the code several services need (models, settings, queue config). See [doc 01](01-project-setup.md) for the full layout.

| Service | Container | Job |
|---|---|---|
| api | `api` | REST API, auth, CRUD, status page data |
| worker | `worker` | runs checks, opens/closes incidents, builds CSV exports |
| scheduler | `scheduler` | the clock (Celery beat): sends "time to check" messages |
| notifier | `notifier` | sends alerts to Discord, email and webhooks |
| status-page | `status-page` | the public HTML page (static files) |
| chaos | `chaos` | fake target for testing (dev only) |

Off-the-shelf containers: Caddy, PostgreSQL, Redis, RabbitMQ.

## How it fits together

```mermaid
flowchart LR
    B[Browser / scripts] --> CA[Caddy]
    CA -->|/status/*| SP[status-page]
    CA -->|/api/*| API[api]
    API --> PG[(PostgreSQL)]
    API --> R[(Redis)]
    API --> MQ[[RabbitMQ]]
    SCH[scheduler] --> MQ
    MQ -->|checks, exports| W[worker]
    MQ -->|alerts| N[notifier]
    W --> PG
    W --> R
    W -->|alerts.incident_changed| MQ
    W --> T[Monitored URLs / chaos]
    W --> S3[(Amazon S3)]
    N --> PG
    N --> A[Discord / email / webhooks]
```

**The key ideas:**
- The API only reads and writes data, so it stays fast. All the slow work happens in services fed by queues.
- Services never import each other's code. They communicate through the database, the queue (by task name, see [doc 11](11-queue-and-workers.md)) or HTTP.

## Stack at a glance
| Area | Choice |
|---|---|
| Language and tooling | Python 3.15, uv (workspace), Ruff, mypy, pre-commit |
| API | FastAPI, Uvicorn, Pydantic, pydantic-settings |
| Database | PostgreSQL, SQLAlchemy 2.0, Alembic, psycopg 3 |
| Cache, rate limiting, pub/sub | Redis (or Valkey) |
| Queue and scheduling | Celery, RabbitMQ, Celery beat |
| HTTP client | httpx |
| UI | static HTML + JavaScript (served by nginx) |
| Tests | pytest, Testcontainers, respx, polyfactory, time-machine, moto |
| Containers | Docker, Docker Compose |
| CI (checks on pull requests) | GitHub Actions |
| CD (build and deploy) | Jenkins |
| Releases and changelog | release-please (reads Conventional Commits) |
| Cloud | AWS: EC2 (dev + prod), RDS, ECR, S3, SES, SSM, CloudWatch |
| Infrastructure as code | Terraform |
| Observability | structlog, Prometheus, Sentry, Flower |

## Roadmap

### Phase 1 — Foundation
- [ ] [01 — Project setup (workspace and services)](01-project-setup.md)
- [ ] [02 — Dev environment](02-dev-environment.md)
- [ ] [03 — Core settings & API skeleton](03-app-skeleton.md)
- [ ] [04 — Database & migrations](04-database-and-migrations.md)
- [ ] [05 — Testing setup](05-testing-setup.md)
- [ ] [06 — CI with GitHub Actions](06-ci-github-actions.md)

**Demo:** `make up` + `make api`, `/readyz` returns 200, and a pull request shows green checks.

### Phase 2 — Users
- [ ] [07 — Users & JWT auth](07-users-and-auth.md)
- [ ] [08 — API keys](08-api-keys.md)

**Demo:** register, log in with Swagger's Authorize button, then call `/auth/me` with a token and with an API key.

### Phase 3 — Monitoring core
- [ ] [09 — Monitors (CRUD)](09-monitors.md)
- [ ] [10 — Chaos target](10-chaos-target.md)
- [ ] [11 — Queue & worker service](11-queue-and-workers.md)
- [ ] [12 — Scheduler service](12-scheduler.md)
- [ ] [13 — Incidents](13-incidents.md)

**Demo:** with `make api`, `make worker`, `make beat` and `make chaos` running, create a monitor pointing at the chaos target and take the target down. An incident opens. Bring it back up, and the incident resolves.

### Phase 4 — Alerts & extras
- [ ] [14 — Alerts (notifier service)](14-alerts.md)
- [ ] [15 — Public status page](15-status-page.md)
- [ ] [16 — Rate limiting](16-rate-limiting.md)
- [ ] [17 — CSV export](17-csv-export.md)

**Demo:** an outage sends a Discord message and an email (in Mailpit), and the status page turns red live.

### Phase 5 — Production readiness
- [ ] [18 — Observability](18-observability.md)
- [ ] [19 — Production Docker images](19-docker-images.md)

**Demo:** every service runs in its own container from `compose.prod.yml`.

### Phase 6 — Deployment
- [ ] [20 — AWS infrastructure (Terraform)](20-aws-infrastructure.md)
- [ ] [21 — First deploy, domain & HTTPS](21-first-deploy-domain-https.md)
- [ ] [22 — Jenkins setup](22-jenkins-setup.md)
- [ ] [23 — Jenkins deploy pipeline](23-jenkins-deploy-pipeline.md)
- [ ] [24 — Production checklist](24-production-checklist.md)

**Demo:** merge to `main` and Jenkins deploys all services to dev. Merge the release PR (`v1.0.0`, with its changelog), approve it in Jenkins, and the same images go to prod. Then roll prod back to an older version with one Jenkins build.

## Data model overview
All models live in `packages/core`. Every service uses the same PostgreSQL database.

| Table | Purpose | Written by | Introduced in |
|---|---|---|---|
| `users` | accounts | api | [07](07-users-and-auth.md) |
| `api_keys` | keys that let scripts act as a user | api | [08](08-api-keys.md) |
| `monitors` | URLs to watch, plus their current state | api, worker | [09](09-monitors.md) |
| `check_results` | one row per check | worker | [11](11-queue-and-workers.md) |
| `incidents` | outages | worker | [13](13-incidents.md) |
| `alert_channels` | where a user's alerts go | api | [14](14-alerts.md) |
| `notifications` | each alert delivery (the log and duplicate protection) | notifier | [14](14-alerts.md) |
| `export_jobs` | CSV export requests | api, worker | [17](17-csv-export.md) |

```mermaid
erDiagram
    users ||--o{ api_keys : has
    users ||--o{ monitors : owns
    users ||--o{ alert_channels : has
    users ||--o{ export_jobs : requests
    monitors ||--o{ check_results : records
    monitors ||--o{ incidents : has
    incidents ||--o{ notifications : triggers
    alert_channels ||--o{ notifications : receives
```

## Conventions
- **Branches:** `<type>/<short-name>` (e.g. `feature/api-keys`, `bugfix/check-timeouts`, `docs/setup-guide`) → pull request → squash-merge into `main`. Never push to `main` directly.
- **Commits:** pull request titles follow Conventional Commits (`feat: ...`, `fix: ...`). Each title becomes the commit on `main` and its changelog entry.
- **CI:** every pull request must pass the lint, type, test and title checks before merging.
- **Releases:** release-please keeps a release PR open with the next version and its changelog. Merging it creates the tag `vX.Y.Z`, and Jenkins deploys that version to prod after your approval. Rolling back means deploying an older version (doc 23).
- **Services:** never import one service from another. Shared code goes in `packages/core`; communication goes through the database, the queue or HTTP.
- **Dependencies:** add each one to the package that needs it: `uv add --package <name> <dependency>`.
- **Migrations:** every new table or column comes with its Alembic migration in the same pull request.
- **Ownership:** every query on user data filters by `user_id`, and accessing someone else's data returns 404.
- **Done when:** don't start the next doc until the current one's "Done when" is true.
