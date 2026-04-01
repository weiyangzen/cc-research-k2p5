# ExitWorktreeTool 深度研究文档

## 1. 场景与职责

### 1.1 核心定位

ExitWorktreeTool 是 Claude Code CLI 中 **Worktree 模式** 的退出工具，与 EnterWorktreeTool 配对使用，构成完整的 "进入-退出" 工作树生命周期管理。该工具负责：

1. **安全退出**当前会话中的 git worktree 环境
2. **恢复会话状态**到进入 worktree 之前的原始工作目录
3. **可选清理**worktree 目录和临时分支（根据用户选择的 `keep` 或 `remove` 动作）
4. **状态持久化**更新会话存储以反映 worktree 已退出

### 1.2 使用场景

| 场景 | 行为 |
|------|------|
| 用户主动请求"exit worktree" | 执行退出流程，根据参数决定保留或删除 worktree |
| 会话恢复时检测到已退出 | 不自动重新进入，保持当前目录 |
| 无活跃 worktree 会话时调用 | 返回 no-op 错误，不做任何文件系统操作 |
| 删除时有未提交更改 | 拒绝删除，要求用户显式确认 `discard_changes: true` |

### 1.3 设计原则

- **严格作用域限制**：仅操作当前会话通过 EnterWorktreeTool 创建的 worktree，不碰手动创建的 worktree
- **Fail-closed 安全**：无法验证 worktree 状态时拒绝删除操作
- **状态隔离**：退出时清除所有 CWD 相关的缓存（system prompt、memory files、plans directory）
- **数据保护**：删除前强制确认未提交文件和未推送 commit

---

## 2. 功能点目的

### 2.1 输入参数

```typescript
{
  action: 'keep' | 'remove'           // 保留或删除 worktree
  discard_changes?: boolean           // 删除时是否强制丢弃更改
}
```

### 2.2 输出结果

```typescript
{
  action: 'keep' | 'remove'
  originalCwd: string                 // 恢复到的原始目录
  worktreePath: string                // 刚退出的 worktree 路径
  worktreeBranch?: string             // worktree 分支名（如有）
  tmuxSessionName?: string            // tmux 会话名（如有）
  discardedFiles?: number             // 丢弃的文件数（remove 时）
  discardedCommits?: number           // 丢弃的 commit 数（remove 时）
  message: string                     // 人类可读的结果描述
}
```

### 2.3 核心功能点

| 功能点 | 目的 | 关键实现 |
|--------|------|----------|
| **Scope Guard** | 防止误操作非当前会话创建的 worktree | 检查 `getCurrentWorktreeSession()` 是否为 null |
| **变更检测** | 防止意外丢失工作成果 | `countWorktreeChanges()` 统计未提交文件和 commit 数 |
| **安全删除** | 删除前必须显式确认 | `discard_changes: true` 参数校验 |
| **状态恢复** | 完全还原到进入前的会话状态 | `restoreSessionToOriginalCwd()` 恢复 CWD、projectRoot、缓存 |
| **Tmux 清理** | remove 时终止关联的 tmux 会话 | `killTmuxSession()` 调用 |
| **分析追踪** | 记录 worktree 使用事件 | `logEvent('tengu_worktree_kept' / 'tengu_worktree_removed')` |

---

## 3. 具体技术实现

### 3.1 关键流程

