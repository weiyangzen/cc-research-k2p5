# bridgeApi.ts 研究文档

## 场景与职责

`bridgeApi.ts` 是 Claude Code CLI 中 Remote Control（远程控制）功能的核心 API 客户端模块。它负责与 Claude Code Remote (CCR) 后端服务进行所有 HTTP API 通信，包括环境注册、工作轮询、会话管理、心跳维持等关键操作。

该模块位于 Bridge 架构的传输层，为上层 `replBridge.ts` 和 `bridgeMain.ts` 提供类型安全、可测试的 API 客户端抽象。

## 功能点目的

### 1. Bridge API 客户端工厂 (`createBridgeApiClient`)
创建配置好的 API 客户端实例，支持：
- OAuth 认证（Bearer Token）
- 可信设备令牌（Trusted Device Token）注入
- 调试日志回调
- 401 自动刷新重试机制

### 2. 环境生命周期管理
- **注册环境** (`registerBridgeEnvironment`): 向 CCR 后端注册当前机器环境，获取 environment_id 和 environment_secret
- **注销环境** (`deregisterEnvironment`): 优雅关闭时清理后端环境状态
- **重连会话** (`reconnectSession`): 在环境丢失后尝试恢复会话

### 3. 工作轮询机制 (`pollForWork`)
- 长轮询获取待处理的工作项（session/healthcheck）
- 支持 AbortSignal 取消
- 支持 reclaim_older_than_ms 参数处理超时工作项重认领
- 空响应抑制日志（每 100 次空轮询记录一次）

### 4. 工作项管理
- **确认工作** (`acknowledgeWork`): ACK 工作项获取
- **停止工作** (`stopWork`): 强制或优雅停止工作项
- **心跳维持** (`heartbeatWork`): 延长工作项租约，防止过期

### 5. 会话管理
- **归档会话** (`archiveSession`): 会话完成后标记为已归档（409 视为幂等成功）
- **发送权限响应** (`sendPermissionResponseEvent`): 向会话发送权限决策事件

### 6. 错误处理与分类
- **`BridgeFatalError`**: 不可恢复的错误（401/403/404/410），携带 status 和 errorType
- **`isExpiredErrorType`**: 检测会话/环境过期错误
- **`isSuppressible403`**: 识别可抑制的 403 错误（权限检查失败但不影响核心功能）

## 具体技术实现

### 关键数据结构

```typescript
// 依赖注入配置
interface BridgeApiDeps {
  baseUrl: string
  getAccessToken: () => string | undefined
  runnerVersion: string
  onDebug?: (msg: string) => void
  onAuth401?: (staleAccessToken: string) => Promise<boolean>
  getTrustedDeviceToken?: () => string | undefined
}

// API 客户端接口（定义于 types.ts）
interface BridgeApiClient {
  registerBridgeEnvironment(config: BridgeConfig): Promise<{ environment_id, environment_secret }>
  pollForWork(environmentId, environmentSecret, signal?, reclaimOlderThanMs?): Promise<WorkResponse | null>
  acknowledgeWork(environmentId, workId, sessionToken): Promise<void>
  stopWork(environmentId, workId, force): Promise<void>
  deregisterEnvironment(environmentId): Promise<void>
  archiveSession(sessionId): Promise<void>
  reconnectSession(environmentId, sessionId): Promise<void>
  heartbeatWork(environmentId, workId, sessionToken): Promise<{ lease_extended, state }>
  sendPermissionResponseEvent(sessionId, event, sessionToken): Promise<void>
}
```

### 关键流程

#### OAuth 重试机制 (`withOAuthRetry`)
```
1. 获取当前 access token
2. 执行 API 请求
3. 如果响应非 401 → 直接返回
4. 如果 401 且有 onAuth401 处理器 → 尝试刷新 token
5. 刷新成功 → 用新 token 重试一次
6. 刷新失败或重试仍 401 → 返回 401 响应，由 handleErrorStatus 抛出 BridgeFatalError
```

#### 请求头构造 (`getHeaders`)
```typescript
{
  Authorization: `Bearer ${accessToken}`,
  'Content-Type': 'application/json',
  'anthropic-version': '2023-06-01',
  'anthropic-beta': 'environments-2025-11-01',  // BETA_HEADER
  'x-environment-runner-version': deps.runnerVersion,
  'X-Trusted-Device-Token': deviceToken,  // 可选，用于 ELEVATED 安全级别
}
```

#### ID 安全校验 (`validateBridgeId`)
使用正则 `/^[a-zA-Z0-9_-]+$/` 验证服务器提供的 ID，防止路径遍历攻击（如 `../../admin`）。

### 错误处理映射

| HTTP 状态 | 处理逻辑 |
|-----------|----------|
| 200/204 | 成功，直接返回 |
| 401 | BridgeFatalError，提示重新登录 |
| 403 | BridgeFatalError，检查是否过期错误或权限不足 |
| 404 | BridgeFatalError，远程控制可能不可用 |
| 410 | BridgeFatalError，环境已过期 |
| 429 | 普通 Error，提示轮询过于频繁 |
| 其他 | 普通 Error，携带状态码和详情 |

