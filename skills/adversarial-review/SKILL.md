---
name: adversarial-review
description: 交叉审稿与第一性原理反驳。用于投稿前评审、红队检查、交叉方法评审和拒稿风险排序；需要改写论文或回复审稿人时使用写作或返修技能。
---

# 交叉审稿与第一性原理反驳

目标不是给分，而是找出会改变录用、可信度或可复现性的具体问题。

## 评审席位

按证据选择三席，至少包含一个“问题/贡献”视角和一个“方法/统计”视角：

1. ARS `academic-paper-reviewer`：结构化同行评审和编辑决策。
2. Nature `nature-reviewer`：意义、有效性和主要/次要问题。
3. Supervisor `pre-submission-reviewer`：顶会视角和写作清单。
4. PaperSpine review policy：实际稿件、图表和渲染产物的独立评审。
5. AI Research `rigor-reviewer`：证据相关性、可证伪性、范围校准和论证完整性。
6. Research Paper Writing `paper-review`：贡献、清晰度、实验强度、评价完整性和方法设计。

## 独立执行

- 给各席位相同原始材料，不给其他席位结论。
- 无法隔离上下文时明确 `same-context-cross-check`。
- 同模型族的另一次运行标记 `same-family` / `provisional`，不能写成独立验证。
- 不伪造审稿人、评分、接受概率或 PASS。
- 评审包保持 `NOT_CALIBRATED`，除非有真实校准证据。

## 第一性原理攻击

逐个核心主张检查：隐藏假设、因果替代解释、最简单强基线、反例、数据泄漏、范围外推、
指标游戏和失败样本。任何 CRITICAL 问题优先于语言润色。

## 输出

```text
决策风险摘要
CRITICAL / MAJOR / MINOR 问题
证据位置与缺失证据
共识
保留分歧
最小修复实验
修改优先级（非形式评分）
```

若多数方法一致但一个好评审提出可验证反例，保留反例并把实验放在摘要之前。
