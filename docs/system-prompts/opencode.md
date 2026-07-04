# opencode 系统提示词演进分析（1.4.0 → 1.17.13）

本文仅分析 `captures/opencode/*/prompt.md` 的文本演进，重点覆盖 `1.4.0` 到 `1.17.13`。
本区间共 79 个版本，按内容哈希可归并为 27 个文本变体（存在大量“同文多版本”发布）。

## 总体结论

opencode 在 `1.4.0` 到 `1.17.13` 的演进，不是“代理哲学重写”，而是“同一高压自治内核 + 工具协议与执行规约的反复打磨”：

- **内核长期稳定**：自治闭环、强制联网检索、todo 驱动执行、强验证、记忆文件约束几乎全程保留。
- **最大结构变化发生在 `1.15.2`**：提示词从“长篇流程范式 + 大量示例”明显压缩为“短规则清单”，文本体量出现断崖式下降。
- **技能系统经历一次“显化-收敛”**：先从“无可用 skills”到引入 `customize-opencode`，随后又把技能说明文本收短，但保留技能入口。
- **子代理/委托规则持续增强**：从基础 Task 用法，逐步加到并发、后台、避免重复劳动等工程调度约束。
- **后期（`1.17.x`）主要是格式与 schema 清理**：行为语义变化小，更多是文档与参数描述层面的轻量收敛。

---

## 1) 体量增长与收缩轨迹（Growth / Shrinkage）

### 阶段 A：早期扩写（1.4.0 → 1.4.12）

- `1.4.0`：829 行 / 43,744 字符（`captures/opencode/1.4.0/prompt.md`）
- `1.4.12`：886 行 / 47,013 字符（`captures/opencode/1.4.12/prompt.md`）
- 这一段主要新增在 Task/Skill 等工具说明层，而非核心自治段落。

### 阶段 B：高位平台与局部堆叠（1.4.12 → 1.15.1）

- `1.4.12` 到 `1.14.22` 长期维持同一文本主干（`captures/opencode/1.14.22/prompt.md`）。
- `1.14.49`、`1.14.51` 再次扩写，达到峰值：
  - `1.14.49`：908 行（`captures/opencode/1.14.49/prompt.md`）
  - `1.14.51` / `1.15.0` / `1.15.1`：909 行（`captures/opencode/1.14.51/prompt.md`、`captures/opencode/1.15.1/prompt.md`）

### 阶段 C：结构性压缩（1.15.2）

- `1.15.2` 直接降到 690 行 / 35,358 字符（`captures/opencode/1.15.2/prompt.md`）。
- 相比 `1.15.1`（909 行），单次减少约 219 行，属于最显著“瘦身点”。
- 主要压缩对象：Git/PR 超长操作细则、TodoWrite 大量教学示例、Task 示例段落。

### 阶段 D：持续轻量化（1.16.0 → 1.17.13）

- `1.16.0`：683 行（`captures/opencode/1.16.0/prompt.md`）
- `1.17.0`：669 行（`captures/opencode/1.17.0/prompt.md`）
- `1.17.8`：651 行（`captures/opencode/1.17.8/prompt.md`）
- `1.17.10` 起：645 行（`captures/opencode/1.17.10/prompt.md`）
- `1.17.13`：645 行 / 32,746 字符（`captures/opencode/1.17.13/prompt.md`）

结论：从峰值到末期，提示词总行数约收缩 29%，但核心执行哲学未发生同等幅度变化，说明“删的是冗余表达，不是主策略”。

---

## 2) Autonomous Loop（自治循环）措辞演化

这一维度几乎是“超稳定内核”，`1.4.0` 到 `1.17.13` 持续保留同类强制语气：

- “keep going until ... completely resolved”
- “You MUST iterate ... until the problem is solved.”
- “Only terminate ... when ... all items have been checked off.”
- “NEVER end your turn ...”

可在以下版本直接对照：

- `captures/opencode/1.4.0/prompt.md`
- `captures/opencode/1.14.51/prompt.md`
- `captures/opencode/1.15.2/prompt.md`
- `captures/opencode/1.17.13/prompt.md`

观察点：

- **不是软性建议，而是硬约束**：终止条件被绑定到“问题解决 + todo 全勾选 + 已验证”。
- **行动一致性约束很强**：明确禁止“口头承诺下一步但不执行工具调用”。
- **自治定位稳定**：始终把代理定义为可自主完成任务，不鼓励中途把控制权交回用户。

