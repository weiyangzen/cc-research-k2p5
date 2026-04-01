# 研究文档：src/utils/background

> 研究范围：`src/utils/background` 目录及其直接调用方、被调用方、配置与实现上下文。  
> 执行器：kimi | 模型：k2p5 | 时间：2026-04-01

---

## 1. 场景与职责

`src/utils/background` 目录是 Claude Code CLI 中**远程后台会话（Remote Background Session）准入校验**的集中层。它不承担实际的远程会话生命周期管理（创建、轮询、归档已由 `src/tasks/RemoteAgentTask/RemoteAgentTask.tsx` 和 `src/utils/teleport.tsx` 接管），而是专注于在本地侧回答一个问题：

> **“当前用户/当前仓库/当前环境，是否满足启动一个远程后台会话的前置条件？”**

这里的“远程后台会话”涵盖以下产品形态：
- `--remote` / `--teleport` 远程会话迁移
- `/ultraplan`（Ultraplan）远程计划模式
- `/ultrareview`（Remote Review）远程代码审查
- `autofix-pr`、`background-pr` 等 PR 自动化任务
- `/schedule` 定时远程 Agent（Scheduled Remote Agents）

目录内仅包含两个文件：
- `src/utils/background/remote/preconditions.ts` —— 原子化前置条件检查函数集合
- `src/utils/background/remote/remoteSession.ts` —— 远程后台会话类型定义与统一资格评估入口

> **历史背景**：代码注释明确说明 `RemoteAgentTask` 已取代旧的 `BackgroundRemoteSession` 实现（原 polling 逻辑在 `src/components/tasks/BackgroundTaskStatus.tsx`）。`src/utils/background` 目前作为**遗留类型仓库 + 前置条件检查库**继续存在，并被新的任务框架直接消费。

---

## 2. 功能点目的

### 2.1 preconditions.ts —— 原子前置条件检查

该文件将远程会话所需的本地/网络/权限检查拆分为可复用的原子函数：

| 函数 | 目的 | 阻塞级别 |
|------|------|----------|
| `checkNeedsClaudeAiLogin()` | 验证用户是否已使用 Claude.ai 账号（非 Console API Key）登录，且 OAuth token 有效 | 硬阻塞 |
| `checkIsGitClean()` | 验证当前 git 工作目录是否干净（忽略 untracked），防止 teleport 时本地未提交变更丢失 | 硬阻塞（TeleportError 弹窗） |
| `checkHasRemoteEnvironment()` | 验证用户账号下是否存在至少一个可用的 CCR（Claude Code Remote）环境 | 硬阻塞 |
| `checkIsInGitRepo()` | 验证当前 cwd 是否位于任意 git 仓库内（含本地-only 仓库） | 硬阻塞 |
| `checkHasGitRemote()` | 验证当前仓库是否配置了 origin remote | 硬阻塞（仅在非 bundle 模式） |
| `checkGithubAppInstalled(owner, repo, signal?)` | 向 Claude.ai OAuth API 查询指定仓库是否已安装 Claude GitHub App | 硬阻塞（github.com 仓库） |
| `checkGithubTokenSynced()` | 向 Claude.ai OAuth API 查询用户是否已通过 `/web-setup` 同步了 GitHub 个人 token | 软/硬取决于 feature gate |
| `checkRepoForRemoteAccess(owner, repo)` | **分层聚合检查**：先查 GitHub App，再查 token-sync，返回访问方式或 `none` | 被 schedule 软引用 |

### 2.2 remoteSession.ts —— 统一资格评估

该文件暴露两个核心产物：

1. **`BackgroundRemoteSession` 类型**（遗留）
   - 定义远程会话在本地侧的状态快照：`id`、`command`、`startTime`、`status`（`'starting' \| 'running' \| 'completed' \| 'failed' \| 'killed'`）、`todoList`、`title`、`log`。
   - 目前主要被 `src/utils/attachments.ts` 类型引用（实际运行时 attachments 逻辑中已不直接消费该类型），以及作为 `RemoteAgentTaskState` 的历史前身存在。

