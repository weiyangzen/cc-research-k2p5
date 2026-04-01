# 研究文档：src/commands/heapdump

> 研究范围：代码、脚本、配置、测试及必要实现上下文。不包含 README/docs/Docs/markdown 等文档作为研究目标。
> 生成时间：2026-03-31

---

## 1. 场景与职责

`src/commands/heapdump` 是 Claude Code CLI 中一个**内部调试命令**（`isHidden: true`），用于在运行时手动捕获 Node.js/Bun 进程的 V8 堆快照（heap snapshot）并输出到用户桌面。该命令主要服务于 Anthropic 内部员工（`ant` 用户），用于排查内存泄漏、分析堆内存分布以及定位原生内存（native memory）与 V8 堆内存之间的异常增长。

### 1.1 使用场景
- **手动触发**：内部用户在 TUI 中输入 `/heapdump`，立即生成堆快照文件。
- **内存告警联动**：当进程 `heapUsed` 超过 1.5GB 时，`MemoryUsageIndicator` 组件会在 TUI 中显示高内存使用警告，并附带 `/heapdump` 提示，引导用户手动执行该命令。
- **非交互模式支持**：命令声明 `supportsNonInteractive: true`，意味着在 `--non-interactive` 或远程桥接场景下仍可被调用。

### 1.2 职责边界
- **不负责自动 dump**：当前实现中，`/heapdump` 仅响应显式用户调用；没有后台守护线程在内存阈值到达时自动执行 dump（尽管底层服务 `heapDumpService.ts` 的接口已预留了 `auto-1.5GB` 触发类型）。
- **不负责堆分析**：仅生成 `.heapsnapshot` 文件和 JSON 诊断文件，分析工作由开发者在 Chrome DevTools 等外部工具中完成。
- **Ant-only 可见性**：`MemoryUsageIndicator` 组件通过编译期常量 `USER_TYPE` 做死代码消除（dead-code elimination），外部构建中不会渲染该提示。

---

## 2. 功能点目的

### 2.1 核心功能
| 功能 | 说明 |
|------|------|
| 生成 V8 Heap Snapshot | 调用 `v8.getHeapSnapshot()` 或 `Bun.generateHeapSnapshot()` 获取完整堆内存图，保存为 `.heapsnapshot` 文件。 |
| 生成内存诊断 JSON | 同时输出一份结构化诊断数据，包含 `process.memoryUsage()`、`v8.getHeapStatistics()`、活跃句柄数、文件描述符数、潜在泄漏分析等。 |
| 桌面输出 | 文件默认输出到 `~/Desktop`（跨平台适配 macOS、Windows/WSL、Linux）。 |
| 匿名化与权限 | 输出文件设置 `mode: 0o600`，仅限当前用户可读。 |
| 遥测上报 | 每次执行通过 `logEvent('tengu_heap_dump', {...})` 上报成功/失败、触发方式、dump 序号。 |

### 2.2 诊断文件的设计意图
`heapDumpService.ts` 中的 `captureMemoryDiagnostics()` 会生成一份 `MemoryDiagnostics` 对象，其关键字段设计目的如下：
- **`trigger: 'manual' | 'auto-1.5GB'`**：区分用户手动触发与（未来可能的）自动触发。
- **`dumpNumber`**：支持同一会话多次 dump 的序号追踪（当前手动触发时始终为 0）。
- **`memoryUsage.rss / heapUsed / external / arrayBuffers`**：帮助判断泄漏发生在 V8 堆内（heap）还是原生内存（rss - heap）。
- **`v8HeapStats.detachedContexts`**：检测 iframe/VM context 泄漏。
- **`activeHandles / activeRequests / openFileDescriptors`**：检测事件循环句柄泄漏或文件描述符泄漏。
- **`analysis.potentialLeaks`**：基于启发式规则（如 nativeMemory > heapUsed、activeHandles > 100、增长速率 > 100MB/h）给出初步泄漏嫌疑列表。
- **`smapsRollup`**：Linux 专属，读取 `/proc/self/smaps_rollup` 获取内核级内存分布。

---

## 3. 具体技术实现

### 3.1 目录结构与文件清单

