# Product Specification — Web Image Annotation Tool for Computer Vision

| Field | Value |
|---|---|
| Working name | **Annotator** (placeholder — rename freely) |
| Document status | v0.2 — aligned with `AGENTS.md` and ADR-0001 (Day-1 alpha scope, rolling deploy, EXIF handling) |
| Date | 2026-12-14 |
| Audience | Product owner, human reviewers, and coding agents in the orchestrated agentic programming (OAP) cycles |
| Related documents | `AGENTS.md` / `CLAUDE.md` (project constitution: binding rules for agents, Day-1 scope), `shared/annotation-schema/` (annotation format), ADRs in `docs/adr/`, work orders in `docs/work-orders/` |

> **How to read this document.**
> Part A describes **what** we are building and **why** (product, users, requirements, acceptance criteria). It is technology-neutral.
> Part B describes **how** we propose to build it (stack, architecture, data model, API, deployment).
> Part C covers the delivery plan, scope boundaries and open questions.
> Every requirement has a stable ID (`FR-…`, `NFR-…`, `US-…`). Agents must reference these IDs in tasks, commits, PRs and tests.
> Keywords **MUST**, **SHOULD**, **MAY** are used as in RFC 2119.

---

# Part A — Product

## A1. Problem statement

We have a large, continuous volume of images that must be annotated by humans for computer-vision projects. The annotators are **domain experts** — their time is expensive, and they are not tool specialists. Existing tools are either too generic, too slow on real data, clumsy for complex structured annotations, or cannot be hosted and controlled by us.

We need our own **professional, browser-based annotation tool**, running on our own server, that feels like a fast vector-drawing application but is purpose-built for annotation: precise regions, labels, names, and hierarchical grouping, saved reliably to a backend database.

## A2. Product vision

> A domain expert opens a browser, gets the next image, and annotates it at the speed of thought — keyboard-driven, never waiting, never losing work — while the backend can be updated underneath them without them noticing.

## A3. Goals

| ID | Goal |
|---|---|
| G-1 | **Ergonomics first.** Minimize clicks, mouse travel and mode confusion. Every frequent action has a keyboard shortcut. |
| G-2 | **Speed.** Smooth pan/zoom and drawing on realistic images with hundreds to thousands of regions. Instant transition to the next image. |
| G-3 | **Zero data loss.** Work is saved automatically and survives network drops, browser refreshes and backend restarts. |
| G-4 | **Zero-disruption backend updates.** The backend can be redeployed while annotators are working, without errors or lost edits. |
| G-5 | **Structured annotations.** Regions can be named, labeled, overlapped, and organized into nested groups (group/ungroup), like layers in a vector editor. |
| G-6 | **Self-hosted.** Runs entirely on our server; data never leaves our infrastructure. |
| G-7 | **Agent-friendly codebase.** Clear module boundaries, typed contracts, high test coverage, so OAP cycles can extend it safely. |

## A4. Non-goals (for the MVP)

- Not a general-purpose illustration or vector-design tool (no fills/gradients/typography as artwork).
- No video annotation, 3D/point-cloud annotation, or text/NLP annotation.
- No model training inside the tool.
- No pixel-level brush/mask painting in the MVP (planned for Phase 2, see C2).
- No multi-tenant SaaS features (billing, organizations, public sign-up).
- No load balancing / horizontal scaling across machines in the MVP. Single server is the target.

## A5. Users and personas

| Persona | Description | Primary needs |
|---|---|---|
| **Domain Expert Annotator** (primary) | Specialist (e.g. clinician, biologist, engineer, inspector). Annotates for hours. Knows the domain deeply, not the tool. | Speed, precision, low cognitive load, keyboard flow, trust that work is saved, good image visibility (zoom, contrast). |
| **Project Lead** | Defines what is annotated: label taxonomy, attributes, image sets. | Set up projects and labels, load images, see progress, export results. |
| **Administrator** | Runs the server. | Simple deployment, safe updates, backups, user accounts. |
| **ML Engineer** (consumer) | Uses exported annotations. | Clean, consistent, standard export formats with exact coordinates. |

In the MVP, Project Lead and Administrator may be the same person; roles are enforced minimally (see FR-AUTH).

## A6. Core concepts (glossary)

| Term | Meaning |
|---|---|
| **Project** | A container for a set of images, a label taxonomy, and their annotations. |
| **Image** | A raster image belonging to a project. Shown as the background of the canvas. Never modified. |
| **Region** (Shape) | A single geometric annotation on an image: rectangle, polygon, circle, ellipse, polyline or point. |
| **Label class** | A category from the project's taxonomy (e.g. `Vehicle › Car`). Has a color and optional hotkey. |
| **Label taxonomy** | The hierarchical tree of label classes defined per project. |
| **Attribute** | A typed property attached to a region or group (e.g. `occluded: boolean`, `severity: low/med/high`), defined per label class. |
| **Group** | A named node that contains regions and/or other groups. Groups nest to any depth and may carry their own label. |
| **Annotation document** | The complete set of regions and groups for one image (the "scene graph"), saved as one versioned unit. |
| **Layer tree** | The UI representation of the annotation document's hierarchy (like layers in Figma/Illustrator). |
| **Image status** | Workflow state of an image: `todo`, `in_progress`, `done`, `skipped`. |
| **Lease** | A short-lived soft lock telling others that a user is currently editing an image. |

## A7. Functional requirements

Priority: **P1** = MVP must-have, **P2** = next phase, **P3** = later.

### A7.1 Canvas and image viewing

| ID | Requirement | Pri |
|---|---|---|
| FR-VIEW-1 | The selected image MUST be shown as the canvas background, at its native pixel resolution, with all regions overlaid on top. | P1 |
| FR-VIEW-2 | Zoom MUST be supported with mouse wheel (zoom to cursor), keyboard (`+`/`-`), "fit to screen" (`F`) and "100%" (`0`). Range at least 5 %–3200 %. | P1 |
| FR-VIEW-3 | Pan MUST be supported by holding `Space` + drag, middle-mouse drag, and the Pan tool. | P1 |
| FR-VIEW-4 | All annotation coordinates MUST be stored in **image pixel coordinates** (float, origin top-left), independent of zoom and screen. | P1 |
| FR-VIEW-5 | The status bar MUST show the cursor position in image pixels, current zoom, and the count of selected regions. | P1 |
| FR-VIEW-6 | Non-destructive display adjustments MUST be available: brightness, contrast, gamma, invert. They affect display only, never the image or the data. Reset with one action. | P1 |
| FR-VIEW-7 | Region display options: global opacity of fills, outline-only mode, hide all regions temporarily (hold key), show/hide per label class. | P1 |
| FR-VIEW-8 | At high zoom, pixels MUST render crisp (nearest-neighbour), so experts can judge exact boundaries. | P1 |
| FR-VIEW-9 | Very large images (gigapixel, e.g. whole-slide or aerial) are viewed via tiled, multi-resolution rendering. | P2 |
| FR-VIEW-10 | Additional formats: 16-bit TIFF, multi-channel, DICOM — dependent on open question OQ-1. | P2 |

