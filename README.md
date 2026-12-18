# PulseCheck

## Requirements
- [uv](https://docs.astral.sh/uv/)
- Python 3.15: `uv python install 3.15` (or let `uv sync` fetch it)

## Setup
```sh
uv sync                        # create .venv and install every workspace package + dev tools
uv run pre-commit install      # run the git hooks on every commit (once per clone)
```

## Checks
```sh
uv run ruff check .            # lint
uv run ruff format .           # format
uv run mypy                    # type check
uv run pre-commit run --all-files   # run all hooks without committing
```

## Docs
See the [roadmap](docs/README.md).
