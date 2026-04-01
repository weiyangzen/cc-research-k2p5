# ViewHookMode.tsx 深度研究文档

## 场景与职责

**ViewHookMode** 是 Claude Code CLI 的 `/hooks` 菜单系统中的**详情视图组件**，用于展示单个已配置 hook 的只读详情。

### 在 Hooks 菜单系统中的位置

```
HooksConfigMenu (主容器)
├── SelectEventMode (一级: 选择事件类型)
├── SelectMatcherMode (二级: 选择匹配器)
├── SelectHookMode (三级: 选择具体 hook)
└── ViewHookMode (四级: 查看 hook 详情) ← 本组件
```

### 核心职责

1. **展示 Hook 完整信息**：显示单个 hook 的所有配置字段
2. **支持多种 Hook 类型**：统一展示 command、prompt、agent、http 四种类型的 hook
3. **只读详情浏览**：替代了早期的删除确认界面，现在仅用于查看
4. **引导用户编辑**：明确告知用户需要通过 settings.json 或 Claude 来修改

### 重要设计决策

> **只读设计**：注释明确说明该视图的定位变化：
> "The /hooks menu is read-only; this view replaces the former delete-hook confirmation screen and directs users to settings.json or Claude for edits."
>
> 这是从可编辑 UI 向声明式配置的转变，降低了维护负担。

---

## 功能点目的

### 1. Hook 基本信息展示

显示 hook 的核心元数据：
- **Event**：触发该 hook 的事件类型（如 `PreToolUse`）
- **Matcher**：匹配器模式（如 `"Bash"` 或 `"(all)"`）- 仅在事件支持匹配器时显示
- **Type**：Hook 类型（command/prompt/agent/http）
- **Source**：Hook 来源（User/Project/Local/Plugin/Session/Built-in）
- **Plugin**：插件名称（仅 pluginHook 类型显示）

### 2. Hook 内容展示

根据 hook 类型显示主要内容：
- **command 类型**：显示执行的命令字符串
- **prompt/agent 类型**：显示提示词内容
- **http 类型**：显示请求的 URL

内容以带边框的文本框形式展示，便于阅读。

### 3. 附加信息展示

- **Status message**：如果配置了自定义状态消息，会单独显示
- **编辑引导**：底部始终显示编辑指引：
  > "To modify or remove this hook, edit settings.json directly or ask Claude to help."

---

## 具体技术实现

### 类型定义

```typescript
// Props 定义
interface Props {
  selectedHook: IndividualHookConfig;    // 选中的 hook 配置
  eventSupportsMatcher: boolean;         // 事件是否支持匹配器
  onCancel: () => void;                  // 返回回调
}

// IndividualHookConfig 结构（来自 hooksSettings.ts）
interface IndividualHookConfig {
  event: HookEvent;                      // 事件类型
  config: HookCommand;                   // 具体配置
  matcher?: string;                      // 可选的匹配器
  source: HookSource;                    // 来源
  pluginName?: string;                   // 插件名（可选）
}

// HookCommand 联合类型
interface HookCommand {
  type: 'command' | 'prompt' | 'agent' | 'http';
  // command: { command: string, shell?: string, if?: string, statusMessage?: string }
  // prompt: { prompt: string, if?: string, statusMessage?: string }
  // agent: { prompt: string, if?: string, statusMessage?: string }
  // http: { url: string, if?: string, statusMessage?: string }
}
```

### 核心实现逻辑

**1. 条件渲染 Matcher 字段**（第 33-40 行）：

```typescript
// 仅在事件支持匹配器时显示 matcher 字段
const matcherElement = eventSupportsMatcher && (
  <Text>
    Matcher: <Text bold={true}>{selectedHook.matcher || "(all)"}</Text>
  </Text>
);
```

**2. 内容字段标签映射**（`getContentFieldLabel` 函数）：

```typescript
function getContentFieldLabel(config: IndividualHookConfig['config']): string {
  switch (config.type) {
    case 'command': return 'Command';
    case 'prompt': return 'Prompt';
    case 'agent': return 'Prompt';  // agent 类型也显示为 Prompt
    case 'http': return 'URL';
  }
}
```

