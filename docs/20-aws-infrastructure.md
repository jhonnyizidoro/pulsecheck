# 20 — AWS infrastructure (Terraform)

[← Roadmap](README.md) · [Next: 21 — First deploy, domain & HTTPS →](21-first-deploy-domain-https.md)

**Goal:** every AWS resource is described as code, so dev and prod are built the same way and can be rebuilt at any time.

## Before you start
- [ ] Create the AWS account and turn on MFA for the root user. Never use root for daily work: create an admin user through IAM Identity Center.
- [ ] **Create an AWS Budgets alert first** (e.g. $20/month)
- [ ] Install Terraform and the AWS CLI, then log in with `aws sso login`
- [ ] Buy a domain (in Route 53 or at any registrar). SES needs it in this doc, and doc 21 points it at your servers.

## Layout
```
infra/
├── bootstrap/        # S3 bucket that holds the Terraform state (run once)
├── modules/
│   └── app_server/   # EC2 + security group + IAM role + Elastic IP
└── envs/
    ├── shared/       # ECR repos, deploy bucket, SES, Jenkins server (doc 22)
    ├── dev/          # app_server + exports bucket + SSM params
    └── prod/         # app_server + exports bucket + RDS + SSM params
```
Store the state in an S3 backend with `use_lockfile = true` (recent Terraform versions don't need a DynamoDB table for locking).

## Resources
| Resource | Where | Notes |
|---|---|---|
| Default VPC | all | fine to start with; a custom VPC with private subnets is a stretch goal |
| ECR repos, one per service: `pulsecheck-api`, `-worker`, `-scheduler`, `-notifier`, `-status-page`, `-chaos` | shared | immutable tags. Two lifecycle rules: (1) images with a tag starting with `v` (releases) are kept, e.g. "expire only beyond 1,000"; (2) any other image beyond the last 20 expires. An image matched by rule 1 can't be expired by rule 2, so every release stays available for rollbacks (doc 23). Create the repos with a `for_each` over the service list. |
| S3 deploy bucket | shared | Jenkins uploads the `deploy/` folder here (doc 23) |
| SES domain identity | shared | starts in sandbox mode (only verified recipients). Verify the domain by adding the DKIM records SES gives you to your DNS. |
| EC2 instance | dev, prod | t3.small (2 GB), Amazon Linux 2023, 20 GB gp3 disk, tags `Env=dev` or `Env=prod` and `Project=pulsecheck` |
| `user_data` script | dev, prod | install Docker and the compose plugin, create `/opt/pulsecheck` |
| Security group | dev, prod | inbound 80 and 443 from anywhere; **no port 22** |
| Elastic IP | dev, prod | a stable IP for DNS. It's billed even while the instance is stopped. |
| IAM instance role | dev, prod | ECR pull; `AmazonSSMManagedInstanceCore` (Session Manager + Run Command); read its own SSM params; read/write its exports bucket; read the deploy bucket; CloudWatch Logs |
| S3 exports bucket | dev, prod | block all public access; lifecycle rule deleting `exports/` after 7 days |
| SSM parameters | dev, prod | `/pulsecheck/<env>/DATABASE_URL`, `JWT_SECRET`, `SENTRY_DSN`, `SMTP_USER`, `SMTP_PASSWORD` (SES SMTP credentials, doc 14), … as SecureString |
| CloudWatch log group | dev, prod | `/pulsecheck/<env>`, keep logs 14–30 days |
| RDS PostgreSQL | prod | db.t4g.micro, not publicly accessible, security group allows 5432 only from the prod app's security group, 7 days of automated backups |

## Secrets
Anything in your Terraform files ends up in git and in the state file. So:
- let Terraform create each SSM parameter with a placeholder value and `lifecycle { ignore_changes = [value] }`
- set the real values with the CLI: `aws ssm put-parameter --type SecureString --overwrite ...`

## Tasks
- [ ] `bootstrap`: the state bucket, with versioning on
- [ ] `envs/shared`: ECR repos, deploy bucket, SES identity
- [ ] `modules/app_server`
- [ ] `envs/dev` → `terraform apply`. Then open a shell with `aws ssm start-session --target <instance-id>` and run `docker --version`.
- [ ] `envs/prod`, including RDS. Create it only when you're ready, because it costs money while it runs.
- [ ] Set the secret values with the CLI

## Cost notes
New accounts get credits instead of the old 12-month free tier; check the AWS Free Tier page for the current terms. The main costs are EC2 instances, RDS and public IPv4 addresses (each one is billed by the hour). Stop or `terraform destroy` whatever you aren't using.

## Done when
- `terraform plan` shows no changes for dev
- You can open a shell on the dev instance through Session Manager, with no SSH key
