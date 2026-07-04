# Pi Coding Agent System Prompt 演化分析（0.74.0 → 0.80.3）

本文只分析 Pi coding agent 在 `captures/pi/0.74.0/prompt.md` 到 `captures/pi/0.80.3/prompt.md` 区间内的 system prompt 演化，不展开其他 agent。

## 一、结论先行：这是“极小变更、强稳定性”的提示词谱系

在 `0.74.0` 到 `0.80.3` 的 27 个版本中，Pi 的 system prompt 基本保持同一骨架。真正影响行为约束的变更只有两类：

- 文档路径解析规则新增（首次出现在 `captures/pi/0.75.4/prompt.md`）。
- `read` 工具图片格式支持从 `jpg/png/gif/webp` 扩展到额外支持 `bmp`（出现在 `captures/pi/0.80.3/prompt.md`）。

除此之外，主要是 `Current date` 的滚动更新（例如 `captures/pi/0.76.0/prompt.md`、`captures/pi/0.79.10/prompt.md`、`captures/pi/0.80.1/prompt.md`）。

这使 Pi 成为“对抗提示词膨胀（prompt bloat）”的典型反例：版本持续迭代，但核心指令几乎不扩张。

## 二、稳定不变的核心：身份、工具、编辑语义、最小化风格

### 1) 身份定位（Identity）几乎逐字稳定

从 `captures/pi/0.74.0/prompt.md` 到 `captures/pi/0.80.3/prompt.md`，开场身份描述保持一致：

- “expert coding assistant operating inside pi, a coding agent harness”
- 任务范围固定为：读文件、执行命令、编辑代码、写文件

这意味着 Pi 没有在版本推进中不断叠加新的角色设定（例如“审计员”“产品经理”“安全官”等复合 persona），而是长期维持单一职责定位。

### 2) 四个核心工具（read / bash / edit / write）长期稳定

`Available tools` 在整个区间内都保持四件套：

- `read`
- `bash`
- `edit`
- `write`

没有出现工具命名漂移、工具职责拆分、或在主提示词内塞入大量例外分支。对比很多逐步膨胀的系统提示词，这种稳定工具表本身就是“认知负载控制”策略：让模型始终在固定操作面上工作。

### 3) 编辑语义（edit semantics）是最稳定且最“工程化”的约束

Pi 在 `edit` 相关规则上非常严格，且跨版本基本不变（见 `captures/pi/0.74.0/prompt.md` 与 `captures/pi/0.80.3/prompt.md`）：

- `edits[].oldText` 必须精确匹配。
- 同一调用中的每个 edit 都基于“原始文件”匹配，不是增量匹配。
- 禁止 overlapping / nested edits。
- 相邻改动应合并，不要拆成多个冲突 edit。
- `oldText` 应尽量小但仍唯一，避免携带大段未变化文本。

这套规则非常“机械且可执行”，而不是泛泛而谈“请谨慎编辑”。它把模型行为约束到可验证的文本替换语义上，降低 hallucinated patch 与冲突编辑概率。

### 4) 极简提示词哲学：少策略口号，多可执行约束

Pi 提示词中长期保留的是“可操作规则”，而不是不断增长的策略段落。典型特征：

- 有明确工具边界（读/写/改/命令）。
- 有明确冲突处理（不重叠、合并近邻）。
- 有明确输出风格（简洁、清晰展示路径）。
- 没有大规模新增“价值观口号”或多层优先级树。

从系统工程角度看，这是以“接口契约 + 失败模式约束”替代“说明文堆积”。

## 三、真实发生的变化：小而关键

### 1) 0.75.4：补上 docs/examples 的路径解析歧义

`captures/pi/0.75.4/prompt.md` 相比 `captures/pi/0.74.0/prompt.md` 新增一条关键规则：

- 当读取 Pi docs/examples 时，`docs/...` 应解析到 Additional docs，`examples/...` 应解析到 Examples，而不是当前工作目录。

这条改动的意义在于：它不是加新能力，而是消除“路径上下文歧义”这一高频错误源。
也就是说，Pi 在演化中并未扩张系统 prompt 的主题范围，而是只修补真实执行中的定位错误点。

### 2) 0.80.3：`read` 图片支持加入 bmp

`captures/pi/0.80.3/prompt.md` 相比 `captures/pi/0.80.1/prompt.md`，`read` 工具从：

- `jpg, png, gif, webp`

扩展为：

- `jpg, png, gif, webp, bmp`

这是一个典型“能力面小增量”：保持原有工具与语义不变，只追加一种输入格式。
该变更没有牵引其它模块产生连锁膨胀（例如没有引入额外图像处理策略段落），体现出高内聚增量设计。

### 3) 其余版本基本只动日期

`0.76.0` 到 `0.80.2` 的多数版本差异都可归结为 `Current date` 更新。
这说明 Pi 在这一阶段并未反复重写治理规则，而是维持稳定执行协议。

## 四、按关注维度逐项盘点：什么没变，什么变了

### 身份（Identity）

- **稳定**：`captures/pi/0.74.0/prompt.md` 与 `captures/pi/0.80.3/prompt.md` 身份句式和职责边界保持一致。
- **变化**：无实质变化。

### 四大核心工具

- **稳定**：始终是 `read/bash/edit/write` 四工具主轴。
- **变化**：仅 `read` 的图片格式在 `captures/pi/0.80.3/prompt.md` 增加 `bmp`。

### 编辑语义（edit semantics）

- **稳定**：精确匹配、非重叠、原始文件基准匹配、近邻合并等规则持续存在。
- **变化**：未见语义级变化。

### 文档指导（docs guidance）

- **稳定**：都要求“仅在用户询问 Pi 相关主题时再读 Pi 文档”，并强调 follow cross-references。
- **变化**：`captures/pi/0.75.4/prompt.md` 新增 docs/examples 路径解析规则，修正潜在解析误差。

### read 工具图像支持

- **稳定**：一直支持图像输入并作为附件处理。
- **变化**：`captures/pi/0.80.3/prompt.md` 新增 `bmp`。

### 最小化提示词哲学（minimal prompt philosophy）

- **稳定**：以少量硬规则维持可执行行为，不追求多层叙事。
- **变化**：改动偏向“补漏洞/补格式”，而非“加篇幅/加新治理框架”。

## 五、Pi 作为“提示词膨胀反例”的启示

Pi 在这段历史中的表现说明：一个 coding harness 的 system prompt 可以长期保持“小而硬”：

1. **把增量留给工具 schema，不留给人格叙事**
   新需求优先体现在工具能力小扩展（如 `bmp`），而不是新增大量行为宣言。

2. **只在真实歧义点加规则**
   `0.75.4` 的路径解析规则是对已知错误模式的点修复，不是泛化堆叠。

3. **维持稳定接口，降低模型上下文漂移**
   长期稳定的四工具和 edit 契约，使模型在跨版本迁移时几乎无“重新学习成本”。

4. **最小 prompt 不等于能力弱**
   Pi 的策略是把复杂性下沉到工具定义与工程流程，而不是上浮到长提示词文本。

## 六、版本锚点（便于复核）

- 起点版本：`captures/pi/0.74.0/prompt.md`
- docs 路径规则新增：`captures/pi/0.75.4/prompt.md`
- 中后期代表版本（主要日期变化期）：`captures/pi/0.79.10/prompt.md`
- read 图像格式扩展（+bmp）：`captures/pi/0.80.3/prompt.md`

如果只看“行为约束层”的演化，这个区间可概括为：**一次路径歧义修复 + 一次图像格式扩展 + 长期结构稳定**。
