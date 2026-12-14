# WO-B2 — Images: upload, storage, thumbnails, EXIF, list, status, queue

- **Branch:** `wo-b2/images`
- **Depends on:** WO-B1 (merged)
- **Requirements:** FR-IMG-1 (backend), FR-IMG-2, FR-IMG-3 (data), FR-IMG-4 (next), FR-IMG-6, FR-IMG-7, FR-IMG-10, FR-PROJ-3 (image counts), NFR-SEC-2, INV-1, INV-2

## Current verified state
WO-B1 merged: database with all Day-1 tables including `images`, auth, roles, projects, taxonomy, CLI. Verify the `images` columns (`width`, `height` = displayed size, `exif_orientation`, `has_display_copy`).

## Goal
Images can be uploaded into a project, are stored safely and deduplicated, are served fast with correct orientation, and can be listed, filtered, navigated and given a workflow status.

## Scope
1. **Storage service** per `backend/AGENTS.md` B6: content-addressed originals, display copies only when EXIF orientation ≠ 1, JPEG thumbnails (long side 256 px, quality 80), atomic writes.
2. **`POST /api/v1/projects/{id}/images`** (any authenticated user; multipart field `file`, one file per request):
   - stream to a temp file while hashing (SHA-256) and enforcing `MAX_UPLOAD_BYTES` (413);
   - validate with Pillow (`verify()` then reopen), allowed formats JPEG/PNG/WebP (415), `MAX_IMAGE_PIXELS` (413 `image_too_large`), corrupted file (422 `invalid_image`);
   - read EXIF orientation; compute displayed width/height; create display copy if needed;
   - duplicate within the project (same SHA-256): return **200** with the existing image and `"duplicate": true`; new: **201** with `"duplicate": false`;
   - response: image metadata (`id, projectId, originalFilename, mimeType, width, height, sizeBytes, sha256, status, uploadedAt, uploadedBy, hasDisplayCopy`).
3. **`GET /api/v1/projects/{id}/images`** — cursor pagination ordered by `(uploaded_at, id)`, filter `?status=todo|in_progress|done|skipped` (repeatable).
4. **`GET /api/v1/images/{id}`**, **`PATCH /api/v1/images/{id}`** — status change (`todo`, `in_progress`, `done`, `skipped` with required `skipReason` ≤ 500 chars; any other transition allowed).
5. **`GET /api/v1/images/{id}/file`** (display copy if present, else original) and **`/thumbnail`** — correct `Content-Type`, `ETag` = SHA-256 (of the served file), `Cache-Control: private, max-age=31536000, immutable`, `304` on `If-None-Match`.
6. **`GET /api/v1/images/{id}/next?status=todo&direction=forward|backward`** — next/previous image in queue order within the project, optionally filtered by status, **wrapping around** once; `204` when none qualifies.
7. **`GET /api/v1/projects/{id}/stats`** — `{imagesByStatus: {todo, in_progress, done, skipped}, total}` (regions per class are added in WO-B3; reserve the field name `regionsByLabel` as an empty object now).
8. Regenerate OpenAPI and client.

## Non-goals
No annotation endpoints, no bulk server-side import, no image deletion, no TIFF/16-bit, no tiling, no assignment.

## Tests required
- Upload: JPEG, PNG, WebP accepted; GIF/BMP/text rejected 415 even with a `.jpg` name; oversize 413; decompression-bomb dimensions 413; truncated file 422; duplicate returns 200 + `duplicate: true` and no second file on disk.
- EXIF: a JPEG with orientation 6 (generated in the test) → displayed width/height are swapped relative to the raw pixel size, `hasDisplayCopy: true`, `/file` returns the rotated copy (check its size), the original file on disk is byte-identical to the upload.
- Atomicity: a simulated failure mid-write leaves no file at the final path.
- Listing, pagination, status filter, `next` forward/backward/wrap/204.
- Caching headers and 304.
- 401 without session, 404 for an image of another project ID path.

## Acceptance criteria
1. `make check` PASSED; coverage targets met.
2. INV-2 proven by test: originals are never modified.
3. Uploading the same file twice stores it once.
4. OpenAPI regenerated and committed.

## Documentation
`docs/operations.md` (storage layout, env vars) if present; `.env.example`; `CHANGELOG.md`.

## Workflow and report
`AGENTS.md` §8 and §15.
