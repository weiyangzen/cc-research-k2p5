# src/components/agents 研究

本文只基于仓库内代码、配置与必要实现上下文进行研究，未把 README、`docs/`、`Docs/` 及其他 markdown 文档作为研究对象。

## 场景与职责

`src/components/agents` 是仓库里“管理 agent 定义”的交互式 TUI 层，不是 agent 运行时本身。它由 `/agents` 命令入口拉起，面向当前 REPL 会话完成以下工作：

- 展示当前可见的 agent 列表，包括 built-in、user、project、managed、plugin、flag 等来源，并标注被高优先级来源覆盖的条目。
- 为自定义 agent 提供创建、查看、编辑、删除入口。
- 在创建和编辑过程中，把运行时可用工具池、MCP 工具、模型、颜色、memory 等能力映射成 UI 选择项。
- 把用户操作落盘为 `.md` agent 文件，并同步更新内存中的 `AppState.agentDefinitions`，让当前会话立即看到变化，而不是等下次冷启动。

它位于两类上下文之间：

- 上游是命令入口与 REPL 状态。`/agents` 通过 `src/commands/agents/agents.tsx` 获取当前权限上下文和工具池后渲染 `AgentsMenu`；非交互式 `claude agents` 子命令则通过 `src/cli/handlers/agents.ts` 复用同一套覆盖解析与展示工具。
- 下游是 agent 定义加载/解析/执行相关基础设施，包括 markdown/frontmatter 解析、插件 agent 加载、tool 过滤、memory prompt 注入、model 继承与来源优先级决策；这些能力主要位于 `src/tools/AgentTool/*`、`src/utils/markdownConfigLoader.ts`、`src/utils/plugins/loadPluginAgents.ts` 等共享模块。

换句话说，`src/components/agents` 的核心职责不是“决定 agent 如何执行任务”，而是“把 agent 定义系统做成一个可管理、可落盘、可回显当前运行态的配置前端”。

## 功能点目的

- `AgentsMenu` 是主状态机。它把整个管理过程拆成列表、创建、二级菜单、详情、删除确认、编辑六个模式，并负责在模式切换时携带 `previousMode`、变更提示、退出结果。
- `AgentsList` 的目标是让用户快速浏览“所有定义”和“当前生效结果”的差异。它不仅列出 agent，还会把 shadowed/overridden 状态、模型展示值、memory 标记、来源分组一起显示出来。
- `AgentDetail` 的目标是把“一个 agent 最终会长成什么样”展示清楚，包括文件位置、解析后的工具集合、模型、permission mode、memory、hooks、skills、颜色以及最终系统提示词。
- `AgentEditor` 的目标不是做完整表单编辑，而是提供三个高频结构化编辑面板（tools / model / color）以及“在外部编辑器打开文件”的逃生口。
- 新建向导的目标是压缩自定义 agent 的创建成本。它支持两条路径：
  - 手工路径：位置 -> 方法 -> 标识符 -> 系统提示词 -> 描述 -> 工具 -> 模型 -> 颜色 -> memory -> 确认。
  - 生成路径：位置 -> 方法 -> 让 Claude 生成 identifier / whenToUse / systemPrompt -> 直接跳到工具/模型/颜色/memory/确认。
- `ToolSelector` 的目标是把底层工具系统里的“允许/禁止/全量/MCP/server 分组”语义，转换成一个用户可理解的权限选择器。
- `validateAgent` 与 `agentFileUtils` 的目标分别是“尽量在保存前提示风险”和“把 agent 定义稳定地序列化/持久化到 markdown 文件”。

## 具体技术实现（关键流程/数据结构/协议/命令）

### 1. 命令入口与 UI 主状态机

`/agents` 的 UI 入口非常薄：`src/commands/agents/agents.tsx:6-10` 从 `ToolUseContext` 取出 `AppState`，基于当前 `toolPermissionContext` 计算工具池，然后渲染 `AgentsMenu`。

`AgentsMenu` 是整套组件的真正控制器：

