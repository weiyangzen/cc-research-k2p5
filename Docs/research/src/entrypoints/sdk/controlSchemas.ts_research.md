# controlSchemas.ts 深度研究文档

## 场景与职责

`controlSchemas.ts` 定义了 Claude Code CLI 与 SDK 实现之间的**控制协议（Control Protocol）**。这是 SDK 构建者（如 Python SDK、VS Code 扩展等）与 CLI 进程通信的核心契约。

### 核心职责

1. **双向控制通信** - 定义 CLI → SDK 和 SDK → CLI 的控制消息格式
2. **权限协商** - 工具使用权限的请求/响应协议
3. **会话生命周期管理** - 初始化、中断、重载等控制命令
4. **MCP 服务器管理** - 动态 MCP 服务器配置和状态查询
5. **Hook 回调** - SDK 端 Hook 回调的注册和执行

### 与 coreSchemas.ts 的关系

| 文件 | 定位 | 使用者 |
|------|------|--------|
| `coreSchemas.ts` | 数据类型定义（消息、配置、权限等）| SDK 消费者 + SDK 构建者 |
| `controlSchemas.ts` | 控制协议定义（请求/响应）| 主要供 SDK 构建者使用 |

文件头部注释明确指出：**SDK consumers should use coreSchemas.ts instead**。

## 功能点目的

### 1. 控制请求类型 (Control Requests)

CLI 向 SDK 发送的控制请求，每个请求都有对应的响应 schema：

#### 会话管理
- **`SDKControlInitializeRequestSchema`** - 初始化 SDK 会话
  - 配置 hooks、MCP 服务器、JSON Schema、系统提示词
  - 定义代理（agents）、提示建议开关
  - 响应包含可用命令、模型、账户信息、PID 等

- **`SDKControlInterruptRequestSchema`** - 中断当前对话回合

- **`SDKControlReloadPluginsRequestSchema`** - 从磁盘重新加载插件

#### 权限控制
- **`SDKControlPermissionRequestSchema`** - 请求工具使用权限（`subtype: can_use_tool`）
  - 包含工具名称、输入参数、权限建议
  - 支持 blocked_path、decision_reason 等元数据
  - 这是权限系统的核心协议

- **`SDKControlSetPermissionModeRequestSchema`** - 设置权限模式
  - 支持 ultraplan 标记（CCR 内部使用）

#### 模型配置
- **`SDKControlSetModelRequestSchema`** - 设置后续对话使用的模型

- **`SDKControlSetMaxThinkingTokensRequestSchema`** - 设置最大思考令牌数

#### MCP 管理
- **`SDKControlMcpStatusRequestSchema`** - 查询所有 MCP 服务器连接状态

- **`SDKControlMcpMessageRequestSchema`** - 向特定 MCP 服务器发送 JSON-RPC 消息

- **`SDKControlMcpSetServersRequestSchema`** - 动态替换管理的 MCP 服务器集合

- **`SDKControlMcpReconnectRequestSchema`** - 重新连接断开的 MCP 服务器

- **`SDKControlMcpToggleRequestSchema`** - 启用/禁用 MCP 服务器

#### 上下文和文件管理
- **`SDKControlGetContextUsageRequestSchema`** - 获取上下文窗口使用详情
  - 响应包含详细的令牌分布：分类、网格可视化、内存文件、MCP 工具、系统工具等
  - 支持消息分解（工具调用、结果、附件等）

- **`SDKControlRewindFilesRequestSchema`** - 回退到特定用户消息时的文件状态
  - 支持 dry_run 模式预览变更

- **`SDKControlSeedReadStateRequestSchema`** - 预种子 readFileState 缓存
  - 用于处理 Read 被从上下文移除后的验证问题

#### 任务和消息队列
- **`SDKControlCancelAsyncMessageRequestSchema`** - 取消待处理的异步用户消息

- **`SDKControlStopTaskRequestSchema`** - 停止运行中的任务

#### 设置和环境
- **`SDKControlApplyFlagSettingsRequestSchema`** - 合并标志设置到配置层

