# useClaudeCodeHintRecommendation.tsx 深度研究文档

## 场景与职责

`useClaudeCodeHintRecommendation` 是一个插件推荐 Hook，负责检测并提示用户安装由 CLI/SDK 通过 `<claude-code-hint />` 标签推荐的插件。这是 Claude Code 插件生态系统的发现机制之一。

主要职责：
1. 订阅并监听 shell 工具输出的 hint 标签
2. 解析 hint 并查找对应的插件信息
3. 向用户显示插件安装推荐对话框
4. 处理用户的响应（安装/拒绝/禁用推荐）
5. 记录分析事件以跟踪推荐效果

## 功能点目的

### 1. Hint 检测与解析
- 通过 `useSyncExternalStore` 订阅 `claudeCodeHints` 模块的 pending hint
- 当 Bash/PowerShell 工具检测到 hint 标签时，会写入全局 hint store
- Hook 响应 hint 变化并触发插件解析

### 2. 插件推荐生命周期
- **检测**: Shell 工具输出中扫描到 `<claude-code-hint />` 标签
- **过滤**: 检查插件是否已安装、已显示过、被策略阻止
- **解析**: 异步查询插件市场获取插件详情
- **展示**: 向用户显示推荐对话框
- **响应**: 处理用户的 yes/no/disable 选择

### 3. 会话级去重
- 每个插件每会话最多提示一次
- 用户响应（无论 yes/no）都会记录在全局配置中
- 支持完全禁用 hint 推荐

### 4. 安装流程编排
- 用户确认后异步安装插件
- 显示安装成功/失败通知
- 提示用户重启以应用更改

## 具体技术实现

### 关键流程

```
Hint 推荐流程:
│
├─► Shell 工具（Bash/PowerShell）执行命令
│   └─► 命令输出包含 <claude-code-hint type="plugin" value="name@marketplace" />
│
├─► extractClaudeCodeHints() 解析并提取 hint
│   └─► maybeRecordPluginHint() 检查是否应该记录
│       ├─ 已安装? → 跳过
│       ├─ 已显示过? → 跳过
│       ├─ 用户已禁用? → 跳过
│       ├─ 非官方市场? → 跳过
│       └─ 通过所有检查 → setPendingHint()
│
├─► useClaudeCodeHintRecommendation 响应 hint 变化
│   └─► useEffect 触发 tryResolve()
│       └─► resolvePluginHint() 异步查询插件
│           ├─ 找到插件 → 显示推荐
│           └─ 未找到 → 丢弃 hint
│
└─► 用户响应处理:
    ├─ "yes" → installPluginAndNotify() → 安装并通知
    ├─ "no" → 仅记录已显示
    └─ "disable" → disableHintRecommendations() → 完全禁用
```

### 核心数据结构

```typescript
// Hook 返回结果
interface UseClaudeCodeHintRecommendationResult {
  recommendation: PluginHintRecommendation | null
  handleResponse: (response: 'yes' | 'no' | 'disable') => void
}

// 插件推荐信息
interface PluginHintRecommendation {
  pluginId: string           // 插件标识符（name@marketplace）
  pluginName: string         // 插件显示名称
  marketplaceName: string    // 市场名称
  pluginDescription?: string // 插件描述
  sourceCommand: string      // 触发推荐的命令
}

// Claude Code Hint 结构
interface ClaudeCodeHint {
  v: number                  // 协议版本
  type: 'plugin'             // hint 类型
  value: string              // 插件标识符
  sourceCommand: string      // 来源命令
}
```

### 关键代码路径

1. **Hook 初始化与订阅**（lines 24-26）
   ```typescript
   export function useClaudeCodeHintRecommendation() {
     const $ = _c(11)
     const pendingHint = React.useSyncExternalStore(
       subscribeToPendingHint, 
       getPendingHintSnapshot
     )
     // ...
   }
   ```

2. **Effect 触发解析**（lines 37-63）
   ```typescript
   React.useEffect(() => {
     if (!pendingHint) return
     tryResolve(async () => {
       const resolved = await resolvePluginHint(pendingHint)
       if (resolved) {
         logForDebugging(`[useClaudeCodeHintRecommendation] surfacing ${resolved.pluginId}`)
         markShownThisSession()  // 标记本会话已显示
       }
       if (getPendingHintSnapshot() === pendingHint) {
         clearPendingHint()  // 清除 pending hint
       }
       return resolved
     })
   }, [pendingHint, tryResolve])
   ```