```
src/commands/heapdump/
├── index.ts      # 命令元数据定义（Command 对象）
└── heapdump.ts   # 命令执行入口，调用 heapDumpService

相关依赖文件：
src/utils/heapDumpService.ts              # 核心服务：诊断采集 + 堆快照写入
src/commands.ts                           # 命令注册中心
src/components/MemoryUsageIndicator.tsx   # 内存高告警 UI（ant-only）
src/hooks/useMemoryUsage.ts               # 10s 轮询的内存监控 Hook
src/types/command.ts                      # Command / LocalCommand 类型定义
src/bootstrap/state.ts                    # getSessionId()
src/services/analytics/index.ts           # logEvent()
src/utils/debug.ts                        # logForDebugging()
src/utils/log.ts                          # logError()
src/utils/errors.ts                       # toError()
src/utils/file.ts                         # getDesktopPath()
src/utils/fsOperations.ts                 # getFsImplementation()
src/utils/slowOperations.ts               # jsonStringify()
src/utils/format.ts                       # formatFileSize()
```

### 3.2 命令注册与类型

**`src/commands/heapdump/index.ts`**
```typescript
const heapDump = {
  type: 'local',
  name: 'heapdump',
  description: 'Dump the JS heap to ~/Desktop',
  isHidden: true,
  supportsNonInteractive: true,
  load: () => import('./heapdump.js'),
} satisfies Command
```
- `type: 'local'` 表示该命令在本地执行，不经过 LLM prompt 扩展。
- `load` 使用动态导入实现懒加载，避免启动时加载 `heapDumpService`。
- 在 `src/commands.ts` 中通过 `import heapDump from './commands/heapdump/index.js'` 引入，并加入 `COMMANDS()` 数组。

**`src/commands/heapdump/heapdump.ts`**
```typescript
export async function call(): Promise<{ type: 'text'; value: string }> {
  const result = await performHeapDump()
  if (!result.success) {
    return { type: 'text', value: `Failed to create heap dump: ${result.error}` }
  }
  return { type: 'text', value: `${result.heapPath}\n${result.diagPath}` }
}
```
- `call()` 是 `LocalCommandModule` 的标准接口，返回 `text` 类型结果，在 TUI 中以纯文本形式展示生成的两个文件路径。

### 3.3 核心服务：heapDumpService.ts

#### 3.3.1 执行流程（performHeapDump）

```
performHeapDump(trigger='manual', dumpNumber=0)
  │
  ├─► 1. 获取 sessionId
  │
  ├─► 2. captureMemoryDiagnostics(trigger, dumpNumber)
  │     ├─ process.memoryUsage()
  │     ├─ v8.getHeapStatistics()
  │     ├─ process.resourceUsage()
  │     ├─ process._getActiveHandles().length
  │     ├─ process._getActiveRequests().length
  │     ├─ (可选) /proc/self/fd 计数
  │     ├─ (可选) /proc/self/smaps_rollup 读取
  │     └─ 启发式分析 → potentialLeaks[]
  │
  ├─► 3. logForDebugging 打印内存状态摘要
  │
  ├─► 4. 确保 Desktop 目录存在（getDesktopPath + fs.mkdir）
  │
  ├─► 5. 构造文件名
  │     heap:  {sessionId}.heapsnapshot
  │     diag:  {sessionId}-diagnostics.json
  │     （若 dumpNumber > 0 则插入 `-dump{N}` 后缀）
  │
  ├─► 6. 先写 diagnostics JSON（廉价、安全）
  │     使用 jsonStringify() + fs.writeFile，mode=0o600
  │
  ├─► 7. 再写 heap snapshot（可能崩溃或耗时）
  │     调用 writeHeapSnapshot(filepath)
  │
  ├─► 8. logEvent 上报成功
  │
  └─► 返回 { success, heapPath, diagPath }
```

**关键设计决策**：诊断文件**先于**堆快照写入。注释明确说明：
> "Diagnostics are written BEFORE the heap snapshot is captured, because the V8 heap snapshot serialization can crash for very large heaps."

这确保即使堆快照生成失败（例如超大堆导致 OOM 或段错误），仍然保留一份轻量的诊断 JSON 供后续分析。

#### 3.3.2 跨运行时堆快照写入（writeHeapSnapshot）

```typescript
async function writeHeapSnapshot(filepath: string): Promise<void> {
  if (typeof Bun !== 'undefined') {
    // Bun 路径：同步写入 ArrayBuffer，避免跨线程字符串克隆
    writeFileSync(filepath, Bun.generateHeapSnapshot('v8', 'arraybuffer'), { mode: 0o600 })
    Bun.gc(true)  // 强制 GC 尽快释放快照占用的内存
    return
  }
  // Node.js 路径：使用流式 pipeline 避免内存峰值
  const writeStream = createWriteStream(filepath, { mode: 0o600 })
  const heapSnapshotStream = getHeapSnapshot()
  await pipeline(heapSnapshotStream, writeStream)
}
```