```
┌─────────────────────────────────────────────────────────────────┐
│                     ExitWorktreeTool.call()                     │
├─────────────────────────────────────────────────────────────────┤
│ 1. validateInput()                                              │
│    ├── 检查 getCurrentWorktreeSession() 是否为 null            │
│    ├── 如为 null → 返回 errorCode: 1 (no-op)                   │
│    └── action === 'remove' && !discard_changes                  │
│        └── countWorktreeChanges() 检测未提交更改               │
│            ├── 有更改 → 返回 errorCode: 2 (需确认)             │
│            └── git 失败 → 返回 errorCode: 3 (状态未知)         │
├─────────────────────────────────────────────────────────────────┤
│ 2. call() 执行阶段                                              │
│    ├── 捕获 session 信息（在 keep/cleanup 前，因为会清空）     │
│    ├── 计算 projectRootIsWorktree（用于决定恢复策略）          │
│    ├── 重新统计变更数（用于 analytics）                        │
│    └── 分支: action === 'keep'                                  │
│        ├── await keepWorktree()                                 │
│        │   ├── process.chdir(originalCwd)                       │
│        │   ├── currentWorktreeSession = null                    │
│        │   └── saveCurrentProjectConfig({activeWorktreeSession: undefined})
│        ├── restoreSessionToOriginalCwd()                        │
│        └── logEvent('tengu_worktree_kept')                      │
│    └── 分支: action === 'remove'                                │
│        ├── await killTmuxSession(tmuxSessionName)               │
│        ├── await cleanupWorktree()                              │
│        │   ├── process.chdir(originalCwd)                       │
│        │   ├── git worktree remove --force                      │
│        │   ├── git branch -D worktreeBranch                     │
│        │   └── saveCurrentProjectConfig(...)                    │
│        ├── restoreSessionToOriginalCwd()                        │
│        └── logEvent('tengu_worktree_removed')                   │
└─────────────────────────────────────────────────────────────────┘
```

### 3.2 关键数据结构

#### WorktreeSession（来自 worktree.ts）

```typescript
type WorktreeSession = {
  originalCwd: string           // 进入 worktree 前的目录
  worktreePath: string          // worktree 目录路径
  worktreeName: string          // worktree 名称（slug）
  worktreeBranch?: string       // 创建的临时分支名
  originalBranch?: string       // 原始分支名
  originalHeadCommit?: string   // 进入时的 HEAD commit（用于计算变更）
  sessionId: string             // 会话 ID
  tmuxSessionName?: string      // 关联的 tmux 会话
  hookBased?: boolean           // 是否通过 hook 创建（非 git worktree）
  creationDurationMs?: number   // 创建耗时
  usedSparsePaths?: boolean     // 是否使用 sparse checkout
}
```

#### PersistedWorktreeSession（持久化版本）

```typescript
type PersistedWorktreeSession = {
  // 排除了 creationDurationMs 和 usedSparsePaths（临时字段）
  originalCwd: string
  worktreePath: string
  worktreeName: string
  worktreeBranch?: string
  originalBranch?: string
  originalHeadCommit?: string
  sessionId: string
  tmuxSessionName?: string
  hookBased?: boolean
}
```

### 3.3 核心算法

#### countWorktreeChanges - 变更统计（Fail-closed 设计）

```typescript
async function countWorktreeChanges(
  worktreePath: string,
  originalHeadCommit: string | undefined,
): Promise<ChangeSummary | null> {
  // 1. git status --porcelain 统计未提交文件
  const status = await execFileNoThrow('git', ['-C', worktreePath, 'status', '--porcelain'])
  if (status.code !== 0) return null  // Fail-closed
  const changedFiles = count(status.stdout.split('\n'), l => l.trim() !== '')

  // 2. 无 baseline commit 时无法统计 commits → 返回 null（Fail-closed）
  if (!originalHeadCommit) return null

  // 3. git rev-list --count 统计新 commits
  const revList = await execFileNoThrow('git', ['-C', worktreePath, 'rev-list', '--count', `${originalHeadCommit}..HEAD`])
  if (revList.code !== 0) return null  // Fail-closed
  const commits = parseInt(revList.stdout.trim(), 10) || 0

  return { changedFiles, commits }
}
```

**关键设计**：返回 `null` 表示"状态未知，假设不安全"，阻止 `cleanupWorktree` 在状态不明时删除 worktree。

#### restoreSessionToOriginalCwd - 状态恢复

```typescript
function restoreSessionToOriginalCwd(
  originalCwd: string,
  projectRootIsWorktree: boolean,
): void {
  setCwd(originalCwd)                    // 恢复 Shell.ts 中的 CWD
  setOriginalCwd(originalCwd)            // 恢复 state.ts 中的 originalCwd
  
  // 仅在 --worktree 启动时恢复 projectRoot（mid-session EnterWorktree 不改 projectRoot）
  if (projectRootIsWorktree) {
    setProjectRoot(originalCwd)
    updateHooksConfigSnapshot()          // 重新读取 hooks 配置
  }
  
  saveWorktreeState(null)                // 持久化：标记已退出 worktree
  clearSystemPromptSections()            // 清除 system prompt 缓存
  clearMemoryFileCaches()                // 清除 CLAUDE.md 缓存
  getPlansDirectory.cache.clear?.()      // 清除 plans 目录缓存
}
```

