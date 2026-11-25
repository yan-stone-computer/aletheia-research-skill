---
name: experiment-operations
description: AI 实验执行与复现。用于训练、微调、蒸馏、量化、分布式训练、评估、推理服务、可观测性和 GPU 作业；没有运行授权或昂贵资源未确认时只做方案和成本评估。
---

# AI 实验执行与复现

只加载当前实验涉及的领域技能，不把 AI Research 的几十个框架说明同时塞入上下文。

## 领域路由

| 任务 | 来源目录 |
|---|---|
| 模型结构、预训练 | `sources/ai-research/AI-Research-SKILLs/01-model-architecture/` |
| Tokenization | `02-tokenization/` |
| 微调 | `03-fine-tuning/` |
| 机制可解释性 | `04-mechanistic-interpretability/` |
| 数据处理 | `05-data-processing/` |
| 后训练 / RL | `06-post-training/` |
| 安全对齐 | `07-safety-alignment/` |
| 分布式训练 | `08-distributed-training/` |
| GPU / 云基础设施 | `09-infrastructure/` |
| 优化、量化和压缩 | `10-optimization/` |
| 评估 | `11-evaluation/` |
| 推理服务 | `12-inference-serving/` |
| MLOps | `13-mlops/` |
| 可观测性 | `17-observability/` |
| 多模态 | `18-multimodal/` |
| 新方法 | `19-emerging-techniques/` |

ARIS 运行层用于 `run-experiment`、`experiment-queue`、`monitor-experiment`、`vast-gpu`、
`serverless-modal`；AI Research 负责具体框架与方法。

GPU、CUDA、推理、机器人与仿真分支优先检查 `nvidia@openai-api-curated`；实验代码通过
GitHub 仓库与 CI 版本化。工具不可用时只输出可执行方案、资源估算和验证清单。

## 执行规则

1. 先复现最小基线，再运行完整实验。
2. 锁定代码版本、数据哈希、环境、随机种子和命令。
3. 长任务保存日志、检查点、指标流和失败原因；支持中断续跑。
4. 运行前做数据样例、形状、标签和泄漏检查。
5. 任何昂贵算力、外部服务或会改动共享环境的分支，先报告估算与停止条件。
6. 代码通过测试不等于科学有效，仍需方法论交叉评审。

环境与依赖优先使用项目已有锁文件；需要补充时按
[reproducibility-stack.md](../../references/reproducibility-stack.md) 选择 `uv`、DVC、
MLflow、Snakemake 或 `nbconvert`，不重复堆叠同类工具。

LLM tracing 使用 MLflow 时，先读取其安装包自带的
`mlflow-trace-instrumentation` skill，再写 instrumentation。

## 输出

`runs/<run-id>/` 保存配置、环境、日志、原始指标、检查点和状态；
`results_manifest.json` 记录产物哈希与完成度；`artifact_manifest.json` 串联代码、
环境、数据、运行命令和核心产物。失败运行也要保留，不能只保留成功样本。

## 复现门禁

至少一名上下文隔离的独立视角检查“基线是否公平、实验是否真的测试了主张、日志能否重建结论”；
无法隔离时标记 `same-context-cross-check`。
