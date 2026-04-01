# src/utils/computerUse 深度研究文档

> **研究范围**: Claude Code CLI 的 Computer Use (Chicago MCP) 功能实现  
> **研究对象**: `src/utils/computerUse/` 目录下的 13 个核心文件  
> **执行器**: kimi (k2p5)  
> **时间**: 2026-04-01

---

## 1. 场景与职责

### 1.1 功能定位

`src/utils/computerUse/` 是 Claude Code CLI 中 **Computer Use (计算机控制)** 功能的核心实现模块，代号 "Chicago MCP"。该功能允许 Claude 通过 MCP (Model Context Protocol) 协议直接控制用户的 macOS 计算机，包括：

- **屏幕截图** (`screenshot`, `zoom`)
- **鼠标操作** (`left_click`, `right_click`, `double_click`, `triple_click`, `mouse_move`, `scroll`, `left_click_drag`)
- **键盘输入** (`type`, `key`, `hold_key`)
- **应用管理** (`open_application`, `request_access`, `list_granted_applications`)
- **剪贴板操作** (`read_clipboard`, `write_clipboard`)

### 1.2 使用场景

| 场景 | 描述 |
|------|------|
| GUI 自动化测试 | 自动点击、输入、验证 UI 状态 |
| 跨应用工作流 | 在多个应用间协调操作（如从 Slack 复制信息到 Excel） |
| 无障碍辅助 | 帮助用户自动化重复性 GUI 操作 |
| 远程协助 | 在获得授权后控制用户计算机完成任务 |

### 1.3 与 Cowork (Electron 版) 的关系

该实现是 Cowork (Claude 桌面应用) Computer Use 功能的 CLI 移植版本，关键差异：

- **无窗口环境**: CLI 没有 BrowserWindow，因此没有 `withClickThrough` 逻辑
- **终端检测**: 使用 `getTerminalBundleId()` 检测运行环境 (iTerm、Terminal、VSCode 等)
- **剪贴板**: 使用 `pbcopy`/`pbpaste` 命令而非 Electron clipboard API
- **进程内服务器**: 通过 `createComputerUseMcpServerForCli()` 在进程内运行 MCP 服务器，避免 325MB 的子进程开销

---

## 2. 功能点目的

### 2.1 核心文件职责矩阵

| 文件 | 职责 | 关键功能 |
|------|------|----------|
| `common.ts` | 常量与通用工具 | 服务器名称、终端 Bundle ID 检测、能力声明 |
| `gates.ts` | 功能开关控制 | GrowthBook 动态配置、订阅级别检查 (Max/Pro) |
| `setup.ts` | MCP 配置初始化 | 构建工具列表、动态配置生成 |
| `mcpServer.ts` | 服务器生命周期 | 进程内服务器创建、应用枚举、工具列表构建 |
| `hostAdapter.ts` | 主机适配器 | 实现 `ComputerUseHostAdapter` 接口、权限检查 |
| `executor.ts` | 执行器实现 | `ComputerExecutor` 接口的 CLI 实现 |
| `wrapper.tsx` | 工具调用包装器 | `.call()` 覆盖、会话上下文绑定、权限对话框 |
| `toolRendering.tsx` | UI 渲染 | 工具调用/结果的消息渲染覆盖 |
| `computerUseLock.ts` | 文件锁 | 跨会话互斥锁 (O_EXCL 原子操作) |
| `escHotkey.ts` | 紧急停止 | 全局 Escape 热键注册 (CGEventTap) |
| `drainRunLoop.ts` | 事件循环泵 | CFRunLoop 泵送 (解决 libuv 下 @MainActor 挂起) |
| `cleanup.ts` | 清理逻辑 | 回合结束时的应用恢复、锁释放 |
| `appNames.ts` | 应用名称过滤 | Spotlight 结果过滤、提示注入防护 |
| `swiftLoader.ts` | Swift 模块加载 | `@ant/computer-use-swift` 懒加载 |
| `inputLoader.ts` | Input 模块加载 | `@ant/computer-use-input` 懒加载 |

