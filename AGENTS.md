# AGENTS.md — Project Constitution

> Binding operational law for every AI agent (Codex CLI, Claude Code, any other) and every human contributor working in this repository.
> `CLAUDE.md` imports this file, so this file is the single source of truth.
> Directory-level rules live in `frontend/AGENTS.md` and `backend/AGENTS.md` and add to (never relax) the rules here.
> If a work order conflicts with this file, **stop and report the conflict**. Do not silently pick one.

---

## 0. Document map

| File | Role | Who may change it |
|---|---|---|
| `SPECIFICATION.md` | What and why. Requirement IDs (`FR-…`, `NFR-…`, `US-…`). | Human lead via strategic model |
| `AGENTS.md` (this file), `CLAUDE.md` | How agents must work. Non-negotiable law. | Human lead via strategic model |
| `frontend/AGENTS.md`, `backend/AGENTS.md` | Layered rules for those directories. | Human lead via strategic model |
| `shared/annotation-schema/` | Annotation document format: JSON Schema + structural invariants. **Source of truth.** | Only with an ADR (§17) |
| `shared/api/openapi.json` | API contract. Generated from the backend by `make openapi`, committed. | Backend work orders only |
| `docs/adr/` | Architecture decision records. | Strategic model drafts, human approves |
| `docs/work-orders/` | One work order per PR, plus the Day-1 plan. | Strategic model |
| `docs/HANDOFF.md` | Current project truth for the next strategic session. | Strategic model, after each merge |
| `docs/operations.md` | Deploy, rollback, backup, restore runbook. | Ops work orders |

---

## 1. Discovery summary

**Domain problem.** Domain experts (expensive, not tool specialists) annotate large volumes of images for computer-vision projects. They need a professional, ergonomic, fast, browser-based annotation tool that we host ourselves, that never loses their work, and whose backend we can update while they are working.

**Product shape.** A thick-client single-page web app that behaves like a focused vector editor for annotation (shapes, labels, names, nested groups, layer tree, undo), plus a thin, stateless backend that stores users, projects, label taxonomies, images and one versioned annotation document per image. Everything runs on one Linux server behind a reverse proxy.

**Chosen stack (rationale in `SPECIFICATION.md` §B2 and `docs/adr/0001-initial-architecture-and-assumptions.md`).**

| Layer | Choice |
|---|---|
| Frontend | TypeScript (strict), React, Vite, Konva (used imperatively behind an adapter), Zustand + Immer, Radix UI + Tailwind CSS, IndexedDB via `idb` |
| Backend | Python (current stable CPython), FastAPI, Pydantic v2, SQLAlchemy 2 (sync), Alembic, Pillow, Uvicorn |
| Database | SQLite in WAL mode (Day-1 and MVP), portable SQL so PostgreSQL is a config change later |
| Images | Local filesystem, content-addressed by SHA-256 |
| Proxy | Caddy (TLS, static frontend, `/api` to two backend instances) |
| Packaging | Docker + Docker Compose; pnpm (frontend), uv (backend); `make` as the single command entry point |
| Tests | Vitest, Testing Library, Playwright, pytest, fast-check, Hypothesis (optional) |
| CI | GitHub Actions |

**Alternatives rejected for now.** Fabric.js and PixiJS (Konva gives scene graph, hit-testing and transformers with less custom work); OpenSeadragon/tiling (only needed for gigapixel images, deferred); PostgreSQL from day one (more operations for no Day-1 benefit); Kubernetes or a load balancer (single server is the target); Django or server-rendered UI (the product is an interactive editor); real-time collaborative editing/CRDT (one annotator per image is the working model); one database row per shape (one JSON document per image is simpler and sufficient).

**Working assumptions (not yet confirmed by the domain expert; recorded in ADR-0001).**

