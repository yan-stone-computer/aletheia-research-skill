---
name: results-statistics
description: 统计分析与结果归因。用于分析原始结果、检查统计报告、误差与消融、把结果映射到主张并排查替代解释；需要先设计新实验时使用实验设计技能。
---

# 统计分析与结果归因

从原始结果出发，不从想要的结论出发。

## 工作流

1. 核对数据版本、单位、样本数、缺失值、排除规则和随机种子。
2. 复算摘要数字，确认正文、表格、图与结果清单一致。
3. 报告效应量、不确定性、重复次数和实际变异，不只报告单个最优值。
4. 检查基线是否同等调参、测试集是否参与选择、比较是否匹配。
5. 做错误分析、鲁棒性、消融和失败案例；“平均提升”不能掩盖局部退化。
6. 对每个结论写主张阶梯：观察到什么、能推断到哪里、不能推断什么。
7. 分离探索性结果与协议内确认性结果，避免事后挑选指标。

## 来源路由

- Nature `nature-statistics`：实验单位、重复、检验和图注统计。
- Nature `nature-paper-xray`：误差条、坐标轴、交叉曲线和证据边界。
- ARIS `analyze-results`、`result-to-claim`、`experiment-audit`。
- AI Research `11-evaluation/`、`13-mlops/`、`17-observability/`。
- CSV/XLSX 与结果表优先使用 `spreadsheets@openai-primary-runtime`，保留原始数据与派生表分离。

## 输出

- `analysis.md`
- `claim_matrix.md`
- `results_manifest.json`
- 必要的复现脚本和图表源数据

每个主张使用 `VERIFIED/PARTIAL/UNVERIFIED/CONTRADICTED`，并给出最强替代解释。
