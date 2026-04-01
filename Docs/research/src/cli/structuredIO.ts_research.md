# structuredIO.ts 深度研究文档

## 1. 场景与职责

### 1.1 定位
`structuredIO.ts` 是 Claude Code CLI 的**核心 I/O 抽象层**，负责处理所有 SDK 模式下的结构化消息通信。它实现了基于 NDJSON（Newline Delimited JSON）的协议编解码，管理控制流（control_request/control_response）的双向异步通信，是连接 CLI 内部逻辑与外部 SDK 消费者的桥梁。

### 1.2 核心职责
1. **协议编解码**：NDJSON 消息的序列化与反序列化
2. **消息路由**：区分用户消息、助手消息、控制请求、控制响应
3. **权限控制流**：实现 `can_use_tool` 控制请求的生命周期管理
4. **Hook 回调**：支持 PermissionRequest hooks 的异步执行
5. **MCP 集成**：转发 MCP 消息到 SDK 服务器
6. **沙箱权限**：网络访问权限的委托请求

### 1.3 使用场景
- **无头模式 (Headless Mode)**：`--print` 标志启用的非交互式执行
- **SDK 模式**：VS Code 扩展、IDE 插件通过 stdio 控制 Claude Code
- **桥接模式**：claude.ai 与本地 CLI 的通信中转
- **测试环境**：模拟 SDK 输入进行自动化测试

---

## 2. 功能点目的

### 2.1 StructuredIO 类

```typescript
export class StructuredIO {
  readonly structuredInput: AsyncGenerator<StdinMessage | SDKMessage>
  private readonly pendingRequests = new Map<string, PendingRequest<unknown>>()
  // ...
}
```

核心组件：

| 组件 | 类型 | 用途 |
|------|------|------|
| `structuredInput` | AsyncGenerator | 异步消息流，支持背压 |
| `pendingRequests` | Map | 在途控制请求的 Promise 存储 |
| `outbound` | Stream | 输出消息队列，防止竞态 |
| `resolvedToolUseIds` | Set | 已解析 tool_use ID 去重 |

### 2.2 消息类型体系

```typescript
// 输入消息 (stdin)
type StdinMessage = 
  | SDKUserMessage      // 用户输入
  | SDKControlResponse  // 控制响应
  | { type: 'keep_alive' }
  | { type: 'update_environment_variables', variables: Record<string, string> }

// 输出消息 (stdout)
type StdoutMessage =
  | SDKUserMessage      // 回显（replay 模式）
  | SDKAssistantMessage // 助手响应
  | SDKControlRequest   // 控制请求
  | SDKSystemMessage    // 系统消息
```

### 2.3 权限控制流

```
┌─────────────┐     can_use_tool      ┌─────────────┐
│   Tool Use  │ ─────────────────────>│ StructuredIO│
│   Request   │                       │             │
└─────────────┘                       └──────┬──────┘
                                            │
                    ┌───────────────────────┼───────────────────────┐
                    │                       │                       │
                    ▼                       ▼                       ▼
            ┌─────────────┐        ┌─────────────┐        ┌─────────────┐
            │ Local Rules │        │   Hooks     │        │  SDK Prompt │
            │  (同步检查)  │        │(异步后台)   │        │ (用户确认)  │
            └─────────────┘        └──────┬──────┘        └──────┬──────┘
                                          │                      │
                                          └──────────┬───────────┘
                                                     │
                                                     ▼
                                          ┌─────────────────────┐
                                          │   Race (竞速)        │
                                          │ 谁先返回用谁的结果    │
                                          └─────────────────────┘
```

---

## 3. 具体技术实现

### 3.1 消息读取流程

