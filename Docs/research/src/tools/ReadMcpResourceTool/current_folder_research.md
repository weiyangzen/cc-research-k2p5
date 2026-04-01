# ReadMcpResourceTool 研究文档

## 1. 场景与职责

### 1.1 核心定位
`ReadMcpResourceTool` 是 Claude Code CLI 中用于读取 MCP (Model Context Protocol) 服务器资源的专用工具。它允许用户通过指定服务器名称和资源 URI，从已连接的 MCP 服务器中获取特定资源内容。

### 1.2 使用场景
- **资源读取**: 从 MCP 服务器读取特定 URI 标识的资源内容
- **二进制数据处理**: 自动检测并处理二进制资源（如图片、PDF等），将其持久化到磁盘而非直接返回 base64 编码
- **与 ListMcpResourcesTool 配合使用**: 先用 `ListMcpResourcesTool` 列举可用资源，再用 `ReadMcpResourceTool` 读取特定资源

### 1.3 工具分类
该工具被归类为**只读工具 (Read-only tool)**：
- 在 `ToolSelector.tsx` 中被归入 `READ_ONLY` 分类桶
- 在 `classifierDecision.ts` 中被列入 `SAFE_YOLO_ALLOWLISTED_TOOLS` 安全白名单
- 标记为 `isReadOnly: true`，表示不会修改系统状态

---

## 2. 功能点目的

### 2.1 主要功能

| 功能点 | 目的 | 实现方式 |
|--------|------|----------|
| 资源读取 | 从指定 MCP 服务器读取资源 | 调用 MCP SDK 的 `resources/read` 方法 |
| 服务器验证 | 确保目标服务器存在且已连接 | 检查 `mcpClients` 列表中的连接状态 |
| 二进制内容处理 | 避免将大体积 base64 数据直接放入上下文 | 自动解码并持久化到磁盘，返回文件路径 |
| 内容格式化 | 提供统一的输出格式 | 返回包含 URI、MIME 类型、文本内容或文件路径的结构化数据 |

### 2.2 输入参数

```typescript
{
  server: string;  // MCP 服务器名称（必需）
  uri: string;     // 资源 URI（必需）
}
```

### 2.3 输出结构

```typescript
{
  contents: Array<{
    uri: string;           // 资源 URI
    mimeType?: string;     // MIME 类型（可选）
    text?: string;         // 文本内容（可选）
    blobSavedTo?: string;  // 二进制文件保存路径（可选）
  }>
}
```

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 工具调用流程

```
┌─────────────────┐
│   用户调用      │
│ readMcpResource │
└────────┬────────┘
         │
         ▼
┌─────────────────────────┐
│ 1. 参数验证              │
│    - server: 字符串      │
│    - uri: 字符串         │
└────────┬────────────────┘
         │
         ▼
┌─────────────────────────┐
│ 2. 查找目标服务器        │
│    mcpClients.find(...) │
└────────┬────────────────┘
         │
    ┌────┴────┐
    │ 未找到?  │─────► 抛出错误：服务器未找到
    └────┬────┘
         │
    ┌────┴────┐
    │未连接?   │─────► 抛出错误：服务器未连接
    └────┬────┘
         │
    ┌────┴──────────────────┐
    │不支持 resources?      │─────► 抛出错误：服务器不支持资源
    └────┬──────────────────┘
         │
         ▼
┌─────────────────────────┐
│ 3. 建立/获取连接         │
│    ensureConnectedClient│
└────────┬────────────────┘
         │
         ▼
┌─────────────────────────┐
│ 4. 调用 MCP 协议         │
│    client.request({     │
│      method: 'resources/read',
│      params: { uri }    │
│    }, ReadResourceResultSchema)
└────────┬────────────────┘
         │
         ▼
┌─────────────────────────┐
│ 5. 处理返回内容          │
│    - 文本内容：直接返回  │
│    - 二进制内容：        │
│      * base64 解码       │
│      * 写入磁盘          │
│      * 返回文件路径      │
└────────┬────────────────┘
         │
         ▼
┌─────────────────────────┐
│ 6. 返回格式化结果        │
└─────────────────────────┘
```

#### 3.1.2 二进制内容处理流程

```typescript
// 伪代码展示二进制处理逻辑
for (const content of result.contents) {
  if ('text' in content) {
    // 文本内容：直接返回
    return { uri, mimeType, text: content.text }
  } else if ('blob' in content) {
    // 二进制内容：
    // 1. 生成唯一持久化 ID
    const persistId = `mcp-resource-${Date.now()}-${index}-${random}`
    
    // 2. base64 解码
    const buffer = Buffer.from(content.blob, 'base64')
    
    // 3. 写入磁盘（根据 MIME 类型确定扩展名）
    const result = await persistBinaryContent(buffer, mimeType, persistId)
    
    // 4. 返回文件路径信息
    return { 
      uri, 
      mimeType, 
      blobSavedTo: result.filepath,
      text: `Binary content saved to ${result.filepath}` 
    }
  }
}
```

