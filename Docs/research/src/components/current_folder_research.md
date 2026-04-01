# `src/components` 研究报告

## 场景与职责

`src/components` 是这份 CLI/TUI 前端的应用层 UI 目录，不是单纯的“展示组件集合”。从入口链路看，`src/replLauncher.tsx:12-20` 先动态加载 `src/components/App.tsx:19-49` 和 `src/screens/REPL.tsx`，再把 `<REPL />` 挂进 `<App />`；`src/interactiveHelpers.tsx:86-101`、`src/dialogLaunchers.tsx:114-127`、`src/cli/handlers/util.tsx:27-75` 也会在 setup dialog、子命令和工具弹窗场景中复用这些组件树。因此，这个目录承担的是“交互式会话 UI 壳层 + 业务组件编排 + 配置/权限/任务/消息的可视化入口”。

从目录规模看，`src/components` 当前共有 389 个文件，按一级域大致分布如下：

| 区域 | 文件数 | 主要职责 |
| --- | ---: | --- |
| `(root)` | 113 | REPL 主屏、通用对话框、消息外壳、跨域组件 |
| `permissions` | 51 | 工具权限审批、规则说明、文件差异确认 |
| `messages` | 41 | 各类消息块的具体渲染器 |
| `agents` | 26 | agent 编辑、创建向导、校验、落盘 |
| `PromptInput` | 21 | 输入框、建议、历史、底栏、提示 |
| `design-system` | 16 | 主题、Pane/Tabs/Dialog/Ratchet 等基础 UI 原语 |
| `LogoV2` | 15 | 启动欢迎、品牌 feed、提示面板 |
| `mcp` | 13 | MCP 服务器、工具列表、连接状态菜单 |
| `Spinner` | 12 | 主循环 spinner、队友树、动画细节 |
| `tasks` | 12 | 后台任务列表、详情弹窗、进度渲染 |
| `CustomSelect` | 10 | 终端下拉选择器及输入式 option |
| `FeedbackSurvey` | 9 | 反馈问卷、分享 transcript、状态 hook |

职责上可以归纳为 6 个层次：

1. `App`/`AppStateProvider` 负责把状态、统计、FPS、邮箱和语音上下文挂到组件树上，见 `src/components/App.tsx:19-49`、`src/state/AppState.tsx:37-98`。
2. `Messages`、`MessageRow`、`Message`、`messages/*` 负责把消息流、流式 tool use、thinking、折叠组、tool result 等映射成可滚动 UI，见 `src/components/Messages.tsx:341-741`、`src/components/Message.tsx:82-433`。
3. `PromptInput` 负责输入、建议、历史、图片粘贴、模式切换、底栏及局部对话框，见 `src/components/PromptInput/PromptInput.tsx:194-2274`。
4. `permissions/*` 负责所有工具审批路径，和工具层形成一一映射，见 `src/components/permissions/PermissionRequest.tsx:47-214`。
5. `tasks`、`Spinner`、`teams`、`agents`、`mcp` 负责后台任务、agent swarm、MCP 服务和 agent 配置的可观测与编辑入口。
6. `design-system`、`CustomSelect`、`wizard` 提供终端 UI 的基础交互原语，避免每个业务组件自己处理 Tabs/Dialog/Pane/选择器。

一个值得注意的事实是：这些 `.tsx` 文件并不是纯手写源码快照，很多文件头部已经被 React Compiler/Bun 处理过，带有 `react/compiler-runtime` 导入和内联 source map。换言之，这个仓库快照更像“可读的编译产物 + 源映射”，不是最原始的上游源码。

## 功能点目的

### 1. 会话主屏与消息浏览

- `src/screens/REPL.tsx:54-286` 直接导入 `Messages`、`PromptInput`、`PermissionRequest`、`TaskListV2`、`TeammateViewHeader`、`ExitFlow`、`SessionBackgroundHint` 等组件，说明 `src/components` 是 REPL 屏幕的核心 UI 供应方，而不是边缘模块。
- `src/components/Messages.tsx:93-169` 提供 `filterForBriefTool` 与 `dropTextInBriefTurns`，目标是支持 brief 模式下只显示 Brief/SendUserFile 相关输出，避免模型文本和用户可见输出重复。
- `src/components/VirtualMessageList.tsx:289-380` 提供虚拟滚动、命中定位、搜索索引预热、sticky prompt，目标是让超长 transcript 在全屏模式下仍可交互而不爆内存。