3. **用户响应处理**（lines 65-106）
   ```typescript
   const handleResponse = (response: 'yes' | 'no' | 'disable') => {
     if (!recommendation) return
     
     markHintPluginShown(recommendation.pluginId)  // 记录已显示
     logEvent("tengu_plugin_hint_response", {
       _PROTO_plugin_name: recommendation.pluginName,
       _PROTO_marketplace_name: recommendation.marketplaceName,
       response: response
     })
     
     switch (response) {
       case "yes":
         installPluginAndNotify(pluginId, pluginName, "hint-plugin", addNotification, 
           async pluginData => {
             const result = await installPluginFromMarketplace({
               pluginId, entry: pluginData.entry, marketplaceName,
               scope: "user", trigger: "hint"
             })
             if (!result.success) throw new Error(result.error)
           })
         break
       case "disable":
         disableHintRecommendations()
         break
       case "no":
         // 仅记录已显示
     }
     clearRecommendation()
   }
   ```

4. **基础 Hook 封装**（来自 usePluginRecommendationBase）
   - `usePluginRecommendationBase()` 提供通用状态机
   - `tryResolve()`: 应用门控（远程模式、已显示、进行中）
   - `clearRecommendation()`: 清除当前推荐

## 依赖与外部交互

### 直接依赖模块

| 模块 | 用途 |
|------|------|
| `useNotifications` | 通知系统（安装成功/失败提示） |
| `usePluginRecommendationBase` | 推荐状态机基础 Hook |
| `claudeCodeHints.ts` | Hint 解析和存储（subscribeToPendingHint, getPendingHintSnapshot, clearPendingHint, markShownThisSession） |
| `hintRecommendation.ts` | 插件推荐逻辑（resolvePluginHint, markHintPluginShown, disableHintRecommendations, PluginHintRecommendation） |
| `pluginInstallationHelpers.ts` | 插件安装（installPluginFromMarketplace） |
| `analytics/index.js` | 分析事件记录 |
| `debug.js` | 调试日志 |

### Hint 数据流

```
BashTool/PowerShellTool
    │
    ▼
extractClaudeCodeHints(output, command)
    │
    ▼
maybeRecordPluginHint(hint)
    │
    ▼
setPendingHint(hint) ──► pendingHintChanged.emit()
    │
    ▼
useSyncExternalStore(subscribeToPendingHint, ...)
    │
    ▼
useClaudeCodeHintRecommendation
```

### 调用方

- `src/screens/REPL.tsx` - 主 REPL 界面
- `src/tools/BashTool/BashTool.tsx` - Bash 工具（hint 检测点）
- `src/tools/PowerShellTool/PowerShellTool.tsx` - PowerShell 工具（hint 检测点）

## 风险、边界与改进建议

### 已知风险

1. **竞态条件**
   - `getPendingHintSnapshot() === pendingHint` 检查在 await 后进行
   - 如果 hint 在解析期间被替换，可能导致旧的推荐被显示

2. **无超时处理**
   - `resolvePluginHint()` 可能长时间挂起（市场查询）
   - 没有超时机制，可能导致推荐对话框延迟显示

3. **硬编码的会话限制**
   - `markShownThisSession()` 限制每会话只显示一个 hint
   - 但多个不同插件的 hint 可能合理地需要显示

### 边界情况

1. **快速连续 Hint**
   - 如果多个命令快速连续产生 hint，后面的会覆盖前面的
   - 用户可能只看到最后一个 hint 的推荐

2. **市场查询失败**
   - 如果 `getPluginById()` 返回 null，hint 被静默丢弃
   - 没有错误提示或重试机制

3. **安装过程中断**
   - 插件安装是异步的，如果用户在安装期间关闭应用，状态未知
   - 没有安装进度跟踪

4. **重复插件 ID**
   - `triedThisSession` Set 防止同一会话重复解析
   - 但如果 hint 来自不同命令，用户可能期望看到不同的上下文

### 改进建议

1. **添加超时机制**
   ```typescript
   const resolved = await Promise.race([
     resolvePluginHint(pendingHint),
     new Promise<null>((_, reject) => 
       setTimeout(() => reject(new Error('Timeout')), 5000)
     )
   ]).catch(() => null)
   ```

2. **队列机制**
   ```typescript
   // 将 pendingHint 从单槽改为队列
   const hintQueue: ClaudeCodeHint[] = []
   // 顺序处理多个 hint
   ```

3. **安装进度指示**
   ```typescript
   // 在安装期间显示进度通知
   addNotification({
     key: 'plugin-installing',
     text: `Installing ${pluginName}...`,
     priority: 'low',
     // 无超时，直到安装完成
   })
   ```

4. **更智能的去重**
   ```typescript
   // 按插件 ID 去重，而不是全局限制
   const shownPluginsThisSession = new Set<string>()
   if (shownPluginsThisSession.has(pluginId)) return
   ```

5. **错误恢复**
   ```typescript
   try {
     const resolved = await resolvePluginHint(pendingHint)
   } catch (error) {
     logError(error)
     // 显示错误通知或重试按钮
     addNotification({
       key: 'plugin-resolve-failed',
       text: `Failed to load plugin info. Retry?`,
       // ...
     })
   }
   ```

6. **分析增强**
   - 记录 hint 到推荐的转化时间
   - 记录推荐到安装的转化漏斗
   - 跟踪不同 sourceCommand 的效果
