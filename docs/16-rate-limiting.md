# 16 — Rate limiting

[← Roadmap](README.md) · [Next: 17 — CSV export →](17-csv-export.md)

**Goal:** stop abuse, such as password guessing or scripts hammering the API.

## Approach: a fixed-window counter in Redis
For each caller and each minute, count requests in a Redis key, and reject requests once the count goes over the limit.

```python
async def hit(redis: Redis, key: str, limit: int, window: int = 60) -> None:
    bucket = f"rl:{key}:{int(time.time() // window)}"
    count = await redis.incr(bucket)
    if count == 1:
        await redis.expire(bucket, window)
    if count > limit:
        raise HTTPException(429, "Too many requests", headers={"Retry-After": str(window)})
```

## Limits
| What | Key | Limit |
|---|---|---|
| login | client IP | 5 per minute |
| register | client IP | 3 per minute |
| authenticated API calls | user id | 120 per minute |
| status page | client IP | 60 per minute |

Keep the numbers in settings so tests and prod can change them.

## Tasks
- [ ] `pulsecheck_api/rate_limit.py` with `hit()`
- [ ] FastAPI dependencies that call `hit()` with the right key for each route
- [ ] Behind Caddy (doc 21), the client's real IP arrives in `X-Forwarded-For`. Run Uvicorn with `--proxy-headers` and with `--forwarded-allow-ips` set to Caddy, so you count the real client and not Caddy.

## Tests
- [ ] the 6th login attempt within a minute → 429 with a `Retry-After` header
- [ ] in the next minute (time-machine) → allowed again
- [ ] user A hitting the limit doesn't affect user B

## Done when
- After 5 bad login attempts in Swagger, the 6th gets a 429

The `slowapi` library does this for you. Writing it yourself first teaches you how it works.
