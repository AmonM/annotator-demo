# frontend/AGENTS.md — Frontend rules

Adds to the root `AGENTS.md`. Never relaxes it. Read the root file first.

The frontend is the product. Annotators judge the whole system by how it feels under their hands: instant, precise, predictable, keyboard-driven. Every rule here protects that.

---

## F1. Module map and dependency direction

```
src/
  core/      pure domain (no React, no Konva, no DOM, no network, no IndexedDB)
  render/    Konva adapter: stage, layers, viewport, node sync, overlays, image filters
  tools/     one finite state machine per tool
  input/     pointer + keyboard normalization; keymap.ts = the only shortcut registry
  sync/      api/generated (generated client), api/client.ts, outbox, autosave, prefetch, version check
  ui/        React components: toolbar, label palette, layer tree, properties, status bar, panels
  app/       routes, pages, auth, composition root, store wiring
  test/      test hook (window.__ANNOTATOR_TEST__), compiled only when VITE_TEST_HOOKS=1
```

Allowed imports (enforced with `eslint-plugin-boundaries`; a violation fails `make lint`):

| From | May import |
|---|---|
| `core` | nothing else in `src` |
| `render` | `core` |
| `tools` | `core`, `input` (types only) |
| `input` | `core` (types only) |
| `sync` | `core` |
| `ui` | `core`, `render`, `tools`, `input`, `sync` |
| `app` | everything |
| `test` | everything |

## F2. Core (`src/core`)

- Deterministic and pure. Time and IDs are injected: `IdGenerator` (UUIDv7 in production, sequential in tests) and `Clock`.
- Types mirror `shared/annotation-schema/annotation-document.v1.schema.json` exactly. A validator runs Ajv on that schema **and** the structural invariants S-1…S-5, S-7 and S-8 from `shared/annotation-schema/README.md` (S-6, labels belonging to the project, is checked against the loaded taxonomy when one is available and always by the backend). The schema file is imported from `shared/`, never copied.
- Every mutation is a **command**: a pure function `(doc, args) => doc` produced with Immer `produceWithPatches`. History stores `{patches, inversePatches, label}`.
- **Transactions** for continuous gestures: `history.begin(label)`, repeated `history.update(fn)`, then `history.commit()` or `history.cancel()`. A whole drag, resize or vertex move is one undo step.
- History depth: 200 entries per image session. Switching images clears history (the server keeps revisions).
- Required commands (names may vary, behavior may not): create nodes; delete nodes (a group either with its contents or by ungrouping first); update node fields (name, labelId, notes, visible, locked); set geometry; translate nodes; scale nodes about an anchor; group; ungroup; reorder (forward, backward, to front, to back); paste (clone subtree with fresh IDs, keep relative structure); vertex insert/move/delete.
- Geometry helpers: bounds, hit-testing (inside polygon/rect/ellipse/circle, distance to polyline/edge, point radius in **screen** pixels converted by zoom), polygon area (shoelace), ellipse/circle → polygon, clamp to image, rotated-rect corners (the schema supports rotation even though the Day-1 UI does not create it).
- Clamping: newly drawn and edited geometry is clamped to the image rectangle `[0, width] × [0, height]` (S-7).
- Coverage ≥ 90 %. Property-based tests (fast-check) must prove, for random command sequences: structural invariants always hold; undo of the whole sequence restores the original document exactly; group followed by ungroup restores order and geometry.

## F3. Rendering (`src/render`)

- Konva is used **imperatively**. React renders the stage container once; it never re-renders per pointer move or per document change.
- Three layers: image layer (`listening: false`), annotation layer, interaction layer (selection, handles, drawing preview, marquee).
- The adapter subscribes to the store, diffs by node ID and updates only changed Konva nodes. Updates are batched with `requestAnimationFrame`.
- Stroke widths, handle sizes and hit tolerances are constant in **screen** pixels (scale by `1/zoom`).
- Above 100 % zoom, image smoothing is disabled so pixels render as crisp squares (FR-VIEW-8).
- Display adjustments (brightness, contrast, gamma, invert) apply to the image layer only, never to annotations, never to stored data.
- Konva rotates around a node's origin; the schema rotates rect/ellipse around the shape **center**. Use offsets accordingly and cover it with a test.
- Colors come from the label class; unlabeled regions use a neutral color. Selected regions get a high-contrast outline visible on both dark and light images.

## F4. Tools (`src/tools`)

- Each tool is a finite state machine with an explicit state type, implementing a common `Tool` interface: `onPointerDown/Move/Up`, `onKeyDown/Up`, `onCancel`, `onActivate/onDeactivate`, and `overlay()` describing what the interaction layer should draw.
- Tools receive events already converted to **image coordinates** (plus modifier state and screen-space tolerance) from `input`.
- Tools change the document only by issuing `core` commands, using transactions for gestures.
- `Esc` always cancels the in-progress operation without leaving partial geometry behind. Invalid shapes (polygon < 3 points, zero-size rect) are discarded silently on finish.
- After finishing a shape, the tool stays active and the new shape is selected (FR-TOOL-10). The active label class is applied (FR-TOOL-11).