- 初始模式是 `{ mode: 'list-agents', source: 'all' }`，并维护一个 `changes: string[]` 作为本次管理会话的变更日志（`src/components/agents/AgentsMenu.tsx:39-64`）。
- 它从 `AppState` 读取 `agentDefinitions`、`mcp.tools`、`toolPermissionContext`，再通过 `useMergedTools` 把静态工具与动态 MCP 工具合并成当前会话可见工具池（`src/components/agents/AgentsMenu.tsx:48-65`，`src/hooks/useMergedTools.ts:20-43`）。
- 它会把 `allAgents` 按来源拆成 `built-in / userSettings / projectSettings / policySettings / localSettings / flagSettings / plugin / all` 八组，以便列表和二级菜单按来源切换（`src/components/agents/AgentsMenu.tsx:67-146`）。
- 列表态下，`resolveAgentOverrides` 会把“所有定义”和“当前生效定义”对齐，给被覆盖项打上 `overriddenBy` 标记（`src/components/agents/AgentsMenu.tsx:194-255`，`src/tools/AgentTool/agentDisplay.ts:46-72`）。
- 创建、删除、编辑成功后，`AgentsMenu` 并不重新全量 reload 文件，而是直接改写 `AppState.agentDefinitions`，再调用 `getActiveAgentsFromList` 重新计算生效集（删除逻辑在 `src/components/agents/AgentsMenu.tsx:163-193`，编辑/创建回调在 `src/components/agents/AgentsMenu.tsx:147-160`、`681-728`）。

### 2. 运行时数据模型与来源优先级

agent 运行时的核心联合类型定义在 `src/tools/AgentTool/loadAgentsDir.ts:105-165`：

- `BuiltInAgentDefinition`：来源固定为 `built-in`，通过 `getSystemPrompt(params)` 动态生成提示词。
- `CustomAgentDefinition`：来自用户/项目/受管/CLI JSON 等来源，使用 `getSystemPrompt(): string` 闭包持有正文。
- `PluginAgentDefinition`：与 custom 类似，但额外记录 `plugin` 来源元数据。

共同字段包括：

- `agentType`
- `whenToUse`
- `tools` / `disallowedTools`
- `skills`
- `mcpServers`
- `hooks`
- `color`
- `model`
- `effort`
- `permissionMode`
- `maxTurns`
- `memory`
- `background`
- `isolation`
- `filename` / `baseDir`

“哪个同名 agent 最终生效”由 `getActiveAgentsFromList` 决定（`src/tools/AgentTool/loadAgentsDir.ts:193-220`）。实际覆盖顺序是：

1. `built-in`
2. `plugin`
3. `userSettings`
4. `projectSettings`
5. `flagSettings`
6. `policySettings`

实现方式是按上述顺序遍历各组并 `Map.set(agentType, agent)`，后写入的覆盖前面的。这个实际优先级与全局 settings 常量里的通用顺序并不完全一致；全局常量声明的是 `user -> project -> local -> flag -> policy`（`src/utils/settings/constants.ts:7-22`），但 agent 的 active 解析里没有把 `localSettings` 纳入参与方。

### 3. 文件协议：agent markdown + frontmatter

`src/components/agents/agentFileUtils.ts:20-54` 定义了 agent 文件的写入协议：

- 文件格式是 markdown。
- frontmatter 至少写入：
  - `name`
  - `description`
- 条件写入：
  - `tools`
  - `model`
  - `effort`
  - `color`
  - `memory`
- frontmatter 之后的正文就是 system prompt。

几个关键语义：

- `description` 会做 YAML 双引号转义，尤其是反斜杠、双引号与换行（`src/components/agents/agentFileUtils.ts:30-38`）。
- 当 `tools === undefined` 或显式为 `['*']` 时，`tools` 字段会被完全省略；这不是丢字段，而是“允许所有工具”的持久化表达（`src/components/agents/agentFileUtils.ts:39-46`）。
- 新建时默认文件名为 `${agentType}.md`；编辑已有 agent 时会优先使用实际 `filename`，避免“文件名和 agentType 不一致”导致覆盖错误（`src/components/agents/agentFileUtils.ts:92-149`）。

加载侧的解释语义来自 `src/utils/markdownConfigLoader.ts:77-126` 与 `src/tools/AgentTool/loadAgentsDir.ts:541-748`：

- frontmatter 缺失 `tools` -> `undefined` -> 全工具。
- frontmatter 明确通配符 `*` -> 同样归一为 `undefined`。
- frontmatter 空工具列表 -> `[]` -> 零工具。
- `description` 中被序列化为 `\\n` 的换行会在解析时恢复成真正换行（`src/tools/AgentTool/loadAgentsDir.ts:564-566`）。
- 附加字段如 `background`、`memory`、`isolation`、`effort`、`permissionMode`、`maxTurns`、`skills`、`mcpServers`、`hooks` 都会在 parse 阶段校验和吸收。

