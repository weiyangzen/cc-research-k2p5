# Teleport 功能深度研究文档

## 1. 场景与职责

### 1.1 功能定位

Teleport 是 Claude Code CLI 中用于**远程会话管理**的核心功能，实现本地 CLI 与 Claude Code Remote (CCR) 云端环境之间的双向会话流转：

1. **Teleport to Remote** (`--remote`): 将本地会话上下文推送到云端 CCR 环境，创建远程会话
2. **Teleport Resume** (`--teleport [sessionId]`): 从云端 CCR 环境恢复会话到本地 CLI

### 1.2 使用场景

| 场景 | 命令 | 说明 |
|------|------|------|
| 创建远程会话 | `claude --remote "任务描述"` | 在云端创建新会话，本地继续工作 |
| 恢复指定会话 | `claude --teleport <session-id>` | 恢复特定的远程会话到本地 |
| 交互式恢复 | `claude --teleport` | 打开会话选择器，交互式选择要恢复的会话 |
| 从 PR 创建 | `claude --from-pr <url>` | 基于 PR 创建远程评审会话 |

### 1.3 核心价值

- **跨设备工作流**: 在桌面和云端环境之间无缝切换
- **长时间运行任务**: 将耗时任务 offload 到云端
- **团队协作**: 共享会话状态，支持多人协作
- **GitHub 集成**: 自动关联 PR、分支和代码仓库

---

## 2. 功能点目的

### 2.1 主要功能模块

```
┌─────────────────────────────────────────────────────────────────┐
│                      Teleport 功能架构                           │
├─────────────────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐  │
│  │   CLI 入口   │  │  会话恢复    │  │    远程会话创建      │  │
│  │  --teleport  │  │  --teleport  │  │     --remote         │  │
│  │  --remote    │  │  <sessionId> │  │                      │  │
│  └──────┬───────┘  └──────┬───────┘  └──────────┬───────────┘  │
│         │                 │                     │              │
│         └─────────────────┼─────────────────────┘              │
│                           ▼                                    │
│  ┌──────────────────────────────────────────────────────────┐ │
│  │                  Teleport 核心逻辑层                      │ │
│  │  ┌────────────┐ ┌────────────┐ ┌──────────────────────┐  │ │
│  │  │  前置检查  │ │  Git 操作  │ │    API 通信          │  │ │
│  │  │  认证/状态 │ │  分支切换  │ │  Sessions API        │  │ │
│  │  └────────────┘ └────────────┘ └──────────────────────┘  │ │
│  └──────────────────────────────────────────────────────────┘ │
│                           │                                    │
│                           ▼                                    │
│  ┌──────────────────────────────────────────────────────────┐ │
│  │                   UI 组件层                               │ │
│  │  TeleportProgress / TeleportError / TeleportStash        │ │
│  │  TeleportResumeWrapper / TeleportRepoMismatchDialog      │ │
│  └──────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 功能点详细说明

#### 2.2.1 会话恢复 (Teleport Resume)

**目的**: 将云端 CCR 会话恢复到本地 CLI 环境

**关键流程**:
1. 验证用户 OAuth 认证状态
2. 获取会话元数据（分支、仓库、状态）
3. 验证本地仓库与会话仓库匹配
4. 获取会话日志（消息历史）
5. 切换 Git 分支
6. 恢复消息上下文到本地 REPL

**文件**: `src/utils/teleport.tsx` - `teleportResumeCodeSession()`

#### 2.2.2 远程会话创建 (Teleport to Remote)

**目的**: 将本地上下文推送到云端，创建新的 CCR 会话

**关键流程**:
1. 验证 OAuth 认证
2. 生成会话标题和分支名（使用 Haiku 模型）
3. 检测 Git 仓库状态
4. 选择源模式：GitHub Clone vs Git Bundle
5. 创建远程会话（调用 Sessions API）
6. 返回会话 ID 和 URL

**文件**: `src/utils/teleport.tsx` - `teleportToRemote()`

#### 2.2.3 Git Bundle 模式

**目的**: 支持没有 GitHub 远程的本地仓库

**流程**:
1. `git stash create` 捕获工作区更改
2. `git bundle create --all` 打包整个仓库
3. 上传到 Files API
4. CCR 从 bundle 克隆而非 GitHub

**文件**: `src/utils/teleport/gitBundle.ts`

---

## 3. 具体技术实现

### 3.1 关键数据类型

#### 3.1.1 会话资源类型 (`src/utils/teleport/api.ts`)

```typescript
// 会话状态
export type SessionStatus = 'requires_action' | 'running' | 'idle' | 'archived'

