# useCommandKeybindings.tsx 深度研究文档

## 场景与职责

`CommandKeybindingHandlers` 是一个 React 组件（渲染为 `null`），负责注册键盘快捷键处理器来执行斜杠命令（slash commands）。它读取用户的键盘绑定配置，将所有以 `command:` 为前缀的 action 映射到对应的命令执行。

主要职责：
1. 从键盘绑定上下文中提取 `command:*` 类型的 action
2. 为每个 command action 创建处理器函数
3. 使用 `useKeybindings` 批量注册处理器
4. 支持模态覆盖层检测（当对话框打开时禁用）

## 功能点目的

### 1. 动态命令绑定
- 根据用户的键盘绑定配置动态生成命令处理器
- 支持任意以 `command:` 为前缀的自定义绑定
- 绑定格式: `command:<commandName>` → 执行 `/<commandName>`

### 2. 即时命令执行
- 通过 keybinding 触发的命令被视为"即时"执行
- **关键特性**: 保留用户现有的输入文本（不清空提示符）
- 这与手动输入命令后按 Enter 不同

### 3. 上下文感知激活
- 检测模态覆盖层（如选择器、对话框）
- 当模态覆盖层激活时自动禁用命令快捷键
- 支持通过 `isActive` prop 外部控制

### 4. 性能优化
- 使用 React Compiler 的 `_c` 缓存机制
- 使用 `useMemo` 缓存 command actions 集合
- 避免不必要的处理器重新创建

## 具体技术实现

### 关键流程

```
命令快捷键注册流程:
│
├─► 组件接收 props:
│   ├─ onSubmit: 提交处理函数
│   └─ isActive: 是否激活（可选，默认 true）
│
├─► 获取键盘绑定上下文
│   └─ useOptionalKeybindingContext()
│
├─► 提取 command actions:
│   └─ 遍历 keybindingContext.bindings
│       └─ 过滤出 action?.startsWith("command:") 的绑定
│       └─ 收集到 Set 中（自动去重）
│
├─► 创建处理器映射:
│   └─ 遍历 commandActions
│       ├─ 提取 commandName = action.slice(8)  // 去掉 "command:" 前缀
│       └─ 创建处理器: () => onSubmit(`/${commandName}`, NOOP_HELPERS, undefined, { fromKeybinding: true })
│
├─► 批量注册快捷键:
│   └─ useKeybindings(handlers, { context: "Chat", isActive: isActive && !isModalOverlayActive })
│
└─► 渲染: return null
```

### 核心数据结构

```typescript
// 组件 Props
interface Props {
  onSubmit: (
    input: string,
    helpers: PromptInputHelpers,
    ...rest: [speculationAccept?: undefined, options?: { fromKeybinding?: boolean }]
  ) => void
  isActive?: boolean  // 默认 true
}

// 空操作 helpers（快捷键触发时不操作输入）
const NOOP_HELPERS: PromptInputHelpers = {
  setCursorOffset: () => {},
  clearBuffer: () => {},
  resetHistory: () => {}
}

// 处理器映射类型
interface HandlersMap {
  [action: string]: () => void
}
```

### 关键代码路径

1. **组件入口**（lines 37-44）
   ```typescript
   export function CommandKeybindingHandlers(t0) {
     const $ = _c(8)
     const { onSubmit, isActive: t1 } = t0
     const isActive = t1 === undefined ? true : t1
     const keybindingContext = useOptionalKeybindingContext()
     const isModalOverlayActive = useIsModalOverlayActive()
     // ...
   }
   ```

2. **提取 command actions**（lines 47-73）
   ```typescript
   let t2
   bb0: {
     if (!keybindingContext) {
       // 无上下文时返回空 Set
       t2 = new Set()
       break bb0
     }
     
     let actions
     if ($[1] !== keybindingContext.bindings) {
       actions = new Set()
       for (const binding of keybindingContext.bindings) {
         if (binding.action?.startsWith("command:")) {
           actions.add(binding.action)
         }
       }
       $[1] = keybindingContext.bindings
       $[2] = actions
     } else {
       actions = $[2]
     }
     t2 = actions
   }
   const commandActions = t2
   ```

3. **创建处理器映射**（lines 75-91）
   ```typescript
   let map
   if ($[3] !== commandActions || $[4] !== onSubmit) {
     map = {}
     for (const action of commandActions) {
       const commandName = action.slice(8)  // 去掉 "command:" 前缀
       map[action] = () => {
         onSubmit(`/${commandName}`, NOOP_HELPERS, undefined, {
           fromKeybinding: true
         })
       }
     }
     $[3] = commandActions
     $[4] = onSubmit
     $[5] = map
   } else {
     map = $[5]
   }
   const handlers = map
   ```

