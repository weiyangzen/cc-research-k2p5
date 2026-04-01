# HelpV2 组件研究文档

## 1. 场景与职责

HelpV2 是 Claude Code CLI 的**帮助系统 UI 组件**，负责渲染 `/help` 命令的交互式界面。它是用户了解可用命令、快捷键和系统功能的主要入口。

### 核心职责
- **命令浏览**：以分类标签页形式展示系统内置命令、自定义命令（Custom Commands）
- **快捷键展示**：集成 `PromptInputHelpMenu` 显示所有可用的键盘快捷键
- **交互式导航**：支持键盘导航、标签切换、命令选择
- **帮助文档入口**：提供指向在线文档的链接

### 使用场景
- 用户输入 `/help` 或 `?` 触发帮助界面
- 显示在终端底部的模态对话框中（通过 `FullscreenLayout` 的 modal slot）
- 支持在普通模式和远程模式（--remote）下使用

---

## 2. 功能点目的

### 2.1 三标签页结构
| 标签页 | 内容 | 组件 |
|--------|------|------|
| `general` | Claude Code 简介 + 快捷键列表 | `General.tsx` |
| `commands` | 内置命令列表（去重、排序后） | `Commands.tsx` |
| `custom` | 用户自定义命令/技能列表 | `Commands.tsx` |

### 2.2 命令分类逻辑
```typescript
// 命令分为三类
builtinCommands = commands.filter(cmd => builtinNames.has(cmd.name) && !cmd.isHidden)
customCommands  = commands.filter(cmd => !builtinNames.has(cmd.name) && !cmd.isHidden)
antOnlyCommands = [] // 当前为空数组，代码中硬编码为 false 条件
```

### 2.3 快捷键展示
通过 `PromptInputHelpMenu` 组件展示以下快捷键：
- 输入模式切换：`!` bash 模式、`/` 命令、`@` 文件路径、`&` 后台任务
- 功能快捷键：撤销、暂存、切换模型、快速模式、外部编辑器等
- 导航快捷键：切换任务、切换输出详细程度等

### 2.4 退出机制
- **Esc 键**：通过 `help:dismiss` keybinding 关闭帮助
- **Ctrl+C/D**：通过 `useExitOnCtrlCDWithKeybindings` 支持双击退出
- **onCancel 回调**：传递给 `Commands` 组件用于取消选择

---

## 3. 具体技术实现

### 3.1 核心数据结构

#### Props 定义（HelpV2.tsx）
```typescript
type Props = {
  onClose: (result?: string, options?: { display?: CommandResultDisplay }) => void
  commands: Command[]
}
```

#### Command 类型（来自 commands.ts）
```typescript
type Command = CommandBase & (PromptCommand | LocalCommand | LocalJSXCommand)

type CommandBase = {
  name: string
  description: string
  isHidden?: boolean
  aliases?: string[]
  source: 'builtin' | 'plugin' | 'bundled' | 'mcp' | ...
  // ... 其他元数据
}
```

### 3.2 关键流程

#### 命令过滤与分类流程
```
commands (输入)
    │
    ├──► builtinNames = builtInCommandNames() 
    │    // 获取所有内置命令名称（含别名）
    │
    ├──► builtinCommands = filter(cmd => builtinNames.has(cmd.name) && !isHidden)
    │
    ├──► customCommands = filter(cmd => !builtinNames.has(cmd.name) && !isHidden)
    │
    └──► antOnlyCommands = [] // 硬编码为空
```

#### 渲染流程
```
HelpV2
    │
    ├──► Pane (color="professionalBlue")
    │    │
    │    ├──► Tabs (title="Claude Code v{VERSION}")
    │    │    │
    │    │    ├──► Tab "general" → General 组件
    │    │    │    └──► PromptInputHelpMenu (快捷键列表)
    │    │    │
    │    │    ├──► Tab "commands" → Commands 组件
    │    │    │    └──► Select (可滚动命令列表)
    │    │    │
    │    │    └──► Tab "custom" → Commands 组件
    │    │         └──► Select (自定义命令列表)
    │    │
    │    ├──► Link (在线文档链接)
    │    │
    │    └──► 取消提示 ({dismissShortcut} to cancel)
```

### 3.3 Commands.tsx 详细实现

#### 可见选项计算
```typescript
const maxWidth = Math.max(1, columns - 10)
const visibleCount = Math.max(1, Math.floor((maxHeight - 10) / 2))
```

