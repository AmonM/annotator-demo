# WO-F2 — Canvas, viewport, select/move, rectangle, keymap, sandbox, bench

- **Branch:** `wo-f2/canvas`
- **Depends on:** WO-F1 (merged)
- **Requirements:** FR-VIEW-1…5, FR-VIEW-8, FR-TOOL-1, FR-TOOL-2, FR-TOOL-7, FR-TOOL-9 (resize handles for rect only), FR-TOOL-10, FR-TOOL-11, FR-EDIT-1 (wired), FR-EDIT-3, FR-EDIT-7 (select all), FR-KEY-1, FR-KEY-3, FR-KEY-4, NFR-PERF-1, NFR-PERF-2 (measured), INV-5, INV-11

## Current verified state
WO-F1 merged: `core` with types, validation, geometry, commands, history, store. No rendering yet.

## Goal
An annotator can open an image, zoom and pan fluidly, draw rectangles with the keyboard-selected label, select, move and resize them, and undo everything — at full speed, entirely in the browser.

## Scope (rules: `frontend/AGENTS.md` F3–F5, F8)
1. **UI state store** (separate from the document store): selection, active tool, active label ID, viewport `{zoom, offsetX, offsetY}`, display options, "entered group" ID (used in WO-F4).
2. **Render adapter:** Konva stage in a React container; image, annotation and interaction layers; diffing by node ID; `requestAnimationFrame` batching; constant screen-space strokes; crisp pixels above 100 %; selection outlines; resize handles for selected rects (8 handles; `Shift` keeps aspect ratio; `Alt` resizes from center).
3. **Viewport:** wheel zooms to cursor (smooth, multiplicative), `+`/`-`, `F` fit, `0` 100 %, limits 5 %–3200 %; pan by `Space`+drag, middle mouse, and the Pan tool (`H`); fit on first image load.
4. **Input layer:** pointer events normalized to image coordinates with modifiers and screen tolerance; `keymap.ts` registry (all shortcuts from `SPECIFICATION.md` Appendix 1 that exist so far), physical key codes, `Mod` handling, disabled in text inputs.
5. **Tool framework** (state-machine interface, registry, active-tool switching, `Esc` cancel, tool stays active after finishing).
6. **Select tool:** click select (top-most effective-visible, unlocked node; a region inside a group selects the **top-level group** unless a group is entered — the entering UI comes in WO-F4), `Shift`+click toggle, marquee (fully enclosed nodes), drag to move (one undo entry), arrow nudge 1 px / `Shift` 10 px, `Delete`/`Backspace` delete (groups: `withContents` for now; the choice popover comes in WO-F4), `Mod+A` select all, `Esc` clear selection.
7. **Rectangle tool:** drag to draw; `Shift` square; `Alt` from center; clamped; zero-size discarded; the active label applied; the new rect selected.
8. **Undo/redo shortcuts:** `Mod+Z`, `Mod+Shift+Z`, `Mod+Y`.
9. **Status bar:** cursor position in image px (1 decimal), zoom %, selected count.
10. **Dev sandbox** `/dev/sandbox`: file picker for a local image + in-memory document + a fixture taxonomy of 5 labels (hotkeys 1–5) so the active label can be switched with digits (palette UI comes in WO-F4; a minimal indicator of the active label is enough here).
11. **Bench** `/dev/bench` per `frontend/AGENTS.md` F8.
12. **Test hook** `window.__ANNOTATOR_TEST__` (test builds only): `getDocument()`, `getSelection()`, `getViewport()`, `imageToScreen(x,y)`, `screenToImage(x,y)`, `loadImage(url)`, `bench`.

## Non-goals
No polygon/circle/ellipse/polyline/point tools (WO-F3), no layer tree, palette or properties panel (WO-F4), no backend calls, no rotation UI.

## Tests required
- Unit: viewport math (zoom to cursor keeps the image point under the cursor fixed; limits), coordinate transforms, keymap matching with `code` and `Mod` on mac/non-mac, select-tool and rect-tool state machines (driven with synthetic events, no Konva).
- E2E on `/dev/sandbox` (Chromium):
  - draw a rect by drag → document contains a rect with expected image coordinates (±0.5 px at 100 %, ±0.1 px at 800 %);
  - zoom with the wheel at a point → that image point stays under the cursor;
  - `Shift` square, `Alt` center;
  - move by drag and by arrows; resize by handle;
  - undo/redo restores exact geometry;
  - digit key changes the active label and the next rect gets it;
  - keyboard works with a non-US layout: dispatch `KeyboardEvent` with `code: "KeyR"` and `key: "r"`/other `key` values and verify the tool switches.
- Bench run: report mean/p95/max frame time for pan and zoom on the reference sequence (not gating yet).

## Acceptance criteria
1. `make check` and `make e2e` PASSED.
2. No React re-render per pointer move (verify with a render counter in the test build; report the count during a 2-second drag).
3. Bench numbers reported; if p95 frame time > 18 ms, list the suspected causes under "Known limitations".
4. Every shortcut used is defined in `keymap.ts` only.

## Documentation
`docs/user-guide.md` started (navigation, select, rectangle, undo, shortcuts so far). `CHANGELOG.md`.

## Workflow and report
`AGENTS.md` §8 and §15. Include bench numbers.