### A7.2 Drawing tools (tool palette)

| ID | Requirement | Pri |
|---|---|---|
| FR-TOOL-1 | **Select / Move** tool: click to select, drag to move, marquee (rubber-band) selection, `Shift`+click to add/remove from selection. | P1 |
| FR-TOOL-2 | **Rectangle** tool: drag to draw. `Shift` constrains to square. `Alt` draws from center. | P1 |
| FR-TOOL-3 | **Polygon** tool: click to add vertices; close by clicking the first vertex, pressing `Enter`, or double-click. `Backspace` removes the last vertex while drawing. `Esc` cancels. `Shift` constrains segments to 45° increments. | P1 |
| FR-TOOL-4 | **Circle** tool: drag from center to radius. **Ellipse** tool: drag bounding box; `Shift` makes it a circle. | P1 |
| FR-TOOL-5 | **Polyline** tool (open path), same interaction as polygon without closing. | P1 |
| FR-TOOL-6 | **Point** tool: single click places a point. | P1 |
| FR-TOOL-7 | **Pan** tool (also temporarily via `Space`). | P1 |
| FR-TOOL-8 | **Vertex edit**: on a selected polygon/polyline, drag vertices; click an edge to insert a vertex; `Alt`+click (or `Delete` on a selected vertex) removes a vertex. | P1 |
| FR-TOOL-9 | **Transform handles**: resize and rotate selected rectangles, ellipses and groups. Rectangles and ellipses support rotation. | P1 |
| FR-TOOL-10 | After drawing a region, the tool SHOULD stay active (configurable) so the expert can draw the next region of the same class immediately. | P1 |
| FR-TOOL-11 | The currently active label class is applied automatically to newly drawn regions. | P1 |
| FR-TOOL-12 | Freehand polygon: drag to trace a boundary, simplified automatically to a polygon with adjustable tolerance. | P2 |
| FR-TOOL-13 | Brush / eraser for pixel masks. | P2 |
| FR-TOOL-14 | Keypoints with skeleton templates (e.g. pose). | P2 |
| FR-TOOL-15 | Snapping to existing vertices/edges (shared boundaries between adjacent polygons). | P2 |
| FR-TOOL-16 | Model-assisted tools (e.g. click-to-segment, pre-annotation from a model). | P3 |

### A7.3 Editing operations

| ID | Requirement | Pri |
|---|---|---|
| FR-EDIT-1 | **Undo / redo** for every change to the annotation document (create, delete, move, reshape, rename, relabel, group, ungroup, reorder, attribute change). History depth at least 200 steps per image session. | P1 |
| FR-EDIT-2 | Delete, copy, paste (at same coordinates or at cursor), duplicate. Paste MUST work across images within the same project. | P1 |
| FR-EDIT-3 | Nudge selected regions with arrow keys (1 image px), `Shift`+arrow (10 image px). | P1 |
| FR-EDIT-4 | Z-order: bring forward / send backward / to front / to back. Regions MAY overlap freely. | P1 |
| FR-EDIT-5 | Lock a region or group (cannot be selected on canvas or modified until unlocked). | P1 |
| FR-EDIT-6 | Hide / show a region or group (visibility toggle; hidden regions are still saved). | P1 |
| FR-EDIT-7 | Select all (`Ctrl/Cmd+A`), select all of the same label class, invert selection. | P1 |
| FR-EDIT-8 | Clicking on overlapping regions: repeated clicks at the same spot cycle through the regions stacked under the cursor. | P1 |

### A7.4 Naming, labeling and attributes

| ID | Requirement | Pri |
|---|---|---|
| FR-LABEL-1 | Every region and group MUST have: a unique ID, an optional **name** (free text), a **label class** (or "unlabeled"), and optional **notes**. | P1 |
| FR-LABEL-2 | The label palette shows the project's taxonomy with colors. The first nine classes (configurable order) are bound to keys `1`–`9`. Pressing a number key applies that class to the current selection, or sets it as the active class when nothing is selected. | P1 |
| FR-LABEL-3 | A quick label search (`L` or `/`) opens a type-ahead list of all classes, including nested ones. | P1 |
| FR-LABEL-4 | Region color is derived from its label class. The default palette MUST be color-blind-safe and distinguishable on typical images. | P1 |
| FR-LABEL-5 | Per-class **attributes** of types boolean, enum (single choice), number, and text are editable in the properties panel. Required attributes are flagged if missing. | P1 |
| FR-LABEL-6 | Rename a region/group inline in the layer tree (double-click or `F2`). | P1 |
| FR-LABEL-7 | The taxonomy is hierarchical (classes have parent classes). | P1 |
| FR-LABEL-8 | Auto-naming option: new regions are named `<class> <n>` automatically (e.g. `Cell 14`). | P2 |

### A7.5 Hierarchy and grouping

| ID | Requirement | Pri |
|---|---|---|
| FR-GROUP-1 | Selected regions and/or groups can be **grouped** (`Ctrl/Cmd+G`) into a new group. Groups nest to arbitrary depth. | P1 |
| FR-GROUP-2 | A selected group can be **ungrouped** (`Ctrl/Cmd+Shift+G`); its children move up one level, keeping their order and geometry. | P1 |
| FR-GROUP-3 | The **layer tree** panel shows the full hierarchy, supports expand/collapse, drag-and-drop to reparent and reorder, multi-select, and stays in sync with canvas selection in both directions. | P1 |
| FR-GROUP-4 | Selecting a group on canvas selects it as a unit; double-click "enters" the group to select individual children (as in vector editors). `Esc` exits. | P1 |
| FR-GROUP-5 | Groups MAY carry their own label class and attributes (e.g. group `Person` containing regions `head`, `left hand`). | P1 |
| FR-GROUP-6 | Moving, hiding, locking or deleting a group applies to all its descendants. | P1 |
| FR-GROUP-7 | Deleting a group asks whether to delete its contents or only the group (ungroup + delete). | P1 |

### A7.6 Images and work queue