### 2. 输入、建议与快捷工作流

- `src/components/PromptInput/PromptInput.tsx:357-1112` 接入历史搜索、prompt suggestion、typeahead、arrow-key history、swarm banner 等 hook，目标是把“文本输入框”扩展成一个带上下文感知和工具状态联动的指令台。
- `src/components/PromptInput/PromptInput.tsx:1326-1621` 接入外部编辑器、权限模式切换、图片粘贴和 Auto Mode 逻辑，说明它不只是输入收集器，还承担“用户输入前置编排器”的职责。
- `src/components/PromptInput/PromptInput.tsx:2122-2168` 直接分流到 `AutoModeOptInDialog`、`BackgroundTasksDialog`、`TeamsDialog`、`QuickOpenDialog`、`GlobalSearchDialog`、`HistorySearchDialog`、`BridgeDialog`，意味着输入区域本身就是多个局部命令弹窗的发起点。

### 3. 权限与安全边界

- `src/components/permissions/PermissionRequest.tsx:47-80` 通过 `permissionComponentForTool()` 把工具类型映射到具体审批 UI，目标是把工具 schema 与用户审批体验绑定，而不是做单一通用确认框。
- `src/components/permissions/PermissionRequest.tsx:128-190` 为不同工具生成用户可理解的通知文案，并在超时后发送提醒，目标是覆盖长时间等待下的“用户未响应”场景。
- `src/components/permissions` 目录文件数最多，说明权限审批在这个 UI 架构里是第一类能力，而不是附属功能。

### 4. 后台任务、队友与长时间运行可观测性

- `src/components/TaskListV2.tsx:30-242` 负责 Todo/Task 概览，目的不是简单渲染列表，而是展示 task 状态、阻塞依赖、owner 活动和最近完成任务。
- `src/components/Spinner.tsx:62-282` 负责主循环 spinner、brief spinner、队友树、TTFT 和上下文提示，目的在于把“模型在工作”转化成持续可感知的实时状态。
- `src/components/tasks/BackgroundTasksDialog.tsx:127-492` 负责查看/停止/前台切换后台任务，覆盖 local shell、local agent、remote agent、in-process teammate、workflow、monitor MCP、dream task 等多种任务类型。

### 5. 集成配置入口

- `src/components/Settings/Settings.tsx:22-129` 把状态、配置、usage 汇总成 Tab 面板，是本地 JSX 命令触发的设置中心。
- `src/components/mcp/MCPSettings.tsx:21-375` 负责 MCP 服务和工具的浏览与详情，是服务接入层的 UI 管理面板。
- `src/components/agents/AgentEditor.tsx:30-175` 与 `src/components/agents/new-agent-creation/CreateAgentWizard.tsx:26-90` 负责 agent 的编辑、向导创建和模型生成，是本地 agent 系统的可视化入口。

### 6. 终端 UI 基建

- `src/components/design-system/ThemeProvider.tsx:43-159`、`src/components/design-system/Tabs.tsx`、`src/components/design-system/Dialog.tsx`、`src/components/design-system/Pane.tsx` 负责主题、边框、标签页、对话框等基础能力。
- `src/components/CustomSelect/select.tsx:192-260` 支持文本 option 和输入式 option，带图片粘贴/外部编辑器能力，目的是支撑复杂配置菜单，而不退化成纯文本列表。

## 具体技术实现（关键流程/数据结构/协议/命令）

### 1. 顶层状态注入与 Provider 组织

`src/components/App.tsx:19-49` 的实现非常薄，只做三层包裹：

1. `FpsMetricsProvider`
2. `StatsProvider`
3. `AppStateProvider`

真正的状态初始化发生在 `src/state/AppState.tsx:37-98`：

- `AppStateProvider` 调 `createStore(initialState ?? getDefaultAppState(), onChangeAppState)` 创建 store。
- 它会在 mount 时检查 bypass permission 是否应被远端设置禁用，必要时把 `toolPermissionContext` 改写成 disabled 版本。
- 它通过 `useSettingsChange(onSettingsChange)` 把 settings 文件变化同步进 AppState。
- Provider 额外挂上 `MailboxProvider` 和按 feature gate 控制的 `VoiceProvider`。

状态结构定义在 `src/state/AppStateStore.ts:89-230`，默认值在 `src/state/AppStateStore.ts:456-540`。这个 `AppState` 是整个 UI 的共享事实来源，至少包含：

