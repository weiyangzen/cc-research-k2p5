# hooksConfigManager.ts 研究文档

## 场景与职责

`hooksConfigManager.ts` 是 Hook 配置的核心管理模块，负责提供 Hook 事件的元数据、分组 Hook 配置以及管理 Matcher 的优先级排序。它是连接 Hook 配置和 UI 展示的关键桥梁。

**核心职责：**
1. 定义所有 Hook 事件的元数据（描述、匹配器信息等）
2. 按事件和 Matcher 分组 Hook 配置
3. 提供 Matcher 优先级排序
4. 支持插件 Hook 和内置 Hook 的集成

**典型使用场景：**
- Hook 配置菜单 UI（显示事件描述和匹配器选项）
- Hook 执行前的匹配器选择
- 插件 Hook 的注册和展示

## 功能点目的

### 1. HookEventMetadata 类型

```typescript
export type MatcherMetadata = {
  fieldToMatch: string    // 要匹配的字段名
  values: string[]        // 可能的值列表
}

export type HookEventMetadata = {
  summary: string         // 简短摘要
  description: string     // 详细描述（支持 Markdown）
  matcherMetadata?: MatcherMetadata  // 匹配器元数据
}
```

### 2. getHookEventMetadata

使用 `lodash-es/memoize` 缓存的事件元数据获取函数：

```typescript
export const getHookEventMetadata = memoize(
  function (toolNames: string[]): Record<HookEvent, HookEventMetadata> {
    return {
      PreToolUse: {
        summary: 'Before tool execution',
        description: 'Input to command is JSON of tool call arguments...',
        matcherMetadata: { fieldToMatch: 'tool_name', values: toolNames },
      },
      // ... 其他事件
    }
  },
  toolNames => toolNames.slice().sort().join(','),  // 缓存键生成器
)
```

### 3. groupHooksByEventAndMatcher

将 Hook 按事件和 Matcher 分组：

```typescript
export function groupHooksByEventAndMatcher(
  appState: AppState,
  toolNames: string[],
): Record<HookEvent, Record<string, IndividualHookConfig[]>>
```

### 4. getSortedMatchersForEvent / getHooksForMatcher

Matcher 排序和 Hook 获取工具函数。

## 具体技术实现

### 事件元数据定义

**PreToolUse / PostToolUse / PostToolUseFailure / PermissionDenied:**
```typescript
PreToolUse: {
  summary: 'Before tool execution',
  description: 'Input to command is JSON of tool call arguments.\nExit code 0 - stdout/stderr not shown\nExit code 2 - show stderr to model and block tool call\nOther exit codes - show stderr to user only but continue with tool call',
  matcherMetadata: { fieldToMatch: 'tool_name', values: toolNames },
}
```

**UserPromptSubmit:**
```typescript
UserPromptSubmit: {
  summary: 'When the user submits a prompt',
  description: 'Input to command is JSON with original user prompt text.\nExit code 0 - stdout shown to Claude\nExit code 2 - block processing, erase original prompt, and show stderr to user only\nOther exit codes - show stderr to user only',
}
```

**SessionStart / SessionEnd:**
```typescript
SessionStart: {
  summary: 'When a new session is started',
  description: 'Input to command is JSON with session start source.\nExit code 0 - stdout shown to Claude\nBlocking errors are ignored\nOther exit codes - show stderr to user only',
  matcherMetadata: { fieldToMatch: 'source', values: ['startup', 'resume', 'clear', 'compact'] },
}
```

**Stop / StopFailure:**
```typescript
Stop: {
  summary: 'Right before Claude concludes its response',
  description: 'Exit code 0 - stdout/stderr not shown\nExit code 2 - show stderr to model and continue conversation\nOther exit codes - show stderr to user only',
}
```

**CwdChanged / FileChanged:**
```typescript
CwdChanged: {
  summary: 'After the working directory changes',
  description: 'Input to command is JSON with old_cwd and new_cwd.\nCLAUDE_ENV_FILE is set — write bash exports there to apply env to subsequent BashTool commands.\nHook output can include hookSpecificOutput.watchPaths (array of absolute paths) to register with the FileChanged watcher.',
}
```

### 缓存策略

```typescript
export const getHookEventMetadata = memoize(
  function (toolNames: string[]) {...},
  toolNames => toolNames.slice().sort().join(','),
)
```

