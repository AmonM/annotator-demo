# WO-B1 — Database, auth, users, projects, label taxonomy

- **Branch:** `wo-b1/data-auth-projects`
- **Depends on:** WO-00 (merged)
- **Requirements:** FR-AUTH-1, FR-AUTH-2, FR-AUTH-3 (data model), FR-PROJ-1, FR-PROJ-2, FR-LABEL-7, NFR-SEC-1, NFR-SEC-3, INV-13, INV-14

## Current verified state
WO-00 merged: FastAPI skeleton with health/version, CLI with no-op `migrate`, `make openapi` pipeline, Compose stack. No database yet. Track F works in `frontend/src` in parallel — do not touch it except the generated client folder.

## Goal
The persistent foundation: SQLite with migrations, all Day-1 tables, local user accounts with sessions, admin/annotator roles, projects and a hierarchical label taxonomy, exposed through a typed, tested API.

## Scope
1. **Database** per `backend/AGENTS.md` B2: engine with SQLite pragmas, session dependency, UUIDv7 IDs, UTC timestamps.
2. **Models and initial Alembic migration** for: `users`, `sessions`, `projects`, `label_classes`, `images`, `annotation_documents`, `annotation_revisions` (columns per `SPECIFICATION.md` §B4.2; `annotation_revisions` gets `payload_sha256` and a unique `idempotency_key`; `images.width` and `images.height` store the **displayed** (EXIF-oriented) size, and `images` additionally gets `exif_orientation` (int, 1 when absent) and `has_display_copy` (bool)). Images and annotations tables are created now so B2/B3 need no schema change; endpoints for them come later. **No `image_leases` table.**
3. **CLI:** implement `migrate`, `create-user`, `set-password` per `backend/AGENTS.md` B11.
4. **Auth** per `backend/AGENTS.md` B7: `POST /api/v1/auth/login` (sets cookie; 401 on bad credentials with a generic message; rate limit), `POST /api/v1/auth/logout`, `GET /api/v1/auth/me` (`{id, username, displayName, role}`). Origin-check middleware. Auth dependency used by every non-public endpoint.
5. **Projects:** `GET /api/v1/projects` (non-archived by default, `?includeArchived=true` for admins), `POST /api/v1/projects` (admin), `GET /api/v1/projects/{id}`, `PATCH /api/v1/projects/{id}` (admin: name, description, archived).
6. **Label taxonomy:** `GET /api/v1/projects/{id}/labels` returns `{version, classes: [{id, parentId, name, color, hotkey, sortOrder, archived}]}`; `PUT /api/v1/projects/{id}/labels` (admin) replaces the active taxonomy:
   - request carries `version` (optimistic concurrency → 409 on mismatch) and the full list of active classes;
   - classes missing from the request are **archived**, never deleted (INV-14); an archived class can be revived by including its ID;
   - validation (422): parent exists and is not archived, no cycles, names non-empty and unique among siblings, colors `#RRGGBB`, hotkeys are `1`–`9` and unique, at most 500 classes.
7. **`GET /api/v1/version`** now reports `dbRevision` (current Alembic head).
8. Regenerate `shared/api/openapi.json` and the frontend client with `make openapi`.

## Non-goals
No image, annotation or export endpoints (B2, B3). No user-management HTTP API (CLI only). No SSO, no password reset flow, no attribute schemas on label classes (column may exist as JSON, unused).

## Tests required
- Migrations: upgrade from empty; downgrade/upgrade of the head revision.
- Auth: login success/failure, cookie flags, logout invalidates the session, expired session → 401, rate limit kicks in, origin check → 403, every protected endpoint returns 401 without a session (parametrized over the OpenAPI route list).
- Roles: annotator gets 403 on admin endpoints.
- Projects: CRUD, archive, archived hidden by default.
- Taxonomy: create tree, reorder, recolor, archive by omission, revive, version conflict 409, each validation rule 422, hotkey uniqueness.
- CLI: create-user and set-password via `--password-stdin`; plain password argument is not accepted.

## Acceptance criteria
1. `make check` PASSED; coverage targets met.
2. An admin created with the CLI can log in through Caddy in the Compose stack (manual or scripted check; report it).
3. Renaming a class does not change any stored annotation (covered by a test that stores a document fixture referencing the class and compares bytes after rename).
4. `openapi.json` and the generated client are regenerated and committed.

## Documentation
`README.md` (create admin), `docs/operations.md` (user management commands) if WO-01 has merged, else note it in the report as follow-up; `CHANGELOG.md`.

## Workflow and report
`AGENTS.md` §8 and §15.
