# SelectHookMode.tsx 研究文档

## 场景与职责

**SelectHookMode** 是 Hooks 配置菜单的第三级视图，用于展示特定事件和匹配器组合下的所有 Hook 配置。用户在选择了事件类型和匹配器后，进入此界面查看具体的 Hook 列表。

### 核心职责
1. **Hook 列表展示**：显示特定事件+匹配器下的所有 Hook 配置
2. **Hook 类型标识**：通过标签显示每个 Hook 的类型（command、prompt、agent、http）
3. **来源标识**：显示 Hook 的来源（用户设置、项目设置、插件等）
4. **空状态处理**：当没有配置 Hook 时，显示引导信息
5. **详情导航**：用户选择 Hook 后，导航到详情视图

### 设计决策
- **只读设计**：此视图不再提供"添加新 Hook"功能，仅用于浏览
- **类型标签**：使用 `[type]` 格式在标签中显示 Hook 类型，便于快速识别
- **来源透明**：在描述中显示 Hook 来源，帮助用户理解配置层级

---

## 功能点目的

### 1. 标题动态生成

根据事件是否支持匹配器，生成不同的标题：
```typescript
const title = hookEventMetadata.matcherMetadata !== undefined 
  ? `${selectedEvent} - Matcher: ${selectedMatcher || "(all)"}` 
  : selectedEvent
```

- 支持匹配器的事件：显示 "EventName - Matcher: value"
- 不支持匹配器的事件：仅显示 "EventName"

### 2. Hook 列表渲染

将 Hook 配置转换为 Select 组件的选项格式：
```typescript
hooksForSelectedMatcher.map((hook, index) => ({
  label: `[${hook.config.type}] ${getHookDisplayText(hook.config)}`,
  value: index.toString(),
  description: hook.source === 'pluginHook' && hook.pluginName 
    ? `${hookSourceHeaderDisplayString(hook.source)} (${hook.pluginName})` 
    : hookSourceHeaderDisplayString(hook.source)
}))
```

每个选项显示：
- **标签**：`[类型] 内容摘要`（如 `[command] npm test`）
- **值**：数组索引（用于回查 Hook 对象）
- **描述**：来源信息（如 "Project Settings" 或 "Plugin Hooks (plugin-name)"）

### 3. 空状态处理

当没有配置 Hook 时，显示友好的引导信息：
```
No hooks configured for this event.
To add hooks, edit settings.json directly or ask Claude.
```

### 4. 选择处理

通过索引回查原始 Hook 对象：
```typescript
const handleSelect = (value: string) => {
  const index = parseInt(value, 10)
  const hook = hooksForSelectedMatcher[index]
  if (hook) {
    onSelect(hook)
  }
}
```

---

## 具体技术实现

### 组件 Props 接口

```typescript
type Props = {
  selectedEvent: HookEvent;                    // 当前选择的事件类型
  selectedMatcher: string | null;              // 当前选择的匹配器值
  hooksForSelectedMatcher: IndividualHookConfig[];  // Hook 配置数组
  hookEventMetadata: HookEventMetadata;        // 事件元数据
  onSelect: (hook: IndividualHookConfig) => void;   // 选择回调
  onCancel: () => void;                        // 取消回调
}
```

### 关键数据结构

#### IndividualHookConfig
```typescript
interface IndividualHookConfig {
  event: HookEvent;           // 事件类型
  config: HookCommand;        // Hook 配置（类型特定）
  matcher?: string;           // 匹配器值（可选）
  source: HookSource;         // 来源（userSettings、pluginHook 等）
  pluginName?: string;        // 插件名称（仅 pluginHook）
}
```

#### HookCommand（config 字段）
```typescript
type HookCommand = 
  | { type: 'command'; command: string; shell?: string; if?: string; timeout?: number }
  | { type: 'prompt'; prompt: string; if?: string; timeout?: number }
  | { type: 'agent'; prompt: string; if?: string; timeout?: number }
  | { type: 'http'; url: string; if?: string; timeout?: number }
```

### 关键流程

