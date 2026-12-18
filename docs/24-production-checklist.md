# 24 — Production checklist

[← Roadmap](README.md)

**Goal:** the unglamorous work that makes it a real production app. Tick these off over time.

## Data
- [ ] RDS automated backups are on (7 days). **Restore one** to a test instance, to prove restores work.
- [ ] The data retention job is running (doc 12)

## Security
- [ ] No SSH port open anywhere; access only through Session Manager
- [ ] Every secret is in SSM Parameter Store. None in git, Terraform files, Jenkins or Docker images.
- [ ] The SSRF tests pass (doc 09), and webhook URLs are checked too
- [ ] Rate limits are on (doc 16)
- [ ] `/metrics`, Flower and the RabbitMQ UI are never public
- [ ] Images are scanned with Trivy (a Jenkins stage or a GitHub Action)
- [ ] Dependabot pull requests are reviewed every week
- [ ] The root account has MFA and is never used

## Reliability
- [ ] CloudWatch alarms for: instance status check failed, CPU over 80%, disk over 80% (needs the CloudWatch agent), RDS free storage low
- [ ] Sentry alerts reach your email or Discord
- [ ] PulseCheck monitors itself: dev's PulseCheck watches prod's `/readyz`, and prod's watches dev's
- [ ] Load test with Locust (`uv add --dev locust`): how many monitors can one worker handle?

## Costs
- [ ] The budget alert is set (doc 20)
- [ ] CloudWatch log groups have a retention period
- [ ] Unused resources are stopped or destroyed

## Runbook
Write a short `docs/runbook.md` covering:
- [ ] how to release (merge the release PR) and how to roll back (the `pulsecheck-rollback` job, doc 23)
- [ ] how to restore the database
- [ ] how to rotate a secret (rotating `JWT_SECRET` logs everyone out)
- [ ] where to look when alerts stop arriving: queue lengths in RabbitMQ, workers down, SES still in sandbox?

## Stretch goals
- Make the notifier a true microservice with its own database (see the end of [doc 14](14-alerts.md))
- Have Jenkins build only the services that changed (doc 23)
- A custom VPC with private subnets
- Move from EC2 + Compose to ECS Fargate
- Amazon SQS instead of RabbitMQ (Celery supports it)
- OpenTelemetry traces in Grafana Cloud
- Refresh tokens, email verification, password reset
- Choosing alert channels per monitor, maintenance windows, SSL certificate expiry checks
