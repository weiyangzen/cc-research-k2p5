# src/services/teamMemorySync/watcher.ts 研究文档

## 场景与职责

`watcher.ts` 是 Team Memory Sync 服务的**事件驱动编排层**，负责将本地文件系统的变更转化为对服务器的自动推送。它桥接了用户/模型的本地编辑行为与 `index.ts` 中的同步协议，确保团队记忆文件的修改能够及时、可靠地上传到 Anthropic 服务器。

### 核心场景

1. **自动推送本地编辑**：当用户或模型修改团队记忆目录中的文件后，watcher 在防抖窗口结束后自动触发 `pushTeamMemory`。
2. **首次启动拉取**：在 watcher 启动时，先执行一次 `pullTeamMemory`，确保新会话或新设备能够快速获取团队已有的共享记忆。
3. **优雅关闭与 Flush**：进程退出时，watcher 尝试清空待推送的变更，尽最大努力避免数据丢失。
4. **错误抑制与恢复**：遇到不可恢复的错误（如认证失效、条目过多）时，停止自动重试以防止无限循环；当用户通过删除文件等方式修复问题后，自动恢复推送。

### 职责边界

| 职责 | 说明 |
|------|------|
| 文件监听 | 使用 Node.js `fs.watch({ recursive: true })` 监听团队记忆目录 |
| 防抖调度 | 2 秒 debounce，避免频繁写入触发多次推送 |
| 生命周期管理 | 启动、停止、状态重置（含测试专用入口） |
| 错误分类与抑制 | 区分永久错误与临时错误，对永久错误抑制重试 |
| 推送执行 | 调用 `index.ts` 的 `pushTeamMemory` 并处理结果 |
| 埋点上报 | 记录启动、推送失败抑制等事件 |

---

## 功能点目的

### 2.1 `startTeamMemoryWatcher` — 启动入口

```typescript
export async function startTeamMemoryWatcher(): Promise<void>
```

**目的**：在 CLI 初始化阶段启动团队记忆同步系统。

**前置检查链**（任一不满足则直接返回）：
1. `feature('TEAMMEM')` — 编译期/运行期功能开关。
2. `isTeamMemoryEnabled()` — 自动记忆功能是否开启（团队记忆依赖自动记忆目录）。
3. `isTeamMemorySyncAvailable()` — 用户是否已使用第一方 Anthropic OAuth 认证。
4. `getGithubRepo()` — 当前目录是否有 `github.com` 远程仓库。

**为什么先检查 `getGithubRepo()`？**
- 团队记忆在服务端是按 GitHub Repo 隔离的。如果本地没有 GitHub 远程，后续的 Pull/Push 必然失败。
- 提前检查可避免 watcher 启动后进入 "无限 `no_repo` 错误 → 调度推送 → 再失败" 的噪声循环。

**启动流程**：
1. 创建新的 `SyncState` 实例。
2. 执行初始 `pullTeamMemory`。
3. 无论初始 Pull 成功与否，**无条件启动文件监听**。
4. 上报 `tengu_team_mem_sync_started` 事件。

**无条件启动监听的原因**：
- 对于全新仓库（服务器上尚无团队记忆），如果此时不启动 watcher，那么 Claude 的第一次团队记忆写入将完全依赖 `PostToolUse` hook 调用 `notifyTeamMemoryWrite`。
- 但模型写入团队记忆的频率较低，新加入的协作者可能在 "bootstrap dead zone" 中停留数天都收不到更新。因此即使服务器为空，也要保持监听就绪状态。

### 2.2 `startFileWatcher` — 文件系统监听

```typescript
async function startFileWatcher(teamDir: string): Promise<void>
```

**目的**：在团队记忆目录上建立递归文件系统监听。

**技术选型**：使用 Node.js 原生 `fs.watch(teamDir, { persistent: true, recursive: true }, callback)`，而非 `chokidar`。

**为什么不使用 chokidar？**
- chokidar 4+ 移除了 fsevents 原生绑定。
- 在 Bun 运行时环境下，chokidar 的 fallback 使用 kqueue（macOS），这要求为每个被监视的文件保持一个打开的文件描述符（fd）。
- 对于 500+ 团队记忆文件的场景，这意味着 500+ 永久占用的 fd（已通过 `lsof` 验证）。
- 而 `fs.watch({ recursive: true })` 在 macOS 上由 Bun 映射为 FSEvents，仅需 **O(1) 个 fd**（实测 60 个文件跨 5 个子目录仅占用 2 个 fd）。
- 在 Linux 上，inotify 需要为每个子目录创建一个 watch，但团队记忆通常嵌套较浅，因此 O(subdirs) 仍在可接受范围内。

