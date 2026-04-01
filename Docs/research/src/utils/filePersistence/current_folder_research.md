# 研究文档：src/utils/filePersistence

## 1. 场景与职责

`src/utils/filePersistence` 模块是 Claude Code 的文件持久化编排器，负责在每次对话轮次（turn）结束时将生成的输出文件持久化到远程存储。该模块主要服务于 **BYOC (Bring Your Own Cloud)** 模式和 **1P/Cloud** 模式：

- **BYOC 模式**：扫描本地文件系统，将修改的文件上传到 Anthropic Files API
- **1P/Cloud 模式**：通过 Files API 的 `listDirectory` 查询文件 ID（文件同步由 rclone 处理）

该功能仅在远程会话（CCR - Claude Code Remote）环境中启用，确保用户在云端会话中生成的文件能够被持久化保存，避免会话结束后数据丢失。

### 核心职责
1. 检测当前运行环境（BYOC 或 Cloud）
2. 扫描输出目录中自回合开始以来被修改的文件
3. 将修改的文件上传到 Files API（BYOC 模式）
4. 向 SDK 消费者发送文件持久化完成的事件通知
5. 提供功能开关检测（`isFilePersistenceEnabled`）

---

## 2. 功能点目的

### 2.1 文件修改检测
- **目的**：精准识别当前对话轮次中生成或修改的文件
- **实现**：通过比较文件的 `mtime`（修改时间）与回合开始时间戳
- **范围**：仅扫描 `{cwd}/{sessionId}/outputs` 目录下的文件

### 2.2 文件上传（BYOC 模式）
- **目的**：将本地生成的文件同步到 Anthropic Files API
- **限制**：
  - 单文件最大 500MB
  - 文件数量上限 1000 个（`FILE_COUNT_LIMIT`）
  - 默认并发上传数 5 个（`DEFAULT_UPLOAD_CONCURRENCY`）
- **安全**：跳过解析到输出目录外部的文件（防止路径遍历攻击）

### 2.3 事件通知
- **目的**：向 SDK 消费者通知文件持久化结果
- **事件类型**：`files_persisted` 系统消息
- **包含信息**：成功上传的文件列表、失败的文件及错误信息

### 2.4 功能开关控制
- **Feature Flag**：`FILE_PERSISTENCE`
- **环境要求**：
  - `CLAUDE_CODE_ENVIRONMENT_KIND=byoc`
  - `CLAUDE_CODE_SESSION_ACCESS_TOKEN` 或有效的 session ingress token
  - `CLAUDE_CODE_REMOTE_SESSION_ID` 必须设置

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 主流程（`runFilePersistence`）

```
runFilePersistence(turnStartTime, signal)
  ├─ 检查 environmentKind === 'byoc'（当前仅支持 BYOC）
  ├─ 获取 sessionAccessToken (via getSessionIngressAuthToken)
  ├─ 获取 sessionId (from CLAUDE_CODE_REMOTE_SESSION_ID)
  ├─ 构建 outputsDir 路径: {cwd}/{sessionId}/outputs
  ├─ 检查 abort signal
  ├─ 记录 analytics 事件: tengu_file_persistence_started
  ├─ 执行 BYOC 持久化 (executeBYOCPersistence)
  │   ├─ findModifiedFiles(turnStartTime, outputsDir)
  │   ├─ 检查文件数量限制 (FILE_COUNT_LIMIT = 1000)
  │   ├─ 过滤路径遍历风险文件 (relativePath.startsWith('..'))
  │   └─ uploadSessionFiles(files, config, concurrency)
  ├─ 记录 analytics 事件: tengu_file_persistence_completed
  └─ 返回 FilesPersistedEventData
```

#### 3.1.2 文件扫描流程（`findModifiedFiles`）

```
findModifiedFiles(turnStartTime, outputsDir)
  ├─ 使用 fs.readdir 递归读取目录 (withFileTypes: true, recursive: true)
  ├─ 过滤符号链接（安全考虑，entry.isSymbolicLink()）
  ├─ 构建完整文件路径列表
  ├─ 并行执行 fs.lstat 获取文件状态
  ├─ 过滤 mtimeMs >= turnStartTime 的文件
  └─ 返回修改文件路径列表
```

