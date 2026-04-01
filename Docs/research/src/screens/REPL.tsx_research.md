# REPL.tsx 深度研究文档

## 1. 场景与职责

### 1.1 核心定位
REPL.tsx 是 Claude Code CLI 的**主交互界面根组件**（5005 行），承担整个终端会话的渲染与状态协调职责。它由 `replLauncher.tsx` 动态导入并挂载于 `<App>` 之下，是用户可见的"主屏幕"。组件名 REPL 即 Read-Eval-Print Loop 的缩写，准确反映了其本质：一个持续接收用户输入、调用模型/工具、输出响应的循环控制器。

### 1.2 主要职责
- **消息展示与滚动管理**：通过 `Messages` 组件渲染对话历史，支持标准滚动、全屏虚拟滚动（`FullscreenLayout` + `VirtualMessageList`）、transcript 只读模式（`Ctrl+O` 切换）
- **用户输入处理**：集成 `PromptInput` 组件，处理文本输入、图片粘贴、Vim 模式、历史搜索、斜杠命令补全
- **查询生命周期管理**：使用 `QueryGuard` 同步状态机协调 API 查询的发起、流式响应、中断、错误恢复、完成回调
- **权限与对话框调度**：集中管理 20+ 种对话框/覆盖层的焦点优先级（工具确认、沙箱权限、提示、成本阈值、空闲返回等）
- **命令执行管道**：处理即时斜杠命令（`immediate: true`）、本地 JSX 命令、排队命令、远程模式命令透传
- **会话恢复与迁移**：支持 `/resume`、fork、跨工作目录恢复，重建文件历史、权限上下文、Agent 定义
- **多模态与外部集成**：MCP 客户端合并、IDE 集成、Bridge（远程控制）、Agent Swarm、语音输入、后台会话

### 1.3 使用场景矩阵
| 场景 | 关键 Props / 状态 | 说明 |
|------|-------------------|------|
| 标准本地交互 | 默认 | 用户输入 → `handlePromptSubmit` → `query.ts` → 流式响应 |
| Transcript 模式 | `screen = 'transcript'` | 只读历史查看，支持 `less` 风格搜索 (`/`、`n`/`N`)、导出到 `$EDITOR` |
| CCR 远程模式 | `remoteSessionConfig` | `useRemoteSession` 管理 WebSocket，本地仅渲染，计算在远端 |
| SSH 模式 | `sshSession` | `useSSHSession` 通过子进程 stdin/stdout 与远程工具通信 |
| Direct Connect | `directConnectConfig` | `useDirectConnect` 连接到自托管 Claude 服务器 |
| Agent 查看模式 | `viewingAgentTaskId` | 查看 teammate 或本地 agent 的独立消息流 |
| 任务模式 | `taskListId` | `useTaskListWatcher` 自动消费任务列表并提交 |
| 主动/循环模式 | `feature('PROACTIVE')` / `feature('KAIROS')` | 自动 tick，SleepTool 驱动循环 |

---

## 2. 功能点目的

### 2.1 屏幕模式（Screen）
```typescript
// line 571
export type Screen = 'prompt' | 'transcript';
```
- **prompt**：标准交互界面，底部有 `PromptInput`，顶部是滚动消息列表
- **transcript**：通过 `Ctrl+O` 切换的只读模式。在此模式下：
  - 消息列表被冻结在切换时刻的长度（`frozenTranscriptState`）
  - 支持虚拟滚动（`VirtualMessageList`）或回退到 30 条消息的截断渲染
  - 支持 `less` 风格的搜索：`/` 打开搜索栏，`n`/`N` 跳转匹配，`q` 退出，`[` 强制 dump 到终端回滚缓冲区，`v` 用 `$EDITOR` 打开完整转录文本

### 2.2 QueryGuard：查询并发控制
替代了早期易出错的 `isLoading` + `isQueryRunning` 双状态模式：
```typescript
// lines 899-904
const queryGuard = React.useRef(new QueryGuard()).current;
const isQueryActive = React.useSyncExternalStore(queryGuard.subscribe, queryGuard.getSnapshot);
```
状态机转换：`idle → dispatching → running → idle`。`tryStart()` 原子性地检查并抢占，失败则将并发请求入队（`enqueue`），由 `useQueueProcessor` 在空闲时自动消费。

### 2.3 统一命令队列（Unified Command Queue）
所有非即时输入——用户排队消息、任务通知、桥接注入消息、权限恢复——都进入模块级队列（`src/utils/messageQueueManager.ts`）。队列按优先级 `now > next > later` 出队，React 侧通过 `useSyncExternalStore` 订阅，非 React 代码（如 `print.ts`）可直接读取。

### 2.4 消息处理管道
```
onSubmit (line 3142)
├── 即时命令拦截（immediate local-jsx commands）
├── 空闲返回检测（idle-return）
├── 远程模式透传（activeRemote.sendMessage）
├── 标准流程
│   ├── awaitPendingHooks()      // 等待 SessionStart 钩子消息
│   └── handlePromptSubmit()     // src/utils/handlePromptSubmit.ts
│       ├── processUserInput()   // 解析引用、图片、斜杠命令、bash 命令
│       └── onQuery()            // 进入 API 查询
└── onQuery (line 2855)
    ├── queryGuard.tryStart()
    ├── onQueryImpl (line 2661)
    │   ├── getToolUseContext()  // 构建工具上下文
    │   ├── for await (event of query({...}))  // src/query.ts
    │   │   └── onQueryEvent()   // 流式消息处理
    │   └── resetLoadingState()
    └── finally: queryGuard.end() + 桥接通知 + 自动恢复
```

