# 17 — CSV export (async job + S3)

[← Roadmap](README.md) · [Next: 18 — Observability →](18-observability.md)

**Goal:** learn the "long job" pattern. The API answers right away, a worker does the heavy work, and the client checks back for the result.

## Flow
```
POST /api/v1/exports       → 202 Accepted  {"id": "...", "status": "pending"}
   (a worker builds the CSV and uploads it to S3)
GET  /api/v1/exports/{id}  → {"status": "done", "download_url": "https://...s3...?X-Amz-..."}
```

## Table: `export_jobs`
| Column | Type | Notes |
|---|---|---|
| id | UUID, PK | random, so IDs can't be guessed |
| user_id | FK → users.id | cascade |
| monitor_id | FK → monitors.id, nullable | null means all of the user's monitors |
| date_from, date_to | timestamptz | at most 90 days apart |
| status | enum: pending, running, done, failed | |
| s3_key | varchar, nullable | |
| error | varchar(500), nullable | |
| created_at, finished_at | timestamptz | `finished_at` is nullable |

## Storage interface
Hide S3 behind a small interface so tests and local dev don't need AWS:
```python
class Storage(Protocol):
    def upload(self, key: str, data: bytes, content_type: str) -> None: ...
    def download_url(self, key: str, expires_seconds: int = 900) -> str: ...
```
- `S3Storage` uses boto3 and `generate_presigned_url`. Use it with a dev bucket and in prod.
- `LocalStorage` (optional) writes to `./exports/` for offline development.

Put the interface and both implementations in core (`pulsecheck_core/storage.py`): the worker uploads files and the API creates download links. Pick the implementation from a setting: `STORAGE_BACKEND=s3|local`.

## Tasks
- [ ] Add dependencies: `uv add --package pulsecheck-core boto3` and `uv add --dev "moto[s3]"`
- [ ] The `ExportJob` model in core, plus its migration; add `exports.build` to `queues.py`
- [ ] API: `POST /api/v1/exports` (saves the job, then sends `exports.build`), `GET /api/v1/exports/{id}`, `GET /api/v1/exports`
- [ ] Worker: the `exports.build` task: set status `running` → query `check_results` → write the CSV with the `csv` module → upload to `exports/{user_id}/{job_id}.csv` → set status `done`
- [ ] On any error: status `failed`, plus the error message
- [ ] You need an AWS account from here on. If you don't have one yet, do the "Before you start" list in [doc 20](20-aws-infrastructure.md) now, and log in with `aws sso login` so boto3 can use your credentials.
- [ ] Create a dev S3 bucket by hand for now (Terraform takes over in doc 20), with a lifecycle rule that deletes `exports/` files after 7 days
- [ ] Limit each user to 5 exports per hour (reuse doc 16)

## Tests
- [ ] POST returns 202 and a `pending` job
- [ ] With moto, run the task function directly → the file exists in the fake bucket, the status is `done`, and a URL is generated
- [ ] user B can't see user A's export → 404

## Done when
- Requesting an export in Swagger and then polling it gives you a link that downloads a real CSV

That's the end of Phase 4.