```typescript
private async *read() {
  let content = ''
  
  // 辅助函数：处理缓冲区中的完整行
  const splitAndProcess = async function* (this: StructuredIO) {
    for (;;) {
      // 优先处理预置消息（支持中途插入）
      if (this.prependedLines.length > 0) {
        content = this.prependedLines.join('') + content
        this.prependedLines = []
      }
      
      const newline = content.indexOf('\n')
      if (newline === -1) break
      
      const line = content.slice(0, newline)
      content = content.slice(newline + 1)
      
      const message = await this.processLine(line)
      if (message) {
        logForDiagnosticsNoPII('info', 'cli_stdin_message_parsed', { type: message.type })
        yield message
      }
    }
  }.bind(this)

  // 先处理构造函数中已接收的数据
  yield* splitAndProcess()
  
  // 然后处理实时输入流
  for await (const block of this.input) {
    content += block
    yield* splitAndProcess()
  }
  
  // 处理最后一行（可能没有换行符）
  if (content) {
    const message = await this.processLine(content)
    if (message) yield message
  }
  
  // 流关闭时拒绝所有待处理请求
  this.inputClosed = true
  for (const request of this.pendingRequests.values()) {
    request.reject(new Error('Tool permission stream closed before response received'))
  }
}
```

### 3.2 单行消息处理

```typescript
private async processLine(line: string): Promise<StdinMessage | SDKMessage | undefined> {
  if (!line) return undefined
  
  try {
    const message = normalizeControlMessageKeys(jsonParse(line)) as StdinMessage | SDKMessage
    
    // 1. 忽略 keep_alive
    if (message.type === 'keep_alive') return undefined
    
    // 2. 处理环境变量更新（Bridge 模式 token 刷新）
    if (message.type === 'update_environment_variables') {
      for (const [key, value] of Object.entries(message.variables)) {
        process.env[key] = value
      }
      return undefined
    }
    
    // 3. 处理控制响应
    if (message.type === 'control_response') {
      return this.handleControlResponse(message)
    }
    
    // 4. 处理控制请求
    if (message.type === 'control_request') {
      if (!message.request) exitWithMessage('Error: Missing request on control_request')
      return message
    }
    
    // 5. 处理助手/系统消息
    if (message.type === 'assistant' || message.type === 'system') {
      return message
    }
    
    // 6. 验证用户消息角色
    if (message.message.role !== 'user') {
      exitWithMessage(`Error: Expected message role 'user', got '${message.message.role}'`)
    }
    return message
    
  } catch (error) {
    console.error(`Error parsing streaming input line: ${line}: ${error}`)
    process.exit(1)
  }
}
```

### 3.3 控制响应处理（核心逻辑）

```typescript
private async handleControlResponse(message: SDKControlResponse) {
  // 1. 通知命令生命周期（用于投递确认）
  const uuid = 'uuid' in message && typeof message.uuid === 'string' ? message.uuid : undefined
  if (uuid) notifyCommandLifecycle(uuid, 'completed')
  
  // 2. 查找对应的待处理请求
  const request = this.pendingRequests.get(message.response.request_id)
  
  if (!request) {
    // 2a. 处理重复响应（WebSocket 重连后可能收到重复消息）
    const responsePayload = message.response.subtype === 'success' 
      ? message.response.response 
      : undefined
    const toolUseID = responsePayload?.toolUseID
    
    if (typeof toolUseID === 'string' && this.resolvedToolUseIds.has(toolUseID)) {
      logForDebugging(`Ignoring duplicate control_response for already-resolved toolUseID=${toolUseID}`)
      return undefined
    }
    
    // 2b. 孤儿响应处理（请求已被取消或超时）
    if (this.unexpectedResponseCallback) {
      await this.unexpectedResponseCallback(message)
    }
    return undefined
  }
  
  // 3. 标记 tool_use 为已解析（防止重复处理）
  this.trackResolvedToolUseId(request.request)
  this.pendingRequests.delete(message.response.request_id)
  
  // 4. 通知 Bridge 请求已解决（用于取消 claude.ai 上的过期提示）
  if (request.request.request.subtype === 'can_use_tool' && this.onControlRequestResolved) {
    this.onControlRequestResolved(message.response.request_id)
  }
  
  // 5. 处理错误响应
  if (message.response.subtype === 'error') {
    request.reject(new Error(message.response.error))
    return undefined
  }
  
  // 6. 解析并返回结果
  const result = message.response.response
  if (request.schema) {
    try {
      request.resolve(request.schema.parse(result))
    } catch (error) {
      request.reject(error)
    }
  } else {
    request.resolve({})
  }
  
  // 7. Replay 模式下返回消息
  if (this.replayUserMessages) {
    return message
  }
  return undefined
}
```

