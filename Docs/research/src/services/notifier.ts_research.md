# notifier.ts 深度研究文档

## 场景与职责

`notifier.ts` 是 Claude Code CLI 的**终端通知服务**，负责在任务完成或需要用户注意时发送系统通知。该模块支持多种通知渠道（iTerm2、Kitty、Ghostty、终端响铃等），并根据用户配置和终端类型自动选择最合适的通知方式。

### 核心场景

1. **任务完成通知**：长时间运行的任务完成后通知用户
2. **多终端支持**：适配不同终端模拟器的通知协议
3. **用户偏好配置**：支持用户选择首选通知渠道
4. **Hook 集成**：支持用户自定义通知 Hook

### 职责边界

- 仅发送通知，不决定何时发送（由调用方决定）
- 不处理通知的持久化或历史记录
- 不处理复杂的通知交互（如按钮、回复）
- 在不受支持的终端上优雅降级

---

## 功能点目的

### 1. 多渠道通知支持

| 渠道 | 说明 | 适用终端 |
|------|------|----------|
| `auto` | 自动检测终端类型并选择最佳方式 | 所有 |
| `iterm2` | iTerm2 原生通知 | iTerm2 |
| `iterm2_with_bell` | iTerm2 通知 + 响铃 | iTerm2 |
| `kitty` | Kitty 终端通知协议 | Kitty |
| `ghostty` | Ghostty 终端通知 | Ghostty |
| `terminal_bell` | 标准终端响铃 (BEL) | 所有 |
| `notifications_disabled` | 禁用通知 | 所有 |

### 2. 自动终端检测

**目的**：在 `auto` 模式下智能选择通知方式。

**检测逻辑**：
```typescript
switch (env.terminal) {
  case 'Apple_Terminal':
    // 检查是否禁用响铃，如禁用则使用响铃作为备选
  case 'iTerm.app':
    return 'iterm2'
  case 'kitty':
    return 'kitty'
  case 'ghostty':
    return 'ghostty'
  default:
    return 'no_method_available'
}
```

### 3. Apple Terminal 特殊处理

**目的**：处理 Apple Terminal 的响铃设置检测。

**实现细节**：
- 使用 `osascript` 获取当前配置文件名称
- 使用 `defaults export` 读取终端设置
- 使用 `plist` 解析响铃设置
- 如响铃被禁用，使用响铃作为备选通知方式

---

## 具体技术实现

### 关键流程

#### 主通知流程

```
sendNotification(notif, terminal)
    ├── 获取用户配置的首选渠道
    ├── executeNotificationHooks() - 执行用户 Hook
    ├── sendToChannel() - 发送到指定渠道
    │     └── 根据渠道调用对应方法
    └── logEvent() - 记录分析事件
```

#### 自动检测流程

```
sendAuto(opts, terminal)
    ├── 检测终端类型 (env.terminal)
    ├── Apple_Terminal:
    │     └── isAppleTerminalBellDisabled()
    │           ├── osascript 获取当前配置文件
    │           ├── defaults export 读取设置
    │           ├── plist.parse 解析
    │           └── 返回响铃是否禁用
    ├── 根据终端类型调用对应通知方法
    └── 返回使用的方法名称
```

### 数据结构

```typescript
export type NotificationOptions = {
  message: string
  title?: string
  notificationType: string
}

// TerminalNotification 接口（来自 useTerminalNotification）
type TerminalNotification = {
  notifyITerm2: (opts: { message: string; title?: string }) => void
  notifyKitty: (opts: { message: string; title: string; id: number }) => void
  notifyGhostty: (opts: { message: string; title: string }) => void
  notifyBell: () => void
  progress: (state: Progress['state'] | null, percentage?: number) => void
}
```

### Apple Terminal 响铃检测

```typescript
async function isAppleTerminalBellDisabled(): Promise<boolean> {
  // 1. 获取当前配置文件名称
  const osascriptResult = await execFileNoThrow('osascript', [
    '-e',
    'tell application "Terminal" to name of current settings of front window',
  ])
  const currentProfile = osascriptResult.stdout.trim()

  // 2. 读取终端设置
  const defaultsOutput = await execFileNoThrow('defaults', [
    'export',
    'com.apple.Terminal',
    '-',
  ])

  // 3. 解析 plist
  const plist = await import('plist')
  const parsed = plist.parse(defaultsOutput.stdout)
  const windowSettings = parsed?.['Window Settings']
  const profileSettings = windowSettings?.[currentProfile]

  // 4. 返回响铃设置
  return profileSettings.Bell === false
}
```

**延迟加载**：`plist` 模块（~280KB）仅在 Apple Terminal + auto 渠道时加载，避免影响其他用户。

---

## 关键代码路径与文件引用

### 核心文件

| 文件路径 | 职责 |
|----------|------|
| `src/services/notifier.ts` | 通知服务实现 |
| `src/ink/useTerminalNotification.ts` | 终端通知方法实现 |

### 调用方文件