### 2.5 工具使用确认与权限系统
- **工具确认队列**：`toolUseConfirmQueue`（line 1101），由 `useCanUseTool` hook 消费
- **沙箱权限队列**：`sandboxPermissionRequestQueue`（line 1106），处理 `WebFetchTool` 的网络访问请求
- **Leader-Worker 桥接**：`registerLeaderToolUseConfirmQueue` / `registerLeaderSetToolPermissionContext` 让 swarm leader 代理 worker 的权限决策

### 2.6 本地 JSX 命令覆盖层（toolJSX）
```typescript
// lines 1032-1039
const [toolJSX, setToolJSXInternal] = useState<{
  jsx: React.ReactNode | null;
  shouldHidePromptInput: boolean;
  shouldContinueAnimation?: true;
  showSpinner?: boolean;
  isLocalJSXCommand?: boolean;
  isImmediate?: boolean;
} | null>(null);
```
- `isLocalJSXCommand: true` 的命令（如 `/btw`、`/model`）会设置 `localJSXCommandRef`，在工具更新期间保持可见
- `isImmediate: true` 的命令可在查询运行期间执行，不阻塞主循环
- `shouldHidePromptInput` 控制是否隐藏底部输入框

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### Props（line 526）
| 字段 | 类型 | 用途 |
|------|------|------|
| `commands` | `Command[]` | 初始可用命令列表 |
| `debug` | `boolean` | 调试模式开关 |
| `initialTools` | `Tool[]` | 初始工具集（内置工具） |
| `initialMessages` | `MessageType[]` | 恢复会话时的初始消息 |
| `pendingHookMessages` | `Promise<HookResultMessage[]>` | 延迟注入的 SessionStart 钩子消息 |
| `initialFileHistorySnapshots` | `FileHistorySnapshot[]` | 恢复文件历史状态 |
| `initialContentReplacements` | `ContentReplacementRecord[]` | 恢复内容替换状态 |
| `mcpClients` | `MCPServerConnection[]` | 启动时传入的 MCP 连接 |
| `dynamicMcpConfig` | `Record<string, ScopedMcpServerConfig>` | 动态 MCP 配置 |
| `remoteSessionConfig` | `RemoteSessionConfig` | CCR 远程模式配置 |
| `directConnectConfig` | `DirectConnectConfig` | 直接连接模式配置 |
| `sshSession` | `SSHSession` | SSH 模式会话 |
| `thinkingConfig` | `ThinkingConfig` | 思考模式配置 |
| `taskListId` | `string` | 任务列表模式 ID |
| `mainThreadAgentDefinition` | `AgentDefinition` | 主线程 Agent 定义 |

#### 核心状态（节选）
```typescript
// messages: 使用 ref 同步包装，避免闭包问题（lines 1182-1222）
const [messages, rawSetMessages] = useState<MessageType[]>(initialMessages ?? []);
const messagesRef = useRef(messages);
const setMessages = useCallback((action) => {
  const prev = messagesRef.current;
  const next = typeof action === 'function' ? action(prev) : action;
  messagesRef.current = next;
  // 同步更新 userInputBaselineRef，处理占位符显示逻辑
  rawSetMessages(next);
}, []);

// 输入状态（lines 1331-1371）
const [inputValue, setInputValueRaw] = useState(() => consumeEarlyInput());
const inputValueRef = useRef(inputValue);
const setInputValue = useCallback((value: string) => {
  inputValueRef.current = value;
  setInputValueRaw(value);
  setIsPromptInputActive(value.trim().length > 0);
  // 空→非空且近期无滚动时，重新固定到底部
  if (inputValueRef.current === '' && value !== '' && Date.now() - lastUserScrollTsRef.current >= RECENT_SCROLL_REPIN_WINDOW_MS) {
    repinScroll();
  }
}, []);

// 加载状态（lines 910-916）
const [isExternalLoading, setIsExternalLoadingRaw] = React.useState(remoteSessionConfig?.hasInitialPrompt ?? false);
const isLoading = isQueryActive || isExternalLoading;
```

### 3.2 关键流程详解

#### 3.2.1 `setMessages` 的 Ref 同步模式
REPL 中最关键的一致性模式：React state 是渲染投影，ref 是事实来源。
```typescript
// line 1198
const setMessages = useCallback((action: React.SetStateAction<MessageType[]>) => {
  const prev = messagesRef.current;
  const next = typeof action === 'function' ? action(messagesRef.current) : action;
  messagesRef.current = next;
  if (next.length < userInputBaselineRef.current) {
    userInputBaselineRef.current = 0; // compact/rewind/clear 后重置
  } else if (next.length > prev.length && userMessagePendingRef.current) {
    const delta = next.length - prev.length;
    const added = prev.length === 0 || next[0] === prev[0] ? next.slice(-delta) : next.slice(0, delta);
    if (added.some(isHumanTurn)) {
      userMessagePendingRef.current = false;
    } else {
      userInputBaselineRef.current = next.length; // 桥接状态/钩子消息导致增长，提升基线
    }
  }
  rawSetMessages(next);
}, []);
```
这保证了在 `handleSpeculationAccept → onQuery` 等同步读取路径中不会拿到陈旧数据。

