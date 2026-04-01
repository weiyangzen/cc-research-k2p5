# EnterWorktreeTool 深度研究文档

> 研究范围：`src/tools/EnterWorktreeTool/` 及其直接上下文依赖（调用方、被调用方、状态管理、持久化、桥接、恢复路径）。
> 执行器：kimi | 模型：k2p5

---

## 1. 场景与职责

### 1.1 使用场景
`EnterWorktreeTool` 是 Claude Code CLI 中用于** mid-session 动态进入隔离工作区** 的内置工具。它解决的核心场景是：

- 用户在与 Claude 的当前会话中，明确要求"创建一个 worktree"（"start a worktree", "work in a worktree", "create a worktree" 等显式措辞）。
- 需要在不中断当前会话上下文的前提下，将后续的文件操作、Shell 执行、工具调用切换到一条新的 git 分支 + 独立工作目录中。
- 与 `--worktree` 启动标志的区别：`--worktree` 在**进程启动时**就创建/进入 worktree，而 `EnterWorktreeTool` 是在**会话进行中**响应模型调用，属于动态行为。

### 1.2 核心职责

1. **创建隔离工作区**：通过 `git worktree add` 在 `.claude/worktrees/<slug>` 下创建新的 linked worktree，并基于当前 HEAD（或 origin/default 分支）切出新分支 `worktree-<slug>`。
2. **切换会话工作目录**：将 `process.cwd()`、内部状态 `cwd`、`originalCwd` 全部迁移到 worktree 路径，使后续所有工具（BashTool、FileReadTool、FileEditTool 等）自然在新目录下执行。
3. **保持项目根稳定**：与 `--worktree` 启动路径不同，`EnterWorktreeTool` **不修改 `projectRoot`**。这意味着 skills、history、session storage、CLAUDE.md 的解析仍然锚定在用户最初启动会话的目录，避免"throwaway worktree" 污染长期项目状态。
4. **缓存失效**：进入 worktree 后，清除依赖 CWD 的缓存（system prompt sections、memory file caches、`getPlansDirectory` memoize cache），确保环境信息重新计算。
5. **持久化与恢复**：通过 `saveWorktreeState` 将 worktree 会话写入当前项目的 JSONL 转录（transcript）和项目配置，支持 `--resume` 时自动 `cd` 回 worktree。

---

## 2. 功能点目的

### 2.1 显式触发限制（高门槛）
`prompt.ts` 对模型的使用约束非常严格：
- **仅当用户显式提到 "worktree" 时才调用**。
- 用户说 "create a branch"、"switch branches"、"fix a bug" 时，**必须**使用普通 git 命令，而不是 EnterWorktreeTool。
- 目的是防止模型过度使用 worktree 隔离，把正常的分支操作也包装成 worktree，造成用户磁盘膨胀和认知负担。

### 2.2 与 ExitWorktreeTool 的配对
- `EnterWorktreeTool` 进入后，模型/用户可以在 mid-session 调用 `ExitWorktreeTool` 退出。
- `ExitWorktreeTool` 支持 `action: 'keep'`（保留 worktree 和分支）或 `action: 'remove'`（删除 worktree 和分支）。
- 若会话退出时仍在 worktree 中，UI 会弹出对话框让用户选择保留或删除（该逻辑在 `ExitWorktreeTool` 和 shutdown handler 中实现，不在 EnterWorktreeTool 内）。

### 2.3 与 Async Agent 的兼容性
在 `src/constants/tools.ts` 中，`ENTER_WORKTREE_TOOL_NAME` 被加入 `ASYNC_AGENT_ALLOWED_TOOLS`。这意味着后台子代理（async agents）也被允许使用 EnterWorktreeTool，扩展了并发隔离能力。

---

## 3. 具体技术实现

### 3.1 输入/输出模式

**输入 Schema**（`src/tools/EnterWorktreeTool/EnterWorktreeTool.ts` 第 23–39 行）：
```ts
z.strictObject({
  name: z.string()
    .superRefine((s, ctx) => { validateWorktreeSlug(s) })
    .optional()
})
```
- `name` 可选，用于命名 worktree。若省略，使用 `getPlanSlug()` 生成随机 slug。
- `validateWorktreeSlug` 校验规则：每段只能包含字母、数字、点、下划线、连字符；总长 ≤64；禁止 `.` / `..` 段；允许 `/` 嵌套（如 `asm/feature-foo`）。

