# Kimi CLI System Prompt 演进分析（1.0 → 1.48.0）

## 分析范围与方法

- 版本范围：`captures/kimi/1.0/prompt.md` 到 `captures/kimi/1.48.0/prompt.md`
- 样本覆盖：`1.0`、`1.1`、`1.2`、`1.3`、`1.4`、`1.6`、`1.35.0`、`1.36.0`、`1.37.0`、`1.38.0`、`1.39.0`、`1.40.0`、`1.41.0`、`1.42.0`、`1.43.0`、`1.44.0`、`1.45.0`、`1.46.0`、`1.47.0`、`1.48.0`
- 聚焦维度：身份设定、Developer/System Prompt 结构、`AGENTS.md` 分层、工具与委派模型、后台任务与流程/压缩相关规则、与 Kimi Code 的必要对照
- 说明：本文只分析 Kimi CLI 提示词演进，不解释仓库实现细节。

---

## 一、总体结论（先看结论）

Kimi CLI 在该区间呈现出非常清晰的“五阶段演进”：

1. **`1.0-1.6`：轻量单代理时代**
   结构短、工具少、委派能力仅 `Task`，默认执行范式偏“可答可做”。
2. **`1.35.0-1.38.0`：执行优先重写 + Agent 化**
   从“可回答问题”明显转向“默认先动手”，并引入 `Agent`、`EnterPlanMode`、`ExitPlanMode`、后台任务三件套（`TaskList`/`TaskOutput`/`TaskStop`）。
3. **`1.39.0`：skills 作用域语义补齐**
   新增 scope 优先级（Project > User > Extra > Built-in），强化多来源技能冲突时的决策规则。
4. **`1.40.0-1.44.0`：交互语义精修（yolo/afk）**
   去掉固定“non-interactive”提醒，改为区分 yolo 与 afk 的批准/交互模型，计划流程更一致。
5. **`1.45.0-1.48.0`：内容基本冻结**
   仅技能路径中的 Python 小版本从 `python3.13` 变为 `python3.12`，策略层无实质变化。

一句话概括：**Kimi CLI 的主线不是“人格变化”，而是“执行协议工程化”：从单代理工具箱升级到带委派、计划门禁、后台任务、模式语义的多代理执行系统。**

---

## 二、身份与 Prompt 头部结构演进

## 1) 身份句几乎恒定，但任务重心改变

- 在早期与中后期，核心身份句都维持为：`You are Kimi Code CLI, an interactive general AI agent...`（如 `captures/kimi/1.0/prompt.md`、`captures/kimi/1.48.0/prompt.md`）。
- 真正变化在“primary goal”：
  - 早期（`1.0-1.6`）强调“回答问题/完成任务”并重（`captures/kimi/1.0/prompt.md`）。
  - `1.35.0+` 明确“以软件工程任务为主、默认采取行动并做真实修改”（`captures/kimi/1.35.0/prompt.md`）。

这意味着同样的身份壳下，**策略重心从 conversational assistant 迁移为 action-first coding agent**。

## 2) 标题层级：始终是 `# Developer Prompt`

- 在整个分析窗口内，Kimi CLI 顶层都为 `# Developer Prompt`（如 `captures/kimi/1.0/prompt.md` 与 `captures/kimi/1.48.0/prompt.md`）。
- 这一点与 Kimi Code（例如 `captures/kimi-code/0.22.1/prompt.md` 的 `# System Prompt`）形成分化：Kimi CLI 在该窗口仍使用“Developer Prompt 命名传统”。

---

## 三、分阶段详细分析

## 阶段 A：`1.0` ～ `1.6`（完全同构）

覆盖版本：

- `captures/kimi/1.0/prompt.md`
- `captures/kimi/1.1/prompt.md`
- `captures/kimi/1.2/prompt.md`
- `captures/kimi/1.3/prompt.md`
- `captures/kimi/1.4/prompt.md`
- `captures/kimi/1.6/prompt.md`

特征：

- 六个版本内容一致（无实质 diff）。
- 工具面以基础读写/搜索/shell 为主，委派能力是单一 `Task`。
- 有 `SetTodoList`，但没有“后台 shell 任务管理协议”。
- `AGENTS.md` 仅强调“项目级文件”与必要时查子目录，分层优先级表达较弱。
- 没有明确的计划模式工具（`EnterPlanMode`/`ExitPlanMode` 不存在）。

定位：**初代通用执行提示词**，有多工具能力，但协作与流程控制尚未工程化。

## 阶段 B：`1.35.0` ～ `1.38.0`（第一次大重写）

覆盖版本：

