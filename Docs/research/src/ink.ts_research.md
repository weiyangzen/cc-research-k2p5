# src/ink.ts 研究文档

## 场景与职责

`src/ink.ts` 是 Claude Code CLI 的 Ink 渲染层封装模块，负责：

1. **主题系统集成**：自动包装 `ThemeProvider`，确保所有渲染使用一致主题
2. **Ink API 导出**：统一导出 Ink 组件、Hook、工具函数
3. **渲染入口封装**：提供带主题支持的 `render` 和 `createRoot` 函数
4. **设计系统桥接**：连接底层 Ink 组件与上层 Themed 组件

该模块是 CLI 所有 UI 渲染的基础设施入口，所有 React 组件树都通过此模块挂载。

## 功能点目的

### 1. 主题自动包装

**目的**：确保所有渲染自动包含 `ThemeProvider`，无需每个调用点手动添加。

**实现**：
```typescript
import { createElement } from 'react'
import { ThemeProvider } from './components/design-system/ThemeProvider.js'

function withTheme(node: ReactNode): ReactNode {
  return createElement(ThemeProvider, null, node)
}
```

**应用**：
```typescript
export async function render(
  node: ReactNode,
  options?: NodeJS.WriteStream | RenderOptions,
): Promise<Instance> {
  return inkRender(withTheme(node), options)  // 自动包装主题
}

export async function createRoot(options?: RenderOptions): Promise<Root> {
  const root = await inkCreateRoot(options)
  return {
    ...root,
    render: node => root.render(withTheme(node)),  // 拦截 render 自动包装
  }
}
```

### 2. Ink API 统一导出

**目的**：集中管理 Ink 相关导入，简化其他模块的使用。

**导出分类**：

| 类别 | 导出内容 |
|------|----------|
| 渲染 | `render`, `createRoot`, `RenderOptions`, `Instance`, `Root` |
| 主题 | `color`, `ThemeProvider`, `usePreviewTheme`, `useTheme`, `useThemeSetting` |
| 组件 | `Box`, `Text`, `BaseBox`, `BaseText`, `Button`, `Link`, `Newline`, `NoSelect`, `RawAnsi`, `Spacer` |
| Hooks | `useApp`, `useInput`, `useStdin`, `useAnimationFrame`, `useAnimationTimer`, `useInterval`, `useSelection`, `useTabStatus`, `useTerminalFocus`, `useTerminalTitle`, `useTerminalViewport` |
| 工具 | `measureElement`, `wrapText`, `supportsTabStatus` |
| 事件 | `ClickEvent`, `InputEvent`, `TerminalFocusEvent`, `EventEmitter`, `Event`, `Key` |
| 类型 | `BoxProps`, `TextProps`, `AppProps`, `BaseBoxProps`, `ButtonProps`, `LinkProps`, `NewlineProps`, `StdinProps`, `DOMElement`, `FlickerReason` |

### 3. 设计系统桥接

**目的**：在底层 Ink 组件和主题化组件之间提供统一接口。

**组件映射**：
```typescript
// 主题化组件（推荐）
export { default as Box } from './components/design-system/ThemedBox.js'
export { default as Text } from './components/design-system/ThemedText.js'

// 底层 Ink 组件（高级使用）
export { default as BaseBox } from './ink/components/Box.js'
export { default as BaseText } from './ink/components/Text.js'
```

## 具体技术实现

### 模块结构

```
src/ink.ts
├── 导入
│   ├── react (createElement, ReactNode)
│   ├── ./components/design-system/ThemeProvider.js
│   └── ./ink/root.js (inkRender, inkCreateRoot)
├── 类型导出 (export type)
├── withTheme 包装函数
├── render 包装函数
├── createRoot 包装函数
└── 大量具名导出
```

### 渲染流程

```
调用方
    ├── render(<Component />)
    │   └── withTheme(<Component />)
    │       └── <ThemeProvider><Component /></ThemeProvider>
    │           └── inkRender(themedNode, options)
    │               └── Ink 实例渲染
    └── 或 createRoot()
        └── root.render(<Component />)
            └── withTheme(<Component />)
                └── 同上
```

### 主题提供者

```typescript
// src/components/design-system/ThemeProvider.js
export function ThemeProvider({ children }) {
  // 1. 读取当前主题设置
  const themeSetting = useThemeSetting()
  
  // 2. 应用主题 CSS 变量
  useEffect(() => {
    applyThemeToTerminal(themeSetting)
  }, [themeSetting])
  
  // 3. 提供主题上下文
  return (
    <ThemeContext.Provider value={themeSetting}>
      {children}
    </ThemeContext.Provider>
  )
}
```