---

## 3) Todo / Verification（任务清单与验证）演化

### 一致不变的主轴

在 `Workflow` 和顶部约束中，始终强调：

- 先拆计划，再执行；
- todo 必须可追踪；
- 每一步完成后继续推进；
- 测试与边界条件验证是完成定义的一部分。

代表路径：

- `captures/opencode/1.4.0/prompt.md`
- `captures/opencode/1.15.2/prompt.md`
- `captures/opencode/1.17.13/prompt.md`

### 关键变化：`todowrite` 从“教学化”改为“规约化”

- `1.4.0` ~ `1.14.51`：`## todowrite` 包含大量正反例与解释性文本（长篇示例驱动）。
  - 证据：`captures/opencode/1.4.0/prompt.md`、`captures/opencode/1.14.51/prompt.md`
- `1.15.2` 起：压缩为 `When to use / When NOT to use / States / Rules / Examples` 五段式短规则。
  - 证据：`captures/opencode/1.15.2/prompt.md`
- 新规则更强调“验收门槛”：
  - `completed` 只能在“required work + required verification”之后标记。
  - 保持 exactly one `in_progress`。
  - 被阻塞时维持 `in_progress` 并追加 blocker todo。

这意味着：后期版本减少了“教程口吻”，提高了“执行状态机”清晰度。

---

## 4) Skills（技能系统）演化

### 阶段变化

1. **无技能阶段**
   `1.4.0` 到 `1.14.34` 的 `## skill` 段长期出现 `No skills are currently available.`
   - 证据：`captures/opencode/1.4.0/prompt.md`、`captures/opencode/1.14.34/prompt.md`

2. **技能显化阶段（customize-opencode）**
   `1.14.49` 到 `1.16.0` 引入 `customize-opencode`，并在 `## skill` 中新增“何时加载/输出注入行为/Available Skills”说明。
   - 证据：`captures/opencode/1.14.49/prompt.md`、`captures/opencode/1.16.0/prompt.md`

3. **说明收敛阶段**
   `1.17.0` 后移除 `## skill` 段里的扩展说明和 `#### Available Skills` 小节，只保留基础 skill tool 说明与 schema。
   - 证据：`captures/opencode/1.17.0/prompt.md`、`captures/opencode/1.17.13/prompt.md`

结论：技能能力入口并未消失，但“技能解释文本的显式度”在后期下降，提示词趋于简洁。

---

## 5) Subagent / Delegation（子代理与委托）演化

### `1.4.0` → `1.4.1`：从“工具罗列”变“调度规范”

- `1.4.0` 的 `## task` 更像 agent 类型与 schema 展示。
- `1.4.1` 起新增完整使用法：何时用/何时不用、并发调用、结果回传、上下文隔离、验证期望等。
- 证据：`captures/opencode/1.4.0/prompt.md`、`captures/opencode/1.4.1/prompt.md`

### `1.14.51`：后台子代理机制显式出现

- 明确提到实验特性：可 `background=true` 异步子代理，并通过状态接口轮询或等待。
- 证据：`captures/opencode/1.14.51/prompt.md`

### `1.16.0`：避免重复劳动原则强化

- 新增“委托后不要自己重复同一工作；并行做非重叠任务或等待结果”的约束。
- 证据：`captures/opencode/1.16.0/prompt.md`

### `1.17.x`：机制稳定，主要格式微调

- 子代理核心规则在 `1.17.0` 到 `1.17.13` 基本维持。
- 证据：`captures/opencode/1.17.0/prompt.md`、`captures/opencode/1.17.13/prompt.md`

---

## 6) Memory（记忆）演化

`## Memory` 段在整个区间保持高度稳定，核心机制长期不变：

- 记忆文件位置固定为 `.github/instructions/memory.instruction.md`
- 空文件需创建，并要求固定 front matter（`applyTo: '**'`）
- 用户要求“记住信息”时可更新该文件

关键路径：

- `captures/opencode/1.4.0/prompt.md`
- `captures/opencode/1.15.2/prompt.md`
- `captures/opencode/1.17.13/prompt.md`

结论：记忆系统属于“稳定治理层”，不是本轮版本迭代的主要变更面。

---

## 7) Tool 与 Workflow 指令演化

