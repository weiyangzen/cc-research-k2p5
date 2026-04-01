# 研究文档：src/bridge/bridgeMain.ts

> 研究范围：代码、脚本、配置、测试及必要实现上下文。未将 README / docs / Docs / markdown 作为研究目标。
> 执行器：kimi | 模型：k2p5

---

## 1. 场景与职责

`src/bridge/bridgeMain.ts` 是 **Claude Code Remote Control（CCR）独立桥接服务器** 的主控文件，对应用户命令 `claude remote-control`（以及别名 `claude rc`）。它的核心职责是：

1. **将本地工作目录暴露为可被 claude.ai/code 远程连接的“环境”**：通过向 Anthropic 后端注册 Environment，获取 `environment_id` 与 `environment_secret`，随后进入长轮询（long-poll）等待服务端分派工作（work）。
2. **按需派生本地子进程会话**：当服务端有新的 session 工作项时，桥接器会 `spawn` 一个新的 Claude CLI 子进程（`--print --sdk-url ...`），该子进程通过 Session Ingress WebSocket（v1）或 CCR v2 SSE（v2）与远端用户交互。
3. **多会话并发与生命周期管理**：支持 `single-session`（单会话，结束后桥接退出）、`same-dir`（多会话共享当前目录）、`worktree`（多会话各自隔离 git worktree）三种模式。最大并发默认 32 会话，受 GrowthBook gate `tengu_ccr_bridge_multi_session` 控制。
4. **无头模式（Headless）入口**：为 `remoteControl` daemon worker 提供 `runBridgeHeadless()`，去除所有 TUI / readline / stdin 热键交互，仅保留核心轮询与派生逻辑。
5. **会话恢复（Resume）**：通过 `--session-id <id>` 或 `--continue`（读取 `bridge-pointer.json`）恢复之前的会话，支持跨 worktree 查找指针。

文件规模约 115KB、近 3000 行，是 `src/bridge/` 目录下体量最大的模块，直接决定了 CCR 独立桥接的稳定性与可观测性。

---

## 2. 功能点目的

| 功能点 | 目的 | 关键行号 |
|--------|------|----------|
| **参数解析 (`parseArgs`)** | 解析 `--spawn`、`--capacity`、`--session-timeout`、`--session-id`、`--continue`、`--debug-file` 等 CLI 参数，并做交叉校验 | L1737–1887 |
| **帮助输出 (`printHelp`)** | 根据 `isMultiSessionSpawnEnabled()` 动态展示多会话相关选项 | L1889–1951 |
| **环境注册** | 调用 `api.registerBridgeEnvironment()` 向后端 POST `/v1/environments/bridge`，携带机器名、目录、分支、git repo、max_sessions、worker_type 等元数据 | L2448–2467 |
| **核心轮询循环 (`runBridgeLoop`)** | 长轮询等待工作；处理 healthcheck / session 两种 work 类型；管理会话映射、超时、心跳、状态显示 | L141–1580 |
| **会话派生 (`safeSpawn` / `createSessionSpawner`)** | 通过 `sessionRunner.ts` 的 `createSessionSpawner` 产生子进程，注入 `CLAUDE_CODE_SESSION_ACCESS_TOKEN` 及 CCR v2 环境变量 | L126–139, L1026–1061 |
| **worktree 隔离** | 在 `worktree` 模式下为每个新 session（除预创建的首会话外）调用 `createAgentWorktree()`，并在会话结束后清理 | L976–1015, L536–551 |
| **容量满载心跳 (`heartbeatActiveWorkItems`)** | 当 `activeSessions.size >= maxSessions` 时，从纯轮询切换到“心跳 + 间歇轮询”模式，防止服务端因无 poll 而 GC environment | L640–745 |
| **Token 刷新调度 (`tokenRefresh`)** | 通过 `jwtUtils.ts` 的 `createTokenRefreshScheduler` 在 JWT 过期前 5 分钟主动刷新；v1 直接更新子进程 token，v2 触发 `reconnectSession` 让服务端重新分派 | L284–313, L1195–1201 |
| **会话超时看门狗** | 每个会话启动时设置 `setTimeout`，默认 24h（`DEFAULT_SESSION_TIMEOUT_MS`），超时后 `kill()` 子进程 | L1180–1196 |
| **崩溃恢复指针 (`bridgePointer`)** | 单会话模式下在会话创建后立即写入 `bridge-pointer.json`，每小时刷新 mtime；`--continue` 可跨 worktree 查找并恢复 | L2706–2729 |
| **优雅关机** | SIGINT/SIGTERM 时先 SIGTERM 子进程，等待 graceful 窗口（默认 30s），再 SIGKILL；随后 `archiveSession`、`deregisterEnvironment`、清理 worktree | L1420–1578 |
| **标题推导 (`deriveSessionTitle` / `fetchSessionTitle`)** | 从首条用户消息提取标题，或从服务端 GET `/v1/sessions/{id}` 获取已有标题，提升 claude.ai 会话列表可读性 | L1956–1978 |
| **无头桥接 (`runBridgeHeadless`)** | 为 daemon supervisor 提供纯日志、无 TTY 的桥接入口，异常时抛出 `BridgeHeadlessPermanentError` 或普通 `Error` 以区分永久/可重试 | L2810–2965 |

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 `bridgeMain()` 启动流程（L1980–2768）

