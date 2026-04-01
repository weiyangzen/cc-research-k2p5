# Settings Sync Service 深度研究文档

## 1. 场景与职责

Settings Sync Service (`src/services/settingsSync/`) 是 Claude Code CLI 中负责**用户设置和记忆文件跨环境同步**的核心服务模块。该服务主要解决以下场景：

### 1.1 核心场景

| 场景 | 描述 |
|------|------|
| **CLI → Cloud 上传** | 交互式 CLI 模式下，将本地用户设置、记忆文件增量上传至远程服务器 |
| **Cloud → CCR 下载** | Claude Code Remote (CCR) 模式下，在插件安装前从远程下载用户设置到本地 |
| **跨设备同步** | 用户在不同机器上使用 Claude Code 时保持设置一致性 |
| **项目级隔离** | 支持全局设置与项目级本地设置的分离同步 |

### 1.2 运行模式差异

```
┌─────────────────────────────────────────────────────────────────┐
│                    Interactive CLI Mode                         │
│  ┌──────────────┐      Upload (增量)      ┌──────────────┐      │
│  │ Local Files  │ ───────────────────────▶│ Remote API   │      │
│  │ ~/.claude/   │                         │ Anthropic    │      │
│  │ CLAUDE.md    │                         │              │      │
│  └──────────────┘                         └──────────────┘      │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                      CCR / Headless Mode                        │
│  ┌──────────────┐      Download (全量)     ┌──────────────┐      │
│  │ Local Files  │ ◀───────────────────────│ Remote API   │      │
│  │ ~/.claude/   │                         │ Anthropic    │      │
│  │ CLAUDE.md    │                         │              │      │
│  └──────────────┘                         └──────────────┘      │
└─────────────────────────────────────────────────────────────────┘
```

### 1.3 职责边界

- **不上传/下载的内容**：
  - 非 OAuth 认证用户（API Key 用户）
  - 第三方 Provider 环境（Bedrock/Vertex/Foundry）
  - 非第一方 Anthropic API URL
  - 超过 500KB 的文件
  - 空文件或仅包含空白字符的文件

---

## 2. 功能点目的

### 2.1 功能模块划分

| 功能模块 | 目的 | 触发时机 |
|---------|------|---------|
| `uploadUserSettingsInBackground` | 后台增量上传本地变更 | `main.tsx` preAction hook |
| `downloadUserSettings` | 下载远程设置并应用到本地 | `print.ts` runHeadless() 启动时 |
| `redownloadUserSettings` | 强制重新下载（绕过缓存） | `/reload-plugins` 命令 |
| `fetchUserSettings` | 从远程 API 获取设置数据 | 内部调用 |
| `applyRemoteEntriesToLocal` | 将远程条目写入本地文件 | 下载成功后 |

### 2.2 同步范围

```typescript
// 同步的键定义 (SYNC_KEYS)
{
  USER_SETTINGS: '~/.claude/settings.json',           // 全局用户设置
  USER_MEMORY: '~/.claude/CLAUDE.md',                 // 全局用户记忆
  projectSettings: (projectId) => `projects/${projectId}/.claude/settings.local.json`,
  projectMemory: (projectId) => `projects/${projectId}/CLAUDE.local.md`
}
```

### 2.3 Feature Flag 控制

| Feature Flag | 默认值 | 说明 |
|-------------|-------|------|
| `UPLOAD_USER_SETTINGS` | bundle 决定 | 控制上传功能是否编译 |
| `DOWNLOAD_USER_SETTINGS` | bundle 决定 | 控制下载功能是否编译 |
| `tengu_enable_settings_sync_push` | false | 运行时控制上传使能 |
| `tengu_strap_foyer` | false | 运行时控制下载使能 |

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 上传流程 (CLI Mode)