### 2.2 安全与权限设计

Computer Use 采用多层安全模型：

1. **macOS TCC 权限**
   - Accessibility (辅助功能): 控制鼠标/键盘
   - Screen Recording (屏幕录制): 截图

2. **应用白名单** (`request_access`)
   - 用户必须显式授权每个应用
   - 支持 Sentinel 应用警告 (Terminal、Finder 等高风险应用)

3. **功能子开关** (Sub Gates)
   - `clipboardPasteMultiline`: 多行文本粘贴
   - `mouseAnimation`: 鼠标动画移动
   - `hideBeforeAction`: 操作前隐藏其他应用
   - `autoTargetDisplay`: 自动目标显示器选择
   - `clipboardGuard`: 剪贴板保护

4. **会话锁** (`computerUseLock.ts`)
   - 文件级互斥锁防止多会话并发
   - PID 存活检测 + 过期锁恢复

5. **紧急停止** (`escHotkey.ts`)
   - 全局 Escape 键监听
   - CGEventTap 消费事件 (防止提示注入绕过)

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 初始化流程 (main.tsx)

```
feature('CHICAGO_MCP') && macos && interactive
  ↓
import('src/utils/computerUse/gates.js').getChicagoEnabled()
  ↓
import('src/utils/computerUse/setup.js').setupComputerUseMCP()
  ↓
构建 mcpConfig + allowedTools
  ↓
合并到 dynamicMcpConfig
```

**代码路径**: `src/main.tsx:1608-1630`

#### 3.1.2 工具调用流程

```
MCP Client (client.ts)
  ↓
isComputerUseMCPServer(name) → createComputerUseMcpServerForCli()
  ↓
InProcessTransport (内存通信)
  ↓
wrapper.tsx getComputerUseMCPToolOverrides(toolName).call()
  ↓
buildSessionContext() → bindSessionContext()
  ↓
hostAdapter.ts getComputerUseHostAdapter()
  ↓
executor.ts createCliExecutor() → 具体执行
```

**关键代码路径**:
- `src/services/mcp/client.ts:925-943`
- `src/utils/computerUse/wrapper.tsx:248-286`

#### 3.1.3 权限请求流程

```
工具调用需要权限
  ↓
wrapper.tsx onPermissionRequest → runPermissionDialog()
  ↓
ComputerUseApproval.tsx (React 组件)
  ↓
TCC 检查面板 或 应用列表面板
  ↓
用户选择 → onAllowedAppsChanged → AppState 更新
```

#### 3.1.4 回合结束清理流程

```
query/stopHooks.ts handleStopHooks()
  ↓
feature('CHICAGO_MCP') && !agentId
  ↓
import('../utils/computerUse/cleanup.js')
  ↓
cleanupComputerUseAfterTurn()
  ├─→ unhideComputerUseApps() (恢复隐藏的应用)
  ├─→ unregisterEscHotkey() (注销热键)
  └─→ releaseComputerUseLock() (释放文件锁)
```

**代码路径**: `src/query/stopHooks.ts:164-173`

### 3.2 数据结构

#### 3.2.1 AppState 中的 Computer Use 状态

```typescript
// src/state/AppStateStore.ts:259-299
computerUseMcpState?: {
  // 会话级应用白名单
  allowedApps?: readonly {
    bundleId: string
    displayName: string
    grantedAt: number
  }[]
  // 功能授权标志
  grantFlags?: {
    clipboardRead: boolean
    clipboardWrite: boolean
    systemKeyCombos: boolean
  }
  // 截图尺寸缓存 (用于坐标缩放)
  lastScreenshotDims?: {
    width: number
    height: number
    displayWidth: number
    displayHeight: number
    displayId?: number
    originX?: number
    originY?: number
  }
  // 本回合隐藏的应用 (需要恢复)
  hiddenDuringTurn?: ReadonlySet<string>
  // 显示器选择
  selectedDisplayId?: number
  displayPinnedByModel?: boolean
  displayResolvedForApps?: string
}
```

