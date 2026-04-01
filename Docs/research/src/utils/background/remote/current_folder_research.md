# 研究文档: src/utils/background/remote

## 1. 场景与职责

### 1.1 模块定位

`src/utils/background/remote/` 是 Claude Code CLI 中负责**远程后台会话（Background Remote Session）前置条件检查**的核心模块。它位于本地 CLI 与云端 CCR (Claude Code Remote) 服务之间，充当"守门人"角色，确保用户在使用远程功能前满足所有必要条件。

### 1.2 业务场景

该模块服务于以下业务场景：

| 场景 | 描述 |
|------|------|
| **Teleport (远程会话恢复)** | 用户通过 `--teleport <session-id>` 恢复云端会话 |
| **Remote Agent Task** | 创建后台远程代理任务（如 `/ultrareview`, `/ultraplan`） |
| **Scheduled Remote Agents** | 通过 `/schedule` 创建定时远程任务 |
| **远程代码审查** | 触发云端代码审查流程 |

### 1.3 核心职责

1. **身份验证检查**: 验证用户是否已登录 Claude.ai 账号
2. **环境可用性检查**: 验证用户是否有可用的云端执行环境
3. **Git 状态检查**: 验证本地 Git 仓库状态是否干净
4. **GitHub 集成检查**: 验证 GitHub App 是否已安装或 GitHub Token 是否已同步
5. **策略限制检查**: 验证组织策略是否允许远程会话

---

## 2. 功能点目的

### 2.1 前置条件检查 (preconditions.ts)

#### `checkNeedsClaudeAiLogin()`
- **目的**: 检查用户是否需要重新登录 Claude.ai
- **逻辑**: 
  - 如果用户不是 Claude.ai 订阅者（API Key 用户），返回 `false`
  - 否则检查 OAuth Token 是否需要刷新
- **返回**: `Promise<boolean>`

#### `checkIsGitClean()`
- **目的**: 检查 Git 工作目录是否干净（无未提交更改）
- **特点**: 忽略未跟踪文件（untracked files），因为它们在分支切换时不会丢失
- **返回**: `Promise<boolean>`

#### `checkHasRemoteEnvironment()`
- **目的**: 检查用户是否有至少一个可用的远程执行环境
- **实现**: 调用 `fetchEnvironments()` API 获取环境列表
- **返回**: `Promise<boolean>`

#### `checkIsInGitRepo()`
- **目的**: 检查当前目录是否在 Git 仓库内（存在 `.git/`）
- **与 `checkHasGitRemote` 区别**: 本地仓库（无 origin）可通过此检查但无法通过后者
- **返回**: `boolean`

#### `checkHasGitRemote()`
- **目的**: 检查当前仓库是否配置了 GitHub 远程（origin）
- **返回**: `Promise<boolean>`

#### `checkGithubAppInstalled(owner, repo, signal?)`
- **目的**: 检查 Claude GitHub App 是否已安装在指定仓库
- **API 调用**: `GET /api/oauth/organizations/{orgUUID}/code/repos/{owner}/{repo}`
- **响应处理**:
  - 200 + `status.app_installed === true`: 已安装
  - 200 + `status === null`: 未安装
  - 4XX 错误: 视为未安装
- **返回**: `Promise<boolean>`

#### `checkGithubTokenSynced()`
- **目的**: 检查用户是否已通过 `/web-setup` 同步 GitHub 凭据
- **功能开关**: 依赖 `tengu_cobalt_lantern` GrowthBook 特性
- **API 调用**: `GET /api/oauth/organizations/{orgUUID}/sync/github/auth`
- **返回**: `Promise<boolean>`

#### `checkRepoForRemoteAccess(owner, repo)`
- **目的**: 分层检查 GitHub 仓库的远程访问权限
- **检查顺序**:
  1. GitHub App 是否已安装
  2. GitHub Token 是否已同步（需特性开关）
  3. 无访问权限
- **返回**: `{ hasAccess: boolean; method: 'github-app' | 'token-sync' | 'none' }`

### 2.2 后台远程会话管理 (remoteSession.ts)

#### `BackgroundRemoteSession` 类型
```typescript
type BackgroundRemoteSession = {
  id: string                    // 会话唯一标识
  command: string               // 执行的命令
  startTime: number            // 开始时间戳
  status: 'starting' | 'running' | 'completed' | 'failed' | 'killed'
  todoList: TodoList           // 任务列表
  title: string                // 会话标题
  type: 'remote_session'       // 类型标识
  log: SDKMessage[]            // 会话日志
}
```

