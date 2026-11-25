---
name: research-ops
description: 科研进程与资产治理。用于长期项目状态、实验日志、证据账本、里程碑、交接、恢复、文件哈希和产物清单；单纯分析结果或写作使用对应阶段技能。
---

# 科研进程与资产治理

让下一个会话能从真实状态继续，而不是从聊天记忆猜。

## 默认资产

```text
research_brief.md
research_state.yaml
research_log.md
evidence_ledger.jsonl
claim_matrix.md
literature/
experiments/<hypothesis>/
runs/
results_manifest.json
artifact_manifest.json
manuscript/
review_panel.md
```

## 工作流

1. 每个阶段记录输入、决策、命令、产物路径、哈希和未解决风险。
2. 恢复时先读状态文件，再核对磁盘产物和哈希；状态文件不能替代真实结果。
3. 里程碑只记录实际完成的工作和下游使用，不用状态字段制造进度。
4. 失败实验、阴性结果、变更理由和作者决定必须保留。
5. 交接时给“当前结论、已证伪项、下一步、阻塞项、禁止重复的工作”。
6. 清理缓存和临时文件前确认不属于原始证据；不得破坏不可恢复数据。
7. 论文声称实验可复现时，必须通过复现门禁 R1，而不是只检查本机曾成功运行。

## 来源路由

- ARIS `sources/aris/skills-codex/research-wiki`、`system-profile`、安装清单。
- ARS run ledger 与 academic-pipeline 状态跟踪。
- AI Research `research-manager`、`ara-compiler`、`rigor-reviewer`。
- PaperSpine 的同任务状态、材料根和修订历史。
- GitHub connector：实验代码、Issue、PR、CI 和版本化产物。
- [reproducibility-stack.md](../../references/reproducibility-stack.md)：环境锁、数据/模型版本、
  实验追踪和产物重建。

## 交接模板

```text
目标：
当前阶段：
已验证事实：
未验证/争议：
关键产物及哈希：
最后成功命令：
失败与教训：
下一步最小行动：
需要用户决定或授权的项：
```

不把内部运行日志、路由说明或工具状态写进论文正文；只把必要的可复现信息留在项目资产中。
