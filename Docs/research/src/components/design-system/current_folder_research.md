# Design System 组件库研究文档

## 1. 场景与职责

`src/components/design-system` 是 Claude Code 的终端用户界面（TUI）设计系统核心，提供了一套完整的 React 组件库，用于构建一致的命令行交互界面。该目录包含 16 个组件/模块，按功能可分为以下几类：

### 1.1 核心职责

- **视觉一致性**: 通过主题系统确保所有组件遵循统一的颜色、间距和排版规范
- **交互标准化**: 封装键盘导航、焦点管理、快捷键提示等 TUI 通用交互模式
- **布局抽象**: 提供 Pane、Dialog、Divider 等布局组件，统一界面结构
- **状态展示**: 标准化加载状态、进度条、状态图标等反馈组件

### 1.2 应用场景

| 场景 | 典型组件 | 使用位置 |
|------|---------|---------|
| 斜杠命令界面 | Pane, Tabs, Dialog | /config, /help, /plugins |
| 权限请求对话框 | Dialog, Byline, KeyboardShortcutHint | 文件编辑、Bash 执行确认 |
| 搜索/选择界面 | FuzzyPicker, ListItem | 历史搜索、模型选择 |
| 设置界面 | Tabs, Tab, Pane | 配置管理 |
| 加载/进度反馈 | LoadingState, ProgressBar, StatusIcon | 异步操作反馈 |

---

## 2. 功能点目的

### 2.1 主题系统 (ThemeProvider, ThemedBox, ThemedText, color)

**目的**: 实现终端主题的热切换和自动适配（支持 dark/light/auto 模式）

- **ThemeProvider**: 提供主题上下文，管理主题设置（包括预览模式），监听系统主题变化
- **ThemedBox**: 主题感知的容器组件，自动解析主题颜色键值为实际颜色
- **ThemedText**: 主题感知的文本组件，支持 `dimColor`、`bold` 等样式与主题色组合
- **color**: 柯里化的主题颜色函数，用于非 JSX 场景（如日志输出、图表）

### 2.2 布局组件 (Pane, Dialog, Divider)

**目的**: 统一终端界面的视觉层次和边框处理

- **Pane**: 带顶部彩色分隔线的内容区域，用于斜杠命令屏幕（/config, /help 等）
  - 智能检测是否在 Modal 中，自动调整边框（避免双边框）
  - 支持通过 `color` 属性指定主题色
  
- **Dialog**: 确认/取消对话框封装，内置键盘快捷键处理
  - 支持 `hideBorder` 与 Pane 组合使用
  - 内置 `isCancelActive` 控制，避免与输入框快捷键冲突
  - 集成退出状态提示（Ctrl+C/D 二次确认）
  
- **Divider**: 水平分隔线，支持标题居中显示
  - 自动适应终端宽度
  - 支持自定义字符和颜色

### 2.3 交互组件 (FuzzyPicker, ListItem, Tabs, Tab)

**目的**: 提供标准化的列表选择和标签页交互

- **FuzzyPicker**: 模糊搜索选择器
  - 支持上下方向键导航（可配置为 'up' 模式，如 atuin 风格）
  - 支持预览区域（可位于右侧或底部）
  - 集成搜索输入框和快捷键提示
  - 自动计算可见项目数，避免超出终端高度
  
- **ListItem**: 列表项组件
  - 焦点指示器（❯ 指针）
  - 选中状态（✓ 勾选）
  - 滚动提示（↑↓ 箭头）
  - 支持描述文本和禁用状态
  
- **Tabs/Tab**: 标签页组件
  - 支持受控和非受控模式
  - 头部焦点管理（`useTabHeaderFocus`）
  - 内容区域固定高度（避免切换时布局抖动）
  - 支持从内容区导航（Tab/←→ 切换标签）

### 2.4 反馈组件 (LoadingState, ProgressBar, StatusIcon)

**目的**: 标准化异步操作和状态反馈

- **LoadingState**: 加载状态（Spinner + 消息）
- **ProgressBar**: 进度条，使用 Unicode 块字符实现亚字符精度
- **StatusIcon**: 状态图标（成功、错误、警告、信息、待处理、加载中）

### 2.5 辅助组件 (Byline, KeyboardShortcutHint, ConfigurableShortcutHint)

**目的**: 统一快捷键提示和元数据展示

- **Byline**: 用中点（·）分隔子元素，用于内联元数据（如 "Enter to confirm · Esc to cancel"）
- **KeyboardShortcutHint**: 快捷键提示（如 "Enter to confirm"）
- **ConfigurableShortcutHint**: 支持用户自定义键绑定的快捷键提示