| ID | Requirement | Pri |
|---|---|---|
| FR-IMG-1 | The user can **upload images from the browser** (file picker and drag-and-drop, multiple files) into a project. Supported in MVP: JPEG, PNG, WebP. | P1 |
| FR-IMG-2 | Images already stored on the backend are listed per project and opened from there. | P1 |
| FR-IMG-3 | An image list / filmstrip shows thumbnails, filename and status, and can be filtered by status. | P1 |
| FR-IMG-4 | **Next / previous** image with one key (`D`/`A` or `→`/`←` when the canvas has focus). "Next" prefers the next `todo` image. | P1 |
| FR-IMG-5 | The next few images are **prefetched** so switching is effectively instant. | P1 |
| FR-IMG-6 | The user can set image status: mark `done` (`Ctrl/Cmd+Enter` marks done and goes to next), `skipped` with a reason. | P1 |
| FR-IMG-7 | Duplicate uploads (same content) are detected and not stored twice. | P1 |
| FR-IMG-8 | Bulk server-side import from a folder on the server. | P2 |
| FR-IMG-9 | Assignment of images to specific annotators; review/approval workflow. | P2 |
| FR-IMG-10 | Images with an EXIF orientation other than 1 are displayed upright. Annotation coordinates always refer to the displayed (orientation-corrected) image; the original file is kept unchanged and a corrected display copy is served. | P1 |

### A7.7 Saving, persistence and concurrency

| ID | Requirement | Pri |
|---|---|---|
| FR-SAVE-1 | Changes are **saved automatically**: debounced (about 1–2 s after the last change), on image switch, and on page hide. No explicit "Save" is required (but `Ctrl/Cmd+S` forces an immediate save). | P1 |
| FR-SAVE-2 | Unsaved changes are first written **locally in the browser** and only removed once the server confirms them. A browser crash, refresh, or network loss MUST NOT lose work. | P1 |
| FR-SAVE-3 | A save indicator always shows the state: `Saved`, `Saving…`, `Offline — changes kept locally`, `Conflict`. | P1 |
| FR-SAVE-4 | When an image is being edited by another user, the tool shows who and opens it read-only by default (soft lock via lease). The user can explicitly take over. | P1 |
| FR-SAVE-5 | The server keeps a revision history of each annotation document (each accepted save is a revision). Restoring an older revision is possible via API in the MVP; UI for it is P2. | P1 |
| FR-SAVE-6 | If a save conflicts with a newer server revision, the user is offered: keep mine (overwrite) or load theirs (my version is kept as a local backup). | P1 |

### A7.8 Projects, taxonomy and export

| ID | Requirement | Pri |
|---|---|---|
| FR-PROJ-1 | Create, rename and archive projects. | P1 |
| FR-PROJ-2 | Edit the project's label taxonomy (add, rename, recolor, reorder, nest, assign hotkeys, define attributes). Renaming a class MUST NOT break existing annotations (references are by ID). | P1 |
| FR-PROJ-3 | Project progress overview: counts of images per status, count of regions per class. | P1 |
| FR-EXP-1 | Export a project in the **native JSON** format (lossless: hierarchy, names, attributes, all shape kinds). | P1 |
| FR-EXP-2 | Export in **COCO** JSON (bounding boxes and polygon segmentations; circles/ellipses converted to polygons; hierarchy flattened with group information kept in extra fields). | P1 |
| FR-EXP-3 | Export YOLO and Pascal VOC; import COCO / native JSON. | P2 |

### A7.9 Users and access

| ID | Requirement | Pri |
|---|---|---|
| FR-AUTH-1 | Users log in with username and password. Sessions persist across browser restarts for a configurable time. | P1 |
| FR-AUTH-2 | Two roles in MVP: `admin` (manage users, projects, taxonomy, export) and `annotator` (annotate assigned/visible projects). | P1 |
| FR-AUTH-3 | Every revision records which user made it and when. | P1 |
| FR-AUTH-4 | SSO / LDAP / OIDC integration. | P2 |

### A7.10 Keyboard and ergonomics

| ID | Requirement | Pri |
|---|---|---|
| FR-KEY-1 | Every frequent action has a shortcut (default map in Appendix 1). Shortcuts are shown in tooltips and in a cheat-sheet overlay (`?`). | P1 |
| FR-KEY-2 | Shortcuts are customizable per user. | P2 |
| FR-KEY-3 | Shortcuts work by physical key position where it matters (e.g. `A`/`D` navigation works on non-US keyboard layouts such as Slovenian, German, French). | P1 |
| FR-KEY-4 | On macOS, `Cmd` replaces `Ctrl`. | P1 |
| FR-KEY-5 | Pen tablet input (pressure ignored, precise pointer) works for all drawing tools. | P2 |

## A8. Non-functional requirements

### A8.1 Performance (measured on reference hardware: a mid-range office laptop from the last 3 years, latest Chrome, 1920×1080 display)

| ID | Requirement |
|---|---|
| NFR-PERF-1 | Pan and zoom MUST stay at ≥ 55 fps with a 24-megapixel image and 1,000 regions (total ≥ 20,000 vertices) visible. |
| NFR-PERF-2 | Visual feedback for drawing and dragging MUST appear within one frame (≤ 16 ms) of pointer movement. |
| NFR-PERF-3 | Switching to a prefetched image, including its annotations, MUST complete in ≤ 300 ms. Non-prefetched: ≤ 1.5 s on the local network for a 10 MB image. |
| NFR-PERF-4 | Autosave MUST never block or stutter the UI (serialization and network off the interaction path). |
| NFR-PERF-5 | Initial app load (cold cache) ≤ 3 s on the local network; warm cache ≤ 1 s. |

### A8.2 Reliability and zero-disruption updates

| ID | Requirement |
|---|---|
| NFR-REL-1 | **No data loss**: any change confirmed visually on the canvas is either on the server or in the browser's local outbox, at all times. |
| NFR-REL-2 | **Backend update without disruption**: deploying a new backend version while users are annotating MUST NOT cause visible errors, lost edits, logouts, or forced reloads. At most the save indicator may briefly show `Saving…`. |
| NFR-REL-3 | **Frontend update without disruption**: deploying a new frontend MUST NOT break open sessions. Users are notified non-intrusively ("New version available — reload when convenient") and are never force-reloaded mid-work. |
| NFR-REL-4 | Old and new backend versions MUST be able to run at the same time against the same database during a deploy (backward-compatible API and database migrations). |
| NFR-REL-5 | The system recovers automatically after a server reboot. |
| NFR-REL-6 | Daily automatic backups of the database and stored images, with a documented and tested restore procedure. |

### A8.3 Usability

