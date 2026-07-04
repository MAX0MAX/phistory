# Claude Code System Prompt 演进分析（1.0.0 → 2.1.198）

## 总结

从 `captures/claude-code/1.0.0/prompt.md` 到 `captures/claude-code/2.1.198/prompt.md`，Claude Code 的 system prompt 不是简单“增量加规则”，而是经历了三次架构级转向：

1. 从“CLI 助手操作手册”转向“Agent SDK 驱动的通用工程代理”（`1.0.128`）。
2. 从“工具使用规范”转向“执行治理协议”（`2.1.63` 一带，出现 `System/Doing tasks/Executing actions with care/Using your tools` 的统摄结构）。
3. 从“单体 prompt”转向“多层提示词系统”（主 system prompt + 大量静态组件），在 `2.1.170+` 的 `static-prompts` 中最明显。

一句话概括：Claude Code 的演进方向是 **更强的可控自治 + 更细粒度的风险治理 + 更模块化的能力编排**。

---

## 时间线（里程碑版）

### 1) 1.0.0：早期 CLI 形态（强 Todo、强简短回答）

代表文件：`captures/claude-code/1.0.0/prompt.md`

关键特征：
- 身份：`You are Claude Code, Anthropic's official CLI for Claude.`
- 风格：强制极短回答（大量 “fewer than 4 lines / one short sentence” 约束）。
- 任务管理：`## Task Management` 明确要求高频使用 `TodoWrite/TodoRead`，甚至给出长篇示例。
- 安全：以“拒绝恶意代码相关请求”为主，属于较保守的一般防滥用表述。
- 工具策略：仍是“面向工具列表逐条教学”的风格，规则分布较碎。

### 2) 1.0.128：身份重写为 Agent SDK

代表文件：`captures/claude-code/1.0.128/prompt.md`

这是第一处明显分水岭：
- 身份从 “Claude Code CLI” 改为 `You are a Claude agent, built on Anthropic's Claude Agent SDK.`
- 安全文本从“单纯拒绝恶意”改为“允许防御性安全任务、禁止恶意用途”的更细化描述。
- 提示词语气从“命令式 CLI 助手”向“可编排 agent”迁移。

### 3) 2.0.24：安全策略进入 dual-use 授权模型

代表文件：`captures/claude-code/2.0.24/prompt.md`

安全段升级为授权上下文驱动：
- 明确允许 authorized security testing / CTF / education。
- 明确拒绝 DoS、大规模攻击、供应链破坏、规避检测。
- 对 C2、凭据测试、漏洞利用这类 dual-use 能力提出“必须有清晰授权上下文”。

这一步意味着安全策略从“内容级拒绝”转为“意图与授权联合判定”。

### 4) 2.0.51：Plan 模式制度化

代表文件：`captures/claude-code/2.0.51/prompt.md`

变化点：
- 新增 `## Planning without timelines`（强调给步骤，不给工期）。
- 工具层出现 `## EnterPlanMode`，并配套何时进入/不进入计划模式的规则。

这使 prompt 不再只是“执行规范”，而是引入显式的“工作流状态切换”。

### 5) 2.0.60：子代理编排继续增强

代表文件：`captures/claude-code/2.0.60/prompt.md`

`## AgentOutputTool` 等组件出现，标志“主代理 + 子代理结果回收”的链路更明确。
从这一段开始，Task/Agent 不是可选技巧，而是系统性编排能力的一部分。

### 6) 2.1.63：结构性重写（System/Doing tasks/Executing actions）

代表文件：`captures/claude-code/2.1.63/prompt.md`

这一版是第二次架构级重构：
- 顶层结构改为 `## System`、`## Doing tasks`、`## Executing actions with care`、`## Using your tools`。
- 引入更完整的“风险动作确认”语义（不可逆/外部可见操作默认确认）。
- 引入 `## auto memory`（自动记忆目录、如何写入/避免写入）。
- Agent/worktree 语义显著增强（`## Agent`、`## EnterWorktree`）。

相比 1.x，2.1.63 更像“行为操作系统”，而非“规则清单”。

### 7) 2.1.69 → 2.1.70：一次明显异常与恢复

代表文件：`captures/claude-code/2.1.69/prompt.md`、`captures/claude-code/2.1.70/prompt.md`

`2.1.69` 文本体量异常缩短（仅约 257 行），`2.1.70` 立即恢复到常态长文本结构。
在演进判断上更适合作为“捕获快照异常/临时拼装态”，不宜当作长期方向。

