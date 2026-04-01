# 研究文档：src/hooks/notifs 目录

## 1. 场景与职责

`src/hooks/notifs` 目录包含一组 React Hooks，专门负责在 Claude Code 应用中显示各种通知消息。这些 hooks 构成了应用的通知系统前端层，将各种系统状态、警告、错误和操作提示以统一的界面形式呈现给用户。

### 核心职责

- **系统状态通知**：显示 IDE 连接状态、MCP 服务器状态、LSP 初始化状态等
- **安装与配置通知**：显示安装问题、设置错误、npm 弃用警告等
- **权限模式通知**：自动模式不可用警告、Fast Mode 相关通知
- **模型相关通知**：模型弃用警告、模型迁移通知、速率限制警告
- **插件管理通知**：插件安装状态、自动更新通知
- **Teammate 生命周期通知**：Agent 启动/关闭状态

### 架构位置

这些 hooks 位于应用的通知架构的**消费者层**：

```
┌─────────────────────────────────────────────────────────────┐
│                    UI 层 (REPL.tsx)                          │
│  ┌───────────────────────────────────────────────────────┐  │
│  │              Notification Hooks (本目录)               │  │
│  │  useIDEStatusIndicator / useMcpConnectivityStatus...  │  │
│  └───────────────────────────────────────────────────────┘  │
│                           │                                  │
│                           ▼                                  │
│  ┌───────────────────────────────────────────────────────┐  │
│  │         Notification Context (src/context/notifications.tsx) │  │
│  │         - addNotification / removeNotification        │  │
│  │         - 队列管理 / 优先级调度 / 超时处理              │  │
│  └───────────────────────────────────────────────────────┘  │
│                           │                                  │
│                           ▼                                  │
│  ┌───────────────────────────────────────────────────────┐  │
│  │              AppState (src/state/AppState.tsx)         │
│  │              - notifications.current (当前显示)        │
│  │              - notifications.queue (等待队列)          │  │
│  └───────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 按功能分类的通知 Hooks

| Hook | 功能目的 | 触发条件 |
|------|----------|----------|
| `useStartupNotification` | 基础 Hook，用于在组件挂载时执行一次性通知逻辑 | 被其他 hooks 内部使用 |
| `useInstallMessages` | 显示安装状态消息（路径、别名、错误等） | 启动时检查安装状态 |
| `useSettingsErrors` | 显示设置验证错误 | 设置变更或存在错误时 |
| `useMcpConnectivityStatus` | 显示 MCP 服务器连接失败/需要认证状态 | MCP 客户端状态变化 |
| `useAutoModeUnavailableNotification` | 当 Auto Mode 不可用时显示警告 | 用户切换权限模式时 |
| `useLspInitializationNotification` | 显示 LSP 服务器初始化失败 | LSP 状态轮询发现错误 |
| `usePluginInstallationStatus` | 显示插件安装失败 | 插件安装状态变化 |
| `usePluginAutoupdateNotification` | 显示插件自动更新完成 | 插件自动更新后 |
| `useRateLimitWarningNotification` | 显示速率限制和使用超额警告 | API 限制状态变化 |
| `useDeprecationWarningNotification` | 显示模型弃用警告 | 使用已弃用模型时 |
| `useNpmDeprecationNotification` | 显示 npm 安装方式弃用警告 | 非捆绑模式启动时 |
| `useIDEStatusIndicator` | 显示 IDE 连接状态、安装错误、提示 | IDE 连接状态变化 |
| `useModelMigrationNotifications` | 显示模型迁移通知 | 检测到模型迁移时间戳 |
| `useCanSwitchToExistingSubscription` | 提示用户可以切换到现有订阅 | 启动时检查订阅状态 |
| `useTeammateLifecycleNotification` | 显示 Agent 启动/关闭状态 | Teammate 任务状态变化 |
| `useFastModeNotification` | 显示 Fast Mode 冷却、组织变更、超额拒绝 | Fast Mode 状态变化 |

### 2.2 通知优先级系统

通知分为四个优先级（由 `src/context/notifications.tsx` 定义）：

- **`immediate`**：立即显示，中断当前通知（如 Fast Mode 组织变更）
- **`high`**：重要警告（如模型弃用、设置错误）
- **`medium`**：一般状态通知（如 IDE 断开连接、MCP 失败）
- **`low`**：提示性信息（如 Agent 启动/关闭、IDE 使用提示）

### 2.3 通知折叠机制

`useTeammateLifecycleNotification` 实现了通知折叠（fold）机制：
- 多个 Agent 启动/关闭事件会合并为单一通知（如 "3 agents spawned"）
- 通过 `fold` 回调函数实现，避免通知风暴

---

## 3. 具体技术实现

### 3.1 基础 Hook：useStartupNotification

**文件**: `src/hooks/notifs/useStartupNotification.ts`

这是一个基础 hook，被多个其他通知 hooks 内部使用：

```typescript
export function useStartupNotification(
  compute: () => Result | Promise<Result>,
): void {
  const { addNotification } = useNotifications()
  const hasRunRef = useRef(false)
  
  useEffect(() => {
    if (getIsRemoteMode() || hasRunRef.current) return
    hasRunRef.current = true
    
    void Promise.resolve()
      .then(() => computeRef.current())
      .then(result => {
        if (!result) return
        for (const n of Array.isArray(result) ? result : [result]) {
          addNotification(n)
        }
      })
      .catch(logError)
  }, [addNotification])
}
```

**关键特性**：
- 使用 `useRef` 确保只执行一次（避免重复通知）
- 支持同步/异步计算函数
- 支持返回单个通知或通知数组
- 自动捕获并记录错误
- 远程模式 (`getIsRemoteMode()`) 下禁用

### 3.2 通知数据结构

**文件**: `src/context/notifications.tsx`

```typescript
type Priority = 'low' | 'medium' | 'high' | 'immediate'

