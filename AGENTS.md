# ZenAI Coding Agent Home

本仓库是 ZenAI 项目的 Agent Home Repo，用于集中存放跨仓库共享的 skills、导航指针与跨项目文档。请在本仓库启动会话，再根据下方指针按需访问或克隆各子仓库。

## Other Repos

- **iac** (AWS & Box2 基础设施即代码，使用 Terraform / Terramate 管理 `global/`、`modules/`、`live/`): `repos/ZenAI-International-Corp/iac`. Clone from `git@github.com:ZenAI-International-Corp/iac.git` if missing. 修改前必须先阅读其 `AGENTS.md`（常规变更严禁本地执行 `terraform apply`/`destroy`，必须通过 PR 由 CI/CD 执行）。

## Git Worktree

为仓库 checkout worktree 时，以该仓库下的 `.agents/worktrees/` 作为基础目录（即 `<repo>/.agents/worktrees/<worktree-name>`）。

