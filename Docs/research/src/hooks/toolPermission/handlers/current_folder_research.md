# src/hooks/toolPermission/handlers/ 深度研究文档

## 1. 场景与职责

### 1.1 模块定位

`src/hooks/toolPermission/handlers/` 是 Claude Code 权限系统的**核心处理器目录**，负责处理工具使用前的权限检查流程。该目录包含三个专门的处理器，分别对应不同的执行模式：

| 处理器 | 文件 | 适用场景 |
|--------|------|----------|
| Coordinator Handler | `coordinatorHandler.ts` | Coordinator Worker 模式（自动化检查优先） |
| Swarm Worker Handler | `swarmWorkerHandler.ts` | Swarm Worker 模式（Leader 审批） |
| Interactive Handler | `interactiveHandler.ts` | 主代理交互式对话框模式 |

### 1.2 核心职责

1. **权限决策路由**：根据当前运行模式（Coordinator/Swarm/Interactive）选择适当的权限处理流程
2. **自动化检查协调**：管理 Hooks 和 Classifier 的异步执行
3. **多通道竞速处理**：协调本地 UI、Bridge (CCR)、Channel (Telegram/iMessage) 的权限响应
4. **状态管理与回调**：维护权限请求的生命周期，处理批准/拒绝/取消操作

### 1.3 调用入口

唯一的调用入口是 `src/hooks/useCanUseTool.tsx` 中的 `useCanUseTool` Hook，其决策流程如下：

```
hasPermissionsToUseTool() 
    ├── behavior === 'allow' → 直接允许
    ├── behavior === 'deny' → 直接拒绝
    └── behavior === 'ask' → 进入处理器链
            ├── 1. handleCoordinatorPermission() [Coordinator 模式]
            ├── 2. handleSwarmWorkerPermission() [Swarm Worker 模式]
            └── 3. handleInteractivePermission() [交互式对话框]
```

---

## 2. 功能点目的

### 2.1 handleCoordinatorPermission

**目的**：为 Coordinator Worker 提供串行化的自动化权限检查

**特点**：
- 先执行 Hooks（快速本地检查）
- 再执行 Classifier（慢速推理检查，仅 Bash）
- 两者都失败后才 fall through 到交互式对话框
- 使用 `awaitAutomatedChecksBeforeDialog` 标志控制

**返回值**：
- `PermissionDecision`：自动化检查成功，无需对话框
- `null`：需要进入后续处理流程

### 2.2 handleSwarmWorkerPermission

**目的**：为 Swarm Worker 提供向 Leader 转发权限请求的能力

**特点**：
- 先尝试 Classifier 自动批准（Bash 命令）
- 如果 Classifier 未批准，通过 Mailbox 向 Leader 发送请求
- Leader 在 UI 中审批后，Worker 通过轮询获取结果
- 支持 `pendingWorkerRequest` 状态显示

**返回值**：
- `PermissionDecision`：Classifier 自动批准或 Leader 已响应
- `null`：非 Swarm 模式或处理失败，fall through 到本地对话框

### 2.3 handleInteractivePermission

**目的**：为主代理（Main Agent）提供完整的交互式权限对话框流程

**特点**：
- 将权限请求推送到 `toolUseConfirmQueue` 显示 UI
- 同时启动多个异步 racer：
  - **Bridge (CCR)**：向 claude.ai 网页版发送请求
  - **Channel (Telegram/iMessage)**：向配置的频道发送通知
  - **Hooks**：执行权限请求 Hooks
  - **Classifier**：Bash 命令分类器自动批准
- 使用 `createResolveOnce` 确保只有一个 racer 能决议
- 支持 `onUserInteraction` 取消 Classifier 自动批准（防干扰）

**返回值**：无（通过回调 `resolve` 决议 Promise）

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 CoordinatorPermissionParams
```typescript
type CoordinatorPermissionParams = {
  ctx: PermissionContext           // 权限上下文
  pendingClassifierCheck?: PendingClassifierCheck  // 待执行的分类器检查
  updatedInput: Record<string, unknown> | undefined  // 更新后的输入
  suggestions: PermissionUpdate[] | undefined        // 权限建议
  permissionMode: string | undefined                 // 当前权限模式
}
```

