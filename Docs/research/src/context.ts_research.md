# src/context.ts 研究文档

## 场景与职责

`src/context.ts` 负责构建和管理 Claude Code 会话的上下文信息，包括：

1. **系统上下文构建**：获取 Git 状态、系统提示注入等系统级信息
2. **用户上下文构建**：加载 CLAUDE.md 文件、当前日期等用户级信息
3. **Git 状态缓存**：缓存 Git 仓库状态，避免重复执行 git 命令
4. **上下文注入管理**：支持系统提示注入（主要用于 ant 内部调试）

该文件是提示词构建的关键前置步骤，为每次对话提供环境上下文。

## 功能点目的

### 1. Git 状态获取

**目的**：获取当前 Git 仓库的状态信息，包括分支、提交历史、工作区状态等。

**实现特点**：
- 使用 `memoize` 缓存，会话期间只获取一次
- 限制状态输出长度（MAX_STATUS_CHARS = 2000），超长时截断
- 并行执行多个 git 命令优化性能

**获取的信息**：
```typescript
{
  gitStatus: `This is the git status at the start of the conversation...
Current branch: ${branch}
Main branch: ${mainBranch}
Git user: ${userName}
Status:
${truncatedStatus}
Recent commits:
${log}`
}
```

### 2. 系统上下文构建

**目的**：为每次 API 调用构建系统级上下文信息。

**内容组成**：
- Git 状态（非远程模式且启用 Git 指令时）
- 系统提示注入（用于缓存破坏调试，ant-only）

**缓存策略**：
```typescript
export const getSystemContext = memoize(async (): Promise<{[k: string]: string}> => {
  // 跳过条件：CCR 远程模式或禁用 Git 指令
  const gitStatus = isEnvTruthy(process.env.CLAUDE_CODE_REMOTE) || !shouldIncludeGitInstructions()
    ? null
    : await getGitStatus()
  
  // 注入支持（ant-only 调试功能）
  const injection = feature('BREAK_CACHE_COMMAND') ? getSystemPromptInjection() : null
  
  return {
    ...(gitStatus && { gitStatus }),
    ...(feature('BREAK_CACHE_COMMAND') && injection ? { cacheBreaker: `[CACHE_BREAKER: ${injection}]` } : {}),
  }
})
```

### 3. 用户上下文构建

**目的**：加载用户特定的上下文信息。

**内容组成**：
- CLAUDE.md 文件内容（项目级指令）
- 当前日期

**加载逻辑**：
```typescript
const shouldDisableClaudeMd =
  isEnvTruthy(process.env.CLAUDE_CODE_DISABLE_CLAUDE_MDS) ||
  (isBareMode() && getAdditionalDirectoriesForClaudeMd().length === 0)

const claudeMd = shouldDisableClaudeMd
  ? null
  : getClaudeMds(filterInjectedMemoryFiles(await getMemoryFiles()))
```

### 4. 系统提示注入

**目的**：支持 ant 内部调试时的缓存破坏。

**实现**：
```typescript
let systemPromptInjection: string | null = null

export function getSystemPromptInjection(): string | null {
  return systemPromptInjection
}

export function setSystemPromptInjection(value: string | null): void {
  systemPromptInjection = value
  // 注入变化时清除上下文缓存
  getUserContext.cache.clear?.()
  getSystemContext.cache.clear?.()
}
```

## 具体技术实现

### Git 状态获取流程

```
getGitStatus()
├── 测试环境检查 (NODE_ENV === 'test') → 返回 null
├── getIsGit() → 检查是否在 Git 仓库中
└── 并行执行：
    ├── getBranch() → 当前分支
    ├── getDefaultBranch() → 默认分支
    ├── git status --short → 工作区状态
    ├── git log --oneline -n 5 → 最近提交
    └── git config user.name → 用户名
```

### 状态截断逻辑

```typescript
const MAX_STATUS_CHARS = 2000

const truncatedStatus =
  status.length > MAX_STATUS_CHARS
    ? status.substring(0, MAX_STATUS_CHARS) +
      '\n... (truncated because it exceeds 2k characters. If you need more information, run "git status" using BashTool)'
    : status
```

### CLAUDE.md 加载控制

| 环境变量/模式 | 行为 |
|--------------|------|
| `CLAUDE_CODE_DISABLE_CLAUDE_MDS` | 完全禁用 CLAUDE.md 加载 |
| `--bare` 模式 + 无 `--add-dir` | 跳过自动发现，仅加载显式添加的目录 |
| 正常模式 | 从当前目录向上遍历，加载所有 CLAUDE.md |