1. **参数解析与校验** → `parseArgs()`
2. **配置与 Sink 初始化** → `enableConfigs()`、`initSinks()`
3. **多会话 gate 校验** → `isMultiSessionSpawnEnabled()`，未开启则 `process.exit(1)`
4. **信任检查** → `checkHasTrustDialogAccepted()`，未信任则报错（桥接绕过交互式 TrustDialog）
5. **OAuth 获取** → `getBridgeAccessToken()`，未登录则报错
6. **首次远程控制同意对话框** → 若 `remoteDialogSeen` 为 false，通过 `readline` 询问用户
7. **`--continue` 解析** → 调用 `readBridgePointerAcrossWorktrees()` 查找最近会话指针
8. **baseUrl / sessionIngressUrl 解析** → 支持 ant-only 的 `CLAUDE_BRIDGE_BASE_URL` / `CLAUDE_BRIDGE_SESSION_INGRESS_URL` 覆盖
9. **worktree 可用性检查** → `hasWorktreeCreateHook() || findGitRoot(dir)`
10. **首次运行 spawn 模式选择对话框**（TTY + gate on + 无显式参数时）→ 保存到 `ProjectConfig.remoteControlSpawnMode`
11. **确定 effective `spawnMode` 与 `maxSessions`** → 优先级：resume > flag > saved pref > gate default
12. **创建 API Client** → `createBridgeApiClient({ baseUrl, getAccessToken, onAuth401, getTrustedDeviceToken })`
13. **`--session-id` resume 流程** → `getBridgeSession()` 获取 `environment_id`，验证后调用 `reconnectSession()` 重新入队
14. **注册 Environment** → `api.registerBridgeEnvironment(config)`
15. **创建 Session Spawner 与 Logger** → `createSessionSpawner()`、`createBridgeLogger()`
16. **设置 stdin 热键监听** → `space` 切换 QR，`w` 切换 spawn mode（多会话且 worktree 可用时），`Ctrl+C/D` 触发 SIGINT
17. **预创建空会话** → `createBridgeSession()`（`--no-create-session-in-dir` 可禁用）
18. **写入崩溃恢复指针**（单会话模式）→ `writeBridgePointer()`
19. **进入 `runBridgeLoop()`**
20. ** finally 块清理** → 清除 pointer 刷新定时器、恢复 raw mode、注销信号监听、`process.exit(0)`

#### 3.1.2 `runBridgeLoop()` 核心轮询流程（L141–1580）

- 维护多个 `Map` / `Set`：
  - `activeSessions: Map<string, SessionHandle>` — 存活会话
  - `sessionStartTimes`, `sessionWorkIds`, `sessionIngressTokens`, `sessionCompatIds`, `sessionTimers`, `sessionWorktrees`
  - `completedWorkIds: Set<string>` — 已完成的 work，用于去重
  - `timedOutSessions`, `titledSessions`, `v2Sessions`