- `settings`
- `toolPermissionContext`
- `tasks`
- `mcp.clients/tools/commands/resources`
- `agentDefinitions`
- `promptSuggestionEnabled`
- `thinkingEnabled`
- `notifications`
- `elicitation.queue`
- `plugins`
- `speculation`

这说明 `src/components` 的大部分复杂度不是来自局部组件自身，而是来自对统一 AppState 的消费。

### 2. REPL 主链路如何消费组件

`src/replLauncher.tsx:12-20` 的主流程是：

1. 动态 `import('./components/App.js')`
2. 动态 `import('./screens/REPL.js')`
3. `renderAndRun(root, <App ...><REPL ... /></App>)`

`src/interactiveHelpers.tsx:86-101` 为 setup dialog 提供 `<AppStateProvider><KeybindingSetup>...</KeybindingSetup></AppStateProvider>` 包装；`src/dialogLaunchers.tsx:114-127` 则复用 `<App>` 包装独立 dialog。也就是说，`src/components` 同时服务于：

- 主 REPL 交互
- setup/onboarding/trust dialog
- CLI 子命令触发的局部 JSX 对话框

### 3. 消息渲染流水线

`src/components/Messages.tsx` 是整个目录里最关键的流水线组件之一。

核心流程位于 `src/components/Messages.tsx:379-541`：

1. `normalizeMessages(messages).filter(isNotEmptyMessage)`
2. 处理 streaming thinking 可见性与 `lastThinkingBlockId`
3. 为 streaming tool use 生成 synthetic assistant messages
4. 结合 compact boundary、brief 模式、transcript 模式决定是否裁剪
5. `reorderMessagesInUI(...)`
6. `applyGrouping(...)`
7. `collapseReadSearchGroups(...)`
8. `collapseTeammateShutdowns(...)`
9. `collapseHookSummaries(...)`
10. `collapseBackgroundBashNotifications(...)`
11. `buildMessageLookups(normalizedMessages, messagesToShow)`

这里至少有三个重要机制：

- 非虚拟化路径的安全上限：`MAX_MESSAGES_WITHOUT_VIRTUALIZATION = 200`，见 `src/components/Messages.tsx:307`。
- transcript 额外上限：`MAX_MESSAGES_TO_SHOW_IN_TRANSCRIPT_MODE = 30`，见 `src/components/Messages.tsx:276`。
- `computeSliceStart()` 使用 UUID anchor 而不是简单 `slice(-N)`，避免滚动窗口在 regrouping/compaction 后抖动，见 `src/components/Messages.tsx:315-338`。

`src/components/Message.tsx:82-433` 再把每条 renderable message 分派到不同渲染器：

- `attachment` -> `AttachmentMessage`
- `assistant` -> `AssistantMessageBlock`，内部再分 text/thinking/tool_use/advisor 等 block
- `user` -> `UserTextMessage` / `UserImageMessage` / `UserToolResultMessage`
- `system` -> `SystemTextMessage` / `CompactBoundaryMessage` / snip boundary 等

其中 `src/components/messages/UserToolResultMessage/UserToolResultMessage.tsx:22-103` 会按 tool result 的语义区分：

- canceled
- rejected/interrupted
- error
- success

这说明“消息”不是纯文本模型，而是统一 transcript 协议的视图层实现。

### 4. 虚拟滚动、搜索与 sticky prompt

`src/components/VirtualMessageList.tsx:289-380` 用 `useVirtualScroll(scrollRef, keys, columns)` 驱动可见区渲染，并通过 `useImperativeHandle(cursorNavRef, ...)` 暴露 cursor 导航协议。几个关键点：

- `HEADROOM = 3`，滚动时保留 3 行缓冲，见 `src/components/VirtualMessageList.tsx:15`。
- 用 `keysRef` 做增量 key 数组缓存，避免每次 streaming append 都 O(n) 重建 key 数组，见 `src/components/VirtualMessageList.tsx:303-329`。
- `jumpRef` 暴露 `jumpToIndex`、`setSearchQuery`、`nextMatch`、`prevMatch`、`warmSearchIndex`、`disarmSearch`，把 transcript 搜索做成了命令式接口，见 `src/components/VirtualMessageList.tsx:49-71`、`src/components/VirtualMessageList.tsx:696-813`。
- `stickyPromptText()` 从真实用户 prompt 或 `queued_command` attachment 提取“可固定在顶部的提示语”，并缓存到 `WeakMap`，见 `src/components/VirtualMessageList.tsx:133-159`。
- `scanElement`/`setPositions` 协议用于把已存在 DOM 子树扫描成 match positions，支撑 tall message 搜索定位，见 `src/components/VirtualMessageList.tsx:104-106`、`src/components/VirtualMessageList.tsx:579`。

