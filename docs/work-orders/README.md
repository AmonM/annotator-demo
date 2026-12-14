# Day-1 work-order plan — `v0.1.0-alpha`

Each work order (WO) is one PR-sized task for one execution agent in a fresh context. The strategic model wrote them; the human lead approves merges. Scope of the release: `AGENTS.md` §3.1.

## 1. Sequence and parallel tracks

```
                    ┌─ Track F (executor 1): WO-F1 ─► WO-F2 ─► WO-F3 ─► WO-F4 ─┐
WO-00 foundation ───┤                                                          ├─► WO-I1 ─► WO-I2 ─► WO-V1 ─► AUDIT-01 ─► release v0.1.0-alpha
                    ├─ Track B (executor 2): WO-B1 ─► WO-B2 ─► WO-B3 ──────────┤
                    └─ Ops (executor 3, or executor 2 after WO-B3): WO-01 ─────┘
```

| WO | Title | Depends on | Track | Touches |
|---|---|---|---|---|
| WO-00 | Foundation: repo skeleton, tooling, CI, compose, proxy | — | — | everything (skeleton only) |
| WO-01 | Zero-disruption deploy, backups, ops runbook | WO-00 | Ops | `deploy/`, `backend/app/main.py` (health/drain), `docs/operations.md` |
| WO-B1 | Database, auth, users, projects, label taxonomy | WO-00 | B | `backend/`, `shared/api/`, generated client |
| WO-B2 | Images: upload, storage, thumbnails, EXIF, list, status, queue | WO-B1 | B | `backend/`, `shared/api/`, generated client |
| WO-B3 | Annotations: save/load, revisions, conflicts, export | WO-B2 | B | `backend/`, `shared/api/`, generated client |
| WO-F1 | Core domain: document model, validation, geometry, commands, undo | WO-00 | F | `frontend/src/core/` |
| WO-F2 | Canvas, viewport, select/move, rectangle, keymap, sandbox, bench | WO-F1 | F | `frontend/src/{render,tools,input,ui,app,test}` |
| WO-F3 | Remaining tools and editing operations | WO-F2 | F | `frontend/src/{core,render,tools,input}` |
| WO-F4 | Layer tree, grouping UI, labels palette, properties, display panel | WO-F3 | F | `frontend/src/{ui,app,input}` |
| WO-I1 | Integration: login, projects, images, autosave/outbox, navigation | WO-B3, WO-F4 | — | `frontend/src/{sync,app,ui}` |
| WO-I2 | Acceptance suite, deploy-during-editing test, docs, release notes | WO-I1, WO-01 | — | `frontend/e2e/`, `deploy/tests/`, docs |
| WO-V1 | Verification-only run on `main` | WO-I2 | — | nothing (no edits) |
| AUDIT-01 | Cross-model audit brief (different model family) | WO-V1 | — | nothing (review) |

**Merge conflicts by design are minimal:** Track F never touches `backend/` or `shared/api/`; Track B never touches `frontend/src/` except the generated client folder `frontend/src/sync/api/generated/`, which Track F never edits.

## 2. How to launch an executor

In a fresh agent session inside the agent VM, from the repository root, give exactly this prompt (replace the ID):

```text
Read AGENTS.md (and CLAUDE.md if you are Claude Code), then the AGENTS.md of every
directory you will touch. Then execute the work order docs/work-orders/WO-XX-*.md
exactly. Verify its "Current verified state" against the live repository first.
Install anything you need inside this VM yourself. Open a PR with the full report
from AGENTS.md §15 as the PR body. Do not merge.
```

## 3. The review loop for each PR (human ↔ strategic model)

1. Paste the PR URL (or the PR body if the strategic model has no repository access) to the strategic model.
2. The strategic model returns a **decision brief**: recommendation (merge / repair / reject), goal match, evidence, risks, decision needed.
3. Ask at least one hard question when anything is unclear ("Which test fails if X breaks?", "What did it change outside scope?").
4. Repair → the strategic model writes a narrow repair order for the same branch. Merge → the human merges; the strategic model updates `docs/HANDOFF.md`.

## 4. Day-1 timing (realistic, not promised)

With two executors in parallel and a review turnaround of about 10–15 minutes, each PR cycle typically takes 45–90 minutes. The critical path is WO-00 → F1 → F2 → F3 → F4 → I1 → I2 → V1: eight cycles, roughly 8–11 hours. If the day runs short, the cut order is: (1) move WO-F4's display-adjust panel and cheat sheet to a follow-up, (2) cut WO-I2 down to the US-3/US-4/US-5 acceptance tests, (3) ship without AUDIT-01 but keep the release labeled "alpha, unaudited".
