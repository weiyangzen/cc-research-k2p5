# hooksSettings.ts 研究文档

## 场景与职责

`hooksSettings.ts` 提供了 Hook 设置的核心工具函数，包括 Hook 比较、显示文本生成、来源优先级排序等功能。它是 Hook 配置管理的基础模块，被多个上层模块依赖。

**核心职责：**
1. 定义 Hook 来源类型和配置接口
2. 提供 Hook 相等性比较
3. 生成 Hook 的显示文本（用于 UI）
4. 从应用状态获取所有 Hook
5. 实现 Matcher 的优先级排序

**典型使用场景：**
- Hook 配置 UI 显示
- Hook 去重和比较
- 按来源优先级排序 Matcher

## 功能点目的

### 1. HookSource 类型

```typescript
export type HookSource =
  | EditableSettingSource    // 'userSettings' | 'projectSettings' | 'localSettings'
  | 'policySettings'         // 托管/策略设置
  | 'pluginHook'             // 插件 Hook
  | 'sessionHook'            // 会话级 Hook
  | 'builtinHook'            // 内置 Hook
```

### 2. IndividualHookConfig 接口

```typescript
export interface IndividualHookConfig {
  event: HookEvent
  config: HookCommand
  matcher?: string
  source: HookSource
  pluginName?: string  // 仅 pluginHook 有
}
```

### 3. 主要功能函数

| 函数 | 目的 |
|------|------|
| `isHookEqual` | 比较两个 Hook 是否相等 |
| `getHookDisplayText` | 获取 Hook 的显示文本 |
| `getAllHooks` | 从应用状态获取所有 Hook |
| `getHooksForEvent` | 获取指定事件的所有 Hook |
| `hookSource*DisplayString` | 来源的显示文本（描述/标题/内联） |
| `sortMatchersByPriority` | 按来源优先级排序 Matcher |

## 具体技术实现

### Hook 相等性比较

```typescript
export function isHookEqual(
  a: HookCommand | { type: 'function'; timeout?: number },
  b: HookCommand | { type: 'function'; timeout?: number },
): boolean {
  if (a.type !== b.type) return false

  // `if` 条件是身份的一部分：相同命令但不同 `if` 条件是不同的 Hook
  const sameIf = (x: { if?: string }, y: { if?: string }) =>
    (x.if ?? '') === (y.if ?? '')

  switch (a.type) {
    case 'command':
      // shell 是身份的一部分：相同命令字符串但不同 shell 是不同的 Hook
      return (
        b.type === 'command' &&
        a.command === b.command &&
        (a.shell ?? DEFAULT_HOOK_SHELL) === (b.shell ?? DEFAULT_HOOK_SHELL) &&
        sameIf(a, b)
      )
    case 'prompt':
      return b.type === 'prompt' && a.prompt === b.prompt && sameIf(a, b)
    case 'agent':
      return b.type === 'agent' && a.prompt === b.prompt && sameIf(a, b)
    case 'http':
      return b.type === 'http' && a.url === b.url && sameIf(a, b)
    case 'function':
      // 函数 Hook 无法比较（没有稳定标识符）
      return false
  }
}
```

**关键点：**
- 类型必须相同
- `if` 条件是身份的一部分
- `shell` 是 command 类型身份的一部分
- 函数 Hook 永远不相等（用于去重时不会误删）

### 显示文本生成

```typescript
export function getHookDisplayText(
  hook: HookCommand | { type: 'callback' | 'function'; statusMessage?: string },
): string {
  // 如果有自定义状态消息，优先使用
  if ('statusMessage' in hook && hook.statusMessage) {
    return hook.statusMessage
  }

  switch (hook.type) {
    case 'command': return hook.command
    case 'prompt': return hook.prompt
    case 'agent': return hook.prompt
    case 'http': return hook.url
    case 'callback': return 'callback'
    case 'function': return 'function'
  }
}
```

### 获取所有 Hook