| ID | Requirement |
|---|---|
| NFR-UX-1 | A new domain expert can annotate their first image correctly within 10 minutes without training beyond the in-app cheat sheet. |
| NFR-UX-2 | The UI is visually quiet: dark neutral theme by default (does not distort image perception), image area maximized, panels collapsible (`Tab` toggles all panels). |
| NFR-UX-3 | No modal dialogs in the core annotation loop. Confirmation is only asked for destructive, non-undoable actions. |
| NFR-UX-4 | The app is fully keyboard-operable for annotation tasks; focus is always visible. |
| NFR-UX-5 | UI language: English in MVP; all strings externalized for later translation (e.g. Slovenian). |

### A8.4 Platform, security, operability

| ID | Requirement |
|---|---|
| NFR-PLAT-1 | Supported browsers: latest two versions of Chrome, Edge and Firefox. Safari best effort. Desktop only; minimum viewport 1366×768. |
| NFR-PLAT-2 | Runs on a single Linux server with Docker. No external cloud services required. |
| NFR-SEC-1 | HTTPS only. Session cookies `HttpOnly`, `Secure`, `SameSite=Lax`. Passwords hashed with Argon2id. |
| NFR-SEC-2 | Uploads are validated by content (not just extension), size-limited (configurable, default 200 MB), and protected against decompression bombs. |
| NFR-SEC-3 | All API endpoints require authentication except health checks and login. |
| NFR-OPS-1 | Structured JSON logs with request IDs, from backend and proxy. Client-side errors are reported to a backend endpoint. |
| NFR-OPS-2 | Health endpoints for liveness and readiness. Version endpoint returns backend version, API version and DB schema version. |

### A8.5 Maintainability (agentic development)

| ID | Requirement |
|---|---|
| NFR-MAINT-1 | The API contract (OpenAPI) is the single source of truth between frontend and backend; the TypeScript client is generated from it. |
| NFR-MAINT-2 | The annotation domain model (geometry, scene graph, commands) is pure TypeScript with no UI or rendering dependency, with ≥ 90 % unit test coverage. |
| NFR-MAINT-3 | CI blocks merges on lint, type-check, unit tests, end-to-end tests, and breaking API-contract changes. |
| NFR-MAINT-4 | Architecture decisions are recorded as ADRs (`docs/adr/NNNN-title.md`). |

## A9. Key user stories (MVP) with acceptance criteria

**US-1 — Annotate an image with mixed shapes** (FR-TOOL-1…9, FR-LABEL-2)
*As an annotator, I want to draw rectangles, polygons, circles, ellipses, polylines and points with the keyboard-selected label, so that I can mark every relevant structure quickly.*
- Given an open image, when I press `R` and drag, a rectangle with the active label class appears and stays selected.
- When I press `P`, click 5 points and press `Enter`, a closed 5-vertex polygon is created.
- When I press `3`, the selected region's label changes to class #3 and its color updates immediately.
- All coordinates in the saved document are in image pixels and do not change when I zoom.

**US-2 — Organize regions into a hierarchy** (FR-GROUP-1…7)
*As an annotator, I want to group regions into named, nested groups, so that composite objects (e.g. a person and their parts) are represented as one structure.*
- Selecting 3 regions and pressing `Ctrl+G` creates a group containing them; it appears in the layer tree with the 3 as children.
- A group can be placed inside another group by drag-and-drop in the layer tree.
- `Ctrl+Shift+G` on a group removes it and keeps its children at the parent level, in the same order and position.
- All of the above can be undone and redone.

**US-3 — Never lose work** (FR-SAVE-1…3, NFR-REL-1)
*As an annotator, I want my work saved continuously, so that I never think about saving.*
- After a change, the indicator shows `Saving…` then `Saved` within 3 s on a healthy network.
- If I disconnect the network, make 20 changes and close the tab, then reopen the app after reconnecting, all 20 changes are present on the server.

**US-4 — Backend upgrade during annotation** (NFR-REL-2, NFR-REL-4)
*As an administrator, I want to deploy a new backend version during working hours, so that updates don't require scheduling downtime.*
- An automated end-to-end test performs continuous edits in a browser while the deploy script switches backend versions; the test sees zero failed user-visible operations and the final server state equals the client state.

**US-5 — Fast image-to-image flow** (FR-IMG-4…6, NFR-PERF-3)
*As an annotator, I want to finish an image and move to the next with one keystroke.*
- `Ctrl+Enter` marks the image `done`, saves, and shows the next `todo` image within 300 ms (prefetched).

**US-6 — Load images** (FR-IMG-1…3, FR-IMG-7)
*As a project lead, I want to drag 500 images into the browser and have them available for annotation.*
- Upload shows per-file progress, continues if a single file fails, reports failures, and skips exact duplicates.

**US-7 — See the image clearly** (FR-VIEW-6…8)
*As a domain expert, I want to adjust contrast and zoom to pixel level, so that I can place boundaries precisely.*
- Contrast/brightness/gamma sliders change the display in real time and never alter stored data.
- At 800 % zoom, individual image pixels are visible as sharp squares.

**US-8 — Define what to annotate** (FR-PROJ-1…2, FR-LABEL-5, FR-LABEL-7)
*As a project lead, I want to define a hierarchical label taxonomy with colors, hotkeys and attributes.*
- Renaming a class updates its display everywhere without modifying annotation documents.

**US-9 — Export for training** (FR-EXP-1…2)
*As an ML engineer, I want a COCO export that loads with standard tooling (e.g. `pycocotools`) without errors.*

**US-10 — Avoid editing collisions** (FR-SAVE-4, FR-SAVE-6)
*As an annotator, I want to know when someone else is editing the same image, so that we don't overwrite each other.*

---

# Part B — Proposed technical solution

## B1. Architecture overview

```
                         ┌──────────────────────────── Server (single Linux host, Docker) ───────────────────────────┐
                         │                                                                                            │
 Browser (SPA)  ──HTTPS──┤  Caddy reverse proxy                                                                       │
 ┌──────────────────┐    │   • serves static frontend (hashed assets, kept across releases)                          │
 │ React UI shell   │    │   • /api/*  →  backend "blue" or "green" (switch at deploy, retries during switch)        │
 │ Canvas (Konva)   │    │   • TLS, compression, request IDs, access logs                                            │
 │ Domain core (TS) │    │                       │                                                                    │
 │ Sync engine      │    │          ┌────────────┴────────────┐                                                       │
 │  └ IndexedDB     │    │   backend-blue (vN)        backend-green (vN+1)     ← stateless FastAPI containers         │
 │    outbox/cache  │    │          └────────────┬────────────┘                                                       │
 └──────────────────┘    │                       │                                                                    │
                         │      Database (SQLite in WAL mode → PostgreSQL later)   Image store (content-addressed)   │
                         │      /data/db/annotator.db                               /data/images/ab/cd/<sha256>.<ext>  │
                         └────────────────────────────────────────────────────────────────────────────────────────────┘
```

