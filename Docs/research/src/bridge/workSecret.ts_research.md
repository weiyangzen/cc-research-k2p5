# workSecret.ts 研究文档

## 场景与职责

`workSecret.ts` 是 Remote Control 桥接模式中的**工作密钥解析与 URL 构建工具模块**。在 Environments API 的轮询模型中，服务器向桥接客户端分派工作项时，会附带一个 base64url 编码的 `secret` 字段（即 work secret）。本模块负责：

1. **解码并校验 work secret**：验证版本号、必要字段（`session_ingress_token`、`api_base_url`），将其从 base64url 字符串反序列化为结构化对象。
2. **构建 SDK URL**：根据 API base URL 和 session ID 生成 WebSocket（v1）或 HTTP（v2）SDK 接入地址。
3. **会话 ID 模糊匹配**：`sameSessionId()` 函数忽略标签前缀（`cse_` / `session_`），仅比较 UUID 主体，解决 CCR v2 兼容层中不同层级返回不同标签的问题。
4. **CCR v2 worker 注册**：`registerWorker()` 向 `POST /v1/code/sessions/{id}/worker/register` 注册当前桥接实例，获取 `worker_epoch`。

该模块是桥接核心（`replBridge.ts`、`bridgeMain.ts`、`remoteBridgeCore.ts`）与网络传输层之间的**协议适配与数据准备层**。

## 功能点目的

1. **`decodeWorkSecret(secret)`**：将 base64url JSON 解码为 `WorkSecret` 对象，校验 `version === 1` 及必需字段。
2. **`buildSdkUrl(apiBaseUrl, sessionId)`**：为 v1 传输层构建 `ws(s)://host/v1|v2/session_ingress/ws/{sessionId}` URL。本地开发用 `ws://` + `/v2/`（直连 session-ingress），生产用 `wss://` + `/v1/`（经 Envoy 重写）。
3. **`sameSessionId(a, b)`**：比较两个 session ID 是否指向同一底层 UUID，忽略 `cse_` / `session_` / `staging` 等前缀差异。
4. **`buildCCRv2SdkUrl(apiBaseUrl, sessionId)`**：为 v2 传输层构建 `https://host/v1/code/sessions/{sessionId}` HTTP 基础 URL。子进程会从此 URL 派生 SSE 流和 worker 端点。
5. **`registerWorker(sessionUrl, accessToken)`**：执行 CCR v2 worker 注册，返回 `worker_epoch`（int64，可能以 string 序列化）。

## 具体技术实现

### 关键流程

#### Work Secret 解码

```ts
export function decodeWorkSecret(secret: string): WorkSecret {
  const json = Buffer.from(secret, 'base64url').toString('utf-8')
  const parsed: unknown = jsonParse(json)
  if (!parsed || typeof parsed !== 'object' || !('version' in parsed) || parsed.version !== 1) {
    throw new Error(`Unsupported work secret version: ...`)
  }
  // 进一步校验 session_ingress_token 和 api_base_url 的类型与存在性
  return parsed as WorkSecret
}
```

- 使用 Node.js `Buffer.from(secret, 'base64url')` 进行解码。
- 校验逻辑是防御性的：版本不匹配、缺少 token、缺少 URL 均抛出明确错误。

#### v1 SDK URL 构建

```ts
export function buildSdkUrl(apiBaseUrl: string, sessionId: string): string {
  const isLocalhost = apiBaseUrl.includes('localhost') || apiBaseUrl.includes('127.0.0.1')
  const protocol = isLocalhost ? 'ws' : 'wss'
  const version = isLocalhost ? 'v2' : 'v1'
  const host = apiBaseUrl.replace(/^https?:\/\//, '').replace(/\/+$/, '')
  return `${protocol}://${host}/${version}/session_ingress/ws/${sessionId}`
}
```

- **localhost 特殊处理**：使用 `ws://` 和 `/v2/` 路径，绕过 Envoy 重写，直接连接本地 session-ingress 服务。
- **生产环境**：使用 `wss://` 和 `/v1/` 路径，由 Envoy 将 `/v1/` 重写为 `/v2/`。