2. **`checkBackgroundRemoteSessionEligibility({ skipBundle? })`**
   - 这是所有远程 Agent 任务的**统一硬阻塞入口**。
   - 返回 `BackgroundRemoteSessionPrecondition[]`：空数组表示全部通过；非空数组表示存在失败项，调用方（如 `RemoteAgentTask`）会将其转换为不可恢复的错误提示。

---

## 3. 具体技术实现

### 3.1 关键流程：checkBackgroundRemoteSessionEligibility

```
入口: checkBackgroundRemoteSessionEligibility({ skipBundle = false })
│
├─ 1. 策略检查（同步，最快失败）
│     └─ isPolicyAllowed('allow_remote_sessions')
│        └─ 若被组织策略禁用，直接返回 [{ type: 'policy_blocked' }]
│
├─ 2. 并行三元检查（Promise.all）
│     ├─ checkNeedsClaudeAiLogin()      → needsLogin
│     ├─ checkHasRemoteEnvironment()    → hasRemoteEnv
│     └─ detectCurrentRepositoryWithHost() → repository
│
├─ 3. 登录与环境错误收集
│     ├─ needsLogin      → push 'not_logged_in'
│     └─ !hasRemoteEnv   → push 'no_remote_environment'
│
├─ 4. Bundle Seed Gate 判定
│     └─ bundleSeedGateOn = !skipBundle && (
│           CCR_FORCE_BUNDLE=1
│           || CCR_ENABLE_BUNDLE=1
│           || growthbook: tengu_ccr_bundle_seed_enabled
│        )
│
├─ 5. Git 与 GitHub 检查阶梯
│     ├─ !checkIsInGitRepo()        → push 'not_in_git_repo'
│     ├─ bundleSeedGateOn === true  → 跳过 remote/app 检查（本地 bundle 即可）
│     ├─ repository === null        → push 'no_git_remote'
│     ├─ repository.host === 'github.com'
│     │   └─ await checkGithubAppInstalled(owner, name)
│     │      └─ !installed          → push 'github_app_not_installed'
│     └─ 其他 host（GHE 等）        → 不做 app 检查，直接通过
│
└─ 返回 errors 数组
```

**设计要点**：
- `policy_blocked` 是唯一的**短路返回**；其余错误会尽可能全部收集，方便 UI 一次性展示所有待修复项。
- `bundleSeedGateOn` 是产品关键开关：启用后，CCR 后端可以通过 `git bundle --all` 上传本地工作树，从而**完全摆脱对 GitHub App / GitHub remote 的依赖**，仅需 `.git/` 目录即可。

### 3.2 关键流程：checkGithubAppInstalled

```
输入: owner, repo, abortSignal?
│
├─ 获取 accessToken、orgUUID
│   └─ 任一缺失 → 返回 false（保守失败）
│
├─ 构造 API URL
│   └─ {BASE_API_URL}/api/oauth/organizations/{orgUUID}/code/repos/{owner}/{repo}
│
├─ axios GET (timeout 15s, 支持 AbortSignal)
│   └─ 响应结构: { repo: {...}, status: { app_installed: boolean, relay_enabled: boolean } | null }
│
├─ 200 OK
│   ├─ status != null → 返回 status.app_installed
│   └─ status == null → 返回 false（App 未安装）
│
└─ 异常处理
    ├─ 4xx 错误 → 返回 false（App 未安装或仓库不可访问）
    └─ 其他网络错误 → 记录 debug log，返回 false
```

### 3.3 关键流程：checkGithubTokenSynced

```
输入: 无
│
├─ 获取 accessToken、orgUUID
├─ 构造 API URL
│   └─ {BASE_API_URL}/api/oauth/organizations/{orgUUID}/sync/github/auth
├─ axios GET (timeout 15s)
├─ 判定: response.status === 200 && response.data?.is_authenticated === true
└─ 4xx 同样视为 false
```

### 3.4 关键流程：checkRepoForRemoteAccess（分层聚合）

```
1. 若 checkGithubAppInstalled(owner, repo) 为 true
   → 返回 { hasAccess: true, method: 'github-app' }

2. 否则，若 feature gate `tengu_cobalt_lantern` 开启且 checkGithubTokenSynced() 为 true
   → 返回 { hasAccess: true, method: 'token-sync' }

3. 否则
   → 返回 { hasAccess: false, method: 'none' }
```