#### 3.2.2 文件锁结构

```typescript
// src/utils/computerUse/computerUseLock.ts:16-20
type ComputerUseLock = {
  readonly sessionId: string  // 会话唯一标识
  readonly pid: number        // 进程 ID (用于存活检测)
  readonly acquiredAt: number // 获取时间戳
}
```

#### 3.2.3 会话上下文接口

```typescript
// src/utils/computerUse/wrapper.tsx:59-229
ComputerUseSessionContext {
  // 状态读取 (通过 ToolUseContext 代理)
  getAllowedApps: () => AppGrant[]
  getGrantFlags: () => CuGrantFlags
  getSelectedDisplayId: () => number | undefined
  getLastScreenshotDims: () => ScreenshotDims | undefined
  
  // 状态写入回调
  onPermissionRequest: (req, signal) => Promise<CuPermissionResponse>
  onAllowedAppsChanged: (apps, flags) => void
  onAppsHidden: (ids) => void
  onScreenshotCaptured: (dims) => void
  onDisplayPinned: (id) => void
  
  // 锁管理
  checkCuLock: () => Promise<{ holder?: string, isSelf: boolean }>
  acquireCuLock: () => Promise<void>
}
```

### 3.3 协议与命令

#### 3.3.1 MCP 工具协议

Computer Use MCP 服务器提供以下工具 (由 `@ant/computer-use-mcp` 包定义)：

| 工具名 | 功能 | 权限要求 |
|--------|------|----------|
| `request_access` | 请求应用访问权限 | 无 (延迟锁获取) |
| `list_granted_applications` | 列出已授权应用 | 无 (延迟锁获取) |
| `screenshot` | 屏幕截图 | 需要锁 + 白名单 |
| `zoom` | 区域放大截图 | 需要锁 + 白名单 |
| `left_click` | 左键点击 | 需要锁 + 白名单 |
| `right_click` | 右键点击 | 需要锁 + 白名单 |
| `double_click` | 双击 | 需要锁 + 白名单 |
| `triple_click` | 三击 | 需要锁 + 白名单 |
| `mouse_move` | 移动鼠标 | 需要锁 + 白名单 |
| `scroll` | 滚动 | 需要锁 + 白名单 |
| `left_click_drag` | 拖拽 | 需要锁 + 白名单 |
| `type` | 输入文本 | 需要锁 + 白名单 |
| `key` | 按键 | 需要锁 + 白名单 |
| `hold_key` | 按住按键 | 需要锁 + 白名单 |
| `open_application` | 打开应用 | 需要锁 |
| `read_clipboard` | 读取剪贴板 | 需要锁 + clipboardRead 标志 |
| `write_clipboard` | 写入剪贴板 | 需要锁 + clipboardWrite 标志 |

#### 3.3.2 原生模块接口

**Swift 模块** (`@ant/computer-use-swift`):

```typescript
interface ComputerUseAPI {
  // 截图 (@MainActor - 需要 drainRunLoop)
  screenshot: {
    captureExcluding(allowedBundleIds, quality, targetW, targetH, displayId)
    captureRegion(allowedBundleIds, x, y, w, h, outW, outH, quality, displayId)
  }
  // 应用管理
  apps: {
    prepareDisplay(allowlist, hostBundleId, displayId): { hidden, activated }
    previewHideSet(allowlist, displayId): Array<{ bundleId, displayName }>
    listInstalled(): InstalledApp[]  // @MainActor
    listRunning(): RunningApp[]
    open(bundleId)
    unhide(bundleIds)
    appUnderPoint(x, y): { bundleId, displayName }
    findWindowDisplays(bundleIds): Array<{ bundleId, displayIds }>
  }
  // 显示器
  display: {
    getSize(displayId): DisplayGeometry
    listAll(): DisplayGeometry[]
  }
  // TCC 权限
  tcc: {
    checkAccessibility(): boolean
    checkScreenRecording(): boolean
  }
  // 热键
  hotkey: {
    registerEscape(onEscape): boolean
    unregister()
    notifyExpectedEscape()
  }
  // 运行循环泵 (libuv 环境下必需)
  _drainMainRunLoop()
}
```