- 外层 `while (!loopSignal.aborted)`：
  1. 调用 `api.pollForWork(environmentId, environmentSecret, loopSignal, reclaimOlderThanMs)`
  2. 若返回 `null`（无工作）：
     - 未达容量：按 `not_at_capacity` / `partial_capacity` 间隔 sleep
     - 达容量：进入 **heartbeat mode**（见 3.1.3）
  3. 若返回 work：
     - 先 `decodeWorkSecret(work.secret)` 提取 JWT 与配置
     - `ackWork()` 显式确认（在决定接受后才 ack，防止 at-capacity 时丢失工作）
     - `switch (work.data.type)`：
       - `healthcheck`：仅日志
       - `session`：
         - 若 `existingHandle` 存在 → 更新 access token（服务端重新分派同一 session）
         - 若达容量 → 跳过 spawn
         - 否则进入 **session spawn 流程**（选择 v1/v2 URL、worktree 创建、`safeSpawn`、注册状态、启动超时看门狗、绑定 `handle.done.then(onSessionDone)`）
  4. 异常处理：
     - `BridgeFatalError`（401/403/404/410 等）→ `fatalExit = true`，break
     - 连接错误 / 服务端 5xx → 指数退避（`connBackoff`），带 jitter，10 分钟后 give up
     - 一般错误 → 另一套指数退避（`generalBackoff`）
     - 系统休眠检测：若两次错误间隔 > `pollSleepDetectionThresholdMs(connCapMs * 2)`，则重置错误预算
- 循环结束后进入 **shutdown 清理**：
  - SIGTERM 所有 active sessions → 等待 graceful 窗口 → SIGKILL 顽固进程
  - 清理 worktree、调用 `stopWork`、调用 `archiveSession`
  - 等待 `pendingCleanups`（`trackCleanup` 追踪的异步清理）
  - 若 `single-session` + `initialSessionId` + 非 fatal exit + `feature('KAIROS')` → 跳过 archive/deregister，打印 resume 提示
  - 否则 `api.deregisterEnvironment(environmentId)` 并 `clearBridgePointer()`

#### 3.1.3 At-Capacity Heartbeat Mode（L640–745）

当 `activeSessions.size >= config.maxSessions` 且 `pollForWork` 返回 null 时，桥接进入心跳模式：

- 若 `non_exclusive_heartbeat_interval_ms > 0`：
  - 计算 `pollDeadline = now + atCapMs`（若 `atCapMs > 0`）
  - 在 deadline 前循环调用 `heartbeatActiveWorkItems()`，每次 sleep 心跳间隔
  - 退出条件：loop abort / 容量下降 / auth fatal / poll deadline 到达
- 若心跳禁用但 `atCapMs > 0`：仅慢速 sleep 轮询作为存活信号
- `capacityWake.signal()` 机制：当任意会话结束时会触发 wake，立即中断 sleep，让桥接尽快接受新工作

#### 3.1.4 Session Spawn 与 v1/v2 分支（L909–961）

- **CCR v2 判定**：`secret.use_code_sessions === true || isEnvTruthy(process.env.CLAUDE_BRIDGE_USE_CCR_V2)`
  - v2：构建 `buildCCRv2SdkUrl()` → 调用 `registerWorker(sessionUrl, token)` 获取 `worker_epoch` → 子进程注入 `CLAUDE_CODE_USE_CCR_V2=1` 与 `CLAUDE_CODE_WORKER_EPOCH`
  - v2 注册失败（2 次重试后）→ `stopWorkWithRetry` 并跳过 spawn
- **v1**：构建 `buildSdkUrl(config.sessionIngressUrl, sessionId)` → WebSocket 连接 Session Ingress
- 子进程通过 `sessionRunner.ts` 的 `createSessionSpawner` 产生，参数包含 `--sdk-url`、`--session-id`、`--input-format stream-json`、`--output-format stream-json`、`--replay-user-messages` 等

#### 3.1.5 Token 刷新机制（L284–313）

`tokenRefresh` 是一个 `createTokenRefreshScheduler` 实例：

- `schedule(sessionId, jwt)` 解码 JWT 的 `exp` claim，在过期前 5 分钟触发 `onRefresh`
- **v1 会话**：直接调用 `handle.updateAccessToken(oauthToken)`，通过子进程 stdin 发送 `update_environment_variables` 消息更新 `CLAUDE_CODE_SESSION_ACCESS_TOKEN`
- **v2 会话**：调用 `api.reconnectSession(environmentId, sessionId)`，让服务端重新分派该 session 并附带新 JWT；下一次 `pollForWork` 会在 `existingHandle` 分支更新 token

