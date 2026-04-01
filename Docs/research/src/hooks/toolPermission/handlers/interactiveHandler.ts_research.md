# interactiveHandler.ts 深度研究文档

## 1. 场景与职责

### 1.1 定位
`interactiveHandler.ts` 是 Claude Code 权限系统的**核心交互处理器**，负责处理**主代理（main agent）**的权限请求。它是权限处理链路中最复杂的组件，需要协调多个并发的决策源（用户、hooks、classifier、bridge、channel）。

### 1.2 核心职责
- **UI 对话框管理**: 将权限请求推送到确认队列，渲染交互式对话框
- **多源竞速处理**: 并行监听用户输入、hooks、classifier、bridge (CCR)、channel 的响应
- **决策冲突解决**: 使用 `claim()` 机制确保只有一个决策者获胜
- **状态管理**: 管理 classifier 检查指示器、用户交互标记、队列项更新

### 1.3 使用场景
- **主代理（Main Agent）**: 用户直接交互的 Claude Code 实例
- **需要用户确认的工具调用**: Bash、Edit、Write 等敏感操作
- **多设备协同**: 通过 bridge 或 channel 在手机/网页上审批

---

## 2. 功能点目的

### 2.1 多源竞速架构

```
┌─────────────────────────────────────────────────────────────┐
│                    权限请求到达                              │
└─────────────────────────────────────────────────────────────┘
                            │
        ┌───────────────────┼───────────────────┐
        ▼                   ▼                   ▼
┌──────────────┐   ┌──────────────┐   ┌──────────────┐
│   本地用户    │   │  自动化检查   │   │   远程响应    │
│  (UI 对话框)  │   │ (hooks/      │   │ (Bridge/     │
│              │   │  classifier) │   │  Channel)    │
└──────┬───────┘   └──────┬───────┘   └──────┬───────┘
       │                  │                  │
       └──────────────────┼──────────────────┘
                          ▼
              ┌─────────────────────┐
              │   claim() 竞速获胜   │
              │   (原子性检查标记)   │
              └─────────────────────┘
```

### 2.2 决策源优先级

所有决策源通过 `claim()` 机制公平竞争，先到先赢：

| 决策源 | 触发条件 | 典型延迟 |
|--------|----------|----------|
| Permission Hooks | 异步执行完成 | < 100ms |
| Bash Classifier | AI 推理完成 | 1-3s |
| 本地用户 | 点击 Allow/Reject | 用户决定 |
| Bridge (CCR) | 网页端响应 | 用户决定 |
| Channel | 手机回复 "yes abc12" | 用户决定 |
| 中止信号 | Ctrl+C / 会话取消 | 即时 |

### 2.3 Classifier 自动批准流程

```
权限对话框显示
    │
    ├──> 显示 "Classifier checking..." 指示器
    │
    ├──> 启动异步 classifier 检查
    │
    ├──> 用户交互？───是───> 取消 classifier，等待用户决策
    │
    └──> Classifier 完成？
            │
            ├─ 高置信度允许 ──> 自动批准，显示 ✓ 过渡动画
            │
            └─ 不匹配 ──> 清除指示器，等待用户决策
```

---

## 3. 具体技术实现

### 3.1 核心类型定义

```typescript
type InteractivePermissionParams = {
  ctx: PermissionContext
  description: string                                    // 工具描述
  result: PermissionDecision & { behavior: 'ask' }      // 必须是 ask 决策
  awaitAutomatedChecksBeforeDialog: boolean | undefined // 是否已等待自动化检查
  bridgeCallbacks?: BridgePermissionCallbacks           // CCR bridge 回调
  channelCallbacks?: ChannelPermissionCallbacks         // Channel 回调
}
```

### 3.2 Resolve-Once 竞速机制

```typescript
const { resolve: resolveOnce, isResolved, claim } = createResolveOnce(resolve)
```

**关键方法：**
- `claim()`: 原子性检查并标记为已解决，返回 boolean 表示是否获胜
- `isResolved()`: 检查是否已有决策者获胜
- `resolveOnce()`: 安全地调用 resolve，防止重复解决