**Input 模块** (`@ant/computer-use-input`):

```typescript
interface ComputerUseInputAPI {
  // 鼠标
  moveMouse(x, y, animated)
  mouseButton(button: 'left'|'right'|'middle', action: 'press'|'release'|'click', count?)
  mouseScroll(delta, axis: 'vertical'|'horizontal')
  mouseLocation(): { x, y }
  
  // 键盘 (DispatchQueue.main - 需要 drainRunLoop)
  key(keyName, action: 'press'|'release')
  keys(keyNames[])  // 组合键如 ['command', 'v']
  typeText(text)    // 直接输入，不经过主队列
  
  // 前台应用
  getFrontmostAppInfo(): { bundleId, appName }
}
```

### 3.4 关键算法与机制

#### 3.4.1 CFRunLoop 泵送机制

**问题**: Swift 的 `@MainActor` 方法 dispatch 到 `DispatchQueue.main`，在 Electron 中由 CFRunLoop 自动排空，但在 Node.js/Bun (libuv) 环境下会永久挂起。

**解决方案** (`drainRunLoop.ts`):

```typescript
// 共享的 setInterval 泵，引用计数
let pump: ReturnType<typeof setInterval> | undefined
let pending = 0

function retain() {
  pending++
  if (pump === undefined) {
    pump = setInterval(drainTick, 1, requireComputerUseSwift())
  }
}

function release() {
  pending--
  if (pending <= 0 && pump !== undefined) {
    clearInterval(pump)
    pump = undefined
  }
}

// 包装异步调用
export async function drainRunLoop<T>(fn: () => Promise<T>): Promise<T> {
  retain()
  try {
    const work = fn()
    work.catch(() => {}) // 防止孤儿 Promise 的未处理拒绝
    const timeout = withResolvers<never>()
    const timer = setTimeout(timeoutReject, 30_000, timeout.reject)
    return await Promise.race([work, timeout.promise])
  } finally {
    clearTimeout(timer)
    release()
  }
}
```

#### 3.4.2 文件锁原子操作

```typescript
// computerUseLock.ts:79-86
async function tryCreateExclusive(lock: ComputerUseLock): Promise<boolean> {
  try {
    await writeFile(getLockPath(), jsonStringify(lock), { flag: 'wx' }) // O_EXCL
    return true
  } catch (e: unknown) {
    if (getErrnoCode(e) === 'EEXIST') return false
    throw e
  }
}
```

锁文件位置: `~/.config/claude/computer-use.lock`

#### 3.4.3 坐标缩放算法

```typescript
// executor.ts:60-68
function computeTargetDims(
  logicalW: number,
  logicalH: number,
  scaleFactor: number,
): [number, number] {
  const physW = Math.round(logicalW * scaleFactor)
  const physH = Math.round(logicalH * scaleFactor)
  return targetImageSize(physW, physH, API_RESIZE_PARAMS)
}
```

逻辑坐标 → 物理坐标 (Retina 缩放) → API 目标尺寸 (预调整以避免服务端重采样)

#### 3.4.4 应用名称过滤算法