#### `BackgroundRemoteSessionPrecondition` 类型
```typescript
type BackgroundRemoteSessionPrecondition =
  | { type: 'not_logged_in' }
  | { type: 'no_remote_environment' }
  | { type: 'not_in_git_repo' }
  | { type: 'no_git_remote' }
  | { type: 'github_app_not_installed' }
  | { type: 'policy_blocked' }
```

#### `checkBackgroundRemoteSessionEligibility(options?)`
- **目的**: 综合检查创建后台远程会话的资格
- **参数**: `{ skipBundle?: boolean }` - 是否跳过 bundle 模式检查
- **检查流程**:
  1. **策略检查**（最先执行，如果被阻止直接返回）
  2. **登录状态** - `checkNeedsClaudeAiLogin()`
  3. **远程环境** - `checkHasRemoteEnvironment()`
  4. **仓库检测** - `detectCurrentRepositoryWithHost()`
  5. **Bundle 模式判断**:
     - 如果 `CCR_FORCE_BUNDLE=1` 或 `CCR_ENABLE_BUNDLE=1` 或 GrowthBook 开关开启
     - 且 `skipBundle !== true`
  6. **Git 检查**:
     - 不在 Git 仓库 → `not_in_git_repo`
     - Bundle 模式开启 → 跳过远程检查
     - 无 GitHub 远程 → `no_git_remote`
     - GitHub 仓库但 App 未安装 → `github_app_not_installed`
- **返回**: `Promise<BackgroundRemoteSessionPrecondition[]>` - 失败条件数组（空数组表示全部通过）

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 远程会话资格检查流程

```
┌─────────────────────────────────────────────────────────────────┐
│  checkBackgroundRemoteSessionEligibility()                       │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│  1. 策略检查: isPolicyAllowed('allow_remote_sessions')          │
│     ├─ 通过 → 继续                                              │
│     └─ 阻止 → 返回 [{type: 'policy_blocked'}]                   │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│  2. 并行检查: Promise.all([                                      │
│       checkNeedsClaudeAiLogin(),                                │
│       checkHasRemoteEnvironment(),                              │
│       detectCurrentRepositoryWithHost()                         │
│     ])                                                          │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│  3. Bundle 模式判断:                                             │
│     CCR_FORCE_BUNDLE || CCR_ENABLE_BUNDLE ||                    │
│     GrowthBook('tengu_ccr_bundle_seed_enabled')                 │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│  4. Git/GitHub 检查:                                             │
│     ├─ !checkIsInGitRepo() → 'not_in_git_repo'                  │
│     ├─ bundleSeedGateOn → 跳过                                  │
│     ├─ repository === null → 'no_git_remote'                    │
│     └─ github.com && !checkGithubAppInstalled() →               │
│       'github_app_not_installed'                                │
└─────────────────────────────────────────────────────────────────┘
```

#### 3.1.2 GitHub 访问权限检查流程

```
┌─────────────────────────────────────────────────────────────────┐
│  checkRepoForRemoteAccess(owner, repo)                           │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│  1. 检查 GitHub App 安装: checkGithubAppInstalled()             │
│     ├─ 已安装 → 返回 {hasAccess: true, method: 'github-app'}    │
│     └─ 未安装 → 继续                                            │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│  2. 检查 Token 同步 (需特性开关):                                │
│     getFeatureValue_CACHED_MAY_BE_STALE(                        │
│       'tengu_cobalt_lantern', false)                            │
│     && checkGithubTokenSynced()                                 │
│     ├─ 已同步 → 返回 {hasAccess: true, method: 'token-sync'}    │
│     └─ 未同步 → 继续                                            │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│  3. 无访问权限 → 返回 {hasAccess: false, method: 'none'}        │
└─────────────────────────────────────────────────────────────────┘
```

### 3.2 数据结构

#### 3.2.1 核心类型定义

```typescript
// 仓库访问方法
type RepoAccessMethod = 'github-app' | 'token-sync' | 'none'

// 远程访问检查结果
interface RemoteAccessResult {
  hasAccess: boolean
  method: RepoAccessMethod
}

// 解析后的仓库信息
interface ParsedRepository {
  host: string    // 如 "github.com" 或 "ghe.corp.com"
  owner: string   // 如 "anthropics"
  name: string    // 如 "claude-cli-internal"
}

// 环境资源
interface EnvironmentResource {
  kind: 'anthropic_cloud' | 'byoc' | 'bridge'
  environment_id: string
  name: string
  created_at: string
  state: 'active'
}
```

#### 3.2.2 API 响应类型