#### 选项转换
```typescript
const options = commands
  .filter(cmd => { /* 去重逻辑 */ })
  .sort((a, b) => a.name.localeCompare(b.name))
  .map(cmd => ({
    label: `/${cmd.name}`,
    value: cmd.name,
    description: truncate(formatDescriptionWithSource(cmd), maxWidth, true)
  }))
```

#### Select 组件配置
- `disableSelection: true` - 仅浏览，不执行
- `hideIndexes: true` - 隐藏数字索引
- `layout: "compact-vertical"` - 紧凑垂直布局
- `onUpFromFirstItem: focusHeader` - 在首项按上键返回标签头

### 3.4 样式与主题

#### 颜色主题
- Pane 使用 `professionalBlue` 主题色
- 通过 `color="professionalBlue"` 传递给 Tabs 和 Divider

#### 尺寸适配
- 最大高度：`Math.floor(rows / 2)` - 占终端高度一半
- 模态框内检测：`useIsInsideModal()` 调整布局
- 宽度适配：通过 `useTerminalSize()` 获取终端尺寸

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件
| 文件 | 职责 |
|------|------|
| `src/components/HelpV2/HelpV2.tsx` | 主组件，标签页容器，命令分类逻辑 |
| `src/components/HelpV2/Commands.tsx` | 命令列表渲染，Select 组件封装 |
| `src/components/HelpV2/General.tsx` | General 标签页内容，快捷键展示 |
| `src/commands/help/help.tsx` | `/help` 命令入口，加载 HelpV2 |
| `src/commands/help/index.ts` | 命令定义（local-jsx 类型） |

### 4.2 依赖文件
| 文件 | 用途 |
|------|------|
| `src/commands.ts` | `Command` 类型定义，`builtInCommandNames()` 函数 |
| `src/components/design-system/Tabs.tsx` | Tabs/Tab 组件，标签导航逻辑 |
| `src/components/design-system/Pane.tsx` | Pane 容器组件 |
| `src/components/CustomSelect/select.tsx` | Select 组件，命令列表交互 |
| `src/components/PromptInput/PromptInputHelpMenu.tsx` | 快捷键展示组件 |
| `src/context/modalContext.tsx` | 模态框上下文检测 |
| `src/hooks/useTerminalSize.ts` | 终端尺寸获取 |
| `src/hooks/useExitOnCtrlCDWithKeybindings.ts` | Ctrl+C/D 退出处理 |
| `src/keybindings/useKeybinding.ts` | Keybinding 注册 |
| `src/keybindings/useShortcutDisplay.ts` | 快捷键显示文本获取 |
| `src/utils/format.ts` | `formatDescriptionWithSource()` |
| `src/utils/truncate.ts` | `truncate()` 文本截断 |

### 4.3 关键代码片段

#### HelpV2.tsx 命令分类（行 55-79）
```typescript
const builtinNames = builtInCommandNames()
builtinCommands = commands.filter(cmd => builtinNames.has(cmd.name) && !cmd.isHidden)
antOnlyCommands = [] // 硬编码为空
t3 = commands.filter(cmd_2 => !builtinNames.has(cmd_2.name) && !cmd_2.isHidden)
const customCommands = t3
```

#### Commands.tsx 选项生成（行 34-61）
```typescript
const seen = new Set()
const options = commands
  .filter(cmd => {
    if (seen.has(cmd.name)) return false
    seen.add(cmd.name)
    return true
  })
  .sort((a, b) => a.name.localeCompare(b.name))
  .map(cmd => ({
    label: `/${cmd.name}`,
    value: cmd.name,
    description: truncate(formatDescriptionWithSource(cmd), maxWidth, true)
  }))
```

