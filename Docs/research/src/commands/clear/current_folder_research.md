# src/commands/clear 深度研究文档

## 1. 场景与职责

### 1.1 模块定位
`src/commands/clear` 是 Claude Code CLI 的核心命令模块之一，负责实现 `/clear` 斜杠命令（slash command）。该命令允许用户清除当前对话历史、释放上下文窗口，并重新开始一个新的会话，同时保留必要的后台任务和配置。

### 1.2 使用场景
- **用户主动清除对话**：用户输入 `/clear`、`/reset` 或 `/new` 命令时触发
- **Plan Mode 退出时清除上下文**：当用户从 Plan Mode 退出并选择清除上下文时
- **Idle Return 后清除**：当用户从空闲状态返回并选择清除对话时
- **Resume/Continue 前清除缓存**：在恢复或继续会话前清除过期的缓存数据

### 1.3 核心职责
1. **清除对话历史**：清空消息列表，释放上下文窗口
2. **清理会话缓存**：清除各种模块级缓存（文件建议、命令缓存、LSP 诊断等）
3. **管理任务生命周期**：终止前台任务，保留后台任务
4. **重置会话状态**：生成新的会话 ID，清理会话元数据
5. **执行生命周期钩子**：触发 SessionEnd 和 SessionStart 钩子

---

## 2. 功能点目的

### 2.1 /clear 命令功能

| 功能点 | 目的 | 用户可见效果 |
|--------|------|-------------|
| 清除消息历史 | 释放上下文窗口，避免 token 溢出 | 对话界面清空 |
| 重置会话 ID | 提供全新的会话标识，用于分析追踪 | 无直接可见效果 |
| 清理缓存 | 确保文件/技能发现的新鲜度 | 下次对话重新加载技能列表 |
| 终止前台任务 | 清理非后台化的运行中任务 | 任务状态被清理 |
| 保留后台任务 | 允许后台代理继续运行 | 后台任务不受影响 |
| 触发钩子 | 允许用户自定义清理/初始化逻辑 | 执行用户配置的脚本 |

### 2.2 别名支持
- `/clear`：主命令
- `/reset`：别名，语义上强调"重置"
- `/new`：别名，语义上强调"新建会话"

### 2.3 与其他命令的区别
- **vs /compact**：`/compact` 压缩对话历史但保留摘要，`/clear` 完全清空
- **vs /resume**：`/resume` 加载历史会话，`/clear` 创建全新会话
- **vs exit**：exit 退出程序，`/clear` 保持程序运行但清空对话

---

## 3. 具体技术实现

### 3.1 模块结构

```
src/commands/clear/
├── index.ts       # 命令元数据定义（懒加载入口）
├── clear.ts       # 命令主入口，调用 clearConversation
├── caches.ts      # 会话缓存清理工具（clearSessionCaches）
└── conversation.ts # 对话清理核心逻辑（clearConversation）
```

### 3.2 关键流程

#### 3.2.1 命令执行流程

```
用户输入 /clear
    ↓
processSlashCommand (src/utils/processUserInput/processSlashCommand.tsx:657)
    ↓
command.load() → import('./clear.js')
    ↓
clear.ts:call() → clearConversation()
    ↓
conversation.ts:clearConversation()
    ├── 1. executeSessionEndHooks('clear')      # 执行会话结束钩子
    ├── 2. 计算保留任务 (preservedAgentIds)     # 识别后台任务
    ├── 3. setMessages([])                      # 清空消息
    ├── 4. clearSessionCaches(preservedAgentIds) # 清理缓存
    ├── 5. 重置 AppState                        # 清理任务状态
    ├── 6. regenerateSessionId()                # 生成新会话ID
    ├── 7. processSessionStartHooks('clear')    # 执行会话开始钩子
    └── 8. 更新消息列表（如果有钩子消息）
```

#### 3.2.2 缓存清理流程 (clearSessionCaches)