### 3.2 关键数据结构

| 结构 | 定义位置 | 说明 |
|------|----------|------|
| `BridgeConfig` | `src/bridge/types.ts` | 桥接配置：dir, machineName, branch, gitRepoUrl, maxSessions, spawnMode, verbose, sandbox, bridgeId, workerType, environmentId, reuseEnvironmentId, apiBaseUrl, sessionIngressUrl, debugFile, sessionTimeoutMs |
| `SessionHandle` | `src/bridge/types.ts` | 会话句柄：sessionId, done(Promise<SessionDoneStatus>), kill/forceKill, activities[], currentActivity, accessToken, lastStderr[], writeStdin(), updateAccessToken() |
| `SessionSpawnOpts` | `src/bridge/types.ts` | 派生参数：sessionId, sdkUrl, accessToken, useCcrV2?, workerEpoch?, onFirstUserMessage? |
| `SessionSpawner` | `src/bridge/types.ts` | `{ spawn(opts, dir): SessionHandle }` |
| `BridgeApiClient` | `src/bridge/types.ts` | 封装 Environments API：registerBridgeEnvironment, pollForWork, acknowledgeWork, stopWork, deregisterEnvironment, sendPermissionResponseEvent, archiveSession, reconnectSession, heartbeatWork |
| `WorkResponse` / `WorkData` / `WorkSecret` | `src/bridge/types.ts` | 轮询返回的工作项结构；`WorkSecret` 包含 session_ingress_token, api_base_url, use_code_sessions 等 |
| `BridgeLogger` | `src/bridge/types.ts` | TUI/日志接口：printBanner, logSessionStart/Complete/Failed, logStatus/Verbose/Error, updateIdle/Reconnecting/Session/Failed Status, setAttached, add/removeSession, setSessionTitle 等 |
| `BackoffConfig` | `bridgeMain.ts` | 连接/通用退避参数：connInitialMs, connCapMs, connGiveUpMs, generalInitialMs, generalCapMs, generalGiveUpMs, shutdownGraceMs, stopWorkBaseDelayMs |
| `ParsedArgs` | `bridgeMain.ts` | CLI 参数解析结果：verbose, sandbox, debugFile, sessionTimeoutMs, permissionMode, name, spawnMode, capacity, createSessionInDir, sessionId, continueSession, help, error |

### 3.3 协议与命令

#### 3.3.1 后端 API 协议（Environments API）

由 `src/bridge/bridgeApi.ts` 实现，使用 `axios`：

- `POST /v1/environments/bridge` — 注册环境
- `GET /v1/environments/{id}/work/poll` — 长轮询获取工作（timeout 10s）
- `POST /v1/environments/{id}/work/{workId}/ack` — 确认工作
- `POST /v1/environments/{id}/work/{workId}/stop` — 停止工作
- `POST /v1/environments/{id}/bridge/reconnect` — 重新入队 session（用于 resume / token 刷新）
- `DELETE /v1/environments/{id}` — 注销环境
- `POST /v1/sessions/{id}/archive` — 归档会话（由 `createSession.ts` 提供，但 `bridgeApiClient` 也暴露 `archiveSession`）
- `POST /v1/sessions/{id}/events` — 发送权限响应（`sendPermissionResponseEvent`）
- `GET /v1/sessions/{id}` — 获取会话标题（`fetchSessionTitle` 间接使用 `getBridgeSession`）

所有请求携带：
- `Authorization: Bearer <token>`（OAuth token 或 environment secret / session ingress JWT）
- `anthropic-version: 2023-06-01`
- `anthropic-beta: environments-2025-11-01`
- `x-environment-runner-version: <MACRO.VERSION>`
- 可选 `X-Trusted-Device-Token`（`trustedDevice.ts`）

#### 3.3.2 子进程协议（与子 CLI 通信）

子进程通过 `sessionRunner.ts` 产生，标准输入输出为 NDJSON 流：