- **Bun**：当前版本不支持流式 heap snapshot，因此使用同步 `writeFileSync` 直接写入 `ArrayBuffer`。代码中显式禁用 `no-sync-fs` lint 规则，并附带解释：避免将巨大的 heap snapshot 字符串克隆到工作线程。写入后调用 `Bun.gc(true)` 尝试立即回收快照内存。
- **Node.js**：使用 `stream/promises.pipeline` 将 `v8.getHeapSnapshot()` 返回的 ReadableStream 直接管道到文件写入流，降低内存峰值。

#### 3.3.3 诊断数据结构（MemoryDiagnostics）

```typescript
export type MemoryDiagnostics = {
  timestamp: string
  sessionId: string
  trigger: 'manual' | 'auto-1.5GB'
  dumpNumber: number
  uptimeSeconds: number
  memoryUsage: { heapUsed, heapTotal, external, arrayBuffers, rss }
  memoryGrowthRate: { bytesPerSecond, mbPerHour }
  v8HeapStats: { heapSizeLimit, mallocedMemory, peakMallocedMemory, detachedContexts, nativeContexts }
  v8HeapSpaces?: Array<{ name, size, used, available }>
  resourceUsage: { maxRSS, userCPUTime, systemCPUTime }
  activeHandles: number
  activeRequests: number
  openFileDescriptors?: number
  analysis: { potentialLeaks: string[], recommendation: string }
  smapsRollup?: string
  platform: string
  nodeVersion: string
  ccVersion: string  // MACRO.VERSION
}
```

### 3.4 内存监控与 UI 联动

**`src/hooks/useMemoryUsage.ts`**
- 使用 `useInterval(..., 10_000)` 每 10 秒轮询一次 `process.memoryUsage().heapUsed`。
- 阈值：
  - `HIGH_MEMORY_THRESHOLD = 1.5 GB`
  - `CRITICAL_MEMORY_THRESHOLD = 2.5 GB`
- 当状态为 `normal` 时返回 `null`，避免不必要的 React 重渲染。

**`src/components/MemoryUsageIndicator.tsx`**
- 仅在 `USER_TYPE === 'ant'` 的构建中生效（通过编译期常量做死代码消除）。
- 当 `status` 为 `high` 或 `critical` 时，渲染一行带颜色的文本：
  ```
  High memory usage (1.6GB) · /heapdump
  ```
- 颜色：`high` → `warning`（黄色），`critical` → `error`（红色）。

---

## 4. 关键代码路径与文件引用

### 4.1 用户输入 `/heapdump` 后的完整调用链

```
TUI / REPL
  │
  ▼
解析 slash command → 匹配 Command 对象
  │
  ▼
src/commands.ts: findCommand('heapdump', commands)
  │
  ▼
src/commands/heapdump/index.ts: load() → import('./heapdump.js')
  │
  ▼
src/commands/heapdump/heapdump.ts: call()
  │
  ▼
src/utils/heapDumpService.ts: performHeapDump('manual', 0)
  ├─ captureMemoryDiagnostics('manual', 0)
  ├─ getDesktopPath()
  ├─ getFsImplementation().mkdir(...)
  ├─ writeFile(diagPath, jsonStringify(diagnostics, null, 2), { mode: 0o600 })
  ├─ writeHeapSnapshot(heapPath)
  │   ├─ Bun path: Bun.generateHeapSnapshot() + writeFileSync + Bun.gc(true)
  │   └─ Node path: pipeline(getHeapSnapshot(), createWriteStream())
  ├─ logEvent('tengu_heap_dump', { triggerManual: true, success: true })
  └─ return { success: true, heapPath, diagPath }
```

### 4.2 桌面路径解析逻辑

**`src/utils/file.ts: getDesktopPath()`**
- **macOS**：`~/Desktop`
- **Windows/WSL**：
  1. 尝试从 `USERPROFILE` 推导 `/mnt/c/.../Desktop`
  2. 若失败，遍历 `/mnt/c/Users` 下非系统目录查找 `Desktop`
- **Linux/其他**：先尝试 `~/Desktop`，不存在则回退到 `~`

### 4.3 文件权限

