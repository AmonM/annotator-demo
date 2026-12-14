# CLAUDE.md

This repository's operational law is defined in `AGENTS.md` and imported below, so Claude Code and Codex CLI follow exactly the same rules. Do not duplicate or reinterpret rules here; change `AGENTS.md` instead (see its §17).

@AGENTS.md

## Claude Code specifics

- Directory rules: when working under `frontend/` or `backend/`, the `CLAUDE.md` there imports that directory's `AGENTS.md`. Those rules add to the root rules and never relax them.
- Permission mode: high-autonomy mode (`--dangerously-skip-permissions`) is allowed **only** inside the disposable agent VM described in `AGENTS.md` §7. Never on a workstation with personal files or credentials.
- Use the `gh` CLI for branches and PRs. Never merge.
- Keep the context to the current work order. Do not carry assumptions from earlier sessions; re-read the work order and verify the live repository state.
- The PR body is the final report in the format of `AGENTS.md` §15. Do not end the session with only a chat summary.
