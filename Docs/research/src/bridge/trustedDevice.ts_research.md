# trustedDevice.ts 研究文档

## 场景与职责

`trustedDevice.ts` 是 Claude Code **Remote Control 桥接模式的可信设备令牌管理模块**。在 CCR v2 架构中，桥接会话的安全等级为 `SecurityTier=ELEVATED`。服务器在签发 worker JWT 时，可通过 `ConnectBridgeWorker` 逻辑要求客户端提供可信设备证明（trusted device token）。本模块负责：

1. **读取可信设备令牌**：从安全存储（macOS Keychain 或明文回退）或环境变量中获取已注册的令牌。
2. **注册可信设备**：在登录成功后（`/login` 流程中）向服务器 `POST /api/auth/trusted_devices` 注册当前设备，获取并持久化 90 天滚动过期的设备令牌。
3. **清除令牌**：在登出、切换账号或需要刷新时，清除缓存和持久化存储中的旧令牌。

该模块的设计遵循**双标志分阶段发布**策略：
- CLI 侧开关：`tengu_sessions_elevated_auth_enforcement`（本文件控制是否发送 `X-Trusted-Device-Token` 头）
- 服务器侧开关：`sessions_elevated_auth_enforcement`（服务器控制是否校验该头）

这样可先打开 CLI 侧让请求头开始流动（服务器仍 no-op），再逐步打开服务器侧进行强制校验。

## 功能点目的

1. **`getTrustedDeviceToken()`**：供桥接 API 客户端（`bridgeApi.ts`、`codeSessionApi.ts`）在构造请求头时调用。若 GrowthBook gate 关闭，返回 `undefined`，请求头被省略。
2. **`enrollTrustedDevice()`**：供 `login.tsx` 和 `main.tsx` 在登录成功后调用，完成设备注册。采用 best-effort 策略，任何失败都仅记录日志，不阻塞登录流程。
3. **`clearTrustedDeviceToken()`**：在重新登录前调用，清除可能属于旧账号的 stale token，防止在异步注册完成前发送错误的请求头。
4. **`clearTrustedDeviceTokenCache()`**：供 `logout.tsx` 调用，仅清除 `lodash.memoize` 缓存，不触及持久化存储（登出时 `secureStorage.delete()` 会整体清空）。

## 具体技术实现

### 关键流程

#### 读取令牌（`getTrustedDeviceToken`）

```ts
function isGateEnabled(): boolean {
  return getFeatureValue_CACHED_MAY_BE_STALE(TRUSTED_DEVICE_GATE, false)
}

const readStoredToken = memoize((): string | undefined => {
  const envToken = process.env.CLAUDE_TRUSTED_DEVICE_TOKEN
  if (envToken) return envToken
  return getSecureStorage().read()?.trustedDeviceToken
})

export function getTrustedDeviceToken(): string | undefined {
  if (!isGateEnabled()) return undefined
  return readStoredToken()
}
```

- **memoize 缓存**：`secureStorage.read()` 在 macOS 上会调用 `security` 子进程（约 40ms）。桥接 API 的 `getHeaders()` 在每次 poll/heartbeat/ack 时都会调用 `getTrustedDeviceToken`，因此 memoize 是必要的性能优化。
- **gate 实时检查**：仅缓存存储读取，不缓存 GrowthBook gate 结果。这样 gate 翻转后无需重启即可生效。
- **环境变量优先**：`CLAUDE_TRUSTED_DEVICE_TOKEN` 可用于测试或企业封装场景。

#### 注册令牌（`enrollTrustedDevice`）

```
1. 等待 GrowthBook 刷新完成（checkGate_CACHED_OR_BLOCKING）
2. 若 gate 关闭，跳过
3. 若 CLAUDE_TRUSTED_DEVICE_TOKEN 已设置，跳过（env var 会覆盖持久化值）
4. 懒加载 getClaudeAIOAuthTokens 获取 OAuth access token
5. 若处于 essential-traffic-only 隐私模式，跳过
6. POST /api/auth/trusted_devices
   body: { display_name: "Claude Code on {hostname} · {platform}" }
   headers: Authorization: Bearer {accessToken}
7. 校验响应状态（200/201）和 device_token 字段
8. 写入 secureStorage（read -> mutate -> update）
9. 清除 memoize 缓存
```

