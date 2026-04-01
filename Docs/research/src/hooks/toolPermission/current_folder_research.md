# src/hooks/toolPermission 深度研究文档

## 1. 场景与职责

### 1.1 模块定位

`src/hooks/toolPermission/` 是 Claude Code 权限系统的**核心协调层**，负责处理工具使用前的权限决策流程。该模块位于权限检查（`hasPermissionsToUseTool`）和权限 UI（`PermissionRequest` 组件）之间，充当**决策编排器**的角色。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| **多模式权限处理** | 支持 Coordinator（协调器）、Interactive（交互式）、Swarm Worker（集群工作节点）三种权限流程 |
| **异步决策竞速** | 协调 hooks、分类器、用户输入、Bridge（CCR）、Channels 等多个决策源的竞速 |
| **权限状态管理** | 创建和管理权限上下文（PermissionContext），封装权限决策的通用逻辑 |
| **遥测与日志** | 统一记录权限决策事件到 Analytics 和 OpenTelemetry |
| **队列管理** | 与 React 状态集成，管理权限请求队列（PermissionQueue） |

### 1.3 使用场景

```
┌─────────────────────────────────────────────────────────────────┐
│                        权限决策流程                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  1. hasPermissionsToUseTool()                                   │
│     └── 规则检查（allow/deny/ask）                              │
│         └── behavior === 'ask'                                  │
│             └── useCanUseTool()                                 │
│                 ├── 2. handleCoordinatorPermission()            │
│                 │   └── hooks + classifier（同步等待）          │
│                 ├── 3. handleSwarmWorkerPermission()            │
│                 │   └── classifier / mailbox 转发               │
│                 └── 4. handleInteractivePermission()            │
│                     └── 交互式对话框 + 异步竞速                 │
│                         ├── hooks（后台）                       │
│                         ├── classifier（后台）                  │
│                         ├── Bridge（CCR）                       │
│                         ├── Channels（Telegram/iMessage）       │
│                         └── 本地用户输入                        │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## 2. 功能点目的

### 2.1 PermissionContext（权限上下文）

**目的**：封装权限决策的通用逻辑，为三种 handler 提供统一的上下文操作接口。

**核心功能**：
- **决策构建**：`buildAllow()` / `buildDeny()` 创建标准化的权限决策对象
- **日志记录**：`logDecision()` / `logCancelled()` 统一记录权限事件
- **权限持久化**：`persistPermissions()` 将权限更新保存到设置
- **取消处理**：`cancelAndAbort()` 处理用户取消和中断
- **Hook 执行**：`runHooks()` 执行 PermissionRequest hooks
- **分类器调用**：`tryClassifier()` 调用 Bash 分类器（BASH_CLASSIFIER feature）
- **队列操作**：`pushToQueue()` / `removeFromQueue()` / `updateQueueItem()` 管理 UI 队列

### 2.2 Coordinator Handler

**目的**：为协调器工作节点（coordinator workers）提供同步的自动化权限检查。

**特点**：
- 在显示对话框前**同步等待** hooks 和分类器结果
- 如果自动化检查通过，直接返回决策，不显示 UI
- 如果检查失败或需要用户确认，返回 null 让调用方继续处理

### 2.3 Swarm Worker Handler

**目的**：为集群工作节点（swarm workers）提供权限转发机制。

**特点**：
- 首先尝试分类器自动批准（Bash 命令）
- 如果分类器不通过，将权限请求**转发给 Leader**  via Mailbox
- 使用 `useSwarmPermissionPoller` 监听 Leader 的响应
- 支持 `pendingWorkerRequest` 状态显示

### 2.4 Interactive Handler

**目的**：为主代理（main agent）提供完整的交互式权限体验。

**特点**：
- 将权限请求推入队列，显示 PermissionRequest 组件
- **多路竞速**：hooks、classifier、Bridge、Channels、用户输入同时竞争
- 使用 `createResolveOnce` 确保只有一个 racer 能 resolve
- 支持分类器自动批准的视觉反馈（checkmark 过渡）

### 2.5 Permission Logging

**目的**：集中化权限决策的遥测和日志记录。

**功能**：
- 区分不同来源的批准事件（user_permanent、user_temporary、hook、classifier、config）
- 区分不同来源的拒绝事件（user_abort、user_reject、hook、config）
- 代码编辑工具的 OTel 指标（按语言分类）
- 等待时间计算（仅当实际提示用户时）

## 3. 具体技术实现

### 3.1 关键数据结构

#### PermissionContext（内部对象）

```typescript
// src/hooks/toolPermission/PermissionContext.ts
interface PermissionContext {
  // 基础信息
  tool: Tool
  input: Record<string, unknown>
  toolUseContext: ToolUseContext
  assistantMessage: AssistantMessage
  messageId: string
  toolUseID: string
  