- **子进程 stdout**：桥接器通过 `readline` 逐行读取 NDJSON，解析为 `SessionActivity`（`tool_start`、`text`、`result`、`error`）
- **子进程 stdin**：桥接器写入 `update_environment_variables` 消息以刷新 token；此外，子进程内部通过 `--sdk-url` 自行连接 Session Ingress / CCR v2
- **子进程 stderr**：环形缓冲区 `lastStderr`（最多 10 行），用于会话失败时输出诊断信息
- **控制请求**：子进程输出的 `control_request`（subtype `can_use_tool`）被桥接器捕获并转发给服务端（通过 `onPermissionRequest` 回调，但 `bridgeMain.ts` 中该回调仅做日志，未实际自动批准）

#### 3.3.3 CLI 命令与参数

`bridgeMain.ts` 处理的参数：

| 参数 | 说明 |
|------|------|
| `-h, --help` | 帮助 |
| `-v, --verbose` | 详细日志 |
| `--sandbox` / `--no-sandbox` | 沙箱模式 |
| `--debug-file <path>` | 调试日志路径 |
| `--session-timeout <seconds>` | 会话超时（默认 24h） |
| `--permission-mode <mode>` | 权限模式 |
| `--name <name>` | 会话名称 |
| `--spawn <session\|same-dir\|worktree>` | 派生模式 |
| `--capacity <N>` | 最大并发会话数 |
| `--create-session-in-dir` / `--no-create-session-in-dir` | 启动时是否预创建空会话 |
| `--session-id <id>` | 恢复指定会话（KAIROS gate） |
| `-c, --continue` | 恢复最近会话（读取 pointer） |

---

## 4. 关键代码路径与文件引用

### 4.1 直接依赖（同目录）

| 文件 | 导入内容 | 作用 |
|------|----------|------|
| `src/bridge/types.ts` | `BridgeConfig`, `BridgeApiClient`, `BridgeLogger`, `SessionHandle`, `SessionSpawner`, `SessionSpawnOpts`, `SessionDoneStatus`, `SpawnMode`, `BRIDGE_LOGIN_ERROR`, `DEFAULT_SESSION_TIMEOUT_MS` | 类型契约与常量 |
| `src/bridge/bridgeApi.ts` | `createBridgeApiClient`, `BridgeFatalError`, `isExpiredErrorType`, `isSuppressible403`, `validateBridgeId` | Environments API 客户端 |
| `src/bridge/sessionRunner.ts` | `createSessionSpawner`, `safeFilenameId` | 子进程派生与 NDJSON 解析 |
| `src/bridge/bridgeUI.ts` | `createBridgeLogger` | TUI 状态渲染与 QR 码 |
| `src/bridge/bridgeStatusUtil.ts` | `formatDuration` | 时长格式化 |
| `src/bridge/capacityWake.ts` | `createCapacityWake` | 容量唤醒信号 |
| `src/bridge/debugUtils.ts` | `describeAxiosError` | 错误描述 |
| `src/bridge/jwtUtils.ts` | `createTokenRefreshScheduler` | Token 刷新调度 |
| `src/bridge/pollConfig.ts` | `getPollIntervalConfig` | GrowthBook 轮询间隔配置 |
| `src/bridge/sessionIdCompat.ts` | `toCompatSessionId`, `toInfraSessionId` | cse_ ↔ session_ ID 转换 |
| `src/bridge/trustedDevice.ts` | `getTrustedDeviceToken` | 可信设备令牌 |
| `src/bridge/workSecret.ts` | `buildCCRv2SdkUrl`, `buildSdkUrl`, `decodeWorkSecret`, `registerWorker`, `sameSessionId` | Work secret 解码与 URL 构建 |
| `src/bridge/createSession.ts` | `createBridgeSession`, `updateBridgeSessionTitle`, `getBridgeSession` | 会话创建、标题更新、获取 |
| `src/bridge/bridgePointer.ts` | `writeBridgePointer`, `readBridgePointerAcrossWorktrees`, `clearBridgePointer` | 崩溃恢复指针读写 |

### 4.2 间接依赖（跨目录）

