# Codex CLI System Prompt 演进分析（0.80.0 → 0.142.5）

## 分析范围与方法

- 范围限定为 `captures/codex`，从最早可用版本 `captures/codex/0.80.0/prompt.md` 到最新 `captures/codex/0.142.5/prompt.md`。
- 本文只分析 Codex CLI system prompt 的行为规范演进，不展开 phistory 工程实现。
- “逐步演进”采用里程碑分段：每段说明新增/重写的行为契约，以及对 agent 执行风格的影响。

---

## 一、阶段化演进总览

### 阶段 A：基础执行规范期（0.80.0）

代表版本：`captures/codex/0.80.0/prompt.md`

核心特征：
- 身份定义简洁：`You are Codex, based on GPT-5... in the Codex CLI`。
- 直接内嵌 sandbox/approval 教程：完整解释 `sandbox_mode`、`network_access`、`approval_policy` 语义与何时提权。
- 工具层仍是早期形态：以 `shell_command` 为主，配合 `apply_patch`、`update_plan`、MCP 读接口。
- 输出协议尚未明确“commentary/final 双通道”。

这一版像“单体系统提示词”：把人格、执行、审批、格式、工具都堆在同一层里。

### 阶段 B：系统/开发者分层初建（0.81.0～0.95.0）

代表版本：`captures/codex/0.81.0/prompt.md`、`captures/codex/0.94.0/prompt.md`

关键变化：
- 出现 `# Developer Prompt` 分层（例如 `0.81.0`）：权限与环境约束开始从主系统叙述中抽离。
- `# User Message` 内显式注入 AGENTS instructions 与环境上下文，提示词结构更“多层协议化”。
- 工具仍以 `shell_command` 为主（`0.94.0` 仍可见），但 `request_user_input` 开始出现，显示“计划态问询”能力萌芽。
- `apply_patch` 一直保留，且被明确成首选手工编辑机制。

这一阶段的本质是：**把“行为准则”与“运行时约束”拆层**，为后续快速扩展工具/模式做结构准备。

### 阶段 C：执行内核换挡（0.96.0～0.105.0）

代表版本：`captures/codex/0.96.0/prompt.md`、`captures/codex/0.99.0/prompt.md`、`captures/codex/0.105.0/prompt.md`

关键变化：
- `0.96.0` 是工具接口换挡起点：`exec_command` 进入主工具集，CLI 交互从 `shell_command` 迁移至 PTY 会话模型。
- `0.99.0` 开始出现成体系的人格层：`## Personality / Values / Interaction Style / Escalation`。
- 身份文本升级为“共享工作区协作体”：`You and the user share the same workspace...`（`0.99.0`）。
- 开发者提示中的权限说明收敛为“当前 policy”表达，而不是通用长教程。

这一阶段将 Codex 从“命令执行器”升级为“有稳定协作人格的工程 agent”。

### 阶段 D：协作协议显式化（0.106.0～0.114.0）

代表版本：`captures/codex/0.106.0/prompt.md`、`captures/codex/0.114.0/prompt.md`

关键变化：
- `0.106.0` 明确双通道协作协议：`commentary`（过程更新）与 `final`（收尾输出）。
- 同步引入强自治条款：`Autonomy and persistence`，禁止“只给方案不落地”。
- 中间状态汇报节奏具体化（例如 20s 频率等），把“进度可见性”写成硬约束。
- 仍强调 `apply_patch`、非交互 git、不可破坏性命令约束。

这是 Codex prompt 的一个关键拐点：不仅定义“做什么”，还定义“过程如何被用户感知”。

### 阶段 E：多代理与技能协议并轨（0.115.0～0.132.0）

代表版本：`captures/codex/0.115.0/prompt.md`、`captures/codex/0.123.0/prompt.md`、`captures/codex/0.130.0/prompt.md`