// Git 源配置
export type GitSource = {
  type: 'git_repository'
  url: string
  revision?: string | null
  allow_unrestricted_git_push?: boolean
}

// 会话上下文
export type SessionContext = {
  sources: SessionContextSource[]
  cwd: string
  outcomes: Outcome[] | null
  custom_system_prompt: string | null
  append_system_prompt: string | null
  model: string | null
  seed_bundle_file_id?: string  // Git bundle 文件 ID
  github_pr?: { owner: string; repo: string; number: number }
  reuse_outcome_branches?: boolean
}

// 会话资源（API 响应）
export type SessionResource = {
  type: 'session'
  id: string
  title: string | null
  session_status: SessionStatus
  environment_id: string
  created_at: string
  updated_at: string
  session_context: SessionContext
}
```

#### 3.1.2 Teleport 结果类型

```typescript
// 远程响应
export type TeleportRemoteResponse = {
  log: Message[]
  branch?: string
}

// 进度步骤
export type TeleportProgressStep = 
  | 'validating' 
  | 'fetching_logs' 
  | 'fetching_branch' 
  | 'checking_out' 
  | 'done'

// 仓库验证结果
export type RepoValidationResult = {
  status: 'match' | 'mismatch' | 'not_in_repo' | 'no_repo_required' | 'error'
  sessionRepo?: string
  currentRepo?: string | null
  sessionHost?: string
  currentHost?: string
  errorMessage?: string
}
```

### 3.2 关键流程实现

#### 3.2.1 会话恢复完整流程

```typescript
// src/utils/teleport.tsx
export async function teleportResumeCodeSession(
  sessionId: string, 
  onProgress?: TeleportProgressCallback
): Promise<TeleportRemoteResponse> {
  // 1. 检查远程会话策略权限
  if (!isPolicyAllowed('allow_remote_sessions')) {
    throw new Error("Remote sessions are disabled...")
  }

  // 2. 获取 OAuth Token
  const accessToken = getClaudeAIOAuthTokens()?.accessToken
  if (!accessToken) {
    throw new Error('Claude Code web sessions require authentication...')
  }

  // 3. 获取组织 UUID
  const orgUUID = await getOrganizationUUID()
  
  // 4. 验证仓库匹配
  onProgress?.('validating')
  const sessionData = await fetchSession(sessionId)
  const repoValidation = await validateSessionRepository(sessionData)
  
  // 5. 处理仓库验证结果
  switch (repoValidation.status) {
    case 'match':
    case 'no_repo_required':
      break  // 继续恢复
    case 'not_in_repo':
    case 'mismatch':
      throw new TeleportOperationError(...)  // 显示错误
  }
  
  // 6. 获取会话日志
  return await teleportFromSessionsAPI(sessionId, orgUUID, accessToken, onProgress, sessionData)
}
```

#### 3.2.2 会话日志获取（双端点策略）

```typescript
// src/utils/teleport.tsx
export async function teleportFromSessionsAPI(...): Promise<TeleportRemoteResponse> {
  onProgress?.('fetching_logs')
  
  // 策略：先尝试 v2 端点，失败则回退到 session-ingress
  let logs = await getTeleportEvents(sessionId, accessToken, orgUUID)
  if (logs === null) {
    logs = await getSessionLogsViaOAuth(sessionId, accessToken, orgUUID)
  }
  
  // 过滤消息（排除 sidechain 消息）
  const messages = logs.filter(entry => 
    isTranscriptMessage(entry) && !entry.isSidechain
  ) as Message[]
  
  // 提取分支信息
  const branch = sessionData ? getBranchFromSession(sessionData) : undefined
  
  return { log: messages, branch }
}
```

#### 3.2.3 Git Bundle 创建流程

```typescript
// src/utils/teleport/gitBundle.ts
export async function createAndUploadGitBundle(
  config: FilesApiConfig,
  opts?: { cwd?: string; signal?: AbortSignal }
): Promise<BundleUploadResult> {
  // 1. 清理残留引用
  for (const ref of ['refs/seed/stash', 'refs/seed/root']) {
    await execFileNoThrowWithCwd(gitExe(), ['update-ref', '-d', ref], { cwd: gitRoot })
  }
  
  // 2. 检查空仓库
  const refCheck = await execFileNoThrowWithCwd(
    gitExe(), ['for-each-ref', '--count=1', 'refs/'], { cwd: gitRoot }
  )
  if (refCheck.stdout.trim() === '') {
    return { success: false, error: 'Repository has no commits yet', failReason: 'empty_repo' }
  }
  
  // 3. 创建 stash（捕获工作区更改）
  const stashResult = await execFileNoThrowWithCwd(
    gitExe(), ['stash', 'create'], { cwd: gitRoot }
  )
  const hasWip = stashResult.code === 0 && stashResult.stdout.trim() !== ''
  if (hasWip) {
    await execFileNoThrowWithCwd(
      gitExe(), ['update-ref', 'refs/seed/stash', wipStashSha], { cwd: gitRoot }
    )
  }
  
  // 4. 创建 bundle（带降级策略）
  // --all → HEAD → squashed-root
  const bundle = await _bundleWithFallback(gitRoot, bundlePath, maxBytes, hasWip, opts?.signal)
  
  // 5. 上传到 Files API
  const upload = await uploadFile(bundlePath, '_source_seed.bundle', config, { signal: opts?.signal })
  
  // 6. 清理
  await unlink(bundlePath)
  await execFileNoThrowWithCwd(gitExe(), ['update-ref', '-d', 'refs/seed/stash'], { cwd: gitRoot })
  
  return { success: true, fileId: upload.fileId, ... }
}
```

### 3.3 API 协议

#### 3.3.1 Sessions API 端点

| 端点 | 方法 | 用途 |
|------|------|------|
| `/v1/sessions` | GET | 列出所有会话 |
| `/v1/sessions` | POST | 创建新会话 |
| `/v1/sessions/{id}` | GET | 获取会话详情 |
| `/v1/sessions/{id}` | PATCH | 更新会话标题 |
| `/v1/sessions/{id}/events` | GET | 获取会话事件 |
| `/v1/sessions/{id}/events` | POST | 发送事件到会话 |
| `/v1/sessions/{id}/archive` | POST | 归档会话 |
| `/v1/code/sessions/{id}/teleport-events` | GET | 获取 teleport 事件（v2） |
| `/v1/session_ingress/session/{id}` | GET | 获取会话日志（旧版） |
| `/v1/environment_providers` | GET | 获取可用环境 |

#### 3.3.2 请求头规范

```typescript
const headers = {
  'Authorization': `Bearer ${accessToken}`,
  'Content-Type': 'application/json',
  'anthropic-version': '2023-06-01',
  'anthropic-beta': 'ccr-byoc-2025-07-29',
  'x-organization-uuid': orgUUID
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心实现文件

| 文件 | 职责 | 关键导出 |
|------|------|----------|
| `src/commands/teleport/index.js` | 命令入口（已废弃，占位符） | stub command |
| `src/utils/teleport.tsx` | Teleport 核心逻辑 | `teleportResumeCodeSession`, `teleportToRemote`, `teleportWithProgress` |
| `src/utils/teleport/api.ts` | Sessions API 客户端 | `fetchSession`, `fetchCodeSessionsFromSessionsAPI`, `sendEventToRemoteSession` |
| `src/utils/teleport/gitBundle.ts` | Git Bundle 打包上传 | `createAndUploadGitBundle` |
| `src/utils/teleport/environments.ts` | 环境管理 | `fetchEnvironments`, `createDefaultCloudEnvironment` |

### 4.2 UI 组件文件

| 文件 | 职责 | 关键组件 |
|------|------|----------|
| `src/components/TeleportProgress.tsx` | 进度显示 | `TeleportProgress`, `teleportWithProgress` |
| `src/components/TeleportError.tsx` | 错误处理 | `TeleportError`, `getTeleportErrors` |
| `src/components/TeleportStash.tsx` | Git stash 交互 | `TeleportStash` |
| `src/components/TeleportRepoMismatchDialog.tsx` | 仓库不匹配处理 | `TeleportRepoMismatchDialog` |
| `src/components/TeleportResumeWrapper.tsx` | 会话恢复包装器 | `TeleportResumeWrapper` |

### 4.3 Hooks 和状态

| 文件 | 职责 | 关键导出 |
|------|------|----------|
| `src/hooks/useTeleportResume.tsx` | 恢复逻辑 Hook | `useTeleportResume`, `TeleportSource` |
| `src/utils/background/remote/preconditions.ts` | 前置条件检查 | `checkNeedsClaudeAiLogin`, `checkIsGitClean`, `checkGithubAppInstalled` |
| `src/services/api/sessionIngress.ts` | 会话日志 API | `getSessionLogsViaOAuth`, `getTeleportEvents` |

### 4.4 调用入口

| 文件 | 调用场景 |
|------|----------|
| `src/main.tsx` | CLI `--teleport` 和 `--remote` 参数处理 |
| `src/dialogLaunchers.tsx` | 交互式对话框启动器 |
| `src/commands.ts` | 命令注册（`INTERNAL_ONLY_COMMANDS` 包含 teleport） |

### 4.5 关键调用链

```
main.tsx:3504 --teleport 参数解析
    │
    ├──► teleport === true (交互式)
    │    └──► launchTeleportResumeWrapper()
    │         └──► TeleportResumeWrapper.tsx
    │              └──► useTeleportResume()
    │                   └──► teleportResumeCodeSession()
    │
    └──► typeof teleport === 'string' (指定 sessionId)
         └──► teleportResumeCodeSession() 直接调用
              │
              ├──► fetchSession() - 获取会话元数据
              ├──► validateSessionRepository() - 验证仓库
              ├──► validateGitState() - 验证 Git 状态
              └──► teleportWithProgress()
                   ├──► TeleportProgress UI 渲染
                   ├──► teleportFromSessionsAPI() - 获取日志
                   └──► checkOutTeleportedSessionBranch() - 切换分支
```

---

## 5. 依赖与外部交互

### 5.1 外部服务依赖

| 服务 | 用途 | 相关配置 |
|------|------|----------|
| Claude.ai OAuth | 用户认证 | `getOauthConfig().BASE_API_URL` |
| Sessions API | 会话 CRUD | `/v1/sessions` 端点族 |
| Files API | Git Bundle 上传 | `/v1/files` |
| Environment API | 计算环境管理 | `/v1/environment_providers` |
| GitHub API | 仓库验证 | 通过后端代理 |

### 5.2 内部模块依赖

```
teleport.tsx
├── auth.ts                    # OAuth Token 获取
├── git.ts                     # Git 操作（分支切换、stash）
├── detectRepository.ts        # 仓库检测
├── conversationRecovery.ts    # 消息反序列化
├── services/api/sessionIngress.ts  # 日志获取
├── services/analytics/growthbook.js # Feature flag
└── services/policyLimits/index.ts   # 策略检查
```

### 5.3 环境变量

| 变量 | 用途 |
|------|------|
| `CCR_FORCE_BUNDLE=1` | 强制使用 Git Bundle 模式 |
| `CCR_ENABLE_BUNDLE` | 启用 Bundle 功能（配合 Feature Flag） |
| `CLAUDE_AFTER_LAST_COMPACT` | 只获取 compact 后的日志 |

### 5.4 Feature Flags

| Flag | 用途 |
|------|------|
| `tengu_ccr_bundle_seed_enabled` | 启用 Git Bundle 作为回退 |
| `tengu_cobalt_lantern` | 启用 token-sync 模式 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 认证相关

**风险**: OAuth Token 过期导致会话恢复失败
- **表现**: 401 错误，提示用户重新登录
- **处理**: 已在 `prepareApiRequest()` 中检查并提示 `/login`
- **改进**: 实现自动刷新机制

#### 6.1.2 Git 状态相关

**风险**: 工作区有未提交更改时切换分支
- **处理**: `TeleportStash` 组件提供交互式 stash 选项
- **边界**: 仅处理 tracked 文件，untracked 文件被忽略

#### 6.1.3 仓库匹配相关

**风险**: 本地仓库与会话仓库不匹配
- **处理**: `validateSessionRepository()` 检测并提示
- **增强**: `TeleportRepoMismatchDialog` 支持选择其他本地路径

#### 6.1.4 网络相关

**风险**: API 请求失败或超时
- **处理**: `axiosGetWithRetry()` 实现指数退避重试
- **配置**: 最多 4 次重试，延迟 2s → 4s → 8s → 16s

### 6.2 边界情况

| 场景 | 行为 |
|------|------|
| 空仓库（无 commit） | Bundle 创建失败，返回 `empty_repo` 错误 |
| 超大仓库 | Bundle 降级策略：--all → HEAD → squashed-root |
| 会话不存在 | 404 错误，提示 "Session not found" |
| 组织策略禁用 | 返回 "Remote sessions are disabled by your organization's policy" |
| GHE (GitHub Enterprise) | 支持，通过 host 比较避免跨实例混淆 |

### 6.3 改进建议

#### 6.3.1 性能优化

1. **并行化仓库验证和日志获取**
   - 当前：串行执行 `fetchSession` → `validateSessionRepository` → `teleportFromSessionsAPI`
   - 建议：在验证仓库的同时预取日志

2. **Bundle 大小优化**
   - 当前：固定 100MB 上限
   - 建议：根据网络状况动态调整，或支持分片上传

#### 6.3.2 可靠性增强

1. **断点续传**
   - 当前：日志获取失败需重新开始
   - 建议：支持分页断点续传

2. **本地缓存**
   - 建议：缓存会话元数据，减少 API 调用

#### 6.3.3 用户体验

1. **进度细化**
   - 当前：4 个步骤（validating → fetching_logs → fetching_branch → checking_out）
   - 建议：增加 bundle 创建/上传进度

2. **错误恢复指引**
   - 当前：显示错误信息
   - 建议：提供具体修复步骤（如 "运行 git stash"）

#### 6.3.4 代码质量

1. **类型安全**
   - 部分 API 响应使用 `as` 类型断言
   - 建议：完善 Zod schema 验证

2. **测试覆盖**
   - 当前：无单元测试
   - 建议：添加关键路径的单元测试和集成测试

### 6.4 架构债务

1. **双 API 端点维护**
   - v2 (`/v1/code/sessions/{id}/teleport-events`) 和 legacy (`/v1/session_ingress`)
   - 计划：迁移完成后移除 legacy 支持

2. **命令入口废弃**
   - `src/commands/teleport/index.js` 是占位符 stub
   - 实际逻辑在 `src/utils/teleport.tsx` 和 `main.tsx`
   - 建议：统一命令结构或移除废弃文件

---

## 7. 附录

### 7.1 相关文档链接

- Sessions API 规范: `src/utils/teleport/api.ts`
- 错误类型定义: `src/utils/errors.ts` - `TeleportOperationError`
- 消息类型: `src/types/message.ts`, `src/types/logs.ts`

### 7.2 调试命令

```bash
# 启用调试日志
DEBUG=1 claude --teleport <session-id>

# 强制 bundle 模式
CCR_FORCE_BUNDLE=1 claude --remote "任务"

# 查看 teleport 事件
CLAUDE_AFTER_LAST_COMPACT=1 claude --teleport <session-id>
```

### 7.3 监控指标

| 事件名 | 触发场景 |
|--------|----------|
| `tengu_teleport_started` | 开始 teleport 流程 |
| `tengu_teleport_resume_session` | 恢复指定会话 |
| `tengu_teleport_error_*` | 各类错误 |
| `tengu_teleport_bundle_mode` | 使用 bundle 模式 |
| `tengu_ccr_bundle_upload` | bundle 上传结果 |