**输出 Schema**（第 42–50 行）：
```ts
z.object({
  worktreePath: z.string(),
  worktreeBranch: z.string().optional(),
  message: z.string(),
})
```

### 3.2 关键执行流程（EnterWorktreeTool.call）

源码位置：`src/tools/EnterWorktreeTool/EnterWorktreeTool.ts` 第 77–119 行。

```
1. 检查 getCurrentWorktreeSession()
   → 若已存在，抛出 "Already in a worktree session"

2. 解析主仓库根目录
   mainRepoRoot = findCanonicalGitRoot(getCwd())
   若 mainRepoRoot 存在且不等于当前 cwd：
     process.chdir(mainRepoRoot)
     setCwd(mainRepoRoot)
   （处理从已有 worktree 内部再次创建新 worktree 的场景）

3. 生成 slug
   slug = input.name ?? getPlanSlug()

4. 创建 worktree 会话
   worktreeSession = await createWorktreeForSession(getSessionId(), slug)
   （底层可能走 git worktree add，也可能走用户配置的 WorktreeCreate hook）

5. 切换进程工作目录到 worktree
   process.chdir(worktreeSession.worktreePath)
   setCwd(worktreeSession.worktreePath)
   setOriginalCwd(getCwd())

6. 持久化状态并清理缓存
   saveWorktreeState(worktreeSession)
   clearSystemPromptSections()
   clearMemoryFileCaches()
   getPlansDirectory.cache.clear?.()

7. 记录分析事件
   logEvent('tengu_worktree_created', { mid_session: true })

8. 返回结果给模型
```

### 3.3 底层 worktree 创建（createWorktreeForSession）

源码位置：`src/utils/worktree.ts` 第 702–778 行。

该函数是 EnterWorktreeTool 的核心被调用方，逻辑如下：

1. **Hook 优先**：若用户在 `settings.json` 中配置了 `WorktreeCreate` hook，则调用 `executeWorktreeCreateHook(slug)`，返回 `worktreePath`。这允许非 git VCS（如 Perforce、Mercurial）或自定义隔离方案接入。
2. **Git 回退**：
   - 使用 `findGitRoot(getCwd())` 定位 git 根。
   - 调用 `getOrCreateWorktree(repoRoot, slug, options)`：
     - 若 `.claude/worktrees/<flattenedSlug>` 已存在，通过 `readWorktreeHeadSha` 快速检测并**恢复现有 worktree**（避免重复 `git fetch` 和创建）。
     - 否则执行 `git worktree add -B worktree-<slug> <path> <baseBranch>`，基于 `origin/<defaultBranch>` 或 `HEAD` 创建。
   - 支持 `sparsePaths` 设置：若用户配置了 `worktree.sparsePaths`，会走 `--no-checkout` → `sparse-checkout set --cone` → `checkout HEAD` 的精简检出路径。
3. **后创建设置**（`performPostCreationSetup`）：
   - 复制 `settings.local.json` 到 worktree（传播本地密钥/配置）。
   - 配置 `core.hooksPath` 指向主仓库的 `.husky` 或 `.git/hooks`（解决 husky 相对路径问题）。
   - 根据 `worktree.symlinkDirectories` 设置，对指定目录建立符号链接（避免 `node_modules` 等重复占用磁盘）。
   - 读取主仓库的 `.worktreeinclude` 文件，将匹配模式的 gitignored 文件复制到 worktree（支持大仓库性能优化，使用 `--directory` 折叠完全忽略的目录）。
   - 若启用了 `COMMIT_ATTRIBUTION`，异步安装 `prepare-commit-msg` hook 到 worktree。

### 3.4 状态管理与持久化

#### 3.4.1 内存状态
- `currentWorktreeSession: WorktreeSession | null` 是 `src/utils/worktree.ts` 中的模块级变量（第 156 行）。
- `getCurrentWorktreeSession()` 读取该变量，是 EnterWorktreeTool 和 ExitWorktreeTool 的**唯一入口门控**。
- `restoreWorktreeSession(session | null)` 用于 `--resume` 时恢复该变量。

