<p align="center">
  <img src="assets/aletheia-mark.svg" width="120" alt="Aletheia Research">
</p>

<h1 align="center">Aletheia Research</h1>

<p align="center">
  <strong>不是让 AI 多写几页，而是让每个结论都能被追踪、复现和反驳。</strong>
</p>

<p align="center">
  <a href="#-30-秒开始"><img src="https://img.shields.io/badge/Codex-Skill-17324D" alt="Codex Skill"></a>
  <a href="SKILL.md"><img src="https://img.shields.io/badge/Capabilities-14-B84A3A" alt="14 capabilities"></a>
  <a href="THIRD_PARTY_NOTICES.md"><img src="https://img.shields.io/badge/License-Mixed-C58A2B" alt="Mixed license"></a>
  <a href="https://github.com/yan-stone-computer/aletheia-research-skill"><img src="https://img.shields.io/badge/GitHub-Repository-24292F" alt="GitHub"></a>
</p>

<p align="center">
  面向 STEM 论文与实验的完整科研工作流：<br>
  <code>FRAME → BUILD → COMMUNICATE → CHALLENGE</code>
</p>

---

## 为什么不是又一个“论文润色 Prompt”？

科研 Agent 最危险的失败，不是句子不够漂亮，而是：

- 文献看起来真实，却不存在；
- 实验写得完整，却没有运行过；
- 图表很精致，却和数据对不上；
- 审稿意见很丰富，却只是在复述作者；
- 一轮轮修改后，核心主张反而更不可证伪。

**Aletheia Research 把“证据”放在“表达”之前。**

它要求每次推进都回答四个问题：

1. 核心问题是否成立？
2. 最强反例是什么？
3. 当前证据能否区分主假设与替代解释？
4. 如果失败，会留下什么可观测痕迹？

回答不了，就退回问题定义，而不是用语言掩盖。

## 🧭 四条科研轨道

```mermaid
flowchart LR
    F["FRAME<br/>问题 · 文献 · 可证伪性"] --> B["BUILD<br/>协议 · 实验 · 复现"]
    B --> C["COMMUNICATE<br/>图表 · 论文 · 引用"]
    C --> H["CHALLENGE<br/>交叉审稿 · 返修"]
    H --> F
```

| Gate | 必须通过什么 |
|---|---|
| **F1** | 问题可证伪、最近邻工作明确、最强反例已列出 |
| **B1** | 基线公平、协议可复现、原始结果保留 |
| **C1** | Claim、图表、引用和正文一致 |
| **H1** | 完成独立挑战；CRITICAL 问题已修复、缩小或停止 |

## ⚡ 30 秒开始

### Windows

```powershell
git clone https://github.com/yan-stone-computer/aletheia-research-skill.git "$env:USERPROFILE\.codex\skills\aletheia-research"
```

### macOS / Linux

```bash
git clone https://github.com/yan-stone-computer/aletheia-research-skill.git "$HOME/.codex/skills/aletheia-research"
```

然后在新开的 Codex 对话中直接说：

```text
Use $aletheia-research to turn my research question into a falsifiable study plan.
```

## 🧪 可以直接这样用

<table>
<tr>
<td width="50%">

**选题与文献**

```text
用 $aletheia-research 判断这个方向值不值得做，
列出最近邻工作、最强反例和最小可行实验。
```

**实验复现**

```text
用 $aletheia-research 设计对照实验，
先给失败标准和日志清单，再写代码。
```

</td>
<td width="50%">

**论文与图表**

```text
用 $aletheia-research 把我的结果整理成论文叙事，
每个 Claim 绑定证据、图表和引用。
```

**模拟审稿**

```text
用 $aletheia-research 从审稿人视角攻击我的方法、
基线、统计和结论，按拒稿风险排序。
```

</td>
</tr>
</table>

## 🧰 14 个内置能力

| 阶段 | 能力 | 解决什么 |
|---|---|---|
| 总控 | `research-command` | 跨阶段路由与证据门禁 |
| 选题 | `research-scoping` | 创新性、可行性、反例与停止条件 |
| 文献 | `literature-map` | 多来源检索、去重、证据地图 |
| 精读 | `paper-deep-read` | 公式、方法、实验结果与边界 |
| 设计 | `experiment-protocol` | 假设转可证伪实验 |
| 执行 | `experiment-operations` | GPU、训练、评估、复现与监控 |
| 分析 | `results-statistics` | 误差、消融、替代解释与统计报告 |
| 图表 | `academic-figures` | 数据图、机制图、多面板与视觉审计 |
| 写作 | `manuscript-craft` | 叙事、章节、压缩与改写 |
| 引用 | `citation-integrity` | DOI、元数据、claim-to-source |
| 评审 | `adversarial-review` | 红队、交叉审稿、拒稿风险排序 |
| 返修 | `revision-response` | 拆解意见、补实验、逐点回复 |
| 交付 | `research-dissemination` | LaTeX、PDF、DOCX、PPT、海报 |
| 治理 | `research-ops` | 状态、日志、证据账本、交接与恢复 |

主入口见 [SKILL.md](SKILL.md)。各阶段方法保存在 [skills/](skills/)，
工具与工作流细节保存在 [references/](references/)。

## 🔍 它特别坚持什么

- **Claim → Evidence → Artifact**：不能落到数据、图表、代码或引文的主张，不算完成。
- **执行状态诚实**：没运行就是没运行，没配置就是降级，不编造结果。
- **独立视角**：相似技能不是简单去重，而是保留用于交叉挑战的不同方法论。
- **最小下一步**：两轮修改没有实质改善时停止堆内容，报告剩余风险。
- **可恢复项目**：长期任务维护 brief、state、log、evidence ledger 和 claim matrix。

## 🔌 已融合的科研工具

`LaTeX` · `PDF` · `DOCX` · `XLSX` · `PPTX` · `Zotero` · `Consensus` · `Exa` · `GitHub` · `NVIDIA` · `Python` · `uv` · `MLflow` · `DVC` · `Snakemake`

外部服务或 GPU 不可用时，Skill 必须明确报告降级，不得虚构外部验证。

## 📦 项目结构

```text
aletheia-research/
├── SKILL.md               # 唯一入口与渐进式路由
├── agents/openai.yaml     # Codex UI 元数据
├── skills/                # 14 个阶段能力
├── references/            # 工作流、证据契约、工具和来源目录
├── sources/licenses/      # 第三方许可证原文
├── sources/               # 上游方法快照，便于审计
├── assets/                # 图标与编排图
└── THIRD_PARTY_NOTICES.md # 来源、commit 与许可说明
```

## ⚖️ 许可证边界

这是一个**混合许可证**项目，包含 MIT、Apache-2.0、CC BY-NC 4.0 和 CC BY-NC-SA 4.0 内容。

发布、二次分发或商业使用前，请阅读：

- [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)
- [sources/licenses/](sources/licenses/)

尤其注意：**包含 CC BY-NC 内容的版本不得用于商业再分发。**

## 🌱 适合谁

- 正在做论文、实验或复现的研究生与研究者；
- 需要把文献、代码、结果和写作连成证据链的实验室；
- 想让 Agent 参与科研，但拒绝“看起来很努力”的幻觉输出的人；
- 需要把科研工作流沉淀成可审计、可维护资产的工程团队。

---

<p align="center">
  <strong>把科研从“生成文本”变成“积累可验证证据”。</strong><br>
  <code>$aletheia-research</code>
</p>
