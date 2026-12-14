# WO-F1 — Core domain: document model, validation, geometry, commands, undo/redo

- **Branch:** `wo-f1/core-domain`
- **Depends on:** WO-00 (merged)
- **Requirements:** FR-EDIT-1, FR-GROUP-1, FR-GROUP-2, FR-GROUP-6, FR-GROUP-7 (logic), FR-LABEL-1, FR-EDIT-2…6 (logic), INV-1, INV-3, INV-10, NFR-MAINT-2

## Current verified state
WO-00 merged: Vite/React/TS skeleton, ESLint boundaries, Vitest. `frontend/src/core/` contains only a trivial export. The schema lives in `shared/annotation-schema/`. Track B works in `backend/` in parallel; do not touch it.

## Goal
The heart of the editor as pure, exhaustively tested TypeScript: everything an annotator can do to a document is a command that keeps the document valid and can be undone exactly.

## Scope (all in `frontend/src/core/`, rules in `frontend/AGENTS.md` F2)
1. **Types** mirroring the v1 schema (`AnnotationDocument`, `GroupNode`, `RegionNode`, `Geometry` union, etc.) and `SCHEMA_VERSION = 1`.
2. **Validation:** Ajv against the schema file imported from `shared/` (configure Vite/TS path alias; do not copy the file) + structural invariants S-1…S-5, S-7 (finite), S-8. Returns a list of `{path, message}`. The two files in `shared/annotation-schema/examples/` are test fixtures.
3. **IDs and clock:** `IdGenerator` interface; UUIDv7 implementation; deterministic test implementation. `Clock` interface.
4. **Geometry:** bounds for every kind (rotation-aware), hit tests (inside rect/ellipse/circle/polygon; distance to segment/polyline/point), polygon area, ellipse/circle → N-gon, rotated-rect corners, translate, scale about an anchor (all kinds; circles stay circles using the larger scale factor), clamp to image `[0,W]×[0,H]` (S-7), vertex insert/move/delete with validity guards.
5. **Tree helpers:** parent/children lookup, ancestors, descendants, effective visibility/lock, ordering list of a node, z-index helpers, deep clone of a subtree with fresh IDs.
6. **Commands** (each a pure function returning the new document; executed through history):
   `createNodes` (with target parent and index), `deleteNodes` (`mode: "withContents" | "ungroupFirst"` for groups), `updateNodeFields` (name, labelId, notes, visible, locked), `setGeometry`, `translateNodes` (skips locked, moves group descendants), `scaleNodes`, `group` (new group placed at the position of the top-most selected node, children keep relative z-order; nodes from different parents allowed — they move into the new group), `ungroup` (children take the group's place in the parent's ordering, in order), `reorder` (`forward | backward | toFront | toBack` within the same ordering list), `pasteSubtrees` (fresh IDs, optional offset), `insertVertex`, `moveVertex`, `deleteVertex` (refuses to go below the minimum point count).
7. **History:** Immer `produceWithPatches`; undo/redo; depth 200; transactions `begin/update/commit/cancel` that coalesce a gesture into one entry; `canUndo/canRedo`; labels for each entry ("Move 3 regions").
8. **Store:** a Zustand store (vanilla, usable outside React) holding `{document, history}`, with selectors and a `dispatch(command)` API. Selection, viewport and active tool are **not** in this store (they are UI state, added in WO-F2).

## Non-goals
No React components, no Konva, no network, no IndexedDB, no export formats.

## Tests required
- Unit tests for every geometry helper with hand-computed expectations, including rotation and clamping edge cases.
- Unit tests for every command, including locked/hidden behavior and error cases.
- **Property-based (fast-check), at least 200 runs each:**
  1. after any random sequence of valid commands, the document validates (schema + structural);
  2. undoing the whole sequence returns a document deep-equal to the start; redoing it returns the end state;
  3. `group` then `ungroup` restores order and geometry;
  4. paste never reuses an existing ID.
- Transaction tests: 100 `update` calls inside one transaction produce one undo entry; `cancel` restores the exact pre-gesture document.
- Both example fixtures validate; mutated fixtures (each S-rule broken) fail with the right path.

## Acceptance criteria
1. `make check` PASSED; `src/core` line coverage ≥ 90 % (report the number).
2. ESLint boundaries confirm `core` imports nothing else from `src`.
3. All property tests PASSED with the seed printed in the report.

## Documentation
Short `frontend/src/core/README.md`: concepts, command list, how to add a command. `CHANGELOG.md`.

## Workflow and report
`AGENTS.md` §8 and §15.
