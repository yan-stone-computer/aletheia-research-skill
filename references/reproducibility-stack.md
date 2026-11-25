# 可复现性补充栈

以下项目用于补齐“代码、环境、数据、运行和产物”之间的复现链。uv、DVC、MLflow、
Snakemake 和 nbconvert 已安装；先检测项目现有技术栈，再用最少的外部工具。

| 项目 | 本机版本 | 观察到的 GitHub Stars | 适用缺口 | 默认策略 |
|---|---|---:|---|---|
| [uv](https://github.com/astral-sh/uv) | 已安装 | 约 92k | Python 环境与依赖锁 | 优先 `uv lock` / `uv sync` |
| [MLflow](https://github.com/mlflow/mlflow) | 3.18.0 | 约 29k | 实验参数、指标、模型与运行记录 | 项目未使用 W&B/TensorBoard 时使用 |
| [DVC](https://github.com/treeverse/dvc) | 3.67.1 | 约 16k | 大数据、模型和数据集版本 | 需要版本化大文件时使用 |
| [Quarto](https://github.com/quarto-dev/quarto-cli) | 未安装 | 约 6k | 可复现技术报告和出版输出 | 现有 DOCX/PDF/HTML 工具不足时再评估 |
| [Snakemake](https://github.com/snakemake/snakemake) | 9.27.1 | 约 3k | 多步骤实验流水线和依赖图 | 仅用于真实多步骤流程，不替换单脚本 |
| [nbconvert](https://github.com/jupyter/nbconvert) | 7.17.2 | 约 2k | Notebook 执行与导出 | 从干净 kernel 重跑并导出时使用 |

数量是 2026-11-13 的观察值，只用于选择维护活跃的项目，不构成质量保证。

## 选择顺序

1. 先复用项目已有工具和配置。
2. Python 项目优先检查 `pyproject.toml`、`uv.lock`、`environment.yml` 或 `requirements.txt`。
3. 大文件、模型和数据版本使用 DVC；小文件继续用 Git。
4. 运行追踪使用项目已有方案；没有统一方案时再选 MLflow。
5. 多步骤依赖图使用 Snakemake；单个训练脚本不要额外包装。
6. Notebook 必须从干净 kernel 执行后再导出报告。

## 调用方式

DVC、MLflow、Snakemake、nbconvert 已由 `uv tool` 安装到用户级工具目录。优先直接调用：

```powershell
dvc --version
mlflow --version
snakemake --version
jupyter-nbconvert --version
```

Notebook 转换的可执行名是 `jupyter-nbconvert`，不是 `nbconvert`。项目仍应使用自己的
锁文件记录实际运行版本；用户级工具安装不等于项目依赖已经冻结。

如果实验涉及 LLM tracing，先读取当前 MLflow 安装自带的
`mlflow-trace-instrumentation` skill，再编写 instrumentation 代码。

## R1 复现门禁

任何“可复现实验”或“可复现论文”主张必须给出：

```text
code: git commit / dirty diff
environment: OS, Python/CUDA, lockfile
data: version/hash/DVC pointer
run: command, seeds, config, compute
outputs: result files and hashes
reproduction: one-command or documented manual route
```

不能从干净 checkout 重建核心结果时，报告 `ARTIFACT_REPRODUCIBILITY_UNAVAILABLE` 或
`PARTIAL`，不能只凭“本机跑通”宣称可复现。
