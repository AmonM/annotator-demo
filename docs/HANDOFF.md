# Project Handoff

> Snapshot for the next strategic session. Not authoritative over the live repository: verify `main`, open PRs and CI first.
> Updated by the strategic model after every merge.

## Current truth
- **Date:** 2026-12-14
- **Main branch state:** governance documents only (`SPECIFICATION.md`, `AGENTS.md`, `CLAUDE.md`, layered `AGENTS.md`/`CLAUDE.md`, annotation schema, ADR-0001, work orders, PR template). No application code yet.
- **Open PRs:** none.
- **Recently merged PRs:** none.
- **Known CI status:** no CI yet (created by WO-00).

## Product goal
- **Current milestone:** Day-1 release `v0.1.0-alpha` (scope: `AGENTS.md` §3.1).
- **Release target:** end of Day 1; called "alpha" everywhere.

## Implemented
- Nothing yet.

## Missing
- Everything in `docs/work-orders/README.md`.

## Non-negotiable rules
- `AGENTS.md` §5 invariants INV-1…INV-15, especially: no data loss (INV-4), interaction never waits on network (INV-5), revision-guarded idempotent saves (INV-6), additive-only API (INV-8), expand → contract migrations (INV-9).
- Agents never merge. Skipped is not passed.

## Working assumptions awaiting confirmation
- A-1…A-8 in `AGENTS.md` §1 / ADR-0001.

## Next recommended task
- WO-00 (foundation). After it merges: start Track F (WO-F1) and Track B (WO-B1) in parallel, and WO-01 if a third executor is available.

## Do not do next
- Do not start any integration work (WO-I1) before WO-B3 and WO-F2 are merged.
- Do not build deferred items (`AGENTS.md` §3.2) or non-goals (§3.3).

## Decision log
| Date | Decision | By |
|---|---|---|
| 2026-12-14 | Proceed with specification defaults as working assumptions A-1…A-8; Day-1 alpha scope; rolling two-instance deploy instead of admin-API switching. | Human lead, on strategic model's proposal |
