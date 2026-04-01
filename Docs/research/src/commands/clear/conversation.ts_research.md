# conversation.ts 深度研究文档

## 场景与职责

`conversation.ts` 是 `/clear` 命令的**核心实现模块**，负责执行完整的会话清理流程。该模块在以下场景被调用：

1. **用户执行 `/clear` 命令** - 清除当前对话历史
2. **用户执行 `/reset` 或 `/new` 命令** - 作为 `clear` 的别名
3. **会话恢复后的清理** - 确保新会话周期状态干净

该模块被设计为**延迟加载**（从 `clear.ts` 动态导入），因为它依赖较重的模块（如状态管理、hooks 系统等），不应在启动时加载。

## 功能点目的

### 核心功能：clearConversation

执行以下清理步骤（按顺序）：

| 步骤 | 操作 | 目的 |
|-----|------|------|
| 1 | 执行 SessionEnd hooks | 在清理前执行清理钩子 |
| 2 | 发送缓存驱逐提示 | 通知推理层可以驱逐当前对话缓存 |
| 3 | 计算保留的后台任务 | 识别需要保留的 Agent 任务 |
| 4 | 清空消息列表 | 清除 UI 中的对话历史 |
| 5 | 重置 Proactive/Kairos 状态 | 恢复主动模式上下文阻塞状态 |
| 6 | 生成新 conversationId | 强制 Logo 重新渲染 |
| 7 | 清理会话缓存 | 调用 `clearSessionCaches` |
| 8 | 重置 CWD 和文件状态 | 回到原始工作目录 |
| 9 | 清理 AppState | 重置任务、归属、文件历史、MCP 状态 |
| 10 | 清理 Plan Slug | 确保使用新的计划文件 |
| 11 | 清理会话元数据 | 重置标题、标签、Agent 名称/颜色 |
| 12 | 重新生成 Session ID | 创建全新的会话标识 |
| 13 | 修复保留任务的输出链接 | 更新后台任务的 symlink 指向新会话目录 |
| 14 | 保存 Coordinator 模式状态 | 保留协调器模式设置 |
| 15 | 执行 SessionStart hooks | 在新会话上下文中执行启动钩子 |

## 具体技术实现

### 函数签名

```typescript
export async function clearConversation({
  setMessages,
  readFileState,
  discoveredSkillNames,
  loadedNestedMemoryPaths,
  getAppState,
  setAppState,
  setConversationId,
}: {
  setMessages: (updater: (prev: Message[]) => Message[]) => void
  readFileState: FileStateCache
  discoveredSkillNames?: Set<string>
  loadedNestedMemoryPaths?: Set<string>
  getAppState?: () => AppState
  setAppState?: (f: (prev: AppState) => AppState) => void
  setConversationId?: (id: UUID) => void
}): Promise<void>
```

### 关键实现细节

#### 1. SessionEnd Hooks 执行

```typescript
const sessionEndTimeoutMs = getSessionEndHookTimeoutMs()
await executeSessionEndHooks('clear', {
  getAppState,
  setAppState,
  signal: AbortSignal.timeout(sessionEndTimeoutMs),
  timeoutMs: sessionEndTimeoutMs,
})
```

- 超时时间默认 1.5 秒，可通过 `CLAUDE_CODE_SESSIONEND_HOOKS_TIMEOUT_MS` 覆盖
- 使用 `AbortSignal.timeout` 确保 hooks 不会无限阻塞

#### 2. 缓存驱逐提示

```typescript
const lastRequestId = getLastMainRequestId()
if (lastRequestId) {
  logEvent('tengu_cache_eviction_hint', {
    scope: 'conversation_clear',
    last_request_id: lastRequestId,
  })
}
```

通知推理层当前对话的缓存可以被安全驱逐。

#### 3. 后台任务保护机制

```typescript
const preservedAgentIds = new Set<string>()
const preservedLocalAgents: LocalAgentTaskState[] = []
const shouldKillTask = (task: AppState['tasks'][string]): boolean =>
  'isBackgrounded' in task && task.isBackgrounded === false

if (getAppState) {
  for (const task of Object.values(getAppState().tasks)) {
    if (shouldKillTask(task)) continue
    if (isLocalAgentTask(task)) {
      preservedAgentIds.add(task.agentId)
      preservedLocalAgents.push(task)
    } else if (isInProcessTeammateTask(task)) {
      preservedAgentIds.add(task.identity.agentId)
    }
  }
}
```

