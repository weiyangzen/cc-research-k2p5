# usePluginAutoupdateNotification.tsx 深度研究文档

## 场景与职责

`usePluginAutoupdateNotification` 是一个 React Hook，负责在插件自动更新完成后向用户显示通知。该 Hook 监听插件自动更新事件，当检测到插件已被更新时，向用户展示一个提示，告知用户需要运行 `/reload-plugins` 命令来应用更新。

**使用场景：**
- 应用在后台自动更新了插件后，需要通知用户重启以应用更新
- 适用于启用了自动更新功能的插件市场
- 仅在非远程模式下工作（本地 CLI 环境）

## 功能点目的

1. **监听插件自动更新事件**：通过 `onPluginsAutoUpdated` 注册回调，接收已更新插件列表
2. **显示更新通知**：使用通知系统向用户展示哪些插件已被更新
3. **提供操作指引**：通知中包含 `/reload-plugins` 命令提示，引导用户完成更新应用
4. **智能显示名称处理**：
   - 1-2 个插件时显示具体名称（如 "plugin-a and plugin-b"）
   - 超过 2 个插件时显示数量（如 "3 plugins"）
   - 自动去除插件 ID 中的版本后缀（如 `plugin@1.0.0` → `plugin`）

## 具体技术实现

### 关键数据结构

```typescript
// 插件 ID 格式: name@version 或 marketplace/name@version
// 示例: "my-plugin@1.2.3", "anthropic/my-plugin@1.2.3"
```

### 核心流程

1. **初始化状态**
   ```typescript
   const [updatedPlugins, setUpdatedPlugins] = useState<string[]>([])
   ```

2. **注册更新监听器**（第一个 useEffect）
   ```typescript
   useEffect(() => {
     if (getIsRemoteMode()) return
     const unsubscribe = onPluginsAutoUpdated(plugins => {
       logForDebugging(`Plugin autoupdate notification: ${plugins.length} plugin(s) updated`)
       setUpdatedPlugins(plugins)
     })
     return unsubscribe
   }, [])
   ```

3. **显示通知**（第二个 useEffect）
   - 检查是否在远程模式
   - 检查是否有更新的插件
   - 格式化插件名称列表
   - 调用 `addNotification` 显示通知

### 通知配置

```typescript
{
  key: "plugin-autoupdate-restart",
  jsx: <>
    <Text color="success">
      {pluginNames.length === 1 ? "Plugin" : "Plugins"} updated: {displayNames}
    </Text>
    <Text dimColor={true}> · Run /reload-plugins to apply</Text>
  </>,
  priority: "low",
  timeoutMs: 10000  // 10秒后自动消失
}
```

### 名称解析函数

```typescript
function _temp(id: string): string {
  const atIndex = id.indexOf("@")
  return atIndex > 0 ? id.substring(0, atIndex) : id
}
```

## 关键代码路径与文件引用

### 当前文件
- `src/hooks/notifs/usePluginAutoupdateNotification.tsx` - 主实现文件

### 依赖文件
| 路径 | 用途 |
|------|------|
| `src/context/notifications.tsx` | 通知系统上下文，提供 `useNotifications` hook |
| `src/utils/plugins/pluginAutoupdate.ts` | 插件自动更新核心逻辑，提供 `onPluginsAutoUpdated` |
| `src/bootstrap/state.ts` | 提供 `getIsRemoteMode()` 检查远程模式 |
| `src/ink.ts` | Ink UI 组件库，提供 `Text` 组件 |
| `src/utils/debug.ts` | 调试日志，提供 `logForDebugging` |

### 被调用方
- 该 Hook 通常在应用主组件（如 REPL）中调用，在组件挂载时注册监听器

## 依赖与外部交互

### 通知系统交互
通过 `useNotifications()` 获取 `addNotification` 函数，将通知添加到全局通知队列：
- **优先级**: `low` - 低优先级，不阻塞用户操作
- **超时**: 10秒后自动消失
- **键值**: `"plugin-autoupdate-restart"` - 用于去重和识别

### 插件自动更新系统交互
通过 `onPluginsAutoUpdated` 注册回调：
- 返回取消订阅函数，在组件卸载时自动清理
- 处理竞态条件：如果回调注册前更新已完成，会立即收到待处理的通知

### 远程模式检查
通过 `getIsRemoteMode()` 检查：
- 远程模式下不显示通知（可能是在服务器端运行）
- 避免在远程会话中干扰用户

## 风险、边界与改进建议

### 潜在风险

1. **竞态条件处理**
   - 已实现：如果 Hook 挂载前插件已更新，`onPluginsAutoUpdated` 会立即触发回调
   - 风险：如果用户在看到通知前重启应用，通知可能丢失

2. **重复通知**
   - 使用 `key: "plugin-autoupdate-restart"` 防止重复显示
   - 但如果用户忽略通知且插件再次更新，可能需要新的通知机制

3. **远程模式误判**
   - 如果 `getIsRemoteMode()` 状态变化，需要重新评估通知逻辑
   - 当前实现只在 effect 开始时检查一次

### 边界情况

1. **空插件列表**
   - 当 `updatedPlugins.length === 0` 时，直接返回不显示通知

2. **大量插件更新**
   - 超过 2 个插件时显示数量而非具体名称，避免通知过长

3. **插件 ID 格式**
   - 支持带版本号和不带版本号的 ID
   - 使用 `@` 符号分割，如果找不到则返回原 ID

### 改进建议

1. **持久化通知状态**
   - 考虑将未读通知持久化到磁盘，避免应用重启后丢失

2. **批量更新优化**
   - 当前每次插件更新都会触发通知
   - 可考虑批量收集一段时间内的更新再统一通知

3. **用户操作追踪**
   - 记录用户是否已执行 `/reload-plugins`，避免重复提示

4. **通知优先级调整**
   - 对于安全相关的插件更新，可考虑提高优先级到 `medium` 或 `high`

5. **国际化支持**
   - 当前通知文本硬编码为英文
   - 建议接入 i18n 系统支持多语言

### 测试建议

1. 测试远程模式下不显示通知
2. 测试插件 ID 解析逻辑（带/不带版本号）
3. 测试通知去重机制
4. 测试组件卸载时取消订阅
5. 测试大量插件更新时的显示格式