#### 3.2.2 `onQueryImpl` 查询实现（line 2661）
```typescript
const onQueryImpl = useCallback(async (
  messagesIncludingNewMessages,
  newMessages,
  abortController,
  shouldQuery,
  additionalAllowedTools,
  mainLoopModelParam,
  effort?
) => {
  if (shouldQuery) {
    // 1. IDE 集成准备：关闭打开的 diff
    const freshClients = mergeClients(initialMcpClients, store.getState().mcp.clients);
    void diagnosticTracker.handleQueryStart(freshClients);
    const ideClient = getConnectedIdeClient(freshClients);
    if (ideClient) void closeOpenDiffs(ideClient);
  }

  // 2. 首次真实用户消息触发 Haiku 标题生成（one-shot）
  if (!titleDisabled && !sessionTitle && !agentTitle && !haikuTitleAttemptedRef.current) {
    const firstUserMessage = newMessages.find(m => m.type === 'user' && !m.isMeta);
    const text = firstUserMessage?.type === 'user' ? getContentText(firstUserMessage.message.content) : null;
    if (text && !text.startsWith(`<${LOCAL_COMMAND_STDOUT_TAG}>`) && ...) {
      haikuTitleAttemptedRef.current = true;
      void generateSessionTitle(text, new AbortController().signal).then(title => {
        if (title) setHaikuTitle(title);
        else haikuTitleAttemptedRef.current = false;
      });
    }
  }

  // 3. 将技能命令的 allowedTools 写入 store（供 forked agent 读取）
  store.setState(prev => {
    const cur = prev.toolPermissionContext.alwaysAllowRules.command;
    if (cur === additionalAllowedTools || ...) return prev;
    return {
      ...prev,
      toolPermissionContext: {
        ...prev.toolPermissionContext,
        alwaysAllowRules: { ...prev.toolPermissionContext.alwaysAllowRules, command: additionalAllowedTools }
      }
    };
  });

  if (!shouldQuery) {
    // 手动 /compact 等不调用 API 的场景
    resetLoadingState();
    setAbortController(null);
    return;
  }

  // 4. 构建工具使用上下文（实时从 store 读取最新 MCP 状态）
  const toolUseContext = getToolUseContext(messagesIncludingNewMessages, newMessages, abortController, mainLoopModelParam);
  const { tools: freshTools, mcpClients: freshMcpClients } = toolUseContext.options;

  // 5. 加载系统提示和上下文
  const [,, defaultSystemPrompt, baseUserContext, systemContext] = await Promise.all([
    checkAndDisableBypassPermissionsIfNeeded(...),
    feature('TRANSCRIPT_CLASSIFIER') ? checkAndDisableAutoModeIfNeeded(...) : undefined,
    getSystemPrompt(freshTools, mainLoopModelParam, ...),
    getUserContext(),
    getSystemContext()
  ]);

  const systemPrompt = buildEffectiveSystemPrompt({
    mainThreadAgentDefinition,
    toolUseContext,
    customSystemPrompt,
    defaultSystemPrompt,
    appendSystemPrompt
  });
  toolUseContext.renderedSystemPrompt = systemPrompt;

  // 6. 执行查询循环
  resetTurnHookDuration();
  resetTurnToolDuration();
  resetTurnClassifierDuration();
  for await (const event of query({
    messages: messagesIncludingNewMessages,
    systemPrompt,
    userContext: { ...baseUserContext, ...getCoordinatorUserContext(freshMcpClients, ...) },
    systemContext,
    canUseTool,
    toolUseContext,
    querySource: getQuerySourceForREPL()
  })) {
    onQueryEvent(event);
  }

  // 7. 收集并上报 API 指标（ant-only）
  if ("external" === 'ant' && apiMetricsRef.current.length > 0) {
    const entries = apiMetricsRef.current;
    const ttfts = entries.map(e => e.ttftMs);
    const otpsValues = entries.map(e => {
      const delta = Math.round((e.endResponseLength - e.responseLengthBaseline) / 4);
      const samplingMs = e.lastTokenTime - e.firstTokenTime;
      return samplingMs > 0 ? Math.round(delta / (samplingMs / 1000)) : 0;
    });
    setMessages(prev => [...prev, createApiMetricsMessage({
      ttftMs: entries.length > 1 ? median(ttfts) : ttfts[0]!,
      otps: entries.length > 1 ? median(otpsValues) : otpsValues[0]!,
      isP50: entries.length > 1,
      // ...hook/tool/classifier 时长
    })]);
  }

  resetLoadingState();
  logQueryProfileReport();
  await onTurnComplete?.(messagesRef.current);
}, [...]);
```