- **`SDKControlGetSettingsRequestSchema`** - 获取有效合并设置和原始设置源
  - 返回按优先级排序的设置源（userSettings → projectSettings → localSettings → flagSettings → policySettings）
  - 包含运行时解析后的实际值（applied）

#### MCP 引导 (Elicitation)
- **`SDKControlElicitationRequestSchema`** - 请求 SDK 消费者处理 MCP 引导（用户输入请求）
  - 支持 form 和 url 两种模式
  - 用于 MCP 服务器需要用户交互的场景（如 OAuth 授权）

#### Hook 回调
- **`SDKHookCallbackRequestSchema`** - 传递 Hook 回调及其输入数据
  - 包含 callback_id、input、tool_use_id

### 2. 控制响应类型 (Control Responses)

- **`ControlResponseSchema`** - 成功响应（subtype: success）
- **`ControlErrorResponseSchema`** - 错误响应（subtype: error）
  - 包含 pending_permission_requests 用于恢复状态

- **`SDKControlResponseSchema`** - 响应包装器（union）

### 3. 辅助消息类型

- **`SDKControlCancelRequestSchema`** - 取消当前打开的控制请求

- **`SDKKeepAliveMessageSchema`** - 保持 WebSocket 连接的保活消息

- **`SDKUpdateEnvironmentVariablesMessageSchema`** - 运行时更新环境变量
  - 用于桥接会话中的令牌刷新（CLAUDE_CODE_SESSION_ACCESS_TOKEN）

### 4. 聚合消息类型

- **`StdoutMessageSchema`** - CLI 标准输出可能发出的所有消息类型的 union
  - 包含 SDKMessage、简化消息、控制响应、保活等

- **`StdinMessageSchema`** - CLI 标准输入期望接收的所有消息类型的 union
  - 包含用户消息、控制请求/响应、保活、环境变量更新

## 具体技术实现

### Lazy Schema 模式
与 `coreSchemas.ts` 一致，所有 schema 使用 `lazySchema()` 包装：

```typescript
export const SDKControlInitializeRequestSchema = lazySchema(() =>
  z.object({
    subtype: z.literal('initialize'),
    hooks: z.record(HookEventSchema(), z.array(SDKHookCallbackMatcherSchema())).optional(),
    // ...
  })
)
```

### 请求/响应关联
每个控制请求通过 `request_id` 字段与响应关联：

```typescript
export const SDKControlRequestSchema = lazySchema(() =>
  z.object({
    type: z.literal('control_request'),
    request_id: z.string(),
    request: SDKControlRequestInnerSchema(),
  })
)
```

### Discriminated Unions
使用 `z.union` 和 `z.literal` 实现类型安全的请求分发：

```typescript
export const SDKControlRequestInnerSchema = lazySchema(() =>
  z.union([
    SDKControlInterruptRequestSchema(),
    SDKControlPermissionRequestSchema(),
    SDKControlInitializeRequestSchema(),
    // ... 17 种请求类型
  ])
)
```

### 外部类型占位符
JSON-RPC 消息使用 `z.unknown()` 占位：

```typescript
export const JSONRPCMessagePlaceholder = lazySchema(() => z.unknown())
```

实际类型来自 `@modelcontextprotocol/sdk`。

### 上下文使用详情响应
`SDKControlGetContextUsageResponseSchema` 是最复杂的响应结构，包含：

1. **分类统计** - categories（名称、令牌数、颜色、是否延迟加载）
2. **网格可视化** - gridRows（用于 UI 展示上下文分布）
3. **详细分解**：
   - memoryFiles - 内存文件列表
   - mcpTools - MCP 工具及其令牌占用
   - deferredBuiltinTools - 延迟加载的内置工具
   - systemTools - 系统工具
   - systemPromptSections - 系统提示词分段
   - agents - 代理配置占用
   - slashCommands - 斜杠命令统计
   - skills - 技能统计
4. **消息分解** - messageBreakdown（各类消息的令牌分布）
5. **API 使用** - apiUsage（输入/输出/缓存令牌）

## 关键代码路径与文件引用

### 导入依赖
```typescript
import { z } from 'zod/v4'
import { lazySchema } from '../../utils/lazySchema.js'
import {
  AccountInfoSchema,
  AgentDefinitionSchema,
  // ... 从 coreSchemas.ts 导入基础 schema
} from './coreSchemas.js'
```

