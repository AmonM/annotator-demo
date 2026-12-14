# WO-B3 — Annotations: save/load, revisions, conflicts, export

- **Branch:** `wo-b3/annotations-export`
- **Depends on:** WO-B2 (merged)
- **Requirements:** FR-SAVE-1 (server side), FR-SAVE-5 (API), FR-SAVE-6 (server side), FR-AUTH-3, FR-EXP-1, FR-EXP-2, FR-PROJ-3 (regions per class), INV-3, INV-6, US-9

## Current verified state
WO-B2 merged: images can be uploaded, listed, served, navigated. Tables `annotation_documents` and `annotation_revisions` exist (from WO-B1) but have no endpoints.

## Goal
The server side of "never lose work": validated, revision-guarded, idempotent saves with full history; plus exports that ML engineers can load directly.

## Scope
1. **Validation module** (`app/schemas/`) per `backend/AGENTS.md` B9: JSON Schema from `shared/annotation-schema/` + structural invariants S-1…S-8 + project label check (S-6). `imageId` in the payload must equal the path image ID.
2. **`GET /api/v1/images/{id}/annotations`** → `{revision, document, updatedAt, updatedBy}` with `ETag: "<revision>"`; revision 0 and the minimal document when none exists.
3. **`PUT /api/v1/images/{id}/annotations`** per `backend/AGENTS.md` B4:
   - headers `If-Match` (428 if missing, 400 if malformed) and `Idempotency-Key` (400 if missing; 1–128 chars);
   - body: the document (payload limit 5 MB → 413);
   - idempotency check first (same key + same `payload_sha256` → original response; same key + different hash → 422 `idempotency_key_reused`);
   - then validation (422), then the guarded update in one transaction: insert/update `annotation_documents`, append `annotation_revisions` (`revision`, payload, `created_by`, `created_at`, `idempotency_key`, `payload_sha256`);
   - mismatch → 409 `revision_conflict` with `details: {currentRevision, updatedBy, updatedAt}`;
   - success → 200 `{revision, updatedAt}` and `ETag`;
   - first successful save of an image in status `todo` sets `in_progress`.
4. **`GET /api/v1/images/{id}/annotations/revisions`** (list: revision, createdAt, createdBy, sizeBytes, regionCount) and **`/revisions/{revision}`** (full payload).
5. **Stats:** `regionsByLabel` in `GET /projects/{id}/stats` (counts of regions per label ID, plus `unlabeled`), computed from current documents.
6. **Export** `GET /api/v1/projects/{id}/export?format=native|coco` (admin), streamed, `Content-Disposition: attachment`:
   - **native:** `{format: "annotator-native", formatVersion: 1, exportedAt, project, labels (full taxonomy incl. archived), images: [{image metadata, revision, document}], coordinateConvention: "pixel-corner-origin, displayed (EXIF-oriented) image"}`;
   - **COCO:** per `shared/annotation-schema/README.md` §6. `images` with integer IDs (stable mapping order by `(uploaded_at, id)`; include `annotator_image_id`), `file_name` = original filename, displayed `width/height`; `categories` from non-archived **and** archived classes actually used, `name` = full path joined with `/`, `supercategory` = parent name or `""`; `annotations` with integer IDs, `segmentation` (list of one flat polygon), `bbox`, `area` (polygon area via shoelace), `iscrowd: 0`, extra field `annotator: {regionId, groupPath: [{id, name}], name, notes}`; `info.annotator.skipped` counts for polylines, points and unlabeled regions; circles/ellipses as 64-vertex polygons; rotated rects as 4 rotated corners.
7. Regenerate OpenAPI and client.

## Non-goals
No leases, no merging, no revision restore endpoint (restoring = PUT of an old payload by the client, later), no YOLO/VOC, no import.

## Tests required
- Both schema examples in `shared/annotation-schema/examples/` save successfully.
- Every structural invariant S-1…S-5 violated in its own test → 422 with a useful path.
- Unknown label ID → 422; archived label → accepted.
- 428/400 for missing headers; 409 on stale revision with correct details; idempotent replay returns identical response and creates no new revision; reused key with different body → 422.
- **Concurrency:** two threads PUT with the same base revision and different keys → exactly one 200, one 409 (run against a real SQLite file in WAL mode).
- Status transition `todo` → `in_progress` on first save only.
- Revisions list/get.
- Export native round trip: every document in the export validates against the schema.
- Export COCO: loads with `pycocotools.coco.COCO`; bbox and area of a known rect/polygon/circle are numerically correct (tolerance 1e-6 for rect/polygon, 1 % for circle area); rotated rect corners correct; polylines/points/unlabeled counted in `skipped`.
- Annotator role → 403 on export.

## Acceptance criteria
1. `make check` PASSED; coverage targets met for `schemas/` and `export/`.
2. INV-6 proven: retries are safe (idempotency test) and stale writes are refused (conflict + concurrency tests).
3. COCO export loads in pycocotools (US-9).
4. OpenAPI regenerated and committed.

## Documentation
`docs/api.md` short section on save semantics (headers, status codes) for client authors; `CHANGELOG.md`.

## Workflow and report
`AGENTS.md` §8 and §15.