| ID | Assumption | If wrong, impact |
|---|---|---|
| A-1 | Images are 8-bit JPEG, PNG or WebP, up to about 50 megapixels. No 16-bit, TIFF, DICOM or gigapixel images in Day-1. | Image pipeline and renderer need tiling and conversion. |
| A-2 | At most about 10 annotators work concurrently on one server. | SQLite may need replacing with PostgreSQL sooner. |
| A-3 | Local username/password accounts are acceptable. No SSO/LDAP. | Auth work order must change. |
| A-4 | Vector shapes are sufficient. No pixel/brush masks. | New tool family and export format. |
| A-5 | One annotator edits a given image at a time; conflicts are rare and detected, not merged. | Leases or merging needed. |
| A-6 | UI language is English; strings are kept in one place for later translation. | Translation work. |
| A-7 | Data may be sensitive. Treat all images and annotations as confidential: no external services, CDNs, telemetry or analytics at runtime. | None (conservative default). |
| A-8 | Target server is a single Linux host with Docker and Docker Compose. | Deployment scripts. |

---

## 2. Mission

This repository implements a self-hosted, browser-based image annotation tool for domain experts in computer-vision projects.

**The user promise that must never be broken:**

> An expert annotates at the speed of thought and never loses work — even while we update the server underneath them.

Concretely, every change must preserve:
1. **No data loss.** A change the user sees on the canvas is always either acknowledged by the server or held in the browser's local outbox.
2. **No disruption on deploy.** Backend and frontend deploys cause no visible errors, no logouts, no forced reloads, no lost edits.
3. **Interaction never waits on the network.** Drawing, editing, selecting, undoing and navigating never block on a request.
4. **Annotations are exact.** Coordinates are stored in image pixel space with the convention in `shared/annotation-schema/README.md` and exported without silent loss.

---

## 3. Release scope

### 3.1 Day-1 release: `v0.1.0-alpha`

The Day-1 target is an **alpha** that real annotators can use on real projects, delivered through the PR sequence in `docs/work-orders/README.md`. It must be called "alpha" everywhere. It is not the complete MVP from `SPECIFICATION.md`.

In scope (requirement IDs from `SPECIFICATION.md`):

| Area | In Day-1 scope |
|---|---|
| Viewing | FR-VIEW-1…6, FR-VIEW-8; FR-VIEW-7 partially (fill opacity, outline-only, hold-to-hide-all) |
| Tools | FR-TOOL-1…8, FR-TOOL-10, FR-TOOL-11; FR-TOOL-9 partially (resize/scale handles, **no rotation UI**) |
| Editing | FR-EDIT-1…7 |
| Labels | FR-LABEL-1, -2, -4, -6, -7 |
| Groups | FR-GROUP-1, -2, -4, -5 (label only, no attributes), -6, -7; FR-GROUP-3 without drag-and-drop (reorder by buttons and shortcuts) |
| Images | FR-IMG-1…7, FR-IMG-10 (EXIF orientation) |
| Saving | FR-SAVE-1, -2, -3, -5 (API only), -6 |
| Projects/export | FR-PROJ-1, -2 (minimal admin editor), -3; FR-EXP-1, FR-EXP-2 |
| Users | FR-AUTH-1, -2, -3 |
| Keyboard | FR-KEY-1, -3, -4 |
| Non-functional | NFR-REL-1…6, NFR-SEC-1…3, NFR-OPS-2, NFR-UX-2…4, NFR-MAINT-1…4, NFR-PLAT-1…2. NFR-PERF-1…5 are **measured and reported**, not yet enforced by CI. NFR-OPS-1: structured logs only, no client error endpoint. |

### 3.2 Deferred from Day-1 (still MVP; later work orders)

FR-VIEW-7 per-class visibility · FR-TOOL-9 rotation UI (the schema already supports `rotation`) · FR-EDIT-8 click-cycling through stacked regions · FR-LABEL-3 label search · FR-LABEL-5 attributes UI and validation (the schema already carries `attributes`) · FR-GROUP-3 drag-and-drop in the layer tree · FR-SAVE-4 leases/soft locks · revision-history UI · client error endpoint · CI performance gates · drag-and-drop of shapes across groups on canvas.

### 3.3 Non-goals (do not build, even if it looks easy)

Video, 3D or text annotation · pixel/brush masks · keypoint skeletons · model-assisted annotation · tiled/gigapixel viewing · 16-bit/TIFF/DICOM · real-time multi-user editing · SSO/LDAP · multi-tenancy, sign-up, billing · mobile/tablet layouts · editing or re-encoding source images · load balancing across machines · Kubernetes · analytics/telemetry · any runtime dependency on an external service or CDN.

---

