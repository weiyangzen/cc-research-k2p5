# types.ts 研究文档

## 场景与职责

`types.ts` 是 `src/bridge/` 目录的**类型契约中心**。该文件不包含任何运行时逻辑，仅通过 TypeScript 类型/接口定义桥接子系统各模块之间的数据结构与行为契约。其核心职责是：

1. 为桥接协议（Environments API、CCR v2 work secret、会话状态、权限事件）提供精确的类型定义。
2. 为桥接内部组件（API 客户端、会话句柄、孵化器、日志器）定义接口，实现依赖注入与模块解耦。
3. 作为跨模块共享的类型源，避免重复定义和隐式耦合。

由于该文件被大量模块导入（包括 `src/buddy/`、`src/tasks/`、`src/keybindings/` 等远缘模块），它实际上构成了桥接层与部分通用基础设施之间的**类型公共层**。

## 功能点目的

1. **协议类型定义**：定义 `WorkData`、`WorkResponse`、`WorkSecret`、`SessionDoneStatus`、`SessionActivity` 等后端 API 相关的数据结构。
2. **桥接配置类型**：`BridgeConfig` 描述桥接实例的完整静态配置（目录、机器名、Git 信息、spawn 模式、超时等）。
3. **依赖注入接口**：
   - `BridgeApiClient`：抽象化 Environments API 的全部操作（注册、轮询、确认、停止、心跳、归档、reconnect、权限响应）。
   - `SessionHandle` / `SessionSpawner` / `SessionSpawnOpts`：抽象化子进程会话生命周期。
   - `BridgeLogger`：抽象化桥接 UI 日志与状态渲染。
4. **常量定义**：`DEFAULT_SESSION_TIMEOUT_MS`（24 小时）、`BRIDGE_LOGIN_INSTRUCTION`、`BRIDGE_LOGIN_ERROR`、`REMOTE_CONTROL_DISCONNECTED_MSG` 等可复用字符串常量。

## 具体技术实现

### 关键类型详解

#### 后端协议类型

```ts
export type WorkData = {
  type: 'session' | 'healthcheck'
  id: string
}

export type WorkResponse = {
  id: string
  type: 'work'
  environment_id: string
  state: string
  data: WorkData
  secret: string // base64url-encoded JSON
  created_at: string
}
```

- `WorkResponse` 是桥接主循环轮询（`pollForWork`）的核心返回类型。`secret` 字段经 `workSecret.ts` 的 `decodeWorkSecret` 解码后得到 `WorkSecret`。

```ts
export type WorkSecret = {
  version: number
  session_ingress_token: string
  api_base_url: string
  sources: Array<{ type: string; git_info?: { ... } }>
  auth: Array<{ type: string; token: string }>
  claude_code_args?: Record<string, string> | null
  mcp_config?: unknown | null
  environment_variables?: Record<string, string> | null
  use_code_sessions?: boolean // CCR v2 选择器
}
```

- `use_code_sessions` 是服务器驱动的 CCR v2 标志，由 `prepare_work_secret()` 设置。`bridgeMain.ts` 读取该字段决定是否启用 v2 传输。

#### 会话生命周期类型

```ts
export type SessionDoneStatus = 'completed' | 'failed' | 'interrupted'

export type SessionActivity = {
  type: 'tool_start' | 'text' | 'result' | 'error'
  summary: string
  timestamp: number
}

export type SessionHandle = {
  sessionId: string
  done: Promise<SessionDoneStatus>
  kill(): void
  forceKill(): void
  activities: SessionActivity[]
  currentActivity: SessionActivity | null
  accessToken: string
  lastStderr: string[]
  writeStdin(data: string): void
  updateAccessToken(token: string): void
}
```

- `SessionHandle` 是 `sessionRunner.ts` 返回给 `bridgeMain.ts` 的句柄，封装了子进程的所有交互面。

#### API 客户端接口

```ts
export type BridgeApiClient = {
  registerBridgeEnvironment(config: BridgeConfig): Promise<{ environment_id: string; environment_secret: string }>
  pollForWork(environmentId: string, environmentSecret: string, signal?: AbortSignal, reclaimOlderThanMs?: number): Promise<WorkResponse | null>
  acknowledgeWork(...): Promise<void>
  stopWork(...): Promise<void>
  deregisterEnvironment(...): Promise<void>
  sendPermissionResponseEvent(...): Promise<void>
  archiveSession(...): Promise<void>
  reconnectSession(...): Promise<void>
  heartbeatWork(...): Promise<{ lease_extended: boolean; state: string }>
}
```

- 该接口在 `bridgeApi.ts` 中由 `createBridgeApiClient(deps)` 实现，是桥接核心与 HTTP 层的边界。

#### 桥接配置类型

```ts
export type BridgeConfig = {
  dir: string
  machineName: string
  branch: string
  gitRepoUrl: string | null
  maxSessions: number
  spawnMode: SpawnMode // 'single-session' | 'worktree' | 'same-dir'
  verbose: boolean
  sandbox: boolean
  bridgeId: string // 客户端生成的 UUID
  workerType: string // 如 'claude_code' | 'claude_code_assistant'
  environmentId: string // 客户端生成的 UUID，用于幂等注册
  reuseEnvironmentId?: string // 后端已有的 environment_id，用于重连
  apiBaseUrl: string
  sessionIngressUrl: string
  debugFile?: string
  sessionTimeoutMs?: number
}
```

- `reuseEnvironmentId` 用于 `claude remote-control --session-id` 恢复场景，必须是后端格式 ID，客户端 UUID 会被 400 拒绝。

#### 权限响应事件