**事件处理逻辑**：
- `filename === null`：某些平台（如 Linux）的 `fs.watch` 可能不提供文件名，直接调度推送。
- `pushSuppressedReason !== null`：当前处于错误抑制状态时，通过 `stat(join(teamDir, filename))` 判断事件类型。
  - 若 `stat` 抛出 `ENOENT`，视为文件删除（unlink），这是用户修复 `too-many-entries` 问题的典型动作，因此**清除抑制状态**并调度推送。
  - 其他情况忽略事件，保持抑制。
- 正常状态：直接调用 `schedulePush()`。

### 2.3 `schedulePush` / `executePush` — 防抖推送

```typescript
function schedulePush(): void
async function executePush(): Promise<void>
```

**目的**：将文件系统事件收敛为一次实际的网络推送。

**`schedulePush` 行为**：
- 若 `pushSuppressedReason !== null`，直接忽略。
- 设置 `hasPendingChanges = true`。
- 清除已有的 debounce timer，重新设置 2 秒定时器。
- 若定时器触发时仍有推送在进行中（`pushInProgress`），则递归调用 `schedulePush`，等待当前推送完成后再发起新推送。

**`executePush` 行为**：
- 设置 `pushInProgress = true`。
- 调用 `pushTeamMemory(syncState)`。
- 成功后清除 `hasPendingChanges`。
- 失败后若错误为永久错误（`isPermanentFailure`），且尚未设置抑制原因，则设置 `pushSuppressedReason` 并上报 `tengu_team_mem_push_suppressed` 事件。

### 2.4 `isPermanentFailure` — 永久错误判定

```typescript
export function isPermanentFailure(r: TeamMemorySyncPushResult): boolean
```

**目的**：区分" retry 也无法自愈"的错误与"下次可能成功"的临时错误。

**判定逻辑**：
- `errorType === 'no_oauth'` 或 `'no_repo'` → 永久错误（客户端前置检查，无状态码）。
- `httpStatus` 在 400-499 之间，但排除 409（并发冲突，服务器状态变化，重试可解）和 429（速率限制，退火后可解）→ 永久错误。

**典型永久错误**：
- 401/403：认证或权限问题（除非 token 能被刷新，但 `pushTeamMemory` 内部已调用 `checkAndRefreshOAuthTokenIfNeeded`）。
- 404：仓库在服务端不存在（罕见，因为 `getGithubRepo` 已过滤）。
- 413：条目过多，超出服务器限制。

**抑制机制的意义**：
- 历史问题（BQ Mar 14-16）：一台 `no_oauth` 设备在 2.5 天内发射了 16.7 万次 push 事件。抑制机制彻底杜绝了这种无限重试风暴。
- 抑制状态仅在以下情况清除：
  1. 检测到文件删除（unlink）事件。
  2. 会话重启（进程重新启动）。

### 2.5 `notifyTeamMemoryWrite` — 显式通知入口

```typescript
export async function notifyTeamMemoryWrite(): Promise<void>
```

**目的**：为 `PostToolUse` hook 提供一个显式触发推送的入口，弥补 `fs.watch` 的可靠性缺陷。

**为什么需要显式通知？**
- `fs.watch` 在以下场景可能丢失事件：
  - 文件在 watcher 启动的同一 tick 内被写入（竞态）。
  - 平台对快速连续写入进行了事件合并（coalescing）。
- `sessionFileAccessHooks.ts` 在 `FileEditTool` / `FileWriteTool` 完成团队记忆文件写入后，调用 `notifyTeamMemoryWrite()`。
- 如果 `fs.watch` 也捕获了同一事件，`schedulePush` 的 debounce 机制会自然合并，不会导致重复推送。

### 2.6 `stopTeamMemoryWatcher` — 优雅关闭

```typescript
export async function stopTeamMemoryWatcher(): Promise<void>
```

**目的**：在进程退出时清理资源并 flush 待推送数据。

**关闭流程**：
1. 清除 debounce timer。
2. 关闭 `fs.watch` 实例。
3. 等待当前进行中的推送（`currentPushPromise`）完成。
4. 若仍有待推送变更（`hasPendingChanges`）且未被抑制，则再执行一次 `pushTeamMemory`。

