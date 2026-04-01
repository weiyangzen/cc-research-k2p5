# src/commands/review 目录深度研究文档

## 1. 场景与职责

### 1.1 模块定位

`src/commands/review` 目录实现了 Claude Code 的代码审查功能，包含两个主要命令：

- **`/review`**：本地代码审查命令，基于 prompt 类型，调用本地模型进行 PR 审查
- **`/ultrareview`**：远程代码审查命令（又称 "bughunter"），通过 teleport 到云端执行深度代码审查

### 1.2 业务场景

| 场景 | 命令 | 说明 |
|------|------|------|
| 快速本地审查 | `/review [PR#]` | 使用本地模型分析 PR，适合快速反馈 |
| 深度远程审查 | `/ultrareview [PR#]` | 在云端运行专业审查流程，10-20分钟，自动发现潜在 Bug |
| 分支审查 | `/ultrareview` | 不传 PR 号时，审查当前分支相对于 base 的改动 |

### 1.3 核心职责

1. **本地审查**：生成 prompt 让本地模型执行代码审查
2. **远程审查启动**：检查配额、权限、前置条件，启动云端审查会话
3. **计费管理**：处理免费额度、Extra Usage 计费确认
4. **结果轮询**：通过 RemoteAgentTask 轮询云端会话，获取审查结果
5. **进度展示**：实时显示审查阶段（finding/verifying/synthesizing）和 Bug 统计

---

## 2. 功能点目的

### 2.1 文件功能矩阵

| 文件 | 类型 | 核心目的 |
|------|------|----------|
| `review.ts` | Command 定义 | 注册 `/review` 和 `/ultrareview` 命令，配置命令元数据 |
| `ultrareviewEnabled.ts` | Feature Gate | 通过 GrowthBook 控制 `/ultrareview` 功能开关 |
| `ultrareviewCommand.tsx` | LocalJSX 命令 | 处理 `/ultrareview` 命令调用流程，包括计费确认和远程启动 |
| `reviewRemote.ts` | 远程逻辑核心 | 配额检查、远程会话创建、参数处理、环境变量配置 |
| `UltrareviewOverageDialog.tsx` | React 组件 | 免费额度用尽后的 Extra Usage 计费确认对话框 |

### 2.2 功能流程图

```
用户输入 /ultrareview [PR#]
    │
    ▼
┌─────────────────────────────────────┐
│ ultrareviewCommand.tsx:call()       │
│ 1. 调用 checkOverageGate()          │
└─────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────┐
│ reviewRemote.ts:checkOverageGate()  │
│ - 检查 Team/Enterprise 订阅         │
│ - 获取免费额度 quota                │
│ - 检查 Extra Usage 启用状态         │
│ - 检查余额                          │
└─────────────────────────────────────┘
    │
    ├── 未启用 Extra Usage ──→ 返回错误提示
    ├── 余额不足 ────────────→ 返回错误提示
    ├── 需要确认计费 ────────→ 显示 UltrareviewOverageDialog
    └── 可以直接继续 ────────→ 调用 launchAndDone()
                                    │
                                    ▼
                    ┌─────────────────────────────────────┐
                    │ reviewRemote.ts:launchRemoteReview()│
                    │ 1. 检查远程会话前置条件              │
                    │ 2. 解析 PR# 或分支模式               │
                    │ 3. 调用 teleportToRemote()           │
                    │ 4. 注册 RemoteAgentTask              │
                    └─────────────────────────────────────┘
                                    │
                                    ▼
                    ┌─────────────────────────────────────┐
                    │ RemoteAgentTask.tsx                 │
                    │ 1. 轮询远程会话事件                  │
                    │ 2. 解析 <remote-review> 标签         │
                    │ 3. 解析 <remote-review-progress>     │
                    │ 4. 发送任务完成通知                  │
                    └─────────────────────────────────────┘
```

---

## 3. 具体技术实现

### 3.1 关键数据结构与类型

#### 3.1.1 OverageGate（计费门控）

```typescript
// src/commands/review/reviewRemote.ts
export type OverageGate =
  | { kind: 'proceed'; billingNote: string }
  | { kind: 'not-enabled' }
  | { kind: 'low-balance'; available: number }
  | { kind: 'needs-confirm' }
```