#### 3.1.2 SwarmWorkerPermissionParams
```typescript
type SwarmWorkerPermissionParams = {
  ctx: PermissionContext
  description: string              // 工具描述
  pendingClassifierCheck?: PendingClassifierCheck
  updatedInput: Record<string, unknown> | undefined
  suggestions: PermissionUpdate[] | undefined
}
```

#### 3.1.3 InteractivePermissionParams
```typescript
type InteractivePermissionParams = {
  ctx: PermissionContext
  description: string
  result: PermissionDecision & { behavior: 'ask' }  // 必须是 ask 决策
  awaitAutomatedChecksBeforeDialog: boolean | undefined
  bridgeCallbacks?: BridgePermissionCallbacks       // CCR Bridge 回调
  channelCallbacks?: ChannelPermissionCallbacks     // 频道权限回调
}
```

### 3.2 关键流程

#### 3.2.1 Coordinator 处理流程
```
handleCoordinatorPermission(params)
    ├── 1. ctx.runHooks(permissionMode, suggestions, updatedInput)
    │       └── 返回决策? → 返回决策
    ├── 2. feature('BASH_CLASSIFIER')?
    │       └── ctx.tryClassifier(pendingClassifierCheck, updatedInput)
    │           └── 返回决策? → 返回决策
    └── 3. 返回 null（fall through 到对话框）
```

#### 3.2.2 Swarm Worker 处理流程
```
handleSwarmWorkerPermission(params)
    ├── isAgentSwarmsEnabled() && isSwarmWorker()?
    │       └── 否 → 返回 null
    ├── feature('BASH_CLASSIFIER')?
    │       └── ctx.tryClassifier(...)
    │           └── 返回决策? → 返回决策
    └── 转发到 Leader:
        ├── 1. createPermissionRequest({toolName, toolUseId, input, description, ...})
        ├── 2. registerPermissionCallback({requestId, toolUseId, onAllow, onReject})
        ├── 3. sendPermissionRequestViaMailbox(request)
        ├── 4. setAppState({pendingWorkerRequest: {...}})  // 显示等待状态
        └── 5. 等待 Leader 响应（通过 useSwarmPermissionPoller 轮询）
```

#### 3.2.3 Interactive 处理流程
```
handleInteractivePermission(params, resolve)
    ├── 1. createResolveOnce(resolve)  // 创建决议守卫
    ├── 2. ctx.pushToQueue({...})      // 推送到 UI 队列
    │       ├── onUserInteraction()    // 用户交互回调（取消 Classifier）
    │       ├── onAbort()              // 用户中止
    │       ├── onAllow()              // 用户允许
    │       ├── onReject()             // 用户拒绝
    │       └── recheckPermission()    // 重新检查权限
    ├── 3. Bridge 处理（如果启用）
    │       ├── bridgeCallbacks.sendRequest(...)
    │       └── bridgeCallbacks.onResponse(...) [竞速]
    ├── 4. Channel 处理（如果启用）
    │       ├── filterPermissionRelayClients(...)  // 筛选可用频道
    │       ├── notification({method: CHANNEL_PERMISSION_REQUEST_METHOD})
    │       └── channelCallbacks.onResponse(...) [竞速]
    ├── 5. Hooks 异步执行（如果未在 Coordinator 中执行）
    │       └── ctx.runHooks(...) [竞速]
    └── 6. Classifier 异步执行（Bash 且启用时）
            ├── setClassifierChecking(toolUseID)     // 设置检查中状态
            ├── executeAsyncClassifierCheck(...)
            │       ├── shouldContinue()             // 检查是否已决议
            │       ├── onComplete()                 // 清理状态
            │       └── onAllow(decisionReason)      // 自动批准
            │           ├── claim()                  // 竞速获胜?
            │           ├── setClassifierApproval()  // 记录批准
            │           ├── ctx.logDecision()        // 记录决策
            │           ├── resolveOnce(buildAllow()) // 决议
            │           └── 设置 checkmarkTransitionTimer (3s/1s 后移除对话框)
            └── .catch(error => logForDebugging(...)) // 错误不中断流程
```

