# `src/components/PromptInput` 研究

研究边界说明：本文仅基于 `src/components/PromptInput` 及其必要实现上下文中的代码、配置、测试与运行时交互做分析；没有把 README、`docs/`、`Docs/`、markdown 文档当作研究输入。

## 场景与职责

`PromptInput` 不是“底部一个输入框”，而是整个 REPL 底部交互层的编排器。它统一承接文本编辑、模式切换、历史导航、自动补全、附件占位、页脚状态、浮层/对话框、提示通知、语音注入、外部编辑器和队友/子代理切换等职责，核心主体在 `src/components/PromptInput/PromptInput.tsx:194-2338`。

它的职责边界可以概括为三层：

- 输入交互层：负责 cursor、undo buffer、粘贴占位、ghost text、高亮、快捷键、footer 选择、overlay dialog 的局部状态和渲染，见 `src/components/PromptInput/PromptInput.tsx:252-285`、`src/components/PromptInput/PromptInput.tsx:601-741`、`src/components/PromptInput/PromptInput.tsx:2172-2296`。
- 提交编排层：把“用户当前输入”翻译成 leader 提交、teammate 直发、直接消息、队列编辑恢复、prompt suggestion 接受等动作，见 `src/components/PromptInput/PromptInput.tsx:984-1105`。
- REPL 边界适配层：真正持久化的输入状态不在组件内，而在 `REPL` 持有；`PromptInput` 通过 props/回调读写这些状态，见 `src/screens/REPL.tsx:1331-1424`、`src/screens/REPL.tsx:4903-4905`。

持久状态的所有权非常明确：

- `REPL` 持有 `inputValue`、`inputMode`、`stashedPrompt`、`pastedContents`、`showBashesDialog`、`isSearchingHistory`、`isHelpOpen` 等长期状态，见 `src/screens/REPL.tsx:1331-1510`。
- `PromptInput` 只持有与当前交互帧强相关的状态，例如 `cursorOffset`、footer 选择、局部对话框开关、auto update 状态、suggestions state，见 `src/components/PromptInput/PromptInput.tsx:245-252`、`src/components/PromptInput/PromptInput.tsx:969-983`。

这也解释了为什么调用方只有一个主要入口：`REPL` 在底部渲染 `<PromptInput ... />`，并把 leader 提交、agent 提交、pastedContents、语音插入引用等全部注入进去，见 `src/screens/REPL.tsx:4903-4905`。

## 功能点目的

