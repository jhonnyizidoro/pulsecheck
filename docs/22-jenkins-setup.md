# 22 — Jenkins setup

[← Roadmap](README.md) · [Next: 23 — Jenkins deploy pipeline →](23-jenkins-deploy-pipeline.md)

**Goal:** a Jenkins server that can build images, push them to ECR and deploy them, without any long-lived AWS keys.

## Where to run it
| Option | Pros | Cons |
|---|---|---|
| **A. A small EC2 "ci" instance (recommended)** | realistic; uses an IAM role, so no AWS keys; GitHub webhooks work | one more instance to pay for (t3.medium is comfortable, t3.small works for small builds) |
| B. Docker on your laptop | free | GitHub can't reach it, so no webhooks (use "Poll SCM"); needs AWS keys on your machine |

For option A, add the instance to Terraform in `infra/envs/shared`, following the same pattern as the app servers. Its IAM role needs:
- ECR push to the `pulsecheck-*` repos (one per service), plus `ecr:BatchGetImage`, which adding version tags needs (doc 23)
- `s3:PutObject` on the deploy bucket
- `ssm:SendCommand` and `ssm:ListCommandInvocations`, limited to the app instances (by tag)

## Install
- Run the official image `jenkins/jenkins:lts-jdk21` in Docker, with a volume for `/var/jenkins_home`.
- Jenkins has to run `docker build`. The simple way is to mount the host's Docker socket and add the Docker CLI and AWS CLI to a small custom Jenkins image. Note that mounting the socket gives Jenkins root-level access to the host: acceptable for a personal CI server, not for a shared one. A separate build agent is the cleaner option (stretch goal).
- Put Jenkins behind Caddy with HTTPS at `ci.yourdomain.com`.
- Security group: open 443, since GitHub webhooks need it (you can limit it to your IP plus GitHub's webhook IP ranges). Also open 80 to everyone, so Let's Encrypt can issue and renew the certificate.

## Plugins
- **Pipeline** (included in the suggested plugins)
- **Git** and **GitHub Branch Source** (multibranch pipelines, webhooks)
- **Docker Pipeline**
- **Basic Branch Build Strategies** (lets tag pushes trigger builds, which doc 23 needs)
- **Configuration as Code** (JCasC): stretch goal, to keep Jenkins' configuration in git

## Configure
- [ ] Finish the setup wizard, create an admin user and turn off sign-ups
- [ ] Add a GitHub credential: a fine-grained token with read-only access to the repo, or a GitHub App
- [ ] Create a **Multibranch Pipeline** job for your repo, with discovery of branches **and tags**, and a build strategy that builds tags
- [ ] In the GitHub repo, go to Settings → Webhooks and add `https://ci.yourdomain.com/github-webhook/`
- [ ] Store no AWS credentials in Jenkins. Access comes from the instance's IAM role.
- [ ] Back up `/var/jenkins_home` (a scheduled EBS snapshot, or a nightly tar to S3)

## Done when
- Pushing to any branch triggers a Jenkins build. A placeholder `Jenkinsfile` that only runs `echo 'hello'` is enough.
- Running `aws sts get-caller-identity` inside a pipeline shows the CI instance's role
