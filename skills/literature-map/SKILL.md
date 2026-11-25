---
name: literature-map
description: 文献全景与证据库。用于多来源检索、去重、全文获取、主题地图、系统综述检索方案和结构化调研；用于写作引文或核验单条引用时优先使用引用完整性技能。
---

# 文献全景与证据库

目标不是堆参考，而是让问题、流派、反例、方法和证据缺口形成可查询地图。

## 工作流

1. 先写检索问题、纳入/排除标准、时间范围、语言和来源类型。
2. 用至少两个互补来源检索；搜索词按问题、机制、任务、数据、评价方式交叉组合。
3. 记录每次查询、来源、日期和筛选理由，建立可续跑状态。
4. 去重后建立 paper card：问题、方法、数据、对照、主要结果、限制、与当前研究的差异。
5. 把“来源主张”和“我们推导的结论”分栏保存；重要数字回到原文核对。
6. 输出主题树、时间线、方法对照表、反例清单和真正未决问题。

## 来源路由

- Consensus connector：用于理工科论文发现、布尔检索和证据缺口扫描；结果视为二手证据。
- Zotero connector：先查用户本地库，读题录、导出 BibTeX，再补充外部检索。
- Deep Research：`sources/deep-research/repo/skills/research-codex-zh/`
  适合先建调研 outline，再逐项并行深研。
- Nature：`nature-academic-search`、`nature-downloader`、`nature-literature-pipeline`。
- ARIS：`research-lit`、`semantic-scholar`、`arxiv`、`openalex`、`deepxiv`、`alphaxiv`。
- ARS：`sources/ars/academic-research-suite/ars/deep-research/WORKFLOW.md`。
- Supervisor：`deep-research` 用于综述级深入检索。

## 交叉检索

同一问题至少用两个策略检查：关键词/数据库检索与引用网络/近邻论文追踪。两路结果不一致时保留差异，
不要只报告更支持当前 idea 的一路。

## 产物

- `literature_map.md`：主题、流派、争议、缺口。
- `paper_cards/*.md`：单篇结构化精读。
- `evidence_ledger.jsonl`：来源、定位、主张、状态和时间。
- `search_protocol.md`：可复现查询与筛选条件。

缺少全文时只允许支持摘要级主张；不得编造页码、实验设置或结论。

工具使用规范见 [stem-tooling.md](../../references/stem-tooling.md)。