- 模式切换：通过 `prompt` / `bash` 两种主要输入模式改变边框、页脚、提交流向和后端处理；`!` 是 bash 模式前缀协议，见 `src/components/PromptInput/inputModes.ts:4-33`、`src/types/textInputTypes.ts:265-274`。
- 文本编辑：支持多行输入、光标移动、undo、外部注入文本、vim 模式输入组件切换，见 `src/components/PromptInput/PromptInput.tsx:252-285`、`src/components/PromptInput/PromptInput.tsx:2172-2244`、`src/utils/config.ts:231`、`src/components/PromptInput/PromptInput.tsx:2243-2244`。
- 自动补全：在 prompt/bash 模式下分别给出 slash command、文件、MCP 资源、agent、Slack channel、shell completion、ghost text 等建议，见 `src/hooks/useTypeahead.tsx:353-460`、`src/hooks/useTypeahead.tsx:910-1180`、`src/hooks/useTypeahead.tsx:1258-1375`。
- 历史导航：上/下箭头用于按模式回放历史，`ctrl+r` 进入增量搜索；历史命中不仅恢复文本，也恢复 `pastedContents` 和 mode，见 `src/hooks/useArrowKeyHistory.tsx:20-228`、`src/hooks/useHistorySearch.ts:15-290`。
- 大段粘贴与附件：长文本不直接塞满输入框，而是被折叠成占位引用；图片则转成 `[Image #N]` pill，并在提交时保持为附件，见 `src/components/PromptInput/PromptInput.tsx:1151-1235`、`src/components/PromptInput/inputPaste.ts:4-90`、`src/components/PromptInput/useMaybeTruncateInput.ts:13-57`。
- 队列回编：当 Claude 正在处理时，新 prompt/bash 输入不会丢失，而是进入统一队列；用户可用 ESC/上箭头把可编辑队列恢复到输入框继续改，见 `src/utils/handlePromptSubmit.ts:313-350`、`src/utils/messageQueueManager.ts:128-192`、`src/utils/messageQueueManager.ts:359-484`、`src/components/PromptInput/PromptInput.tsx:1256-1279`、`src/screens/REPL.tsx:2168-2184`。
- stash：允许把当前输入临时收起，执行别的命令后再恢复；这是 PromptInput 为长输入与 slash command 并存场景提供的缓冲机制，见 `src/components/PromptInput/PromptInput.tsx:783-830`、`src/components/PromptInput/PromptInput.tsx:1356-1383`、`src/screens/REPL.tsx:3328-3531`。
- prompt suggestion / speculation：空输入时可展示 forked agent 生成的建议 prompt，甚至提前在 overlay 文件系统里推演执行结果，见 `src/hooks/usePromptSuggestion.ts:15-176`、`src/services/PromptSuggestion/promptSuggestion.ts:37-220`、`src/services/PromptSuggestion/speculation.ts:58-240`。
- 页脚导航：把任务、团队、bridge、tmux、PR/voice/permission 模式等压进 footer，并用独立 keybinding context 导航，见 `src/components/PromptInput/PromptInput.tsx:1739-1864`、`src/components/PromptInput/PromptInputFooter.tsx:63-151`、`src/components/PromptInput/PromptInputFooterLeftSide.tsx:127-225`、`src/components/PromptInput/PromptInputFooterLeftSide.tsx:237-375`。
- 通知与提示：底部状态行聚合了 token warning、IDE 状态、外部编辑器 hint、voice 状态、sandbox 拦截、auto updater、memory 使用等，见 `src/components/PromptInput/Notifications.tsx:40-332`、`src/context/notifications.tsx:33-220`、`src/components/PromptInput/SandboxPromptFooterHint.tsx:7-63`。
- 多主体输入：同一个输入条既可发给 leader，也可发给当前 viewed teammate / named local agent，还支持 `@name message` 直接绕过模型写入队友邮箱，见 `src/components/PromptInput/PromptInput.tsx:1040-1097`、`src/utils/directMemberMessage.ts:3-69`、`src/screens/REPL.tsx:3548-3578`。

## 具体技术实现（关键流程/数据结构/协议/命令）

### 1. 状态持有与组件边界

`REPL` 是 PromptInput 的真实 owner。它初始化早期输入、保存 `insertTextRef`、维护 `pastedContents`、stash、help/history 状态，并把 `onSubmit` / `onAgentSubmit` 回调传入组件，见 `src/screens/REPL.tsx:1331-1424`、`src/screens/REPL.tsx:1508-1510`、`src/screens/REPL.tsx:3142-3360`。

`PromptInput` 内部只做交互层状态：

- `cursorOffset` 用于精确插入、图片 chip 选择、语音拼接和点击定位，见 `src/components/PromptInput/PromptInput.tsx:252-285`、`src/components/PromptInput/PromptInput.tsx:581-600`、`src/components/PromptInput/PromptInput.tsx:2000-2012`。
- `lastInternalInputRef` 用来区分组件内部修改和外部修改；如果输入是外部注入的，例如 STT/voice，会把 cursor 移到末尾，见 `src/components/PromptInput/PromptInput.tsx:253-265`。
- `insertTextRef.current` 暴露 `insert()` 与 `setInputWithCursor()`，供语音和其他外部调用者对当前 prompt 做“光标级”拼接，而不是整串替换，见 `src/components/PromptInput/PromptInput.tsx:266-284`。

### 2. 输入模式、占位协议与核心数据结构

核心数据结构有三个：

- `PromptInputMode`：`'prompt' | 'bash' | 'orphaned-permission' | 'task-notification'`，可编辑模式是排除 notification 之后的子集，见 `src/types/textInputTypes.ts:265-274`。
- `PastedContent`：统一表示文本/图片粘贴内容，图片还带 `mediaType`、`filename`、`dimensions`、`sourcePath`，见 `src/utils/config.ts:54-62`。
- `QueuedCommand`：统一队列项，承载文本或内容块数组、mode、优先级、pastedContents、是否跳过 slash command、消息来源、目标 agent 等，见 `src/types/textInputTypes.ts:299-358`。

输入与附件之间通过字符串占位协议连接多个模块：

- bash 模式前缀：`!command`，见 `src/components/PromptInput/inputModes.ts:4-29`。
- 文本粘贴引用：`[Pasted text #N +X lines]`。
- 图片引用：`[Image #N]`。
- 截断文本引用：`[...Truncated text #N +X lines...]`。