### 3.2 数据结构

#### 3.2.1 输入 Schema (Zod)

```typescript
const inputSchema = z.object({
  server: z.string().describe('The MCP server name'),
  uri: z.string().describe('The resource URI to read'),
})
```

#### 3.2.2 输出 Schema (Zod)

```typescript
const outputSchema = z.object({
  contents: z.array(
    z.object({
      uri: z.string().describe('Resource URI'),
      mimeType: z.string().optional().describe('MIME type of the content'),
      text: z.string().optional().describe('Text content of the resource'),
      blobSavedTo: z.string().optional().describe('Path where binary blob content was saved'),
    }),
  ),
})
```

#### 3.2.3 MCP 协议相关类型

```typescript
// 来自 @modelcontextprotocol/sdk/types.js
interface ReadResourceResult {
  contents: Array<
    | { uri: string; mimeType?: string; text: string }
    | { uri: string; mimeType?: string; blob: string }
  >
}
```

### 3.3 协议与命令

#### 3.3.1 MCP 协议方法

| 方法 | 用途 | 参数 | 返回值 |
|------|------|------|--------|
| `resources/read` | 读取特定资源 | `{ uri: string }` | `ReadResourceResult` |

#### 3.3.2 使用的 MCP SDK Schema

- `ReadResourceResultSchema`: 验证资源读取结果的 Zod schema

### 3.4 工具配置属性

```typescript
{
  name: 'ReadMcpResourceTool',
  searchHint: 'read a specific MCP resource by URI',
  maxResultSizeChars: 100_000,
  shouldDefer: true,  // 延迟加载工具
  isConcurrencySafe: true,  // 支持并发调用
  isReadOnly: true,  // 只读操作
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件

| 文件路径 | 职责 | 关键导出 |
|----------|------|----------|
| `src/tools/ReadMcpResourceTool/ReadMcpResourceTool.ts` | 工具主逻辑 | `ReadMcpResourceTool`, `inputSchema`, `outputSchema`, `Output` |
| `src/tools/ReadMcpResourceTool/UI.tsx` | UI 渲染 | `renderToolUseMessage`, `renderToolResultMessage`, `userFacingName` |
| `src/tools/ReadMcpResourceTool/prompt.ts` | 提示文本 | `DESCRIPTION`, `PROMPT` |

### 4.2 依赖文件

| 文件路径 | 用途 |
|----------|------|
| `src/services/mcp/client.ts` | `ensureConnectedClient` - 确保 MCP 客户端连接 |
| `src/utils/mcpOutputStorage.ts` | `persistBinaryContent`, `getBinaryBlobSavedMessage` - 二进制内容持久化 |
| `src/utils/lazySchema.ts` | `lazySchema` - 延迟加载 Zod schema |
| `src/utils/terminal.ts` | `isOutputLineTruncated` - 检查输出是否被截断 |
| `src/utils/slowOperations.ts` | `jsonStringify` - JSON 序列化 |
| `src/Tool.ts` | `buildTool`, `ToolDef` - 工具构建基础设施 |

### 4.3 调用方

| 文件路径 | 调用方式 | 用途 |
|----------|----------|------|
| `src/tools.ts` | 静态导入 | 注册到全局工具列表 |
| `src/services/mcp/client.ts` | 动态条件添加 | 当 MCP 服务器支持 resources 能力时添加 |
| `src/components/agents/ToolSelector.tsx` | 工具名称引用 | 工具分类和选择 UI |

### 4.4 代码关键路径详解

#### 4.4.1 工具调用入口

**文件**: `src/tools/ReadMcpResourceTool/ReadMcpResourceTool.ts` (第 75-144 行)

```typescript
async call(input, { options: { mcpClients } }) {
  const { server: serverName, uri } = input

  // 1. 查找客户端
  const client = mcpClients.find(client => client.name === serverName)
  if (!client) { throw new Error(...) }
  if (client.type !== 'connected') { throw new Error(...) }
  if (!client.capabilities?.resources) { throw new Error(...) }

  // 2. 确保连接并调用
  const connectedClient = await ensureConnectedClient(client)
  const result = await connectedClient.client.request(
    { method: 'resources/read', params: { uri } },
    ReadResourceResultSchema,
  )

  // 3. 处理内容（文本或二进制）
  const contents = await Promise.all(
    result.contents.map(async (c, i) => {
      if ('text' in c) { return { uri: c.uri, mimeType: c.mimeType, text: c.text } }
      if ('blob' in c) {
        // 二进制处理逻辑...
        const persisted = await persistBinaryContent(...)
        return { uri: c.uri, mimeType: c.mimeType, blobSavedTo: persisted.filepath, text: ... }
      }
    }),
  )

  return { data: { contents } }
}
```

#### 4.4.2 工具注册

**文件**: `src/tools.ts` (第 76 行, 第 246 行)

```typescript
// 导入
import { ReadMcpResourceTool } from './tools/ReadMcpResourceTool/ReadMcpResourceTool.js'