### 4. agent 列表、详情、编辑与删除流程

`AgentsList` 的关键实现是“可导航项”和“不可选 built-in 项”分离（`src/components/agents/AgentsList.tsx:32-173`）：

- 内部实际可导航项只包含非 built-in agent。
- `all` 视图会按 `AGENT_SOURCE_GROUPS` 规定的顺序展示 user/project/local/managed/plugin/CLI/built-in（`src/tools/AgentTool/agentDisplay.ts:24-32`）。
- 被高优先级覆盖的条目会显示 `shadowed by xxx`，但仍保留在“所有定义”视图里（`src/components/agents/AgentsList.tsx:55-66`）。

`AgentDetail` 不是简单回显文件内容，而是展示“经过运行时解析后的 agent”：

- 通过 `resolveAgentTools(agent, tools, false)` 计算最终有效工具、无效工具与 wildcard 状态（`src/components/agents/AgentDetail.tsx:28-29`）。
- 路径展示使用 `getActualRelativeAgentFilePath`，因此 built-in 会显示 `Built-in`，plugin 会显示 `Plugin: <name>`，flag agent 会显示 `CLI argument`（`src/components/agents/AgentDetail.tsx:30-37`，`src/components/agents/agentFileUtils.ts:135-149`）。
- 非 built-in agent 会直接渲染 `agent.getSystemPrompt()`；如果 memory 已开启，这里看到的是“正文 + 自动拼接的 memory prompt”，而不是磁盘原文（`src/components/agents/AgentDetail.tsx:191-198`，`src/tools/AgentTool/loadAgentsDir.ts:726-732`）。

`AgentEditor` 提供的是局部结构化编辑，而不是全文表单编辑（`src/components/agents/AgentEditor.tsx:41-173`）：

- “Open in editor” 调用外部编辑器直接打开真实 agent 文件路径。
- “Edit tools / model / color” 走内部 selector，并最终调用 `updateAgentFile(...)` 重写整份 markdown 文件。
- 保存后会立刻改写 `AppState.agentDefinitions.allAgents` 并重新计算 active agents，因此当前会话马上可见变化。
- 如果是外部编辑器修改，组件会明确提示“需要 restart 才会加载最新版本”，说明它没有实现关闭编辑器后的自动 reload。

删除流程比较直接：

- `deleteAgentFromFile` 基于真实文件路径删除 `.md` 文件，忽略 `ENOENT`（`src/components/agents/agentFileUtils.ts:241-257`）。
- UI 在删除确认后立即从 `AppState.agentDefinitions.allAgents` 中删掉同 `(agentType, source)` 条目，再重算 active 集（`src/components/agents/AgentsMenu.tsx:163-178`、`571-679`）。

### 5. 新建向导：手工路径与生成路径

创建向导入口在 `src/components/agents/new-agent-creation/CreateAgentWizard.tsx:26-94`。它由 `WizardProvider` 承载，支持：

- 线性前进/后退。
- `goToStep(index)` 直接跳转。
- `navigationHistory` 记录非线性跳转返回链路（`src/components/wizard/WizardProvider.tsx:30-150`）。

步骤编排是：

1. `LocationStep`
2. `MethodStep`
3. `GenerateStep`
4. `TypeStep`
5. `PromptStep`
6. `DescriptionStep`
7. `ToolsStep`
8. `ModelStep`
9. `ColorStep`
10. `MemoryStep`（仅在 auto-memory feature 开启时出现）
11. `ConfirmStepWrapper`

几个关键实现点：

