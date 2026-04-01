# filesApi.ts 深度研究文档

## 场景与职责

`filesApi.ts` 是 Claude Code 的 Anthropic Public Files API 客户端模块，用于：

1. **文件下载**：从 Files API 下载会话附件到本地工作区
2. **文件上传**（BYOC 模式）：将本地文件上传到 Files API
3. **文件列表**：列出用户创建的文件（1P/Cloud 模式）

该模块主要用于：
- 会话启动时下载用户附加的文件
- BYOC（Bring Your Own Cloud）场景下的文件上传
- 文件管理和同步

## 功能点目的

### 1. 文件下载

支持从 Files API 下载文件内容：
- 单文件下载
- 批量并行下载（带并发限制）
- 自动保存到会话特定目录
- 路径安全验证（防止目录遍历）

### 2. 文件上传（BYOC 模式）

支持将本地文件上传到 Files API：
- 单文件上传
- 批量并行上传
- 文件大小验证（最大 500MB）
- 多部分表单数据构造

### 3. 文件列表

支持列出用户创建的文件：
- 基于时间戳过滤
- 分页处理
- 元数据提取

### 4. 重试机制

所有 API 调用都支持指数退避重试：
- 最大 3 次重试
- 基础延迟 500ms
- 可重试错误 vs 不可重试错误区分

## 具体技术实现

### API 配置常量

```typescript
// Files API 当前处于 beta 阶段
// oauth-2025-04-20 在 public-api 路由上启用 Bearer OAuth
const FILES_API_BETA_HEADER = 'files-api-2025-04-14,oauth-2025-04-20'
const ANTHROPIC_VERSION = '2023-06-01'
const MAX_RETRIES = 3
const BASE_DELAY_MS = 500
const MAX_FILE_SIZE_BYTES = 500 * 1024 * 1024 // 500MB
const DEFAULT_CONCURRENCY = 5
```

### 类型定义

```typescript
// 文件规范（从 CLI 参数解析）
export type File = {
  fileId: string
  relativePath: string
}

// Files API 配置
export type FilesApiConfig = {
  oauthToken: string        // OAuth token（来自会话 JWT）
  baseUrl?: string          // API base URL
  sessionId: string         // 会话 ID
}

// 下载结果
export type DownloadResult = {
  fileId: string
  path: string
  success: boolean
  error?: string
  bytesWritten?: number
}

// 上传结果
export type UploadResult =
  | { path: string; fileId: string; size: number; success: true }
  | { path: string; error: string; success: false }

// 文件元数据
export type FileMetadata = {
  filename: string
  fileId: string
  size: number
}
```

### 核心函数

#### `downloadFile`

```typescript
export async function downloadFile(
  fileId: string,
  config: FilesApiConfig,
): Promise<Buffer>
```

**流程：**
1. 构建请求 URL：`{baseUrl}/v1/files/{fileId}/content`
2. 设置认证头（Bearer token）
3. 执行带重试的 GET 请求
4. 返回文件内容 Buffer

**错误处理：**
- 404：文件不存在，立即抛出
- 401：认证失败，立即抛出
- 403：访问被拒绝，立即抛出
- 5xx：可重试错误

#### `buildDownloadPath`

```typescript
export function buildDownloadPath(
  basePath: string,
  sessionId: string,
  relativePath: string,
): string | null
```

**安全特性：**
- 路径规范化（`path.normalize`）
- 目录遍历检测（`..` 前缀检查）
- 冗余前缀去除

```typescript
const normalized = path.normalize(relativePath)
if (normalized.startsWith('..')) {
  logDebugError(`Invalid file path: ${relativePath}. Path must not traverse above workspace`)
  return null
}
```

#### `downloadAndSaveFile`

```typescript
export async function downloadAndSaveFile(
  attachment: File,
  config: FilesApiConfig,
): Promise<DownloadResult>
```

**流程：**
1. 构建安全下载路径
2. 下载文件内容
3. 创建父目录（递归）
4. 写入文件
5. 返回结果

#### `downloadSessionFiles`

```typescript
export async function downloadSessionFiles(
  files: File[],
  config: FilesApiConfig,
  concurrency: number = DEFAULT_CONCURRENCY,
): Promise<DownloadResult[]>
```

使用 `parallelWithLimit` 实现并发控制。

#### `uploadFile`

```typescript
export async function uploadFile(
  filePath: string,
  relativePath: string,
  config: FilesApiConfig,
  opts?: { signal?: AbortSignal },
): Promise<UploadResult>
```

**流程：**
1. 读取文件内容
2. 验证文件大小（< 500MB）
3. 构建 multipart/form-data 请求体
4. 执行带重试的 POST 请求
5. 返回上传结果

**Multipart 构造：**
```typescript
const boundary = `----FormBoundary${randomUUID()}`
const bodyParts: Buffer[] = []

// 文件部分
bodyParts.push(Buffer.from(
  `--${boundary}\r\n` +
  `Content-Disposition: form-data; name="file"; filename="${filename}"\r\n` +
  `Content-Type: application/octet-stream\r\n\r\n`
))
bodyParts.push(content)
bodyParts.push(Buffer.from('\r\n'))

// purpose 部分
bodyParts.push(Buffer.from(
  `--${boundary}\r\n` +
  `Content-Disposition: form-data; name="purpose"\r\n\r\n` +
  `user_data\r\n`
))

// 结束边界
bodyParts.push(Buffer.from(`--${boundary}--\r\n`))

const body = Buffer.concat(bodyParts)
```

#### `uploadSessionFiles`

