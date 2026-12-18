# Ye1 医学文献调研

[`0.3.1-article-dev`](skills/ye1-medical-literature-research/SKILL.md) · [`CC BY-NC 4.0`](LICENSING.md) · [源码](#source) · [更新](#changelog) · [反馈](https://github.com/Nzjye1/ye1-medical-literature-research/issues)

检索医学文献、筛选候选论文、比对研究结论，并把检索式、逐篇判断和可获取的全文保存到本地文献库。可独立做专题调研，也可围绕稿件中的一条论述或审稿意见定向补查。

[**安装**](#install) · [筛选与证据](#screening) · [本地文献库](#library) · [持续追踪](#tracking) · [相关 Skill](#related)

## 一次检索留下哪些记录

| 环节 | 可以回查的内容 |
| --- | --- |
| 设计检索式 | 人群、干预或暴露、比较、结局与研究设计。组合主题词和同义词，补查题名或摘要中的研究类型表述，减少仅依靠文章标签带来的遗漏。 |
| 获取题录 | 按检索式记录来源、时间、数据库匹配数、实际取回数、分页和错误。结果量过大时保留分批进度及尚未覆盖的范围。 |
| 去重与版本核实 | 核对 PMID、规范化 DOI、注册号和报告关系。DOI 相同但 PMID 不同的记录保留复核，避免误并独立来信或评论。 |
| 检查遗漏 | 与范围接近的综述、指南或关键原始研究对照，补查遗漏线索。单次检索全部取回，只说明这条检索式的返回情况。 |

<a name="screening"></a>

## 逐篇筛选与证据比较

[筛选工具](skills/ye1-medical-literature-research/scripts/screen_queue.py) 将已经作出的判断写进候选表。每篇保留处理状态、理由和实际阅读范围，可标为重点、背景、排除、待复核或待筛选。

**一项研究的多篇报告** 会按试验、亚组和事后分析的关系识别。原始试验与收录它的综述也可能重叠，避免把同一批受试者计数两次。

**结论有分歧时**，按人群、研究设计、随访时间和结局逐项比较，区分主要与探索性结果、临床结局与替代指标。关键数字和结论方向回查摘要或原文，保留可打开的来源，并说明哪些判断仍受全文可得性限制。

专题报告汇总主要发现、相反证据、安全性信息和覆盖范围。定向补查会把文献及其实际能支持的论述带回对应段落。

<a name="library"></a>

## 本地文献库与全文

[本地文献库工具](skills/ye1-medical-literature-research/scripts/local_library.py) 支持在同一资料库中持续积累不同主题的证据。

| 操作 | 结果 |
| --- | --- |
| 建库与导入 | 创建主题并合并候选题录，保留已有筛选决定、来源和已保存的文件。 |
| 保存全文 | 从 PMC 官方开放数据集尝试获取 PDF 或可用的全文文本、XML。支持按条目分批处理和重试未取得的全文。 |
| 补录文件 | 将有权使用的本地全文挂到对应题录，记录文件来源，核对版本和文献身份。 |
| 跨主题查询 | 按题名、作者、年份、PMID 或 DOI 搜索本地目录，返回命中主题、全文状态和已保存的位置。 |
| 重建目录 | 对已有主题重新生成索引，沿用已整理的文献记录。 |

[全文链接查找](skills/ye1-medical-literature-research/scripts/find_fulltext_links.py) 还可查询 Europe PMC 收录的链接。可访问、已保存、已阅读全文三种状态分别记录。

<a name="tracking"></a>

## Zotero 与增量追踪

可独立使用本地文献库。使用 Zotero 时，[只读比对](skills/ye1-medical-literature-research/scripts/zotero_preview.py) 按 DOI 或 PMID 查找已有条目，[RIS 导出](skills/ye1-medical-literature-research/scripts/export_ris.py) 只包含选定文献。实际写入文库需有可用连接和授权，并在写入后核对。

[PubMed 追踪脚本](skills/ye1-medical-literature-research/scripts/track_pubmed.py) 保存完整基线、已见 PMID 与上次成功时间。增量查询未完整返回时，不推进成功时间。区分本次新发现与近期新发表的论文，定期全量复查可补充延迟收录和索引变动。

<a name="install"></a>

## 安装

### 方式一 · 执行命令

```bash
npx skills add Nzjye1/ye1-medical-literature-research
```

### 方式二 · 直接交给 Agent

```text
请安装这个 Skill https://github.com/Nzjye1/ye1-medical-literature-research
```

命令行需要 [Node.js 22.20.0 或更高版本](https://github.com/vercel-labs/skills#readme)。交给 Agent 时，需要它能访问 GitHub 并导入 Skill。[指定 Agent](https://github.com/Nzjye1/ye1-clinical-article-assistant#agents) · [检查与更新](https://github.com/Nzjye1/ye1-clinical-article-assistant#manage)

<details>
<summary>手动导入</summary>

[下载通用 ZIP](https://raw.githubusercontent.com/Nzjye1/ye1-medical-literature-research/main/downloads/ye1-medical-literature-research-skill.zip)，解压后导入完整的 `ye1-medical-literature-research` 文件夹。

</details>

## 运行条件

脚本优先使用 Python 3.13 或已验证兼容的环境。检索和全文获取依赖实际可访问的来源及权限。离线时仍可整理已有资料。定时追踪和通知需另由宿主提供调度能力，安装后不会自行推送。

[检索与筛选规则](skills/ye1-medical-literature-research/references/retrieval-and-screening.md) · [本地库文件说明](skills/ye1-medical-literature-research/references/local-library.md) · [Zotero 与追踪设置](skills/ye1-medical-literature-research/references/zotero-and-tracking.md) · [Ye1 医学文献精读与汇报](https://github.com/Nzjye1/ye1-medical-literature-reading)

<a name="related"></a>

## 相关 Skill

| 项目 | 可接续的工作 |
| --- | --- |
| [Ye1 医学文献精读与汇报](https://github.com/Nzjye1/ye1-medical-literature-reading) | 读取已选定的论文及可用全文，精读关键图表或制作汇报。 |
| [Ye1 临床研究方案与数据准备](https://github.com/Nzjye1/ye1-clinical-study-design) | 将已有研究、结论分歧和数据要求带回研究设计。 |
| [Ye1 医学论文写作](https://github.com/Nzjye1/ye1-paper-writing) | 按引言和讨论所需论据选择引文，保留各篇实际阅读范围。 |
| [Ye1 医学论文返修](https://github.com/Nzjye1/ye1-paper-revision) | 针对具体审稿意见补查证据，并更新相应回复。 |

[临床文章助手 · 全部 15 项](https://github.com/Nzjye1/ye1-clinical-article-assistant#tools) · [安装与更新](https://github.com/Nzjye1/ye1-clinical-article-assistant#install)

<a name="source"></a>

## 仓库目录

[指引与工具](https://github.com/Nzjye1/ye1-medical-literature-research/tree/main/skills/ye1-medical-literature-research)位于 `skills/ye1-medical-literature-research/`。

- [`SKILL.md`](skills/ye1-medical-literature-research/SKILL.md)　检索与筛选规则、证据范围及报告要求。
- [`scripts/pubmed_search.py`](skills/ye1-medical-literature-research/scripts/pubmed_search.py)　按查询分页获取题录和摘要。
- [`scripts/screen_queue.py`](skills/ye1-medical-literature-research/scripts/screen_queue.py)　保存逐篇判断、理由和筛选进度。
- [`scripts/local_library.py`](skills/ye1-medical-literature-research/scripts/local_library.py)　维护主题、题录、全文和索引。
- [`scripts/track_pubmed.py`](skills/ye1-medical-literature-research/scripts/track_pubmed.py)　按已见 PMID 和上次成功记录执行增量检查。
- [`references/zotero-and-tracking.md`](skills/ye1-medical-literature-research/references/zotero-and-tracking.md)　Zotero 比对、RIS 导出与后续追踪。

<a name="changelog"></a>

## 更新记录

- [2026-11-11](https://github.com/Nzjye1/ye1-medical-literature-research/commit/cd8352de8ec2d56ee92bf3d35e20dd07429da223)　为 SkillHub 导入保留完整的许可文本。
- [2026-11-11](https://github.com/Nzjye1/ye1-medical-literature-research/commit/f7d1cd66d022bcde5b2d2ec9fa68943ccbebb9d7)　同步 Skill 内容与对应的独立导入包。

[查看完整提交记录](https://github.com/Nzjye1/ye1-medical-literature-research/commits/main/)

## 许可

Ye1 有权授权的自有内容采用 [CC BY-NC 4.0](LICENSE)（署名、非商业性使用）。第三方材料保留原许可，历史 MIT 授权继续有效。详见[许可说明](LICENSING.md)。

反馈请附系统、Agent、版本和脱敏后的问题描述。请勿提交患者记录、未公开稿件、账号信息或原始日志。

[查看仓库](https://github.com/Nzjye1/ye1-medical-literature-research/tree/main) · [浏览 Issues](https://github.com/Nzjye1/ye1-medical-literature-research/issues) · [报告问题或建议功能](https://github.com/Nzjye1/ye1-medical-literature-research/issues/new) · [Ye1 主页](https://github.com/Nzjye1/Nzjye1)
