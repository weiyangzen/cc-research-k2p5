# fileChangedWatcher.ts 研究文档

## 场景与职责

`fileChangedWatcher.ts` 实现了文件变更监控和 CWD（当前工作目录）变更 Hook 的协调模块。它使用 `chokidar` 库监视文件系统变化，并在适当的时机触发 `FileChanged` 和 `CwdChanged` 类型的 Hook。

**核心职责：**
1. 初始化和管理文件系统监视器（FSWatcher）
2. 解析和合并静态/动态监视路径
3. 处理文件变更事件（change/add/unlink）
4. 协调 CWD 变更时的 Hook 执行
5. 管理动态监视路径的更新

**典型使用场景：**
- 监视 `.envrc`、`.env` 等环境配置文件的变化
- 在 CWD 变更时自动执行环境设置脚本
- 动态添加/移除监视路径（通过 Hook 输出）

## 功能点目的

### 模块级状态

```typescript
let watcher: FSWatcher | null = null           // chokidar 监视器实例
let currentCwd: string                         // 当前工作目录
let dynamicWatchPaths: string[] = []           // 动态添加的监视路径
let dynamicWatchPathsSorted: string[] = []     // 排序后的路径（用于比较）
let initialized = false                        // 初始化标志
let hasEnvHooks = false                        // 是否有环境相关 Hook
let notifyCallback: ((text: string, isError: boolean) => void) | null = null
```

### 主要功能函数

| 函数 | 目的 |
|------|------|
| `initializeFileChangedWatcher` | 初始化文件监视器 |
| `setEnvHookNotifier` | 设置通知回调函数 |
| `updateWatchPaths` | 更新动态监视路径 |
| `onCwdChangedForHooks` | CWD 变更时的处理函数 |
| `resetFileChangedWatcherForTesting` | 测试清理函数 |

## 具体技术实现

### 初始化流程

```typescript
export function initializeFileChangedWatcher(cwd: string): void {
  if (initialized) return
  initialized = true
  currentCwd = cwd

  const config = getHooksConfigFromSnapshot()
  hasEnvHooks =
    (config?.CwdChanged?.length ?? 0) > 0 ||
    (config?.FileChanged?.length ?? 0) > 0

  if (hasEnvHooks) {
    registerCleanup(async () => dispose())
  }

  const paths = resolveWatchPaths(config)
  if (paths.length === 0) return

  startWatching(paths)
}
```

**关键流程：**
1. 检查是否已初始化（幂等）
2. 从配置快照检查是否有环境相关 Hook
3. 如果有，注册清理函数
4. 解析并启动监视

### 路径解析

```typescript
function resolveWatchPaths(config?: ReturnType<typeof getHooksConfigFromSnapshot>): string[] {
  const matchers = (config ?? getHooksConfigFromSnapshot())?.FileChanged ?? []

  const staticPaths: string[] = []
  for (const m of matchers) {
    if (!m.matcher) continue
    for (const name of m.matcher.split('|').map(s => s.trim())) {
      if (!name) continue
      staticPaths.push(isAbsolute(name) ? name : join(currentCwd, name))
    }
  }

  return [...new Set([...staticPaths, ...dynamicWatchPaths])]
}
```

**路径格式：**
- `matcher` 字段支持管道符分隔的多个文件名（如 `".envrc|.env"`）
- 支持绝对路径和相对路径
- 静态路径与动态路径合并后去重

### 启动监视

```typescript
function startWatching(paths: string[]): void {
  logForDebugging(`FileChanged: watching ${paths.length} paths`)
  watcher = chokidar.watch(paths, {
    persistent: true,
    ignoreInitial: true,
    awaitWriteFinish: { stabilityThreshold: 500, pollInterval: 200 },
    ignorePermissionErrors: true,
  })
  watcher.on('change', p => handleFileEvent(p, 'change'))
  watcher.on('add', p => handleFileEvent(p, 'add'))
  watcher.on('unlink', p => handleFileEvent(p, 'unlink'))
}
```