## 4. Architecture

Full design: `SPECIFICATION.md` Part B. The binding summary:

```
Browser SPA ──HTTPS──► Caddy ──► /            static frontend (hashed assets, last 5 releases kept)
                             └─► /api/v1/*    backend-blue | backend-green  (same image, stateless)
                                                   │
                                   SQLite (WAL) /data/db      content-addressed images /data/images
```

**Ownership boundaries (one work order touches one area unless it says otherwise).**

| Path | Owns | Must not |
|---|---|---|
| `frontend/src/core/` | Pure domain: document types, validation, geometry, commands, history | Import React, Konva, DOM, network, IndexedDB |
| `frontend/src/render/` | Konva adapter, viewport, overlays | Mutate the document except through `core` commands |
| `frontend/src/tools/` | One state machine per tool | Call the network; draw on Konva except through the overlay API |
| `frontend/src/input/` | Pointer/keyboard normalization, the single keymap registry | Define shortcuts anywhere else |
| `frontend/src/sync/` | API client (generated), outbox, autosave, prefetch, version check | Be awaited from an interaction handler |
| `frontend/src/ui/`, `frontend/src/app/` | React panels, pages, routing | Hold document state outside the store |
| `backend/app/api/` | HTTP layer, request/response models | Contain SQL or business logic |
| `backend/app/services/` | Business logic | Import FastAPI request/response types |
| `backend/app/db/`, `backend/migrations/` | Models, sessions, Alembic | — |
| `backend/app/storage/` | Image store | Delete originals |
| `shared/` | Schema and API contract | Be edited by hand (`openapi.json` is generated) |
| `deploy/` | Compose, Caddyfile, deploy/backup scripts, resilience tests | Contain real secrets |

---

## 5. Non-negotiable invariants

Violating any of these is a defect, regardless of tests passing.

| ID | Invariant |
|---|---|
| INV-1 | Annotation coordinates are in **image pixel space** of the **displayed (EXIF-oriented) image**, floats, origin at the top-left corner of the top-left pixel. Never screen space. Never rounded on save. |
| INV-2 | Source images are **never modified**. They are stored content-addressed (SHA-256). Derived files (thumbnails, EXIF-normalized display copies) are separate files. |
| INV-3 | The annotation document format is defined only in `shared/annotation-schema/`. Both frontend and backend validate against it (JSON Schema **and** the structural invariants S-1…S-8). Any change requires an ADR, a `schemaVersion` bump and a migration function. |
| INV-4 | No data loss: the client never discards a change until the server has acknowledged it. The outbox lives in IndexedDB and survives reloads. |
| INV-5 | The interaction path (pointer, keyboard, undo, selection, navigation) never awaits a network request or IndexedDB write. |
| INV-6 | Every annotation save is conditional (`If-Match: <revision>`) and idempotent (`Idempotency-Key`). Retrying any save is always safe. |
| INV-7 | Backend processes are stateless. Sessions, revisions and everything else live in the database or image store. Any instance can serve any request. |
| INV-8 | Within `/api/v1`, API changes are **additive only**. CI fails on breaking changes (oasdiff against `main`). |
| INV-9 | Database migrations follow **expand → contract**: a migration merged in release N must not break the backend of release N−1 running against the same database. Contract steps (drops/renames) wait for a later release. |
| INV-10 | All document mutations go through `frontend/src/core/commands` and are undoable. No component mutates the document directly. |
| INV-11 | Every frequent user action has a keyboard shortcut, defined only in `frontend/src/input/keymap.ts`, matched by physical key (`KeyboardEvent.code`), with `Cmd` replacing `Ctrl` on macOS. |
| INV-12 | No modal dialogs in the annotation loop. Destructive choices use non-modal popovers; only irreversible, non-undoable actions may ask for confirmation. |
| INV-13 | Every endpoint requires authentication except `POST /api/v1/auth/login`, `/api/v1/healthz/*` and `/api/v1/version`. |
| INV-14 | Label classes are referenced by ID inside documents. Renaming or recoloring a class never rewrites documents. Classes are archived, never hard-deleted. |
| INV-15 | Nothing in the product calls an external network service at runtime. No CDN fonts or scripts, no telemetry. |

---

## 6. Forbidden actions