### 2.6 高级组件 (Ratchet)

**目的**: 解决终端 UI 的特定技术问题

- **Ratchet**: 单向高度锁定组件
  - 记录内容最大高度并锁定最小高度
  - 防止内容收缩导致的布局抖动
  - 支持 `always` 和 `offscreen` 两种锁定模式

---

## 3. 具体技术实现

### 3.1 主题系统架构

```
┌─────────────────────────────────────────────────────────────┐
│                    ThemeProvider                            │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  State: themeSetting, previewTheme, systemTheme     │   │
│  │  Logic: auto → dark/light resolution                │   │
│  │  Effect: watchSystemTheme (OSC 11)                  │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────┬───────────────────────────────────┘
                          │ ThemeContext
┌─────────────────────────┴───────────────────────────────────┐
│                  ThemedBox / ThemedText                     │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  useTheme() → themeName                             │   │
│  │  resolveColor(colorKey, theme) → Color              │   │
│  │  Raw color (rgb/#/ansi) bypasses theme lookup       │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

**关键代码路径**:
- 主题定义: `src/utils/theme.ts` - 定义 6 种主题（dark/light/dark-daltonized/light-daltonized/dark-ansi/light-ansi）
- 主题解析: `src/components/design-system/ThemedText.tsx:66-74`
- 系统主题监听: `src/components/design-system/ThemeProvider.tsx:64-80`

### 3.2 FuzzyPicker 实现细节

**数据结构**:
```typescript
type Props<T> = {
  items: readonly T[]
  getKey: (item: T) => string
  renderItem: (item: T, isFocused: boolean) => React.ReactNode
  renderPreview?: (item: T) => React.ReactNode
  onQueryChange: (query: string) => void
  onSelect: (item: T) => void
  onTab?: PickerAction<T>
  direction?: 'down' | 'up'
}
```

**关键流程**:
1. 使用 `useSearchInput` 管理搜索输入状态（支持 Emacs 快捷键）
2. 通过 `useTerminalSize` 计算可见项目数，确保不超出终端高度
3. 键盘事件处理（`handleKeyDown`）:
   - ↑/↓ 或 Ctrl+P/N: 导航
   - Enter: 确认选择
   - Tab: 执行次要操作（如提及）
   - Esc: 取消

**虚拟滚动**:
```typescript
const windowStart = clamp(focusedIndex - visibleCount + 1, 0, items.length - visibleCount)
const visible = items.slice(windowStart, windowStart + visibleCount)
```

### 3.3 Tabs 焦点管理

**状态机**:
```
┌─────────────┐     ↓ key      ┌─────────────┐
│   Header    │ ─────────────→ │   Content   │
│  (focused)  │                │  (focused)  │
└─────────────┘                └─────────────┘
       ↑                              │
       └──────────────────────────────┘
            Tab/←→ (when navFromContent)
```

**实现要点**:
- `headerFocused` 状态控制焦点位置
- `useTabHeaderFocus()` 供子组件注册 opt-in
- `registerOptIn()` 计数器管理多个子组件
- 内容区按 ↓ 时，如果有 opt-in 组件，焦点转移到内容

### 3.4 ProgressBar 亚字符精度

使用 Unicode 块字符实现 1/8 字符精度的进度条:
```typescript
const BLOCKS = [' ', '▏', '▎', '▍', '▌', '▋', '▊', '▉', '█']

const whole = Math.floor(ratio * width)
const remainder = ratio * width - whole
const middle = Math.floor(remainder * BLOCKS.length)
// segments: [wholeBlocks, partialBlock, emptyBlocks]
```

### 3.5 Dialog 快捷键冲突处理

**问题**: 对话框的 Esc 取消与输入框的编辑快捷键冲突

**解决方案**:
```typescript
type DialogProps = {
  isCancelActive?: boolean  // 控制内置快捷键是否激活
}

// 使用示例：输入框编辑时禁用对话框取消
<Dialog isCancelActive={!isEditing}>
  <TextInput ... />  {/* 有自己的 Ctrl+C/D 处理 */}
