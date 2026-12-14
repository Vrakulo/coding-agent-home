# ZenAI Coding Agent Home

本仓库是 ZenAI 项目的 Agent Home Repo，用于集中存放跨仓库共享的 skills、导航指针与跨项目文档。请在本仓库启动会话，再根据下方指针按需访问或克隆各子仓库。

## Other Repos

- **iac** (AWS & Box2 基础设施即代码，使用 Terraform / Terramate 管理 `global/`、`modules/`、`live/`): `repos/ZenAI-International-Corp/iac`. Clone from `git@github.com:ZenAI-International-Corp/iac.git` if missing. 修改前必须先阅读其 `AGENTS.md`（常规变更严禁本地执行 `terraform apply`/`destroy`，必须通过 PR 由 CI/CD 执行）。
- **qianshou** (千手 Monorepo：包含运营端 Web 控制台 `apps/web`、控制面 `apps/console`、AI Agent `apps/brain`、运行时网关 `apps/gateway`、桌面客户端 `apps/runtime`、千手输入法 `apps/ime` 与环境检测 `EnvScanApp`): `repos/ZenAI-International-Corp/qianshou`. Clone from `git@github.com:ZenAI-International-Corp/qianshou_server.git` if missing. 访问或修改前请先阅读其 `AGENTS.md`、`docs/GLOSSARY-MAP.md` 与 `docs/adr/`（Multica workspace `gg-bond`，project `千手` / `dd31f648-0d57-44b3-84b2-e995897a3d36`）。
- **miaobi** (妙笔内容引擎 Monorepo：Go `apps/server`、Next.js `apps/web`、Node/TypeScript `apps/agent`，工作流注册表 `workflows/`): `repos/ZenAI-International-Corp/miaobi`. Clone from `git@github.com:ZenAI-International-Corp/miaobi.git` if missing. 修改前先阅读其 `AGENTS.md`（合并前 rebase 到 `main`；含数据库迁移的 PR 必须 rebase 后跑 `make migrate-check`；Multica workspace `gg-bond`，project `妙手` / `8e268b36-a44e-4094-9ed5-dc1ef13707fe`）。
- **kaiwu** (开悟：FastAPI Python 后端 `app/` + React 用户端 `frontend-web/`、运营端 `frontend-admin/`、Flutter 移动端 `frontend-mobile/`): `repos/ZenAI-International-Corp/kaiwu`. Clone from `git@github.com:ZenAI-International-Corp/Zen-Enlightenment-legacy.git` if missing. 修改前先阅读其 `AGENTS.md`（Multica 工作区 `gg-bond`，project 开悟 / `d45d6301`，issue 前缀 `GGB`）。

## Git Worktree

为仓库 checkout worktree 时，以该仓库下的 `.agents/worktrees/` 作为基础目录（即 `<repo>/.agents/worktrees/<worktree-name>`）。

## Docs

- **The Home Repo Pattern**（The Home Repo Pattern 一文的英文原文存档：单个仓库集中存放 skills、AGENTS.md 与共享文档，并用导航指针指向其他仓库，含可复制的 setup prompt）: `docs/the-home-repo-pattern.md`。来源 <https://www.aihero.dev/the-home-repo-pattern>。

## Skill overrides

- When a workflow would write `GLOSSARY.md` or `GLOSSARY-MAP.md` at the repo root, use `docs/` instead.
- When interviewing the user about a plan or decision, ask one question at a time.
