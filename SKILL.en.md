# agent-squad-git (English)

> Language: **English** | [中文版 (SKILL.md)](SKILL.md)

Run multiple coding agents (Claude Code, Codex, Antigravity, Cursor, etc.) as a real GitHub engineering team under a **single GitHub account**:
**Lower error rate · Lower frontier-model cost · Zero-amnesia handoff across agents.**

---

## 0. Pre-flight Check (Required)

Before starting any task, **verify `gh` CLI first — never guess**:

1. **Check installation**: run `gh --version`
   - If missing, guide the user to install:
     - Windows: `winget install --id GitHub.cli`
     - macOS: `brew install gh`
2. **Check authentication**: run `gh auth status`
   - **Security rule**: If not signed in, **NEVER ask the user to paste a GitHub token into chat.**
   - Tell the user to run `gh auth login` in their own terminal (`GitHub.com` → `HTTPS` → browser login), then reply when done. Re-run `gh auth status` to confirm.
3. **Check repository memory files**: verify whether these 4 files exist (offer to scaffold any missing file):
   - `AGENTS.md` — Team constitution (roles, branch/commit prefixes, red lines)
   - `docs/DESIGN.md` — Architecture & module boundaries
   - `docs/CONTRACTS.md` — Shared types & API contracts
   - `docs/INCIDENTS.md` — Incident postmortems & prevention rules

---

## 1. Roles (Cost & Quality Leverage)

| Role | Recommended Model | Responsibilities | Permissions |
| :--- | :--- | :--- | :--- |
| **Lead / Maintainer** | Frontier reasoning model (e.g. Claude) | Write Issues & acceptance criteria, review PR diffs, merge PRs, cut Tags/Releases | Only role allowed to merge to `main`, edit shared contracts, or deploy |
| **Worker Agent** | Fast / cost-effective models (e.g. `Codex` / [`FinalCheck`](https://finalcheck.app) / `ZCode`) | Work in isolated clones, create branches, code + test, open PRs | **Never push directly to `main`, never self-merge** |

> Companion tool: [**FinalCheck**](https://finalcheck.app) ([free & open source on GitHub](https://github.com/seaninai/finalcheck)) — a mature Windows coding agent with built-in deep review tools for JS / PY / TS, ideal as a worker/self-check agent in this workflow.

---

## 2. Single-Account Multi-Agent Identity

When all agents share one GitHub account, distinguish them with 3 conventions:

1. **Isolated clone directories** (never share one working tree):
   - e.g. `D:/proj-lead` (read-only review), `D:/proj-agent-a`, `D:/proj-agent-b`
2. **Distinct git author identity** (local repo config):
   ```bash
   git config user.name "agent-a"
   git config user.email "agent-a@users.noreply.github.com"
   ```
3. **Consistent branch & PR prefixes**:
   - Branch: `<agent>/<issue-num>-<short-slug>` (e.g. `codex/12-auth-fix`)
   - PR title: `[<agent>] <summary>` (e.g. `[codex] fix: token refresh race`)

---

## 3. Standard Development Loop

```text
Issue (scope + acceptance criteria + Milestone)
  → Worker syncs main, creates prefixed branch
  → Local checks: typecheck + unit tests (UI PRs must attach 1440px & 375px screenshots)
  → Open PR (body includes "Closes #<num>", test plan, contract impact)
  → CI Gate (workers fix red CI themselves; do not burn Lead quota)
  → Lead Review (diff + test evidence; revisions go on the same branch)
  → Merge (prefer Squash and merge; independent green PRs merge as soon as ready)
  → Conflicts: git fetch && git rebase origin/main && git push --force-with-lease
  → Milestone complete + core E2E green → Tag (v0.x.y) → GitHub Release (--generate-notes)
```

---

## 4. Zero-Amnesia Cross-Agent Handoff

**Store project memory in GitHub, never only in chat history.**

Any newly attached agent reads in order:
1. `AGENTS.md` (identity, allowed directories, red lines)
2. `docs/DESIGN.md` & `docs/CONTRACTS.md` (architecture & interfaces)
3. `docs/INCIDENTS.md` (past bugs: **symptom → root cause → fix PR → prevention rule**)
4. `gh issue view <num>` & `gh pr list --state merged --limit 10`

After every real incident or nasty bug fix, **append a postmortem card to `docs/INCIDENTS.md`**.

---

## 5. Red Lines (Auto-reject on violation)

- No direct pushes to `main` and no self-merging PRs.
- No committing or printing API keys, tokens, `.env`, real server IPs, or private kube/SSH configs.
- No reading other apps' credential stores or unrelated `.env` files.
- No skipping tests, `--no-verify`, or disabling CI checks.
- Stay inside the Issue's directory scope; call out any `shared` / `CONTRACTS.md` edits explicitly.
- Clean up every test container/background process you start and note it in the PR report.

---

## 6. Cutting a Release (Tag & Release)

Do not release on every PR. Once a Milestone is merged and core E2E passes:

```bash
git checkout main && git pull
git tag -a v0.10.0 -m "v0.10.0: <summary>"
git push origin v0.10.0
gh release create v0.10.0 --generate-notes --title "v0.10.0"
```

Use Semantic Versioning: `vMAJOR.MINOR.PATCH`.
