# BookShelf — AI-powered bookstore

Monorepo with a Python backend and a React frontend. Training project on Claude Code and agentic development.

## Repository structure

```
bookshelf/
├── backend/          # REST API — Python 3.12, FastAPI, Hexagonal Architecture
├── frontend/         # SPA — React 18, TypeScript, Bulletproof React Architecture
├── infra/            # Docker Compose, Prometheus, Grafana, SonarQube
├── docs/             # Development documentation (see below)
├── .claude/          # Subagents and slash commands
├── .github/          # GitHub Actions workflows
└── Makefile          # Unified project commands
```

Each subdirectory (`backend/`, `frontend/`) has its own CLAUDE.md with conventions specific to its stack. This file only contains shared global rules.

## Documentation — `docs/`

`docs/` holds the detailed rules for each layer, written from the real code. **Read only the document that matches the task at hand — never load them all.** One or two are enough for any single task; loading the rest just wastes context.

| Before you… | Read |
|---|---|
| Add or change a frontend feature, route, or backend call | `docs/frontend-architecture.md` |
| Build or restyle any UI/screen | `docs/frontend-ui-components.md` |
| Debug a frontend lint/format/type error | `docs/frontend-code-style.md` |
| Write frontend tests | `docs/frontend-testing.md` |
| Touch **anything** in `backend/src/` | `docs/backend-hexagonal-architecture.md` |
| Read or write data, add an entity, write a migration | `docs/backend-database-sqlalchemy.md` |
| Debug a ruff/mypy failure | `docs/backend-code-style.md` |
| Write backend tests | `docs/backend-testing.md` |
| Add a feature end to end (backend, frontend, or both), or hand work between agents | `docs/adding-a-feature.md` |
| Make or change an architecture, tooling or workflow decision | `docs/adr/README.md` |

`docs/README.md` is the index; consult it only if the table above does not resolve which document applies.

## Claude Code plugins

Enabled per project in `.claude/settings.json`, so every clone gets them.

- **`modern-web-guidance`** — before building or restyling any UI (HTML, CSS, client-side behaviour), invoke the `modern-web-guidance:modern-web-guidance` skill together with `docs/frontend-ui-components.md`. Never for backend, CI or Docker work. How to apply its guides to this stack: `frontend/CLAUDE.md`. Why: `docs/adr/0004-plugin-modern-web-guidance.md`.

## Global conventions

- Code language: English (variables, functions, classes, comments)
- Documentation language: Spanish
- Type hints / strict types are mandatory in both stacks
- All code must have tests. Minimum coverage: 80%

## Agents

Subagents live in `.claude/agents/`; delegate to the one that owns the work.

- **Backend:** `fastapi-expert` (implements production code under `backend/src/`), `backend-tester` (writes and runs the pytest tests), `backend-reviewer` (read-only review), `postgres-expert` (schema, migrations, queries, the dev container), `db-seeder` (`backend/seed.py`), `swagger-documenter` (the OpenAPI docs)
- **Frontend:** `react-expert` (implements production code under `frontend/src/`), `frontend-tester` (Vitest and React Testing Library tests today; Playwright E2E is the target, not installed yet), `frontend-reviewer` (read-only review)
- **Common:** `code-quality-expert` (linters, formatters, type checkers, pre-commit), `docs-writer` (prose docs), `github-actions-expert` (`.github/`, CI), `docker-expert` (Docker and Compose)

Skills in `.claude/skills/`: `add-feature` (a slice end to end), `commit`, `issue`. The `modern-web-guidance` skill (web best practices for UI code) comes from the plugin listed under «Claude Code plugins».

**Who writes what.** Implementation and tests are done by different agents: implementer → test agent → reviewer → PR.

- An implementing agent, that is, any agent that writes production code (`fastapi-expert`, `react-expert` and `postgres-expert` are examples, not a closed list), never writes or edits a test file; it may run the suite. A test agent never edits production code.
- The test agent starts from the issue's acceptance criteria, not from the implementation. When a test reveals a bug it leaves the test red (no `skip`, no `xfail`) and reports it; the implementer then fixes the production code, never the test.
- New tests go in their own commit, after the implementation commit, so the PR shows both steps. Updates to existing tests that an issue-mandated change breaks travel in the implementation commit, so that the existing suite stays green on every commit; the commit body says the test agent wrote them. `docs/adding-a-feature.md` («Who writes what») has the detail.

## Git

- Conventional commits are mandatory: `feat:`, `fix:`, `refactor:`, `test:`, `docs:`, `chore:`, `ci:`
- The commit scope indicates the module: `feat(backend): add book search endpoint`, `fix(frontend): fix login redirect`
- One branch per issue, created with `gh issue develop <issue-number> --base develop --checkout`
- PRs against `develop`, always with passing tests

### Issue-driven workflow

Every task originates from a GitHub issue. Always link the work back to the issue so closing it also closes the PR and deletes the branch automatically:

- Create the feature branch from the issue (`gh issue develop <issue-number> --base develop --checkout`; without `--base develop` the branch starts from `main`) so the branch is linked to the issue
- When opening the PR, link it to the issue with a closing keyword in the PR body (`Closes #<issue-number>`) so merging the PR closes the issue, and closing the issue removes the associated PR and branch

## Docker

- `docker-compose.yml` in `infra/` brings up the whole environment
- Services: PostgreSQL 16, FastAPI backend, React frontend (dev), Prometheus, Grafana
- Multi-stage Dockerfiles in each subdirectory (`backend/Dockerfile`, `frontend/Dockerfile`)
- Hot reload enabled in development via volumes

## Makefile (root)

All commands run from the monorepo root:

```
make setup        → getting started: venv, deps, hooks, DB, migrations, seed
make dev-back     → backend on the host with hot reload (port 8000)
make dev-front    → frontend on the host with hot reload (port 3000)
make db-up        → only PostgreSQL in Docker, detached
make dev          → docker compose up (whole environment)
make test         → backend tests (frontend and e2e are not wired yet)
make test-back    → backend tests only
make test-front   → placeholder: no frontend suite wired in the Makefile yet
make test-e2e     → placeholder: Playwright is the target, not installed yet
make lint         → backend + frontend linters
make lint-front   → frontend ESLint only
make format-front → rewrite the frontend with Prettier
make migrate      → alembic upgrade head
make seed         → data seeding script
make build        → docker build of both images
```

## Secrets and configuration

- Environment variables in `.env` (not versioned)
- `.env.example` is versioned, with every required variable and example values
- Never hardcode secrets, database URLs, API keys or tokens in the code

## CI/CD

- GitHub Actions in `.github/workflows/`
- Pipeline: lint → test-backend → test-frontend → test-e2e → build → security-scan
- SonarQube as the quality gate on PRs

## What NOT to do

- Do not import code directly between `backend/` and `frontend/` — they are independent projects connected by a REST API
- Do not install global dependencies — each subdirectory manages its own
- Do not commit without the pre-commit hooks passing
- Do not use `print()` for debugging — use the configured logging system (structlog in the backend)
