# src/services/teamMemorySync/index.ts 研究文档

## 场景与职责

`index.ts` 是 Team Memory Sync 服务的**核心协议实现层**，承载了团队记忆在客户端与 Anthropic 服务器之间双向同步的全部业务逻辑。它定义了状态管理、网络通信、本地文件 I/O、增量计算、冲突解决、安全扫描、遥测上报等关键能力，是整个 Team Memory 功能的"发动机"。

### 业务场景

1. **首次会话拉取（Cold Pull）**：新设备或新会话启动时，从服务器获取团队记忆文件并写入本地目录。
2. **增量推送（Delta Push）**：本地文件发生变更后，仅将变更的部分上传到服务器，减少带宽和延迟。
3. **冲突解决（Conflict Resolution）**：当多个成员同时编辑时，通过乐观锁（ETag/`If-Match`）检测并发冲突，并通过哈希探测自动重试。
4. **全量同步（Bidirectional Sync）**：显式调用 `syncTeamMemory` 时，先执行拉取再执行推送，确保本地与服务器状态收敛。
5. **安全准入控制**：推送前扫描本地文件中的敏感凭证，阻止 Secrets 离开用户机器。

### 服务职责

| 职责 | 说明 |
|------|------|
| **状态管理** | 定义 `SyncState`，维护 ETag、服务器校验和映射、条目上限缓存 |
| **认证与端点** | 校验 OAuth 可用性，构造带 repo 参数的 API 端点 |
| **Pull 协议** | `fetchTeamMemory` 实现条件 GET（304）、404 处理、响应解析 |
| **Push 协议** | `pushTeamMemory` 实现增量计算、批量分片、乐观锁、412 重试、413 学习 |
| **本地 I/O** | `readLocalTeamMemory` 遍历目录并扫描 Secrets；`writeRemoteEntriesToLocal` 写入拉取内容 |
| **哈希计算** | `hashContent` 计算 `sha256:<hex>`，与服务器校验和格式对齐 |
| **遥测** | `logPull` / `logPush` 上报同步事件到分析系统 |

---

## 功能点目的

### 2.1 `SyncState` — 无模块级可变状态的设计

```typescript
export type SyncState = {
  lastKnownChecksum: string | null
  serverChecksums: Map<string, string>
  serverMaxEntries: number | null
}
```

**目的**：为同步操作提供一个显式的、可传递的、可隔离的状态容器。

**设计原则**：
- **无模块级可变状态**：所有可变状态都存在于 `SyncState` 实例中，通过参数显式传递。
- **测试隔离**：每个测试用例可以创建独立的 `SyncState`，避免测试间相互污染。
- **会话隔离**：watcher 为每个 CLI 会话创建一个 `SyncState`，会话结束后自然释放。

**字段说明**：

| 字段 | 用途 |
|------|------|
| `lastKnownChecksum` | 上次从服务器获取到的全局 ETag，用于 `If-None-Match`（Pull）和 `If-Match`（Push） |
| `serverChecksums` | 服务器各文件的 SHA-256 映射（`key → sha256:hex`），用于计算增量 |
| `serverMaxEntries` | 从结构化 413 错误中学习到的服务器条目上限，用于下次推送前截断 |

### 2.2 `pullTeamMemory` — 拉取远程到本地

**目的**：将服务器端的团队记忆同步到本地文件系统。

**关键行为**：
1. **OAuth 检查**：`isUsingOAuth()` 验证用户是否使用第一方 Anthropic OAuth。
2. **Repo 检查**：`getGithubRepo()` 获取 `owner/repo` 标识，团队记忆按此隔离。
3. **条件请求**：若 `skipEtagCache` 为 `false`，使用 `state.lastKnownChecksum` 发送 `If-None-Match`。
4. **304 处理**：服务器返回 304 时，本地无变更，直接返回 `notModified: true`。
5. **404 处理**：服务器无数据时，清空 `serverChecksums`，避免下次推送误以为服务器有内容而跳过上传。
6. **校验和刷新**：从响应的 `entryChecksums` 重建 `serverChecksums`（需要后端 `#283027` 支持）。
7. **本地写入**：`writeRemoteEntriesToLocal` 将条目写入磁盘，跳过内容已相同的文件以保留 mtime。
8. **缓存失效**：若有文件实际写入，调用 `clearMemoryFileCaches()` 使内存文件缓存失效。