Agents must never:

- push to `main`, merge any PR, or change branch protection;
- modify `AGENTS.md`, `CLAUDE.md`, `SPECIFICATION.md`, `docs/adr/*` or `shared/annotation-schema/*` unless the work order explicitly says so;
- hand-edit generated files (`shared/api/openapi.json`, `frontend/src/sync/api/generated/*`); regenerate them with `make openapi`;
- edit an Alembic migration that has already been merged; write a destructive (contract) migration without an explicit work order;
- commit secrets, real passwords, real tokens, `.env` files with real values, or private keys; docs and tests use obvious placeholders (`change-me`, `example-password`);
- commit real customer or domain images; test fixtures are generated synthetically or are freely licensed and listed in `docs/fixtures.md`;
- disable, skip or weaken a test, a lint rule, a type check or a validation in order to make CI pass;
- add a runtime dependency outside the approved list (§11) without justifying it in the PR "New dependencies" section;
- add telemetry, analytics, external fonts/CDNs, or any runtime call to an external service;
- log passwords, session tokens, cookies, `Authorization` headers or annotation payload contents;
- implement anything listed in §3.3 or anything outside the current work order's scope (note it under "Follow-up recommended" instead);
- report a test as passed if it was skipped, not run, or blocked.

---

## 7. Execution environment

- Agents run in a **dedicated, disposable VM** with high autonomy. The VM contains this repository, test fixtures and nothing else of value: no production secrets, no production data, no host home directory, no host SSH or cloud credentials.
- Inside the VM the agent **installs and configures what it needs itself** (Node, pnpm, uv, Python, Docker, Playwright browsers, system libraries). Do not ask the human to run setup commands. Record every non-trivial setup step in the PR report under "Local setup performed", and make durable steps part of `make setup` or the docs.
- Docker is available inside the VM for disposable services and for the deploy resilience test.
- The **remote repository is the only project truth**. Anything not pushed to a branch does not exist. The VM may be destroyed at any time.
- Real blockers (a safety boundary, missing access the agent cannot obtain inside the VM, a contradiction in the work order) are reported, not worked around.

---

## 8. Workflow

1. **One work order = one branch = one PR.** Work orders live in `docs/work-orders/`. Read the whole work order and its "Depends on" before starting.
2. Start from up-to-date `main`. Verify the "Current verified state" in the work order against the live repository. If it differs, report the difference in the PR and adapt only if the adaptation is obvious and within scope.
3. Branch name: `wo-<id>/<short-slug>` (e.g. `wo-f3/remaining-tools`).
4. Commits: small and focused. Message format: `<type>(<area>): <summary> [WO-<id>] [<requirement IDs>]`, e.g. `feat(frontend): polygon tool [WO-F3] [FR-TOOL-3]`. Types: `feat`, `fix`, `test`, `docs`, `refactor`, `build`, `ci`, `chore`.
5. Before opening the PR: rebase on `main`, run `make check` (and `make e2e` when the work order requires it), and run the safety scan (§13).
6. Push the branch and open a PR using `.github/pull_request_template.md`. The PR body **is** the final report (§15).
7. **Do not merge.** The human merges after strategic review.
8. Repair requests arrive as narrower work orders or review comments. Push repairs to the same branch. Do not add new features in a repair.

**When small ambiguities appear** (a UI detail, a naming choice), choose the option closest to `SPECIFICATION.md` and the invariants, then list it under "Decisions made" in the report. **Stop and report** only for: a conflict with this constitution, a needed change to the annotation schema, a breaking API change, a change to module boundaries, a security concern, or a blocker you cannot resolve inside the VM.

---

## 9. Commands

`make` is the only entry point. Agents use these targets and keep them working. Work order WO-00 creates them.

