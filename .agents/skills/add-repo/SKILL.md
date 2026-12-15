---
name: add-repo
description: 向当前 Home Repo 增量添加并纳管新的子仓库。基于 The Home Repo Pattern，自动盘点目标仓库的引导文件（AGENTS.md/CLAUDE.md）、skills 与面向 Agent 的共享文档，按 shared / duplicate / repo-specific / installed 四分桶审计，经用户确认后将共享物料上移至 Home Repo、清理子仓库重复副本，并更新 Home Repo 的 AGENTS.md 导航指针。当用户要求"添加仓库到 Home Repo""把某仓库接入/纳管进来"或调用 add-repo 时使用。
---

# Add Repo to Home Repo

按照 [The Home Repo Pattern](https://www.aihero.dev/the-home-repo-pattern) 将一个或多个子仓库增量纳入当前 Home Repo。在获得用户在第 3 步的方案确认前，**只读不写**，且绝不读取 `.env` 等密钥文件。

## Step 1: 定位并盘点目标仓库

1. 确认用户要添加的目标仓库（本地路径或远程 Git URL）：
   - 所有纳管仓库的基础目录从环境变量 `REPOS_DIR` 解析为绝对路径；若 `REPOS_DIR` 不存在，则回退到本仓库根目录下的 `repos`。路径格式固定为 `$REPOS_DIR/<owner-name>/<repo-name>`（例如 `$REPOS_DIR/ZenAI-International-Corp/iac`）。
   - 若 `$REPOS_DIR/<owner-name>/<repo-name>` 已存在，检查其 Git remote（`git -C <path> remote get-url origin`）、默认分支与工作区状态；若用户从外部已有路径迁入或指定了远程 URL 且 `$REPOS_DIR/<owner-name>/<repo-name>` 尚不存在，先扫描外部路径或克隆至 `$REPOS_DIR/<owner-name>/<repo-name>`。
2. 检查目标仓库的职责简介（通过 `README.md`、`AGENTS.md` 或 `gh repo view`），提炼一句简明描述，以及 Agent 访问该仓库前必须注意的提示（例如"修改前先读其 `AGENTS.md`"、"PR 目标分支为 `dev`"等）。

## Step 2: 盘点并分类共享物料

扫描目标仓库内的以下内容：
- 所有 skill（包含 `SKILL.md` 的目录，如 `.agents/skills/`、`skills/`、`.claude/skills/` 等）
- 引导文件（`AGENTS.md`、`CLAUDE.md`）
- 面向 Agent 的工程文档（编码规范、术语表 `GLOSSARY.md`、架构决策记录 ADR 等）

将每个条目归入以下四个分类（bucket）之一，并与当前 Home Repo 中已有的物料做对比：
- **shared**：跨多个仓库通用的规范、文档或 skill，应上移至 Home Repo。
- **duplicate**：在目标仓库与 Home Repo（或其他已纳管仓库）中重复出现的同一物料；对比差异（diff）并标记最新版本。
- **repo-specific**：仅适用于该目标仓库自身的代码结构、构建/测试命令或业务领域的规范与文档，保留在目标仓库原处。
- **installed**：来自公开 skills 仓库或第三方市场、通过全局/工具链安装的 skill，保持原状。

## Step 3: 确认迁移与指针方案（Checkpoint）

向用户展示：
1. **物料归类与去向表**：列出在目标仓库中发现的每个条目、当前位置、所属分类（bucket）以及目标处理方式：
   - `shared` / `duplicate`：移入 Home Repo（保留单一最新副本，skill 放入 `.agents/skills/<skill-name>/`）
   - `repo-specific`：留在目标仓库原处
   - `installed`：保持已安装状态不变
2. **`AGENTS.md` 导航指针预览**：展示将在 Home Repo 的 `AGENTS.md` `## Other Repos` 章节中新增的指针行，格式为：
   ```markdown
   - **<name>** (<仓库简介>): `$REPOS_DIR/<owner-name>/<repo-name>`. Clone from `<remote>` if missing. <可选提示，如：修改前先阅读其 `AGENTS.md`>
   ```
   - 若 Home Repo 纳管的仓库超过约 20 个，建议按业务领域拆分为 `repos/<area>.md` 并在 `AGENTS.md` 中做渐进式披露（Progressive Disclosure）指向这些文件。

停下并等待用户确认表格与 `AGENTS.md` 变更。未获批准前不修改任何文件。

## Step 4: 执行变更并汇报

用户确认后依次执行：

1. **迁入共享物料**：将 `shared` 和 `duplicate`（取最新版）复制到 Home Repo 对应位置，保持整个 skill 目录完整。
2. **清理子仓库中的重复项**（仅当存在需从子仓库移除的 `shared` / `duplicate` 条目时）：
   - 按照全局分支命名规范（先在 Multica 查找或经用户确认后创建对应 issue，使用 `xezzon/<issue-id>` 分支名）在目标子仓库创建新分支。
   - 移除已上移到 Home Repo 的副本，保留 `repo-specific` 内容（若子仓库的 `AGENTS.md` 中既有共享规则又有仓库特定规则，仅剥离共享部分，保留仓库特定部分）。
3. **更新 Home Repo `AGENTS.md`**：将新仓库的导航指针写入 `AGENTS.md`。
4. **提交变更**：在 Home Repo 中创建 git commit（是否 push 由用户决定）。
5. **输出报告**：逐行汇报物料表中各项的执行结果、在子仓库中创建的分支名称（如有）以及任何跳过的事项与原因。