type BaseNotification = {
  key: string                    // 唯一标识，用于去重和移除
  invalidates?: string[]         // 会使哪些其他通知失效
  priority: Priority
  timeoutMs?: number             // 默认 8000ms
  fold?: (accumulator: Notification, incoming: Notification) => Notification
}

type TextNotification = BaseNotification & {
  text: string
  color?: keyof Theme
}

type JSXNotification = BaseNotification & {
  jsx: React.ReactNode
}
```

### 3.3 Fast Mode 通知实现

**文件**: `src/hooks/notifs/useFastModeNotification.tsx`

该 hook 监听三种 Fast Mode 相关事件：

1. **组织级 Fast Mode 变更** (`onOrgFastModeChanged`)
   ```typescript
   onOrgFastModeChanged(orgEnabled => {
     if (orgEnabled) {
       addNotification({
         key: 'fast-mode-org-changed',
         color: 'fastMode',
         priority: 'immediate',
         text: 'Fast mode is now available · /fast to turn on'
       })
     } else {
       // 禁用 Fast Mode 并显示警告
       setAppState(prev => ({ ...prev, fastMode: false }))
       addNotification({...})
     }
   })
   ```

2. **超额使用拒绝** (`onFastModeOverageRejection`)
   - 当用户使用超额被拒绝时触发
   - 自动关闭 Fast Mode

3. **冷却状态** (`onCooldownTriggered` / `onCooldownExpired`)
   - 使用 `invalidates` 机制确保冷却开始/过期通知互斥
   - 格式化剩余时间显示

### 3.4 MCP 连接状态通知

**文件**: `src/hooks/notifs/useMcpConnectivityStatus.tsx`

```typescript
export function useMcpConnectivityStatus({ mcpClients }: Props): void {
  useEffect(() => {
    // 分类过滤 MCP 客户端
    const failedLocalClients = mcpClients.filter(
      client => client.type === 'failed' && 
                client.config.type !== 'sse-ide' && 
                client.config.type !== 'ws-ide'
    )
    const needsAuthLocalServers = mcpClients.filter(
      client => client.type === 'needs-auth'
    )
    // ... 为每种类型显示相应通知
  }, [mcpClients])
}
```

**通知类型**：
- 本地 MCP 服务器失败
- Claude.ai 连接器失败
- 需要认证的本地服务器
- 需要认证的 Claude.ai 服务器

### 3.5 LSP 初始化通知

**文件**: `src/hooks/notifs/useLspInitializationNotification.tsx`

```typescript
const LSP_POLL_INTERVAL_MS = 5000