### 3.4 权限请求发送（sendRequest）

```typescript
private async sendRequest<Response>(
  request: SDKControlRequest['request'],
  schema: z.Schema,
  signal?: AbortSignal,
  requestId: string = randomUUID(),
): Promise<Response> {
  const message: SDKControlRequest = {
    type: 'control_request',
    request_id: requestId,
    request,
  }
  
  // 1. 前置检查
  if (this.inputClosed) throw new Error('Stream closed')
  if (signal?.aborted) throw new Error('Request aborted')
  
  // 2. 入队（通过 Stream 保证顺序）
  this.outbound.enqueue(message)
  
  // 3. 通知 Bridge 控制请求已发送
  if (request.subtype === 'can_use_tool' && this.onControlRequestSent) {
    this.onControlRequestSent(message)
  }
  
  // 4. 设置中止处理
  const aborted = () => {
    this.outbound.enqueue({
      type: 'control_cancel_request',
      request_id: requestId,
    })
    const request = this.pendingRequests.get(requestId)
    if (request) {
      this.trackResolvedToolUseId(request.request)
      request.reject(new AbortError())
    }
  }
  if (signal) {
    signal.addEventListener('abort', aborted, { once: true })
  }
  
  // 5. 返回 Promise，等待响应
  try {
    return await new Promise<Response>((resolve, reject) => {
      this.pendingRequests.set(requestId, {
        request: { type: 'control_request', request_id: requestId, request },
        resolve: result => resolve(result as Response),
        reject,
        schema,
      })
    })
  } finally {
    if (signal) {
      signal.removeEventListener('abort', aborted)
    }
    this.pendingRequests.delete(requestId)
  }
}
```

### 3.5 createCanUseTool - 权限检查核心

```typescript
createCanUseTool(onPermissionPrompt?: (details: RequiresActionDetails) => void): CanUseToolFn {
  return async (
    tool: Tool,
    input: { [key: string]: unknown },
    toolUseContext: ToolUseContext,
    assistantMessage: AssistantMessage,
    toolUseID: string,
    forceDecision?: PermissionDecision,
  ): Promise<PermissionDecision> => {
    
    // 1. 本地权限检查（规则引擎）
    const mainPermissionResult = forceDecision ?? 
      await hasPermissionsToUseTool(tool, input, toolUseContext, assistantMessage, toolUseID)
    
    // 2. 如果本地已决定允许/拒绝，直接返回
    if (mainPermissionResult.behavior === 'allow' || mainPermissionResult.behavior === 'deny') {
      return mainPermissionResult
    }
    
    // 3. 需要用户确认：启动 Hooks 和 SDK 权限提示的竞速
    const hookAbortController = new AbortController()
    const parentSignal = toolUseContext.abortController.signal
    parentSignal.addEventListener('abort', () => hookAbortController.abort(), { once: true })
    
    try {
      // 3a. 启动 Hook 执行（后台）
      const hookPromise = executePermissionRequestHooksForSDK(...)
        .then(decision => ({ source: 'hook' as const, decision }))
      
      // 3b. 启动 SDK 权限提示
      const requestId = randomUUID()
      onPermissionPrompt?.(buildRequiresActionDetails(tool, input, toolUseID, requestId))
      
      const sdkPromise = this.sendRequest<PermissionToolOutput>(
        {
          subtype: 'can_use_tool',
          tool_name: tool.name,
          input,
          permission_suggestions: mainPermissionResult.suggestions,
          blocked_path: mainPermissionResult.blockedPath,
          decision_reason: serializeDecisionReason(mainPermissionResult.decisionReason),
          tool_use_id: toolUseID,
          agent_id: toolUseContext.agentId,
        },
        permissionToolOutputSchema(),
        hookAbortController.signal,
        requestId,
      ).then(result => ({ source: 'sdk' as const, result }))
      
      // 3c. 竞速：谁先返回用谁
      const winner = await Promise.race([hookPromise, sdkPromise])
      
      if (winner.source === 'hook') {
        if (winner.decision) {
          // Hook 先决定：中止 SDK 请求，返回 Hook 结果
          sdkPromise.catch(() => {}) // 抑制 AbortError
          hookAbortController.abort()
          return winner.decision
        }
        // Hook 未决定：等待 SDK 结果
        const sdkResult = await sdkPromise
        return permissionPromptToolResultToPermissionDecision(sdkResult.result, ...)
      }
      
      // SDK 先返回：使用 SDK 结果
      return permissionPromptToolResultToPermissionDecision(winner.result, ...)
      
    } catch (error) {
      // 请求失败：返回拒绝决定
      return permissionPromptToolResultToPermissionDecision(
        { behavior: 'deny', message: `Tool permission request failed: ${error}`, toolUseID },
        ...
      )
    } finally {
      // 清理：如果没有其他待处理权限请求，恢复运行状态
      if (this.getPendingPermissionRequests().length === 0) {
        notifySessionStateChanged('running')
      }
      parentSignal.removeEventListener('abort', onParentAbort)
    }
  }
}
```

