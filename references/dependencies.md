# 依赖与降级

## 基础

- Codex、Git、Python 3、Node.js。
- Python 科学栈（NumPy、pandas、matplotlib、scipy）用于分析与图表。
- LaTeX：优先使用 `latex@openai-bundled` 的 `latex-doctor` 与 `latex-compile`；已有 Tectonic/TeX Live/MacTeX 时不要重复安装。
- Zotero、Consensus、PDF、DOCX、表格、演示与 GitHub 通过已安装连接器提供。
- NVIDIA GPU/CUDA 实验通过 `nvidia@openai-api-curated` 接入；没有 GPU 时只做方案和模拟尺寸估算。
- 已安装复现栈：`uv`、DVC 3.67.1、MLflow 3.18.0、Snakemake 9.27.1、nbconvert 7.17.2。
  Quarto 未安装，仅作为现有报告工具不足时的评估项。详见
  [reproducibility-stack.md](reproducibility-stack.md)。

## 可选

- GPU、CUDA、PyTorch 及论文需要的训练框架。
- Semantic Scholar、Crossref、arXiv、OpenAlex、Exa、Firecrawl、Keenable 等检索来源。
- Zotero、Obsidian、飞书、Overleaf、云端 GPU。
- 跨家族评审模型或第二宿主；使用前说明 provider、模型、发送内容和费用并取得同意。
- PaperSpine 完整 Web/运行套件；缺失时仍可读取其方法，但不要声称启动器或发布门禁已验证。

## 降级规则

1. 先检测再选择，不假定密钥、GPU、TeX 或网络可用。
2. 缺少检索能力：标记 `UNVERIFIED`，不得靠记忆补引用。
3. 缺少独立模型：标记 `same-context-only`，不得声称独立审稿。
4. 缺少绘图后端：可交付图规格和可编辑草图，不能声称生成数据图。
5. 缺少 TeX：交付 LaTeX/DOCX 源文件并明确 PDF 未编译。
6. 实验成本或资源不明确时，先给估算和停止条件；获得授权后再扩展规模。

本插件的默认范围是理工科：计算机、人工智能、数学、物理、化学、材料、工程及相关交叉学科。
生命科学、NGS、临床医学、社会科学和人文专用流程不进入默认路由。
