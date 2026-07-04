# Antigravity CLI System Prompt 演进分析（1.0.4 → 1.0.15）

## 分析范围与方法

- 版本范围：`captures/antigravity/1.0.4/prompt.md` 到 `captures/antigravity/1.0.15/prompt.md`
- 关注维度：identity XML 区段、用户/Cursor 上下文、Web 应用开发规范、skills、subagent/transcript 处理、tools schema
- 说明：这里的“XML”指系统提示词采用的标签化结构（如 `<identity>...</identity>`），不是 XML 文件格式。

---

## 一、整体演进脉络（高层结论）

1. **主体骨架高度稳定**：`<identity>`、`<web_application_development>`、`<messaging>`、`<conversation_transcript>`、`<artifacts>`、`<slash_commands>`、`<guidelines>`、`<communication_style>`长期保留。
2. **主要变化集中在三块**：
   - 是否存在 `<skills>` 区段
   - `<user_information>` 中 workspace 描述在“两种模板”间切换
   - tools schema 的字段与约束细节持续迭代（尤其 `generate_image`、`view_file`、artifact metadata）
3. **后期（1.0.15）出现一次精修型收敛**：在 skills 里新增“必须使用提供的原始 skill 路径”约束，体现对工具调用一致性的强化。

---

## 二、Identity XML 区段演进

### 1) `<identity>`：几乎完全不变

从 `captures/antigravity/1.0.4/prompt.md` 到 `captures/antigravity/1.0.15/prompt.md`，核心身份叙述保持稳定：

- “You are Antigravity...”
- “pair programming with a USER...”
- 用户请求优先级、`<USER_REQUEST>` 包裹、附加 metadata 的处理方式

这说明 **角色定义在该区间基本冻结**，演进重点不在“你是谁”，而在“你如何被约束执行”。

### 2) 标签化结构（“XML 风格”）稳定性

主要标签在全区间稳定存在，变化是区段增删与区段内部文案微调，而非结构重构。
典型新增区段是 `<skills>`（并非全版本都有，见后文）。

---

## 三、User / Cursor 上下文：双模板交替

`<user_information>` 在两种模板间切换：

### 模板 A：有 active workspace 映射

出现于：

- `captures/antigravity/1.0.4/prompt.md`
- `captures/antigravity/1.0.7/prompt.md`
- `captures/antigravity/1.0.9/prompt.md`
- `captures/antigravity/1.0.10/prompt.md`
- `captures/antigravity/1.0.11/prompt.md`

特征：

- 明确 “The user has 1 active workspaces...”
- 给出映射行：`$PHISTORY_WORKSPACE -> $PHISTORY_WORKSPACE`

### 模板 B：无 active workspace，强调 scratch 创建

出现于：

- `captures/antigravity/1.0.5/prompt.md`
- `captures/antigravity/1.0.6/prompt.md`
- `captures/antigravity/1.0.8/prompt.md`
- `captures/antigravity/1.0.12/prompt.md`
- `captures/antigravity/1.0.13/prompt.md`
- `captures/antigravity/1.0.14/prompt.md`
- `captures/antigravity/1.0.15/prompt.md`

特征：

- 明确 “The user does not have any active workspace.”
- 要求新项目放到 `$PHISTORY_HOME/.gemini/antigravity-cli/scratch` 子目录，并建议用户把该目录设为 active workspace

### 结论

这不是“能力升降”变化，而是 **上下文注入策略的切换**：有时系统假定已有工作区，有时假定无工作区并引导落盘策略。
对代理行为的直接影响是：**项目落地路径与建议语义会发生变化**。

---

## 四、Web Application Development 约束：强稳定、高压美学

该段从 `1.0.4` 到 `1.0.15` 主体几乎不变（参考任一版本，如 `captures/antigravity/1.0.4/prompt.md` 与 `captures/antigravity/1.0.15/prompt.md`）：

- 技术栈偏好：HTML + JS + Vanilla CSS；Tailwind 需用户显式要求且先确认版本
- Web app 框架条件触发：仅用户明确要求复杂 web app 时才 Next.js/Vite
- `npx -y`、先 `--help`、`./` 初始化、非交互模式
- 本地运行优先 dev，不默认构建生产包
- UI 审美强约束：“WOW”“premium”“动态交互”“不要 placeholder”
- SEO 默认开启（title/meta/h1/semantic/unique IDs/performance）

这意味着该区段在本窗口内属于 **产品策略常量**，没有明显版本性漂移。

---

## 五、Skills 区段演进：从无到有，再到路径严格化

### 阶段 1：无 `<skills>`

- `captures/antigravity/1.0.4/prompt.md`
- `captures/antigravity/1.0.7/prompt.md`
- `captures/antigravity/1.0.9/prompt.md`

### 阶段 2：引入 `<skills>` 与强制读取 `SKILL.md`

- `captures/antigravity/1.0.5/prompt.md`
- `captures/antigravity/1.0.6/prompt.md`
- `captures/antigravity/1.0.8/prompt.md`
- `captures/antigravity/1.0.10/prompt.md`
- `captures/antigravity/1.0.11/prompt.md`
- `captures/antigravity/1.0.12/prompt.md`
- `captures/antigravity/1.0.13/prompt.md`
- `captures/antigravity/1.0.14/prompt.md`
- `captures/antigravity/1.0.15/prompt.md`

核心新增约束：

- “If a skill seems relevant... MUST read `SKILL.md` using `view_file`...”
- 默认可见 skill：`antigravity-guide`

### 阶段 3：1.0.15 的“路径精确性”补强

