# SelectEventMode.tsx 研究文档

## 场景与职责

**SelectEventMode** 是 Hooks 配置菜单的**入口界面**，作为 `/hooks` 命令的第一个视图呈现给用户。它展示所有可用的 Hook 事件类型，并允许用户选择特定事件来浏览其配置的 Hook。

### 核心职责
1. **Hook 事件展示**：显示所有支持的 Hook 事件类型列表
2. **统计信息展示**：显示每个事件类型下配置的 Hook 数量
3. **策略限制提示**：当 `allowManagedHooksOnly` 策略生效时显示警告
4. **只读提示**：明确告知用户此菜单为只读，引导其通过 settings.json 或 Claude 修改 Hook
5. **事件选择**：处理用户选择事件后的导航逻辑

### 设计决策
- **只读设计**：明确告知用户无法在此界面添加或修改 Hook
- **计数显示**：在每个事件名称旁显示配置的 Hook 数量，帮助用户快速定位有配置的事件
- **策略透明**：当策略限制生效时，清晰展示限制内容和影响范围

---

## 功能点目的

### 1. 事件列表展示

展示所有可用的 Hook 事件类型，包括：
- PreToolUse、PostToolUse、PostToolUseFailure
- PermissionDenied、PermissionRequest
- Notification
- UserPromptSubmit
- SessionStart、SessionEnd
- Stop、StopFailure
- SubagentStart、SubagentStop
- PreCompact、PostCompact
- Setup
- TeammateIdle
- TaskCreated、TaskCompleted
- Elicitation、ElicitationResult
- ConfigChange
- WorktreeCreate、WorktreeRemove
- InstructionsLoaded
- CwdChanged、FileChanged

### 2. Hook 计数显示

每个事件显示其下配置的 Hook 数量：
```typescript
const count = hooksByEvent[name as HookEvent] || 0
return {
  label: count > 0 
    ? <Text>{name} <Text color="suggestion">({count})</Text></Text> 
    : name,
  value: name,
  description: metadata.summary
}
```

有 Hook 配置的事件以高亮颜色显示计数，便于用户识别。

### 3. 策略限制警告

当 `restrictedByPolicy` 为 true 时，显示警告信息：
```
⚠ Hooks Restricted by Policy
Only hooks from managed settings can run. User-defined hooks from 
~/.claude/settings.json, .claude/settings.json, and .claude/settings.local.json 
are blocked.
```

### 4. 只读提示

使用 `figures.info` 图标和链接引导用户：
```
ℹ This menu is read-only. To add or modify hooks, edit settings.json 
directly or ask Claude. Learn more
```

---

## 具体技术实现

### 组件 Props 接口

```typescript
type Props = {
  hookEventMetadata: Record<HookEvent, HookEventMetadata>;
  hooksByEvent: Partial<Record<HookEvent, number>>;
  totalHooksCount: number;
  restrictedByPolicy: boolean;
  onSelectEvent: (event: HookEvent) => void;
  onCancel: () => void;
}
```

### 关键数据结构

#### HookEventMetadata
```typescript
type HookEventMetadata = {
  summary: string;        // 简短摘要（显示为选项描述）
  description: string;    // 详细描述（在后续界面显示）
  matcherMetadata?: {     // 可选的匹配器元数据
    fieldToMatch: string;
    values: string[];
  }
}
```

#### 选项数据结构
```typescript
Array<{
  label: ReactNode;      // 事件名称（可能包含计数）
  value: string;         // 事件类型值
  description: string;   // 事件摘要
}>
```

### 关键流程

#### 1. 副标题生成
```typescript
const subtitle = `${totalHooksCount} ${plural(totalHooksCount, "hook")} configured`
// 示例："5 hooks configured" 或 "1 hook configured"
```

#### 2. 选项生成流程
```
1. 获取 hookEventMetadata 的所有条目
2. 对每个事件：
   a. 从 hooksByEvent 获取计数
   b. 构建 label（带计数或纯名称）
   c. 提取 description（metadata.summary）
3. 返回选项数组给 Select 组件
```

#### 3. 选择处理
```typescript
const handleSelect = (value: string) => {
  onSelectEvent(value as HookEvent)
}
```

### React Compiler 优化

代码经过 React Compiler 编译，使用 `_c(23)` 创建 23 个缓存槽位：
- `$[0-1]`: subtitle 复数形式计算
- `$[2-3]`: restrictedByPolicy 警告渲染
- `$[4]`: 只读提示（静态缓存）
- `$[5-6]`: onSelectEvent 包装函数
- `$[7-8]`: hookEventMetadata 条目
- `$[9-11]`: 选项数组生成
- `$[12-15]`: Select 组件渲染
- `$[16-18]`: 内容布局 Box
- `$[19-22]`: Dialog 组件渲染

---

## 关键代码路径与文件引用

### 当前文件
- `/home/sansha/Github/claude-code-instructkr/src/components/hooks/SelectEventMode.tsx` (127 lines)

### 直接依赖

#### 基础组件
| 文件 | 用途 |
|------|------|
| `../CustomSelect/select.js` | 选择组件，提供选项列表渲染和交互 |
| `../design-system/Dialog.js` | 对话框容器组件 |
| `../../ink.js` | Ink 渲染库（Box, Link, Text） |

