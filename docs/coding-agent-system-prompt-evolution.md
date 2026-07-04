# Coding Agent System Prompt 变迁观察（2025-2026）

这份笔记只分析仓库里已经捕获到的 prompt 文本，目标是理解 coding agent 的 system prompt 如何演进。
核心依据是 `captures/<agent>/<version>/prompt.md`，并在 Claude Code 线上补充 `captures/claude-code/<version>/static-prompts.md`。
本文不讨论项目实现、抓取流程或部署细节。

## 1) 样本范围（用于本文对比）

- 深度主线：Claude Code、Codex、Pi
  - Claude Code：`captures/claude-code/1.0.0/prompt.md`、`2.0.0`、`2.1.153`、`2.1.154`、`2.1.198`
  - Codex：`captures/codex/0.80.0/prompt.md`、`0.99.0`、`0.115.0`、`0.133.0`、`0.142.5`
  - Pi：`captures/pi/0.74.0/prompt.md`、`0.80.3`
- 横向补充：opencode、openclaw、kimi-code、kimi、hermes、antigravity、mimo
  - 例如：`captures/opencode/1.4.0/prompt.md` 与 `1.17.13`，`captures/openclaw/2026.1.29/prompt.md` 与 `2026.6.11`，`captures/hermes/v2026.3.23/prompt.md` 与 `v2026.7.1` 等。

版本发布时间以对应 `meta.json` 的 `published_at` 为准（如 `captures/claude-code/1.0.0/meta.json`、`captures/codex/0.142.5/meta.json`）。

## 2) 年份/季度视角：从“助手说明书”到“执行协议”

## 2025：以任务执行指令为主，开始显式安全约束

- Claude Code `1.0.0`（2025-05）仍是典型 CLI 助手叙事：`"You are Claude Code, Anthropic's official CLI"`，核心是简洁回复、工具使用和基础安全拒绝（`captures/claude-code/1.0.0/prompt.md`）。
- 到 Claude Code `2.0.0`（2025-09），身份切到 `"Claude agent, built on Anthropic's Claude Agent SDK"`，语气从“单次问答”转向“持续任务执行”，并强化客观性、工具策略与任务管理（`captures/claude-code/2.0.0/prompt.md`）。

## 2026 Q1：安全/权限模型显式化，开始“平台化”

- Codex `0.80.0`（2026-01）把 `sandbox_mode`、`approval_policy`、`network_access` 写成明确协议，已经接近“执行环境契约”而不只是“写码建议”（`captures/codex/0.80.0/prompt.md`）。
- Codex `0.99.0`（2026-02）继续保留 sandbox 语义并引入更稳定的 skills/AGENTS 入口（`captures/codex/0.99.0/prompt.md`）。
- Kimi `1.0`（2026-01）与 Kimi Code `0.1.1`（2026-05）都强调 `AGENTS.md` 与 subagent，提示“项目局部规则 + 委派执行”开始成为通用范式（`captures/kimi/1.0/prompt.md`、`captures/kimi-code/0.1.1/prompt.md`）。

## 2026 Q2：多层工作流与多 agent 协作成为主流

- Claude Code `2.1.153/2.1.154`（2026-05）出现清晰分层：`Harness`、`Memory`、Plan/Worktree/Cron/Monitor 等，prompt 从“行为建议”升级为“操作系统式条款”（`captures/claude-code/2.1.153/prompt.md`、`2.1.154/prompt.md`）。
- Codex `0.115.0`（2026-03）引入显式 `commentary/final` 双通道沟通规范；`0.133.0`（2026-05）加入 `create_goal/get_goal/update_goal`、`tool_search`，进入“目标管理 + 工具发现”阶段（`captures/codex/0.115.0/prompt.md`、`0.133.0/prompt.md`）。
- OpenClaw、Hermes、MiMo 在 2026Q2 大量出现 `sessions_spawn`/`delegate_task`/cron/memory/skills 组合，说明“多会话编排”已不是单一产品特征（`captures/openclaw/2026.6.11/prompt.md`、`captures/hermes/v2026.7.1/prompt.md`、`captures/mimo/0.1.4/prompt.md`）。

## 2026 Q3（截至 7 月初）：prompt 进一步模块化、可运营化

- Claude Code `2.1.198`（2026-07）维持 Harness + Memory + workflow 结构，同时 `static-prompts.md` 显示大量可复用模块（如 autonomous loop、advisor、notification guidance），体现“静态组件 + 运行时拼装”趋势（`captures/claude-code/2.1.198/prompt.md`、`captures/claude-code/2.1.198/static-prompts.md`）。
- Codex `0.142.5`（2026-07）在已有规范上继续加深 goal/tool_search 语义与技能体系，提示 prompt 不再是单文本，而是“协议 + 工具面 +流程守则”复合体（`captures/codex/0.142.5/prompt.md`）。

## 3) 产品线深读

## 3.1 Claude Code：从 CLI 助手到 Harness 驱动的工程执行体