该函数被 `/schedule` 技能的 `getPromptForCommand` 使用，用于在 prompt 中向用户展示**软提醒**（setup notes），而不是硬阻断。

### 3.5 数据结构

**BackgroundRemoteSession**（`remoteSession.ts`）
```typescript
export type BackgroundRemoteSession = {
  id: string
  command: string
  startTime: number
  status: 'starting' | 'running' | 'completed' | 'failed' | 'killed'
  todoList: TodoList
  title: string
  type: 'remote_session'
  log: SDKMessage[]
}
```

**BackgroundRemoteSessionPrecondition**（`remoteSession.ts`）
```typescript
export type BackgroundRemoteSessionPrecondition =
  | { type: 'not_logged_in' }
  | { type: 'no_remote_environment' }
  | { type: 'not_in_git_repo' }
  | { type: 'no_git_remote' }
  | { type: 'github_app_not_installed' }
  | { type: 'policy_blocked' }
```

**RepoAccessMethod**（`preconditions.ts`，内部类型）
```typescript
type RepoAccessMethod = 'github-app' | 'token-sync' | 'none'
```

### 3.6 协议与命令

- **HTTP 客户端**：`axios`
- **认证协议**：OAuth 2.0 Bearer Token（Claude.ai 账号体系）
- **API 端点**：
  - GitHub App 检查：`GET /api/oauth/organizations/{orgUUID}/code/repos/{owner}/{repo}`
  - GitHub Token 同步检查：`GET /api/oauth/organizations/{orgUUID}/sync/github/auth`
  - 环境列表：`GET /v1/environment_providers`（由 `fetchEnvironments` 封装）
- **本地命令**：
  - `git status --porcelain -uno`（`checkIsGitClean` 通过 `getIsClean` 间接调用）
  - 目录扫描查找 `.git`（`findGitRoot(getCwd())`）

---

## 4. 关键代码路径与文件引用

### 4.1 本目录文件

| 文件 | 职责 | 行数 |
|------|------|------|
| `src/utils/background/remote/preconditions.ts` | 原子化前置条件检查 + API 调用 | ~235 |
| `src/utils/background/remote/remoteSession.ts` | 类型定义 + 统一资格评估入口 | ~98 |

### 4.2 直接调用方（上游）

| 文件 | 调用内容 | 用途 |
|------|----------|------|
| `src/tasks/RemoteAgentTask/RemoteAgentTask.tsx` | `checkBackgroundRemoteSessionEligibility` | 远程 Agent 任务启动前的硬阻塞检查 |
| `src/skills/bundled/scheduleRemoteAgents.ts` | `checkRepoForRemoteAccess` | `/schedule` 命令的软检查（setup notes） |
| `src/utils/teleport.tsx` | `checkGithubAppInstalled` | `teleportToRemote` 的 GitHub 预检（preflight） |
| `src/components/TeleportError.tsx` | `checkNeedsClaudeAiLogin`, `checkIsGitClean` | Teleport 错误弹窗的本地校验 |
| `src/utils/attachments.ts` | `BackgroundRemoteSession`（类型引用） | 历史遗留的类型导入 |

### 4.3 被调用方（下游依赖）

| 文件 | 提供的功能 | 在本目录中的使用场景 |
|------|------------|----------------------|
| `src/utils/auth.ts` | `checkAndRefreshOAuthTokenIfNeeded`, `getClaudeAIOAuthTokens`, `isClaudeAISubscriber` | 所有需要 OAuth token 的检查 |
| `src/services/oauth/client.ts` | `getOrganizationUUID` | API 请求头构造 |
| `src/constants/oauth.ts` | `getOauthConfig().BASE_API_URL` | API 基础 URL |
| `src/utils/teleport/api.ts` | `getOAuthHeaders` | 请求头构造 |
| `src/utils/teleport/environments.ts` | `fetchEnvironments` | 远程环境存在性检查 |
| `src/utils/detectRepository.ts` | `detectCurrentRepository`, `detectCurrentRepositoryWithHost` | 仓库识别与解析 |
| `src/utils/git.ts` | `findGitRoot`, `getIsClean` | git 目录定位与干净状态检查 |
| `src/utils/cwd.ts` | `getCwd` | 获取当前工作目录 |
| `src/utils/debug.ts` | `logForDebugging` | 调试日志 |
| `src/services/analytics/growthbook.ts` | `getFeatureValue_CACHED_MAY_BE_STALE`, `checkGate_CACHED_OR_BLOCKING` | feature gate 判断（bundle seed、token-sync） |
| `src/services/policyLimits/index.ts` | `isPolicyAllowed` | 组织策略限制检查 |