#### 会话 ID 模糊匹配

```ts
export function sameSessionId(a: string, b: string): boolean {
  if (a === b) return true
  const aBody = a.slice(a.lastIndexOf('_') + 1)
  const bBody = b.slice(b.lastIndexOf('_') + 1)
  return aBody.length >= 4 && aBody === bBody
}
```

- 按最后一个下划线分割，获取 UUID 主体。
- `aBody.length >= 4` 的 guard 防止极短后缀的误匹配（如单字符残留）。
- 已在 `replBridge.ts:1120` 的“foreign session rejection”逻辑中使用，确保 `cse_*` 和 `session_*` 不会被误判为 foreign。

#### CCR v2 Worker 注册

```ts
export async function registerWorker(sessionUrl: string, accessToken: string): Promise<number> {
  const response = await axios.post(
    `${sessionUrl}/worker/register`,
    {},
    {
      headers: {
        Authorization: `Bearer ${accessToken}`,
        'Content-Type': 'application/json',
        'anthropic-version': '2023-06-01',
      },
      timeout: 10_000,
    },
  )
  const raw = response.data?.worker_epoch
  const epoch = typeof raw === 'string' ? Number(raw) : raw
  if (typeof epoch !== 'number' || !Number.isFinite(epoch) || !Number.isSafeInteger(epoch)) {
    throw new Error(`registerWorker: invalid worker_epoch in response: ...`)
  }
  return epoch
}
```

- **protojson int64 兼容性**：Go 后端可能将 `int64` 序列化为 string（避免 JS 精度丢失），因此需要对 `raw` 进行 `typeof` 分支处理。
- **超时 10 秒**：防止注册请求挂起阻塞整个桥接初始化。

### 数据结构

- `WorkSecret`：定义在 `src/bridge/types.ts`，本模块消费该类型。
- 无模块级状态，纯函数集合。

### 协议与命令

- **Work Secret 编码**：base64url(JSON)，版本号 `1`。
- **v1 接入协议**：WebSocket `ws(s)://host/v1|v2/session_ingress/ws/{sessionId}`。
- **v2 接入协议**：
  - 基础 URL：`https://host/v1/code/sessions/{sessionId}`
  - 注册：`POST {base}/worker/register`
  - SSE 流：`GET {base}/worker/events/stream`
  - 事件写入：`POST {base}/worker/events`
  - 状态更新：`PUT {base}/worker`
  - 投递报告：`POST {base}/worker/events/delivery`

## 关键代码路径与文件引用

| 路径 | 作用 |
|------|------|
| `src/bridge/workSecret.ts` | 本文件：work secret 解码、URL 构建、ID 匹配、worker 注册 |
| `src/bridge/replBridge.ts:30` | `import { decodeWorkSecret, buildSdkUrl, buildCCRv2SdkUrl, sameSessionId }` |
| `src/bridge/bridgeMain.ts:57` | `import { buildCCRv2SdkUrl, buildSdkUrl, decodeWorkSecret, registerWorker, sameSessionId }` |
| `src/bridge/remoteBridgeCore.ts:37` | `import { buildCCRv2SdkUrl }` — env-less 路径仅需 v2 URL |
| `src/bridge/replBridgeTransport.ts:9` | `import { registerWorker }` — v2 transport 初始化时注册 worker |
| `src/bridge/types.ts` | `WorkSecret` 类型定义 |
| `src/bridge/sessionIdCompat.ts:4-6` | 注释说明 `sessionIdCompat.ts` 从 `workSecret.ts` 独立出来的 bundle 原因 |

## 依赖与外部交互

### 上游调用方
- `replBridge.ts`：解码 work secret、构建 v1/v2 URL、比较 session ID。
- `bridgeMain.ts`：同上， additionally 调用 `registerWorker`。
- `remoteBridgeCore.ts`：构建 v2 SDK URL。
- `replBridgeTransport.ts`：调用 `registerWorker` 获取 worker epoch。