仅在 `captures/antigravity/1.0.15/prompt.md` 出现：

- “When calling `view_file` on these skill paths, always use the exact path provided...”

这是一种 **操作级 guardrail**，用于减少路径改写导致的读取偏差。

---

## 六、Subagent / Transcript 处理：知识面稳定，执行细节保守

### Transcript 机制（稳定）

`<conversation_transcript>` 在全部版本存在并保持稳定认知框架：

- transcript 存储位置
- `transcript.jsonl` vs `transcript_full.jsonl` 区分
- 何时读 transcript（追溯上下文、查看他 agent 行为等）
- 示例命令长期包含 `grep "invoke_subagent"`、`USER_INPUT` 检索、`head` 查看开头

涉及版本：`captures/antigravity/1.0.4/prompt.md` 至 `captures/antigravity/1.0.15/prompt.md`。

### Subagent（间接约束）

该区间未出现大规模“subagent 策略重写”；主要通过 transcript 示例与 skills 读取规则间接影响多代理协作方式。
因此可判断：**subagent 相关认知稳定，变化重点不在调度策略，而在输入规范与工具参数规范**。

---

## 七、Tools Schema 演进：本窗口内最显著的动态层

> 下述是“可观察到的版本分层”，说明 schema 在该段经历多次微调。

### 1) `generate_image`

- **较早形态（无 `AspectRatio`）**：`captures/antigravity/1.0.4/prompt.md`、`captures/antigravity/1.0.5/prompt.md`
- **中后期形态（含 `AspectRatio`）**：`captures/antigravity/1.0.6/prompt.md` 到 `captures/antigravity/1.0.15/prompt.md`（`1.0.7`无 skills 但该工具描述也处于旧分支）

趋势：从“仅生成参数”走向“可控构图比例”，更接近产品化图像工具。

### 2) `view_file`

- `1.0.4`/`1.0.5`：以行号切片为主，描述相对简洁
- 中后期（如 `1.0.9+`，含 `1.0.10`～`1.0.15`）：引入 `ContentOffset` 与字节截断续读语义

趋势：从“行范围查看”升级到“行+字节偏移”的双维阅读，适配大文件输出截断。

### 3) `write_to_file` 与 artifact metadata

- `1.0.4`：出现 `IsArtifact`、`ArtifactType` 等结构
- `1.0.5+`：转向 `UserFacing` / `RequestFeedback` / `Summary` 的 metadata 语义

趋势：从“类型标记”转向“用户可见性与交互反馈”导向，说明 artifact 管理模型迭代。

### 4) 编辑类工具 schema（`replace_file_content` / `multi_replace_file_content`）

全段存在，但细节提示逐步强化：

- 唯一性匹配约束更明确
- 单块 vs 多块编辑边界描述更严格
- lint 关联字段持续保留（如 `TargetLintErrorIds`）

整体方向：**减少歧义编辑，提高可重复执行性**。

---

## 八、哪些真正“变了”，哪些“没变”

### 明显变化（Evolution）

1. `<skills>` 的引入、回归与强化（1.0.15 路径精确化）
2. `<user_information>` 的 workspace 模板在两种语义间切换
3. tools schema 逐步产品化（`AspectRatio`、`ContentOffset`、artifact metadata 改造）

### 基本稳定（Stable Core）

1. `<identity>` 核心角色定义
2. Web 开发策略与审美高压要求
3. transcript 双文件认知框架与使用场景
4. 整体标签化结构的主框架

---

## 九、版本快照（便于快速回查）

- **1.0.4**：无 skills；workspace 映射模板；旧版 tool schema（`write_to_file` 含 `IsArtifact`/`ArtifactType`）
  路径：`captures/antigravity/1.0.4/prompt.md`
- **1.0.5 / 1.0.6**：引入 skills；无 workspace 模板；schema 开始转向新 artifact metadata
  路径：`captures/antigravity/1.0.5/prompt.md`、`captures/antigravity/1.0.6/prompt.md`
- **1.0.7**：skills 消失；workspace 映射模板回归
  路径：`captures/antigravity/1.0.7/prompt.md`
- **1.0.8**：skills 再次出现；无 workspace 模板
  路径：`captures/antigravity/1.0.8/prompt.md`
- **1.0.9**：skills 再消失；workspace 映射模板；中期 schema 特征出现
  路径：`captures/antigravity/1.0.9/prompt.md`
- **1.0.10 / 1.0.11**：skills 出现；workspace 映射模板
  路径：`captures/antigravity/1.0.10/prompt.md`、`captures/antigravity/1.0.11/prompt.md`
- **1.0.12 / 1.0.13 / 1.0.14**：skills + 无 workspace 模板组合稳定
  路径：`captures/antigravity/1.0.12/prompt.md`、`captures/antigravity/1.0.13/prompt.md`、`captures/antigravity/1.0.14/prompt.md`
- **1.0.15**：在 skills 中新增“必须使用给定精确路径”约束
  路径：`captures/antigravity/1.0.15/prompt.md`

---

## 十、结论（面向系统提示词演进判断）

在 `1.0.4` 到 `1.0.15` 之间，Antigravity 的 system prompt 并未重写核心 agent 身份，而是围绕 **执行约束层** 持续微调：

- 用 skills 机制增强“可扩展能力调用”的规范性
- 用 user/workspace 模板切换适配不同会话上下文
- 用 tools schema 迭代提高工具调用的确定性与可控性

因此，这一阶段可定义为：**“核心人格稳定 + 操作协议快速演化”**。
