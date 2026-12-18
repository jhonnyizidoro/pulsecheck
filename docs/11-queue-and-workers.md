# 11 — Queue & worker service

[← Roadmap](README.md) · [Next: 12 — Scheduler →](12-scheduler.md)

**Goal:** the `worker` service checks monitors' URLs and saves the results. Its jobs arrive from RabbitMQ.

## Concepts
- A **producer** puts a job message on a queue. Here that's the scheduler (doc 12) or the API.
- **RabbitMQ** holds the messages until a consumer takes them.
- A **worker** runs the job and then acknowledges it. If the worker crashes before acknowledging, RabbitMQ gives the job to another worker.
- Services send tasks **by name**. The API never imports worker code: it only knows the name `"checks.check_monitor"`. The task names are the **contract** between services.

## Shared queue config (`pulsecheck_core/queues.py`)
Every service that sends or runs tasks uses this one Celery app and these names:
```python
celery_app = Celery("pulsecheck", broker=CoreSettings().rabbitmq_url)
celery_app.conf.update(
    task_acks_late=True,           # acknowledge after the task finishes, not before
    worker_prefetch_multiplier=1,  # don't let one worker grab many messages at once
    task_ignore_result=True,       # results go to Postgres, not to Celery
    task_routes={
        "checks.*": {"queue": "checks"},
        "exports.*": {"queue": "exports"},
        "alerts.*": {"queue": "alerts"},
    },
)

# Task names: the contract between services
CHECK_MONITOR = "checks.check_monitor"
DISPATCH_DUE_CHECKS = "checks.dispatch_due"
# ... add the rest from the table below as you build them
```
Sending a task from any service: `celery_app.send_task(CHECK_MONITOR, args=[monitor_id])`.

Messages carry **ids, not data**. The receiver loads fresh data from the database, so it never acts on stale data.

Send a message only **after** the commit that saved those rows. If you send it before, the receiver can run first and find nothing.

## Messages between services
| Task name | Queue | Sent by | Run by | Doc |
|---|---|---|---|---|
| `checks.dispatch_due` | checks | scheduler | worker | 12 |
| `checks.check_monitor` | checks | worker, api ("check now") | worker | 11 |
| `checks.cleanup_results` | checks | scheduler | worker | 12 |
| `alerts.incident_changed` | alerts | worker | notifier | 14 |
| `alerts.deliver` | alerts | notifier | notifier | 14 |
| `alerts.send_test` | alerts | api | notifier | 14 |
| `exports.build` | exports | api | worker | 17 |

Separate queues let each service consume only its own work, and they mean a pile of slow CSV exports never delays the uptime checks.

## Table: `check_results` (model in core)
| Column | Type | Notes |
|---|---|---|
| id | bigint, PK | this table gets lots of rows |
| monitor_id | FK → monitors.id | cascade |
| checked_at | timestamptz | |
| ok | bool | |
| status_code | int, nullable | null if there was no response |
| latency_ms | int, nullable | |
| error | varchar(500), nullable | e.g. "timeout", "connection refused" |

Add an index on `(monitor_id, checked_at)`, because every history query filters by monitor and sorts by time.

```python
class CheckResult(Base):
    __tablename__ = "check_results"
    __table_args__ = (Index("ix_check_results_monitor_time", "monitor_id", "checked_at"),)

    id: Mapped[int] = mapped_column(BigInteger, primary_key=True)
    monitor_id: Mapped[int] = mapped_column(ForeignKey("monitors.id", ondelete="CASCADE"))
    ok: Mapped[bool]
    # ... the rest of the columns from the table above
```

## The `checks.check_monitor` task (worker service)
```python
# services/worker/src/pulsecheck_worker/tasks.py
@celery_app.task(name=CHECK_MONITOR)
def check_monitor(monitor_id: int) -> None:
    with SessionLocal() as session:  # the sync sessionmaker from core (doc 04)
        run_check(session, monitor_id)  # plain function in checks.py: tests pass their own session
```
What `run_check(session, monitor_id)` does:
1. Load the monitor. Skip it if it was deleted or paused.
2. Repeat the SSRF check (`pulsecheck_core/url_safety.py`, doc 09).
3. Call the URL with httpx (timeout = `monitor.timeout_seconds`) and measure the latency. Don't follow redirects by default, because a redirect to an internal address would get around the SSRF check.
4. The check is ok if a response arrived and its status equals `expected_status`.
5. Save a `CheckResult` and update `monitor.last_checked_at`.
6. Pass the result to the incident logic (doc 13). Leave a TODO for now.

A failed check is a **result**, not an error in the task. Don't let Celery retry it.

## API endpoints (api service)
| Method | Path | Notes |
|---|---|---|
| POST | `/api/v1/monitors/{id}/check-now` | sends `checks.check_monitor`; handy for testing, and worth keeping |
| GET | `/api/v1/monitors/{id}/checks?limit=50` | recent results, newest first |

## Tasks
- [ ] Add dependencies: `uv add --package pulsecheck-core celery`, `uv add --package pulsecheck-worker httpx`, and `uv add --dev celery-types` (type hints for mypy)
- [ ] `pulsecheck_core/queues.py`
- [ ] The `CheckResult` model in core, plus its migration
- [ ] `pulsecheck_worker/checks.py` (`run_check`) and `pulsecheck_worker/tasks.py`
- [ ] Add a `make worker` shortcut: `uv run celery -A pulsecheck_worker.tasks:celery_app worker -Q checks,exports -l info`
- [ ] The two API endpoints

## Tests (worker service)
- [ ] Call `run_check(sync_session, monitor.id)` directly and fake the target with respx: 200 → ok; 500 → not ok; timeout → not ok with error "timeout"
- [ ] A paused monitor → no result saved

## Done when
- "Check now" on a chaos-target monitor creates a row in `check_results`
- You can watch the message go through the `checks` queue in the RabbitMQ UI
