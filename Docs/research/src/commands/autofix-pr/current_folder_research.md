# 研究文档: src/commands/autofix-pr

## 1. 场景与职责

`src/commands/autofix-pr` 是一个**占位/存根命令模块**，当前仅作为内部命令框架的一部分存在，但**功能未实际启用**。

### 1.1 定位
- **类型**: Internal-only slash command (仅内部用户可见)
- **当前状态**: 完全禁用 (`isEnabled: () => false`)
- **可见性**: 隐藏 (`isHidden: true`)
- **用途**: 预留的 PR 自动修复功能入口点

### 1.2 所属系统
该命令属于 Claude Code 的 **Remote Agent Task** 生态系统，与以下功能同属一个技术栈：
- `/ultraplan` - 远程计划模式
- `/ultrareview` - 远程代码审查
- `background-pr` - 后台 PR 处理（相关但独立）

---

## 2. 功能点目的

### 2.1 设计目标（基于代码上下文推断）
`autofix-pr` 命令的设计目的是：
1. **自动检测 PR 中的问题** - 通过远程 Claude Code 环境分析 Pull Request
2. **自动推送修复** - 在远程环境完成代码修复并推送到 PR 分支
3. **长时间运行监控** - 作为 `isLongRunning` 任务持续监控 PR 状态

### 2.2 与其他远程任务的关系

| 任务类型 | 用途 | 状态 |
|---------|------|------|
| `remote-agent` | 通用远程代理 | 已启用 |
| `ultraplan` | 远程计划模式 | 已启用 |
| `ultrareview` | 远程代码审查 | 已启用 |
| `autofix-pr` | PR 自动修复 | **禁用** |
| `background-pr` | 后台 PR 监控 | 部分启用 |

---

## 3. 具体技术实现

### 3.1 当前实现（存根）

**文件**: `src/commands/autofix-pr/index.js`

```javascript
export default { 
  isEnabled: () => false, 
  isHidden: true, 
  name: 'stub' 
};
```

这是一个**最小化存根实现**，仅满足模块加载要求，不提供实际功能。

### 3.2 命令注册与加载机制

**文件**: `src/commands.ts`

```typescript
// 导入
import autofixPr from './commands/autofix-pr/index.js'

// 内部命令列表（仅 ant 用户可见）
export const INTERNAL_ONLY_COMMANDS = [
  // ...
  autofixPr,
].filter(Boolean)

// 命令合并
const COMMANDS = memoize((): Command[] => [
  // 普通命令...
  ...(process.env.USER_TYPE === 'ant' && !process.env.IS_DEMO
    ? INTERNAL_ONLY_COMMANDS
    : []),
])
```

### 3.3 远程任务类型定义

**文件**: `src/tasks/RemoteAgentTask/RemoteAgentTask.tsx`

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

### 3.4 任务注册机制

**文件**: `src/tasks/RemoteAgentTask/RemoteAgentTask.tsx`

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

### 3.5 完成检查器注册机制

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

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件

| 文件路径 | 职责 |
|---------|------|
| `src/commands/autofix-pr/index.js` | 命令存根实现 |
| `src/commands.ts` | 命令注册与加载 |
| `src/tasks/RemoteAgentTask/RemoteAgentTask.tsx` | 远程任务生命周期管理 |
| `src/tasks/types.ts` | 任务状态类型定义 |
| `src/Task.ts` | 基础任务接口定义 |

### 4.2 依赖文件

| 文件路径 | 职责 |
|---------|------|
| `src/utils/teleport.tsx` | 远程会话创建与管理 |
| `src/utils/sessionStorage.ts` | 远程代理元数据持久化 |
| `src/tools/AgentTool/AgentTool.tsx` | Agent 工具实现（远程启动参考） |
| `src/types/command.ts` | 命令类型定义 |

### 4.3 参考实现（ultrareview）

**文件**: `src/commands/review/reviewRemote.ts`

```typescript
// ultrareview 的远程启动模式可作为 autofix-pr 的参考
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

---

## 5. 依赖与外部交互

### 5.1 内部依赖

```
autofix-pr/index.js
  └── src/commands.ts
       └── src/tasks/RemoteAgentTask/RemoteAgentTask.tsx
            ├── src/utils/teleport.tsx
            ├── src/utils/sessionStorage.ts
            └── src/Task.ts
