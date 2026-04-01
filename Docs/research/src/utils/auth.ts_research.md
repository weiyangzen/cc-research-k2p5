# Research: src/utils/auth.ts

## 场景与职责

`src/utils/auth.ts` 是 Claude Code 的**认证与授权中枢**，体量庞大（约 2000 行），负责协调多种身份凭证的获取、缓存、刷新与清理。它覆盖的场景包括：

- **Anthropic API Key**：直接环境变量、`apiKeyHelper` 脚本、macOS Keychain、`/login` 管理的配置存储、文件描述符（CCR）。
- **OAuth Token**：`claude.ai` 订阅者通过浏览器 OAuth 登录获取的 token；`CLAUDE_CODE_OAUTH_TOKEN` 环境变量；CCR 通过文件描述符注入的 token。
- **第三方服务认证**：AWS Bedrock（`awsAuthRefresh` / `awsCredentialExport`）、GCP Vertex AI（`gcpAuthRefresh`）、Azure Foundry。
- **组织强制登录校验**：`validateForceLoginOrg()` 验证当前 token 是否属于 managed settings 要求的组织。
- **订阅与计费信息**：判断用户是否为 Max/Pro/Team/Enterprise 订阅者，获取 rate limit tier、overage 开通状态等。

该文件处于几乎所有需要调用 Anthropic API 或第三方模型的代码路径上游，是系统的安全与计费闸门。

## 功能点目的

### 1. 认证源判定与开关
- `isAnthropicAuthEnabled()`：判断当前是否启用 Anthropic 1P 认证。在 `--bare` 模式、使用 Bedrock/Vertex/Foundry、存在外部 API key/token（且非托管 OAuth 上下文）时返回 `false`。
- `getAuthTokenSource()`：返回 token 的来源（`CLAUDE_CODE_OAUTH_TOKEN`、`CLAUDE_CODE_OAUTH_TOKEN_FILE_DESCRIPTOR`、`CCR_OAUTH_TOKEN_FILE`、`apiKeyHelper`、`claude.ai`、`ANTHROPIC_AUTH_TOKEN`、`none`）。
- `getAnthropicApiKeyWithSource()` / `getAnthropicApiKey()`：按优先级获取 API key 并标注来源。优先级：环境变量 → 文件描述符 → `apiKeyHelper` → macOS Keychain / 配置文件。

### 2. `apiKeyHelper` 异步缓存机制
- `getApiKeyFromApiKeyHelper(isNonInteractiveSession)`：执行用户配置的 `apiKeyHelper` 脚本（支持 shell 命令），结果缓存 5 分钟（可通过 `CLAUDE_CODE_API_KEY_HELPER_TTL_MS` 调整）。
- 采用 **SWR（Stale-While-Revalidate）** 策略：缓存过期时先返回旧值，后台异步刷新；冷启动时阻塞等待首次结果。
- 使用 `_apiKeyHelperEpoch` 实现安全清除：清除缓存时递增 epoch，避免过期的 inflight 请求覆盖新状态。
- 若脚本失败，缓存一个空格 `' '` 作为错误标记，防止调用方无限回退到 OAuth。

### 3. AWS / GCP 认证刷新
- `refreshAndGetAwsCredentials()`：执行 `awsAuthRefresh`（如 `aws sso login`）和 `awsCredentialExport`（输出 JSON 格式 STS 凭证），结果 memoize 缓存 1 小时。
- `refreshGcpCredentialsIfNeeded()`：检查 GCP 凭证有效性（通过 `google-auth-library`，5 秒超时），无效时执行 `gcpAuthRefresh`。
- 两者均通过 `AwsAuthStatusManager`（虽然名字带 AWS，实为通用云认证状态管理器）向 UI 实时推送 stdout/stderr。
- 所有项目级设置（`projectSettings` / `localSettings`）中的命令在执行前必须已通过 workspace trust 校验。