- `LocationStep` 只允许保存到 `projectSettings` 或 `userSettings`，并没有暴露 `localSettings / policySettings / flagSettings` 作为创建目标（`src/components/agents/new-agent-creation/wizard-steps/LocationStep.tsx:12-78`）。
- `TypeStep` 只做命名格式校验，不做重复名校验（`src/components/agents/new-agent-creation/wizard-steps/TypeStep.tsx:39-52`）。
- `ColorStep` 会把此前收集到的数据第一次组装成 `finalAgent`；之后 `MemoryStep` 再对 `finalAgent` 做 memory 与 `getSystemPrompt` 重写。
- `MemoryStep` 根据保存位置调整推荐顺序：user agent 默认推荐 user memory，project agent 默认推荐 project memory；同时会把 `loadAgentMemoryPrompt(agentType, memory)` 拼进最终提示词（`src/components/agents/new-agent-creation/wizard-steps/MemoryStep.tsx:36-111`）。
- `ConfirmStep` 会显示校验结果、路径、工具摘要、模型、memory、截断后的描述和 prompt 预览，并绑定 `s / Enter` 为保存、`e` 为保存并外部编辑（`src/components/agents/new-agent-creation/wizard-steps/ConfirmStep.tsx:49-69`、`90-245`）。
- 真正的落盘动作在 `ConfirmStepWrapper`：调用 `saveAgentToFile`，把新 agent 追加到 `AppState.agentDefinitions.allAgents`，并记录 analytics；如果选了 save-and-edit，会再调用外部编辑器打开刚生成的文件（`src/components/agents/new-agent-creation/wizard-steps/ConfirmStepWrapper.tsx:28-72`）。

### 6. 生成式创建：模型调用、返回协议与跳步逻辑

生成式路径的核心在 `GenerateStep` + `generateAgent`：

- `GenerateStep` 使用当前主循环模型 `useMainLoopModel()`，把用户自然语言描述交给 `generateAgent(...)`（`src/components/agents/new-agent-creation/wizard-steps/GenerateStep.tsx:23-28`、`77-119`）。
- 生成成功后不会再让用户手填 identifier/prompt/description，而是直接跳到 `ToolsStep`，也就是 `goToStep(6)`（`src/components/agents/new-agent-creation/wizard-steps/GenerateStep.tsx:94-105`）。
- `generateAgent` 会构造一段很长的系统提示，要求模型只返回 JSON，且 JSON 必须严格包含：
  - `identifier`
  - `whenToUse`
  - `systemPrompt`
  （`src/components/agents/generateAgent.ts:26-97`、`122-197`）
- 当 auto-memory feature 开启时，生成系统提示还会追加 memory instruction 模板，鼓励模型为适合长期积累知识的 agent 自动设计 memory 更新策略（`src/components/agents/generateAgent.ts:99-120`、`144-147`）。
- 底层调用通过 `queryModelWithoutStreaming` 完成，强制 `thinkingConfig: { type: 'disabled' }`、`tools: []`、`querySource: 'agent_creation'`，说明这里是一个纯文本、非工具调用的同步定义生成请求（`src/components/agents/generateAgent.ts:149-165`）。
- 返回值先尝试整体 `jsonParse`，失败再正则提取首个 `{ ... }` JSON 片段；只要缺少三个必填字段之一就会报错（`src/components/agents/generateAgent.ts:172-196`）。

### 7. 工具池、权限过滤、MCP 与 wildcard 语义

`src/components/agents` 自己并不定义工具系统，它依赖共享工具池实现：

- `useMergedTools` 会把命令入口传入的初始工具、AppState 中动态发现的 MCP 工具以及权限上下文整合成最终 REPL 工具池（`src/hooks/useMergedTools.ts:20-43`）。
- 底层“所有可能工具”的来源是 `getAllBaseTools()`，其中包含 `AgentTool`、文件工具、Web 工具、Todo、Skill、MCP 资源工具以及大量 feature-gated 工具（`src/tools.ts:193-250`）。

针对 agent 的过滤与解析逻辑集中在 `src/tools/AgentTool/agentToolUtils.ts:70-225`：

- `filterToolsForAgent` 会先剔除全局禁用工具，再按 custom-agent 限制、异步 agent 限制、plan mode 特例等规则做过滤。
- `resolveAgentTools` 会在过滤后的可用工具集上继续应用 `disallowedTools`，并解析每个 tool spec。
- 当 `tools` 为 `undefined` 或 `['*']` 时，表示“允许所有剩余可用工具”。
- `AGENT_TOOL_NAME` 是特殊值：它不仅是一个工具名，还可带 ruleContent 以记录“这个 agent 允许再派生哪些 agent 类型”；这部分元数据会被解析到 `allowedAgentTypes`。

`ToolSelector` 则把这些语义变成可交互 UI（`src/components/agents/ToolSelector.tsx:49-355`）：