这些引用由 `parseReferences()` 统一解析，`expandPastedTextRefs()` 展开文本引用，图片引用保持为附件块，见 `src/history.ts:62-99`。这套协议被多个模块复用：

- PromptInput 粘贴与删除图片时维护引用与 `pastedContents` 同步，见 `src/components/PromptInput/PromptInput.tsx:1151-1200`。
- 历史记录把文本引用落盘、图片排除在 history JSON 之外，见 `src/history.ts:355-411`。
- 外部编辑器先展开，再按原内容回折叠为引用，见 `src/utils/promptEditor.ts:103-179`。
- 提交时再展开文本引用，并保留图片附件，见 `src/utils/handlePromptSubmit.ts:178-225`。

### 3. 提交流程

#### 3.1 PromptInput 内部提交前判定

`PromptInput` 的 `onSubmit()` 并不直接发请求，而是做一层 UI 语义判断，见 `src/components/PromptInput/PromptInput.tsx:984-1105`：

- 若 footer pill 处于打开态，Enter 不提交。
- 若当前在 selecting-agent 选择模式，Enter 让选择逻辑消费，不双触发提交。
- 若输入为空且 prompt suggestion 可用，会接受 suggestion；如果 speculation 已激活，则直接走 speculation accept 路径。
- 若形如 `@name message`，优先走 `sendDirectMemberMessage()`，成功后直接清空输入，不进入 leader query。
- 若正在看某个 teammate/local agent transcript，则调用 `onAgentSubmit`，不走 leader。
- 否则才调用上层 `onSubmitProp`。

#### 3.2 REPL 的提交职责

`REPL.onSubmit()` 负责真正的全局语义，包括历史记录、slash command 快路径、stash 恢复时机和 remote mode 发送，见 `src/screens/REPL.tsx:3142-3360`：

- immediate local-jsx command 在 query 进行中也能直接执行，不经过统一队列，见 `src/screens/REPL.tsx:3158-3281`。
- 直接用户输入会先写入 history；history 存的是带 mode 前缀和 pastedContents 的 display 形态，见 `src/screens/REPL.tsx:3312-3326`。
- stash 会根据“是否 slash command”“是否正在 loading”“是否 remote mode”决定立即恢复还是延后恢复，见 `src/screens/REPL.tsx:3328-3531`。
- 最终调用 `handlePromptSubmit()` 进入真正的后端处理链，见 `src/screens/REPL.tsx:3490-3519`。

#### 3.3 `handlePromptSubmit` 到 `processUserInput`

`handlePromptSubmit()` 是 PromptInput/REPL 与 query 引擎之间的桥，见 `src/utils/handlePromptSubmit.ts:120-386`：

- 先按 `[Image #N]` 是否仍在输入中，过滤 orphan image，见 `src/utils/handlePromptSubmit.ts:178-185`。
- 先展开文本引用，再记录粘贴统计埋点，见 `src/utils/handlePromptSubmit.ts:213-225`。
- 若是 loading 状态，则只允许 prompt/bash 入队；可中断的工具会被 abort，然后把 `QueuedCommand` 推入统一队列，见 `src/utils/handlePromptSubmit.ts:313-350`。
- 若不是 loading，则也会构造一个单元素 `QueuedCommand`，统一走 `executeUserInput()`，从而让图片缩放、attachments、queue 语义在 direct submit 和 queued submit 上完全一致，见 `src/utils/handlePromptSubmit.ts:356-386`。

`executeUserInput()` 再把所有 queue item 串行送入 `processUserInput()`，第一条命令才携带 attachments、IDE 选择和 pastedContents，避免一个 turn 内重复注入上下文，见 `src/utils/handlePromptSubmit.ts:396-580`。

`processUserInput()` / `processUserInputBase()` 做最终分流，见 `src/utils/processUserInput/processUserInput.ts:103-220`、`src/utils/processUserInput/processUserInput.ts:281-589`：

- 对数组型输入先统一缩放/标准化图片块，见 `src/utils/processUserInput/processUserInput.ts:306-345`。
- 从 `pastedContents` 提取图片，必要时落盘到 image cache 供后续工具/CLI 引用，见 `src/utils/processUserInput/processUserInput.ts:351-360`。
- 如果命中 ultraplan 关键词，会把普通 prompt 重写为 `/ultraplan ...` slash command，见 `src/utils/processUserInput/processUserInput.ts:470-493`。
- `mode === 'bash'` 走 `processBashCommand()`，slash 开头走 `processSlashCommand()`，其他普通 prompt 走 `processTextPrompt()`，见 `src/utils/processUserInput/processUserInput.ts:516-589`。