**Principles**

1. **Thick client, thin backend.** All interaction logic lives in the browser. The backend stores and serves data, enforces auth and validation, and exports. This matches the MVP focus (mostly frontend) and keeps the UI fast regardless of the network.
2. **Stateless backend processes.** No in-memory session or annotation state; everything lives in the database or image store. Any backend instance can serve any request — the precondition for blue/green deploys.
3. **Offline-tolerant client.** The client treats the network as unreliable: a local outbox with retries makes backend restarts invisible.
4. **Document-per-image persistence.** Each image's annotations are one versioned JSON document. Simple to store, save, diff, export and version; adequate for MVP sizes (typically < 1 MB per image).
5. **Contract-first.** OpenAPI generated from backend models; TypeScript client generated from OpenAPI; CI detects breaking changes.

## B2. Technology stack

| Layer | Choice | Why | Alternatives considered |
|---|---|---|---|
| Frontend language | **TypeScript** (strict mode) | Type safety; best support for agentic code generation and refactoring. | — |
| Frontend framework | **React** + **Vite** | Ubiquitous, large ecosystem, fast dev builds; agents know it well. | Svelte, Vue (fine, smaller ecosystem for editor-type apps) |
| Canvas rendering | **Konva.js** (used imperatively behind an adapter, not via React re-renders) | Mature 2D scene graph with hit-testing, transform handles, layers, caching; good performance for thousands of shapes. | Fabric.js (heavier object model), PixiJS (WebGL, faster at extreme counts but more custom work for editing), OpenSeadragon (for gigapixel tiling, Phase 2) |
| App state | **Zustand** + **Immer** | Minimal boilerplate; Immer patches give exact inverse operations for undo/redo. | Redux Toolkit (more ceremony) |
| UI components | **Radix UI** primitives + **Tailwind CSS** | Accessible, unstyled primitives; consistent dense "pro tool" styling. | MUI (heavier, opinionated look) |
| Layer tree | Virtualized tree (e.g. `react-arborist` or custom with `@tanstack/react-virtual`) | Must handle thousands of nodes with drag-and-drop. | — |
| Local persistence | **IndexedDB** via `idb` | Outbox and image/annotation cache that survives reloads. | localStorage (too small, synchronous) |
| API client | `openapi-typescript` + `openapi-fetch` (generated) | Types always match the backend contract. | Hand-written client |
| Backend language | **Python** (current stable 3.x, pinned at bootstrap) | CV teams work in Python; later model-assisted annotation (e.g. segmentation models) plugs in natively. | Node/TS (one language, but weaker CV ecosystem), Go |
| Web framework | **FastAPI** + **Pydantic v2**, served by **Uvicorn** | Typed models, automatic OpenAPI, async I/O, graceful shutdown. | Django (heavier), Litestar |
| ORM / migrations | **SQLAlchemy 2** + **Alembic** | Same code for SQLite and PostgreSQL; disciplined migrations. | — |
| Database | **SQLite (WAL mode)** in MVP → **PostgreSQL** in Phase 2 | "Very simple" for MVP: one file, no service to run. WAL allows the blue and green processes to share it on the same host during a deploy. Migration path kept open by the ORM. | PostgreSQL from day one (more ops, more robust for many concurrent writers) |
| Image processing | **Pillow** (thumbnails, validation, metadata); `pyvips` in Phase 2 for huge images/tiles | Simple, reliable. | OpenCV (overkill for MVP) |
| Image storage | Local filesystem, **content-addressed by SHA-256** | Free deduplication, immutable URLs → aggressive browser caching. | S3-compatible store such as MinIO (Phase 2+ if needed) |
| Reverse proxy | **Caddy** | Automatic TLS, simple config, live config reload without dropping connections, upstream retries during switch. | Nginx (equally viable, more manual config) |
| Packaging | **Docker** + **Docker Compose** | Reproducible single-server deployment. | Kubernetes (unnecessary at this scale) |
| Package managers | **pnpm** (frontend), **uv** (backend) | Fast, lockfile-based, deterministic. | npm/yarn, pip/poetry |
| Quality tooling | ESLint, Prettier, `tsc --noEmit`; Ruff, mypy (strict) | Uniform style; agents get immediate feedback. | — |
| Testing | **Vitest** (unit), Testing Library (components), **Playwright** (E2E incl. canvas interaction and deploy test), **pytest** + httpx (backend) | Full pyramid, all runnable headless in CI. | Cypress |
| Contract checking | `oasdiff` (or equivalent) in CI | Fails the build on breaking API changes within `/api/v1`. | — |
| CI/CD | **GitHub Actions** | Repository is on GitHub. | — |

Exact versions are pinned in lockfiles at repository bootstrap; upgrades go through normal PRs.

## B3. Frontend architecture

### B3.1 Module layout (`frontend/src/`)

| Module | Responsibility | May depend on |
|---|---|---|
| `core/` | **Pure domain**: scene-graph types, geometry (bounds, hit-tests, transforms, polygon ops), ID generation, commands (create/update/delete/group/ungroup/reorder/reparent), undo/redo stack, serialization + schema validation, export converters (shape → polygon, etc.). No DOM, no React, no Konva. | nothing (except tiny pure libraries) |
| `render/` | Konva adapter: maps the scene graph to Konva nodes incrementally (diff by node ID), viewport transform, selection overlays, handles, image layer, display filters. | `core` |
| `tools/` | One **finite state machine per tool** (select, rect, polygon, circle, ellipse, polyline, point, pan, vertex-edit). Receives normalized input events in image coordinates, emits commands to `core`. | `core` |
| `input/` | Pointer/keyboard normalization, shortcut registry (keymap by physical key code), focus handling. | `core` |
| `sync/` | API client (generated), outbox in IndexedDB, retry/backoff, revision handling, leases, prefetch cache, version check. | `core`, generated client |
| `ui/` | React components: toolbar, label palette, layer tree, properties panel, image strip, status bar, dialogs, cheat sheet. | everything above |
| `app/` | Routing, auth screens, project pages, composition root. | everything |

Dependency direction is enforced by lint rules (e.g. `eslint-plugin-boundaries`).

### B3.2 Canvas layering

1. **Image layer** — background image; display adjustments via CSS/canvas filters; nearest-neighbour smoothing above 100 % zoom.
2. **Annotation layer** — all regions; static shapes cached; only changed nodes re-rendered.
3. **Interaction layer** — selection outlines, handles, in-progress drawing, marquee, hover highlight.

