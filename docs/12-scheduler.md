# 12 — Scheduler service

[← Roadmap](README.md) · [Next: 13 — Incidents →](13-incidents.md)

**Goal:** checks happen on their own, and old data is cleaned up every night.

## How it works
The `scheduler` service runs Celery **beat**, which is a clock. It doesn't check anything itself and doesn't touch the database. It only sends task messages at set times. The **worker** does the actual work.

Users create monitors while the app is running, so you can't list them in beat's configuration. Instead, beat sends one "ticker" message every 10 seconds, and the worker asks the database which monitors are due.

## Beat schedule (`services/scheduler/src/pulsecheck_scheduler/beat.py`)
```python
from pulsecheck_core.queues import celery_app, DISPATCH_DUE_CHECKS, CLEANUP_RESULTS

celery_app.conf.beat_schedule = {
    "dispatch-due-checks": {
        "task": DISPATCH_DUE_CHECKS,
        "schedule": 10.0,  # seconds
    },
    "cleanup-old-results": {
        "task": CLEANUP_RESULTS,
        "schedule": crontab(hour=3, minute=0),  # every night at 03:00 UTC
    },
}
```
That's nearly the whole service.

## `checks.dispatch_due` (runs in the worker)
1. Select active monitors where `next_check_at <= now()`, with a limit (e.g. 500)
2. For each one, send `checks.check_monitor` and set `next_check_at = now + interval_seconds`
3. Commit

With a single beat you don't need extra locking. If you ever run this from more than one place, use `SELECT ... FOR UPDATE SKIP LOCKED`.

## `checks.cleanup_results` (runs in the worker)
Delete `check_results` rows older than 30 days (a `RESULTS_RETENTION_DAYS` setting). Delete in batches (e.g. 5,000 rows at a time) so the table isn't locked for long.

## Tasks
- [ ] Add the two task names to `pulsecheck_core/queues.py`
- [ ] `services/scheduler/.../beat.py` with the schedule
- [ ] In the worker: `pulsecheck_worker/scheduling.py` with the logic, plus both tasks registered in `tasks.py`
- [ ] Add a `make beat` shortcut: `uv run celery -A pulsecheck_scheduler.beat:celery_app beat -l info`

## Rule: exactly one beat
Run as many workers as you like, but only **one** scheduler container. With two, every check gets queued twice and users get double alerts. Remember this when you write the compose files (doc 19).

## Tests (worker service)
- [ ] With time-machine, set up monitors that are due, not yet due, and paused. Only the due, active ones get dispatched (mock `celery_app.send_task`).
- [ ] `next_check_at` moves forward after a dispatch
- [ ] The cleanup deletes only rows older than the retention period

## Done when
- With `make worker` and `make beat` running, a monitor gets a new check result about every 60 seconds without you doing anything
