# dumpPrompts.ts 深度研究文档

## 场景与职责

`dumpPrompts.ts` 是 Claude Code 的 API 请求/响应调试记录模块。它主要用于：

1. **内部调试**：为 Anthropic 员工（`USER_TYPE === 'ant'`）记录 API 请求和响应，用于问题排查
2. **会话恢复**：支持 `/issue` 命令，允许用户报告问题时附带最近的 API 交互记录
3. **提示词分析**：记录系统提示词、工具定义和消息历史的变化

该模块通过包装 `fetch` 函数来拦截 API 请求，并将数据异步写入 JSONL 文件，避免阻塞主请求流程。

## 功能点目的

### 1. API 请求缓存

维护一个内存中的最近 API 请求缓存（最多 5 条），供 `/issue` 命令快速访问：

```typescript
const MAX_CACHED_REQUESTS = 5
const cachedApiRequests: Array<{ timestamp: string; request: unknown }> = []
```

### 2. 提示词转储（Prompt Dumping）

将 API 请求和响应记录到磁盘文件，格式为 JSONL（JSON Lines）：

- **文件位置**：`~/.claude/dump-prompts/{sessionId}.jsonl`
- **记录内容**：初始化数据、系统更新、用户消息、API 响应
- **去重机制**：通过指纹（fingerprint）避免重复记录未变化的系统提示词和工具定义

### 3. 流式响应处理

支持处理 SSE（Server-Sent Events）流式响应，将流解析为结构化数据：

```typescript
if (isStreaming && cloned.body) {
  // 解析 SSE stream into chunks
  const reader = cloned.body.getReader()
  // ... 解析逻辑
  data = { stream: true, chunks }
}
```

## 具体技术实现

### 核心数据结构

#### DumpState

```typescript
type DumpState = {
  initialized: boolean           // 是否已写入初始化数据
  messageCountSeen: number       // 已处理的消息数量
  lastInitDataHash: string       // 上次初始化数据的 SHA256 哈希
  lastInitFingerprint: string    // 轻量级指纹（用于快速比较）
}
```

状态按 `agentIdOrSessionId` 存储在 `Map` 中：
```typescript
const dumpState = new Map<string, DumpState>()
```

#### 文件条目类型

```typescript
// 初始化条目
{ type: "init", timestamp: string, data: InitData }

// 系统更新条目（系统提示词或工具变化）
{ type: "system_update", timestamp: string, data: InitData }

// 用户消息条目
{ type: "message", timestamp: string, data: Message }

// 响应条目
{ type: "response", timestamp: string, data: ResponseData }
```

### 核心函数

#### `createDumpPromptsFetch`

创建包装过的 `fetch` 函数，用于拦截 API 请求：

```typescript
export function createDumpPromptsFetch(
  agentIdOrSessionId: string,
): ClientOptions['fetch']
```

**执行流程：**
1. 获取或初始化 `DumpState`
2. 如果是 POST 请求且有 body，异步记录请求（使用 `setImmediate` 避免阻塞）
3. 执行实际请求
4. 如果响应成功，异步记录响应

#### `dumpRequest`

处理请求记录的核心逻辑：

```typescript
function dumpRequest(
  body: string,
  ts: string,
  state: DumpState,
  filePath: string,
): void
```

**关键逻辑：**
1. 解析请求 body 为 JSON
2. 添加到内存缓存（仅限 ant 用户）
3. 计算指纹（`initFingerprint`）
4. 根据指纹和哈希判断是否需要写入初始化数据
5. 只记录新的用户消息（避免重复记录已见过的消息）

**指纹计算：**
```typescript
function initFingerprint(req: Record<string, unknown>): string {
  const tools = req.tools as Array<{ name?: string }> | undefined
  const system = req.system as unknown[] | string | undefined
  const sysLen = /* 计算系统提示词长度 */
  const toolNames = tools?.map(t => t.name ?? '').join(',') ?? ''
  return `${req.model}|${toolNames}|${sysLen}`
}
```

#### `getDumpPromptsPath`

获取转储文件路径：

```typescript
export function getDumpPromptsPath(agentIdOrSessionId?: string): string {
  return join(
    getClaudeConfigHomeDir(),
    'dump-prompts',
    `${agentIdOrSessionId ?? getSessionId()}.jsonl`,
  )
}
```

#### `addApiRequestToCache`

将请求添加到内存缓存：