### 4. 自动补全、历史、队列编辑与 placeholder

#### 4.1 自动补全

`useTypeahead()` 是 PromptInput 最复杂的被调方之一，见 `src/hooks/useTypeahead.tsx:353-460`、`src/hooks/useTypeahead.tsx:910-1180`：

- prompt 模式下支持 mid-input slash command ghost text。
- bash 模式下支持 shell history ghost text 和 shell completion。
- 文件补全与 MCP resource/agent suggestion 被统一成 `SuggestionItem`，由 `PromptInputFooterSuggestions` 渲染，见 `src/components/PromptInput/PromptInputFooterSuggestions.tsx:9-280`。
- 通过 `useRegisterOverlay('autocomplete', ...)` 和 `Autocomplete` keybinding context，确保 ESC/上下键先消费 autocomplete，再交给其他 handler，见 `src/hooks/useTypeahead.tsx:1258-1279`。

值得注意的是，这里仍有一个明确的技术债：`PromptInput` 还没有把 `handleKeyDown` 直接透传给文本输入容器，因此 `useTypeahead` 仍在用 `useInput` 做 backward-compat bridge，源码里已经标了 TODO，见 `src/hooks/useTypeahead.tsx:1364-1374`。

#### 4.2 历史

历史分两条：

- 上/下箭头由 `useArrowKeyHistory()` 管，特点是按块加载 history、保留 draft、支持 mode filter、第二次上翻后提示 `ctrl+r` 搜索，见 `src/hooks/useArrowKeyHistory.tsx:12-228`。
- `ctrl+r` 由 `useHistorySearch()` 管，特点是保存原输入/光标/mode/pastedContents，反向异步扫描 history，并显式 `return()` 关闭 async generator，避免文件描述符泄漏，见 `src/hooks/useHistorySearch.ts:15-290`。

history 的底层存储协议在 `src/history.ts`：

- `getHistory()` 只读当前项目，并把当前 session 项排在前面，见 `src/history.ts:182-210`。
- `addToPromptHistory()` 对小文本 inline 存储，对大文本只存 hash 并异步落盘，对图片完全跳过 history 文件，见 `src/history.ts:355-409`。

#### 4.3 队列编辑与 placeholder

统一队列在 `src/utils/messageQueueManager.ts`：

- `enqueue()` / `dequeue()` 维护模块级队列和优先级 `now/next/later`，见 `src/utils/messageQueueManager.ts:123-192`、`src/types/textInputTypes.ts:276-294`。
- `isQueuedCommandEditable()` 与 `isQueuedCommandVisible()` 把“能编辑”和“能显示”分开；channel message 可以显示但不能回编，见 `src/utils/messageQueueManager.ts:353-375`。
- `popAllEditable()` 会把队列中的所有可编辑项与当前 input 合并，并恢复图片，见 `src/utils/messageQueueManager.ts:421-484`，对应 PromptInput 侧调用在 `src/components/PromptInput/PromptInput.tsx:1256-1279`。

placeholder 也不是纯文案：

- 正在看 teammate 时显示 `Message @name…`。
- 有可编辑队列时显示 `Press up to edit queued messages`。
- 首次使用时才从 example command cache 给 onboarding 示例。

见 `src/components/PromptInput/usePromptInputPlaceholder.ts:22-76`。

### 5. 粘贴、图片、外部编辑器与语音

#### 5.1 文本/图片粘贴

PromptInput 的两条粘贴路径分别是：

- `onImagePaste()`：创建 `PastedContent(type=image)`，同步缓存路径、后台落盘、插入 `[Image #N]`，见 `src/components/PromptInput/PromptInput.tsx:1151-1183`、`src/utils/imageStore.ts:15-79`。
- `onTextPaste()`：清理 ANSI/CR/TAB，必要时从 `!` 自动识别 bash mode，大于阈值或超过显示行数时生成 `[Pasted text #N +X lines]` 占位，见 `src/components/PromptInput/PromptInput.tsx:1201-1235`。

