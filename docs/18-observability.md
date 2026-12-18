# 18 — Observability

[← Roadmap](README.md) · [Next: 19 — Production Docker images →](19-docker-images.md)

**Goal:** when something breaks in prod, you can see what happened, even when one request passes through several services.

## The pillars
| Pillar | Tool | Answers |
|---|---|---|
| Logs | structlog (JSON) | what happened, step by step |
| Metrics | Prometheus client | how much, how fast, how often |
| Errors | Sentry | which exceptions happened, with stack traces |
| Traces (stretch) | OpenTelemetry | where the time went across api → queue → worker → notifier |

## Logs
- [ ] `uv add --package pulsecheck-core structlog`, and write one `setup_logging()` in `pulsecheck_core/logging.py`: readable console output in dev, JSON in prod
- [ ] Every service calls `setup_logging()` at startup, and binds `service=<name>` so you can tell the log lines apart
- [ ] API middleware: read the `X-Request-ID` header or generate one, bind it to the log context, and send it back in the response header
- [ ] Pass the request ID along with every task (Celery's `before_task_publish` and `task_prerun` signals, set up once in `queues.py`), so you can follow one request from the API into the worker and the notifier
- [ ] Never log passwords, tokens, API keys or webhook secrets

## Metrics
- [ ] `uv add --package pulsecheck-api prometheus-fastapi-instrumentator` to get `/metrics` (request counts and latency per route)
- [ ] Celery runs several processes, which makes worker metrics trickier. Start with the API metrics, and use **Flower** (below) for task metrics, since it exposes them at its own `/metrics`.
- [ ] `/metrics` must not be public. Block it in Caddy (doc 21).
- [ ] For now, just curl `/metrics`. Viewing them in Grafana Cloud's free tier is a stretch goal.

## Errors
- [ ] Create a free Sentry project. Add `sentry-sdk[fastapi]` to the api and `sentry-sdk[celery]` to the worker and notifier.
- [ ] Initialize Sentry in each service with `environment=dev|prod` and `server_name=<service>`
- [ ] Trigger a test exception and find it in Sentry

## Queue visibility
- [ ] Add a `flower` container (doc 19) to watch Celery tasks. The RabbitMQ UI already shows queue lengths.

## Done when
- One request's ID appears in the api, worker and notifier logs
- `/metrics` returns Prometheus output
- A test exception shows up in Sentry, tagged with the service it came from
