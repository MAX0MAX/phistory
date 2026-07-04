# Kimi Code 系统提示词演进分析（0.1.1 → 0.22.1）

本文仅分析 `captures/kimi-code` 下 0.1.1 到 0.22.1 的系统提示词快照，不讨论仓库实现细节。

## 分析范围与样本

- 覆盖版本：`captures/kimi-code/0.1.1/prompt.md` 至 `captures/kimi-code/0.22.1/prompt.md`（共 36 个版本目录）。
- 其中存在多个“文本稳定窗口”（相邻版本内容完全一致），所以真正的策略转折点集中在少数边界版本。

## 总体结论

Kimi Code 在这段区间的演进不是“频繁换核心人格”，而是持续做“治理与执行约束加固”：

- **前期（0.1.x~0.10.x）**：补齐定时任务与技能调用入口，强调工具驱动执行。
- **中期（0.11.x~0.14.x）**：把 subagent 扩展为可批量编排（`AgentSwarm`），并开始约束并行调用形态。
- **后期（0.15.x~0.22.1）**：显著强化 authority tiers、权限处理、context compaction 语义、工具 schema 的可执行边界。
- **0.20.1 与 0.22.1 是两次最大转折**：前者引入系统化“上下文管理 + 权限与 AGENTS 权威边界”，后者细化“拒绝后不可绕过、并行读取优先、VCS 元数据访问边界”等执行规则。

## 分阶段演进

## 1) 基线期：0.1.1 ~ 0.4.0

基线在 `captures/kimi-code/0.1.1/prompt.md`，并在 `0.2.0`、`0.3.0`、`0.4.0` 保持一致。

- 已有较完整工具协议与 coding/research 双主线规范。
- 已有 `## Skills`（技能列表概念），但还没有独立的 `## Skill` 工具 schema 约束。
- 权限与 authority 仍偏“常规说明”，尚未出现后期那种“拒绝不可绕过”的显式安全语义。

对应路径：
- `captures/kimi-code/0.1.1/prompt.md`
- `captures/kimi-code/0.2.0/prompt.md`
- `captures/kimi-code/0.3.0/prompt.md`
- `captures/kimi-code/0.4.0/prompt.md`

## 2) 能力注入期：0.5.0 ~ 0.10.1

关键变化从 `0.5.0` 开始，在 `0.7.0`、`0.8.0`、`0.10.0`/`0.10.1`逐步堆叠。

- **0.5.0 引入 Cron 工具族**：出现 `CronCreate`/`CronDelete`/`CronList` 相关规则，并显式提到 context compaction 后先重枚举任务。
  - 证据：`captures/kimi-code/0.5.0/prompt.md`
- **0.7.0 细化 cron 与 glob 语义**：例如 `nextFireAt` 时区表述、本地 offset 语义、glob 示例与结果上限说明。
  - 证据：`captures/kimi-code/0.7.0/prompt.md`
- **0.8.0 对后台任务管理补强**：把 `Agent(run_in_background=true)` 纳入等待/观察语义，TODO 使用要求更刚性。
  - 证据：`captures/kimi-code/0.8.0/prompt.md`
- **0.10.0 新增独立 `## Skill` 工具 schema**，并引入“若技能匹配请求则必须调用”的硬约束；同版出现 `update-config` 内建技能描述。
  - 证据：`captures/kimi-code/0.10.0/prompt.md`（`0.10.1` 与其一致：`captures/kimi-code/0.10.1/prompt.md`）

## 3) Subagent 编排期：0.11.0 ~ 0.14.3

- **0.11.0**：引入“subagent 固定 30 分钟超时，超时后优先 resume”规则，体现从“能调度”转向“可恢复调度”。
  - 证据：`captures/kimi-code/0.11.0/prompt.md`
- **0.12.0**：新增 `## AgentSwarm`，支持模板化批量子代理 + 既有 agent 恢复；并提供完整 JSON schema（`items`、`prompt_template`、`resume_agent_ids` 等）。
  - 证据：`captures/kimi-code/0.12.0/prompt.md`（`0.12.1`、`0.13.0`沿用）
- **0.13.1**：大幅加强编辑工作流纪律（Edit 必须先 Read、避免同文件连续 Edit 导致 `old_string` 失效、Write 不可用于增量改动）。
  - 证据：`captures/kimi-code/0.13.1/prompt.md`
- **0.14.1**：新增约束“若调用 `AgentSwarm`，该响应中不得并列其它工具调用”，这是典型的编排原子性约束。
  - 证据：`captures/kimi-code/0.14.1/prompt.md`（`0.14.2`、`0.14.3`沿用）