| 文件路径 | 用途 |
|----------|------|
| `src/screens/REPL.tsx` | 任务完成时发送通知 |
| `src/hooks/useInboxPoller.ts` | 收件箱轮询通知 |
| `src/hooks/useSettingsChange.ts` | 设置变更通知 |
| `src/hooks/useNotifyAfterTimeout.ts` | 超时通知 |
| `src/components/ConsoleOAuthFlow.tsx` | OAuth 流程通知 |
| `src/services/lsp/LSPServerInstance.ts` | LSP 服务器通知 |
| `src/services/lsp/LSPServerManager.ts` | LSP 管理器通知 |
| `src/services/lsp/LSPClient.ts` | LSP 客户端通知 |

### 依赖文件

| 文件路径 | 用途 |
|----------|------|
| `src/ink/useTerminalNotification.ts` | `TerminalNotification` 类型和方法 |
| `src/utils/config.ts` | `getGlobalConfig` 获取用户配置 |
| `src/utils/env.ts` | `env.terminal` 终端类型检测 |
| `src/utils/execFileNoThrow.ts` | `execFileNoThrow` 执行外部命令 |
| `src/utils/hooks.ts` | `executeNotificationHooks` 执行用户 Hook |
| `src/utils/log.ts` | `logError` 错误日志 |
| `src/services/analytics/index.ts` | `logEvent` 分析事件 |

### 调用链

```
任务完成/需要通知
    ↓
sendNotification({ message, title, notificationType }, terminal)
    ├── getGlobalConfig() 获取 preferredNotifChannel
    ├── executeNotificationHooks(notif) 执行用户 Hook
    ├── sendToChannel(channel, opts, terminal)
    │     ├── 'auto' → sendAuto()
    │     │     └── 根据 env.terminal 选择方法
    │     ├── 'iterm2' → terminal.notifyITerm2()
    │     ├── 'kitty' → terminal.notifyKitty()
    │     ├── 'ghostty' → terminal.notifyGhostty()
    │     └── 'terminal_bell' → terminal.notifyBell()
    └── logEvent('tengu_notification_method_used', {...})
```

---

## 依赖与外部交互

### 外部依赖

| 依赖 | 类型 | 说明 |
|------|------|------|
| `plist` | npm（延迟加载） | 解析 Apple Terminal 设置 |

### 系统命令

| 命令 | 用途 | 平台 |
|------|------|------|
| `osascript` | 获取 Apple Terminal 当前配置文件 | macOS |
| `defaults export com.apple.Terminal` | 读取终端设置 | macOS |

### 终端 OSC 序列

通知通过 ANSI OSC（Operating System Command）序列发送：

| 终端 | OSC 序列 | 说明 |
|------|----------|------|
| iTerm2 | `OSC 9;4` | iTerm2 通知协议 |
| Kitty | `OSC 99` | Kitty 通知协议 |
| Ghostty | `OSC 777` | Ghostty 通知协议 |
| 通用 | `BEL` (0x07) | 标准终端响铃 |

### 用户配置

```typescript
// 用户全局配置中的通知渠道设置
interface GlobalConfig {
  preferredNotifChannel: 
    | 'auto'
    | 'iterm2'
    | 'iterm2_with_bell'
    | 'kitty'
    | 'ghostty'
    | 'terminal_bell'
    | 'notifications_disabled'
}
```

---

## 风险、边界与改进建议

### 已知风险

1. **Apple Terminal 检测延迟**
   - 需要执行外部命令（osascript、defaults）
   - 每次通知都有额外开销
   - 可优化：缓存配置文件检测结果

2. **plist 模块体积**
   - ~280KB 的依赖
   - 虽然延迟加载，但仍增加包体积
   - 可考虑使用更轻量的 plist 解析器

3. **终端检测不可靠**
   - `env.terminal` 基于环境变量，可能被错误设置
   - 某些终端可能不设置标识环境变量

4. **通知权限**
   - 某些平台可能需要用户授权才能显示通知
   - 当前实现不处理权限被拒绝的情况

### 边界情况

| 场景 | 行为 |
|------|------|
| 未知终端类型 | 返回 `'no_method_available'` |
| Apple Terminal 响铃已禁用 | 使用响铃作为备选（因为其他通知不可用） |
| 通知发送失败 | 捕获异常，返回 `'error'`，不中断流程 |
| 用户选择 `notifications_disabled` | 立即返回 `'disabled'`，不发送任何通知 |
| Hook 执行失败 | 由 `executeNotificationHooks` 处理，不影响主通知 |

### 改进建议

1. **缓存优化**
   - 缓存 Apple Terminal 配置文件检测结果
   - 只在配置文件切换时重新检测

2. **更多终端支持**
   - 添加 Windows Terminal 通知支持
   - 添加 Alacritty、WezTerm 等终端支持

3. **通知历史**
   - 添加通知历史记录
   - 支持查看最近的通知

4. **通知优先级**
   - 支持设置通知优先级
   - 高优先级通知使用更醒目的方式

5. **通知模板**
   - 支持用户自定义通知模板
   - 可包含变量如时间、项目名称等

6. **批量通知**
   - 支持批量通知合并
   - 避免短时间内大量通知

7. **无障碍支持**
   - 添加屏幕阅读器支持
   - 支持通知的语音播报

### 测试要点

- 各终端类型的通知发送
- Apple Terminal 响铃检测
- 配置切换后的行为
- 通知 Hook 执行
- 错误处理（命令失败、权限问题）
- 分析事件正确发送
