# MiMo Code 系统提示词演进分析（0.1.1 → 0.1.4）

本文仅分析 `captures/mimo/0.1.1/prompt.md`、`captures/mimo/0.1.2/prompt.md`、`captures/mimo/0.1.3/prompt.md`、`captures/mimo/0.1.4/prompt.md` 四个版本的系统提示词文本。

## 总体结论

在 0.1.1 到 0.1.4 这段很短的窗口里，MiMo Code 的核心代理人格几乎不变：
- 强自治（“必须持续执行直到问题完全解决”）
- 强循环（计划→执行→验证→再迭代）
- 强验证（反复测试、覆盖边界条件）
- 强工具依赖（要求真实调用工具而非只口头声明）

真正的变化不在“主策略”，而在“能力框架逐步外显”：从 0.1.1 的“无可用 skill”，升级到 0.1.2/0.1.3/0.1.4 的 `self-extend`，再到 0.1.4 引入 `compose` 工作流，显示出它向更工程化编排层靠拢。

## 基线人格：0.1.1 的高压自治框架

基线见 `captures/mimo/0.1.1/prompt.md`。这个版本已经具备完整“自主代理”模板：

1. **自主闭环被写成硬约束**
   - 反复强调 “You MUST iterate and keep going until the problem is solved.”
   - 明确禁止“未完成即交还控制”。

2. **流程模板固定为 10 步**
   - `## Workflow` 中按「理解问题→查代码→查资料→计划→改动→调试→测试→复盘」组织。
   - 这是典型的“问题求解工作流提示词化”。

3. **todo + 验证被制度化**
   - 要求把计划写成 markdown todo，并在每步完成后勾选。
   - 强调“每次勾选后必须继续下一步”，防止代理停在中间汇报态。
   - 强调边界测试与隐藏测试意识。

4. **工具调用真实性约束**
   - 明确约束“说了要调用工具就必须真的调用”，属于防幻觉的行为护栏。
   - 这与后续版本一致，几乎无松动。

5. **网络研究被设为强前置**
   - 强制 `webfetch` + Google 搜索 + 递归抓取链接。
   - 这使代理默认走“外部知识优先”路线，而不是仅依赖参数知识。

## 0.1.2：能力结构第一次外显（self-extend 出现）

对比 `captures/mimo/0.1.1/prompt.md` 与 `captures/mimo/0.1.2/prompt.md`，主行为逻辑基本不变，但出现一个关键增量：

- `No skills are currently available.`（0.1.1）
  变为
- `<available_skills> ... <name>self-extend</name> ... </available_skills>`（0.1.2）

这意味着：

1. **从“固定提示”到“可自扩展提示”**
   代理不再只是执行既定规则，还被允许通过 skill 自演化其能力边界（至少在提示层面已打开入口）。

2. **记忆-任务-子代理体系保持稳定**
   0.1.2 仍保留完整 `Memory system`、`task`、`actor`、`workflow` 等结构块，说明架构主线未变，只是把“扩展机制”接入。

## 0.1.3：延续 0.1.2，偏向稳定化而非功能跃迁

`captures/mimo/0.1.3/prompt.md` 与 0.1.2 在主干策略上高度一致：

- 仍是同一套高压自治指令。
- 仍保留 `self-extend`。
- 仍保留 todo/验证、memory、task/actor/workflow 三层编排。

可视为“0.1.2 范式的稳定迭代”，没有明显策略级转向。

## 0.1.4：引入 compose 工作流，编排层显著增强

`captures/mimo/0.1.4/prompt.md` 的主要新增点在 workflow 内建能力：

- 出现 `compose: Autonomous compose pipeline — ...`（同文件 workflow 内建列表）

这条新增很关键，因为它把先前分散在提示里的最佳实践（brainstorm、design、parallel、TDD、verify、review、report、merge）打包成可调用工作流，意味着：

1. **从“行为规范”升级为“流程产品化”**
   以前是“你应该这样做”；现在是“你可以直接运行一个标准化流水线”。

2. **并行与隔离执行被显式产品化**
   `compose` 描述里出现 worktree、并行任务、验证和合并，显示其目标不只是单回合问答，而是工程任务编排。

3. **与短窗口前版本形成最清晰差异**
   0.1.1~0.1.3 的变化主要在“可扩展能力入口”；0.1.4 则在“可执行工作流层”上进一步前移。

## 与 opencode 风格的可见关系

仅基于上述四个 MiMo 版本与文本可见模式，可观察到明显“opencode-style”倾向（此处只谈风格关系，不推断代码实现来源）：

1. **工具中心而非纯对话中心**
   大段工具协议与调用纪律（`actor`/`task`/`workflow`/`bash` 等）占据系统提示主体，这类“工具契约优先”是典型工程代理风格。

2. **分层控制结构明显**
   - 任务层：`task`（状态机、生命周期）
   - 子代理层：`actor`（run/spawn/status/wait）
   - 编排层：`workflow`（phase、parallel、pipeline）
   这是一种“可编排代理系统”的文本形态，不是单一 ReAct 模板。

3. **长程自治 + checkpoint/memory 治理**
   提示中反复强调 checkpoint writer、session/project/global memory 与任务进度分离，体现“可恢复、可追踪”的长程执行设计。

4. **0.1.4 的 compose 与工程流水线化**
   `compose` 将设计、实现、验证、评审、合并串成完整链路，这与 opencode 生态常见的“开发流程产品化”风格高度一致。

## 关键能力维度横向对照（0.1.1~0.1.4）

### 1) Autonomous loop（自治循环）
- 四个版本都极强，几乎无弱化。
- 从 0.1.1 开始就把“完成前不得结束”写成刚性约束。
- 0.1.4 通过 `compose` 让循环从“约束”变成“可执行流水线”。

### 2) Todo / Verification（任务清单与验证）
- 四个版本都要求 markdown todo 与逐步勾选。
- 四个版本都强调多轮测试、边界条件与隐藏测试意识。
- 在短窗口内属“稳定核心”，没有策略松动。

### 3) Memory（记忆体系）
- 四个版本都维持 project/session/global 记忆分层与 checkpoint writer 的治理边界。
- 这部分文本体量大且结构化，说明其在系统设计中权重很高。
- 版本间变化主要体现在周边工具 schema 细节，不在核心治理思想。

### 4) Skills（技能系统）
- 0.1.1：无可用 skill（`No skills are currently available.`）
- 0.1.2/0.1.3/0.1.4：引入 `self-extend`
- 窗口内最大“能力入口变化”在此。

### 5) Tools（工具协议）
- 四版均具备重型工具契约，且强调“必须真实执行工具调用”。
- 0.1.4 在 workflow 内建能力上更进一步（新增 `compose`）。

## 为什么“变化不大”本身也有意义

0.1.1 到 0.1.4 的跨度很短，提示词主骨架几乎不变，这通常意味着：

- 主策略已在 0.1.1 前后完成定型；
- 后续迭代集中在“编排能力补齐”而非“代理哲学改写”；
- 团队更关注执行稳定性与可扩展性，而不是频繁改变核心行为准则。

从结果看，MiMo 在这四版中的演进不是“换脑”，而是“在同一个脑上加工程化外设”。

## 版本路径索引（精确引用）

- `captures/mimo/0.1.1/prompt.md`
- `captures/mimo/0.1.2/prompt.md`
- `captures/mimo/0.1.3/prompt.md`
- `captures/mimo/0.1.4/prompt.md`