## 4) 治理硬化期：0.15.0 ~ 0.20.0

- **AGENTS.md 规则显著前移（0.15.0）**：从“背景说明式”改为明确适用范围、优先级与“改动相关约定需同步更新 AGENTS.md”的执行型表述。
  - 证据：`captures/kimi-code/0.15.0/prompt.md`（`0.16.0`、`0.17.x`、`0.18.x`、`0.19.x`、`0.20.0`总体延续）
- **技能生态轻量扩展（0.18.0）**：新增 `write-goal` 内建技能。
  - 证据：`captures/kimi-code/0.18.0/prompt.md`
- **工具 schema 微调（0.20.0）**：`Write` 从“父目录必须存在”转为“可自动创建父目录”，降低纯文件生成任务摩擦。
  - 证据：`captures/kimi-code/0.20.0/prompt.md`

## 5) 规则系统化期：0.20.1 ~ 0.22.1

### 0.20.1：大重构

`captures/kimi-code/0.20.1/prompt.md` 是全段最关键的重构版本之一：

- 新增 `## Context Management`，系统定义 compaction 发生方式、摘要可信边界、如何恢复瞬时状态。
- 把 AGENTS.md 明确降格为“project-supplied reference data”，强调其**不能覆盖**系统指令、工具 schema、权限规则。
- 强化风险动作确认机制：对 destructive 与外部共享状态动作要求更高确认纪律。
- 收紧 subagent 与后台任务策略：默认前台执行，明确反模式“后台启动后立刻等待”。
- 增加更严格的 hidden path / secrets 访问守则（尤其区分专用工具与 Bash 的安全边界）。

对应路径：
- `captures/kimi-code/0.20.1/prompt.md`
- `captures/kimi-code/0.20.2/prompt.md`（与 0.20.1 一致）

### 0.20.3：工具检索语义再收敛

- `Glob` 语义进一步明确为“文件优先输出”，加入 `include_ignored` 相关说明，补充大目录和忽略规则语义。
- 这是工具 schema 可预期性提升，而非代理人格重写。

证据路径：
- `captures/kimi-code/0.20.3/prompt.md`

### 0.21.0：compaction 心智模型更新

- 新增“上下文被压缩后默认继续推进，不要重做已完成工作；但摘要里的 done 需复核”的执行建议。

证据路径：
- `captures/kimi-code/0.21.0/prompt.md`
- `captures/kimi-code/0.21.1/prompt.md`（沿用）
- `captures/kimi-code/0.22.0/prompt.md`（沿用）

### 0.22.1：权限与并行执行规则精细化

- 新增“工具调用被拒绝后，不得原样重试，也不得换工具绕过”。
- 强调 read-only 调研场景下 `Read`/`Grep`/`Glob` 并行调用优先。
- 明确 `.git/**` 在 `Glob`/`Grep` 视角下的 VCS 元数据屏蔽语义。
- 对 subagent 类型约束描述更细：`coder` 是唯一可改文件的子代理类型；`AgentSwarm` 中 resume 与 item-spawn 的 `subagent_type` 适用边界被细化。
- 对多阶段任务新增“阶段切换时给用户简短进度提示”的流程规范。

证据路径：
- `captures/kimi-code/0.22.1/prompt.md`

## 专题轴深挖

## A. AGENTS.md 规则与 authority tiers

演进主线是“从依赖 AGENTS 指导”走向“明确 authority stack”：

- **0.15.0 起**，强调目录层级 AGENTS 作用域、深层优先、用户指令最高优先。
  - `captures/kimi-code/0.15.0/prompt.md`
- **0.20.1 起**，明确 AGENTS 只是项目参考数据，不能提升自身权限，也不能改写工具定义或系统规则；冲突时按更高层级指令处理。
  - `captures/kimi-code/0.20.1/prompt.md`
- **0.22.1** 继续沿此方向，把权限拒绝后的处理规则写成不可绕过约束，进一步把 authority 从“谁说了算”落到“失败后怎么做”。
  - `captures/kimi-code/0.22.1/prompt.md`

结论：Kimi Code 后期 authority tiers 从“静态优先级”升级为“带失败处理的执行优先级”。

## B. Subagents 与并行策略

- `0.11.0`：引入固定超时与 resume 偏好。
- `0.12.0`：引入 `AgentSwarm`（批量并行）。
- `0.14.1`：`AgentSwarm` 调用原子化（单响应唯一工具）。
- `0.20.1`：明确前台优先与“后台后立刻等待”反模式。
- `0.22.1`：对 `coder` 文件编辑能力、`resume_agent_ids` 与 `subagent_type` 的作用边界给出更细 schema 语义。