### 下游被调用方
- `axios`：`registerWorker` 中使用。
- `jsonParse`（`src/utils/slowOperations.js`）：解码 work secret 时使用。
- Node.js `Buffer`：base64url 解码。

### 配置/环境变量
- 无直接环境变量读取。
- `buildSdkUrl` 通过 `apiBaseUrl` 内容推断 localhost（`includes('localhost') || includes('127.0.0.1')`）。

## 风险、边界与改进建议

### 风险

1. **`buildSdkUrl` 的 localhost 检测过于宽松**：使用字符串 `includes('localhost')` 和 `includes('127.0.0.1')` 进行判断。若生产环境的域名中包含子串 `localhost`（如 `localhost-proxy.anthropic.com`），会被误判为本地环境，导致生成错误的 `ws://` URL。更严谨的做法是解析 URL 后比较 hostname。
2. **`sameSessionId` 对无下划线 ID 的处理**：若两个 ID 均不含下划线（如裸 UUID），`lastIndexOf('_')` 返回 `-1`，`slice(0)` 返回原字符串。由于函数开头已检查 `a === b`，此时会正确返回 `false`（若不同）或已在开头返回 `true`（若相同）。逻辑正确，但可读性稍差。
3. **`registerWorker` 无重试机制**：网络抖动或 5xx 导致的注册失败会直接抛出错误，由调用方（`replBridgeTransport.ts`）捕获后关闭 transport。对于长会话桥接，一次注册失败可能导致整个会话中断，建议增加有限重试。
4. **`decodeWorkSecret` 的 `jsonParse` 异常**：若 base64url 解码成功但 JSON 解析失败，`jsonParse` 会抛出异常。当前未在函数内部捕获，异常会冒泡到 `bridgeMain.ts` 的 work 处理逻辑，导致该 work item 被丢弃。由于这是服务器下发的数据，通常不应损坏，但缺乏 graceful degradation。

### 边界

- **版本锁定**：`decodeWorkSecret` 严格校验 `version === 1`。若服务器未来发布 version 2，所有旧客户端将直接抛出异常。这是有意为之的显式失败，防止静默兼容性问题。
- **`registerWorker` 仅用于 v2**：v1 路径不使用此函数，v1 的 worker 概念由 Environments API 的 `acknowledgeWork` 隐式表达。
- **无缓存**：`buildSdkUrl` 和 `buildCCRv2SdkUrl` 是纯函数，无 URL 缓存。调用频繁但计算量极小，无需优化。

### 改进建议

1. **使用 URL 解析替代字符串检测 localhost**：
   ```ts
   const url = new URL(apiBaseUrl)
   const isLocalhost = url.hostname === 'localhost' || url.hostname === '127.0.0.1'
   ```
   避免子串匹配导致的误判。
2. **为 `registerWorker` 增加指数退避重试**：对 `ECONNRESET`、`ETIMEDOUT`、5xx 等可重试错误增加 2-3 次重试，提升弱网环境下的初始化成功率。
3. **增加 `decodeWorkSecret` 的容错日志**：在抛出异常前记录 `secret` 的前 N 字符（注意不记录完整 secret 以防 PII 泄漏）和解析错误原因，便于后端排查 work secret 生成问题。
4. **提取 URL 路径常量为配置**：`/v1/code/sessions/`、`/worker/register`、`/worker/events/stream` 等路径硬编码在多个文件中（`workSecret.ts`、`replBridgeTransport.ts`、`ccrClient.ts`、`SSETransport.ts`）。可提取到 `src/bridge/ccrPaths.ts` 中统一维护。
5. **补充 `sameSessionId` 的单元测试**：该函数是 CCR v2 兼容性的关键，建议覆盖以下场景：
   - 完全相同的 ID
   - `cse_*` vs `session_*`
   - `cse_staging_*` vs `session_staging_*`
   - 不同 UUID
   - 无下划线的裸 UUID
   - 极短后缀（< 4 字符）
