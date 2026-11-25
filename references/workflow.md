# Aletheia Research 编排协议

编排原则：证据先于文字，实验先于结论，评审先于交付。

## 五种工作模式

| 模式 | 适用请求 | 默认入口 | 默认停止点 |
|---|---|---|---|
| `scan` | 快速判断方向、问题或论文价值 | `research-scoping` | 给出推进/缩小/停止建议 |
| `study` | 建立文献与证据地图 | `literature-map` | 证据库和未决问题 |
| `experiment` | 设计、运行、复现实验 | `experiment-protocol` | 原始结果、分析与主张边界 |
| `paper` | 从已有材料形成论文 | `manuscript-craft` | 可编辑稿件和提交检查 |
| `review` | 审稿、返修、风险审计 | `adversarial-review` | 问题清单和修复优先级 |

`research-command` 先判断模式，再只加载当前 lane 需要的能力。窄任务不启动完整流水线。

## 四条研究 lane

### 01 FRAME

`research-scoping → literature-map → paper-deep-read`

产物：

```text
research_brief.md
research_state.yaml
evidence_ledger.jsonl
claim_matrix.md
```

关卡 F1：问题是否具体、重要、可证伪？

- 一句话研究问题。
- 最近邻工作与真实差异。
- 最强反例或替代解释。
- 最小验证实验。

任一缺失，不进入 BUILD。

### 02 BUILD

`experiment-protocol → experiment-operations → results-statistics`

产物：

```text
experiment_protocol.md
runs/<run-id>/
results_manifest.json
artifact_manifest.json
analysis.md
```

关卡 B1：实验是否真的能区分主假设与替代解释？

- 基线公平且可复现。
- 主指标、失败阈值和停止条件已锁定。
- 原始日志、数据版本、种子和环境被保留。
- 代码、环境、数据、运行和产物可由复现清单串起来。
- 结论有效应量、不确定性和失败案例。

任一缺失，不进入 COMMUNICATE。

### 03 COMMUNICATE

`academic-figures → manuscript-craft → citation-integrity`

产物：

```text
figures/
manuscript/
claim_evidence.csv
references.bib
```

关卡 C1：论文是否只主张证据能支持的结论？

- 摘要、引言、结果、图表和结论讲同一个故事。
- 每个强主张有结果或来源。
- 引用身份和引用上下文均已核验。
- 实际编译/渲染后无破图、断引用、空白页或版式错误。

任一缺失，不进入 CHALLENGE。

### 04 CHALLENGE

`adversarial-review → revision-response → research-dissemination`

产物：

```text
review_panel.md
response_actions.md
final package
```

关卡 H1：反驳之后是否仍站得住？

- 至少一个“问题/贡献”视角和一个“方法/证据”视角。
- CRITICAL 问题已修复、缩小或明确停止。
- 分歧和残余风险被保留。
- 对外提交、上传、发布和联系第三方另行授权。

## 编排算法

1. 判断工作模式，不先选工具。
2. 盘点已有产物，续用有效结果。
3. 选择当前 lane 的唯一主能力；支持能力按需加载。
4. 声明本阶段产物、成功标准、停止条件和下一关卡。
5. 在 F1、B1、C1、H1 安排交叉检查；普通局部请求不强制全套评审。
6. 只有作者判断、外部上传、昂贵算力、伦理权限或投稿授权缺失时暂停相关分支。
7. 两轮修订仍无实质改善时停止装饰性迭代，交付残余风险和下一步最小行动。

## 反馈回环

- 文献推翻问题 → 返回 FRAME。
- 实验推翻机制 → 返回 FRAME 或 BUILD。
- 分析暴露替代解释 → 返回 BUILD。
- 写作发现证据缺口 → 暂停相关主张，返回对应 lane。
- 评审发现 CRITICAL → 禁止用语言润色掩盖。

## 状态与交接

长期项目维护：

```text
research_brief.md
research_state.yaml
research_log.md
evidence_ledger.jsonl
claim_matrix.md
experiment_protocol.md
results_manifest.json
artifact_manifest.json
review_panel.md
```

恢复时先读状态，再核对磁盘产物和哈希；状态文件不能替代真实结果。
