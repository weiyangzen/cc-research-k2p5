# ListMcpResourcesTool 深度研究文档

## 1. 场景与职责

### 1.1 定位与目的
`ListMcpResourcesTool` 是 Claude Code CLI 中用于与 **MCP (Model Context Protocol)** 服务器交互的基础工具之一。其核心职责是**列举已配置的 MCP 服务器上可用的资源 (Resources)**。

MCP 资源是一种标准化的数据暴露机制，允许 MCP 服务器向客户端提供结构化数据访问能力（如文件、数据库记录、API 端点等）。`ListMcpResourcesTool` 作为发现层，使模型能够：
- 发现所有可用 MCP 服务器上的资源
- 按服务器名称过滤资源
- 获取资源的元数据（URI、名称、MIME 类型、描述）

### 1.2 使用场景
1. **资源发现**：用户或模型需要了解哪些 MCP 资源可用
2. **动态工具加载**：配合 `ReadMcpResourceTool` 实现资源的读取
3. **MCP 服务器管理**：在 Agent 或协调器模式下管理多服务器资源

### 1.3 与相关工具的关系
| 工具 | 职责 | 关系 |
|------|------|------|
| `ListMcpResourcesTool` | 列举 MCP 资源 | 本工具，发现层 |
| `ReadMcpResourceTool` | 读取指定 URI 的资源内容 | 下游消费工具 |
| `MCPTool` | 调用 MCP 服务器的工具 | 同层不同功能 |
| `McpAuthTool` | 处理 MCP 服务器认证 | 认证辅助 |

---

## 2. 功能点目的

### 2.1 核心功能

#### 2.1.1 资源列举
- **全量列举**：获取所有已连接 MCP 服务器的资源列表
- **按服务器过滤**：通过 `server` 参数指定特定服务器
- **错误隔离**：单个服务器失败不影响其他服务器的结果

#### 2.1.2 资源元数据返回
每个资源对象包含以下字段：
```typescript
{
  uri: string;          // 资源唯一标识符
  name: string;         // 资源名称
  mimeType?: string;    // MIME 类型（可选）
  description?: string; // 资源描述（可选）
  server: string;       // 所属服务器名称
}
```

### 2.2 工具属性

| 属性 | 值 | 说明 |
|------|-----|------|
| `shouldDefer` | `true` | 延迟加载工具，需通过 ToolSearch 激活 |
| `isConcurrencySafe` | `true` | 可并发执行 |
| `isReadOnly` | `true` | 只读操作，不修改状态 |
| `maxResultSizeChars` | `100,000` | 结果大小上限 |
| `userFacingName` | `listMcpResources` | 用户可见名称 |
| `searchHint` | `list resources from connected MCP servers` | 搜索提示 |

### 2.3 输入输出契约

**输入 Schema** (`inputSchema`):
```typescript
z.object({
  server: z.string().optional()  // 可选的服务器名称过滤器
})
```

**输出 Schema** (`outputSchema`):
```typescript
z.array(z.object({
  uri: z.string(),
  name: z.string(),
  mimeType: z.string().optional(),
  description: z.string().optional(),
  server: z.string()
}))
```

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 调用流程图
```
┌─────────────────────────────────────────────────────────────────┐
│  ListMcpResourcesTool.call(input, context)                      │
├─────────────────────────────────────────────────────────────────┤
│  1. 解析输入参数: { server?: string }                           │
│  2. 从 context.options.mcpClients 获取客户端列表                │
│  3. 如指定 server，过滤客户端列表                               │
│  4. 对未找到的指定服务器抛出 Error                              │
│  5. 并行处理所有目标客户端:                                     │
│     ├─ 跳过非 'connected' 状态的客户端                          │
│     ├─ 调用 ensureConnectedClient(client) 确保连接有效          │
│     └─ 调用 fetchResourcesForClient(fresh) 获取资源             │
│  6. 合并所有结果并返回                                          │
└─────────────────────────────────────────────────────────────────┘
```

