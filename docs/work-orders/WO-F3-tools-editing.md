# WO-F3 — Remaining drawing tools and editing operations

- **Branch:** `wo-f3/tools-editing`
- **Depends on:** WO-F2 (merged)
- **Requirements:** FR-TOOL-3, -4, -5, -6, -8, FR-TOOL-9 (resize/scale for all kinds and multi-selection; no rotation UI), FR-EDIT-2, -4, -5, -6, FR-VIEW-7 (opacity, outline-only, hold-to-hide-all), US-1

## Current verified state
WO-F2 merged: canvas, viewport, select/move, rectangle tool, keymap, sandbox, bench, test hook.

## Goal
The full Day-1 drawing palette with ergonomic, predictable editing, so US-1 ("annotate an image with mixed shapes") passes end to end in the sandbox.

## Scope (rules: `frontend/AGENTS.md` F3–F5)
1. **Polygon tool (`P`):** click adds vertices; live preview segment to the cursor; close by clicking the first vertex (screen-space snap radius 8 px), `Enter`, or double-click; `Backspace` removes the last vertex while drawing; `Esc` cancels; `Shift` constrains the current segment to 45° steps; < 3 points discarded.
2. **Polyline tool (`Shift+P`):** same interaction, finished with `Enter` or double-click; < 2 points discarded.
3. **Circle tool (`C`):** drag from center to radius. **Ellipse tool (`E`):** drag the bounding box; `Shift` makes a circle-shaped ellipse (stays kind `ellipse`); `Alt` from center.
4. **Point tool (`.`):** click places a point; rendered as a fixed-screen-size marker.
5. **Vertex editing** (select tool on a single selected polygon/polyline): drag vertices; click on an edge inserts a vertex; `Alt`+click on a vertex, or select a vertex and press `Delete`, removes it (guarded by minimum counts); each operation is one undo entry.
6. **Resize/scale handles** for every kind and for multi-selections/groups (bounding-box scaling via `scaleNodes`; circles keep circular); points only move.
7. **Clipboard:** `Mod+C`, `Mod+V` (paste at the same coordinates; if pasting onto the same image where the originals still exist, offset by +10 px each time), `Mod+D` duplicate (offset +10 px). In-app clipboard kept in memory per browser tab so it survives switching images (cross-image paste is exercised in WO-I1).
8. **Z-order:** `]` forward, `[` backward, `Shift+]` to front, `Shift+[` to back.
9. **Lock/hide:** `Shift+L` toggles lock, `Shift+H` toggles visibility of the selection (not `Mod+L`/`Mod+H`: browsers and macOS reserve those and pages cannot reliably override them); locked nodes cannot be selected on the canvas; hidden nodes are not drawn or hit-tested.
10. **Display options:** fill opacity (0–100 %, default 25 %), outline-only toggle, hold backtick to hide all annotations (released → visible again). Controls can be minimal (final panel in WO-F4); shortcuts are in `keymap.ts`.

## Non-goals
No rotation handles, no freehand, no snapping to other shapes, no layer tree/properties UI, no backend.

## Tests required
- Unit: each new tool state machine, including cancel paths and discard rules; 45° constraint math; vertex insert position on an edge; clipboard offset logic.
- E2E (sandbox), one spec per tool plus `us-01-mixed-shapes.spec.ts`:
  - polygon with 5 clicks + `Enter` → 5-vertex polygon; first-vertex close; `Backspace` mid-draw; `Esc` leaves no node;
  - polyline, circle, ellipse (+`Shift`), point produce the expected geometry;
  - vertex drag/insert/delete with undo;
  - copy/paste/duplicate produce fresh IDs and offsets;
  - z-order shortcuts change `rootOrder`;
  - locked node cannot be selected by click; hidden node is not hit;
  - hold backtick hides and release restores.
- Bench re-run, numbers compared with WO-F2.

## Acceptance criteria
1. `make check` and `make e2e` PASSED.
2. US-1 acceptance criteria in `SPECIFICATION.md` §A9 pass in the sandbox (label switching by digit included).
3. Bench numbers reported and not more than 10 % worse than WO-F2 (or explained).

## Documentation
`docs/user-guide.md` extended with all tools and shortcuts. `CHANGELOG.md`.

## Workflow and report
`AGENTS.md` §8 and §15. Include bench comparison.