```
┌────────────────────────────────────────────────────────────────┐
│ uploadUserSettingsInBackground()                               │
│                                                                │
│  1. 前置检查                                                    │
│     ├── feature('UPLOAD_USER_SETTINGS') 启用?                  │
│     ├── getFeatureValue_CACHED_MAY_BE_STALE() 返回 true?       │
│     ├── getIsInteractive() == true                             │
│     └── isUsingOAuth() == true                                 │
│                                                                │
│  2. 获取远程数据 fetchUserSettings()                           │
│     ├── 成功 → 获取 remoteEntries                              │
│     └── 失败 → 记录日志，静默退出                               │
│                                                                │
│  3. 构建本地条目 buildEntriesFromLocalFiles(projectId)         │
│     ├── 读取 ~/.claude/settings.json                           │
│     ├── 读取 ~/.claude/CLAUDE.md                               │
│     ├── 读取 .claude/settings.local.json (项目级)              │
│     └── 读取 CLAUDE.local.md (项目级)                          │
│                                                                │
│  4. 计算增量 changedEntries = pickBy(local, ≠ remote)          │
│                                                                │
│  5. 上传 uploadUserSettings(changedEntries)                    │
│     ├── PUT /api/claude_code/user_settings                     │
│     └── 返回 {checksum, lastModified}                          │
│                                                                │
│  6. 记录遥测日志                                                │
│     └── tengu_settings_sync_upload_success                     │
└────────────────────────────────────────────────────────────────┘
```

#### 3.1.2 下载流程 (CCR Mode)

```
┌────────────────────────────────────────────────────────────────┐
│ downloadUserSettings() / doDownloadUserSettings()              │
│                                                                │
│  1. 前置检查                                                    │
│     ├── feature('DOWNLOAD_USER_SETTINGS') 启用?                │
│     ├── getFeatureValue_CACHED_MAY_BE_STALE('tengu_strap_foyer')│
│     └── isUsingOAuth() == true                                 │
│                                                                │
│  2. 获取远程数据 fetchUserSettings(maxRetries)                 │
│     ├── GET /api/claude_code/user_settings                     │
│     ├── 404 → isEmpty=true (首次使用)                          │
│     └── 其他错误 → 失败处理                                     │
│                                                                │
│  3. 应用到本地 applyRemoteEntriesToLocal(entries, projectId)   │
│     ├── 写入 ~/.claude/settings.json                           │
│     ├── 写入 ~/.claude/CLAUDE.md                               │
│     ├── 写入 .claude/settings.local.json                       │
│     └── 写入 CLAUDE.local.md                                   │
│                                                                │
│  4. 缓存失效                                                    │
│     ├── resetSettingsCache()                                   │
│     └── clearMemoryFileCaches()                                │
│                                                                │
│  5. 记录遥测日志                                                │
│     └── tengu_settings_sync_download_success                   │
└────────────────────────────────────────────────────────────────┘
```

### 3.2 数据结构

#### 3.2.1 API 请求/响应格式

```typescript
// GET /api/claude_code/user_settings 响应 (UserSyncData)
{
  userId: string,           // 用户唯一标识
  version: number,          // 数据版本号
  lastModified: string,     // ISO 8601 时间戳
  checksum: string,         // MD5 哈希校验
  content: {
    entries: Record<string, string>  // 键值对存储
  }
}

// PUT /api/claude_code/user_settings 请求
{
  entries: Record<string, string>
}

// PUT 响应
{
  checksum?: string,
  lastModified?: string
}
```

#### 3.2.2 内部类型定义

```typescript
// SettingsSyncFetchResult - 获取结果
interface SettingsSyncFetchResult {
  success: boolean;
  data?: UserSyncData;      // 成功时返回
  isEmpty?: boolean;        // 404 表示无数据
  error?: string;
  skipRetry?: boolean;      // 认证错误不重试
}

// SettingsSyncUploadResult - 上传结果
interface SettingsSyncUploadResult {
  success: boolean;
  checksum?: string;
  lastModified?: string;
  error?: string;
}
```