### 核心消费者

| 文件 | 用途 |
|------|------|
| `src/cli/structuredIO.ts` | 核心实现，处理所有控制请求/响应的序列化和反序列化 |
| `src/cli/print.ts` | 主循环中处理控制消息，执行初始化、权限请求等 |
| `src/remote/remotePermissionBridge.ts` | 远程权限桥接，创建合成消息 |
| `src/remote/RemoteSessionManager.ts` | 远程会话管理 |
| `src/server/directConnectManager.ts` | 直接连接管理 |
| `src/bridge/bridgeMessaging.ts` | 桥接消息处理 |

### 使用示例（structuredIO.ts）

```typescript
// 发送权限请求
const result = await this.sendRequest<PermissionToolOutput>(
  {
    subtype: 'can_use_tool',
    tool_name: tool.name,
    input,
    permission_suggestions: mainPermissionResult.suggestions,
    tool_use_id: toolUseID,
  },
  permissionToolOutputSchema(),
  signal,
)

// 处理 MCP 引导
async handleElicitation(
  serverName: string,
  message: string,
  requestedSchema?: Record<string, unknown>,
): Promise<ElicitResult> {
  return this.sendRequest<ElicitResult>(
    {
      subtype: 'elicitation',
      mcp_server_name: serverName,
      message,
      requested_schema: requestedSchema,
    },
    SDKControlElicitationResponseSchema(),
  )
}
```

## 依赖与外部交互

### 内部依赖
- `src/entrypoints/sdk/coreSchemas.ts` - 基础类型定义
- `src/utils/lazySchema.ts` - 延迟加载工具

### 外部依赖
- `zod/v4` - Schema 验证
- `@modelcontextprotocol/sdk` - MCP JSON-RPC 类型（运行时）

### 协议消费者
- **Python SDK** - 通过控制协议与 CLI 通信
- **VS Code 扩展** - 使用控制协议集成 Claude Code
- **CCR (Claude Code Remote)** - 远程执行环境
- **Bridge 模式** - claude.ai 网页端集成

## 风险、边界与改进建议

### 潜在风险

1. **协议版本兼容性**
   - 控制协议没有显式版本号，新增字段可能导致旧 SDK 不兼容
   - 建议：添加协议版本协商机制

2. **请求 ID 冲突**
   - `request_id` 使用 `randomUUID()` 生成，理论上可能冲突
   - 建议：添加命名空间或序列号机制

3. **大响应处理**
   - `SDKControlGetContextUsageResponse` 可能非常大（包含详细的令牌分解）
   - 建议：考虑分页或按需加载

4. **MCP 消息转发安全**
   - `SDKControlMcpMessageRequest` 直接转发 JSON-RPC 消息
   - 建议：添加消息大小限制和验证

### 边界情况

1. **并发权限请求**
   - 多个工具同时请求权限时的处理
   - `structuredIO.ts` 使用 `pendingRequests` Map 管理，需要正确处理并发

2. **取消请求的时机**
   - `SDKControlCancelRequestSchema` 可能在请求已处理后到达
   - 需要幂等处理

3. **Hook 回调超时**
   - `SDKHookCallbackMatcherSchema` 支持 timeout 字段
   - 但超时后的清理逻辑需要仔细处理

4. **环境变量更新**
   - `SDKUpdateEnvironmentVariablesMessage` 直接修改 `process.env`
   - 需要确保线程安全（Bun 的单线程模型缓解此问题）

### 改进建议

1. **协议文档化**
   - 从 schema 自动生成协议文档
   - 包含时序图和状态机

2. **请求批处理**
   - 考虑支持批量控制请求以减少往返

3. **流式响应**
   - 大响应（如上下文使用详情）支持流式传输

4. **类型安全增强**
   - 利用 Zod 的 branded types 区分不同类型的 ID（request_id, tool_use_id 等）

5. **监控和可观测性**
   - 添加控制请求/响应的指标收集
   - 记录延迟和错误率

6. **测试覆盖**
   - 为每种控制请求类型添加集成测试
   - 模拟 SDK 消费者进行端到端测试