#### 3.4.2 Bootstrap 状态（state.ts）
`src/bootstrap/state.ts` 维护以下字段：
- `originalCwd`：EnterWorktreeTool 会将其设置为 worktree 路径（与 `--worktree` 启动行为一致）。
- `projectRoot`：**不会被 EnterWorktreeTool 修改**。注释明确说明：
  > "Stable project root - set once at startup (including by --worktree flag), never updated by mid-session EnterWorktreeTool."
- `sessionProjectDir`：用于跨项目 resume，EnterWorktreeTool 不直接修改，但 `saveWorktreeState` 写入的 transcript 路径仍基于原始 projectDir。

#### 3.4.3 磁盘持久化（sessionStorage.ts）
`saveWorktreeState(worktreeSession)` 最终调用 `Project` 类的方法：
- 设置 `currentSessionWorktree` 缓存。
- 在 transcript JSONL 中追加一条 `type: 'worktree-state'` 的 entry，包含 `PersistedWorktreeSession` 对象。
- 该记录支持 `--resume` 时 `restoreWorktreeForResume()` 读取并 `cd` 回 worktree。

### 3.5 桥接模式（Bridge / Remote Control）中的 worktree

#### 3.5.1 bridgeMain.ts
在 CCR（Claude Code Remote）桥接的多会话模式下，`spawnMode === 'worktree'` 时，桥接会为每个新 session 调用 `createAgentWorktree()`（`src/bridge/bridgeMain.ts` 第 983–992 行）。
- 这与 `EnterWorktreeTool` 是**平行但独立**的路径：桥接使用 `createAgentWorktree`（不修改 `currentWorktreeSession`），而 EnterWorktreeTool 使用 `createWorktreeForSession`（修改 `currentWorktreeSession`）。
- 桥接的 worktree 清理在 `onSessionDone` 中通过 `removeAgentWorktree()` 完成。

#### 3.5.2 bridgePointer.ts
`src/bridge/bridgePointer.ts` 实现了 `readBridgePointerAcrossWorktrees()`：
- 当用户运行 `claude remote-control --continue` 时，若当前目录没有 bridge pointer，会 fanout 到所有 git worktree 同级目录查找 freshest pointer。
- 上限 `MAX_WORKTREE_FANOUT = 50`，防止路径ological 仓库导致并行 stat 爆炸。
- 这体现了 worktree 切换对远程恢复路径的影响。

### 3.6 缓存清理协议
EnterWorktreeTool 进入 worktree 后执行三类清理：

1. **`clearSystemPromptSections()`**：清除系统提示各段落缓存，使 `env_info_simple` 等段落在下一次 API 请求时基于新的 CWD 重新计算。
2. **`clearMemoryFileCaches()`**：清除 `claudemd.ts` 中 memoized 的内存文件缓存（如 `.claude/memory/` 内容），避免旧 CWD 的缓存被复用。
3. **`getPlansDirectory.cache.clear?.()`**：清除计划目录缓存，确保 `plans.ts` 基于新 CWD 重新解析 `.claude/plans/`。

`ExitWorktreeTool` 退出时执行对称的清理（`restoreSessionToOriginalCwd` 中同样调用这三项）。

---

## 4. 关键代码路径与文件引用

### 4.1 本目录文件
| 文件 | 职责 |
|------|------|
| `src/tools/EnterWorktreeTool/EnterWorktreeTool.ts` | 工具定义、输入输出 schema、`call()` 实现 |
| `src/tools/EnterWorktreeTool/constants.ts` | `ENTER_WORKTREE_TOOL_NAME = 'EnterWorktree'` |
| `src/tools/EnterWorktreeTool/prompt.ts` | 模型 prompt：使用时机、限制、参数说明 |
| `src/tools/EnterWorktreeTool/UI.tsx` | `renderToolUseMessage` / `renderToolResultMessage`（Ink 组件） |

### 4.2 直接调用方
| 文件 | 引用方式 | 职责 |
|------|----------|------|
| `src/tools.ts` | `import { EnterWorktreeTool }` | 在 `getAllBaseTools()` 中条件注册（`isWorktreeModeEnabled()`） |
| `src/constants/tools.ts` | `ENTER_WORKTREE_TOOL_NAME` | 加入 `ASYNC_AGENT_ALLOWED_TOOLS` |