批量上传文件，使用相同的并发控制机制。

#### `listFilesCreatedAfter`

```typescript
export async function listFilesCreatedAfter(
  afterCreatedAt: string,
  config: FilesApiConfig,
): Promise<FileMetadata[]>
```

**分页处理：**
```typescript
while (true) {
  const params: Record<string, string> = {
    after_created_at: afterCreatedAt,
  }
  if (afterId) {
    params.after_id = afterId
  }
  
  const page = await retryWithBackoff(...)
  allFiles.push(...page.data)
  
  if (!page.has_more) break
  afterId = page.data.at(-1)?.id
}
```

#### `parseFileSpecs`

解析 CLI 参数中的文件规范：
```typescript
export function parseFileSpecs(fileSpecs: string[]): File[]
```

格式：`file_id:relative_path`

支持 sandbox-gateway 传递的空格分隔多规格：
```typescript
const expandedSpecs = fileSpecs.flatMap(s => s.split(' ').filter(Boolean))
```

### 辅助函数

#### `retryWithBackoff`

```typescript
async function retryWithBackoff<T>(
  operation: string,
  attemptFn: (attempt: number) => Promise<RetryResult<T>>,
): Promise<T>
```

**重试策略：**
- 最大 3 次尝试
- 指数退避：500ms, 1000ms, 2000ms
- 区分可重试错误（返回 `{ done: false }`）和不可重试错误（抛出）

#### `parallelWithLimit`

```typescript
async function parallelWithLimit<T, R>(
  items: T[],
  fn: (item: T, index: number) => Promise<R>,
  concurrency: number,
): Promise<R[]>
```

使用工作池模式实现并发控制，保持结果顺序。

#### `UploadNonRetriableError`

```typescript
class UploadNonRetriableError extends Error {
  constructor(message: string) {
    super(message)
    this.name = 'UploadNonRetriableError'
  }
}
```

用于标记不应重试的上传错误（如 401, 403, 413）。

## 关键代码路径与文件引用

### 依赖文件

| 文件 | 用途 |
|------|------|
| `axios` | HTTP 客户端 |
| `crypto` | UUID 生成 |
| `fs/promises` | 文件系统操作 |
| `path` | 路径处理 |
| `src/utils/array.js` | `count` 函数 |
| `src/utils/cwd.js` | `getCwd` |
| `src/utils/debug.js` | `logForDebugging` |
| `src/utils/errors.js` | `errorMessage` |
| `src/utils/log.js` | `logError` |
| `src/utils/sleep.js` | `sleep` |
| `src/services/analytics/index.js` | `logEvent` |

### 被调用方

该模块主要在以下场景使用：
- 会话启动时下载附件
- BYOC 模式下上传文件
- 文件同步和管理

## 依赖与外部交互

### 外部依赖

| 包名 | 用途 |
|------|------|
| `axios` | HTTP 请求 |

### API 端点

| 端点 | 方法 | 用途 |
|------|------|------|
| `/v1/files/{fileId}/content` | GET | 下载文件 |
| `/v1/files` | POST | 上传文件 |
| `/v1/files` | GET | 列出文件 |

### 请求头

```typescript
const headers = {
  Authorization: `Bearer ${config.oauthToken}`,
  'anthropic-version': ANTHROPIC_VERSION,
  'anthropic-beta': FILES_API_BETA_HEADER,
}
```

### 环境变量依赖

- `ANTHROPIC_BASE_URL` / `CLAUDE_CODE_API_BASE_URL` - API base URL
- 默认：`https://api.anthropic.com`

## 风险、边界与改进建议

### 已知风险

1. **文件大小检查 TOCTOU**：文件大小检查在读取后执行，存在竞态条件（注释中已说明这是有意为之）
2. **路径遍历**：虽然有检查，但在某些文件系统或编码情况下可能被绕过
3. **内存使用**：大文件（接近 500MB）会完全加载到内存中

### 边界情况

1. **并发下载**：默认并发为 5，大量小文件可能效率不高
2. **网络中断**：下载过程中断需要重新下载整个文件（不支持断点续传）
3. **文件名编码**：multipart 构造中文件名直接嵌入，特殊字符可能引发问题
4. **取消信号**：上传支持 `AbortSignal`，但下载不支持

### 改进建议

1. **流式处理**：
   - 使用流式下载避免大文件内存问题
   - 使用 `axios` 的 `responseType: 'stream'`

2. **断点续传**：
   - 添加 Range 请求头支持
   - 记录下载进度，支持恢复

3. **更严格的文件名处理**：
   - 使用 `content-disposition` 解析库处理文件名
   - 对文件名进行安全转义

4. **上传进度**：
   - 添加上传进度回调
   - 支持大文件分块上传

5. **缓存机制**：
   - 添加 ETag 支持
   - 避免重复下载未更改的文件

6. **错误重试增强**：
   - 添加网络错误重试
   - 支持自定义重试策略

7. **并发控制优化**：
   - 根据文件大小动态调整并发
   - 大文件降低并发，小文件提高并发

### 安全考虑

1. **路径遍历防护**：
   - 当前使用 `startsWith('..')` 检查，建议使用更严格的 `path.resolve` 比较
   
```typescript
const resolved = path.resolve(basePath, relativePath)
if (!resolved.startsWith(path.resolve(basePath))) {
  return null
}
```

2. **文件名安全**：
   - 清理或转义文件名中的特殊字符
   - 防止路径遍历通过文件名注入

3. **权限检查**：
   - 确保下载的文件具有适当的权限
   - 避免创建全局可写的文件