**边界说明**：
- 整个关闭流程受限于进程 graceful shutdown 的 2 秒预算。
- 如果 HTTP PUT 在 2 秒内未完成，`process.exit()` 会强制终止进程，此时第 4 步的 flush 是 best-effort。

### 2.7 测试专用辅助函数

```typescript
export function _resetWatcherStateForTesting(opts?: { ... }): void
export function _startFileWatcherForTesting(dir: string): Promise<void>
```

**目的**：解决 `feature('TEAMMEM')` 在测试环境下通常为 `false` 导致的初始化困难。

- `_resetWatcherStateForTesting`：重置所有模块级状态变量（watcher、timer、push 标志、syncState 等），允许测试直接驱动 `notifyTeamMemoryWrite` 和 `stopTeamMemoryWatcher`。
- `_startFileWatcherForTesting`：绕过 `feature('TEAMMEM')` 检查，直接启动真实 `fs.watch`，用于 fd 数量回归测试。

---

## 具体技术实现

### 3.1 模块级状态管理

`watcher.ts` 使用了一组模块级变量来维护运行时状态：

```typescript
let watcher: FSWatcher | null = null
let debounceTimer: ReturnType<typeof setTimeout> | null = null
let pushInProgress = false
let hasPendingChanges = false
let currentPushPromise: Promise<void> | null = null
let watcherStarted = false
let pushSuppressedReason: string | null = null
let syncState: SyncState | null = null
```

**设计权衡**：
- 与 `index.ts` 的 "每个调用方传入独立 `SyncState`" 不同，`watcher.ts` 是**单例服务**，一个 CLI 会话只有一个 watcher 实例，因此模块级状态是合理且必要的。
- 测试通过 `_resetWatcherStateForTesting` 获得对单例状态的可控性。

### 3.2 防抖与并发控制

```
文件变更事件
    │
    ▼
schedulePush()
    │
    ├──► pushSuppressedReason !== null ? 忽略
    │
    ├──► clearTimeout(debounceTimer)
    │
    └──► setTimeout(() => {
             if (pushInProgress) {
               schedulePush()  // 递归等待
               return
             }
             currentPushPromise = executePush()
         }, DEBOUNCE_MS)
```

**并发安全**：
- `pushInProgress` 标志确保同一时刻只有一个 `pushTeamMemory` 在执行。
- 如果在推送期间又有新事件，debounce timer 会在推送完成后重新触发（通过递归 `schedulePush`），不会丢失变更。

### 3.3 错误抑制恢复机制

```typescript
if (pushSuppressedReason !== null) {
  void stat(join(teamDir, filename)).catch((err: NodeJS.ErrnoException) => {
    if (err.code !== 'ENOENT') return
    pushSuppressedReason = null
    schedulePush()
  })
  return
}
```

**为什么用 `stat` + `ENOENT` 来判断 unlink？**
- `fs.watch` 的 `rename` 事件同时对应 add、change、unlink 三种操作，事件参数本身不提供类型区分。
- `stat` 失败且错误码为 `ENOENT` 意味着文件已不存在，因此推断为删除操作。
- 对于 `no_oauth` 抑制，用户通常不会通过删除团队记忆文件来恢复，因此抑制会持续到会话重启——这是正确行为。
- 对于 `too-many-entries`（413）抑制，删除文件是用户最直接的恢复手段，因此需要在此清除抑制。

### 3.4 与 setup.ts 的集成

**文件**：`src/setup.ts`，第 365-369 行

```typescript
if (feature('TEAMMEM')) {
  void import('./services/teamMemorySync/watcher.js').then(m =>
    m.startTeamMemoryWatcher()
  )
}
```

- 使用动态 `import` 延迟加载 `watcher.ts`，避免在 `TEAMMEM` 关闭的构建中将其打包进主入口。
- `void` 前缀表示不 await，watcher 启动是后台行为，不应阻塞 `setup()` 的后续流程。
- 该调用位于 `!isBareMode()` 分支内，因此 `--bare` / `SIMPLE` 模式完全跳过团队记忆功能。

### 3.5 与 sessionFileAccessHooks.ts 的集成

**文件**：`src/utils/sessionFileAccessHooks.ts`，第 188-206 行

```typescript
if (feature('TEAMMEM') && filePath && teamMemPaths!.isTeamMemFile(filePath)) {
  switch (input.tool_name) {
    case FILE_EDIT_TOOL_NAME:
      logEvent('tengu_team_mem_file_edit', { ...subagentProps })
      teamMemWatcher?.notifyTeamMemoryWrite()
      break
    case FILE_WRITE_TOOL_NAME:
      logEvent('tengu_team_mem_file_write', { ...subagentProps })
      teamMemWatcher?.notifyTeamMemoryWrite()
      break
  }
}
```

