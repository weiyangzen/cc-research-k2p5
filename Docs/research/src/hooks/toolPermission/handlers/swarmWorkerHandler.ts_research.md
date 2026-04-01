# swarmWorkerHandler.ts 深度研究文档

## 1. 场景与职责

### 1.1 定位
`swarmWorkerHandler.ts` 是 Claude Code **Agent Swarm（代理集群）**架构中的权限处理组件，专门服务于**Swarm Worker**（集群工作节点）。它实现了工作节点向 Leader 节点转发权限请求的机制。

### 1.2 核心职责
- **Swarm 环境检测**: 检查当前是否运行在 swarm worker 模式
- **Classifier 预检**: 在转发到 Leader 之前，先尝试本地 classifier 自动批准
- **权限请求转发**: 通过 Mailbox 将权限请求发送给 Leader
- **异步响应处理**: 注册回调等待 Leader 的审批响应
- **状态可视化**: 设置 pending 状态指示器，显示等待 Leader 审批的 UI

### 1.3 使用场景
- **多 Agent 协作**: 一个 Leader 节点协调多个 Worker 节点
- **分布式任务**: Worker 执行子任务时需要权限，由 Leader 统一审批
- **权限集中管理**: 所有权限决策集中在 Leader，Worker 只负责执行

---

## 2. 功能点目的

### 2.1 Swarm 权限流程

```
┌─────────────┐                    ┌─────────────┐
│ Swarm Worker │                    │   Leader    │
│  (本文件)    │                    │  (审批节点)  │
└──────┬──────┘                    └──────┬──────┘
       │                                  │
       ▼                                  │
┌─────────────────┐                       │
│ 1. 检查是否启用  │                       │
│    Agent Swarms │                       │
└─────────────────┘                       │
       │                                  │
       ▼                                  │
┌─────────────────┐                       │
│ 2. 尝试 Classifier│                     │
│    自动批准      │                       │
└─────────────────┘                       │
       │                                  │
       ├─ 批准 ──> 直接执行，不打扰 Leader  │
       │                                  │
       ▼ 未批准                            │
┌─────────────────┐                       │
│ 3. 创建权限请求  │                       │
│    注册回调     │                       │
└─────────────────┘                       │
       │                                  │
       ▼                                  │
┌─────────────────┐                       │
│ 4. 通过 Mailbox │ ─────────────────────>│
│    发送请求     │    permission_request  │
└─────────────────┘                       │
       │                                  │
       ▼                                  ▼
┌─────────────────┐              ┌─────────────────┐
│ 5. 显示等待指示器│              │ 6. 显示权限对话框 │
│    (pending...) │              │    等待用户审批   │
└─────────────────┘              └─────────────────┘
       │                                  │
       │                                  ▼
       │                         ┌─────────────────┐
       │                         │ 7. 用户审批/拒绝 │
       │                         └─────────────────┘
       │                                  │
       ▼                                  │
┌─────────────────┐                       │
│ 8. 接收响应回调 │ <─────────────────────│
│    继续执行     │    permission_response│
└─────────────────┘                       │
```

### 2.2 与 Coordinator Handler 的区别

| 特性 | swarmWorkerHandler | coordinatorHandler |
|------|-------------------|-------------------|
| 使用场景 | Swarm Worker | Coordinator Worker |
| 自动化检查 | Classifier 预检 | Hooks + Classifier |
| 失败处理 | 转发到 Leader | 降级到交互式 |
| 用户交互 | 无（由 Leader 处理） | 可能（降级后） |
| 通信机制 | Mailbox | 直接返回 |

### 2.3 与 Interactive Handler 的区别

| 特性 | swarmWorkerHandler | interactiveHandler |
|------|-------------------|-------------------|
| 使用场景 | Swarm Worker | Main Agent |
| UI 显示 | 等待指示器 | 完整对话框 |
| 决策来源 | Leader 用户 | 本地用户/Bridge/Channel |
| 并发处理 | 单源（Leader） | 多源竞速 |

---

## 3. 具体技术实现

### 3.1 类型定义

```typescript
type SwarmWorkerPermissionParams = {
  ctx: PermissionContext
  description: string
  pendingClassifierCheck?: PendingClassifierCheck | undefined
  updatedInput: Record<string, unknown> | undefined
  suggestions: PermissionUpdate[] | undefined
}
```

### 3.2 核心函数流程