- **10 分钟新鲜会话窗口**：服务器仅在 `account_session.created_at < 10min` 时允许注册，因此必须在 `/login` 成功后立即调用。
- **懒加载 `../utils/auth.js`**：该模块 transitive import 约 1300 个模块（config → file → permissions → sessionStorage → commands）。daemon 路径仅调用 `getTrustedDeviceToken()`，不需要此依赖；只有 `/login` 路径会触发 `enrollTrustedDevice()` 中的 `require`。

#### 清除令牌（`clearTrustedDeviceToken`）

```ts
export function clearTrustedDeviceToken(): void {
  if (!isGateEnabled()) return
  const secureStorage = getSecureStorage()
  try {
    const data = secureStorage.read()
    if (data?.trustedDeviceToken) {
      delete data.trustedDeviceToken
      secureStorage.update(data)
    }
  } catch { /* best-effort */ }
  readStoredToken.cache?.clear?.()
}
```

在 `login.tsx` 中于 `enrollTrustedDevice()` 之前调用，确保旧账号的 token 不会在新账号注册完成前的桥接请求中被误用。

### 数据结构

- `TRUSTED_DEVICE_GATE = 'tengu_sessions_elevated_auth_enforcement'`：GrowthBook feature flag 名称。
- `readStoredToken`：`lodash-es/memoize` 包装后的闭包，缓存安全存储读取结果。
- secureStorage 数据中的 `trustedDeviceToken?: string` 字段。

### 协议与命令

- **注册端点**：`POST /api/auth/trusted_devices`
- **请求头**：`X-Trusted-Device-Token`（在 `bridgeApi.ts:86`、`codeSessionApi.ts:103` 注入）
- **响应字段**：`device_token`（string）、`device_id`（string，仅用于日志）

## 关键代码路径与文件引用

| 路径 | 作用 |
|------|------|
| `src/bridge/trustedDevice.ts` | 本文件：可信设备令牌的读取、注册、清除 |
| `src/bridge/bridgeApi.ts:33-35` | `BridgeApiDeps.getTrustedDeviceToken` 文档注释，说明其在 CCR v2 ELEVATED 安全等级中的作用 |
| `src/bridge/bridgeApi.ts:84-87` | `getHeaders()` 中调用 `deps.getTrustedDeviceToken?.()` 并注入 `X-Trusted-Device-Token` |
| `src/bridge/codeSessionApi.ts:98-103` | `fetchRemoteCredentials()` 中注入 `X-Trusted-Device-Token` |
| `src/bridge/replBridge.ts:33` | `import { getTrustedDeviceToken }` — 传递给 `createBridgeApiClient` |
| `src/bridge/bridgeMain.ts:38` | `import { getTrustedDeviceToken }` — 传递给 `createBridgeApiClient` |
| `src/bridge/remoteBridgeCore.ts:41` | `import { getTrustedDeviceToken }` — 传递给 `createBridgeApiClient` 或直接使用 |
| `src/commands/login/login.tsx:5` | `import { clearTrustedDeviceToken, enrollTrustedDevice }` — 登录后注册 |
| `src/commands/logout/logout.tsx:2` | `import { clearTrustedDeviceTokenCache }` — 登出时清缓存 |
| `src/main.tsx:2293` | 动态导入 `trustedDevice.js`，在 onboarding 登录成功后执行清除+注册 |
| `src/utils/secureStorage/index.ts` | 平台相关的安全存储实现（macOS Keychain / 明文回退） |

## 依赖与外部交互