## F5. Input and keymap (`src/input`)

- `keymap.ts` is the **only** place where shortcuts are defined: `{ id, keys, description, group, when }`. The cheat sheet (`?`) and `docs/user-guide.md` are generated from or tested against it.
- Match letters and digits with `KeyboardEvent.code` (`KeyA`, `Digit1`) so layouts like Slovenian, German or French work (FR-KEY-3). `Mod` = `Meta` on macOS, `Control` elsewhere.
- Shortcuts are disabled while focus is in a text input, except `Esc` and `Mod+S`.
- `Space` held = temporary pan; release returns to the previous tool.
- Prevent browser defaults for claimed shortcuts (`Mod+S`, `Mod+A`, `Mod+D`, `Mod+G`, `Tab` while the canvas has focus).
- Default keymap: `SPECIFICATION.md` Appendix 1. Deviations must be listed under "Decisions made".

## F6. Sync (`src/sync`)

- The generated client lives in `src/sync/api/generated/` and is produced by `make openapi`. Never edit it by hand. Wrap it in `src/sync/api/client.ts` (credentials `include`, error mapping, request ID header).
- **Outbox** (IndexedDB, store `outbox`): entries `{imageId, baseRevision, idempotencyKey, payload, createdAt, attempts}`. At most one pending entry per image: a newer snapshot replaces an unsent one, **unless** that one is in flight; then the newer snapshot waits.
- Save triggers: 1.5 s after the last change (debounced), on image switch, on `visibilitychange` to hidden, on `Mod+S`.
- Retry: exponential backoff with jitter, max interval 10 s, forever. `502/503/504` and network errors retry; `409` stops retrying for that image and raises the conflict state; `401` pauses the outbox and shows the login prompt without discarding anything; other `4xx` mark the entry failed and keep a local backup.
- Save indicator states: `Saved`, `Saving…`, `Offline — changes kept locally` (after 10 s of failures), `Conflict`. Never hide a pending state.
- Conflict choice (non-modal banner): **Keep mine** (re-save with the server's current revision as base) or **Load theirs** (my version is stored in IndexedDB store `backups` first).
- On app start, replay the outbox before loading documents from the server; a document with a pending outbox entry is opened from the outbox, not from the server.
- Prefetch the next 3 images in queue order: decode the image (`img.decode()`) and fetch its annotation document into an in-memory cache.
- Version check: fetch `/version.json` every 5 minutes and on window focus; if the build ID changed, show a non-blocking "New version available — reload when convenient" banner. Never reload automatically.

## F7. UI (`src/ui`, `src/app`)

- Layout: `SPECIFICATION.md` Appendix 2. Dark neutral theme by default. Image area maximized. `Tab` toggles all side panels.
- Radix primitives for menus, popovers, tooltips, sliders; Tailwind for styling with design tokens in one file (`src/ui/theme.css` or Tailwind config). No inline color literals outside the token file.
- No modal dialogs in the annotation loop (INV-12). The group-delete choice (FR-GROUP-7) is a small popover.
- Every interactive element has an accessible name, visible focus, and a tooltip that shows its shortcut.
- Test IDs: `data-testid="<area>-<element>"`, e.g. `toolbar-tool-polygon`, `layers-row-<nodeId>`, `save-indicator`.
- All user-facing strings live in `src/ui/strings.ts` (A-6).

## F8. Dev pages

- `/dev/sandbox`: the canvas with a local image (file picker) and an in-memory document, no backend required. Used by tool and canvas E2E tests before integration and kept afterwards.
- `/dev/bench`: generates a synthetic 6000×4000 image and 1,000 polygons (≥ 20,000 vertices total), runs a scripted pan/zoom sequence and prints frame-time statistics (mean, p95, max) to the console and to `window.__ANNOTATOR_TEST__.bench`. Available only in dev and test builds.

## F9. Tests

| Kind | Tool | Location | Required for |
|---|---|---|---|
| Unit | Vitest | `src/**/*.test.ts` | all `core` logic, sync state machines, keymap |
| Component | Vitest + Testing Library + jsdom | `src/ui/**/*.test.tsx` | panels with logic (layer tree, palette, properties) |
| E2E | Playwright | `e2e/*.spec.ts` | every user story and every tool |

- E2E drawing uses a helper that converts image coordinates to screen coordinates via the test hook, then drives `page.mouse`. Assertions read the document from the test hook, not from pixels.
- Fixtures: synthetic images generated by a script in `e2e/fixtures/` (checkerboards, gradients, numbered grids). No real domain images.
- Playwright runs Chromium in CI; Firefox locally when the work order says so.

## F10. Commands

`pnpm` scripts exist for `dev`, `build`, `lint`, `typecheck`, `test`, `test:coverage`, `e2e`, `generate:api`. Agents still call them through `make` targets (root `AGENTS.md` §9).
