# WO-01 — Zero-disruption deploy, backups, operations runbook

- **Branch:** `wo-01/zero-disruption-deploy`
- **Depends on:** WO-00 (merged)
- **Requirements:** NFR-REL-2, NFR-REL-3, NFR-REL-4, NFR-REL-5, NFR-REL-6, NFR-OPS-2, US-4 (infrastructure part)

## Current verified state
WO-00 merged: Compose stack with Caddy and two backend instances (`lb_policy first`, active health checks), health and version endpoints, `make deploy-test` placeholder. Other tracks (B, F) may be in progress; do not touch `backend/app/api` beyond health/drain, `backend/app/services`, `backend/app/db` or `frontend/src`.

## Goal
Prove, with an automated test, that the backend can be replaced while traffic flows, with **zero failed requests**; make frontend releases atomic; add backups and a runbook.

## Scope
1. **Drain mechanism (backend):** readiness returns 503 when (a) the drain file exists (`DRAIN_FILE`, default `/tmp/annotator-drain`) or (b) shutdown has begun. Liveness unaffected. Add tests.
2. **`deploy/deploy-backend.sh <image-tag>`** — rolling replacement over the two instances, one at a time:
   1. Pull/build the new image; record old and new tags.
   2. Run migrations once: `docker compose run --rm backend-green python -m app.cli migrate` using the **new** image (expand-only migrations make this safe for the old version).
   3. For each instance in order **green, then blue**:
      a. touch the drain file in that instance; wait until Caddy's health check has marked it down (≥ 2 health intervals) and no requests are in flight (wait for the configured interval; log it);
      b. recreate the instance with the new image (`docker compose up -d --no-deps --force-recreate <service>` with the tag variable);
      c. wait until `/api/v1/healthz/ready` of that instance returns 200 (timeout 60 s → abort and roll that instance back to the old tag).
   4. Print a summary (old tag → new tag, duration).
   - The script must be idempotent, `set -euo pipefail`, and never touch the database files directly.
3. **`deploy/rollback-backend.sh <image-tag>`** — the same procedure with the previous tag.
4. **`deploy/deploy-frontend.sh <build-dir>`** — copy into `/data/frontend-releases/<build-id>/`, copy hashed assets of the previous 4 releases' asset folders into place if missing (old open tabs must keep loading chunks), atomically switch the `current` symlink (`ln -sfn` to a temp name + `mv -T`), keep the last 5 releases.
5. **`deploy/backup.sh`** — online SQLite backup via Python's `sqlite3` backup API into `/data/backups/<timestamp>/annotator.db`, `rsync` of `/data/images` (hard-link snapshot with `--link-dest` to the previous backup), retention 14 daily + 8 weekly, exit non-zero on any failure. `deploy/restore.sh <backup-dir>` with a dry-run mode. A systemd timer or cron example in the docs.
6. **Resilience test `make deploy-test`** (`deploy/tests/rolling_deploy_test.py`, Python + httpx, runs in CI with Docker):
   - start the stack with image tag A (`BUILD_VERSION=A`);
   - run a load generator: 4 concurrent workers sending `GET /api/v1/version` and `GET /api/v1/healthz/live` through Caddy for the whole test;
   - run `deploy-backend.sh` to tag B, then back to tag A, then to tag B again;
   - assert: **0 failed requests** (non-2xx or connection errors), the observed `backendVersion` sequence moves A → B → A → B, total requests ≥ 500;
   - write a JSON summary to `deploy/tests/out/` (git-ignored) and print it.
   - Note: annotation saves during deploy are tested end-to-end in WO-I2.
7. **`docs/operations.md`** — runbook: first install, create admin (after WO-B1), deploy backend, deploy frontend, rollback, backup, restore (tested), checking logs, what "drain" means, troubleshooting.

## Non-goals
No admin-API proxy reconfiguration. No changes to business endpoints. No Kubernetes, no external monitoring, no remote backup target.

## Tests required
- pytest: readiness 503 with drain file present; 503 after shutdown begins (simulate via lifespan/state flag); liveness stays 200.
- `make deploy-test` as described, PASSED locally and in CI (add a CI job).
- `restore.sh` exercised in the test against a backup made during the test (database file restored and opens).
- `shellcheck` on all scripts (install it in the VM and CI).

## Acceptance criteria
1. `make deploy-test` PASSED with 0 failed requests across three version switches; summary attached to the report.
2. Frontend deploy switches releases atomically; an old `index.html`'s hashed chunks remain fetchable after two further releases (scripted check in the test).
3. Backup + restore round trip PASSED.
4. `docs/operations.md` complete and consistent with the scripts.

## Workflow and report
`AGENTS.md` §8 and §15. Include the deploy-test JSON summary in the report.
