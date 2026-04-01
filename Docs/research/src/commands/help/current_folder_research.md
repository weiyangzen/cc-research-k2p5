# src/commands/help 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
`src/commands/help` 是 Claude Code CLI 的**帮助命令模块**，负责实现 `/help` 斜杠命令。该命令以交互式 TUI（Terminal User Interface）形式展示：
- 产品简介与核心功能说明
- 键盘快捷键参考
- 所有可用斜杠命令的浏览与检索（内置命令 + 自定义命令）

### 1.2 使用场景
| 场景 | 描述 |
|------|------|
| 新用户入门 | 用户输入 `/help` 了解 Claude Code 基本功能和快捷键 |
| 命令发现 | 浏览所有可用的斜杠命令，包括插件和技能添加的自定义命令 |
| 快捷查阅 | 在 TUI 中查看键盘快捷键，无需离开终端 |
| 远程会话 | 作为 `REMOTE_SAFE_COMMANDS` 成员，在远程控制模式下可用 |

### 1.3 架构位置
```
用户输入 /help
    ↓
src/commands/help/index.ts (命令定义)
    ↓
src/commands/help/help.tsx (命令入口)
    ↓
src/components/HelpV2/HelpV2.tsx (主 UI 组件)
    ↓
├── General.tsx (通用信息页)
├── Commands.tsx (命令列表页)
```

---

## 2. 功能点目的

### 2.1 命令定义 (index.ts)
- **类型**: `local-jsx` 命令
- **懒加载**: 通过 `load: () => import('./help.js')` 实现动态导入，减少启动开销
- **描述**: "Show help and available commands"

### 2.2 命令入口 (help.tsx)
- 实现 `LocalJSXCommandCall` 接口
- 接收 `onDone` 回调和 `commands` 列表
- 渲染 `HelpV2` 组件并传递参数

### 2.3 主 UI 组件 (HelpV2.tsx)
提供三标签页界面：

| 标签页 | 组件 | 内容 |
|--------|------|------|
| general | `General` | 产品介绍 + 快捷键速查 |
| commands | `Commands` | 内置命令列表（去重、排序后） |
| custom | `Commands` | 自定义命令列表（插件/技能添加） |

### 2.4 命令列表 (Commands.tsx)
- 使用 `Select` 组件展示可滚动列表
- 支持去重（同名命令只显示一次）
- 按命令名称字母排序
- 自动截断描述文本以适应终端宽度

### 2.5 通用信息 (General.tsx)
- 展示产品核心功能描述
- 嵌入 `PromptInputHelpMenu` 组件显示完整快捷键参考

---

## 3. 具体技术实现

### 3.1 关键数据类型

```typescript
// src/types/command.ts
export type LocalJSXCommandCall = (
  onDone: LocalJSXCommandOnDone,
  context: ToolUseContext & LocalJSXCommandContext,
  args: string,
) => Promise<React.ReactNode>

type LocalJSXCommand = {
  type: 'local-jsx'
  load: () => Promise<LocalJSXCommandModule>
}
```

### 3.2 命令注册与加载

**注册位置**: `src/commands.ts` (line 23, 281, 623)

```typescript
// 导入
import help from './commands/help/index.js'

// 加入命令列表
const COMMANDS = memoize((): Command[] => [
  // ...
  help,
  // ...
])

// 远程安全命令集合
export const REMOTE_SAFE_COMMANDS: Set<Command> = new Set([
  session,
  exit,
  clear,
  help,  // ← 远程模式下可用
  // ...
])
```

### 3.3 命令分类逻辑

```typescript
// HelpV2.tsx line 58-79
const builtinNames = builtInCommandNames()
const builtinCommands = commands.filter(
  cmd => builtinNames.has(cmd.name) && !cmd.isHidden
)
const customCommands = commands.filter(
  cmd => !builtinNames.has(cmd.name) && !cmd.isHidden
)
```

- **内置命令**: 在 `COMMANDS` 数组中定义的命令
- **自定义命令**: 通过插件、技能、工作流动态添加的命令
- **隐藏命令**: `isHidden: true` 的命令被过滤掉

### 3.4 描述格式化