## 关键代码路径与文件引用

### 核心依赖

| 文件 | 用途 |
|------|------|
| `src/bootstrap/state.ts` | `getAdditionalDirectoriesForClaudeMd`, `setCachedClaudeMdContent` |
| `src/utils/claudemd.ts` | `getClaudeMds`, `getMemoryFiles`, `filterInjectedMemoryFiles` |
| `src/utils/git.ts` | `getBranch`, `getDefaultBranch`, `getIsGit`, `gitExe` |
| `src/utils/gitSettings.ts` | `shouldIncludeGitInstructions` |
| `src/utils/execFileNoThrow.ts` | 执行 git 命令 |
| `src/utils/envUtils.ts` | `isBareMode`, `isEnvTruthy` |
| `src/utils/diagLogs.ts` | `logForDiagnosticsNoPII` 诊断日志 |
| `src/constants/common.ts` | `getLocalISODate` |

### 调用关系

```
main.tsx / REPL.tsx
    ├── getSystemContext() → 系统上下文
    │   ├── getGitStatus()
    │   └── getSystemPromptInjection()
    └── getUserContext() → 用户上下文
        ├── getMemoryFiles() → claudemd.ts
        └── getLocalISODate()
```

## 依赖与外部交互

### 诊断日志

所有主要操作都记录诊断日志：
```typescript
logForDiagnosticsNoPII('info', 'git_status_started')
logForDiagnosticsNoPII('info', 'git_is_git_check_completed', { duration_ms, is_git })
logForDiagnosticsNoPII('info', 'git_commands_completed', { duration_ms, status_length })
logForDiagnosticsNoPII('info', 'git_status_completed', { duration_ms, truncated })
```

### 缓存交互

```typescript
// 缓存 CLAUDE.md 内容供 auto-mode 分类器使用
setCachedClaudeMdContent(claudeMd || null)

// 清除缓存（当系统提示注入变化时）
getUserContext.cache.clear?.()
getSystemContext.cache.clear?.()
```

### Git 工具交互

```typescript
// 执行 git 命令
await execFileNoThrow(gitExe(), ['--no-optional-locks', 'status', '--short'], {
  preserveOutputOnError: false,
})
```

## 风险、边界与改进建议

### 风险点

1. **Git 命令性能**
   - 并行执行 5 个 git 命令，在大型仓库中可能耗时较长
   - 无超时控制，可能阻塞上下文构建

2. **缓存失效**
   - `getSystemContext` 和 `getUserContext` 使用 `memoize` 缓存
   - 会话期间 Git 状态变化不会自动更新
   - 这是设计选择（快照语义），但用户可能期望实时更新

3. **错误处理**
   - Git 命令失败时返回 `null`，调用方需要处理空值
   - 部分错误仅记录诊断日志，用户无感知

4. **状态一致性**
   - `getGitStatus` 返回"快照"语义的状态
   - 长时间会话中状态可能过时

### 边界情况

1. **非 Git 仓库**：`getIsGit()` 返回 false，所有 Git 相关上下文为空
2. **测试环境**：`NODE_ENV === 'test'` 时跳过 Git 状态获取
3. **远程模式**：`CLAUDE_CODE_REMOTE` 设置时跳过 Git 状态
4. **状态超长**：超过 2000 字符时截断并提示使用 BashTool
5. **bare 模式**：跳过自动发现，仅加载显式指定的 CLAUDE.md

### 改进建议

1. **性能优化**
   - 为 git 命令添加超时控制
   - 考虑使用 `git status --porcelain=v2` 获取结构化输出
   - 缓存 git 可执行文件路径避免重复 `which`

2. **实时状态**
   - 提供可选的强制刷新机制
   - 在特定命令（如 `/status`）后自动刷新 Git 状态

3. **错误可见性**
   - 在 verbose 模式下向用户显示 Git 命令失败信息
   - 区分"非 Git 仓库"和"Git 命令失败"

4. **缓存策略**
   - 考虑为 CLAUDE.md 添加文件监视，变化时自动刷新
   - 提供缓存统计信息（命中率等）用于调试

5. **测试支持**
   - 添加模拟 Git 状态的测试辅助函数
   - 支持注入假的 Git 状态用于单元测试