### 上游调用方
- `bridgeApi.ts` / `codeSessionApi.ts` / `replBridge.ts` / `bridgeMain.ts` / `remoteBridgeCore.ts`：读取令牌以构造 HTTP 请求头。
- `login.tsx` / `main.tsx`：登录成功后调用注册。
- `logout.tsx`：登出时清除缓存。

### 下游被调用方
- `axios`：`enrollTrustedDevice` 中用于 POST 请求。
- `getSecureStorage()`（`src/utils/secureStorage/index.ts`）：读取/写入持久化存储。
- `getClaudeAIOAuthTokens()`（`src/utils/auth.js`，懒加载）：获取 OAuth token 用于注册。
- `getOauthConfig()`：获取 API base URL。
- `isEssentialTrafficOnly()`（`src/utils/privacyLevel.js`）：隐私模式检查。
- GrowthBook：`checkGate_CACHED_OR_BLOCKING` / `getFeatureValue_CACHED_MAY_BE_STALE`。

### 配置/环境变量
- `CLAUDE_TRUSTED_DEVICE_TOKEN`：测试/企业场景下的环境变量覆盖。
- `tengu_sessions_elevated_auth_enforcement`：GrowthBook feature flag。

## 风险、边界与改进建议

### 风险

1. **注册窗口期限制**：`enrollTrustedDevice` 必须在登录后 10 分钟内调用，否则服务器返回 403 `stale_session`。当前实现是 best-effort 且不向用户暴露错误，若注册静默失败，后续桥接请求在服务器 enforcement 开启后会收到 403，用户可能无法获得明确诊断。
2. **memoize 缓存与账号切换**：`clearTrustedDeviceToken()` 会清除缓存和存储，但若调用方顺序错误（先注册后清除），旧 token 仍可能被短暂使用。`login.tsx` 当前顺序是正确的（先清后注册）。
3. **secureStorage 失败无告警**：`enrollTrustedDevice` 中若 `secureStorage.update()` 返回 `result.success === false`，仅打印 debug 日志。在 release 构建中用户可能看不到该警告，导致令牌未持久化、下次启动重新注册失败（因已过 10 分钟窗口）。
4. **懒加载 `utils/auth.js` 的 require 语义**：使用 `require('../utils/auth.js')` 在 ESM 环境中依赖 Node.js/Bun 的 CJS 兼容层。若未来构建系统严格隔离 CJS/ESM，该懒加载可能失效。

### 边界

- **仅桥接模式使用**：`getTrustedDeviceToken` 的 gate 检查与桥接功能绑定，非桥接代码路径不会触发。
- **macOS 性能优化**：memoize 主要是为了解决 macOS `security` 子进程的 40ms 开销；Linux（当前使用明文存储）和 Windows 的受益较小。
- **env var 覆盖一切**：一旦设置了 `CLAUDE_TRUSTED_DEVICE_TOKEN`，注册和持久化逻辑均被跳过，该 env var 始终优先。

### 改进建议

1. **注册失败时向用户提示**：当 `enrollTrustedDevice` 因非网络原因（如 403 stale_session）失败时，可考虑在日志中输出更明确的警告，或在桥接 403 诊断中提示“可信设备注册可能已过期，请重新登录”。
2. **增加注册重试机制**：网络抖动导致的注册失败当前直接放弃。由于 10 分钟窗口宝贵，可对 5xx 和超时错误增加 1-2 次指数退避重试。
3. **统一使用 ESM 动态导入替代 require**：将 `require('../utils/auth.js')` 改为 `await import('../utils/auth.js')`，消除对 CJS 兼容层的依赖，同时保持懒加载特性。
4. **考虑令牌过期前自动续期**：当前令牌为 90 天滚动过期，但代码中无主动续期逻辑。可在 `getTrustedDeviceToken` 中检查令牌剩余有效期，若接近过期则后台触发 `enrollTrustedDevice` 重新注册。
5. **增加平台测试覆盖**：`trustedDevice.ts` 逻辑涉及外部 HTTP、secureStorage、GrowthBook，建议增加集成测试或 mock 测试，验证 gate 开关、缓存清除、注册成功/失败等路径。