### 4.3 核心被调用方 / 依赖
| 文件 | 被调用符号 | 职责 |
|------|------------|------|
| `src/utils/worktree.ts` | `createWorktreeForSession`, `getCurrentWorktreeSession`, `validateWorktreeSlug` | worktree 创建、状态管理、slug 校验、git/hook 抽象 |
| `src/utils/sessionStorage.ts` | `saveWorktreeState` | 将 worktree 状态持久化到 transcript JSONL |
| `src/bootstrap/state.ts` | `getSessionId`, `setOriginalCwd` | 会话 ID、原始工作目录状态 |
| `src/utils/git.ts` | `findCanonicalGitRoot` | 解析主仓库根（穿透 worktree） |
| `src/utils/Shell.ts` | `setCwd` | 设置内部 CWD 状态 |
| `src/utils/plans.ts` | `getPlanSlug`, `getPlansDirectory` | slug 生成、计划目录缓存 |
| `src/constants/systemPromptSections.ts` | `clearSystemPromptSections` | 清除系统提示缓存 |
| `src/utils/claudemd.ts` | `clearMemoryFileCaches` | 清除内存文件缓存 |

### 4.4 对称工具（ExitWorktreeTool）
| 文件 | 职责 |
|------|------|
| `src/tools/ExitWorktreeTool/ExitWorktreeTool.ts` | 退出 worktree，恢复原始目录，支持 keep/remove |
| `src/tools/ExitWorktreeTool/constants.ts` | `EXIT_WORKTREE_TOOL_NAME` |
| `src/tools/ExitWorktreeTool/prompt.ts` | 退出工具的模型 prompt |
| `src/tools/ExitWorktreeTool/UI.tsx` | 退出工具的渲染组件 |

### 4.5 恢复与桥接路径
| 文件 | 相关符号 | 职责 |
|------|----------|------|
| `src/utils/sessionRestore.ts` | `restoreWorktreeForResume`, `exitRestoredWorktree` | `--resume` / `--continue` 时恢复或退出 worktree |
| `src/setup.ts` | `setup()` 中 `--worktree` 分支 | 启动时 worktree 创建逻辑（与 EnterWorktreeTool 平行） |
| `src/bridge/bridgeMain.ts` | `createAgentWorktree`, `sessionWorktrees` | 桥接多会话 worktree 创建与清理 |
| `src/bridge/bridgePointer.ts` | `readBridgePointerAcrossWorktrees` | 跨 worktree 查找 bridge pointer |

### 4.6 类型定义
| 文件 | 类型 |
|------|------|
| `src/types/logs.ts` | `PersistedWorktreeSession`, `WorktreeStateEntry` |
| `src/Tool.ts` | `Tool`, `ToolDef`, `buildTool`, `ValidationResult`, `ToolResult` |

---

## 5. 依赖与外部交互

### 5.1 外部进程调用
EnterWorktreeTool 本身不直接 spawn 进程，但通过 `src/utils/worktree.ts` 间接触发大量 `git` 子进程：

- `git worktree add -B <branch> <path> <base>`
- `git fetch origin <defaultBranch>` 或 `git fetch origin pull/<pr>/head`
- `git rev-parse <ref>`
- `git sparse-checkout set --cone -- <paths>`（若配置）
- `git config core.hooksPath <path>`
- `git ls-files --others --ignored --exclude-standard --directory`（`.worktreeinclude`）
- `git branch -D <branch>`（仅在 remove 时）

所有 git 调用均通过 `execFileNoThrow` / `execFileNoThrowWithCwd` 执行，并注入环境变量：
```ts
{ GIT_TERMINAL_PROMPT: '0', GIT_ASKPASS: '' }
```
以防止 git/SSH 在无人值守时挂起等待凭证输入。

### 5.2 配置与设置交互
- **`settings.json` 中的 `worktree.symlinkDirectories`**：控制创建 worktree 后是否对指定目录建立符号链接。
- **`settings.json` 中的 `worktree.sparsePaths`**：控制是否启用 sparse-checkout 精简检出。
- **`WorktreeCreate` / `WorktreeRemove` hooks**：允许非 git 场景自定义 worktree 隔离逻辑。
- **`.worktreeinclude`**：主仓库根目录下的可选文件，使用 `.gitignore` 语法，指定哪些被 git 忽略的文件应被复制到 worktree。