- 身份迁移明显：`1.0.0` 的 Claude Code CLI -> `2.x` 的 Agent SDK 身份（`captures/claude-code/1.0.0/prompt.md`、`2.0.0/prompt.md`）。
- `2.1.153` 开始出现大段 memory 规范：记忆分类、写入格式、失效校验、与 plan/tasks 的边界（`captures/claude-code/2.1.153/prompt.md`）。
- `2.1.154` 进一步把安全确认、PlanMode、Worktree、Cron/Monitor、Workflow 串成闭环，形成“执行前对齐 -> 执行 -> 验证/监控 -> 继续执行”的内生工作流（`captures/claude-code/2.1.154/prompt.md`）。
- `2.1.198` 延续该框架，同时静态 prompt 里可见 autonomous loop 与 advisor 等模板化能力，说明“prompt 工程”已产品化（`captures/claude-code/2.1.198/static-prompts.md`）。

## 3.2 Codex：从 sandbox 规则到目标管理与协作协议

- 早期（`0.80.0`）核心是 sandbox/approval 的边界定义，非常强调执行权限与升级时机（`captures/codex/0.80.0/prompt.md`）。
- 中期（`0.115.0`）引入 `commentary` 与 `final`，把“边做边汇报”和“最终交付”分离成制度化输出协议（`captures/codex/0.115.0/prompt.md`）。
- 后期（`0.133.0`、`0.142.5`）出现 goal 生命周期与 tool_search，意味着 agent 在系统层面开始管理“目标状态”与“工具发现”，不再只是被动调用固定工具（`captures/codex/0.133.0/prompt.md`、`0.142.5/prompt.md`）。

## 3.3 Pi：极简稳定路线（对照组）

- `0.74.0` 与 `0.80.3` prompt 几乎保持同构：四个核心工具（read/bash/edit/write）+ 少量操作指南（`captures/pi/0.74.0/prompt.md`、`0.80.3/prompt.md`）。
- 这条线证明：并非所有 agent 都在 system prompt 中持续“加制度”。Pi 更像“轻壳 + 可扩展工具”，把复杂性尽量外移。

## 4) 横向趋势证据（其他 agent）

- **高自治模板扩散**：opencode 与 mimo 都包含“持续工作直到完成”“强制 todo/验证”的高自治措辞，且文本高度相似（`captures/opencode/1.4.0/prompt.md`、`1.17.13/prompt.md`、`captures/mimo/0.1.1/prompt.md`）。
- **会话编排强化**：openclaw 从 `2026.1.29` 到 `2026.6.11`，subagent/session/approval 语义明显更完整，且强调 `sessions_yield` 等非轮询协作方式（`captures/openclaw/2026.1.29/prompt.md`、`2026.6.11/prompt.md`）。
- **记忆双轨化**：hermes 与 mimo 都把 memory 分层（用户偏好、项目事实、会话检索、技能沉淀），并限制“临时任务进度”进入长期记忆（`captures/hermes/v2026.3.23/prompt.md`、`v2026.7.1/prompt.md`、`captures/mimo/0.1.4/prompt.md`）。
- **AGENTS/skills 成为通用接口**：kimi、kimi-code、openclaw、codex 均把 `AGENTS.md` 与 `SKILL.md` 作为高频入口，表明“本地项目规则 + 可插拔能力包”已成主流（`captures/kimi/1.48.0/prompt.md`、`captures/kimi-code/0.22.1/prompt.md`、`captures/openclaw/2026.6.11/prompt.md`、`captures/codex/0.142.5/prompt.md`）。
- **反向例子**：antigravity 版本间保持较稳定的“大统一提示 + 丰富工具 schema”风格，变化更多在技能与工具细则层，而非叙事范式大改（`captures/antigravity/1.0.4/prompt.md`、`1.0.15/prompt.md`）。

## 5) 横向维度：复杂度到底加在了哪里

- **身份层**：`coding assistant` -> `agent in harness` -> `multi-agent orchestrator`。
- **工具层**：从文件编辑/命令执行，扩展到 plan/worktree/cron/monitor/workflow/goal/tool_search。
- **权限层**：sandbox 与 approval 从“补充提醒”变成“第一性约束”。
- **流程层**：先对齐（plan）-> 执行（tools/subagents）-> 验证（tests/monitor）-> 汇报（commentary/final）。
- **上下文层**：AGENTS + skills + memory + transcript/session_search 形成长期上下文基础设施。
- **运营层**：静态 prompt 组件化（如 Claude static prompts）使 prompt 可迭代、可复用、可分层治理。

## 6) 总结：system prompt 正在“操作系统化”

从这些样本看，coding agent 的 system prompt 已经从“告诉模型怎么回答”演化为“约束一个工程执行体如何在权限、工具、流程、记忆、多 agent 协作中稳定完成任务”。

如果用一句话概括：
早期 prompt 更像“代码助手说明书”，现在更像“受控的软件工程执行协议”。

## 附：阅读时的两个注意点

- 本文结论只基于仓库中已捕获文本；未捕获到的内部提示不应被当作事实外推。
- 某些版本的 prompt 可能由多段系统注入拼接而成（可从同版本 `prompt.md` 与 `static-prompts.md` 对照感知），因此“长度增加”不等于“单一主 prompt 膨胀”。
