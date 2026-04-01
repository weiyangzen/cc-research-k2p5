# 研究文档: src/commands/autofix-pr/index.js

## 场景与职责

### 1.1 命令定位

`src/commands/autofix-pr/index.js` 是 Claude Code CLI 中一个**占位/存根命令模块**，当前处于**完全禁用状态**。该命令属于内部命令框架的一部分，仅对 `USER_TYPE=ant` 的内部用户可见。

**当前状态：**
- `isEnabled: () => false` - 功能完全禁用
- `isHidden: true` - 在帮助和自动补全中隐藏
- `name: 'stub'` - 占位名称

### 1.2 所属系统

该命令属于 Claude Code 的 **Remote Agent Task** 生态系统，与以下功能同属远程任务技术栈：

| 任务类型 | 用途 | 当前状态 |
|---------|------|---------|
| `remote-agent` | 通用远程代理执行 | 已启用 |
| `ultraplan` | 远程计划模式 | 已启用 |
| `ultrareview` | 远程代码审查 | 已启用 |
| `autofix-pr` | PR 自动修复 | **禁用（本命令）** |
| `background-pr` | 后台 PR 监控 | 部分启用 |

### 1.3 设计目标（基于上下文推断）

`autofix-pr` 命令的设计目的是实现 **Pull Request 的自动化修复**：

1. **自动检测 PR 问题** - 通过远程 Claude Code 环境分析 PR 中的问题（CI 失败、lint 错误、测试失败等）
2. **自动推送修复** - 在远程环境完成代码修复并推送到 PR 分支
3. **长时间运行监控** - 作为 `isLongRunning` 任务持续监控 PR 状态，直到 PR 被合并或关闭

---

## 功能点目的

### 2.1 核心功能设想

基于代码库中相关类型的定义和类似功能（`ultrareview`）的实现，可推断 `autofix-pr` 的完整功能设计：

```
用户输入: /autofix-pr <PR number>
         ↓
    [资格检查] - checkRemoteAgentEligibility()
         ↓
    [创建远程会话] - teleportToRemote()
         ↓
    [注册远程任务] - registerRemoteAgentTask()
         ↓
    [轮询监控] - startRemoteSessionPolling()
         ↓
    [自动修复] - 远程环境执行修复
         ↓
    [推送结果] - 自动推送到 PR 分支
```

### 2.2 与现有远程任务对比

| 特性 | ultrareview | autofix-pr（设想） |
|-----|-------------|-------------------|
| 触发方式 | `/ultrareview <PR#>` | `/autofix-pr <PR#>` |
| 执行环境 | CCR (Claude Code Remote) | CCR |
| 任务类型 | `remoteTaskType: 'ultrareview'` | `remoteTaskType: 'autofix-pr'` |
| 完成条件 | 审查报告生成 | PR 合并/关闭或修复完成 |
| 是否推送代码 | 否 | **是** |
| isLongRunning | 否 | **是** |
| 完成检查器 | 内置超时 | 需自定义（未实现） |

---

## 具体技术实现

### 3.1 当前实现（最小化存根）

**文件**: `src/commands/autofix-pr/index.js`

```javascript
export default { 
  isEnabled: () => false, 
  isHidden: true, 
  name: 'stub' 
};
```

这是一个**最小化存根实现**，仅满足模块加载要求：
- 导出一个符合 `CommandBase` 接口的对象
- 通过 `isEnabled: () => false` 确保命令不会出现在可用命令列表中
- 通过 `isHidden: true` 确保命令不会出现在帮助文档中

### 3.2 命令注册机制

**文件**: `src/commands.ts` (第 3 行, 第 253 行)

```typescript
// 导入
import autofixPr from './commands/autofix-pr/index.js'

// 内部命令列表（仅 ant 用户可见）
export const INTERNAL_ONLY_COMMANDS = [
  backfillSessions,
  breakCache,
  bughunter,
  commit,
  commitPushPr,
  ctx_viz,
  goodClaude,
  issue,
  initVerifiers,
  ...(forceSnip ? [forceSnip] : []),
  mockLimits,
  bridgeKick,
  version,
  ...(ultraplan ? [ultraplan] : []),
  ...(subscribePr ? [subscribePr] : []),
  resetLimits,
  resetLimitsNonInteractive,
  onboarding,
  share,
  summary,
  teleport,
  antTrace,
  perfIssue,
  env,
  oauthRefresh,
  debugToolCall,
  agentsPlatform,
  autofixPr,  // <-- 注册位置
].filter(Boolean)

// 条件加载（仅 ant 用户）
const COMMANDS = memoize((): Command[] => [
  // ... 普通命令
  ...(process.env.USER_TYPE === 'ant' && !process.env.IS_DEMO
    ? INTERNAL_ONLY_COMMANDS
    : []),
])
```