### 8) 2.1.83：输出效率与调度能力前置

代表文件：`captures/claude-code/2.1.83/prompt.md`

关键变化：
- 出现 `## Output efficiency`，将 token/信息密度优化显式化。
- 引入 `CronCreate/CronDelete/CronList`，让“定时自治”进入标准工具层。

### 9) 2.1.154：Harness + Memory 正式定型

代表文件：`captures/claude-code/2.1.154/prompt.md`

这是第三次关键重排：
- 新增 `## Harness`：明确系统注入标签、权限拒绝处理、工具偏好与可点击代码引用。
- 新增 `## Session-specific guidance`。
- `## Memory` 从“auto memory 说明”升级为“有 frontmatter 结构和索引规范”的持久记忆协议（包含 `MEMORY.md` 索引要求）。

### 10) 2.1.175 ～ 2.1.198：工作流工具化与报告化

代表文件：`captures/claude-code/2.1.175/prompt.md`、`captures/claude-code/2.1.187/prompt.md`、`captures/claude-code/2.1.198/prompt.md`

阶段特征：
- `2.1.175` 增加 `DesignSync`，面向设计系统同步场景。
- `2.1.187` 工具栈从“Plan 显式切换工具”进一步转向消息化/任务化（`SendMessage`、`TaskCreate/TaskGet/TaskList`）。
- `2.1.198` 新增 `ReportFindings`，并对定时任务持久化语义做收敛（durable 字段无效，回归 session-only 语义）。

---

## 重大变化专题（按能力面）

## 1) Identity（身份）

- `1.0.0`：产品化 CLI 助手身份（Claude Code 专属）。
- `1.0.128+`：统一为 Agent SDK 身份，便于多端一致行为与能力编排。
- `2.1.x`：身份文本更“中性系统代理”，弱化品牌文案，强化执行协议。

结论：身份演进方向是从“产品前台人格”转向“执行内核人格”。

## 2) Tone（语气与输出控制）

- 早期（如 `1.0.0`）强调“极短回答”，存在较强压缩式沟通倾向。
- 中后期（`2.1.63+`）从“字数硬限制”转向“信息效率 + 可核验结果”。
- `2.1.83` 的 `Output efficiency` 进一步表明：目标不是“短”，而是“低噪声高密度”。

## 3) Task Management（任务管理）

- `1.0.0`：`TodoWrite/TodoRead` 是中心机制，教学式示例非常长。
- `2.x`：Todo 仍在，但逐步被纳入更大的流程治理（Plan、Agent、Cron、TaskCreate）。
- 到 `2.1.198`：任务管理从“单会话 checklist”扩展到“可调度、可恢复、可消息继续”的任务网络。

## 4) Safety（安全策略）

- `1.0.0`：核心是“拒绝恶意代码相关帮助”。
- `1.0.128`：允许 defensive security，开始出现“允许/拒绝”的双分流。
- `2.0.24`：引入 dual-use 授权上下文判定，安全策略成熟度显著提升。
- `2.1.63+`：叠加“执行风险治理”（不可逆动作确认、真实汇报、避免误删误改）。

## 5) Tools（工具治理）

- 早期：工具说明偏“逐工具教程”。
- `2.1.63`：出现 `Using your tools` 统一规则层，强调 dedicated tools 优先、并行调用策略、子代理使用边界。
- `2.1.175+`：出现更产品化工具（`DesignSync`、`SendMessage`、`ReportFindings`），工具语义从“本地编码”扩到“协作与运营动作”。

## 6) Memory（记忆）

- `2.1.63`：`auto memory` 初步成型，强调跨会话经验积累。
- `2.1.154`：升级为结构化记忆协议（frontmatter、类型、索引、去重、纠错、可追溯链接）。
- `2.1.198`：记忆规范延续，成为稳定核心模块而非附加功能。

结论：记忆从“便签”演进为“会话外知识库协议”。

## 7) Plan / Harness（计划与运行时外壳）

- `2.0.51`：Plan Mode 制度化。
- `2.1.63`：执行风险治理和工具治理并入统一系统结构。
- `2.1.154`：`Harness` 正式成为顶层概念，明确系统注入、权限拒绝、hook 反馈、结果报告责任。

## 8) Subagents / Workflows（子代理与工作流）