**关键实现细节**：
- 使用 Node 20+ 的 `entry.parentPath` 或回退到 `entry.path`
- 在 `stat` 阶段再次检查符号链接（防止 readdir 和 stat 之间的竞态条件）
- 文件在扫描期间被删除时返回 null 并从结果中过滤

#### 3.1.3 文件上传流程（`uploadSessionFiles` in filesApi.ts）

```
uploadSessionFiles(files, config, concurrency)
  ├─ 并行上传（限制并发数，默认 5）
  │   └─ uploadFile(filePath, relativePath, config, signal)
  │       ├─ 读取文件内容 (fs.readFile)
  │       ├─ 检查文件大小（MAX_FILE_SIZE_BYTES = 500MB）
  │       ├─ 构建 multipart/form-data 请求体
  │       │   ├─ Boundary: ----FormBoundary{randomUUID}
  │       │   ├─ File part: Content-Disposition: form-data; name="file"; filename="{name}"
  │       │   └─ Purpose part: user_data
  │       ├─ 执行带指数退避的重试逻辑（最多 3 次）
  │       │   └─ POST /v1/files
  │       │       ├─ Header: Authorization: Bearer {token}
  │       │       ├─ Header: anthropic-version: 2023-06-01
  │       │       ├─ Header: anthropic-beta: files-api-2025-04-14,oauth-2025-04-20
  │       │       └─ Body: multipart/form-data
  │       └─ 返回 UploadResult
  └─ 返回所有上传结果
```

**非可重试错误处理**：
- 401 Unauthorized：认证失败，立即抛出 UploadNonRetriableError
- 403 Forbidden：访问被拒绝，立即抛出 UploadNonRetriableError
- 413 Payload Too Large：文件过大，立即抛出 UploadNonRetriableError
- 取消信号：axios.isCancel，立即抛出 UploadNonRetriableError

### 3.2 数据结构

#### 3.2.1 核心类型定义

```typescript
// 文件持久化事件数据（位于 filePersistence.ts，从 ./types.js 导入）
interface FilesPersistedEventData {
  files: PersistedFile[]      // 成功持久化的文件
  failed: FailedPersistence[] // 失败的文件
}

interface PersistedFile {
  filename: string  // 文件路径
  file_id: string   // Files API 返回的文件 ID
}

interface FailedPersistence {
  filename: string  // 文件路径
  error: string     // 错误信息
}

// 回合开始时间戳类型
type TurnStartTime = number  // Date.now() 返回的毫秒时间戳

// 环境类型（来自 src/utils/teleport/environments.ts）
type EnvironmentKind = 'anthropic_cloud' | 'byoc' | null
```

**注意**：当前代码从 `./types.js` 导入类型，但该文件在源码中不存在，可能是构建时生成或需要创建。

#### 3.2.2 Files API 配置

```typescript
// src/services/api/filesApi.ts
interface FilesApiConfig {
  oauthToken: string   // 从 session JWT 获取的 OAuth token
  baseUrl?: string     // API 基础 URL（默认 https://api.anthropic.com）
  sessionId: string    // 会话 ID
}

// 上传结果
interface UploadResult {
  path: string
  fileId: string
  size: number
  success: true
} | {
  path: string
  error: string
  success: false
}
```

### 3.3 协议与 API

#### 3.3.1 Files API 端点

| 操作 | 方法 | 端点 | 描述 |
|------|------|------|------|
| 上传文件 | POST | `/v1/files` | 上传文件到 Files API |
| 下载文件 | GET | `/v1/files/{file_id}/content` | 下载文件内容 |
| 列出文件 | GET | `/v1/files` | 列出文件（支持分页，after_created_at, after_id）|

#### 3.3.2 请求头

```
Authorization: Bearer {oauthToken}
anthropic-version: 2023-06-01
anthropic-beta: files-api-2025-04-14,oauth-2025-04-20
Content-Type: multipart/form-data; boundary={boundary}
Content-Length: {bodyLength}
```

#### 3.3.3 SDK 事件消息（files_persisted）

```typescript
// 定义于 src/entrypoints/sdk/coreSchemas.ts:1672-1692
{
  type: 'system',
  subtype: 'files_persisted',
  files: [{ filename: string, file_id: string }],
  failed: [{ filename: string, error: string }],
  processed_at: string,  // ISO 8601 时间戳
  uuid: string,
  session_id: string
}
```

### 3.4 常量配置