### 4. OAuth Token 生命周期管理
- `getClaudeAIOAuthTokens()` / `getClaudeAIOAuthTokensAsync()`：读取 OAuth token。同步版本优先用于 env var / FD token（无需 keychain）；异步版本用于 secure storage（避免阻塞 keychain 读取）。
- `saveOAuthTokensIfNeeded(tokens)`：将刷新后的 token 持久化到 secure storage（macOS keychain 或配置文件 `.credentials.json`）。
- `checkAndRefreshOAuthTokenIfNeeded(retryCount, force)`：完整的 token 刷新流程，包含：
  1. 磁盘 mtime 检查（跨进程失效）。
  2. 本地过期检查（`isOAuthTokenExpired`）。
  3. 文件锁（`lockfile.lock`）防止多进程并发刷新。
  4. 锁内二次检查（race resolved）。
  5. 调用 `refreshOAuthToken()` 网络刷新。
  6. 失败时尝试从 keychain 恢复（race recovered）。
- `handleOAuth401Error(failedAccessToken)`：处理 API 返回的 401。通过 `pending401Handlers` Map 去重并发调用；若 keychain 中已有新 token 则直接使用，否则强制刷新。

### 5. API Key 的持久化与移除
- `saveApiKey(apiKey)`：验证 key 格式（仅允许 alphanumeric、`-`、`_`），优先写入 macOS keychain（通过 `security -i` 交互模式，使用 hex 编码避免命令行泄露），失败则回退到配置文件。
- `removeApiKey()`：从 keychain 和配置文件同时移除。
- `isCustomApiKeyApproved(apiKey)`：检查用户是否已在信任对话框中批准过该 API key（通过后 20 位匹配）。

### 6. 订阅与账户信息
- `getSubscriptionType()` / `isMaxSubscriber()` / `isProSubscriber()` / `isTeamSubscriber()` / `isEnterpriseSubscriber()`：基于 OAuth token 中的 `subscriptionType` 字段判断。
- `isOverageProvisioningAllowed()`：仅对 Claude.ai 订阅者且 billing type 为 Stripe/Apple/Google Play 时允许超额使用购买。
- `getAccountInformation()`：汇总 token 来源、API key 来源、订阅类型、组织名、邮箱，供 UI 和 analytics 使用。

### 7. 组织强制登录校验
- `validateForceLoginOrg()`：读取 `policySettings.forceLoginOrgUUID`，通过 `getOauthProfileFromOauthToken()` 向服务端查询当前 token 所属组织 UUID，进行强制匹配。失败时返回详细的用户可读错误信息，区分环境变量 token 和登录 token 的引导文案。

## 具体技术实现

### 关键流程：API Key 获取优先级
```
getAnthropicApiKeyWithSource
  ├─ bare mode? → ANTHROPIC_API_KEY 或 apiKeyHelper
  ├─ preferThirdPartyAuthentication() + ANTHROPIC_API_KEY → 直接返回
  ├─ CI/test 环境? → 优先 FD → 要求 ANTHROPIC_API_KEY 或 CLAUDE_CODE_OAUTH_TOKEN
  ├─ ANTHROPIC_API_KEY 且已在 approved 列表 → 返回
  ├─ API key from file descriptor → 返回
  ├─ apiKeyHelper (skipRetrievingKeyFromApiKeyHelper 为 true 时返回 null + source)
  └─ macOS Keychain / config primaryApiKey → 返回 '/login managed key'
```

### 关键流程：OAuth 401 恢复
```
handleOAuth401Error(failedToken)
  ├─ 去重检查 pending401Handlers
  ├─ clearOAuthTokenCache()
  ├─ getClaudeAIOAuthTokensAsync()
  ├─ keychain token ≠ failedToken ? → 直接返回 true（另一个进程已刷新）
  └─ 相同 token → checkAndRefreshOAuthTokenIfNeeded(0, true) 强制刷新
```

### 关键流程：AWS 凭证获取
```
refreshAndGetAwsCredentials (memoized, 1h TTL)
  ├─ runAwsAuthRefresh()
  │    ├─ 若已配置 awsAuthRefresh
  │    ├─ 检查 workspace trust（项目设置时）
  │    ├─ 先尝试 sts caller identity，成功则跳过
  │    └─ 失败则执行 refreshAwsAuth()（exec + 实时流输出）
  ├─ getAwsCredsFromCredentialExport()
  │    ├─ 类似流程，执行 awsCredentialExport 并解析 JSON STS 输出
  └─ 若任一成功 → clearAwsIniCache()
```