#### 1. 标题生成流程
```
检查 hookEventMetadata.matcherMetadata
├── 存在 → 标题 = `${selectedEvent} - Matcher: ${selectedMatcher || "(all)"}`
└── 不存在 → 标题 = selectedEvent
```

#### 2. 选项生成流程
```
遍历 hooksForSelectedMatcher
├── 对每个 hook：
│   ├── label = `[${hook.config.type}] ${getHookDisplayText(hook.config)}`
│   ├── value = 索引（字符串）
│   └── description = 格式化来源信息
└── 返回选项数组
```

#### 3. 选择处理流程
```
接收 value（索引字符串）
├── parseInt 转换为数字
├── 从 hooksForSelectedMatcher 获取对应 hook
└── 调用 onSelect(hook)
```

### React Compiler 优化

代码经过 React Compiler 编译，使用 `_c(19)` 创建 19 个缓存槽位：
- `$[0-4]`: 空状态渲染缓存
- `$[5-6]`: 选项数组生成
- `$[7-9]`: onSelect 包装函数
- `$[10-13]`: Select 组件渲染
- `$[14-18]`: Dialog 组件渲染

---

## 关键代码路径与文件引用

### 当前文件
- `/home/sansha/Github/claude-code-instructkr/src/components/hooks/SelectHookMode.tsx` (112 lines)

### 直接依赖

#### 基础组件
| 文件 | 用途 |
|------|------|
| `../CustomSelect/select.js` | 选择组件，提供选项列表渲染和交互 |
| `../design-system/Dialog.js` | 对话框容器组件 |
| `../../ink.js` | Ink 渲染库（Box, Text） |

#### 工具函数
| 文件 | 用途 |
|------|------|
| `../../utils/hooks/hooksSettings.js` | `getHookDisplayText`、`hookSourceHeaderDisplayString`、`IndividualHookConfig` 类型 |

#### 类型定义
| 文件 | 用途 |
|------|------|
| `src/entrypoints/agentSdkTypes.js` | `HookEvent` 类型 |
| `src/utils/hooks/hooksConfigManager.js` | `HookEventMetadata` 类型 |

### 调用方（上游依赖）

**HooksConfigMenu.tsx** 在 `select-hook` 模式下渲染此组件：
```typescript
case 'select-hook':
  return (
    <SelectHookMode
      selectedEvent={modeState.event}
      selectedMatcher={modeState.matcher}
      hooksForSelectedMatcher={hooksForSelectedMatcher}
      hookEventMetadata={hookEventMetadata[modeState.event]}
      onSelect={handleSelectHook}
      onCancel={handleBackToMatcher}
    />
  )
```

### 被调用方（下游依赖）

**ViewHookMode.tsx** 作为此组件选择后的下一个视图：
- 当用户选择某个 Hook 后，`onSelect` 回调会切换模式到 `view-hook`
- ViewHookMode 显示所选 Hook 的详细信息

---

## 依赖与外部交互

### 与 HooksConfigMenu 的交互

接收来自父组件的数据：
- `selectedEvent`: 当前选择的事件类型
- `selectedMatcher`: 当前选择的匹配器值（可能为 null 或空字符串）
- `hooksForSelectedMatcher`: 通过 `getHooksForMatcher()` 计算得到的 Hook 数组
- `hookEventMetadata`: 当前事件的元数据

回调函数：
- `onSelect`: 用户选择 Hook 后，父组件切换到 view-hook 模式
- `onCancel`: 用户取消后，父组件返回 select-matcher 或 select-event 模式

### 与 hooksSettings.js 的交互

使用以下工具函数：

#### getHookDisplayText
```typescript
function getHookDisplayText(hook: HookCommand): string {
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

#### hookSourceHeaderDisplayString
```typescript
function hookSourceHeaderDisplayString(source: HookSource): string {
  switch (source) {
    case 'userSettings': return 'User Settings'
    case 'projectSettings': return 'Project Settings'
    case 'localSettings': return 'Local Settings'
    case 'pluginHook': return 'Plugin Hooks'
    case 'sessionHook': return 'Session Hooks'
    case 'builtinHook': return 'Built-in Hooks'
  }
}
```

### 与 Dialog 组件的交互

```typescript
<Dialog 
  title={title} 
  subtitle={hookEventMetadata.description} 
  onCancel={onCancel}