### 2.3 `pushTeamMemory` — 推送本地到远程

**目的**：将本地编辑同步到服务器，是 Team Memory 最核心的写协议。

**关键行为**：
1. **本地读取**：`readLocalTeamMemory(state.serverMaxEntries)` 遍历团队记忆目录。
   - 跳过 >250KB 的超大文件。
   - `scanForSecrets()` 扫描每个文件，命中则跳过并记录到 `skippedSecrets`。
   - 若已知 `serverMaxEntries`，按字母序截断超出上限的文件。
2. **哈希计算**：为每个本地文件计算 `sha256:<hex>`。
3. **增量计算**：对比 `serverChecksums`，仅上传哈希不一致的文件。
4. **批量分片**：`batchDeltaByBytes` 将增量按 PUT body 200KB 上限分片。
5. **乐观锁上传**：每个批次携带 `If-Match: state.lastKnownChecksum`。
6. **412 冲突解决**：若服务器返回 412，通过 `fetchTeamMemoryHashes` 获取最新校验和，重新计算 delta 并重试（最多 2 次）。
7. **413 学习**：若收到结构化 413，缓存 `serverMaxEntries` 到 `SyncState`，下次推送主动截断。
8. **本地优先**：冲突解决时，本地版本覆盖服务器版本（避免用户刚刚编辑的内容被静默丢弃）。

### 2.4 `syncTeamMemory` — 双向同步

**目的**：提供一键式的完整同步体验。

**流程**：
1. `pullTeamMemory(state, { skipEtagCache: true })` — 强制跳过 ETag 缓存，获取服务器最新状态。
2. `pushTeamMemory(state)` — 将本地变更推送到服务器（含冲突解决）。

**适用场景**：
- 用户手动触发同步命令。
- 会话启动后的显式全量对齐（但当前生产代码中主要由 watcher 负责自动同步）。

### 2.5 `readLocalTeamMemory` — 本地文件读取与过滤

**目的**：在推送前构建本地待上传的快照。

**实现细节**：
- 使用 `readdir(dir, { withFileTypes: true })` 递归遍历子目录。
- 并行读取所有文件（`Promise.all`），但后续按字母序排序以保证确定性。
- **大小过滤**：`stats.size > MAX_FILE_SIZE_BYTES`（250KB）的文件被跳过并记录日志。
- **Secret 扫描**：在加入上传 payload **之前**扫描，确保 Secrets 永不离开机器。
- **上限截断**：若 `maxEntries` 不为 null 且本地文件数超过上限，按字母序保留前 `maxEntries` 个，其余丢弃并记录 `tengu_team_mem_entries_capped` 事件。

**为什么按字母序截断？**
- 如果不排序，`Promise.all` 的完成顺序是不确定的，每次推送可能选择不同的子集。
- 这会导致 `serverChecksums` 中缺失某些键，使得"增量"膨胀为接近全量的快照。
- 按字母序截断确保了确定性：相同的 N 个文件始终被比较和上传。

### 2.6 `writeRemoteEntriesToLocal` — 远程条目本地落盘

**目的**：将 Pull 获取到的条目安全写入本地磁盘。

**实现细节**：
- 并行处理所有条目（`Promise.all`）。
- 对每个相对路径调用 `validateTeamMemKey()`，防止路径遍历攻击（`../../etc/passwd`）。
- 跳过 >250KB 的远程条目。
- **内容比对**：若磁盘上已有相同内容的文件，跳过写入，保留原有 mtime。这避免了：
  - 不必要的 `getMemoryFiles` 缓存失效。
  - `fs.watch` 的虚假事件触发。
- 使用 `mkdir(parentDir, { recursive: true })` 自动创建子目录。

### 2.7 `batchDeltaByBytes` — PUT 请求体分片

**目的**：将超过网关 body 大小限制的增量拆分为多个安全的批次。

**实现细节**：
- 按键名字母序排序，确保批次组成是确定性的。
- 计算空 body `{"entries":{}}` 的固定开销。
- 对每个条目计算其在 JSON 序列化后的字节开销（键 + 值 + 冒号 + 逗号）。
- 贪心装箱：依次放入当前批次，直到再加一个条目会超过 `MAX_PUT_BODY_BYTES`（200KB），则开启新批次。
- 单个大条目（虽然已被 250KB 单文件上限限制）若仍超 200KB，会独占一个批次。