### 3.3 协议与通信

#### 3.3.1 HTTP 协议细节

| 属性 | 值 |
|-----|---|
| 基础 URL | `getOauthConfig().BASE_API_URL` (默认: https://api.anthropic.com) |
| 端点 | `/api/claude_code/user_settings` |
| 方法 | GET (下载), PUT (上传) |
| 超时 | 10 秒 (`SETTINGS_SYNC_TIMEOUT_MS`) |
| 认证 | Bearer Token (OAuth accessToken) |
| Beta Header | `oauth-2025-04-20` |

#### 3.3.2 重试策略

```typescript
const DEFAULT_MAX_RETRIES = 3;
const SETTINGS_SYNC_TIMEOUT_MS = 10000;

// 重试延迟计算 (来自 withRetry.ts)
function getRetryDelay(attempt: number): number {
  const baseDelay = Math.min(BASE_DELAY_MS * Math.pow(2, attempt - 1), 32000);
  const jitter = Math.random() * 0.25 * baseDelay;
  return baseDelay + jitter;
}
// attempt 1: ~500ms + jitter
// attempt 2: ~1000ms + jitter
// attempt 3: ~2000ms + jitter
```

**不重试的情况** (`skipRetry: true`):
- 401/403 认证错误
- OAuth Token 无效

### 3.4 核心算法

#### 3.4.1 增量同步算法

```typescript
// 本地条目构建
async function buildEntriesFromLocalFiles(projectId: string | null) {
  const entries: Record<string, string> = {};
  
  // 全局设置
  const userSettings = await tryReadFileForSync(userSettingsPath);
  if (userSettings) entries[SYNC_KEYS.USER_SETTINGS] = userSettings;
  
  // 全局记忆
  const userMemory = await tryReadFileForSync(userMemoryPath);
  if (userMemory) entries[SYNC_KEYS.USER_MEMORY] = userMemory;
  
  // 项目级设置 (仅在 projectId 存在时)
  if (projectId) {
    const localSettings = await tryReadFileForSync(localSettingsPath);
    if (localSettings) entries[SYNC_KEYS.projectSettings(projectId)] = localSettings;
    
    const localMemory = await tryReadFileForSync(localMemoryPath);
    if (localMemory) entries[SYNC_KEYS.projectMemory(projectId)] = localMemory;
  }
  
  return entries;
}

// 增量计算 (使用 lodash pickBy)
const changedEntries = pickBy(
  localEntries,
  (value, key) => remoteEntries[key] !== value
);
```

#### 3.4.2 文件大小限制检查

```typescript
const MAX_FILE_SIZE_BYTES = 500 * 1024; // 500 KB

async function tryReadFileForSync(filePath: string): Promise<string | null> {
  const stats = await stat(filePath);
  if (stats.size > MAX_FILE_SIZE_BYTES) {
    logForDiagnosticsNoPII('info', 'settings_sync_file_too_large');
    return null;
  }
  
  const content = await readFile(filePath, 'utf8');
  // 检查空文件或仅空白字符
  if (!content || /^\s*$/.test(content)) {
    return null;
  }
  
  return content;
}
```

#### 3.4.3 内部写入标记（防止循环检测）

```typescript
// 写入前标记 (markInternalWrite)
markInternalWrite(userSettingsPath);
await writeFile(userSettingsPath, content);

// changeDetector 中消费标记 (consumeInternalWrite)
if (consumeInternalWrite(path, INTERNAL_WRITE_WINDOW_MS)) {
  // 忽略此次变更（来自 settingsSync 自身的写入）
  return;
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件

| 文件 | 行数 | 职责 |
|-----|------|------|
| `src/services/settingsSync/index.ts` | 581 | 主实现：上传/下载/应用逻辑 |
| `src/services/settingsSync/types.ts` | 67 | 类型定义与 Zod Schema |

### 4.2 调用方（入口点）

| 调用方 | 调用函数 | 触发时机 |
|-------|---------|---------|
| `src/main.tsx:964` | `uploadUserSettingsInBackground()` | preAction hook，初始化后 |
| `src/cli/print.ts:514` | `downloadUserSettings()` | runHeadless() 启动时（fire-and-forget） |
| `src/cli/print.ts:1713` | `downloadUserSettings()` | installPluginsAndApplyMcpInBackground 等待 |
| `src/commands/reload-plugins/reload-plugins.ts:28` | `redownloadUserSettings()` | /reload-plugins 命令执行时 |

### 4.3 被调用方（依赖）

| 依赖模块 | 用途 |
|---------|------|
| `src/utils/auth.ts` | OAuth Token 获取与刷新 |
| `src/constants/oauth.ts` | OAuth 配置与 Scope 定义 |
| `src/utils/git.ts` | `getRepoRemoteHash()` 获取项目 ID |
| `src/utils/config.ts` | `getMemoryPath()` 获取记忆文件路径 |
| `src/utils/settings/settings.ts` | `getSettingsFilePathForSource()` |
| `src/utils/settings/settingsCache.ts` | `resetSettingsCache()` |
| `src/utils/settings/internalWrites.ts` | `markInternalWrite()` |
| `src/utils/settings/changeDetector.ts` | `settingsChangeDetector.notifyChange()` |
| `src/utils/claudemd.ts` | `clearMemoryFileCaches()` |
| `src/utils/errors.ts` | `classifyAxiosError()` 错误分类 |
| `src/services/api/withRetry.ts` | `getRetryDelay()` 重试延迟计算 |
| `src/services/analytics/index.ts` | `logEvent()` 遥测日志 |
| `src/utils/diagLogs.ts` | `logForDiagnosticsNoPII()` 诊断日志 |
| `src/utils/userAgent.ts` | `getClaudeCodeUserAgent()` |

### 4.4 代码路径可视化

```
main.tsx (Interactive CLI)
  └── preAction hook
      └── uploadUserSettingsInBackground()
          ├── isUsingOAuth() ─────────────────────┐
          │   ├── getAPIProvider()                │
          │   ├── isFirstPartyAnthropicBaseUrl()  │
          │   └── getClaudeAIOAuthTokens()        │
          │       └── src/utils/auth.ts           │
          │                                       │
          ├── fetchUserSettings()                 │
          │   ├── checkAndRefreshOAuthTokenIfNeeded()
          │   ├── getSettingsSyncEndpoint()       │
          │   ├── axios.get()                     │
          │   └── UserSyncDataSchema().safeParse()│
          │                                       │
          ├── buildEntriesFromLocalFiles()        │
          │   ├── getSettingsFilePathForSource()  │
          │   ├── getMemoryPath()                 │
          │   ├── getRepoRemoteHash()             │
          │   └── tryReadFileForSync()            │
          │                                       │
          └── uploadUserSettings()                │
              └── axios.put() ◀───────────────────┘

print.ts (CCR/Headless)
  └── runHeadless()
      ├── downloadUserSettings() [fire-and-forget]
      │   └── doDownloadUserSettings()
      │       └── fetchUserSettings()
      │
      └── installPluginsAndApplyMcpInBackground()
          └── await downloadUserSettings() [join point]
              └── applyRemoteEntriesToLocal()
                  ├── markInternalWrite()
                  ├── writeFileForSync()
                  ├── resetSettingsCache()
                  └── clearMemoryFileCaches()

reload-plugins.ts
  └── call()
      └── redownloadUserSettings() [force refresh]
          └── doDownloadUserSettings(0) [maxRetries=0]
```

---

## 5. 依赖与外部交互

### 5.1 外部 API

| API | 端点 | 方法 | 用途 |
|-----|------|------|------|
| Anthropic API | `/api/claude_code/user_settings` | GET | 获取用户设置 |
| Anthropic API | `/api/claude_code/user_settings` | PUT | 更新用户设置 |

### 5.2 环境变量依赖

| 环境变量 | 用途 |
|---------|------|
| `CLAUDE_CODE_REMOTE` | 标识 CCR 模式，触发下载 |
| `ANTHROPIC_BASE_URL` | API 基础 URL 覆盖 |
| `CLAUDE_CODE_DIAGNOSTICS_FILE` | 诊断日志文件路径 |
| `CLAUDE_CODE_SYNC_PLUGIN_INSTALL` | 同步插件安装模式 |
| `CLAUDE_CODE_SYNC_PLUGIN_INSTALL_TIMEOUT_MS` | 插件安装超时 |

### 5.3 OAuth 认证依赖

```typescript
function isUsingOAuth(): boolean {
  // 1. 必须是一方 API Provider
  if (getAPIProvider() !== 'firstParty') return false;
  
  // 2. 必须是第一方 Anthropic Base URL
  if (!isFirstPartyAnthropicBaseUrl()) return false;
  
  // 3. 必须有有效的 accessToken 且包含 user:inference scope
  const tokens = getClaudeAIOAuthTokens();
  return Boolean(
    tokens?.accessToken && 
    tokens.scopes?.includes(CLAUDE_AI_INFERENCE_SCOPE)
  );
}
```

### 5.4 文件系统交互

| 文件路径 | 类型 | 说明 |
|---------|------|------|
| `~/.claude/settings.json` | 全局用户设置 | 用户级配置 |
| `~/.claude/CLAUDE.md` | 全局用户记忆 | 用户级记忆文件 |
| `.claude/settings.local.json` | 项目本地设置 | 项目级配置 |
| `CLAUDE.local.md` | 项目本地记忆 | 项目级记忆文件 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 认证与授权风险

| 风险 | 描述 | 缓解措施 |
|-----|------|---------|
| OAuth Token 过期 | Token 在同步过程中过期 | `checkAndRefreshOAuthTokenIfNeeded()` 在请求前检查 |
| Scope 不足 | CCR 模式仅使用 `user:inference` scope | 代码明确检查 `CLAUDE_AI_INFERENCE_SCOPE` |
| 第三方 Provider 绕过 | Bedrock/Vertex 用户不应触发同步 | `isUsingOAuth()` 多重检查 |

#### 6.1.2 数据一致性风险

| 风险 | 描述 | 缓解措施 |
|-----|------|---------|
| 并发写入冲突 | 多设备同时修改设置 | 后端 API 处理版本冲突 |
| 文件过大 | 超过 500KB 限制 | 客户端预检查，过大文件跳过 |
| 空文件同步 | 空文件或仅空白字符 | `tryReadFileForSync()` 过滤 |
| 循环检测 | 同步触发文件变更事件 | `markInternalWrite()` + `consumeInternalWrite()` |

#### 6.1.3 网络与超时风险

| 风险 | 描述 | 缓解措施 |
|-----|------|---------|
| 网络不可用 | 无法连接 API | Fail-open 设计，静默失败 |
| 请求超时 | 10 秒超时限制 | 指数退避重试（最多 3 次） |
| 认证错误 401/403 | Token 无效 | `skipRetry: true`，立即失败 |

### 6.2 边界条件

```typescript
// 1. 文件大小边界
MAX_FILE_SIZE_BYTES = 500 * 1024;  // 500KB

// 2. 重试边界
DEFAULT_MAX_RETRIES = 3;

// 3. 超时边界
SETTINGS_SYNC_TIMEOUT_MS = 10000;  // 10秒

// 4. 内部写入窗口
INTERNAL_WRITE_WINDOW_MS = 5000;   // 5秒

// 5. 缓存 Promise 边界
let downloadPromise: Promise<boolean> | null = null;  // 单例模式
```

### 6.3 失败处理策略（Fail-Open）

```typescript
// 所有入口点都遵循 Fail-Open 原则
try {
  // 同步操作
} catch {
  // 静默失败，记录日志，不阻塞主流程
  logForDiagnosticsNoPII('error', 'settings_sync_...');
  logEvent('tengu_settings_sync_..._error', {});
  return false; // 或 return; 
}
```

### 6.4 改进建议

#### 6.4.1 短期改进

1. **增加冲突解决 UI**
   - 当前：远程设置直接覆盖本地
   - 建议：检测冲突时提供合并选项

2. **优化重试策略**
   - 当前：固定 3 次重试
   - 建议：根据网络状况动态调整

3. **增强遥测**
   - 当前：仅记录成功/失败事件
   - 建议：增加同步字节数、耗时等指标

#### 6.4.2 中期改进

1. **增量同步优化**
   - 当前：全量比较文件内容
   - 建议：引入文件哈希/时间戳，减少比较开销

2. **批量操作支持**
   - 当前：单文件同步
   - 建议：支持多文件原子操作

3. **离线队列**
   - 当前：网络失败直接丢弃
   - 建议：本地队列，网络恢复后重试

#### 6.4.3 长期改进

1. **端到端加密**
   - 当前：依赖 TLS 传输加密
   - 建议：客户端加密，零信任存储

2. **版本历史**
   - 当前：仅最新版本
   - 建议：保留历史版本，支持回滚

3. **选择性同步**
   - 当前：固定 4 个文件类型
   - 建议：用户可配置同步范围

### 6.5 测试建议

| 测试类型 | 测试场景 |
|---------|---------|
| 单元测试 | `pickBy` 增量计算逻辑 |
| 单元测试 | `tryReadFileForSync` 大小限制 |
| 集成测试 | OAuth Token 刷新流程 |
| 集成测试 | 404 空数据场景 |
| E2E 测试 | 跨设备设置同步 |
| E2E 测试 | 大文件 (>500KB) 跳过 |
| 压力测试 | 高频同步请求处理 |

---

## 7. 附录

### 7.1 遥测事件列表

| 事件名 | 触发时机 |
|-------|---------|
| `tengu_settings_sync_upload_skipped_ineligible` | 上传条件不满足 |
| `tengu_settings_sync_upload_skipped` | 无变更跳过 |
| `tengu_settings_sync_upload_fetch_failed` | 获取远程数据失败 |
| `tengu_settings_sync_upload_success` | 上传成功 |
| `tengu_settings_sync_upload_failed` | 上传失败 |
| `tengu_settings_sync_download_skipped` | 下载条件不满足 |
| `tengu_settings_sync_download_fetch_failed` | 获取远程数据失败 |
| `tengu_settings_sync_download_empty` | 远程无数据 |
| `tengu_settings_sync_download_success` | 下载成功 |
| `tengu_settings_sync_download_error` | 下载错误 |

### 7.2 诊断日志事件

| 事件名 | 级别 | 说明 |
|-------|------|------|
| `settings_sync_upload_starting` | info | 开始上传 |
| `settings_sync_upload_no_changes` | info | 无变更 |
| `settings_sync_upload_success` | info | 上传成功 |
| `settings_sync_upload_failed` | warn | 上传失败 |
| `settings_sync_download_starting` | info | 开始下载 |
| `settings_sync_download_empty` | info | 远程无数据 |
| `settings_sync_download_applying` | info | 应用下载内容 |
| `settings_sync_file_too_large` | info | 文件过大 |
| `settings_sync_file_written` | info | 文件写入成功 |
| `settings_sync_file_write_failed` | warn | 文件写入失败 |
| `settings_sync_applied` | info | 应用完成 |

### 7.3 相关文档引用

- Backend API: `anthropic/anthropic#218817`
- OAuth 配置: `src/constants/oauth.ts`
- 设置系统: `src/utils/settings/settings.ts`