Stroke widths and handle sizes are constant in **screen** pixels at any zoom (scaled by 1/zoom), so outlines never obscure the image at high zoom.

### B3.3 State, commands and undo

- The annotation document lives in a Zustand store as an immutable structure.
- Every mutation goes through a **command** in `core/commands`, applied with Immer to produce patches and inverse patches.
- Undo/redo stack stores patch pairs. Continuous gestures (dragging) are coalesced into one undo step.
- Selection, viewport, active tool and active label are UI state, not part of the document and not undoable.

### B3.4 Sync engine (the heart of "never lose work" and "no disruption")

1. A change marks the document dirty; after a debounce (≈ 1.5 s) or on image switch / `visibilitychange`, the client snapshots the document into the **IndexedDB outbox** with `{imageId, baseRevision, idempotencyKey, payload}`.
2. The outbox worker sends `PUT /api/v1/images/{id}/annotations` with `If-Match: <baseRevision>` and `Idempotency-Key`.
3. On `200`, the new revision is recorded and the outbox entry removed. On network error, `502/503/504`: retry with exponential backoff and jitter (max interval 10 s), indefinitely, showing `Saving…` then `Offline` after 10 s.
4. On `409 Conflict`: stop retrying for that image and show the conflict choice (FR-SAVE-6).
5. On app start, any outbox entries are replayed before loading images from the server.
6. Idempotency keys make retries safe even if a response was lost mid-deploy.

### B3.5 Frontend release safety

- Build assets have content-hashed filenames; the proxy keeps the last N (default 5) releases of assets, so already-open tabs can still lazy-load chunks after a deploy.
- `index.html` is served with `Cache-Control: no-cache`.
- The client polls `GET /api/v1/version` (every 5 min and on focus). If the frontend build ID differs, it shows a non-blocking banner; reloading is the user's choice, and is safe because the outbox persists.

## B4. Backend architecture

### B4.1 Layout (`backend/app/`)

| Package | Responsibility |
|---|---|
| `api/v1/` | FastAPI routers; request/response models (Pydantic); no business logic. |
| `services/` | Business logic: projects, images, annotations, leases, export. |
| `db/` | SQLAlchemy models, session handling, repositories. `migrations/` holds Alembic scripts. |
| `storage/` | Image store abstraction (filesystem implementation; S3 later). |
| `schemas/` | Versioned annotation-document JSON schema and validators (shared definition exported for the frontend). |
| `export/` | Native JSON and COCO exporters. |
| `core/` | Config (env vars), logging, security (password hashing, sessions), errors. |

### B4.2 Data model (MVP)

```
users                (id, username UNIQUE, password_hash, role, display_name, created_at, disabled)
sessions             (id, user_id → users, created_at, expires_at, last_seen_at)
projects             (id, name, description, created_at, archived_at)
label_classes        (id, project_id → projects, parent_id → label_classes NULL, name, color,
                      hotkey NULL, sort_order, attribute_schema JSON, archived_at)
images               (id, project_id → projects, sha256, original_filename, mime_type,
                      width, height, size_bytes, storage_key, status, skip_reason NULL,
                      uploaded_by → users, uploaded_at)            UNIQUE(project_id, sha256)
annotation_documents (image_id PK → images, revision INT, schema_version INT, payload JSON,
                      updated_by → users, updated_at)
annotation_revisions (id, image_id → images, revision INT, payload JSON, created_by → users,
                      created_at, idempotency_key UNIQUE)          append-only
image_leases         (image_id PK → images, user_id → users, expires_at)
```

IDs are ULIDs/UUIDv7 (sortable, client-generatable). Label classes are referenced by ID inside annotation payloads, so renames are free.

Revision retention: all revisions are kept in the MVP; a compaction policy (e.g. keep hourly snapshots after 30 days) is a Phase 2 concern.

### B4.3 Annotation document format (schema version 1)

```json
{
  "schemaVersion": 1,
  "imageId": "01JF6Y2K7Q8V3M4N5P6R7S8T9V",
  "rootOrder": ["g_01", "r_03"],
  "nodes": {
    "g_01": {
      "id": "g_01", "type": "group", "parentId": null,
      "children": ["r_01", "r_02"],
      "name": "Person A", "labelId": "lbl_person",
      "attributes": { "occluded": false },
      "notes": "", "visible": true, "locked": false
    },
    "r_01": {
      "id": "r_01", "type": "region", "parentId": "g_01",
      "geometry": { "kind": "rect", "x": 120.5, "y": 88.0, "width": 64.0, "height": 70.25, "rotation": 0 },
      "name": "head", "labelId": "lbl_head",
      "attributes": {}, "notes": "", "visible": true, "locked": false
    },
    "r_02": {
      "id": "r_02", "type": "region", "parentId": "g_01",
      "geometry": { "kind": "polygon", "points": [[130, 160], [190, 162], [185, 300], [128, 298]] },
      "name": "torso", "labelId": "lbl_torso",
      "attributes": {}, "notes": "", "visible": true, "locked": false
    },
    "r_03": {
      "id": "r_03", "type": "region", "parentId": null,
      "geometry": { "kind": "circle", "cx": 400, "cy": 210, "r": 18.5 },
      "name": "", "labelId": "lbl_marker",
      "attributes": {}, "notes": "", "visible": true, "locked": false
    }
  }
}
```

Geometry kinds (all in image pixels, floats):

| kind | fields |
|---|---|
| `rect` | `x, y, width, height, rotation` (degrees, around center) |
| `circle` | `cx, cy, r` |
| `ellipse` | `cx, cy, rx, ry, rotation` |
| `polygon` | `points: [[x, y], …]` (≥ 3, implicitly closed) |
| `polyline` | `points: [[x, y], …]` (≥ 2) |
| `point` | `x, y` |

Order of children in `children` / `rootOrder` defines z-order (later = on top). The schema is defined once (JSON Schema) and validated on both client and server. Any change to it increments `schemaVersion` and ships with a migration function.

### B4.4 API (MVP, prefix `/api/v1`)