```ts
export type PermissionResponseEvent = {
  type: 'control_response'
  response: {
    subtype: 'success'
    request_id: string
    response: Record<string, unknown>
  }
}
```

- 该类型用于 `bridgeApiClient.sendPermissionResponseEvent`，将用户对工具调用权限的决策转发给会话。

### 数据结构

- 纯类型文件，无运行时数据结构。
- 包含 4 个字符串常量（`DEFAULT_SESSION_TIMEOUT_MS` 为数值常量）。

### 协议与命令

- 无运行时协议实现，但类型定义与以下后端 API 协议对齐：
  - Environments API（`/v1/environments/*`）
  - Sessions API（`/v1/sessions/*`）
  - CCR v2 Code Sessions API（`/v1/code/sessions/*`）
  - SDK stream-json 控制协议（`control_request` / `control_response`）

## 关键代码路径与文件引用

| 路径 | 作用 |
|------|------|
| `src/bridge/types.ts` | 本文件：类型与常量定义 |
| `src/bridge/bridgeApi.ts` | 实现 `BridgeApiClient` 接口 |
| `src/bridge/sessionRunner.ts` | 实现 `SessionSpawner` / `SessionHandle` |
| `src/bridge/bridgeMain.ts` | 消费 `BridgeConfig`、`BridgeLogger`、`SessionHandle` 等 |
| `src/bridge/replBridge.ts` | 消费 `BridgeCoreParams`、`ReplBridgeHandle` 等（注：`ReplBridgeHandle` 定义在 `replBridge.ts` 而非本文件） |
| `src/bridge/bridgeUI.ts` | 实现 `BridgeLogger` 接口 |
| `src/bridge/workSecret.ts` | 消费 `WorkSecret` 类型 |
| `src/buddy/companion.ts` | 从本文件导入类型（远缘依赖） |
| `src/tasks/pillLabel.ts` | 从本文件导入类型（远缘依赖） |
| `src/keybindings/*` | 多个键盘绑定模块从本文件导入类型 |

## 依赖与外部交互

### 上游调用方
- 几乎所有 `src/bridge/` 下的模块。
- `src/buddy/`、`src/tasks/`、`src/keybindings/`、`src/components/mcp/`、`src/services/` 等远缘模块（通过类型导入）。

### 下游被调用方
- 无运行时依赖（纯类型文件）。

### 配置/环境变量
- 无直接依赖。

## 风险、边界与改进建议

### 风险

1. **过度广泛的导入面**：由于 `types.ts` 被大量非桥接模块导入，任何对该文件的修改（如重命名字段、调整接口签名）都可能触发大范围的编译错误。虽然 TypeScript 的类型擦除意味着不影响运行时，但构建时间和类型检查范围会扩大。
2. **类型与运行时实现漂移**：`BridgeApiClient` 等接口由 `bridgeApi.ts` 实现，但接口变更需要两端同步。目前无自动化工具保证接口与实现的一致性，依赖编译器检查。
3. **`WorkSecret` 的 `use_code_sessions` 语义分散**：该字段的含义（CCR v2 选择器）在注释中有说明，但真正的消费逻辑分散在 `bridgeMain.ts` 和 `replBridge.ts` 中，新开发者可能难以追踪。
4. **`BridgeLogger` 接口臃肿**：`BridgeLogger` 包含 20+ 个方法，涵盖了从 banner 打印到 QR 码切换、从单会话状态到多会话列表的完整 UI 面。任何新的 UI 需求都可能继续膨胀该接口，增加 `bridgeUI.ts` 的实现负担。

### 边界

- **纯类型文件**：该文件在编译后完全消失，不能放置任何运行时逻辑（当前遵守良好）。
- **`BridgeWorkerType` 非穷尽**：注释明确说明后端将该字段视为 opaque string，`BridgeWorkerType` 仅用于本代码库的 exhaustiveness check，桌面 cowork 端会发送 `"cowork"` 等不在 union 中的值。
- **`PermissionResponseEvent` 的 `response.response` 为 `Record<string, unknown>`**：这是有意为之的宽松类型，因为不同权限模式的响应体结构不同（如 `{ behavior: 'allow' }`），由调用方自行断言。

### 改进建议

1. **拆分巨型类型文件**：将 `types.ts` 按职责拆分为：
   - `bridgeProtocolTypes.ts`（WorkResponse、WorkSecret、PermissionResponseEvent）
   - `bridgeConfigTypes.ts`（BridgeConfig、SpawnMode、BridgeWorkerType）
   - `bridgeClientTypes.ts`（BridgeApiClient、SessionHandle、SessionSpawner、BridgeLogger）
   这样可以减少远缘模块的无差别导入，降低变更影响面。
2. **为 `BridgeApiClient` 增加 Zod 或运行时校验**：接口只能保证编译时安全。在 `bridgeApi.ts` 的 HTTP 响应解析中增加运行时 schema 校验（如 `zod`），可在后端 API 变更时提供更明确的运行时错误。
3. **文档化 `WorkSecret` 字段映射**：增加一个注释表格，说明 `WorkSecret` 的每个字段由后端的哪个服务/函数设置、由前端的哪个模块消费。
4. **考虑将 `BridgeLogger` 事件化**：将 `BridgeLogger` 从方法接口改为事件总线或 reducer 模式（如 `BridgeUIEvent` discriminated union），减少接口方法数量，提升可扩展性。
5. **统一常量命名空间**：当前常量（`DEFAULT_SESSION_TIMEOUT_MS`、`BRIDGE_LOGIN_INSTRUCTION` 等）与类型混在同一文件。若拆分文件，建议将常量放入对应的配置或错误模块中。