| 文件 | 导入内容 | 作用 |
|------|----------|------|
| `src/utils/worktree.ts` | `createAgentWorktree`, `removeAgentWorktree` | Git worktree 创建与清理 |
| `src/utils/auth.ts` | `clearOAuthTokenCache`, `checkAndRefreshOAuthTokenIfNeeded`, `handleOAuth401Error` | OAuth 认证与刷新 |
| `src/utils/config.ts` | `enableConfigs`, `checkHasTrustDialogAccepted`, `getGlobalConfig`, `saveGlobalConfig`, `getCurrentProjectConfig`, `saveCurrentProjectConfig` | 配置系统与信任检查 |
| `src/utils/git.ts` | `getBranch`, `getRemoteUrl`, `findGitRoot` | Git 元数据获取 |
| `src/utils/sinks.ts` | `initSinks` | 遥测 sink 初始化 |
| `src/utils/sleep.ts` | `sleep` | 可中断的异步睡眠 |
| `src/utils/errors.ts` | `errorMessage` | 错误消息提取 |
| `src/utils/format.ts` | `truncateToWidth` | 文本截断 |
| `src/utils/debug.ts` | `logForDebugging` | 调试日志 |
| `src/utils/diagLogs.ts` | `logForDiagnosticsNoPII` | 诊断日志 |
| `src/utils/envUtils.ts` | `isEnvTruthy`, `isInProtectedNamespace` | 环境变量工具 |
| `src/utils/log.ts` | `logError` | 错误日志上报 |
| `src/utils/bundledMode.ts` | `isInBundledMode` | 判断是否为打包模式 |
| `src/services/analytics/index.ts` | `logEvent`, `logEventAsync` | 埋点事件 |
| `src/services/analytics/growthbook.ts` | `checkGate_CACHED_OR_BLOCKING` | GrowthBook gate 检查 |
| `src/services/analytics/datadog.ts` | `shutdownDatadog` | Datadog 关闭 |
| `src/services/analytics/firstPartyEventLogger.ts` | `shutdown1PEventLogging` | 1P 日志关闭 |
| `src/constants/product.ts` | `getRemoteSessionUrl` | 远程会话 URL 构建 |

### 4.3 调用方（谁调用了 bridgeMain.ts 的导出函数）

| 调用方 | 调用目标 | 说明 |
|--------|----------|------|
| `src/entrypoints/cli.tsx` | `bridgeMain(args.slice(1))` | CLI 入口 `claude remote-control` |
| `src/main.tsx` | `bridgeMain(process.argv.slice(3))` | Commander `remote-control` 子命令兜底 |
| `src/commands/bridge/bridge.tsx` | 间接（通过 AppState 触发 `useReplBridge`） | `/remote-control` 命令走 REPL 桥接（`initReplBridge`），不走 `bridgeMain` |
| Daemon worker（推测，通过 `runBridgeHeadless`） | `runBridgeHeadless(opts, signal)` | 无头模式，供 supervisor 调用 |

### 4.4 测试覆盖

- **该文件没有直接的单元测试文件**。在仓库中搜索 `*.test.ts` 未找到引用 `bridgeMain`、`runBridgeLoop` 或 `runBridgeHeadless` 的测试。
- 相关测试可能存在于集成测试或 e2e 测试中（未在 `src/bridge/` 目录下发现测试文件）。
- `sessionRunner.ts` 将 `extractActivities` 以 `_extractActivitiesForTesting` 名义导出，说明其内部解析逻辑有测试需求，但 `bridgeMain.ts` 本身未做类似处理。

---

## 5. 依赖与外部交互

### 5.1 外部系统 / 服务

1. **Anthropic API（Environments API）**
   - 注册/注销环境、轮询工作、确认/停止工作、心跳、重新连接会话。
   - 使用 OAuth Bearer token 或 environment secret / session ingress JWT 认证。
2. **Anthropic Session Ingress（WebSocket / SSE）**
   - 子进程（`sessionRunner.ts` 产生）直接连接，桥接器本身不持有 WS/SSE，但负责把 JWT 和 SDK URL 传给子进程。
3. **GrowthBook**
   - `tengu_ccr_bridge_multi_session`：多会话功能开关
   - `tengu_bridge_poll_interval_config`：轮询与心跳间隔动态配置
   - `KAIROS` build flag：控制 `--session-id` / `--continue` 恢复功能