### 3.3 远程任务类型定义

**文件**: `src/tasks/RemoteAgentTask/RemoteAgentTask.tsx` (第 60-70 行)

```typescript
const REMOTE_TASK_TYPES = [
  'remote-agent', 
  'ultraplan', 
  'ultrareview', 
  'autofix-pr',  // <-- 已定义但未使用
  'background-pr'
] as const;

export type RemoteTaskType = (typeof REMOTE_TASK_TYPES)[number];

// Autofix PR 特定的元数据结构
export type AutofixPrRemoteTaskMetadata = {
  owner: string;
  repo: string;
  prNumber: number;
};

export type RemoteTaskMetadata = AutofixPrRemoteTaskMetadata;
```

### 3.4 任务注册 API

**文件**: `src/tasks/RemoteAgentTask/RemoteAgentTask.tsx` (第 386-466 行)

```typescript
export function registerRemoteAgentTask(options: {
  remoteTaskType: RemoteTaskType;
  session: { id: string; title: string };
  command: string;
  context: TaskContext;
  toolUseId?: string;
  isRemoteReview?: boolean;
  isUltraplan?: boolean;
  isLongRunning?: boolean;  // autofix-pr 会使用此标志
  remoteTaskMetadata?: RemoteTaskMetadata;  // autofix-pr 元数据
}): { taskId: string; sessionId: string; cleanup: () => void }
```

### 3.5 完成检查器机制

**文件**: `src/tasks/RemoteAgentTask/RemoteAgentTask.tsx` (第 77-86 行)

```typescript
export type RemoteTaskCompletionChecker = (
  remoteTaskMetadata: RemoteTaskMetadata | undefined
) => Promise<string | null>;

const completionCheckers = new Map<RemoteTaskType, RemoteTaskCompletionChecker>();

export function registerCompletionChecker(
  remoteTaskType: RemoteTaskType, 
  checker: RemoteTaskCompletionChecker
): void {
  completionCheckers.set(remoteTaskType, checker);
}
```

**关键发现**：`autofix-pr` 在 `REMOTE_TASK_TYPES` 中已定义，但**没有注册对应的完成检查器**。

### 3.6 远程任务状态类型

**文件**: `src/tasks/RemoteAgentTask/RemoteAgentTask.tsx` (第 22-59 行)

```typescript
export type RemoteAgentTaskState = TaskStateBase & {
  type: 'remote_agent';
  remoteTaskType: RemoteTaskType;
  remoteTaskMetadata?: RemoteTaskMetadata;
  sessionId: string;
  command: string;
  title: string;
  todoList: TodoList;
  log: SDKMessage[];
  isLongRunning?: boolean;  // autofix-pr 作为长时间运行任务
  pollStartedAt: number;
  isRemoteReview?: boolean;
  reviewProgress?: {
    stage?: 'finding' | 'verifying' | 'synthesizing';
    bugsFound: number;
    bugsVerified: number;
    bugsRefuted: number;
  };
  isUltraplan?: boolean;
  ultraplanPhase?: Exclude<UltraplanPhase, 'running'>;
};
```

### 3.7 远程代理元数据持久化

**文件**: `src/utils/sessionStorage.ts` (第 305-318 行, 第 337-399 行)

```typescript
export type RemoteAgentMetadata = {
  taskId: string;
  remoteTaskType: string;
  sessionId: string;
  title: string;
  command: string;
  spawnedAt: number;
  toolUseId?: string;
  isLongRunning?: boolean;
  isUltraplan?: boolean;
  isRemoteReview?: boolean;
  remoteTaskMetadata?: Record<string, unknown>;
};

// 持久化函数
export async function writeRemoteAgentMetadata(
  taskId: string, 
  metadata: RemoteAgentMetadata
): Promise<void>

export async function readRemoteAgentMetadata(
  taskId: string
): Promise<RemoteAgentMetadata | null>

export async function deleteRemoteAgentMetadata(
  taskId: string
): Promise<void>

export async function listRemoteAgentMetadata(): Promise<RemoteAgentMetadata[]>
```

### 3.8 轮询机制中的特殊处理

**文件**: `src/tasks/RemoteAgentTask/RemoteAgentTask.tsx` (第 608-610 行)

```typescript
// Ultraplan: result(success) fires after every CCR turn, so it must not
// drive completion — startDetachedPoll owns that via ExitPlanMode scan.
// Long-running monitors (autofix-pr) emit result per notification cycle,
// so the same skip applies.
const result = task.isUltraplan || task.isLongRunning 
  ? undefined 
  : accumulatedLog.findLast(msg => msg.type === 'result');
```