#### 渲染引擎特殊处理（src/ink/render-node-to-output.ts）
HelpV2 在渲染引擎中有特殊注释提及（行 533-534）：
```typescript
// Yoga's pixel-grid rounding can give a box h=0 while still leaving a row
// for it (next sibling at y+1, not y). HelpV2's third shortcuts column hits this.
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

#### React/Ink 生态
- `react` - React 核心
- `src/ink.js` - Ink 终端 UI 库（Box, Text, Link 等组件）
- `react/compiler-runtime` - React Compiler 缓存优化

#### 内部模块
```
HelpV2
├── commands.ts (Command 类型, builtInCommandNames)
├── context/modalContext.tsx (useIsInsideModal)
├── hooks/useTerminalSize.ts
├── hooks/useExitOnCtrlCDWithKeybindings.ts
├── keybindings/useKeybinding.ts
├── keybindings/useShortcutDisplay.ts
├── components/design-system/Pane.tsx
├── components/design-system/Tabs.tsx
├── components/CustomSelect/select.tsx
└── components/PromptInput/PromptInputHelpMenu.tsx
```

### 5.2 调用关系

#### 被调用方
- **`/help` 命令** (`src/commands/help/help.tsx`): 唯一调用方
  ```typescript
  export const call: LocalJSXCommandCall = async (onDone, { options: { commands } }) => {
    return <HelpV2 commands={commands} onClose={onDone} />
  }
  ```

#### 调用方
- **命令注册** (`src/commands.ts`): `help` 命令在 `COMMANDS` 数组中注册
- **命令分发** (`src/utils/processUserInput/processSlashCommand.tsx`): 解析 `/help` 输入

### 5.3 数据流
```
用户输入 /help
    │
    ▼
processSlashCommand.tsx (解析命令)
    │
    ▼
commands/help/index.ts (命令定义)
    │
    ▼
commands/help/help.tsx (加载组件)
    │
    ▼
HelpV2.tsx (接收 commands 数组)
    │
    ├──► General.tsx (快捷键)
    ├──► Commands.tsx (内置命令)
    └──► Commands.tsx (自定义命令)
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险与边界

#### 硬编码的 antOnlyCommands
```typescript
// HelpV2.tsx 行 68
antOnlyCommands = t4 // t4 是硬编码的空数组 []

// 行 114 - 该条件永远为 false
if (false && antOnlyCommands.length > 0) {
  // 永远不会执行
}
```
**风险**：代码中存在死代码路径，可能是遗留的功能开关。

#### 命令去重逻辑
```typescript
const seen = new Set()
commands.filter(cmd => {
  if (seen.has(cmd.name)) return false
  seen.add(cmd.name)
  return true
})
```
**边界**：仅按 `name` 去重，不考虑 `aliases`。如果两个命令名称不同但别名相同，可能显示重复。

#### 渲染引擎特殊处理
`src/ink/render-node-to-output.ts` 中专门针对 HelpV2 的注释表明：
- HelpV2 的第三列快捷键布局触发了 Yoga 布局引擎的边界情况
- 需要 `siblingSharesY()` 函数特殊处理

#### 高度计算
```typescript
const maxHeight = Math.floor(rows / 2) // 占终端一半高度
const visibleCount = Math.max(1, Math.floor((maxHeight - 10) / 2))
```
**边界**：在非常小的终端（< 12 行）下，`visibleCount` 可能为 1，用户体验受限。

### 6.2 改进建议

#### 1. 清理死代码
移除 `antOnlyCommands` 相关代码，或将其转换为功能开关：
```typescript
// 建议：使用 feature flag
const showAntOnly = feature('ANT_ONLY_COMMANDS') && antOnlyCommands.length > 0
```

#### 2. 增强命令去重
考虑别名去重：
```typescript
const allIdentifiers = new Set([
  cmd.name,
  ...(cmd.aliases || [])
])
```

#### 3. 搜索功能
当前命令列表仅支持浏览，建议增加搜索/过滤功能：
```typescript
// 添加搜索输入框，实时过滤 commands
const [searchQuery, setSearchQuery] = useState('')
const filteredCommands = commands.filter(cmd => 
  cmd.name.includes(searchQuery) || 
  cmd.description.includes(searchQuery)
)
```

#### 4. 命令分组
内置命令数量较多时，可按功能分组（文件操作、Git 操作、系统设置等）。

#### 5. 可访问性改进
- 增加更多键盘导航提示
- 支持屏幕阅读器友好的标签

### 6.3 测试建议
- **单元测试**：命令分类逻辑（builtin/custom 分离）
- **集成测试**：标签切换、键盘导航
- **边界测试**：极小终端尺寸、空命令列表、大量命令（>100）

---

## 附录：文件结构

```
src/components/HelpV2/
├── HelpV2.tsx    # 主组件 (184 行)
├── Commands.tsx  # 命令列表组件 (82 行)
└── General.tsx   # General 标签页组件 (23 行)

src/commands/help/
├── index.ts      # 命令定义
└── help.tsx      # 命令实现（加载 HelpV2）
```

## 附录：相关配置

### Keybinding 配置
- `help:dismiss` - 关闭帮助（默认 Esc）
- `tabs:next` / `tabs:previous` - 标签切换

### 主题配置
- `professionalBlue` - HelpV2 主色调