// 在 getAllBaseTools 中添加到工具列表
export function getAllBaseTools(): Tools {
  return [
    // ... 其他工具
    ListMcpResourcesTool,
    ReadMcpResourceTool,
    // ...
  ]
}
```

#### 4.4.3 条件性添加到 MCP 服务器

**文件**: `src/services/mcp/client.ts` (第 2183-2191 行, 第 2358-2364 行)

```typescript
// 在 reconnectMcpServerImpl 和 getMcpToolsCommandsAndResources 中
const resourceTools: Tool[] = []
if (supportsResources && !resourceToolsAdded) {
  resourceToolsAdded = true
  resourceTools.push(ListMcpResourcesTool, ReadMcpResourceTool)
}
```

注意：资源工具**只在第一个支持 resources 的服务器**上添加，避免重复。

---

## 5. 依赖与外部交互

### 5.1 外部依赖

#### 5.1.1 NPM 包依赖

| 包名 | 用途 |
|------|------|
| `@modelcontextprotocol/sdk` | MCP 协议 SDK，提供 `ReadResourceResultSchema` 和类型定义 |
| `zod/v4` | Schema 验证和类型推断 |
| `react` | UI 渲染（通过 `UI.tsx`） |

#### 5.1.2 内部模块依赖

```
ReadMcpResourceTool/
├── ReadMcpResourceTool.ts
│   ├── @modelcontextprotocol/sdk/types.js (ReadResourceResultSchema)
│   ├── zod/v4 (z)
│   ├── ../../services/mcp/client.js (ensureConnectedClient)
│   ├── ../../Tool.js (buildTool, ToolDef)
│   ├── ../../utils/lazySchema.js (lazySchema)
│   ├── ../../utils/mcpOutputStorage.js (persistBinaryContent, getBinaryBlobSavedMessage)
│   ├── ../../utils/slowOperations.js (jsonStringify)
│   ├── ../../utils/terminal.js (isOutputLineTruncated)
│   ├── ./prompt.js (DESCRIPTION, PROMPT)
│   └── ./UI.js (renderToolResultMessage, renderToolUseMessage, userFacingName)
├── UI.tsx
│   ├── react
│   ├── zod/v4
│   ├── ../../components/MessageResponse.js
│   ├── ../../components/shell/OutputLine.js
│   ├── ../../ink.js (Box, Text)
│   ├── ../../Tool.js (ToolProgressData)
│   ├── ../../types/message.js (ProgressMessage)
│   ├── ../../utils/slowOperations.js (jsonStringify)
│   └── ./ReadMcpResourceTool.js (inputSchema, Output)
└── prompt.ts
    └── 无外部依赖（纯字符串常量）
```

### 5.2 与 MCP 服务器的交互

#### 5.2.1 连接管理

通过 `ensureConnectedClient` 函数管理连接：
- 如果客户端已连接，直接返回
- 如果连接断开，自动重新连接
- SDK 类型的服务器特殊处理（在进程内运行）

#### 5.2.2 协议交互

使用 MCP SDK 的 `Client.request` 方法发送 JSON-RPC 请求：

```typescript
const result = await connectedClient.client.request(
  {
    method: 'resources/read',
    params: { uri },
  },
  ReadResourceResultSchema,
)
```

### 5.3 与工具系统的集成

#### 5.3.1 延迟加载 (Deferred Loading)

`shouldDefer: true` 表示该工具：
- 初始系统提示中**不包含**完整 schema
- 需要通过 `ToolSearchTool` 搜索后才能使用
- 减少初始上下文大小

#### 5.3.2 工具分类

在 `classifierDecision.ts` 中被标记为安全工具：
```typescript
const SAFE_YOLO_ALLOWLISTED_TOOLS = new Set([
  // ...
  'ReadMcpResourceTool', // no exported constant
  // ...
])
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 安全风险

