---
name: Subagent 目标拆解与隔离执行
overview: 将当前「单会话长上下文」改为 subagent 架构：主 agent 注入规划与分派等技能；所有 agent 具备操作技能的工具（创建/修改/删除技能）；技能为核心概念，技能组成参考 OpenClaw；每个小目标独立上下文、可验证结果，未达成时调用反思技能。
---

# Subagent 架构修改方案：以技能为核心 + 小目标隔离执行

## 当前架构简要

- **入口**：`AgentEngine.executeCommand(voiceCommand)` 一次语音指令对应一个 Session、**一条** `messageHistory`。
- **执行**：单轮循环（`while (step < maxRounds)`）：先发 system + 首条 user（任务 + 截图 + UI 树 + **一次性**注入的 skill 名称列表），之后每步根据模型回复追加 tool call / 截图 follow-up，历史持续累积。
- **规划**：仅靠 system 提示「先列出计划再执行」，计划是自然语言、混在首轮回复里，**没有结构化拆解**，也没有按「小目标」切分上下文。
- **技巧**：`SkillStore` 的 `getAllSkills()` 在首条 user 和每次 follow-up 里注入「技巧名称列表」；模型通过 `load_skills(package_name)` 按需加载。当前是**全任务共享同一条长对话**，存在上下文污染和 token 膨胀。

---

## 目标架构：统一 Subagent，以技能为核心

**核心约定**：**技能**是核心概念。主 agent 注入**规划与分派技能**；子目标 agent 注入**已保存技能列表**（按需 load_skills）。所有 agent 都具备**可操作其他技能的工具**（`create_skill` / `update_skill` / `delete_skill`）及使用说明，无需单独「元技能」概念——能操作其他技能只是技能的一种，与规划与分派、反思等平级。

```mermaid
flowchart TB
  A[用户指令] --> B[第一个 SubAgent 主 agent]
  B --> C[注入: 规划与分派技能 + 操作技能的工具]
  C --> D[主 agent 调用 submit_plan]
  D --> E[引擎解析小目标列表]
  E --> F1[SubAgent 1: 技能列表 + 操作技能的工具]
  E --> F2[SubAgent 2: 技能列表 + 操作技能的工具]
  E --> F3[SubAgent N: 技能列表 + 操作技能的工具]
  F1 --> G[仅设备状态传递]
  G --> F2
  F2 --> G2[仅设备状态]
  G2 --> F3
```

- **第一个 agent（主 agent）**：
  - 注入：**规划与分派技能**（如何拆解为可验证小目标、如何调用 `submit_plan`）+ 操作技能的工具及使用说明；可选注入已保存技能名称列表。
  - 工具：包含 `submit_plan` 以及 create_skill / update_skill / delete_skill。
- **后续 agent（SubGoal 1..N）**：
  - 注入：**已保存技能名称列表**（供 load_skills）+ 操作技能的工具及使用说明；不注入规划与分派技能。
  - **每个目标都需有可验证的结果**；**执行完成但目标未达成时调用反思技能**；目标间**无上下文污染**（仅通过重新截图传递设备状态）。

---

## 1. 操作其他技能的能力（不单独命名为元技能）

- **定义**：所有 agent 在工具集中具备 `create_skill`、`update_skill`、`delete_skill`（或与现有 `save_skill` 整合为「创建或更新」+ `delete_skill`），用于创建、修改、删除技能。在 system 或技能说明中有一段「何时创建/修改/删除技能」的指引即可，与其它技能说明同等对待，不单独冠以「元技能」。
- **实现方式**：引擎在构建任意 agent 的上下文时提供上述工具；prompt 中可包含一段描述何时创建技能（用户或任务需要新流程时）、如何修改/删除技能（纠错、过期经验移除等）的说明，作为普通技能内容即可。规划与分派是仅主 agent 注入的技能；操作技能的工具则所有 agent 都有。

---

## 1.1 主 Agent 专属：规划与分派技能

- **定义**：如何把用户任务拆解为**每个都有可验证结果**的小目标、以及如何调用 `submit_plan(subgoals)` 提交计划。强调：每个小目标必须能通过可观察结果判断是否达成。
- **加载时机**：仅**主 agent**（第一个 subagent）注入；子目标执行 agent 不注入。
- **实现方式**：在 `DefaultPrompts.kt` 中新增 `PROMPT_KEY_SKILL_PLAN_AND_DISPATCH`（或类似），在主 agent 的 system 或首条 user 中追加该片段；工具上主 agent 独有 `submit_plan`。

---

## 2. 第一个 Agent 的工具：submit_plan

- **职责**：主 agent（第一个 subagent）通过调用 `submit_plan` 提交小目标列表，引擎据此启动后续 subagent，**不再**让主 agent 继续跑工具循环（即主 agent 的职责止于「输出计划」）。
- **工具定义**（`ToolDefinitions.kt`）：例如 `submit_plan(subgoals: array of string)`，描述为「将当前任务拆解为若干**可验证**的小目标并提交，每个小目标应能通过操作后的可观察结果判断是否达成；引擎将按顺序为每个小目标启动独立执行」。
- **引擎行为**：当第一个 agent 在某一轮调用了 `submit_plan` 且参数合法时：
  - 解析出 `List<String>`；
  - 若为空或解析失败，可回退为单目标 `[用户指令]`；
  - 结束第一个 agent 的循环，进入「按小目标执行」阶段：对列表中每一项依次执行 SubGoalRunner（见下）。