### 5. PromptInput 的多源输入编排

`src/components/PromptInput/PromptInput.tsx:194-236` 的 props 面本身已经说明问题：它同时接收 `messages`、`mcpClients`、`toolPermissionContext`、`stashedPrompt`、`pastedContents`、`vimMode`、`getToolUseContext`、`onSubmit`、`onAgentSubmit`、`insertTextRef` 等大量外部状态。

关键实现点包括：

- `useHistorySearch`、`useArrowKeyHistory`、`useTypeahead`、`usePromptSuggestion`、`useSwarmBanner` 联合决定底栏建议和输入补全，见 `src/components/PromptInput/PromptInput.tsx:357`、`514`、`908`、`1112`、`1962`。
- 使用 `cyclePermissionMode()` 与 `transitionPermissionMode()` 切换工具权限模式，同时保留 auto/default 的交互提示，见 `src/components/PromptInput/PromptInput.tsx:1516-1567`。
- 调 `editPromptInEditor()` 打开外部编辑器改写 prompt，见 `src/components/PromptInput/PromptInput.tsx:1326`。
- 调 `getImageFromClipboard()` 和图片缓存逻辑接入图片粘贴，见 `src/components/PromptInput/PromptInput.tsx:69`、`1621`。
- 用早返回方式直接切到多个局部对话框：`BackgroundTasksDialog`、`TeamsDialog`、`QuickOpenDialog`、`GlobalSearchDialog`、`HistorySearchDialog`、`BridgeDialog`、`AutoModeOptInDialog`，见 `src/components/PromptInput/PromptInput.tsx:2122-2168`。

这意味着 `PromptInput` 实际上是“输入控制台 + command palette + transient dialog router”。

### 6. 权限审批协议

`src/components/permissions/PermissionRequest.tsx:47-80` 的 `permissionComponentForTool()` 是中央分发点。当前至少映射了：

- `FileEditTool` -> `FileEditPermissionRequest`
- `FileWriteTool` -> `FileWritePermissionRequest`
- `BashTool` -> `BashPermissionRequest`
- `PowerShellTool` -> `PowerShellPermissionRequest`
- `WebFetchTool` -> `WebFetchPermissionRequest`
- `NotebookEditTool` -> `NotebookEditPermissionRequest`
- `EnterPlanModeTool` / `ExitPlanModeV2Tool`
- `SkillTool`
- `AskUserQuestionTool`
- `GlobTool` / `GrepTool` / `FileReadTool` -> `FilesystemPermissionRequest`

行为协议有三个层面：

1. `ToolUseConfirm` 结构体承载 assistant message、tool、input、permissionResult、workerBadge、allow/reject 回调等，见 `src/components/permissions/PermissionRequest.tsx:88-126`。
2. `useKeybinding("app:interrupt", ...)` 允许用户用中断键直接 reject 当前权限请求，见 `src/components/permissions/PermissionRequest.tsx:146-180`。
3. `useNotifyAfterTimeout(notificationMessage, "permission_prompt")` 在用户长时间未响应时发通知，见 `src/components/permissions/PermissionRequest.tsx:183-190`。

### 7. 任务和 spinner 的可观测实现

`src/components/TaskListV2.tsx:30-242` 不是纯列表组件，它维护了一套轻量任务视图模型：

- `completionTimestampsRef` 记录 task 刚完成的时间，用于“最近完成 30 秒内优先显示”，见 `src/components/TaskListV2.tsx:43-79`。
- `teammateActivity` 会把 `recentActivities` 压缩成摘要，owner 可用 agent name 或 agentId 匹配，见 `src/components/TaskListV2.tsx:111-122`。
- 当任务太多时，会优先展示 recent completed、in progress、pending、older completed，并输出隐藏摘要，见 `src/components/TaskListV2.tsx:136-189`。

`src/components/Spinner.tsx:62-282` 则把主循环状态拆成多路 UI：

