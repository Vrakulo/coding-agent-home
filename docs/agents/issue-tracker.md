# Issue tracker: Multica

本仓库的 issue 与 spec 存放在 Multica（workspace `zrd`），使用 `multica` CLI 操作。
issue 标识符形如 `<WORKSPACE>-<number>`。

issue 默认建在 workspace 层级、不挂 project；当工作本身属于某个已有 project
（千手 / 妙笔 / 开悟 …）时用 `--project <project-id>` 指定。

## 约定

- **创建 issue**：`multica issue create --title "..." --description-stdin`（多行正文走 stdin 或 `--description-file <path>`）。
- **读取 issue**：`multica issue get <id|identifier> --output json`。
- **列出 issue**：`multica issue list --output json --fields id,identifier,title,status,labels,assignee_id`，用 `--status` / `--assignee` / `--project` / `--priority` 过滤。
- **搜索 issue**：`multica issue search "关键词"`（匹配标题、描述与评论正文）。
- **评论**：`multica issue comment add <id> --content-stdin`（长文本放文件后 `--content-file` 或 `--attachment`）。
- **标签**：`multica issue label add <id> <label>` / `remove`；可用标签仅限「标签词汇表」一节的六个。
- **子 issue**：`multica issue create --parent <parent> ...`；查看 `multica issue children <parent>`。
- **阻塞关系**：`multica issue create --blocked-by <blocker> ...`（可重复，UUID 或标识符均可）。
- **指派**：`multica issue assign <id> --to "<成员/agent/squad>"`。
- **领取**：领取任务后先指派再置为进行中：`multica issue assign <id> --to "<自己>" --no-start`，随后 `multica issue status <id> in_progress --no-start`；两条命令都加 `--no-start`，避免触发额外的 agent run。
- **改状态**：`multica issue status <id> <key>`，key 为 `backlog` / `todo` / `in_progress` / `in_review` / `done` / `blocked` / `cancelled`（工作区可有自定义状态）。
- **关闭为重复**：`multica issue status <id> cancelled --duplicate-of <original>`。

⚠️ `issue assign` 与 `issue status` 默认会启动一次 agent run；只做登记时加 `--no-start`。
给忙碌中的 agent 加急递送消息用 `multica issue comment add ... --steer-active`（详见 `--help`）。

分支命名遵循 AGENTS.md「Git 分支命名」：`xezzon/<issue-id>`。

## 标签词汇表（团队规约）

只保留六个标签，不得创建或使用其他标签（存量标签迁移由他人负责，本配置不代做迁移）：

- 类型（创建 issue 时打其一）：`bug`、`feature`、`improvement`
- 状态（按需）：`ready-for-agent`、`needs-info`、`blocked-external`

canonical triage 五角色与此六标签的映射，留待 `triage` skill 安装时再定。
wayfinder 所需的 map / ticket 类型信息不用标签承载，见「Wayfinding operations」。

## When a skill says "publish to the issue tracker"

创建一个 Multica issue。

## When a skill says "fetch the relevant ticket"

按 **读取 issue** 用 `multica issue get` 读取。

## Wayfinding operations

供 `/wayfinder` 使用。**map** 是一个主 issue，**child** 是挂在它下面的工单。

- **Map**：一个 issue，metadata `wayfinder=map`（`multica issue metadata set <id> --key wayfinder --value map`），正文含 Notes / Decisions-so-far / Fog。查找 map：`multica issue list --metadata wayfinder=map`。
- **Child ticket**：用 `multica issue create --parent <map>` 挂到 map 下；metadata `wayfinder=<research|prototype|grilling|task>` 表示 ticket 类型。认领后指派给驱动开发的会话。
- **类型读取**：wayfinder skill 原文用 `wayfinder:map` / `wayfinder:<type>` 标签表达；在本仓库按六标签规约一律改用 metadata `wayfinder` 的值（`map` / `research` / `prototype` / `grilling` / `task`），读 metadata 而不是标签。
- **Blocking**：见约定中的 `--blocked-by`。所有阻塞项关闭后工单才解除阻塞。
- **Frontier query**：`multica issue children <map>` 中状态为 open、无指派、无未完成阻塞的子 issue（metadata `wayfinder` 为四种 ticket 类型之一），按 map 顺序取第一个。
- **Claim**：作为会话的第一次写操作，先指派再置为进行中：`multica issue assign <n> --to "<自己>" --no-start`，随后 `multica issue status <n> in_progress --no-start`。两条命令都加 `--no-start`，避免触发额外的 agent run。
- **Resolve**：`multica issue comment add <n> --content-stdin` 写下结论，`multica issue status <n> done`，再在 map 的 `## Decisions so far` 下补一条上下文指针。
