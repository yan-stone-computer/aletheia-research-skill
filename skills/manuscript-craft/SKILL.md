---
name: manuscript-craft
description: 论文架构与写作。用于从证据搭叙事、拟大纲、写 Abstract/Introduction/Related Work/Method/Experiments/Conclusion、压缩重写和做段落级清晰度检查；引用核验和独立审稿使用其他技能。
---

# 论文架构与写作

先决定“这篇论文要让读者记住哪一个可证明的转变”，再决定章节和句子。

## 选择主来源

1. `build_from_materials` 或完整图文论文：PaperSpine `sources/paperspine/paper-spine/SKILL.md`。
2. ML/CV/NLP 段落结构和审稿人阅读路径：Research Paper Writing。
3. 顶会 ML / Systems 投稿结构：AI Research `ml-paper-writing` 或 `systems-paper-writing`。
4. 证据不足、需要重建论证：Nature `nature-writing`。
5. 已有草稿的保义润色：Nature `nature-polishing` 或 Supervisor `paper-polish`。
6. ARS 的结构化论文模式与阶段流程：`ars/academic-paper/WORKFLOW.md`。
7. 引用键与参考文献库：Zotero connector；先查本地库，再核验关键条目。
8. LaTeX 编译：先运行 `latex-doctor`，再运行 `latex-compile`；详见
   [stem-tooling.md](../../references/stem-tooling.md)。

只加载当前章节需要的指南，不一次加载所有章节参考。

## 写作流程

1. 写一句话贡献和三条可验证证据。
2. 建立逆提纲：段落主题、承担作用、证据来源和过渡关系。
3. 先写图表故事，再写正文对应的观察、解释和边界。
4. 每段只承担一个信息角色；术语首次定义，后续保持一致。
5. 每个强主张链接到结果或来源；证据不足则弱化或删除。
6. 最后做反向检查：摘要、引言、结果、图表、结论是否讲同一个故事。

## 交叉评审

至少让 PaperSpine 的证据完整性、Research Paper Writing 的段落逻辑、Nature/领域写作的
读者预期三个视角之一检查初稿；对 ML 论文再加入 AI Research 的 reviewer-facing 检查。

## 输出

交付真实可编辑源文件，并附 `claim_evidence.csv`。不要用模板腔、AI 腔或泛化背景段填充证据空洞；
不要把“代码成功运行”写成“机制已被证明”。