- brief 模式下切到 `BriefSpinner`，由 KAIROS/KAIROS_BRIEF feature 决定，见 `src/components/Spinner.tsx:62-80`。
- 普通模式下根据 `expandedView` 决定展示 task list 还是 teammate tree，见 `src/components/Spinner.tsx:110-121`、`281-284`。
- 会跟踪 `thinkingStatus`、`effortSuffix`、teammate token 聚合、TTFT 文字和超时 tip，见 `src/components/Spinner.tsx:125-182`、`223`、`256-263`。
- `leaderIsIdle` 与 foregrounded teammate 的判断避免“只有队友在跑时 spinner 误报 stalled/red”。

### 8. Settings / Config / MCP / Agents 的具体实现

`src/components/Settings/Settings.tsx:22-129` 把设置页做成 Tab 容器：

- `Status` 页用 `buildDiagnostics()` 异步预取诊断结果，见 `src/components/Settings/Settings.tsx:38`、`72`、`132`。
- `Config` 页懒加载并拥有自己的 Esc 搜索模式，防止 Settings 的全局 Esc 抢焦点，见 `src/components/Settings/Settings.tsx:57-69`、`80-81`。
- `contentHeight` 根据是否处于 modal 场景做不同计算，解决 Pane 高度抖动。

`src/components/Settings/Config.tsx:1-260` 进一步说明配置页的真实复杂度：

- 同时操作 `globalConfig`、`settingsData`、`AppState`、`userMsgOptIn` 等多处状态。
- 集成 `ThemePicker`、`ModelPicker`、`OutputStylePicker`、`LanguagePicker`、`SearchBox`、`Select`。
- 配置项既可能写磁盘（`saveGlobalConfig`、`updateSettingsForSource`），也可能只改当前 session 的 AppState。

`src/components/mcp/MCPSettings.tsx:21-375` 的核心是把 `AppState.mcp.clients` 和 agent 声明的 MCP server 合并成统一视图模型：

- `extractAgentMcpServers(agentDefinitions.allAgents)` 收集 agent 维度 MCP 配置，见 `src/components/mcp/MCPSettings.tsx:49`。
- 对 `sse` / `http` transport 用 `ClaudeAuthProvider` + `getSessionIngressAuthToken()` 判定 authenticated 状态，见 `src/components/mcp/MCPSettings.tsx:78-81`。
- 根据 `viewState` 在 `MCPListPanel`、`MCPStdioServerMenu`、`MCPRemoteServerMenu`、`MCPToolListView`、`MCPToolDetailView`、`MCPAgentServerMenu` 之间切换，见 `src/components/mcp/MCPSettings.tsx:187-375`。

`src/components/agents/AgentEditor.tsx:30-175` 和 `src/components/agents/new-agent-creation/CreateAgentWizard.tsx:26-90` 则覆盖 agent 生命周期：

- 编辑已有 agent：通过 `getActualAgentFilePath()` 和 `updateAgentFile()` 改写 agent markdown 文件，并同步刷新 `AppState.agentDefinitions`，见 `src/components/agents/AgentEditor.tsx:42-89`。
- 创建 agent：wizard step 顺序是 `Location -> Method -> Generate -> Type -> Prompt -> Description -> Tools -> Model -> Color -> [Memory] -> Confirm`，见 `src/components/agents/new-agent-creation/CreateAgentWizard.tsx:52-69`。
- `src/components/agents/generateAgent.ts:26-187` 会调用 `queryModelWithoutStreaming()` 生成 agent JSON，必要时追加 `AGENT_MEMORY_INSTRUCTIONS`，再 `jsonParse()` 成结构化结果并打埋点。
- `src/components/agents/agentFileUtils.ts:20-260` 用 markdown frontmatter 序列化 agent，字段包括 `name`、`description`、`tools`、`model`、`effort`、`color`、`memory`。
- `src/components/agents/validateAgent.ts:12-98` 会校验 agentType 格式、重复名、tools 合法性和 system prompt 长度。

### 9. 终端设计系统与选择器

`src/components/design-system/ThemeProvider.tsx:43-159` 提供了几个重要约束：

- 默认 theme 为 `dark`，即使 provider 缺失也能工作。
- `themeSetting` 和 `currentTheme` 分离，支持 `auto`。
- 在 `feature('AUTO_THEME')` 打开时，会动态 import `watchSystemTheme()` 监听终端主题变化，见 `src/components/design-system/ThemeProvider.tsx:65-73`。
- 暴露 `useTheme()`、`useThemeSetting()`、`usePreviewTheme()` 以支撑预览与保存。

