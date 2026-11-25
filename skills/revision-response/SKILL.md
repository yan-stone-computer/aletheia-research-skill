---
name: revision-response
description: 返修、回复与重投。用于拆解审稿意见、规划补实验、逐点回复、修订稿一致性、cover letter 和换场重投；首次模拟评审使用交叉审稿技能。
---

# 返修、回复与重投

先把“意见、事实、可做工作、不可做工作”分开，再写礼貌文字。

## 工作流

1. 从编辑信和审稿意见提取决定类型、截止时间、必做项、作者信息和互相冲突的要求。
2. 为每条意见分配 ID，分类为澄清、补分析、补实验、重写、范围限制、无法完成或需要作者输入。
3. 核对意见是否基于当前版本；若审稿人漏看，优先改善稿件表达而不是只回复“已存在”。
4. 先做证据和实验工作，再写回复；每个声称的改动必须对应稿页、行号、图表或显式占位符。
5. 对冲突意见保留编辑仲裁点，不擅自假定编辑立场。
6. 修改后同时检查 clean manuscript、marked manuscript、response letter 和补充材料的一致性。

## 来源路由

- Nature `nature-response`：完整返修包、Major/Minor 策略和一致性审计。
- ARS `academic-paper` revision/revision-coach：证据绑定路线图。
- ARIS `rebuttal`、`resubmit-pipeline`、`auto-paper-improvement-loop`。
- Supervisor `rebuttal-guidance`。
- PaperSpine `revise`：同一任务内保留上一版并只修改受影响部分。

## 输出

```text
审稿意见矩阵
补实验/补分析结果
正文改动映射
逐点回复
Cover letter
残余风险和无法满足项
```

不得编造实验、页号、图 panel 或作者决定。没有完成的补实验写 `AUTHOR_INPUT_NEEDED` 或
`UNAVAILABLE`，不要用语气掩盖。