  // 日志方法
  logDecision(args: PermissionDecisionArgs, opts?: {...}): void
  logCancelled(): void
  
  // 权限持久化
  persistPermissions(updates: PermissionUpdate[]): Promise<boolean>
  
  // 取消处理
  resolveIfAborted(resolve: (decision: PermissionDecision) => void): boolean
  cancelAndAbort(feedback?: string, isAbort?: boolean, contentBlocks?: ContentBlockParam[]): PermissionDecision
  
  // Hook 执行
  runHooks(permissionMode, suggestions, updatedInput?, permissionPromptStartTimeMs?): Promise<PermissionDecision | null>
  
  // 分类器（条件编译）
  tryClassifier(pendingClassifierCheck, updatedInput): Promise<PermissionDecision | null>
  
  // 决策构建
  buildAllow(updatedInput, opts?): PermissionAllowDecision
  buildDeny(message, decisionReason): PermissionDenyDecision
  handleUserAllow(updatedInput, permissionUpdates, feedback?, permissionPromptStartTimeMs?, contentBlocks?, decisionReason?): Promise<PermissionAllowDecision>
  handleHookAllow(finalInput, permissionUpdates, permissionPromptStartTimeMs?): Promise<PermissionAllowDecision>
  
  // 队列操作
  pushToQueue(item: ToolUseConfirm): void
  removeFromQueue(): void
  updateQueueItem(patch: Partial<ToolUseConfirm>): void
}
```

#### ResolveOnce（竞速保护）

```typescript
// src/hooks/toolPermission/PermissionContext.ts
interface ResolveOnce<T> {
  resolve(value: T): void
  isResolved(): boolean
  claim(): boolean  // 原子性检查并标记
}