关键变化：
- `0.115.0` 起，工具集中出现 `spawn_agent`/`close_agent`（及相关代理管理语义），subagent 机制进入主线。
- `skills_instructions` 从用户消息区迁移/强化到开发者层（`0.115.0`），技能触发规则更硬，形成“技能优先执行协议”。
- `0.123.0` 强化 `General`：引入“先读代码再判断”“避免 noisy shell 串联”等工程执行姿态。
- `0.130.0` 前后开始把“前端指令”升级成 `Frontend guidance`，从审美口号转向细颗粒 UI 工程规则（信息密度、交互控件语义、版式约束等）。

这一阶段的主旋律是：**把单体 agent 扩展为“主代理 + 子代理 + 技能规则”的协作编排器**。

### 阶段 F：目标驱动与工具发现期（0.133.0～0.142.5）

代表版本：`captures/codex/0.133.0/prompt.md`、`captures/codex/0.142.0/prompt.md`、`captures/codex/0.142.5/prompt.md`

关键变化：
- `0.133.0` 引入 `create_goal/get_goal/update_goal`，将任务推进转为显式目标对象管理。
- 同期引入 `tool_search`：对“延迟暴露工具”进行检索，特别强调 MCP 工具发现应走 `tool_search`。
- 代理生态从“直接暴露 spawn_agent”转向“通过工具发现进入多代理能力池”（`Multi-agent tools`）。
- `0.142.x` 对请求用户输入、goal 状态机、exec 参数语义做了进一步精修（例如 `autoResolutionMs`、blocked 判定规则等）。
- `0.142.5` 的人格文案进一步去情绪化：强调务实、直接、少废话，并将“直到目标真正被处理”为总目标约束。

这阶段体现的是“任务操作系统化”：目标、工具发现、状态转换都被制度化。

---

## 二、专题演进（按你关心的能力面）

## 1) Identity（身份与角色定位）

- `0.80.0`：工具型身份（Codex + GPT-5 + CLI）。
- `0.99.0`：协作型身份（与用户共享工作区、共同达成目标）。
- `0.133.0` 以后：结果导向身份（直到目标“genuinely handled”才算完成）。
- `0.142.5`：人格约束趋于“专业但克制”，减少积极情绪措辞，强化工程语气一致性。

## 2) Sandbox / Approval（沙箱与审批）

- `0.80.0`：系统提示词内完整教学式说明（所有模式定义 + 升权场景）。
- `0.81.0` 起：迁移至 `# Developer Prompt` 的 `<permissions instructions>`。
- 中后期（如 `0.105.0`、`0.115.0`、`0.142.5`）：多数场景直接声明当前 policy（常见 `approval_policy=never`），从“讲原理”转为“给当前约束”。

趋势：从**通用制度说明**过渡到**运行时上下文注入**。

## 3) Developer Prompt Split（开发者提示词分层）

- `0.80.0` 基本无明确 split。
- `0.81.0` 出现 `# Developer Prompt`，并承载 permissions。
- `0.115.0` 后 `skills_instructions` 也稳定放入开发者层，形成“系统人格 + 开发者约束 + 用户上下文”的三层结构。

## 4) Shell / Exec Tool（命令执行栈）

- `0.80.0`～`0.95.0`：`shell_command` 主导。
- `0.96.0` 起：`exec_command` 成为主执行接口，逐步配套 `write_stdin` 会话续写。
- 新接口强调 PTY 连续会话、输出 token 预算、yield 时间与审批前缀规则，明显更贴近长任务执行。

## 5) `apply_patch` 约束强化

- 早期（`0.80.0`）已建议使用 `apply_patch`。
- 中期到后期（如 `0.123.0`、`0.133.0`、`0.142.5`）语义升级为更强制：手工编辑优先 `apply_patch`，反对 `cat` 等 shell 写文件技巧。
- 与“不要用 Python 读写文件”一起，形成可审计、可回放的编辑路径约束。

## 6) Commentary / Final 双通道

