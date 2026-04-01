# createSession.ts 研究文档

## 场景与职责

`createSession.ts` 是 Remote Control 桥接层的**会话生命周期管理模块**，负责通过 CCR 的 `POST /v1/sessions` 及相关端点创建、查询、归档和重命名桥接会话。与 `codeSessionApi.ts`（面向 SDK 的薄封装）不同，该模块深度集成 CLI 的认证、组织、Git 仓库检测和模型选择逻辑，是 REPL 桥接（`replBridge.ts`）和 standalone 桥接（`bridgeMain.ts`）在创建会话时的主要入口。模块采用**延迟导入**策略，大量依赖通过 `await import()` 在运行时加载，以控制启动时的模块加载开销。

## 功能点目的

1. **`createBridgeSession`**：通过 `POST /v1/sessions` 创建桥接会话。支持预填充历史消息（`events`）、Git 仓库上下文、标题、权限模式等。用于 `claude remote-control`（空会话）和 `/remote-control`（预填充历史）。
2. **`getBridgeSession`**：通过 `GET /v1/sessions/{id}` 获取会话的 `environment_id` 和 `title`，主要用于 `--session-id` 恢复流程。
3. **`archiveBridgeSession`**：通过 `POST /v1/sessions/{id}/archive` 归档会话。CCR 服务器不会自动归档，客户端必须在关闭时显式调用。
4. **`updateBridgeSessionTitle`**：通过 `PATCH /v1/sessions/{id}` 更新会话标题，用于 `/rename` 命令与 claude.ai 的标题同步。

## 具体技术实现

### createBridgeSession（L34-180）

```typescript
export async function createBridgeSession({
  environmentId,
  title,
  events,
  gitRepoUrl,
  branch,
  signal,
  baseUrl,
  getAccessToken,
  permissionMode,
}: {
  environmentId: string
  title?: string
  events: SessionEvent[]
  gitRepoUrl: string | null
  branch: string
  signal: AbortSignal
  baseUrl?: string
  getAccessToken?: () => string | undefined
  permissionMode?: string
}): Promise<string | null>
```

- **延迟加载依赖**（L55-62）：`auth.js`、`oauth/client.js`、`oauth.js`、`teleport/api.js`、`detectRepository.js`、`git.js`、`model/model.js`、`axios` 均在函数体内通过 `await import()` 加载。
- **认证链**：`getAccessToken?.() ?? getClaudeAIOAuthTokens()?.accessToken`，允许调用方注入自定义 token 获取逻辑。
- **组织 UUID**：通过 `getOrganizationUUID()` 获取，用于 `x-organization-uuid` 请求头。若缺失则返回 `null`。
- **Git 上下文构建**（L78-123）：
  - 若 `gitRepoUrl` 存在，先尝试 `parseGitRemote` 解析；失败则回退到 `parseGitHubRepository`（支持 `owner/repo` 格式）。
  - 构造 `GitSource`（`type: 'git_repository', url, revision`）和 `GitOutcome`（`type: 'git_repository', git_info: { type: 'github', repo, branches }`）。
  - `revision` 默认为 `branch ?? (await getDefaultBranch())`。
  - `branches` 数组硬编码为 `["claude/${branch || 'task'}"]`，这是后端对预期分支的约定。
- **请求体**（L125-136）：
  ```typescript
  {
    ...(title !== undefined && { title }),
    events,
    session_context: {
      sources: gitSource ? [gitSource] : [],
      outcomes: gitOutcome ? [gitOutcome] : [],
      model: getMainLoopModel(),
    },
    environment_id: environmentId,
    source: 'remote-control',
    ...(permissionMode && { permission_mode: permissionMode }),
  }
  ```
- **请求头**：`getOAuthHeaders(accessToken)` + `anthropic-beta: 'ccr-byoc-2025-07-29'` + `x-organization-uuid: orgUUID`
- **响应处理**：仅接受 200/201，深度检查 `data.id` 为字符串。

### getBridgeSession（L190-244）

- **端点**：`GET /v1/sessions/${sessionId}`
- **关键注释**：使用 `ccr-byoc-2025-07-29` beta header 和 org UUID。`bridgeApi.ts` 中的 environments-level 客户端使用不同的 beta header 且不带 org UUID，会导致 Sessions API 返回 404。
- **返回值**：`{ environment_id?: string; title?: string } | null`

### archiveBridgeSession（L263-317）

- **端点**：`POST /v1/sessions/${sessionId}/archive`
- **幂等性设计**：
  - 后端接受任何状态的会话（running、idle、requires_action、pending）。
  - 已归档的会话返回 409，因此可以安全地重复调用。
- **错误处理**：函数内部**没有 try/catch**。5xx、超时和网络错误会抛出。注释明确要求"Callers must handle errors — this function has no try/catch"，因为归档是 best-effort 清理操作，调用方通常用 `.catch()` 忽略错误。
- **超时**：默认 10 秒，可通过 `opts.timeoutMs` 覆盖。

