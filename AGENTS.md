# ZenAI Coding Agent Home

本仓库是 ZenAI 项目的 Agent Home Repo，用于集中存放跨仓库共享的 skills、导航指针与跨项目文档。请在本仓库启动会话，再根据下方指针按需访问或克隆各子仓库。

## Other Repos

工作仓库的基础目录从环境变量 `REPOS_DIR` 解析为绝对路径；若 `REPOS_DIR` 不存在，则回退到本仓库根目录下的 `repos`。下文以 `$REPOS_DIR` 表示该基础目录，仓库路径格式为 `$REPOS_DIR/<owner>/<repo>`。

- **iac** (AWS & Box2 基础设施即代码，使用 Terraform / Terramate 管理 `global/`、`modules/`、`live/`): `$REPOS_DIR/ZenAI-International-Corp/iac`. Clone from `git@github.com:ZenAI-International-Corp/iac.git` if missing. 修改前必须先阅读其 `AGENTS.md`（常规变更严禁本地执行 `terraform apply`/`destroy`，必须通过 PR 由 CI/CD 执行）。
- **qianshou** (千手 Monorepo：包含运营端 Web 控制台 `apps/web`、控制面 `apps/console`、AI Agent `apps/brain`、运行时网关 `apps/gateway`、桌面客户端 `apps/runtime`、千手输入法 `apps/ime` 与环境检测 `EnvScanApp`): `$REPOS_DIR/ZenAI-International-Corp/qianshou`. Clone from `git@github.com:ZenAI-International-Corp/qianshou.git` if missing. 访问或修改前请先阅读其 `AGENTS.md`、`docs/GLOSSARY-MAP.md` 与 `docs/adr/`（Multica workspace `zrd`，project `千手` / `dd31f648-0d57-44b3-84b2-e995897a3d36`）。
- **miaobi** (妙笔内容引擎 Monorepo：Go `apps/server`、Next.js `apps/web`、Node/TypeScript `apps/agent`，工作流注册表 `workflows/`): `$REPOS_DIR/ZenAI-International-Corp/miaobi`. Clone from `git@github.com:ZenAI-International-Corp/miaobi.git` if missing. 修改前先阅读其 `AGENTS.md`（合并前 rebase 到 `main`；含数据库迁移的 PR 必须 rebase 后跑 `make migrate-check`；Multica workspace `zrd`，project `妙手` / `8e268b36-a44e-4094-9ed5-dc1ef13707fe`）。
- **kaiwu** (开悟：FastAPI Python 后端 `app/` + React 用户端 `frontend-web/`、运营端 `frontend-admin/`、Flutter 移动端 `frontend-mobile/`): `$REPOS_DIR/ZenAI-International-Corp/kaiwu`. Clone from `git@github.com:ZenAI-International-Corp/kaiwu.git` if missing. 修改前先阅读其 `AGENTS.md`（Multica 工作区 `zrd`，project 开悟 / `d45d6301`，issue 前缀 `ZRD`）。
- **protobufs** (跨服务共享的 Protobuf 契约仓库：buf 管理的 .proto 合约集，覆盖 auth_service / carbuki_service / cs / elevenlabs / yogg 等服务): `$REPOS_DIR/ZenAI-International-Corp/protobufs`. Clone from `git@github.com:ZenAI-International-Corp/protobufs.git` if missing. PR 需通过 Buf CI（buf lint + buf breaking against main）；本地 pre-commit 自动执行 buf format/lint/breaking（要求 buf ≥ 1.54.0）。
- **zhuangyuan** (状元：统一 Web 运营控制台，Next.js App Router + connect-es / connect-query + TanStack Query v5 + next-intl): `$REPOS_DIR/ZenAI-International-Corp/zhuangyuan`. Clone from `git@github.com:ZenAI-International-Corp/zhuangyuan.git` if missing. 修改前先阅读其 `AGENTS.md`（Multica workspace `zrd`）。

## Git Worktree

为仓库 checkout worktree 时，以该仓库下的 `.agents/worktrees/` 作为基础目录（即 `<repo>/.agents/worktrees/<worktree-name>`）。

`.agents/worktrees/` 目录下需有内容为 `*` 的 `.gitignore` 文件，使目录内的 worktree 保持未跟踪。checkout worktree 前确认其存在，缺失则补上。

## Docs

- **The Home Repo Pattern**（The Home Repo Pattern 一文的英文原文存档：单个仓库集中存放 skills、AGENTS.md 与共享文档，并用导航指针指向其他仓库，含可复制的 setup prompt）: `docs/the-home-repo-pattern.md`。来源 <https://www.aihero.dev/the-home-repo-pattern>。

## Skill overrides

- 领域文档布局用 `docs/`：工作仓库的 GLOSSARY / ADR 写作 `docs/GLOSSARY.md`（多上下文 `docs/GLOSSARY-MAP.md`）与 `docs/adr/`，不放仓库根目录。例外：Home Repo 根目录的 `GLOSSARY-MAP.md` 是跨仓库导航指针，保留原位。
- Home Repo 只承载项目无关内容：项目无关文档（如 `CODE_STANDARD`）与通用术语（`docs/GLOSSARY.md`）可读写并纳入版本管理。项目相关的 GLOSSARY / ADR 绝不写入 Home Repo，在哪个仓库工作就写进哪个仓库；项目相关文档允许临时在 Home Repo 读写（草稿放 `.scratch/`），但最终必须落到对应工作仓库并清理 Home Repo 副本。
- When interviewing the user about a plan or decision, ask one question at a time.

## Agent skills

### Issue tracker

issue 在 Multica（workspace `zrd`）跟踪，默认 workspace 层级、不挂 project，用 `multica` CLI 操作；标签仅限团队六标签词汇表。See `docs/agents/issue-tracker.md`.

### Domain docs

跨仓库布局：项目 GLOSSARY 与 ADR 存放在各工作仓库（`docs/` 布局）；Home Repo 仅承载项目无关文档与通用术语（`docs/GLOSSARY.md`）及根目录 `GLOSSARY-MAP.md` 索引。See `docs/agents/domain.md`.
