

# Experiment Console（存档）

**DeepSeek API 消息积木实验台——项目已归档。**

此项目完成了它的使命：验证了 DeepSeek V4 在 Agent/工具调用场景下的 reasoning 语言行为，产出了可复现的实验数据和完整的分析报告。

---

## 项目结论

经过 500+ 次 API 实验、多层研讨、论文溯源和行业调研（Claude Code、Codex、DeepSeek-TUI、Vercel AI SDK），最终结论是：

> **多轮 tool call 是结构性问题，语言漂移只是症状之一。行业内没有标准解决方案。**

具体的工程方案已在移山项目中验证通过，40 轮、10/10、100% 中文 reasoning。但实现细节在项目完成前不公开。

## 已有的公开数据

| 资产 | 说明 |
|:-----|:------|
| `实验报告/` | 320+ 次批量验证全部数据 |
| `分析报告/` | 漂移复现、根因确认、工程复盘 |
| `存档报告/` | 各阶段实验原始数据 |
| `github回复/` | Issue #1255 完整讨论记录 |
| `opencode-provider/` | 最小 opencode Provider 源码，用于实验复现 |

## 完整讨论记录

[DeepSeek-V3 Issue #1255](https://github.com/deepseek-ai/DeepSeek-V3/issues/1255) — 从发现问题到最终结论的完整认知路径。

## 致谢

@qingkong66 和所有参与讨论的人。实验数据和分析报告全部公开，有能力的人可以自行探索。

移山还在继续。