```typescript
// appNames.ts:168-196
export function filterAppsForDescription(
  installed: readonly InstalledAppLike[],
  homeDir: string | undefined,
): string[] {
  const { alwaysKept, rest } = installed.reduce(...)
  
  // 1. 路径白名单过滤 (/Applications, ~/Applications)
  // 2. 名称黑名单过滤 (Helper, Agent, Service, Updater)
  // 3. 始终保留的应用 (ALWAYS_KEEP_BUNDLE_IDS - 29 个核心应用)
  // 4. 字符过滤 (提示注入防护: /^[\p{L}\p{M}\p{N}_ .&'()+-]+$/u)
  // 5. 长度限制 (40 字符) + 数量限制 (50 个)
  // 6. 去重 + 排序
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 入口点

| 入口 | 文件 | 行号 | 说明 |
|------|------|------|------|
| CLI 参数处理 | `src/entrypoints/cli.tsx` | 86-92 | `--computer-use-mcp` 子进程模式 |
| 主流程初始化 | `src/main.tsx` | 1608-1630 | 动态配置注入 |
| MCP 客户端连接 | `src/services/mcp/client.ts` | 925-943 | 进程内服务器创建 |
| 回合结束清理 | `src/query/stopHooks.ts` | 164-173 | cleanupComputerUseAfterTurn |

### 4.2 核心实现文件

| 文件 | 关键导出 | 依赖 |
|------|----------|------|
| `common.ts` | `COMPUTER_USE_MCP_SERVER_NAME`, `getTerminalBundleId`, `CLI_CU_CAPABILITIES` | `@ant/computer-use-mcp`, `../env.js` |
| `gates.ts` | `getChicagoEnabled`, `getChicagoSubGates`, `getChicagoCoordinateMode` | `../../services/analytics/growthbook.js`, `../auth.js` |
| `setup.ts` | `setupComputerUseMCP` | `@ant/computer-use-mcp`, `../../services/mcp/mcpStringUtils.js` |
| `mcpServer.ts` | `createComputerUseMcpServerForCli`, `runComputerUseMcpServer` | `@ant/computer-use-mcp`, `@modelcontextprotocol/sdk` |
| `hostAdapter.ts` | `getComputerUseHostAdapter` | `@ant/computer-use-mcp/types`, `./executor.js`, `./gates.js` |
| `executor.ts` | `createCliExecutor`, `unhideComputerUseApps` | `@ant/computer-use-mcp`, `@ant/computer-use-input`, `./drainRunLoop.js`, `./escHotkey.js` |
| `wrapper.tsx` | `getComputerUseMCPToolOverrides`, `buildSessionContext` | `@ant/computer-use-mcp`, `../../components/permissions/ComputerUseApproval/ComputerUseApproval.js` |
| `toolRendering.tsx` | `getComputerUseMCPRenderingOverrides` | `../../components/MessageResponse.js`, `../../ink.js` |
| `computerUseLock.ts` | `tryAcquireComputerUseLock`, `releaseComputerUseLock`, `checkComputerUseLock`, `isLockHeldLocally` | `fs/promises`, `path`, `../../bootstrap/state.js` |
| `escHotkey.ts` | `registerEscHotkey`, `unregisterEscHotkey`, `notifyExpectedEscape` | `./drainRunLoop.js`, `./swiftLoader.js` |
| `drainRunLoop.ts` | `drainRunLoop`, `retainPump`, `releasePump` | `./swiftLoader.js` |
| `cleanup.ts` | `cleanupComputerUseAfterTurn` | `./computerUseLock.js`, `./escHotkey.js`, `./executor.js` |
| `appNames.ts` | `filterAppsForDescription` | 无外部依赖 |
| `swiftLoader.ts` | `requireComputerUseSwift` | `@ant/computer-use-swift` |
| `inputLoader.ts` | `requireComputerUseInput` | `@ant/computer-use-input` |

### 4.3 UI 组件

| 组件 | 文件 | 说明 |
|------|------|------|
| ComputerUseApproval | `src/components/permissions/ComputerUseApproval/ComputerUseApproval.tsx` | 权限请求对话框 |

### 4.4 状态管理

| 状态 | 文件 | 路径 |
|------|------|------|
| computerUseMcpState | `src/state/AppStateStore.ts` | `AppState.computerUseMcpState` |

---

## 5. 依赖与外部交互

### 5.1 外部包依赖

| 包名 | 类型 | 用途 |
|------|------|------|
| `@ant/computer-use-mcp` | 运行时 | MCP 服务器框架、工具定义、类型 |
| `@ant/computer-use-swift` | 原生模块 | macOS Swift 绑定 (截图、应用管理、TCC) |
| `@ant/computer-use-input` | 原生模块 | Rust/enigo 绑定 (鼠标、键盘、前台应用) |
| `@modelcontextprotocol/sdk` | 运行时 | MCP 协议实现 |

### 5.2 内部模块依赖图

```
computerUse/
├── common.ts (基础常量)
├── gates.ts ────────┐
├── setup.ts ────────┼──→ mcpServer.ts ───→ hostAdapter.ts ───→ executor.ts
├── wrapper.tsx ─────┘                          ↑        ↑
│   └── ComputerUseApproval.tsx                 │        └──→ swiftLoader.ts
│       (UI 组件)                               │             inputLoader.ts
├── toolRendering.tsx                           │
├── computerUseLock.ts                          │
├── escHotkey.ts ───────────────────────────────┘
├── drainRunLoop.ts
├── cleanup.ts
├── appNames.ts
```

### 5.3 调用方 (外部调用 computerUse)

| 调用方 | 调用内容 | 目的 |
|--------|----------|------|
| `src/entrypoints/cli.tsx` | `runComputerUseMcpServer()` | 子进程模式入口 |
| `src/main.tsx` | `setupComputerUseMCP()` | 初始化动态配置 |
| `src/services/mcp/client.ts` | `createComputerUseMcpServerForCli()` | 创建进程内服务器 |
| `src/services/mcp/config.ts` | `isComputerUseMCPServer()` | 保留名称检查 |
| `src/query/stopHooks.ts` | `cleanupComputerUseAfterTurn()` | 回合清理 |
| `src/query.ts` (推断) | 工具调用流程 | 通过 MCP 客户端 |

### 5.4 被调用方 (computerUse 调用外部)

| 被调用方 | 调用位置 | 用途 |
|----------|----------|------|
| `src/state/AppStateStore.ts` | `wrapper.tsx` | 读写 CU 状态 |
| `src/services/analytics/growthbook.js` | `gates.ts` | 动态配置 |
| `src/utils/auth.js` | `gates.ts` | 订阅级别检查 |
| `src/utils/debug.js` | 多处 | 调试日志 |
| `src/utils/execFileNoThrow.js` | `executor.ts`, `ComputerUseApproval.tsx` | 执行 pbcopy/pbpaste/open |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 安全性风险

| 风险 | 严重程度 | 缓解措施 |
|------|----------|----------|
| 提示注入攻击 | 高 | 应用名称字符过滤 (`APP_NAME_ALLOWED`)、Sentinel 应用警告 |
| 剪贴板内容泄露 | 中 | `clipboardGuard` 子开关、读写分离权限 |
| 系统级按键拦截 | 中 | `systemKeyCombos` 单独授权、Escape 热键消费 |
| 多会话并发冲突 | 中 | 文件锁 (`computerUseLock.ts`) + PID 存活检测 |
| 孤儿锁 | 低 | 过期锁恢复机制 (PID 不存在时自动清理) |

#### 6.1.2 稳定性风险

| 风险 | 描述 | 缓解措施 |
|------|------|----------|
| 原生模块加载失败 | `@ant/computer-use-swift` 或 `@ant/computer-use-input` 加载失败 | 功能完全禁用 (无降级模式) |
| CFRunLoop 泵泄漏 | `drainRunLoop` 异常退出导致泵持续运行 | `finally` 块确保 `release()` |
| 热键注册失败 | 缺少 Accessibility 权限 | 静默降级 (无 Escape 停止，依赖 Ctrl+C) |
| 截图超时 | `@MainActor` 方法挂起超过 30s | `Promise.race` 超时拒绝 |
| unhide 超时 | 应用恢复操作阻塞 | 5s 超时 (cleanup.ts:15) |

#### 6.1.3 兼容性风险

| 风险 | 描述 |
|------|------|
| macOS 版本依赖 | Swift 模块依赖较新的 macOS API |
| 终端检测失败 | `getTerminalBundleId()` 可能返回 null (ssh、未知终端) |
| tmux/screen 环境 | `__CFBundleIdentifier` 反映服务器而非客户端 |

### 6.2 边界条件

#### 6.2.1 功能开关边界

```typescript
// gates.ts:39-58
function hasRequiredSubscription(): boolean {
  if (process.env.USER_TYPE === 'ant') return true  // 内部用户绕过
  const tier = getSubscriptionType()
  return tier === 'max' || tier === 'pro'  // 仅 Max/Pro 订阅
}