此外，`useMaybeTruncateInput()` 会对极长输入做一次性截断，把中段内容搬到 `pastedContents` 中，避免 Ink 因超高布局持续重绘，见 `src/components/PromptInput/useMaybeTruncateInput.ts:13-57`、`src/components/PromptInput/inputPaste.ts:4-90`。

图片粘贴依赖系统命令和原生模块：

- macOS 优先走 `image-processor-napi` 读取 NSPasteboard；失败再回退 `osascript`，见 `src/utils/imagePaste.ts:96-184`。
- Linux 依赖 `xclip` / `wl-paste`，Windows 依赖 PowerShell，见 `src/utils/imagePaste.ts:31-85`、`src/utils/imagePaste.ts:186-220`。

#### 5.2 外部编辑器

`chat:externalEditor` 由 PromptInput 触发，真正实现是 `editPromptInEditor()`：

- 先展开文本引用。
- 把内容写入临时文件。
- 通过 `$EDITOR` 启动 GUI/terminal editor。
- 返回后如果 pasted text 原样还在，则重新折叠回引用。

见 `src/components/PromptInput/PromptInput.tsx:1320-1354`、`src/utils/promptEditor.ts:137-188`。编辑器命令还对 `code`/`subl` 自动追加等待参数，见 `src/utils/promptEditor.ts:15-19`。

#### 5.3 语音

语音链路并没有绕开 PromptInput，而是把 PromptInput 当作一个“可编程文本缓冲区”：

- `useVoiceIntegration()` 通过 `insertTextRef` 读取当前 cursor，把 interim transcript 插在 prefix/suffix 之间，见 `src/hooks/useVoiceIntegration.tsx:152-218`、`src/hooks/useVoiceIntegration.tsx:250-340`。
- 它还会防止 stale PromptInput target 在隐藏/失焦后继续吞输入，见 `src/hooks/useVoiceIntegration.tsx:468-530`。
- PromptInput 则把 interim 区间转成 dim highlight，见 `src/components/PromptInput/PromptInput.tsx:674-682`。

### 6. footer、overlay、对话框与通知

footer 是 PromptInput 交互的一半：

- `PromptInputFooter` 负责 inline/fullscreen 两种 suggestion 呈现方式；fullscreen 下 suggestion 不在 footer 内渲染，而是通过 overlay context portal 到 clipped bottom slot 之外，见 `src/components/PromptInput/PromptInputFooter.tsx:123-145`、`src/context/promptOverlayContext.tsx:1-124`。
- `PromptInputFooterLeftSide` 组合了 mode、permission mode、tasks、teams、tmux、PR、voice warmup、history search input 等提示，见 `src/components/PromptInput/PromptInputFooterLeftSide.tsx:127-225`、`src/components/PromptInput/PromptInputFooterLeftSide.tsx:237-375`。
- `PromptInputQueuedCommands` 在 prompt 上方预览队列，并对 task notification 做行数截断和 idle notification 过滤，见 `src/components/PromptInput/PromptInputQueuedCommands.tsx:16-116`。
- `PromptInputStashNotice` 在 stash 存在时只做一个轻量标记，见 `src/components/PromptInput/PromptInputStashNotice.tsx:8-24`。

PromptInput 还会通过早返回切换多个对话框/浮层：

- `BackgroundTasksDialog`、`TeamsDialog`、`QuickOpenDialog`、`GlobalSearchDialog`、`HistoryPicker`、`ModelPicker`、`FastModePicker`、`ThinkingToggle`、`BridgeDialog` 等都由 PromptInput 自身开关，见 `src/components/PromptInput/PromptInput.tsx:1701-1728`、`src/components/PromptInput/PromptInput.tsx:2013-2125`。
- auto-mode opt-in dialog 则通过 `useSetPromptOverlayDialog()` 在 fullscreen 时 portal 渲染，见 `src/components/PromptInput/PromptInput.tsx:2118-2123`、`src/context/promptOverlayContext.tsx:97-124`。

通知系统也是跨模块的：

- `useNotifications()` 管理当前通知和等待队列，支持 `immediate`、fold、invalidate，见 `src/context/notifications.tsx:33-220`。
- `Notifications` 组件把 prompt 相关通知聚合成单一底部区域，包括 IDE 状态、token compact warning、subscription overage、apiKeyHelper slow、外部编辑器 hint、voice indicator、sandbox footer hint 等，见 `src/components/PromptInput/Notifications.tsx:55-332`。

## 关键代码路径与文件引用

### 目标目录内