- `captures/kimi/1.35.0/prompt.md`
- `captures/kimi/1.36.0/prompt.md`
- `captures/kimi/1.37.0/prompt.md`
- `captures/kimi/1.38.0/prompt.md`

相对阶段 A 的关键跳变：

1. **执行优先范式确立**
   明确“涉及创建/修改/运行代码时必须用工具落地，不能只给文字方案”。

2. **委派模型升级：`Task` -> `Agent`**
   新 `Agent` 支持 `subagent_type`、`resume`、`run_in_background`、`timeout`，并区分 `coder`/`explore`/`plan`。

3. **计划门禁引入**
   增加 `EnterPlanMode` / `ExitPlanMode`，将“非 trivial 实现前先规划并批准”制度化。

4. **后台任务协议成型**
   新增 `TaskList` / `TaskOutput` / `TaskStop`，并将 `Shell` 增强为可 `run_in_background=true`。

5. **`AGENTS.md` 分层规则显式化**
   从“读取项目级 AGENTS.md”升级为“多层适用 + 深层优先 + 对话用户指令最高优先级”。

6. **系统提醒通道分级**
   把 `<system-reminder>` 定义为 authoritative directives，高于普通补充信息。

定位：**从“会做事”升级到“可编排执行”**，这是全窗口里最关键的制度性跃迁。

## 阶段 C：`1.39.0`（skills 作用域语义补齐）

覆盖版本：

- `captures/kimi/1.39.0/prompt.md`

主要变化（相对 `1.35.0-1.38.0`）：

- 在 Skills 区域新增 scope 分组与冲突优先级：`Project > User > Extra > Built-in`。
- 新增“当用户说 project/user-scope skill 时，需按 scope 语义消歧”。

影响：

- 这是**工具链治理层**的增强，不改变主执行范式，但提升多来源 skill 环境下的可预测性。

## 阶段 D：`1.40.0` ～ `1.44.0`（交互模式语义精修）

覆盖版本：

- `captures/kimi/1.40.0/prompt.md`
- `captures/kimi/1.41.0/prompt.md`
- `captures/kimi/1.42.0/prompt.md`
- `captures/kimi/1.43.0/prompt.md`
- `captures/kimi/1.44.0/prompt.md`

相对 `1.39.0` 的关键变化：

- 去掉了固定的“你正处于 non-interactive mode”系统提醒块。
- 在 `EnterPlanMode` / `ExitPlanMode` 文案中显式区分：
  - **yolo 模式**：绕过权限批准，但仍可互动；`ExitPlanMode` 仍向用户呈现计划。
  - **afk 模式**：非交互，`AskUserQuestion` 禁用，计划进出可自动批准。

影响：

- 这不是功能增删，而是**执行环境语义从静态假设改为状态化建模**，能减少“错误提问”或“错误等待批准”的流程抖动。

## 阶段 E：`1.45.0` ～ `1.48.0`（冻结期）

覆盖版本：

- `captures/kimi/1.45.0/prompt.md`
- `captures/kimi/1.46.0/prompt.md`
- `captures/kimi/1.47.0/prompt.md`
- `captures/kimi/1.48.0/prompt.md`

变化点：

- skills 路径中的 Python 版本从 `python3.13` 切换到 `python3.12`（如 `captures/kimi/1.44.0/prompt.md` 对比 `captures/kimi/1.45.0/prompt.md`）。

不变项：

- Agent/Plan/Background Task 全部机制保持不变。
- 执行优先、分层 AGENTS、系统提醒分级规则保持不变。

定位：**策略冻结 + 运行时环境细节更新**。

---

## 四、`AGENTS.md` 分层与治理策略演进

## 1) 早期（`1.0-1.6`）：项目级中心

- 早期强调“项目根 `AGENTS.md` 是主要参考”，并建议不足时查看子目录与 README（例如 `captures/kimi/1.0/prompt.md`）。
- 对“多层 AGENTS 冲突如何决策”未做强形式化定义。

## 2) 中后期（`1.35.0+`）：层级继承 + 深层优先 + 用户最高优先

- 明确 `AGENTS.md` 可出现在任意目录（含 `.kimi/`），并对其子树生效（例如 `captures/kimi/1.35.0/prompt.md`）。
- 明确“更深目录覆盖上层目录”。
- 明确“会话中的用户指令优先级最高”。

这一变化让 Kimi CLI 在复杂 mono-repo/多子模块场景下，**从“约定式遵守”走向“可计算优先级”**。

---

## 五、工具面与委派机制演进

## 1) 工具集合从“执行工具箱”到“执行平台”

早期（`1.0-1.6`）核心工具：

- `FetchURL`、`Glob`、`Grep`、`ReadFile`、`SetTodoList`、`Shell`、`StrReplaceFile`、`Task`、`WriteFile`