`src/components/CustomSelect/select.tsx:192-260` 则实现了终端场景下的复合选择器：

- 既支持普通 option，也支持 `type: 'input'` 的输入式 option。
- 内部维护 `inputValues: Map`，支持异步 initialValue 更新。
- props 允许 `onOpenEditor`、`onImagePaste`、`pastedContents`、`onRemoveImage`，因此它不是只读列表，而是“可编辑的菜单项”。

## 关键代码路径与文件引用

### 1. 入口与 Provider 链

- `src/replLauncher.tsx:12-20`：REPL 启动时动态加载 `App` 与 `REPL`。
- `src/components/App.tsx:19-49`：顶层包裹 `FpsMetricsProvider` / `StatsProvider` / `AppStateProvider`。
- `src/state/AppState.tsx:37-98`：创建 store、接入 settings change、挂上 mailbox/voice provider。
- `src/state/AppState.tsx:142-198`：`useAppState()` / `useAppStateMaybeOutsideOfProvider()` 用 `useSyncExternalStore` 精确订阅。
- `src/state/AppStateStore.ts:89-230`：`AppState` 结构定义。
- `src/state/AppStateStore.ts:456-540`：默认状态初始化。

### 2. REPL 对组件目录的核心依赖

- `src/screens/REPL.tsx:54-58`：导入 `PermissionRequest`、`PromptInput`。
- `src/screens/REPL.tsx:154-156`：导入 `Messages`、`TaskListV2`、`TeammateViewHeader`。
- `src/screens/REPL.tsx:207-219`：导入 `ExitFlow`、`SessionBackgroundHint`、`IdeOnboardingDialog`、`EffortCallout`、`RemoteCallout`。
- `src/screens/REPL.tsx:243-254`：导入 `SandboxPermissionRequest`、`SandboxViolationExpandedView`、`LspRecommendationMenu`、`PluginHintMenu`、`DesktopUpsellStartup`。
- `src/screens/REPL.tsx:277-282`：导入 `DevBar`、`FullscreenLayout`。

### 3. 消息渲染主链

- `src/components/Messages.tsx:93-169`：brief 模式过滤。
- `src/components/Messages.tsx:307-338`：非虚拟化消息 cap 与 `computeSliceStart()`。
- `src/components/Messages.tsx:341-741`：`MessagesImpl` 主流程。
- `src/components/Messages.tsx:379-541`：normalize / grouping / collapse / lookups。
- `src/components/Messages.tsx:624`：`MessageRow` 渲染。
- `src/components/Messages.tsx:700`：切到 `VirtualMessageList`。
- `src/components/Messages.tsx:741-779`：`Messages` 的 `React.memo` 与 `shouldRenderStatically()`。
- `src/components/MessageRow.tsx:1-260`：单条 renderable message 的动态/静态策略。
- `src/components/Message.tsx:82-433`：按 message type 分派到具体块组件。
- `src/components/MessageResponse.tsx:10-55`：tool response 的 `⎿` 外壳和 nested response 去重。

### 4. 输入与交互控制

- `src/components/PromptInput/PromptInput.tsx:194-236`：主输入组件 props 和外部依赖面。
- `src/components/PromptInput/PromptInput.tsx:357-1112`：history、suggestion、typeahead、swarm banner 等 hook 接入。
- `src/components/PromptInput/PromptInput.tsx:1326`：外部编辑器修改 prompt。
- `src/components/PromptInput/PromptInput.tsx:1516-1567`：权限模式切换。
- `src/components/PromptInput/PromptInput.tsx:1621`：图片剪贴板读取。
- `src/components/PromptInput/PromptInput.tsx:2122-2168`：按局部状态切换各类 modal/dialog。
- `src/components/PromptInput/PromptInput.tsx:2245-2274`：底部 queued commands 和 footer 渲染。

### 5. 权限审批

- `src/components/permissions/PermissionRequest.tsx:47-80`：tool -> permission component 分发。
- `src/components/permissions/PermissionRequest.tsx:88-126`：`ToolUseConfirm` 数据结构。
- `src/components/permissions/PermissionRequest.tsx:128-190`：通知文案、Esc/interrupt、超时提醒。
- `src/components/permissions/FileEditPermissionRequest/FileEditPermissionRequest.tsx`
- `src/components/permissions/FileWritePermissionRequest/FileWritePermissionRequest.tsx`
- `src/components/permissions/BashPermissionRequest/BashPermissionRequest.tsx`
- `src/components/permissions/FilesystemPermissionRequest/FilesystemPermissionRequest.tsx`
- `src/components/permissions/SkillPermissionRequest/SkillPermissionRequest.tsx`