4. **本地文件系统**
   - `bridge-pointer.json`（崩溃恢复指针）
   - Git worktree（`createAgentWorktree` / `removeAgentWorktree`）
   - 调试日志文件（`--debug-file`）
5. **本地子进程**
   - 通过 `child_process.spawn` 启动新的 Claude CLI 实例，标准输入输出为 NDJSON。

### 5.2 环境变量依赖

| 变量 | 用途 |
|------|------|
| `USER_TYPE=ant` | 启用 ant-only 功能（dev URL 覆盖、调试日志路径提示） |
| `CLAUDE_BRIDGE_BASE_URL` | ant-only：覆盖 API base URL |
| `CLAUDE_BRIDGE_SESSION_INGRESS_URL` | ant-only：覆盖 Session Ingress URL |
| `CLAUDE_BRIDGE_USE_CCR_V2` | 强制启用 CCR v2 模式 |
| `CLAUDE_BRIDGE_OAUTH_TOKEN` | ant-only：直接指定 OAuth token |
| `CLAUDE_CODE_OAUTH_TOKEN` | 子进程环境变量，桥接器会将其置为 `undefined` 以防止子进程误用桥接 OAuth token |
| `CLAUDE_CODE_SESSION_ACCESS_TOKEN` | 注入子进程的 session ingress JWT |
| `CLAUDE_CODE_USE_CCR_V2` / `CLAUDE_CODE_WORKER_EPOCH` | CCR v2 子进程环境变量 |
| `CLAUDE_CODE_POST_FOR_SESSION_INGRESS_V2` | 子进程环境变量，启用 HybridTransport POST 写入 |
| `CLAUDE_CODE_FORCE_SANDBOX` | `--sandbox` 时注入 |
| `CLAUDE_CODE_ENVIRONMENT_KIND=bridge` | 标识子进程运行在桥接环境 |

### 5.3 配置依赖

- **GlobalConfig**：`remoteDialogSeen`（首次远程控制同意）、`bridgeOauthDeadExpiresAt` / `bridgeOauthDeadFailCount`（REPL 桥接使用，但 `bridgeMain` 也走类似 OAuth 刷新逻辑）
- **ProjectConfig**：`remoteControlSpawnMode`（保存用户选择的 spawn mode）
- **TrustDialog**：桥接要求目录必须已被普通 `claude` 会话信任过（`checkHasTrustDialogAccepted`）

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 说明 | 代码位置 |
|------|------|----------|
| **无直接单元测试** | `bridgeMain.ts` 逻辑复杂（近 3000 行），但没有任何 `.test.ts` 覆盖，回归风险高。 | — |
| **process.exit 密集** | 启动路径中大量使用 `process.exit(1)`，难以在测试环境中 mock，也导致 `logEventAsync` 的缓冲事件可能丢失（代码中已用 `shutdown1PEventLogging` + `sleep(500)` 做 flush 兜底）。 | L1991, L2075, L2092, L2107, L2137, L2160, L2398, L2410, L2542 |
| **子进程僵尸风险** | 若 `sessionRunner.ts` 的 `child.on('close')` 未触发（极端情况），`forceKill` 后仍可能残留孤儿进程。 | `sessionRunner.ts` |
| **worktree 泄漏** | `createAgentWorktree` 失败后的清理路径已覆盖，但若 `removeAgentWorktree` 本身因 hook 失败或权限问题抛异常，worktree 可能残留。 | L976–1015, L1482–1492 |
| **JWT 竞态** | v2 会话在 `tokenRefresh` 触发 `reconnectSession` 后，依赖下一次 `pollForWork` 返回同一 session 的 work 来更新 token；若服务端延迟或网络抖动，子进程可能在旧 JWT 过期后短暂断连。 | L292–306 |
| **容量满载时的 tight loop** | 代码在多个 at-capacity 分支（completedWorkIds、decodeWorkSecret 失败、spawn 失败）都显式 sleep，但 GrowthBook 配置错误（`atCapMs=0` 且 `heartbeat=0`）会被 `pollConfig.ts` 的 Zod schema 拦截，仍有一定防御。 | L758–829, L1220–1235 |
| **指针恢复误导** | `--continue` 读取 `bridge-pointer.json` 时，若文件 mtime 在 4h TTL 内但服务端已 GC 环境，会进入 env-mismatch fallback 并创建新会话，用户可能误以为恢复了旧会话。 | L2474–2489 |
| **SIGINT 竞态** | `process.stdin.setRawMode(true)` 后监听 `data` 并 emit `SIGINT`，若用户快速连击 Ctrl+C，可能与 Node 默认 SIGINT 处理竞态。 | L2611–2615 |