```typescript
async function handleSwarmWorkerPermission(
  params: SwarmWorkerPermissionParams,
): Promise<PermissionDecision | null>
```

**执行流程：**

```
开始
  │
  ▼
┌─────────────────────────┐
│ 检查 Agent Swarms 启用   │
│ isAgentSwarmsEnabled()  │
│ && isSwarmWorker()      │
└─────────────────────────┘
  │
  ├─ 未启用 ──> 返回 null (使用其他 handler)
  │
  ▼
┌─────────────────────────┐
│ 尝试 Classifier 自动批准 │
│ (BASH_CLASSIFIER flag)  │
│ ctx.tryClassifier()     │
└─────────────────────────┘
  │
  ├─ 批准 ──> 返回 allow 决策
  │
  ▼ 未批准
┌─────────────────────────┐
│ 创建权限请求             │
│ createPermissionRequest │
└─────────────────────────┘
  │
  ▼
┌─────────────────────────┐
│ 注册回调 (必须先注册)    │
│ registerPermissionCallback
└─────────────────────────┘
  │
  ▼
┌─────────────────────────┐
│ 发送请求到 Leader        │
│ sendPermissionRequestViaMailbox
└─────────────────────────┘
  │
  ▼
┌─────────────────────────┐
│ 显示 pending 指示器      │
│ setAppState({           │
│   pendingWorkerRequest  │
│ })                      │
└─────────────────────────┘
  │
  ▼
┌─────────────────────────┐
│ 等待 Leader 响应         │
│ Promise.race([           │
│   callback 响应,         │
│   abort signal           │
│ ])                      │
└─────────────────────────┘
```

### 3.3 回调注册与响应处理

```typescript
const decision = await new Promise<PermissionDecision>(resolve => {
  const { resolve: resolveOnce, claim } = createResolveOnce(resolve)
  
  // 1. 创建权限请求
  const request = createPermissionRequest({
    toolName: ctx.tool.name,
    toolUseId: ctx.toolUseID,
    input: ctx.input,
    description,
    permissionSuggestions: suggestions,
  })
  
  // 2. 注册回调（必须在发送请求之前）
  registerPermissionCallback({
    requestId: request.id,
    toolUseId: ctx.toolUseID,
    async onAllow(allowedInput, permissionUpdates, feedback, contentBlocks) {
      if (!claim()) return
      clearPendingRequest()
      
      const finalInput = allowedInput && Object.keys(allowedInput).length > 0
        ? allowedInput
        : ctx.input
      
      resolveOnce(await ctx.handleUserAllow(...))
    },
    onReject(feedback, contentBlocks) {
      if (!claim()) return
      clearPendingRequest()
      ctx.logDecision({ decision: 'reject', ... })
      resolveOnce(ctx.cancelAndAbort(feedback, undefined, contentBlocks))
    },
  })
  
  // 3. 发送请求（回调注册后）
  void sendPermissionRequestViaMailbox(request)
  
  // 4. 设置 abort 监听
  ctx.toolUseContext.abortController.signal.addEventListener('abort', () => {
    if (!claim()) return
    clearPendingRequest()
    ctx.logCancelled()
    resolveOnce(ctx.cancelAndAbort(undefined, true))
  })
})
```

**关键设计：先注册回调，再发送请求**
- 避免 Leader 响应在回调注册前到达的竞态条件
- `registerPermissionCallback` 是同步操作，确保注册完成后再发送

### 3.4 Pending 状态管理

```typescript
// 设置 pending 状态
ctx.toolUseContext.setAppState(prev => ({
  ...prev,
  pendingWorkerRequest: {
    toolName: ctx.tool.name,
    toolUseId: ctx.toolUseID,
    description,
  },
}))

// 清除 pending 状态
clearPendingRequest()  // 在 onAllow/onReject/abort 中调用
```

### 3.5 错误处理

```typescript
try {
  // ... 权限请求处理
} catch (error) {
  // 如果 swarm 权限提交失败，回退到本地处理
  logError(toError(error))
  return null  // 让调用方使用其他 handler
}
```

**降级策略：**
- Swarm 相关错误（mailbox 失败、leader 不可达等）
- 记录错误日志
- 返回 null，让调用方降级到 interactive handler

---

## 4. 关键代码路径与文件引用

### 4.1 调用链

