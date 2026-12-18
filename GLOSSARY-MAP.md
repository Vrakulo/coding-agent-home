# GLOSSARY-MAP

跨仓库术语索引。领域词汇表与 ADR 存放在各自工作仓库内；Home Repo 只承载项目无关内容。

## 项目无关术语

- Home Repo 通用术语（工程/Agent 词汇等）：`docs/GLOSSARY.md`

## 各工作仓库

| 仓库 | GLOSSARY | ADR |
| --- | --- | --- |
| qianshou | `$REPOS_DIR/ZenAI-International-Corp/qianshou/docs/GLOSSARY-MAP.md` | `$REPOS_DIR/ZenAI-International-Corp/qianshou/docs/adr/` |
| kaiwu | `$REPOS_DIR/ZenAI-International-Corp/kaiwu/docs/GLOSSARY.md` | `$REPOS_DIR/ZenAI-International-Corp/kaiwu/docs/adr/` |
| miaobi | `$REPOS_DIR/ZenAI-International-Corp/miaobi/docs/GLOSSARY.md` | `$REPOS_DIR/ZenAI-International-Corp/miaobi/docs/adr/` |
| iac | 待补（见其 AGENTS.md） | 待补 |
| zhuangyuan | `$REPOS_DIR/ZenAI-International-Corp/zhuangyuan/docs/GLOSSARY.md` | `$REPOS_DIR/ZenAI-International-Corp/zhuangyuan/docs/adr/` |

- 路径基于工作仓库基础目录 `$REPOS_DIR`（从环境变量 `REPOS_DIR` 解析为绝对路径；未设置时回退到 Home Repo 根目录下的 `repos`）。
- 仓库内布局以该仓库自身约定为准（现有仓库为 `docs/` 布局）。
- 新仓库接入（`add-repo`）或某仓库建出 GLOSSARY / ADR 时更新本表。