```typescript
// GitHub App 安装检查响应
interface GitHubAppStatusResponse {
  repo: {
    name: string
    owner: { login: string }
    default_branch: string
  }
  status: {
    app_installed: boolean
    relay_enabled: boolean
  } | null
}

// GitHub Token 同步检查响应
interface GitHubTokenSyncResponse {
  is_authenticated: boolean
}
```

### 3.3 协议与 API

#### 3.3.1 使用的 API 端点

| 功能 | 端点 | 方法 |
|------|------|------|
| 检查 GitHub App 安装 | `/api/oauth/organizations/{orgUUID}/code/repos/{owner}/{repo}` | GET |
| 检查 GitHub Token 同步 | `/api/oauth/organizations/{orgUUID}/sync/github/auth` | GET |
| 获取环境列表 | `/v1/environment_providers` | GET |
| 创建云端环境 | `/v1/environment_providers/cloud/create` | POST |
| 获取会话信息 | `/v1/sessions/{sessionId}` | GET |
| 创建会话 | `/v1/sessions` | POST |
| 归档会话 | `/v1/sessions/{sessionId}/archive` | POST |
| 轮询会话事件 | `/v1/sessions/{sessionId}/events` | GET |

#### 3.3.2 请求头规范

```typescript
const headers = {
  'Authorization': `Bearer ${accessToken}`,
  'Content-Type': 'application/json',
  'anthropic-version': '2023-06-01',
  'anthropic-beta': 'ccr-byoc-2025-07-29',  // CCR BYOC 功能开关
  'x-organization-uuid': orgUUID,
}
```

### 3.4 环境变量与特性开关

#### 3.4.1 环境变量

| 变量 | 作用 |
|------|------|
| `CCR_FORCE_BUNDLE` | 强制使用 bundle 模式（跳过 GitHub 预检） |
| `CCR_ENABLE_BUNDLE` | 启用 bundle 模式作为备选 |
| `CLAUDE_CODE_OAUTH_TOKEN` | 注入 OAuth Token |
| `SESSION_INGRESS_URL` | 会话入口 URL |

#### 3.4.2 GrowthBook 特性开关

| 特性键 | 用途 |
|--------|------|
| `tengu_ccr_bundle_seed_enabled` | 启用 bundle seed 功能 |
| `tengu_cobalt_lantern` | 启用 GitHub Token 同步检查 |
| `tengu_surreal_dali` | 启用定时远程代理功能 |

---

## 4. 关键代码路径与文件引用

### 4.1 模块内部文件

```
src/utils/background/remote/
├── preconditions.ts      # 前置条件检查实现
└── remoteSession.ts      # 后台远程会话类型和资格检查
```

### 4.2 调用方（消费者）

| 文件 | 导入内容 | 用途 |
|------|----------|------|
| `src/tasks/RemoteAgentTask/RemoteAgentTask.tsx` | `checkBackgroundRemoteSessionEligibility`, `BackgroundRemoteSessionPrecondition` | 远程代理任务创建前的资格检查 |
| `src/skills/bundled/scheduleRemoteAgents.ts` | `checkRepoForRemoteAccess` | 定时任务创建时的仓库访问检查 |
| `src/utils/teleport.tsx` | `checkGithubAppInstalled` | Teleport 时的 GitHub App 预检 |
| `src/components/TeleportError.tsx` | `checkIsGitClean`, `checkNeedsClaudeAiLogin` | Teleport 错误对话框状态检查 |

### 4.3 被调用方（依赖）

| 文件 | 提供功能 | 用途 |
|------|----------|------|
| `src/utils/auth.ts` | `getClaudeAIOAuthTokens`, `isClaudeAISubscriber`, `checkAndRefreshOAuthTokenIfNeeded` | OAuth 认证管理 |
| `src/utils/git.ts` | `findGitRoot`, `getIsClean`, `getDefaultBranch` | Git 操作 |
| `src/utils/detectRepository.ts` | `detectCurrentRepository`, `detectCurrentRepositoryWithHost`, `parseGitRemote` | 仓库检测与解析 |
| `src/utils/teleport/api.ts` | `getOAuthHeaders`, `fetchSession` | Teleport API 工具 |
| `src/utils/teleport/environments.ts` | `fetchEnvironments` | 环境列表获取 |
| `src/services/oauth/client.ts` | `getOrganizationUUID` | 组织 UUID 获取 |
| `src/services/policyLimits/index.ts` | `isPolicyAllowed` | 策略限制检查 |
| `src/services/analytics/growthbook.ts` | `getFeatureValue_CACHED_MAY_BE_STALE`, `checkGate_CACHED_OR_BLOCKING` | 特性开关 |

### 4.4 关键代码路径示例

#### 路径 1: Remote Agent Task 创建流程

