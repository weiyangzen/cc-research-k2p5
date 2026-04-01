# MCPTool 深度研究文档

## 1. 场景与职责

### 1.1 核心定位
MCPTool 是 Claude Code 中用于集成 **Model Context Protocol (MCP)** 服务器的通用工具包装器。MCP 是 Anthropic 推出的开放协议，允许 AI 助手通过标准化接口连接外部数据源、工具和服务。

### 1.2 使用场景
- **外部工具集成**：连接 Slack、GitHub、Google Drive、Notion 等第三方服务
- **本地工具执行**：通过 stdio 运行本地 MCP 服务器（如文件系统访问、Git 操作）
- **远程服务调用**：通过 SSE/HTTP/WebSocket 连接远程 MCP 服务器
- **IDE 集成**：通过 sse-ide/ws-ide 传输类型与 IDE 插件通信
- **Claude.ai 托管服务**：通过代理连接 Anthropic 托管的 MCP 服务器

### 1.3 架构角色
```
┌─────────────────────────────────────────────────────────────┐
│                      Claude Code Core                        │
├─────────────────────────────────────────────────────────────┤
│  Tool Execution Layer (src/services/tools/toolExecution.ts) │
├─────────────────────────────────────────────────────────────┤
│  MCP Client (src/services/mcp/client.ts)                    │
│  - 连接管理 (stdio/sse/http/ws/sdk)                         │
│  - 工具发现 (tools/list)                                     │
│  - 工具调用 (tools/call)                                     │
├─────────────────────────────────────────────────────────────┤
│  MCPTool (src/tools/MCPTool/)                               │
│  - 工具定义模板 (MCPTool.ts)                                 │
│  - UI 渲染 (UI.tsx)                                          │
│  - 工具分类 (classifyForCollapse.ts)                         │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 MCPTool.ts - 工具定义模板
| 功能点 | 目的 |
|--------|------|
| `inputSchema` | 使用 `z.object({}).passthrough()` 允许任意输入，因为 MCP 工具定义自己的 schema |
| `outputSchema` | 定义输出为字符串类型的 MCP 工具执行结果 |
| `isMcp: true` | 标记为 MCP 工具，用于工具过滤和特殊处理 |
| `maxResultSizeChars: 100_000` | 限制结果大小为 10 万字符，防止上下文溢出 |
| `checkPermissions` | 返回 `passthrough` 行为，实际权限检查在 mcpClient.ts 中实现 |
| `mapToolResultToToolResultBlockParam` | 将工具结果映射为 Anthropic API 的 tool_result 块格式 |

### 2.2 UI.tsx - 用户界面渲染
| 功能点 | 目的 |
|--------|------|
| `renderToolUseMessage` | 渲染工具调用时的输入参数摘要（非详细模式截断至 80 字符） |
| `renderToolUseProgressMessage` | 渲染进度消息，支持进度条和百分比显示 |
| `renderToolResultMessage` | 渲染工具执行结果，支持多种输出格式（文本、图像、JSON） |
| `MCPTextOutput` | 智能文本输出组件，支持 JSON 解包、扁平化键值对显示 |
| `trySlackSendCompact` | 特殊处理 Slack 发送消息结果，显示简洁的频道链接 |
| `tryUnwrapTextPayload` | 解包 JSON 中的主导文本载荷（如 `{"messages": "..."}`） |
| `tryFlattenJson` | 将小型扁平 JSON 对象渲染为对齐的键值对列表 |

### 2.3 classifyForCollapse.ts - 工具分类
| 功能点 | 目的 |
|--------|------|
| `SEARCH_TOOLS` | 定义 100+ 个搜索类工具名称（slack_search_*, search_code, brave_web_search 等） |
| `READ_TOOLS` | 定义 400+ 个读取类工具名称（read_*, get_*, list_* 等） |
| `classifyMcpToolForCollapse` | 判断工具是否为搜索/读取操作，用于 UI 折叠显示 |
| `normalize` | 将 camelCase/kebab-case 工具名规范化为 snake_case |

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 MCP 工具发现与注册流程
```typescript
// src/services/mcp/client.ts:fetchToolsForClient
1. 检查服务器能力 (client.capabilities?.tools)
2. 调用 tools/list 方法获取工具列表
3. 对每个 MCP 工具创建 Tool 对象：
   - 继承 MCPTool 基类属性
   - 设置 name: skipPrefix ? tool.name : `mcp__${server}__${tool}`
   - 存储 mcpInfo: { serverName, toolName }
   - 从 tool.annotations 映射 isReadOnly/isDestructive/isOpenWorld
   - 设置 inputJSONSchema: tool.inputSchema
   - 重写 call 方法为 callMCPToolWithUrlElicitationRetry
