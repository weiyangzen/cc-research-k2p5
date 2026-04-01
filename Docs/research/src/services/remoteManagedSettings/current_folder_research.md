# Remote Managed Settings Service 研究文档

## 1. 场景与职责

### 1.1 业务场景

Remote Managed Settings Service 是 Claude Code 为企业客户（Enterprise/Team 订阅）提供的远程配置管理服务。该服务允许组织管理员通过 Anthropic 控制台集中管理 Claude Code 客户端的配置策略，实现：

- **集中策略管控**：企业 IT 管理员可在 Anthropic 控制台统一配置权限规则、MCP 服务器白名单、环境变量等
- **动态策略下发**：客户端启动时自动获取最新策略，支持运行中定期轮询更新
- **安全合规保障**：危险配置变更需用户显式确认，防止恶意策略注入

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| 配置获取 | 从 Anthropic API 获取远程托管的配置 |
| 本地缓存 | 将配置持久化到本地文件，支持离线使用 |
| 缓存验证 | 使用 ETag/Checksum 机制验证缓存有效性，减少网络流量 |
| 安全确认 | 危险配置变更时显示安全确认对话框 |
| 后台轮询 | 每小时轮询检查配置更新，支持热重载 |
| 优雅降级 | 网络故障时使用本地缓存，无缓存则继续运行 |

### 1.3 用户资格模型

```
Console 用户 (API Key): 全部有资格
OAuth 用户 (Claude.ai):
  - Enterprise/C4E 订阅: 有资格
  - Team 订阅: 有资格
  - 其他订阅: 无资格
  - 外部注入 Token (无 subscriptionType): 有资格（API 返回空配置）
```

## 2. 功能点目的

### 2.1 配置分层架构

远程托管配置在 `policySettings` 层中拥有**最高优先级**：

```
配置优先级（低到高）:
1. pluginSettings (插件基础配置)
2. userSettings (~/.claude/settings.json)
3. projectSettings (.claude/settings.json)
4. localSettings (.claude/settings.local.json)
5. flagSettings (--settings CLI 参数)
6. policySettings (远程托管配置) ← 最高优先级
   - remote (API 获取) ← 最高
   - MDM/HKLM (企业设备管理)
   - file (managed-settings.json)
   - HKCU (用户注册表)
```

### 2.2 核心功能点

| 功能点 | 目的 | 触发时机 |
|--------|------|----------|
| `loadRemoteManagedSettings()` | 初始加载远程配置 | CLI 启动后 `init()` 完成 |
| `refreshRemoteManagedSettings()` | 登录/登出后刷新配置 | 用户切换账户 |
| `clearRemoteManagedSettingsCache()` | 清除所有缓存数据 | 用户登出 |
| `waitForRemoteManagedSettingsToLoad()` | 等待配置加载完成 | Telemetry 初始化前 |
| `startBackgroundPolling()` | 后台轮询配置更新 | 初始加载成功后 |
| `checkManagedSettingsSecurity()` | 危险配置安全确认 | 新配置包含危险设置时 |

### 2.3 安全确认触发条件

以下配置变更会触发安全确认对话框：

- **危险 Shell 设置**：`apiKeyHelper`, `awsAuthRefresh`, `awsCredentialExport`, `gcpAuthRefresh`, `otelHeadersHelper`, `statusLine`
- **危险环境变量**：不在 `SAFE_ENV_VARS` 白名单中的环境变量
- **Hooks 配置**：任何 hooks 定义

## 3. 具体技术实现

### 3.1 模块架构

```
src/services/remoteManagedSettings/
├── index.ts           # 主入口：获取、缓存、轮询逻辑
├── types.ts           # Zod Schema 和类型定义
├── syncCache.ts       # 资格检查（依赖 auth.ts）
├── syncCacheState.ts  # 缓存状态管理（叶子模块，无 auth 依赖）
└── securityCheck.tsx  # 安全确认对话框逻辑
```

### 3.2 关键流程

#### 3.2.1 初始加载流程

```
main.tsx:957
  └─> loadRemoteManagedSettings()
       ├─> 检查资格 isRemoteManagedSettingsEligible()
       │    ├─> 第三方 provider? → 无资格
       │    ├─> 自定义 base URL? → 无资格
       │    ├─> local-agent 模式? → 无资格
       │    ├─> OAuth Enterprise/Team? → 有资格
       │    └─> 有 API Key? → 有资格
       ├─> 从文件加载缓存 getRemoteManagedSettingsSyncFromCache()
       ├─> 计算本地 checksum
       ├─> fetchWithRetry(cachedChecksum)
       │    ├─> 304 Not Modified → 使用缓存
       │    ├─> 200 + settings → 验证 schema → 安全检查 → 保存
       │    ├─> 204/404 → 无远程配置 → 删除缓存
       │    └─> 错误 → 使用缓存（优雅降级）
       ├─> startBackgroundPolling() # 每小时轮询
       └─> settingsChangeDetector.notifyChange('policySettings')
```