这表明 `autofix-pr` 被设计为 `isLongRunning` 任务，不会通过 `result` 消息完成，而是依赖完成检查器或外部信号。

---

## 关键代码路径与文件引用

### 4.1 核心文件

| 文件路径 | 职责 |
|---------|------|
| `src/commands/autofix-pr/index.js` | 命令存根实现 |
| `src/commands.ts` | 命令注册与加载 |
| `src/tasks/RemoteAgentTask/RemoteAgentTask.tsx` | 远程任务生命周期管理 |
| `src/Task.ts` | 基础任务接口定义 |
| `src/types/command.ts` | 命令类型定义 |

### 4.2 依赖文件

| 文件路径 | 职责 |
|---------|------|
| `src/utils/teleport.tsx` | 远程会话创建与管理 |
| `src/utils/sessionStorage.ts` | 远程代理元数据持久化 |
| `src/utils/teleport/api.ts` | Sessions API 客户端 |
| `src/utils/background/remote/remoteSession.ts` | 远程会话资格检查 |

### 4.3 参考实现（ultrareview）

**文件**: `src/commands/review/reviewRemote.ts`

```typescript
export async function launchRemoteReview(
  args: string,
  context: ToolUseContext,
  billingNote?: string,
): Promise<ContentBlockParam[] | null> {
  // 1. 检查资格
  const eligibility = await checkRemoteAgentEligibility()
  
  // 2. 创建远程会话
  const session = await teleportToRemote({
    initialMessage: null,
    description: `ultrareview: ${repo.owner}/${repo.name}#${prNumber}`,
    signal: context.abortController.signal,
    branchName: `refs/pull/${prNumber}/head`,
    environmentId: CODE_REVIEW_ENV_ID,
    environmentVariables: { /* ... */ },
  })
  
  // 3. 注册远程任务
  registerRemoteAgentTask({
    remoteTaskType: 'ultrareview',
    session,
    command,
    context,
    isRemoteReview: true,
  })
}
```

### 4.4 调用链分析

```
用户输入 /autofix-pr <PR#>
    ↓
[src/commands.ts] findCommand() → autofixPr 命令对象
    ↓
（当前：isEnabled() → false，命令被拒绝）
    ↓
（设想实现）
    ↓
[src/commands/autofix-pr/index.js] load() → call()
    ↓
[src/tasks/RemoteAgentTask/RemoteAgentTask.tsx] 
    - checkRemoteAgentEligibility()
    - registerRemoteAgentTask()
    - startRemoteSessionPolling()
    ↓
[src/utils/teleport.tsx] teleportToRemote()
    ↓
[src/utils/teleport/api.ts] fetchSession(), createSession()
```

---

## 依赖与外部交互

### 5.1 内部依赖图

```
autofix-pr/index.js
    ↓
src/commands.ts
    ↓
src/tasks/RemoteAgentTask/RemoteAgentTask.tsx
    ├── src/utils/teleport.tsx
    │   ├── src/utils/teleport/api.ts
    │   └── src/services/api/sessionIngress.js
    ├── src/utils/sessionStorage.ts
    ├── src/Task.ts
    └── src/utils/task/diskOutput.js
```

### 5.2 外部 API 依赖

| API | 用途 | 所在文件 |
|-----|------|---------|
| `POST /v1/sessions` | 创建远程会话 | `src/utils/teleport.tsx` |
| `GET /v1/sessions/{id}` | 获取会话状态 | `src/utils/teleport/api.ts` |
| `GET /v1/sessions/{id}/events` | 轮询会话事件 | `src/utils/teleport.tsx` |
| `POST /v1/sessions/{id}/archive` | 终止远程会话 | `src/utils/teleport.tsx` |

### 5.3 环境要求

基于 `checkRemoteAgentEligibility()` 的实现：

```typescript
export async function checkRemoteAgentEligibility({
  skipBundle = false
}: { skipBundle?: boolean } = {}): Promise<RemoteAgentPreconditionResult> {
  const errors = await checkBackgroundRemoteSessionEligibility({ skipBundle });
  // 检查项：
  // - not_logged_in: 需要 Claude.ai OAuth 登录
  // - no_remote_environment: 需要云环境
  // - not_in_git_repo: 需要在 git 仓库中
  // - no_git_remote: 需要 GitHub 远程
  // - github_app_not_installed: 需要安装 Claude GitHub App
  // - policy_blocked: 组织策略限制
}
```

### 5.4 特殊依赖：GitHub PR

**文件**: `src/utils/teleport.tsx` (第 790-794 行)

```typescript
/**
 * GitHub PR to attach to the session context. Backend uses this to
 * identify the PR associated with this session.
 */