**使用模式：**
```typescript
async onAllow(...) {
  if (!claim()) return  // 如果已有其他决策者获胜，直接返回
  // ... 执行允许逻辑
  resolveOnce(decision)
}
```

### 3.3 队列项与回调结构

```typescript
ctx.pushToQueue({
  assistantMessage: ctx.assistantMessage,
  tool: ctx.tool,
  description,
  input: displayInput,
  toolUseContext: ctx.toolUseContext,
  toolUseID: ctx.toolUseID,
  permissionResult: result,
  permissionPromptStartTimeMs,
  classifierCheckInProgress: boolean,  // 是否显示 classifier 检查中
  
  // 回调函数
  onUserInteraction() { /* 用户开始交互 */ },
  onDismissCheckmark() { /* 用户按 Esc 关闭 ✓ 动画 */ },
  onAbort() { /* 用户取消/中止 */ },
  async onAllow(updatedInput, permissionUpdates, feedback, contentBlocks) { /* 允许 */ },
  onReject(feedback?, contentBlocks?) { /* 拒绝 */ },
  async recheckPermission() { /* 重新检查权限 */ },
})
```

### 3.4 Bridge (CCR) 集成

```typescript
if (bridgeCallbacks && bridgeRequestId) {
  // 发送请求到 CCR
  bridgeCallbacks.sendRequest(
    bridgeRequestId,
    ctx.tool.name,
    displayInput,
    ctx.toolUseID,
    description,
    result.suggestions,
    result.blockedPath,
  )
  
  // 订阅响应
  const unsubscribe = bridgeCallbacks.onResponse(
    bridgeRequestId,
    response => {
      if (!claim()) return  // 竞速失败
      // 处理允许/拒绝
    }
  )
}
```

**关键设计：**
- `bridgeRequestId`: 使用 `randomUUID()` 生成唯一 ID
- 所有工具都转发到 CCR，通用模态框处理
- `cancelRequest`: 当本地先响应时，通知 CCR 关闭网页端提示

### 3.5 Channel 权限中继

```typescript
if ((feature('KAIROS') || feature('KAIROS_CHANNELS')) && channelCallbacks) {
  const channelRequestId = shortRequestId(ctx.toolUseID)  // 5字母短ID
  
  // 发送结构化通知到所有 channel 客户端
  const params: ChannelPermissionRequestParams = {
    request_id: channelRequestId,
    tool_name: ctx.tool.name,
    description,
    input_preview: truncateForPreview(displayInput),
  }
  
  for (const client of channelClients) {
    client.client.notification({
      method: CHANNEL_PERMISSION_REQUEST_METHOD,
      params,
    })
  }
}
```

**短 ID 生成：**
- 从 `toolUseID` 哈希生成 5 字母 ID（a-z 去掉 l）
- 避免生成不雅词汇（如 fuck, shit 等）
- 用户在手机上回复 "yes abc12" 格式

### 3.6 Classifier 自动批准详细流程

```typescript
if (feature('BASH_CLASSIFIER') && result.pendingClassifierCheck && !awaitAutomatedChecksBeforeDialog) {
  setClassifierChecking(ctx.toolUseID)  // 设置全局状态
  
  void executeAsyncClassifierCheck(
    result.pendingClassifierCheck,
    ctx.toolUseContext.abortController.signal,
    ctx.toolUseContext.options.isNonInteractiveSession,
    {
      shouldContinue: () => !isResolved() && !userInteracted,
      onComplete: () => { /* 清除指示器 */ },
      onAllow: (decisionReason) => {
        if (!claim()) return
        
        // 显示自动批准过渡动画
        ctx.updateQueueItem({
          classifierCheckInProgress: false,
          classifierAutoApproved: true,
          classifierMatchedRule: matchedRule,
        })
        
        // 延迟后移除对话框
        const checkmarkMs = getTerminalFocused() ? 3000 : 1000
        checkmarkTransitionTimer = setTimeout(() => {
          ctx.removeFromQueue()
        }, checkmarkMs)
        
        resolveOnce(ctx.buildAllow(ctx.input, { decisionReason }))
      },
    },
  )
}
```

