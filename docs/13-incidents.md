# 13 — Incidents

[← Roadmap](README.md) · [Next: 14 — Alerts →](14-alerts.md)

**Goal:** turn a stream of check results into "down since 19:41" and "back up, it was down for 4 minutes".

## Table: `incidents`
| Column | Type | Notes |
|---|---|---|
| id | int, PK | |
| monitor_id | FK → monitors.id | cascade |
| started_at | timestamptz | |
| resolved_at | timestamptz, nullable | null means the incident is still open |
| cause | varchar(500) | e.g. "HTTP 503", "timeout" |
| created_at | timestamptz | |

The database enforces one rule: **at most one open incident per monitor**.

```python
class Incident(Base):
    __tablename__ = "incidents"
    __table_args__ = (
        Index(
            "uq_open_incident_per_monitor", "monitor_id",
            unique=True, postgresql_where=text("resolved_at IS NULL"),
        ),
    )
    # ... the columns from the table above
```

## The state machine
This runs in the worker right after each check (step 6 in doc 11):
```
check OK:
    consecutive_failures = 0
    if status == DOWN: resolve the open incident, status = UP, send a "resolved" alert
    else:              status = UP

check FAILED:
    consecutive_failures += 1
    if consecutive_failures >= failure_threshold and status != DOWN:
        status = DOWN, open an incident, send an "opened" alert
```
Lock the monitor row while this runs (`SELECT ... FOR UPDATE`), so two results processed at the same moment can't both open an incident.

For now, "send an alert" just writes a log line. In doc 14 it becomes an `alerts.incident_changed` message to the notifier service, sent after the commit (doc 11).

## Endpoints
| Method | Path | Notes |
|---|---|---|
| GET | `/api/v1/incidents?open=true` | your incidents, newest first |
| GET | `/api/v1/monitors/{id}/incidents` | one monitor's history |

`IncidentOut` includes a computed `duration_seconds`, which is null while the incident is open.

## Tasks
- [ ] The `Incident` model in core and its migration, including the partial unique index
- [ ] Worker: `pulsecheck_worker/incidents.py` with `process_check_result(monitor, result)`
- [ ] Worker: call it from `run_check`
- [ ] API: the endpoints

## Tests (sequence tests, the fun part)
With `failure_threshold = 3`:
- [ ] fail, fail → no incident, status not DOWN
- [ ] fail ×3 → one incident, status DOWN
- [ ] fail ×5 → still exactly one incident
- [ ] fail ×3, then ok → incident resolved, status UP, correct duration (use time-machine)
- [ ] a brand-new monitor (status UNKNOWN) that fails 3 times → incident opened

## Done when
- `make chaos-down`, wait about 3 minutes → an open incident; `make chaos-up` → it resolves

That's the Phase 3 demo.