## 关键代码路径与文件引用

### 核心依赖

| 文件 | 用途 |
|------|------|
| `react` | `createElement`, `ReactNode` |
| `src/ink/root.ts` | `inkRender`, `inkCreateRoot`, `RenderOptions`, `Instance`, `Root` |
| `src/components/design-system/ThemeProvider.js` | `ThemeProvider`, 主题 Hook |
| `src/components/design-system/ThemedBox.js` | 主题化 Box 组件 |
| `src/components/design-system/ThemedText.js` | 主题化 Text 组件 |
| `src/components/design-system/color.js` | `color` 工具 |

### Ink 子系统

| 路径 | 内容 |
|------|------|
| `src/ink/components/` | Box, Text, Button, Link, Newline, Spacer 等组件 |
| `src/ink/hooks/` | useApp, useInput, useStdin, useInterval 等 Hook |
| `src/ink/events/` | ClickEvent, InputEvent, TerminalFocusEvent 等事件 |
| `src/ink/root.ts` | 渲染入口 |
| `src/ink/ink.js` | Ink 核心实现 |

### 调用关系

```
所有 UI 渲染
    └── src/ink.ts
        ├── render() / createRoot()
        │   └── withTheme()
        │       └── ThemeProvider
        │           └── ink/root.ts
        │               └── Ink 实例
        └── 导出组件/Hook
            ├── ThemedBox / ThemedText
            ├── BaseBox / BaseText
            └── useApp, useInput, ...
```

## 依赖与外部交互

### Ink 渲染引擎

```typescript
// src/ink/root.ts
import Ink, { type Options as InkOptions } from './ink.js'

export async function createRoot(options?: RenderOptions): Promise<Root> {
  const instance = new Ink({
    stdout: process.stdout,
    stdin: process.stdin,
    stderr: process.stderr,
    exitOnCtrlC: true,
    patchConsole: true,
    ...options,
  })
  
  return {
    render: node => instance.render(node),
    unmount: () => instance.unmount(),
    waitUntilExit: () => instance.waitUntilExit(),
  }
}
```

### 主题系统

```typescript
// src/components/design-system/ThemeProvider.js
export {
  ThemeProvider,
  usePreviewTheme,
  useTheme,
  useThemeSetting,
} from './components/design-system/ThemeProvider.js'
```

### 颜色工具

```typescript
// src/components/design-system/color.js
export { color } from './components/design-system/color.js'
// 提供 chalk 风格的链式颜色 API
```

## 风险、边界与改进建议

### 风险点

1. **主题闪烁**
   - `withTheme` 在每次渲染时创建新的 `ThemeProvider` 元素
   - 理论上可能导致主题上下文重新创建，但实际 React 的 reconciliation 会优化

2. **循环依赖风险**
   - `ThemeProvider` 可能依赖其他模块，形成循环
   - 当前 `ink.ts` 作为聚合层，需谨慎管理导入

3. **API 表面积**
   - 导出 40+ 个名称，增加维护负担
   - 重构 Ink 内部时需注意保持向后兼容

4. **类型同步**
   - 大量类型重新导出（`export type`）
   - 源文件类型变化时需同步更新

### 边界情况

1. **嵌套 ThemeProvider**：如果调用方手动包装 `ThemeProvider`，会形成嵌套
2. **非 React 节点**：`withTheme` 期望 `ReactNode`，传入非节点值会报错
3. **服务端渲染**：当前实现针对终端环境，不支持 SSR
4. **主题加载失败**：`ThemeProvider` 内部需处理主题配置读取失败

### 改进建议

1. **性能优化**
   - 考虑使用 `React.memo` 优化 `withTheme`
   - 评估 `ThemeProvider` 的必要性（如果主题不频繁变化）

2. **代码组织**
   - 按功能拆分导出（如 `ink/components`, `ink/hooks` 子模块）
   - 添加 `@deprecated` 标记逐步淘汰旧 API

3. **类型安全**
   - 使用 `satisfies` 约束确保导出符合预期接口
   - 添加类型测试验证导出完整性

4. **文档改进**
   - 添加 JSDoc 说明每个导出的用途
   - 区分推荐 API（Themed）和底层 API（Base）

5. **测试覆盖**
   - 添加渲染集成测试
   - 测试主题切换行为
   - 验证所有导出可用性

6. **错误处理**
   - 在 `render` 和 `createRoot` 中添加错误边界
   - 提供主题加载失败的降级方案