### 关键数据结构
- `ApiKeySource = 'ANTHROPIC_API_KEY' | 'apiKeyHelper' | '/login managed key' | 'none'`
- `_apiKeyHelperCache: { value: string; timestamp: number } | null`
- `_apiKeyHelperInflight: { promise: Promise<string | null>; startedAt: number | null } | null`
- `pending401Handlers: Map<string, Promise<boolean>>` — 401 处理去重。
- `lastCredentialsMtimeMs: number` — 检测跨进程 token 更新。

## 关键代码路径与文件引用

| 功能域 | 关键函数/行号 | 直接依赖文件 |
|--------|--------------|--------------|
| API Key 获取 | `getAnthropicApiKeyWithSource` L226-348 | `src/utils/authFileDescriptor.ts`, `src/utils/authPortable.ts`, `src/utils/config.ts`, `src/utils/secureStorage/keychainPrefetch.ts`, `src/utils/secureStorage/macOsKeychainHelpers.ts` |
| apiKeyHelper | `getApiKeyFromApiKeyHelper` L469-603 | `execa`, `src/utils/config.ts` (`checkHasTrustDialogAccepted`) |
| AWS 认证 | `refreshAndGetAwsCredentials` L787-807 | `src/utils/aws.ts`, `src/utils/awsAuthStatusManager.ts`, `child_process` (`exec`) |
| GCP 认证 | `refreshGcpCredentialsIfNeeded` L974-985 | `google-auth-library` (动态导入), `src/utils/awsAuthStatusManager.ts` |
| OAuth 读取 | `getClaudeAIOAuthTokens` L1255-1300 | `src/utils/authFileDescriptor.ts`, `src/utils/secureStorage/index.ts` |
| OAuth 刷新 | `checkAndRefreshOAuthTokenIfNeeded` L1427-1562 | `src/services/oauth/client.ts` (`refreshOAuthToken`, `isOAuthTokenExpired`), `src/utils/lockfile.js`, `src/utils/sleep.ts` |
| OAuth 401 | `handleOAuth401Error` L1360-1392 | `src/services/oauth/getOauthProfile.ts` (间接通过 validateForceLoginOrg) |
| API Key 保存 | `saveApiKey` L1094-1160 | `src/utils/secureStorage/macOsKeychainHelpers.ts`, `src/utils/config.ts` |
| 订阅信息 | `getSubscriptionType` L1662-1677 | `src/services/mockRateLimits.ts` |
| 组织校验 | `validateForceLoginOrg` L1923-2000 | `src/services/oauth/getOauthProfile.ts`, `src/utils/settings/settings.ts` |
| OTel Headers | `getOtelHeadersFromHelper` L1770-1839 | `src/utils/execFileNoThrow.js` |

### 主要调用方
- `src/services/api/client.ts`：创建 Anthropic / Bedrock / Vertex client 时获取 API key 和 OAuth token。
- `src/cli/handlers/auth.ts`：`/login`、`/logout`、账户信息展示。
- `src/components/Onboarding.tsx`：引导用户登录/输入 API key。
- `src/hooks/useApiKeyVerification.ts`：验证 API key 有效性。
- `src/services/oauth/client.ts`：OAuth 登录流程回调后保存 token。
- `src/bridge/bridgeConfig.ts`、`src/bridge/createSession.ts`：桥接模式（CCR / Desktop）的认证配置。

## 依赖与外部交互

### 系统/外部命令
- `security` (macOS)：读写 keychain。`saveApiKey` 使用 `security -i` 交互模式 + hex 编码，避免密码出现在进程参数中。
- `aws sts get-caller-identity`：在运行 `awsAuthRefresh` 前快速探测凭证是否有效。
- `google-auth-library`：GCP 凭证探测（动态导入，减少启动开销）。

### 配置文件与环境变量
- `~/.claude.json` / `~/.claude/.credentials.json`：由 `getGlobalConfig()` / `getSecureStorage()` 抽象。
- `CLAUDE_CODE_OAUTH_TOKEN`：强制指定 OAuth token（通常是 CCR / Desktop 注入）。
- `CLAUDE_CODE_API_KEY_FILE_DESCRIPTOR` / `CLAUDE_CODE_OAUTH_TOKEN_FILE_DESCRIPTOR`：CCR 通过文件描述符传递凭证。
- `ANTHROPIC_API_KEY` / `ANTHROPIC_AUTH_TOKEN`：传统环境变量凭证。
- `CLAUDE_CODE_USE_BEDROCK` / `CLAUDE_CODE_USE_VERTEX` / `CLAUDE_CODE_USE_FOUNDRY`：第三方服务开关。