```

### 5.2 外部 API 依赖

| API | 用途 | 所在文件 |
|-----|------|---------|
| Sessions API (`/v1/sessions`) | 创建远程会话 | `src/utils/teleport.tsx` |
| Events API (`/v1/sessions/{id}/events`) | 轮询会话事件 | `src/utils/teleport.tsx` |
| Archive API (`/v1/sessions/{id}/archive`) | 终止远程会话 | `src/utils/teleport.tsx` |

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

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

1. **代码腐烂风险**
   - 存根代码长期未更新，与 RemoteAgentTask 系统可能产生接口不匹配
   - `REMOTE_TASK_TYPES` 中定义了 `autofix-pr` 但未实现对应的完成检查器

2. **命名不一致**
   - 命令名称为 `autofix-pr`
   - 任务类型为 `'autofix-pr'`
   - 但元数据类型为 `AutofixPrRemoteTaskMetadata`
   - 需要确保命名一致性

3. **权限与安全性**
   - 自动推送代码到 PR 需要高权限 GitHub token
   - 需要严格的权限模式控制（`permissionMode`）

### 6.2 边界条件

| 边界条件 | 处理建议 |
|---------|---------|
| PR 分支被强制推送 | 需要重新获取最新状态 |
| PR 已合并或关闭 | 任务应自动终止 |
| 远程会话超时（30分钟） | 已实现超时检测 |
| GitHub API 限流 | 需要指数退避重试 |
| 本地会话恢复（--resume） | 需要从 sidecar 恢复任务状态 |

### 6.3 改进建议

#### 6.3.1 短期改进

1. **实现完成检查器**
```typescript
// 建议实现
registerCompletionChecker('autofix-pr', async (metadata) => {
  if (!metadata) return null;
  const { owner, repo, prNumber } = metadata as AutofixPrRemoteTaskMetadata;
  
  // 查询 GitHub API 检查 PR 状态
  // 如果 PR 已合并/关闭或新推送了修复，返回完成消息
  // 否则返回 null 继续轮询
});
```

2. **完善命令实现**
```typescript
// src/commands/autofix-pr/index.js 建议实现
import type { Command } from '../../types/command.js';
import type { LocalJSXCommandCall } from '../../types/command.js';

const call: LocalJSXCommandCall = async (onDone, context, args) => {
  // 解析 PR 参数
  // 检查资格
  // 创建远程会话
  // 注册远程任务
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

1. **与 background-pr 功能整合**
   - `background-pr` 任务类型已存在，可能与 `autofix-pr` 功能重叠
   - 建议统一或明确区分两者职责

2. **添加配置选项**
   - 支持配置自动修复的触发条件（CI 失败、lint 错误等）
   - 支持配置修复策略（自动推送 vs 创建建议）

#### 6.3.3 长期规划

1. **产品化考虑**
   - 当前仅限内部使用（`isEnabled: () => false`）
   - 产品化需要：
     - 完善的错误处理与用户确认流程
     - 细粒度的权限控制
     - 审计日志记录

2. **技术债务清理**
   - 如果功能不再计划实现，建议从 `REMOTE_TASK_TYPES` 中移除 `autofix-pr`
   - 避免类型系统中存在未使用的定义

---

## 7. 附录：相关代码片段

### 7.1 远程任务状态类型

```typescript
// src/tasks/RemoteAgentTask/RemoteAgentTask.tsx
export type RemoteAgentTaskState = TaskStateBase & {
  type: 'remote_agent';
  remoteTaskType: RemoteTaskType;
  remoteTaskMetadata?: RemoteTaskMetadata;
  sessionId: string;
  command: string;
  title: string;
  todoList: TodoList;
  log: SDKMessage[];
  isLongRunning?: boolean;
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

### 7.2 远程代理元数据持久化

```typescript
// src/utils/sessionStorage.ts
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
```

---

*文档生成时间: 2026-03-31*
*研究范围: src/commands/autofix-pr 及其相关依赖*