```

#### 3.1.2 MCP 工具调用流程
```typescript
// src/services/mcp/client.ts:callMCPTool
1. 设置 30 秒进度日志间隔
2. 使用 Promise.race 实现超时控制（默认 ~27.8 小时）
3. 调用 client.callTool() 发送请求
4. 处理 onprogress 回调，转换为 MCPProgress 事件
5. 检查结果中的 isError 标志，抛出 McpToolCallError
6. 调用 processMCPResult 处理结果：
   - transformMCPResult: 转换各种内容类型
   - mcpContentNeedsTruncation: 检查是否需要截断
   - truncateMcpContentIfNeeded: 执行截断或持久化到文件
```

#### 3.1.3 进度报告流程
```typescript
// MCPProgress 数据结构（来自 src/types/tools.js，通过 Tool.ts 导入）
type MCPProgress = {
  type: 'mcp_progress'
  status: 'started' | 'progress' | 'completed' | 'failed'
  serverName: string
  toolName: string
  progress?: number
  total?: number
  progressMessage?: string
  elapsedTimeMs?: number
}

// 进度事件流向：
SDK onprogress → callMCPTool onProgress → fetchToolsForClient onProgress → 
ToolCallProgress → UI renderToolUseProgressMessage → ProgressBar 组件
```

### 3.2 关键数据结构

#### 3.2.1 MCPTool 定义结构
```typescript
// src/tools/MCPTool/MCPTool.ts
export const MCPTool = buildTool({
  isMcp: true,
  name: 'mcp',                    // 在 mcpClient.ts 中被覆盖
  maxResultSizeChars: 100_000,
  inputSchema: z.object({}).passthrough(),  // 接受任意输入
  outputSchema: z.string(),
  // 渲染函数来自 UI.tsx
  renderToolUseMessage,
  renderToolUseProgressMessage,
  renderToolResultMessage,
})
```

#### 3.2.2 MCP 工具结果类型
```typescript
// src/utils/mcpValidation.ts
export type MCPToolResult = string | ContentBlockParam[] | undefined

// ContentBlockParam 支持：
// - { type: 'text', text: string }
// - { type: 'image', source: { type: 'base64', data: string, media_type: string } }
```

#### 3.2.3 工具分类结果
```typescript
// src/tools/MCPTool/classifyForCollapse.ts
export function classifyMcpToolForCollapse(
  _serverName: string,
  toolName: string,
): { isSearch: boolean; isRead: boolean }
```

### 3.3 协议与命令

#### 3.3.1 MCP 协议方法
| 方法 | 用途 | 文件位置 |
|------|------|----------|
| `tools/list` | 获取服务器提供的工具列表 | client.ts:1753 |
| `tools/call` | 调用指定工具 | client.ts:3092 |
| `resources/list` | 获取资源列表 | client.ts:2009 |
| `prompts/list` | 获取提示模板列表 | client.ts:2043 |

#### 3.3.2 传输类型支持
| 类型 | 用途 | 实现类 |
|------|------|--------|
| `stdio` | 本地子进程 | StdioClientTransport |
| `sse` | 服务器发送事件 | SSEClientTransport |
| `http` | Streamable HTTP | StreamableHTTPClientTransport |
| `ws` | WebSocket | WebSocketTransport |
| `sdk` | 进程内 SDK 服务器 | SdkControlClientTransport |
| `claudeai-proxy` | Claude.ai 代理 | StreamableHTTPClientTransport + 认证 |

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件结构
```
src/tools/MCPTool/
├── MCPTool.ts              # 工具定义模板（基类）
├── UI.tsx                  # UI 渲染组件
├── classifyForCollapse.ts  # 工具分类逻辑
└── prompt.ts               # 提示模板（空，实际在 mcpClient.ts 覆盖）
```

### 4.2 关键调用链

#### 4.2.1 工具初始化链
```
main.tsx
  └── getMcpToolsCommandsAndResources()
        └── src/services/mcp/client.ts:2226
              └── connectToServer()  // 建立连接
              └── fetchToolsForClient()  // 获取工具列表
                    └── 为每个 MCP 工具创建 Tool 对象（基于 MCPTool 模板）
