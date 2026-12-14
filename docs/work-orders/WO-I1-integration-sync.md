# WO-I1 — Integration: login, projects, images, autosave/outbox, navigation

- **Branch:** `wo-i1/integration`
- **Depends on:** WO-B3 and WO-F4 (both merged)
- **Requirements:** FR-AUTH-1, FR-PROJ-1…3 (UI), FR-IMG-1…7 (UI), FR-SAVE-1, -2, -3, -6, FR-EDIT-2 (cross-image paste), NFR-REL-1, NFR-REL-3, NFR-PERF-3, NFR-PERF-4, NFR-PERF-5, INV-4, INV-5, INV-6, US-3, US-5, US-6, US-8, US-10 (conflict detection; no leases)

## Current verified state
Backend complete for Day-1 (auth, projects, taxonomy, images, annotations with revisions/idempotency, export). Frontend editor complete in the sandbox (all tools, layer tree, palette, properties, adjustments). The generated client in `frontend/src/sync/api/generated/` is current. Verify both.

## Goal
The real product loop: log in → pick a project → upload images → annotate with automatic, loss-proof saving → mark done and jump to the next image instantly.

## Scope (rules: `frontend/AGENTS.md` F6, F7)
1. **API client wrapper** (`sync/api/client.ts`): cookies, request ID header, typed errors from the backend error body, `401` handling hook.
2. **Routes and pages** (`app/`): `/login`; `/projects` (list; admin: create, rename, archive); `/projects/:projectId` (image grid with thumbnails, status badges, status filter, stats, upload area, export buttons for admin, link to taxonomy editor); `/projects/:projectId/labels` (admin taxonomy editor: table/tree with name, parent, color picker, hotkey, archive/revive, save with version conflict handling); `/projects/:projectId/images/:imageId` (the editor from WO-F4 with the real image, real taxonomy and real document). Logged-out users are redirected to `/login` and back afterwards.
3. **Upload UI:** file picker and drag-and-drop of many files; 4 parallel uploads; per-file progress, result (new / duplicate / failed with reason); continues on failure; summary at the end (US-6).
4. **Sync engine** exactly as specified in `frontend/AGENTS.md` F6: IndexedDB outbox and backups stores, debounce and triggers, `If-Match` + `Idempotency-Key`, retry/backoff, `401` pause, `409` conflict, startup replay, open-from-outbox rule.
5. **Save indicator** in the top bar with the four states; tooltip with the last saved time and pending count.
6. **Conflict banner** (non-modal): "Someone else saved this image (by <user>, <time>)." Buttons "Keep mine" / "Load theirs"; "Load theirs" stores my version in `backups` first and says where it is.
7. **Navigation:** top bar shows filename, position (n / total in the current filter), status; `A`/`D` and `←`/`→` (canvas focused) go to previous/next (`/next` endpoint, current filter); `Mod+Enter` marks done and goes to the next `todo`; a skip action with a reason field (`skipped`). Switching images flushes the outbox entry for the current image to the queue first (does not wait for the network).
8. **Prefetch** the next 3 images (image decode + annotation document) into an in-memory cache; the editor opens a prefetched image without a loading state (NFR-PERF-3).
9. **Cross-image paste:** the clipboard from WO-F3 pastes into another image of the same project; label IDs are preserved; geometry is clamped to the new image.
10. **Version banner** from `/version.json` (F6).

## Non-goals
No leases/takeover, no revision-history UI, no attributes, no user management UI, no SSO, no YOLO/VOC.

## Tests required
- Unit: outbox state machine (replace unsent entry, wait behind in-flight, backoff schedule, 409 stops retries, 401 pauses, startup replay order), save-indicator state derivation, navigation helpers.
- E2E against the Compose stack (admin and annotator users created by a test fixture script through the CLI):
  - `us-03-never-lose-work.spec.ts`: set the browser context offline, make 20 changes, close the page, reopen online → all 20 changes on the server (verify through the API).
  - `us-05-fast-flow.spec.ts`: `Mod+Enter` marks done and shows the next `todo` image; with prefetch, the next image's document is available within 300 ms (measure via test hook timestamps).
  - `us-06-upload.spec.ts`: upload 30 generated images including one duplicate and one invalid file; correct per-file results; duplicates not stored twice.
  - `us-08-taxonomy.spec.ts`: admin builds a 2-level taxonomy with hotkeys; renaming a class updates the palette and does not change stored documents.
  - `us-10-conflict.spec.ts`: two browser contexts edit the same image; the second save shows the conflict banner; "Keep mine" and "Load theirs" both behave as specified and nothing is lost (backup present).
  - Login redirect, logout, annotator cannot see admin controls.
- Re-run the bench: no regression > 10 %.

## Acceptance criteria
1. `make check` and `make e2e` PASSED.
2. US-3, US-5, US-6, US-8, US-10 PASSED.
3. INV-5 evidence: a test that blocks the network (route interception with a 10 s delay) shows drawing and undo still respond within one frame.
4. Production build contains no test hook.

## Documentation
`README.md` (first run: create admin, log in, create project, upload), `docs/user-guide.md` (projects, upload, saving states, conflicts, navigation, done/skip). `CHANGELOG.md`.

## Workflow and report
`AGENTS.md` §8 and §15.