#### 3.2.2 安全检查流程

```
fetchAndLoadRemoteManagedSettings()
  └─> checkManagedSettingsSecurity(cachedSettings, newSettings)
       ├─> extractDangerousSettings(newSettings)  # 提取危险配置
       ├─> hasDangerousSettingsChanged()          # 对比缓存
       ├─> 非交互模式? → 跳过确认
       └─> 显示 ManagedSettingsSecurityDialog
            ├─> 用户接受 → 'approved' → 应用配置
            └─> 用户拒绝 → 'rejected' → gracefulShutdownSync(1)
```

#### 3.3.3 后台轮询流程

```
startBackgroundPolling()
  └─> setInterval(pollRemoteSettings, 60 * 60 * 1000) # 1小时
       └─> pollRemoteSettings()
            ├─> fetchAndLoadRemoteManagedSettings()
            ├─> 对比前后配置 jsonStringify()
            └─> 配置变化? → settingsChangeDetector.notifyChange('policySettings')
```

### 3.3 数据结构

#### 3.3.1 API 响应格式

```typescript
// types.ts
interface RemoteManagedSettingsResponse {
  uuid: string;           // 配置唯一标识
  checksum: string;       // SHA256 校验和
  settings: SettingsJson; // 实际配置内容
}

interface RemoteManagedSettingsFetchResult {
  success: boolean;
  settings?: SettingsJson | null;  // null 表示 304 Not Modified
  checksum?: string;
  error?: string;
  skipRetry?: boolean;             // 认证错误不重试
}
```

#### 3.3.2 Checksum 计算

```typescript
// index.ts:131-137
export function computeChecksumFromSettings(settings: SettingsJson): string {
  const sorted = sortKeysDeep(settings)  // 递归排序键（匹配 Python json.dumps(sort_keys=True)）
  const normalized = jsonStringify(sorted)  // 无空格分隔符
  const hash = createHash('sha256').update(normalized).digest('hex')
  return `sha256:${hash}`
}
```

#### 3.3.3 缓存文件位置

```typescript
// syncCacheState.ts:32,52
const SETTINGS_FILENAME = 'remote-settings.json'
// ~/.claude/remote-settings.json
```

### 3.4 网络协议

#### 3.4.1 API 端点

```
GET ${BASE_API_URL}/api/claude_code/settings
Headers:
  - x-api-key: ${API_KEY}           # Console 用户
  - Authorization: Bearer ${TOKEN}  # OAuth 用户
  - anthropic-beta: oauth-2025-04-20
  - User-Agent: ${ClaudeCodeUserAgent}
  - If-None-Match: "${cachedChecksum}"  # ETag 缓存验证
```

#### 3.4.2 状态码处理

| 状态码 | 处理 |
|--------|------|
| 200 | 返回新配置，验证 schema，保存到文件 |
| 204 | 无配置，返回空对象，删除缓存文件 |
| 304 | 缓存有效，返回 null settings 信号 |
| 404 | 无配置或功能关闭，返回空对象 |
| 401/403 | 认证错误，skipRetry=true，不重试 |
| 超时/网络错误 | 重试 5 次，指数退避 |

#### 3.4.3 重试策略

```typescript
const SETTINGS_TIMEOUT_MS = 10000      // 10 秒超时
const DEFAULT_MAX_RETRIES = 5          // 最多 5 次重试
// 使用 getRetryDelay(attempt) 指数退避
```

### 3.5 依赖与循环依赖处理

#### 3.5.1 循环依赖问题

原始设计存在循环依赖：
```
settings.ts → syncCache.ts → auth.ts → settings.ts
```

#### 3.5.2 解决方案：叶子模块分离

```
syncCacheState.ts (叶子模块)
  ├─> 仅依赖: path, envUtils, fileRead, jsonRead, settingsCache, types
  ├─> 提供: getRemoteManagedSettingsSyncFromCache(), setSessionCache()
  └─> 无 auth.ts 依赖

syncCache.ts (资格检查)
  ├─> 依赖: auth.ts (获取 token/subscription)
  ├─> 提供: isRemoteManagedSettingsEligible()
  └─> 内部调用 syncCacheState.ts
```

#### 3.5.3 两阶段环境变量应用

```typescript
// managedEnv.ts:124-177
applySafeConfigEnvironmentVariables()
  ├─> 应用 userSettings/flagSettings 环境变量
  ├─> isRemoteManagedSettingsEligible()  // 此时已应用用户配置
  └─> 应用 policySettings 环境变量  // 策略层最后应用，优先级最高
```

## 4. 关键代码路径与文件引用

### 4.1 核心文件

