# src/utils/skills 目录研究文档

## 目录结构

```
src/utils/skills/
└── skillChangeDetector.ts    # 技能变更检测器 - 监听技能文件变化并触发重载
```

---

## 场景与职责

`src/utils/skills/` 目录包含 **Skill Change Detector（技能变更检测器）** 模块，负责监控 Claude Code 技能目录的文件变化并动态重载技能系统。

### 核心职责

1. **文件系统监听**：使用 `chokidar` 库监听技能目录（skills/commands）的文件变化
2. **变更防抖处理**：批量处理快速连续的文件变更事件，避免频繁重载
3. **缓存清理**：在技能变更时清理相关缓存（skill caches、command caches）
4. **事件通知**：通过 Signal 机制通知订阅者技能已变更
5. **生命周期管理**：提供初始化和销毁接口，支持优雅关闭

### 使用场景

- **开发场景**：开发者在 `~/.claude/skills/` 或项目 `.claude/skills/` 目录中编辑技能文件时，自动检测变更并重载
- **Git 操作**：执行 git checkout/merge 等操作批量变更技能文件时，批量处理变更事件
- **动态技能加载**：当动态发现的技能被加载时，触发命令缓存刷新
- **会话恢复**：在会话恢复时重新初始化技能监听

---

## 功能点目的

### 1. 文件变更监听 (`initialize`)

**目的**：建立对技能目录的文件系统监听。

**监听路径**：
- 用户技能目录：`~/.claude/skills/`
- 用户命令目录：`~/.claude/commands/`
- 项目技能目录：`.claude/skills/`
- 项目命令目录：`.claude/commands/`
- 额外添加目录：`--add-dir` 指定的目录下的 `.claude/skills/`

**技术细节**：
- 使用 `chokidar.watch()` 建立持久化监听
- 监听深度限制为 2（技能使用 `skill-name/SKILL.md` 格式）
- 忽略 `.git` 目录和特殊文件类型（sockets、FIFOs、devices）
- 使用 `awaitWriteFinish` 等待文件写入稳定（默认 1000ms）

### 2. Bun 死锁规避 (`USE_POLLING`)

**目的**：规避 Bun 运行时原生 `fs.watch()` 的死锁问题。

**背景**：
- Bun 的 `PathWatcherManager` 在主线程关闭 watcher 时，若 File Watcher 线程正在投递事件，可能导致两个线程在 `__ulock_wait2` 中死锁
- 参考 issues: `oven-sh/bun#27469`, `#26385`

**实现**：
```typescript
const USE_POLLING = typeof Bun !== 'undefined'
```
- 在 Bun 环境下使用 `stat()` 轮询代替原生 watch
- 轮询间隔 2000ms（ skill 文件变更频率低，降低 stat() 调用次数）

### 3. 变更防抖 (`scheduleReload`)

**目的**：将快速连续的多个文件变更事件合并为单次重载。

**机制**：
- 使用 `RELOAD_DEBOUNCE_MS = 300ms` 的防抖定时器
- 收集防抖期间的所有变更路径到 `pendingChangedPaths` Set
- 防抖结束后批量处理，避免事件循环死锁

**触发流程**：
1. 文件变更 → `handleChange(path)`
2. 记录变更路径 → `pendingChangedPaths.add(path)`
3. 重置防抖定时器 → `clearTimeout(reloadTimer)` + `setTimeout`
4. 防抖到期 → 执行 `executeConfigChangeHooks` → `clearSkillCaches()` → `clearCommandsCache()` → `skillsChanged.emit()`

### 4. 配置变更钩子 (`executeConfigChangeHooks`)

**目的**：在技能重载前执行用户定义的 `ConfigChange` 钩子。

**流程**：
1. 批量执行 `ConfigChange` 类型钩子（查询参数固定为 `'skills'`）
2. 检查是否有阻塞结果 (`hasBlockingResult`)
3. 若被阻塞，取消本次重载并记录调试日志
4. 若未被阻塞，继续执行缓存清理和通知

### 5. 缓存清理与通知

**清理的缓存**：
- `clearSkillCaches()` - 清理技能目录命令缓存 (`getSkillDirCommands`)
- `clearCommandsCache()` - 清理命令缓存（包括插件命令、技能索引等）
- `resetSentSkillNames()` - 重置已发送技能名称记录（使技能列表重新注入对话）

**通知机制**：
- 通过 `skillsChanged.emit()` 触发 Signal
- 订阅者：`useSkillsChange.ts` 钩子，用于刷新 UI 中的命令列表

### 6. 动态技能加载回调 (`onDynamicSkillsLoaded`)

**目的**：在动态技能加载时清理命令缓存（不清理技能缓存）。

**区别**：
- 使用 `clearCommandMemoizationCaches()` 而非 `clearCommandsCache()`
- 避免清理刚加载的动态技能
- 触发 `skillsChanged.emit()` 通知 UI 更新

### 7. 测试支持 (`resetForTesting`)