>
  {/* Select 组件 */}
</Dialog>
```

---

## 风险、边界与改进建议

### 已知风险

#### 1. 索引作为值的风险
```typescript
value: index.toString()
// ...
const index_0 = parseInt(value, 10)
const hook_0 = hooksForSelectedMatcher[index_0]
```

**风险**：
- 如果 `hooksForSelectedMatcher` 在渲染间变化，索引可能指向错误的 Hook
- 如果数组顺序变化，相同的索引可能对应不同的 Hook

**缓解**：当前实现中 `hooksForSelectedMatcher` 作为 prop 传入，在父组件中通过 `useMemo` 缓存，相对稳定。

#### 2. 空字符串匹配器显示
```typescript
const title = hookEventMetadata.matcherMetadata !== undefined 
  ? `${selectedEvent} - Matcher: ${selectedMatcher || "(all)"}` 
  : selectedEvent
```

**风险**：`selectedMatcher` 可能是空字符串 `""`，此时显示为 "(all)"，但语义上可能有歧义。

**建议**：明确区分 `null`、`undefined` 和 `""` 的处理。

#### 3. 插件名称截断
```typescript
description: hook.source === 'pluginHook' && hook.pluginName 
  ? `${hookSourceHeaderDisplayString(hook.source)} (${hook.pluginName})` 
  : hookSourceHeaderDisplayString(hook.source)
```

**风险**：长插件名称可能导致描述显示不完整或被截断。

### 边界情况

#### 1. 大量 Hook
如果 `hooksForSelectedMatcher` 包含大量 Hook（如 >100）：
- Select 组件的默认 `visibleOptionCount` 可能不足以显示所有选项
- 用户需要滚动查看，但没有搜索功能

#### 2. 长命令/提示文本
`getHookDisplayText` 返回的文本可能很长：
- 例如：一个多行的 shell 命令或长提示文本
- 可能导致选项标签过长，影响可读性

#### 3. 混合来源
同一个匹配器下可能有来自不同来源的 Hook：
- 用户设置和项目设置可能配置了相同的 Hook
- 当前实现会全部显示，但可能产生混淆

### 改进建议

#### 1. 添加唯一标识符
使用 Hook 的哈希或唯一 ID 替代索引作为值：
```typescript
// 在 hooksSettings.js 中添加
function getHookId(hook: IndividualHookConfig): string {
  return `${hook.source}-${hook.event}-${hook.matcher}-${getHookDisplayText(hook.config)}`
}

// 在组件中使用
value: getHookId(hook)
```

#### 2. 文本截断处理
对长文本进行智能截断：
```typescript
function truncateText(text: string, maxLength: number): string {
  if (text.length <= maxLength) return text
  return text.slice(0, maxLength - 3) + '...'
}

label: `[${hook.config.type}] ${truncateText(getHookDisplayText(hook.config), 50)}`
```

#### 3. 按来源分组
将相同来源的 Hook 分组显示：
```typescript
const groupedHooks = groupBy(hooksForSelectedMatcher, 'source')
// 在 UI 中显示分组标题
```

#### 4. 搜索/过滤功能
当 Hook 数量超过阈值时，启用搜索：
```typescript
const [searchTerm, setSearchTerm] = useState('')
const filteredHooks = hooksForSelectedMatcher.filter(hook =>
  getHookDisplayText(hook.config).toLowerCase().includes(searchTerm.toLowerCase())
)
```

#### 5. 显示更多元数据
在选项描述中显示更多有用信息：
```typescript
description: `${source} ${hook.config.timeout ? `· timeout: ${hook.config.timeout}s` : ''}`
```

#### 6. 执行顺序指示
如果多个 Hook 有执行顺序，显示序号：
```typescript
label: `${index + 1}. [${hook.config.type}] ${getHookDisplayText(hook.config)}`
```

#### 7. 测试建议
需要覆盖的测试场景：
- 正常 Hook 列表渲染
- 空状态显示
- 不同类型 Hook 的正确标识
- 插件 Hook 的来源显示
- 长文本截断
- 键盘导航
- 选择回调的正确性