#### 3.1.2 核心代码逻辑
```typescript
// src/tools/ListMcpResourcesTool/ListMcpResourcesTool.ts:66-101
async call(input, { options: { mcpClients } }) {
  const { server: targetServer } = input

  // 1. 过滤目标客户端
  const clientsToProcess = targetServer
    ? mcpClients.filter(client => client.name === targetServer)
    : mcpClients

  // 2. 验证指定服务器存在
  if (targetServer && clientsToProcess.length === 0) {
    throw new Error(`Server "${targetServer}" not found...`)
  }

  // 3. 并行获取资源（带错误隔离）
  const results = await Promise.all(
    clientsToProcess.map(async client => {
      if (client.type !== 'connected') return []
      try {
        const fresh = await ensureConnectedClient(client)
        return await fetchResourcesForClient(fresh)
      } catch (error) {
        logMCPError(client.name, errorMessage(error))
        return []  // 单个失败不影响整体
      }
    }),
  )

  return { data: results.flat() }
}
```

### 3.2 数据结构

#### 3.2.1 ServerResource 类型
```typescript
// src/services/mcp/types.ts:229
export type ServerResource = Resource & { server: string }

// Resource 来自 @modelcontextprotocol/sdk/types.js
interface Resource {
  uri: string;
  name: string;
  mimeType?: string;
  description?: string;
}
```

#### 3.2.2 MCP 服务器连接类型
```typescript
// src/services/mcp/types.ts:179-227
export type ConnectedMCPServer = {
  client: Client
  name: string
  type: 'connected'
  capabilities: ServerCapabilities
  serverInfo?: { name: string; version: string }
  instructions?: string
  config: ScopedMcpServerConfig
  cleanup: () => Promise<void>
}

export type MCPServerConnection =
  | ConnectedMCPServer
  | FailedMCPServer
  | NeedsAuthMCPServer
  | PendingMCPServer
  | DisabledMCPServer
```

### 3.3 协议与通信

#### 3.3.1 MCP 协议交互
`ListMcpResourcesTool` 通过 MCP SDK 与服务器通信：

1. **连接管理**：通过 `ensureConnectedClient()` 确保连接有效
2. **资源列举**：使用 `fetchResourcesForClient()` 发送 `resources/list` 请求
3. **缓存机制**：LRU 缓存按服务器名称缓存结果

#### 3.3.2 fetchResourcesForClient 实现
```typescript
// src/services/mcp/client.ts:2000-2031
export const fetchResourcesForClient = memoizeWithLRU(
  async (client: MCPServerConnection): Promise<ServerResource[]> => {
    if (client.type !== 'connected') return []

    try {
      if (!client.capabilities?.resources) {
        return []
      }

      // 发送 MCP resources/list 请求
      const result = await client.client.request(
        { method: 'resources/list' },
        ListResourcesResultSchema,
      )

      if (!result.resources) return []

      // 添加服务器名称到每个资源
      return result.resources.map(resource => ({
        ...resource,
        server: client.name,
      }))
    } catch (error) {
      logMCPError(client.name, `Failed to fetch resources: ${errorMessage(error)}`)
      return []
    }
  },
  (client: MCPServerConnection) => client.name,
  MCP_FETCH_CACHE_SIZE,  // 20
)
```

### 3.4 缓存策略

| 缓存层级 | 机制 | 失效条件 |
|----------|------|----------|
| `fetchResourcesForClient` | LRU (size=20) | `onclose` 事件、`resources/list_changed` 通知 |
| `ensureConnectedClient` | memoize | 连接断开、session 过期 |

---

## 4. 关键代码路径与文件引用

### 4.1 本工具文件