**为什么 200KB 是安全的？**
- 网关对 PUT body 的拒绝阈值在 256KB-512KB 之间（观测值）。
- 200KB 留有足够 headroom，同时一个 250KB 的超大文件 solo batch 也能勉强通过（JSON 包装后的实际 body 约 250KB+）。

### 2.8 `fetchTeamMemoryHashes` — 轻量校验和探测

**目的**：在 412 冲突解决时，以最小带宽获取服务器最新的 per-key 校验和。

**端点**：`GET /api/claude_code/team_memory?repo={repo}&view=hashes`

**优势**：
- 不下载条目内容体，仅获取元数据和 `entryChecksums`。
- 对于拥有大量团队记忆文件的仓库，可节省数百 KB 的带宽。
- 需要后端 `#283027` 支持；若服务器不支持，探测失败，推送失败，由 watcher 在下次编辑时重试。

---

## 具体技术实现

### 3.1 认证与端点构造

#### 3.1.1 OAuth 可用性检查

```typescript
function isUsingOAuth(): boolean {
  if (getAPIProvider() !== 'firstParty' || !isFirstPartyAnthropicBaseUrl()) {
    return false
  }
  const tokens = getClaudeAIOAuthTokens()
  return Boolean(
    tokens?.accessToken &&
      tokens.scopes?.includes(CLAUDE_AI_INFERENCE_SCOPE) &&
      tokens.scopes.includes(CLAUDE_AI_PROFILE_SCOPE),
  )
}
```

- 仅当使用第一方 Anthropic  provider 且 base URL 为官方地址时才启用。
- 要求 OAuth token 同时包含 `user:inference` 和 `user:profile` scope。

#### 3.1.2 端点构造

```typescript
function getTeamMemorySyncEndpoint(repoSlug: string): string {
  const baseUrl =
    process.env.TEAM_MEMORY_SYNC_URL || getOauthConfig().BASE_API_URL
  return `${baseUrl}/api/claude_code/team_memory?repo=${encodeURIComponent(repoSlug)}`
}
```

- 支持通过 `TEAM_MEMORY_SYNC_URL` 环境变量覆盖 base URL（用于测试或内部环境）。
- 默认使用 `getOauthConfig().BASE_API_URL`（生产为 `https://api.anthropic.com`）。

#### 3.1.3 请求头

```typescript
headers: {
  Authorization: `Bearer ${oauthTokens.accessToken}`,
  'anthropic-beta': OAUTH_BETA_HEADER,  // oauth-2025-04-20
  'User-Agent': getClaudeCodeUserAgent(),
}
```

### 3.2 Pull 协议详细流程

```
pullTeamMemory(state, options)
    │
    ├──► isUsingOAuth()? ──No──► 返回 no_oauth 错误
    │
    ├──► getGithubRepo()? ──No──► 返回 no_repo 错误
    │
    ├──► fetchTeamMemory(state, repoSlug, etag)
    │       │
    │       └──► fetchTeamMemoryOnce() (最多重试 3 次)
    │               │
    │               ├──► axios.get(endpoint, { headers: { If-None-Match: etag } })
    │               │
    │               ├──► 304 ──► 返回 notModified
    │               ├──► 404 ──► 清空 lastKnownChecksum，返回 isEmpty
    │               ├──► 200 ──► TeamMemoryDataSchema.safeParse(response.data)
    │               │               ├──► 解析失败 ──► 返回 parse 错误
    │               │               └──► 解析成功 ──► 提取 checksum/entryChecksums
    │               │
    │               └──► 网络/认证/超时错误 ──► classifyAxiosError 分类后返回
    │
    ├──► 200 成功且非空?
    │       │
    │       ├──► 清空并重建 serverChecksums
    │       └──► writeRemoteEntriesToLocal(entries)
    │               ├──► validateTeamMemKey() 路径安全校验
    │               ├──► 内容比对（避免不必要写入）
    │               ├──► mkdir + writeFile
    │               └──► 返回实际写入文件数
    │
    └──► 若有写入，clearMemoryFileCaches()
```

### 3.3 Push 协议详细流程

