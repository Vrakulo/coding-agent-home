# Domain Docs

工程类 skills 探索代码库前，先读领域文档。知识按归属分三类：

1. **项目知识（项目 GLOSSARY、ADR）**：只存放在对应工作仓库本体，**绝不放进 Home Repo**——否则工作仓库会逆向依赖 Home Repo，且无法只拿到工作仓库就获得项目知识。
2. **项目无关内容**（如 `CODE_STANDARD`、通用工程/Agent 术语）：在 Home Repo 中读写，并纳入版本管理（`docs/`）。
3. **项目相关文档的临时落点**：允许临时在 Home Repo 读写（草稿放 `.scratch/`，不入库），但**最终必须迁移到对应工作仓库**，并清理 Home Repo 中的副本。

## 在哪里读

探索某个工作仓库时：

1. 查 Home Repo 根目录 **`GLOSSARY-MAP.md`**，找到该仓库 GLOSSARY 的位置；项目无关的通用术语在 Home Repo `docs/GLOSSARY.md`。
2. 读该仓库内的 GLOSSARY（单上下文为 `docs/GLOSSARY.md`；多上下文为 `docs/GLOSSARY-MAP.md` 指向的各份）。
3. 读该仓库 **`docs/adr/`** 中与即将改动区域相关的 ADR（多上下文另查 `<context>/docs/adr/`）。

任一文件不存在就**静默继续**。不要提示缺失，也不要主动建议先建。`/domain-modeling`（经 `/grill-with-docs` 等触达）会在术语或决策真正落定时按需创建。

## 在哪里写

- 在工作仓库中解析出新术语或新决策 → 写进**该工作仓库**（`docs/` 布局），并更新 Home Repo 根目录 `GLOSSARY-MAP.md` 索引。
- 解析出**项目无关**术语 → 写 Home Repo `docs/GLOSSARY.md`；项目无关文档（如 `CODE_STANDARD`）→ 写 Home Repo `docs/`，入库。
- 项目相关文档只能**临时**放 Home Repo（`.scratch/`）；一旦对应工作仓库可用，立即迁移进去并清理 Home Repo 副本。
- 项目的 GLOSSARY / ADR **绝不**写进 Home Repo。

## File structure

工作仓库内（以各仓库自身约定为准，现有仓库均为 `docs/` 布局）：

```
<work-repo>/
├── docs/
│   ├── GLOSSARY.md        ← 项目术语；单上下文。多上下文则为 GLOSSARY-MAP.md + 各上下文 GLOSSARY.md
│   └── adr/
│       ├── 0001-....md
│       └── 0002-....md
└── ...
```

Home Repo 内：

```
<home-repo>/
├── GLOSSARY-MAP.md        ← 跨仓库索引（根目录，导航指针）
├── docs/
│   ├── GLOSSARY.md        ← 仅项目无关的通用术语
│   └── CODE_STANDARD.md   ← 项目无关文档示例
└── .scratch/              ← 项目相关文档的临时草稿（不入库，最终迁移进工作仓库）
```

## Use the glossary's vocabulary

输出中出现领域概念时（issue 标题、重构提案、假设、测试名），使用对应仓库 `GLOSSARY.md` 中定义的术语，不要漂移到词汇表明确回避的同义词。

需要的概念不在词汇表里，这本身就是信号：要么你在发明项目不用的语言（重新考虑），要么确实存在空白（记下来交给 `/domain-modeling`）。

## Flag ADR conflicts

输出若与既有 ADR 冲突，显式指出而不是默默推翻：

> _Contradicts ADR-0007 (event-sourced orders), but worth reopening because…_
