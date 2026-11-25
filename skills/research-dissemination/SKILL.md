---
name: research-dissemination
description: 学术展示与成果交付。用于论文 LaTeX/PDF/DOCX 排版、组会/会议 PPT、海报、讲解稿和 HTML 报告；投稿、上传或公开发布仍需单独授权。
---

# 学术展示与成果转化

同一科学内容可按读者重新组织，但不能改变事实和证据边界。

## 路由

- LaTeX/PDF：`latex@openai-bundled` 的 `latex-doctor` 与 `latex-compile`。
- 论文 Word：Nature `nature-paper2word`。
- DOCX 编辑与渲染检查：`documents@openai-primary-runtime`。
- 可编辑 PPTX：`presentations@openai-primary-runtime`。
- 论文 PPT / 组会汇报：Nature `nature-paper2ppt` 或 ARIS `paper-slides`。
- 海报：ARIS `paper-poster` / `paper-poster-html`。
- 会议演讲：AI Research `presenting-conference-talks` 或 ARIS `paper-talk`。
- 图片型 PPT 重建：Nature `nature-image2ppt`。
- HTML 报告 / 可视化：ARIS `render-html`、`research-wiki`。

## 制作流程

1. 锁定受众、时长/页数、场所模板和必须传达的三个结论。
2. 从论文证据契约生成故事板，而不是逐段复制正文。
3. 使用真实图表或可编辑源文件；生成式图片只用于概念草图。
4. 实际渲染并检查字体、裁剪、公式、图表分辨率、引用和演讲备注。
5. 对外提交、上传、公开、付款和联系第三方保持独立授权。

工具选择、PDF 与排版检查见 [stem-tooling.md](../../references/stem-tooling.md)。

## 交叉评审

叙事评审检查“是否只有一个清晰主线”；科学评审检查“每页声称是否有证据”；视觉评审检查
“远距离可读、色盲友好、图表没有被裁切”。最终保留源文件和可复现构建命令。