### 3.4 协议与命令

#### Git 命令序列

| 阶段 | 命令 | 用途 |
|------|------|------|
| 变更检测 | `git -C <path> status --porcelain` | 检测未提交文件 |
| 变更检测 | `git -C <path> rev-list --count <base>..HEAD` | 检测新 commits |
| 清理 (cleanupWorktree) | `git worktree remove --force <path>` | 删除 worktree 目录 |
| 清理 (cleanupWorktree) | `git branch -D <branch>` | 删除临时分支 |

#### Tmux 命令

```bash
# 终止会话
tmux kill-session -t <sessionName>
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件

| 文件 | 职责 |
|------|------|
| `src/tools/ExitWorktreeTool/ExitWorktreeTool.ts` | 主工具实现，包含 validateInput、call、状态恢复逻辑 |
| `src/tools/ExitWorktreeTool/UI.tsx` | React 渲染：工具使用和结果消息 |
| `src/tools/ExitWorktreeTool/prompt.ts` | 工具提示词（给模型的使用说明） |
| `src/tools/ExitWorktreeTool/constants.ts` | 工具名常量 `EXIT_WORKTREE_TOOL_NAME = 'ExitWorktree'` |

### 4.2 依赖文件

| 文件 | 导入内容 | 用途 |
|------|----------|------|
| `src/utils/worktree.ts` | `cleanupWorktree`, `keepWorktree`, `getCurrentWorktreeSession`, `killTmuxSession` | Worktree 生命周期管理 |
| `src/utils/sessionStorage.ts` | `saveWorktreeState` | 持久化 worktree 状态到 transcript |
| `src/bootstrap/state.ts` | `getOriginalCwd`, `getProjectRoot`, `setOriginalCwd`, `setProjectRoot` | 全局状态管理 |
| `src/utils/Shell.ts` | `setCwd` | CWD 状态同步 |
| `src/constants/systemPromptSections.ts` | `clearSystemPromptSections` | 清除 system prompt 缓存 |
| `src/utils/claudemd.ts` | `clearMemoryFileCaches` | 清除 CLAUDE.md 文件缓存 |
| `src/utils/plans.ts` | `getPlansDirectory` | Plans 目录（清除缓存） |
| `src/utils/hooks/hooksConfigSnapshot.ts` | `updateHooksConfigSnapshot` | Hooks 配置重载 |
| `src/services/analytics/index.ts` | `logEvent` | 分析事件上报 |
| `src/utils/execFileNoThrow.ts` | `execFileNoThrow` | 安全执行子进程 |

### 4.3 工具注册

```typescript
// src/tools.ts
import { ExitWorktreeTool } from './tools/ExitWorktreeTool/ExitWorktreeTool.js'

export function getAllBaseTools(): Tools {
  return [
    // ...
    ...(isWorktreeModeEnabled() ? [EnterWorktreeTool, ExitWorktreeTool] : []),
    // ...
  ]
}
```

### 4.4 相关组件

| 文件 | 职责 |
|------|------|
| `src/components/WorktreeExitDialog.tsx` | 退出确认对话框（保留/删除选择） |
| `src/commands/exit/exit.tsx` | `/exit` 命令处理，调用 ExitWorktreeTool |
| `src/screens/REPL.tsx` | REPL 主界面，检测 worktree 状态显示提示 |

---

## 5. 依赖与外部交互

### 5.1 模块依赖图

```
ExitWorktreeTool.ts
├── worktree.ts (核心依赖)
│   ├── cleanupWorktree()
│   ├── keepWorktree()
│   ├── getCurrentWorktreeSession()
│   └── killTmuxSession()
├── sessionStorage.ts (持久化)
│   └── saveWorktreeState()
├── state.ts (全局状态)
│   ├── getOriginalCwd()
│   ├── getProjectRoot()
│   ├── setOriginalCwd()
│   └── setProjectRoot()
├── Shell.ts (CWD 管理)
│   └── setCwd()
├── systemPromptSections.ts (缓存管理)
│   └── clearSystemPromptSections()
├── claudemd.ts (内存文件缓存)
│   └── clearMemoryFileCaches()
├── plans.ts (Plans 目录)
│   └── getPlansDirectory.cache.clear()
├── hooksConfigSnapshot.ts (Hooks)
│   └── updateHooksConfigSnapshot()
└── analytics (事件追踪)
    └── logEvent()