- 对 custom agent 可见的工具先经 `filterToolsForAgent({ isBuiltIn: false, isAsync: false })` 裁剪。
- UI 分组为 `READ_ONLY / EDIT / EXECUTION / MCP / OTHER`。
- 内置 `All tools` 切换、bucket 级联选择、MCP server 维度展示以及 individual tool 高级展开。
- 最终确认时，如果用户实际上选中了全部合法工具，会回传 `undefined` 而不是完整数组，借此保持“省略 tools 字段 = 全工具”的序列化约定。

### 8. 模型、颜色、memory 与运行时补充

模型语义来自 `src/utils/model/agent.ts:25-156`：

- 默认 subagent 模型是 `inherit`。
- 未设置 model 的 agent 在 UI 中展示为 `Inherit from parent (default)`。
- 当 agent 或工具显式写了 `opus / sonnet / haiku / inherit` 这类 alias 时，运行时会结合父线程模型做 tier 继承与 Bedrock region prefix 继承。

memory 语义来自 `src/tools/AgentTool/agentMemory.ts:52-177`：

- memory scope 支持 `user / project / local`。
- 对应目录分别落在 `~/.claude/agent-memory/`、`<cwd>/.claude/agent-memory/`、`<cwd>/.claude/agent-memory-local/` 或远程 memory 挂载目录。
- `loadAgentMemoryPrompt` 会在 `getSystemPrompt()` 里拼接一段“如何读写 MEMORY.md”的系统提示，并异步确保目录存在。

颜色是纯展示增强：`AgentDetail` 和 `ColorPicker` 都通过全局 `agentColorManager` 读取/写入颜色映射；真正持久化仍靠 markdown frontmatter 的 `color` 字段。

### 9. CLI 命令

本目录直接关联两个命令面：

- `/agents`：进入交互式管理界面（`src/commands/agents/agents.tsx:6-10`）。
- `claude agents`：非交互式列出配置好的 agent，并复用 `resolveAgentOverrides`、`compareAgentsByName`、`resolveAgentModelDisplay` 等共享显示逻辑（`src/cli/handlers/agents.ts:20-69`）。

## 关键代码路径与文件引用

- `src/commands/agents/agents.tsx:6-10`：`/agents` 命令入口，创建 `AgentsMenu`。
- `src/cli/handlers/agents.ts:32-69`：`claude agents` 的非交互式列表输出。
- `src/components/agents/AgentsMenu.tsx:31-762`：整个 agent 管理 UI 的主状态机与会话内状态同步中心。
- `src/components/agents/AgentsList.tsx:22-280`：来源分组、shadow 标记、键盘导航与空状态展示。
- `src/components/agents/AgentDetail.tsx:21-218`：基于运行时解析结果展示详情。
- `src/components/agents/AgentEditor.tsx:30-177`：tools/model/color 编辑与外部编辑器入口。
- `src/components/agents/ToolSelector.tsx:49-355`：自定义 agent 工具选择器，含 bucket 与 MCP server 视图。
- `src/components/agents/validateAgent.ts:15-109`：agent type、描述、工具、prompt 的保存前校验。
- `src/components/agents/agentFileUtils.ts:20-257`：agent markdown 序列化、路径计算、保存、更新、删除。
- `src/components/agents/types.ts:4-27`：agent 文件目录常量与 `ModeState` 联合类型。
- `src/components/agents/new-agent-creation/CreateAgentWizard.tsx:26-94`：新建向导步骤编排。
- `src/components/agents/new-agent-creation/wizard-steps/LocationStep.tsx:12-78`：创建位置选择，仅 project/user。
- `src/components/agents/new-agent-creation/wizard-steps/TypeStep.tsx:17-101`：手工 identifier 输入与格式校验。
- `src/components/agents/new-agent-creation/wizard-steps/GenerateStep.tsx:16-142`：AI 生成式创建入口与跳步逻辑。
- `src/components/agents/new-agent-creation/wizard-steps/MemoryStep.tsx:18-111`：memory scope 选择与 `finalAgent.getSystemPrompt` 重写。
- `src/components/agents/new-agent-creation/wizard-steps/ConfirmStep.tsx:27-316`：保存前预览、错误/警告展示与快捷键绑定。
- `src/components/agents/new-agent-creation/wizard-steps/ConfirmStepWrapper.tsx:18-72`：真正的保存动作、AppState 更新与 analytics。
- `src/components/wizard/WizardProvider.tsx:9-202`：向导通用导航框架与非线性返回历史。
- `src/components/agents/generateAgent.ts:26-197`：agent 生成提示词、模型调用和 JSON 协议解析。
- `src/tools/AgentTool/loadAgentsDir.ts:105-220`：运行时 agent 联合类型与 active agent 覆盖规则。
- `src/tools/AgentTool/loadAgentsDir.ts:296-378`：从 built-in / plugin / custom 三类来源组装所有 agent。
- `src/tools/AgentTool/loadAgentsDir.ts:541-748`：markdown agent frontmatter 解析。
- `src/utils/markdownConfigLoader.ts:77-126`：tools frontmatter 语义归一。
- `src/utils/markdownConfigLoader.ts:234-289`：项目目录向上搜索 `.claude/agents` 的规则。
- `src/utils/markdownConfigLoader.ts:297-427`：managed/user/project agent 文件加载与 inode 去重。
- `src/utils/plugins/loadPluginAgents.ts:65-223`：plugin agent 的命名空间、frontmatter 解析与安全字段裁剪。
- `src/utils/plugins/loadPluginAgents.ts:231-320`：启用插件中的 agent 扫描与并行加载。
- `src/tools/AgentTool/agentDisplay.ts:24-104`：来源展示顺序、覆盖标注与模型展示值。
- `src/tools/AgentTool/agentToolUtils.ts:70-225`：agent 工具过滤、wildcard 处理、`Agent` 工具特判。
- `src/hooks/useMergedTools.ts:20-43`：当前 REPL 视角下的最终工具池组装。
- `src/tools.ts:193-250`：所有基础工具的来源总表。
- `src/tools/AgentTool/agentMemory.ts:52-177`：memory 目录、展示与 prompt 拼接。
- `src/utils/model/agent.ts:25-156`：agent model 默认值、展示值与继承策略。
- `src/utils/settings/constants.ts:7-22`：全局 setting source 顺序定义。