中后期（`1.35.0+`）关键新增/重构：

- 新增：`Agent`、`AskUserQuestion`、`EnterPlanMode`、`ExitPlanMode`、`TaskList`、`TaskOutput`、`TaskStop`
- 原 `Task`（子代理工具）被拆换为后台任务三件套，语义变为“管理 Shell 背景任务”。

## 2) Subagent/Delegation 从单型到分型

- 早期 `Task`：只有“起一个子代理做任务”的单通道模型（`captures/kimi/1.0/prompt.md`）。
- 中后期 `Agent`：显式 `coder` / `explore` / `plan` 分型，并支持 `resume` 与后台运行（`captures/kimi/1.35.0/prompt.md`）。

实质上，Kimi CLI 把“委派”从能力补充项提升为**标准工作流骨干**。

## 3) 背景任务协议与流程约束

- `Shell` 支持 `run_in_background`，同时引入“短描述必填、完成通知、默认不阻塞等待”的操作规范。
- `TaskList`/`TaskOutput`/`TaskStop` 形成闭环，且文案出现“context compaction 后用 TaskList 重新枚举任务”的恢复策略（见 `captures/kimi/1.35.0/prompt.md` 及后续版本）。

这说明 Kimi CLI 已显式考虑长时任务与上下文压缩后的状态恢复问题。

---

## 六、Compaction / Workflow 规则观察

在 Kimi CLI（本分析窗口）里：

- 没有像 Kimi Code 那样独立成章的“Context Management”大段。
- 但在后台任务工具文案中，已出现“在 context compaction 后重新枚举任务”的恢复指引。
- 配合 plan mode + agent delegation + background task，形成“可暂停/可恢复”的执行风格。

结论：**Kimi CLI 的 compaction 规则是“隐式工程化”而非“显式叙述化”**；它通过工具操作指南体现，而不是单独的系统章节。

---

## 七、与 Kimi Code 的必要对照（保持 Kimi CLI 主体）

仅做与 Kimi CLI 演进直接相关的对照：

1. **Prompt 命名层级不同**
   Kimi CLI 在 `1.0-1.48.0` 保持 `# Developer Prompt`（如 `captures/kimi/1.48.0/prompt.md`）；
   Kimi Code（例如 `captures/kimi-code/0.22.1/prompt.md`）已是 `# System Prompt`。

2. **Kimi Code 更“平台化”更前置**
   在 `captures/kimi-code/0.22.1/prompt.md` 中可见更重的上下文管理与工具平台叙事（如独立 Context Management、更丰富的 Agent 生态说明），而 Kimi CLI 对应能力主要在 `1.35.0+` 通过工具区逐步接入。

3. **Kimi CLI 仍保持更紧凑的工程执行提示词风格**
   它重点是“如何执行与委派”，而不是把完整平台治理说明全部显式展开。

---

## 八、版本快照索引（便于复查）

- **阶段 A（完全同构）**：`captures/kimi/1.0/prompt.md`、`captures/kimi/1.1/prompt.md`、`captures/kimi/1.2/prompt.md`、`captures/kimi/1.3/prompt.md`、`captures/kimi/1.4/prompt.md`、`captures/kimi/1.6/prompt.md`
- **阶段 B（第一次大重写）**：`captures/kimi/1.35.0/prompt.md`、`captures/kimi/1.36.0/prompt.md`、`captures/kimi/1.37.0/prompt.md`、`captures/kimi/1.38.0/prompt.md`
- **阶段 C（skills scope 补齐）**：`captures/kimi/1.39.0/prompt.md`
- **阶段 D（yolo/afk 语义精修）**：`captures/kimi/1.40.0/prompt.md`、`captures/kimi/1.41.0/prompt.md`、`captures/kimi/1.42.0/prompt.md`、`captures/kimi/1.43.0/prompt.md`、`captures/kimi/1.44.0/prompt.md`
- **阶段 E（策略冻结）**：`captures/kimi/1.45.0/prompt.md`、`captures/kimi/1.46.0/prompt.md`、`captures/kimi/1.47.0/prompt.md`、`captures/kimi/1.48.0/prompt.md`

---

## 九、最终判断

在 `1.0` 到 `1.48.0` 之间，Kimi CLI system/developer prompt 的核心演进方向是：

- **身份稳定，执行协议持续增强**
- **从“能做任务”升级为“可治理、可委派、可恢复的执行系统”**
- **与 Kimi Code 在形态上逐步靠拢，但仍保留更紧凑的 CLI 工程风格**

因此，这段历史最准确的标签是：**“执行系统化改造期（Execution Protocolization）”**。
