# ZenAI Coding Agent Home

本仓库是 ZenAI 项目的 Agent Home Repo，用于集中存放跨仓库共享的 skills、导航指针与跨项目文档。请在本仓库启动会话，再根据下方指针按需访问或克隆各子仓库。

## Other Repos

- **iac** (AWS & Box2 基础设施即代码，使用 Terraform / Terramate 管理 `global/`、`modules/`、`live/`): `repos/ZenAI-International-Corp/iac`. Clone from `git@github.com:ZenAI-International-Corp/iac.git` if missing. 修改前必须先阅读其 `AGENTS.md`（常规变更严禁本地执行 `terraform apply`/`destroy`，必须通过 PR 由 CI/CD 执行）。
- **qianshou** (千手 Monorepo：包含运营端 Web 控制台 `apps/web`、控制面 `apps/console`、AI Agent `apps/brain`、运行时网关 `apps/gateway`、桌面客户端 `apps/runtime`、千手输入法 `apps/ime` 与环境检测 `EnvScanApp`): `repos/ZenAI-International-Corp/qianshou`. Clone from `git@github.com:ZenAI-International-Corp/qianshou_server.git` if missing. 访问或修改前请先阅读其 `AGENTS.md`、`docs/GLOSSARY-MAP.md` 与 `docs/adr/`（Multica workspace `gg-bond`，project `千手` / `dd31f648-0d57-44b3-84b2-e995897a3d36`）。

## Git Worktree

为仓库 checkout worktree 时，以该仓库下的 `.agents/worktrees/` 作为基础目录（即 `<repo>/.agents/worktrees/<worktree-name>`）。