#### 工具函数
| 文件 | 用途 |
|------|------|
| `../../utils/stringUtils.js` | plural 函数（单复数处理） |
| `figures` | 图标库（info 符号） |

#### 类型定义
| 文件 | 用途 |
|------|------|
| `src/entrypoints/agentSdkTypes.js` | HookEvent 类型 |
| `src/utils/hooks/hooksConfigManager.js` | HookEventMetadata 类型 |

### 调用方（上游依赖）

**HooksConfigMenu.tsx** 在 `select-event` 模式下渲染此组件：
```typescript
case 'select-event':
  return (
    <SelectEventMode
      hookEventMetadata={hookEventMetadata}
      hooksByEvent={hooksByEvent}
      totalHooksCount={totalHooksCount}
      restrictedByPolicy={restrictedByPolicy}
      onSelectEvent={handleSelectEvent}
      onCancel={handleExit}
    />
  )
```

---

## 依赖与外部交互

### 与 HooksConfigMenu 的交互

接收来自父组件的数据：
- `hookEventMetadata`: 所有事件的元数据定义
- `hooksByEvent`: 每个事件的 Hook 计数
- `totalHooksCount`: 总 Hook 数量（用于副标题）
- `restrictedByPolicy`: 策略限制标志

回调函数：
- `onSelectEvent`: 用户选择事件后，父组件切换到 select-matcher 或 select-hook 模式
- `onCancel`: 用户取消后，父组件关闭菜单

### 与 Select 组件的交互

传递选项格式：
```typescript
{
  label: ReactNode,  // 事件名称，可能包含带颜色的计数
  value: string,     // HookEvent 值
  description: string // 来自 metadata.summary
}
```

### 与 Dialog 组件的交互

```typescript
<Dialog 
  title="Hooks" 
  subtitle={subtitle} 
  onCancel={onCancel}
>
  {/* 内容 */}
</Dialog>
```

### 与 Link 组件的交互

文档链接指向外部文档：
```typescript
<Link url="https://code.claude.com/docs/en/hooks">
  Learn more
</Link>
```

---

## 风险、边界与改进建议

### 已知风险

#### 1. 硬编码文档链接
```typescript
<Link url="https://code.claude.com/docs/en/hooks">
```

**风险**：链接可能失效或需要更新，但代码中没有集中管理 URL 的地方。

**建议**：将文档 URL 提取到配置文件中。

#### 2. 类型断言
```typescript
onSelectEvent(value as HookEvent)
```

**风险**：如果 `hookEventMetadata` 包含无效的键，类型断言可能掩盖问题。

**建议**：添加运行时验证：
```typescript
import { isHookEvent } from '../../types/hooks.js'

const handleSelect = (value: string) => {
  if (isHookEvent(value)) {
    onSelectEvent(value)
  }
}
```

#### 3. 计数计算依赖
```typescript
const count = hooksByEvent[name as HookEvent] || 0
```

**风险**：如果 `hooksByEvent` 未正确计算，计数可能不准确。

### 边界情况

#### 1. 事件类型扩展
当新增 HookEvent 类型时：
- 需要更新 `hookEventMetadata`（在 hooksConfigManager.js 中）
- SelectEventMode 会自动显示新事件（通过 Object.entries）

#### 2. 零 Hook 场景
当 `totalHooksCount === 0` 时：
- 副标题显示 "0 hooks configured"
- 所有事件显示计数为 0
- 用户仍可浏览事件类型（了解可用事件）

#### 3. 超长事件列表
目前有 30+ 个 Hook 事件，如果继续增加：
- Select 组件的默认 `visibleOptionCount` 可能需要调整
- 考虑添加搜索或分类功能

### 改进建议

#### 1. 事件分类/分组
```typescript
const eventCategories = {
  'Tool Execution': ['PreToolUse', 'PostToolUse', 'PostToolUseFailure'],
  'Session Lifecycle': ['SessionStart', 'SessionEnd'],
  // ...
}
```

在 UI 中按类别分组显示事件，提高可浏览性。

#### 2. 搜索功能
当事件数量较多时，添加实时搜索：
```typescript
const [searchTerm, setSearchTerm] = useState('')
const filteredOptions = options.filter(opt => 
  opt.value.toLowerCase().includes(searchTerm.toLowerCase()) ||
  opt.description.toLowerCase().includes(searchTerm.toLowerCase())
)
```

#### 3. 最近使用
记录用户最近查看的事件，在顶部显示：
```typescript
const [recentEvents, setRecentEvents] = useLocalStorage<HookEvent[]>('recent-hook-events', [])
```

#### 4. 增强策略提示
当前策略提示仅显示文本，可以添加：
- 显示具体哪些设置文件被阻止
- 提供快速跳转到策略设置的链接

#### 5. Hook 配置预览
在选择事件前，显示该事件下 Hook 的简要预览：
```typescript
description: metadata.summary + (count > 0 ? ` (${count} hooks: ${hookTypes})` : '')
```

#### 6. 测试建议
需要覆盖的测试场景：
- 所有事件类型的正确显示
- 计数准确性验证
- 策略限制提示的显示/隐藏
- 键盘导航（方向键、Enter、Esc）
- 链接可点击性
- 长事件名称和描述的渲染
