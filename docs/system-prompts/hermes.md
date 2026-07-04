# Hermes Agent 系统提示词演进分析（v2026.3.23 → v2026.7.1）

本文仅分析以下 Hermes 捕获版本的 `prompt.md`：

- `captures/hermes/v2026.3.23/prompt.md`
- `captures/hermes/v2026.3.28/prompt.md`
- `captures/hermes/v2026.3.30/prompt.md`
- `captures/hermes/v2026.4.3/prompt.md`
- `captures/hermes/v2026.4.8/prompt.md`
- `captures/hermes/v2026.4.13/prompt.md`
- `captures/hermes/v2026.4.16/prompt.md`
- `captures/hermes/v2026.4.23/prompt.md`
- `captures/hermes/v2026.4.30/prompt.md`
- `captures/hermes/v2026.5.7/prompt.md`
- `captures/hermes/v2026.5.16/prompt.md`
- `captures/hermes/v2026.5.28/prompt.md`
- `captures/hermes/v2026.5.29/prompt.md`
- `captures/hermes/v2026.5.29.2/prompt.md`
- `captures/hermes/v2026.6.5/prompt.md`
- `captures/hermes/v2026.6.19/prompt.md`
- `captures/hermes/v2026.7.1/prompt.md`

## 总体结论

Hermes 在这个窗口期的变化可以概括为三段：

1. **人格优先期（v2026.3.23）**：系统提示词先定义“你是谁、如何说话”，再谈工具。
2. **功能代理定型期（v2026.3.28 起）**：快速切换为“有用、直接、可执行”的工程代理身份。
3. **执行可靠性强化期（v2026.4.30 → v2026.7.1）**：围绕反伪造、并行调用、中途改道（mid-turn steering）、记忆治理与工具 schema 持续加硬约束。

换句话说：Hermes 不是在“语气微调”，而是在把代理从“有个性”逐步压成“可验证、可调度、可并行、可持续运行”的生产型执行体。

## 1) 从人格化开场到功能型身份：一次明确转向

### v2026.3.23：人格-first 的完整形态

`captures/hermes/v2026.3.23/prompt.md` 的开头是强人格化建模：

- “You are Hermes... learn from experience... remember across sessions...”
- 大段 voice/style 规则（反套话、反谄媚、句式节奏、符号偏好、示例对话）
- 先定义“说话方式和人格一致性”，再进入工具协议

这是典型的“角色塑形优先于任务执行”的系统提示结构。

### v2026.3.28 起：快速切为功能代理身份

从 `captures/hermes/v2026.3.28/prompt.md`（并延续到 `v2026.7.1`），开场改为：

- “You are Hermes Agent... helpful, knowledgeable, and direct”
- 明确任务面向：回答问题、改代码、分析、创作、执行工具动作
- 明确行为目标：**targeted and efficient**、必要时承认不确定性

这标志着 Hermes 从“人格驱动助手”转为“任务驱动代理”。
`v2026.3.23` 与 `v2026.3.28` 之间是本区间最大一次身份跃迁。

## 2) 反伪造（anti-fabrication）从软约束到硬约束

### 早期：承认不确定性，但仍偏风格层

- `captures/hermes/v2026.3.23/prompt.md`：强调 “Say so when you don't know”
- `captures/hermes/v2026.3.28/prompt.md`：强调 “admit uncertainty when appropriate”

这时更多是“诚实表达”层面的约束。

### 中后期：转向“可验证产物”与“禁止伪造输出”

关键升级出现在：

- `captures/hermes/v2026.4.30/prompt.md`：首次显式写入
  **“Subagent summaries are SELF-REPORTS, not verified facts.”**
  并要求对外部副作用进行二次验证（URL/ID/路径/HTTP 状态）。
- `captures/hermes/v2026.6.5/prompt.md`（延续到 `v2026.7.1`）：新增 `## Finishing the job`，明确
  **“deliverable is a working artifact backed by real tool output”**，以及
  **“NEVER substitute plausible-looking fabricated output”**。

这意味着 Hermes 的“反幻觉”不再只是语言诚实，而是升级为**执行证据制度**：
不能产出，就报告阻塞；不能验证，就不能宣称成功。

## 3) 记忆体系：始终高权重，并逐步治理化

### 一致的主线（全窗口）

从 `captures/hermes/v2026.3.28/prompt.md` 到 `captures/hermes/v2026.7.1/prompt.md`，都持续强调：

- 跨会话持久记忆（memory 工具）
- 优先记录“减少未来用户纠偏”的稳定事实
- 不写临时任务进度（转去 session_search / skill）

### 规则收紧（v2026.5.16 起）

`captures/hermes/v2026.5.16/prompt.md` 新增非常具体的禁止项：

- 不记录 PR 号、Issue 号、commit SHA、阶段完成日志等“7 天内就过期”的事实
- 要把 memory 写成“陈述事实”，不要写成“对自己的命令”

这把 memory 从“能记就记”推向“生命周期治理”。

### schema 升级（v2026.6.19 起）

`captures/hermes/v2026.6.19/prompt.md`、`captures/hermes/v2026.7.1/prompt.md` 的 `memory` schema 新增 `operations` 批量原子更新语义：

- 允许一次调用内 add/replace/remove 组合
- 以“最终字符预算”判定，支持先瘦身再新增