## 关键代码路径与文件引用

### 核心实现
- `/home/sansha/Github/claude-code-instructkr/src/bridge/bridgeApi.ts` (539 行)

### 类型定义
- `/home/sansha/Github/claude-code-instructkr/src/bridge/types.ts` - BridgeApiClient 接口、WorkResponse、BridgeConfig 等

### 依赖工具
- `/home/sansha/Github/claude-code-instructkr/src/bridge/debugUtils.ts` - `debugBody`, `extractErrorDetail`

### 调用方
- `/home/sansha/Github/claude-code-instructkr/src/bridge/replBridge.ts` - REPL 模式桥接核心，调用 `createBridgeApiClient`, `BridgeFatalError`, `isExpiredErrorType`, `isSuppressible403`, `validateBridgeId`
- `/home/sansha/Github/claude-code-instructkr/src/bridge/bridgeMain.ts` - `claude remote-control` 命令实现，调用相同 API
- `/home/sansha/Github/claude-code-instructkr/src/bridge/bridgeDebug.ts` - 故障注入包装器，使用 BridgeApiClient 类型

### 被调用方（依赖）
- `axios` - HTTP 客户端
- `./debugUtils.js` - 调试日志工具
- `./types.js` - 类型定义

## 依赖与外部交互

### 外部依赖
| 依赖 | 用途 |
|------|------|
| `axios` | HTTP 请求库，用于所有 API 调用 |
| `../utils/auth.js` | 通过 `onAuth401` 回调间接依赖，用于 token 刷新 |
| `./trustedDevice.js` | 通过 `getTrustedDeviceToken` 回调获取可信设备令牌 |

### 后端 API 端点
| 方法 | 端点 | 用途 |
|------|------|------|
| POST | `/v1/environments/bridge` | 注册环境 |
| GET | `/v1/environments/{id}/work/poll` | 轮询工作 |
| POST | `/v1/environments/{id}/work/{workId}/ack` | 确认工作 |
| POST | `/v1/environments/{id}/work/{workId}/stop` | 停止工作 |
| POST | `/v1/environments/{id}/work/{workId}/heartbeat` | 心跳维持 |
| DELETE | `/v1/environments/bridge/{id}` | 注销环境 |
| POST | `/v1/sessions/{id}/archive` | 归档会话 |
| POST | `/v1/environments/{id}/bridge/reconnect` | 重连会话 |
| POST | `/v1/sessions/{id}/events` | 发送权限响应事件 |

### 配置来源
- `baseUrl`: 来自 `bridgeConfig.ts` 的 `getBridgeBaseUrl()`
- `accessToken`: 来自 `bridgeConfig.ts` 的 `getBridgeAccessToken()` 或 OAuth 刷新
- `runnerVersion`: 编译时宏 `MACRO.VERSION`

## 风险、边界与改进建议

### 已知风险

1. **循环依赖风险**
   - `onAuth401` 回调通过依赖注入避免直接导入 `auth.ts`，否则会形成 `auth.ts → config.ts → file.ts → permissions/filesystem.ts → sessionStorage.ts → commands.ts` 的 1300+ 模块循环

2. **Token 刷新竞态**
   - `withOAuthRetry` 只重试一次，如果刷新后仍 401，会抛出致命错误。在高并发场景下可能出现 token 被多次刷新导致部分请求失败

3. **ID 注入风险**
   - 虽然使用 `validateBridgeId` 校验，但如果后端返回的 ID 包含 Unicode 变体字符（如 homoglyph 攻击），正则可能无法完全防护

4. **超时配置**
   - 注册超时 15s，其他操作 10s。在网络不稳定环境下可能过于严格

### 边界情况

1. **401 处理差异**
   - Daemon 调用者（使用 env-var token）不传入 `onAuth401`，401 直接转为 BridgeFatalError
   - REPL 调用者传入 `handleOAuth401Error`，支持自动刷新重试

2. **409 归档幂等**
   - `archiveSession` 将 409 视为成功（已归档），其他 API 不处理 409

3. **空轮询日志抑制**
   - 每 100 次连续空轮询才记录一次，避免日志爆炸

### 改进建议

1. **增强重试机制**
   ```typescript
   // 建议：指数退避重试，而非单次重试
   const MAX_RETRIES = 3
   const RETRY_DELAY_MS = 1000
   ```

2. **统一超时配置**
   - 将硬编码的 10s/15s 超时提取为可配置参数，支持环境变量覆盖

3. **更严格的 ID 校验**
   - 考虑使用 UUID 格式校验替代简单的字符白名单

4. **遥测增强**
   - 在 `withOAuthRetry` 中添加刷新成功/失败的指标上报

5. **错误分类细化**
   - 当前 `isSuppressible403` 基于字符串匹配，建议后端返回结构化错误码

### 测试要点
- 401 刷新成功后的重试路径
- 401 刷新失败后的错误抛出
- 网络超时后的行为
- `validateBridgeId` 对各种恶意输入的防护
- 409 归档幂等行为