**目的**：为测试提供状态重置能力。

**功能**：
- 关闭现有 watcher
- 清除防抖定时器
- 清空待处理路径集合
- 清空 Signal 监听器
- 重置初始化状态
- 支持注入测试覆盖参数（timing constants）

---

## 具体技术实现

### 关键数据结构

```typescript
// 模块级状态
let watcher: FSWatcher | null = null           // chokidar watcher 实例
let reloadTimer: ReturnType<typeof setTimeout> | null = null  // 防抖定时器
const pendingChangedPaths = new Set<string>()  // 待处理的变更路径
let initialized = false                        // 初始化标志
let disposed = false                           // 销毁标志
const skillsChanged = createSignal()           // 变更信号

// 测试覆盖参数
let testOverrides: {
  stabilityThreshold?: number   // 文件稳定等待时间
  pollInterval?: number         // 文件稳定性轮询间隔
  reloadDebounce?: number       // 重载防抖时间
  chokidarInterval?: number     // chokidar 轮询间隔
} | null = null
```

### 关键流程

#### 初始化流程 (`initialize`)
```
1. 检查 initialized/disposed 标志，防止重复初始化
2. 注册动态技能加载回调（仅一次）
3. 获取可监听路径列表 (getWatchablePaths)
   - 检查各技能目录是否存在（通过 fs.stat）
   - 返回存在的路径数组
4. 创建 chokidar watcher
   - 配置：persistent, ignoreInitial, depth: 2
   - 配置：awaitWriteFinish（文件稳定检测）
   - 配置：ignored（忽略 .git 和特殊文件）
   - 配置：usePolling（Bun 环境下启用）
5. 注册事件处理器：add, change, unlink
6. 注册清理函数到 cleanupRegistry
```

#### 变更处理流程 (`handleChange` → `scheduleReload`)
```
handleChange(path):
  1. 记录调试日志
  2. 发送分析事件 tengu_skill_file_changed
  3. 调用 scheduleReload(path)

scheduleReload(path):
  1. 将路径添加到 pendingChangedPaths
  2. 清除现有防抖定时器
  3. 设置新的防抖定时器（300ms）
  4. 定时器到期后：
     a. 获取所有待处理路径
     b. 执行 ConfigChange 钩子
     c. 若未被阻塞：
        - clearSkillCaches()
        - clearCommandsCache()
        - resetSentSkillNames()
        - skillsChanged.emit()
```

#### 销毁流程 (`dispose`)
```
1. 设置 disposed 标志
2. 从 cleanupRegistry 注销清理函数
3. 关闭 watcher（返回 Promise）
4. 清除防抖定时器
5. 清空 pendingChangedPaths
6. 清空 Signal 监听器
```

### 外部 API

```typescript
export const skillChangeDetector = {
  initialize,      // 初始化监听
  dispose,         // 销毁监听
  subscribe,       // 订阅变更事件（导出 skillsChanged.subscribe）
  resetForTesting, // 测试重置
}
```

---

## 关键代码路径与文件引用

### 核心文件

| 文件 | 职责 |
|------|------|
| `src/utils/skills/skillChangeDetector.ts` | 技能变更检测器实现 |
| `src/utils/signal.ts` | Signal 原语实现（createSignal） |
| `src/utils/cleanupRegistry.ts` | 全局清理函数注册表 |

### 调用方（订阅者）

| 文件 | 调用方式 | 用途 |
|------|----------|------|
| `src/hooks/useSkillsChange.ts` | `skillChangeDetector.subscribe(handleChange)` | React 钩子，监听技能变更刷新命令列表 |
| `src/main.tsx` | `skillChangeDetector.initialize()` | 应用启动时初始化 |
| `src/cli/print.ts` | `skillChangeDetector.initialize()` | CLI 模式启动时初始化 |

### 被调用方（依赖）

| 文件 | 导入内容 | 用途 |
|------|----------|------|
| `src/skills/loadSkillsDir.ts` | `clearSkillCaches`, `onDynamicSkillsLoaded`, `getSkillsPath` | 技能加载和缓存管理 |
| `src/commands.ts` | `clearCommandMemoizationCaches`, `clearCommandsCache` | 命令缓存管理 |
| `src/utils/attachments.ts` | `resetSentSkillNames` | 重置已发送技能名称 |
| `src/utils/hooks.ts` | `executeConfigChangeHooks`, `hasBlockingResult` | 执行配置变更钩子 |
| `src/utils/debug.ts` | `logForDebugging` | 调试日志 |
| `src/utils/fsOperations.ts` | `getFsImplementation` | 文件系统操作抽象 |
| `src/utils/cleanupRegistry.ts` | `registerCleanup` | 注册清理函数 |
| `src/bootstrap/state.ts` | `getAdditionalDirectoriesForClaudeMd` | 获取额外目录 |
| `src/services/analytics/index.ts` | `logEvent` | 分析事件上报 |

---

## 依赖与外部交互

### 运行时依赖