#### 3.1.2 RemoteAgentTaskState（远程任务状态）

```typescript
// src/tasks/RemoteAgentTask/RemoteAgentTask.tsx
export type RemoteAgentTaskState = TaskStateBase & {
  type: 'remote_agent'
  remoteTaskType: RemoteTaskType  // 'ultrareview' | 'ultraplan' | ...
  sessionId: string
  command: string
  title: string
  isRemoteReview?: boolean
  reviewProgress?: {
    stage?: 'finding' | 'verifying' | 'synthesizing'
    bugsFound: number
    bugsVerified: number
    bugsRefuted: number
  }
  // ... 其他字段
}
```

#### 3.1.3 UltrareviewQuotaResponse（配额响应）

```typescript
// src/services/api/ultrareviewQuota.ts
export type UltrareviewQuotaResponse = {
  reviews_used: number
  reviews_limit: number
  reviews_remaining: number
  is_overage: boolean
}
```

### 3.2 关键流程实现

#### 3.2.1 配额检查流程（checkOverageGate）

```typescript
// src/commands/review/reviewRemote.ts:52-113
export async function checkOverageGate(): Promise<OverageGate> {
  // 1. Team/Enterprise 订阅直接通过
  if (isTeamSubscriber() || isEnterpriseSubscriber()) {
    return { kind: 'proceed', billingNote: '' }
  }

  // 2. 并行获取配额和使用情况
  const [quota, utilization] = await Promise.all([
    fetchUltrareviewQuota(),
    fetchUtilization().catch(() => null),
  ])

  // 3. 有免费额度直接通过
  if (quota?.reviews_remaining > 0) {
    return {
      kind: 'proceed',
      billingNote: ` This is free ultrareview ${quota.reviews_used + 1} of ${quota.reviews_limit}.`,
    }
  }

  // 4. 检查 Extra Usage 启用状态和余额
  const extraUsage = utilization?.extra_usage
  if (!extraUsage?.is_enabled) {
    return { kind: 'not-enabled' }
  }
  
  const available = extraUsage.monthly_limit === null 
    ? Infinity 
    : extraUsage.monthly_limit - (extraUsage.used_credits ?? 0)
    
  if (available < 10) {
    return { kind: 'low-balance', available }
  }

  // 5. 需要用户确认
  if (!sessionOverageConfirmed) {
    return { kind: 'needs-confirm' }
  }

  return { kind: 'proceed', billingNote: ' This review bills as Extra Usage.' }
}
```

#### 3.2.2 远程审查启动流程（launchRemoteReview）

