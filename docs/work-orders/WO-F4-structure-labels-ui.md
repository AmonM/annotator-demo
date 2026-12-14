# WO-F4 — Layer tree, grouping UI, label palette, properties, display panel

- **Branch:** `wo-f4/structure-ui`
- **Depends on:** WO-F3 (merged)
- **Requirements:** FR-GROUP-1…7 (FR-GROUP-3 without drag-and-drop), FR-LABEL-1, -2, -4, -6, FR-VIEW-6, FR-VIEW-7 (panel), FR-KEY-1 (cheat sheet), NFR-UX-2…4, US-2, US-7, INV-12

## Current verified state
WO-F3 merged: all Day-1 tools, editing, clipboard, z-order, lock/hide, display options via shortcuts. The sandbox has a fixture taxonomy.

## Goal
The professional editor shell around the canvas: annotators see and control the structure (layer tree, groups, names, labels) and can see the image clearly (adjustments), all keyboard-first.

## Scope (rules: `frontend/AGENTS.md` F7)
1. **Layout** per `SPECIFICATION.md` Appendix 2: left toolbar (tools with tooltips showing shortcuts), center canvas, right panels (Layers, Properties, Image adjust), top bar placeholder for image navigation and save state (filled in WO-I1), bottom status bar. Panels collapsible; `Tab` toggles all side panels; dark theme tokens.
2. **Label palette:** list of the project's (here: fixture) taxonomy as a tree with color swatches and hotkey badges; click = set active label (or apply to selection when something is selected), same as digits `1`–`9`; shows the active label clearly.
3. **Layer tree** (virtualized for ≥ 5,000 rows): hierarchy with expand/collapse, icons per kind, color from label, name (or `<label> <kind>` placeholder when empty), visibility and lock toggles per row; multi-select with click/`Shift`/`Mod` synced both ways with the canvas; inline rename on double-click or `F2` (`Enter` commits, `Esc` cancels); move up/down buttons mapping to `reorder`. No drag-and-drop.
4. **Grouping:** `Mod+G` groups the selection; `Mod+Shift+G` ungroups selected groups; toolbar/tree buttons for both. **Entering groups:** double-click a group on the canvas (or in the tree) enters it so its children can be selected individually; breadcrumb in the status bar; `Esc` exits one level.
5. **Delete group choice (FR-GROUP-7):** deleting a selection that contains a group opens a small non-modal popover anchored near the selection: "Delete group and contents" / "Delete group only (keep contents)"; `Enter` picks the first, `Esc` cancels; plain regions delete without asking.
6. **Properties panel** for a single selection: name, label (searchable select limited to the taxonomy, plus "unlabeled"), notes (multi-line), kind-specific read-only geometry summary (e.g. bbox, vertex count, area in px²). Multi-selection: label and visibility/lock can be set for all; name/notes hidden.
7. **Image adjust panel:** brightness, contrast, gamma, invert (applied to the image layer only via a Konva filter with caching; re-filter only on change), fill opacity, outline-only; "Reset" button; values persist per browser (localStorage, wrapped in try/catch) but are never saved into documents.
8. **Cheat sheet** overlay on `?`: generated from `keymap.ts`, grouped, searchable; `Esc` closes. (An overlay, not a modal: canvas shortcuts are suspended while it is open, nothing else is blocked.)
9. All strings in `src/ui/strings.ts`; all interactive elements with accessible names and `data-testid`s.

## Non-goals
No backend, no login, no image navigation, no attributes UI, no drag-and-drop, no label search shortcut (`L`), no rotation.

## Tests required
- Component tests: layer tree (rendering hierarchy, selection sync, rename commit/cancel, visibility/lock toggles), label palette (apply vs set active), properties panel (single vs multi), delete-group popover.
- E2E: `us-02-hierarchy.spec.ts` (US-2 acceptance criteria incl. undo/redo of group/ungroup and nested groups via the tree's up/down and group commands), `us-07-see-clearly.spec.ts` (adjustments change the image layer and do not change the document; crisp pixels at 800 % verified by reading a canvas pixel pair across a pixel boundary), enter/exit group, cheat-sheet lists every keymap entry.
- Performance: layer tree with 5,000 nodes scrolls without dropping below 50 fps in the bench (add a tree scenario to `/dev/bench`).

## Acceptance criteria
1. `make check` and `make e2e` PASSED.
2. US-2 and US-7 PASSED in the sandbox.
3. No modal dialog anywhere in the annotation loop (reviewable: list every overlay/popover in the report).

## Documentation
`docs/user-guide.md`: layers, groups, labels, properties, adjustments, cheat sheet. `CHANGELOG.md`.

## Workflow and report
`AGENTS.md` §8 and §15.