### 3.3 竞速决议机制（createResolveOnce）

```typescript
type ResolveOnce<T> = {
  resolve(value: T): void      // 决议 Promise
  isResolved(): boolean        // 检查是否已决议
  claim(): boolean             // 原子性检查并标记（竞速关键）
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
      return true  // 竞速获胜
    },
  }
}
```

**使用模式**：
```typescript
async onAllow(...) {
  if (!claim()) return  // 其他 racer 已获胜，退出
  // ... 执行允许逻辑
  resolveOnce(await ctx.handleUserAllow(...))
}
```

### 3.4 协议与接口

#### 3.4.1 BridgePermissionCallbacks（CCR 通信）
```typescript
type BridgePermissionCallbacks = {
  sendRequest(requestId, toolName, input, toolUseId, description, suggestions, blockedPath): void
  sendResponse(requestId, response): void
  cancelRequest(requestId): void
  onResponse(requestId, handler): () => void  // 返回 unsubscribe
}
```

#### 3.4.2 ChannelPermissionCallbacks（频道通信）
```typescript
type ChannelPermissionCallbacks = {
  onResponse(requestId, handler): () => void
  resolve(requestId, behavior, fromServer): boolean
}
```

#### 3.4.3 Swarm Permission Request Schema
```typescript
SwarmPermissionRequest = {
  id: string                    // perm-${timestamp}-${random}
  workerId: string              // CLAUDE_CODE_AGENT_ID
  workerName: string            // CLAUDE_CODE_AGENT_NAME
  workerColor?: string          // CLAUDE_CODE_AGENT_COLOR
  teamName: string
  toolName: string
  toolUseId: string
  description: string
  input: Record<string, unknown>
  permissionSuggestions: unknown[]
  status: 'pending' | 'approved' | 'rejected'
  resolvedBy?: 'worker' | 'leader'
  resolvedAt?: number
  feedback?: string
  updatedInput?: Record<string, unknown>
  permissionUpdates?: unknown[]
  createdAt: number
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 处理器文件

| 文件 | 行数 | 导出 |
|------|------|------|
| `coordinatorHandler.ts` | 65 | `handleCoordinatorPermission`, `CoordinatorPermissionParams` |
| `swarmWorkerHandler.ts` | 159 | `handleSwarmWorkerPermission`, `SwarmWorkerPermissionParams` |
| `interactiveHandler.ts` | 536 | `handleInteractivePermission`, `InteractivePermissionParams` |

### 4.2 核心依赖文件

#### 4.2.1 上下文与类型
- `src/hooks/toolPermission/PermissionContext.ts` (388 lines)
  - `createPermissionContext()`: 创建权限上下文
  - `createResolveOnce()`: 竞速决议守卫
  - `PermissionContext`: 上下文类型定义
  - `PermissionQueueOps`: 队列操作接口

- `src/hooks/toolPermission/permissionLogging.ts` (238 lines)
  - `logPermissionDecision()`: 统一的权限决策日志
  - `isCodeEditingTool()`: 代码编辑工具检测
  - `buildCodeEditToolAttributes()`: OTel 属性构建

#### 4.2.2 类型定义
- `src/types/permissions.ts` (441 lines)
  - `PermissionDecision`: 权限决策联合类型
  - `PermissionAllowDecision`/`PermissionAskDecision`/`PermissionDenyDecision`
  - `PendingClassifierCheck`: 待执行的分类器检查
  - `PermissionUpdate`: 权限更新操作
  - `ToolPermissionContext`: 工具权限上下文

- `src/utils/permissions/PermissionResult.ts` (35 lines)
  - 类型重导出（向后兼容）
  - `getRuleBehaviorDescription()`: 行为描述辅助函数

- `src/utils/permissions/PermissionUpdateSchema.ts` (78 lines)
  - `permissionUpdateSchema`: Zod 验证模式
  - `permissionUpdateDestinationSchema`: 目标验证

#### 4.2.3 Swarm 权限同步
- `src/utils/swarm/permissionSync.ts` (928 lines)
  - `createPermissionRequest()`: 创建权限请求
  - `sendPermissionRequestViaMailbox()`: 通过 Mailbox 发送请求
  - `sendPermissionResponseViaMailbox()`: 发送响应
  - `readPendingPermissions()`: Leader 读取待处理请求
  - `resolvePermission()`: 解决权限请求
  - `isSwarmWorker()`: 检查是否为 Swarm Worker

- `src/hooks/useSwarmPermissionPoller.ts` (330 lines)
  - `useSwarmPermissionPoller()`: Worker 轮询 Hook
  - `registerPermissionCallback()`: 注册权限回调
  - `processMailboxPermissionResponse()`: 处理 Mailbox 响应

#### 4.2.4 Bridge 与 Channel
- `src/bridge/bridgePermissionCallbacks.ts` (43 lines)
  - `BridgePermissionCallbacks` 类型定义
  - `isBridgePermissionResponse()`: 类型守卫

- `src/services/mcp/channelPermissions.ts` (240 lines)
  - `createChannelPermissionCallbacks()`: 创建频道回调
  - `shortRequestId()`: 生成 5 字母短 ID
  - `filterPermissionRelayClients()`: 筛选可用频道
  - `PERMISSION_REPLY_RE`: 用户回复正则 `/^\s*(y|yes|n|no)\s+([a-km-z]{5})\s*$/i`

#### 4.2.5 Hooks 与 Classifier
- `src/utils/hooks.ts` (主要文件)
  - `executePermissionRequestHooks()`: 执行权限请求 Hooks

- `src/tools/BashTool/bashPermissions.ts`
  - `executeAsyncClassifierCheck()`: 异步分类器检查
  - `awaitClassifierAutoApproval()`: 等待自动批准

- `src/utils/classifierApprovals.ts`
  - `setClassifierChecking()`: 设置检查中状态
  - `setClassifierApproval()`: 设置批准状态
  - `setYoloClassifierApproval()`: 设置 YOLO 模式批准

### 4.3 调用链

```
src/hooks/useCanUseTool.tsx
    ├── src/hooks/toolPermission/handlers/coordinatorHandler.ts
    ├── src/hooks/toolPermission/handlers/swarmWorkerHandler.ts
    │       └── src/hooks/useSwarmPermissionPoller.ts
    │               └── src/utils/swarm/permissionSync.ts
    └── src/hooks/toolPermission/handlers/interactiveHandler.ts
            ├── src/bridge/bridgePermissionCallbacks.ts
            ├── src/services/mcp/channelPermissions.ts
            ├── src/utils/hooks.ts
            └── src/tools/BashTool/bashPermissions.ts
