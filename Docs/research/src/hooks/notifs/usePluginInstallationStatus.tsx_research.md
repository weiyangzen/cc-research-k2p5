# usePluginInstallationStatus.tsx 深度研究文档

## 场景与职责

`usePluginInstallationStatus` 是一个 React Hook，负责监控插件安装状态并在安装失败时向用户显示通知。该 Hook 监听应用状态中的插件安装状态，当有插件或市场安装失败时，及时通知用户并提供查看详情的入口。

**使用场景：**
- 用户通过 `/plugin` 命令安装插件时发生错误
- 市场配置错误或网络问题导致插件安装失败
- 需要在 UI 中主动提示用户处理安装失败的情况

## 功能点目的

1. **监控安装状态**：从 AppState 中订阅插件安装状态
2. **聚合失败计数**：统计失败的插件数量和市场数量
3. **显示失败通知**：当有安装失败时，向用户展示通知
4. **提供详情入口**：通知中包含 `/plugin` 命令提示，引导用户查看详情

## 具体技术实现

### 关键数据结构

```typescript
// 安装状态数据结构（来自 AppState）
interface InstallationStatus {
  marketplaces: Array<{
    name: string
    status: 'pending' | 'success' | 'failed'
    error?: string
  }>
  plugins: Array<{
    id: string
    status: 'pending' | 'success' | 'failed'
    error?: string
  }>
}

// Hook 内部聚合的统计结果
interface FailedCounts {
  totalFailed: number
  failedMarketplacesCount: number
  failedPluginsCount: number
}
```

### 核心流程

1. **获取安装状态**
   ```typescript
   const installationStatus = useAppState(s => s.plugins.installationStatus)
   ```

2. **计算失败统计**（使用 React Compiler 缓存优化）
   ```typescript
   // 过滤失败的市场
   const failedMarketplaces = installationStatus.marketplaces.filter(m => m.status === "failed")
   
   // 过滤失败的插件
   const failedPlugins = installationStatus.plugins.filter(p => p.status === "failed")
   
   // 聚合统计
   const totalFailed = failedMarketplaces.length + failedPlugins.length
   ```

3. **显示通知**（useEffect）
   - 检查远程模式
   - 检查是否有安装状态
   - 检查是否有失败项
   - 调用 `addNotification` 显示通知

### 通知配置

```typescript
{
  key: "plugin-install-failed",
  jsx: <>
    <Text color="error">
      {totalFailed} {plural(totalFailed, "plugin")} failed to install
    </Text>
    <Text dimColor={true}> · /plugin for details</Text>
  </>,
  priority: "medium"
  // 无 timeoutMs，需要用户手动处理
}
```

### 复数处理工具

```typescript
// 来自 src/utils/stringUtils.ts
function plural(n: number, word: string, pluralWord = word + "s"): string {
  return n === 1 ? word : pluralWord
}

// 使用示例
plural(1, "plugin")   // "plugin"
plural(3, "plugin")   // "plugins"
```

## 关键代码路径与文件引用

### 当前文件
- `src/hooks/notifs/usePluginInstallationStatus.tsx` - 主实现文件

### 依赖文件
| 路径 | 用途 |
|------|------|
| `src/context/notifications.tsx` | 通知系统上下文，提供 `useNotifications` |
| `src/state/AppState.tsx` | 应用状态管理，提供 `useAppState` |
| `src/bootstrap/state.ts` | 提供 `getIsRemoteMode()` |
| `src/ink.ts` | Ink UI 组件库，提供 `Text` 组件 |
| `src/utils/debug.ts` | 调试日志，提供 `logForDebugging` |
| `src/utils/stringUtils.ts` | 字符串工具，提供 `plural` 函数 |

### 状态来源
AppState 中的插件安装状态由以下模块维护：
- `src/utils/plugins/installedPluginsManager.ts` - 已安装插件管理
- `src/utils/plugins/marketplaceManager.ts` - 插件市场管理

## 依赖与外部交互

### 通知系统交互
- **优先级**: `medium` - 中等优先级，需要用户关注
- **超时**: 无（不自动消失），需要用户手动处理
- **键值**: `"plugin-install-failed"` - 用于去重

### AppState 交互
通过 `useAppState` 订阅 `s.plugins.installationStatus`：
- 使用选择器函数精确订阅，避免不必要的重渲染
- 状态变化时自动重新计算失败统计

### 远程模式检查
- 远程模式下不显示通知
- 避免在远程会话中干扰用户

## 风险、边界与改进建议

### 潜在风险

1. **状态同步延迟**
   - AppState 更新可能存在延迟
   - 如果安装失败后立即清除状态，可能错过通知

2. **重复通知**
   - 使用 `key: "plugin-install-failed"` 防止重复
   - 但如果失败状态持续存在，每次重渲染都会尝试添加通知
   - 依赖通知系统的去重机制

3. **统计准确性**
   - 使用 `useMemo` 缓存失败统计
   - 如果 `installationStatus` 引用变化但内容相同，会重新计算

### 边界情况

1. **空安装状态**
   ```typescript
   if (!installationStatus) {
     return { totalFailed: 0, failedMarketplacesCount: 0, failedPluginsCount: 0 }
   }
   ```

2. **零失败**
   - `totalFailed === 0` 时直接返回，不显示通知

3. **大量失败**
   - 通知文本只显示总数，不列举具体失败的插件
   - 用户需要通过 `/plugin` 命令查看详情

### 改进建议

1. **失败详情展示**
   - 当前只显示数量，可考虑在通知中展示前几个失败的插件名称
   - 对于单个失败，可直接显示插件名

2. **自动重试机制**
   - 对于网络相关的失败，可考虑提供自动重试选项

3. **失败分类**
   - 区分市场连接失败和插件安装失败
   - 提供更具体的错误提示

4. **通知去重优化**
   - 记录已通知的失败项 ID
   - 避免同一失败项重复通知

5. **国际化支持**
   - 当前通知文本硬编码为英文
   - 建议接入 i18n 系统

### 代码优化建议

1. **选择器优化**
   ```typescript
   // 当前实现
   const installationStatus = useAppState(s => s.plugins.installationStatus)
   
   // 可优化为直接选择失败统计，减少组件重渲染
   const failedCounts = useAppState(s => {
     const status = s.plugins.installationStatus
     if (!status) return { totalFailed: 0, failedMarketplacesCount: 0, failedPluginsCount: 0 }
     // ... 计算逻辑
   })
   ```

2. **Effect 依赖优化**
   - 当前 effect 依赖 `addNotification, totalFailed, failedMarketplacesCount, failedPluginsCount`
   - `addNotification` 通常是稳定的，但 React 无法自动推断

### 测试建议

1. 测试远程模式下不显示通知
2. 测试空安装状态处理
3. 测试零失败情况
4. 测试单个/多个插件失败的通知文本
5. 测试市场失败和插件失败的统计
6. 测试组件卸载时清理