```
clearSessionCaches(preservedAgentIds)
    ├── 上下文缓存
    │   ├── getUserContext.cache.clear()
    │   ├── getSystemContext.cache.clear()
    │   ├── getGitStatus.cache.clear()
    │   └── getSessionStartDate.cache.clear()
    ├── 文件/技能缓存
    │   ├── clearFileSuggestionCaches()         # @提及文件建议
    │   ├── clearCommandsCache()                # 命令缓存
    │   ├── clearDynamicSkills()                # 动态技能
    │   └── clearInvokedSkills(preservedAgentIds) # 已调用技能
    ├── 系统状态缓存
    │   ├── resetPromptCacheBreakDetection()    # 提示缓存破坏检测
    │   ├── setSystemPromptInjection(null)      # 系统提示注入
    │   ├── runPostCompactCleanup()             # 压缩后清理
    │   └── resetSentSkillNames()               # 已发送技能名
    ├── 存储/网络缓存
    │   ├── clearStoredImagePaths()             # 图片路径缓存
    │   ├── clearAllSessions()                  # 会话入口缓存
    │   ├── clearRepositoryCaches()             # 仓库检测缓存
    │   └── clearResolveGitDirCache()           # Git 目录解析
    └── 动态导入清理（条件性）
        ├── clearWebFetchCache()                # WebFetch URL缓存
        ├── clearToolSearchDescriptionCache()   # 工具搜索描述缓存
        ├── clearAgentDefinitionsCache()        # 代理定义缓存
        └── clearPromptCache()                  # SkillTool 提示缓存
```

### 3.3 关键数据结构

#### 3.3.1 Command 类型定义
```typescript
// src/commands/clear/index.ts
type Command = {
  type: 'local'              # 本地执行命令（非提示型）
  name: 'clear'              # 命令名
  description: string        # 描述
  aliases: ['reset', 'new']  # 别名
  supportsNonInteractive: false  # 非交互模式不支持
  load: () => Promise<...>   # 懒加载函数
}
```

#### 3.3.2 clearConversation 参数
```typescript
// src/commands/clear/conversation.ts
interface ClearConversationParams {
  setMessages: (updater: (prev: Message[]) => Message[]) => void
  readFileState: FileStateCache
  discoveredSkillNames?: Set<string>
  loadedNestedMemoryPaths?: Set<string>
  getAppState?: () => AppState
  setAppState?: (f: (prev: AppState) => AppState) => void
  setConversationId?: (id: UUID) => void
}
```

#### 3.3.3 任务保留判断逻辑
```typescript
// 保留条件：任务必须显式标记 isBackgrounded === true
const shouldKillTask = (task: AppState['tasks'][string]): boolean =>
  'isBackgrounded' in task && task.isBackgrounded === false

// 保留的任务类型：
// - LocalAgentTask（本地代理任务）
// - InProcessTeammateTask（进程内队友任务）
```

### 3.4 关键代码路径

#### 3.4.1 主入口 (src/commands/clear/index.ts)
```typescript
const clear = {
  type: 'local',
  name: 'clear',
  description: 'Clear conversation history and free up context',
  aliases: ['reset', 'new'],
  supportsNonInteractive: false,
  load: () => import('./clear.js'),  // 懒加载实现
} satisfies Command
```

#### 3.4.2 命令执行 (src/commands/clear/clear.ts)
```typescript
export const call: LocalCommandCall = async (_, context) => {
  await clearConversation(context)
  return { type: 'text', value: '' }  // 返回空文本结果
}
```

#### 3.4.3 核心清理逻辑 (src/commands/clear/conversation.ts)
关键代码段（第 66-127 行）：
```typescript
// 1. 执行 SessionEnd 钩子（带超时保护）
const sessionEndTimeoutMs = getSessionEndHookTimeoutMs()
await executeSessionEndHooks('clear', { ... })

// 2. 发送缓存驱逐提示给推理服务
const lastRequestId = getLastMainRequestId()
if (lastRequestId) {
  logEvent('tengu_cache_eviction_hint', { ... })
}

// 3. 计算保留的后台任务
const preservedAgentIds = new Set<string>()
const preservedLocalAgents: LocalAgentTaskState[] = []
// ... 遍历任务，识别后台任务

// 4. 清空消息
setMessages(() => [])

// 5. 清理缓存
clearSessionCaches(preservedAgentIds)

// 6. 重置状态
setCwd(getOriginalCwd())
readFileState.clear()
discoveredSkillNames?.clear()
loadedNestedNestedMemoryPaths?.clear()

// 7. 重置 AppState（保留后台任务）
setAppState(prev => { ... })

// 8. 生成新会话 ID
regenerateSessionId({ setCurrentAsParent: true })

// 9. 执行 SessionStart 钩子
const hookMessages = await processSessionStartHooks('clear')
```