```
useCanUseTool.ts
    │
    ▼
handleSwarmWorkerPermission()
    │
    ├──> isAgentSwarmsEnabled() ──────────┐
    │                                      ▼
    │                         src/utils/agentSwarmsEnabled.ts
    │
    ├──> isSwarmWorker() ─────────────────┐
    │                                      ▼
    │                         src/utils/swarm/permissionSync.ts
    │
    ├──> ctx.tryClassifier() ─────────────┐
    │                                      ▼
    │                         src/hooks/toolPermission/PermissionContext.ts
    │
    ├──> createPermissionRequest() ───────┐
    │   sendPermissionRequestViaMailbox() ▼
    │                         src/utils/swarm/permissionSync.ts
    │
    ├──> registerPermissionCallback() ────┐
    │                                      ▼
    │                         src/hooks/useSwarmPermissionPoller.ts
    │
    └──> ctx.handleUserAllow() ───────────┐
        ctx.cancelAndAbort()              ▼
                              src/hooks/toolPermission/PermissionContext.ts
```

### 4.2 关键依赖文件

| 文件路径 | 作用 |
|----------|------|
| `src/utils/agentSwarmsEnabled.ts` | Agent Swarm 功能开关检测 |
| `src/utils/swarm/permissionSync.ts` | 权限同步核心（创建请求、发送 mailbox） |
| `src/hooks/useSwarmPermissionPoller.ts` | 权限响应轮询和回调注册 |
| `src/hooks/toolPermission/PermissionContext.ts` | PermissionContext 定义 |
| `src/types/permissions.ts` | PendingClassifierCheck 类型 |

### 4.3 回调注册与触发流程

```
Worker 端 (本文件)
    │
    ├──> registerPermissionCallback({ requestId, onAllow, onReject })
    │       │
    │       ▼
    │   pendingCallbacks Map (module-level)
    │
    └──> sendPermissionRequestViaMailbox(request)
                │
                ▼
            Mailbox (文件系统/MCP)
                │
                ▼
Leader 端
    │
    ├──> 读取 mailbox 消息
    │
    ├──> 显示权限对话框
    │
    └──> 用户审批后发送响应到 worker mailbox
                │
                ▼
Worker 端
    │
    ├──> useSwarmPermissionPoller 轮询检测到响应
    │
    └──> processMailboxPermissionResponse()
             │
             ▼
         从 pendingCallbacks 获取回调并执行
```

---

## 5. 依赖与外部交互

### 5.1 输入依赖

| 依赖 | 来源 | 说明 |
|------|------|------|
| `PermissionContext` | 上层创建 | 包含 tool, input, toolUseContext 等 |
| `pendingClassifierCheck` | 权限预检查 | bash 命令的分类器检查元数据 |
| `Agent Swarm 配置` | 环境变量 | `CLAUDE_CODE_AGENT_ID`, `CLAUDE_CODE_AGENT_NAME` |

### 5.2 外部交互

| 交互对象 | 交互方式 | 目的 |
|----------|----------|------|
| Leader Node | Mailbox (文件/MCP) | 发送权限请求，接收审批响应 |
| Classifier API | HTTP | 本地自动批准检查 |
| AppState | React State | 设置/清除 pending 状态 |

### 5.3 环境变量

| 变量 | 用途 |
|------|------|
| `CLAUDE_CODE_AGENT_ID` | 当前 agent 的唯一标识 |
| `CLAUDE_CODE_AGENT_NAME` | 当前 agent 的名称 |
| `CLAUDE_CODE_AGENT_COLOR` | 当前 agent 的颜色（UI 显示） |
| `CLAUDE_CODE_TEAM_NAME` | 所属团队名称 |

### 5.4 Feature Flags

| Flag | 用途 |
|------|------|
| `BASH_CLASSIFIER` | 启用 bash classifier 预检 |

---

## 6. 风险、边界与改进建议

### 6.1 风险点

#### 风险 1: Leader 不可用
- **描述**: 如果 Leader 节点崩溃或网络断开，Worker 的权限请求将永远挂起
- **当前缓解**: abort signal 可以取消请求，但用户需要手动取消
- **改进建议**: 添加 Leader 心跳检测和超时降级机制

#### 风险 2: Mailbox 竞态条件
- **描述**: 虽然回调先注册再发送请求，但如果 Leader 响应极快，仍可能出现问题
- **当前缓解**: `registerPermissionCallback` 是同步的，在发送前完成
- **改进建议**: 添加请求序列号验证