#### 3.2.3 `onQueryEvent` 流式消息处理（line 2584）
```typescript
const onQueryEvent = useCallback((event) => {
  handleMessageFromStream(event, newMessage => {
    if (isCompactBoundaryMessage(newMessage)) {
      // 全屏模式保留 compact 前的消息用于滚动回查
      if (isFullscreenEnvEnabled()) {
        setMessages(old => [...getMessagesAfterCompactBoundary(old, { includeSnipped: true }), newMessage]);
      } else {
        setMessages(() => [newMessage]);
      }
      setConversationId(randomUUID()); // 强制 Messages 行重新挂载
      proactiveModule?.setContextBlocked(false);
    } else if (newMessage.type === 'progress' && isEphemeralToolProgress(newMessage.data.type)) {
      // 同 tool 的 ephemeral 进度消息替换而非追加，防止数组爆炸
      setMessages(oldMessages => {
        const last = oldMessages.at(-1);
        if (last?.type === 'progress' && last.parentToolUseID === newMessage.parentToolUseID && last.data.type === newMessage.data.type) {
          const copy = oldMessages.slice();
          copy[copy.length - 1] = newMessage;
          return copy;
        }
        return [...oldMessages, newMessage];
      });
    } else {
      setMessages(oldMessages => [...oldMessages, newMessage]);
    }

    // API 错误时阻塞 proactive tick，防止错误循环
    if (feature('PROACTIVE') || feature('KAIROS')) {
      if (newMessage.type === 'assistant' && 'isApiErrorMessage' in newMessage && newMessage.isApiErrorMessage) {
        proactiveModule?.setContextBlocked(true);
      } else if (newMessage.type === 'assistant') {
        proactiveModule?.setContextBlocked(false);
      }
    }
  }, newContent => {
    setResponseLength(length => length + newContent.length);
  }, setStreamMode, setStreamingToolUses, tombstonedMessage => {
    setMessages(oldMessages => oldMessages.filter(m => m !== tombstonedMessage));
    void removeTranscriptMessage(tombstonedMessage.uuid);
  }, setStreamingThinking, metrics => {
    apiMetricsRef.current.push({ ...metrics, firstTokenTime: Date.now(), lastTokenTime: Date.now(), ... });
  }, onStreamingText);
}, [...]);
```

#### 3.2.4 焦点对话框优先级调度（line 2017）
`getFocusedInputDialog()` 是一个纯函数，返回当前应该获得焦点的对话框类型。优先级从高到低：
1. `message-selector`（消息选择器，始终显示）
2. `undefined`（用户正在打字时，抑制中断类对话框）
3. `sandbox-permission`（沙箱网络权限）
4. `tool-permission`、`prompt`、`worker-sandbox-permission`、`elicitation`、`cost`、`idle-return`
5. `ultraplan-choice`、`ultraplan-launch`
6. `ide-onboarding`、`model-switch`、`undercover-callout`、`effort-callout`、`remote-callout`
7. `lsp-recommendation`、`plugin-hint`、`desktop-upsell`

关键逻辑：
```typescript
const allowDialogsWithAnimation = !toolJSX || toolJSX.shouldContinueAnimation;
if (allowDialogsWithAnimation && toolUseConfirmQueue[0]) return 'tool-permission';
```
当本地 JSX 命令覆盖层存在且未设置 `shouldContinueAnimation` 时，低优先级对话框被抑制，防止输入死锁。

#### 3.2.5 远程模式抽象（lines 1388-1422）
REPL 同时支持三种远程变体，通过统一的 `activeRemote` 接口使用：
```typescript
const remoteSession = useRemoteSession({ config: remoteSessionConfig, ... });
const directConnect = useDirectConnect({ config: directConnectConfig, ... });
const sshRemote = useSSHSession({ session: sshSession, ... });
const activeRemote = sshRemote.isRemoteMode ? sshRemote : directConnect.isRemoteMode ? directConnect : remoteSession;
```
所有远程模式共享相同的回调签名：`setMessages`、`setIsLoading`、`setToolUseConfirmQueue`、`tools`。在 `onSubmit` 中，非 `local-jsx` 的输入会直接调用 `activeRemote.sendMessage()`，本地仅负责渲染。

#### 3.2.6 后台会话切换（lines 2525-2583）
`Ctrl+B` 触发 `handleBackgroundQuery`：
1. 中止当前前台查询（`abortController?.abort('background')`）
2. 移除任务通知队列中的通知，避免前台立即重启查询
3. 构建当前消息 + 通知附件的上下文
4. 调用 `startBackgroundSession` 将会话状态转移到后台 tmux 会话

`useSessionBackgrounding` 监听前台化事件，恢复消息流和加载状态。

#### 3.2.7 Transcript 搜索实现（lines 4200-4361）
在 `screen === 'transcript'` 时：
- `/` 打开 `TranscriptSearchBar`，使用 `useSearchInput` 处理 readline 编辑
- `jumpRef`（`VirtualMessageList` 的 `JumpHandle`）驱动匹配跳转
- `useSearchHighlight` 在屏幕缓冲区上绘制高亮覆盖层
- `n`/`N` 在 `useInput` 中拦截，调用 `jumpRef.current?.nextMatch` / `prevMatch`
- 终端宽度变化时自动清空搜索状态（位置缓存失效）
- `v` 键将完整转录文本渲染到临时文件并用 `$EDITOR` 打开

### 3.3 协议与命令

#### 3.3.1 命令队列协议（`src/utils/messageQueueManager.ts`）
```typescript
export type QueuedCommand = {
  value: string | ContentBlockParam[];
  mode: PromptInputMode;
  priority?: QueuePriority; // 'now' | 'next' | 'later'
  uuid?: UUID;
  skipSlashCommands?: boolean;
  bridgeOrigin?: boolean;
  isMeta?: boolean;
  // ...
};
```
- `enqueue(command)`：用户输入默认优先级 `next`
- `enqueuePendingNotification(command)`：任务通知默认优先级 `later`
- `dequeue(filter?)`：按优先级 + FIFO 出队