- 该 hook 在 `PostToolUse` 阶段执行，即工具调用结果已返回给模型后。
- 它作为 `fs.watch` 的**补充触发器**，确保即使文件系统事件丢失，推送仍能被调度。

---

## 关键代码路径与文件引用

### 4.1 核心文件结构

```
src/services/teamMemorySync/
├── index.ts         ← pullTeamMemory, pushTeamMemory, SyncState
├── watcher.ts       ← 当前文件（事件监听与调度）
├── types.ts         ← TeamMemorySyncPushResult 等类型
├── secretScanner.ts ← 不直接交互
└── teamMemSecretGuard.ts ← 不直接交互
```

### 4.2 关键代码路径

#### 4.2.1 初始化路径

```
src/setup.ts:365-369
    │
    ▼
startTeamMemoryWatcher() [watcher.ts:252-305]
    │
    ├──► feature('TEAMMEM') 检查
    ├──► isTeamMemoryEnabled() 检查
    ├──► isTeamMemorySyncAvailable() 检查
    ├──► getGithubRepo() 检查
    │
    ├──► createSyncState() [index.ts:121-127]
    │
    ├──► pullTeamMemory(syncState) [index.ts:770-867]
    │       └──► 可能写入远程条目到本地
    │
    ├──► startFileWatcher(getTeamMemPath()) [watcher.ts:167-229]
    │       └──► fs.watch({ recursive: true })
    │
    └──► logEvent('tengu_team_mem_sync_started')
```

#### 4.2.2 文件变更触发推送路径

```
fs.watch callback [watcher.ts:179-207]
    │
    ├──► filename !== null && pushSuppressedReason !== null
    │       └──► stat() 检查 ENOENT
    │               ├──► ENOENT → 清除抑制 → schedulePush()
    │               └──► 其他 → 忽略
    │
    └──► schedulePush() [watcher.ts:132-145]
            └──► 2s debounce
                    └──► executePush() [watcher.ts:84-127]
                            └──► pushTeamMemory(syncState) [index.ts:889-1146]
```

#### 4.2.3 PostToolUse 显式通知路径

```
src/utils/sessionFileAccessHooks.ts:188-206
    │
    └──► teamMemWatcher?.notifyTeamMemoryWrite() [watcher.ts:314-319]
            └──► schedulePush()
```

#### 4.2.4 优雅关闭路径

```
registerCleanup(async () => stopTeamMemoryWatcher()) [watcher.ts:228]
    │
    └──► stopTeamMemoryWatcher() [watcher.ts:327-352]
            ├──► clearTimeout(debounceTimer)
            ├──► watcher.close()
            ├──► await currentPushPromise
            └──► if (hasPendingChanges) pushTeamMemory(syncState)
```

---

## 依赖与外部交互

### 5.1 内部依赖

| 模块 | 符号 | 用途 |
|------|------|------|
| `bun:bundle` | `feature` | `TEAMMEM` 功能开关 |
| `fs` | `watch`, `FSWatcher` | 递归文件系统监听 |
| `fs/promises` | `mkdir`, `stat` | 创建目录、判断文件是否存在 |
| `path` | `join` | 拼接监听目录与事件文件名 |
| `../../memdir/teamMemPaths.js` | `getTeamMemPath`, `isTeamMemoryEnabled` | 获取目录路径、判断是否启用 |
| `../../utils/cleanupRegistry.js` | `registerCleanup` | 注册进程退出清理回调 |
| `../../utils/debug.js` | `logForDebugging` | 调试日志 |
| `../../utils/errors.js` | `errorMessage` | 提取错误信息 |
| `../../utils/git.js` | `getGithubRepo` | 获取 GitHub 仓库标识 |
| `../analytics/index.js` | `logEvent` | 遥测事件上报 |
| `./index.js` | `createSyncState`, `isTeamMemorySyncAvailable`, `pullTeamMemory`, `pushTeamMemory` | 同步核心逻辑 |
| `./types.js` | `TeamMemorySyncPushResult` | 推送结果类型 |

### 5.2 外部依赖

无直接 npm 包依赖。`fs.watch` 为 Node.js/Bun 内置 API。

### 5.3 交互关系图