**缓存键生成：**
- 对 `toolNames` 数组排序后拼接为字符串
- 确保不同顺序的相同数组命中同一缓存
- 避免每次渲染创建新数组导致的缓存泄漏

### Hook 分组逻辑

```typescript
export function groupHooksByEventAndMatcher(
  appState: AppState,
  toolNames: string[],
): Record<HookEvent, Record<string, IndividualHookConfig[]>> {
  const grouped: Record<HookEvent, Record<string, IndividualHookConfig[]>> = {...}
  const metadata = getHookEventMetadata(toolNames)

  // 1. 从设置文件获取 Hooks
  getAllHooks(appState).forEach(hook => {
    const eventGroup = grouped[hook.event]
    if (eventGroup) {
      const matcherKey = metadata[hook.event].matcherMetadata !== undefined
        ? hook.matcher || ''
        : ''
      if (!eventGroup[matcherKey]) eventGroup[matcherKey] = []
      eventGroup[matcherKey].push(hook)
    }
  })

  // 2. 从插件获取注册的 Hooks
  const registeredHooks = getRegisteredHooks()
  if (registeredHooks) {
    for (const [event, matchers] of Object.entries(registeredHooks)) {
      // 处理插件 Hook...
      if ('pluginRoot' in matcher) {
        // PluginHookMatcher
        for (const hook of matcher.hooks) {
          eventGroup[matcherKey].push({
            event: hookEvent,
            config: hook,
            matcher: matcher.matcher,
            source: 'pluginHook',
            pluginName: matcher.pluginId,
          })
        }
      } else if (process.env.USER_TYPE === 'ant') {
        // 内置 Hook（仅 ANT 用户可见）
        eventGroup[matcherKey].push({
          event: hookEvent,
          config: { type: 'command', command: '[ANT-ONLY] Built-in Hook' },
          matcher: matcher.matcher,
          source: 'builtinHook',
        })
      }
    }
  }

  return grouped
}
```

### Matcher 优先级排序

```typescript
export function sortMatchersByPriority(
  matchers: string[],
  hooksByEventAndMatcher: Record<string, Record<string, IndividualHookConfig[]>>,
  selectedEvent: HookEvent,
): string[] {
  // 创建基于 SOURCES 顺序的优先级映射
  const sourcePriority = SOURCES.reduce((acc, source, index) => {
    acc[source] = index
    return acc
  }, {} as Record<EditableSettingSource, number>)

  return [...matchers].sort((a, b) => {
    const aHooks = hooksByEventAndMatcher[selectedEvent]?.[a] || []
    const bHooks = hooksByEventAndMatcher[selectedEvent]?.[b] || []

    const aSources = Array.from(new Set(aHooks.map(h => h.source)))
    const bSources = Array.from(new Set(bHooks.map(h => h.source)))

    // 按最高优先级来源排序（数字越小优先级越高）
    const getSourcePriority = (source: HookSource) =>
      source === 'pluginHook' || source === 'builtinHook' ? 999 : sourcePriority[source as EditableSettingSource]

    const aHighestPriority = Math.min(...aSources.map(getSourcePriority))
    const bHighestPriority = Math.min(...bSources.map(getSourcePriority))

    if (aHighestPriority !== bHighestPriority) {
      return aHighestPriority - bHighestPriority
    }

    // 相同优先级则按名称排序
    return a.localeCompare(b)
  })
}
```

**优先级规则：**
1. `userSettings` (0) > `projectSettings` (1) > `localSettings` (2)
2. `pluginHook` 和 `builtinHook` 优先级最低 (999)
3. 相同优先级按 Matcher 名称字母排序

## 关键代码路径与文件引用

### 依赖关系

**导入依赖：**
- `lodash-es/memoize.js` - 缓存函数
- `src/entrypoints/agentSdkTypes.js` - `HookEvent`
- `../../bootstrap/state.js` - `getRegisteredHooks`
- `../../state/AppState.js` - `AppState`
- `./hooksSettings.js` - `getAllHooks`, `IndividualHookConfig`, `sortMatchersByPriority`

**被调用方：**
- `src/components/HooksConfigMenu.tsx` - Hook 配置 UI
- `src/utils/hooks.ts` - Hook 执行逻辑

### 事件列表