#### 3.3.2 桥接消息注入协议（`src/hooks/useReplBridge.tsx`）
当 `feature('BRIDGE_MODE')` 开启时：
1. `useReplBridge` 监听 `AppState.replBridgeEnabled`
2. 初始化 WebSocket 连接（`initReplBridge`）
3. 入站消息（来自 claude.ai）通过 `enqueue` 注入，带 `bridgeOrigin: true` 和 `skipSlashCommands: true`
4. 出站消息：REPL 的 `messages` 变化时，通过 `writeMessages` 同步到远端
5. 桥接结果通知：`sendBridgeResultRef.current()` 在 turn 结束时调用，通知移动端停止 spark 动画

#### 3.3.3 沙箱权限协议（lines 2216-2310）
`sandboxAskCallback` 是 `SandboxManager` 的回调：
- **Worker 模式**：通过 mailbox 转发给 Leader（`sendSandboxPermissionRequestViaMailbox`）
- **本地模式**：加入 `sandboxPermissionRequestQueue`，渲染 `SandboxPermissionRequest` 对话框
- **桥接模式**：同时向桥接端发送 `can_use_tool` 控制请求，允许移动端用户一并审批
- 本地用户响应后，清理桥接订阅并取消远端提示

---

## 4. 关键代码路径与文件引用

### 4.1 启动与挂载路径
```
src/main.tsx
├── launchRepl(root, appProps, replProps, renderAndRun)  // src/replLauncher.tsx
│   ├── import('./components/App.js')  → <App {...appProps}>
│   └── import('./screens/REPL.js')    → <REPL {...replProps} />
└── startDeferredPrefetches()
```

### 4.2 输入处理核心链
```
REPL.tsx:onSubmit (line 3142)
├── utils/handlePromptSubmit.ts:handlePromptSubmit (line 120)
│   ├── utils/processUserInput/processUserInput.ts:processUserInput
│   │   ├── processTextPrompt      // 文本输入处理
│   │   ├── processSlashCommand    // 斜杠命令分发
│   │   └── processBashCommand     // Bash 模式 (!cmd)
│   └── onQuery callback
└── REPL.tsx:onQuery (line 2855)
    ├── query.ts:query (line 219)
    │   └── queryLoop (line 241)
    │       ├── query/config.ts:buildQueryConfig
    │       ├── services/tools/toolOrchestration.ts:runTools
    │       └── services/compact/compact.ts:buildPostCompactMessages
    └── REPL.tsx:onQueryEvent (line 2584)
        └── utils/messages.ts:handleMessageFromStream
```

### 4.3 权限与工具确认链
```
Tool.call
├── hooks/useCanUseTool.ts:canUseTool
│   └── 检查 alwaysAllowRules / permissionMode
│   └── 需要确认 → 加入 toolUseConfirmQueue
├── REPL.tsx:PermissionRequest 渲染（line 4519）
│   └── components/permissions/PermissionRequest.tsx
└── 用户响应 → resolve/reject → 继续工具调用
```

### 4.4 会话恢复链
```
ResumeConversation.tsx:onSelect (line 178)
├── utils/conversationRecovery.ts:loadConversationForResume
├── REPL.tsx:resume callback (line 1735)
│   ├── utils/conversationRecovery.ts:deserializeMessages
│   ├── utils/sessionRestore.ts:restoreSessionStateFromLog
│   ├── utils/sessionRestore.ts:restoreAgentFromSession
│   ├── utils/sessionRestore.ts:restoreWorktreeForResume
│   ├── utils/fileHistory.ts:copyFileHistoryForResume
│   └── utils/toolResultStorage.ts:reconstructContentReplacementState
└── REPL.tsx:setMessages(() => messages)
```

### 4.5 关键依赖文件索引
| 文件 | 与 REPL.tsx 的关系 |
|------|-------------------|
| `src/replLauncher.tsx` | 动态导入并挂载 REPL 的启动器 |
| `src/screens/ResumeConversation.tsx` | 会话恢复屏幕，最终渲染 `<REPL />` |
| `src/utils/handlePromptSubmit.ts` | 输入提交的核心处理函数 |
| `src/utils/processUserInput/processUserInput.ts` | 用户输入解析与命令分发管道 |
| `src/query.ts` | API 查询循环实现 |
| `src/utils/messages.ts` | 消息创建、流式处理、序列化工具 |
| `src/utils/QueryGuard.ts` | 查询并发控制状态机 |
| `src/utils/messageQueueManager.ts` | 统一命令队列（模块级 store） |
| `src/utils/queueProcessor.ts` | 队列出队与执行协调 |
| `src/hooks/useQueueProcessor.ts` | React 侧队列处理器 hook |
| `src/hooks/useCommandQueue.ts` | 订阅命令队列的 hook |
| `src/hooks/useCancelRequest.ts` | Escape/Ctrl+C 取消处理器，导入 `Screen` 类型 |
| `src/hooks/useReplBridge.tsx` | 桥接模式（远程控制）消息同步 |
| `src/hooks/useRemoteSession.ts` | CCR 远程会话 WebSocket 管理 |
| `src/hooks/useDirectConnect.ts` | 直接连接模式管理 |
| `src/hooks/useSSHSession.ts` | SSH 模式管理 |
| `src/hooks/useSessionBackgrounding.ts` | 后台会话切换 |
| `src/hooks/useCanUseTool.ts` | 工具权限检查 |
| `src/hooks/useSwarmInitialization.ts` | Agent Swarm 初始化 |
| `src/hooks/useInboxPoller.ts` | Swarm 邮箱轮询 |
| `src/hooks/useMailboxBridge.ts` | 邮箱桥接 |
| `src/hooks/useTasksV2.ts` | 任务列表 V2 |
| `src/hooks/useTaskListWatcher.ts` | 任务模式自动消费 |
| `src/components/Messages.tsx` | 消息列表渲染，导入 `Screen` 类型 |
| `src/components/MessageRow.tsx` | 单行消息渲染，导入 `Screen` 类型 |
| `src/components/CompactSummary.tsx` | 紧凑摘要，导入 `Screen` 类型 |
| `src/components/VirtualMessageList.tsx` | 虚拟滚动消息列表 |
| `src/components/PromptInput/PromptInput.tsx` | 用户输入组件 |
| `src/components/FullscreenLayout.tsx` | 全屏模式布局容器 |
| `src/components/PermissionRequest.tsx` | 工具使用确认对话框 |
| `src/state/AppStateStore.ts` | Zustand 全局状态存储 |
| `src/commands.ts` | 命令注册表与合并逻辑 |
| `src/tools.ts` | 工具注册表与合并逻辑 |

