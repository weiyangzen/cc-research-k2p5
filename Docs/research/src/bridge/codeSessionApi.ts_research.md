# codeSessionApi.ts 研究文档

## 场景与职责

`codeSessionApi.ts` 是 CCR（Claude Code Remote）v2 **代码会话 API 的薄 HTTP 封装层**。它提供了两个核心能力：创建代码会话（`createCodeSession`）和获取远程工作凭证（`fetchRemoteCredentials`）。该模块被刻意从 `remoteBridgeCore.ts` 中剥离出来，以便 SDK 的 `/bridge` 子路径能够导出这两个函数，而不必打包沉重的 CLI 依赖树（如分析系统、传输层、React 组件、终端 UI 等）。模块设计遵循**显式依赖注入**原则：调用方必须提供 `accessToken`、`baseUrl` 和 `timeoutMs`，不读取任何隐式全局配置或环境变量。

## 功能点目的

1. **`createCodeSession`**：通过 `POST /v1/code/sessions` 创建一个桥接会话，返回 `cse_*` 格式的会话 ID。支持可选的 `tags` 参数。
2. **`fetchRemoteCredentials`**：通过 `POST /v1/code/sessions/{sessionId}/bridge` 获取远程工作凭证（JWT、API base URL、过期时间、worker epoch）。这是 CCR v2 工作节点注册的关键步骤。
3. **OAuth 请求头构造（`oauthHeaders`）**：统一构造 Bearer token、`Content-Type` 和 `anthropic-version` 请求头。
4. **错误详情提取**：使用 `extractErrorDetail`（来自 `debugUtils.ts`）从非 2xx 响应中提取人类可读的错误信息。

## 具体技术实现

### createCodeSession（L26-80）

```typescript
export async function createCodeSession(
  baseUrl: string,
  accessToken: string,
  title: string,
  timeoutMs: number,
  tags?: string[],
): Promise<string | null>
```

- **端点**：`POST ${baseUrl}/v1/code/sessions`
- **请求体**：`{ title, bridge: {}, ...(tags?.length ? { tags } : {}) }`
  - `bridge: {}` 是关键字段：它是后端 oneof runner 的判别信号。省略该字段或发送 `environment_id: ""` 会导致 400 错误（`BridgeRunner is an empty message today; it's a placeholder for future bridge-specific options`）。
- **axios 配置**：
  - `headers`: `oauthHeaders(accessToken)`
  - `timeout`: `timeoutMs`
  - `validateStatus: s => s < 500`：5xx 错误会抛出异常进入 catch；2xx/3xx/4xx 返回正常响应对象。
- **响应校验**：
  - 仅接受 `200` 或 `201`。
  - 深度检查响应体：必须包含 `data.session.id`，且为字符串，且以 `cse_` 开头。
  - 任何失败都返回 `null`，并记录 debug 日志。

### fetchRemoteCredentials（L93-168）

```typescript
export async function fetchRemoteCredentials(
  sessionId: string,
  baseUrl: string,
  accessToken: string,
  timeoutMs: number,
  trustedDeviceToken?: string,
): Promise<RemoteCredentials | null>
```

- **端点**：`POST ${baseUrl}/v1/code/sessions/${sessionId}/bridge`
- **请求头**：
  - 基础 OAuth 头（Bearer token、`Content-Type`、`anthropic-version`）
  - 可选的 `X-Trusted-Device-Token`：用于受信任设备认证（当 `trustedDeviceToken` 参数提供时注入）
- **请求体**：空对象 `{}`
- **响应校验**：
  - 仅接受 `200`。
  - 检查 `worker_jwt`（string）、`expires_in`（number）、`api_base_url`（string）、`worker_epoch`（number | string）。
  - **ProtoJSON int64 处理**：`worker_epoch` 可能以字符串形式返回（避免 JS number 精度丢失），也可能以 number 形式返回（取决于后端编码器设置）。代码显式处理这两种情况（L150-161）：
    ```typescript
    const rawEpoch = data.worker_epoch
    const epoch = typeof rawEpoch === 'string' ? Number(rawEpoch) : rawEpoch
    if (typeof epoch !== 'number' || !Number.isFinite(epoch) || !Number.isSafeInteger(epoch)) {
      return null
    }
    ```