| 文件 | 角色 | 关键位置 |
| --- | --- | --- |
| `src/components/PromptInput/PromptInput.tsx` | 主编排器，负责输入、提交前判断、页脚导航、dialog early return、文本/图片粘贴、stash、undo、voice/highlight | `194-285`, `508-741`, `984-1235`, `1256-1388`, `1658-2140`, `2172-2338` |
| `src/components/PromptInput/inputModes.ts` | `!` 前缀与 prompt/bash mode 协议 | `4-33` |
| `src/components/PromptInput/inputPaste.ts` | 超长文本截断与 `[...Truncated text #N ...]` 占位协议 | `4-90` |
| `src/components/PromptInput/useMaybeTruncateInput.ts` | 首次超长输入的自动截断 hook | `13-57` |
| `src/components/PromptInput/usePromptInputPlaceholder.ts` | placeholder 选择策略 | `25-76` |
| `src/components/PromptInput/PromptInputFooter.tsx` | footer 主布局；fullscreen overlay 输出点 | `63-151` |
| `src/components/PromptInput/PromptInputFooterLeftSide.tsx` | mode/tasks/teams/history-search/voice 等左侧提示 | `127-225`, `237-375` |
| `src/components/PromptInput/PromptInputFooterSuggestions.tsx` | 自动补全菜单渲染 | `9-18`, `213-280` |
| `src/components/PromptInput/PromptInputQueuedCommands.tsx` | 队列预览 | `16-116` |
| `src/components/PromptInput/PromptInputStashNotice.tsx` | stash 提示条 | `8-24` |
| `src/components/PromptInput/Notifications.tsx` | prompt 区域通知聚合 | `40-332` |
| `src/components/PromptInput/useSwarmBanner.ts` | swarm / teammate / standalone agent 顶部 banner | `34-145` |
| `src/components/PromptInput/useShowFastIconHint.ts` | `/fast` 图标提示只在本 session 首次展示 | `3-30` |
| `src/components/PromptInput/SandboxPromptFooterHint.tsx` | sandbox 最近拦截提示 | `7-63` |

### 调用方与上游

| 文件 | 作用 | 关键位置 |
| --- | --- | --- |
| `src/screens/REPL.tsx` | 持有 PromptInput 长期状态、leader/agent submit 回调、render 入口 | `1331-1510`, `3142-3360`, `3490-3578`, `4903-4905` |
| `src/screens/REPL.tsx` | 队列恢复到输入框时恢复图片 pastedContents | `2168-2184` |

### 被调用方与下游

| 文件 | 作用 | 关键位置 |
| --- | --- | --- |
| `src/hooks/useTypeahead.tsx` | autocomplete/ghost text/overlay keybinding | `353-460`, `910-1180`, `1258-1375` |
| `src/hooks/useArrowKeyHistory.tsx` | 上下箭头历史回放 | `20-228` |
| `src/hooks/useHistorySearch.ts` | `ctrl+r` 增量历史搜索 | `15-290` |
| `src/utils/handlePromptSubmit.ts` | 提交统一入口、入队、执行 | `120-386`, `396-580` |
| `src/utils/processUserInput/processUserInput.ts` | 最终按 mode/command 分流 | `103-220`, `281-589` |
| `src/history.ts` | 引用协议、history 存储/读取 | `62-99`, `145-210`, `355-411` |
| `src/utils/messageQueueManager.ts` | 统一命令队列与编辑恢复 | `128-192`, `359-484` |
| `src/utils/promptEditor.ts` | 外部编辑器 round-trip | `103-188` |
| `src/utils/directMemberMessage.ts` | `@name message` 直发邮箱 | `3-69` |
| `src/utils/imagePaste.ts` | 图片剪贴板采集与缩放 | `29-220` |
| `src/utils/imageStore.ts` | 图片落盘缓存 | `15-79` |
| `src/hooks/usePromptSuggestion.ts` | prompt suggestion UI 状态与埋点 | `15-176` |
| `src/services/PromptSuggestion/promptSuggestion.ts` | suggestion 生成与 suppression | `37-220` |
| `src/services/PromptSuggestion/speculation.ts` | speculation overlay 文件系统与结果注入 | `58-240` |
| `src/context/notifications.tsx` | 通知队列语义 | `33-220` |
| `src/context/promptOverlayContext.tsx` | fullscreen prompt overlay portal | `1-124` |
| `src/keybindings/schema.ts` | PromptInput 相关 action schema | `77-138` |
| `src/keybindings/defaultBindings.ts` | 默认按键映射 | `49-95`, `232-244` |