---

## 5. 依赖与外部交互

### 5.1 状态管理
- **Zustand Store** (`src/state/AppStateStore.ts`)：全局应用状态，REPL 通过 `useAppState`、`useSetAppState`、`useAppStateStore` 读写
- **模块级队列** (`src/utils/messageQueueManager.ts`)：独立于 React 的命令队列，通过 `useSyncExternalStore` 桥接
- **Ref 同步模式**：`messagesRef`、`inputValueRef`、`streamModeRef`、`abortControllerRef` 等用于在异步回调中读取最新值

### 5.2 工具系统
- **工具池构建**：`getTools()` → `useMergedTools(combinedInitialTools, mcp.tools, toolPermissionContext)` → `resolveAgentTools(mainThreadAgentDefinition, mergedTools, ...)`
- **权限上下文**：`toolPermissionContext` 存储在 AppState 中，包含 `mode`（auto/plan/default/acceptEdits）、`alwaysAllowRules`、`additionalWorkingDirectories`
- **动态刷新**：`getToolUseContext` 中的 `computeTools()` 每次调用时从 `store.getState()` 重新计算，确保 MCP 连接变化 mid-turn 能被感知

### 5.3 命令系统
- **三层合并**：`initialCommands` → `useMergedCommands(localCommands, plugins.commands)` → `useMergedCommands(..., mcp.commands)`
- **即时命令**：`immediate: true` 的 `local-jsx` 命令可在查询运行时直接执行，通过 `localJSXCommandRef` 防止被工具覆盖层清除
- **远程过滤**：`handleRemoteInit` 根据 CCR 返回的可用命令列表过滤本地命令（`REMOTE_SAFE_COMMANDS` 始终保留）

### 5.4 MCP 与 IDE 集成
- **MCPConnectionManager**（line 4564）：包裹 `FullscreenLayout`，管理动态 MCP 配置的连接生命周期
- **IDE 选择**：`useIdeSelection` 从 MCP 客户端中识别 IDE 扩展并回调 `setIDESelection`
- **IDE 日志**：`useIdeLogging` 将工具结果转发到 IDE LSP 客户端

### 5.5 Agent Swarm
- **Leader 权限桥接**：`registerLeaderToolUseConfirmQueue` / `registerLeaderSetToolPermissionContext`（lines 1177-1181, 2377-2381）
- **Worker 沙箱同步**：`sendSandboxPermissionRequestViaMailbox` / `sendSandboxPermissionResponseViaMailbox`
- **任务查看**：`viewingAgentTaskId` 切换时，`displayedMessages` 指向 agent 的独立消息数组（line 4509）

### 5.6 远程与桥接
- **REPL Bridge** (`useReplBridge`)：将本地消息同步到 claude.ai，支持 inbound 消息注入和 outbound 消息转发
- **远程会话** (`useRemoteSession`)：WebSocket 连接到 CCR，处理流式 JSON 消息和权限请求桥接
- **直接连接** (`useDirectConnect`)：WebSocket 连接到自托管服务器
- **SSH 会话** (`useSSHSession`)：通过子进程与远程 SSH 会话通信

### 5.7 分析监控
- **`logEvent`**：用户行为分析（如 `tengu_paste_text`、`tengu_concurrent_onquery_detected`）
- **`queryCheckpoint`**：查询性能剖析（`query_context_loading_start` → `query_end`）
- **`logForDebugging`**：调试日志，带级别控制
- **`apiMetricsRef`**：ant-only 的 TTFT/OTPS 指标收集

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 组件体积与认知负荷
- **风险**：5005 行的单一组件包含 150+ import、50+ useState/useRef、30+ useEffect，维护成本极高
- **代码位置**：整个文件
- **影响**：新功能添加容易引入意外交互，代码审查困难
- **缓解**：文件已通过大量自定义 hook 提取（如 `useReplBridge`、`useQueueProcessor`），但核心状态仍集中在 REPL

#### 6.1.2 QueryGuard 与外部加载状态的协调
- **风险**：`isLoading = isQueryActive || isExternalLoading` 由两个独立来源驱动。远程模式、后台会话、桥接注入都可能在 QueryGuard 不知情时设置 `isExternalLoading`
- **代码位置**：lines 910-916
- **边界**：`setIsExternalLoading` 包装器在设为 true 时重置计时引用，但如果远程和本地查询同时活跃，计时可能互相覆盖