```typescript
export function getAllHooks(appState: AppState): IndividualHookConfig[] {
  const hooks: IndividualHookConfig[] = []

  // 1. 检查是否限制为仅托管 Hook
  const policySettings = getSettingsForSource('policySettings')
  const restrictedToManagedOnly = policySettings?.allowManagedHooksOnly === true

  if (!restrictedToManagedOnly) {
    const sources = ['userSettings', 'projectSettings', 'localSettings'] as EditableSettingSource[]
    const seenFiles = new Set<string>()

    for (const source of sources) {
      const filePath = getSettingsFilePathForSource(source)
      if (filePath) {
        const resolvedPath = resolve(filePath)
        // 避免重复处理（如在家目录运行时 user 和 project 指向同一文件）
        if (seenFiles.has(resolvedPath)) continue
        seenFiles.add(resolvedPath)
      }

      const sourceSettings = getSettingsForSource(source)
      if (!sourceSettings?.hooks) continue

      for (const [event, matchers] of Object.entries(sourceSettings.hooks)) {
        for (const matcher of matchers as HookMatcher[]) {
          for (const hookCommand of matcher.hooks) {
            hooks.push({
              event: event as HookEvent,
              config: hookCommand,
              matcher: matcher.matcher,
              source,
            })
          }
        }
      }
    }
  }

  // 2. 获取会话 Hooks
  const sessionId = getSessionId()
  const sessionHooks = getSessionHooks(appState, sessionId)
  for (const [event, matchers] of sessionHooks.entries()) {
    for (const matcher of matchers) {
      for (const hookCommand of matcher.hooks) {
        hooks.push({
          event,
          config: hookCommand,
          matcher: matcher.matcher,
          source: 'sessionHook',
        })
      }
    }
  }

  return hooks
}
```

**关键点：**
- 使用 `seenFiles` 避免重复处理同一文件
- 如果 `allowManagedHooksOnly`，跳过用户/项目/本地设置
- 会话 Hooks 始终包含（不受策略限制）

### 来源显示文本

```typescript
export function hookSourceDescriptionDisplayString(source: HookSource): string {
  switch (source) {
    case 'userSettings': return 'User settings (~/.claude/settings.json)'
    case 'projectSettings': return 'Project settings (.claude/settings.json)'
    case 'localSettings': return 'Local settings (.claude/settings.local.json)'
    case 'pluginHook': return 'Plugin hooks (~/.claude/plugins/*/hooks/hooks.json)'
    case 'sessionHook': return 'Session hooks (in-memory, temporary)'
    case 'builtinHook': return 'Built-in hooks (registered internally by Claude Code)'
    default: return source as string
  }
}

export function hookSourceHeaderDisplayString(source: HookSource): string {
  // User Settings / Project Settings / Local Settings / Plugin Hooks / Session Hooks / Built-in Hooks
}

export function hookSourceInlineDisplayString(source: HookSource): string {
  // User / Project / Local / Plugin / Session / Built-in
}
```

### Matcher 优先级排序

```typescript
export function sortMatchersByPriority(
  matchers: string[],
  hooksByEventAndMatcher: Record<string, Record<string, IndividualHookConfig[]>>,
  selectedEvent: HookEvent,
): string[] {
  // 基于 SOURCES 顺序创建优先级映射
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
      source === 'pluginHook' || source === 'builtinHook'
        ? 999  // 插件和内置 Hook 优先级最低
        : sourcePriority[source as EditableSettingSource]

    const aHighestPriority = Math.min(...aSources.map(getSourcePriority))
    const bHighestPriority = Math.min(...bSources.map(getSourcePriority))

    if (aHighestPriority !== bHighestPriority) {
      return aHighestPriority - bHighestPriority
    }

    // 相同优先级按名称排序
    return a.localeCompare(b)
  })
}
```

**优先级顺序：**
1. `userSettings` (0)
2. `projectSettings` (1)
3. `localSettings` (2)
4. `policySettings` (未明确列出，但通常视为 3)
5. `pluginHook` / `builtinHook` (999)

## 关键代码路径与文件引用

### 依赖关系

**导入依赖：**
- `path` - `resolve`
- `src/entrypoints/agentSdkTypes.js` - `HookEvent`
- `../../bootstrap/state.js` - `getSessionId`
- `../../state/AppState.js` - `AppState`
- `../settings/constants.js` - `EditableSettingSource`, `SOURCES`
- `../settings/settings.js` - `getSettingsFilePathForSource`, `getSettingsForSource`
- `../settings/types.js` - `HookCommand`, `HookMatcher`
- `../shell/shellProvider.js` - `DEFAULT_HOOK_SHELL`
- `./sessionHooks.js` - `getSessionHooks`