### 安全机制
- **Workspace Trust**：所有来自 `projectSettings` 或 `localSettings` 的可执行脚本（`apiKeyHelper`、`awsAuthRefresh`、`awsCredentialExport`、`gcpAuthRefresh`、`otelHeadersHelper`）在执行前必须通过 `checkHasTrustDialogAccepted()`。
- **Bare Mode 隔离**：`isBareMode()` 为 true 时，完全禁用 OAuth、keychain、配置文件，只允许 `ANTHROPIC_API_KEY` 和 `--settings` 传入的 `apiKeyHelper`。

## 风险、边界与改进建议

### 风险与边界
1. **同步 keychain 读取阻塞事件循环**：`getApiKeyFromConfigOrMacOSKeychain` 是 `memoize` 包装的同步函数，内部可能调用 `execSyncWithDefaults_DEPRECATED` 执行 `security find-generic-password`。虽然通过 `keychainPrefetch.ts` 在启动时并行预热，但在缓存失效或跨进程场景下仍可能阻塞主线程约 15-500ms。
2. **apiKeyHelper 脚本的安全风险**：`apiKeyHelper` 通过 `execa(..., { shell: true })` 执行，若用户从不可信来源复制了包含恶意 helper 的项目设置，存在代码执行风险。当前已通过 workspace trust 缓解，但 trust 对话框的绕过仍是一个潜在攻击面。
3. **OAuth 刷新锁的竞态条件**：`checkAndRefreshOAuthTokenIfNeeded` 使用基于文件的 `lockfile.lock`，在 NFS 或某些容器文件系统上可能行为异常（锁不生效或超时）。
4. **AWS/GCP 刷新命令无输出长度限制**：`refreshAwsAuth` / `refreshGcpAuth` 通过 `exec` 的 `stdout.on('data')` 实时将输出追加到 `AwsAuthStatusManager`，若命令产生大量输出，可能导致内存无限增长。
5. **GCP 凭证探测的 5 秒超时**：`checkGcpCredentialsValid` 使用 `Promise.race([probe, sleep(5000)])`。在 GCE 元数据服务器响应极慢的网络环境中，5 秒仍可能不够，导致误判为凭证无效并触发不必要的刷新。
6. **组织校验的网络依赖**：`validateForceLoginOrg` 在每次启动或关键操作时可能向 `/api/oauth/profile` 发起请求，若网络不稳定或用户处于离线状态，会导致强制登录校验失败，阻止用户使用。
7. **硬编码的 fallback 模型/订阅逻辑**：`hasOpusAccess()` 将 `subscriptionType === null` 视为“可能是未填充的订阅者，不限制访问”，这对纯 API 用户（无订阅）同样适用，可能导致 API 用户被错误允许访问 Opus。

### 改进建议
- **全面异步化 keychain 读取**：逐步淘汰 `getApiKeyFromConfigOrMacOSKeychain` 的同步路径，强制所有调用方使用 `getClaudeAIOAuthTokensAsync()` 模式，彻底消除启动/运行时的阻塞。
- **apiKeyHelper 沙箱化**：考虑对 `apiKeyHelper` 增加执行超时（当前 10 分钟）和输出长度限制，并支持仅允许白名单内的命令前缀。
- **OAuth 刷新锁替换为进程内锁 + 文件锁降级**：在单进程内使用 `pendingRefreshCheck` 已能去重；文件锁可降级为 advisory lock 或基于 mtime 的轻量协调，减少文件系统依赖。
- **离线模式下的组织校验缓存**：为 `forceLoginOrgUUID` 校验结果增加本地缓存（如带 TTL 的磁盘缓存），允许在短暂离线期间继续工作，仅在网络恢复时重新校验。
- **统一云认证状态管理器重命名**：`AwsAuthStatusManager` 被 AWS 和 GCP 共用，名字具有误导性，建议重命名为 `CloudAuthStatusManager` 或 `ExternalAuthStatusManager`。
