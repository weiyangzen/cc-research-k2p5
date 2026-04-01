# src/services/policyLimits 研究文档

> 研究范围：`src/services/policyLimits/` 及其直接上下文依赖（调用方、被调用方、配置）。
> 研究时间：2026-04-01
> 代码版本：基于当前工作目录 HEAD。

---

## 一、场景与职责

`src/services/policyLimits/` 是 Claude Code CLI 中负责**组织级策略限制（Organization Policy Limits）**的获取、缓存、校验与生效的核心服务。

### 1.1 业务场景

- **企业/团队订阅者合规**：Anthropic 的企业（Enterprise/C4E）和团队（Team）客户可以通过管理后台配置组织策略，限制终端用户可使用的产品功能。
- **功能开关的远程控制**：CLI 在启动时从服务端拉取当前用户所属组织的策略限制，据此在本地禁用或启用特定功能。
- **非阻塞、Fail Open**：该服务被设计为"非阻塞"——即使 API 请求失败，也不会阻止 CLI 启动，而是继续运行（无限制状态）。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| **资格判定** | 根据用户认证方式（API Key / OAuth）和订阅类型，判断当前用户是否应访问策略限制端点。 |
| **策略拉取** | 通过 HTTP GET 请求从 Anthropic API 获取策略限制。 |
| **缓存管理** | 使用本地文件缓存（`~/.claude/policy-limits.json`）+ 内存级 session cache，支持 ETag（SHA256 校验和）缓存验证。 |
| **后台轮询** | 启动后每小时后台轮询一次，以便在会话中途感知策略变更。 |
| **策略生效** | 提供同步查询接口 `isPolicyAllowed(policy)`，供各功能模块在运行时检查策略状态。 |
| **生命周期管理** | 在登录（`/login`）后刷新策略，在登出（`/logout`）后清除缓存。 |

---

## 二、功能点目的

### 2.1 当前生效的策略键（Policy Keys）

通过代码库中的调用方分析，当前实际使用的策略键有以下 3 个：

| 策略键 | 控制的功能 | 调用方 |
|--------|-----------|--------|
| `allow_remote_sessions` | 远程会话（Teleport、`--remote`、Web Setup、Remote Trigger、schedule skill、remote-env 命令） | `src/main.tsx`, `src/cli/print.ts`, `src/utils/teleport.tsx`, `src/commands/remote-env/index.ts`, `src/commands/remote-setup/index.ts`, `src/utils/background/remote/remoteSession.ts`, `src/tools/RemoteTriggerTool/RemoteTriggerTool.ts`, `src/skills/bundled/scheduleRemoteAgents.ts` |
| `allow_remote_control` | REPL Bridge / Remote Control（`claude bridge` 命令） | `src/entrypoints/cli.tsx`, `src/bridge/initReplBridge.ts`, `src/commands/bridge/bridge.tsx` |
| `allow_product_feedback` | 产品反馈（`/feedback` 命令、反馈调查弹窗、内存调查弹窗） | `src/commands/feedback/index.ts`, `src/components/FeedbackSurvey/useFeedbackSurvey.tsx`, `src/components/FeedbackSurvey/useMemorySurvey.tsx` |

### 2.2 各功能点设计目的

- **`allow_remote_sessions` 限制**：防止组织成员在受管设备或合规环境中创建远程 Claude Code 会话（可能涉及代码上传到云端）。
- **`allow_remote_control` 限制**：防止组织成员启用 REPL Bridge，从而避免外部进程通过网络远程控制本地 CLI 实例。
- **`allow_product_feedback` 限制**：在 HIPAA 或零数据保留（ZDR）组织中禁用反馈收集，避免敏感数据通过反馈渠道流出。

---

## 三、具体技术实现

### 3.1 目录结构

```
src/services/policyLimits/
├── index.ts   # 663 行，核心实现
└── types.ts   # 27 行，Zod Schema 与类型定义
```

### 3.2 关键数据结构

#### 3.2.1 API 响应模式（`types.ts`）

```typescript
// 使用 lazySchema 延迟构造 Zod schema，避免模块加载时即初始化
export const PolicyLimitsResponseSchema = lazySchema(() =>
  z.object({
    restrictions: z.record(z.string(), z.object({ allowed: z.boolean() })),
  }),
)

export type PolicyLimitsResponse = z.infer<
  ReturnType<typeof PolicyLimitsResponseSchema>
>
```