```
pushTeamMemory(state)
    │
    ├──► 同 pull：OAuth / Repo 检查
    │
    ├──► readLocalTeamMemory(state.serverMaxEntries)
    │       ├──► 递归遍历目录
    │       ├──► 跳过 >250KB 文件
    │       ├──► scanForSecrets() ──命中──► 加入 skippedSecrets
    │       └──► 若超 maxEntries，按字母序截断
    │
    ├──► 计算本地哈希 Map
    │
    ├──► 冲突重试循环（最多 2 次 412 重试 + 初始尝试 = 3 次）
    │       │
    │       ├──► 计算 delta（serverChecksums ≠ localHash）
    │       │
    │       ├──► deltaCount === 0? ──Yes──► 返回成功（无上传）
    │       │
    │       ├──► batchDeltaByBytes(delta) 分片
    │       │
    │       ├──► 逐批次 uploadTeamMemory(state, repoSlug, batch, ifMatch)
    │       │       │
    │       │       ├──► 200 ──► 更新 lastKnownChecksum 和 serverChecksums
    │       │       ├──► 412 ──► 跳出批次循环，进入冲突解决
    │       │       └──► 413 ──► 解析 serverMaxEntries，返回失败
    │       │
    │       ├──► 全部批次成功? ──Yes──► 返回成功
    │       │
    │       ├──► 非 412 失败? ──Yes──► 返回失败
    │       │
    │       └──► 412 冲突且未超重试次数
    │               │
    │               ├──► fetchTeamMemoryHashes(state, repoSlug) 轻量探测
    │               │       ├──► 失败 ──► 返回冲突失败
    │               │       └──► 成功 ──► 刷新 serverChecksums
    │               │
    │               └──► 继续下一轮冲突循环
    │
    └──► 超出重试次数 ──► 返回冲突失败
```

### 3.4 乐观锁与冲突策略

**乐观锁机制**：
- Push 的每个批次都携带 `If-Match: "{lastKnownChecksum}"`。
- 服务器在写入前检查该 ETag 是否仍匹配当前数据版本。
- 若期间有其他客户端推送了变更，ETag 改变，服务器返回 `412 Precondition Failed`。

**冲突解决策略**：
- 收到 412 后，不重新读取磁盘（用户的本地编辑不能丢）。
- 而是调用 `fetchTeamMemoryHashes` 获取服务器最新的 per-key 校验和。
- 用新的 `serverChecksums` 重新计算 delta：如果队友推送的内容与本地完全相同，哈希会一致，自然从 delta 中排除。
- 仅上传本地确实不同的文件。
- **本地优先**：如果同一文件本地和服务器都修改了（内容不同），本地版本会直接覆盖服务器版本。这是 intentional 的 trade-off——用户正在 actively editing，丢弃本地编辑会造成无法恢复的数据丢失，而服务器版本可在后续由用户手动重新整合。

### 3.5 413 结构化错误与学习机制

**背景**：服务器对每个组织的团队记忆条目数有可配置的上限（`claude_code_team_memory_limits`）。当推送会导致总条目数超过上限时，服务器返回 413。

**传统 413 vs 结构化 413**：
- **网关 413**：HTML 页面，无结构化信息，由 body 大小触发。
- **应用 413**：JSON 响应，包含 `error_code: 'team_memory_too_many_entries'`、`max_entries`、`received_entries`。

**客户端学习逻辑**：

```typescript
if (httpStatus === 413 && axios.isAxiosError(error)) {
  const parsed = TeamMemoryTooManyEntriesSchema().safeParse(error.response?.data)
  if (parsed.success) {
    state.serverMaxEntries = parsed.data.error.details.max_entries
  }
}
```

- 学习到的 `serverMaxEntries` 被写入 `SyncState`。
- **下次** `readLocalTeamMemory` 会按此上限主动截断本地文件列表。
- 当前这次推送仍然失败，因为：
  - 已经读取并计算了 delta，中途截断需要重新计算。
  - 即使截断到上限以下，如果服务器当前已有接近上限的条目，合并后仍可能超限，需要 `soft_delete_keys` 等后端能力支持。

### 3.6 关键常量