- 在 `0.106.0` 明确成制度：过程更新走 `commentary`，最终结果走 `final`。
- 后续版本持续细化更新节奏、用词风格、不得用开场套话等规范，说明 Codex 被期望为“可观测协作体”。

## 7) Autonomy（自治执行）

- 从 `0.106.0` 开始成为核心条款：默认应直接落地，不停留在方案层。
- 后续版本（`0.123.0`、`0.133.0`、`0.142.5`）不断补充“除非用户明确要计划/讨论，否则就执行”的默认策略。
- 与“不中断正在进行的 exec 会话”“尽量闭环验证”配套，形成 end-to-end 责任制。

## 8) Subagents（子代理）

- `0.115.0` 起，`spawn_agent`/`close_agent` 显式进入工具集。
- `0.133.0` 后结合 `tool_search`，多代理能力更像“延迟发现的能力池”，而非固定内置列表。
- 这意味着主代理不再仅是执行者，而是调度者。

## 9) Skills（技能体系）

- `0.81.0` 就有技能列表，但规则较轻。
- `0.115.0` 后技能协议大幅强化：触发条件、读取流程、路径解析、渐进披露、失败回退都被严格化。
- 中后期技能包扩展明显（如 `openai-docs`、`imagegen`、`plugin-creator`），技能已是 prompt 执行框架的一等公民。

## 10) Frontend / Engineering Guidance

- 早期 `Frontend tasks` 偏风格口号（避免 AI slop、字体/色彩建议）。
- `0.123.0` 起叠加工程化倾向（React 模式建议、更细边界约束）。
- `0.130.0+` 转为 `Frontend guidance`，细则密度大幅上升，覆盖信息架构、控件语义、可用性、视觉一致性、3D 场景验证、文本溢出、配色单调风险等。
- 同期新增 `Engineering judgment`，强化“跟随仓库模式、按风险决定测试范围”的高级工程判断规范。

## 11) tool_search / goals（工具发现与目标系统）

- `0.133.0` 是关键节点：`create_goal/get_goal/update_goal` + `tool_search` 同时成型。
- Goal 让任务状态从“隐式对话上下文”变成“显式状态机”；
- Tool search 让能力获取从“预先注入”转为“按需检索”。
- 到 `0.142.5`，goal 的 blocked/complete 语义已相当严格，体现了流程治理思维。

---

## 三、关键里程碑表（简版）

- `0.80.0`：单体系统提示词；内嵌完整 sandbox/approval 教程；`shell_command` 时代。
- `0.81.0`：`# Developer Prompt` 分层出现。
- `0.96.0`：`exec_command` 执行栈切换开始。
- `0.99.0`：人格与协作身份显著增强。
- `0.106.0`：`commentary/final` 双通道 + Autonomy 条款进入主线。
- `0.115.0`：subagent 工具显式化，skills 规则强化并迁至开发者层。
- `0.123.0`：工程判断与输出规范重写增强。
- `0.130.0`：前端规则转向高密度工程化 guidance。
- `0.133.0`：goal 系统 + `tool_search` 引入，进入目标驱动编排期。
- `0.142.5`：当前成熟形态，强调务实人格、目标闭环、工具发现与状态治理。

---

## 四、最终综合判断

Codex CLI 的 system prompt 演进，不是简单“提示词变长”，而是从**单代理执行说明书**，演化为**具备流程治理能力的协作操作系统**。其核心轨迹可概括为四条：
1) 结构分层（system/developer/user）持续清晰化；
2) 执行协议化（commentary/final、autonomy、非交互约束）持续强化；
3) 能力编排化（subagents、skills、tool_search）持续扩大；
4) 目标状态化（goal create/get/update）持续制度化。

如果把 `0.80.0` 看作“会做事的工具代理”，那么 `0.142.5` 已经是“可协作、可调度、可治理、可持续闭环”的工程代理框架。
