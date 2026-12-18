# 06 — CI with GitHub Actions

[← Roadmap](README.md) · [Next: 07 — Users & JWT auth →](07-users-and-auth.md)

**Goal:** every pull request is checked automatically, and releases (version number, changelog, git tag) are created for you.

GitHub Actions **checks code and creates releases**. Building images and deploying is Jenkins' job (docs 22–23).

## Who does what
| | GitHub Actions | Jenkins |
|---|---|---|
| Runs on | every pull request and every push to `main` | merges to `main` and release tags |
| Does | lint, type checks, tests; the release PR, changelog and `vX.Y.Z` tags (release-please) | build the images, push them to ECR, deploy to dev and prod |

## Checks
- [ ] Create `.github/workflows/ci.yml`, triggered on `pull_request` and on `push` to `main`
- [ ] Steps: checkout → `cp .env.example .env` → install uv (`astral-sh/setup-uv` action) → `uv sync --frozen` (installs every workspace member) → `uv run ruff check .` → `uv run ruff format --check .` → `uv run mypy` → `uv run pytest`
- [ ] Why the `cp`: the settings classes require values like `DATABASE_URL`, and CI has no `.env`. Without it, tests pass on your machine and crash in CI.
- [ ] No extra setup is needed for Testcontainers: GitHub's Ubuntu runners already have Docker
- [ ] (Optional) upload the coverage report as an artifact
- [ ] `.github/workflows/pr-title.yml`: check that pull request titles follow Conventional Commits (doc 01) with `amannn/action-semantic-pull-request` (copy the workflow from its README)
- [ ] In GitHub's branch protection for `main`, require the CI job and the title check to pass before merging
- [ ] Add `.github/dependabot.yml` for the `uv` and `github-actions` ecosystems (weekly), with `commit-message: prefix: "chore(deps)"` so its pull request titles pass the title check

## Releases with release-please
[release-please](https://github.com/googleapis/release-please-action) reads the commit titles on `main` and turns them into versions:
1. Every merge to `main` updates one open **release PR**. It holds the next version (`fix` → patch, `feat` → minor, `feat!` → major) and the new `CHANGELOG.md` entries.
2. When you want to release, merge that PR. release-please then creates the tag `vX.Y.Z` and a GitHub Release with the same notes.
3. Jenkins sees the new tag and deploys it to prod after your approval (doc 23).

- [ ] `.github/workflows/release.yml`, triggered on `push` to `main`, running `googleapis/release-please-action`
- [ ] `release-please-config.json` with release type `simple` for the repo root (`"."`), and `.release-please-manifest.json` with `{".": "0.1.0"}`. `simple` keeps the version in `version.txt` and leaves `pyproject.toml` alone, so `uv.lock` doesn't change with every release.
- [ ] Give the action its own token: a fine-grained personal access token (Contents and Pull requests: read and write, this repo only), saved as the repo secret `RELEASE_PLEASE_TOKEN` and passed as `token:`. With the default `GITHUB_TOKEN`, the release PR doesn't trigger your CI, so branch protection blocks it forever. The token expires, so note the date.

## Done when
- Opening a pull request shows the CI check and the title check
- A pull request with a failing test can't be merged
- After you merge a `feat:` pull request, a release PR appears with the next version and a changelog entry