```typescript
const TEAM_MEMORY_SYNC_TIMEOUT_MS = 30_000     // HTTP 请求超时
const MAX_FILE_SIZE_BYTES = 250_000            // 单文件大小上限
const MAX_PUT_BODY_BYTES = 200_000             // PUT 请求体分片阈值
const MAX_RETRIES = 3                          // 网络错误重试次数
const MAX_CONFLICT_RETRIES = 2                 // 412 冲突重试次数
```

---

## 关键代码路径与文件引用

### 4.1 本文件在模块中的位置

```
src/services/teamMemorySync/
├── index.ts              ← 当前文件（核心同步协议）
├── watcher.ts            ← 文件监听与自动调度
├── types.ts              ← Zod Schema 和类型定义
├── secretScanner.ts      ← Secret 扫描规则库
└── teamMemSecretGuard.ts ← 工具层写入前检查入口
```

### 4.2 核心函数索引

| 函数 | 行号 | 职责 |
|------|------|------|
| `createSyncState` | 121-127 | 创建隔离的同步状态实例 |
| `hashContent` | 134-136 | 计算 `sha256:<hex>` |
| `isUsingOAuth` | 151-161 | 检查第一方 OAuth 可用性 |
| `fetchTeamMemoryOnce` | 188-306 | 单次 Pull 请求（含 304/404/200/错误处理） |
| `fetchTeamMemoryHashes` | 315-385 | 轻量哈希探测（`?view=hashes`） |
| `fetchTeamMemory` | 387-410 | 带重试的 Pull 包装器 |
| `batchDeltaByBytes` | 426-460 | PUT body 贪心分片 |
| `uploadTeamMemory` | 462-553 | 单次 PUT 上传（含 412/413 处理） |
| `readLocalTeamMemory` | 567-673 | 本地目录遍历、过滤、Secret 扫描、截断 |
| `writeRemoteEntriesToLocal` | 689-755 | 远程条目安全写入本地 |
| `pullTeamMemory` | 770-867 | 公共 Pull API |
| `pushTeamMemory` | 889-1146 | 公共 Push API（含冲突解决循环） |
| `syncTeamMemory` | 1153-1191 | 双向同步 API |
| `logPull` / `logPush` | 1195-1256 | 遥测事件上报 |

### 4.3 消费方路径

#### 4.3.1 watcher.ts 调用

**文件**：`src/services/teamMemorySync/watcher.ts`

```typescript
import { createSyncState, pullTeamMemory, pushTeamMemory } from './index.js'

// 启动时
syncState = createSyncState()
const pullResult = await pullTeamMemory(syncState)

// 文件变更时
const result = await pushTeamMemory(syncState)
```

#### 4.3.2 双向同步调用

当前代码库中未发现除 `watcher.ts` 和本文件内部 `syncTeamMemory` 之外的直接调用方。`syncTeamMemory` 可能由外部命令或测试使用。

### 4.4 依赖方路径

#### 4.4.1 路径安全验证

**文件**：`src/memdir/teamMemPaths.ts`

```typescript
import { getTeamMemPath, PathTraversalError, validateTeamMemKey } from '../../memdir/teamMemPaths.js'
```

- `getTeamMemPath()`：获取团队记忆根目录。
- `validateTeamMemKey()`：验证服务器返回的相对路径是否安全（防路径遍历、符号链接逃逸）。

#### 4.4.2 Secret 扫描

**文件**：`src/services/teamMemorySync/secretScanner.ts`

```typescript
import { scanForSecrets } from './secretScanner.js'
```

在 `readLocalTeamMemory` 中对每个文件内容调用，命中则跳过上传。

#### 4.4.3 认证与工具函数

**文件**：`src/utils/auth.js`

```typescript
import { checkAndRefreshOAuthTokenIfNeeded, getClaudeAIOAuthTokens } from '../../utils/auth.js'
```

每次网络请求前调用 `checkAndRefreshOAuthTokenIfNeeded()`，确保 token 未过期。

**文件**：`src/utils/git.js`

```typescript
import { getGithubRepo } from '../../utils/git.js'
```

获取 `owner/repo` 格式的仓库标识，用于 API 的 `repo` 查询参数。

**文件**：`src/utils/errors.ts`

```typescript
import { classifyAxiosError } from '../../utils/errors.js'
```

将 axios 错误分类为 `auth`、`timeout`、`network`、`http`、`other` 五类，简化错误处理分支。