| 依赖 | 用途 |
|------|------|
| `chokidar` | 跨平台文件系统监听库 |
| `path` (platformPath) | 路径处理（跨平台兼容） |

### 内部模块依赖

```
skillChangeDetector.ts
├── src/bootstrap/state.ts          # getAdditionalDirectoriesForClaudeMd
├── src/commands.ts                 # clearCommandMemoizationCaches, clearCommandsCache
├── src/services/analytics/index.ts # logEvent
├── src/skills/loadSkillsDir.ts     # clearSkillCaches, getSkillsPath, onDynamicSkillsLoaded
├── src/utils/attachments.ts        # resetSentSkillNames
├── src/utils/cleanupRegistry.ts    # registerCleanup
├── src/utils/debug.ts              # logForDebugging
├── src/utils/fsOperations.ts       # getFsImplementation
├── src/utils/hooks.ts              # executeConfigChangeHooks, hasBlockingResult
└── src/utils/signal.ts             # createSignal
```

### 配置参数

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `FILE_STABILITY_THRESHOLD_MS` | 1000 | 文件写入稳定等待时间 |
| `FILE_STABILITY_POLL_INTERVAL_MS` | 500 | 文件稳定性轮询间隔 |
| `RELOAD_DEBOUNCE_MS` | 300 | 重载防抖时间 |
| `POLLING_INTERVAL_MS` | 2000 | chokidar 轮询间隔（Bun 模式） |

---

## 风险、边界与改进建议

### 已知风险

1. **Bun 死锁问题**
   - **风险**：Bun 原生 `fs.watch()` 存在死锁 bug
   - **缓解**：使用 `stat()` 轮询模式（`usePolling: true`）
   - **跟踪**：等待上游修复（oven-sh/bun#27469, #26385）

2. **高频变更事件**
   - **风险**：git 操作或批量更新时可能产生大量文件事件
   - **缓解**：300ms 防抖 + 批量处理路径集合
   - **边界**：若防抖期间持续有新变更，重载可能延迟

3. **ConfigChange 钩子阻塞**
   - **风险**：用户钩子可能阻塞技能重载
   - **行为**：被阻塞时仅记录调试日志，不通知用户

4. **内存泄漏风险**
   - **风险**：watcher 未正确关闭可能导致资源泄漏
   - **缓解**：注册 cleanupRegistry，dispose 时关闭 watcher

### 边界条件

1. **路径不存在**：`getWatchablePaths` 中通过 `fs.stat` 检查，不存在则跳过
2. **权限错误**：`ignorePermissionErrors: true` 忽略权限错误
3. **符号链接**：通过 `depth: 2` 和 `awaitWriteFinish` 处理
4. **特殊文件类型**：忽略 sockets、FIFOs、devices（EOPNOTSUPP 规避）

### 改进建议

1. **可观测性增强**
   - 添加技能重载耗时指标（从检测到完成）
   - 添加防抖触发次数指标（监控高频变更场景）

2. **配置化**
   - 将 timing constants 暴露为环境变量或配置项
   - 允许用户调整防抖时间和轮询间隔

3. **错误处理**
   - ConfigChange 钩子阻塞时，考虑向用户展示通知
   - watcher 启动失败时提供更详细的诊断信息

4. **性能优化**
   - 考虑使用更高效的批量变更检测算法（如基于 inode 的对比）
   - 对于大型技能目录，考虑增量加载而非全量刷新

5. **测试覆盖**
   - 添加 Bun 死锁场景的回归测试
   - 添加高频变更场景的稳定性测试
   - 添加 ConfigChange 钩子阻塞场景的测试

---

## 附录：相关代码片段

### Signal 实现（src/utils/signal.ts）

```typescript
export type Signal<Args extends unknown[] = []> = {
  subscribe: (listener: (...args: Args) => void) => () => void
  emit: (...args: Args) => void
  clear: () => void
}

export function createSignal<Args extends unknown[] = []>(): Signal<Args> {
  const listeners = new Set<(...args: Args) => void>()
  return {
    subscribe(listener) {
      listeners.add(listener)
      return () => { listeners.delete(listener) }
    },
    emit(...args) {
      for (const listener of listeners) listener(...args)
    },
    clear() {
      listeners.clear()
    },
  }
}
```

### 使用示例（src/hooks/useSkillsChange.ts）

```typescript
export function useSkillsChange(
  cwd: string | undefined,
  onCommandsChange: (commands: Command[]) => void,
): void {
  const handleChange = useCallback(async () => {
    if (!cwd) return
    try {
      clearCommandsCache()
      const commands = await getCommands(cwd)
      onCommandsChange(commands)
    } catch (error) {
      if (error instanceof Error) {
        logError(error)
      }
    }
  }, [cwd, onCommandsChange])

  useEffect(() => skillChangeDetector.subscribe(handleChange), [handleChange])
}
```

---

*文档生成时间：2026-04-01*
*研究范围：src/utils/skills/skillChangeDetector.ts 及其直接依赖*
