# 理工科工具接入

这些是工具连接器，不是科研方法论来源。只在对应阶段调用，不把它们的内容复制进论文。

## 论文与数据

- `latex@openai-bundled`：`latex-doctor` 检查 Tectonic、TeX Live、MacTeX；`latex-compile` 编译 `.tex`。
- `pdf@openai-primary-runtime`：读取、渲染和检查论文 PDF；优先使用其自带运行时，不依赖当前 PATH 中损坏的 `pdfinfo`。
- `documents@openai-primary-runtime`：生成或修订 DOCX，渲染后检查版面。
- `spreadsheets@openai-primary-runtime`：实验表格、CSV/XLSX 和数据检查。
- `presentations@openai-primary-runtime`：生成可编辑 PPTX。

## 文献

- `zotero@openai-api-curated`：检索本地文献库、导出 BibTeX、插入 citation key。
- `consensus@openai-api-curated`：理工科同行评审论文检索、布尔检索和证据缺口发现。
- `exa-web-search@personal`：补充网络检索与作者/项目页面查找。

Zotero 写入前确认记录和目标集合。Consensus 与网页结果都是二手线索，关键主张回到论文原文核验。

## 实验代码

- `github@openai-api-curated`：仓库、Issue、PR 和 CI 协作，保留实验代码版本。
- `nvidia@openai-api-curated`：CUDA、GPU 加速、推理、robotics、simulation 等 NVIDIA 实验环境。

## 降级

连接器不可用时继续可做的工作，并标记：

```text
LaTeX: UNAVAILABLE / PDF_NOT_COMPILED
Zotero: UNAVAILABLE / USE_LOCAL_BIB
Consensus: UNAVAILABLE / USE_OTHER_LITERATURE_SOURCES
GPU: UNAVAILABLE / PLAN_ONLY
```

不得因工具不可用而编造文献、引用键、实验或编译结果。