### 4.4 配置与开关

- **环境变量**：
  - `CCR_FORCE_BUNDLE` — 强制开启 bundle 模式，跳过 GitHub 预检
  - `CCR_ENABLE_BUNDLE` — 启用 bundle 模式
- **GrowthBook Feature Gates**：
  - `tengu_ccr_bundle_seed_enabled` — bundle seed 功能开关
  - `tengu_cobalt_lantern` — GitHub token-sync (`/web-setup`) 功能开关
- **组织策略**：
  - `allow_remote_sessions` — 是否允许远程会话（Policy Limits）

---

## 5. 依赖与外部交互

### 5.1 网络依赖

`preconditions.ts` 中的以下函数会发起同步/异步网络请求：

1. **`checkHasRemoteEnvironment`** → `fetchEnvironments()`
   - 端点：`GET {BASE_API_URL}/v1/environment_providers`
   - 超时：15s
   - 失败处理：catch 后返回 `false`（不抛异常）

2. **`checkGithubAppInstalled`** → `axios.get`
   - 端点：`GET /api/oauth/organizations/{orgUUID}/code/repos/{owner}/{repo}`
   - 超时：15s
   - 支持 `AbortSignal` 取消
   - 失败处理：4xx 视为 `false`，其他错误记录 debug log 后返回 `false`

3. **`checkGithubTokenSynced`** → `axios.get`
   - 端点：`GET /api/oauth/organizations/{orgUUID}/sync/github/auth`
   - 超时：15s
   - 失败处理：同 `checkGithubAppInstalled`

### 5.2 本地系统依赖

- **文件系统**：通过 `findGitRoot(getCwd())` 向上遍历目录树查找 `.git`
- **Git 子进程**：通过 `getIsClean({ ignoreUntracked: true })` 间接调用 `git status --porcelain -uno`
- **缓存**：`detectCurrentRepositoryWithHost` 内部使用 `repositoryWithHostCache`（Map）缓存解析结果

### 5.3 认证依赖

所有网络检查均依赖 Claude.ai OAuth 流程：
- `getClaudeAIOAuthTokens()?.accessToken` 必须存在
- `getOrganizationUUID()` 必须返回非空值
- 任一缺失则保守返回 `false`（对于 app/token 检查）或抛错（对于 `fetchEnvironments`）

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险点 | 严重程度 | 说明 |
|--------|----------|------|
| **网络检查全部保守失败（fail-safe）** | 中 | `checkGithubAppInstalled` 和 `checkGithubTokenSynced` 在任意网络/认证异常时返回 `false`。这会导致用户被错误地提示“GitHub App 未安装”，即使只是临时网络抖动。 |
| **无测试覆盖** | 高 | 整个 `src/utils/background` 目录及其导出函数**没有任何单元测试或集成测试**。`grep` 未找到任何 `*.test.ts` 或 `*.spec.ts` 引用这些函数。 |
| **类型遗留与实现脱节** | 低 | `BackgroundRemoteSession` 类型仍被 `attachments.ts` 引用，但实际运行时逻辑已被 `RemoteAgentTaskState` 取代，存在技术债务。 |
| **GHE 支持不完整** | 中 | `checkBackgroundRemoteSessionEligibility` 对非 `github.com` 的仓库跳过 `github_app_not_installed` 检查；`teleport.tsx` 中则对 GHE 采取“乐观通过”（`ghes_optimistic`）。若后端实际不支持该 GHE 实例，用户会在远程容器启动后才收到 401/403。 |
| **AbortSignal 覆盖不全** | 中 | 仅 `checkGithubAppInstalled` 接收并传递了 `AbortSignal`；`checkBackgroundRemoteSessionEligibility` 本身以及 `checkGithubTokenSynced`、`checkHasRemoteEnvironment` 均不支持取消，长时间阻塞可能影响 UI 响应。 |
| **Policy Limits 与 eligibility 的竞态** | 低 | `isPolicyAllowed('allow_remote_sessions')` 读取的是本地 sessionCache 或磁盘缓存，若策略在会话中途变更，需等待后台轮询（1 小时周期）才能感知。 |

