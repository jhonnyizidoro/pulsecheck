# 08 — API keys

[← Roadmap](README.md) · [Next: 09 — Monitors →](09-monitors.md)

**Goal:** scripts, such as a deploy pipeline, can call the API **as a user** without using that user's password.

## Table: `api_keys`
| Column | Type | Notes |
|---|---|---|
| id | int, PK | |
| user_id | FK → users.id | on delete cascade, indexed |
| name | varchar(100) | e.g. "deploy pipeline" |
| prefix | varchar(12), unique | the first characters of the key, shown in lists so users can recognize it |
| key_hash | varchar | SHA-256 of the full key |
| last_used_at | timestamptz, nullable | |
| revoked_at | timestamptz, nullable | null means the key is active |
| created_at | timestamptz | |

```python
class ApiKey(Base):
    __tablename__ = "api_keys"

    id: Mapped[int] = mapped_column(primary_key=True)
    user_id: Mapped[int] = mapped_column(ForeignKey("users.id", ondelete="CASCADE"), index=True)
    prefix: Mapped[str] = mapped_column(String(12), unique=True)
    key_hash: Mapped[str]
    # ... name, last_used_at, revoked_at, created_at
```

## How the keys work
- Generate a key with `"pc_" + secrets.token_urlsafe(32)`.
- Show the full key **once**, in the create response. Store only its hash and prefix.
- SHA-256 is fine here, unlike for passwords: the key is long and random, so nobody can guess it.
- On each request: find the row by prefix, then compare hashes with `hmac.compare_digest`.

## Endpoints (all require a JWT)
| Method | Path | Notes |
|---|---|---|
| POST | `/api/v1/api-keys` | body: `name`. Returns the full key, once. |
| GET | `/api/v1/api-keys` | list with prefix, name and last_used_at. Never the key itself. |
| DELETE | `/api/v1/api-keys/{id}` | sets `revoked_at` |

## Tasks
- [ ] The `ApiKey` model in core, plus its migration
- [ ] `pulsecheck_api/api_keys.py` with `create_key` and `verify_key`
- [ ] Update `get_current_user` to accept **either** `Authorization: Bearer <jwt>` **or** `X-API-Key: <key>`
- [ ] Update `last_used_at` when a key is used (only when it's older than a minute, to avoid a database write on every request)
- [ ] Limit each user to 10 active keys

## Tests
- [ ] create → the key is returned once, and the list doesn't include it
- [ ] calling `/auth/me` with `X-API-Key` works
- [ ] a revoked key → 401
- [ ] user A can't revoke user B's key → 404

## Done when
- `curl -H "X-API-Key: pc_..." localhost:8000/api/v1/auth/me` returns your user