**用户交互取消机制：**
```typescript
onUserInteraction() {
  const GRACE_PERIOD_MS = 200
  if (Date.now() - permissionPromptStartTimeMs < GRACE_PERIOD_MS) {
    return  // 前 200ms 忽略，防止误触
  }
  userInteracted = true
  clearClassifierChecking(ctx.toolUseID)  // 清除 classifier 检查状态
  clearClassifierIndicator()
}
```

### 3.7 Permission Hooks 异步执行

```typescript
if (!awaitAutomatedChecksBeforeDialog) {
  void (async () => {
    if (isResolved()) return
    const hookDecision = await ctx.runHooks(...)
    if (!hookDecision || !claim()) return
    // 清理其他决策者
    if (bridgeCallbacks && bridgeRequestId) {
      bridgeCallbacks.cancelRequest(bridgeRequestId)
    }
    channelUnsubscribe?.()
    ctx.removeFromQueue()
    resolveOnce(hookDecision)
  })()
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 调用链

```
useCanUseTool.ts (主入口)
    │
    ▼
handleInteractivePermission(params, resolve)
    │
    ├──> ctx.pushToQueue() ───────────────┐
    │                                      ▼
    │                         PermissionRequest.tsx (UI 渲染)
    │
    ├──> bridgeCallbacks.sendRequest() ───┐
    │                                      ▼
    │                         replBridge.ts (CCR 通信)
    │
    ├──> channelCallbacks.onResponse() ───┐
    │                                      ▼
    │                         useManageMCPConnections.ts
    │
    ├──> ctx.runHooks() ──────────────────┐
    │                                      ▼
    │                         src/utils/hooks.ts
    │
    └──> executeAsyncClassifierCheck() ───┐
                                           ▼
                             src/tools/BashTool/bashPermissions.ts