```

---

## 5. 依赖与外部交互

### 5.1 外部系统交互

#### 5.1.1 Swarm 系统
- **Mailbox 通信**：通过 `writeToMailbox` 发送权限请求/响应
- **文件系统**：`~/.claude/teams/{teamName}/permissions/{pending,resolved}/`
- **轮询机制**：Worker 每 500ms 轮询一次 `resolved/` 目录

#### 5.1.2 CCR (claude.ai) Bridge
- **WebSocket 通信**：通过 `control_request`/`control_response` 消息
- **请求转发**：本地权限提示同步显示在网页版
- **双向审批**：网页版或本地任一方审批均可

#### 5.1.3 MCP Channels (Telegram/iMessage/Discord)
- **Notification Method**: `notifications/claude/channel/permission`
- **请求格式**: `{request_id, tool_name, description, input_preview}`
- **响应格式**: `{request_id, behavior: 'allow'|'deny'}`
- **用户回复格式**: `yes abc123` / `no abc123`（服务器解析后转发）

#### 5.1.4 Bash Classifier
- **触发条件**: `feature('BASH_CLASSIFIER') && tool.name === 'Bash'`
- **执行方式**: 异步执行，与用户交互竞速
- **自动批准条件**: 高置信度匹配允许规则
- **防干扰机制**: 用户开始交互后取消 Classifier

### 5.2 状态管理

#### 5.2.1 AppState 相关字段
```typescript
interface AppState {
  toolPermissionContext: {
    mode: PermissionMode
    awaitAutomatedChecksBeforeDialog?: boolean  // Coordinator 模式开关
    shouldAvoidPermissionPrompts?: boolean      // 避免权限提示（后台代理）
    // ... 其他字段
  }
  pendingWorkerRequest?: {                      // Swarm Worker 等待状态
    toolName: string
    toolUseId: string
    description: string
  }
  replBridgePermissionCallbacks?: BridgePermissionCallbacks
  channelPermissionCallbacks?: ChannelPermissionCallbacks
}
```

#### 5.2.2 队列状态
- `toolUseConfirmQueue`: ToolUseConfirm[] - UI 显示的权限请求队列
- `pendingCallbacks`: Map<string, PermissionResponseCallback> - Swarm 回调注册表

### 5.3 Feature Flags

| Flag | 用途 |
|------|------|
| `BASH_CLASSIFIER` | 启用 Bash 命令分类器 |
| `TRANSCRIPT_CLASSIFIER` | 启用 Transcript 分类器（YOLO 模式） |
| `BRIDGE_MODE` | 启用 CCR Bridge |
| `KAIROS` / `KAIROS_CHANNELS` | 启用频道权限转发 |
| `REVIEW_ARTIFACT` | 启用 Review Artifact 工具 |
| `WORKFLOW_SCRIPTS` | 启用 Workflow 工具 |
| `MONITOR_TOOL` | 启用 Monitor 工具 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 竞态条件风险
**风险点**：`handleInteractivePermission` 同时启动多个异步 racer（Bridge、Channel、Hooks、Classifier）。

**缓解措施**：
- 使用 `createResolveOnce().claim()` 原子操作确保只有一个 racer 能决议
- 所有回调在 `await` 前调用 `claim()`，关闭检查-决议窗口

**潜在问题**：
- 如果两个 racer 几乎同时完成，可能都通过 `claim()` 检查（虽然 `claim()` 是原子的，但检查顺序仍可能导致问题）

#### 6.1.2 Swarm 回调注册竞态
**风险点**：Leader 可能在 Worker 注册回调前响应。

**缓解措施**：
- `handleSwarmWorkerPermission` 先调用 `registerPermissionCallback()` 再调用 `sendPermissionRequestViaMailbox()`
- 代码注释明确说明此顺序的重要性

#### 6.1.3 Classifier 错误处理
**风险点**：Classifier API 错误（网络、限流、模型问题）可能中断权限流程。

**缓解措施**：
- 使用 `.catch()` 捕获 Classifier 错误，仅记录调试日志，不中断流程
- 错误时让用户通过对话框决定

#### 6.1.4 Channel 权限伪造风险
**风险点**：被入侵的频道服务器可以伪造 "yes abc123" 响应。

**缓解措施**：
- 频道服务器需要声明 `claude/channel/permission` 能力
- 用户必须在 `--channels` 允许列表中配置该频道
- 代码注释说明这是已接受的风险（入侵的频道已有对话注入能力）

### 6.2 边界情况

#### 6.2.1 中止信号处理
- 所有处理器都监听 `abortController.signal`
- 中止时调用 `ctx.cancelAndAbort()` 或 `resolveOnce(ctx.cancelAndAbort())`
- Swarm Worker 清理 `pendingWorkerRequest` 状态

#### 6.2.2 非交互式会话
- `isNonInteractiveSession` 影响 Classifier 行为
- 非交互式会话可能跳过某些 UI 相关的检查

#### 6.2.3 工具输入等价性
- `tool.inputsEquivalent()` 用于检测用户是否修改了输入
- 如果工具未定义此函数，默认认为未修改

### 6.3 改进建议

#### 6.3.1 代码组织
1. **拆分 interactiveHandler.ts**: 536 行过于庞大，建议按 racer 类型拆分为多个模块
   - `bridgeRacer.ts`: Bridge 竞速逻辑
   - `channelRacer.ts`: Channel 竞速逻辑
   - `hookRacer.ts`: Hooks 竞速逻辑
   - `classifierRacer.ts`: Classifier 竞速逻辑

2. **统一错误处理**: 当前错误处理分散在各处，建议统一使用 `Result<T, E>` 模式

#### 6.3.2 性能优化
1. **Classifier 预检**: 对于已知安全的命令模式，可以跳过 Classifier 调用
2. **Hook 缓存**: 如果 Hooks 配置未变更，可以缓存上次结果
3. **Bridge/Channel 超时**: 当前无明确超时机制，建议添加（如 5 分钟）

#### 6.3.3 可观测性
1. **更多调试日志**: 在 racer 竞速的关键路径添加更详细的日志
2. **性能指标**: 记录各 racer 的响应时间，用于优化决策
3. **决策追踪**: 当前 `toolDecisions` Map 只在 `permissionLogging.ts` 中写入，建议在其他地方也能读取用于调试

#### 6.3.4 安全加固
1. **Channel 响应签名**: 考虑对频道响应添加 HMAC 签名，防止伪造
2. **Swarm 请求限流**: 对 Worker 的权限请求频率进行限制，防止 DoS
3. **Classifier 置信度阈值可调**: 当前阈值硬编码，建议可配置

#### 6.3.5 测试覆盖
**当前状态**：未发现针对 handler 的单元测试。

**建议添加**：
1. `coordinatorHandler.test.ts`: 测试 Hooks 和 Classifier 的串行执行
2. `swarmWorkerHandler.test.ts`: 测试 Mailbox 通信和回调注册
3. `interactiveHandler.test.ts`: 测试 racer 竞速和决议机制
4. 使用 Mock 替换实际的 Bridge/Channel/Classifier 调用

### 6.4 技术债务

1. **DEPRECATED 函数使用**: `bashPermissions.ts` 中使用了 `bashCommandIsSafeAsync_DEPRECATED` 和 `splitCommand_DEPRECATED`，需要逐步替换
2. **import 别名**: `coordinatorHandler.ts` 中有复杂的 import 别名逻辑（DCE cliff 注释），需要关注 Bun 打包器更新
3. **React Compiler 注释**: `PermissionRequest.tsx` 中有大量 React Compiler 生成的注释，影响可读性

---

## 7. 附录

### 7.1 文件依赖图

```
src/hooks/toolPermission/handlers/
├── coordinatorHandler.ts
│   ├── PermissionContext.ts
│   ├── permissionLogging.ts (logError)
│   └── types/permissions.ts (PendingClassifierCheck)
├── swarmWorkerHandler.ts
│   ├── PermissionContext.ts
│   ├── useSwarmPermissionPoller.ts (registerPermissionCallback)
│   └── utils/swarm/permissionSync.ts
└── interactiveHandler.ts
    ├── PermissionContext.ts
    ├── bridgePermissionCallbacks.ts
    ├── services/mcp/channelPermissions.ts
    ├── tools/BashTool/bashPermissions.ts (executeAsyncClassifierCheck)
    └── utils/classifierApprovals.ts