```
                    ┌─────────────────┐
                    │   setup.ts      │
                    │ (CLI 初始化)     │
                    └────────┬────────┘
                             │ import()
                             ▼
                    ┌─────────────────┐
                    │   watcher.ts    │
                    │ (当前模块)       │
                    └────────┬────────┘
           ┌─────────────────┼─────────────────┐
           │                 │                 │
           ▼                 ▼                 ▼
    ┌────────────┐    ┌────────────┐    ┌─────────────────────┐
    │  index.ts  │    │  fs.watch  │    │ sessionFileAccessHooks│
    │ pull/push  │    │ (文件事件)  │    │   (PostToolUse)      │
    └────────────┘    └────────────┘    └─────────────────────┘
```

---

## 风险、边界与改进建议

### 6.1 风险

| 风险 | 等级 | 说明 | 现有防护 |
|------|------|------|----------|
| 无限推送循环 | 高 | 认证失效等永久错误导致 watcher 反复调度推送 | `pushSuppressedReason` 抑制机制 |
| fd 泄漏 | 中 | 大量文件监听导致进程 fd 耗尽 | 使用 `fs.watch({recursive:true})` 替代 chokidar/kqueue |
| 竞态丢失事件 | 中 | watcher 启动与文件写入发生在同一 tick | `notifyTeamMemoryWrite()` 显式补偿 |
| 关闭时数据丢失 | 低 | 2 秒 graceful shutdown 预算内 HTTP 未完成 | best-effort flush |
| 跨平台行为差异 | 低 | `fs.watch` 在不同 OS 上事件语义不同 | macOS FSEvents / Linux inotify 均已验证可接受 |

### 6.2 边界情况

1. **快速连续编辑**：2 秒 debounce 会将多次编辑合并为一次推送，减少网络请求。
2. **推送期间又有编辑**：`pushInProgress` 标志阻止并发推送；新事件会在当前推送结束后通过递归 `schedulePush` 再次触发。
3. **空团队记忆目录**：`startFileWatcher` 会先执行 `mkdir(teamDir, { recursive: true })`，因此即使目录不存在也能正常启动监听。
4. **非 GitHub 仓库**：`getGithubRepo()` 返回 `null` 时直接跳过启动，不产生任何副作用。
5. **文件删除**：本地删除不会触发上传（`index.ts` 的 delta 逻辑只上传变更/新增），也不会从服务器删除该文件。下次 Pull 时文件会被恢复。
6. **会话重启后首次启动**：`createSyncState()` 创建全新状态，不依赖磁盘上的持久化状态，因此不存在状态损坏或过期问题。

### 6.3 改进建议

1. **持久化抑制状态**
   - 当前 `pushSuppressedReason` 仅在内存中，会话重启后会丢失，导致错误再次爆发。
   - 建议将抑制状态写入临时文件或 session storage，在会话恢复时读取，减少重复错误上报。

2. **可视化同步状态**
   - 当前用户无法直观感知团队记忆的同步状态（是否已同步、是否有错误）。
   - 建议在 CLI 状态栏或系统提示中展示小型指示器（如 `Team mem: synced` / `Team mem: 3 pending` / `Team mem: error`）。

3. **支持批量编辑的更长防抖**
   - 当前固定 2 秒 debounce。对于用户通过脚本批量生成多个团队记忆文件的场景，2 秒可能不够。
   - 可考虑根据事件频率动态调整 debounce（如检测到高频事件时延长至 5 秒）。

4. **增强错误恢复提示**
   - 当 `pushSuppressedReason` 为 `http_413`（条目过多）时，可向用户主动输出建议："Team memory has too many files. Please consolidate or remove some files to resume sync."
   - 当为 `no_oauth` 时，提示用户重新登录。

5. **引入文件级 mtime 缓存**
   - 当前任何 `fs.watch` 事件都会触发 `pushTeamMemory`，后者会遍历整个目录并计算所有文件的哈希。
   - 可在 watcher 层维护一个 `Map<filename, mtime>`，仅当 `mtime` 变化时才将文件纳入 delta 计算，显著降低大目录的推送开销。

6. **补充 watcher 层单元测试**
   - 当前依赖 `_resetWatcherStateForTesting` 和 `_startFileWatcherForTesting` 进行测试，但未见独立的测试文件。
   - 建议补充：
     - debounce 行为测试（多次事件是否合并为一次推送）。
     - `isPermanentFailure` 边界测试（各种状态码组合）。
     - 抑制与恢复测试（unlink 是否清除抑制）。
     - fd 数量回归测试（验证递归 watch 不随文件数线性增长）。