4. **注册快捷键**（lines 93-106）
   ```typescript
   const t3 = isActive && !isModalOverlayActive
   let t4
   if ($[6] !== t3) {
     t4 = { context: "Chat", isActive: t3 }
     $[6] = t3
     $[7] = t4
   } else {
     t4 = $[7]
   }
   useKeybindings(handlers, t4)
   return null
   ```

## 依赖与外部交互

### 直接依赖模块

| 模块 | 用途 |
|------|------|
| `useIsModalOverlayActive` | 检测模态覆盖层状态 |
| `useOptionalKeybindingContext` | 获取键盘绑定上下文 |
| `useKeybindings` | 批量注册键盘快捷键 |
| `handlePromptSubmit.ts` | `PromptInputHelpers` 类型定义 |

### 键盘绑定上下文

```typescript
// KeybindingContext 提供的接口
interface KeybindingContext {
  bindings: Keybinding[]           // 所有绑定
  activeContexts: string[]         // 当前激活的上下文
  registerHandler: Function        // 注册处理器
  resolve: Function                // 解析按键到 action
  setPendingChord: Function        // 设置待处理的 chord
}

// 绑定结构
interface Keybinding {
  key: string                      // 按键序列（如 "ctrl+k"）
  action?: string                  // action 名称（如 "command:commit"）
  context?: string                 // 上下文（如 "Chat"）
}
```

### 调用方

- `src/screens/REPL.tsx` - 主 REPL 界面
- `src/hooks/useVoiceIntegration.tsx` - 语音集成（可能复用）

## 风险、边界与改进建议

### 已知风险

1. **空操作 helpers 的副作用**
   - `NOOP_HELPERS` 不操作输入，但某些命令可能期望特定的 helper 行为
   - 如果命令依赖 `clearBuffer` 或 `resetHistory`，通过快捷键触发时行为可能不一致

2. **命令名称解析**
   - 简单使用 `action.slice(8)` 提取命令名
   - 如果 action 格式不规范（如 `command:` 后无内容），会产生无效命令

3. **缓存失效**
   - React Compiler 的缓存依赖数组可能过于严格
   - 如果 `keybindingContext.bindings` 引用不变但内容变化，可能不重新提取

### 边界情况

1. **无键盘绑定上下文**
   - 如果 `useOptionalKeybindingContext()` 返回 null，返回空 Set
   - 不注册任何处理器，静默失败

2. **重复的 command action**
   - 使用 Set 自动去重
   - 多个按键绑定到同一命令时，只有一个处理器

3. **模态覆盖层切换**
   - `isModalOverlayActive` 变化时，`isActive` 计算变化
   - 触发 `useKeybindings` 重新注册（或更新激活状态）

4. **onSubmit 引用稳定性**
   - 如果 `onSubmit` 函数引用频繁变化，会导致处理器频繁重建
   - 建议使用 `useCallback` 稳定 `onSubmit` 引用

### 改进建议

1. **命令名称验证**
   ```typescript
   const commandName = action.slice(8)
   if (!commandName || commandName.includes('/')) {
     console.warn(`Invalid command action: ${action}`)
     return
   }
   ```

2. **支持命令参数**
   ```typescript
   // 支持 command:commit --amend 这样的格式
   const [commandName, ...args] = action.slice(8).split(' ')
   const fullCommand = args.length > 0 
     ? `/${commandName} ${args.join(' ')}`
     : `/${commandName}`
   ```

3. **更好的错误处理**
   ```typescript
   map[action] = () => {
     try {
       onSubmit(`/${commandName}`, NOOP_HELPERS, undefined, { fromKeybinding: true })
     } catch (error) {
       logError(`Failed to execute command ${commandName}:`, error)
       // 显示错误通知
     }
   }
   ```

4. **命令可用性检查**
   ```typescript
   // 在执行前检查命令是否存在
   const availableCommands = getAvailableCommands()
   if (!availableCommands.includes(commandName)) {
     addNotification({
       key: 'command-not-found',
       text: `Command /${commandName} is not available`,
       priority: 'immediate'
     })
     return
   }
   ```

5. **分析跟踪**
   ```typescript
   map[action] = () => {
     logEvent('tengu_command_keybinding', {
       command: commandName,
       keybinding: action
     })
     onSubmit(...)
   }
   ```

6. **支持条件 helpers**
   ```typescript
   // 允许某些命令清空输入
   const helpers = commandName === 'clear' 
     ? REAL_HELPERS 
     : NOOP_HELPERS
   onSubmit(`/${commandName}`, helpers, ...)
   ```