#### 6.1.3 Ref 同步模式的双刃剑
- **风险**：`messagesRef`、`inputValueRef` 等解决了闭包问题，但打破了 React 的声明式假设。如果某个 effect 错误地依赖了 state 而非 ref，会出现状态撕裂
- **代码位置**：lines 1183, 1198, 1332
- **实例**：`onSubmit` 刻意不将 `messages` 放入 deps（line 3546 注释），但如果下游 hook 错误捕获了旧版 `onSubmit`，仍可能出问题

#### 6.1.4 焦点对话框的优先级硬编码
- **风险**：`getFocusedInputDialog`（lines 2017-2064）硬编码了 20+ 种对话框的优先级顺序，新增对话框类型时容易放错位置
- **边界**：`isPromptInputActive` 会全局抑制除 `message-selector` 外的所有中断对话框。如果用户持续打字（如粘贴大段文本），权限请求会被长时间隐藏

#### 6.1.5 长会话内存增长
- **风险**：`messages` 数组在会话期间持续增长，虽然 compact 机制会截断 API 上下文，但 REPL 的 `messages` state 仍保留完整历史（用于 transcript 回查）
- **代码位置**：`setMessages` 状态管理
- **缓解**：全屏模式下 compact 会保留滚动回查消息（`getMessagesAfterCompactBoundary`），非全屏模式直接替换为 `[boundaryMessage]`。但 ant-only 的 `useAssistantHistory` 会 prepend 旧消息，进一步增加内存

#### 6.1.6 并发 onQuery 的入队竞争
- **风险**：当 `queryGuard.tryStart()` 失败时，并发请求会被 `enqueue`。如果队列处理器和用户几乎同时提交，可能出现消息顺序错乱
- **代码位置**：lines 2869-2886
- **缓解**：`useQueueProcessor` 在 `isQueryActive === false` 且 `hasActiveLocalJsxUI === false` 时才出队，但 `dequeue` 本身不是原子操作

#### 6.1.7 桥接重复消息风险
- **风险**：`useReplBridge` 中的 `flushedUUIDsRef` 用于防止桥接重连时重复发送初始消息。但如果消息在写入 bridge 和更新 ref 之间发生重连，可能漏发或重发
- **代码位置**：`src/hooks/useReplBridge.tsx` lines 59-62

### 6.2 边界情况

#### 6.2.1 消息队列边界
- **空队列**：`useQueueProcessor` 在队列空时直接返回
- **并发入队**：`enqueue` 使用 `notifySubscribers()` 触发 React 重渲染，但 `processQueueIfReady` 中的 `dequeue` 是同步的，快速连续入队可能导致多次 effect 运行
- **优先级反转**：`now` 优先级会打断当前空闲状态，但不会中断正在运行的查询（只有 `abortController` 能中断）

#### 6.2.2 远程模式边界
- **WebSocket 断开**：`useRemoteSession` 内部处理重连，`isExternalLoading` 可能在重连期间保持 true
- **本地 JSX 命令透传**：远程模式下，非 `local-jsx` 的斜杠命令会被当作普通文本发送到远端；`local-jsx` 命令（如 `/config`）在本地执行（line 3416）
- **图片附件**：远程模式下，图片被编码为 base64 的 `ContentBlockParam` 数组发送（lines 3421-3471）

#### 6.2.3 会话恢复边界
- **跨项目恢复**：`ResumeConversation.tsx` 检查 `crossProjectCheck`，跨项目时复制命令到剪贴板
- **Coordinator 模式切换**：恢复时会话模式可能改变，需要重新加载 Agent 定义（lines 1743-1768）
- **Worktree 恢复**：`exitRestoredWorktree` + `restoreWorktreeForResume` 处理工作目录切换，fork 模式跳过（lines 1877-1892）

#### 6.2.4 Transcript 模式边界
- **搜索与宽度变化**：终端 resize 会清空搜索状态（lines 4254-4266）
- **虚拟滚动 kill switch**：`CLAUDE_CODE_DISABLE_VIRTUAL_SCROLL` 环境变量可关闭虚拟滚动，回退到 30 条截断
- **dump 模式**：`[` 键强制将所有消息渲染到终端回滚缓冲区，用于 tmux/终端原生搜索

### 6.3 改进建议

#### 6.3.1 架构层面
1. **容器组件拆分**：将 REPL 拆分为 `REPLStateProvider`（状态和回调）+ `REPLUI`（纯渲染），进一步按功能域拆分为 `QueryController`、`DialogManager`、`TranscriptController` 等子容器
2. **Effect 分组提取**：将 30+ useEffect 按功能提取为自定义 hook，如 `useIdleManagement`、`useTitleAnimation`、`useSessionLifecycle`、`useTranscriptSearch`
3. **对话框优先级重构**：将 `getFocusedInputDialog` 改为声明式优先级队列或有限状态机，避免硬编码顺序

#### 6.3.2 性能优化
1. **消息虚拟化增强**：`VirtualMessageList` 已存在，但 prompt 模式下的 `Messages` 仍可能渲染大量节点。考虑在 prompt 模式也使用虚拟滚动（当消息数 > N 时）
2. **减少 onSubmit 依赖**：当前 `onSubmit` 仍有 20+ deps。可考虑使用 reducer 模式或事件总线进一步解耦
3. **延迟加载更多子系统**：如 `useFrustrationDetection`、`useAwaySummary` 等 ant-only 功能已通过动态 require 消除，但主文件仍静态 import 了大量类型定义

