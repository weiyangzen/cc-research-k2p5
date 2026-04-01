# src/utils/teleport 目录研究文档

## 1. 场景与职责

`src/utils/teleport` 目录是 Claude Code CLI 中负责**远程会话管理（Remote Session Management）**的核心模块。它实现了 CLI 与 Claude Code Remote (CCR) 云端服务之间的双向通信能力，支持以下主要场景：

### 1.1 核心场景

| 场景 | 描述 |
|------|------|
| **Session Teleport** | 将本地 CLI 会话切换到远程 CCR 环境继续执行，或从远程恢复会话到本地 |
| **Remote Agent Task** | 在云端执行长时间运行的后台任务（如代码审查、PR修复等） |
| **Ultraplan** | 在浏览器中制定计划，然后传回本地或远程执行 |
| **Bundle Seed** | 通过 Git Bundle 将本地仓库状态上传到云端，无需 GitHub 连接 |

### 1.2 职责边界

- **不负责**本地 REPL 循环的实现（由 `src/screens/REPL.tsx` 负责）
- **不负责** WebSocket 底层连接管理（由 `src/remote/SessionsWebSocket.ts` 负责）
- **负责** HTTP API 调用、会话生命周期管理、Git Bundle 创建与上传、环境选择逻辑

---

## 2. 功能点目的

### 2.1 api.ts - Sessions API 客户端

提供与 Claude.ai Sessions API (`/v1/sessions`) 的完整交互能力：

| 功能 | 目的 |
|------|------|
| `fetchCodeSessionsFromSessionsAPI` | 获取用户的所有远程会话列表（用于 `/resume` 选择） |
| `fetchSession` | 获取单个会话的完整元数据 |
| `sendEventToRemoteSession` | 向远程会话发送用户消息（HTTP POST） |
| `updateSessionTitle` | 更新远程会话标题 |
| `axiosGetWithRetry` | 带指数退避的重试机制（2s → 4s → 8s → 16s） |

### 2.2 environments.ts - 环境管理

管理 CCR 执行环境（Environment Providers）：

| 功能 | 目的 |
|------|------|
| `fetchEnvironments` | 获取可用的执行环境列表（anthropic_cloud / byoc / bridge） |
| `createDefaultCloudEnvironment` | 为没有环境的用户创建默认云端环境 |

环境类型说明：
- `anthropic_cloud`: Anthropic 托管的标准计算环境
- `byoc`: Bring Your Own Compute（用户自有计算资源）
- `bridge`: 桥接模式（特殊用途）

### 2.3 gitBundle.ts - Git Bundle 种子

实现无 GitHub 依赖的仓库同步机制：

| 功能 | 目的 |
|------|------|
| `createAndUploadGitBundle` | 创建 Git Bundle 并上传到 Files API |

Bundle 回退策略（按优先级）：
1. `--all`: 包含所有 refs 和 stash 的完整 bundle
2. `HEAD`: 仅当前分支历史
3. `squashed-root`: 单提交快照（无历史，仅当前工作目录状态）

### 2.4 environmentSelection.ts - 环境选择逻辑

实现环境选择的优先级策略：
1. 用户配置的 `defaultEnvironmentId`（如设置过）
2. `anthropic_cloud` 类型的环境（优先于 BYOC）
3. 第一个非 `bridge` 类型的环境
4. 第一个可用环境

---

## 3. 具体技术实现

### 3.1 关键数据结构与协议

#### SessionResource (api.ts:127-136)
```typescript
type SessionResource = {
  type: 'session'
  id: string
  title: string | null
  session_status: SessionStatus  // 'requires_action' | 'running' | 'idle' | 'archived'
  environment_id: string
  created_at: string
  updated_at: string
  session_context: SessionContext
}
```

#### SessionContext (api.ts:114-125)
```typescript
type SessionContext = {
  sources: SessionContextSource[]        // Git 仓库或知识库来源
  cwd: string                           // 工作目录
  outcomes: Outcome[] | null            // 预期输出（如分支）
  custom_system_prompt: string | null
  append_system_prompt: string | null
  model: string | null
  seed_bundle_file_id?: string          // Git Bundle 文件 ID
  github_pr?: { owner: string; repo: string; number: number }
  reuse_outcome_branches?: boolean
}
```