| Command | Does |
|---|---|
| `make setup` | Installs all toolchains and dependencies (pnpm, uv, Playwright browsers). Idempotent. |
| `make dev` | Runs backend and frontend dev servers locally (without Docker). |
| `make lint` | ESLint + Prettier check (frontend), Ruff (backend). |
| `make typecheck` | `tsc --noEmit` (frontend), mypy strict (backend). |
| `make test` | Unit and component tests: Vitest (frontend) and pytest (backend). |
| `make openapi` | Exports `shared/api/openapi.json` from the backend and regenerates the TypeScript client. |
| `make openapi-check` | Fails if `openapi.json` or the generated client is stale, or if the API has breaking changes against `main`. |
| `make check` | `lint` + `typecheck` + `test` + `openapi-check`. Required before every PR. |
| `make e2e` | Playwright end-to-end tests against the Docker Compose stack. |
| `make deploy-test` | Rolling-deploy resilience test (WO-01, extended in WO-I2). |
| `make build` | Production images and frontend bundle. |

---

## 10. Testing rules

- **Every behavior change ships with tests that would fail if the behavior broke** in the dangerous way. Prefer tests that fail before the fix.
- **Unit:** `frontend/src/core` ≥ 90 % line coverage, with property-based tests (fast-check) for tree operations and undo/redo. Backend services ≥ 85 %.
- **Integration (backend):** every endpoint, including negative paths (401, 403, 404, 409, 412, 413, 415, 422, 428 where applicable).
- **End-to-end (Playwright):** every user story touched by the work order. E2E tests are named after the story, e.g. `us-03-never-lose-work.spec.ts`.
- E2E tests read application state only through the test hook `window.__ANNOTATOR_TEST__`, which exists only in builds with `VITE_TEST_HOOKS=1` and is never present in production builds.
- Tests are deterministic: no real network, no wall-clock sleeps where an event can be awaited, seeded randomness, synthetic fixtures.
- Mocks are allowed only at true boundaries (network in frontend unit tests, the filesystem clock). Never mock the thing being tested.
- **Evidence vocabulary in reports** — use exactly these words:

| Word | Meaning |
|---|---|
| PASSED | Ran and passed. |
| FAILED | Ran and failed. |
| SKIPPED | Collected but skipped (state why). |
| NOT RUN | Not executed (state why). |
| BLOCKED | Could not be executed because of an environment problem the agent could not fix (state what). |
| OUT OF SCOPE | Deliberately not executed because the work order excludes it. |

> **A skipped test is not a passing test. A test that was not run is not evidence.** "All tests passed" is allowed only if it literally means every test in `make check` (and `make e2e` when required) passed.

---

## 11. Dependency policy

Approved dependencies may be added without discussion. Pin exact versions through lockfiles (`pnpm-lock.yaml`, `uv.lock`). Use the current stable release at the time of adding, and verify APIs against the official documentation, not memory.

| Area | Approved |
|---|---|
| Frontend runtime | `react`, `react-dom`, `react-router`, `konva`, `zustand`, `immer`, `@radix-ui/*`, `idb`, `openapi-fetch`, `ajv`, `uuid` (v7 IDs), `@tanstack/react-virtual`, `clsx` |
| Frontend dev | `vite`, `typescript`, `tailwindcss` (+ its Vite plugin/PostCSS setup), `vitest`, `@vitest/coverage-v8`, `jsdom`, `@testing-library/*`, `@playwright/test`, `fast-check`, `eslint` (+ `typescript-eslint`, `eslint-plugin-react-hooks`, `eslint-plugin-boundaries`), `prettier`, `openapi-typescript` |
| Backend runtime | `fastapi`, `uvicorn`, `pydantic`, `pydantic-settings`, `sqlalchemy`, `alembic`, `pillow`, `argon2-cffi`, `python-multipart`, `jsonschema`, `typer` |
| Backend dev | `pytest`, `pytest-cov`, `httpx`, `ruff`, `mypy`, `hypothesis`, `pycocotools` (export validation tests only) |
| Tooling | Caddy (official image), `oasdiff` (CI), Docker, Docker Compose |

Anything else: allowed only if justified in the PR ("New dependencies": what, why, why not an approved one, license). The strategic review may reject it. **No new runtime dependency in `frontend/src/core/` at all**, except `immer`, `ajv` and `uuid`.

---

## 12. Documentation contract