### 5.3 与权限系统的交互
EnterWorktreeTool 通过 `buildTool` 构建，默认继承 `TOOL_DEFAULTS`：
- `isDestructive` → `false`（进入 worktree 本身不删除数据）。
- `isReadOnly` → `false`（会修改进程状态和文件系统）。
- `checkPermissions` → 默认允许（走通用权限系统）。
- `shouldDefer` → `true`：该工具被标记为 deferred，意味着在 ToolSearch 启用时，不会在一开始就把完整 schema 发给模型，而是需要模型先通过 ToolSearch 显式检索到它才能调用。

### 5.4 与 tmux 的交互（间接）
`EnterWorktreeTool` 的 `call()` 签名不接受 `tmuxSessionName`，因此**不会**创建 tmux 会话。这与 `--worktree` 启动路径不同（后者在 `setup.ts` 中可生成 tmux session）。
- 若用户需要 tmux，应在 `--worktree` 启动时使用 CLI 标志，而非 mid-session 的 EnterWorktreeTool。
- `ExitWorktreeTool` 在 remove 时仍会检查并 `killTmuxSession`，以处理 `--worktree` 启动后 mid-session 退出的混合场景。

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 重复进入风险（已防护）
`EnterWorktreeTool.call()` 开头检查 `getCurrentWorktreeSession()`：
```ts
if (getCurrentWorktreeSession()) {
  throw new Error('Already in a worktree session')
}
```
这防止了无限嵌套 worktree。但注意：它只检查**当前会话**通过 `createWorktreeForSession` 创建的 worktree。如果用户通过 `git worktree add` 手动创建了 worktree 并 `cd` 进去，`getCurrentWorktreeSession()` 返回 `null`，因此不会触发该防护。

#### 6.1.2 从 worktree 内部再次创建 worktree
代码通过 `findCanonicalGitRoot(getCwd())` 解析到主仓库根，然后 `chdir` 到主根再创建。这确保了即使当前已经在某个 worktree 里，新 worktree 仍然创建在主仓库的 `.claude/worktrees/` 下，而不是嵌套在现有 worktree 中。

#### 6.1.3 缓存一致性问题
EnterWorktreeTool 手动清除了三类缓存，但以下模块仍可能持有旧 CWD 的隐式状态：
- `src/utils/settings/settingsCache.ts`：设置缓存是在启动时基于原始目录读取的。EnterWorktreeTool 没有重置设置缓存，因此如果 worktree 目录下有独立的 `.claude/settings.json`，模型不会自动感知到它（这与 `--worktree` 启动路径不同，后者会调用 `updateHooksConfigSnapshot()` 重新读取）。
- `src/utils/plugins/loadPluginHooks.ts`：插件 hooks 同样基于启动时的 CWD 加载，mid-session 进入 worktree 不会重新加载插件。

这实际上是**设计上的有意选择**：`projectRoot` 不变，意味着 skills、plugins、settings 仍然锚定原始项目。但如果用户期望 worktree 拥有完全独立的配置环境，这会造成困惑。

#### 6.1.4 Hook-based worktree 的 git 状态盲区
当 `WorktreeCreateHook` 被配置时，`createWorktreeForSession` 走 hook 分支，此时 `hookBased: true`，且不会设置 `originalHeadCommit`、`worktreeBranch` 等字段。这导致 `ExitWorktreeTool` 的 `countWorktreeChanges()` 在尝试统计未提交文件和 commit 数量时，可能因缺少 `originalHeadCommit` 而返回 `null`，进而触发更保守的安全确认流程。这是 fail-closed 的正确行为，但可能增加用户交互步骤。

### 6.2 边界行为

#### 6.2.1 与 `--resume` 的边界
- `restoreWorktreeForResume()` 在 `sessionRestore.ts` 中实现：若 transcript 中最后一条 worktree-state 是对象（非 null），则 `process.chdir(worktreePath)` 并恢复状态。
- 若 worktree 目录已被手动删除，`chdir` 会抛出，`saveWorktreeState(null)` 会被调用以覆盖 stale 缓存。
- `--fork-session` 路径会显式剥离 `worktreeSession`，防止 fork 的退出对话框误删原会话引用的 worktree。