- **保留条件**：`isBackgrounded !== false`（即后台任务或未明确标记为非后台的任务）
- **保留对象**：`LocalAgentTask` 和 `InProcessTeammateTask`
- **终止对象**：前台任务（`isBackgrounded === false`）

#### 4. 前台任务终止

```typescript
if (task.status === 'running') {
  if (isLocalShellTask(task)) {
    task.shellCommand?.kill()
    task.shellCommand?.cleanup()
    if (task.cleanupTimeoutId) {
      clearTimeout(task.cleanupTimeoutId)
    }
  }
  if ('abortController' in task) {
    task.abortController?.abort()
  }
  if ('unregisterCleanup' in task) {
    task.unregisterCleanup?.()
  }
}
void evictTaskOutput(taskId)
```

#### 5. AppState 清理

```typescript
setAppState(prev => ({
  ...prev,
  tasks: nextTasks,  // 仅保留后台任务
  attribution: createEmptyAttributionState(),  // 重置归属状态
  standaloneAgentContext: undefined,  // 清除独立 Agent 上下文
  fileHistory: {  // 重置文件历史
    snapshots: [],
    trackedFiles: new Set(),
    snapshotSequence: 0,
  },
  mcp: {  // 重置 MCP 状态但保留 pluginReconnectKey
    clients: [],
    tools: [],
    commands: [],
    resources: {},
    pluginReconnectKey: prev.mcp.pluginReconnectKey,
  },
}))
```

#### 6. Session ID 重新生成

```typescript
regenerateSessionId({ setCurrentAsParent: true })
```

- 生成新的 UUID 作为会话 ID
- 将旧会话 ID 设置为父会话，用于分析谱系追踪

#### 7. 保留任务输出链接修复

```typescript
for (const task of preservedLocalAgents) {
  if (task.status !== 'running') continue
  void initTaskOutputAsSymlink(
    task.id,
    getAgentTranscriptPath(asAgentId(task.agentId)),
  )
}
```

由于 Session ID 已变更，需要更新后台任务的 TaskOutput symlink 指向新的会话目录。

#### 8. Coordinator 模式状态保存

```typescript
if (feature('COORDINATOR_MODE')) {
  const { saveMode } = require('../../utils/sessionStorage.js')
  const { isCoordinatorMode } = require('../../coordinator/coordinatorMode.js')
  saveMode(isCoordinatorMode() ? 'coordinator' : 'normal')
}
```

使用 `require` 而非 `import` 进行条件加载，避免在非协调器模式下加载不必要的模块。

## 关键代码路径与文件引用

### 依赖导入

```typescript
// 核心功能
import { feature } from 'bun:bundle'
import { randomUUID, type UUID } from 'crypto'

// 状态管理
import {
  getLastMainRequestId,
  getOriginalCwd,
  getSessionId,
  regenerateSessionId,
} from '../../bootstrap/state.js'

// 分析
import { logEvent } from '../../services/analytics/index.js'

// 类型
import type { AppState } from '../../state/AppState.js'

// 任务系统
import { isInProcessTeammateTask } from '../../tasks/InProcessTeammateTask/types.js'
import { isLocalAgentTask, type LocalAgentTaskState } from '../../tasks/LocalAgentTask/LocalAgentTask.js'
import { isLocalShellTask } from '../../tasks/LocalShellTask/guards.js'

// 工具
import { asAgentId } from '../../types/ids.js'
import type { Message } from '../../types/message.js'
import { createEmptyAttributionState } from '../../utils/commitAttribution.js'
import type { FileStateCache } from '../../utils/fileStateCache.js'
import { executeSessionEndHooks, getSessionEndHookTimeoutMs } from '../../utils/hooks.js'
import { logError } from '../../utils/log.js'
import { clearAllPlanSlugs } from '../../utils/plans.js'
import { setCwd } from '../../utils/Shell.js'
import { processSessionStartHooks } from '../../utils/sessionStart.js'
import {
  clearSessionMetadata,
  getAgentTranscriptPath,
  resetSessionFilePointer,
  saveWorktreeState,
} from '../../utils/sessionStorage.js'
import { evictTaskOutput, initTaskOutputAsSymlink } from '../../utils/task/diskOutput.js'
import { getCurrentWorktreeSession } from '../../utils/worktree.js'

// 本地模块
import { clearSessionCaches } from './caches.js'
```

