# 15 — Public status page

[← Roadmap](README.md) · [Next: 16 — Rate limiting →](16-rate-limiting.md)

**Goal:** a public page for each user that shows their public monitors and updates live, without a refresh.

## How it's split
- The **status-page** service (`services/status-page/`) is the UI: one static `index.html` with its CSS and JavaScript inline. It isn't Python, and it has no server logic.
- The **api** service provides the data: a JSON endpoint and a live stream of updates.
- The browser loads the page, reads the username from the URL (`/status/maria`), then calls the API.

## Data model changes
None. It uses `users.username` (doc 07) and `monitors.is_public` (doc 09).

## API endpoints (no auth, because the page is public)
| Method | Path | Notes |
|---|---|---|
| GET | `/api/v1/status-pages/{username}` | the user's public monitors as JSON: status, last check, 24h uptime % |
| GET | `/api/v1/status-pages/{username}/events` | a Server-Sent Events stream of status changes |

## The pieces
- **Page** (`index.html`): fetch the JSON and draw a list of monitors, each with a green or red dot, the last check time and the uptime %. Then open an `EventSource` to `/events` and update the matching row when a message arrives.
- **Cache:** every visitor sees the same data, so cache the JSON in Redis under `status:{username}` with a 30-second TTL. Delete the key whenever a monitor's status changes.
- **Live updates:** when the incident logic (doc 13) changes a status, the worker publishes a small JSON message to the Redis channel `status:{username}`. The SSE endpoint subscribes to that channel and forwards each message to the browser.

```
worker --PUBLISH--> Redis channel --SUBSCRIBE--> api SSE endpoint --> browser
```

## Running it in dev: nginx and CORS
Serve the page with the same web server prod uses: an `nginx:alpine` container in `compose.yaml`. The folder is mounted, so your edits show up on a browser reload.

```yaml
# compose.yaml
status-page:
  image: nginx:alpine
  ports: ["5500:80"]
  volumes:
    - ./services/status-page:/usr/share/nginx/html:ro
    - ./services/status-page/nginx.conf:/etc/nginx/conf.d/default.conf:ro
```
```nginx
# services/status-page/nginx.conf: every /status/... path gets index.html
server {
  listen 80;
  root /usr/share/nginx/html;
  location /status/ { try_files /index.html =404; }
}
```
`make up` now starts it too. Open http://localhost:5500/status/maria.

The page is on port 5500 and the API on port 8000. The browser blocks calls from one origin (`localhost:5500`) to another (`localhost:8000`) unless the API allows it. That rule is **CORS**:
- add FastAPI's `CORSMiddleware`, with allowed origins coming from a `CORS_ORIGINS` setting (`http://localhost:5500` in dev)
- in prod, Caddy serves the page and the API on the same domain (doc 21), so `CORS_ORIGINS` can stay empty

The page also needs the API's address: `http://localhost:8000` in dev, and the same domain (an empty prefix) in prod.

## Tasks
- [ ] Add the dependency: `uv add --package pulsecheck-api sse-starlette` (`redis` is already in core since doc 03)
- [ ] `pulsecheck_core/redis.py` with an async Redis client (for the API) and a sync one (for the worker)
- [ ] The JSON endpoint, with caching
- [ ] The SSE endpoint, using `EventSourceResponse` from sse-starlette
- [ ] Publish a message from the worker when a status changes
- [ ] Uptime % over 24 hours: `count(ok) / count(*)` from `check_results`
- [ ] `index.html`. Keep it plain, with a little CSS.
- [ ] `nginx.conf`, plus the `status-page` service in `compose.yaml`
- [ ] CORS settings

## Tests (api service)
- [ ] private monitors never appear
- [ ] an unknown username → 404
- [ ] the second request is served from the cache (check that the Redis key exists, or that the database wasn't queried again)

## Done when
- With the status page open in your browser, `make chaos-down` turns the dot red without a reload