- 响应体是一个对象，其 `restrictions` 字段为字典：键是策略名（如 `allow_remote_sessions`），值为 `{ allowed: boolean }`。
- **未出现的策略键默认视为允许**（Fail Open）。

#### 3.2.2 Fetch 结果类型（`types.ts`）

```typescript
export type PolicyLimitsFetchResult = {
  success: boolean
  restrictions?: PolicyLimitsResponse['restrictions'] | null // null = 304 Not Modified
  etag?: string
  error?: string
  skipRetry?: boolean // 认证错误等不可重试场景
}
```

#### 3.2.3 模块级状态（`index.ts`）

```typescript
let pollingIntervalId: ReturnType<typeof setInterval> | null = null
let cleanupRegistered = false
let loadingCompletePromise: Promise<void> | null = null
let loadingCompleteResolve: (() => void) | null = null
let sessionCache: PolicyLimitsResponse['restrictions'] | null = null
```

### 3.3 关键常量

```typescript
const CACHE_FILENAME = 'policy-limits.json'
const FETCH_TIMEOUT_MS = 10000        // 10s 请求超时
const DEFAULT_MAX_RETRIES = 5         // 最大重试 5 次
const POLLING_INTERVAL_MS = 60 * 60 * 1000 // 1 小时轮询
const LOADING_PROMISE_TIMEOUT_MS = 30000   // 30s 加载 Promise 防死锁超时
```

### 3.4 核心流程

#### 3.4.1 资格判定流程（`isPolicyLimitsEligible`）

```
1. 排除 3P 提供商（Bedrock/Vertex/Foundry）→ getAPIProvider() !== 'firstParty' 则 false
2. 排除自定义 Base URL → isFirstPartyAnthropicBaseUrl() 为 false 则 false
3. 尝试 API Key 认证 → getAnthropicApiKeyWithSource({ skipRetrievingKeyFromApiKeyHelper: true })
   - 若存在 API Key，返回 true（Console 用户全部有资格）
4. 尝试 OAuth 认证 → getClaudeAIOAuthTokens()
   - 无 accessToken → false
   - 无 user:inference scope → false
   - subscriptionType 不是 enterprise/team → false
   - 否则 true
```

**重要约束**：`isPolicyLimitsEligible` 被明确禁止调用 `getSettings()` 或任何依赖 `getSettings()` 的函数，以避免在设置加载阶段产生循环依赖。

#### 3.4.2 初始化与加载流程

```
init.ts (CLI 启动早期)
  └── initializePolicyLimitsLoadingPromise()
        └── 若 eligible，创建 Promise + 30s 超时 resolve

main.tsx (preAction 阶段)
  └── void loadPolicyLimits()
        ├── 若 eligible 且 loadingCompletePromise 未创建，则创建 Promise
        ├── await fetchAndLoadPolicyLimits()
        │     ├── 计算本地缓存 restrictions 的 SHA256 checksum
        │     ├── fetchWithRetry(cachedChecksum)
        │     │     └── 最多 6 次尝试（1 次初始 + 5 次重试），指数退避
        │     └── 更新 sessionCache / 写缓存文件 / 删缓存文件
        └── 若 eligible，startBackgroundPolling()（1 小时轮询）
        └── resolve loadingCompletePromise
```

#### 3.4.3 策略查询流程（`isPolicyAllowed`）

```typescript
export function isPolicyAllowed(policy: string): boolean {
  const restrictions = getRestrictionsFromCache()
  if (!restrictions) {
    // 特殊处理：essential-traffic-only 模式下，特定策略在缓存不可用时 fail closed
    if (isEssentialTrafficOnly() && ESSENTIAL_TRAFFIC_DENY_ON_MISS.has(policy)) {
      return false
    }
    return true // fail open
  }
  const restriction = restrictions[policy]
  if (!restriction) {
    return true // 未知策略 = 允许
  }
  return restriction.allowed
}
```

- `getRestrictionsFromCache()` 优先读取 `sessionCache`，其次读取本地文件缓存 `~/.claude/policy-limits.json`。
- `ESSENTIAL_TRAFFIC_DENY_ON_MISS` 集合目前仅包含 `'allow_product_feedback'`，用于 HIPAA 合规场景。

#### 3.4.4 HTTP 请求与缓存协议