| 文件 | 行数 | 关键导出 |
|------|------|----------|
| `src/services/remoteManagedSettings/index.ts` | 638 | `loadRemoteManagedSettings`, `refreshRemoteManagedSettings`, `clearRemoteManagedSettingsCache`, `waitForRemoteManagedSettingsToLoad`, `startBackgroundPolling` |
| `src/services/remoteManagedSettings/types.ts` | 31 | `RemoteManagedSettingsResponseSchema`, `RemoteManagedSettingsFetchResult` |
| `src/services/remoteManagedSettings/syncCache.ts` | 112 | `isRemoteManagedSettingsEligible`, `resetSyncCache` |
| `src/services/remoteManagedSettings/syncCacheState.ts` | 96 | `getRemoteManagedSettingsSyncFromCache`, `setSessionCache`, `getSettingsPath` |
| `src/services/remoteManagedSettings/securityCheck.tsx` | 74 | `checkManagedSettingsSecurity`, `handleSecurityCheckResult` |

### 4.2 调用方文件

| 文件 | 调用点 | 用途 |
|------|--------|------|
| `src/main.tsx:43` | import | 导入加载/刷新函数 |
| `src/main.tsx:957` | `loadRemoteManagedSettings()` | 启动时加载远程配置 |
| `src/main.tsx:2282` | `refreshRemoteManagedSettings()` | 登录后刷新配置 |
| `src/entrypoints/init.ts:16-19` | import | 导入初始化函数 |
| `src/entrypoints/init.ts:123-125` | `initializeRemoteManagedSettingsLoadingPromise()` | 初始化加载 Promise |
| `src/entrypoints/init.ts:248-285` | `waitForRemoteManagedSettingsToLoad()` | Telemetry 初始化等待 |
| `src/commands/login/login.tsx:14` | import | 登录命令导入 |
| `src/commands/login/login.tsx:30` | `refreshRemoteManagedSettings()` | 登录成功后刷新 |
| `src/commands/logout/logout.tsx:8` | import | 登出命令导入 |
| `src/commands/logout/logout.tsx:29` | `clearRemoteManagedSettingsCache()` | 登出时清除缓存 |

### 4.3 被调用方/依赖文件

| 文件 | 用途 |
|------|------|
| `src/utils/settings/settings.ts:11` | 从 syncCacheState 导入缓存读取 |
| `src/utils/settings/settings.ts:324` | `getRemoteManagedSettingsSyncFromCache()` 在 policySettings 中 |
| `src/utils/settings/settings.ts:382-406` | `getPolicySettingsOrigin()` 识别远程配置来源 |
| `src/utils/settings/changeDetector.ts:447` | `notifyChange('policySettings')` 触发配置热重载 |
| `src/utils/managedEnv.ts:1` | `isRemoteManagedSettingsEligible()` 两阶段应用 |
| `src/components/ManagedSettingsSecurityDialog/utils.ts` | 危险配置提取和比较 |

## 5. 依赖与外部交互

### 5.1 模块依赖图

```
remoteManagedSettings/index.ts
  ├─> axios (HTTP 请求)
  ├─> crypto (SHA256 checksum)
  ├─> fs/promises (文件操作)
  ├─> ../../constants/oauth (OAUTH_BETA_HEADER, getOauthConfig)
  ├─> ../../utils/auth (getAnthropicApiKeyWithSource, getClaudeAIOAuthTokens, checkAndRefreshOAuthTokenIfNeeded)
  ├─> ../../utils/settings/changeDetector (settingsChangeDetector.notifyChange)
  ├─> ../../utils/settings/types (SettingsJson, SettingsSchema)
  ├─> ./securityCheck (checkManagedSettingsSecurity, handleSecurityCheckResult)
  ├─> ./syncCache (isRemoteManagedSettingsEligible, resetSyncCache)
  └─> ./syncCacheState (getRemoteManagedSettingsSyncFromCache, setSessionCache)

remoteManagedSettings/syncCache.ts
  ├─> ../../constants/oauth (CLAUDE_AI_INFERENCE_SCOPE)
  ├─> ../../utils/auth (getAnthropicApiKeyWithSource, getClaudeAIOAuthTokens)
  ├─> ../../utils/model/providers (getAPIProvider, isFirstPartyAnthropicBaseUrl)
  └─> ./syncCacheState (resetLeafCache, setEligibility)

remoteManagedSettings/syncCacheState.ts
  ├─> path (join)
  ├─> ../../utils/envUtils (getClaudeConfigHomeDir)
  ├─> ../../utils/fileRead (readFileSync)
  ├─> ../../utils/jsonRead (stripBOM)
  ├─> ../../utils/settings/settingsCache (resetSettingsCache)
  ├─> ../../utils/settings/types (SettingsJson)
  └─> ../../utils/slowOperations (jsonParse)
```