function createResolveOnce<T>(resolve: (value: T) => void): ResolveOnce<T> {
  let claimed = false
  let delivered = false
  return {
    resolve(value: T) {
      if (delivered) return
      delivered = true
      claimed = true
      resolve(value)
    },
    isResolved() { return claimed },
    claim() {
      if (claimed) return false
      claimed = true
      return true
    },
  }
}
```

#### ToolUseConfirm（队列项）

```typescript
// src/components/permissions/PermissionRequest.tsx
interface ToolUseConfirm<Input extends AnyObject = AnyObject> {
  assistantMessage: AssistantMessage
  tool: Tool<Input>
  description: string
  input: z.infer<Input>
  toolUseContext: ToolUseContext
  toolUseID: string
  permissionResult: PermissionDecision
  permissionPromptStartTimeMs: number
  classifierCheckInProgress?: boolean
  classifierAutoApproved?: boolean
  classifierMatchedRule?: string
  workerBadge?: WorkerBadgeProps
  onUserInteraction(): void
  onAbort(): void
  onDismissCheckmark?(): void
  onAllow(updatedInput, permissionUpdates, feedback?, contentBlocks?): void
  onReject(feedback?, contentBlocks?): void
  recheckPermission(): Promise<void>
}
```

### 3.2 关键流程

#### 3.2.1 Coordinator 流程（同步自动化）

```typescript
// src/hooks/toolPermission/handlers/coordinatorHandler.ts
async function handleCoordinatorPermission(params): Promise<PermissionDecision | null> {
  const { ctx, updatedInput, suggestions, permissionMode } = params

  try {
    // 1. 先执行 hooks（快速、本地）
    const hookResult = await ctx.runHooks(permissionMode, suggestions, updatedInput)
    if (hookResult) return hookResult

    // 2. 再执行分类器（慢速、推理——仅 Bash）
    const classifierResult = feature('BASH_CLASSIFIER')
      ? await ctx.tryClassifier?.(params.pendingClassifierCheck, updatedInput)
      : null
    if (classifierResult) return classifierResult
  } catch (error) {
    // 自动化检查失败时，fall through 到对话框
    logError(...)
  }

  // 3. 未解决，返回 null 让调用方显示对话框
  return null
}
```

#### 3.2.2 Swarm Worker 流程（Leader 转发）

```typescript
// src/hooks/toolPermission/handlers/swarmWorkerHandler.ts
async function handleSwarmWorkerPermission(params): Promise<PermissionDecision | null> {
  if (!isAgentSwarmsEnabled() || !isSwarmWorker()) return null

  const { ctx, description, updatedInput, suggestions } = params

  // 1. 先尝试分类器自动批准
  const classifierResult = feature('BASH_CLASSIFIER')
    ? await ctx.tryClassifier?.(params.pendingClassifierCheck, updatedInput)
    : null
  if (classifierResult) return classifierResult

  // 2. 转发给 Leader
  const decision = await new Promise<PermissionDecision>(resolve => {
    const { resolve: resolveOnce, claim } = createResolveOnce(resolve)

    // 创建权限请求
    const request = createPermissionRequest({
      toolName: ctx.tool.name,
      toolUseId: ctx.toolUseID,
      input: ctx.input,
      description,
      permissionSuggestions: suggestions,
    })

    // 注册回调（在发送前避免竞态）
    registerPermissionCallback({
      requestId: request.id,
      toolUseId: ctx.toolUseID,
      async onAllow(allowedInput, permissionUpdates, feedback?, contentBlocks?) {
        if (!claim()) return
        // ... resolve with allow
      },
      onReject(feedback?, contentBlocks?) {
        if (!claim()) return
        // ... resolve with deny
      },
    })

    // 发送请求到 Leader
    void sendPermissionRequestViaMailbox(request)

    // 显示等待指示器
    ctx.toolUseContext.setAppState(prev => ({
      ...prev,
      pendingWorkerRequest: { toolName: ctx.tool.name, toolUseId: ctx.toolUseID, description },
    }))

    // 监听 abort 信号
    ctx.toolUseContext.abortController.signal.addEventListener('abort', () => {
      if (!claim()) return
      resolveOnce(ctx.cancelAndAbort(undefined, true))
    })
  })

  return decision
}
```

#### 3.2.3 Interactive 流程（多路竞速）

```typescript
// src/hooks/toolPermission/handlers/interactiveHandler.ts
function handleInteractivePermission(params, resolve): void {
  const { ctx, description, result, awaitAutomatedChecksBeforeDialog, bridgeCallbacks, channelCallbacks } = params
  const { resolve: resolveOnce, isResolved, claim } = createResolveOnce(resolve)
  let userInteracted = false

  // 1. 推入队列显示对话框
  ctx.pushToQueue({
    assistantMessage: ctx.assistantMessage,
    tool: ctx.tool,
    description,
    input: displayInput,
    toolUseContext: ctx.toolUseContext,
    toolUseID: ctx.toolUseID,
    permissionResult: result,
    permissionPromptStartTimeMs,
    // ... callbacks
    onUserInteraction() {
      // 200ms 宽限期防止误触发
      if (Date.now() - permissionPromptStartTimeMs < 200) return
      userInteracted = true
      clearClassifierChecking(ctx.toolUseID)
    },
    onAbort() { /* ... */ },
    async onAllow(updatedInput, permissionUpdates, feedback?, contentBlocks?) {
      if (!claim()) return
      resolveOnce(await ctx.handleUserAllow(...))
    },
    onReject(feedback?, contentBlocks?) {
      if (!claim()) return
      resolveOnce(ctx.cancelAndAbort(feedback))
    },
    async recheckPermission() {
      if (isResolved()) return
      const freshResult = await hasPermissionsToUseTool(...)
      if (freshResult.behavior === 'allow') {
        if (!claim()) return
        resolveOnce(ctx.buildAllow(freshResult.updatedInput ?? ctx.input))
      }
    },
  })

  // 2. Bridge 竞速（CCR/claude.ai）
  if (bridgeCallbacks && bridgeRequestId) {
    bridgeCallbacks.sendRequest(bridgeRequestId, ...)
    const unsubscribe = bridgeCallbacks.onResponse(bridgeRequestId, response => {
      if (!claim()) return
      // ... resolve based on response
    })
  }

  // 3. Channel 竞速（Telegram/iMessage）
  if (feature('KAIROS') && channelCallbacks && !ctx.tool.requiresUserInteraction?.()) {
    const channelRequestId = shortRequestId(ctx.toolUseID)
    // 发送通知到所有 channel
    for (const client of channelClients) {
      client.client.notification({ method: CHANNEL_PERMISSION_REQUEST_METHOD, params })
    }
    // 注册响应回调
    channelUnsubscribe = channelCallbacks.onResponse(channelRequestId, response => {
      if (!claim()) return
      // ... resolve based on response
    })
  }

  // 4. Hooks 异步执行（如果 coordinator 没有预先执行）
  if (!awaitAutomatedChecksBeforeDialog) {
    void (async () => {
      if (isResolved()) return
      const hookDecision = await ctx.runHooks(...)
      if (!hookDecision || !claim()) return
      resolveOnce(hookDecision)
    })()
  }

  // 5. Classifier 异步执行（Bash 命令）
  if (feature('BASH_CLASSIFIER') && result.pendingClassifierCheck && !awaitAutomatedChecksBeforeDialog) {
    setClassifierChecking(ctx.toolUseID)
    void executeAsyncClassifierCheck(result.pendingClassifierCheck, signal, isNonInteractiveSession, {
      shouldContinue: () => !isResolved() && !userInteracted,
      onComplete: () => { clearClassifierChecking(ctx.toolUseID) },
      onAllow: decisionReason => {
        if (!claim()) return
        // 显示自动批准的 checkmark 过渡
        ctx.updateQueueItem({ classifierCheckInProgress: false, classifierAutoApproved: true })
        // 延迟后移除对话框
        checkmarkTransitionTimer = setTimeout(() => ctx.removeFromQueue(), getTerminalFocused() ? 3000 : 1000)
        resolveOnce(ctx.buildAllow(ctx.input, { decisionReason }))
      },
    })
  }
}
```

### 3.3 关键协议

#### PermissionQueueOps（队列操作接口）

```typescript
// src/hooks/toolPermission/PermissionContext.ts
interface PermissionQueueOps {
  push(item: ToolUseConfirm): void
  remove(toolUseID: string): void
  update(toolUseID: string, patch: Partial<ToolUseConfirm>): void
}

