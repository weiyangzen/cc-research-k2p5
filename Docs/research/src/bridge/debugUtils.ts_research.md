# debugUtils.ts 研究文档

## 场景与职责

`debugUtils.ts` 是 Remote Control 桥接层的**调试与错误处理工具箱**。集中了敏感信息脱敏、调试日志截断、HTTP 错误描述提取、API 错误详情解析以及桥接跳过事件的统一记录。被 `replBridge.ts`、`bridgeMain.ts`、`createSession.ts`、`codeSessionApi.ts`、`remoteBridgeCore.ts`、`initReplBridge.ts`、`bridgeApi.ts`、`sessionRunner.ts` 共享，避免各调用方重复编写样板代码，同时确保敏感信息处理的一致性。

## 功能点目的

1. **敏感信息脱敏（`redactSecrets`）**：扫描字符串中的敏感字段，将其值替换为 `[REDACTED]` 或截断显示（前 8 位 + 后 4 位）。
2. **调试日志截断（`debugTruncate`、`debugBody`）**：将长字符串或 JSON 序列化值截断到 2000 字符以内。
3. **Axios 错误描述（`describeAxiosError`）**：从 axios 错误对象中提取更详细的错误信息，包括服务器响应体中的 `message` 或 `error.message`。
4. **HTTP 状态码提取（`extractHttpStatus`）**：从 axios 错误中提取 HTTP 状态码，用于区分网络错误和 API 错误。
5. **API 错误详情提取（`extractErrorDetail`）**：从任意 API 响应体中提取人类可读的错误消息。
6. **桥接跳过日志（`logBridgeSkip`）**：统一记录桥接初始化被跳过的事件，同时发送 `tengu_bridge_repl_skipped` 分析事件。

## 具体技术实现

### 敏感信息脱敏（L11-34）

```typescript
const SECRET_FIELD_NAMES = [
  'session_ingress_token', 'environment_secret', 'access_token', 'secret', 'token',
]
const SECRET_PATTERN = new RegExp(
  `"(${SECRET_FIELD_NAMES.join('|')})"\\s*:\\s*"([^"]*)"`, 'g'
)
const REDACT_MIN_LENGTH = 16
```

- 正则匹配 JSON 字符串中的 `"field_name": "value"` 模式，仅匹配双引号包裹的值。
- 长度小于 16 的值完全替换为 `[REDACTED]`；更长的值保留前 8 位和后 4 位，便于排查时识别令牌前缀。

### 调试日志截断（L37-53）

- `debugTruncate`：将换行符转义为 `\n`，便于单行日志输出。
- `debugBody`：对象先 `jsonStringify`，再 `redactSecrets`，最后截断。确保敏感信息在截断前被处理。

### Axios 错误描述（L60-82）

优先检查 `response.data.message`，然后检查 `response.data.error.message`。使用多层类型守卫，避免对非 axios 错误进行不安全属性访问。

### HTTP 状态码提取（L88-100）

返回 `number | undefined`。`undefined` 表示非 HTTP 错误（网络断开、DNS 失败、超时）。

### API 错误详情提取（L106-121）

与 `describeAxiosError` 逻辑类似，但直接作用于响应体数据。被 `createSession.ts`、`codeSessionApi.ts`、`bridgeApi.ts` 用于从 4xx 响应体提取错误详情。

### 桥接跳过日志（L128-141）

集中了 `tengu_bridge_repl_skipped` 分析事件的名称和 `AnalyticsMetadata` 类型转换。`AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` 标记表示该字符串已确认不包含代码或文件路径。

## 关键代码路径与文件引用

- **本文件**：`src/bridge/debugUtils.ts`（141 行）
- **调用方**：`src/bridge/replBridge.ts`（`debugTruncate`、`describeAxiosError`）、`src/bridge/bridgeMain.ts`（`describeAxiosError`）、`src/bridge/createSession.ts`（`extractErrorDetail`）、`src/bridge/codeSessionApi.ts`（`extractErrorDetail`）、`src/bridge/remoteBridgeCore.ts`（`logBridgeSkip`）、`src/bridge/initReplBridge.ts`（`logBridgeSkip`）、`src/bridge/bridgeApi.ts`（`debugBody`、`extractErrorDetail`）、`src/bridge/sessionRunner.ts`（`debugTruncate`）
- **依赖工具**：`src/services/analytics/index.js`（`logEvent`、`AnalyticsMetadata`）、`src/utils/debug.js`（`logForDebugging`）、`src/utils/errors.js`（`errorMessage`）、`src/utils/slowOperations.js`（`jsonStringify`）

## 依赖与外部交互

- **纯工具模块**：无网络/文件系统依赖。
- **分析系统**：`logBridgeSkip` 调用 `logEvent`。
- **调试日志系统**：`logForDebugging` 写入调试日志文件。

## 风险、边界与改进建议

1. **`redactSecrets` 的正则边界**：仅匹配 `"field": "value"` 格式，不匹配数字/布尔值、单引号 JSON、跨行值。`SECRET_FIELD_NAMES` 中的 `'secret'` 和 `'token'` 是通用词，可能误匹配非敏感字段（如 `"token_count": "42"` 不会匹配，但 `"token": "abc"` 会）。
2. **`debugBody` 的序列化成本**：对于超大对象（如含大量 base64 图片的响应体），`jsonStringify` 可能消耗大量内存和 CPU。截断发生在序列化之后。
3. **`describeAxiosError` 与 `extractErrorDetail` 的代码重复**：两者都检查 `data.message` 和 `data.error.message`，逻辑几乎相同。`describeAxiosError` 可复用 `extractErrorDetail(response.data)` 消除重复。
4. **`logBridgeSkip` 的类型断言**：`reason as AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` 是不安全的类型断言。若调用方传入含 PII 的字符串，分析系统可能错误标记为安全。
5. **改进建议**：增强 `redactSecrets` 支持跨行匹配；在 `debugBody` 中对已知大字段类型（如 base64 数据 URL）在序列化前预处理截断；重构 `describeAxiosError` 复用 `extractErrorDetail`；为 `logBridgeSkip` 增加运行时校验（如正则白名单），确保 `reason` 来自预定义枚举值。