```

### 5.2 与 EnterWorktreeTool 的配对关系

| 方面 | EnterWorktreeTool | ExitWorktreeTool |
|------|-------------------|------------------|
| **方向** | 进入 worktree | 退出 worktree |
| **Session 创建** | `createWorktreeForSession()` 设置 `currentWorktreeSession` | `cleanupWorktree()` / `keepWorktree()` 清空 |
| **CWD 修改** | `process.chdir(worktreePath)` + `setCwd()` | `process.chdir(originalCwd)` + `setCwd()` |
| **State 修改** | `setOriginalCwd(worktreePath)` | `setOriginalCwd(originalCwd)` |
| **ProjectRoot** | 不修改（mid-session） | 条件恢复：`if (projectRootIsWorktree)` |
| **缓存清除** | `clearSystemPromptSections()`, `clearMemoryFileCaches()` | 相同 |
| **持久化** | `saveWorktreeState(worktreeSession)` | `saveWorktreeState(null)` |

### 5.3 外部系统交互

| 系统 | 交互方式 | 说明 |
|------|----------|------|
| Git | `execFileNoThrow('git', ...)` | 变更检测、worktree 删除、分支删除 |
| Tmux | `execFileNoThrow('tmux', ...)` | 终止关联会话（remove 时） |
| 文件系统 | `process.chdir()` | 切换工作目录 |
| 分析系统 | `logEvent()` | 上报 `tengu_worktree_kept` / `tengu_worktree_removed` |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1：Session 状态竞争

```typescript
// validateInput 中检查 session
const session = getCurrentWorktreeSession()
if (!session) { return { result: false, ... } }

// call 中再次获取（可能为 null，如果其他代码清除了）
const session = getCurrentWorktreeSession()
if (!session) { throw new Error('Not in a worktree session') }
```

**缓解**：`call()` 中再次检查并抛出错误，防止在验证和执行之间 session 被清除导致的未定义行为。

#### 风险 2：Git 命令失败

`countWorktreeChanges` 返回 `null` 时，validateInput 会拒绝删除操作（errorCode: 3），要求用户显式确认。

#### 风险 3：ProjectRoot 恢复条件

```typescript
const projectRootIsWorktree = getProjectRoot() === getOriginalCwd()
```

这个判断依赖 `--worktree` 启动时两者被设置为相同值。如果启动逻辑改变，可能导致 projectRoot 恢复错误。

#### 风险 4：Tmux 会话残留

`keep` 操作不终止 tmux 会话，用户需要手动 `tmux attach -t <name>` 或 `tmux kill-session -t <name>`。

### 6.2 边界情况

| 场景 | 行为 |
|------|------|
| 无活跃 worktree 会话 | 返回 errorCode 1，message 说明这是 no-op |
| 删除时有未提交文件 | 返回 errorCode 2，列出文件数和 commit 数，要求确认 |
| 删除时 git status 失败 | 返回 errorCode 3，拒绝删除 |
| Hook-based worktree | `cleanupWorktree` 调用 `executeWorktreeRemoveHook`，无分支删除 |
| Mid-session EnterWorktree | `projectRootIsWorktree` 为 false，不恢复 projectRoot |
| --worktree 启动后退出 | `projectRootIsWorktree` 为 true，恢复 projectRoot 和 hooks 配置 |

### 6.3 改进建议

#### 建议 1：增强错误分类

当前 errorCode 1/2/3 是数字常量，建议改为字符串枚举提高可读性：

```typescript
type ExitWorktreeErrorCode = 
  | 'NO_ACTIVE_SESSION'
  | 'UNCOMMITTED_CHANGES'
  | 'STATE_VERIFICATION_FAILED'
