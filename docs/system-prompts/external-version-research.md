# 联网版本校准待办

这份笔记记录后续需要通过联网搜索解决的问题。目标不是替代 `phistory` 内部的 prompt diff，而是用公开 release notes、changelog、GitHub release、npm package notes、官方博客等资料，校准“哪些版本是产品侧关键版本”。

## 背景

当前 `docs/system-prompts/` 下的分析主要来自 `captures/<agent>/<version>/prompt.md` 和少量静态 prompt 文件。
这些文档已经能说明 system prompt 的内容变化，但关键版本节点目前主要来自抽样阅读和人工识别，尚未经过全版本 diff 聚类或外部 changelog 交叉验证。

因此，联网搜索要回答的问题是：

- 公开资料是否能确认某些版本确实是功能或架构拐点？
- 公开资料是否指出了我们当前文档遗漏的关键版本？
- 哪些 prompt 变化只在 `phistory` 捕获文本中可见，公开 changelog 不会提到？

## 优先搜索对象

### Claude Code

需要重点确认：

- `1.0.0` 是否对应公开意义上的 Claude Code 早期稳定/正式版本节点。
- `2.0.0` 是否有公开说明支持 “Claude Agent SDK / agent identity” 相关变化。
- `2.1.x` 中哪些版本公开提到 Task、Plan、Memory、Harness、subagent、workflow、static prompt 或类似能力。
- 当前文档提到的关键节点（如 `2.1.142`、`2.1.154`、`2.1.170`、`2.1.198`）哪些能被外部资料支持，哪些只能靠 prompt diff 支持。

建议搜索关键词：

- `Claude Code changelog 2.0.0`
- `Claude Code release notes 2.1.154`
- `Claude Code Agent SDK system prompt`
- `@anthropic-ai/claude-code changelog`
- `Claude Code memory task plan workflow release`

### Codex CLI

需要重点确认：

- `0.80.0` 是否对应公开可见的 sandbox/approval 或 CLI prompt 结构变化。
- `0.99.0` 是否有公开版本说明支持 identity/personality/workspace framing 变化。
- `0.106.0` 是否能对应 commentary/final channel、autonomy、parallel tool use 等变化。
- `0.115.0` 是否有公开资料说明 subagent 或 skills 进入 Codex CLI。
- `0.125.0`、`0.133.0`、`0.142.5` 中哪些变化公开可见，哪些只是 prompt 内部协议演进。

建议搜索关键词：

- `OpenAI Codex CLI changelog 0.80.0`
- `@openai/codex release notes 0.133.0`
- `Codex CLI tool_search goals`
- `Codex CLI subagents skills changelog`
- `openai codex gpt-5.1 prompt`

## 次优先搜索对象

如果 Claude Code 和 Codex 已经完成，再搜索：

- opencode：skills、subagent、memory、autonomous loop 是否有 release notes。
- Kimi / Kimi Code：`AGENTS.md`、context compaction、permission handling、AgentSwarm 是否有公开说明。
- OpenClaw：session orchestration、approval UX、memory_search、execution bias 是否有 changelog。
- Hermes：人格化 prompt 到功能型 agent prompt 的变化是否有公开背景。
- Antigravity：官方是否解释 XML-style system prompt、web development mandate、workspace/cursor context。
- MiMo：是否公开说明与 opencode-style prompt 的关系。

## 预期输出

联网研究完成后，应产出一个简短结论，而不是重写所有分析：

- 外部资料确认的关键版本清单。
- 外部资料没有确认、但 `phistory` prompt diff 显示明显变化的版本清单。
- 当前 `docs/system-prompts/*.md` 中需要修正或加 caveat 的地方。
- 如果外部资料很少，应明确说明“无法从公开资料确认，仍应以 repo 内 prompt diff 为主”。

## 注意事项

- 不要把公开产品 changelog 等同于 system prompt 变更记录。
- 公开 release notes 通常会遗漏内部 prompt 结构调整。
- 真正严谨的版本节点识别仍需要后续做全版本 diff/fingerprint 聚类。
- 外部资料只能作为校准信号，不能替代 `captures/<agent>/<version>/prompt.md` 本身。