```
src/tasks/RemoteAgentTask/RemoteAgentTask.tsx
  └─ checkRemoteAgentEligibility()
       └─ src/utils/background/remote/remoteSession.ts
            └─ checkBackgroundRemoteSessionEligibility()
                 ├─ src/services/policyLimits/index.ts
                 │    └─ isPolicyAllowed('allow_remote_sessions')
                 ├─ src/utils/background/remote/preconditions.ts
                │    ├─ checkNeedsClaudeAiLogin()
                │    │    └─ src/utils/auth.ts
                │    │         ├─ isClaudeAISubscriber()
                │    │         └─ checkAndRefreshOAuthTokenIfNeeded()
                │    ├─ checkHasRemoteEnvironment()
                │    │    └─ src/utils/teleport/environments.ts
                │    │         └─ fetchEnvironments()
                │    ├─ checkIsInGitRepo()
                │    │    └─ src/utils/git.ts
                │    │         └─ findGitRoot()
                │    └─ checkGithubAppInstalled()
                │         ├─ src/utils/auth.ts
                │         │    └─ getClaudeAIOAuthTokens()
                │         ├─ src/services/oauth/client.ts
                │         │    └─ getOrganizationUUID()
                │         └─ axios.get() // API 调用
                └─ src/services/analytics/growthbook.ts
                     └─ checkGate_CACHED_OR_BLOCKING('tengu_ccr_bundle_seed_enabled')
```

#### 路径 2: Schedule Remote Agents 仓库检查

```
src/skills/bundled/scheduleRemoteAgents.ts
  └─ getPromptForCommand()
       └─ checkRepoForRemoteAccess()
            └─ src/utils/background/remote/preconditions.ts
                 ├─ checkGithubAppInstalled()
                 └─ checkGithubTokenSynced()
                      └─ src/services/analytics/growthbook.ts
                           └─ getFeatureValue_CACHED_MAY_BE_STALE('tengu_cobalt_lantern')
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

#### 5.1.1 NPM 依赖

| 包名 | 用途 |
|------|------|
| `axios` | HTTP 请求（GitHub App/Token 检查） |

#### 5.1.2 内部模块依赖图

```
src/utils/background/remote/
     │
     ├─ preconditions.ts ─────────────────────────────────────────┐
     │    ├─ axios                                                │
     │    ├─ src/constants/oauth.js (getOauthConfig)              │
     │    ├─ src/services/oauth/client.js (getOrganizationUUID)   │
     │    ├─ src/services/analytics/growthbook.js                 │
     │    ├─ src/utils/auth.js                                    │
     │    ├─ src/utils/cwd.js (getCwd)                            │
     │    ├─ src/utils/debug.js (logForDebugging)                 │
     │    ├─ src/utils/detectRepository.js                        │
     │    ├─ src/utils/errors.js (errorMessage)                   │
     │    ├─ src/utils/git.js                                     │
     │    └─ src/utils/teleport/api.js (getOAuthHeaders)          │
     │    └─ src/utils/teleport/environments.js (fetchEnvironments)│
     │
     └─ remoteSession.ts ─────────────────────────────────────────┤
          ├─ src/services/analytics/growthbook.js (checkGate_*)   │
          ├─ src/services/policyLimits/index.js (isPolicyAllowed) │
          ├─ src/utils/detectRepository.js                        │
          ├─ src/utils/envUtils.js (isEnvTruthy)                  │
          ├─ src/utils/todo/types.js (TodoList)                   │
          └─ ./preconditions.js (上述所有导出)                     │