// React 状态桥接实现
function createPermissionQueueOps(setToolUseConfirmQueue): PermissionQueueOps {
  return {
    push(item) { setToolUseConfirmQueue(queue => [...queue, item]) },
    remove(toolUseID) { setToolUseConfirmQueue(queue => queue.filter(item => item.toolUseID !== toolUseID)) },
    update(toolUseID, patch) { setToolUseConfirmQueue(queue => queue.map(item => item.toolUseID === toolUseID ? { ...item, ...patch } : item)) },
  }
}
```

#### PermissionDecisionArgs（日志参数）

```typescript
// src/hooks/toolPermission/permissionLogging.ts
type PermissionDecisionArgs =
  | { decision: 'accept'; source: PermissionApprovalSource | 'config' }
  | { decision: 'reject'; source: PermissionRejectionSource | 'config' }

type PermissionApprovalSource =
  | { type: 'hook'; permanent?: boolean }
  | { type: 'user'; permanent: boolean }
  | { type: 'classifier' }

type PermissionRejectionSource =
  | { type: 'hook' }
  | { type: 'user_abort' }
  | { type: 'user_reject'; hasFeedback: boolean }
```

## 4. 关键代码路径与文件引用

### 4.1 核心文件

| 文件 | 职责 |
|------|------|
| `src/hooks/toolPermission/PermissionContext.ts` | 创建权限上下文，封装通用决策逻辑 |
| `src/hooks/toolPermission/handlers/coordinatorHandler.ts` | Coordinator 工作节点的同步权限处理 |
| `src/hooks/toolPermission/handlers/interactiveHandler.ts` | 主代理的交互式权限处理（多路竞速） |
| `src/hooks/toolPermission/handlers/swarmWorkerHandler.ts` | Swarm Worker 的权限转发处理 |
| `src/hooks/toolPermission/permissionLogging.ts` | 权限决策的遥测和日志记录 |

### 4.2 调用方

| 文件 | 调用方式 |
|------|----------|
| `src/hooks/useCanUseTool.tsx` | 主入口，根据模式调用不同 handler |
| `src/cli/structuredIO.ts` | SDK 模式下的权限处理 |

### 4.3 被调用方/依赖

| 文件 | 功能 |
|------|------|
| `src/utils/hooks.ts` | `executePermissionRequestHooks()` - 执行 PermissionRequest Hook |
| `src/tools/BashTool/bashPermissions.ts` | `awaitClassifierAutoApproval()`, `executeAsyncClassifierCheck()` - Bash 分类器 |
| `src/utils/permissions/PermissionUpdate.ts` | `persistPermissionUpdates()`, `applyPermissionUpdates()` - 权限持久化 |
| `src/utils/swarm/permissionSync.ts` | `createPermissionRequest()`, `sendPermissionRequestViaMailbox()` - Swarm 同步 |
| `src/hooks/useSwarmPermissionPoller.ts` | `registerPermissionCallback()` - 注册 Swarm 回调 |
| `src/services/analytics/index.ts` | `logEvent()` - 分析日志 |
| `src/utils/telemetry/events.ts` | `logOTelEvent()` - OTel 遥测 |

### 4.4 相关类型定义

| 文件 | 定义 |
|------|------|
| `src/types/permissions.ts` | `PermissionDecision`, `PermissionAllowDecision`, `PermissionAskDecision`, `PermissionDenyDecision`, `PendingClassifierCheck`, `PermissionUpdate` |
| `src/utils/permissions/PermissionResult.ts` | 类型重新导出 |
| `src/utils/permissions/PermissionUpdateSchema.ts` | `PermissionUpdate` Zod Schema |
| `src/components/permissions/PermissionRequest.tsx` | `ToolUseConfirm` 类型 |

## 5. 依赖与外部交互

### 5.1 模块依赖图

```
src/hooks/toolPermission/
├── PermissionContext.ts
│   ├── imports: Tool.ts, types/permissions.ts, utils/permissions/*.ts
│   ├── utils/hooks.ts (executePermissionRequestHooks)
│   ├── tools/BashTool/bashPermissions.ts (classifier)
│   └── services/analytics/index.ts (logEvent)
├── handlers/interactiveHandler.ts
│   ├── imports: PermissionContext.ts
│   ├── bridge/bridgePermissionCallbacks.ts (Bridge 集成)
│   ├── services/mcp/channelPermissions.ts (Channel 集成)
│   └── tools/BashTool/bashPermissions.ts (classifier)
├── handlers/coordinatorHandler.ts
│   └── imports: PermissionContext.ts
├── handlers/swarmWorkerHandler.ts
│   ├── imports: PermissionContext.ts
│   ├── utils/swarm/permissionSync.ts (Swarm 同步)
│   └── hooks/useSwarmPermissionPoller.ts (回调注册)
└── permissionLogging.ts
    ├── imports: Tool.ts
    ├── services/analytics/index.ts (logEvent)
    └── utils/telemetry/events.ts (OTel)
```

### 5.2 外部系统集成

| 系统 | 集成方式 | 用途 |
|------|----------|------|
| Statsig Analytics | `logEvent()` | 权限决策分析 |
| OpenTelemetry | `logOTelEvent()` | 分布式追踪和指标 |
| Claude.ai Bridge | `bridgePermissionCallbacks` | 网页界面权限处理 |
| MCP Channels | `channelPermissions.ts` | Telegram/iMessage 权限中继 |
| Swarm Mailbox | `permissionSync.ts` | Leader-Worker 权限同步 |

### 5.3 Feature Flags

| Flag | 用途 |
|------|------|
| `BASH_CLASSIFIER` | 启用 Bash 命令分类器自动批准 |
| `TRANSCRIPT_CLASSIFIER` | 启用基于对话历史的自动模式分类器 |
| `BRIDGE_MODE` | 启用 CCR/claude.ai Bridge 集成 |
| `KAIROS` / `KAIROS_CHANNELS` | 启用 Channel 权限中继 |

## 6. 风险、边界与改进建议

### 6.1 竞态条件与 claim() 机制

**现状**：`createResolveOnce.claim()` 是防止多个 racer 同时 resolve 的核心机制。所有 handler 都在 `await` 前调用 `claim()`，有效关闭了检查窗口。

**风险**：
- `recheckPermission` 中调用 `hasPermissionsToUseTool` 后再 `claim()`，虽然注释说明这是为了匹配其他路径，但这段异步窗口理论上仍可能被其他 racer 抢占。不过 `claim()` 的原子性保证了最多只有一个成功。
- `channelUnsubscribe` 的清理逻辑在多个 racer 胜利路径中重复出现（约 6 处），虽然功能正确，但增加了维护负担和遗漏风险。

**建议**：考虑将 "清理所有远程订阅" 的逻辑封装为 `PermissionContext` 上的单一方法（如 `teardownRemoteRacers()`），减少重复代码。

### 6.2 Channel 权限的安全边界

**现状**：channel 服务器负责解析用户文本回复并发出结构化事件。CC 端不再对聊天文本做正则匹配，这避免了误触发。但注释中明确承认：一个被入侵的 channel 服务器可以伪造 `behavior: 'allow'` 事件而无需用户实际看到提示。

**风险**：
- 信任边界从终端转移到了 allowlist（`tengu_harbor_ledger`）
- 被入侵的 channel 服务器本就可以注入无限对话轮次，因此伪造批准只是"更快"而非"更强"

**建议**：
- 考虑为 channel 权限增加额外的用户确认层（如要求用户在本地终端再次确认 channel 来源的批准）
- 对高敏感操作（如 `Bash`、`Write` 到系统路径）禁用 channel 单独批准

### 6.3 Classifier 的 Grace Period 与用户交互

**现状**：`onUserInteraction` 有 200ms 的 grace period，防止用户刚开始交互时的误触发取消分类器。

**风险**：
- 200ms 是一个经验值，可能在慢速终端或高负载情况下不够
- 如果用户在 200ms 内按下箭头键，分类器会被意外取消

**建议**：
- 考虑将 grace period 增加到 300-500ms，或基于终端性能动态调整
- 记录分类器被取消的原因（用户交互 vs 超时）用于分析

### 6.4 Swarm Worker 的回调注册竞态

**现状**：`handleSwarmWorkerPermission` 在发送请求前先注册回调，避免 Leader 在回调注册前响应的竞态。

**风险**：
- 如果 `sendPermissionRequestViaMailbox` 失败（如磁盘满），回调会永远留在 registry 中（虽然会被后续的 abort 清理）
- 如果 Worker 在 Leader 响应后崩溃重启，重新启动后无法恢复之前的权限请求状态

**建议**：
- 为 registry 中的回调增加超时机制，自动清理过期的回调
- 考虑将权限请求状态持久化到磁盘，支持 Worker 重启后的状态恢复

### 6.5 错误处理与降级

**现状**：`handleCoordinatorPermission` 在自动化检查失败时 fall through 到对话框，这是安全的降级策略。

**风险**：
- 如果 hooks 或分类器持续失败，用户会反复看到对话框，体验下降
- 某些错误（如网络问题）可能被记录为 `logError`，但用户看不到诊断信息

**建议**：
- 为重复失败的自动化检查增加指数退避，避免频繁重试
- 在调试模式下，将自动化检查的错误信息显示给用户

### 6.6 内存与性能

**现状**：`handleInteractivePermission` 同时启动多个异步 racer，可能会增加内存和 CPU 使用。

**风险**：
- 每个权限请求都会创建多个 Promise 和回调
- 在高并发场景下（如批量工具调用），可能造成性能问题

**建议**：
- 监控权限系统的内存使用情况，特别是在长会话中
- 考虑对并发的权限请求数量进行限制