githubPr?: {
  owner: string;
  repo: string;
  number: number;
};
```

这表明 `teleportToRemote` 已支持 PR 关联，为 `autofix-pr` 提供了基础设施。

---

## 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 代码腐烂风险

| 风险项 | 描述 | 严重程度 |
|-------|------|---------|
| 接口不匹配 | 存根代码长期未更新，与 RemoteAgentTask 系统可能产生接口不匹配 | 中 |
| 未使用的类型定义 | `AutofixPrRemoteTaskMetadata` 已定义但无实际使用 | 低 |
| 缺失完成检查器 | `REMOTE_TASK_TYPES` 中定义了 `autofix-pr` 但未注册对应的完成检查器 | 高 |

#### 6.1.2 命名不一致

- 命令名称：`autofix-pr`
- 任务类型：`'autofix-pr'`
- 元数据类型：`AutofixPrRemoteTaskMetadata`
- 文件路径：`src/commands/autofix-pr/`

命名总体一致，但 `autofix-pr` 与 `AutofixPr` 的大小写转换需要注意。

#### 6.1.3 权限与安全性风险

自动推送代码到 PR 需要高权限 GitHub token，潜在风险包括：
- 需要 `repo` 或 `repo:write` 权限
- 需要处理分支保护规则（branch protection）
- 需要用户确认机制防止意外推送

### 6.2 边界条件

| 边界条件 | 预期行为 | 当前状态 |
|---------|---------|---------|
| PR 分支被强制推送 | 需要重新获取最新状态 | 未实现 |
| PR 已合并或关闭 | 任务应自动终止 | 未实现（需完成检查器） |
| 远程会话超时（30分钟） | 已实现超时检测 | 已支持（RemoteAgentTask） |
| GitHub API 限流 | 需要指数退避重试 | 未实现 |
| 本地会话恢复（--resume） | 需要从 sidecar 恢复任务状态 | 已支持 |
| 修复冲突无法自动解决 | 需要通知用户手动处理 | 未实现 |

### 6.3 改进建议

#### 6.3.1 短期改进（实现最小可用版本）

**1. 实现完成检查器**

```typescript
// src/commands/autofix-pr/completionChecker.ts
import { registerCompletionChecker } from '../../tasks/RemoteAgentTask/RemoteAgentTask.js';
import type { AutofixPrRemoteTaskMetadata } from '../../tasks/RemoteAgentTask/RemoteAgentTask.js';

registerCompletionChecker('autofix-pr', async (metadata) => {
  if (!metadata) return null;
  const { owner, repo, prNumber } = metadata as AutofixPrRemoteTaskMetadata;
  
  // 查询 GitHub API 检查 PR 状态
  // 如果 PR 已合并/关闭，返回完成消息
  // 如果检测到新推送的修复，返回完成消息
  // 否则返回 null 继续轮询
  
  return null;
});
```

**2. 完善命令实现**

```typescript
// src/commands/autofix-pr/index.js 建议实现
import type { Command } from '../../types/command.js';
import type { LocalJSXCommandCall } from '../../types/command.js';
import { checkRemoteAgentEligibility, registerRemoteAgentTask } from '../../tasks/RemoteAgentTask/RemoteAgentTask.js';
import { teleportToRemote } from '../../utils/teleport.js';
import { feature } from 'bun:bundle';

const call: LocalJSXCommandCall = async (onDone, context, args) => {
  // 解析 PR 参数
  const prNumber = args.trim();
  if (!/^\d+$/.test(prNumber)) {
    onDone('Usage: /autofix-pr <PR number>');
    return null;
  }
  
  // 检查资格
  const eligibility = await checkRemoteAgentEligibility({ skipBundle: true });
  if (!eligibility.eligible) {
    onDone(`Cannot launch autofix-pr: ${eligibility.errors.map(e => e.type).join(', ')}`);
    return null;
  }
  
  // 创建远程会话
  const session = await teleportToRemote({
    initialMessage: null,
    description: `autofix-pr: #${prNumber}`,
    signal: context.abortController.signal,
    branchName: `refs/pull/${prNumber}/head`,
    environmentId: AUTOFIX_ENV_ID, // 需要定义
    skipBundle: true, // autofix 需要推送到 GitHub，bundle 模式不支持
    githubPr: { owner, repo, number: parseInt(prNumber) },
  });
  
  // 注册远程任务
  registerRemoteAgentTask({
    remoteTaskType: 'autofix-pr',
    session,
    command: `/autofix-pr ${prNumber}`,
    context,
    isLongRunning: true,
    remoteTaskMetadata: { owner, repo, prNumber: parseInt(prNumber) },
  });
  
  onDone(`Autofix PR monitoring started for #${prNumber}`);
  return null;
};