</Dialog>
```

---

## 4. 关键代码路径与文件引用

### 4.1 组件文件清单

| 文件 | 导出 | 行数 | 复杂度 |
|------|------|------|--------|
| `Byline.tsx` | Byline | 77 | 低 |
| `Dialog.tsx` | Dialog | 138 | 中 |
| `Divider.tsx` | Divider | 149 | 低 |
| `FuzzyPicker.tsx` | FuzzyPicker | 312 | 高 |
| `KeyboardShortcutHint.tsx` | KeyboardShortcutHint | 81 | 低 |
| `ListItem.tsx` | ListItem | 244 | 中 |
| `LoadingState.tsx` | LoadingState | 94 | 低 |
| `Pane.tsx` | Pane | 77 | 低 |
| `ProgressBar.tsx` | ProgressBar | 86 | 中 |
| `Ratchet.tsx` | Ratchet | 80 | 中 |
| `StatusIcon.tsx` | StatusIcon | 95 | 低 |
| `Tabs.tsx` | Tabs, Tab, useTabsWidth, useTabHeaderFocus | 340 | 高 |
| `ThemeProvider.tsx` | ThemeProvider, useTheme, useThemeSetting, usePreviewTheme | 170 | 中 |
| `ThemedBox.tsx` | ThemedBox | 156 | 中 |
| `ThemedText.tsx` | ThemedText, TextHoverColorContext | 124 | 中 |
| `color.ts` | color | 30 | 低 |

### 4.2 核心依赖路径

```
design-system/
├── ThemeProvider.tsx
│   ├── ../../utils/config.js (getGlobalConfig, saveGlobalConfig)
│   ├── ../../utils/systemTheme.js (getSystemThemeName)
│   └── ../../utils/systemThemeWatcher.js (动态导入)
├── ThemedBox.tsx / ThemedText.tsx
│   ├── ../../utils/theme.js (getTheme, Theme)
│   └── ../../ink/components/Box.js / Text.js
├── FuzzyPicker.tsx
│   ├── ../../hooks/useSearchInput.js
│   ├── ../../hooks/useTerminalSize.js
│   └── ../SearchBox.js
├── Dialog.tsx
│   ├── ../../hooks/useExitOnCtrlCDWithKeybindings.js
│   └── ../../keybindings/useKeybinding.js
├── Tabs.tsx
│   ├── ../../context/modalContext.js
│   └── ../../keybindings/useKeybinding.js
└── Pane.tsx
    └── ../../context/modalContext.js (useIsInsideModal)
```

### 4.3 被调用方（主要使用者）

**高频使用组件**:
- `Dialog`: 40+ 处使用（权限对话框、确认对话框、错误提示）
- `Pane`: 20+ 处使用（设置页面、命令界面）
- `Byline`: 30+ 处使用（快捷键提示组合）
- `KeyboardShortcutHint`: 50+ 处使用（几乎所有交互界面）

**典型调用示例**:
```typescript
// src/components/permissions/FilePermissionDialog/FilePermissionDialog.tsx
import { Dialog } from '../../design-system/Dialog.js'
import { Byline } from '../../design-system/Byline.js'
import { KeyboardShortcutHint } from '../../design-system/KeyboardShortcutHint.js'

// src/commands/plugin/PluginSettings.tsx
import { Pane } from '../../components/design-system/Pane.js'
import { Tab, Tabs } from '../../components/design-system/Tabs.js'
```

---

## 5. 依赖与外部交互

### 5.1 直接依赖

| 依赖类型 | 模块 | 用途 |
|---------|------|------|
| 核心库 | `react` | React 基础 |
| 核心库 | `figures` | 终端符号（✓ ✗ ⚠ 等）|
| 内部 | `src/ink.ts` | Ink 渲染器组件导出 |
| 内部 | `src/utils/theme.ts` | 主题定义和获取 |
| 内部 | `src/utils/config.ts` | 全局配置读写 |
| 内部 | `src/hooks/useTerminalSize.ts` | 终端尺寸监听 |
| 内部 | `src/hooks/useSearchInput.ts` | 搜索输入管理 |
| 内部 | `src/keybindings/useKeybinding.ts` | 键绑定系统 |
| 内部 | `src/context/modalContext.tsx` | Modal 上下文 |

### 5.2 对外暴露

通过 `src/ink.ts` 统一暴露:
```typescript
// 主题相关
export { ThemeProvider, useTheme, useThemeSetting, usePreviewTheme }
export { color }

// 基础组件（主题感知版本）
export { default as Box } from './components/design-system/ThemedBox.js'
export { default as Text } from './components/design-system/ThemedText.js'
```

设计系统组件也通过直接导入使用:
```typescript
import { Dialog } from './design-system/Dialog.js'
import { Pane } from './design-system/Pane.js'
```

### 5.3 与 Ink 渲染器的关系

```
┌─────────────────────────────────────────────────────────────┐
│                      Ink Renderer                           │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  Base Components: Box, Text, ScrollBox, etc.        │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────┬───────────────────────────────────┘
                          │ extends with theme