完整的 Hook 事件列表（来自 `src/entrypoints/sdk/coreTypes.ts`）：
- `PreToolUse`, `PostToolUse`, `PostToolUseFailure`, `PermissionDenied`
- `Notification`, `UserPromptSubmit`, `SessionStart`, `SessionEnd`
- `Stop`, `StopFailure`, `SubagentStart`, `SubagentStop`
- `PreCompact`, `PostCompact`, `PermissionRequest`, `Setup`
- `TeammateIdle`, `TaskCreated`, `TaskCompleted`, `Elicitation`, `ElicitationResult`
- `ConfigChange`, `WorktreeCreate`, `WorktreeRemove`, `InstructionsLoaded`
- `CwdChanged`, `FileChanged`

## 依赖与外部交互

### 与设置系统的交互

通过 `getAllHooks(appState)` 获取所有配置中的 Hook：
- 用户设置（`~/.claude/settings.json`）
- 项目设置（`.claude/settings.json`）
- 本地设置（`.claude/settings.local.json`）
- 会话 Hooks（内存中）

### 与插件系统的交互

通过 `getRegisteredHooks()` 获取插件注册的 Hook：
```typescript
const registeredHooks = getRegisteredHooks()
if (registeredHooks) {
  for (const [event, matchers] of Object.entries(registeredHooks)) {
    // PluginHookMatcher 有 pluginRoot 属性
    if ('pluginRoot' in matcher) {
      // 处理插件 Hook
    }
  }
}
```

### 与权限系统的交互

内置 Hook 仅对 `USER_TYPE=ant` 用户可见：
```typescript
} else if (process.env.USER_TYPE === 'ant') {
  eventGroup[matcherKey].push({
    source: 'builtinHook',
    // ...
  })
}
```

## 风险、边界与改进建议

### 已知风险

1. **缓存键冲突**
   - 缓存键是 `toolNames.slice().sort().join(',')`
   - 如果工具名包含逗号，可能导致冲突

2. **元数据硬编码**
   - 所有事件描述都是硬编码的
   - 如果 Hook 行为变化，描述可能过时

3. **内存使用**
   - `memoize` 缓存没有大小限制
   - 如果 `toolNames` 组合很多，可能占用大量内存

4. **ANT-ONLY 硬编码**
   - 内置 Hook 的可见性检查硬编码了 `'ant'`
   - 不利于扩展和维护

### 边界情况

1. **空工具列表**
   - 如果 `toolNames` 为空，某些事件的 `matcherMetadata.values` 为空数组
   - UI 可能需要处理这种情况

2. **重复 Matcher**
   - 同一事件可能有多个相同的 Matcher（来自不同来源）
   - 分组时会合并到同一个数组

3. **未知事件**
   - 如果 `getRegisteredHooks` 返回未知事件，会被忽略
   - `grouped[hookEvent]` 可能为 undefined

4. **Source 优先级平局**
   - 如果两个 Matcher 有相同的最高优先级 Source，按名称排序
   - 可能导致不确定的顺序（如果名称也相同）

### 改进建议

1. **改进缓存键**
   ```typescript
   toolNames => JSON.stringify(toolNames.slice().sort())
   ```

2. **添加缓存清理**
   ```typescript
   const getHookEventMetadata = memoize(...)
   getHookEventMetadata.cache.clear = () => { ... }
   ```

3. **动态元数据加载**
   ```typescript
   // 从配置文件或数据库加载事件描述
   const eventDescriptions = await loadEventDescriptions()
   ```

4. **支持自定义事件**
   ```typescript
   // 允许插件注册自定义事件类型
   export function registerCustomHookEvent(event: string, metadata: HookEventMetadata): void
   ```

5. **改进内置 Hook 可见性**
   ```typescript
   // 使用权限系统而不是硬编码检查
   if (hasPermission(user, 'view_builtin_hooks')) {
     // ...
   }
   ```

6. **添加事件统计**
   ```typescript
   // 记录每个事件的使用频率
   const eventStats: Record<HookEvent, { count: number; lastUsed: Date }>
   ```

7. **支持事件分组**
   ```typescript
   // 将相关事件分组显示
   const eventGroups = {
     'Tool Lifecycle': ['PreToolUse', 'PostToolUse', 'PostToolUseFailure'],
     'Session': ['SessionStart', 'SessionEnd'],
     // ...
   }
   ```