**端点**：
```
GET ${getOauthConfig().BASE_API_URL}/api/claude_code/policy_limits
```

**请求头**：
```
User-Agent: <Claude Code UA>
x-api-key: <API Key>           // Console 用户
Authorization: Bearer <token>  // OAuth 用户
anthropic-beta: oauth-2025-04-20
If-None-Match: "<sha256:...>"  // 若本地有缓存
```

**校验和计算（`computeChecksum`）**：
```typescript
function computeChecksum(restrictions): string {
  const sorted = sortKeysDeep(restrictions)  // 递归按键名排序
  const normalized = jsonStringify(sorted)     // JSON 序列化
  const hash = createHash('sha256').update(normalized).digest('hex')
  return `sha256:${hash}`
}
```

**接受的 HTTP 状态码**：
- `200`：返回新的策略限制，解析并更新缓存。
- `304 Not Modified`：缓存仍然有效，使用本地缓存。
- `404 Not Found`：该用户无策略限制或功能未开启，返回空对象 `{}` 并删除本地缓存文件。

**错误分类与重试策略（`classifyAxiosError`）**：
- `401/403` → `skipRetry: true`，不再重试。
- `timeout` / `network` → 按指数退避重试，最多 5 次。
- 其他 HTTP 错误 → 同样重试。

退避延迟计算使用 `src/services/api/withRetry.ts` 中的 `getRetryDelay(attempt)`：
```
delay = min(500 * 2^(attempt-1), 32000) ms
```

### 3.5 缓存文件管理

- **路径**：`~/.claude/policy-limits.json`（由 `getClaudeConfigHomeDir()` 决定，可通过 `CLAUDE_CONFIG_DIR` 覆盖）
- **权限**：写入时设置 `mode: 0o600`（仅所有者可读写）。
- **内容格式**：
  ```json
  {
    "restrictions": {
      "allow_remote_sessions": { "allowed": false },
      "allow_product_feedback": { "allowed": false }
    }
  }
  ```
- **删除时机**：当 API 返回 404 或空限制时，主动 `unlink` 缓存文件，防止过期策略残留。

### 3.6 生命周期事件处理

| 事件 | 处理函数 | 行为 |
|------|---------|------|
| CLI 启动 | `loadPolicyLimits()` | 异步拉取策略并启动后台轮询。 |
| 登录成功 | `refreshPolicyLimits()` | 清除旧缓存，重新拉取（`src/commands/login/login.tsx`）。 |
| 登出成功 | `clearPolicyLimitsCache()` | 停止轮询，清空 session cache，删除缓存文件（`src/commands/logout/logout.tsx`）。 |
| 进程退出 | `registerCleanup()` | 通过 `cleanupRegistry` 注册 `stopBackgroundPolling()`。 |

---

## 四、关键代码路径与文件引用

### 4.1 服务自身文件

| 文件 | 作用 |
|------|------|
| `src/services/policyLimits/index.ts` | 核心服务实现：资格判定、HTTP 拉取、缓存、轮询、策略查询。 |
| `src/services/policyLimits/types.ts` | Zod Schema 与 TypeScript 类型定义。 |

### 4.2 调用方（消费者）

#### 4.2.1 启动与生命周期

| 文件 | 使用方式 |
|------|---------|
| `src/entrypoints/init.ts:126-128` | `initializePolicyLimitsLoadingPromise()` — 早期初始化 loading promise。 |
| `src/main.tsx:958` | `void loadPolicyLimits()` — CLI 启动时非阻塞加载策略。 |
| `src/main.tsx:2283` | `void refreshPolicyLimits()` — onboarding 登录完成后刷新。 |
| `src/main.tsx:3404-3407` | `waitForPolicyLimitsToLoad()` + `isPolicyAllowed('allow_remote_sessions')` — `--remote` / `--teleport` 参数处理。 |
| `src/commands/login/login.tsx:32` | `void refreshPolicyLimits()` — 登录成功后刷新。 |
| `src/commands/logout/logout.tsx:70` | `await clearPolicyLimitsCache()` — 登出后清除。 |

#### 4.2.2 远程会话相关