| 风险点 | 描述 | 缓解措施 |
|--------|------|----------|
| 二进制文件持久化 | 自动将二进制内容写入磁盘可能消耗大量存储 | 依赖底层 `persistBinaryContent` 的实现限制 |
| 服务器验证不足 | 仅检查服务器是否存在和连接状态 | 需要配合权限系统使用 |
| URI 注入 | 未对 URI 参数进行严格验证 | 依赖 MCP 服务器的安全实现 |

#### 6.1.2 性能风险

| 风险点 | 描述 | 缓解措施 |
|--------|------|----------|
| 大文件处理 | 大体积二进制文件可能导致内存压力 | 使用流式处理（当前实现使用 Buffer） |
| 并发调用 | 标记为 `isConcurrencySafe: true`，但底层 MCP 调用可能有瓶颈 | 依赖 MCP SDK 的连接管理 |
| 连接超时 | 网络问题可能导致长时间等待 | 依赖 `ensureConnectedClient` 的超时机制 |

### 6.2 边界条件

#### 6.2.1 输入边界

| 边界条件 | 行为 |
|----------|------|
| `server` 为空字符串 | 无法匹配任何服务器，返回"服务器未找到"错误 |
| `uri` 为空字符串 | 传递给 MCP 服务器，行为取决于服务器实现 |
| 服务器不存在 | 抛出错误，列出可用服务器 |
| 服务器未连接 | 抛出错误，提示服务器未连接 |
| 服务器不支持 resources | 抛出错误，提示服务器不支持资源 |

#### 6.2.2 输出边界

| 边界条件 | 行为 |
|----------|------|
| 资源不存在 | 依赖 MCP 服务器返回错误 |
| 返回空内容数组 | 返回 `{ contents: [] }` |
| 二进制内容保存失败 | 返回包含错误信息的文本内容 |
| 输出超过 maxResultSizeChars | 依赖 `isResultTruncated` 检查 |

### 6.3 改进建议

#### 6.3.1 功能增强

1. **分页支持**
   - 当前：一次性返回所有内容
   - 建议：添加 offset/limit 参数支持大资源分页读取

2. **缓存机制**
   - 当前：每次调用都重新读取
   - 建议：添加资源内容缓存，配合 MCP 服务器的 `resources/list_changed` 通知刷新

3. **进度反馈**
   - 当前：无进度反馈（对于大资源读取）
   - 建议：添加 `onProgress` 回调支持大资源下载进度

#### 6.3.2 错误处理改进

1. **更详细的错误分类**
   ```typescript
   // 建议添加更细粒度的错误类型
   type ReadResourceError =
     | { type: 'SERVER_NOT_FOUND'; availableServers: string[] }
     | { type: 'NOT_CONNECTED' }
     | { type: 'RESOURCES_NOT_SUPPORTED' }
     | { type: 'RESOURCE_NOT_FOUND'; uri: string }
     | { type: 'PERMISSION_DENIED' }
     | { type: 'NETWORK_ERROR'; cause: Error }
   ```

2. **自动重试机制**
   - 对于网络瞬态错误，添加指数退避重试

#### 6.3.3 代码质量改进

1. **Schema 复用**
   - 当前 `outputSchema` 内联定义了内容项结构
   - 建议：提取可复用的 `ResourceContentSchema`

2. **类型安全**
   - 当前使用 `as ReadResourceResult` 类型断言
   - 建议：利用 Zod 的 `infer` 进行运行时类型验证

3. **测试覆盖**
   - 建议添加单元测试覆盖：
     - 文本内容读取
     - 二进制内容处理
     - 各种错误场景
     - 并发调用场景

#### 6.3.4 架构改进

1. **与 ListMcpResourcesTool 的协调**
   - 当前两个工具独立
   - 建议：考虑添加资源元数据缓存共享机制

2. **资源订阅支持**
   - MCP 协议支持 `resources/subscribe` 和 `resources/unsubscribe`
   - 建议：添加对资源变更通知的支持

---

## 7. 相关文档链接

### 7.1 内部文档

- `src/tools/ListMcpResourcesTool/` - 相关资源列表工具
- `src/services/mcp/client.ts` - MCP 客户端实现
- `src/services/mcp/types.ts` - MCP 类型定义

### 7.2 外部文档

- [Model Context Protocol Specification](https://modelcontextprotocol.io/)
- [MCP TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk)

---

## 8. 变更历史

| 日期 | 变更 | 作者 |
|------|------|------|
| 2026-04-01 | 初始研究文档 | kimi-researcher |

---

*文档生成时间: 2026-04-01*
*研究范围: src/tools/ReadMcpResourceTool/*
*执行器: kimi (k2p5)*