### 配置、脚本、测试观察

- 配置层面，PromptInput 明确依赖全局配置字段，如 `editorMode`、`hasUsedStash`、`queuedCommandUpHintCount`、`voiceFooterHintSeenCount`，见 `src/utils/config.ts:54-62`, `src/utils/config.ts:231`, `src/components/PromptInput/usePromptInputPlaceholder.ts:46-65`, `src/components/PromptInput/PromptInput.tsx:816-826`, `src/components/PromptInput/PromptInput.tsx:1374-1381`。
- 本目录未发现独立“脚本式”实现；和系统交互更像运行时 utility：图片读取走 `osascript/xclip/wl-paste/powershell`，tmux banner 暴露 `tmux -L <socket> a` 命令，外部编辑器直接执行 `$EDITOR`，见 `src/utils/imagePaste.ts:31-85`, `src/components/PromptInput/useSwarmBanner.ts:86-90`, `src/utils/promptEditor.ts:66-75`。
- 仓库内未发现 PromptInput 及其直接上下游的专门测试文件；检索 `*.test.*` / `*.spec.*` 未命中 PromptInput、typeahead、history、queue、paste、prompt suggestion 等链路，这是明显测试空白。

## 依赖与外部交互

### 1. 应用内依赖

- `AppState` / selectors：任务列表、bridge 状态、teamContext、promptSuggestion、speculation、fastMode、thinkingEnabled、agentNameRegistry 等大量状态都被 PromptInput 直接订阅，见 `src/components/PromptInput/PromptInput.tsx:286-337`、`src/components/PromptInput/useSwarmBanner.ts:45-145`。
- keybinding 系统：PromptInput 同时注册 `Chat`、`Help`、`Footer`、`Global`、`Autocomplete`、`HistorySearch` 等多个 context，说明它和输入框不是一层关系，而是整个底部交互域的 keybinding owner，见 `src/components/PromptInput/PromptInput.tsx:1660-1742`、`src/hooks/useTypeahead.tsx:1258-1375`、`src/hooks/useHistorySearch.ts:237-279`。
- overlay / notification context：fullscreen 模式下 suggestion 与 dialog 都通过 portal context 悬浮；通知通过全局通知队列折叠成底部一行，见 `src/context/promptOverlayContext.tsx:1-124`、`src/context/notifications.tsx:33-220`。

### 2. 文件系统与本地环境

- history 文件：PromptInput 的文本引用协议会最终落到 `history.jsonl` 和 pasted text store，见 `src/history.ts:106-145`, `src/history.ts:355-411`。
- image cache：图片会落到 `~/.claude/image-cache/<sessionId>/<id>.<ext>`，用于后续 CLI 工具引用，见 `src/utils/imageStore.ts:9-79`。
- 外部编辑器：`code -w`、`subl --wait` 等 editor override 直接调用本地编辑器，PromptInput 在编辑期间切换为“Save and close editor to continue...”边界 UI，见 `src/utils/promptEditor.ts:15-19`, `src/components/PromptInput/PromptInput.tsx:2236-2241`。

### 3. 系统命令与外部服务

- 剪贴板：依赖本机平台工具读取图片，见 `src/utils/imagePaste.ts:31-85`, `src/utils/imagePaste.ts:186-220`。
- IDE / MCP：typeahead 会把文件、MCP resource、agent 统一成 suggestion；IDE 的 at-mentioned 事件会把 `@relative/path#Lx` 插入输入，见 `src/hooks/useTypeahead.tsx:452-460`, `src/components/PromptInput/PromptInput.tsx:1281-1298`。
- remote bridge / CCR：`QueuedCommand.bridgeOrigin`、`skipSlashCommands` 和 PromptInput 中的 bridge footer / dialog 说明此输入条还要兼容远端控制客户端，见 `src/types/textInputTypes.ts:320-328`, `src/components/PromptInput/PromptInputFooter.tsx:157-188`。
- teammate / subagent：PromptInput 不仅能提问 Claude，还能把输入路由给队友或本地 agent，并通过 swarm banner 反映当前输入目标，见 `src/components/PromptInput/PromptInput.tsx:1087-1097`, `src/screens/REPL.tsx:3548-3578`, `src/components/PromptInput/useSwarmBanner.ts:34-145`。
- prompt suggestion / speculation：依赖 forked agent 和临时 overlay 文件系统，是 PromptInput 对“下一条 prompt”进行预测式辅助的后端通路，见 `src/services/PromptSuggestion/promptSuggestion.ts:125-220`, `src/services/PromptSuggestion/speculation.ts:80-117`。