## 依赖与外部交互

- 状态依赖：高度依赖 `AppState`。`AgentsMenu`、`AgentEditor`、`ConfirmStepWrapper` 都会直接调用 `useSetAppState()` 改写 `agentDefinitions`，因此这里既是 UI，也是运行时缓存更新入口。
- 文件系统交互：会读写 `~/.claude/agents/`、`<cwd>/.claude/agents/`、受管路径下的 `.claude/agents/`，以及 CLI flag 注入的 JSON agent。用户自定义与项目自定义最终都是 markdown 文件。
- 外部编辑器交互：`AgentEditor` 与 `ConfirmStepWrapper` 都能通过 `editFileInEditor`/`editPromptInEditor` 把用户送到外部编辑器。
- 模型 API 交互：仅生成式创建会调用 `queryModelWithoutStreaming`，这是一条真正的模型请求链路，不是本地模板生成。
- analytics：生成与创建都会打点，事件至少包括 `tengu_agent_definition_generated` 与 `tengu_agent_created`。
- MCP/工具系统：工具选择与详情展示依赖当前 REPL 已组装的工具池，而不是一份静态常量；这意味着同一份 agent 定义在不同会话里，详情页解析结果可能因 MCP server 可用性不同而不同。
- 插件系统：plugin agent 不是由 `src/components/agents` 写入的，但会被展示与覆盖。它们的字段能力故意比手写 `.claude/agents/*.md` 少，`permissionMode`、`hooks`、`mcpServers` 等 per-agent 字段在插件 agent 中会被忽略。
- 环境/特性开关：
  - `CLAUDE_CODE_SIMPLE` 会让 loader 只返回 built-in agent。
  - `CLAUDE_CONFIG_DIR` 会改写用户 agent 根目录。
  - `CLAUDE_CODE_MANAGED_SETTINGS_PATH` 会改写受管 agent 根目录。
  - `CLAUDE_CODE_SUBAGENT_MODEL` 会强制覆盖 subagent 模型。
  - `CLAUDE_CODE_REMOTE_MEMORY_DIR` 会改变 local memory 物理落点。
- 测试现状：仓库内没有发现 `src/components/agents` 及其直接流程的专门 `test/spec` 文件；该区域当前主要依赖运行时行为与共享基础设施间接兜底。
- 脚本现状：目标目录本身没有独立脚本；其行为由共享的命令入口、loader、tool pool 与插件系统驱动。

## 风险、边界与改进建议