| 文件 | 使用方式 |
|------|---------|
| `src/cli/print.ts:4991-4994` | `isPolicyAllowed('allow_remote_sessions')` — print 模式下 teleport 检查。 |
| `src/utils/teleport.tsx:431-433` | `isPolicyAllowed('allow_remote_sessions')` — `teleportResumeCodeSession` 检查。 |
| `src/commands/remote-env/index.ts:10,12` | `isPolicyAllowed('allow_remote_sessions')` — 命令启用与隐藏。 |
| `src/commands/remote-setup/index.ts:13,15` | `isPolicyAllowed('allow_remote_sessions')` — web-setup 命令启用与隐藏。 |
| `src/utils/background/remote/remoteSession.ts:53-56` | `isPolicyAllowed('allow_remote_sessions')` — 后台远程会话资格检查。 |
| `src/tools/RemoteTriggerTool/RemoteTriggerTool.ts:60` | `isPolicyAllowed('allow_remote_sessions')` — RemoteTrigger 工具启用。 |
| `src/skills/bundled/scheduleRemoteAgents.ts:334` | `isPolicyAllowed('allow_remote_sessions')` — schedule skill 启用。 |

#### 4.2.3 Remote Control (Bridge) 相关

| 文件 | 使用方式 |
|------|---------|
| `src/entrypoints/cli.tsx:156-159` | `waitForPolicyLimitsToLoad()` + `isPolicyAllowed('allow_remote_control')` — `claude bridge` 命令入口。 |
| `src/bridge/initReplBridge.ts:154-155` | `waitForPolicyLimitsToLoad()` + `isPolicyAllowed('allow_remote_control')` — REPL bridge 初始化。 |
| `src/commands/bridge/bridge.tsx:473-476` | `waitForPolicyLimitsToLoad()` + `isPolicyAllowed('allow_remote_control')` — bridge 前置条件检查。 |

#### 4.2.4 反馈相关

| 文件 | 使用方式 |
|------|---------|
| `src/commands/feedback/index.ts:21` | `isPolicyAllowed('allow_product_feedback')` — feedback 命令启用。 |
| `src/components/FeedbackSurvey/useFeedbackSurvey.tsx:136,237` | `isPolicyAllowed('allow_product_feedback')` — 调查弹窗控制。 |
| `src/components/FeedbackSurvey/useMemorySurvey.tsx:99,178` | `isPolicyAllowed('allow_product_feedback')` — 内存调查弹窗控制。 |

### 4.3 被调用方（依赖）

| 文件/模块 | 使用的导出/函数 | 作用 |
|-----------|----------------|------|
| `axios` | `axios.get` | HTTP 请求库。 |
| `crypto` | `createHash('sha256')` | 计算 ETag 校验和。 |
| `fs` / `fs/promises` | `readFileSync`, `writeFile`, `unlink` | 缓存文件读写。 |
| `src/constants/oauth.ts` | `CLAUDE_AI_INFERENCE_SCOPE`, `getOauthConfig()`, `OAUTH_BETA_HEADER` | OAuth 配置与 scope 常量。 |
| `src/utils/auth.ts` | `checkAndRefreshOAuthTokenIfNeeded`, `getAnthropicApiKeyWithSource`, `getClaudeAIOAuthTokens` | 认证信息获取与刷新。 |
| `src/utils/cleanupRegistry.ts` | `registerCleanup` | 进程退出时清理轮询定时器。 |
| `src/utils/debug.ts` | `logForDebugging` | 调试日志输出。 |
| `src/utils/envUtils.ts` | `getClaudeConfigHomeDir` | 获取配置目录路径。 |
| `src/utils/errors.ts` | `classifyAxiosError` | Axios 错误分类。 |
| `src/utils/json.ts` | `safeParseJSON` | 安全 JSON 解析。 |
| `src/utils/model/providers.ts` | `getAPIProvider`, `isFirstPartyAnthropicBaseUrl` | 判断是否为 1P Anthropic 用户。 |
| `src/utils/privacyLevel.ts` | `isEssentialTrafficOnly` | 判断是否为 essential-traffic 模式。 |
| `src/utils/sleep.ts` | `sleep` | 重试间隔等待。 |
| `src/utils/slowOperations.ts` | `jsonStringify` | JSON 序列化（慢操作包装）。 |
| `src/utils/userAgent.ts` | `getClaudeCodeUserAgent` | 构造 User-Agent 头。 |
| `src/services/api/withRetry.ts` | `getRetryDelay` | 计算重试退避时间。 |
| `src/utils/lazySchema.ts` | `lazySchema` | 延迟初始化 Zod schema。 |
| `zod/v4` | `z.object`, `z.record`, `z.boolean` | 运行时类型校验。 |