- **返回值**：`{ worker_jwt, api_base_url, expires_in, worker_epoch }`

### 错误处理策略

- 所有网络错误（DNS 失败、连接超时、TLS 错误）和 5xx 错误都被捕获，记录 debug 日志，返回 `null`。
- 4xx 错误（如 400、401、403、404）返回 `null` 并附带从响应体提取的 `detail` 信息。
- **无重试机制**：两个函数都是单次请求，失败即返回 `null`。在 `remoteBridgeCore.ts` 中，调用方通过 `withRetry` 包装这些调用，但 `codeSessionApi.ts` 本身不提供重试。

## 关键代码路径与文件引用

- **本文件**：`src/bridge/codeSessionApi.ts`（168 行）
- **调用方**：
  - `src/bridge/remoteBridgeCore.ts`：CLI 侧的主要调用方，通过 `withRetry` 包装 `createCodeSession` 和 `fetchRemoteCredentials`
  - SDK `/bridge` 子路径：直接导出 `createCodeSession` 和 `fetchRemoteCredentials`，供外部 SDK 用户使用
- **依赖工具**：
  - `src/utils/debug.js`（`logForDebugging`）
  - `src/utils/errors.js`（`errorMessage`）
  - `src/utils/slowOperations.js`（`jsonStringify`）
  - `src/bridge/debugUtils.js`（`extractErrorDetail`）
  - `axios`（HTTP 客户端）

## 依赖与外部交互

- **CCR v2 API**：直接调用 `/v1/code/sessions` 和 `/v1/code/sessions/{id}/bridge`。
- **OAuth 认证**：调用方提供 `accessToken`，模块不直接读取 keychain 或环境变量。
- **Trusted Device Token**：可选的 `X-Trusted-Device-Token` 请求头，由 `trustedDevice.ts` 模块提供令牌值，通过参数传入。
- **无 CLI 依赖**：刻意避免导入任何 CLI 专属模块（如 `bridgeMain.ts`、`bridgeUI.ts`、React 组件），以保持 SDK 包体积最小化。

## 风险、边界与改进建议

1. **`bridge: {}` 的魔法常量**：`createCodeSession` 请求体中的 `bridge: {}` 是一个没有文档化的后端协议细节。如果后端 oneof 结构发生变化（如要求 `bridge` 内包含特定字段），此处的硬编码空对象可能导致 400 错误。当前代码没有版本协商机制。
2. **无重试机制**：两个函数都是单次请求，失败即返回 `null`。在 `remoteBridgeCore.ts` 中，调用方通过 `withRetry` 包装这些调用，但如果其他调用方（如 SDK 用户或未来的新模块）忘记包装重试，可能在瞬时网络抖动时过早失败。
3. **`worker_epoch` 的精度边界**：虽然代码处理了字符串形式的 `worker_epoch`，但如果后端返回的字符串值超过 `Number.MAX_SAFE_INTEGER`（约 9e15），`Number(rawEpoch)` 会丢失精度。当前校验使用 `Number.isSafeInteger(epoch)`，在这种情况下会返回 `null`，这是安全的降级，但可能导致会话创建失败。
4. **超时参数的完全委托**：`timeoutMs` 完全由调用方控制。如果调用方传入不合理的值（如 0 或极大值），模块不做任何边界检查，直接传递给 axios。
5. **`validateStatus: s => s < 500` 的副作用**：这个配置意味着 4xx 响应不会抛出异常，而是作为正常响应返回。调用方必须显式检查 `response.status`。如果忘记检查，可能将 404/403 响应的数据误当作成功结果处理。虽然当前代码确实做了状态码检查，但这种模式增加了调用方的认知负担。
6. **改进建议**：
   - 考虑将 `bridge: {}` 提取为一个命名常量并添加注释，明确其协议含义。
   - 考虑在模块内部提供可选的重试包装函数（如 `createCodeSessionWithRetry`），或至少在使用文档中明确提示调用方需要自行处理重试。
   - 对于 `worker_epoch`，如果未来后端确实可能返回超大 int64，考虑将其保留为字符串类型并在下游使用 `BigInt` 处理。
   - 增加 `timeoutMs` 的 sanity check（如 `Math.max(1000, timeoutMs)`），防止调用方传入无效值。
