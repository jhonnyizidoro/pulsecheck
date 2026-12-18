# 21 — First deploy, domain & HTTPS

[← Roadmap](README.md) · [Next: 22 — Jenkins setup →](22-jenkins-setup.md)

**Goal:** deploy by hand once, so you understand every step before Jenkins automates it.

## Domain
- [ ] For the domain you bought in doc 20, create DNS A records: `dev.yourdomain.com` → the dev Elastic IP, and `yourdomain.com` (or `app.yourdomain.com`) → the prod Elastic IP

## Caddy
Caddy sits in front of the API. It gets HTTPS certificates from Let's Encrypt automatically and forwards traffic to the API.

Guidance for `deploy/Caddyfile`:
- one site block, with the domain coming from an env var (`{$DOMAIN}`) so dev and prod share the same file
- route by path, so the page and the API share one domain (no CORS needed):
  - `/api/*`, `/docs`, `/openapi.json`, `/healthz`, `/readyz` → `reverse_proxy api:8000`
  - `/status/*` → `reverse_proxy status-page:80`
- respond 404 to `/metrics`, to keep it private
- the `caddy_data` volume **must** persist. It stores the certificates, and losing it means requesting new ones and running into Let's Encrypt's rate limits.

## `deploy/deploy.sh` guidance (runs on the server)
Before running it, the caller (you now, Jenkins later) downloads the latest `deploy/` folder to the server: `aws s3 cp s3://<deploy-bucket>/<env>/ /opt/pulsecheck/ --recursive`.

The script takes the environment, the image tag (a SHA, or a version like `v1.2.0`) and an optional `--skip-migrations`, used by rollbacks (doc 23): `deploy.sh dev a1b2c3d`. It then does these steps, in order:
1. `cd /opt/pulsecheck`
2. Build `.env` from SSM: `aws ssm get-parameters-by-path --path /pulsecheck/<env> --with-decryption`, written out as `KEY=value` lines
3. Log in to ECR: `aws ecr get-login-password | docker login --username AWS --password-stdin <registry>`
4. `export IMAGE_TAG=$2`
5. `docker compose -f compose.prod.yml pull`
6. Run the migrations, unless `--skip-migrations` was passed: `docker compose -f compose.prod.yml run --rm api alembic upgrade head`
7. `docker compose -f compose.prod.yml up -d`
8. `docker image prune -f`

On dev, add `--profile local-db --profile chaos` to the compose commands, and set `ALLOWED_INTERNAL_HOSTS=chaos`.

## First manual deploy
- [ ] From your machine, build all six service images and push them to ECR, all tagged with the same short git SHA. Build with `docker build --platform linux/amd64`: an Apple Silicon Mac builds arm64 by default, and the t3 servers are x86 (`exec format error`).
- [ ] Upload the `deploy/` folder to `s3://<deploy-bucket>/dev/`
- [ ] Open a Session Manager shell on the dev instance, download the folder and run `bash deploy.sh dev <sha>`
- [ ] Open `https://dev.yourdomain.com/readyz`
- [ ] Repeat for prod (its SSM params point at the RDS database, and there's no `local-db` profile)

## Done when
- Both environments answer over HTTPS with a valid certificate
- You've written down every manual step. Jenkins will do exactly these.