### 5.2 外部服务交互

| 服务 | 端点 | 用途 |
|------|------|------|
| Anthropic API | `GET /api/claude_code/settings` | 获取远程配置 |
| OAuth Token | `checkAndRefreshOAuthTokenIfNeeded()` | 确保 Token 有效 |

### 5.3 与 Settings 系统集成

```
┌─────────────────────────────────────────────────────────────┐
│                    Settings 加载流程                          │
├─────────────────────────────────────────────────────────────┤
│ 1. getSettingsForSource('policySettings')                    │
│    └─> getRemoteManagedSettingsSyncFromCache()              │
│         ├─> eligible !== true → return null                 │
│         ├─> sessionCache? → return cached                   │
│         └─> loadSettings() → read ~/.claude/remote-settings.json│
│                                                             │
│ 2. loadSettingsFromDisk()                                    │
│    └─> policySettings 层                                    │
│         ├─> remoteSettings (最高优先级)                      │
│         ├─> MDM/HKLM (次优先级)                             │
│         ├─> file (managed-settings.json)                    │
│         └─> HKCU (最低优先级)                               │
│                                                             │
│ 3. 异步加载完成后                                            │
│    └─> settingsChangeDetector.notifyChange('policySettings')│
│         └─> resetSettingsCache() → 下次读取使用新配置        │
└─────────────────────────────────────────────────────────────┘
```

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| 配置加载死锁 | Agent SDK 测试可能卡住 | `LOADING_PROMISE_TIMEOUT_MS = 30000` 超时机制 |
| 缓存污染 | 合并设置缓存可能在 eligibility 确定前被污染 | `resetSettingsCache()` 在首次缓存加载时触发 |
| 恶意策略注入 | 攻击者可能通过远程配置执行任意代码 | 安全确认对话框 + 危险配置白名单 |
| 网络劫持 | 中间人可能篡改配置 | HTTPS + Checksum 验证 |
| 用户拒绝策略 | 用户可能拒绝企业策略导致无法使用 | 明确错误提示 + 退出码 1 |

### 6.2 边界条件

| 场景 | 行为 |
|------|------|
| 无网络连接 | 使用本地缓存，无缓存则继续运行（fail-open） |
| API 返回 401/403 | 不重试，使用本地缓存 |
| API 返回 500+ | 重试 5 次，指数退避 |
| 用户拒绝安全确认 | 调用 `gracefulShutdownSync(1)` 退出 |
| 非交互模式 | 跳过安全确认，直接应用配置 |
| 配置被删除 (204/404) | 删除本地缓存文件，返回空配置 |
| 缓存文件损坏 | 忽略错误，重新获取 |
| 登录/登出 | 清除缓存并重新获取 |

### 6.3 性能特征

| 指标 | 数值 | 说明 |
|------|------|------|
| 初始加载超时 | 10 秒 | `SETTINGS_TIMEOUT_MS` |
| 加载 Promise 超时 | 30 秒 | `LOADING_PROMISE_TIMEOUT_MS` |
| 后台轮询间隔 | 1 小时 | `POLLING_INTERVAL_MS` |
| 最大重试次数 | 5 次 | `DEFAULT_MAX_RETRIES` |
| 缓存优先加载 | ~77ms 节省 | 文件读取 vs 网络请求 |

### 6.4 改进建议

1. **配置签名验证**
   - 当前：仅依赖 HTTPS 和 Checksum
   - 建议：增加配置数字签名验证，防止 API 被攻破后的配置篡改

2. **细粒度权限控制**
   - 当前：危险配置统一确认
   - 建议：按配置类别分级确认（环境变量、hooks、shell 设置分别确认）

3. **配置变更审计日志**
   - 当前：仅调试日志
   - 建议：增加本地审计日志，记录配置变更历史

4. **离线模式支持**
   - 当前：使用缓存继续运行
   - 建议：明确离线模式指示，缓存过期警告

5. **配置冲突检测**
   - 当前：policySettings 最高优先级直接覆盖
   - 建议：检测用户配置与策略冲突时给出警告

6. **轮询智能调整**
   - 当前：固定 1 小时轮询
   - 建议：根据配置变更频率动态调整轮询间隔

### 6.5 测试要点

| 测试场景 | 验证点 |
|----------|--------|
| 资格检查 | 不同订阅类型、API key、OAuth 场景 |
| 缓存机制 | 304 响应、checksum 验证、文件读写 |
| 安全确认 | 危险配置检测、对话框显示、接受/拒绝流程 |
| 优雅降级 | 网络故障、API 错误、缓存缺失 |
| 登录/登出 | 缓存清除、重新获取 |
| 后台轮询 | 配置变更检测、热重载触发 |
| 循环依赖 | 启动时无循环依赖错误 |
