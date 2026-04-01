# PromptDialog.tsx 研究文档

## 场景与职责

**PromptDialog** 是 Hook 系统中用于显示**提示请求对话框**的专用组件。当 Hook 执行过程中需要用户交互选择时（如 prompt 类型的 Hook 或需要用户决策的场景），此组件提供一个标准化的选择界面。

### 核心职责
1. **提示请求渲染**：将 `PromptRequest` 数据渲染为可交互的选择对话框
2. **选项展示**：显示带有标签、值和描述的选择选项
3. **用户响应处理**：捕获用户选择并通过回调函数返回结果
4. **中断处理**：支持用户通过快捷键中断/取消提示

### 使用场景
- Hook 执行过程中需要用户确认或选择
- 权限请求需要用户决策（与 PermissionDialog 配合使用）
- 任何需要展示选项列表并获取用户选择的场景

---

## 功能点目的

### 1. 提示请求协议支持

组件基于 `PromptRequest` 类型工作：
```typescript
type PromptRequest = {
  prompt: string;      // 请求 ID
  message: string;     // 显示给用户的消息
  options: Array<{
    key: string;       // 选项值
    label: string;     // 显示标签
    description?: string;  // 可选描述
  }>;
}
```

这是 Hook 系统中**提示请求协议**的一部分，允许 Hook 在执行过程中向用户展示选择界面。

### 2. 工具输入摘要展示

组件支持显示 `toolInputSummary`，在标题右侧展示工具调用的摘要信息：
```typescript
titleRight={toolInputSummary ? <Text dimColor>{toolInputSummary}</Text> : undefined}
```

这帮助用户理解当前提示的上下文（例如：正在处理哪个工具调用）。

### 3. 中断处理

注册 `app:interrupt` 快捷键处理：
```typescript
useKeybinding('app:interrupt', onAbort, { isActive: true })
```

允许用户通过配置的中断快捷键（通常是 Ctrl+C）取消提示。

---

## 具体技术实现

### 组件 Props 接口

```typescript
type Props = {
  title: string;                    // 对话框标题
  toolInputSummary?: string | null; // 工具输入摘要（显示在标题右侧）
  request: PromptRequest;           // 提示请求数据
  onRespond: (key: string) => void; // 用户选择回调
  onAbort: () => void;              // 中断/取消回调
}
```

### 关键流程

#### 1. 选项数据转换
```typescript
const options = request.options.map(opt => ({
  label: opt.label,
  value: opt.key,        // 注意：key → value 的映射
  description: opt.description,
}))
```

将 `PromptRequest` 的选项格式转换为 `Select` 组件期望的格式。

#### 2. 选择处理
```typescript
const handleSelect = (value: string) => {
  onRespond(value)  // 直接传递选项的 key 值
}
```

用户选择后，直接调用 `onRespond` 并传递选项的 key。

#### 3. 渲染结构
```
PermissionDialog (容器)
├── title (标题)
├── subtitle (request.message)
├── titleRight (toolInputSummary)
└── Box (内容区域)
    └── Select (选择组件)
        └── options[]
```

### React Compiler 优化

代码经过 React Compiler 编译，使用 `_c(15)` 创建 15 个缓存槽位：
- `$[0]`: `isActive` 配置对象
- `$[1-2]`: options 转换结果
- `$[3-4]`: toolInputSummary 条件渲染
- `$[5-6]`: onRespond 包装函数
- `$[7-9]`: Select 组件渲染
- `$[10-14]`: PermissionDialog 组件渲染

---

## 关键代码路径与文件引用

### 当前文件
- `/home/sansha/Github/claude-code-instructkr/src/components/hooks/PromptDialog.tsx` (90 lines)

### 直接依赖

#### 父级/容器组件
| 文件 | 用途 |
|------|------|
| `../permissions/PermissionDialog.js` | 权限对话框容器，提供统一的对话框样式 |

#### 基础组件
| 文件 | 用途 |
|------|------|
| `../CustomSelect/select.js` | 选择组件，提供选项列表渲染和交互 |
| `../../ink.js` | Ink 渲染库（Box, Text） |

#### Hooks
| 文件 | 用途 |
|------|------|
| `../../keybindings/useKeybinding.js` | 键盘快捷键绑定 |

#### 类型定义
| 文件 | 用途 |
|------|------|
| `../../types/hooks.js` | PromptRequest 类型定义 |

### 调用方（上游依赖）