### updateBridgeSessionTitle（L327-384）

- **端点**：`PATCH /v1/sessions/${compatId}`
- **兼容 ID 转换**（L360）：`toCompatSessionId(sessionId)`。v1 的 compat gateway 只接受 `session_*` 前缀，而 v2 传入的是 `cse_*`。此处统一转换，对 v1 的 `session_*` 是幂等的。
- **错误处理**：有 try/catch，错误被记录为 debug 日志并静默吞掉。标题同步是 best-effort。

## 关键代码路径与文件引用

- **本文件**：`src/bridge/createSession.ts`（384 行）
- **调用方**：
  - `src/bridge/replBridge.ts`：注入 `createBridgeSession` 作为 `createSession` 依赖
  - `src/bridge/bridgeMain.ts`：动态导入 `createBridgeSession`、`getBridgeSession`、`archiveBridgeSession`
  - `src/bridge/initReplBridge.ts`：直接导入 `createBridgeSession`、`archiveBridgeSession`、`updateBridgeSessionTitle`
  - `src/commands/rename/rename.ts`：动态导入 `updateBridgeSessionTitle`
- **依赖模块**（延迟加载）：
  - `src/utils/auth.js`（`getClaudeAIOAuthTokens`）
  - `src/services/oauth/client.js`（`getOrganizationUUID`）
  - `src/constants/oauth.js`（`getOauthConfig`）
  - `src/utils/teleport/api.js`（`getOAuthHeaders`）
  - `src/utils/detectRepository.js`（`parseGitRemote`、`parseGitHubRepository`）
  - `src/utils/git.js`（`getDefaultBranch`）
  - `src/utils/model/model.js`（`getMainLoopModel`）
  - `src/bridge/debugUtils.js`（`extractErrorDetail`）
  - `src/bridge/sessionIdCompat.js`（`toCompatSessionId`）
  - `axios`

## 依赖与外部交互

- **CCR Sessions API**：直接调用 `/v1/sessions`、`/v1/sessions/{id}`、`/v1/sessions/{id}/archive`。
- **OAuth / 组织认证**：依赖 `getClaudeAIOAuthTokens` 和 `getOrganizationUUID`，失败时返回 `null`。
- **Git 仓库检测**：通过 `parseGitRemote` 和 `parseGitHubRepository` 解析仓库 URL，通过 `getDefaultBranch` 获取默认分支。
- **模型选择**：`getMainLoopModel()` 获取当前主循环使用的模型 ID，写入 `session_context.model`。
- **Beta Header**：使用 `anthropic-beta: ccr-byoc-2025-07-29`，这是访问 CCR v2 Sessions API 的必需标识。

## 风险、边界与改进建议

1. **延迟导入的性能与错误处理**：大量依赖通过 `await import()` 在函数内部加载。虽然这减少了启动时的模块加载开销，但也意味着如果任何一个延迟导入的模块抛出异常（如循环依赖、文件损坏），错误会在 `createBridgeSession` 调用时以不可预测的方式暴露。此外，每次调用都会重新执行 `import()`，虽然 ESM 缓存会返回相同的模块命名空间对象，但仍有一定的解析开销。
2. **`archiveBridgeSession` 的无 try/catch 设计**：虽然注释明确要求调用方处理错误，但如果某个调用方疏忽了，未捕获的异常可能传播到事件循环顶层，导致进程崩溃或 unhandled rejection。考虑到归档是清理操作，这种设计略显激进。
3. **Git 分支硬编码**：`branches: ["claude/${branch || 'task'}"]` 是一个后端约定，但硬编码在前端。如果后端期望的分支命名规则发生变化，需要修改源码并重新发布 CLI。
4. **`getMainLoopModel()` 的副作用**：`session_context.model` 使用当前 CLI 的主循环模型。如果用户在会话运行期间切换了模型（如通过 `/model` 命令），新创建的桥接会话仍然使用旧模型，直到下一次 `createBridgeSession` 调用。
5. **`toCompatSessionId` 的过渡性债务**：`updateBridgeSessionTitle` 中的 `toCompatSessionId` 是为了兼容 v1 gateway。一旦后端完全支持 `cse_*` 前缀，这个转换就成为不必要的开销和潜在的 bug 来源（如果转换逻辑有缺陷）。
6. **改进建议**：
   - 考虑将延迟导入的模块在文件顶部进行类型导入（`import type`），在函数体内进行值导入，以在编译期捕获模块路径错误。
   - 为 `archiveBridgeSession` 增加一个内部 try/catch，将错误转换为 rejected Promise 而非直接抛出，降低调用方遗漏处理的风险。
   - 将 `"claude/..."` 分支前缀提取为命名常量，并添加与后端协议的交叉引用注释。
   - 考虑在 `createBridgeSession` 中缓存 `getMainLoopModel()` 的结果，或允许调用方显式传入模型 ID，避免隐式依赖全局模型状态。