- **主 agent 也是 subagent**：主 agent 与其它 agent 使用同一套「独立上下文」机制；主 agent 独有的是规划与分派技能 + `submit_plan` 工具。

---

## 2.5 技能组成（参考 OpenClaw）

参考 OpenClaw 技能架构与 Skill Development：技能为自包含单元，包含元数据与指令正文。建议本项目中技能的组成成分如下（与现有 `AppSkill` 可渐进对齐）：

| 组成成分 | 说明 | 本项目现状 / 扩展 |
|----------|------|-------------------|
| **name** | 技能标识，用于发现与引用 | 当前按 `packageName`（应用维度）聚合；可扩展为单技能 id |
| **description** | 简短描述，供 agent 判断**何时**使用该技能 | 当前无独立 description，tips 即内容；可增加「技能级」描述字段 |
| **trigger** | 触发条件：关键词、短语、正则或 always | 可选：用于是否加载此技能时匹配任务/小目标描述 |
| **tools / permissions** | 该技能所需工具或权限 | 当前为隐式；可扩展为技能声明所需工具以做权限或裁剪 |
| **正文（instructions）** | Markdown 或结构化步骤，注入给模型的具体操作指引 | 当前为 `AppSkill.tips`（字符串列表）；可扩展为单条「技能文档」或保留多条 tips |
| **version** | 版本，便于兼容与热更新 | 可选 |
| **config** | 用户可配置项 | 可选 |
| **depends** | 依赖其他技能（链式加载） | 可选 |

**与现有实现的对应**：当前 `SkillStore` 的 `AppSkill` 为 `packageName + appName + tips`，可视为「按应用聚合的多条 tips」；若引入 `create_skill` / `update_skill` / `delete_skill`，建议单条技能具备至少 **name**、**description**、**正文（instructions/tips）**，其余成分按需逐步加入。**能操作其他技能的技能**所创建、修改、删除的对象，即上述结构的技能。

---

## 3. 小目标执行器（SubGoalRunner）

- **职责**：在**隔离上下文**中执行**单个**小目标：注入 skill 列表、模型可选 load_skills、执行工具、直到调用 `complete_subgoal` 或达到该目标步数上限。每个小目标必须有**可验证的结果**（见下）。
- **可验证的结果**：
  - 在子目标 system 与技能说明中明确：每个小目标应能通过**可观察结果**判断是否达成（如界面是否进入某页、某元素是否出现、文案是否匹配等）。
  - `complete_subgoal` 除 `message` 外需带 **`success: boolean`**：模型在调用时根据当前截图/状态判断目标是否真正达成并传入；若步数用尽仍未调用 `complete_subgoal`，引擎视作**未达成**（success=false）。
- **执行完成但目标未达成时调用反思技能**：
  - 当 SubGoalRunner 结束且 **success=false**（或步数上限触达、未成功完成）时，引擎**自动触发反思**：对「本目标描述 + 本目标执行过程/结果摘要」调用**反思技能**（见第 3.1 节）。反思输出可用于写日志、可选 save_skill；不把反思对话历史带入下一个子目标。
- **上下文隔离**：每次调用 SubGoalRunner 时，使用**新的** message 列表，仅包含：1 条 system（操作技能的工具及使用说明 + 小目标规则）；1 条 user（当前小目标描述 + 截图 + UI 树 + 已保存技巧名称列表）。**不**把上一目标的 messageHistory 或中间结果拼进本目标对话。
- **工具集**：子目标内暴露 `complete_subgoal(message, success)`；其余工具与现有一致（tap、launch_app、save_skill、load_skills 等），去掉任务级 `complete` 和 `submit_plan`。可抽 `subGoalTools: JsonArray` 供 SubGoalRunner 使用。
- **步数**：每个小目标可设独立步数上限（如 `maxRoundsPerSubGoal`）；达到上限则视作该目标**未达成**结束，并触发反思。
- **实现位置**：建议在 `AgentEngine` 内新增 `suspend fun runSubGoal(...): SubGoalResult`，返回中需包含 `completed: Boolean`（即 success）；若 `completed == false`，由 orchestrator 调用反思流程（见 3.1）。

### 3.1 反思技能（目标未达成时）

- **触发条件**：子目标执行结束且**未达成**（`complete_subgoal(success=false)` 或步数用尽未调用 complete_subgoal）。
- **实现方式**：将「反思」视为一种**技能**，作为子目标失败时的固定流程：输入为当前子目标描述、执行结果摘要；一次独立的 LLM 调用，使用反思 prompt（分析为何未达成、哪些操作无效、下次可如何避免）；可选输出一条 save_skill 建议，由引擎代为写入 SkillStore。输出仅用于日志与可选 save_skill；**不**传入下一个子目标的上下文。
- **Prompt**：在 DefaultPrompts 中新增 `PROMPT_KEY_REFLECTION_ON_FAILURE`（或纳入技能配置），描述反思目的与输出格式（简短原因分析 + 可选的一条可沉淀技巧）。