---

## 五、依赖与外部交互

### 5.1 外部 API 交互

**服务端点**：
```
GET https://api.anthropic.com/api/claude_code/policy_limits
```
（在 staging/local 环境或 `CLAUDE_CODE_CUSTOM_OAUTH_URL` 配置下会指向不同域名。）

**认证方式**：
- Console 用户：通过 `x-api-key` 头传递 API Key。
- Claude.ai OAuth 用户：通过 `Authorization: Bearer <access_token>` 传递 OAuth token，并附带 `anthropic-beta: oauth-2025-04-20`。

**缓存协议**：
- 客户端本地计算 SHA256 校验和，通过 `If-None-Match` 头发送。
- 服务端若返回 `304 Not Modified`，客户端继续使用本地缓存。

### 5.2 与 `remoteManagedSettings` 的关系

代码注释明确指出 policyLimits "Follows the same patterns as remote managed settings"。两者在架构上高度一致：

| 维度 | `policyLimits` | `remoteManagedSettings` |
|------|----------------|------------------------|
| 端点 | `/api/claude_code/policy_limits` | `/api/claude_code/settings` |
| 缓存文件 | `~/.claude/policy-limits.json` | `~/.claude/remote-managed-settings.json` |
| 轮询间隔 | 1 小时 | 1 小时 |
| 超时 | 10s | 10s |
| 最大重试 | 5 次 | 5 次 |
| Loading Promise 超时 | 30s | 30s |
| 资格判定 | `isPolicyLimitsEligible()` | `isRemoteManagedSettingsEligible()` |
| 缓存校验 | SHA256 checksum | SHA256 checksum |

主要差异：
- `remoteManagedSettings` 在应用新设置前会执行安全校验（`checkManagedSettingsSecurity`），而 `policyLimits` 直接应用。
- `policyLimits` 有 `ESSENTIAL_TRAFFIC_DENY_ON_MISS` 特殊处理，`remoteManagedSettings` 没有对应逻辑。

### 5.3 与认证系统的耦合

- `isPolicyLimitsEligible` 和 `getAuthHeaders` 都直接读取 `getAnthropicApiKeyWithSource` 和 `getClaudeAIOAuthTokens`。
- 每次 fetch 前都会调用 `checkAndRefreshOAuthTokenIfNeeded()`，确保 OAuth token 未过期。
- 登录/登出时通过 `refreshPolicyLimits()` / `clearPolicyLimitsCache()` 保持状态同步。

---

## 六、风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 循环依赖风险（已缓解）

- `isPolicyLimitsEligible` 被明确禁止调用 `getSettings()`，以避免在设置加载阶段产生循环依赖。当前实现通过直接读取 auth utils 绕过了这一问题。
- **风险**：未来若有人在 `isPolicyLimitsEligible` 中引入对 `getSettings()` 的间接调用，可能在启动时触发循环依赖死锁。

#### 6.1.2 缓存一致性与时延

- 策略变更后，客户端最多可能有 **1 小时** 的感知延迟（后台轮询间隔）。
- 在轮询间隔内，用户可能继续使用已被服务端禁用的功能。
- **边界**：`isPolicyAllowed` 是同步调用，不会主动触发刷新，完全依赖启动加载和后台轮询。

#### 6.1.3 Fail Open 的合规盲区

- 绝大多数策略在缓存不可用时 **Fail Open**（返回 `true`）。
- 只有 `allow_product_feedback` 在 `essential-traffic-only` 模式下会 Fail Closed。
- **风险**：对于 `allow_remote_sessions` 和 `allow_remote_control`，如果网络故障导致缓存失效，CLI 将允许这些功能运行，可能与组织合规意图相悖。

#### 6.1.4 文件系统同步 I/O

- `loadCachedRestrictions()` 使用 `fs.readFileSync` 进行同步文件读取，因为它被同步上下文 `getRestrictionsFromCache -> isPolicyAllowed` 调用。
- **风险**：在极少数情况下（如网络文件系统挂载异常），同步 I/O 可能阻塞主线程数十毫秒。

#### 6.1.5 无测试覆盖