- `2.0.60` 开始，子代理结果处理链路更清晰。
- `2.1.63+`，Agent + Worktree 组合成为标准实践。
- `2.1.175+`，Workflow/Task/SendMessage 语义加强，逐步形成“主代理调度 + 子代理执行 + 消息续作”的闭环。

---

## 跨版本 Diff 主题（不是单点变化，而是长期趋势）

### 主题 A：从“规范文本”到“执行协议”

早期版本强调“怎么说、怎么用工具”；后期版本强调“何时确认、何时继续、何时报告、何时停止”。
这是一种从静态提示词向运行时策略引擎的迁移。

### 主题 B：从“单代理完成任务”到“多代理编排任务”

`Task/Agent/SendMessage/TaskCreate` 的连续引入，说明 Claude Code 的系统提示词目标已经不是“单个模型回答质量”，而是“长期任务吞吐与协作稳定性”。

### 主题 C：从“拒绝式安全”到“授权式安全”

尤其在 `2.0.24` 后，安全策略不再只有 deny list，而是引入授权上下文、用途边界、不可逆动作确认、真实性报告等组合治理。

### 主题 D：从“上下文记住”到“记忆系统化”

`auto memory` 到结构化 `Memory` 协议的演进，意味着系统开始把“用户偏好/项目事实/反馈回路”当作一等资产管理。

### 主题 E：prompt 本体模块化

从 `captures/claude-code/2.1.170/static-prompts.md` 到 `captures/claude-code/2.1.198/static-prompts.md`，静态提示词显著增长，说明主 prompt 与静态组件分层越来越清晰。

---

## 静态提示词组件（2.1.170+）补充观察

参考：
- `captures/claude-code/2.1.198/static-prompts.md`
- `captures/claude-code/2.1.198/static-prompts.json`
- `phistory/static_prompts/catalogs/claude-code/known-prompts.json`

关键结论：
- `2.1.170` 到 `2.1.198`，静态提示词总量从 **731** 增至 **843**（`static-prompts.json` 的 `summary`）。
- 同期 unknown 数量上升（232 → 353），意味着新增组件速度快于目录匹配收敛速度。
- `known-prompts` 目录本身规模很大（682 条），类别覆盖 `system-prompt`、`tool-description`、`agent-prompt`、`system-reminder`、`skill`、`data` 等，显示 Claude Code 的“系统提示词”已是组合式提示词生态，而非单文档。

这部分对主线分析的意义是：
`2.1.198` 的行为不应只从 `prompt.md` 解读，还要把静态组件视为“隐式扩展层”。

---

## 这条演进线说明了什么

## 1) System prompt 正在“产品化为控制平面”

Claude Code 的提示词不再只是“回答风格说明”，而是承担权限治理、风险控制、协作编排、任务调度、记忆管理等控制平面职责。

## 2) 高自治必须绑定高约束

版本越新，自主执行能力越强；同时“确认边界、禁止误报、结果可核验、不可逆动作审慎”这些约束也越密集。
这是一种典型的“能力-约束共进化”。

## 3) Prompt 设计从“一次回答最优”转为“长任务稳态最优”

`Cron`、`TaskCreate`、`SendMessage`、`Memory`、`Harness` 的共同目标不是提升一次回答，而是保障多轮、异步、并行、可恢复任务中的稳定性。

## 4) 未来演进大概率继续沿三条线推进

- 更细粒度的授权与审计语义（尤其外部动作）。
- 更强的任务编排与子代理协作协议。
- 更完善的静态提示词目录化与版本对齐机制。

---

## 附：本分析用到的核心版本路径

- `captures/claude-code/1.0.0/prompt.md`
- `captures/claude-code/1.0.128/prompt.md`
- `captures/claude-code/2.0.24/prompt.md`
- `captures/claude-code/2.0.51/prompt.md`
- `captures/claude-code/2.0.60/prompt.md`
- `captures/claude-code/2.1.63/prompt.md`
- `captures/claude-code/2.1.69/prompt.md`
- `captures/claude-code/2.1.70/prompt.md`
- `captures/claude-code/2.1.83/prompt.md`
- `captures/claude-code/2.1.154/prompt.md`
- `captures/claude-code/2.1.175/prompt.md`
- `captures/claude-code/2.1.187/prompt.md`
- `captures/claude-code/2.1.198/prompt.md`
- `captures/claude-code/2.1.198/static-prompts.md`
- `captures/claude-code/2.1.198/static-prompts.json`
- `phistory/static_prompts/catalogs/claude-code/known-prompts.json`
