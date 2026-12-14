# WO-I2 — Acceptance suite, deploy-during-editing test, docs, release notes

- **Branch:** `wo-i2/acceptance-release`
- **Depends on:** WO-I1 and WO-01 (both merged)
- **Requirements:** US-1…US-10 (Day-1 forms), NFR-REL-1…4, NFR-PERF-1…5 (measured), NFR-UX-1 (documentation part)

## Current verified state
All Day-1 features merged. `make deploy-test` proves zero failed requests for version/health traffic during rolling deploys. Verify that every E2E spec named in WO-F2…WO-I1 exists and passes on `main`.

## Goal
Turn "it seems to work" into evidence: one acceptance test per user story, a deploy-while-annotating test with real saves, measured performance, and honest release documentation for `v0.1.0-alpha`.

## Scope
1. **Acceptance suite** `frontend/e2e/acceptance/`: one spec per user story US-1…US-10, each with a header comment listing the acceptance criteria from `SPECIFICATION.md` §A9 it proves (US-4 lives in step 2; US-10 is "conflict detection" in Day-1 — say so). Reuse existing specs by moving or importing them; do not duplicate logic. `make e2e` runs them all.
2. **Deploy-during-editing test** (`deploy/tests/deploy_while_editing.spec.ts` or Python + Playwright, runnable via `make deploy-test`):
   - Compose stack at version A; a Playwright browser logged in as an annotator performs a scripted session: draw 60 shapes over about 3 minutes (rects, polygons, moves, deletes, undo), with natural pauses so autosave fires repeatedly;
   - meanwhile `deploy-backend.sh` runs A → B → A;
   - at the end: wait for `Saved`; fetch the document through the API; assert it **deep-equals** the browser's document (via test hook);
   - assert the UI never showed `Conflict`, never showed a login prompt, never showed an error; `Saving…` and `Offline` durations are recorded and reported;
   - assert the server revision count equals the number of distinct saves acknowledged (no duplicate revisions from retries).
3. **Frontend-deploy check:** with the editor open on release 1, deploy release 2 and 3 with `deploy-frontend.sh`; the open page keeps working (lazy chunks load), shows the "new version" banner, and is never reloaded automatically.
4. **Performance measurement** with the bench and the real app (24 MP synthetic image, 1,000 regions): pan/zoom frame times, drawing latency, image switch with and without prefetch, cold and warm app load. Write `docs/performance.md` with the numbers, the hardware/browser used, and a comparison against NFR-PERF-1…5 (met / not met / not measured).
5. **Docs for the release:** `README.md` final quickstart; `docs/user-guide.md` complete (generated keymap section checked against `keymap.ts` by a test); `docs/operations.md` reviewed end to end; `docs/known-limitations.md` (everything in `AGENTS.md` §3.2, assumptions A-1…A-8, anything found here); `CHANGELOG.md` "v0.1.0-alpha" section.
6. **Bug fixes only** for defects the acceptance work uncovers, each listed separately in the report with its test. No new features.

## Non-goals
No new features, no deferred items, no performance optimization work beyond trivial fixes (report findings instead), no version tag (the human tags the release).

## Tests required
Everything above, plus the full `make check`, `make e2e`, `make deploy-test` on a clean VM.

## Acceptance criteria
1. Every user story US-1…US-10 has an acceptance spec that PASSED (US-4 via the deploy-during-editing test).
2. Deploy-during-editing: documents deep-equal, zero conflicts/errors/logouts, report includes the timing summary.
3. `docs/performance.md` exists with measured numbers and an honest met/not-met table.
4. Release docs consistent with behavior; the word "alpha" used; no forbidden overclaiming words (`AGENTS.md` §12).

## Workflow and report
`AGENTS.md` §8 and §15. The report must include a table: user story → spec file → result.