通过 Grep 搜索，PromptDialog 被以下文件引用：
- `/home/sansha/Github/claude-code-instructkr/src/components/permissions/PermissionDialog.tsx`（可能作为子组件使用）
- Hook 执行相关的组件

---

## 依赖与外部交互

### 与 PermissionDialog 的关系

PromptDialog 使用 PermissionDialog 作为容器组件：
```typescript
<PermissionDialog
  title={title}
  subtitle={request.message}
  titleRight={toolInputSummary ? <Text dimColor>{toolInputSummary}</Text> : undefined}
>
  <Box flexDirection="column" paddingY={1}>
    <Select options={options} onChange={handleSelect} />
  </Box>
</PermissionDialog>
```

PermissionDialog 提供：
- 统一的对话框样式（边框、颜色）
- 标题和副标题布局
- 可能的权限相关装饰

### 与 Select 组件的交互

Select 组件接收：
```typescript
{
  options: Array<{
    label: ReactNode | string;
    value: string;
    description?: string;
  }>;
  onChange: (value: string) => void;
  onCancel?: () => void;  // 通过 PermissionDialog 处理
}
```

### 键盘交互

| 快捷键 | 动作 |
|--------|------|
| 配置的中断键 (Ctrl+C) | 触发 onAbort |
| Enter | 确认选择 |
| Esc | 取消（通过 PermissionDialog） |
| 方向键 | 导航选项 |

---

## 风险、边界与改进建议

### 已知风险

#### 1. 无选项验证
```typescript
// 当前实现没有验证 options 数组是否为空
const options = request.options.map(_temp)
```

**风险**：如果 `request.options` 为空数组，Select 组件可能无法正常工作。

**建议**：添加空选项检查：
```typescript
if (!request.options?.length) {
  // 显示错误或无可用选项提示
}
```

#### 2. Key 冲突风险
```typescript
value: opt.key  // 假设所有 key 都是唯一的
```

**风险**：如果 Hook 配置中两个选项有相同的 key，可能导致选择错误。

#### 3. 类型转换假设
```typescript
onRespond(value)  // value 是 string，但可能期望特定格式
```

**风险**：调用方可能期望特定格式的响应，但组件不做任何验证。

### 边界情况

#### 1. 超长选项列表
如果 `request.options` 包含大量选项（如 >100），Select 组件的默认 `visibleOptionCount` 可能不足以显示所有选项。

#### 2. 超长消息或描述
`request.message` 或选项描述可能很长，需要确保 PermissionDialog 和 Select 组件能正确处理文本换行。

#### 3. 并发提示
如果多个 Hook 同时触发提示请求，组件实例可能被多次创建，需要确保状态隔离正确。

### 改进建议

#### 1. 添加选项验证
```typescript
export function PromptDialog({ title, toolInputSummary, request, onRespond, onAbort }: Props) {
  // 添加验证
  if (!request.options?.length) {
    return (
      <PermissionDialog title={title} subtitle="Error" onCancel={onAbort}>
        <Text color="error">No options provided for prompt</Text>
      </PermissionDialog>
    )
  }
  // ...
}
```

#### 2. 支持默认选中
```typescript
type Props = {
  // ...
  defaultOption?: string;  // 默认选中的 key
}

// 传递给 Select
<Select 
  options={options} 
  onChange={handleSelect}
  defaultValue={defaultOption}
/>
```

#### 3. 添加选项分组支持
对于大量选项，支持按类别分组：
```typescript
type PromptRequest = {
  // ...
  groups?: Array<{
    label: string;
    optionKeys: string[];
  }>;
}
```

#### 4. 搜索/过滤功能
当选项数量超过阈值时，自动启用搜索功能：
```typescript
const enableSearch = options.length > 10
<Select 
  options={options} 
  onChange={handleSelect}
  enableSearch={enableSearch}
/>
```

#### 5. 超时处理
添加可选的超时机制：
```typescript
type Props = {
  // ...
  timeout?: number;  // 毫秒
  onTimeout?: () => void;
}

useEffect(() => {
  if (!timeout) return
  const timer = setTimeout(onTimeout, timeout)
  return () => clearTimeout(timer)
}, [timeout, onTimeout])
```

#### 6. 测试建议
需要覆盖的测试场景：
- 正常选择流程
- 中断/取消操作
- 空选项列表处理
- 超长消息和描述渲染
- 键盘导航（方向键、Enter、Esc）
- 并发提示场景