**文件**：`src/services/api/withRetry.ts`

```typescript
import { getRetryDelay } from '../api/withRetry.js'
```

Pull 的网络错误重试使用与 API 查询层一致的指数退避算法。

---

## 依赖与外部交互

### 5.1 内部依赖

| 模块 | 导入符号 | 用途 |
|------|----------|------|
| `axios` | `axios` | HTTP GET/PUT 请求 |
| `crypto` | `createHash` | SHA-256 哈希 |
| `fs/promises` | `mkdir`, `readdir`, `readFile`, `stat`, `writeFile` | 本地文件系统操作 |
| `path` | `join`, `relative`, `sep` | 路径处理 |
| `../../constants/oauth.js` | `CLAUDE_AI_INFERENCE_SCOPE`, `CLAUDE_AI_PROFILE_SCOPE`, `getOauthConfig`, `OAUTH_BETA_HEADER` | OAuth 配置与 scope |
| `../../memdir/teamMemPaths.js` | `getTeamMemPath`, `PathTraversalError`, `validateTeamMemKey` | 团队记忆路径安全 |
| `../../utils/array.js` | `count` | 数组计数工具 |
| `../../utils/auth.js` | `checkAndRefreshOAuthTokenIfNeeded`, `getClaudeAIOAuthTokens` | Token 管理 |
| `../../utils/debug.js` | `logForDebugging` | 调试日志 |
| `../../utils/errors.js` | `classifyAxiosError` | Axios 错误分类 |
| `../../utils/git.js` | `getGithubRepo` | 仓库标识获取 |
| `../../utils/model/providers.js` | `getAPIProvider`, `isFirstPartyAnthropicBaseUrl` | Provider 判断 |
| `../../utils/sleep.js` | `sleep` | 重试等待 |
| `../../utils/slowOperations.js` | `jsonStringify` | JSON 序列化（用于字节计算） |
| `../../utils/userAgent.js` | `getClaudeCodeUserAgent` | User-Agent 头 |
| `../analytics/index.js` | `logEvent` | 遥测上报 |
| `../api/withRetry.js` | `getRetryDelay` | 退避延迟计算 |
| `./secretScanner.js` | `scanForSecrets` | Secret 扫描 |
| `./types.js` | 各种 Schema 和类型 | 数据校验与类型安全 |

### 5.2 外部 API

**Anthropic Team Memory API**：

| 方法 | 端点 | 用途 |
|------|------|------|
| GET | `/api/claude_code/team_memory?repo={owner/repo}` | 获取完整团队记忆数据 |
| GET | `/api/claude_code/team_memory?repo={owner/repo}&view=hashes` | 仅获取校验和元数据 |
| PUT | `/api/claude_code/team_memory?repo={owner/repo}` | 上传/更新条目（upsert） |

**请求头**：
- `Authorization: Bearer {oauth_access_token}`
- `anthropic-beta: oauth-2025-04-20`
- `User-Agent: {claude_code_user_agent}`
- `If-None-Match: "{etag}"`（Pull 条件请求）
- `If-Match: "{etag}"`（Push 乐观锁）

### 5.3 状态码处理矩阵

| 状态码 | 场景 | 处理 |
|--------|------|------|
| 200 | 成功 | 更新 checksum、serverChecksums、写入本地 |
| 304 | 未修改 | 快速返回，无 I/O |
| 404 | 无数据 | 清空 serverChecksums |
| 401/403 | 认证失败 | `skipRetry`，返回 auth 错误 |
| 408/ECONNABORTED | 超时 | 指数退避重试 |
| 409 | 并发冲突（API 层） | 在 `withRetry.ts` 中重试；在 team memory 中罕见 |
| 412 | 乐观锁冲突 | 探测最新哈希，重新计算 delta，最多重试 2 次 |
| 413 | 请求过大 | 尝试解析结构化错误学习 max_entries；否则按未知错误处理 |
| 429 | 速率限制 | watcher 层视为永久错误并抑制；但 `withRetry` 层会退避重试 |
| 5xx | 服务器错误 | 指数退避重试 |

---

## 风险、边界与改进建议

### 6.1 安全风险

