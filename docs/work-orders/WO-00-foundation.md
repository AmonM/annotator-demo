# WO-00 — Foundation: repository skeleton, tooling, CI, Compose, proxy

- **Branch:** `wo-00/foundation`
- **Depends on:** nothing
- **Requirements:** NFR-MAINT-1…4, NFR-PLAT-2, NFR-OPS-2, NFR-SEC-1 (TLS only)

## Current verified state
`main` contains only governance documents: `SPECIFICATION.md`, `AGENTS.md`, `CLAUDE.md`, `frontend/AGENTS.md`, `frontend/CLAUDE.md`, `backend/AGENTS.md`, `backend/CLAUDE.md`, `shared/annotation-schema/`, `docs/`, `.github/pull_request_template.md`. No code, no CI. Verify this before starting.

## Goal
A runnable, tested, empty skeleton that every later work order builds on: both apps start, all `make` targets exist and pass, CI runs them, and the Docker Compose stack serves the frontend and proxies the API over HTTPS.

## Scope
1. **Repository layout** per `SPECIFICATION.md` §B6 and `frontend/AGENTS.md` F1 / `backend/AGENTS.md` B1 (create directories with minimal files; no placeholder business logic).
2. **Toolchain pins:** `.nvmrc` (current Node.js Active LTS), `.python-version` (current stable CPython), `packageManager` field for pnpm, `uv` project in `backend/`. Verify current versions from official sources; record them in the report.
3. **Frontend:** Vite + React + TypeScript strict app. App shell: dark theme, title "Annotator", an empty main area and a footer showing the build ID. Tailwind configured with a token file. ESLint (with `eslint-plugin-boundaries` encoding the import table in `frontend/AGENTS.md` F1), Prettier, Vitest with coverage, Playwright configured. `/version.json` emitted at build time with `{ "buildId": "<git sha or timestamp>" }`. `VITE_TEST_HOOKS` flag wired so `src/test/` is excluded from production builds.
4. **Backend:** FastAPI app factory with JSON logging and request-ID middleware; settings via `pydantic-settings`; endpoints `GET /api/v1/healthz/live`, `GET /api/v1/healthz/ready` (always ready for now), `GET /api/v1/version` (backendVersion from env `BUILD_VERSION`, apiVersion "1", schemaVersion 1, dbRevision `null` for now). Ruff, mypy strict, pytest. `app/cli.py` with `export-openapi` and a `migrate` command that is a no-op printing "no migrations yet" (WO-B1 implements it).
5. **Shared:** `make openapi` exports `shared/api/openapi.json` and generates the TypeScript client into `frontend/src/sync/api/generated/` with `openapi-typescript`. `make openapi-check` fails if stale and runs `oasdiff breaking` against `origin/main` (skip the oasdiff step with a clear message only when `origin/main` has no `openapi.json` yet).
6. **Makefile** with every target in `AGENTS.md` §9 (`deploy-test` may print "implemented in WO-01" and exit 0 for now; say so in the report).
7. **Docker:** multi-stage backend image (uv, non-root user, `uvicorn app.main:app --timeout-graceful-shutdown 30`); frontend build stage producing static files. `deploy/docker-compose.yml` with services `caddy`, `backend-blue`, `backend-green` (same image), volumes `/data/db`, `/data/images`, `/data/frontend-releases`, `/data/backups`; `restart: unless-stopped`.
8. **Caddy:** `deploy/Caddyfile` with internal TLS (`tls internal`) for `localhost`; serves `/data/frontend-releases/current` with SPA fallback to `index.html`; `index.html` and `version.json` with `Cache-Control: no-cache`; hashed assets with long immutable caching; `/api/*` reverse-proxied to `backend-blue:8000` and `backend-green:8000` with `lb_policy first`, active health checks on `/api/v1/healthz/ready`, and a retry window (`lb_try_duration`) of 10 s. Verify every directive against the current Caddy documentation.
9. **CI** (`.github/workflows/ci.yml`): on PR and push to `main`: `make setup`, `make check`, `make build`, and a Playwright smoke test against the Compose stack. Cache pnpm and uv.
10. **`.env.example`** with every setting and placeholder values; `.gitignore`; `README.md` quickstart (setup, dev, test, compose up, create admin — the last one "available after WO-B1"); `CHANGELOG.md` with an "Unreleased" section; `docs/fixtures.md` (empty table of fixture sources).

## Non-goals
No database, no auth, no canvas, no annotation logic, no deploy script (WO-01), no backups, no real UI beyond the shell.

## Tests required
- Backend: pytest for the three endpoints (status, body shape, readiness).
- Frontend: one Vitest test of a trivial `core` export (e.g. `SCHEMA_VERSION === 1`) to prove the pipeline and coverage.
- E2E smoke (`frontend/e2e/smoke.spec.ts`): with the Compose stack up, the app loads over HTTPS, shows "Annotator", and `GET /api/v1/version` through Caddy returns `apiVersion: "1"`.
- A lint test proving the boundaries rule works: a fixture file that violates it is detected (keep it out of the build; e.g. run ESLint on a fixture in a Vitest test).

## Acceptance criteria
1. `make setup && make check && make build` PASSED on a clean VM.
2. `docker compose -f deploy/docker-compose.yml up -d` serves the app at `https://localhost` and the smoke test PASSED.
3. CI workflow exists and passes on the PR.
4. `shared/api/openapi.json` and the generated client are committed and `make openapi-check` PASSED.
5. Production frontend build contains no `__ANNOTATOR_TEST__` string.

## Documentation
`README.md` quickstart, `CHANGELOG.md` entry, `.env.example`.

## Workflow and report
`AGENTS.md` §8 and §15.