#### 3.4.4 缓存清理实现 (src/commands/clear/caches.ts)
关键代码段（第 47-144 行）：
```typescript
export function clearSessionCaches(
  preservedAgentIds: ReadonlySet<string> = new Set(),
): void {
  const hasPreserved = preservedAgentIds.size > 0
  
  // 上下文缓存
  getUserContext.cache.clear?.()
  getSystemContext.cache.clear?.()
  getGitStatus.cache.clear?.()
  getSessionStartDate.cache.clear?.()
  
  // 文件建议缓存
  clearFileSuggestionCaches()
  
  // 命令/技能缓存
  clearCommandsCache()
  
  // 条件性清理（当有保留任务时不清理）
  if (!hasPreserved) resetPromptCacheBreakDetection()
  
  // 系统提示注入
  setSystemPromptInjection(null)
  
  // 最后发出日期
  setLastEmittedDate(null)
  
  // 压缩后清理
  runPostCompactCleanup()
  
  // 重置已发送技能名
  resetSentSkillNames()
  
  // 覆盖内存缓存重置原因
  resetGetMemoryFilesCache('session_start')
  
  // ... 更多缓存清理
}
```

### 3.5 终端清屏实现

#### 3.5.1 ANSI 转义序列 (src/ink/clearTerminal.ts)
```typescript
export function getClearTerminalSequence(): string {
  if (process.platform === 'win32') {
    if (isModernWindowsTerminal()) {
      return ERASE_SCREEN + ERASE_SCROLLBACK + CURSOR_HOME
    } else {
      // 传统 Windows 控制台不支持清除滚动历史
      return ERASE_SCREEN + CURSOR_HOME_WINDOWS
    }
  }
  return ERASE_SCREEN + ERASE_SCROLLBACK + CURSOR_HOME
}
```

#### 3.5.2 CSI 转义序列定义 (src/ink/termio/csi.ts)
```typescript
export const ERASE_SCREEN = csi(2, 'J')      // ESC[2J - 清除整个屏幕
export const ERASE_SCROLLBACK = csi(3, 'J')  // ESC[3J - 清除滚动历史
export const CURSOR_HOME = csi('H')          // ESC[H  - 光标归位
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件引用关系

```
src/commands/clear/index.ts
    ├── 被 src/commands.ts 导入（第9行）
    └── 懒加载 src/commands/clear/clear.ts

src/commands/clear/clear.ts
    ├── 导入 src/commands/clear/conversation.ts
    └── 被 processSlashCommand 调用

src/commands/clear/conversation.ts
    ├── 导入 src/commands/clear/caches.ts
    ├── 导入 src/utils/hooks.ts (executeSessionEndHooks)
    ├── 导入 src/utils/sessionStart.ts (processSessionStartHooks)
    ├── 导入 src/bootstrap/state.ts (regenerateSessionId)
    ├── 导入 src/utils/plans.ts (clearAllPlanSlugs)
    ├── 导入 src/utils/sessionStorage.ts (clearSessionMetadata)
    └── 被 REPL.tsx 直接调用（两处）

src/commands/clear/caches.ts
    ├── 导入 src/commands.ts (clearCommandsCache)
    ├── 导入 src/context.ts (getUserContext, getSystemContext, getGitStatus)
    ├── 导入 src/services/compact/postCompactCleanup.ts
    ├── 导入 src/services/api/sessionIngress.ts (clearAllSessions)
    ├── 导入 src/skills/loadSkillsDir.ts (clearDynamicSkills)
    └── 被 main.tsx 直接调用（两处）