**3. 内容字段值提取**（`getContentFieldValue` 函数）：

```typescript
function getContentFieldValue(config: IndividualHookConfig['config']): string {
  switch (config.type) {
    case 'command': return config.command;
    case 'prompt': return config.prompt;
    case 'agent': return config.prompt;  // agent 使用 prompt 字段
    case 'http': return config.url;
  }
}
```

**4. 状态消息条件渲染**（第 127-133 行）：

```typescript
// 仅在存在 statusMessage 时显示
const statusMessageElement = 
  "statusMessage" in selectedHook.config && 
  selectedHook.config.statusMessage && (
    <Text>
      Status message:{" "}
      <Text dimColor={true}>{selectedHook.config.statusMessage}</Text>
    </Text>
  );
```

### 渲染结构

```jsx
<Dialog title="Hook details" onCancel={onCancel}>
  <Box flexDirection="column" gap={1}>
    {/* 基本信息区 */}
    <Box flexDirection="column">
      <Text>Event: <Text bold>{event}</Text></Text>
      {eventSupportsMatcher && <Text>Matcher: <Text bold>{matcher}</Text></Text>}
      <Text>Type: <Text bold>{type}</Text></Text>
      <Text>Source: <Text dimColor>{source}</Text></Text>
      {pluginName && <Text>Plugin: <Text dimColor>{pluginName}</Text></Text>}
    </Box>
    
    {/* 内容展示区 */}
    <Box flexDirection="column">
      <Text dimColor>{contentLabel}:</Text>
      <Box borderStyle="round" borderDimColor={true} paddingLeft={1} paddingRight={1}>
        <Text>{contentValue}</Text>
      </Box>
    </Box>
    
    {/* 状态消息（可选） */}
    {statusMessageElement}
    
    {/* 编辑引导 */}
    <Text dimColor={true}>
      To modify or remove this hook, edit settings.json directly or ask Claude to help.
    </Text>
  </Box>
</Dialog>
```

---

## 关键代码路径与文件引用

### 文件依赖图

```
ViewHookMode.tsx
├── React (react/compiler-runtime)
├── ../../ink.js
│   ├── Box (布局容器)
│   └── Text (文本渲染)
├── ../../utils/hooks/hooksSettings.js
│   ├── hookSourceDescriptionDisplayString (函数)
│   └── IndividualHookConfig (类型)
└── ../design-system/Dialog.js
    └── Dialog (对话框容器)
```

### HookSource 描述显示

定义于 `src/utils/hooks/hooksSettings.ts`（第 170-189 行）：

```typescript
export function hookSourceDescriptionDisplayString(source: HookSource): string {
  switch (source) {
    case 'userSettings':
      return 'User settings (~/.claude/settings.json)';
    case 'projectSettings':
      return 'Project settings (.claude/settings.json)';
    case 'localSettings':
      return 'Local settings (.claude/settings.local.json)';
    case 'pluginHook':
      return 'Plugin hooks (~/.claude/plugins/*/hooks/hooks.json)';
    case 'sessionHook':
      return 'Session hooks (in-memory, temporary)';
    case 'builtinHook':
      return 'Built-in hooks (registered internally by Claude Code)';
    default:
      return source as string;
  }
}
```

### 父组件调用

由 `HooksConfigMenu.tsx` 调用（第 513-555 行）：

```typescript
case "view-hook":
  return (
    <ViewHookMode
      selectedHook={modeState.hook}
      eventSupportsMatcher={
        getMatcherMetadata(modeState.event, combinedToolNames) !== undefined
      }
      onCancel={() => setModeState({
        mode: "select-hook",
        event: modeState.event,
        matcher: modeState.hook.matcher || ""
      })}
    />
  );
```

### 事件匹配器支持检测

定义于 `src/utils/hooks/hooksConfigManager.ts`（第 394-400 行）：

