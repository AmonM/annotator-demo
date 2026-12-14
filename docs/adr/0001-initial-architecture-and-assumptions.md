# ADR-0001: Initial architecture, stack and working assumptions

- **Status:** Accepted (assumptions A-1…A-8 pending confirmation by the domain expert)
- **Date:** 2026-12-14
- **Deciders:** Human lead (domain owner); strategic model (proposal)

## Context

We need a professional, self-hosted, browser-based image annotation tool for domain experts. It must be ergonomic and fast, never lose work, and allow backend updates while annotators are working. The first release has to be produced in one day of orchestrated agentic programming (OAP), so the architecture must be boring, well known to coding agents, and sliceable into independent PRs. The domain expert chose to proceed with the strategic model's defaults rather than run a longer discovery round; the open questions from `SPECIFICATION.md` §C4 became working assumptions.

## Decision

1. **Thick client, thin stateless backend.** All interaction logic runs in the browser. The backend authenticates, validates, stores, serves and exports.
2. **Frontend:** TypeScript, React, Vite; Konva used imperatively behind a render adapter; Zustand + Immer with patch-based undo/redo; Radix UI + Tailwind; IndexedDB outbox.
3. **Backend:** Python, FastAPI, Pydantic v2, synchronous SQLAlchemy 2, Alembic, Pillow, Uvicorn. Typed OpenAPI is generated and committed; the TypeScript client is generated from it.
4. **Persistence:** SQLite in WAL mode; one versioned JSON annotation document per image, with an append-only revision table. Images stored content-addressed on the filesystem.
5. **Annotation format:** `shared/annotation-schema/annotation-document.v1.schema.json` plus structural invariants S-1…S-8. Coordinates in image pixel space of the displayed (EXIF-oriented) image, COCO-compatible convention.
6. **Zero-disruption deploys:** Caddy proxies `/api` to two identical backend instances (`backend-blue`, `backend-green`) with active health checks. A deploy replaces them **one at a time** (rolling over two instances): the idle-capable instance is updated and must become ready before the other one is gracefully stopped and updated. Clients additionally hold every change in an IndexedDB outbox and retry idempotent, revision-guarded saves, so a request lost during a switch is resent. Migrations are expand → contract only.
7. **Frontend deploys:** hashed assets, last 5 releases kept, atomic symlink switch, non-blocking "new version" banner.
8. **Day-1 scope** is the `v0.1.0-alpha` subset defined in `AGENTS.md` §3.

## Working assumptions

| ID | Assumption |
|---|---|
| A-1 | 8-bit JPEG/PNG/WebP up to about 50 MP. No 16-bit, TIFF, DICOM, gigapixel. |
| A-2 | At most about 10 concurrent annotators on one server. |
| A-3 | Local username/password accounts. |
| A-4 | Vector shapes only; no pixel masks. |
| A-5 | One annotator per image at a time; conflicts detected, not merged. |
| A-6 | English UI, strings externalized. |
| A-7 | Data treated as confidential: no external runtime services. |
| A-8 | Single Linux server with Docker Compose. |

## Consequences

- Positive: few moving parts; every layer is mainstream and well documented; frontend and backend tracks can be built in parallel once the skeleton and schema exist; the document-per-image model makes saving, versioning and exporting simple.
- Negative: SQLite limits write concurrency (acceptable under A-2); saving whole documents costs bandwidth for very large documents (acceptable below the 5 MB limit); no tiling means very large images are slow (excluded by A-1).
- Revisit when: any assumption A-1…A-5 turns out false; documents regularly exceed 1 MB; more than one server is needed.

## Alternatives considered

| Option | Why not now |
|---|---|
| Fabric.js | Heavier object model, weaker fit for scene-graph diffing. |
| PixiJS (WebGL) | Faster at extreme shape counts but needs custom hit-testing and transform tooling. Revisit if NFR-PERF-1 fails. |
| OpenSeadragon / tiled rendering | Only needed for gigapixel images (excluded by A-1). |
| PostgreSQL from the start | Extra service to operate; no Day-1 benefit. Portable SQL keeps the switch cheap. |
| Caddy admin-API upstream switching (true blue/green) | Works, but rolling over two health-checked instances needs no runtime proxy reconfiguration and is easier to test. |
| Kubernetes / load balancer | Over-engineered for a single server. |
| Django / server-rendered UI | The product is an interactive editor; server rendering adds nothing. |
| CRDT / real-time collaboration | Not needed under A-5; large complexity cost. |
| One DB row per shape | More write traffic and migrations; whole-document saves are simpler and atomic. |