1. `AgentEditor` 在更新 `AppState` 时只按 `agentType` 匹配，不按 `(agentType, source)` 匹配。代码位于 `src/components/agents/AgentEditor.tsx:73-79`。如果同名 agent 同时存在于多个来源，内存态可能会把多个条目一起改掉。建议把匹配条件收紧到 `agentType + source + filename`。

2. 创建路径的重复名防护不完整。`TypeStep` 只校验命名格式，不校验已有 agent（`src/components/agents/new-agent-creation/wizard-steps/TypeStep.tsx:39-52`）；`validateAgent` 只检查“同名且不同 source”的重复（`src/components/agents/validateAgent.ts:52-60`），同 source 冲突要等 `saveAgentToFile(..., checkExists=true)` 抛 `EEXIST` 才发现。建议在 `TypeStep` 或 `ConfirmStep` 阶段就做同 source 文件级冲突校验。

3. 生成式创建没有把现有 agent 名字传给模型。`GenerateStep` 调用 `generateAgent(trimmedPrompt, model, [], ...)` 时把 `existingIdentifiers` 传成了空数组（`src/components/agents/new-agent-creation/wizard-steps/GenerateStep.tsx:94`），导致生成模型无法主动避开已有 identifier。建议改为传入当前所有 agentType。

4. `ConfirmStep` 会展示 `validation.errors`，但 `Enter/s` 依旧可以直接触发保存，真正的保存函数 `ConfirmStepWrapper.saveAgent()` 没有再次阻止 invalid 状态（`src/components/agents/new-agent-creation/wizard-steps/ConfirmStep.tsx:49-69`、`244-245`；`src/components/agents/new-agent-creation/wizard-steps/ConfirmStepWrapper.tsx:28-72`）。建议对 errors 做硬阻断，只允许 warnings 继续保存。

5. `localSettings` 在 agent 子系统中的支持看起来不完整。证据有三处：
   - UI 与显示层保留了 `localSettings` 分组（`src/components/agents/AgentsMenu.tsx:124-133`，`src/tools/AgentTool/agentDisplay.ts:24-32`）。
   - `agentFileUtils` 也为 `localSettings` 计算目录，但目录和 `projectSettings` 完全相同，都是 `<cwd>/.claude/agents`（`src/components/agents/agentFileUtils.ts:66-76`）。
   - 真正的 markdown loader 只把项目目录里的 agent 文件标记成 `projectSettings`，并没有产出 `localSettings` 来源（`src/utils/markdownConfigLoader.ts:357-370`）；同时 `getActiveAgentsFromList` 也没有处理 `localSettings`（`src/tools/AgentTool/loadAgentsDir.ts:196-210`）。
   这意味着“Local agents”更像一个未完成或遗留分支。建议二选一：要么明确实现 gitignored agent 来源，要么删掉 agent 子系统中的 local 分组与路径分支，避免误导。

6. plugin agent 的编辑语义前后不一致。`AgentsMenu` 把 plugin agent 标成不可编辑（`src/components/agents/AgentsMenu.tsx:328-347`），但 `AgentEditor.handleSave()` 的类型守卫却允许 `isPluginAgent(agent)` 通过（`src/components/agents/AgentEditor.tsx:64-69`）；而 `updateAgentFile()` 又会因为 plugin 没有真实文件路径而失败（`src/components/agents/agentFileUtils.ts:104-115`）。建议统一边界：要么在 editor 层完全拒绝 plugin，要么实现可编辑 plugin 覆盖层。

7. 当前区域缺少专门自动化测试。最需要补的不是渲染截图，而是状态与协议测试：
   - `formatAgentAsMarkdown` / `parseAgentFromMarkdown` 往返一致性。
   - `tools: undefined / [] / ['*']` 的语义稳定性。
   - `getActiveAgentsFromList` 的来源优先级。
   - 创建/编辑/删除后 `AppState.agentDefinitions` 的同步正确性。
   - `GenerateStep` 跳步与 `WizardProvider.navigationHistory` 的返回行为。

8. 外部编辑器修改后的 reload 边界是显式存在的。当前实现只能提示“restart to load the latest version”（`src/components/agents/AgentEditor.tsx:47`，`src/components/agents/new-agent-creation/wizard-steps/ConfirmStepWrapper.tsx:64-65`），说明 UI 没有“编辑器关闭后重新 parse 文件”的闭环。建议增加一个轻量 reload 动作，至少在返回当前界面时重新读取该 agent 文件。