```typescript
// filePersistence.ts 及相关类型
const OUTPUTS_SUBDIR = 'outputs'                    // 输出子目录名
const FILE_COUNT_LIMIT = 1000                       // 最大文件数限制
const DEFAULT_UPLOAD_CONCURRENCY = 5                // 默认上传并发数
const MAX_FILE_SIZE_BYTES = 500 * 1024 * 1024      // 500MB 文件大小限制
const MAX_RETRIES = 3                               // 上传重试次数
const BASE_DELAY_MS = 500                           // 退避延迟基数
```

---

## 4. 关键代码路径与文件引用

### 4.1 模块文件结构

```
src/utils/filePersistence/
├── filePersistence.ts    # 主持久化逻辑编排器
└── outputsScanner.ts     # 输出目录扫描器
```

**注意**：源码中缺少 `types.ts` 文件，但代码中引用了 `./types.js`。

### 4.2 关键函数与调用链

#### 4.2.1 入口函数

| 函数 | 文件 | 描述 |
|------|------|------|
| `executeFilePersistence` | `filePersistence.ts:256` | 带回调的包装函数，处理错误内部捕获 |
| `runFilePersistence` | `filePersistence.ts:51` | 核心持久化逻辑，返回事件数据或 null |
| `isFilePersistenceEnabled` | `filePersistence.ts:278` | 功能开关检测，检查 feature flag 和环境变量 |

#### 4.2.2 扫描相关

| 函数 | 文件 | 描述 |
|------|------|------|
| `findModifiedFiles` | `outputsScanner.ts:62` | 查找修改的文件，递归扫描目录 |
| `getEnvironmentKind` | `outputsScanner.ts:25` | 获取环境类型，从 CLAUDE_CODE_ENVIRONMENT_KIND 读取 |
| `logDebug` | `outputsScanner.ts:17` | 调试日志输出，前缀 `[file-persistence]` |

#### 4.2.3 上传相关（filesApi.ts）

| 函数 | 文件 | 描述 |
|------|------|------|
| `uploadSessionFiles` | `filesApi.ts:570` | 批量上传文件，带并发控制 |
| `uploadFile` | `filesApi.ts:378` | 单文件上传，multipart/form-data 构造 |
| `downloadSessionFiles` | `filesApi.ts:317` | 批量下载文件（会话启动时使用）|
| `downloadFile` | `filesApi.ts:132` | 单文件下载，带重试逻辑 |
| `listFilesCreatedAfter` | `filesApi.ts:617` | 列出指定时间后创建的文件（Cloud 模式用）|

### 4.3 调用方（入口点）

**主调用点** - `src/cli/print.ts:2256-2271`：

```typescript
if (feature('FILE_PERSISTENCE') && turnStartTime !== undefined) {
  void executeFilePersistence(
    turnStartTime,
    abortController.signal,
    result => {
      output.enqueue({
        type: 'system' as const,
        subtype: 'files_persisted' as const,
        files: result.files,
        failed: result.failed,
        processed_at: new Date().toISOString(),
        uuid: randomUUID(),
        session_id: getSessionId(),
      })
    },
  )
}
```

**回合开始时间记录位置**（`print.ts:2134-2136`）：
```typescript
const turnStartTime = feature('FILE_PERSISTENCE')
  ? Date.now()
  : undefined
```

### 4.4 依赖模块

```
src/utils/filePersistence/filePersistence.ts
  ├─ bun:bundle (feature)                    # Feature flag 检查
  ├─ path (join, relative)                   # 路径处理
  ├─ src/services/api/filesApi.ts            # 文件上传/下载 API
  ├─ src/services/analytics/index.ts         # 分析事件记录
  ├─ src/utils/cwd.ts                        # 获取当前工作目录
  ├─ src/utils/errors.ts                     # 错误处理 (errorMessage)
  ├─ src/utils/log.ts                        # 日志记录 (logError)
  ├─ src/utils/sessionIngressAuth.ts         # 会话认证令牌获取
  └─ ./outputsScanner.ts                     # 本地扫描逻辑

src/utils/filePersistence/outputsScanner.ts
  ├─ fs/promises                             # 文件系统操作
  ├─ path                                    # 路径处理
  ├─ src/utils/debug.ts                      # 调试日志 (logForDebugging)
  ├─ src/utils/teleport/environments.ts      # 环境类型定义
  └─ ./types.js                              # 类型定义（文件不存在）
```

