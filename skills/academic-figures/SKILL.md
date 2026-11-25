---
name: academic-figures
description: 科研图表与视觉表达。用于数据图、多面板图、机制图、架构图、Draw.io、图形摘要和投稿前视觉审计；不得用生成式图片伪造数据图。
---

# 科研图表与视觉表达

每张图先定义“读者看完应相信什么”，再选图形、坐标和版式。

## 路由

- 真实数据图：Nature `nature-figure`。若绘图后端未确定，按其规则只问一次 Python 或 R。
- 可编辑神经网络 / 系统架构 / 流程：Supervisor `figure-designer` 或 `drawio-reconstruction`。
- AI 生成机制图、图形摘要或概念草图：`academic-figure-prompt` 或 `academic-figure-prompt-pastel`。
- 论文图文故事和图表选择：PaperSpine `paper-figure`。
- ML 论文实验图：AI Research `academic-plotting`。

## 数据图硬约束

- 图的数据必须来自 `results_manifest.json` 或可追溯原始文件。
- 坐标轴、单位、样本数、误差含义和图注一致。
- 黑白打印和色盲安全必须检查；不要用颜色作为唯一编码。
- 多面板共享尺度、对齐和留白需要实际测量，不能只看代码成功。
- 自动化检查不能替代最终物理尺寸下的逐面板审阅。

## 概念图硬约束

- 明确区分观察事实、已确立机制和假设。
- AI 生图只能产出草图；关键文字、公式、模块和箭头需要人工核对或改用可编辑矢量。
- 不得生成不存在的实验数值、作者标识、机构徽标或误导性定量结果。

## 交叉评审

数据视角检查科学真实性；视觉视角检查层次、可读性和图注自洽；方法视角检查图是否在
“装饰结果”而不是回答一个 Results 级问题。保留图源、数据来源、颜色规范和 QA 记录。