### 6. 任务、spinner 与后台工作流

- `src/components/TaskListV2.tsx:30-242`：任务概要、owner activity、截断策略。
- `src/components/Spinner.tsx:62-282`：主 spinner、brief spinner、teammate tree、task expansion。
- `src/components/tasks/BackgroundTasksDialog.tsx:123-220`：任务筛选、排序、teammate/leader 条目构造。
- `src/components/tasks/BackgroundTasksDialog.tsx:227-299`：键盘导航、kill/foreground/exit teammate view。
- `src/components/tasks/BackgroundTasksDialog.tsx:384-394`：workflow / monitor MCP detail dialog 分流。

### 7. Settings / MCP / Agents / Design System

- `src/components/Settings/Settings.tsx:22-129`：Settings tabs 和 Esc 焦点管理。
- `src/components/Settings/Config.tsx:1-260`：配置页的状态与磁盘设置改写。
- `src/components/mcp/MCPSettings.tsx:21-375`：MCP 服务器和工具浏览状态机。
- `src/components/agents/AgentEditor.tsx:30-175`：agent 编辑、写盘、AppState 同步。
- `src/components/agents/new-agent-creation/CreateAgentWizard.tsx:26-90`：agent 创建向导 step pipeline。
- `src/components/agents/generateAgent.ts:26-187`：调用模型生成 agent 定义。
- `src/components/agents/agentFileUtils.ts:20-260`：agent markdown frontmatter 序列化和文件读写路径规则。
- `src/components/agents/validateAgent.ts:12-98`：agent 校验逻辑。
- `src/components/design-system/ThemeProvider.tsx:43-159`：主题状态、auto theme watcher。
- `src/components/CustomSelect/select.tsx:192-260`：终端选择器的输入/图片/外部编辑器能力。

## 依赖与外部交互

### 1. 内部依赖面

`src/components` 与以下内部层高度耦合：

- `src/state/*`：几乎所有主组件都直接 `useAppState()`。
- `src/hooks/*`：输入、历史、搜索、任务、IDE、remote session、typeahead 等能力绝大部分通过 hook 注入。
- `src/tasks/*`：后台任务 UI 与任务状态类型、stop/kill/foreground 行为强绑定。
- `src/tools/*`：权限审批、tool result 渲染、agent tool、MCP tool 等都依赖工具定义。
- `src/utils/*`：消息规整、collapse、permissions、config、model、theme、image、prompt editor、session restore 等工具函数被广泛复用。
- `src/services/*`：MCP auth、analytics/growthbook、tips、PromptSuggestion、compact、notifier 等服务会直接影响 UI 分支。
- `src/ink/*`：不是 DOM/浏览器组件，而是建立在自定义 Ink 渲染器之上的终端 UI。

### 2. 外部交互与协议

代码里可以明确看到以下外部交互：

- 文件系统：
  - `src/components/agents/agentFileUtils.ts` 用 `fs/promises` 创建目录、写入、删除 agent markdown 文件。
  - `src/components/PromptInput/PromptInput.tsx` 可调外部编辑器、缓存图片、保存粘贴内容。
- 终端环境：
  - `src/components/design-system/ThemeProvider.tsx` 读取终端主题并在 `AUTO_THEME` feature 下监听变化。
  - `src/components/Spinner.tsx`、`src/components/TaskListV2.tsx`、`src/components/VirtualMessageList.tsx` 大量依赖 terminal rows/columns。
- 模型 API：
  - `src/components/agents/generateAgent.ts` 调 `queryModelWithoutStreaming()` 生成 agent 配置。
- MCP：
  - `src/components/mcp/MCPSettings.tsx` 明确支持 `stdio`、`sse`、`http`、`claudeai-proxy` 四类 transport。
  - 认证状态依赖 `ClaudeAuthProvider` 与 session ingress token。
- IDE / remote / bridge：
  - `PromptInput`、`REPL`、`Settings/Config` 会读取 IDE 连接状态、bridge 状态和 remote session 状态。
- 埋点与 feature flag：
  - 多个组件使用 `logEvent()`、`getFeatureValue_CACHED_MAY_BE_STALE()` 和 `bun:bundle` 的 `feature()` 做行为切分。

