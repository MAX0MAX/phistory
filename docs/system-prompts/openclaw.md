# OpenClaw System Prompt 演化分析（2026.1.29 → 2026.6.11）

## 分析范围与方法

- 分析对象仅限 `captures/openclaw`，时间窗为 `2026.1.29` 至 `2026.6.11`（含）。
- 重点跟踪：会话/子代理、审批 UX、`memory_search`、安全约束、执行偏置、技能体系、多会话编排。
- 结论基于各版本 `prompt.md` 的纵向对比，引用均为精确版本路径。

---

## 总体结论（一句话）

OpenClaw 在这段时间内从“工具可用型提示词”演化成“强编排型操作系统提示词”：子代理与会话协作从能力项变成默认执行范式，审批与安全从原则性提醒变成可操作规程，`memory_search` 从单语料召回升级为分语料检索，技能从“调用”升级为“治理”。

---

## 阶段化演进

### 阶段 A（2026.1.29 ～ 2026.2.14）：基础能力定型，但仍是“单代理主导”

- 已有 `memory_search`/`memory_get`，并明确“先检索记忆再回答”。
- 已有 `sessions_*` 系列，但尚未把“子代理编排”提升为中心叙事。
- 审批语义主要停留在通用 yes/no 场景，没有形成 `/approve` 的流程化文案。

证据：
- `captures/openclaw/2026.1.29/prompt.md`
- `captures/openclaw/2026.2.14/prompt.md`

### 阶段 B（2026.2.15 ～ 2026.3.31）：子代理能力被显式制度化，审批流程出现

- `subagents` 首次进入 Tooling，并出现“不要轮询”的运行纪律。
- `sessions_spawn` 从“子代理会话”扩展到更复杂运行态（后续继续收敛/调整）。
- 3 月中旬出现 `approval-pending` 与 `/approve` 相关明确指令，审批 UX 从“是否批准”变成“如何批准”。
- 3 月底出现 `sessions_yield`，把“等待子任务完成”变成一等工作流。

证据：
- `captures/openclaw/2026.2.15/prompt.md`
- `captures/openclaw/2026.3.11/prompt.md`
- `captures/openclaw/2026.3.31/prompt.md`

### 阶段 C（2026.4.7 ～ 2026.5.12）：执行偏置 + 可验证交付 + 编排默认化

- 新增 `### Execution Bias`，显式反对“只给计划不动手”，强调非最终轮必须推进工具执行。
- 审批 UX 增加“不可代执行 `/approve`”“原样展示完整命令链”等防误导约束。
- 子代理编排强调“默认隔离、必要时 fork 上下文”，并把 `sessions_yield` 变成推荐等待机制。
- `memory_search` 引入 `corpus=wiki/all`，检索从单一记忆库扩展到复合语料。

证据：
- `captures/openclaw/2026.4.7/prompt.md`
- `captures/openclaw/2026.4.23/prompt.md`
- `captures/openclaw/2026.5.12/prompt.md`

### 阶段 D（2026.5.18 ～ 2026.6.11）：多会话调度细化 + 技能治理层上线

- `cron` 的 `wake` 语义更细化，强调 lane/session 目标控制，多会话唤醒从“能发”变成“能精准路由”。
- `memory_search` 增加 `corpus=memory` 与 `corpus=sessions`，检索目标可按记忆/会话分流。
- 新增 `skill_workshop`（create/update/revise/apply/reject/quarantine），把技能从“静态能力库”升级到“提案-审批-生命周期治理”体系。
- 安全面新增“优先已有开源/插件方案”的前置门槛，抑制不必要自建与执行膨胀。

证据：
- `captures/openclaw/2026.5.18/prompt.md`
- `captures/openclaw/2026.6.1/prompt.md`
- `captures/openclaw/2026.6.9/prompt.md`
- `captures/openclaw/2026.6.11/prompt.md`

---

## 主题深挖

## 1) Sessions / Subagents：从“可选能力”到“默认执行骨架”

- 关键拐点是 `2026.2.15`：`subagents` 进入工具清单，意味着系统开始承认“当前会话之外的执行面”是常态。
- `2026.3.12` 起 `sessions_yield` 出现，解决了编排中的“等待策略”问题：不是轮询，而是让回合自然挂起并接收完成事件。
- `2026.4.23` 起反复强调 `context:"fork"` 仅在必须继承当前对话上下文时使用，默认保持隔离；这是对污染主会话上下文和错误传播的结构性防护。
- 到 `2026.6.x`，子代理描述已经不是“能做什么”，而是“何时委派、如何并行、如何避免把快查询过度委派”；编排语义明显成熟。

证据：
- `captures/openclaw/2026.2.15/prompt.md`
- `captures/openclaw/2026.3.12/prompt.md`
- `captures/openclaw/2026.4.23/prompt.md`
- `captures/openclaw/2026.6.11/prompt.md`

## 2) Approval UX：从抽象审批到可执行审批协议