```typescript
// src/commands/review/reviewRemote.ts:128-316
export async function launchRemoteReview(
  args: string,
  context: ToolUseContext,
  billingNote?: string,
): Promise<ContentBlockParam[] | null> {
  // 1. 检查远程会话前置条件
  const eligibility = await checkRemoteAgentEligibility()
  if (!eligibility.eligible) {
    // 过滤掉 no_remote_environment（合成环境不需要）
    const blockers = eligibility.errors.filter(
      e => e.type !== 'no_remote_environment'
    )
    if (blockers.length > 0) {
      return [{ type: 'text', text: `Ultrareview cannot launch:\n${reasons}` }]
    }
  }

  // 2. 判断 PR 模式或分支模式
  const prNumber = args.trim()
  const isPrNumber = /^\d+$/.test(prNumber)

  // 3. 合成 code_review 环境 ID（无需每个 org 单独配置）
  const CODE_REVIEW_ENV_ID = 'env_011111111111111111111113'

  // 4. 配置 bughunter 环境变量
  const commonEnvVars = {
    BUGHUNTER_DRY_RUN: '1',
    BUGHUNTER_FLEET_SIZE: String(posInt(raw?.fleet_size, 5, 20)),
    BUGHUNTER_MAX_DURATION: String(posInt(raw?.max_duration_minutes, 10, 25)),
    BUGHUNTER_AGENT_TIMEOUT: String(posInt(raw?.agent_timeout_seconds, 600, 1800)),
    BUGHUNTER_TOTAL_WALLCLOCK: String(posInt(raw?.total_wallclock_minutes, 22, 27)),
  }

  if (isPrNumber) {
    // PR 模式：使用 refs/pull/N/head
    session = await teleportToRemote({
      initialMessage: null,
      description: `ultrareview: ${repo.owner}/${repo.name}#${prNumber}`,
      branchName: `refs/pull/${prNumber}/head`,
      environmentId: CODE_REVIEW_ENV_ID,
      environmentVariables: {
        BUGHUNTER_PR_NUMBER: prNumber,
        BUGHUNTER_REPOSITORY: `${repo.owner}/${repo.name}`,
        ...commonEnvVars,
      },
    })
  } else {
    // 分支模式：打包工作目录，计算 merge-base
    const mergeBaseSha = await getMergeBase(baseBranch, 'HEAD')
    // 检查空 diff
    const diffStat = await getDiffStat(mergeBaseSha)
    if (!diffStat) {
      return [{ type: 'text', text: 'No changes against the base branch' }]
    }
    
    session = await teleportToRemote({
      useBundle: true,  // 打包本地改动
      environmentId: CODE_REVIEW_ENV_ID,
      environmentVariables: {
        BUGHUNTER_BASE_BRANCH: mergeBaseSha,
        ...commonEnvVars,
      },
    })
  }

  // 5. 注册远程任务
  registerRemoteAgentTask({
    remoteTaskType: 'ultrareview',
    session,
    command,
    context,
    isRemoteReview: true,
  })

  return [{ type: 'text', text: `Ultrareview launched for ${target}...` }]
}
```

#### 3.2.3 远程任务轮询与结果提取

```typescript
// src/tasks/RemoteAgentTask/RemoteAgentTask.tsx:538-799
function startRemoteSessionPolling(taskId: string, context: TaskContext): () => void {
  const POLL_INTERVAL_MS = 1000
  const REMOTE_REVIEW_TIMEOUT_MS = 30 * 60 * 1000  // 30分钟超时
  const STABLE_IDLE_POLLS = 5  // 连续5次 idle 才认为完成

  const poll = async (): Promise<void> => {
    // 1. 获取远程会话事件
    const response = await pollRemoteSessionEvents(task.sessionId, lastEventId)
    
    // 2. 追加输出到任务日志
    if (response.newEvents.length > 0) {
      appendTaskOutput(taskId, deltaText)
    }

    // 3. 检查会话是否已归档
    if (response.sessionStatus === 'archived') {
      updateTaskState(taskId, context.setAppState, { status: 'completed' })
      enqueueRemoteNotification(taskId, task.title, 'completed', context.setAppState)
      return
    }

    // 4. 解析审查进度（来自 orchestrator 的心跳）
    if (task.isRemoteReview && logGrew) {
      for (const ev of response.newEvents) {
        if (ev.type === 'system' && (ev.subtype === 'hook_progress' || ev.subtype === 'hook_response')) {
          // 解析 <remote-review-progress> 标签
          const progress = parseReviewProgress(ev.stdout)
          newProgress = {
            stage: p.stage,
            bugsFound: p.bugs_found ?? 0,
            bugsVerified: p.bugs_verified ?? 0,
            bugsRefuted: p.bugs_refuted ?? 0,
          }
        }
      }
    }

    // 5. 检查是否完成（有 review 内容或超时）
    if (task.isRemoteReview && logGrew && cachedReviewContent === null) {
      cachedReviewContent = extractReviewTagFromLog(response.newEvents)
    }

    // 6. 完成处理
    if (cachedReviewContent) {
      enqueueRemoteReviewNotification(taskId, cachedReviewContent, context.setAppState)
      return  // 停止轮询
    }

    // 7. 超时处理
    if (Date.now() - task.pollStartedAt > REMOTE_REVIEW_TIMEOUT_MS) {
      enqueueRemoteReviewFailureNotification(taskId, 'timeout', context.setAppState)
      return
    }

    // 继续轮询
    setTimeout(poll, POLL_INTERVAL_MS)
  }
}
```

### 3.3 协议与通信

#### 3.3.1 远程审查结果协议

使用 XML 标签在远程会话输出中嵌入审查结果：

```xml
<!-- 最终审查结果 -->
<remote-review>
{
  "findings": [
    {"file": "src/foo.ts", "line": 42, "severity": "high", "description": "..."}
  ]
}
</remote-review>

