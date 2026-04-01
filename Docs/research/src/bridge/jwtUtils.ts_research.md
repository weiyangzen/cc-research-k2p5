# jwtUtils.ts 研究文档

## 场景与职责

`jwtUtils.ts` 是桥接（Bridge）模块的 **JWT 工具与令牌刷新调度器**。它被以下两类核心场景共享：

1. **REPL 桥接（in-process）**：`remoteBridgeCore.ts` 使用 `createTokenRefreshScheduler` 在 worker JWT 临近过期前主动刷新，避免 SSE 连接因 401 被服务端断开。
2. **独立桥接/守护进程（standalone / daemon）**：`bridgeMain.ts` 使用同一调度器管理多会话的 session-ingress JWT 刷新，通过子进程 stdin 或 HTTP 重新注册传递新令牌。

文件职责非常聚焦：**解码 JWT payload（不校验签名）**、**提取 `exp` 过期时间**、**创建带重试与世代追踪的定时刷新调度器**。

---

## 功能点目的

### 1. `decodeJwtPayload(token)`
- 剥离可选的 `sk-ant-si-` 前缀（session-ingress 令牌前缀）。
- 按 `.` 分割 JWT，取中间 payload 段。
- 用 `base64url` 解码并 `jsonParse` 为 `unknown`。
- 若格式错误或 JSON 非法，返回 `null`。

### 2. `decodeJwtExpiry(token)`
- 基于 `decodeJwtPayload` 进一步提取 `exp` 字段。
- 返回 Unix 秒级时间戳或 `null`。

### 3. `createTokenRefreshScheduler(...)`
核心调度器，解决“长会话期间 JWT 过期导致连接中断”的问题。特点：
- ** proactive 刷新**：在过期前 `refreshBufferMs`（默认 5 分钟）触发。
- **世代（generation）机制**：每次 `schedule` / `cancel` 递增 generation，防止过期的异步 `doRefresh` 继续设置后续定时器。
- **失败重试**：`getAccessToken` 返回空时，最多重试 3 次，间隔 60 秒。
- **两种调度入口**：
  - `schedule(sessionId, token)`：从 JWT 的 `exp` 解码计算延迟。
  - `scheduleFromExpiresIn(sessionId, expiresInSeconds)`：从显式 TTL 计算延迟（适用于 JWT 对调用方不透明的情况，如 `POST /bridge` 返回 `expires_in`）。

---

## 具体技术实现

### 关键常量
```ts
const TOKEN_REFRESH_BUFFER_MS = 5 * 60 * 1000        // 5 分钟提前量
const FALLBACK_REFRESH_INTERVAL_MS = 30 * 60 * 1000  // 30 分钟兜底跟进
const MAX_REFRESH_FAILURES = 3                       // 最大连续失败次数
const REFRESH_RETRY_DELAY_MS = 60_000                // 失败重试间隔
```

### 数据结构
调度器内部维护三张 `Map`，均以 `sessionId` 为键：
- `timers`：`setTimeout` 句柄，用于取消。
- `failureCounts`：连续失败计数。
- `generations`：整数世代计数器，用于失效检测。

### `schedule(sessionId, token)` 流程
```
expiry = decodeJwtExpiry(token)
if !expiry:
  保留现有 timer（不中断刷新链）
  return

clearExistingTimer(sessionId)
gen = nextGeneration(sessionId)

delayMs = expiry * 1000 - Date.now() - refreshBufferMs
if delayMs <= 0:
  立即执行 doRefresh(sessionId, gen)
else:
  timer = setTimeout(doRefresh, delayMs, sessionId, gen)
  timers.set(sessionId, timer)
```

### `scheduleFromExpiresIn(sessionId, expiresInSeconds)` 流程
```
clearExistingTimer(sessionId)
gen = nextGeneration(sessionId)
delayMs = max(expiresInSeconds * 1000 - refreshBufferMs, 30_000)
timer = setTimeout(doRefresh, delayMs, sessionId, gen)
```
> 30 秒地板（floor）防止 `refreshBufferMs` 大于 `expires_in` 时出现 tight-loop。

### `doRefresh(sessionId, gen)` 流程
```
try:
  oauthToken = await getAccessToken()
catch err:
  记录错误

if generations.get(sessionId) !== gen:
  日志标记为 stale，直接 return

if !oauthToken:
  failures++
  if failures < MAX_REFRESH_FAILURES:
    设置 60s 重试 timer（同 gen）
  return

failureCounts.delete(sessionId)  // 成功则清零
onRefresh(sessionId, oauthToken) // 通知调用方使用新令牌

// 设置兜底跟进 timer：因为调用方拿到的新令牌可能仍是 JWT，
// 但我们无法解码它（onRefresh  opaque），所以用 30min 兜底再刷一次。
timer = setTimeout(doRefresh, FALLBACK_REFRESH_INTERVAL_MS, sessionId, gen)
```