- 早期只有“yes/no 或 approval 场景”这种弱语义提示。
- `2026.3.11` 开始出现 `approval-pending` 处理指令，并要求回传具体 `/approve` 命令。
- `2026.4.7` 增加关键防呆：严禁通过 exec/shell 代执行 `/approve`，明确其是用户命令不是 shell 命令。
- `2026.5.2` 后对“Reply with”行、命令原样展示、命令预览与审批 slug 不可混淆等细节进一步收紧，明显是为了降低高权限执行误批风险。

证据：
- `captures/openclaw/2026.3.11/prompt.md`
- `captures/openclaw/2026.4.7/prompt.md`
- `captures/openclaw/2026.5.2/prompt.md`
- `captures/openclaw/2026.6.11/prompt.md`

## 3) `memory_search`：从“必须先查”到“多语料、可降级、可分流”

- `2026.1.29` 已经明确 `memory_search` 是 Mandatory recall step。
- `2026.3.11` 增加 `disabled=true` 的降级语义：检索不可用时必须显式告知，不允许“假装记得”。
- `2026.4.7` 附近引入 `corpus=wiki/all`，将知识面扩展到编译 wiki 补充语料。
- `2026.5.3` 后引入 `corpus=memory` 与 `corpus=sessions`，把“长期记忆”与“会话历史”检索分离，减少检索噪声与语境误召回。

证据：
- `captures/openclaw/2026.1.29/prompt.md`
- `captures/openclaw/2026.3.11/prompt.md`
- `captures/openclaw/2026.4.8/prompt.md`
- `captures/openclaw/2026.5.3/prompt.md`
- `captures/openclaw/2026.6.11/prompt.md`

## 4) Safety：从价值宣示到操作约束

- 早期安全更多是原则声明（优先安全与人类监督、不要绕过保护）。
- 中期开始把安全压到具体动作：审批不得代执行、敏感命令必须原样展示、allow-once 不可跨命令复用。
- 后期（`2026.6.11`）新增“构建前先检查是否已有开源/插件可用”，这是把“最小必要执行”前置到需求分解阶段，属于安全与成本双约束。

证据：
- `captures/openclaw/2026.2.15/prompt.md`
- `captures/openclaw/2026.4.7/prompt.md`
- `captures/openclaw/2026.6.11/prompt.md`

## 5) Execution Bias：把“动手优先”写进系统提示

- `### Execution Bias` 首现于 `2026.4.7`，并在后续版本稳定保留。
- 核心意图是压制“空计划输出”：非最终回合要么推进工具执行，要么只问一个真正阻塞决策。
- 同时绑定“最终回答要有证据”（测试/构建/截图/检查/工具输出/可命名阻塞），这直接提高了交付可验证性，降低“语言完成、任务未完成”。

证据：
- `captures/openclaw/2026.4.7/prompt.md`
- `captures/openclaw/2026.4.23/prompt.md`
- `captures/openclaw/2026.6.11/prompt.md`

## 6) Skills：从技能调用到技能治理（Skill Workshop）

- 前期重点是“最多先读一个最相关技能”，属于执行层技能路由。
- 中期技能清单快速扩张（浏览器、任务流、调试等），并开始出现路径规范化（安装路径变量/插件路径）。
- `2026.6.1` 上线 `skill_workshop` 后，技能进入“提案治理”时代：create/update/revise + apply/reject/quarantine，明确“不能绕开工具直接改提案文件”。
- 这意味着技能不再只是 runtime 能力，而是可审计、可回滚、可审批的组织资产。

证据：
- `captures/openclaw/2026.4.23/prompt.md`
- `captures/openclaw/2026.5.3/prompt.md`
- `captures/openclaw/2026.6.1/prompt.md`
- `captures/openclaw/2026.6.11/prompt.md`

## 7) 多会话编排（Multi-session orchestration）：从“能通讯”到“能调度”

- 早期已有 `sessions_list/history/send/spawn`，但偏工具罗列。
- 中后期把“默认隔离 + 必要 fork + yield 等待 + on-demand 观测”串成闭环，形成稳定编排模式。
- `cron wake` 在 `2026.5.18+` 进一步补齐异步调度能力，支持更明确的 session/agent lane 目标，降低跨会话事件投递歧义。
- 结果是：主会话更像 orchestrator，子会话更像 worker，系统提示词已接近“分布式任务编排手册”。

证据：
- `captures/openclaw/2026.3.31/prompt.md`
- `captures/openclaw/2026.5.12/prompt.md`
- `captures/openclaw/2026.5.18/prompt.md`
- `captures/openclaw/2026.6.9/prompt.md`

---

## 演化方向判断（面向后续版本）

- 高概率继续加强“审批可解释性 + 命令可核验性”，尤其是高权限命令展示与批准链路。
- `memory_search` 可能继续细分语料与可见性策略（例如按会话域、时间窗、可信源分权重）。
- 子代理体系将继续朝“事件驱动 + 低轮询 + 高可观测”收敛，主会话会更像调度中心而不是唯一执行者。
- `skill_workshop` 体系大概率继续补齐提案质量门禁（lint/test/schema/owner/review）并与多会话协作绑定。

---

## 备注与局限

- 本文只分析系统提示词文本，不推断运行时实现是否 100% 对应提示承诺。
- 同日/相邻版本可能存在细粒度文案修订，文中聚焦“行为模式变化”而非全部措辞改动。