<!-- 进度心跳（每 ~10 秒） -->
<remote-review-progress>
{
  "stage": "verifying",
  "bugs_found": 5,
  "bugs_verified": 3,
  "bugs_refuted": 1
}
</remote-review-progress>
```

#### 3.3.2 任务通知协议

```xml
<task-notification>
  <task-id>task_xxx</task-id>
  <task-type>remote_agent</task-type>
  <output-file>/path/to/output</output-file>
  <status>completed</status>
  <summary>Remote review completed</summary>
</task-notification>
The remote review produced the following findings:
[审查内容]
```

---

## 4. 关键代码路径与文件引用

### 4.1 调用链路

```
用户输入 /ultrareview
    │
    ├──→ src/commands.ts:40
    │    import review, { ultrareview } from './commands/review.js'
    │
    ├──→ src/commands/review.ts:48-54
    │    const ultrareview: Command = {
    │      type: 'local-jsx',
    │      name: 'ultrareview',
    │      isEnabled: () => isUltrareviewEnabled(),
    │      load: () => import('./review/ultrareviewCommand.js'),
    │    }
    │
    ├──→ src/commands/review/ultrareviewCommand.tsx:28
    │    export const call: LocalJSXCommandCall = async (onDone, context, args) => {
    │      const gate = await checkOverageGate()
    │      // ... 处理不同 gate 状态
    │    }
    │
    ├──→ src/commands/review/reviewRemote.ts:52
    │    export async function checkOverageGate(): Promise<OverageGate>
    │
    ├──→ src/commands/review/reviewRemote.ts:128
    │    export async function launchRemoteReview(...)
    │
    ├──→ src/utils/teleport.tsx:730
    │    export async function teleportToRemote(options): Promise<...>
    │
    └──→ src/tasks/RemoteAgentTask/RemoteAgentTask.tsx:386
         export function registerRemoteAgentTask(options): {...}
```

### 4.2 核心文件清单

| 文件路径 | 行数 | 职责 |
|----------|------|------|
| `src/commands/review.ts` | 57 | 命令定义与注册 |
| `src/commands/review/ultrareviewEnabled.ts` | 14 | GrowthBook 功能开关 |
| `src/commands/review/ultrareviewCommand.tsx` | 58 | JSX 命令入口，计费确认流程 |
| `src/commands/review/reviewRemote.ts` | 316 | 远程审查核心逻辑 |
| `src/commands/review/UltrareviewOverageDialog.tsx` | 96 | Extra Usage 确认对话框 |
| `src/tasks/RemoteAgentTask/RemoteAgentTask.tsx` | 856 | 远程任务生命周期管理 |
| `src/components/tasks/RemoteSessionProgress.tsx` | 243 | 审查进度 UI 组件 |
| `src/services/api/ultrareviewQuota.ts` | 38 | 配额 API 客户端 |
| `src/services/api/usage.ts` | 63 | 使用情况 API 客户端 |
| `src/utils/teleport.tsx` | 1226 | Teleport 会话创建与管理 |
| `src/utils/background/remote/remoteSession.ts` | 98 | 远程会话前置条件检查 |
| `src/utils/background/remote/preconditions.ts` | 235 | 详细前置条件检查实现 |
| `src/constants/xml.ts` | 86 | XML 标签常量定义 |

---

## 5. 依赖与外部交互

### 5.1 内部依赖图谱

```
src/commands/review/
├── ultrareviewCommand.tsx
│   ├── ../../types/command.js (LocalJSXCommandCall, LocalJSXCommandOnDone)
│   ├── ./reviewRemote.js (checkOverageGate, confirmOverage, launchRemoteReview)
│   └── ./UltrareviewOverageDialog.js
│
├── reviewRemote.ts
│   ├── @anthropic-ai/sdk/resources/messages.js (ContentBlockParam)
│   ├── ../../services/analytics/growthbook.js (getFeatureValue_CACHED_MAY_BE_STALE)
│   ├── ../../services/analytics/index.js (logEvent)
│   ├── ../../services/api/ultrareviewQuota.js (fetchUltrareviewQuota)
│   ├── ../../services/api/usage.js (fetchUtilization)
│   ├── ../../Tool.js (ToolUseContext)
│   ├── ../../tasks/RemoteAgentTask/RemoteAgentTask.js
│   │   ├── checkRemoteAgentEligibility
│   │   ├── formatPreconditionError
│   │   ├── getRemoteTaskSessionUrl
│   │   └── registerRemoteAgentTask
│   ├── ../../utils/auth.js (isEnterpriseSubscriber, isTeamSubscriber)
│   ├── ../../utils/detectRepository.js (detectCurrentRepositoryWithHost)
│   ├── ../../utils/execFileNoThrow.js
│   ├── ../../utils/git.js (getDefaultBranch, gitExe)
│   └── ../../utils/teleport.js (teleportToRemote)
│
├── ultrareviewEnabled.ts
│   └── ../../services/analytics/growthbook.js
│
└── UltrareviewOverageDialog.tsx
    ├── react
    ├── ../../components/CustomSelect/select.js
    ├── ../../components/design-system/Dialog.js
    └── ../../ink.js (Box, Text)