### 调用路径

```
用户输入 /clear
    │
    ▼
src/commands/clear/index.ts
    │
    ▼
src/commands/clear/clear.ts: call()
    │
    ▼
src/commands/clear/conversation.ts: clearConversation()
    ├── executeSessionEndHooks()
    ├── logEvent('tengu_cache_eviction_hint')
    ├── 计算 preservedAgentIds
    ├── setMessages(() => [])  // 清空消息
    ├── clearSessionCaches(preservedAgentIds)
    ├── setAppState()  // 清理 AppState
    ├── clearAllPlanSlugs()
    ├── clearSessionMetadata()
    ├── regenerateSessionId()
    ├── 修复保留任务的 symlinks
    └── processSessionStartHooks()
```

## 依赖与外部交互

### 核心依赖

| 类别 | 模块 | 用途 |
|-----|------|------|
| 状态管理 | `bootstrap/state.js` | Session ID、CWD 管理 |
| 应用状态 | `state/AppState.js` | AppState 类型定义 |
| 任务系统 | `tasks/*` | 任务类型识别和操作 |
| Hooks | `utils/hooks.js` | SessionEnd/SessionStart hooks |
| 存储 | `utils/sessionStorage.js` | 会话元数据持久化 |
| 计划 | `utils/plans.js` | Plan slug 管理 |
| 归属 | `utils/commitAttribution.js` | 归属状态重置 |

### 外部交互

1. **分析系统**：
   - `logEvent('tengu_cache_eviction_hint')` - 通知推理系统

2. **文件系统**：
   - `initTaskOutputAsSymlink` - 更新任务输出链接
   - `saveWorktreeState` - 保存工作树状态

3. **Hooks 系统**：
   - `executeSessionEndHooks` - 执行清理前钩子
   - `processSessionStartHooks` - 执行启动后钩子

## 风险、边界与改进建议

### 已知风险

1. **竞态条件**：
   - 如果用户在 `clearConversation` 执行期间发送新消息，可能导致状态不一致
   - 依赖 UI 层的输入锁定机制

2. **Hooks 超时**：
   - SessionEnd hooks 默认 1.5 秒超时
   - 复杂的清理逻辑可能无法完成

3. **后台任务状态丢失**：
   - 如果 `preservedAgentIds` 计算错误，后台任务状态可能被意外清理
   - 依赖 `isLocalAgentTask` 和 `isInProcessTeammateTask` 类型守卫的准确性

4. **Session ID 变更影响**：
   - 重新生成 Session ID 后，所有依赖旧 ID 的外部系统（如远程日志）可能断开关联

### 边界情况

1. **无后台任务**：
   - `preservedAgentIds` 为空 Set，执行完整清理

2. **大量后台任务**：
   - 遍历所有任务的时间复杂度为 O(n)，n 为任务数量

3. **Coordinator 模式未启用**：
   - 使用动态 `require` 避免加载相关模块

4. **Worktree 会话**：
   - 需要特殊处理以保留 worktree 状态

### 改进建议

1. **添加事务性保护**：
   ```typescript
   // 建议添加清理状态锁
   let isClearing = false
   export async function clearConversation(...): Promise<void> {
     if (isClearing) {
       logForDebugging('Clear already in progress')
       return
     }
     isClearing = true
     try {
       // ... 清理逻辑
     } finally {
       isClearing = false
     }
   }
   ```

2. **增强错误恢复**：
   ```typescript
   // 建议为关键步骤添加错误边界
   try {
     await executeSessionEndHooks(...)
   } catch (error) {
     logError(error)
     // 继续执行，不要阻塞清理
   }
   ```

3. **添加进度指示**：
   - 对于慢速操作（如 SessionEnd hooks），显示进度指示器

4. **优化后台任务检测**：
   - 考虑添加更明确的任务生命周期状态，而非依赖 `isBackgrounded` 属性

5. **测试覆盖**：
   - 添加针对以下场景的测试：
     - 有/无后台任务的清理
     - Hooks 超时场景
     - 并发清理调用
     - 各种任务类型的识别

6. **日志增强**：
   ```typescript
   logForDebugging('Clearing conversation', {
     preservedAgentCount: preservedAgentIds.size,
     taskCount: Object.keys(getAppState()?.tasks ?? {}).length,
   })
   ```
