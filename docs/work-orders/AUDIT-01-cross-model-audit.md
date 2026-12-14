# AUDIT-01 — Cross-model audit brief for `v0.1.0-alpha`

Give this brief to a strong model from a **different model family** than the one that built the code (and than the strategic model), with read access to the repository at the tagged commit. Archive its answer as `docs/reviews/AUDIT-01.md`. The strategic model then classifies each finding (current-scope defect / missing test / documentation drift / future work / rejected) and turns accepted current-scope findings into repair work orders.

---

## Prompt for the auditor

You are auditing a self-hosted, browser-based image annotation tool for computer-vision projects, at commit `<SHA>` of `<repository URL>`. It is released as **v0.1.0-alpha**. Your job is to find problems, not to praise.

**Read first:** `SPECIFICATION.md`, `AGENTS.md` (especially §3 scope, §5 invariants), `shared/annotation-schema/README.md`, `docs/known-limitations.md`, `docs/performance.md`, `docs/operations.md`.

**Implemented scope:** `AGENTS.md` §3.1. **Deliberately excluded:** `AGENTS.md` §3.2 and §3.3 — do not report missing excluded features as defects; you may list them separately if you think the exclusion is dangerous.

**Questions, in priority order:**
1. **Data loss.** Is there any path where an annotator's change can be lost: browser crash, network loss, backend restart or deploy, conflict handling, IndexedDB failure or quota, logout/session expiry, switching images quickly, two tabs on the same image? Point to code.
2. **Save correctness.** Are saves really revision-guarded and idempotent under concurrent processes (two backend instances, SQLite WAL)? Can retries create duplicate or out-of-order revisions?
3. **Zero-disruption deploy.** Do the deploy scripts and the proxy configuration actually avoid failed requests? Are migrations safe for the old version running alongside the new one?
4. **Coordinate correctness.** Are coordinates stored and exported exactly per the convention (pixel-corner origin, EXIF-oriented displayed image, rotation around center)? Check the COCO export math.
5. **Schema and validation.** Do frontend and backend enforce the same rules (JSON Schema and S-1…S-8)? Any way to store an invalid document?
6. **Security.** Authentication, session handling, origin check, upload validation, path handling in storage, role enforcement, logging of sensitive data, secrets in the repository.
7. **Performance and ergonomics.** Anything in rendering, input handling or sync that will make the editor feel slow or unpredictable for experts working for hours? Any modal or blocking interaction in the annotation loop?
8. **Tests.** Which critical behaviors are untested or tested only with mocks that hide the risk? Name the tests that would not fail if the behavior broke.
9. **Documentation honesty.** Do README, user guide, operations runbook and known limitations match the implementation? Any overclaiming?

**Output format:**
- A table of findings: ID, severity (critical / high / medium / low), area, description, evidence (file:line or test), suggested fix, and whether it is in the implemented scope.
- A short list of things that are done well **only if** they matter for the release decision.
- Your overall judgment: is this credible as an alpha for real annotators on real (non-critical) projects? What must be fixed first?