┌─────────────────────────┴───────────────────────────────────┐
│                   Design System                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  ThemedBox, ThemedText (theme-aware wrappers)       │   │
│  │  High-level components: Dialog, Pane, Tabs, etc.    │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 终端高度溢出（FuzzyPicker）

**风险**: 如果可见项目数计算错误，可能导致终端溢出，光标位置错乱

**现有防护**:
```typescript
const CHROME_ROWS = 10  // Pane + title + gaps + SearchBox + hints
const visibleCount = Math.max(MIN_VISIBLE, Math.min(requestedVisible, rows - CHROME_ROWS - (matchLabel ? 1 : 0)))
```

**边界情况**: 终端高度小于 CHROME_ROWS + MIN_VISIBLE 时，MIN_VISIBLE 优先

#### 6.1.2 主题闪烁

**风险**: 使用 'auto' 主题时，OSC 11 查询前可能显示错误主题

**缓解措施**:
```typescript
// ThemeProvider.tsx:53
const [systemTheme, setSystemTheme] = useState<SystemTheme>(() => 
  (initialState ?? themeSetting) === 'auto' ? getSystemThemeName() : 'dark'
)
// 从 $COLORFGBG 环境变量获取初始值，OSC 11 查询后修正
```

#### 6.1.3 快捷键冲突

**风险**: 嵌套组件（如 Dialog 内的 TextInput）快捷键冲突

**解决方案**: `isCancelActive` 属性控制 Dialog 快捷键激活状态

### 6.2 边界条件

| 场景 | 行为 |
|------|------|
| 终端宽度 < 120 | FuzzyPicker 进入紧凑模式（缩短提示文字）|
| items 为空 | FuzzyPicker 显示 emptyMessage |
| 单个子元素 | Byline 不显示分隔符 |
| hideBorder=true | Pane 不渲染 Divider，保持 padding |
| 在 Modal 内 | Pane 跳过 Divider（FullscreenLayout 已绘制）|

### 6.3 改进建议

#### 6.3.1 性能优化

**当前**: Tabs 每次切换都重新渲染内容（`key={selectedTabIndex}`）
**建议**: 考虑使用 `display: none` 替代条件渲染，保留组件状态

#### 6.3.2 可访问性

**当前**: 依赖颜色和符号传达状态
**建议**: 添加文本描述（如 `[OK]` `[FAIL]`）作为颜色后备

#### 6.3.3 测试覆盖

**建议添加**:
- FuzzyPicker 的虚拟滚动边界测试
- Tabs 焦点管理的状态机测试
- ThemeProvider 的系统主题切换测试

#### 6.3.4 类型安全

**当前**: `color.ts` 的颜色类型检查使用运行时字符串匹配
**建议**: 使用模板字面量类型在编译期验证颜色格式

```typescript
type RGB = `rgb(${number},${number},${number})`
type Hex = `#${string}`
type Color = RGB | Hex | `ansi:${string}` | `ansi256(${number})`
```

#### 6.3.5 组件文档

**建议**: 为复杂组件（FuzzyPicker, Tabs）添加交互流程图和状态转换说明

### 6.4 技术债务

| 位置 | 问题 | 建议 |
|------|------|------|
| `useSearchInput.ts:356-361` | 使用 useInput 桥接 KeyboardEvent | 迁移所有调用方到 onKeyDown |
| `ThemeProvider.tsx:64-80` | 动态导入 systemThemeWatcher | 考虑预加载或代码分割优化 |
| `FuzzyPicker.tsx:159` | eslint-disable react-hooks/exhaustive-deps | 明确依赖或重构为 reducer |

---

## 附录：主题颜色键值完整列表

```typescript
// 品牌色
claude, claudeShimmer, permission, permissionShimmer

// 语义色
success, error, warning, info, inactive, subtle, suggestion

// 功能色
autoAccept, bashBorder, planMode, ide, promptBorder

// 差异对比色
diffAdded, diffRemoved, diffAddedDimmed, diffRemovedDimmed
diffAddedWord, diffRemovedWord

// Agent 专用色（子代理）
red_FOR_SUBAGENTS_ONLY, blue_FOR_SUBAGENTS_ONLY, ...

// TUI V2 颜色
clawd_body, userMessageBackground, messageActionsBackground
selectionBg, bashMessageBackgroundColor, memoryBackgroundColor

// 特殊功能
rate_limit_fill, rate_limit_empty, fastMode
rainbow_red, rainbow_orange, ... rainbow_violet_shimmer
```