```

### 5.2 外部服务交互

#### 5.2.1 Claude.ai OAuth API

- **认证方式**: Bearer Token (OAuth Access Token)
- **组织标识**: `x-organization-uuid` Header
- **功能开关**: `anthropic-beta: ccr-byoc-2025-07-29`

#### 5.2.2 错误处理策略

| 错误类型 | 处理策略 |
|----------|----------|
| 网络错误 (无响应) | 记录调试日志，返回 `false` 或抛出异常 |
| 4XX 客户端错误 | 视为预期行为（如 GitHub App 未安装），返回 `false` |
| 5XX 服务器错误 | 记录错误日志，返回 `false` 或抛出异常 |
| Token 过期 | 依赖调用方处理（`checkAndRefreshOAuthTokenIfNeeded`）|

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 缓存一致性风险

**问题**: `getFeatureValue_CACHED_MAY_BE_STALE` 明确表明特性开关值可能过期。

**影响**: 在 `checkRepoForRemoteAccess` 中，如果 `tengu_cobalt_lantern` 开关状态过期，可能导致：
- 用户已启用 Token 同步功能但检查失败
- 或反之，尝试使用未启用的功能

**缓解**: 这是设计权衡，使用缓存以提高性能，接受短暂的不一致。

#### 6.1.2 竞态条件风险

**问题**: `checkBackgroundRemoteSessionEligibility` 中的并行检查：

```typescript
const [needsLogin, hasRemoteEnv, repository] = await Promise.all([
  checkNeedsClaudeAiLogin(),
  checkHasRemoteEnvironment(),
  detectCurrentRepositoryWithHost(),
])
```

在检查执行期间，用户状态（登录状态、环境可用性）可能发生变化。

**影响**: 检查结果可能在返回后立即失效。

**缓解**: 这是接受的风险，实际会话创建时后端会再次验证。

#### 6.1.3 Bundle 模式与 GitHub 检查的互斥

**问题**: 当 `bundleSeedGateOn` 为 `true` 时，完全跳过 GitHub 远程检查：

```typescript
if (!checkIsInGitRepo()) {
  errors.push({ type: 'not_in_git_repo' })
} else if (bundleSeedGateOn) {
  // has .git/, bundle will work — skip remote+app checks
} else if (repository === null) {
  errors.push({ type: 'no_git_remote' })
}
```

**影响**: 如果 Bundle 上传失败，回退路径可能不明确。

### 6.2 边界情况

#### 6.2.1 GitHub Enterprise (GHE) 支持

| 场景 | 行为 |
|------|------|
| GHE 仓库 | `checkGithubAppInstalled` 仅支持 github.com，对 GHE 返回 `false` |
| `teleport.tsx` 处理 | 对 GHE 使用 "乐观" 策略（假设可行），依赖后端验证 |

#### 6.2.2 本地仓库（无远程）

- `checkIsInGitRepo()` → `true`
- `checkHasGitRemote()` → `false`
- Bundle 模式开启时：可通过检查
- Bundle 模式关闭时：返回 `no_git_remote` 错误

#### 6.2.3 策略限制优先

策略检查是第一个执行的检查，如果被阻止，立即返回而不执行其他检查：

```typescript
// Check policy first - if blocked, no need to check other preconditions
if (!isPolicyAllowed('allow_remote_sessions')) {
  errors.push({ type: 'policy_blocked' })
  return errors
}
```

### 6.3 改进建议

#### 6.3.1 增加缓存机制

**建议**: 为 `checkGithubAppInstalled` 和 `checkGithubTokenSynced` 添加短期内存缓存（如 5 分钟）。

**理由**: 在同一 CLI 会话中，这些状态不太可能频繁变化，多次检查会造成不必要的 API 调用。

#### 6.3.2 更细粒度的错误信息

**建议**: `checkRepoForRemoteAccess` 返回更详细的失败原因：

```typescript
interface RemoteAccessResult {
  hasAccess: boolean
  method: RepoAccessMethod
  reason?: 'app_not_installed' | 'token_not_synced' | 'api_error' | 'not_github_repo'
}
```

#### 6.3.3 异步预检

**建议**: 在 CLI 启动时异步预检远程会话资格，将结果缓存供后续命令使用。

**收益**: 用户执行 `/ultrareview` 等命令时响应更快。

#### 6.3.4 GHE 支持完善

**建议**: 为 GHE 实例添加专门的 App 安装检查，或明确文档化 GHE 的 "乐观" 策略行为。

#### 6.3.5 测试覆盖

**当前状态**: 未发现针对 `src/utils/background/remote/` 的单元测试文件。

**建议**: 添加测试覆盖：
- 各种前置条件组合
- API 错误处理路径
- Bundle 模式开关逻辑
- 特性开关交互

---

## 附录: 相关文件清单

### 核心文件
- `src/utils/background/remote/preconditions.ts` (235 行)
- `src/utils/background/remote/remoteSession.ts` (98 行)

### 直接依赖文件
- `src/utils/auth.ts`
- `src/utils/git.ts`
- `src/utils/detectRepository.ts`
- `src/utils/teleport/api.ts`
- `src/utils/teleport/environments.ts`
- `src/services/oauth/client.ts`
- `src/services/policyLimits/index.ts`
- `src/services/analytics/growthbook.ts`

### 调用方文件
- `src/tasks/RemoteAgentTask/RemoteAgentTask.tsx`
- `src/skills/bundled/scheduleRemoteAgents.ts`
- `src/utils/teleport.tsx`
- `src/components/TeleportError.tsx`
- `src/utils/attachments.ts` (类型引用)

---

*文档生成时间: 2026-04-01*  
*研究范围: 代码、配置、测试及必要实现上下文*  
*执行器: kimi (k2p5)*