### 3.6 沙箱网络权限回调

```typescript
createSandboxAskCallback(): (hostPattern: { host: string; port?: number }) => Promise<boolean> {
  return async (hostPattern): Promise<boolean> => {
    try {
      const result = await this.sendRequest<PermissionToolOutput>(
        {
          subtype: 'can_use_tool',
          tool_name: SANDBOX_NETWORK_ACCESS_TOOL_NAME, // 'SandboxNetworkAccess'
          input: { host: hostPattern.host },
          tool_use_id: randomUUID(),
          description: `Allow network connection to ${hostPattern.host}?`,
        },
        permissionToolOutputSchema(),
      )
      return result.behavior === 'allow'
    } catch {
      return false // 任何错误都拒绝连接
    }
  }
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心类图

```
StructuredIO (structuredIO.ts)
  ├── uses Stream<T> (utils/stream.ts) - 异步队列
  ├── uses Tool (Tool.ts) - 工具定义
  ├── uses ToolUseContext - 工具执行上下文
  ├── uses PermissionDecision (permissions/PermissionResult.ts)
  ├── uses hasPermissionsToUseTool (permissions/permissions.ts)
  ├── uses executePermissionRequestHooks (utils/hooks.ts)
  ├── uses permissionToolOutputSchema (permissions/PermissionPromptToolResultSchema.ts)
  ├── uses notifySessionStateChanged (utils/sessionState.ts)
  └── extended by RemoteIO (remoteIO.ts)
```

### 4.2 关键文件引用

| 文件路径 | 用途 |
|---------|------|
| `src/cli/structuredIO.ts` | 本文件，核心实现 |
| `src/cli/remoteIO.ts` | 子类，网络传输扩展 |
| `src/cli/ndjsonSafeStringify.ts` | NDJSON 安全序列化 |
| `src/entrypoints/sdk/controlTypes.ts` | SDK 消息类型定义 |
| `src/entrypoints/agentSdkTypes.ts` | Agent SDK 类型定义 |
| `src/Tool.ts` | Tool 定义和类型 |
| `src/utils/permissions/permissions.ts` | 本地权限检查 |
| `src/utils/permissions/PermissionResult.ts` | 权限决策类型 |
| `src/utils/permissions/PermissionPromptToolResultSchema.ts` | 权限提示结果 Schema |
| `src/utils/permissions/PermissionUpdate.ts` | 权限更新应用 |
| `src/utils/hooks.ts` | PermissionRequest hooks 执行 |
| `src/utils/sessionState.ts` | 会话状态通知 |
| `src/utils/commandLifecycle.ts` | 命令生命周期通知 |
| `src/utils/controlMessageCompat.ts` | 控制消息键名兼容 |
| `src/utils/stream.ts` | Stream 队列实现 |

### 4.3 调用方分析

```typescript
// print.ts - 主入口
const canUseTool = getCanUseToolFn(
  effectivePermissionPromptToolName,
  structuredIO,
  () => getAppState().mcp.tools,
  onPermissionPrompt,
)