```

#### 4.2.2 工具执行链
```
toolExecution.ts:runToolUse()
  └── checkPermissionsAndCallTool()
        └── tool.call()  // 实际调用在 mcpClient.ts 中定义
              └── callMCPToolWithUrlElicitationRetry()
                    └── callMCPTool()
                          └── client.callTool()  // MCP SDK 调用
```

#### 4.2.3 UI 渲染链
```
MessageResponse.tsx / 相关渲染器
  └── tool.renderToolUseMessage()  // MCPTool.ts 引用 UI.tsx
        └── UI.tsx:renderToolUseMessage()
  └── tool.renderToolUseProgressMessage()
        └── UI.tsx:renderToolUseProgressMessage()
  └── tool.renderToolResultMessage()
        └── UI.tsx:renderToolResultMessage()
```

### 4.3 配置与常量

#### 4.3.1 输出限制常量
```typescript
// src/tools/MCPTool/UI.tsx
const MCP_OUTPUT_WARNING_THRESHOLD_TOKENS = 10_000  // 大输出警告阈值
const MAX_INPUT_VALUE_CHARS = 80                     // 非详细模式输入截断
const MAX_FLAT_JSON_KEYS = 12                        // 最大扁平 JSON 键数
const MAX_FLAT_JSON_CHARS = 5_000                    // 最大扁平 JSON 字符数
const MAX_JSON_PARSE_CHARS = 200_000                 // 最大 JSON 解析字符数
const UNWRAP_MIN_STRING_LEN = 200                    // 解包最小字符串长度
```

#### 4.3.2 工具分类常量
```typescript
// src/tools/MCPTool/classifyForCollapse.ts
const SEARCH_TOOLS = new Set([  // 140+ 个搜索工具
  'slack_search_public',
  'search_code',
  'brave_web_search',
  // ...
])

const READ_TOOLS = new Set([  // 400+ 个读取工具
  'slack_read_channel',
  'get_file_contents',
  'read_file',
  // ...
])
```

---

## 5. 依赖与外部交互

### 5.1 直接依赖

| 依赖 | 用途 | 路径 |
|------|------|------|
| `@modelcontextprotocol/sdk` | MCP 协议客户端实现 | client.ts 多处 |
| `zod/v4` | Schema 验证 | MCPTool.ts |
| `react` | UI 渲染 | UI.tsx |
| `figures` | CLI 图标 | UI.tsx |
| `lodash-es` | 工具函数（memoize, mapValues 等） | client.ts |

### 5.2 内部模块依赖

```
MCPTool.ts
  ├── ../../Tool.js                    # buildTool, ToolDef
  ├── ../../utils/lazySchema.js        # 延迟 schema 加载
  ├── ../../utils/permissions/PermissionResult.js
  ├── ../../utils/terminal.js          # isOutputLineTruncated
  └── ./UI.js                          # 渲染函数

UI.tsx
  ├── ../../types/tools.js             # MCPProgress 类型
  ├── ../../components/design-system/ProgressBar.js
  ├── ../../components/MessageResponse.js
  ├── ../../components/shell/OutputLine.js
  ├── ../../utils/mcpValidation.js     # getContentSizeEstimate, MCPToolResult
  └── ../../utils/slowOperations.js    # jsonParse, jsonStringify

classifyForCollapse.ts
  └── 无外部依赖（纯工具名匹配）