**chokidar 配置：**
- `persistent: true` - 保持进程运行
- `ignoreInitial: true` - 忽略初始扫描事件
- `awaitWriteFinish` - 等待写入完成（防止部分写入触发事件）
- `ignorePermissionErrors: true` - 忽略权限错误

### 文件事件处理

```typescript
function handleFileEvent(path: string, event: 'change' | 'add' | 'unlink'): void {
  logForDebugging(`FileChanged: ${event} ${path}`)
  void executeFileChangedHooks(path, event)
    .then(({ results, watchPaths, systemMessages }) => {
      if (watchPaths.length > 0) {
        updateWatchPaths(watchPaths)
      }
      for (const msg of systemMessages) {
        notifyCallback?.(msg, false)
      }
      for (const r of results) {
        if (!r.succeeded && r.output) {
          notifyCallback?.(r.output, true)
        }
      }
    })
    .catch(e => {
      notifyCallback?.(errorMessage(e), true)
    })
}
```

**处理流程：**
1. 执行 `FileChanged` Hook
2. 处理返回的 `watchPaths`（动态更新监视列表）
3. 发送系统消息（成功）
4. 发送错误输出（失败）

### 动态路径更新

```typescript
export function updateWatchPaths(paths: string[]): void {
  if (!initialized) return
  const sorted = paths.slice().sort()
  if (
    sorted.length === dynamicWatchPathsSorted.length &&
    sorted.every((p, i) => p === dynamicWatchPathsSorted[i])
  ) {
    return  // 无变化，跳过
  }
  dynamicWatchPaths = paths
  dynamicWatchPathsSorted = sorted
  restartWatching()
}
```

**优化：**
- 使用排序后的数组比较，避免不必要的重启
- 只在路径集合实际变化时才重启监视器

### CWD 变更处理

```typescript
export async function onCwdChangedForHooks(oldCwd: string, newCwd: string): Promise<void> {
  if (oldCwd === newCwd) return

  const config = getHooksConfigFromSnapshot()
  const currentHasEnvHooks =
    (config?.CwdChanged?.length ?? 0) > 0 ||
    (config?.FileChanged?.length ?? 0) > 0
  if (!currentHasEnvHooks) return

  currentCwd = newCwd

  await clearCwdEnvFiles()
  const hookResult = await executeCwdChangedHooks(oldCwd, newCwd).catch(e => {...})
  
  dynamicWatchPaths = hookResult.watchPaths
  dynamicWatchPathsSorted = hookResult.watchPaths.slice().sort()
  
  // 发送消息通知...

  if (initialized) {
    restartWatching()
  }
}
```

**处理流程：**
1. 检查是否有环境相关 Hook
2. 清除旧的 CWD 环境文件缓存
3. 执行 `CwdChanged` Hook
4. 更新动态监视路径
5. 重启文件监视器（使用新的 CWD）

## 关键代码路径与文件引用

### 依赖关系

**导入依赖：**
- `chokidar` - 文件系统监视库
- `path` - `isAbsolute`, `join`
- `../cleanupRegistry.js` - `registerCleanup`
- `../debug.js` - `logForDebugging`
- `../errors.js` - `errorMessage`
- `../hooks.js` - `executeCwdChangedHooks`, `executeFileChangedHooks`, `HookOutsideReplResult`
- `../sessionEnvironment.js` - `clearCwdEnvFiles`
- `./hooksConfigSnapshot.js` - `getHooksConfigFromSnapshot`

**被调用方：**
- `src/utils/hooks.ts` - 调用 `initializeFileChangedWatcher` 和 `onCwdChangedForHooks`
- `src/utils/cwd.ts` - CWD 变更时调用 `onCwdChangedForHooks`

### 配置来源

```typescript
const config = getHooksConfigFromSnapshot()
```

配置来自 `hooksConfigSnapshot.ts`，该模块在应用启动时捕获一次配置快照。