// utils/sessionStart.ts - 会话启动
export function getCanUseToolFn(
  permissionPromptToolName: string | undefined,
  structuredIO: StructuredIO,
  getMcpTools: () => Tool[],
  onPermissionPrompt?: (details: RequiresActionDetails) => void,
): CanUseToolFn {
  // ...
  return structuredIO.createCanUseTool(onPermissionPrompt)
}

// SandboxManager - 沙箱网络权限
await SandboxManager.initialize(structuredIO.createSandboxAskCallback())
```

---

## 5. 依赖与外部交互

### 5.1 输入输出协议

```
┌─────────────────────────────────────────────────────────────────┐
│                      NDJSON Protocol                            │
├─────────────────────────────────────────────────────────────────┤
│  Input (stdin)                                                  │
│  {"type":"user","session_id":"...","message":{...}}              │
│  {"type":"control_response","response":{...}}                   │
│  {"type":"update_environment_variables","variables":{...}}      │
├─────────────────────────────────────────────────────────────────┤
│  Output (stdout)                                                │
│  {"type":"assistant","session_id":"...","message":{...}}        │
│  {"type":"control_request","request_id":"...","request":{...}}  │
│  {"type":"system","subtype":"session_state_changed",...}        │
└─────────────────────────────────────────────────────────────────┘
```

### 5.2 控制请求类型

```typescript
type ControlRequest =
  | { subtype: 'can_use_tool'; tool_name: string; input: Record<string, unknown>; ... }
  | { subtype: 'elicitation'; mcp_server_name: string; message: string; ... }
  | { subtype: 'hook_callback'; callback_id: string; input: HookInput; ... }
  | { subtype: 'mcp_message'; server_name: string; message: JSONRPCMessage }
```

### 5.3 外部交互流程

```
┌──────────────────────────────────────────────────────────────────────┐
│                         Permission Flow                               │
├──────────────────────────────────────────────────────────────────────┤
│                                                                       │
│  ┌─────────────┐    1. Tool Use Request    ┌─────────────────────┐   │
│  │  Claude Code │ ────────────────────────>│   StructuredIO      │   │
│  │   (内部)     │                          │   (createCanUseTool) │   │
│  └─────────────┘                          └──────────┬──────────┘   │
│                                                      │               │
│                           2. Local Permission Check  │               │
│                           ┌──────────────────────────┘               │
│                           ▼                                          │
│                   ┌─────────────┐                                    │
│                   │hasPermissions│                                   │
│                   │   ToUseTool   │                                   │
│                   └──────┬──────┘                                    │
│                          │                                           │
│           ┌──────────────┼──────────────┐                           │
│           ▼              ▼              ▼                           │
│      ┌────────┐    ┌────────┐    ┌──────────┐                      │
│      │ allow  │    │  deny  │    │  ask user│                      │
│      └───┬────┘    └───┬────┘    └────┬─────┘                      │
│          │             │              │                             │
│          ▼             ▼              ▼                             │
│      返回允许       返回拒绝      3. Race (Hooks vs SDK)            │
│                                  ┌──────────────┐                   │
│                                  │ Promise.race │                   │
│                                  └──────┬───────┘                   │
│                                         │                           │
│                    ┌────────────────────┼────────────────────┐     │
│                    ▼                    ▼                    ▼     │
│            ┌───────────┐        ┌───────────┐        ┌───────────┐ │
│            │Hook allow │        │Hook deny  │        │SDK allow/ │ │
│            │           │        │           │        │deny       │ │
│            └─────┬─────┘        └─────┬─────┘        └─────┬─────┘ │
│                  │                    │                    │       │
│                  ▼                    ▼                    ▼       │
│            返回Hook决定          返回Hook决定          返回SDK决定 │
│                                                                       │
└──────────────────────────────────────────────────────────────────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 重复响应处理
```typescript
// 使用 Set 存储已解析的 tool_use_id
private readonly resolvedToolUseIds = new Set<string>()
```

**风险**：长时间运行的会话可能导致 Set 内存无限增长。