```

### 5.3 调用方（谁使用 MCPTool）

| 调用方 | 用途 | 路径 |
|--------|------|------|
| `mcp/client.ts` | 基于 MCPTool 模板创建实际 MCP 工具 | src/services/mcp/client.ts:1770 |
| `Tool.ts` | 导入并重新导出 MCPProgress 类型 | src/Tool.ts:52,68 |
| `toolExecution.ts` | 执行 MCP 工具调用 | src/services/tools/toolExecution.ts |
| `MCPToolDetailView.tsx` | 显示 MCP 工具详情 | src/components/mcp/MCPToolDetailView.tsx |

### 5.4 被调用方（MCPTool 调用谁）

| 被调用方 | 用途 | 路径 |
|----------|------|------|
| `mcp/client.ts` | 实际工具调用实现 | src/services/mcp/client.ts:callMCPTool |
| `mcpValidation.ts` | 结果验证和截断 | src/utils/mcpValidation.ts |
| `OutputLine.tsx` | 文本输出渲染 | src/components/shell/OutputLine.tsx |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 安全风险
| 风险 | 描述 | 缓解措施 |
|------|------|----------|
| 任意代码执行 | stdio MCP 服务器可能执行恶意代码 | 权限系统提示用户确认 |
| OAuth 令牌泄露 | 远程服务器可能窃取访问令牌 | 15 分钟认证缓存，过期重新授权 |
| 大输出 DoS | 恶意服务器返回超大响应 | 25,000 token 截断限制 |
| 会话劫持 | HTTP 会话过期后未正确处理 | 404/-32001 错误检测和自动重连 |

#### 6.1.2 稳定性风险
| 风险 | 描述 | 缓解措施 |
|------|------|----------|
| 连接泄漏 | stdio 子进程未正确终止 | SIGINT→SIGTERM→SIGKILL 渐进式终止 |
| 内存泄漏 | stderr 输出无限累积 | 64MB 上限截断 |
| 挂起调用 | SSE 流中断导致 callTool 挂起 | 3 次错误后强制关闭传输 |
| 缓存不一致 | 重连后缓存未清除 | onclose 中清除所有相关缓存 |

### 6.2 边界情况

#### 6.2.1 输入边界
- **空输入**：`renderToolUseMessage` 返回空字符串（`Object.keys(input).length === 0`）
- **超大输入**：非详细模式截断至 80 字符
- **特殊字符**：`recursivelySanitizeUnicode` 处理非 Unicode 字符

#### 6.2.2 输出边界
- **空输出**：显示 `(No content)`
- **图像输出**：显示 `[Image]` 占位符
- **超大 JSON**：>200KB 不尝试解析，直接显示
- **截断输出**：显示警告图标和 token 估算

#### 6.2.3 连接边界
- **会话过期**：HTTP 404 + JSON-RPC -32001 触发重连
- **认证失败**：401 错误触发 `McpAuthError`
- **URL Elicitation**：-32042 错误码触发用户确认流程

### 6.3 改进建议

#### 6.3.1 架构改进
1. **类型定义集中化**：`MCPProgress` 类型定义在 `src/types/tools.js`（不存在于源码树，可能是构建时生成），建议明确定义在 `src/types/mcp.ts`
2. **错误处理统一**：`McpToolCallError` 和 `McpAuthError` 分散定义，建议集中到 `src/utils/errors.ts`
3. **常量提取**：UI 截断阈值分散在多个文件，建议集中到配置模块

#### 6.3.2 性能改进
1. **缓存优化**：`fetchToolsForClient` 使用 LRU 缓存（大小 20），对于大量 MCP 服务器可能不足
2. **并行限制**：本地服务器并发限制为 3，远程为 20，可根据 CPU/网络动态调整
3. **进度节流**：30 秒进度日志间隔对于快速工具过于频繁

#### 6.3.3 可维护性改进
1. **测试覆盖**：当前无 `src/tools/MCPTool/*.test.ts` 文件，建议添加：
   - UI 渲染测试（各种输出格式）
   - 工具分类测试（边界工具名）
   - 截断逻辑测试（各种大小输入）
2. **文档完善**：`classifyForCollapse.ts` 中的工具列表需要定期同步社区 MCP 服务器
3. **监控增强**：当前仅记录成功/失败事件，建议添加：
   - 工具调用延迟分布
   - 输出大小分布
   - 重连频率统计

#### 6.3.4 功能扩展
1. **流式输出**：当前 MCP 结果等待完整响应后才渲染，可考虑支持流式显示
2. **工具结果缓存**：对于只读查询工具，可考虑缓存结果
3. **批量调用**：支持一次发送多个 MCP 工具调用（如果服务器支持）

---

## 7. 附录

### 7.1 相关文件完整列表

```
# 核心实现
src/tools/MCPTool/MCPTool.ts
src/tools/MCPTool/UI.tsx
src/tools/MCPTool/classifyForCollapse.ts
src/tools/MCPTool/prompt.ts

# MCP 服务层
src/services/mcp/client.ts          # 主要实现 (~3300 行)
src/services/mcp/types.ts           # 类型定义
src/services/mcp/auth.ts            # 认证处理
src/services/mcp/config.ts          # 配置管理
src/services/mcp/mcpStringUtils.ts  # 字符串工具
src/services/mcp/normalization.ts   # 名称规范化

# 工具执行层
src/services/tools/toolExecution.ts # 工具执行编排
src/services/tools/toolHooks.ts     # 工具钩子

# 相关工具
src/tools/ListMcpResourcesTool/ListMcpResourcesTool.ts
src/tools/ReadMcpResourceTool/ReadMcpResourceTool.ts
src/tools/McpAuthTool/McpAuthTool.ts

# UI 组件
src/components/mcp/MCPToolDetailView.tsx
src/components/mcp/MCPToolListView.tsx
src/components/mcp/MCPSettings.tsx

# 工具函数
src/utils/mcpValidation.ts          # 结果验证
src/utils/mcpOutputStorage.ts       # 大输出存储
src/utils/mcpWebSocketTransport.ts  # WebSocket 传输

# 特殊 MCP 服务器支持
src/utils/claudeInChrome/toolRendering.tsx
src/utils/claudeInChrome/mcpServer.ts
src/utils/computerUse/wrapper.tsx
src/utils/computerUse/mcpServer.ts
```

### 7.2 关键类型定义（推断）

```typescript
// MCPProgress 类型（从使用处推断）
type MCPProgress = {
  type: 'mcp_progress'
  status: 'started' | 'progress' | 'completed' | 'failed'
  serverName: string
  toolName: string
  progress?: number
  total?: number
  progressMessage?: string
  elapsedTimeMs?: number
}

// Tool 类型中的 MCP 相关字段（来自 Tool.ts）
type Tool = {
  isMcp?: boolean
  mcpInfo?: { serverName: string; toolName: string }
  inputJSONSchema?: ToolInputJSONSchema  // MCP 工具直接使用 JSON Schema
  // ... 其他标准 Tool 字段
}
```

### 7.3 环境变量

| 变量 | 用途 | 默认值 |
|------|------|--------|
| `MCP_TOOL_TIMEOUT` | MCP 工具调用超时 | 100,000,000ms (~27.8h) |
| `MCP_TIMEOUT` | MCP 连接超时 | 30,000ms |
| `MCP_SERVER_CONNECTION_BATCH_SIZE` | 本地服务器并发数 | 3 |
| `MCP_REMOTE_SERVER_CONNECTION_BATCH_SIZE` | 远程服务器并发数 | 20 |
| `MAX_MCP_OUTPUT_TOKENS` | 最大输出 token 数 | 25,000 |
| `ENABLE_MCP_LARGE_OUTPUT_FILES` | 大输出文件持久化 | undefined |
| `CLAUDE_AGENT_SDK_MCP_NO_PREFIX` | SDK 模式下无前缀 | false |

---

*文档生成时间: 2026-04-01*
*研究范围: src/tools/MCPTool/ 及其直接依赖*
*执行器: kimi (k2p5)*