```

#### 建议 2：Tmux 会话管理优化

`keep` 操作时可选择性终止 tmux 会话（添加 `stop_tmux` 参数），避免会话残留。

#### 建议 3：变更检测增强

当前仅检测未提交文件和新 commits，可考虑检测：
- 未推送的 commits（`git rev-list HEAD --not --remotes`）
- Stash 条目
- 未跟踪但重要的文件（如 `.env`）

#### 建议 4：恢复确认机制

对于 `remove` 操作，可考虑添加二次确认（如要求输入 worktree 名称），防止误删。

#### 建议 5：Metrics 增强

当前仅记录 kept/removed 事件，可添加：
- 退出耗时
- 变更统计（文件数、commit 数）
- 删除失败原因分类

### 6.4 测试要点

| 测试场景 | 验证点 |
|----------|--------|
| 正常 keep 退出 | CWD 恢复、session 清除、状态持久化 |
| 正常 remove 退出 | worktree 删除、分支删除、tmux 终止 |
| 无 session 调用 | 返回 errorCode 1，无文件系统操作 |
| 有未提交更改时 remove | 返回 errorCode 2，拒绝删除 |
| git status 失败时 remove | 返回 errorCode 3，拒绝删除 |
| discard_changes: true | 即使有更改也允许删除 |
| Hook-based worktree | 调用 WorktreeRemove hook，不执行 git 命令 |
| --worktree 启动后退出 | projectRoot 恢复、hooks 配置更新 |

---

## 7. 附录：代码片段

### 7.1 完整的 validateInput 逻辑

```typescript
async validateInput(input) {
  const session = getCurrentWorktreeSession()
  if (!session) {
    return {
      result: false,
      message: 'No-op: there is no active EnterWorktree session to exit...',
      errorCode: 1,
    }
  }

  if (input.action === 'remove' && !input.discard_changes) {
    const summary = await countWorktreeChanges(session.worktreePath, session.originalHeadCommit)
    if (summary === null) {
      return {
        result: false,
        message: `Could not verify worktree state...`,
        errorCode: 3,
      }
    }
    const { changedFiles, commits } = summary
    if (changedFiles > 0 || commits > 0) {
      return {
        result: false,
        message: `Worktree has ${parts.join(' and ')}...`,
        errorCode: 2,
      }
    }
  }

  return { result: true }
}
```

### 7.2 完整的 call 逻辑

```typescript
async call(input) {
  const session = getCurrentWorktreeSession()
  if (!session) throw new Error('Not in a worktree session')

  const { originalCwd, worktreePath, worktreeBranch, tmuxSessionName, originalHeadCommit } = session
  const projectRootIsWorktree = getProjectRoot() === getOriginalCwd()
  const { changedFiles, commits } = (await countWorktreeChanges(worktreePath, originalHeadCommit)) ?? { changedFiles: 0, commits: 0 }

  if (input.action === 'keep') {
    await keepWorktree()
    restoreSessionToOriginalCwd(originalCwd, projectRootIsWorktree)
    logEvent('tengu_worktree_kept', { mid_session: true, commits, changed_files: changedFiles })
    return { data: { action: 'keep', originalCwd, worktreePath, worktreeBranch, tmuxSessionName, message: ... } }
  }

  // action === 'remove'
  if (tmuxSessionName) await killTmuxSession(tmuxSessionName)
  await cleanupWorktree()
  restoreSessionToOriginalCwd(originalCwd, projectRootIsWorktree)
  logEvent('tengu_worktree_removed', { mid_session: true, commits, changed_files: changedFiles })
  return { data: { action: 'remove', originalCwd, worktreePath, worktreeBranch, discardedFiles: changedFiles, discardedCommits: commits, message: ... } }
}
```

---

*文档生成时间：2026-04-01*  
*研究范围：src/tools/ExitWorktreeTool 及其所有依赖*