#### GitSource (api.ts:86-91)
```typescript
type GitSource = {
  type: 'git_repository'
  url: string                           // 如 https://github.com/owner/repo
  revision?: string | null              // 分支或 commit
  allow_unrestricted_git_push?: boolean // 是否允许推送到任意分支
}
```

### 3.2 关键流程

#### 3.2.1 Teleport 到远程会话 (teleport.tsx:730-1190)

```
teleportToRemote(options)
├── 1. 认证检查 (checkAndRefreshOAuthTokenIfNeeded)
├── 2. 环境选择
│   ├── 优先 anthropic_cloud 环境
│   └── 回退到 BYOC 或第一个可用环境
├── 3. 源码来源决策
│   ├── GitHub 预检 (checkGithubAppInstalled) - 仅 github.com
│   ├── Bundle 回退 (CCR_ENABLE_BUNDLE 或 feature gate)
│   └── 空沙盒（无仓库）
├── 4. 生成会话元数据
│   ├── 标题和分支名（Haiku 生成或显式提供）
│   └── Git 来源或 Bundle 文件 ID
├── 5. 创建会话 (POST /v1/sessions)
│   ├── 可选：set_permission_mode control_request
│   └── 可选：初始用户消息
└── 6. 返回会话 ID 和标题
```

#### 3.2.2 从远程恢复会话 (teleport.tsx:430-503)

```
teleportResumeCodeSession(sessionId)
├── 1. 策略检查 (isPolicyAllowed('allow_remote_sessions'))
├── 2. 认证获取 (OAuth token + Org UUID)
├── 3. 仓库验证 (validateSessionRepository)
│   ├── 解析会话关联的仓库
│   ├── 对比当前目录仓库
│   └── 支持跨 GitHub Enterprise 实例检测
├── 4. 获取会话日志
│   ├── 优先 CCR v2 API (getTeleportEvents)
│   └── 回退 session-ingress (getSessionLogsViaOAuth)
├── 5. 分支检出 (checkOutTeleportedSessionBranch)
│   ├── fetch origin/<branch>
│   ├── checkout -b <branch> --track origin/<branch>
│   └── 设置 upstream
└── 6. 处理消息并返回
    ├── 过滤 sidechain 消息
    ├── 添加 teleport 恢复通知
    └── 返回处理后的消息列表
```

#### 3.2.3 Git Bundle 创建流程 (gitBundle.ts:152-292)

```
createAndUploadGitBundle(config, opts)
├── 1. 查找 Git 根目录
├── 2. 清理陈旧 refs (refs/seed/stash, refs/seed/root)
├── 3. 检查空仓库 (git for-each-ref --count=1 refs/)
├── 4. 捕获 WIP 状态
│   └── git stash create → refs/seed/stash
├── 5. 创建 Bundle（三级回退）
│   ├── Level 1: git bundle create --all + refs/seed/stash
│   ├── Level 2: git bundle create HEAD + refs/seed/stash
│   └── Level 3: git commit-tree + refs/seed/root（squashed）
├── 6. 上传到 Files API
│   └── POST /v1/files (multipart/form-data)
└── 7. 清理临时文件和 refs
```

### 3.3 关键配置与常量

| 常量 | 位置 | 值 | 说明 |
|------|------|-----|------|
| `CCR_BYOC_BETA` | api.ts:19 | `'ccr-byoc-2025-07-29'` | API Beta 版本头 |
| `TELEPORT_RETRY_DELAYS` | api.ts:16 | `[2000, 4000, 8000, 16000]` | 指数退避延迟 |
| `DEFAULT_BUNDLE_MAX_BYTES` | gitBundle.ts:26 | `100 * 1024 * 1024` | Bundle 大小限制（100MB） |
| `POLL_INTERVAL_MS` | ccrSession.ts:21 | `3000` | Ultraplan 轮询间隔 |
| `MAX_CONSECUTIVE_FAILURES` | ccrSession.ts:24 | `5` | 轮询失败上限 |

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件结构

```
src/utils/teleport/
├── api.ts                    # Sessions API HTTP 客户端
├── environments.ts           # 环境管理 API
├── environmentSelection.ts   # 环境选择逻辑
└── gitBundle.ts             # Git Bundle 创建与上传

src/utils/teleport.tsx        # 主 teleport 逻辑（resume/toRemote）
```

### 4.2 调用关系图