| Method & path | Purpose |
|---|---|
| `POST /auth/login`, `POST /auth/logout`, `GET /auth/me` | Session auth (cookie). |
| `GET /projects`, `POST /projects`, `GET/PATCH /projects/{id}` | Projects. |
| `GET /projects/{id}/labels`, `PUT /projects/{id}/labels` | Taxonomy (whole tree, versioned). |
| `GET /projects/{id}/stats` | Progress counts. |
| `POST /projects/{id}/images` | Upload (multipart, one file per request; client parallelizes). |
| `GET /projects/{id}/images?status=&cursor=&limit=` | Paginated list. |
| `GET /images/{id}` / `PATCH /images/{id}` | Metadata / status change. |
| `GET /images/{id}/file` | Displayed image (the EXIF-corrected copy if one exists, else the original). `Cache-Control: private, max-age=31536000, immutable` (content-addressed; private because images may be confidential). |
| `GET /images/{id}/thumbnail` | Thumbnail (generated on upload). |
| `GET /images/{id}/next?status=todo` | Next image in the queue. |
| `GET /images/{id}/annotations` | Current document + `ETag: <revision>`. |
| `PUT /images/{id}/annotations` | Save; requires `If-Match` and `Idempotency-Key`; returns new revision; `409` on conflict. |
| `GET /images/{id}/annotations/revisions`, `GET …/revisions/{rev}` | History. |
| `POST /images/{id}/lease`, `DELETE /images/{id}/lease` | Acquire/renew/release soft lock (TTL 60 s, renewed every 20 s). |
| `GET /projects/{id}/export?format=native|coco` | Export (streamed). |
| `POST /client-errors` | Client error reports. |
| `GET /healthz/live`, `GET /healthz/ready`, `GET /version` | Operations. |

Errors use a uniform JSON body (`{"error": {"code", "message", "details"}}`, aligned with RFC 9457 problem details).

## B5. Deployment and zero-disruption updates

### B5.1 Containers (Docker Compose)

- `proxy` — Caddy; serves `/` from the frontend release volume and proxies `/api` to the active backend.
- `backend-blue`, `backend-green` — same image; both run all the time. Caddy uses `lb_policy first` with active health checks, so `backend-blue` serves traffic while healthy and `backend-green` takes over whenever blue is drained or down.
- Volumes: `/data/db`, `/data/images`, `/data/frontend-releases`, `/data/backups`.

### B5.2 Backend deploy procedure (scripted: `deploy/deploy-backend.sh`; decided in ADR-0001, detailed in WO-01)

Rolling replacement over the two instances, one at a time, so one healthy instance always serves traffic:

1. Build and pull the new backend image (vN+1).
2. Run **expand-only** DB migrations once, with the new image (additive: new tables/columns/indexes; nothing that breaks vN).
3. For **green**, then **blue**: (a) drain the instance — a drain file makes its readiness return 503, and the script waits until Caddy's health check has taken it out of rotation; (b) recreate it with vN+1 (Uvicorn finishes in-flight requests within its 30 s graceful timeout); (c) wait until its `/healthz/ready` passes, otherwise roll that instance back and abort.
4. **Contract** migrations (removing old columns etc.) run only in a later release, once no running version depends on them.
5. Rollback = the same procedure with the previous image tag (`deploy/rollback-backend.sh`).

Caddy retries failed upstream requests for up to 10 s, and client-side retries (B3.4) are the second safety net: even if a request fails during a switch, the outbox resends it, and idempotency keys make the resend safe.

### B5.3 Frontend deploy

Copy the new build into a new release directory, atomically switch the `current` symlink, keep the last 5 releases' hashed assets available. No restart of anything.

### B5.4 Backups

Nightly: SQLite online backup (`.backup` API) + rsync of new image files to the backup location; 14 daily, 8 weekly retained (configurable). Restore procedure documented in `docs/operations.md` and exercised in CI on a sample dataset.

## B6. Repository structure (proposed)

```
/
├── AGENTS.md                  # project constitution: binding rules for agents and humans
├── CLAUDE.md                  # imports AGENTS.md for Claude Code
├── frontend/AGENTS.md, backend/AGENTS.md (+ CLAUDE.md)   # layered directory rules
├── SPECIFICATION.md           # this document
├── README.md
├── docs/
│   ├── adr/                   # architecture decision records
│   ├── operations.md          # deploy, backup, restore
│   └── ux/                    # keymap, interaction notes, wireframes
├── frontend/
│   ├── src/{core,render,tools,input,sync,ui,app}/
│   ├── tests/                 # unit + component
│   └── e2e/                   # Playwright
├── backend/
│   ├── app/{api,services,db,storage,schemas,export,core}/
│   ├── migrations/
│   └── tests/
├── shared/
│   └── annotation-schema/     # JSON Schema for the annotation document (source of truth)
├── deploy/
│   ├── docker-compose.yml
│   ├── Caddyfile
│   └── deploy-backend.sh / deploy-frontend.sh / backup.sh
└── .github/workflows/         # CI pipelines
```

## B7. Testing strategy

| Level | What | Tooling |
|---|---|---|
| Unit (frontend core) | Geometry, commands, undo/redo, group/ungroup invariants, serialization round-trips, export conversion. Property-based tests for geometry and tree operations. | Vitest, fast-check |
| Unit (backend) | Services, validation, export, migrations up/down. | pytest |
| API / contract | Every endpoint; OpenAPI breaking-change check. | pytest + httpx, oasdiff |
| Component | Panels (layer tree, properties, palette). | Testing Library |
| End-to-end | Real browser: draw each shape type, group/ungroup, undo, label hotkeys, image navigation, autosave, offline → online recovery. | Playwright |
| Deploy resilience | US-4: edits during a blue/green switch, zero lost edits. | Playwright + deploy script in CI (Docker) |
| Performance | NFR-PERF-1/2/3 benchmarks with a synthetic 24 MP image and 1,000 regions; results tracked per commit, regression > 10 % fails. | Playwright + performance traces |

---

# Part C — Delivery

## C1. MVP definition

The MVP is complete when all **P1** requirements are implemented and US-1 to US-10 pass their acceptance criteria in CI, on the target server, with the backend on SQLite.

The first delivery is a **Day-1 alpha (`v0.1.0-alpha`)**: a defined subset of the P1 requirements, specified in `AGENTS.md` §3 and built through the work orders in `docs/work-orders/`. The remaining P1 items (listed in `AGENTS.md` §3.2) complete the MVP afterwards.

## C2. Phased roadmap