## 风险、边界与改进建议

### 主要风险

- **单文件过重，耦合面太大**：`PromptInput.tsx` 超过 2300 行，同时处理输入渲染、粘贴协议、keybinding、dialog、队列回编、voice、suggestion、footer 导航；任何小改动都可能波及多个交互面，见 `src/components/PromptInput/PromptInput.tsx:194-2338`。
- **同一占位协议跨模块复制依赖**：`PromptInput`、`history`、`promptEditor`、`handlePromptSubmit`、queue pop-back 都依赖 `[Pasted text #N]` / `[Image #N]` / `Truncated text` 协议；如果 regex、格式或 ID 规则变化，没有集中 schema 保护，很容易出现历史恢复、编辑回填、附件提交不一致。
- **键盘事件桥接仍未完成迁移**：`useTypeahead` 与 `useHistorySearch` 还在靠 `useInput -> KeyboardEvent` 的 backward-compat bridge，这意味着输入事件来源存在双通道，未来改 TextInput 或 overlay 时容易出现吞键、重复处理或优先级错乱，见 `src/hooks/useTypeahead.tsx:1364-1374`, `src/hooks/useHistorySearch.ts:270-279`。
- **交互顺序高度依赖 ref 与时序**：cursor、voice transcript、queue restore、stash restore、external input detection 都依赖同步 ref 更新与 effect 顺序；这类逻辑最怕“看似无害”的重构，见 `src/components/PromptInput/PromptInput.tsx:253-265`, `src/hooks/useVoiceIntegration.tsx:250-310`, `src/screens/REPL.tsx:3328-3531`。
- **环境分支过多**：fullscreen、remote、bridge、swarm、voice、vim、prompt suggestion、speculation、quick search、history picker、tmux、undercover、brief mode 都有分支；PromptInput 的行为不是单一 TTY 场景，而是多产品态共用一个组件。

### 明确边界

- PromptInput 只负责“输入与提交前”的编排；真正 query 执行在 `handlePromptSubmit -> executeUserInput -> processUserInput -> onQuery` 链路里。
- PromptInput 只直接维护当前会话内的 `pastedContents`；历史记录、图片落盘、消息注入都在上下游模块中完成。
- PromptInput 并不拥有所有 UI：fullscreen 下 suggestion/dialog 通过 overlay context 脱离组件树下半部分显示。

### 改进建议

- **拆分主组件**：建议至少按“提交前语义”“附件/粘贴协议”“footer 与 dialog 导航”“文本高亮/通知”四块拆分 `PromptInput.tsx`，减少单文件认知负担。
- **把占位协议抽成单一 domain 模块**：把引用格式化、解析、扩展、回折叠统一封装，而不是由 `history.ts`、`promptEditor.ts`、`PromptInput.tsx`、`handlePromptSubmit.ts` 各自耦合。
- **完成 `onKeyDown` 迁移**：让 `PromptInput` / `TextInput` 正式支持 `handleKeyDown` 透传，删除 `useTypeahead` 与 `useHistorySearch` 的 `useInput` 兼容桥。
- **补测试**：至少补以下高风险链路的单元/集成测试：历史搜索恢复 `pastedContents`、队列回编恢复图片、`@name message` 直发与普通 prompt 分歧、长文本占位展开/回折叠、图片 pill 删除后的 orphan prune、stash 在 slash command/loading/remote 三种时机下的恢复语义。
- **减少 PromptInput 对 AppState 细节的直接订阅**：可以把 footer derived state、bridge 可见性、teammate mode、banner 文案等整理成 selector/hook，缩小组件订阅面和 render 依赖。

整体判断：`src/components/PromptInput` 是该仓库终端交互模型里最“富状态”的核心组件之一。它的设计目标并不是单纯提供文本输入，而是把终端中的“输入、任务、队友、附件、建议、权限、通知、远端控制”收敛到一个可持续交互的统一底部工作台里。这个目标已经实现，但代价是耦合度极高、边界分散、缺少针对性的自动化测试，后续任何重构都应优先围绕协议收敛和行为测试展开。
