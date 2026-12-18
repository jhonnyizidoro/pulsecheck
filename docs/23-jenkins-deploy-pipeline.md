# 23 — Jenkins deploy pipeline

[← Roadmap](README.md) · [Next: 24 — Production checklist →](24-production-checklist.md)

**Goal:** a merge to `main` is deployed to dev automatically. A release tag like `v1.2.0` (created when you merge the release PR, doc 06), plus one approval click, deploys the same images to prod. Rolling back to any older version takes one Jenkins build.

## Principle: build once, deploy many times
Each commit's images are built **once** and tagged with the git SHA. A release adds a second tag, the version, to those same images. Prod runs the exact images that already ran on dev. They're never rebuilt.

## Pipeline flow
```
main branch:     Build all images → Push to ECR → Deploy dev → Smoke test dev
v* tag:          Add the version tag to the SHA images → Approve (manual) → Deploy prod → Smoke test prod
other branches:  nothing (GitHub Actions already tested them)
```

## Several services, one tag
Build **every** service on every merge, and tag them all with the same SHA. This keeps deploys simple: one `IMAGE_TAG` for the whole compose file. Docker's layer cache makes the unchanged services build in seconds.

"Build only what changed" is a stretch goal. It's harder than it sounds: each service then needs its own tag in the compose file, and any change in `packages/core` means rebuilding every Python service anyway.

## Jenkinsfile skeleton
```groovy
def SERVICES = ['api', 'worker', 'scheduler', 'notifier', 'status-page', 'chaos']

pipeline {
  agent any
  environment {
    REGISTRY = '<account>.dkr.ecr.<region>.amazonaws.com'
  }
  stages {
    stage('Prepare') {
      steps {
        script { env.IMAGE_TAG = sh(script: 'git rev-parse --short=7 HEAD', returnStdout: true).trim() }
      }
    }
    stage('Build & push') {
      when { branch 'main' }
      steps {
        script {
          // ECR login first, then:
          SERVICES.each { svc ->
            sh "docker build -f services/${svc}/Dockerfile -t ${REGISTRY}/pulsecheck-${svc}:${IMAGE_TAG} ."
            sh "docker push ${REGISTRY}/pulsecheck-${svc}:${IMAGE_TAG}"
          }
        }
      }
    }
    stage('Deploy dev') {
      when { branch 'main' }
      steps { /* upload deploy/ to S3, run deploy.sh dev ${IMAGE_TAG} on Env=dev via SSM, smoke test */ }
    }
    stage('Tag release') {
      when { tag 'v*' }
      steps { /* for each service, add the TAG_NAME tag to the IMAGE_TAG image (see below) */ }
    }
    stage('Approve prod') {
      when { tag 'v*' }
      steps { input message: "Deploy ${env.TAG_NAME} to prod?" }
    }
    stage('Deploy prod') {
      when { tag 'v*' }
      steps { /* same as dev, with deploy.sh prod ${TAG_NAME}, targeting Env=prod */ }
    }
  }
  post {
    failure { /* notify yourself, e.g. with a Discord webhook */ }
  }
}
```
Stretch: build the images in a `parallel` block to speed things up.

## Adding the version tag (no rebuild)
ECR can give an existing image a second tag without pulling or rebuilding it:
```bash
MANIFEST=$(aws ecr batch-get-image --repository-name pulsecheck-api \
  --image-ids imageTag=$IMAGE_TAG --query 'images[0].imageManifest' --output text)
aws ecr put-image --repository-name pulsecheck-api --image-tag $TAG_NAME --image-manifest "$MANIFEST"
```
- Run it for each of the six repos.
- If a SHA image is missing, fail the build: that commit was never built on `main`.
- If the image already has the version tag (you re-ran the build), skip it. Tags are immutable, so ECR refuses to add the same tag twice.

## Deploy step guidance
1. Upload `deploy/` to `s3://<deploy-bucket>/<env>/`
2. Run the deploy remotely with SSM Run Command (for prod: `Values=prod`, the `prod/` folder and `deploy.sh prod ${TAG_NAME}`):
```bash
aws ssm send-command \
  --document-name AWS-RunShellScript \
  --targets "Key=tag:Env,Values=dev" \
  --parameters "commands=['aws s3 cp s3://<deploy-bucket>/dev/ /opt/pulsecheck/ --recursive', 'bash /opt/pulsecheck/deploy.sh dev ${IMAGE_TAG}']"
```
3. Poll `aws ssm list-command-invocations --command-id <id> --details` until the command finishes, and fail the build on anything other than `Success`
4. Smoke test: `curl -fsS https://dev.yourdomain.com/readyz`, plus `curl -fsS https://dev.yourdomain.com/status/<your-username>` for the status page, with a few retries

## Releasing to prod
Merge the release PR that release-please keeps open (doc 06). That creates the tag, Jenkins adds the version to the images, you click **Proceed** on the approval step, and prod is updated.

For your first real release, set `"release-as": "1.0.0"` in `release-please-config.json`, so the release PR proposes `v1.0.0`. Remove it after that release.

## Rollback
Every release stays in ECR under its version (doc 20 keeps `v*` images). Rolling back means deploying an older version **without running migrations**: the old code doesn't know the newer migrations, so `alembic upgrade head` would fail with "Can't locate revision".

Create a separate Jenkins **Pipeline** job, `pulsecheck-rollback`, that reads `deploy/Jenkinsfile.rollback` from `main`:
- parameters: `ENV` (dev or prod) and `VERSION` (e.g. `v1.1.0`; on dev a SHA works too)
- steps: upload `deploy/` to S3, run `deploy.sh <ENV> <VERSION> --skip-migrations` through SSM, then the smoke test

The database stays on the newer schema, so write migrations that the **previous** app version still works with: add new columns in one release, and remove old ones in a later release.

## Tasks
- [ ] The Prepare stage that computes `IMAGE_TAG`
- [ ] The build & push stage, looping over the services
- [ ] The tag release stage
- [ ] The dev and prod deploy stages, with smoke tests
- [ ] The approval step
- [ ] A failure notification (your own Discord webhook)
- [ ] The `pulsecheck-rollback` job
- [ ] One full release: merge a pull request, merge the release PR, approve, and check prod
- [ ] One practice rollback: send prod back to the previous version, then forward again

## Done when
- A merged pull request reaches dev with no manual steps
- `v1.0.0` reaches prod after you merge the release PR and click once, running the same images that ran on dev, for all six services
- You can roll prod back to an older version with one Jenkins build