// 额外限制: 内部用户如果设置了 MONOREPO_ROOT_DIR 则禁用
// (防止在 monorepo 开发环境中意外触发)
```

#### 6.2.2 锁机制边界

- **锁文件位置**: `~/.config/claude/computer-use.lock`
- **原子性**: 依赖 `O_EXCL` 标志，在 NFS 等文件系统上可能不可靠
- **PID 复用窗口**: 极小概率出现 PID 复用导致误判锁持有者存活

#### 6.2.3 显示器选择边界

- **自动选择**: 基于应用窗口位置的启发式算法
- **手动固定**: `switch_display(name)` 后 `displayPinnedByModel = true`
- **回退**: 固定显示器断开时回退到主显示器并清除固定状态

### 6.3 改进建议

#### 6.3.1 高优先级

1. **像素验证实现** (`hostAdapter.ts:66`)
   - 当前: `cropRawPatch: () => null` (跳过验证)
   - 建议: 集成 `image-processor-napi` 实现同步 JPEG 解码裁剪

2. **非 macOS 平台支持**
   - 当前: 完全禁用
   - 建议: 评估 Linux (xdotool) 和 Windows (AutoIt) 的可行性

3. **剪贴板内容加密**
   - 当前: 明文存储在内存中
   - 建议: 敏感操作后自动清除剪贴板

#### 6.3.2 中优先级

4. **更智能的应用隐藏**
   - 当前: 基于 Bundle ID 白名单隐藏
   - 建议: 考虑窗口层级而非应用级别，避免隐藏整个应用

5. **多显示器坐标映射**
   - 当前: 基于主显示器的坐标缩放
   - 建议: 支持跨显示器拖拽、不同 DPI 显示器的坐标转换

6. **操作录制与回放**
   - 建议: 记录 CU 操作序列，支持保存为自动化脚本

#### 6.3.3 低优先级

7. **性能优化**
   - 截图 JPEG 编码可考虑硬件加速 (VideoToolbox)
   - 应用枚举结果缓存

8. **可观测性**
   - 更详细的操作日志
   - 截图历史查看器

---

## 7. 附录

### 7.1 术语表

| 术语 | 说明 |
|------|------|
| Chicago MCP | Computer Use 功能的内部代号 |
| TCC | Transparency, Consent, and Control (macOS 权限系统) |
| CFRunLoop | Core Foundation 事件循环 |
| libuv | Node.js/Bun 的异步 I/O 库 |
| @MainActor | Swift 并发属性，强制在主线程执行 |
| Bundle ID | macOS 应用唯一标识 (如 `com.apple.Safari`) |
| Sentinel App | 高风险应用 (Terminal、Finder、System Settings) |

### 7.2 相关文档

- `packages/desktop/computer-use-mcp/COORDINATES.md` - 坐标系统说明
- `CLAUDE.md` (项目根目录) - 开发规范
- Cowork 实现: `apps/desktop/src/main/nest-only/computer-use/`

### 7.3 测试建议

| 测试场景 | 验证点 |
|----------|--------|
| 多会话并发 | 第二个会话应收到 "in use by another session" 错误 |
| 权限拒绝 | 拒绝后应正确记录到 `denied` 列表 |
| Escape 热键 | 注册成功后按 Escape 应中止当前回合 |
| 回合结束清理 | 隐藏的应用应恢复、锁应释放、热键应注销 |
| 显示器切换 | 固定显示器后截图应始终来自该显示器 |
| 剪贴板粘贴 | 粘贴后用户原始剪贴板内容应恢复 |