```typescript
export function getMatcherMetadata(
  event: HookEvent,
  toolNames: string[]
): MatcherMetadata | undefined {
  return getHookEventMetadata(toolNames)[event].matcherMetadata;
}
```

支持匹配器的事件在 `getHookEventMetadata` 中定义了 `matcherMetadata` 字段。

---

## 依赖与外部交互

### 数据流

```
settings.json / Session / Plugin
    ↓
getAllHooks() / getRegisteredHooks()
    ↓
groupHooksByEventAndMatcher()
    ↓
HooksConfigMenu (状态管理)
    ↓
SelectHookMode (选择具体 hook)
    ↓
ViewHookMode (展示详情)
```

### 使用的工具函数

| 函数 | 来源 | 用途 |
|------|------|------|
| `hookSourceDescriptionDisplayString()` | `hooksSettings.ts` | 将来源标识转换为可读描述 |

### React Compiler 优化

文件经过 React Compiler 编译，包含：
- `_c(40)`：缓存槽位数组，大小为 40
- `$[0]` - `$[39]`：各个缓存槽位
- 条件判断如 `if ($[0] !== selectedHook.event)` 用于检测依赖变化

这种编译后的代码模式确保了：
1. 只有变化的部分会重新渲染
2. React 元素被记忆化避免不必要的重渲染

---

## 风险、边界与改进建议

### 潜在风险

1. **Hook 类型扩展**
   - 当前支持 4 种 hook 类型（command/prompt/agent/http）
   - 新增类型时需要同步更新 `getContentFieldLabel` 和 `getContentFieldValue`
   - 建议：添加类型检查确保 exhaustiveness

2. **长内容显示**
   - command/prompt/url 可能非常长
   - 当前使用带边框的 Box 展示，但可能超出屏幕
   - 建议：添加滚动或折叠功能

3. **敏感信息泄露**
   - hook 内容可能包含敏感信息（API keys、密码等）
   - 当前直接明文展示
   - 建议：考虑添加敏感信息检测和脱敏

### 边界情况

| 场景 | 处理方式 |
|------|----------|
| 空 matcher | 显示为 `"(all)"` |
| 空 pluginName | 不显示 Plugin 字段 |
| 空 statusMessage | 不显示状态消息行 |
| 不支持匹配器的事件 | 不显示 Matcher 字段 |
| 超长的 command/prompt/url | 依赖 Text 组件的 wrap 处理 |
| 特殊字符 | 通过 Text 组件转义处理 |

### 改进建议

1. **添加复制功能**
   - 允许用户一键复制 command/prompt/url
   - 便于在 settings.json 中编辑时参考

2. **添加编辑快捷方式**
   - 虽然当前是只读视图，但可以添加 "在编辑器中打开 settings.json" 的快捷方式
   - 使用 `onOpenEditor` 回调（Select 组件已支持）

3. **敏感信息检测**
   - 检测内容中是否包含 API key、密码模式
   - 默认脱敏显示，提供 "显示" 按钮

4. **格式化长内容**
   - 对于多行 command 或 prompt，提供语法高亮
   - 对于 JSON 内容，提供格式化显示

5. **添加 Hook 执行历史**
   - 如果该 hook 在当前会话中执行过，显示上次执行结果
   - 需要与 hook 执行系统集成

6. **类型安全增强**
   ```typescript
   // 建议使用 exhaustiveness check
   function getContentFieldLabel(config: HookCommand): string {
     switch (config.type) {
       case 'command': return 'Command';
       case 'prompt': return 'Prompt';
       case 'agent': return 'Prompt';
       case 'http': return 'URL';
       default: 
         const _exhaustive: never = config;
         return _exhaustive;
     }
   }
   ```

### 相关测试建议

- 测试四种 hook 类型的正确渲染
- 测试 `eventSupportsMatcher` true/false 的不同表现
- 测试 pluginHook 的 Plugin 字段显示
- 测试 statusMessage 存在/不存在的情况
- 测试超长内容的显示处理
- 测试 `onCancel` 回调的正确触发