```typescript
// src/commands.ts line 728-754
export function formatDescriptionWithSource(cmd: Command): string {
  if (cmd.type !== 'prompt') {
    return cmd.description
  }
  if (cmd.kind === 'workflow') {
    return `${cmd.description} (workflow)`
  }
  if (cmd.source === 'plugin') {
    const pluginName = cmd.pluginInfo?.pluginManifest.name
    return pluginName ? `(${pluginName}) ${cmd.description}` : `${cmd.description} (plugin)`
  }
  if (cmd.source === 'builtin' || cmd.source === 'mcp') {
    return cmd.description
  }
  if (cmd.source === 'bundled') {
    return `${cmd.description} (bundled)`
  }
  return `${cmd.description} (${getSettingSourceName(cmd.source)})`
}
```

### 3.5 键盘交互

**快捷键绑定**: `src/keybindings/defaultBindings.ts` (line 214-219)

```typescript
{
  context: 'Help',
  bindings: {
    escape: 'help:dismiss',
  },
}
```

**Hook 使用**: `HelpV2.tsx`

```typescript
// 关闭帮助
useKeybinding("help:dismiss", close, { context: "Help" })

// Ctrl+C/D 双按退出
const exitState = useExitOnCtrlCDWithKeybindings(close)

// 显示快捷键提示
const dismissShortcut = useShortcutDisplay("help:dismiss", "Help", "esc")
```

### 3.6 文本截断

```typescript
// Commands.tsx line 41
description: truncate(formatDescriptionWithSource(cmd_0), maxWidth, true)

// src/utils/truncate.ts line 134-158
export function truncate(str: string, maxWidth: number, singleLine: boolean = false): string {
  // singleLine=true 时截断换行符
  // 使用 stringWidth 计算显示宽度（支持 CJK/emoji）
  // 超出时添加省略号 …
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件

| 文件 | 职责 | 代码行数 |
|------|------|----------|
| `src/commands/help/index.ts` | 命令定义与元数据 | 10 |
| `src/commands/help/help.tsx` | 命令入口，渲染 HelpV2 | 11 |
| `src/components/HelpV2/HelpV2.tsx` | 主 UI 组件，标签页逻辑 | 184 |
| `src/components/HelpV2/Commands.tsx` | 命令列表渲染 | 82 |
| `src/components/HelpV2/General.tsx` | 通用信息页 | 23 |

### 4.2 依赖文件

| 文件 | 用途 |
|------|------|
| `src/commands.ts` | 命令注册、分类工具函数、远程安全命令集合 |
| `src/types/command.ts` | `LocalJSXCommandCall` 类型定义 |
| `src/keybindings/schema.ts` | `help:dismiss` 动作定义 |
| `src/keybindings/defaultBindings.ts` | Help 上下文快捷键绑定 |
| `src/keybindings/useKeybinding.ts` | 键盘事件绑定 Hook |
| `src/keybindings/useShortcutDisplay.ts` | 快捷键显示文本获取 |
| `src/hooks/useExitOnCtrlCDWithKeybindings.ts` | Ctrl+C/D 退出处理 |
| `src/components/design-system/Tabs.tsx` | 标签页组件 |
| `src/components/design-system/Pane.tsx` | 面板容器组件 |
| `src/components/CustomSelect/select.tsx` | 可滚动选择列表 |
| `src/components/PromptInput/PromptInputHelpMenu.tsx` | 快捷键帮助菜单 |
| `src/utils/truncate.ts` | 文本截断工具 |
| `src/utils/format.ts` | 格式化工具（导出 truncate） |

### 4.3 调用关系图

```
src/commands/help/index.ts
    └── load() → src/commands/help/help.tsx
        └── HelpV2 (src/components/HelpV2/HelpV2.tsx)
            ├── General (src/components/HelpV2/General.tsx)
            │   └── PromptInputHelpMenu (src/components/PromptInput/PromptInputHelpMenu.tsx)
            └── Commands (src/components/HelpV2/Commands.tsx)
                └── Select (src/components/CustomSelect/select.tsx)