#### 风险 3: 重复响应处理
- **描述**: 如果 Leader 发送重复响应，可能导致重复执行
- **当前缓解**: `claim()` 机制确保只处理第一次响应
- **潜在问题**: 重复响应会被静默忽略，但网络层可能已消耗资源

#### 风险 4: Pending 状态不一致
- **描述**: 如果回调执行中抛出异常，`clearPendingRequest` 可能未被调用
- **当前实现**: 所有回调路径都调用 `clearPendingRequest`，但异常路径可能遗漏

### 6.2 边界条件

| 边界条件 | 行为 |
|----------|------|
| Agent Swarms 未启用 | 立即返回 null |
| 不是 Swarm Worker（是 Leader） | 立即返回 null |
| Classifier 自动批准 | 直接返回 allow 决策，不打扰 Leader |
| Leader 响应超时 | 无内置超时，依赖 abort signal |
| 会话中止 | abort signal 触发，resolve 为 cancel |
| Mailbox 发送失败 | catch 错误，返回 null 降级 |
| 回调执行异常 | 可能导致 Promise 未 resolve |

### 6.3 改进建议

#### 建议 1: 添加 Leader 超时机制
```typescript
const LEADER_TIMEOUT_MS = 5 * 60 * 1000  // 5 分钟

const timeoutId = setTimeout(() => {
  if (claim()) {
    clearPendingRequest()
    resolveOnce(ctx.cancelAndAbort('Leader response timeout'))
    unregisterPermissionCallback(request.id)
  }
}, LEADER_TIMEOUT_MS)

// 在 resolve 后 clearTimeout
```

#### 建议 2: 添加 Leader 健康检查
```typescript
// 在发送请求前检查 Leader 是否活跃
const isLeaderHealthy = await checkLeaderHealth(teamName)
if (!isLeaderHealthy) {
  logForDebugging('Leader unhealthy, falling back to local handler')
  return null
}
```

#### 建议 3: 请求去重
```typescript
// 防止同一 toolUseID 的重复请求
const existingCallback = hasPermissionCallback(requestId)
if (existingCallback) {
  logForDebugging(`Duplicate permission request for ${requestId}`)
  return null
}
```

#### 建议 4: 优化 Pending 状态清理
```typescript
// 使用 try-finally 确保清理
const clearPendingRequest = (): void => { /* ... */ }

try {
  const decision = await new Promise<PermissionDecision>(resolve => {
    // ... 注册回调
  })
  return decision
} finally {
  // 确保无论如何都清理
  clearPendingRequest()
}
```

#### 建议 5: 添加更多遥测
```typescript
logEvent('tengu_swarm_permission', {
  toolName: ctx.tool.name,
  classifierAutoApproved: !!classifierResult,
  leaderResponseTimeMs: Date.now() - permissionPromptStartTimeMs,
  resolution: 'allow' | 'reject' | 'abort' | 'timeout',
})
```

### 6.4 架构改进建议

#### 建议: 统一 Worker 权限处理
当前有三种 "Worker" 权限处理方式：
1. `coordinatorHandler` - Coordinator Worker
2. `swarmWorkerHandler` - Swarm Worker
3. `interactiveHandler` - Main Agent (也处理降级)

建议抽象出统一的 `WorkerPermissionHandler` 接口：

```typescript
interface WorkerPermissionHandler {
  canHandle(context: PermissionContext): boolean
  handle(params: PermissionParams): Promise<PermissionDecision | null>
}

class SwarmWorkerHandler implements WorkerPermissionHandler {
  canHandle(ctx) { return isAgentSwarmsEnabled() && isSwarmWorker() }
  async handle(params) { /* ... */ }
}

class CoordinatorWorkerHandler implements WorkerPermissionHandler {
  canHandle(ctx) { return isCoordinatorWorker() }
  async handle(params) { /* ... */ }
}
```

---

## 7. 总结

`swarmWorkerHandler.ts` 实现了 Agent Swarm 架构中的**分布式权限审批**机制：

1. **本地预检**: 先尝试 classifier 自动批准，减少 Leader 负担
2. **集中审批**: 无法自动批准时，转发到 Leader 统一决策
3. **异步响应**: 使用 Mailbox + Callback 机制处理异步审批
4. **优雅降级**: Swarm 相关错误时回退到本地处理

理解该文件的关键是掌握 **Swarm 架构的 Leader-Worker 关系** 和 **Mailbox 异步通信模式**。