| 文件 | 职责 |
|------|------|
| `src/tools/ListMcpResourcesTool/ListMcpResourcesTool.ts` | 工具主实现，包含 call 逻辑和 schema 定义 |
| `src/tools/ListMcpResourcesTool/prompt.ts` | 工具名称常量、描述、提示模板 |
| `src/tools/ListMcpResourcesTool/UI.tsx` | UI 渲染：工具使用消息和结果消息 |

### 4.2 依赖文件

| 文件 | 职责 |
|------|------|
| `src/services/mcp/client.ts` | MCP 客户端管理、`fetchResourcesForClient`、`ensureConnectedClient` |
| `src/services/mcp/types.ts` | MCP 类型定义：`ServerResource`、`ConnectedMCPServer` 等 |
| `src/Tool.ts` | `Tool` 类型定义、`buildTool` 工厂函数 |

### 4.3 调用方文件

| 文件 | 引用方式 | 职责 |
|------|----------|------|
| `src/tools.ts` | 直接 import | 注册到全局工具列表 `getAllBaseTools()` |
| `src/services/mcp/client.ts` | 直接 import | 在 `reconnectMcpServerImpl` 和 `getMcpToolsCommandsAndResources` 中作为资源工具添加 |
| `src/components/agents/ToolSelector.tsx` | 直接 import | 归类为 READ_ONLY 工具桶 |
| `src/utils/streamlinedTransform.ts` | import 常量 | 归类为 READ_TOOLS |
| `src/utils/permissions/classifierDecision.ts` | import 常量 | 加入 SAFE_YOLO_ALLOWLISTED_TOOLS |

### 4.4 代码引用详情

```typescript
// src/tools.ts:75
import { ListMcpResourcesTool } from './tools/ListMcpResourcesTool/ListMcpResourcesTool.js'

// src/tools.ts:245 - 注册到基础工具列表
export function getAllBaseTools(): Tools {
  return [
    // ... 其他工具
    ListMcpResourcesTool,
    ReadMcpResourceTool,
    // ...
  ]
}

// src/tools.ts:301-303 - 特殊工具处理
const specialTools = new Set([
  ListMcpResourcesTool.name,
  ReadMcpResourceTool.name,
  SYNTHETIC_OUTPUT_TOOL_NAME,
])
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

#### 5.1.1 NPM 包
| 包名 | 用途 |
|------|------|
| `zod/v4` | Schema 验证和类型定义 |
| `@modelcontextprotocol/sdk` | MCP 协议客户端实现 |

#### 5.1.2 内部工具函数
| 函数 | 来源 | 用途 |
|------|------|------|
| `ensureConnectedClient` | `src/services/mcp/client.ts` | 确保 MCP 客户端连接有效 |
| `fetchResourcesForClient` | `src/services/mcp/client.ts` | 获取服务器资源列表 |
| `buildTool` | `src/Tool.ts` | 工具工厂函数 |
| `lazySchema` | `src/utils/lazySchema.ts` | 延迟加载 schema |
| `logMCPError` | `src/utils/log.ts` | MCP 错误日志 |
| `jsonStringify` | `src/utils/slowOperations.ts` | JSON 序列化 |
| `isOutputLineTruncated` | `src/utils/terminal.ts` | 输出截断检测 |

### 5.2 运行时上下文

工具通过 `ToolUseContext` 获取运行时依赖：
```typescript
interface ToolUseContext {
  options: {
    mcpClients: MCPServerConnection[]  // 关键依赖：MCP 客户端列表
    // ... 其他选项
  }
  // ... 其他上下文
}
```

### 5.3 MCP 服务器生命周期

```
┌─────────────────────────────────────────────────────────────────┐
│                     MCP 服务器生命周期                           │
├─────────────────────────────────────────────────────────────────┤
│  配置加载 (mcp.json / claude.config.json)                       │
│         ↓                                                       │
│  connectToServer() - 建立连接                                   │
│         ↓                                                       │
│  getMcpToolsCommandsAndResources() - 获取工具/命令/资源         │
│         ↓                                                       │
│  fetchResourcesForClient() - 缓存资源列表                       │
│         ↓                                                       │
│  ListMcpResourcesTool.call() - 查询资源                         │
│         ↓                                                       │
│  [onclose] / [resources/list_changed] → 缓存失效                │
└─────────────────────────────────────────────────────────────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 缓存一致性风险
- **问题**：`fetchResourcesForClient` 使用 LRU 缓存，虽在 `onclose` 和 `resources/list_changed` 时失效，但如果服务器在通知机制外变更资源，缓存可能过期
- **缓解**：缓存大小限制为 20，且每次调用 `ensureConnectedClient` 验证连接状态