---

## 4. 修改：executeCommand 主流程（Orchestrator）

1. 前置校验（API、ADB、Session 创建等）保持不变。
2. **运行第一个 subagent（主 agent）**：构建独立 message 列表：system（基础 + 规划与分派技能 + 操作技能的工具及使用说明）+ user（用户指令；可选带首屏截图）。工具集包含 `submit_plan` 以及操作技能的工具，不包含 `complete_subgoal`。若模型调用 `submit_plan(subgoals)`，解析出 `List<String>`，结束主 agent 循环；若从未调用则回退为 `subGoals = listOf(voiceCommand)`。
3. 可选：在 session.debugEntries 或 UI 中记录「本任务拆解为 N 个小目标」。
4. **循环执行每个小目标**：对每个 subGoal，进入前重新截图，调用 `runSubGoal(...)`；若 `completed == false`，在进入下一目标前调用反思技能（见 3.1），再继续；不把结果或反思内容作为下一目标的模型输入。
5. **汇总与结束**：所有小目标跑完后，生成最终结果文案，执行与当前一致的「任务结束」逻辑。可选：任务级反思 + save_skill。

---

## 5. Prompt 与工具定义改动

- **DefaultPrompts.kt**：规划与分派技能（仅主 agent）`PROMPT_KEY_SKILL_PLAN_AND_DISPATCH`；第一个 agent 的 system = 基础规则 + 规划与分派技能 + 操作技能的工具及使用说明；子目标 system `PROMPT_KEY_SUBGOAL_SYSTEM` / `SUBGOAL_SYSTEM_PROMPT`；反思 `PROMPT_KEY_REFLECTION_ON_FAILURE`。
- **ToolDefinitions.kt**：所有 agent 具备操作技能的工具 `create_skill`、`update_skill`、`delete_skill`（或与 save_skill 整合）；主 agent 专用 `submit_plan(subgoals)`；子目标专用 `complete_subgoal(message, success)`，SUBGOAL_TOOLS 保留操作技能的工具与 load_skills/save_skill。
- **PromptManager**：注册新 key，保证 getPrompt 可读到规划与分派技能、SUBGOAL_SYSTEM 与反思 prompt。

---

## 6. 数据与状态

- **SubGoalResult**：例如 `data class SubGoalResult(val goalIndex: Int, val goalText: String, val message: String, val completed: Boolean, val stepsUsed: Int)`；未达成时引擎据此触发反思并写入日志。
- **Session**：仍是一个用户任务一个 Session；session.messageHistory 可仅保留规划结果 + 各小目标摘要的占位或为空，最终结果写入 session.result。
- **SkillStore**：继续在每个小目标的第一条 user 里注入「技巧名称列表」，子目标内照常 `load_skills` / `save_skill`。

---

## 7. 小结：关键点对照

| 需求 | 实现方式 |
|------|----------|
| 技能为核心概念 | 架构以**技能**为核心；规划与分派、反思、已保存技巧、能操作其他技能的技能均为技能的不同类型或用途 |
| 操作其他技能 | 所有 agent 具备 create_skill / update_skill / delete_skill 及使用说明，视为普通工具与技能说明，无单独「元技能」概念 |
| 规划与分派技能 | 仅**主 agent** 注入规划与分派技能（可验证小目标 + submit_plan）；子目标 agent 不注入 |
| 每个目标都有可验证的结果 | 规划与分派技能及子目标 system 要求小目标可验证；complete_subgoal(message, success) 中 success 由模型如实填写；步数用尽未调用则视为未达成 |
| 执行完成但目标未达成时调用反思技能 | 子目标 success=false 或步数上限结束时，引擎触发反思（PROMPT_KEY_REFLECTION_ON_FAILURE），输出原因分析与可选 save_skill；不传入下一子目标 |
| 每个小目标单独上下文 | SubGoalRunner 每次新建 message 列表，仅 system（含操作技能的工具及使用说明）+ 当前 user（小目标 + 截图 + UI + skill 列表） |
| 每个小目标注入 skill 列表 | 在**子目标**首条 user 中注入已保存技能名称列表；主 agent 可不注入或可选注入 |
| Subagent 结束条件 | 主 agent：调用 submit_plan 即结束；子目标：complete_subgoal(message, success) 或步数上限（未达成则触发反思） |

按上述方案，流程为：**主 agent（规划与分派技能 + 操作技能的工具）→ submit_plan 产出可验证小目标列表 → for 每个小目标 (截图 → 技能列表 + 操作技能的工具 → 独立 subagent 执行 → complete_subgoal(success)) → 若未达成则触发反思技能 → 汇总结束**。技能为核心概念；能操作其他技能只是技能的一种，不单独强调为元技能。
