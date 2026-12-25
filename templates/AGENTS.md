# AGENTS.md — 多 Agent 协作规则（开工前必读）

本仓库采用单账号多 Agent 协作模式：
**Issue → 分支 → 本地开发与测试 → PR → CI → 审查 → 合并 → Tag/Release**。

| 角色 | 担当 | 负责目录 | 提交署名 | 分支/PR 前缀 |
| :--- | :--- | :--- | :--- | :--- |
| 维护者 / 审查者 | `<Lead Agent>` | 全局审查、合并、发版、基础设施 | `lead-agent` | `maint/` |
| 开发者 A | `<Agent A>` | `api/`、`db/` | `agent-a` | `a/` / `[agent-a]` |
| 开发者 B | `<Agent B>` | `web/` | `agent-b` | `b/` / `[agent-b]` |

## 开工前必做
1. 阅读 `docs/DESIGN.md`、`docs/CONTRACTS.md`、`docs/INCIDENTS.md`。
2. 阅读分配给你的 Issue：`gh issue view <编号>`。
3. 在**你自己的独立克隆目录**工作，先执行：
   ```bash
   git checkout main && git pull
   git checkout -b <prefix>/<issue号>-<简短描述>
   ```

## 提交 PR 规范
```bash
git push -u origin HEAD
gh pr create --title "[<prefix>] <做了什么>" --body "Closes #<issue号>

## 做了什么
## 怎么测试的
## 对共享契约/类型的改动（没有写「无」）
## 已知问题"
```

- 一个 PR 只做一件事（对应一个 Issue）。
- 收到修改意见后在**同一分支**继续提交推送，不要重开 PR。
- `main` 领先导致冲突时：`git fetch && git rebase origin/main`，解冲突后 `git push --force-with-lease`。

## 禁令红线
- ❌ 直推 `main` 或自行合并 PR
- ❌ 提交/打印任何 API Key、Token、`.env`、真实服务器 IP 或私密配置
- ❌ `--no-verify`、跳过测试或关掉 CI
- ❌ 留下测试用容器或后台进程不清理