| 风险 | 等级 | 说明 | 现有防护 |
|------|------|------|----------|
| 路径遍历 | 低 | 恶意服务器返回 `../../../etc/passwd` | `validateTeamMemKey` 多重检查（`resolve` + `realpath` + 前缀比对） |
| 符号链接逃逸 | 低 | 目录内符号链接指向外部敏感文件 | `realpathDeepestExisting` 解析并验证 containment |
| Secret 泄露 | 中 | 用户无意将 API Key 写入团队记忆 | `secretScanner.ts` 28+ 规则在写入前和上传前双重拦截 |
| OAuth Token 泄露 | 低 | Token 被记录到日志 | 日志中仅打印错误分类和状态码，不打印 Token 内容 |
| 中间人攻击 | 低 | HTTP 流量被截获 | 使用 HTTPS（`api.anthropic.com`），OAuth Token 在 Authorization header 中传输 |

### 6.2 功能风险

| 风险 | 说明 | 缓解措施 |
|------|------|----------|
| 冲突数据丢失 | 同一文件被多人编辑，后推送者覆盖前者 | 本地优先策略；注释明确说明这是 intentional trade-off |
| 文件删除不回传 | 本地删除不会同步到服务器，下次 Pull 恢复 | 文档说明；未来可考虑 tombstone 机制 |
| 条目上限截断 | 超过 max_entries 后按字母序丢弃文件 | 日志警告 + 遥测事件；用户需手动合并 |
| 大目录推送慢 | 每次 push 遍历全目录并计算所有文件哈希 | 当前无 mtime 快速路径；目录规模通常可控 |
| 离线期间冲突累积 | 长时间离线后重新上线，412 重试次数可能不足 | `MAX_CONFLICT_RETRIES = 2` 设计为覆盖常见并发场景 |

### 6.3 边界情况

#### 6.3.1 已处理的边界

1. **空目录/空响应**：404 时 `serverChecksums.clear()`，下次 push 上传全部本地文件。
2. **超大文件**：>250KB 文件在读取阶段被跳过，不进入上传 payload。
3. **超大增量**：`batchDeltaByBytes` 自动分片，每片 <200KB，通过多次 PUT 完成。
4. **网络中断**：Pull 有 `MAX_RETRIES = 3` 次指数退避；Push 的每个批次若遇网络错误也会由 axios 层重试（但本模块内未对 upload 做额外重试，依赖 watcher 下次编辑时重试）。
5. **并发冲突**：412 检测 + `fetchTeamMemoryHashes` 刷新 + 2 次冲突重试。
6. **符号链接/悬空链接**：`teamMemPaths.ts` 中的多层解析和专门检测。
7. **Unicode 规范化攻击**：NFKC 规范化后检查遍历模式。
8. **无 GitHub 远程**：`getGithubRepo()` 返回 `null`，Pull/Push 均提前返回错误。

#### 6.3.2 潜在边界问题

1. **二进制文件**：当前按 UTF-8 文本处理（`readFile(fullPath, 'utf8')`），二进制文件可能损坏或产生异常哈希。
2. **文件名大小写**：`serverChecksums` 使用精确键名匹配，依赖文件系统的大小写敏感行为。在大小写不敏感的文件系统（如 macOS APFS 默认配置）上，理论上可能出现键名大小写不一致导致的重复上传。
3. **特殊字符文件名**：部分特殊字符（如换行符）在作为 JSON key 或文件路径时可能在不同操作系统表现不一致。
4. **长时间离线后的全量冲突**：若离线期间队友大幅修改了团队记忆，2 次冲突重试可能不足以收敛，最终推送失败。
5. **serverMaxEntries 为 0 或异常值**：虽然 Schema 要求 `.positive()`，但如果后端异常返回 0，客户端会拒绝解析，导致无法学习上限。

### 6.4 改进建议

#### 6.4.1 高优先级

1. **增加 mtime 快速路径**
   - **问题**：每次 `pushTeamMemory` 都遍历全目录并计算 SHA-256，对于拥有数十个团队记忆文件的仓库，这是不必要的开销。
   - **建议**：在 `SyncState` 中维护一个 `lastMtimes: Map<string, number>`。`readLocalTeamMemory` 先比较 mtime，仅当 mtime 变化时才读取内容并计算哈希。
   - **收益**：显著降低大目录的推送延迟和 CPU 占用。