export function useLspInitializationNotification() {
  // 轮询 LSP 状态
  useInterval(poll, shouldPoll ? LSP_POLL_INTERVAL_MS : null)
  
  const addError = useCallback((source, errorMessage) => {
    // 去重：使用 Set 跟踪已报告的错误
    const errorKey = `${source}:${errorMessage}`
    if (notifiedErrorsRef.current.has(errorKey)) return
    
    // 同时更新 AppState 供 /doctor 使用
    setAppState(prev => ({
      ...prev,
      plugins: {
        ...prev.plugins,
        errors: [...prev.plugins.errors, { type: 'generic-error', source, error }]
      }
    }))
    
    addNotification({
      key: `lsp-error-${source}`,
      jsx: <Text color="error">LSP for {displayName} failed</Text>,
      priority: 'medium',
      timeoutMs: 8000
    })
  }, [])
}
```

### 3.6 模型迁移通知

**文件**: `src/hooks/notifs/useModelMigrationNotifications.tsx`

```typescript
const MIGRATIONS: ((c: GlobalConfig) => Notification | undefined)[] = [
  // Sonnet 4.5 → 4.6 迁移
  c => {
    if (!recent(c.sonnet45To46MigrationTimestamp)) return
    return {
      key: 'sonnet-46-update',
      text: 'Model updated to Sonnet 4.6',
      color: 'suggestion',
      priority: 'high',
      timeoutMs: 3000
    }
  },
  // Opus Pro 迁移
  c => {
    const ts = c.legacyOpusMigrationTimestamp ?? c.opusProMigrationTimestamp
    if (!recent(ts)) return
    return {
      key: 'opus-pro-update',
      text: isLegacyRemap ? 'Model updated to Opus 4.6 · Set CLAUDE_CODE_DISABLE_LEGACY_MODEL_REMAP=1 to opt out' 
                          : 'Model updated to Opus 4.6',
      // ...
    }
  }
]