#### 6.3.3 可维护性
1. **内联文档**：为 `getToolUseContext`、`onQueryImpl`、`onSubmit` 等核心回调添加更详细的 JSDoc，说明调用时机和副作用
2. **单元测试**：为 `QueryGuard`、`messageQueueManager`、`getFocusedInputDialog` 等纯逻辑添加单元测试。当前未找到针对 REPL 的测试文件
3. **错误边界**：在 `FullscreenLayout` 或 `Messages` 外层添加 React Error Boundary，防止单条消息渲染错误导致整个 REPL 崩溃

#### 6.3.4 具体代码改进示例
```typescript
// 建议：将 getFocusedInputDialog 重构为优先级队列
const DIALOG_PRIORITY: Array<{ id: FocusedInputDialog; condition: () => boolean; priority: number }> = [
  { id: 'message-selector', condition: () => isMessageSelectorVisible, priority: 100 },
  { id: 'sandbox-permission', condition: () => !!sandboxPermissionRequestQueue[0], priority: 90 },
  { id: 'tool-permission', condition: () => allowDialogsWithAnimation && !!toolUseConfirmQueue[0], priority: 80 },
  // ...
];

// 建议：提取消息处理到独立 hook
function useMessageStream({ setMessages, setResponseLength, setStreamMode, ... }) {
  return useCallback((event) => {
    // 流式消息处理逻辑
  }, [setMessages, ...]);
}
```

### 6.4 监控与调试增强建议
1. **查询生命周期时间线**：在 `onQuery` 的 `tryStart` 和 `finally` 之间记录更细粒度的时间线（用户提交 → 上下文构建 → 首 token → 最后 token → 工具执行 → 完成）
2. **内存使用监控**：长会话（>500 消息）时定期报告 `messages` 数组长度和预估内存占用
3. **队列健康监控**：记录队列深度、平均等待时间、`now` 优先级打断频率
4. **错误分类追踪**：按功能模块（查询、渲染、权限、远程、桥接）分类上报错误率

---

## 7. 附录

### 7.1 文件统计
- **总行数**：5005 行
- **主要导出**：`REPL` 组件、`Props` 类型、`Screen` 类型
- **Import 数量**：约 150+ 个（含类型与值）
- **Hook 调用**：约 60+ 个 React hook 调用

### 7.2 关键常量
```typescript
const RECENT_SCROLL_REPIN_WINDOW_MS = 3000;   // 滚动后 3s 内打字不重新固定到底部
const PROMPT_SUPPRESSION_MS = 1500;           // 打字时抑制中断对话框 1.5s
const TITLE_ANIMATION_INTERVAL_MS = 960;      // 终端标题动画帧间隔
const READ_FILE_STATE_CACHE_SIZE = 100;       // 文件状态 LRU 缓存大小
```

### 7.3 特性开关（feature flags）映射
| 开关 | 影响的功能 |
|------|-----------|
| `BRIDGE_MODE` | `useReplBridge`、桥接命令、远程控制 |
| `PROACTIVE` / `KAIROS` | 主动模式、自动 tick、SleepTool 循环 |
| `BG_SESSIONS` | 后台会话、`useSessionBackgrounding`、`claude ps` |
| `VOICE_MODE` | 语音输入集成 |
| `TRANSCRIPT_CLASSIFIER` | 自动权限模式（auto mode）分类器 |
| `MESSAGE_ACTIONS` | 消息操作（复制、编辑）快捷键 |
| `BUDDY` | 伴侣精灵（CompanionSprite） |
| `ULTRAPLAN` | Ultrareview 计划对话框 |
| `TOKEN_BUDGET` | 每轮 token 预算追踪与自动继续 |
| `COMMIT_ATTRIBUTION` | 提交归因追踪 |
| `AWAY_SUMMARY` | 离开摘要 |
| `WEB_BROWSER_TOOL` | 网页浏览器面板 |
| `AGENT_TRIGGERS` | 定时任务调度（`useScheduledTasks`） |
| `COORDINATOR_MODE` | 协调器模式 |

### 7.4 渲染结构简图
```
<AlternateScreen> (fullscreen only)
  <KeybindingSetup>
    <AnimatedTerminalTitle />
    <GlobalKeybindingHandlers />
    <VoiceKeybindingHandler /> (VOICE_MODE)
    <CommandKeybindingHandlers />
    <ScrollKeybindingHandler />
    <MessageActionsKeybindings /> (MESSAGE_ACTIONS)
    <CancelRequestHandler />
    <MCPConnectionManager>
      <FullscreenLayout>
        scrollable:
          <TeammateViewHeader />
          <Messages />
          <UserTextMessage /> (placeholder)
          {toolJSX}
          <TungstenLiveMonitor /> (ant)
          <SpinnerWithVerb /> (if loading)
          <BriefIdleStatus /> (if brief only)
        bottom:
          <PromptInput />
          {dialogs: PermissionRequest, SandboxPermissionRequest, PromptDialog, ...}
          <MessageSelector />
          <CompanionSprite /> (BUDDY)
      </FullscreenLayout>
    </MCPConnectionManager>
  </KeybindingSetup>
```

---

*文档更新时间: 2026-04-01*  
*研究范围: `src/screens/REPL.tsx` 及其直接代码依赖（调用方、被调用方、配置、脚本、测试上下文）*