**当前缓解**：
```typescript
const MAX_RESOLVED_TOOL_USE_IDS = 1000
if (this.resolvedToolUseIds.size > MAX_RESOLVED_TOOL_USE_IDS) {
  const first = this.resolvedToolUseIds.values().next().value
  if (first !== undefined) this.resolvedToolUseIds.delete(first)
}
```

#### 6.1.2 竞态条件
Hook 和 SDK 竞速时，如果 Hook 在 SDK 返回后完成，其结果会被忽略但 Promise 仍在内存中。

#### 6.1.3 解析错误直接退出
```typescript
} catch (error) {
  console.error(`Error parsing streaming input line: ${line}: ${error}`)
  process.exit(1)  // 直接退出，无恢复机会
}
```

### 6.2 边界情况

| 场景 | 处理 |
|------|------|
| 空行输入 | 跳过处理 (`if (!line) return undefined`) |
| 未知消息类型 | 记录警告并忽略 |
| 流关闭时有待处理请求 | 拒绝所有请求并抛出错误 |
| AbortSignal 已中止 | 立即抛出 'Request aborted' |
| 响应 Schema 验证失败 | 拒绝 Promise 并传递验证错误 |
| 重复 tool_use_id | 记录日志并忽略重复响应 |

### 6.3 改进建议

#### 6.3.1 增强错误恢复
```typescript
// 当前：解析错误直接退出
// 建议：增加错误恢复模式
private async processLine(line: string): Promise<...> {
  try {
    // ...
  } catch (error) {
    if (this.options.strictMode) {
      process.exit(1)
    } else {
      logForDiagnosticsNoPII('error', 'cli_parse_error', { line: line.slice(0, 100) })
      return undefined // 继续处理下一行
    }
  }
}
```

#### 6.3.2 优化内存使用
```typescript
// 当前：所有待处理请求存储在内存中
// 建议：添加超时和清理机制
private cleanupStaleRequests(): void {
  const now = Date.now()
  for (const [id, request] of this.pendingRequests) {
    if (now - request.createdAt > REQUEST_TIMEOUT_MS) {
      request.reject(new Error('Request timeout'))
      this.pendingRequests.delete(id)
    }
  }
}
```

#### 6.3.3 增强可观测性
- 添加待处理请求数量指标
- 添加 Hook vs SDK 竞速结果统计
- 添加消息处理延迟直方图

#### 6.3.4 代码结构优化
```typescript
// 当前：processLine 方法过长，职责过多
// 建议：提取处理器映射
private messageHandlers: Record<string, MessageHandler> = {
  'keep_alive': () => undefined,
  'update_environment_variables': (m) => this.handleEnvUpdate(m),
  'control_response': (m) => this.handleControlResponse(m),
  // ...
}
```

### 6.4 测试建议

1. **单元测试**：
   - 消息解析边界情况（空行、无效 JSON、超大消息）
   - 控制请求/响应生命周期
   - Hook vs SDK 竞态场景

2. **集成测试**：
   - 完整权限流程（允许、拒绝、询问）
   - MCP 消息转发
   - 沙箱网络权限回调

3. **压力测试**：
   - 高并发控制请求
   - 大量消息内存使用
   - 长时间运行会话稳定性

---

## 7. 关键常量和配置

```typescript
// 已解析 tool_use ID 最大缓存数
const MAX_RESOLVED_TOOL_USE_IDS = 1000

// 合成工具名：沙箱网络访问
const SANDBOX_NETWORK_ACCESS_TOOL_NAME = 'SandboxNetworkAccess'

// 决策原因序列化白名单
const SERIALIZED_REASON_TYPES = ['hook', 'asyncAgent', 'sandboxOverride', 'workingDir', 'safetyCheck', 'other']
```

---

## 8. 版本演进

| 版本 | 主要变更 |
|------|---------|
| 初始 | 基本的 NDJSON 协议支持 |
| Hook 集成 | 添加 PermissionRequest hooks 竞速支持 |
| CCR v2 | 添加内部事件读写接口 |
| 沙箱 | 添加 `createSandboxAskCallback` |
| 优化 | 添加重复响应检测、Stream 队列 |
