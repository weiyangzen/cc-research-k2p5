# SelectMatcherMode.tsx 深度研究文档

## 场景与职责

**SelectMatcherMode** 是 Claude Code CLI 的 `/hooks` 菜单系统中的**二级视图组件**，用于展示特定 Hook 事件下配置的所有匹配器（matchers）。

### 在 Hooks 菜单系统中的位置

```
HooksConfigMenu (主容器)
├── SelectEventMode (一级: 选择事件类型)
├── SelectMatcherMode (二级: 选择匹配器) ← 本组件
├── SelectHookMode (三级: 选择具体 hook)
└── ViewHookMode (四级: 查看 hook 详情)
```

### 核心职责

1. **展示匹配器列表**：显示用户为选定事件配置的所有匹配器模式
2. **显示来源信息**：每个匹配器标注其来源（User/Project/Local/Plugin/Session/Built-in）
3. **统计 hook 数量**：显示每个匹配器下配置的 hook 数量
4. **支持层级导航**：用户可选择匹配器进入下一级查看具体 hooks

### 重要设计决策

> **只读设计**：该视图不再提供"添加新匹配器"功能。注释明确说明：
> "The /hooks menu is read-only: this view no longer offers 'add new matcher'"
>
> 用户需要直接编辑 `settings.json` 或通过 Claude 来修改配置。

---

## 功能点目的

### 1. 匹配器列表展示

当用户从 `SelectEventMode` 选择一个事件后，本组件展示该事件下的所有匹配器。

**空状态处理**：
- 当没有配置任何匹配器时，显示友好提示：
  - "No hooks configured for this event."
  - "To add hooks, edit settings.json directly or ask Claude."

### 2. 匹配器信息聚合

每个匹配器展示以下信息：
- **匹配器模式**：如 `"*"` 或 `"Bash"` 等，空匹配器显示为 `"(all)"`
- **来源标识**：用简短标签表示（如 `[User, Project]`）
- **Hook 数量**：如 `"3 hooks"`

### 3. 导航支持

- **选择匹配器**：触发 `onSelect` 回调，进入 `SelectHookMode`
- **取消/返回**：触发 `onCancel` 回调，返回上一级

---

## 具体技术实现

### 类型定义

```typescript
// 内部使用的匹配器聚合类型
interface MatcherWithSource {
  matcher: string;           // 匹配器模式字符串
  sources: HookSource[];     // 来源数组（去重）
  hookCount: number;         // 该匹配器下的 hook 数量
}

// Props 定义
interface Props {
  selectedEvent: HookEvent;                    // 当前选中的事件类型
  matchersForSelectedEvent: string[];          // 匹配器列表
  hooksByEventAndMatcher: Record<HookEvent, Record<string, IndividualHookConfig[]>>;
  eventDescription: string;                    // 事件描述（作为副标题）
  onSelect: (matcher: string) => void;         // 选择回调
  onCancel: () => void;                        // 取消回调
}
```

### 核心数据转换流程

```
hooksByEventAndMatcher + selectedEvent + matchersForSelectedEvent
                    ↓
            map → MatcherWithSource[]
                    ↓
            map → Select 组件的 options
```

### 关键代码路径

**1. 匹配器数据聚合**（编译后代码第 40-65 行）：

```typescript
// 使用 useMemo 模式（通过 React Compiler 转换）
const matchersWithSources = matchersForSelectedEvent.map(matcher => {
  const hooks = hooksByEventAndMatcher[selectedEvent]?.[matcher] || [];
  const sources = Array.from(new Set(hooks.map(h => h.source)));
  return {
    matcher,
    sources,
    hookCount: hooks.length
  };
});
```

**2. 选项渲染格式化**（`_temp3` 函数）：

```typescript
function _temp3(item: MatcherWithSource) {
  // 将来源数组转换为内联显示字符串
  const sourceText = item.sources.map(hookSourceInlineDisplayString).join(", ");
  // 空匹配器显示为 "(all)"
  const matcherLabel = item.matcher || "(all)";
  return {
    label: `[${sourceText}] ${matcherLabel}`,
    value: item.matcher,
    description: `${item.hookCount} ${plural(item.hookCount, "hook")}`
  };
}
```

**3. 空状态渲染**（第 66-86 行）：

```typescript
if (matchersForSelectedEvent.length === 0) {
  return (
    <Dialog title={`${selectedEvent} - Matchers`} subtitle={eventDescription} onCancel={onCancel}>
      <Box flexDirection="column" gap={1}>
        <Text dimColor={true}>No hooks configured for this event.</Text>
        <Text dimColor={true}>To add hooks, edit settings.json directly or ask Claude.</Text>
      </Box>
    </Dialog>
  );
}
```

**4. 正常列表渲染**（第 87-127 行）：

```typescript
return (
  <Dialog title={`${selectedEvent} - Matchers`} subtitle={eventDescription} onCancel={onCancel}>
    <Box flexDirection="column">
      <Select 
        options={matchersWithSources.map(_temp3)} 
        onChange={onSelect} 
        onCancel={onCancel} 
      />
    </Box>
  </Dialog>
);
```

---

## 关键代码路径与文件引用

### 文件依赖图

```
SelectMatcherMode.tsx
├── React (react/compiler-runtime)
├── src/entrypoints/agentSdkTypes.js
│   └── HookEvent (类型)
├── ../../ink.js
│   ├── Box (布局容器)
│   └── Text (文本渲染)
├── ../../utils/hooks/hooksSettings.js
│   ├── HookSource (类型)
│   ├── hookSourceInlineDisplayString (函数)
│   └── IndividualHookConfig (类型)
├── ../../utils/stringUtils.js
│   └── plural (复数格式化)
├── ../CustomSelect/select.js
│   └── Select (选择组件)
└── ../design-system/Dialog.js
    └── Dialog (对话框容器)
```

