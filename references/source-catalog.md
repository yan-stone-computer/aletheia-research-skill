# 来源能力目录

中文入口名是由各项目内容归纳出的能力域；`sources/` 中的英文目录保留原始实现，便于审计和更新。

| 中文入口 | ASCII 名称 | 主要来源 | 合并理由 |
|---|---|---|---|
| Aletheia Orchestrator（科研总控） | `research-command` | ARS academic-pipeline、ARIS research-pipeline、AI Research autoresearch、Supervisor vibe-research | 四个项目都提供总控，但分别强于质量门禁、自动实验、双循环自主研究和导师式流程 |
| 选题定界与第一性原理审查 | `research-scoping` | Supervisor idea-evaluator、ARIS idea-discovery/refine/novelty/kill-argument、AI Research ideation、Deep Research | 合并发散、新颖性、可行性、致命缺陷和理工科选题 |
| 文献全景与证据库 | `literature-map` | Deep Research、Nature academic search/downloader/literature pipeline、ARIS research-lit/search providers、Supervisor deep-research、ARS deep-research | 合并数据库检索、全文获取、去重、字段化调研和证据账本 |
| 论文精读与证据综合 | `paper-deep-read` | Nature paper-xray/card/reader、ARIS research-wiki/alphaxiv/deepxiv、AI Research ARA compiler | 合并“读懂作者真实路径”和结构化知识沉淀 |
| 研究方案与实验设计 | `experiment-protocol` | ARS experiment-agent、ARIS experiment-plan/experiment-bridge、AI Research autoresearch、Supervisor benchmark template、Nature experiment log | 合并假设、协议、基线、消融、日志与可证伪设计 |
| AI 实验执行与复现 | `experiment-operations` | AI Research 01-19 领域技能、ARIS run-experiment/queue/monitor、serverless/GPU 技能 | 合并训练、微调、优化、评估、服务、可观测性与算力执行 |
| 统计分析与结果归因 | `results-statistics` | Nature statistics/paper-xray、ARIS analyze-results/result-to-claim、AI Research evaluation/observability | 合并统计审查、结果到主张、误差与机制归因 |
| 科研图表与视觉表达 | `academic-figures` | Nature figure、Academic Figure Prompt、Supervisor figure-designer/drawio、PaperSpine paper-figure、AI academic-plotting | 合并真实数据图、机制图、可编辑 Draw.io、AI 草图提示词和质量审计 |
| 论文架构与写作 | `manuscript-craft` | PaperSpine、Nature writing、ARS academic-paper、ARIS paper-writing、Supervisor paper-writer、Research Paper Writing、AI ml/systems paper writing | 合并规划、段落逻辑、证据映射、格式和多宿主产物 |
| 引用核验与学术完整性 | `citation-integrity` | Nature citation/ref-verifier、ARIS citation audit/crosscheck/integrity-forensics、ARS citation check、AI citation workflow | 合并存在性、上下文、参考文献格式、完整性信号和禁止臆造 |
| 交叉审稿与第一性原理反驳 | `adversarial-review` | ARS reviewer、Nature reviewer、Supervisor pre-submission reviewer、PaperSpine review、AI rigor-reviewer、Research Paper review | 让相似技能成为独立评审席，保留共识与分歧 |
| 返修、回复与重投 | `revision-response` | Nature response、ARS revision/revision coach、ARIS rebuttal/resubmit-pipeline、Supervisor rebuttal-guidance、PaperSpine revise | 合并逐点回复、正文改动、补实验、重投与一致性审计 |
| 学术展示与成果转化 | `research-dissemination` | Nature paper2ppt/word/image2ppt、ARIS slides/poster/talk/patent、ARS format/DOCX guidance、Supervisor templates | 合并论文、PPT、海报、报告、专利与技术交底 |
| 科研进程与资产治理 | `research-ops` | ARIS manifests/state tools、ARS run ledger、AI Research research-manager/ARA、PaperSpine task state | 合并项目记忆、里程碑、哈希、复现资产与交接 |

## 源目录

- `sources/ars/academic-research-suite`：路由式学术研究、写作、评审和完整性流程。
- `sources/aris/skills-codex`：Codex 原生 87 技能镜像与自动研究流水线。
- `sources/supervisor/skills`：导师式选题、写作、绘图和投稿前审查。
- `sources/paperspine`：证据绑定论文生产与同一任务修订。
- `sources/academic-figure-generator`：顶会风格学术配图提示词。
- `sources/nature/skills`：Nature 系列检索、精读、统计、写作、图表与返修。
- `sources/research-paper-writing`：ML/CV/NLP 段落级写作与逆提纲。
- `sources/ai-research/AI-Research-SKILLs`：AI 研究双循环、领域实验技能、评估与论文写作。
- `sources/deep-research`：中文 Codex 调研大纲、并行深研和报告生成。

同能力来源并存时，先按任务类型选主路径，再把另一来源作为交叉评审，而不是把所有长提示词同时加载。

## 理工科工具连接器

- `latex`：Tectonic/TeX Live 诊断与论文编译。
- `pdf`：论文 PDF 读取、渲染与版面检查。
- `documents`：DOCX 生成、修订和渲染检查。
- `spreadsheets`：实验数据与结果表。
- `presentations`：可编辑 PPTX。
- `zotero`：本地文献库、BibTeX 与引用键。
- `consensus`：跨学科论文检索与证据发现。
- `exa-web-search`：补充网络检索。
- `github`：实验代码版本与 CI。
- `nvidia`：GPU、CUDA、推理、机器人、仿真。

生命科学、NGS、临床医学、社会科学和人文专用流程不在本插件的默认路由内。

## 已安装复现栈

`uv`、MLflow、DVC、Quarto、Snakemake 和 `nbconvert` 用于补齐环境、数据、运行和报告重建；
选择条件和 R1 门禁见 [reproducibility-stack.md](reproducibility-stack.md)。