```

### 5.2 外部 API 交互

| API | 用途 | 端点 |
|-----|------|------|
| Claude.ai Sessions API | 创建远程审查会话 | `POST /v1/sessions` |
| Claude.ai Events API | 轮询会话事件 | `GET /v1/sessions/{id}/events` |
| Claude.ai Archive API | 归档会话 | `POST /v1/sessions/{id}/archive` |
| Claude.ai Quota API | 获取 ultrareview 配额 | `GET /v1/ultrareview/quota` |
| Claude.ai Usage API | 获取 Extra Usage 状态 | `GET /api/oauth/usage` |
| Claude.ai Repo API | 检查 GitHub App 安装 | `GET /api/oauth/organizations/{org}/code/repos/{owner}/{repo}` |

### 5.3 GrowthBook Feature Flags

| Flag | 用途 | 默认值 |
|------|------|--------|
| `tengu_review_bughunter_config` | 控制 ultrareview 功能开关、bughunter 参数配置 | `{enabled: false}` |
| `tengu_ccr_bundle_seed_enabled` | 控制 git bundle 模式启用 | false |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 超时风险

- **30分钟轮询超时**：`REMOTE_REVIEW_TIMEOUT_MS = 30 * 60 * 1000`
  - 大型 PR 审查可能超时
  - 位置：`src/tasks/RemoteAgentTask/RemoteAgentTask.tsx:541`

- **API 调用超时**：
  - 配额获取：5秒 (`src/services/api/ultrareviewQuota.ts:30`)
  - 事件轮询：30秒 (`src/utils/teleport.tsx:667`)

#### 6.1.2 配额与计费风险

- **免费额度耗尽**：需要用户确认 Extra Usage 计费
- **余额不足检查**：`available < 10` 美元时阻止启动
- **会话级确认状态**：`sessionOverageConfirmed` 变量，一次确认后同会话不再提示

#### 6.1.3 前置条件失败

| 错误类型 | 触发条件 | 用户提示 |
|----------|----------|----------|
| `not_logged_in` | 未登录 Claude.ai | "Please run /login..." |
| `no_remote_environment` | 无云端环境 | "No cloud environment available..." |
| `not_in_git_repo` | 不在 git 仓库中 | "Background tasks require a git repository..." |
| `no_git_remote` | 无 GitHub remote | "Background tasks require a GitHub remote..." |
| `github_app_not_installed` | 未安装 GitHub App | "The Claude GitHub app must be installed..." |
| `policy_blocked` | 组织策略禁用 | "Remote sessions are disabled by your organization's policy..." |

#### 6.1.4 竞态条件

- **轮询与 Kill 竞态**：`updateTaskState` 中检查 `raceTerminated` 防止状态覆盖
- **重复通知**：`markTaskNotified` 原子操作防止重复发送通知

### 6.2 边界情况

#### 6.2.1 PR 模式 vs 分支模式

| 场景 | 参数 | 行为 |
|------|------|------|
| PR 模式 | `args` 是纯数字 | 使用 `refs/pull/N/head`，需要 GitHub App |
| 分支模式 | `args` 为空或非数字 | 打包本地工作目录，使用 merge-base |

#### 6.2.2 空 diff 处理

```typescript
// reviewRemote.ts:255-268
const { stdout: diffStat, code: diffCode } = await execFileNoThrow(
  gitExe(),
  ['diff', '--shortstat', mergeBaseSha],
)
if (diffCode === 0 && !diffStat.trim()) {
  return [
    {
      type: 'text',
      text: `No changes against the ${baseBranch} fork point. Make some commits or stage files first.`,
    },
  ]
}
```

#### 6.2.3 Bundle 大小限制

- 打包失败时返回特定错误消息
- 提示用户使用 PR 模式：`"Repo is too large. Push a PR and use \`/ultrareview <PR#>\` instead."`

### 6.3 改进建议

#### 6.3.1 可观测性改进

1. **增加详细指标**：
   - 各阶段耗时统计（finding/verifying/synthesizing）
   - Bug 发现率、验证成功率
   - 不同仓库规模的审查成功率

2. **增强日志**：
   - 当前日志依赖 `logEvent` 和 `logForDebugging`
   - 建议增加结构化日志，便于分析失败模式

#### 6.3.2 用户体验改进

1. **进度预估**：
   - 基于历史数据提供剩余时间预估
   - 当前仅显示阶段和计数

2. **失败重试**：
   - 当前失败后需要用户手动重试
   - 可考虑自动重试机制（如网络瞬断）

3. **增量审查**：
   - 支持仅审查新增 commit，避免全量重审

#### 6.3.3 技术债务

1. **TODO 项**：
   - `reviewRemote.ts:7-9`：待实现 `useBundleMode` 以支持本地未提交状态捕获
   - `RemoteAgentTask.tsx:459`：待将 ExitPlanModeScanner 整合到主轮询器

2. **代码组织**：
   - `reviewRemote.ts` 316 行，职责较多，可考虑拆分
   - 配额检查、会话创建、参数构建可分离

#### 6.3.4 安全考虑

1. **环境变量传递**：
   - `CLAUDE_CODE_OAUTH_TOKEN` 自动注入到远程环境
   - 需要确保远程环境隔离性

2. **Bundle 安全**：
   - 本地工作目录打包上传
   - 需要确保传输加密和临时文件清理

---

## 7. 附录

### 7.1 环境变量

| 变量 | 用途 | 来源 |
|------|------|------|
| `BUGHUNTER_DRY_RUN` | 启用 bughunter 干运行模式 | 硬编码 '1' |
| `BUGHUNTER_FLEET_SIZE` | Agent 集群大小 | GrowthBook 配置 |
| `BUGHUNTER_MAX_DURATION` | 最大持续时间（分钟） | GrowthBook 配置 |
| `BUGHUNTER_AGENT_TIMEOUT` | Agent 超时（秒） | GrowthBook 配置 |
| `BUGHUNTER_TOTAL_WALLCLOCK` | 总墙钟时间限制（分钟） | GrowthBook 配置 |
| `BUGHUNTER_PR_NUMBER` | PR 号（PR 模式） | 用户输入 |
| `BUGHUNTER_REPOSITORY` | 仓库名（PR 模式） | 自动检测 |
| `BUGHUNTER_BASE_BRANCH` | Base commit SHA（分支模式） | git merge-base |
| `BUGHUNTER_DEV_BUNDLE_B64` | 开发调试用 bundle | 环境变量 |
| `CCR_FORCE_BUNDLE` | 强制使用 bundle 模式 | 环境变量 |
| `CCR_ENABLE_BUNDLE` | 启用 bundle 模式 | 环境变量 + GrowthBook |

### 7.2 相关文档链接

- Claude Code on the Web 文档：`https://code.claude.com/docs/en/claude-code-on-the-web`
- Billing 设置：`https://claude.ai/settings/billing`
- GitHub App 安装：`https://github.com/apps/claude/installations/new`

---

*文档生成时间：2026-03-31*
*研究范围：src/commands/review 及其直接依赖*