```typescript
export function addApiRequestToCache(requestData: unknown): void {
  if (process.env.USER_TYPE !== 'ant') return
  cachedApiRequests.push({
    timestamp: new Date().toISOString(),
    request: requestData,
  })
  if (cachedApiRequests.length > MAX_CACHED_REQUESTS) {
    cachedApiRequests.shift()
  }
}
```

### 辅助函数

#### 状态管理

```typescript
export function clearDumpState(agentIdOrSessionId: string): void
export function clearAllDumpState(): void
export function getLastApiRequests(): Array<{ timestamp: string; request: unknown }>
export function clearApiRequestCache(): void
```

#### 文件操作

```typescript
function appendToFile(filePath: string, entries: string[]): void {
  if (entries.length === 0) return
  fs.mkdir(dirname(filePath), { recursive: true })
    .then(() => fs.appendFile(filePath, entries.join('\n') + '\n'))
    .catch(() => {})  // 静默忽略错误
}
```

#### 哈希函数

```typescript
function hashString(str: string): string {
  return createHash('sha256').update(str).digest('hex')
}
```

## 关键代码路径与文件引用

### 依赖文件

| 文件 | 用途 |
|------|------|
| `src/bootstrap/state.js` | 获取会话 ID (`getSessionId()`) |
| `src/utils/envUtils.js` | 获取配置目录 (`getClaudeConfigHomeDir()`) |
| `src/utils/slowOperations.js` | JSON 解析和序列化（`jsonParse`, `jsonStringify`） |

### 被调用方

该模块的导出函数主要在以下场景使用：

1. **`createDumpPromptsFetch`**：在创建 Anthropic 客户端时作为 `fetchOverride` 传入
2. **`getLastApiRequests`**：用于 `/issue` 命令收集调试信息
3. **`clearDumpState`** / **`clearAllDumpState`**：会话清理时使用

## 依赖与外部交互

### 外部依赖

| 包名 | 用途 |
|------|------|
| `@anthropic-ai/sdk` | 类型定义 (`ClientOptions`) |
| `crypto` | SHA256 哈希 |
| `fs` | 文件系统操作 |
| `path` | 路径处理 |

### 环境变量依赖

- `USER_TYPE`：仅当值为 `'ant'` 时启用记录功能

### 文件系统交互

**写入路径：**
```
~/.claude/dump-prompts/{sessionId}.jsonl
```

**文件格式：**
- 每行一个 JSON 对象
- 类型字段标识条目类型：`init`, `system_update`, `message`, `response`

## 风险、边界与改进建议

### 已知风险

1. **静默错误处理**：文件操作错误被静默忽略（`.catch(() => {})`），可能导致调试信息丢失而无人知晓
2. **内存泄漏**：`cachedApiRequests` 数组在长时间运行的会话中可能累积，虽然有限制（5条），但 `dumpState` Map 可能随子代理创建而增长
3. **性能影响**：尽管使用 `setImmediate` 异步处理，但大请求的 JSON 解析和哈希计算仍可能消耗 CPU

### 边界情况

1. **解析错误**：请求 body 解析失败时静默忽略，可能导致部分请求未被记录
2. **流式响应截断**：SSE 流解析可能因网络问题或格式异常而失败
3. **并发写入**：多个并发请求可能同时写入同一文件，虽然 Node.js 的 `appendFile` 是原子操作，但在某些文件系统上可能存在问题
4. **磁盘空间**：没有清理机制，长期运行的会话可能产生大量日志文件

### 改进建议

1. **错误报告**：添加可选的错误日志记录，帮助诊断写入失败问题
2. **文件轮转**：实现日志文件大小限制和自动轮转
3. **清理策略**：添加自动清理旧转储文件的机制（如保留最近 7 天）
4. **压缩**：对大文件启用 gzip 压缩以节省磁盘空间
5. **配置选项**：添加环境变量控制是否启用记录、缓存大小限制等
6. **流式解析优化**：考虑使用专门的 SSE 解析库提高可靠性
7. **敏感信息过滤**：添加 PII（个人身份信息）过滤，避免敏感数据被记录

### 安全考虑

1. **数据敏感性**：转储文件包含完整的 API 请求和响应，可能包含敏感信息
2. **文件权限**：应确保转储文件具有适当的权限（仅所有者可读写）
3. **传输安全**：如果 `/issue` 命令上传这些文件，需要确保传输加密