2. **优化冲突解决策略**
   - **问题**：当前本地优先策略会静默覆盖服务器版本，用户可能完全不知道发生了冲突和数据丢失。
   - **建议**：
     - 在检测到内容级冲突（同一 key，本地和服务器哈希都不同）时，向用户输出明确警告。
     - 考虑将服务器版本保存为 `.conflict` 备份文件，让用户有机会手动合并。
     - 或者实现简单的文本合并策略（如三路合并）对 Markdown 内容自动合并。

3. **支持文件删除同步**
   - **问题**：当前"文件删除不回传"是一个长期存在的功能缺口。用户删除本地文件后，其他成员仍能看到该文件。
   - **建议**：
     - 在 `SyncState` 中维护 `lastKnownKeys: Set<string>`。
     - 当本地文件被删除且该 key 存在于 `lastKnownKeys` 中时，向后端发送显式删除指令（需要后端 API 支持 `deleted_keys` 字段）。
     - 或者，在本地维护一个 tombstone 列表文件，通过现有 PUT 协议同步删除意图。

#### 6.4.2 中优先级

4. **增强 413 处理**
   - **问题**：学习到 `serverMaxEntries` 后，当前推送仍然失败，用户需要再次触发推送才能看到截断效果。
   - **建议**：在 `pushTeamMemory` 中，若收到 413 并学习到 `serverMaxEntries`，可立即在函数内重新执行 `readLocalTeamMemory` 和 delta 计算，尝试一次自我修复推送。

5. **统一重试策略**
   - **问题**：`fetchTeamMemory` 有 3 次重试，但 `uploadTeamMemory` 和 `fetchTeamMemoryHashes` 没有同级重试包装。
   - **建议**：为 upload 和 hashes probe 也增加轻量级重试（1-2 次），减少因瞬时网络抖动导致的推送失败。

6. **引入文件类型白名单**
   - **问题**：当前任何文件（包括二进制、图片、可执行文件）都会被读取并尝试作为 UTF-8 文本上传。
   - **建议**：增加扩展名白名单（如 `.md`、`.txt`、`.json`、`.yaml`），拒绝明显非文本的文件类型。

#### 6.4.3 低优先级

7. **支持非 GitHub 仓库**
   - 当前 `getGithubRepo()` 硬编码过滤 `github.com`。若未来服务端支持 GitLab、Bitbucket 等，需扩展仓库标识解析。

8. **增量拉取（per-file delta pull）**
   - 当前 Pull 要么全量（200）要么仅校验和（`?view=hashes`）。若服务器未来支持按文件级别的增量拉取（如只返回变更的文件），可显著降低带宽。

9. **团队记忆同步状态 UI**
   - 在 CLI 状态栏或系统消息中展示同步状态（如 `✓ synced`、`↑ 2 pending`、`! conflict`），提升用户感知。

### 6.5 测试建议

当前代码库中未发现针对 `teamMemorySync/index.ts` 的独立单元测试文件。强烈建议补充以下测试：

1. **SyncState 状态机测试**
   - `createSyncState` 初始化正确。
   - `pullTeamMemory` 后 `lastKnownChecksum` 和 `serverChecksums` 的更新逻辑。
   - 404 后 `serverChecksums` 被清空。
   - 413 后 `serverMaxEntries` 被缓存。

2. **增量计算测试**
   - `hashContent` 输出格式正确。
   - delta 计算排除哈希一致的文件。
   - 新增文件、修改文件、删除本地文件（不影响 delta）的场景。

3. **批量分片测试**
   - `batchDeltaByBytes` 的边界条件（空 delta、刚好 200KB、超过 200KB）。
   - 分片后的批次总和不超过限制。

4. **冲突解决测试**
   - 模拟 412 响应，验证 `fetchTeamMemoryHashes` 被调用。
   - 验证重试次数不超过 `MAX_CONFLICT_RETRIES`。
   - 验证队友推送相同内容时，本地不再重复上传。

5. **本地 I/O 测试**
   - `readLocalTeamMemory` 的递归遍历、大小过滤、Secret 扫描集成。
   - `writeRemoteEntriesToLocal` 的路径验证、内容比对、目录创建。

6. **Mock 服务器集成测试**
   - 使用 `nock` 或类似库 Mock `api.anthropic.com`，测试完整的 Pull → 本地修改 → Push 流程。
