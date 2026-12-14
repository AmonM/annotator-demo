# WO-V1 — Verification-only run on `main`

- **Branch:** none
- **Depends on:** WO-I2 (merged)

## This is a verification-only run

- Do not edit files.
- Do not create a branch.
- Do not commit.
- Do not open a PR.

## Steps
1. Fresh clone of the repository into a **new** VM (or a reset snapshot). Record the commit SHA of `main`.
2. `make setup`
3. `make check`
4. `make build`
5. `make e2e`
6. `make deploy-test`
7. Backup and restore round trip per `docs/operations.md` (on the test stack only).
8. Follow `README.md` quickstart literally as a new operator would; note every step that is unclear, wrong or missing.
9. Safety scan over the whole tree (not just a diff):
   ```bash
   grep -rinE "(api[_-]?key|secret|password|passwd|token|bearer|BEGIN (RSA|EC|OPENSSH) PRIVATE KEY)" \
     --exclude-dir=node_modules --exclude-dir=.venv --exclude-dir=.git . || echo "no matches"
   ```
   Classify every match (placeholder, variable name, test fixture, real secret).

## Report (as a chat/terminal report, not a PR)
- Commit SHA tested, VM image, tool versions.
- Each command: PASSED / FAILED / SKIPPED / NOT RUN / BLOCKED with counts (tests passed/failed/skipped).
- Quickstart findings.
- Safety scan classification.
- **RESULT:** `OK`, `FAIL`, or `ENVIRONMENT_BLOCKED`.
