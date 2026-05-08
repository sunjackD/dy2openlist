# Repository Guidelines

## Project Structure & Module Organization
`app/` contains the FastAPI application. `app/main.py` wires routes, startup checks, Jinja templates, and the worker lifecycle. Keep integrations in `app/services/` (`douyin.py`, `openlist.py`, `task_runner.py`), persistence in `app/db.py` and `app/models.py`, and configuration in `app/config.py`. Server-rendered pages live in `app/templates/`; shared CSS is in `app/static/style.css`. Operational helpers are in `scripts/`. Runtime state is stored in `data/` and `downloads/`; these paths are mounted by Docker and should stay untracked except for `.gitkeep`.

## Build, Test, and Development Commands
Use the Docker workflow by default:

- `bash scripts/quick_start.sh`: initialize `.env` if needed, then build and start the stack.
- `bash scripts/start_linux.sh`: start with an existing `.env`.
- `bash scripts/stop_linux.sh`: stop the container.
- `bash scripts/logs_linux.sh`: follow `docker compose` logs for the `web` service.
- `python3 scripts/check_env.py`: validate `.env` before debugging startup issues.
- `docker compose up -d --build`: manual rebuild/start path.
- `python3 -m compileall app scripts`: lightweight syntax check for Python changes.

For local non-Docker work, install `requirements.txt` and run `uvicorn app.main:app --reload --host 0.0.0.0 --port 8080`.

## Coding Style & Naming Conventions
Follow the existing Python style: 4-space indentation, type hints where practical, `snake_case` for functions and variables, and `PascalCase` for classes and SQLAlchemy models. Keep route-specific orchestration in `app/main.py`; push API clients and worker logic into `app/services/`. Template files use lowercase names like `task_detail.html`. No formatter or linter config is committed, so match the current PEP 8-like style manually and keep imports grouped and readable.

## Testing Guidelines
There is no committed automated test suite or coverage gate in this workspace. For every change, run `python3 -m compileall app scripts`, then do a manual smoke test through `/`, `/welcome`, `/diagnostics`, and `/status`. If you add non-trivial logic, include focused automated tests in a new `tests/` package and document how to run them in the same PR.

## Commit & Pull Request Guidelines
Git history is not available in this exported workspace, so use short imperative commit subjects such as `add openlist retry guard`. Keep each commit scoped to one concern. PRs should summarize behavior changes, list any new or changed environment variables, include manual verification steps, and attach screenshots when templates or CSS change.

## Security & Configuration Tips
Never commit `.env`, downloaded media, or `data/app.db`. Prefer `OPENLIST_TOKEN` over username/password when possible, and call out any change that weakens auth, SSL verification, or webhook handling.