```

---

## 5. 依赖与外部交互

### 5.1 运行时依赖

| 依赖 | 说明 |
|------|------|
| `react` | JSX 组件渲染 |
| `src/ink.js` | 终端 UI 组件（Box, Text, Link） |
| `src/keybindings/useKeybinding.js` | 键盘事件绑定 |

### 5.2 数据流

```
AppState (commands 列表)
    ↓
help.tsx (通过 context.options.commands 接收)
    ↓
HelpV2.tsx (分类过滤)
    ↓
Commands.tsx (渲染列表)
```

### 5.3 上下文集成

- **Modal 检测**: `useIsInsideModal()` - 调整布局（行 31, 138）
- **终端尺寸**: `useTerminalSize()` - 计算最大高度和列数（行 29）
- **快捷键系统**: `useKeybinding()`, `useShortcutDisplay()` - 键盘交互

### 5.4 外部链接

```tsx
// HelpV2.tsx line 149
<Link url="https://code.claude.com/docs/en/overview" />
```

---

## 6. 风险、边界与改进建议

### 6.1 已知边界

| 边界 | 说明 |
|------|------|
| 命令去重 | 同名命令只显示第一个，后续被过滤（Commands.tsx line 48-54） |
| ant-only 命令 | 代码中有 `antOnlyCommands` 逻辑但被 `false &&` 禁用（line 114） |
| 标题硬编码 | `Claude Code v${MACRO.VERSION}` 使用编译时宏（line 141） |
| 固定颜色 | 使用 `professionalBlue` 主题色（line 141, 166） |

### 6.2 潜在风险

1. **命令列表膨胀**
   - 当命令数量过多时，Select 组件的 `visibleCount` 计算可能不够精确
   - 建议：考虑添加搜索/过滤功能

2. **描述截断**
   - `truncate()` 使用单字节估算，某些特殊字符可能导致布局错位
   - 缓解：已使用 `stringWidth` 进行宽度感知计算

3. **快捷键冲突**
   - `help:dismiss` 仅在 Help 上下文中绑定，但 PromptInput 也注册了相同动作（line 1691-1693）
   - 注意：注释说明这是有意为之，确保帮助菜单打开时优先处理 ESC

4. **远程模式**
   - 作为 `REMOTE_SAFE_COMMANDS` 成员，在远程模式下可用
   - 但 `local-jsx` 类型命令在桥接模式下被阻止（`isBridgeSafeCommand` 返回 false）

### 6.3 改进建议

1. **添加搜索功能**
   ```typescript
   // 建议：在 Commands 组件中添加实时过滤
   const [searchQuery, setSearchQuery] = useState('')
   const filteredCommands = commands.filter(cmd => 
     cmd.name.includes(searchQuery) || 
     cmd.description.includes(searchQuery)
   )
   ```

2. **命令分组显示**
   - 当前仅分"内置"和"自定义"两组
   - 建议：按功能领域分组（如 Git、文件、配置等）

3. **可访问性**
   - 添加更多键盘导航（如数字键快速跳转）
   - 支持屏幕阅读器的更好的 ARIA 标签

4. **性能优化**
   - 命令列表在每次打开时重新计算
   - 建议：使用 `useMemo` 缓存分类结果

5. **文档链接本地化**
   - 当前硬编码英文文档链接
   - 建议：根据用户设置切换语言版本

### 6.4 测试注意事项

- 需要测试不同终端宽度下的布局表现
- 验证命令去重逻辑（同名命令场景）
- 确认快捷键绑定在 Help 上下文中优先级正确
- 远程模式下确保 help 命令可用且功能完整

---

## 7. 附录

### 7.1 相关常量

```typescript
// src/keybindings/schema.ts
KEYBINDING_CONTEXTS = ['Help', ...]  // line 17
KEYBINDING_ACTIONS = ['help:dismiss', ...]  // line 125
```

### 7.2 版本信息

- 研究日期: 2026-03-31
- 代码版本: 基于当前工作目录 HEAD
- 主要文件哈希参考:
  - `src/commands/help/index.ts`: 10 行
  - `src/commands/help/help.tsx`: 11 行
  - `src/components/HelpV2/HelpV2.tsx`: 184 行