### Workflow：骨架长期固定

`## Workflow` 长期保持 10 步主链：URL 抓取 → 问题理解 → 代码调查 → 网络研究 → 计划(todo) → 实施 → 调试 → 测试 → 迭代 → 反思验证。
代表版本：`captures/opencode/1.4.0/prompt.md`、`captures/opencode/1.15.2/prompt.md`、`captures/opencode/1.17.13/prompt.md`

这条主链几乎不改，说明 opencode 的“工程执行框架”在观察窗口内很早就定型。

### Git/GitHub 规则：`1.15.2` 大幅重写

- `1.14.51` 及以前：`Committing changes with git` + `Creating pull requests` 是高细节、长流程版本。
- `1.15.2` 后：统一为 `Git and GitHub` 紧凑规则集，保留安全边界但减少样板步骤。
- 证据：`captures/opencode/1.14.51/prompt.md`、`captures/opencode/1.15.2/prompt.md`

这体现出从“脚本式操作教学”转向“守则式约束清单”。

### `1.17.x`：工具 schema 层面的清洗

- `1.17.8` 出现一批 JSON/schema 格式层修改（如描述字段标点与布局），行为语义变化较小。
- `1.17.10` 进一步删除部分 `bash` 工具说明中的“description 字段建议”文本。
- 证据：`captures/opencode/1.17.8/prompt.md`、`captures/opencode/1.17.10/prompt.md`、`captures/opencode/1.17.13/prompt.md`

---

## 8) 重点版本分段结论（1.4.0 ~ 1.17.13）

- **`1.4.0`**：已具备完整高压自治内核，但 Task/Skill 仍偏基础。
  证据：`captures/opencode/1.4.0/prompt.md`
- **`1.4.1`**：子代理（Task）调度规范显著增强。
  证据：`captures/opencode/1.4.1/prompt.md`
- **`1.4.12`**：Skill 工具说明补强。
  证据：`captures/opencode/1.4.12/prompt.md`
- **`1.14.49`**：引入 `customize-opencode`，技能系统显化。
  证据：`captures/opencode/1.14.49/prompt.md`
- **`1.14.51`**：文本峰值，Git/PR 与 Todo/Task 说明最重。
  证据：`captures/opencode/1.14.51/prompt.md`
- **`1.15.2`**：最关键压缩点，改为规约化表达。
  证据：`captures/opencode/1.15.2/prompt.md`
- **`1.16.0`**：强化委托后的去重执行约束。
  证据：`captures/opencode/1.16.0/prompt.md`
- **`1.17.0`**：Skill 扩展说明收缩。
  证据：`captures/opencode/1.17.0/prompt.md`
- **`1.17.8` ~ `1.17.13`**：以 schema/格式清理为主，行为语义稳定。
  证据：`captures/opencode/1.17.8/prompt.md`、`captures/opencode/1.17.10/prompt.md`、`captures/opencode/1.17.13/prompt.md`

---

## 结论（面向“系统提示词能力形态”）

在 `1.4.0` 到 `1.17.13` 期间，opencode 的系统提示词展示出一种典型轨迹：

1. **早定型**：自治循环、todo 驱动、强验证、联网研究、记忆机制在早期已成型。
2. **中期加挂能力**：子代理调度和 skills 显化增强“工程编排能力”。
3. **后期去冗余**：从长篇教程化提示收敛为短规约，减少文本噪音但保持执行强度。

因此，这段历史更像“执行系统工程化与可维护化”的优化过程，而非“代理目标函数的根本转向”。

## 版本路径索引（关键引用）

- `captures/opencode/1.4.0/prompt.md`
- `captures/opencode/1.4.1/prompt.md`
- `captures/opencode/1.4.12/prompt.md`
- `captures/opencode/1.14.22/prompt.md`
- `captures/opencode/1.14.34/prompt.md`
- `captures/opencode/1.14.49/prompt.md`
- `captures/opencode/1.14.51/prompt.md`
- `captures/opencode/1.15.1/prompt.md`
- `captures/opencode/1.15.2/prompt.md`
- `captures/opencode/1.16.0/prompt.md`
- `captures/opencode/1.17.0/prompt.md`
- `captures/opencode/1.17.8/prompt.md`
- `captures/opencode/1.17.10/prompt.md`
- `captures/opencode/1.17.13/prompt.md`
