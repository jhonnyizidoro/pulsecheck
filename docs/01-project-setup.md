# 01 — Project setup

[← Roadmap](README.md) · [Next: 02 — Dev environment →](02-dev-environment.md)

**Goal:** an organized repository. It's one **uv workspace** containing a shared `core` package and one folder per service, with linting, type checking and git hooks.

## Why a workspace?
- Each service lives in its own folder, with its own dependencies, tests and container.
- Code that more than one service needs (database models, settings, queue config) lives in **one** shared package, `core`, so nothing gets copied between services.
- One `uv.lock` file pins the versions for everything.

## Layout
```
pulsecheck/
├── pyproject.toml          # workspace root: shared dev tools + config
├── uv.lock                 # one lock file for everything
├── alembic.ini
├── migrations/             # one database → one migration history (doc 04)
├── packages/
│   └── core/               # pulsecheck-core: shared by every Python service
│       ├── pyproject.toml
│       ├── src/pulsecheck_core/
│       │   ├── config.py   # settings
│       │   ├── db.py       # engines + sessions
│       │   ├── models/     # every SQLAlchemy table
│       │   └── queues.py   # Celery client + task names (doc 11)
│       └── tests/
├── services/
│   ├── api/                # pulsecheck-api
│   │   ├── pyproject.toml
│   │   ├── Dockerfile      # (doc 19)
│   │   ├── src/pulsecheck_api/
│   │   │   ├── main.py
│   │   │   ├── routes/     # one file per feature
│   │   │   └── schemas/    # Pydantic request/response models
│   │   └── tests/
│   ├── worker/             # pulsecheck-worker     (same shape as api)
│   ├── scheduler/          # pulsecheck-scheduler
│   ├── notifier/           # pulsecheck-notifier
│   ├── chaos/              # pulsecheck-chaos
│   └── status-page/        # static HTML + JS (not a Python package)
├── deploy/                 # compose.prod.yml, Caddyfile, deploy.sh (docs 19–21)
├── infra/                  # Terraform (doc 20)
├── docs/
├── compose.yaml            # dev dependencies (doc 02)
└── Jenkinsfile             # (doc 23)
```

## Services
| Service | Package | Container | Job | Doc |
|---|---|---|---|---|
| api | `pulsecheck-api` | `api` | REST API, auth, CRUD, status data | 03, 07–09 |
| worker | `pulsecheck-worker` | `worker` | runs checks, opens/closes incidents, builds exports | 11, 13, 17 |
| scheduler | `pulsecheck-scheduler` | `scheduler` | the clock (Celery beat): sends "time to check" messages | 12 |
| notifier | `pulsecheck-notifier` | `notifier` | sends alerts (Discord, email, webhooks) | 14 |
| status-page | (static files) | `status-page` | the public HTML page | 15 |
| chaos | `pulsecheck-chaos` | `chaos` | fake target for testing | 10 |

## Rules
1. **Services never import each other.** Shared code goes in `core`.
2. Services communicate through the **database**, the **queue** (sending tasks by name, doc 11) or **HTTP**. Never through imports.
3. `core` holds only what several services need. No FastAPI routes and no Celery tasks go in `core`.
4. Each service lists only the dependencies it actually needs, which keeps its image small.

