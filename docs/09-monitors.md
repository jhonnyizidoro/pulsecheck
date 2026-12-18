# 09 — Monitors (CRUD)

[← Roadmap](README.md) · [Next: 10 — Chaos target →](10-chaos-target.md)

**Goal:** users can create, list, update and delete the URLs they want watched.

## Table: `monitors`
| Column | Type | Notes |
|---|---|---|
| id | int, PK | |
| user_id | FK → users.id | cascade, indexed |
| name | varchar(100) | |
| url | varchar(2048) | full URL, http or https only |
| method | enum: GET, HEAD | default GET |
| interval_seconds | int | min 30, default 60 |
| timeout_seconds | int | default 10, must be less than the interval |
| expected_status | int | default 200 |
| failure_threshold | int | failures in a row before an incident opens, default 3 |
| is_active | bool | paused monitors aren't checked |
| is_public | bool | shown on the status page (doc 15) |
| status | enum: unknown, up, down | current state, default unknown |
| consecutive_failures | int | default 0 |
| next_check_at | timestamptz, indexed | when the scheduler should check it next |
| last_checked_at | timestamptz, nullable | |
| created_at, updated_at | timestamptz | |

```python
class MonitorStatus(StrEnum):
    UNKNOWN = "unknown"
    UP = "up"
    DOWN = "down"


class Monitor(TimestampMixin, Base):
    __tablename__ = "monitors"

    id: Mapped[int] = mapped_column(primary_key=True)
    user_id: Mapped[int] = mapped_column(ForeignKey("users.id", ondelete="CASCADE"), index=True)
    url: Mapped[str] = mapped_column(String(2048))
    status: Mapped[MonitorStatus] = mapped_column(default=MonitorStatus.UNKNOWN)
    next_check_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), index=True)
    # ... the rest of the columns from the table above
```

## Schemas
- `MonitorCreate`: name, url (`HttpUrl`), method, interval_seconds (`Field(ge=30)`), timeout_seconds, expected_status, failure_threshold, is_public
- `MonitorUpdate`: the same fields, all optional (for PATCH)
- `MonitorOut`: everything, including `status` and `last_checked_at`

## Endpoints (JWT or API key)
| Method | Path | Notes |
|---|---|---|
| POST | `/api/v1/monitors` | create; sets `next_check_at = now` |
| GET | `/api/v1/monitors` | list, e.g. `?status=down&limit=20&offset=0` |
| GET | `/api/v1/monitors/{id}` | 404 if it isn't yours |
| PATCH | `/api/v1/monitors/{id}` | |
| DELETE | `/api/v1/monitors/{id}` | 204 |
| POST | `/api/v1/monitors/{id}/pause` and `/resume` | toggle `is_active` |

## Security: block internal URLs (SSRF)
Users type in URLs that **your server** will call. Reject any URL whose host resolves to a non-public IP, such as `localhost`, `10.x`, `192.168.x` or `169.254.169.254` (the AWS address that hands out the server's credentials).

```python
def resolves_to_public_ip(host: str) -> bool:
    infos = socket.getaddrinfo(host, None)
    return all(ipaddress.ip_address(info[4][0]).is_global for info in infos)
```
- `getaddrinfo` blocks, so call it with `await asyncio.to_thread(...)` inside async endpoints.
- Check on create and update, **and again in the worker** right before each check, because DNS answers can change.
- Add a setting `ALLOWED_INTERNAL_HOSTS` (empty in prod) so dev and tests can reach the chaos target (doc 10).

## Tasks
- [ ] The `Monitor` model in core, plus its migration
- [ ] Schemas with validation (api service)
- [ ] `pulsecheck_api/monitors.py`, with **every** query filtered by `user_id`
- [ ] The SSRF check in core (`pulsecheck_core/url_safety.py`), because the worker runs it again before every check
- [ ] Limit each user to 20 monitors (return 403 with a clear message)

## Tests
- [ ] the create, read, update and delete happy paths
- [ ] `interval_seconds=10` → 422
- [ ] `http://localhost` and `http://169.254.169.254` → 422
- [ ] **user A can't read, update or delete user B's monitor → 404** (the most important test in this doc)
- [ ] pagination and the status filter

## Done when
- You can manage monitors from Swagger, and the ownership tests pass
