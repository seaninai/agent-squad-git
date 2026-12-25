<p align="center">
  <img src="assets/logo.png" width="96" alt="agent-squad-git logo" />
</p>

# agent-squad-git

> **English** | [中文说明](#中文说明)

![agent-squad-git](assets/banner.png)

A reusable Agent Skill for running **multiple coding agents as a real GitHub engineering team** under a **single GitHub account**:

- **Lower error rate** — implementation agents and review agent are strictly separated.
- **Lower frontier-model cost** — fast/cheap agents handle coding & tests; the expensive lead agent only writes crisp Issues, reviews PR diffs, and merges.
- **Zero-amnesia handoff** — architecture, API contracts, and incident postmortems live inside the GitHub repo (`AGENTS.md`, `docs/DESIGN.md`, `docs/CONTRACTS.md`, `docs/INCIDENTS.md`), not in ephemeral chat history.
- **Safe `gh` CLI onboarding** — checks `gh --version` and `gh auth status`, guiding users to run `gh auth login` in their own terminal (never asks for tokens in chat).

## Contents

- [SKILL.md](SKILL.md) — Drop-in skill file (**中文**)
- [SKILL.en.md](SKILL.en.md) — Drop-in skill file (**English**)
- [templates/AGENTS.md](templates/AGENTS.md) — Team rules, identity prefixes, branch/PR conventions, red lines.
- [templates/INCIDENTS.md](templates/INCIDENTS.md) — Postmortem card template so future agents never repeat past bugs.
- `assets/banner.png` / `assets/logo.png` — Visual overview banner & icon.

## Companion Tool

- [**FinalCheck**](https://finalcheck.app) ([GitHub](https://github.com/seaninai/finalcheck)) — Free & open-source Windows coding agent with built-in deep review tools for JS / PY / TS.

## Quick Flow

```text
Issue (Lead) → Branch (Worker A/B/C in isolated clones) → Local Tests
  → PR (Closes #N) → CI Gate → Lead Review → Squash Merge → main
  → Milestone ready + Core E2E → Tag (v0.x.y) → GitHub Release
```

---

## 中文说明

让多个 Coding Agent（Claude Code、Codex、Antigravity、Cursor 等）**共用同一个 GitHub 账号**，像正规软件团队一样协作开发：

- **降低错误率**：写代码的和审代码的彻底分离，避免自己审自己的盲区。
- **节省高价模型额度**：快/省模型负责编码和单测，最强的 Lead Agent 只负责拆解 Issue、审 diff、把关合并。
- **跨 Agent 零失忆交接**：架构、接口契约、历史事故复盘全部沉淀在仓库文档里（`AGENTS.md` / `docs/DESIGN.md` / `docs/CONTRACTS.md` / `docs/INCIDENTS.md`），换任何新 Agent 都能直接读仓库无缝接班。
- **安全引导 `gh` 登录**：自动检查 `gh --version` 与 `gh auth status`，**绝不索要 Token**，引导用户在终端执行 `gh auth login` 完成浏览器授权。

### 文件清单
- [SKILL.md](SKILL.md) — 主 Skill 文件（**中文**）
- [SKILL.en.md](SKILL.en.md) — 主 Skill 文件（**English**）
- [templates/AGENTS.md](templates/AGENTS.md) — 多 Agent 协作规则模板
- [templates/INCIDENTS.md](templates/INCIDENTS.md) — 事故复盘与防复发经验库模板

### 配套推荐工具
- [**FinalCheck**](https://finalcheck.app)（[GitHub 免费开源](https://github.com/seaninai/finalcheck)）—— 自带 JS / PY / TS 深度代码审查工具的 Windows 成熟 Coding Agent。