```

### 4.2 关键依赖文件

| 文件路径 | 作用 |
|----------|------|
| `src/hooks/toolPermission/PermissionContext.ts` | PermissionContext 定义 |
| `src/bridge/bridgePermissionCallbacks.ts` | BridgePermissionCallbacks 类型 |
| `src/services/mcp/channelPermissions.ts` | ChannelPermissionCallbacks, shortRequestId |
| `src/services/mcp/channelNotification.ts` | CHANNEL_PERMISSION_REQUEST_METHOD |
| `src/tools/BashTool/bashPermissions.ts` | executeAsyncClassifierCheck |
| `src/utils/classifierApprovals.ts` | classifier 状态管理 |
| `src/ink/terminal-focus-state.ts` | getTerminalFocused() |

### 4.3 重要常量

```typescript
const GRACE_PERIOD_MS = 200  // 用户交互宽限期
const checkmarkMs = getTerminalFocused() ? 3000 : 1000  // ✓ 动画显示时长
```

---

## 5. 依赖与外部交互

### 5.1 外部服务交互

| 服务 | 交互方式 | 数据流 |
|------|----------|--------|
| CCR (claude.ai) | Bridge | 发送权限请求，接收响应 |
| Channel (Telegram/iMessage) | MCP Notification | 发送结构化通知，接收回复 |
| Classifier API | HTTP API | 发送命令描述，接收分类结果 |

### 5.2 状态管理

| 状态 | 存储位置 | 更新方式 |
|------|----------|----------|
| 权限队列 | React State (AppState) | ctx.pushToQueue/removeFromQueue |
| Classifier 检查中 | Global Set + Signal | setClassifierChecking/clearClassifierChecking |
| Pending callbacks | Module-level Map | registerPermissionCallback |

### 5.3 Feature Flags

| Flag | 用途 |
|------|------|
| `BASH_CLASSIFIER` | 启用 bash classifier 自动批准 |
| `TRANSCRIPT_CLASSIFIER` | 启用 transcript classifier (YOLO 模式) |
| `KAIROS` / `KAIROS_CHANNELS` | 启用 channel 权限中继 |

---

## 6. 风险、边界与改进建议

### 6.1 风险点

#### 风险 1: 竞态条件
- **描述**: 多个决策者可能同时调用 `claim()`，虽然 `createResolveOnce` 使用原子操作，但仍需确保所有回调都正确使用 `claim()`
- **代码审查**: 当前实现中所有回调都正确使用 `claim()`，但新增回调时必须保持这一模式

#### 风险 2: 内存泄漏
- **描述**: `channelUnsubscribe` 和 `checkmarkAbortHandler` 需要在所有代码路径中清理
- **当前处理**: 在 onAllow/onReject/hook win/classifier win/recheckPermission 等 6 处都调用了 `channelUnsubscribe?.()`

#### 风险 3: Classifier 延迟
- **描述**: 如果 classifier 检查很慢，用户可能已经开始交互，但 classifier 结果稍后到达
- **缓解**: `shouldContinue()` 检查 `!userInteracted`，但窗口期仍然存在

#### 风险 4: Bridge/Channel 响应伪造
- **描述**: 恶意 channel 服务器可能伪造 "yes" 响应
- **缓解**: Channel 权限需要服务器声明 `claude/channel/permission` capability，且依赖 allowlist

### 6.2 边界条件

| 边界条件 | 行为 |
|----------|------|
| 用户快速按 Esc | `onDismissCheckmark()` 清理 timer 和 abort handler |
| 会话中止 | abort signal 触发，清理所有资源 |
| Bridge 连接断开 | `sendRequest` 失败静默处理，本地对话框仍然可用 |
| Channel 发送失败 | `.catch()` 静默处理，不阻断本地流程 |
| Classifier API 错误 | `logForDebugging` 记录，不阻断流程 |

### 6.3 改进建议

#### 建议 1: 统一超时管理
```typescript
// 当前：各组件自行管理超时
// 建议：统一的竞速超时
const TIMEOUT_MS = 5 * 60 * 1000  // 5 分钟
setTimeout(() => {
  if (claim()) {
    resolveOnce(ctx.cancelAndAbort('Permission request timed out'))
  }
}, TIMEOUT_MS)
```

#### 建议 2: 更完善的 metrics
```typescript
// 记录各决策源的响应时间
logEvent('tengu_permission_resolution', {
  toolName: ctx.tool.name,
  winner: 'user' | 'hook' | 'classifier' | 'bridge' | 'channel',
  durationMs: Date.now() - permissionPromptStartTimeMs,
  hadClassifierCheck: !!result.pendingClassifierCheck,
  classifierAutoApproved: boolean,
})
```

#### 建议 3: Channel 响应去重
```typescript
// 当前：server 解析 "yes abc12" 后发送结构化事件
// 建议：添加幂等性检查，防止重复处理
const processedRequestIds = new Set<string>()
if (processedRequestIds.has(requestId)) return
processedRequestIds.add(requestId)
```

#### 建议 4: 优化 classifier 取消
```typescript
// 当前：用户交互后 classifier 继续运行，只是结果不被使用
// 建议：主动中止 classifier API 调用
onUserInteraction() {
  classifierAbortController.abort()  // 节省 API 成本
}
```

### 6.4 代码复杂度

该文件是权限系统中最复杂的组件（536 行），建议：

1. **拆分**: 将 Bridge 和 Channel 处理拆分到单独文件
2. **抽象**: 创建统一的 "远程决策者" 抽象，Bridge 和 Channel 都实现该接口
3. **测试**: 需要大量 mock 测试覆盖各种竞态场景

---

## 7. 总结

`interactiveHandler.ts` 是 Claude Code 权限系统的**核心协调器**，它实现了：

1. **多源竞速**: 用户、hooks、classifier、bridge、channel 公平竞争
2. **优雅降级**: 任一远程服务失败都不影响本地对话框
3. **自动批准**: classifier 高置信度时自动允许，减少用户打断
4. **跨设备协同**: 支持在网页端或手机上审批权限

理解该文件的关键是掌握 `claim()` 竞速机制和**所有代码路径都必须正确清理资源**的原则。