### 6.2 边界行为

| 边界 | 行为 |
|------|------|
| **单会话模式 (`single-session`)** | 会话完成后立即 `controller.abort()`，桥接退出；不 archive/deregister 以支持 `feature('KAIROS')` 下的 resume。 |
| **多会话模式 (`same-dir` / `worktree`)** | 会话完成后 archive 并继续轮询；桥接持久运行直到 SIGINT/SIGTERM。 |
| **at-capacity + 无 heartbeat** | 若 GrowthBook 禁用心跳且 `atCapMs=0`，Zod schema 会拒绝配置，回退到默认值（`atCapMs=600_000`），保证至少慢轮询。 |
| **系统休眠唤醒** | 检测到错误间隔 > `connCapMs * 2` 时，重置 `connErrorStart` 与 `generalErrorStart`，避免休眠后立刻 give up。 |
| **OAuth 401** | `bridgeApi.ts` 的 `withOAuthRetry` 会尝试 `handleOAuth401Error` 刷新一次，刷新失败则抛 `BridgeFatalError`。 |
| **子进程 exit code 非 0** | 标记为 `failed`，输出 `lastStderr` 摘要；若因超时 kill 导致 exit 非 0，通过 `timedOutSessions` 特殊处理为 `failed` 而非 `interrupted`。 |

### 6.3 改进建议

1. **拆分模块以降低复杂度**
   - `bridgeMain.ts` 近 3000 行，建议将 `runBridgeLoop` 拆出到 `bridgeLoop.ts`，将参数解析拆出到 `bridgeCli.ts`，将 headless 入口拆出到 `bridgeHeadless.ts`。已有 `replBridge.ts` / `remoteBridgeCore.ts` 的拆分先例可供参考。

2. **补充单元测试**
   - 对 `parseArgs` 的交叉校验逻辑、spawn mode 优先级、`onSessionDone` 的生命周期决策、`heartbeatActiveWorkItems` 的返回状态、`stopWorkWithRetry` 的退避逻辑等，均可通过依赖注入 `BridgeApiClient` / `BridgeLogger` / `SessionSpawner` 进行纯单元测试。
   - `sessionRunner.ts` 已展示如何通过接口抽象（`SessionSpawnerDeps`）实现可测试性，`bridgeMain.ts` 可借鉴。

3. **统一错误处理与退出码**
   - 当前 `bridgeMain` 中 `process.exit(1)` 散落各处，建议收敛到一个 `fatal(message, code)` 辅助函数，并在测试环境中可替换为抛异常而非退出进程。

4. **增强 worktree 清理的可靠性**
   - 可考虑在桥接启动时扫描并清理“孤儿 worktree”（无活跃 session 关联、且目录名匹配 `bridge-<sessionId>` 模式的 worktree），作为自愈机制。

5. **改进 v2 token 刷新体验**
   - 当前 v2 依赖 `reconnectSession` + 下一次 poll 来更新 token，可考虑在 `bridgeApi.ts` 中直接暴露一个“刷新 session ingress JWT”的端点（若后端支持），减少子进程断连窗口。

6. **指针恢复的用户提示优化**
   - 当 `--continue` 触发 env-mismatch fallback 时，除了打印 warning，还可在创建新会话后更新 pointer，确保下一次 `--continue` 指向的是实际可用的新会话。

7. **减少 `bridgeMain.ts` 对 `../utils/config.ts` 的强依赖**
   - `bridgeMain.ts` 直接导入 `enableConfigs`、`getGlobalConfig` 等，导致任何配置系统的变更都可能影响桥接启动。可进一步将配置读取抽象为 `BridgeInitContext`，与 `runBridgeHeadless` 的纯参数注入保持一致。

---

*文档生成时间：2026-04-01*