export default {
  type: 'local-jsx',
  name: 'autofix-pr',
  description: 'Automatically fix issues in a Pull Request',
  argumentHint: '<PR number>',
  isEnabled: () => process.env.USER_TYPE === 'ant' && feature('AUTOFIX_PR'),
  isHidden: true,
  load: () => Promise.resolve({ call }),
} satisfies Command;
```

#### 6.3.2 中期改进

**1. 与 background-pr 功能整合**

`background-pr` 任务类型已存在，可能与 `autofix-pr` 功能重叠。建议：
- 明确区分两者职责：`background-pr` 负责监控，`autofix-pr` 负责修复
- 或合并为一个统一的 PR 管理命令

**2. 添加配置选项**

```typescript
type AutofixConfig = {
  // 触发条件
  triggers: {
    ciFailure: boolean;
    lintError: boolean;
    testFailure: boolean;
    reviewComment: boolean;
  };
  // 修复策略
  strategy: 'auto-push' | 'suggest-only' | 'confirm-each';
  // 通知设置
  notifications: {
    onStart: boolean;
    onComplete: boolean;
    onFailure: boolean;
  };
};
```

#### 6.3.3 长期规划

**1. 产品化考虑**

当前仅限内部使用（`isEnabled: () => false`）。产品化需要：
- 完善的错误处理与用户确认流程
- 细粒度的权限控制（`permissionMode`）
- 审计日志记录
- 配额和计费机制

**2. 技术债务清理**

如果功能不再计划实现，建议：
- 从 `REMOTE_TASK_TYPES` 中移除 `autofix-pr`
- 移除 `AutofixPrRemoteTaskMetadata` 类型
- 删除 `src/commands/autofix-pr/` 目录
- 避免类型系统中存在未使用的定义

### 6.4 测试建议

实现完成后应覆盖以下测试场景：

1. **资格检查失败场景**
   - 未登录 Claude.ai
   - 无远程环境
   - 不在 git 仓库中
   - 未安装 GitHub App

2. **PR 状态变化场景**
   - PR 被合并
   - PR 被关闭
   - PR 收到新的提交

3. **网络异常场景**
   - GitHub API 限流
   - 远程会话断开
   - 本地网络中断后恢复

4. **权限场景**
   - 无推送权限
   - 分支保护规则阻止推送

---

## 附录

### A. 相关代码片段

**任务类型定义**（`src/Task.ts`）：

```typescript
export type TaskType =
  | 'local_bash'
  | 'local_agent'
  | 'remote_agent'
  | 'in_process_teammate'
  | 'local_workflow'
  | 'monitor_mcp'
  | 'dream';

export type TaskStatus =
  | 'pending'
  | 'running'
  | 'completed'
  | 'failed'
  | 'killed';
```

**命令类型定义**（`src/types/command.ts`）：

```typescript
export type CommandBase = {
  availability?: CommandAvailability[]
  description: string
  hasUserSpecifiedDescription?: boolean
  isEnabled?: () => boolean
  isHidden?: boolean
  name: string
  aliases?: string[]
  // ... 其他字段
}

export type Command = CommandBase &
  (PromptCommand | LocalCommand | LocalJSXCommand)
```

### B. 文件引用索引

| 引用类型 | 文件路径 | 行号范围 |
|---------|---------|---------|
| 命令存根 | `src/commands/autofix-pr/index.js` | 1-1 |
| 命令注册 | `src/commands.ts` | 3, 253 |
| 任务类型 | `src/tasks/RemoteAgentTask/RemoteAgentTask.tsx` | 60-70 |
| 任务注册 | `src/tasks/RemoteAgentTask/RemoteAgentTask.tsx` | 386-466 |
| 完成检查器 | `src/tasks/RemoteAgentTask/RemoteAgentTask.tsx` | 77-86 |
| 轮询逻辑 | `src/tasks/RemoteAgentTask/RemoteAgentTask.tsx` | 538-799 |
| 元数据持久化 | `src/utils/sessionStorage.ts` | 305-399 |
| 远程会话 | `src/utils/teleport.tsx` | 730-895 |
| 参考实现 | `src/commands/review/reviewRemote.ts` | 128-316 |

---

*文档生成时间: 2026-04-01*  
*研究范围: src/commands/autofix-pr 及其相关依赖*  
*执行器: kimi (k2p5)*