所有输出文件均使用 `mode: 0o600`（rw-------），在 `writeFile` 和 `createWriteStream` 中显式传入，防止堆快照中可能包含的敏感内存数据被其他用户读取。

---

## 5. 依赖与外部交互

### 5.1 内部模块依赖图

```
src/commands/heapdump/heapdump.ts
  └── src/utils/heapDumpService.ts
        ├── node:fs (createWriteStream, writeFileSync)
        ├── node:fs/promises (readdir, readFile, writeFile)
        ├── node:path (join)
        ├── node:stream/promises (pipeline)
        ├── node:v8 (getHeapSnapshot, getHeapSpaceStatistics, getHeapStatistics)
        ├── src/bootstrap/state.js (getSessionId)
        ├── src/services/analytics/index.js (logEvent)
        ├── src/utils/debug.js (logForDebugging)
        ├── src/utils/errors.js (toError)
        ├── src/utils/file.js (getDesktopPath)
        ├── src/utils/fsOperations.js (getFsImplementation)
        ├── src/utils/log.js (logError)
        └── src/utils/slowOperations.js (jsonStringify)

src/commands/heapdump/index.ts
  └── src/commands.js (Command type)

src/components/MemoryUsageIndicator.tsx
  ├── src/hooks/useMemoryUsage.js
  ├── src/ink.js (Box, Text)
  └── src/utils/format.js (formatFileSize)
```

### 5.2 外部系统/运行时接口

| 接口 | 来源 | 用途 |
|------|------|------|
| `v8.getHeapSnapshot()` | Node.js built-in | 获取流式堆快照 |
| `v8.getHeapStatistics()` | Node.js built-in | V8 堆统计 |
| `v8.getHeapSpaceStatistics()` | Node.js built-in | 各堆空间细分（Bun 不支持） |
| `process.memoryUsage()` | Node.js process | RSS、heapUsed、external 等 |
| `process.resourceUsage()` | Node.js process | 峰值 RSS、CPU 时间 |
| `process._getActiveHandles()` | Node.js internal | 活跃句柄计数 |
| `process._getActiveRequests()` | Node.js internal | 活跃请求计数 |
| `/proc/self/fd` | Linux procfs | 打开文件描述符计数 |
| `/proc/self/smaps_rollup` | Linux procfs | 详细内存映射汇总 |
| `Bun.generateHeapSnapshot()` | Bun runtime | Bun 下的堆快照生成 |
| `Bun.gc(true)` | Bun runtime | 强制垃圾回收 |

### 5.3 遥测事件

每次 `performHeapDump` 无论成败都会发送 `tengu_heap_dump` 事件，metadata 包含：
- `triggerManual: boolean`
- `triggerAuto15GB: boolean`
- `dumpNumber: number`
- `success: boolean`

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 大堆快照可能导致进程崩溃
`heapDumpService.ts` 的注释已明确指出：
> "the V8 heap snapshot serialization can crash for very large heaps"

这是 V8 本身的限制，当堆内存达到数 GB 时，`getHeapSnapshot()` 在序列化过程中可能触发 OOM 或段错误。当前缓解措施是先写 diagnostics JSON，确保至少保留诊断数据。

#### 6.1.2 Bun 路径使用同步 I/O 的内存峰值
Bun 不支持流式 heap snapshot，必须将整个快照以 `ArrayBuffer` 形式生成后再同步写入磁盘。对于大堆，这会短暂占用双倍于快照大小的内存（堆内对象 + ArrayBuffer）。`Bun.gc(true)` 只能缓解，无法消除峰值。

#### 6.1.3 `auto-1.5GB` 触发类型已预留但未使用
`performHeapDump` 和 `captureMemoryDiagnostics` 均接受 `trigger: 'auto-1.5GB'` 参数，但当前代码中没有任何调用方实际传入该值。`MemoryUsageIndicator` 仅做 UI 提示，不会自动执行 dump。这意味着：
- 如果用户未注意到 UI 提示，高内存问题可能不会被记录。
- 在无人值守或长时间运行的会话中，内存泄漏可能导致进程在用户手动 dump 前就已崩溃。

#### 6.1.4 跨平台桌面路径的 WSL 探测存在不确定性
`getDesktopPath()` 在 WSL 下通过遍历 `/mnt/c/Users` 来猜测桌面路径，若用户目录结构非标准（如域用户、OneDrive 重定向），可能回退到 Linux 的 `~/Desktop` 甚至 `~`，导致用户找不到输出文件。