```

### 7.2 关键常量

| 常量 | 值 | 位置 | 说明 |
|------|-----|------|------|
| `POLL_INTERVAL_MS` | 500 | useSwarmPermissionPoller.ts | Worker 轮询间隔 |
| `GRACE_PERIOD_MS` | 200 | interactiveHandler.ts | 用户交互宽限期 |
| `checkmarkMs` | 3000/1000 | interactiveHandler.ts | Classifier 自动批准后对话框停留时间 |
| `MAX_SUBCOMMANDS_FOR_SECURITY_CHECK` | 50 | bashPermissions.ts | 子命令数量上限 |
| `MAX_SUGGESTED_RULES_FOR_COMPOUND` | 5 | bashPermissions.ts | 建议规则数量上限 |

### 7.3 调试技巧

1. **启用调试日志**: 设置环境变量查看详细日志
   ```bash
   # 查看权限相关调试信息
   DEBUG=claude:permissions npm start
   ```

2. **查看决策记录**: `toolUseContext.toolDecisions` Map 包含所有决策历史

3. **模拟 Swarm 模式**: 设置环境变量
   ```bash
   CLAUDE_CODE_TEAM_NAME=test-team
   CLAUDE_CODE_AGENT_ID=worker-1
   CLAUDE_CODE_AGENT_NAME=worker
   ```

4. **强制 Coordinator 模式**: 设置 `awaitAutomatedChecksBeforeDialog: true` 在 `toolPermissionContext` 中
