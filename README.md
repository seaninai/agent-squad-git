<p align="center">
  <img src="assets/logo.png" width="96" alt="agent-squad-git logo" />
</p>

# agent-squad-git

![agent-squad-git](assets/banner.png)

A reusable Agent Skill for running **multiple coding agents as a real GitHub engineering team** under a **single GitHub account**:

- **Lower error rate** — implementation agents and review agent are strictly separated.
- **Lower frontier-model cost** — fast/cheap agents handle coding & tests; the expensive lead agent only writes crisp Issues, reviews PR diffs, and merges.
- **Zero-amnesia handoff** — architecture, API contracts, and incident postmortems live inside the GitHub repo (`AGENTS.md`, `docs/DESIGN.md`, `docs/CONTRACTS.md`, `docs/INCIDENTS.md`), not in ephemeral chat history.
- **Safe `gh` CLI onboarding** — checks `gh --version` and `gh auth status`, guiding users to run `gh auth login` in their own terminal (never asks for tokens in chat).

## Contents

- `SKILL.md` — Drop-in skill file for Claude Code / Codex / Antigravity / Cursor.
- `templates/AGENTS.md` — Team rules, identity prefixes, branch/PR conventions, red lines.
- `templates/INCIDENTS.md` — Postmortem card template so future agents never repeat past bugs.
- `assets/banner.png` — Visual overview banner.

## Quick Flow

```text
Issue (Lead) → Branch (Worker A/B/C in isolated clones) → Local Tests
  → PR (Closes #N) → CI Gate → Lead Review → Squash Merge → main
  → Milestone ready + Core E2E → Tag (v0.x.y) → GitHub Release
```
