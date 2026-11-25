# 交叉评审与第一性原理协议

相似的科研技能不按“谁更权威”简单覆盖，而按认识论互补安排为独立评审席。

## 评审席

| 检查对象 | 默认独立视角 |
|---|---|
| 选题与创新性 | Supervisor `idea-evaluator`、ARIS `novelty-check`/`kill-argument`、AI Research `rigor-reviewer`、第一性原理审计 |
| 实验设计 | ARS `experiment-agent`、ARIS `experiment-plan`、AI Research `autoresearch`、目标领域技能 |
| 统计与证据 | Nature `nature-statistics`、Nature `nature-paper-xray`、AI Research `rigor-reviewer` |
| 论文叙事与清晰度 | PaperSpine、Research Paper Writing、AI Research `ml-paper-writing`、Supervisor `paper-writer` |
| 同行评审 | ARS `academic-paper-reviewer`、Nature `nature-reviewer`、Supervisor `pre-submission-reviewer`、PaperSpine review policy、AI Research `rigor-reviewer` |
| 图表 | Nature `nature-figure`、Supervisor `figure-designer`/`drawio-reconstruction`、Academic Figure Prompt、AI Research `academic-plotting` |
| 引用与完整性 | Nature `nature-citation`/`nature-ref-verifier`、ARIS `citation-audit`/`citation-crosscheck`、ARS citation check、AI paper-writing citation workflow |

## 独立评审条件

- 优先给每位评审者相同的原始证据，而不提供作者草稿中的结论或另一位评审的意见。
- 只有隔离上下文和独立输出时才称为“独立交叉评审”；否则明确标为“同上下文交叉检查”。
- 同一模型族、重复运行或共享隐藏推理的评审不是独立评审；标记
  `same-family`、`provisional`，不得据此宣称跨家族验证。
- 不得编造评审者、审稿意见、评分或 PASS。不可用就写 `UNAVAILABLE` 并说明缺口。
- 各席位先独立提交，再由总控汇总；禁止先合成一个观点再拆成多份伪评审。

## 第一性原理审查

每个核心贡献至少回答：

1. 被挑战的默认假设是什么？
2. 去掉热闹术语后，最少需要哪些前提？
3. 因果机制是什么，还是只有相关性？
4. 什么可观测结果会证伪核心主张？
5. 最简单的基线或控制实验是否能解释结果？
6. 如果方法失败，失败会在哪些指标、案例或不确定性中显现？

## 汇总规则

输出一张保留分歧的表：

| 问题 | 共识 | 关键分歧 | 证据状态 | 下一步 |
|---|---|---|---|---|

- CRITICAL 问题必须修复、缩小主张或明确停止，不能用文字润色掩盖。
- 两轮修订后若主要指标不再改善，停止装饰性迭代并报告残余风险。
- 对高影响投稿，至少保留一个来自“问题/方法”视角和一个来自“证据/统计”视角的评审。