```
调用方 (Callers)
│
├── src/main.tsx
│   ├── teleportResumeCodeSession       # CLI --teleport 恢复
│   ├── teleportToRemoteWithErrorHandling  # 创建远程会话
│   └── validateSessionRepository       # 仓库验证
│
├── src/hooks/useTeleportResume.tsx
│   └── teleportResumeCodeSession       # UI 恢复会话
│
├── src/components/TeleportProgress.tsx
│   ├── teleportResumeCodeSession       # 带进度 UI 的恢复
│   └── checkOutTeleportedSessionBranch # 分支检出
│
├── src/tasks/RemoteAgentTask/RemoteAgentTask.tsx
│   ├── pollRemoteSessionEvents         # 轮询远程事件
│   ├── archiveRemoteSession            # 归档会话
│   └── fetchSession                    # 获取会话状态
│
├── src/utils/ultraplan/ccrSession.ts
│   └── pollRemoteSessionEvents         # Ultraplan 轮询
│
├── src/commands/review/reviewRemote.ts
│   └── teleportToRemote                # 远程审查
│
└── src/tools/AgentTool/AgentTool.tsx
    └── teleportToRemote                # Agent 工具创建远程会话
```

### 4.3 依赖关系

```
src/utils/teleport/*.ts 依赖：
├── axios                    # HTTP 客户端
├── zod/v4                   # Schema 验证
├── src/constants/oauth.js   # OAuth 配置
├── src/services/oauth/client.js  # Org UUID 获取
├── src/utils/auth.js        # Token 管理
├── src/utils/git.js         # Git 操作
└── src/services/api/filesApi.js  # 文件上传

被依赖方：
├── src/utils/teleport.tsx   # 整合所有 teleport 功能
├── src/remote/RemoteSessionManager.ts  # 远程会话管理
├── src/services/api/sessionIngress.ts  # 会话日志获取
└── src/utils/background/remote/preconditions.ts  # 前置条件检查
```

---

## 5. 依赖与外部交互

### 5.1 外部 API 端点

| 端点 | 方法 | 用途 | 所在文件 |
|------|------|------|----------|
| `/v1/sessions` | GET | 列出所有会话 | api.ts:204 |
| `/v1/sessions/{id}` | GET | 获取会话详情 | api.ts:289 |
| `/v1/sessions/{id}` | PATCH | 更新会话标题 | api.ts:425 |
| `/v1/sessions/{id}/events` | POST | 发送用户事件 | api.ts:361 |
| `/v1/sessions/{id}/events` | GET | 轮询会话事件 | teleport.tsx:633 |
| `/v1/sessions/{id}/archive` | POST | 归档会话 | teleport.tsx:1200 |
| `/v1/environment_providers` | GET | 获取环境列表 | environments.ts:32 |
| `/v1/environment_providers/cloud/create` | POST | 创建默认环境 | environments.ts:76 |
| `/v1/files` | POST | 上传 Git Bundle | filesApi.ts:378 |
| `/v1/code/sessions/{id}/teleport-events` | GET | CCR v2 事件获取 | sessionIngress.ts:291 |
| `/v1/session_ingress/session/{id}` | GET | 会话日志（旧版） | sessionIngress.ts:246 |

### 5.2 认证机制

所有 API 调用使用 OAuth Bearer Token：

```typescript
// api.ts:276-282
export function getOAuthHeaders(accessToken: string): Record<string, string> {
  return {
    Authorization: `Bearer ${accessToken}`,
    'Content-Type': 'application/json',
    'anthropic-version': '2023-06-01',
  }
}
```

必需的头信息：
- `Authorization: Bearer {accessToken}`
- `anthropic-beta: ccr-byoc-2025-07-29`
- `x-organization-uuid: {orgUUID}`

### 5.3 Git 命令调用

| 命令 | 用途 | 位置 |
|------|------|------|
| `git stash create` | 捕获 WIP 状态 | gitBundle.ts:193 |
| `git update-ref refs/seed/stash` | 使 stash 可被 bundle | gitBundle.ts:208 |
| `git bundle create --all` | 创建完整 bundle | gitBundle.ts:66 |
| `git commit-tree` | 创建 squashed 提交 | gitBundle.ts:105 |
| `git for-each-ref` | 检查空仓库 | gitBundle.ts:174 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 网络可靠性

**风险**: 远程会话依赖稳定的网络连接，CCR 容器冷启动可能需要 ~2.6s。

**代码位置**: `api.ts:396-400`
```typescript
// 30s 超时以应对冷启动
const response = await axios.post(url, requestBody, {
  headers,
  validateStatus: status => status < 500,
  timeout: 30000,
})
```