### Hook 执行结果处理

```typescript
// 来自 executeFileChangedHooks / executeCwdChangedHooks
type HookOutsideReplResult = {
  succeeded: boolean
  output?: string
  watchPaths?: string[]
  systemMessage?: string
  // ...
}
```

## 依赖与外部交互

### 与 chokidar 的交互

使用 `chokidar` 库进行高效的文件系统监视：
- 支持原生 OS 事件（fsevents 在 macOS）
- 自动轮询回退
- 处理边界情况（部分写入、权限错误）

### 与 Hook 系统的交互

通过 `executeFileChangedHooks` 和 `executeCwdChangedHooks` 执行 Hook：
- Hook 可以返回新的监视路径
- Hook 可以输出系统消息
- Hook 失败时发送错误通知

### 与会话环境的交互

```typescript
await clearCwdEnvFiles()
```

在 CWD 变更时清除环境文件缓存，确保新目录的环境被正确加载。

### 与清理系统的交互

```typescript
if (hasEnvHooks) {
  registerCleanup(async () => dispose())
}
```

注册应用关闭时的清理函数，确保监视器被正确关闭。

## 风险、边界与改进建议

### 已知风险

1. **资源泄漏**
   - 如果 `dispose()` 没有被调用，chokidar 监视器可能保持打开的文件描述符
   - 在长时间运行的进程中可能导致 EMFILE 错误

2. **竞态条件**
   - CWD 变更和文件事件可能并发发生
   - 虽然使用了 `void` 来触发异步操作，但缺乏明确的序列化

3. **路径遍历攻击**
   - 如果 Hook 返回恶意构造的 `watchPaths`，可能监视敏感目录
   - 建议：验证动态路径是否在项目目录内

4. **性能问题**
   - 监视大量文件或目录可能导致高 CPU/内存使用
   - 没有限制监视路径的数量

### 边界情况

1. **配置为空**
   - 如果没有 `FileChanged` 或 `CwdChanged` Hook，模块不会启动监视器
   - 这是预期的优化行为

2. **路径不存在**
   - chokidar 会监视不存在的路径，并在它们被创建时触发事件
   - 这是 chokidar 的正常行为

3. **快速 CWD 切换**
   - 如果 CWD 快速连续变更，可能触发多次 Hook 执行
   - 没有防抖机制

4. **Hook 执行超时**
   - Hook 执行有超时，但文件监视器继续运行
   - 超时 Hook 不会阻塞其他文件事件

### 改进建议

1. **添加路径验证**
   ```typescript
   function validateWatchPath(path: string): boolean {
     const resolved = resolve(path)
     const cwd = getCwd()
     // 确保路径在 CWD 内或是绝对路径
     return resolved.startsWith(cwd) || isAbsolute(path)
   }
   ```

2. **实现防抖**
   ```typescript
   const debouncedOnCwdChanged = debounce(onCwdChangedForHooks, 100)
   ```

3. **添加监视限制**
   ```typescript
   const MAX_WATCH_PATHS = 100
   if (paths.length > MAX_WATCH_PATHS) {
     logForDebugging(`Too many watch paths: ${paths.length}, truncating to ${MAX_WATCH_PATHS}`)
     paths = paths.slice(0, MAX_WATCH_PATHS)
   }
   ```

4. **改进错误恢复**
   ```typescript
   watcher.on('error', error => {
     logForDebugging(`Watcher error: ${error}`, { level: 'error' })
     // 尝试重启监视器
     restartWatching()
   })
   ```

5. **添加指标收集**
   - 文件事件频率
   - Hook 执行时间
   - 活跃监视路径数量

6. **支持排除模式**
   ```typescript
   watcher = chokidar.watch(paths, {
     ignored: /node_modules|\.git/,
     // ...
   })
   ```

7. **优化 CWD 变更处理**
   - 使用队列序列化 CWD 变更处理
   - 取消正在进行的旧 Hook 执行
