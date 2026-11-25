---
name: citation-integrity
description: 引用核验与学术完整性。用于核验文献存在性、DOI/元数据、引用上下文、参考文献格式、claim-to-source 和完整性风险；普通检索或论文写作使用对应技能。
---

# 引用核验与学术完整性

引用有两层：文献存在，且文献真的支持当前这句话。

## 核验顺序

1. 从 DOI、Crossref、PubMed、Semantic Scholar、OpenAlex、arXiv 或出版社页面取得元数据。
2. 回到论文正文、摘要、图表或补充材料，确认被引用主张的出现位置与范围。
3. 核对作者、标题、年份、版本、卷期、页码和 DOI；预印本与正式版不一致时保留版本差异。
4. 区分“原文报告”“作者解释”“本文推断”。
5. 无法访问全文时只给 `PARTIAL` 或 `UNVERIFIED`，不能用摘要假装全文核验。

## 来源路由

- Consensus connector：补找理工科文献和争议证据，不能直接充当引文核验结论。
- Zotero connector：读取本地题录、导出 BibTeX、插入 citation key；仍需回原文核验。
- Nature `nature-citation`、`nature-ref-verifier`、`nature-data`。
- ARIS `citation-audit`、`citation-crosscheck`、`paper-claim-audit`、`integrity-forensics`。
- ARS citation-check 和 evidence-row 协议。
- AI Research `ml-paper-writing` 的 citation workflow。

## 输出

```text
引用键 | 文献身份 | 支持的原文位置 | 当前主张 | 状态 | 风险
```

## 硬规则

- 禁止凭记忆生成 BibTeX 或 DOI。
- 相似标题不等于支持当前主张。
- 不熟悉的 DOI 前缀不是伪造证据。
- 撤稿、勘误、版本冲突和不可访问状态必须显式保留。
- 所有外部上传和跨模型核验均需说明内容类别并取得授权。

工具状态与降级方式见 [stem-tooling.md](../../references/stem-tooling.md)。