证据路径：
- `captures/kimi-code/0.11.0/prompt.md`
- `captures/kimi-code/0.12.0/prompt.md`
- `captures/kimi-code/0.14.1/prompt.md`
- `captures/kimi-code/0.20.1/prompt.md`
- `captures/kimi-code/0.22.1/prompt.md`

## C. Context compaction 心智模型

- 早期仅在个别工具说明里出现“compaction 后重枚举任务”的局部提示（如 cron、task 管理场景）。
  - `captures/kimi-code/0.5.0/prompt.md`、`captures/kimi-code/0.8.0/prompt.md`
- `0.20.1` 首次形成独立 `Context Management` 章节：区分“摘要保留结论”与“运行态需重建”。
  - `captures/kimi-code/0.20.1/prompt.md`
- `0.21.0` 增加“看到 compaction 摘要后继续推进，不必重启流程，但 done 要复核”。
  - `captures/kimi-code/0.21.0/prompt.md`
- `0.22.1` 对“摘要与保留原始用户消息并存”的叙述再细化，减少 resume/压缩后的歧义。
  - `captures/kimi-code/0.22.1/prompt.md`

## D. Permission handling 与安全边界

- `0.20.1` 是权限治理分水岭：强调高风险动作需单次确认、不可把一次许可视为长期许可；并细化 Bash 相对专用工具的安全风险。
  - `captures/kimi-code/0.20.1/prompt.md`
- `0.22.1` 增加拒绝处理铁律：拒绝/deny 后要改方案或沟通，不得“同调用重试”或“换通道绕过”。
  - `captures/kimi-code/0.22.1/prompt.md`

这说明权限系统从“操作前谨慎”升级到“被拒后行为约束”。

## E. Tool schema 与 coding workflow 的可执行化

- `0.10.0`：`Skill` 工具 schema 正式化。
- `0.12.0`：`AgentSwarm` schema 正式化。
- `0.13.1`：`Edit`/`Write` 使用边界严格化（先 Read、避免 stale old_string、Write 禁止增量改）。
- `0.20.0`：`Write` 支持自动建父目录。
- `0.20.3`：`Glob` 输出与 ignore 语义更明确。
- `0.22.1`：并行读操作建议、引用格式、VCS 元数据屏蔽等进一步落为工具级操作规范。

证据路径：
- `captures/kimi-code/0.10.0/prompt.md`
- `captures/kimi-code/0.12.0/prompt.md`
- `captures/kimi-code/0.13.1/prompt.md`
- `captures/kimi-code/0.20.0/prompt.md`
- `captures/kimi-code/0.20.3/prompt.md`
- `captures/kimi-code/0.22.1/prompt.md`

## F. Skills 与工作流变化

- 技能“列表能力”（`## Skills`）从最早版本就存在，但“调用协议型技能工具”（`## Skill` + JSON schema）在 `0.10.0` 才成型。
- `0.18.0` 增加 `write-goal`，显示技能从配置类扩展到目标设计类。
- 后续（特别是 `0.20.1`、`0.22.1`）更多是“技能调用纪律与参数解释”细化，而非大规模新增技能类型。

证据路径：
- `captures/kimi-code/0.1.1/prompt.md`
- `captures/kimi-code/0.10.0/prompt.md`
- `captures/kimi-code/0.18.0/prompt.md`
- `captures/kimi-code/0.20.1/prompt.md`
- `captures/kimi-code/0.22.1/prompt.md`

## 稳定窗口（内容完全一致的版本簇）

以下版本簇内部，`prompt.md` 文本一致（可视作“发布节奏快于策略迭代”）：

- `0.1.1` = `0.2.0` = `0.3.0` = `0.4.0`
- `0.5.0` = `0.6.0`
- `0.8.0` = `0.9.0`
- `0.10.0` = `0.10.1`
- `0.12.0` = `0.12.1` = `0.13.0`
- `0.13.1` = `0.14.0`
- `0.14.1` = `0.14.2` = `0.14.3`
- `0.15.0` = `0.16.0` = `0.17.0` = `0.17.1`
- `0.18.0` = `0.19.0` = `0.19.1` = `0.19.2`
- `0.20.1` = `0.20.2`
- `0.21.0` = `0.21.1` = `0.22.0`

## 结语

从 0.1.1 到 0.22.1，Kimi Code 的系统提示词主线很稳定：坚持工具执行与工程化协作。真正的演进重点是把“经验性规范”持续压实为“可执行、可拒绝、可恢复、可并行”的规则体系，尤其体现在 `0.20.1` 与 `0.22.1` 两次治理升级上。