```

### 4.2 调用方汇总

| 调用方 | 调用位置 | 调用函数 | 用途 |
|--------|----------|----------|------|
| processSlashCommand | src/utils/processUserInput/processSlashCommand.tsx:669 | clear.ts:call | 处理 /clear 命令 |
| REPL.tsx | src/screens/REPL.tsx:3044 | clearConversation | Plan Mode 退出清除 |
| REPL.tsx | src/screens/REPL.tsx:4785 | clearConversation | Idle Return 清除 |
| main.tsx | src/main.tsx:3111 | clearSessionCaches | --continue 前清理 |
| main.tsx | src/main.tsx:3362 | clearSessionCaches | --resume 前清理 |

### 4.3 被调用方汇总

| 被调用模块 | 函数/变量 | 用途 |
|------------|-----------|------|
| src/utils/hooks.ts | executeSessionEndHooks | 执行会话结束钩子 |
| src/utils/hooks.ts | getSessionEndHookTimeoutMs | 获取钩子超时时间 |
| src/utils/sessionStart.ts | processSessionStartHooks | 执行会话开始钩子 |
| src/bootstrap/state.ts | regenerateSessionId | 重新生成会话 ID |
| src/utils/plans.ts | clearAllPlanSlugs | 清除所有计划 slug |
| src/utils/sessionStorage.ts | clearSessionMetadata | 清除会话元数据 |
| src/utils/sessionStorage.ts | resetSessionFilePointer | 重置会话文件指针 |
| src/utils/Shell.ts | setCwd | 重置当前工作目录 |
| src/services/compact/postCompactCleanup.ts | runPostCompactCleanup | 压缩后清理 |

---

## 5. 依赖与外部交互

### 5.1 直接依赖模块

#### 5.1.1 核心依赖
| 模块路径 | 导入内容 | 用途 |
|----------|----------|------|
| `bun:bundle` | `feature` | 功能标志检查 |
| `crypto` | `randomUUID, type UUID` | 生成新会话 ID |

#### 5.1.2 内部模块依赖
| 模块路径 | 导入内容 | 用途 |
|----------|----------|------|
| `../../commands.js` | `clearCommandsCache` | 清除命令缓存 |
| `../../context.js` | `getUserContext, getSystemContext, getGitStatus, setSystemPromptInjection` | 上下文管理 |
| `../../bootstrap/state.js` | `getLastMainRequestId, getOriginalCwd, getSessionId, regenerateSessionId, clearInvokedSkills, setLastEmittedDate` | 会话状态管理 |
| `../../services/analytics/index.js` | `logEvent` | 分析事件上报 |
| `../../state/AppState.js` | `type AppState` | 应用状态类型 |
| `../../utils/hooks.js` | `executeSessionEndHooks, getSessionEndHookTimeoutMs` | 钩子执行 |
| `../../utils/sessionStart.js` | `processSessionStartHooks` | 会话开始处理 |
| `../../utils/plans.js` | `clearAllPlanSlugs` | 计划管理 |
| `../../utils/sessionStorage.js` | `clearSessionMetadata, resetSessionFilePointer, saveWorktreeState, getAgentTranscriptPath` | 会话存储 |
| `../../utils/task/diskOutput.js` | `evictTaskOutput, initTaskOutputAsSymlink` | 任务输出管理 |

### 5.2 外部交互

#### 5.2.1 分析事件上报
```typescript
// 缓存驱逐提示
logEvent('tengu_cache_eviction_hint', {
  scope: 'conversation_clear',
  last_request_id: lastRequestId,
})
```

#### 5.2.2 环境变量依赖
| 环境变量 | 用途 |
|----------|------|
| `CLAUDE_CODE_SESSIONEND_HOOKS_TIMEOUT_MS` | 自定义 SessionEnd 钩子超时时间（默认 1500ms） |
| `CLAUDE_CODE_SESSION_ID` | 会话 ID（ant 用户类型时更新） |
| `USER_TYPE` | 用户类型（ant 用户有额外清理逻辑） |

#### 5.2.3 功能标志依赖
| 功能标志 | 用途 |
|----------|------|
| `PROACTIVE` / `KAIROS` | 清除 proactive 上下文阻塞标志 |
| `COORDINATOR_MODE` | 保存协调器模式状态 |
| `COMMIT_ATTRIBUTION` | 清除归因缓存 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 后台任务状态不一致风险
**风险描述**：当 `/clear` 执行时，后台任务的 `TaskOutput` 符号链接指向的是旧会话 ID 的转录文件路径。虽然代码会重新指向新路径（conversation.ts:218-224），但如果任务在重定向完成前写入，可能导致数据丢失。

**缓解措施**：
- 仅对 `status === 'running'` 的任务重定向
- 已完成任务不重定向（避免产生悬空链接）

#### 6.1.2 钩子执行超时风险
**风险描述**：SessionEnd 钩子默认只有 1500ms 超时，如果用户配置了复杂的清理脚本，可能无法完成。

**缓解措施**：
- 支持通过 `CLAUDE_CODE_SESSIONEND_HOOKS_TIMEOUT_MS` 环境变量自定义超时
- 使用 `AbortSignal.timeout` 确保可中断

#### 6.1.3 缓存清理不完整风险
**风险描述**：`clearSessionCaches` 使用动态导入清理某些缓存（如 WebFetch、ToolSearch），如果导入失败，缓存可能残留。

**缓解措施**：
- 使用 `void import(...).then(...)` 模式，失败不阻塞主流程
- 动态导入的模块本身有缓存机制，下次调用时会重新加载

### 6.2 边界情况

#### 6.2.1 无非交互模式支持
```typescript
// src/commands/clear/index.ts
supportsNonInteractive: false
```
原因：在非交互模式下，`/clear` 应该直接创建新会话而非清空当前会话。

#### 6.2.2 远程模式安全命令
```typescript
// src/commands.ts
export const REMOTE_SAFE_COMMANDS: Set<Command> = new Set([
  // ...
  clear, // Clear screen
  // ...
])
```
`/clear` 被标记为远程安全命令，因为它只影响本地 TUI 状态，不依赖本地文件系统。

#### 6.2.3 Bridge 安全命令
```typescript
// src/commands.ts
export const BRIDGE_SAFE_COMMANDS: Set<Command> = new Set([
  compact,
  clear, // Wipe transcript
  // ...
])
```
`/clear` 允许通过 Remote Control bridge（移动/网页客户端）执行。

### 6.3 改进建议

#### 6.3.1 添加确认提示
**建议**：对于包含大量历史消息或运行中任务的会话，添加确认提示防止误操作。
```typescript
// 可能的实现
if (messages.length > 100 || hasRunningTasks) {
  return { type: 'confirm', message: '确定要清除吗？' }
}
```

#### 6.3.2 支持部分清除选项
**建议**：添加参数支持选择性清除，例如：
- `/clear --keep-tasks`：保留所有任务
- `/clear --soft`：仅清除消息，保留缓存

#### 6.3.3 优化缓存清理性能
**建议**：当前 `clearSessionCaches` 串行执行多个清理操作，可以考虑：
- 将独立的清理操作并行化
- 添加清理耗时监控，识别慢操作

#### 6.3.4 增强可观测性
**建议**：添加更多分析事件：
```typescript
logEvent('tengu_clear_conversation', {
  messages_count: messages.length,
  tasks_preserved: preservedAgentIds.size,
  tasks_killed: killedCount,
  hooks_duration_ms: hooksDuration,
})
```

#### 6.3.5 改进任务清理逻辑
**建议**：当前任务清理逻辑分散在 `clearConversation` 和 `setAppState` 中，可以：
- 提取统一的任务清理函数
- 添加任务清理结果报告给用户

---

## 7. 附录

### 7.1 相关文件清单

| 文件路径 | 行数 | 说明 |
|----------|------|------|
| `src/commands/clear/index.ts` | 19 | 命令元数据 |
| `src/commands/clear/clear.ts` | 7 | 命令入口 |
| `src/commands/clear/caches.ts` | 144 | 缓存清理 |
| `src/commands/clear/conversation.ts` | 251 | 对话清理核心 |
| `src/ink/clearTerminal.ts` | 74 | 终端清屏 |
| `src/ink/termio/csi.ts` | 319 | ANSI 转义序列 |

### 7.2 相关命令对比

| 命令 | 类型 | 保留历史 | 保留任务 | 新会话ID | 触发钩子 |
|------|------|----------|----------|----------|----------|
| `/clear` | local | ❌ | 仅后台 | ✅ | SessionEnd + SessionStart |
| `/compact` | local | 摘要 | ✅ | ❌ | PostCompact |
| `/resume` | local-jsx | 加载历史 | ✅ | ❌ | SessionEnd + SessionStart |
| `/exit` | local | N/A | N/A | N/A | SessionEnd |

### 7.3 版本历史备注

- **懒加载优化**：`clear` 命令实现采用懒加载模式（`load: () => import('./clear.js')`），减少启动时间
- **后台任务保留**：PR 引入 `preservedAgentIds` 机制，确保后台任务在 `/clear` 后仍能正常工作
- **钩子超时可配置**：通过环境变量 `CLAUDE_CODE_SESSIONEND_HOOKS_TIMEOUT_MS` 支持自定义超时