这属于从“单条写入接口”向“事务式记忆维护接口”的演进。

## 4) 并行能力：从“子代理并行”到“通用并行工具调用”显式化

### 早期已有并行子代理，但偏局部能力

- `captures/hermes/v2026.3.23/prompt.md` 已有 `delegate_task` 的 batch 并行语义（tasks 并发）。

### 参数与并发治理逐步落地

- `captures/hermes/v2026.4.13/prompt.md`：并行上限开始显式绑定 `delegation.max_concurrent_children`
- `captures/hermes/v2026.5.16/prompt.md`：明确“当前用户最多并发 3 个子任务，且默认禁止嵌套委派”

### v2026.6.19：并行从“某个工具能力”升级为“全局执行准则”

`captures/hermes/v2026.6.19/prompt.md` 与 `captures/hermes/v2026.7.1/prompt.md` 新增 `## Parallel tool calls`：

- 独立信息请求应在同一轮批量发起
- 仅在存在真实依赖时才串行

这是一条非常关键的范式升级：
Hermes 把并行从“可以做”变成“默认应该做（如果独立）”。

## 5) Mid-turn steering：把“中途改道”正式制度化

`captures/hermes/v2026.6.19/prompt.md` 首次出现 `### Mid-turn user steering`（并延续到 `v2026.7.1`）：

- 定义了严格的 out-of-band 标记格式
- 明确标记内文本是“真实用户指令”，不是工具输出
- 同时强调只信任该精确标记，拒绝 lookalike 注入

这同时解决两个问题：

1. **可控中断与改道**：长任务过程中用户可即时改目标。
2. **注入边界更清晰**：把“合法中途指令”和“伪造指令”分离。

## 6) 工具 schema 与工具面变化：从频繁收放到后台化委派

## 6.1 工具集合层面的“收缩-回补-扩展”

- `v2026.4.8`：从 30 降到 28，移除 `browser_close`、`mixture_of_agents`
- `v2026.4.30`：进一步收缩到 18，整组 browser 工具暂时消失（仅保留核心编排/文件/终端能力）
- `v2026.5.16`：browser 工具组回补，恢复到 28
- `v2026.5.29.2`：新增 `image_generate`（到 29）

对应路径：
`captures/hermes/v2026.4.8/prompt.md`、`captures/hermes/v2026.4.30/prompt.md`、`captures/hermes/v2026.5.16/prompt.md`、`captures/hermes/v2026.5.29.2/prompt.md`。

## 6.2 delegate_task：从同步子任务到“默认后台”

关键变化线：

- `v2026.5.16`：强调同步生命周期风险（父会话中断会取消子任务）
- `v2026.6.19`：schema 中出现 `background`
- `v2026.7.1`：文案明确 **“BOTH MODES RUN IN THE BACKGROUND”**，`background` 参数被标为 deprecated/ignored

这说明 Hermes 在委派执行模型上从“同步子流程”转向“异步后台子代理”。

对应路径：
`captures/hermes/v2026.5.16/prompt.md`、`captures/hermes/v2026.6.19/prompt.md`、`captures/hermes/v2026.7.1/prompt.md`。

## 6.3 cronjob / image_generate / memory 的 schema 扩展

- `cronjob`：持续增加调度上下文能力（如 `workdir`、后续 `attach_to_session`）
  见 `captures/hermes/v2026.4.30/prompt.md`、`captures/hermes/v2026.7.1/prompt.md`
- `image_generate`：从基础生成扩展到 image-to-image + `reference_image_urls`
  见 `captures/hermes/v2026.5.29.2/prompt.md`、`captures/hermes/v2026.7.1/prompt.md`
- `memory`：加入 `operations` 批处理
  见 `captures/hermes/v2026.6.19/prompt.md`

整体方向很一致：**schema 越来越“编排化、可恢复、可并发、可验证”。**

## 7) 分期总结（按你关心的主题）

### 人格优先 era

- 高峰且几乎独占于 `captures/hermes/v2026.3.23/prompt.md`
- 之后迅速退居次要，主线转向任务执行

### pivot 到功能 agent identity

- 发生于 `captures/hermes/v2026.3.28/prompt.md`，并稳定延续到 `v2026.7.1`

### anti-fabrication

- 软约束（承认不确定）在早期就有
- 硬约束（不得伪造、必须可验证）在 `v2026.4.30` 与 `v2026.6.5+` 形成闭环

### memory

- 始终是核心系统能力
- 在 `v2026.5.16` 进入“保鲜期治理”
- 在 `v2026.6.19` 进入“原子批处理治理”

### parallel tool calls

- 子代理并行早已有之
- 真正上升为全局执行原则在 `v2026.6.19`

### mid-turn steering

- 明确成文于 `v2026.6.19`，`v2026.7.1` 延续

### tool schema changes

- 4~7 月期间频繁演进，主轴是：
  **更强委派治理 + 更强任务持久化/可续接 + 更强输入输出可验证性**

## 结语

Hermes 在该区间的核心演进，不是“写得更像人”，而是“更像一个可以上线运行的代理系统”：
身份从人格化叙述收敛到功能定位；执行从“回答”收敛到“产物+证据”；控制从单轮对话扩展到并行、后台与中途改道；记忆从记录功能升级到治理功能。