### 6.2 边界情况

- **本地-only 仓库**：当 `bundleSeedGateOn` 为 `true` 时，`not_in_git_repo` 是唯一相关错误；`no_git_remote` 和 `github_app_not_installed` 被跳过。
- **空环境列表**：`checkHasRemoteEnvironment` 返回 `false`，但 `/schedule` 技能会在上层尝试自动创建默认环境（`createDefaultCloudEnvironment`），这与 `checkBackgroundRemoteSessionEligibility` 的硬阻塞行为不一致。
- **API Key 用户**：`isClaudeAISubscriber()` 为 `false` 时，`checkNeedsClaudeAiLogin` 直接返回 `false`，但后续 `fetchEnvironments` 会因缺少 accessToken 而抛错，导致错误信息分层。

### 6.3 改进建议

1. **补充单元测试**
   - 对 `checkBackgroundRemoteSessionEligibility` 的各分支组合进行测试（policy blocked、bundle gate on/off、github.com vs GHE、全部通过）。
   - 对 `checkGithubAppInstalled` 和 `checkGithubTokenSynced` 的 axios mock 测试（200、4xx、5xx、timeout、missing token）。

2. **统一 AbortSignal 支持**
   - 建议将 `AbortSignal` 透传到 `checkBackgroundRemoteSessionEligibility` 及其内部所有异步网络调用，避免用户取消操作后仍继续等待 API 响应。

3. **区分“未知”与“未安装”**
   - 当前 `checkGithubAppInstalled` 在 5xx 或网络错误时也返回 `false`，建议引入 `\{ status: 'unknown' \}` 或抛出可恢复错误，让调用方决定是否降级为 bundle 模式，而不是一律视为未安装。

4. **清理遗留类型**
   - 确认 `attachments.ts` 中 `BackgroundRemoteSession` 的类型引用是否真正必要；若已死代码，应移除导入并考虑将 `BackgroundRemoteSession` 标记为 `@deprecated`。

5. **GHE 预检增强**
   - 考虑在 `checkBackgroundRemoteSessionEligibility` 中对 GHE 仓库也执行某种形式的可达性检查（例如调用后端 `/v1/sessions` 前的轻量 probe），减少“本地通过、远程失败”的体验断层。

6. **错误信息本地化/结构化**
   - `formatPreconditionError` 目前硬编码在 `RemoteAgentTask.tsx` 中。建议将错误文案与类型定义下沉到 `src/utils/background`，使 `scheduleRemoteAgents` 等软检查调用方也能复用一致的提示文案。

---

## 附录：引用速查

```
目录树（本研究范围）
src/utils/background/
└── remote/
    ├── preconditions.ts
    └── remoteSession.ts

核心调用链
RemoteAgentTask.tsx
  └─ checkRemoteAgentEligibility()
      └─ checkBackgroundRemoteSessionEligibility()
          ├─ isPolicyAllowed('allow_remote_sessions')
          ├─ checkNeedsClaudeAiLogin()
          ├─ checkHasRemoteEnvironment()
          ├─ detectCurrentRepositoryWithHost()
          ├─ checkIsInGitRepo()
          └─ checkGithubAppInstalled()

scheduleRemoteAgents.ts
  └─ checkRepoForRemoteAccess()
      ├─ checkGithubAppInstalled()
      └─ checkGithubTokenSynced()

teleport.tsx
  └─ checkGithubAppInstalled() [preflight]

TeleportError.tsx
  ├─ checkNeedsClaudeAiLogin()
  └─ checkIsGitClean()
```