### `cancel(sessionId)` / `cancelAll()`
- 先 `nextGeneration(sessionId)` 使正在飞行的 `doRefresh` 失效。
- 再 `clearTimeout` 并清理 `timers` / `failureCounts`。

---

## 关键代码路径与文件引用

| 路径 | 关系 | 说明 |
|------|------|------|
| `src/bridge/jwtUtils.ts` | **本文件** | JWT 解码 + 刷新调度器 |
| `src/bridge/remoteBridgeCore.ts` | 调用方 | `createTokenRefreshScheduler({ label: 'remote', ... })` |
| `src/bridge/bridgeMain.ts` | 调用方 | `createTokenRefreshScheduler({ label: 'bridge', ... })` 管理多会话 |
| `src/cli/transports/ccrClient.ts` | 无直接引用 | CCRClient 本身不引用本文件，但 `remoteBridgeCore` 通过 `onRefresh` 重建 transport 时间接影响 CCRClient 的 auth |
| `src/utils/slowOperations.js` | 依赖 | `jsonParse`（带性能标记的 JSON 解析） |
| `src/utils/debug.js` | 依赖 | `logForDebugging` |
| `src/utils/diagLogs.js` | 依赖 | `logForDiagnosticsNoPII` |
| `src/services/analytics/index.js` | 依赖 | `logEvent`（`tengu_bridge_token_refreshed`） |

---

## 依赖与外部交互

### 运行时依赖
- **Node.js `crypto` 无关**：本文件只做 base64url 解码，不验证签名，不依赖 `crypto` 模块。
- **Buffer**：使用 `Buffer.from(parts[1], 'base64url')` 解码 payload。

### 回调契约
调用方注入两个回调：
- `getAccessToken(): string | undefined | Promise<string | undefined>`：获取当前 OAuth / session-ingress 令牌。
- `onRefresh(sessionId, oauthToken): void`：同步通知调用方“请使用新令牌”。调用方负责将令牌投递到具体传输层（如 WS reconnect、子进程 stdin、CCRClient 重建）。

### 遥测
- `tengu_bridge_token_refreshed`：每次成功刷新时记录。
- `bridge_token_refresh_no_oauth`：连续 `getAccessToken` 失败时记录（No PII）。

---

## 风险、边界与改进建议

### 风险
1. **JWT 不可解码时的刷新链断裂**：
   - 若传入的 token 不是可解码 JWT（如某些 OAuth access token），`schedule(token)` 会跳过并保留现有 timer。但如果这是**首次**调度且没有现有 timer，刷新链将永远不会启动，导致长会话最终 401。
   - 缓解：调用方应优先使用 `scheduleFromExpiresIn`，或在首次调度前确保 token 是可解码 JWT。

2. **兜底 30 分钟跟进过频或过疏**：
   - `FALLBACK_REFRESH_INTERVAL_MS` 是硬编码常量。若服务端 JWT TTL 变为 15 分钟，30 分钟兜底会导致第二次刷新时 token 已过期；若 TTL 为 8 小时，30 分钟则过于频繁。
   - 改进：可让 `onRefresh` 返回新 token 的 `expires_in`，调度器据此设置下一次 timer。

3. **多进程/多实例的 timer 隔离**：
   - 调度器是纯内存实现，跨进程不共享。`bridgeMain.ts` 每个会话一个调度器实例是正确的；但如果在同一进程内创建多个调度器管理同一会话，timer 会互相覆盖，调用方需自行保证单例。

4. **`getAccessToken` 抛异常阻塞**：
   - `doRefresh` 用 `try/catch` 包裹 `getAccessToken`，但异常后仍可能设置 60 秒重试。若 `getAccessToken` 因 keychain 锁定持续抛出，会进入“抛异常 → 日志 → 60 秒后再抛”的循环，直到 `MAX_REFRESH_FAILURES` 耗尽。

### 边界
- **不验证签名**：明确声明“Decode without verifying”。这是设计意图——桥接客户端信任服务端发放的 JWT，无需本地验签。
- **不处理时区**：`exp` 是 Unix 秒，与 `Date.now()` 直接比较，不受本地时区影响。
- **`scheduleFromExpiresIn` 的 30 秒地板**：即使 `expires_in` 很短（如 60 秒）且 `refreshBufferMs` 为 5 分钟，`delayMs` 会被钳位到 30 秒，避免 tight-loop。

### 改进建议
1. **暴露 `getNextRefreshAt` 只读接口**：便于调用方在 UI 或调试日志中展示“下次刷新时间”。
2. **支持 `onRefresh` 返回 `expires_in`**：让调度器在成功刷新后根据实际 TTL 设置下一次 timer，取代硬编码 30 分钟兜底。
3. **增加 `scheduleImmediate()` 公共方法**：供外部在收到 401 信号时立即触发刷新，而不必等待 timer。
4. **JWT 前缀扩展**：当前只处理 `sk-ant-si-`，若未来增加其他前缀（如 `sk-ant-si01-`），需同步修改。可考虑用正则匹配 `^sk-ant-si`。