function recent(ts: number | undefined): boolean {
  return ts !== undefined && Date.now() - ts < 3000  // 3秒内视为刚迁移
}
```

### 3.7 Auto Mode 不可用通知

**文件**: `src/hooks/notifs/useAutoModeUnavailableNotification.ts`

```typescript
export function useAutoModeUnavailableNotification(): void {
  const mode = useAppState(s => s.toolPermissionContext.mode)
  const isAutoModeAvailable = useAppState(
    s => s.toolPermissionContext.isAutoModeAvailable,
  )
  
  useEffect(() => {
    // 检测用户是否"滑过"了 Auto Mode 位置
    const wrappedPastAutoSlot =
      mode === 'default' &&
      prevMode !== 'default' &&
      prevMode !== 'auto' &&
      !isAutoModeAvailable &&
      hasAutoModeOptIn()
    
    if (wrappedPastAutoSlot) {
      addNotification({
        key: 'auto-mode-unavailable',
        text: getAutoModeUnavailableNotification(reason),
        color: 'warning',
        priority: 'medium',
      })
    }
  }, [mode, isAutoModeAvailable])
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件结构

```
src/hooks/notifs/
├── useStartupNotification.ts              # 基础启动通知 hook
├── useInstallMessages.tsx                 # 安装消息通知
├── useSettingsErrors.tsx                  # 设置错误通知
├── useMcpConnectivityStatus.tsx           # MCP 连接状态
├── useAutoModeUnavailableNotification.ts  # Auto Mode 不可用
├── useLspInitializationNotification.tsx   # LSP 初始化状态
├── usePluginInstallationStatus.tsx        # 插件安装状态
├── usePluginAutoupdateNotification.tsx    # 插件自动更新
├── useRateLimitWarningNotification.tsx    # 速率限制警告
├── useDeprecationWarningNotification.tsx  # 模型弃用警告
├── useNpmDeprecationNotification.tsx      # npm 弃用警告
├── useIDEStatusIndicator.tsx              # IDE 状态指示器
├── useModelMigrationNotifications.tsx     # 模型迁移通知
├── useCanSwitchToExistingSubscription.tsx # 订阅切换提示
├── useTeammateShutdownNotification.ts     # Teammate 生命周期
└── useFastModeNotification.tsx            # Fast Mode 通知
```

### 4.2 调用方（Consumers）

**主调用方**: `src/screens/REPL.tsx` (第 745-768 行)

```typescript
// 在 REPL 组件中统一调用所有通知 hooks
useModelMigrationNotifications();
useCanSwitchToExistingSubscription();
useIDEStatusIndicator({ ideInstallationStatus, ideSelection, mcpClients });
useMcpConnectivityStatus({ mcpClients });
useAutoModeUnavailableNotification();
usePluginInstallationStatus();
usePluginAutoupdateNotification();
useSettingsErrors();
useRateLimitWarningNotification(mainLoopModel);
useFastModeNotification();
useDeprecationWarningNotification(mainLoopModel);
useNpmDeprecationNotification();
useInstallMessages();
useLspInitializationNotification();
useTeammateLifecycleNotification();
```

**其他调用方**: `src/screens/Doctor.tsx`
```typescript
import { useSettingsErrors } from '../hooks/notifs/useSettingsErrors.js'
// Doctor 屏幕也使用 settings errors hook 来显示错误
```

### 4.3 被调用方（Dependencies）

| Hook | 关键依赖文件 | 依赖功能 |
|------|-------------|----------|
| `useStartupNotification` | `src/context/notifications.tsx` | `useNotifications()` |
| `useInstallMessages` | `src/utils/nativeInstaller/index.ts` | `checkInstall()` |
| `useSettingsErrors` | `src/utils/settings/allErrors.ts` | `getSettingsWithAllErrors()` |
| `useMcpConnectivityStatus` | `src/services/mcp/types.ts` | `MCPServerConnection` 类型 |
| `useAutoModeUnavailable` | `src/utils/permissions/permissionSetup.ts` | `getAutoModeUnavailableReason()` |
| `useLspInitialization` | `src/services/lsp/manager.ts` | `getInitializationStatus()` |
| `usePluginInstallation` | `src/state/AppState.tsx` | `useAppState(s => s.plugins.installationStatus)` |
| `usePluginAutoupdate` | `src/utils/plugins/pluginAutoupdate.ts` | `onPluginsAutoUpdated()` |
| `useRateLimitWarning` | `src/services/claudeAiLimits.ts` | `getRateLimitWarning()` |
| `useDeprecationWarning` | `src/utils/model/deprecation.ts` | `getModelDeprecationWarning()` |
| `useNpmDeprecation` | `src/utils/doctorDiagnostic.ts` | `getCurrentInstallationType()` |
| `useIDEStatusIndicator` | `src/hooks/useIdeConnectionStatus.ts` | `useIdeConnectionStatus()` |
| `useModelMigration` | `src/utils/config.ts` | `getGlobalConfig()` |
| `useCanSwitchToExisting` | `src/services/oauth/getOauthProfile.ts` | `getOauthProfileFromApiKey()` |
| `useTeammateLifecycle` | `src/tasks/InProcessTeammateTask/types.ts` | `isInProcessTeammateTask()` |
| `useFastModeNotification` | `src/utils/fastMode.ts` | `onCooldownTriggered()` 等 |

---

## 5. 依赖与外部交互

### 5.1 通知系统核心依赖

```
src/hooks/notifs/*
    │
    ├──► src/context/notifications.tsx
    │       ├── useNotifications() - 提供 addNotification/removeNotification
    │       └── Notification 类型定义
    │
    ├──► src/state/AppState.tsx
    │       ├── useAppState() - 读取应用状态
    │       └── useSetAppState() - 更新应用状态
    │
    └──► src/bootstrap/state.js
            └── getIsRemoteMode() - 远程模式检测
```

### 5.2 状态管理交互

通知 hooks 与 AppState 的交互方式：

1. **读取状态**：使用 `useAppState(selector)` 订阅特定状态片段
   ```typescript
   const installationStatus = useAppState(s => s.plugins.installationStatus)
   ```

2. **写入状态**：部分 hooks 会在通知时同时更新状态（供其他组件使用）
   ```typescript
   // useLspInitializationNotification
   setAppState(prev => ({
     ...prev,
     plugins: { ...prev.plugins, errors: [...] }
   }))
   ```

3. **全局配置**：使用 `getGlobalConfig()` / `saveGlobalConfig()` 持久化通知计数等
   ```typescript
   // useIDEStatusIndicator
   saveGlobalConfig(current => ({
     ...current,
     ideHintShownCount: (current.ideHintShownCount ?? 0) + 1
   }))
   ```

### 5.3 外部服务依赖

| 服务 | 用途 | 相关 Hooks |
|------|------|-----------|
| **MCP** | 服务器连接状态 | `useMcpConnectivityStatus`, `useIDEStatusIndicator` |
| **LSP** | 语言服务器状态 | `useLspInitializationNotification` |
| **OAuth** | 用户订阅信息 | `useCanSwitchToExistingSubscription` |
| **Analytics** | 事件记录 | `useCanSwitchToExistingSubscription` |
| **GrowthBook** | 功能开关 | `useAutoModeUnavailableNotification` |

### 5.4 远程模式处理

几乎所有通知 hooks 都检查 `getIsRemoteMode()`：
- 远程模式下禁用通知（避免在远程会话中显示重复/不相关的通知）
- 这是通过 `claude ssh` 或 `claude connect` 连接到远程服务器时的行为

---

## 6. 风险、边界与改进建议

### 6.1 当前风险点

#### 6.1.1 通知风暴风险

**问题**：某些 hooks（如 `useMcpConnectivityStatus`）在依赖项变化时可能产生重复通知。

**缓解**：
- 使用 `key` 去重（同一 key 的通知不会重复添加）
- `useStartupNotification` 使用 `hasRunRef` 确保只执行一次
- `useLspInitializationNotification` 使用 `notifiedErrorsRef` Set 去重

#### 6.1.2 竞态条件

**问题**：`usePluginAutoupdateNotification` 中提到的更新完成与回调注册之间的竞争。

**缓解**：
```typescript
// pluginAutoupdate.ts 中实现
let pendingNotification: string[] | null = null

export function onPluginsAutoUpdated(callback) {
  pluginUpdateCallback = callback
  // 如果回调注册前已有更新，立即交付
  if (pendingNotification !== null) {
    callback(pendingNotification)
    pendingNotification = null
  }
}
```

#### 6.1.3 内存泄漏风险

**问题**：`useEffect` 中注册的订阅/监听器如果没有正确清理。

**检查**：
- `useFastModeNotification`：正确返回 unsubscribe 函数
- `usePluginAutoupdateNotification`：正确返回 unsubscribe 函数
- `useLspInitializationNotification`：使用 `useInterval`，需要检查清理

### 6.2 边界情况

#### 6.2.1 远程模式边界

```typescript
// 几乎所有 hooks 都有此检查
if (getIsRemoteMode()) return
```

**边界**：远程模式下用户完全收不到这些通知，需要确保远程服务器端有替代通知机制。

#### 6.2.2 通知超时边界

默认超时 8000ms，但某些通知有特殊值：
- `useRateLimitWarningNotification`：使用默认（immediate 优先级）
- `useSettingsErrors`：60000ms（1分钟）
- `useNpmDeprecationNotification`：15000ms（15秒）
- `useModelMigrationNotifications`：3000ms 或 8000ms

#### 6.2.3 优先级冲突

`immediate` 优先级会中断当前显示的通知：
```typescript
if (notif.priority === 'immediate') {
  // Clear any existing timeout
  if (currentTimeoutId) {
    clearTimeout(currentTimeoutId)
    currentTimeoutId = null
  }
  // Show immediately...
}
```

**风险**：过多的 immediate 通知可能导致用户错过重要信息。

### 6.3 改进建议

#### 6.3.1 统一的通知配置

**建议**：为每种通知类型定义配置对象，而非分散在 hooks 中：

```typescript
// 建议新增：src/config/notifications.ts
export const NotificationConfig = {
  'auto-mode-unavailable': {
    priority: 'medium',
    color: 'warning',
    timeoutMs: 8000,
    maxShowCount: 3  // 支持最大显示次数
  },
  // ...
} as const
```

#### 6.3.2 通知历史记录

**建议**：添加通知历史记录功能，用户可以查看已消失的通知：

```typescript
// 在 AppState 中添加
notifications: {
  current: Notification | null
  queue: Notification[]
  history: Notification[]  // 新增
}
```

#### 6.3.3 通知分组

**建议**：相关通知可以分组显示，减少视觉干扰：

```typescript
// 例如将 MCP 相关通知合并
interface NotificationGroup {
  key: string
  title: string
  notifications: Notification[]
  collapsed: boolean
}
```

#### 6.3.4 测试覆盖

**当前状态**：未发现针对通知 hooks 的专门测试文件。

**建议**：
1. 为 `useStartupNotification` 添加单元测试
2. 为通知队列的优先级调度添加测试
3. 为 fold 机制添加测试

#### 6.3.5 类型安全改进

**建议**：当前 `useStartupNotification` 返回类型可以更严格：

```typescript
// 当前
type Result = Notification | Notification[] | null

// 建议
type StartupResult = 
  | Notification 
  | readonly Notification[] 
  | null 
  | Promise<Notification | readonly Notification[] | null>
```

#### 6.3.6 性能优化

**建议**：对于频繁变化的状态（如 MCP 连接状态），考虑使用防抖：

```typescript
// useMcpConnectivityStatus.tsx 中
import { useDebounce } from 'usehooks-ts'

const debouncedClients = useDebounce(mcpClients, 500)
useEffect(() => {
  // 使用 debouncedClients 而非 mcpClients
}, [debouncedClients])
```

### 6.4 代码质量观察

1. **一致性**：所有 hooks 都遵循相同的模式（使用 `useNotifications`，检查 `getIsRemoteMode`）
2. **React Compiler**：代码已针对 React Compiler 优化（使用 `_c` 缓存）
3. **Source Maps**：所有文件都包含内联 source map，便于调试
4. **注释质量**：关键 hooks 有良好的 JSDoc 注释说明用途

---

## 附录：文件引用速查

### 本目录文件
- `src/hooks/notifs/useAutoModeUnavailableNotification.ts`
- `src/hooks/notifs/useCanSwitchToExistingSubscription.tsx`
- `src/hooks/notifs/useDeprecationWarningNotification.tsx`
- `src/hooks/notifs/useFastModeNotification.tsx`
- `src/hooks/notifs/useIDEStatusIndicator.tsx`
- `src/hooks/notifs/useInstallMessages.tsx`
- `src/hooks/notifs/useLspInitializationNotification.tsx`
- `src/hooks/notifs/useMcpConnectivityStatus.tsx`
- `src/hooks/notifs/useModelMigrationNotifications.tsx`
- `src/hooks/notifs/useNpmDeprecationNotification.tsx`
- `src/hooks/notifs/usePluginAutoupdateNotification.tsx`
- `src/hooks/notifs/usePluginInstallationStatus.tsx`
- `src/hooks/notifs/useRateLimitWarningNotification.tsx`
- `src/hooks/notifs/useSettingsErrors.tsx`
- `src/hooks/notifs/useStartupNotification.ts`
- `src/hooks/notifs/useTeammateShutdownNotification.ts`

### 关键依赖文件
- `src/context/notifications.tsx` - 通知上下文
- `src/state/AppState.tsx` - 应用状态管理
- `src/state/AppStateStore.ts` - 状态类型定义
- `src/bootstrap/state.js` - 启动状态（远程模式检测）
- `src/utils/fastMode.ts` - Fast Mode 逻辑
- `src/utils/permissions/permissionSetup.ts` - 权限设置
- `src/utils/settings/allErrors.ts` - 设置错误聚合
- `src/utils/model/deprecation.ts` - 模型弃用信息
- `src/utils/plugins/pluginAutoupdate.ts` - 插件自动更新
- `src/services/mcp/types.ts` - MCP 类型定义
- `src/services/lsp/manager.ts` - LSP 管理器
- `src/screens/REPL.tsx` - 主屏幕（调用方）