### 4.5 认证令牌获取链

```
getSessionIngressAuthToken (sessionIngressAuth.ts:101)
  ├─ 优先: process.env.CLAUDE_CODE_SESSION_ACCESS_TOKEN
  └─ 其次: getTokenFromFileDescriptor()
       ├─ process.env.CLAUDE_CODE_WEBSOCKET_AUTH_FILE_DESCRIPTOR
       │   └─ 读取 /dev/fd/{fd} (macOS) 或 /proc/self/fd/{fd} (Linux)
       └─ 回退: CLAUDE_SESSION_INGRESS_TOKEN_FILE
            └─ 默认: ~/.claude/remote/.session_ingress_token
```

---

## 5. 依赖与外部交互

### 5.1 环境变量依赖

| 变量名 | 用途 | 必需 |
|--------|------|------|
| `CLAUDE_CODE_ENVIRONMENT_KIND` | 环境类型（'byoc' 或 'anthropic_cloud'） | 是 |
| `CLAUDE_CODE_REMOTE_SESSION_ID` | 远程会话 ID，用于构建输出目录路径 | 是 |
| `CLAUDE_CODE_SESSION_ACCESS_TOKEN` | 会话访问令牌（优先） | 条件 |
| `CLAUDE_CODE_WEBSOCKET_AUTH_FILE_DESCRIPTOR` | 认证文件描述符（备用） | 条件 |
| `CLAUDE_SESSION_INGRESS_TOKEN_FILE` | 令牌文件路径（备用） | 否 |
| `ANTHROPIC_BASE_URL` / `CLAUDE_CODE_API_BASE_URL` | Files API 基础 URL | 否 |
| `CLAUDE_CODE_ORGANIZATION_UUID` | 组织 UUID（session key 认证时需要） | 条件 |

### 5.2 Feature Flag

| Flag | 描述 |
|------|------|
| `FILE_PERSISTENCE` | 控制文件持久化功能的启用/禁用 |

### 5.3 外部 API 依赖

- **Anthropic Files API**：`https://api.anthropic.com/v1/files`
  - 上传端点：`POST /v1/files`
  - 下载端点：`GET /v1/files/{file_id}/content`
  - 列表端点：`GET /v1/files`（支持 `after_created_at` 和 `after_id` 分页）
  - 认证方式：Bearer OAuth Token 或 Session Key Cookie
  - Beta 版本：`files-api-2025-04-14,oauth-2025-04-20`

### 5.4 文件系统交互

- **扫描路径**：`{cwd}/{sessionId}/outputs`
- **符号链接处理**：跳过所有符号链接（安全考虑）
- **路径遍历防护**：拒绝解析到输出目录外部的文件（`relativePath.startsWith('..')`）

### 5.5 相关计划模块依赖

`src/utils/plans.ts` 使用 `getEnvironmentKind` 来检测远程会话环境：