#### 6.1.2 错误隔离边界
- **现状**：单个服务器失败返回空数组，不阻断其他服务器
- **风险**：用户可能无法感知部分服务器失败，导致资源列表不完整
- **代码体现**：
  ```typescript
  try {
    const fresh = await ensureConnectedClient(client)
    return await fetchResourcesForClient(fresh)
  } catch (error) {
    logMCPError(client.name, errorMessage(error))
    return []  // 静默失败
  }
  ```

#### 6.1.3 异步 Agent 限制
- **现状**：`constants/tools.ts:100` 明确标记 `ListMcpResourcesTool: TBD` 在异步 Agent 中
- **影响**：异步 Agent 暂时无法使用 MCP 资源功能

### 6.2 边界条件

| 场景 | 行为 |
|------|------|
| 无 MCP 客户端 | 返回空数组 |
| 指定服务器不存在 | 抛出 Error，列出可用服务器 |
| 指定服务器未连接 | 抛出 Error |
| 服务器不支持 resources | 返回空数组（通过 capabilities 检查） |
| 结果超过 maxResultSizeChars | 通过 `isResultTruncated` 标记 |

### 6.3 改进建议

#### 6.3.1 错误可见性增强
```typescript
// 建议：在返回结果中包含错误信息，而非静默忽略
return {
  data: results.flat(),
  errors: failedServers.length > 0 ? failedServers : undefined
}
```

#### 6.3.2 支持分页
- 当前实现一次性返回所有资源
- 建议：支持 MCP 协议的分页参数 (`cursor`)，处理大量资源场景

#### 6.3.3 资源变更订阅
- 当前依赖服务器主动发送 `resources/list_changed` 通知
- 建议：增加轮询机制或 WebSocket 订阅，用于不支持通知的服务器

#### 6.3.4 异步 Agent 支持
- 解除 `ASYNC_AGENT_ALLOWED_TOOLS` 中的 TBD 限制
- 评估在异步 Agent 中使用 MCP 资源的安全性和可行性

#### 6.3.5 结果排序与过滤
- 当前返回原始顺序
- 建议：支持按名称、服务器、MIME 类型排序和过滤

### 6.4 测试建议

| 测试场景 | 验证点 |
|----------|--------|
| 多服务器环境 | 正确聚合所有服务器资源 |
| 单服务器失败 | 其他服务器结果不受影响 |
| 缓存失效 | `onclose` 和 `resources/list_changed` 后重新获取 |
| 大结果集 | 截断逻辑正确工作 |
| 无权限服务器 | 优雅处理认证失败 |

---

## 7. 附录

### 7.1 相关常量
```typescript
// src/tools/ListMcpResourcesTool/prompt.ts
export const LIST_MCP_RESOURCES_TOOL_NAME = 'ListMcpResourcesTool'

// src/tools/ListMcpResourcesTool/ListMcpResourcesTool.ts
maxResultSizeChars: 100_000
```

### 7.2 相关环境变量
| 变量 | 影响 |
|------|------|
| `MCP_FETCH_CACHE_SIZE` | 控制 `fetchResourcesForClient` 缓存大小（默认 20） |
| `MCP_TIMEOUT` | 连接超时时间 |

### 7.3 版本历史
- **引入版本**：与 MCP 协议支持同时引入
- **最近变更**：增加了 LRU 缓存机制和错误隔离
