# 14 — Alerts (notifier service)

[← Roadmap](README.md) · [Next: 15 — Status page →](15-status-page.md)

**Goal:** when an incident opens or resolves, the `notifier` service tells the user on Discord, by email or through a signed webhook. It delivers reliably, with retries, and never sends the same alert twice.

## Who does what
| Service | Part |
|---|---|
| worker | when an incident opens or resolves, sends `alerts.incident_changed(incident_id, event)` |
| notifier | creates the delivery rows, sends the messages, retries |
| api | lets users manage their alert channels; sends `alerts.send_test` |

## Table: `alert_channels` (model in core)
| Column | Type | Notes |
|---|---|---|
| id | int, PK | |
| user_id | FK → users.id | cascade |
| type | enum: discord, email, webhook | |
| target | varchar(2048) | a Discord webhook URL, an email address, or the user's own webhook URL |
| secret | varchar, nullable | webhook signing secret. We generate it and show it once when the channel is created. |
| is_active | bool | |
| created_at | timestamptz | |

To keep it simple, every active channel of a user gets every alert. Choosing channels per monitor is a stretch goal.

## Table: `notifications` (model in core)
One row per (incident, channel, event). It's your delivery log **and** your protection against double alerts.

| Column | Type | Notes |
|---|---|---|
| id | int, PK | |
| incident_id | FK → incidents.id | cascade |
| channel_id | FK → alert_channels.id | cascade |
| event | enum: opened, resolved | |
| status | enum: pending, sent, failed | |
| attempts | int | default 0 |
| last_error | varchar(500), nullable | |
| sent_at | timestamptz, nullable | |
| created_at | timestamptz | |

Add a **unique constraint on `(incident_id, channel_id, event)`**. Inserting the same alert twice then fails, so each alert is sent at most once.

## Flow
1. The worker's incident logic (doc 13) commits, **then** sends `alerts.incident_changed(incident_id, event)`.
2. The notifier inserts one `notifications` row per active channel of that user, with status `pending`, skipping rows that already exist. Then it sends one `alerts.deliver(notification_id)` per row.
3. `alerts.deliver` loads the row. If it's already `sent`, it stops (this is idempotency). Otherwise it picks the sender for the channel type, sends, and marks the row `sent`.
4. On an error it retries with growing delays. After the last retry it marks the row `failed`.

```python
@celery_app.task(name=DELIVER, bind=True, max_retries=5)
def deliver(self, notification_id: int) -> None:
    try:
        with SessionLocal() as session:
            send_one(session, notification_id)  # plain function: tests pass their own session
    except (httpx.HTTPError, smtplib.SMTPException) as exc:
        if self.request.retries >= self.max_retries:
            mark_failed(notification_id, exc)
            return
        raise self.retry(exc=exc, countdown=10 * 2 ** self.request.retries)  # 10s, 20s, 40s...
```

## Senders (notifier service)
A small interface, with one class per channel type:
```python
class Sender(Protocol):
    def send(self, channel: AlertChannel, message: AlertMessage) -> None: ...
```
- **DiscordSender**: POST `{"content": "..."}` to the Discord webhook URL.
- **EmailSender**: SMTP. In dev that's Mailpit, in prod Amazon SES's SMTP endpoint. Same code, different settings. SES needs its own SMTP username and password (create them in the SES console and store them in SSM, doc 20); the server's IAM role doesn't work for SMTP. So add `SMTP_USER` and `SMTP_PASSWORD` settings (empty in dev), and use port 587 with STARTTLS in prod.
- **WebhookSender**: POST JSON to the user's URL with a signature header:
```python
body = json.dumps(payload).encode()
signature = hmac.new(channel.secret.encode(), body, hashlib.sha256).hexdigest()
headers = {"X-PulseCheck-Signature": f"sha256={signature}"}
```
The receiver recomputes the signature to prove the request really came from you. Run webhook URLs through the SSRF check too (`pulsecheck_core/url_safety.py`).

## API endpoints (api service)
| Method | Path | Notes |
|---|---|---|
| POST | `/api/v1/alert-channels` | create; validate `target` according to `type` |
| GET | `/api/v1/alert-channels` | list |
| DELETE | `/api/v1/alert-channels/{id}` | |
| POST | `/api/v1/alert-channels/{id}/test` | sends `alerts.send_test` to the notifier |
| GET | `/api/v1/incidents/{id}/notifications` | delivery log for one incident |

## Tasks
- [ ] Add dependencies: `uv add --package pulsecheck-notifier httpx` (SMTP comes from Python's standard library)
- [ ] Both models in core, plus their migrations; add the 3 `alerts.*` task names to `queues.py`
- [ ] Notifier: the senders and the 3 tasks
- [ ] Worker: send `alerts.incident_changed` from the incident logic
- [ ] API: the channel endpoints
- [ ] Add a `make notifier` shortcut: `uv run celery -A pulsecheck_notifier.tasks:celery_app worker -Q alerts -l info`
- [ ] Create a free Discord server and a webhook in it, for yourself

## Tests (notifier service)
- [ ] an incident with 2 active channels → 2 notification rows
- [ ] each sender makes the right HTTP call (respx) or sends the right email
- [ ] processing the same notification twice sends it only once
- [ ] the webhook signature matches a known value
- [ ] (integration, optional) the email shows up in Mailpit

## Done when
- `make chaos-down` → a message in your Discord and an email in Mailpit; `make chaos-up` → a "resolved" message
- Stopping only the notifier during an outage, then starting it again, still delivers the alerts. The messages wait in the `alerts` queue.

## Stretch: make notifier a true microservice
Give the notifier **its own database** (or its own Postgres schema) that owns `alert_channels` and `notifications`. The API no longer touches those tables; channel management moves to a small HTTP API on the notifier, which validates the same JWTs. The worker publishes "incident changed" **events** to a RabbitMQ exchange instead of calling a task by name. This teaches how real microservices own their data and talk through events.