```typescript
import { getEnvironmentKind } from './filePersistence/outputsScanner.js'

// 用于判断是否在远程会话（CCR）中
if (getEnvironmentKind() === null) {
  return false  // 非远程会话，不执行计划文件恢复
}
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 安全风险
- **路径遍历攻击**：已通过 `relativePath.startsWith('..')` 检查缓解
- **符号链接攻击**：扫描和上传阶段均跳过符号链接
- **TOCTOU 竞态条件**：文件大小检查在读取内容后进行，避免文件在检查和上传之间被替换

#### 6.1.2 性能风险
- **大文件处理**：单文件 500MB 限制，但读取大文件会占用大量内存（整个文件读入 Buffer）
- **文件数量过多**：1000 个文件限制，超过则直接返回错误
- **并发控制**：默认 5 个并发上传，避免过度占用网络资源

#### 6.1.3 可靠性风险
- **网络故障**：已实现指数退避重试（最多 3 次）
- **认证过期**：依赖上层模块刷新 token
- **部分失败**：失败文件会记录在 `failed` 数组中返回，不会中断整体流程

### 6.2 边界情况

| 场景 | 处理方式 |
|------|----------|
| 输出目录不存在 | `findModifiedFiles` 返回空数组 |
| 文件在扫描和 stat 之间被删除 | 返回 null，从结果中过滤 |
| 文件在扫描和 stat 之间变成符号链接 | 跳过该文件 |
| 上传过程中被取消 | 抛出 `UploadNonRetriableError`，记录为失败 |
| 文件大小超过 500MB | 直接返回错误，不上传 |
| 文件数量超过 1000 | 返回整体错误，不处理任何文件 |
| session token 不存在 | `runFilePersistence` 返回 null |
| session ID 未设置 | 记录错误并返回 null |

### 6.3 当前限制

1. **Cloud 模式未实现**：`executeCloudPersistence` 函数仅为占位符，返回空结果，TODO 注释说明 xattr-based file ID 读取尚未实现
2. **仅支持本地文件扫描**：当前仅 BYOC 模式完整实现
3. **无增量上传**：每次回合都重新扫描和上传所有修改文件
4. **无上传去重**：同一文件在多个回合中会被多次上传
5. **缺少类型文件**：`./types.js` 被引用但源码中不存在

### 6.4 改进建议

#### 6.4.1 功能完善
- **实现 Cloud 模式**：完成 `executeCloudPersistence` 函数，支持 xattr-based file ID 读取
- **增量持久化**：维护已上传文件的状态（如通过本地索引文件），避免重复上传未修改文件
- **断点续传**：大文件支持分块上传和断点续传

#### 6.4.2 性能优化
- **流式上传**：大文件使用流式读取和上传（fs.createReadStream），减少内存占用
- **智能并发**：根据文件大小动态调整并发数（大文件降低并发）
- **批量查询**：Cloud 模式下批量查询文件状态

#### 6.4.3 可观测性
- **详细指标**：记录上传速度、成功率、重试次数等指标
- **进度通知**：大文件上传时提供进度回调
- **调试信息**：增加更多调试日志，便于问题排查

#### 6.4.4 安全增强
- **文件类型白名单**：限制可上传的文件类型
- **病毒扫描**：上传前进行恶意文件检测
- **更严格的权限检查**：验证文件所有权和权限

#### 6.4.5 代码结构
- **类型文件分离**：创建 `types.ts` 文件，统一存放类型定义，解决 `./types.js` 引用问题
- **测试覆盖**：增加单元测试和集成测试
- **错误分类**：细化错误类型，便于调用方处理

---

## 7. 附录

### 7.1 分析事件

| 事件名 | 触发时机 | 数据 |
|--------|----------|------|
| `tengu_file_persistence_started` | 持久化开始 | mode |
| `tengu_file_persistence_completed` | 持久化完成 | success_count, failure_count, duration_ms, mode, error? |
| `tengu_file_persistence_limit_exceeded` | 文件数超限 | file_count, limit |
| `tengu_file_upload_failed` | 上传失败 | error_type (file_read, file_too_large, auth, forbidden, size, network) |
| `tengu_file_list_failed` | 列表查询失败 | error_type (auth, forbidden, network) |

### 7.2 调试日志前缀

- `[file-persistence]`：来自 `outputsScanner.ts`
- `[files-api]`：来自 `filesApi.ts`

### 7.3 代码引用索引

| 文件 | 关键行号 | 内容 |
|------|----------|------|
| `filePersistence.ts` | 1-38 | 模块导入和类型引用 |
| `filePersistence.ts` | 51-144 | `runFilePersistence` 主函数 |
| `filePersistence.ts` | 150-240 | `executeBYOCPersistence` BYOC 实现 |
| `filePersistence.ts` | 247-250 | `executeCloudPersistence` 占位符 |
| `filePersistence.ts` | 256-269 | `executeFilePersistence` 包装函数 |
| `filePersistence.ts` | 278-287 | `isFilePersistenceEnabled` 开关检测 |
| `outputsScanner.ts` | 17-19 | `logDebug` 调试日志 |
| `outputsScanner.ts` | 25-31 | `getEnvironmentKind` 环境检测 |
| `outputsScanner.ts` | 62-126 | `findModifiedFiles` 文件扫描 |
| `filesApi.ts` | 378-552 | `uploadFile` 单文件上传 |
| `filesApi.ts` | 570-593 | `uploadSessionFiles` 批量上传 |
| `print.ts` | 2134-2136 | 回合开始时间记录 |
| `print.ts` | 2256-2272 | 文件持久化调用点 |
| `coreSchemas.ts` | 1672-1692 | `SDKFilesPersistedEventSchema` 事件定义 |