- 当前仓库中**不存在**任何针对 `policyLimits` 的单元测试或集成测试（未找到 `*.test.ts` / `*.spec.ts` 文件）。
- `_resetPolicyLimitsForTesting()` 虽然提供了测试专用的同步重置入口，但没有任何调用方。

### 6.2 边界情况

| 场景 | 行为 |
|------|------|
| 用户为 3P 提供商（Bedrock/Vertex/Foundry） | `isPolicyLimitsEligible() === false`，完全不访问策略端点。 |
| 用户设置了自定义 `ANTHROPIC_BASE_URL` | 同上，排除非 1P 端点。 |
| API 返回 404 | 视为无策略限制，返回 `{}`，删除本地缓存文件。 |
| API 返回 304 | 使用本地缓存，不更新文件。 |
|  fetch 失败但有本地缓存 | 使用"stale cache"，并记录 debug log。 |
|  fetch 失败且无本地缓存 | 返回 `null`，`isPolicyAllowed` 返回 `true`（Fail Open）。 |
| 用户从 Team 切换到 Pro | 登出后 `clearPolicyLimitsCache()` 清除缓存；重新登录后 `refreshPolicyLimits()` 拉取新组织策略。 |
| 进程退出 | `cleanupRegistry` 调用 `stopBackgroundPolling()`，清理 `setInterval`。 |

### 6.3 改进建议

#### 6.3.1 增加测试覆盖

- 建议为 `policyLimits` 添加单元测试，覆盖以下场景：
  - `isPolicyLimitsEligible` 在各种认证状态下的返回值。
  - `fetchWithRetry` 的退避与错误分类逻辑。
  - `isPolicyAllowed` 在 cache miss / essential-traffic-only / 正常缓存下的行为。
  - 登录/登出生命周期中的缓存刷新与清除。

#### 6.3.2 缩短策略感知时延

- 考虑在关键操作（如用户执行 `--remote` 或 `/feedback`）前，除了同步检查 `isPolicyAllowed`，还可以增加一个**可选的异步预检**（pre-flight check），在操作前强制刷新策略。
- 或者将后台轮询间隔从 1 小时缩短至 15-30 分钟（需评估服务端负载）。

#### 6.3.3 明确 Fail Open 的审计日志

- 当前当 `restrictions` 为 `null`（缓存不可用）时，`isPolicyAllowed` 直接返回 `true`，仅通过 `logForDebugging` 输出少量信息。
- 建议在该路径下增加结构化日志或 telemetry 事件，便于企业管理员审计"策略未生效时功能被放行"的情况。

#### 6.3.4 统一缓存文件写入方式

- `policyLimits` 使用 `writeFile` 直接写入缓存文件；而 `remoteManagedSettings` 使用 `open + writeFile + datasync + close` 的更安全模式。
- 建议将 `policyLimits` 的缓存写入也改为 `open + datasync` 模式，减少进程崩溃时文件损坏的概率。

#### 6.3.5 考虑为更多策略添加 Fail Closed 支持

- 如果未来 HIPAA/ZDR 合规要求扩展，可能需要为 `allow_remote_sessions` 和 `allow_remote_control` 也配置在 essential-traffic-only 模式下的 Fail Closed 行为。
- 建议将 `ESSENTIAL_TRAFFIC_DENY_ON_MISS` 硬编码集合改为可配置或通过服务端下发。

---

## 七、附录：代码引用速查

### 7.1 导出 API

```typescript
// src/services/policyLimits/index.ts
export function isPolicyAllowed(policy: string): boolean
export async function loadPolicyLimits(): Promise<void>
export async function waitForPolicyLimitsToLoad(): Promise<void>
export async function refreshPolicyLimits(): Promise<void>
export async function clearPolicyLimitsCache(): Promise<void>
export function isPolicyLimitsEligible(): boolean
export function initializePolicyLimitsLoadingPromise(): void
export function startBackgroundPolling(): void
export function stopBackgroundPolling(): void
export function _resetPolicyLimitsForTesting(): void
```

### 7.2 类型定义

```typescript
// src/services/policyLimits/types.ts
export const PolicyLimitsResponseSchema = lazySchema(() =>
  z.object({
    restrictions: z.record(z.string(), z.object({ allowed: z.boolean() })),
  }),
)

export type PolicyLimitsFetchResult = {
  success: boolean
  restrictions?: PolicyLimitsResponse['restrictions'] | null
  etag?: string
  error?: string
  skipRetry?: boolean
}
```