### 相关 Hook 事件类型

定义于 `src/entrypoints/sdk/coreTypes.ts`：

```typescript
export const HOOK_EVENTS = [
  'PreToolUse', 'PostToolUse', 'PostToolUseFailure', 'Notification',
  'UserPromptSubmit', 'SessionStart', 'SessionEnd', 'Stop', 'StopFailure',
  'SubagentStart', 'SubagentStop', 'PreCompact', 'PostCompact',
  'PermissionRequest', 'PermissionDenied', 'Setup', 'TeammateIdle',
  'TaskCreated', 'TaskCompleted', 'Elicitation', 'ElicitationResult',
  'ConfigChange', 'WorktreeCreate', 'WorktreeRemove',
  'InstructionsLoaded', 'CwdChanged', 'FileChanged',
] as const;
```

### HookSource 类型与显示

定义于 `src/utils/hooks/hooksSettings.ts`：

```typescript
export type HookSource =
  | 'userSettings'      // User settings (~/.claude/settings.json)
  | 'projectSettings'   // Project settings (.claude/settings.json)
  | 'localSettings'     // Local settings (.claude/settings.local.json)
  | 'pluginHook'        // Plugin hooks
  | 'sessionHook'       // Session hooks (in-memory, temporary)
  | 'builtinHook'       // Built-in hooks
  | 'policySettings';   // Policy settings

// 内联显示映射
export function hookSourceInlineDisplayString(source: HookSource): string {
  switch (source) {
    case 'userSettings': return 'User';
    case 'projectSettings': return 'Project';
    case 'localSettings': return 'Local';
    case 'pluginHook': return 'Plugin';
    case 'sessionHook': return 'Session';
    case 'builtinHook': return 'Built-in';
    default: return source;
  }
}
```

---

## 依赖与外部交互

### 父组件交互

由 `HooksConfigMenu.tsx` 调用（第 419-459 行）：

```typescript
case "select-matcher":
  return (
    <SelectMatcherMode
      selectedEvent={modeState.event}
      matchersForSelectedEvent={sortedMatchersForSelectedEvent}
      hooksByEventAndMatcher={hooksByEventAndMatcher}
      eventDescription={hookEventMetadata[modeState.event].description}
      onSelect={(matcher) => setModeState({
        mode: "select-hook",
        event: modeState.event,
        matcher
      })}
      onCancel={() => setModeState({ mode: "select-event" })}
    />
  );
```

### 数据流

```
AppState (全局状态)
    ↓
groupHooksByEventAndMatcher() → Record<HookEvent, Record<string, IndividualHookConfig[]>>
    ↓
HooksConfigMenu (提取当前事件的匹配器列表)
    ↓
SelectMatcherMode (渲染匹配器选择界面)
    ↓
Select (底层选择组件)
```

### 使用的工具函数

| 函数 | 来源 | 用途 |
|------|------|------|
| `plural()` | `stringUtils.ts` | 单复数转换（1 hook / 2 hooks） |
| `hookSourceInlineDisplayString()` | `hooksSettings.ts` | 来源标识显示 |

---

## 风险、边界与改进建议

### 潜在风险

1. **编译后代码可读性差**
   - 文件经过 React Compiler 编译，包含大量 `_c(25)`、`$[0]` 等缓存数组操作
   - 原始 TypeScript 源码在 sourcemap 中，但调试时仍需注意

2. **数据来源复杂性**
   - `hooksByEventAndMatcher` 是一个深层嵌套的数据结构
   - 数据来自多个来源：settings 文件、session hooks、plugin hooks、builtin hooks
   - 任何一个来源的数据异常都可能影响展示

3. **匹配器优先级排序依赖**
   - 匹配器列表的排序由 `sortMatchersByPriority()` 在父组件中完成
   - 排序逻辑基于 `SOURCES` 数组顺序，需要确保与显示一致

### 边界情况

| 场景 | 处理方式 |
|------|----------|
| 无匹配器 | 显示空状态提示，引导用户编辑 settings.json |
| 空匹配器字符串 (`""`) | 显示为 `"(all)"` |
| 多个来源 | 显示所有来源，如 `[User, Project]` |
| 大量匹配器 | 依赖 `Select` 组件的虚拟滚动/分页 |
| 事件描述过长 | `Dialog` 组件处理副标题截断 |

### 改进建议

1. **添加搜索/过滤功能**
   - 当匹配器数量较多时，支持按名称搜索
   - 可参考 `Select` 组件的 `highlightText` 属性

2. **增强来源显示**
   - 当前仅显示简短来源标识
   - 可考虑添加悬停提示显示完整路径（如 `~/.claude/settings.json`）

3. **支持批量操作**
   - 虽然当前是只读视图，但未来可考虑添加批量启用/禁用功能

4. **类型安全增强**
   - `matchersForSelectedEvent` 中的匹配器值在 `onSelect` 中传递
   - 确保类型约束贯穿整个调用链

5. **性能优化**
   - `matchersWithSources` 的计算在每次渲染时执行
   - 虽然 React Compiler 会优化，但大数据量时仍需注意

### 相关测试建议

- 测试空匹配器列表的渲染
- 测试多来源匹配器的显示格式
- 测试 `onSelect` 和 `onCancel` 回调的正确触发
- 测试不同 HookEvent 类型的标题显示