| Phase | Content | Exit criterion |
|---|---|---|
| **0 — Foundation** | Repo skeleton per B6; CI (lint, types, tests, contract check); Docker Compose; Caddy; blue/green deploy script with an end-to-end resilience test on a "hello" endpoint; auth; empty canvas showing an uploaded image. | A trivial change deploys with zero downtime, proven by the automated test. |
| **1a — Canvas core** | `core` domain model, commands, undo/redo; Konva renderer; pan/zoom; select/move; rectangle, polygon, circle, ellipse, polyline, point; vertex edit; transform handles. | US-1 passes (without persistence). |
| **1b — Structure** | Layer tree, grouping/ungrouping, naming, label palette with hotkeys, attributes, properties panel, visibility/lock, z-order. | US-2, US-8 pass. |
| **1c — Persistence & flow** | Sync engine with outbox, leases, revisions, conflicts; image upload, list, filmstrip, prefetch, status; display adjustments. | US-3, US-4, US-5, US-6, US-7, US-10 pass. |
| **1d — Export & hardening** | Native + COCO export, stats, backups, performance benchmarks to NFR targets, cheat sheet. | All P1 + NFR met → **MVP release**. |
| **2 — Productivity** | PostgreSQL, freehand polygon, snapping/shared edges, brush masks, keypoints, customizable shortcuts, review/approval workflow, assignment, revision history UI, tiled gigapixel viewing, extra formats, YOLO/VOC export, COCO import, SSO. | Driven by user feedback after MVP. |
| **3 — Assisted annotation** | Model-assisted pre-annotation and click-to-segment served by a separate inference service; active-learning hooks; dataset versioning. | — |

## C3. Out of scope (explicit)

Video, 3D, text annotation; in-tool training; multi-server scaling and load balancing; public internet sign-up; mobile/tablet layouts; editing the source images.

## C4. Open questions (to resolve before or during Phase 0)

| ID | Question | Affects |
|---|---|---|
| OQ-1 | What image types and sizes do our domains use? (8-bit RGB only, or also 16-bit/multichannel TIFF, DICOM, gigapixel whole-slide/aerial?) | FR-VIEW-9/10, image pipeline, renderer choice |
| OQ-2 | How many annotators work concurrently, and on how many images per day? | SQLite vs PostgreSQL timing, lease design |
| OQ-3 | Which export formats do the consuming ML pipelines require on day one? | FR-EXP |
| OQ-4 | Is a review/approval step needed in the MVP, or is `done` sufficient? | FR-IMG-9 priority |
| OQ-5 | Are pixel masks (brush) needed in the MVP for any current project? | FR-TOOL-13 priority |
| OQ-6 | Authentication: local accounts acceptable, or must we integrate with company SSO/LDAP from the start? | FR-AUTH |
| OQ-7 | Data sensitivity (e.g. medical, personal data) and any compliance requirements for storage, logs and backups? | NFR-SEC, backups |
| OQ-8 | Server OS, available hardware, and where backups should go? | Deployment |
| OQ-9 | Required UI languages beyond English (e.g. Slovenian)? | NFR-UX-5 |

## C5. Notes for the orchestrated agentic programming cycles

- Each task issued to an agent references one or more requirement IDs and the acceptance criteria it must satisfy.
- Changes to the annotation document schema, the public API, or the module boundaries in B3.1/B4.1 require an ADR and human approval.
- `core/` stays free of UI and rendering dependencies; this is what keeps the hardest logic testable and safe for agents to modify.
- A task is done only when its tests are written and pass in CI, the relevant acceptance criteria are covered by tests, and no NFR benchmark regresses.
- Detailed engineering rules (coding standards, branching, review gates, agent roles) live in `AGENTS.md` (imported by `CLAUDE.md`) and the layered `frontend/AGENTS.md` and `backend/AGENTS.md`.

---

## Appendix 1 — Default keymap (MVP)

| Action | Key |
|---|---|
| Select / Move tool | `V` |
| Rectangle | `R` |
| Polygon | `P` |
| Circle | `C` |
| Ellipse | `E` |
| Polyline | `Shift+P` |
| Point | `.` (period) |
| Pan tool / temporary pan | `H` / hold `Space` |
| Apply label class 1–9 | `1` … `9` |
| Label search | `L` or `/` |
| Group / Ungroup | `Ctrl+G` / `Ctrl+Shift+G` |
| Undo / Redo | `Ctrl+Z` / `Ctrl+Shift+Z` (also `Ctrl+Y`) |
| Copy / Paste / Duplicate | `Ctrl+C` / `Ctrl+V` / `Ctrl+D` |
| Delete selection | `Delete` / `Backspace` (when not drawing) |
| Select all | `Ctrl+A` |
| Nudge (1 px / 10 px) | Arrows / `Shift+Arrows` |
| Bring forward / Send backward | `]` / `[` |
| To front / To back | `Shift+]` / `Shift+[` |
| Toggle visibility of selection | `Shift+H` |
| Lock / unlock selection | `Shift+L` |
| Hide all regions (while held) | hold `` ` `` (backtick) |
| Rename | `F2` |
| Fit to screen / 100 % | `F` / `0` |
| Zoom in / out | `+` / `-` or mouse wheel |
| Previous / next image | `A` / `D` (or `←` / `→`) |
| Mark done and go to next | `Ctrl+Enter` |
| Force save | `Ctrl+S` |
| Close polygon / finish | `Enter` |
| Cancel current drawing / exit group | `Esc` |
| Toggle all side panels | `Tab` |
| Shortcut cheat sheet | `?` |

On macOS, `Ctrl` is replaced by `Cmd`. Letter keys are matched by physical key position (see FR-KEY-3).

## Appendix 2 — Screen layout (annotation view)

```
┌───────────────────────────────────────────────────────────────────────────────────────┐
│ Project ▾  │  image_00123.jpg  (123 / 500)   ◀ ▶  │ Status: in progress │  ● Saved  │ user ▾ │
├────┬───────────────────────────────────────────────────────────────┬──────────────────┤
│ V  │                                                               │ LAYERS           │
│ R  │                                                               │ ▾ Person A  [grp]│
│ P  │                                                               │    ▭ head        │
│ C  │                    CANVAS                                     │    ⬠ torso       │
│ E  │        (image + regions, maximized)                           │ ○ marker         │
│ ⌇  │                                                               ├──────────────────┤
│ •  │                                                               │ PROPERTIES       │
│ ✋ │                                                               │ Name  [head    ] │
│    │                                                               │ Label [Head  ▾]  │
│────│                                                               │ Attributes …     │
│ 1 ■│ Labels                                                        │ Notes …          │
│ 2 ■│ (palette with                                                 ├──────────────────┤
│ 3 ■│  hotkeys)                                                     │ IMAGE ADJUST     │
│    │                                                               │ ☼ ◐ γ  invert    │
├────┴───────────────────────────────────────────────────────────────┴──────────────────┤
│ x: 1534.2  y: 877.0 px  │  zoom 240 %  │  3 selected  │  filmstrip ▸ [▢][▢][▣][▢][▢]   │
└───────────────────────────────────────────────────────────────────────────────────────┘
```