- Behavior change → update the relevant doc in the same PR: `README.md` (quickstart), `docs/user-guide.md` (keymap, workflows), `docs/operations.md` (deploy, backup, restore), `docs/api.md` (only if conventions change), `CHANGELOG.md` (one line per PR under "Unreleased").
- The cheat-sheet overlay and `docs/user-guide.md` keymap are generated from or checked against `frontend/src/input/keymap.ts`; they must not drift.
- State limitations honestly. Words like "production-ready", "complete", "fully supported", "secure" are forbidden in docs and reports unless the human lead approved a release with that claim. The Day-1 release is "alpha".
- Requirement IDs are referenced in code only where they clarify intent (test names, a comment above a non-obvious rule). Do not litter code with IDs.

---

## 13. Security and data

- HTTPS only (Caddy; internal CA certificates for local and test use).
- Passwords: Argon2id. Session tokens: 256-bit random, only their SHA-256 hash stored. Cookie: `HttpOnly`, `Secure`, `SameSite=Lax`, path `/`.
- State-changing requests with an `Origin` header that is not our origin are rejected (403).
- Uploads: validated by content with Pillow (not by extension or client MIME), size-limited (`MAX_UPLOAD_BYTES`, default 200 MB), pixel-limited (`MAX_IMAGE_PIXELS`, default 100,000,000), formats JPEG, PNG, WebP only.
- Annotation payload limit: 5 MB, 20,000 nodes.
- Configuration via environment variables only (`pydantic-settings`), documented in `.env.example` with placeholders. No defaults that are secrets.
- **Safety scan before every PR** (paste the output summary into the report):
  ```bash
  git diff --check origin/main...HEAD
  git diff origin/main...HEAD | grep -inE "(api[_-]?key|secret|password|passwd|token|bearer|BEGIN (RSA|EC|OPENSSH) PRIVATE KEY)" || echo "no matches"
  ```
  Every match must be explained in the report (e.g. a placeholder or a variable name).
- If a real secret appears anywhere (output, files, logs): stop, do not commit, report.

---

## 14. Definition of done (per PR)

A work order is done only when **all** are true:

- [ ] Every acceptance criterion in the work order is met and mapped to evidence (test name, command output or file).
- [ ] `make check` PASSED in the VM; `make e2e` PASSED when the work order requires it.
- [ ] New and changed behavior is covered by tests that would fail if it broke.
- [ ] No invariant (§5) violated; no forbidden action (§6) taken.
- [ ] Docs and `CHANGELOG.md` updated per §12.
- [ ] Generated files regenerated, not hand-edited.
- [ ] Only files related to the work order changed.
- [ ] Safety scan run and explained.
- [ ] PR opened with the complete report (§15). Not merged.

---

## 15. Final report (PR body)

Use `.github/pull_request_template.md`. Required sections:

```markdown
## Work order
WO-<id> — <title>. Requirements: <IDs>.

## Summary
What changed, in 3–8 bullets, in domain language where possible.

## Acceptance criteria → evidence
| Criterion | Evidence (test name / command / file) | Status |

## Tests
| Command | Result (PASSED/FAILED/SKIPPED/NOT RUN/BLOCKED/OUT OF SCOPE) | Notes |

## Files changed
Grouped by area, one line of purpose each.

## Decisions made
Small ambiguities resolved and why.

## Local setup performed
Tools/packages installed in the VM; what became part of `make setup`.

## New dependencies
Name, version, why, license — or "none".

## Documentation impact
Docs changed — or why none were needed.

## Safety confirmations
- Safety scan output summary and explanation of matches.
- No secrets, no real data, no unrelated files, no skipped test reported as passed.

## Known limitations
## Follow-up recommended
## Deviations from the work order
Anything done differently from the work order, and why — or "none".
```

---

## 16. Performance discipline

- Never allocate or re-render React per pointer move; pointer handling goes through `tools` → `render` imperatively, batched with `requestAnimationFrame`.
- Autosave serialization and network run off the interaction path (INV-5).
- Any work order touching `render/`, `tools/` or `sync/` reports the numbers from `/dev/bench` (see `frontend/AGENTS.md`) before and after.

---

## 17. Changing the law

- `AGENTS.md`, `CLAUDE.md`, layered `AGENTS.md` files, the annotation schema and ADRs change only through a work order that says so, prepared by the strategic model and approved by the human lead.
- Recurring review corrections become new rules here. Rules that agents repeatedly misread get rewritten, not repeated.
- An architectural change requires a new ADR in `docs/adr/NNNN-title.md` (context, decision, consequences, alternatives).