### 3. 配置、脚本、测试的当前可证实事实

在这份仓库快照里，我只基于代码与文件树做事实确认，结论如下：

- 仓库根目录只看到 `src/`、`Docs/`、`.ops/`、`.cron/`、`.git/` 等目录，没有看到项目级 `package.json`、`tsconfig*.json`、`bunfig.toml`、`vitest.config.*`、`jest.config.*`、`eslint.config.*`、`biome.json*` 等清单文件。
- 也没有找到标准命名的 `*.test.*` 或 `*.spec.*` 测试文件。
- 因此，这份研究只能把“代码实现事实”建立在当前快照上，不能反推出完整的构建、lint、测试矩阵。
- 反过来说，`src/components` 又明显依赖 Bun feature flag、React Compiler 产物形态和自定义 Ink 运行时，这进一步说明当前仓库更像裁剪后的源码/产物快照，而非完整可直接构建的包根。

## 风险、边界与改进建议

### 1. 风险

- `REPL`、`Messages`、`PromptInput` 都是超大组件，职责交叉严重。`Messages` 同时处理 normalize、grouping、collapse、streaming、cap、虚拟滚动和搜索；`PromptInput` 同时处理输入、对话框路由、权限模式、图片粘贴、历史和建议。这种结构的回归风险很高。
- `AppState` 范围过大，导致许多组件直接依赖共享状态大对象；虽然 `useSyncExternalStore` + selector 已经在控制刷新，但 state 语义仍然容易耦合。
- 权限审批路径依赖中心化 `switch(tool)` 映射。新增 tool 时，如果忘记更新 `permissionComponentForTool()`，UI 会退回 fallback，容易出现行为不一致。
- `Messages` 与 `VirtualMessageList` 的内存/滚动优化非常手工，包括 UUID anchor、sticky prompt、height cache、search index warm-up、HEADROOM 等；这类逻辑很容易在大 transcript、compaction、regrouping 下出边界问题。
- `BackgroundTasksDialog` 和 `Spinner` 都有 feature-gated 的 workflow/monitor teammate 分支，且依赖动态 `require()`；如果不同 build flag 组合缺少回归测试，死分支很容易失真。
- agent 编辑/创建直接写 markdown frontmatter 文件，`agentType`、`filename`、`source`、`plugin` 的组合规则比较多，存在路径冲突、内存指令遗漏、来源判定混乱等风险。

### 2. 边界

- 本报告没有把 `README`、`Docs`、其他 markdown 当作研究依据。
- 本报告只覆盖 `src/components` 及其必要代码上下文，不把整个仓库的服务实现细节展开到每个 util/service 文件。
- 由于仓库快照缺失项目级清单与测试文件，本报告无法对“构建命令、测试命令、CI 规则、lint 规则”做强结论。
- 当前文件大多是编译后可读产物，行号对应的是当前快照，不一定对应上游原始源码行号。

### 3. 改进建议

- 把 `Messages` 拆成“消息预处理流水线”和“渲染层”两部分。前者可抽成独立纯函数模块，便于为 grouping/collapse/slice/brief 模式写单测。
- 把 `PromptInput` 拆成“输入编辑器”“底栏建议/状态”“局部弹窗路由”三层，减少 props 面和状态分叉。
- 给 `PermissionRequest` 引入 tool 侧自描述渲染接口，逐步替代中心化 `switch(tool)`。
- 为 `VirtualMessageList` 增加针对以下边界的自动化测试：compaction 后 anchor 稳定、超长消息搜索定位、sticky prompt 恢复、`warmSearchIndex()` 之后的增量命中。
- 为 `AgentEditor`/`agentFileUtils` 增加序列化-反序列化一致性测试，重点覆盖：`tools: undefined`、`tools: ['*']`、`memory`、`effort`、plugin/custom agent 路径差异。
- 为 feature-gated 组件增加最少一层构建矩阵验证，至少覆盖 `AUTO_THEME`、`KAIROS_BRIEF`、`WORKFLOW_SCRIPTS`、`MONITOR_TOOL`、`VOICE_MODE` 这些直接改变组件树的分支。
- 如果这份仓库今后仍以“裁剪快照”形式维护，建议在代码层补一份轻量元信息（例如 build/runtime assumptions），否则仅靠组件目录很难还原完整运行条件。