#### 6.2.2 与 AgentTool 的边界
`createAgentWorktree()`（用于子代理隔离）与 `createWorktreeForSession()`（用于 EnterWorktreeTool）是两套 API：
- 前者不修改 `currentWorktreeSession`，不 `chdir`，不持久化到项目配置。
- 后者修改全局会话状态。
这种分离确保了子代理的 worktree 不会与主会话的 EnterWorktreeTool 状态混淆。

#### 6.2.3 与 `clearSessionCaches` 的边界
在 `src/commands/clear/caches.ts` 中，`clearSessionCaches()` 动态导入 `src/tools/AgentTool/loadAgentsDir.js` 以清除 agent definitions cache，并注释说明：
> "Clear agent definitions cache (accumulates per-cwd via EnterWorktreeTool)"

这证实了 EnterWorktreeTool 切换 CWD 会导致 agent definitions 按 CWD 累积，需要在 `/clear` 时显式清理。

### 6.3 改进建议

#### 6.3.1 增加设置缓存刷新选项
当前 EnterWorktreeTool 不刷新 `settingsCache` 和 `hooksConfigSnapshot`。建议：
- 在 `EnterWorktreeTool.call()` 中，若检测到 worktree 目录下存在 `.claude/settings.json`，可选择性地调用 `updateHooksConfigSnapshot()` 并刷新 settings cache，使 worktree 级别的配置生效。
- 或者，在 prompt 中明确告知模型："EnterWorktreeTool 不会重新加载 worktree 本地的 settings.json，技能和配置仍基于原始项目根。"

#### 6.3.2 增强 hook-based worktree 的状态感知
对于 hook-based worktree，建议在 `executeWorktreeCreateHook` 返回的契约中增加可选字段（如 `baseCommit`、`branchName`），使 `ExitWorktreeTool` 的变更统计不再盲目返回 `null`，从而改善用户体验。

#### 6.3.3 考虑 EnterWorktreeTool 的测试覆盖
目前仓库中未找到针对 `EnterWorktreeTool` 或 `ExitWorktreeTool` 的单元测试。建议增加以下测试：
- slug 校验边界（长度、非法字符、路径遍历）。
- 重复进入 worktree 的拒绝行为。
- `findCanonicalGitRoot` 的穿透逻辑（从 worktree 内部创建新 worktree）。
- `saveWorktreeState` / `restoreWorktreeForResume` 的持久化与恢复一致性。
- Hook-based 路径的 fallback 和错误处理。

#### 6.3.4 明确 deferred 工具的搜索阈值
`shouldDefer: true` 意味着 EnterWorktreeTool 在 ToolSearch 架构下需要额外一轮检索。考虑到该工具的使用门槛已经很高（必须用户显式说 "worktree"），若 ToolSearch 的阈值或检索质量不够高，模型可能在用户明确要求时也无法"找到"该工具。建议监控 `tengu_worktree_created` 事件的触发率，评估 deferred 策略是否过度抑制了合理调用。

---

## 7. 附录：数据流简图

```
用户显式说 "worktree"
        │
        ▼
模型调用 EnterWorktreeTool(name?)
        │
        ▼
EnterWorktreeTool.call()
  ├── 检查 getCurrentWorktreeSession() → null
  ├── findCanonicalGitRoot(cwd) → mainRepoRoot
  ├── chdir(mainRepoRoot) + setCwd(mainRepoRoot)
  ├── slug = input.name ?? getPlanSlug()
  ├── createWorktreeForSession(sessionId, slug)
  │     ├── 优先 WorktreeCreateHook
  │     └── 否则 git worktree add -B worktree-<slug> .claude/worktrees/<slug> <base>
  │         └── performPostCreationSetup (settings.local.json, hooksPath, symlinks, .worktreeinclude)
  ├── chdir(worktreePath) + setCwd(worktreePath) + setOriginalCwd(worktreePath)
  ├── saveWorktreeState(worktreeSession) → transcript JSONL
  ├── clearSystemPromptSections() / clearMemoryFileCaches() / getPlansDirectory.cache.clear()
  └── logEvent('tengu_worktree_created')
        │
        ▼
后续 BashTool/FileEditTool 等基于新 CWD 执行
        │
        ▼
用户/模型调用 ExitWorktreeTool(action: 'keep' | 'remove')
  ├── 恢复 originalCwd
  ├── 清理/保留 worktree
  └── 对称缓存清除
```

---

*文档结束*