## Tasks
- [ ] Install [uv](https://docs.astral.sh/uv/), then Python: `uv python install 3.15`
- [ ] Create the repo: `mkdir pulsecheck && cd pulsecheck && git init`
- [ ] Write the root `pyproject.toml` (snippet below)
- [ ] Create core: `uv init --lib packages/core --name pulsecheck-core`
- [ ] Create each Python service: `uv init --package services/api --name pulsecheck-api`, then the same for `worker`, `scheduler`, `notifier` and `chaos`
- [ ] Create `services/status-page/` as a plain folder
- [ ] Make each service depend on core: `uv add --package pulsecheck-api pulsecheck-core`. uv adds the `workspace = true` source line for you.
- [ ] Add the shared dev tools at the root: `uv add --dev pytest ruff mypy pre-commit`
- [ ] From now on, add each dependency to the package that needs it: `uv add --package <name> <dependency>`. Every later doc says which package.
- [ ] Add a `.gitignore` (Python defaults + `.env`, `.venv/`, `.coverage`, `htmlcov/`, `exports/`)
- [ ] Add `.pre-commit-config.yaml` with the Ruff hooks (lint + format), then run `pre-commit install`. For mypy, use a `repo: local` hook with `entry: uv run mypy` and `pass_filenames: false`. The standard mypy hook runs in its own environment and can't see your packages.
- [ ] Add two hooks that enforce [Branching and commits](#branching-and-commits): a `commit-msg` hook (`language: pygrep`, `args: [--multiline, --negate]`) that rejects messages that aren't Conventional Commits, and `no-commit-to-branch` (`uv add --dev pre-commit-hooks`, then a `repo: local` hook with `entry: uv run no-commit-to-branch --pattern '^(?!(feature|bugfix|hotfix|build|chore|ci|docs|feat|fix|perf|refactor|revert|style|test)/[a-z0-9-]+$)'`), which rejects commits on `main` and on branches with other names. Set `default_install_hook_types: [pre-commit, commit-msg]` so `pre-commit install` installs both git hooks.
- [ ] Push to a new GitHub repository and protect `main` (no direct pushes). In the repo settings, allow only squash merging, with "Pull request title" as the default commit message.

## Root `pyproject.toml` snippet
```toml
[project]
name = "pulsecheck"
version = "0.1.0"  # leave it: release versions live in version.txt (doc 06)
requires-python = ">=3.15"
# depending on every member means one `uv sync` at the root installs everything for local dev
dependencies = ["pulsecheck-core", "pulsecheck-api", "pulsecheck-worker", "..."]

[tool.uv]
package = false  # the root itself has no code

[tool.uv.workspace]
members = ["packages/*", "services/*"]
exclude = ["services/status-page"]  # static files, not Python

[tool.uv.sources]
pulsecheck-core = { workspace = true }
pulsecheck-api = { workspace = true }
# ... one line per member

[tool.ruff]
line-length = 100
target-version = "py315"

[tool.ruff.lint]
select = ["E", "F", "I", "B", "UP", "S"]  # style, errors, imports, bugbear, pyupgrade, security

[tool.ruff.lint.per-file-ignores]
"**/tests/**" = ["S101"]  # allow assert in tests

[tool.mypy]
strict = true  # relax individual options if it gets in your way
files = ["packages/*/src", "services/*/src"]  # so a plain `uv run mypy` checks everything
# in doc 03, once pydantic is installed, add: plugins = ["pydantic.mypy"]
```

## Branching and commits
- `<type>/<short-name>` → pull request → **squash-merge** into `main`, so each pull request becomes one commit on `main`. The type is `feature`, `bugfix`, `hotfix` or any commit type (`fix`, `chore`, `docs`, ...), e.g. `feature/api-keys`, `bugfix/check-timeouts`, `docs/setup-guide`
- Pull request titles follow [Conventional Commits](https://www.conventionalcommits.org/): `feat: add API keys`, `fix: handle check timeouts`, `chore: update dependencies`. The title becomes the commit message, and release-please reads it to pick the next version and write the changelog (doc 06).
- The git hooks enforce both rules on your machine: a commit on `main`, on a branch not named `<type>/<short-name>`, or with a message that isn't Conventional Commits is rejected. The pull request title is what lands on `main`, so CI checks it too (doc 06).
- Releases are git tags `vX.Y.Z` on `main`. release-please creates them (doc 06), so you never tag by hand. Prod deploys them (doc 23).

## Done when
- `uv sync` at the root works, and `uv run python -c "import pulsecheck_core, pulsecheck_api"` runs without errors
- `uv run ruff check .` and `uv run mypy` pass
- Making a commit runs the pre-commit hooks, and a commit on `main` or with a message like `added stuff` is rejected
- The repo is on GitHub with `main` protected