**被调用方：**
- `src/utils/hooks/hooksConfigManager.ts` - `getAllHooks`, `sortMatchersByPriority`
- `src/utils/hooks.ts` - `isHookEqual`, `getHookDisplayText`
- `src/components/HooksConfigMenu.tsx` - 显示相关函数

### SOURCES 常量

```typescript
// 来自 ../settings/constants.js
export const SOURCES = [
  'userSettings',
  'projectSettings',
  'localSettings',
] as const
```

## 依赖与外部交互

### 与设置系统的交互

```typescript
const policySettings = getSettingsForSource('policySettings')
const sourceSettings = getSettingsForSource(source)
const filePath = getSettingsFilePathForSource(source)
```

### 与会话 Hooks 的交互

```typescript
const sessionId = getSessionId()
const sessionHooks = getSessionHooks(appState, sessionId)
```

### 与 Shell 配置的交互

```typescript
import { DEFAULT_HOOK_SHELL } from '../shell/shellProvider.js'
// 默认 'bash'
```

## 风险、边界与改进建议

### 已知风险

1. **路径解析重复**
   - 每次调用 `getAllHooks` 都解析文件路径
   - 可以考虑缓存解析结果

2. **函数 Hook 比较**
   - `isHookEqual` 对函数 Hook 永远返回 `false`
   - 可能导致重复添加相同的函数 Hook

3. **优先级硬编码**
   - `pluginHook` 和 `builtinHook` 的优先级 999 是硬编码的
   - 如果添加新的来源类型，需要修改代码

### 边界情况

1. **空 Matcher**
   - 如果 Hook 没有 Matcher，使用空字符串作为键
   - 在排序时可能排在最前面

2. **同一 Matcher 多来源**
   - 如果同一 Matcher 有来自不同来源的 Hook
   - 优先级由最高优先级的来源决定

3. **文件路径相同**
   - `seenFiles` 使用 `resolve` 后的绝对路径
   - 符号链接可能导致同一文件被多次处理

4. **会话 ID 为空**
   - 如果 `getSessionId()` 返回空，会话 Hooks 可能无法获取

### 改进建议

1. **添加结果缓存**
   ```typescript
   let cachedHooks: IndividualHookConfig[] | null = null
   let cachedSessionId: string | null = null
   
   export function getAllHooks(appState: AppState): IndividualHookConfig[] {
     const sessionId = getSessionId()
     if (cachedHooks && cachedSessionId === sessionId) {
       return cachedHooks
     }
     // ... 计算 hooks
     cachedHooks = hooks
     cachedSessionId = sessionId
     return hooks
   }
   ```

2. **支持函数 Hook 标识**
   ```typescript
   export type FunctionHook = {
     type: 'function'
     id?: string  // 添加可选 ID
     // ...
   }
   
   export function isHookEqual(a, b): boolean {
     // ...
     case 'function':
       return a.id !== undefined && a.id === b.id
   }
   ```

3. **动态优先级配置**
   ```typescript
   const SOURCE_PRIORITIES: Record<HookSource, number> = {
     userSettings: 0,
     projectSettings: 1,
     localSettings: 2,
     policySettings: 3,
     sessionHook: 4,
     pluginHook: 100,
     builtinHook: 101,
   }
   ```

4. **添加 Hook 统计**
   ```typescript
   export function getHooksStats(appState: AppState): {
     total: number
     bySource: Record<HookSource, number>
     byEvent: Record<HookEvent, number>
   } {
     const hooks = getAllHooks(appState)
     // ...
   }
   ```

5. **改进文件去重**
   ```typescript
   // 使用 realpath 处理符号链接
   const resolvedPath = await fs.promises.realpath(filePath)
   ```

6. **支持 Hook 搜索**
   ```typescript
   export function searchHooks(appState: AppState, query: string): IndividualHookConfig[] {
     const hooks = getAllHooks(appState)
     return hooks.filter(h => 
       getHookDisplayText(h.config).includes(query) ||
       h.event.includes(query)
     )
   }
   ```