#### 6.1.5 `process._getActiveHandles()` / `_getActiveRequests()` 是内部 API
虽然这两个 API 在 Node.js 中已稳定存在多年，但它们带有下划线前缀，理论上存在未来版本被移除或行为变更的风险。

### 6.2 边界条件

| 边界 | 行为 |
|------|------|
| Desktop 目录不存在 | `getFsImplementation().mkdir(dumpDir)` 使用 `recursive: true`，会自动创建。 |
| 同一会话多次 dump | 文件名始终基于 `sessionId`，第二次会覆盖第一次（因为 `dumpNumber` 手动触发时固定为 0）。 |
| Bun 下 `getHeapSpaceStatistics()` 不可用 | 被 `try/catch` 包裹，静默忽略，`v8HeapSpaces` 字段为 `undefined`。 |
| 非 Linux 平台 | `/proc/self/fd` 和 `/proc/self/smaps_rollup` 读取失败，被 `try/catch` 包裹，`openFileDescriptors` 和 `smapsRollup` 为 `undefined`。 |
| 写入失败 | 返回 `{ success: false, error: message }`，并上报 `logEvent` 失败事件。 |

### 6.3 改进建议

#### 6.3.1 实现自动 heap dump（auto-1.5GB）
在 `useMemoryUsage` hook 或一个独立的后台监控模块中，当内存首次超过 `HIGH_MEMORY_THRESHOLD` 且状态从 `normal` 变为 `high` 时，自动调用 `performHeapDump('auto-1.5GB', ++autoDumpCount)`。这可以确保在无人值守时也能捕获第一次泄漏现场。需要注意：
- 增加防抖（如 30 秒内只自动 dump 一次）。
- 自动 dump 后通过 `logForDebugging` 和 `logEvent` 明确记录，避免用户困惑。
- 在 `MemoryUsageIndicator` 中显示 "Auto heap dump saved to ..." 的提示。

#### 6.3.2 解决同一会话多次 dump 的覆盖问题
当前手动调用始终使用 `dumpNumber = 0`，导致文件被覆盖。建议：
- 在 `heapdump.ts` 的 `call()` 中维护一个模块级计数器，或从 `state.ts` 中存储 `sessionDumpCount`，每次手动调用也递增文件名后缀。
- 或者更简单：在文件名中加入时间戳（如 `sessionId-YYYYMMDD-HHmmss.heapsnapshot`）。

#### 6.3.3 增强 WSL 桌面路径探测的可靠性
可以读取 Windows 注册表或 `wslpath` 命令（若可用）来获取准确的 Windows 桌面路径，而不是遍历 `/mnt/c/Users`。

#### 6.3.4 为 `_getActiveHandles` / `_getActiveRequests` 增加降级逻辑
若未来 Node.js 移除这两个 API，可降级为仅记录 `process.memoryUsage()` 和 `v8.getHeapStatistics()`，避免整个诊断采集失败。

#### 6.3.5 增加堆快照大小限制或预估
在调用 `writeHeapSnapshot` 前，若 `heapUsed` 超过某个极高阈值（如 4GB），可在返回的文本中附加警告："Heap is very large; snapshot may fail or take a long time." 让用户有心理预期。

#### 6.3.6 补充单元测试
当前未找到针对 `heapdump` 命令或 `heapDumpService` 的单元测试。建议增加：
- 对 `captureMemoryDiagnostics` 的 mock 测试（mock `process.memoryUsage`、`v8.getHeapStatistics` 等）。
- 对 `getDesktopPath` 的跨平台路径测试。
- 对 `writeHeapSnapshot` 的 Bun/Node 分支覆盖测试（使用内存文件系统 mock）。

---

## 7. 附录：关键类型与接口速查

### 7.1 HeapDumpResult
```typescript
export type HeapDumpResult = {
  success: boolean
  heapPath?: string
  diagPath?: string
  error?: string
}
```

### 7.2 Command 定义（heapdump）
```typescript
{
  type: 'local',
  name: 'heapdump',
  description: 'Dump the JS heap to ~/Desktop',
  isHidden: true,
  supportsNonInteractive: true,
  load: () => Promise<{ call: LocalCommandCall }>
}
```

### 7.3 文件命名规则
```
{sessionId}{-dump{N}}.heapsnapshot
{sessionId}{-dump{N}}-diagnostics.json
```
其中 `{-dump{N}}` 仅在 `dumpNumber > 0` 时出现。
