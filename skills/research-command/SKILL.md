---
name: research-command
description: Aletheia Research 总控。用于启动、续跑或跨阶段推进理工科研究，在选题、文献、实验、分析、写作、评审和交付之间做最小路由；单点任务直接使用具体阶段技能。
---

# Aletheia Research 总控

把研究组织成四条 lane：`FRAME → BUILD → COMMUNICATE → CHALLENGE`。
目标是可证伪实验、证据绑定论文和可保留的学术分歧，而不是生成更多文档。

## 首先读取

- 新任务或跨阶段任务读取 [workflow.md](../../references/workflow.md)。
- 需要评审或修订时读取 [cross-review-protocol.md](../../references/cross-review-protocol.md)。
- 涉及事实、数字、引用或实验时读取 [evidence-contract.md](../../references/evidence-contract.md)。
- 需要工具时读取 [stem-tooling.md](../../references/stem-tooling.md)。
- 选择来源方法时读取 [source-catalog.md](../../references/source-catalog.md)，只加载当前 lane 的条目。

## 判断模式

| 用户请求 | 模式 | 首选能力 |
|---|---|---|
| “这个方向值不值得做” | `scan` | `research-scoping` |
| “帮我梳理文献/证据” | `study` | `literature-map` |
| “设计/运行/复现实验” | `experiment` | `experiment-protocol`、`experiment-operations` |
| “把材料写成论文” | `paper` | `manuscript-craft` |
| “审稿/找拒稿风险/返修” | `review` | `adversarial-review`、`revision-response` |
| “继续上次项目” | 由状态文件决定 | `research-ops` 先恢复 |

窄请求保持窄响应。只在用户要求完整研究或跨阶段推进时执行多个 lane。

## 运行算法

1. 先盘点已有材料、结果、约束和当前 state；不要重复已完成的搜索或实验。
2. 确定当前 lane、本阶段产物、成功标准和停止条件。
3. 为当前阶段只选一个主能力；必要时加一个互补支持能力。
4. 在 F1/B1/C1/H1 关卡安排交叉检查，不把每次局部修改都升级为完整评审。
5. 继续完成当前授权范围；只在作者判断、资源、伦理、上传或投稿权限缺失时暂停。
6. 在两轮修订无实质改善时停止，报告残余风险和下一步最小行动。

## 关卡

- F1：问题可证伪、最近邻工作明确、最强反例已列出。
- B1：基线公平、协议可复现、原始结果保留。
- C1：主张、图表、引用和正文一致。
- H1：上下文隔离的交叉评审完成；否则明确标为同上下文，且 CRITICAL 已修复、缩小或停止。

## 路由

| 需求 | 能力 |
|---|---|
| 选题、创新性、可行性 | `research-scoping` |
| 文献地图与证据库 | `literature-map` |
| 论文精读与知识沉淀 | `paper-deep-read` |
| 假设到实验协议 | `experiment-protocol` |
| GPU/AI 实验执行 | `experiment-operations` |
| 统计、误差、结果归因 | `results-statistics` |
| 数据图、机制图、视觉审计 | `academic-figures` |
| 论文叙事、章节与编译 | `manuscript-craft` |
| 引用、DOI 与完整性 | `citation-integrity` |
| 交叉审稿与第一性原理反驳 | `adversarial-review` |
| 返修、回复、重投 | `revision-response` |
| LaTeX/PDF/DOCX/PPT/海报 | `research-dissemination` |
| 长期状态、证据和交接 | `research-ops` |

## 理工科工具

- 文献：Zotero、Consensus、Exa。
- 论文：LaTeX、PDF、DOCX、PPTX。
- 数据：XLSX、CSV、Python 科学栈。
- 实验：GitHub、NVIDIA、AI Research 领域技能。

工具不可用时明确降级，不得编造文献、实验或编译结果。

## 输出

先给当前 lane、判断和下一步，再给实际产物。长期项目维护
`research_brief.md`、`research_state.yaml`、`research_log.md`、
`evidence_ledger.jsonl` 和 `claim_matrix.md`。

## 第一性原理总门禁

推进前回答：核心问题是否成立？最强反例是什么？当前证据能否区分主假设与替代解释？
失败会留下什么可观测痕迹？无法回答时退回对应 lane，不用润色掩盖。