#### 6.1.2 Bundle 大小限制

**风险**: 大仓库（>100MB）无法使用 Bundle 模式，需要 GitHub 连接。

**代码位置**: `gitBundle.ts:26, 139-145`
```typescript
const DEFAULT_BUNDLE_MAX_BYTES = 100 * 1024 * 1024
// ...
return {
  ok: false,
  error: 'Repo is too large to bundle...',
  failReason: 'too_large',
}
```

#### 6.1.3 会话状态竞争

**风险**: 轮询过程中会话状态可能发生变化（如用户在其他客户端操作）。

**缓解**: `RemoteAgentTask.tsx` 使用 `STABLE_IDLE_POLLS = 5` 要求连续 5 次空闲才判定为真正空闲。

#### 6.1.4 跨实例仓库匹配

**风险**: GitHub Enterprise 用户可能在不同实例上有同名仓库。

**缓解**: `teleport.tsx:400-402` 同时比较仓库名和主机名：
```typescript
const repoMatch = currentRepo.toLowerCase() === sessionRepo.toLowerCase()
const hostMatch = !currentParsed || !sessionParsed || 
  stripPort(currentParsed.host.toLowerCase()) === stripPort(sessionParsed.host.toLowerCase())
```

### 6.2 边界条件

| 边界 | 行为 |
|------|------|
| 空仓库（无 commits） | Bundle 创建失败，返回 `empty_repo` 错误 |
| 无 Git 远程 | 回退到 Bundle 模式或空沙盒 |
| GitHub App 未安装 | 预检失败，回退到 Bundle 模式 |
| 会话 404 | 抛出 `TeleportOperationError`，提示会话不存在 |
| OAuth Token 过期 | 提示用户运行 `/login` |
| Bundle 上传失败 | 根据 `failReason` 显示针对性错误信息 |

### 6.3 改进建议

#### 6.3.1 性能优化

1. **并行化 Bundle 创建与上传**
   - 当前 Bundle 创建和上传是串行的，对于大仓库可以考虑流式上传

2. **增量 Bundle**
   - 目前每次 teleport 都创建完整 Bundle，可以考虑基于上次 teleport 的增量更新

#### 6.3.2 可靠性增强

1. **Bundle 分片**
   - 对于超大仓库，支持分片上传多个小 Bundle

2. **断点续传**
   - Files API 上传支持断点续传，避免大文件上传失败后重试

#### 6.3.3 可观测性

1. **更详细的指标**
   - 当前有 `tengu_teleport_bundle_mode` 事件，可以增加：
     - `tengu_teleport_resume_duration_ms`（恢复耗时）
     - `tengu_teleport_bundle_creation_duration_ms`（Bundle 创建耗时）

2. **链路追踪**
   - 在 `teleportResumeCodeSession` 和 `teleportToRemote` 中添加 OpenTelemetry span

#### 6.3.4 用户体验

1. **Bundle 大小预估**
   - 在创建 Bundle 前预估大小，提前告知用户可能的失败

2. **智能分支检出**
   - 当前分支检出失败时，尝试基于远程分支创建新分支而不是直接报错

### 6.4 技术债务

| 问题 | 位置 | 建议 |
|------|------|------|
| 混合使用新旧 API | sessionIngress.ts | 完成 CCR v2 迁移后移除旧 API |
| `getSettings_DEPRECATED` | environmentSelection.ts:37 | 迁移到新的设置系统 |
| 硬编码超时值 | 多处 | 集中配置到常量文件 |
| 重复的错误处理逻辑 | api.ts, teleport.tsx | 提取统一的错误处理装饰器 |

---

## 附录：关键类型定义速查

```typescript
// 会话状态
SessionStatus = 'requires_action' | 'running' | 'idle' | 'archived'

// 环境类型
EnvironmentKind = 'anthropic_cloud' | 'byoc' | 'bridge'

// Bundle 范围
BundleScope = 'all' | 'head' | 'squashed'

// Teleport 进度步骤
TeleportProgressStep = 'validating' | 'fetching_logs' | 'fetching_branch' | 'checking_out' | 'done'

// 远程任务类型
RemoteTaskType = 'remote-agent' | 'ultraplan' | 'ultrareview' | 'autofix-pr' | 'background-pr'

// Ultraplan 阶段
UltraplanPhase = 'running' | 'needs_input' | 'plan_ready'
```
