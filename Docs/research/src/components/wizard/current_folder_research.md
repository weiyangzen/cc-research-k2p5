# Wizard 组件研究文档

## 1. 场景与职责

### 1.1 组件定位

`src/components/wizard` 是一个 **React 向导（Wizard）流程管理组件库**，用于构建多步骤的交互式向导界面。它是 Claude Code CLI 应用中创建 Agent 的核心交互组件。

### 1.2 核心职责

- **步骤流程管理**：提供线性或非线性的多步骤向导流程控制
- **状态管理**：维护向导过程中的共享数据（wizardData）
- **导航控制**：支持前进、后退、跳转到指定步骤、取消等操作
- **历史追踪**：记录导航历史以支持非线性流程的回退
- **UI 布局**：提供标准化的向导对话框布局和导航页脚

### 1.3 使用场景

当前主要被用于 **Agent 创建向导** (`src/components/agents/new-agent-creation/`)：
- LocationStep: 选择 Agent 存储位置（项目级或个人级）
- MethodStep: 选择创建方式（AI 生成或手动配置）
- TypeStep: 输入 Agent 类型标识符
- PromptStep: 配置系统提示词
- DescriptionStep: 添加描述
- ToolsStep: 选择工具
- ModelStep: 选择模型
- ColorStep: 选择颜色
- MemoryStep: 配置记忆（可选）
- ConfirmStep: 确认并保存

---

## 2. 功能点目的

### 2.1 核心功能模块

| 模块 | 文件 | 功能描述 |
|------|------|----------|
| WizardProvider | `WizardProvider.tsx` | 向导状态管理 Provider，维护步骤索引、数据、历史 |
| useWizard | `useWizard.ts` | React Hook，供子步骤访问向导上下文 |
| WizardDialogLayout | `WizardDialogLayout.tsx` | 向导对话框布局组件，包含标题、步骤计数 |
| WizardNavigationFooter | `WizardNavigationFooter.tsx` | 导航页脚，显示键盘快捷键提示 |

### 2.2 功能详细说明

#### 2.2.1 步骤导航

- **线性流程**：`goNext()` 顺序进入下一步，`goBack()` 返回上一步
- **非线性流程**：`goToStep(index)` 跳转到指定步骤，自动记录历史
- **历史回退**：`goBack()` 优先从历史栈弹出，支持复杂分支流程

#### 2.2.2 数据管理

- **初始数据**：通过 `initialData` 传入向导初始状态
- **数据更新**：`updateWizardData(updates)` 合并更新数据
- **数据访问**：子步骤通过 `useWizard().wizardData` 访问共享数据

#### 2.2.3 生命周期

- **完成回调**：`onComplete(wizardData)` 向导完成时触发
- **取消回调**：`onCancel()` 用户取消时触发
- **完成状态**：`isCompleted` 标记完成状态，触发 useEffect 回调

---

## 3. 具体技术实现

### 3.1 类型定义（从源映射恢复）

```typescript
// WizardContextValue<T> - 向导上下文值
interface WizardContextValue<T extends Record<string, unknown>> {
  currentStepIndex: number      // 当前步骤索引
  totalSteps: number            // 总步骤数
  wizardData: T                 // 向导共享数据
  setWizardData: (data: T) => void
  updateWizardData: (updates: Partial<T>) => void
  goNext: () => void           // 进入下一步
  goBack: () => void           // 返回上一步（支持历史回退）
  goToStep: (index: number) => void  // 跳转到指定步骤
  cancel: () => void           // 取消向导
  title?: string               // 向导标题
  showStepCounter?: boolean    // 是否显示步骤计数
}

// WizardProviderProps<T> - Provider 配置
interface WizardProviderProps<T extends Record<string, unknown>> {
  steps: WizardStepComponent[]  // 步骤组件数组
  initialData?: T               // 初始数据
  onComplete: (data: T) => void
  onCancel?: () => void
  children?: ReactNode
  title?: string
  showStepCounter?: boolean
}

// WizardStepComponent - 步骤组件类型
type WizardStepComponent = (() => ReactNode) | React.ComponentType
```

### 3.2 关键流程实现

#### 3.2.1 导航历史管理

```typescript
// 历史栈用于支持非线性导航的回退
const [navigationHistory, setNavigationHistory] = useState<number[]>([])

// goNext: 线性前进
const goNext = useCallback(() => {
  if (currentStepIndex < steps.length - 1) {
    // 如果有历史（非线性流程），记录当前步骤
    if (navigationHistory.length > 0) {
      setNavigationHistory(prev => [...prev, currentStepIndex])
    }
    setCurrentStepIndex(prev => prev + 1)
  } else {
    setIsCompleted(true)  // 触发完成
  }
}, [currentStepIndex, steps.length, navigationHistory])

// goBack: 优先使用历史栈
const goBack = useCallback(() => {
  if (navigationHistory.length > 0) {
    const previousStep = navigationHistory[navigationHistory.length - 1]
    setNavigationHistory(prev => prev.slice(0, -1))
    setCurrentStepIndex(previousStep)
  } else if (currentStepIndex > 0) {
    setCurrentStepIndex(prev => prev - 1)
  } else {
    onCancel?.()  // 第一步时触发取消
  }
}, [currentStepIndex, navigationHistory, onCancel])

// goToStep: 非线性跳转，记录历史
const goToStep = useCallback((index: number) => {
  if (index >= 0 && index < steps.length) {
    setNavigationHistory(prev => [...prev, currentStepIndex])
    setCurrentStepIndex(index)
  }
}, [currentStepIndex, steps.length])
```

#### 3.2.2 数据更新机制

```typescript
// 合并式更新，保持不可变性
const updateWizardData = useCallback((updates: Partial<T>) => {
  setWizardData(prev => ({ ...prev, ...updates }))
}, [])
```

#### 3.2.3 完成处理

```typescript
// 使用 useEffect 避免在渲染期间更新父组件
useEffect(() => {
  if (isCompleted) {
    setNavigationHistory([])  // 清理历史
    onComplete(wizardData)    // 回调通知
  }
}, [isCompleted, wizardData, onComplete])
```

### 3.3 数据结构

#### 3.3.1 内部状态

```typescript
interface WizardInternalState<T> {
  currentStepIndex: number     // 当前步骤索引
  wizardData: T                // 用户数据
  isCompleted: boolean         // 完成标记
  navigationHistory: number[]  // 导航历史栈
}
```

#### 3.3.2 上下文值

```typescript
interface WizardContextValue<T> {
  // 状态
  currentStepIndex: number
  totalSteps: number
  wizardData: T
  
  // 数据操作
  setWizardData: (data: T) => void
  updateWizardData: (updates: Partial<T>) => void
  
  // 导航操作
  goNext: () => void
  goBack: () => void
  goToStep: (index: number) => void
  cancel: () => void
  
  // UI 配置
  title?: string
  showStepCounter?: boolean
}
```

### 3.4 React Compiler 优化

所有组件均使用 React Compiler（`react/compiler-runtime`）进行编译优化：
- 使用 `_c(n)` 创建 memoization cache
- 使用 `Symbol.for("react.memo_cache_sentinel")` 作为缓存标记
- 自动比较依赖变化，避免不必要的重渲染

---

## 4. 关键代码路径与文件引用

### 4.1 组件文件结构

```
src/components/wizard/
├── index.ts                    # 公共 API 导出
├── useWizard.ts               # Hook 实现
├── WizardProvider.tsx         # Provider 组件
├── WizardDialogLayout.tsx     # 对话框布局
└── WizardNavigationFooter.tsx # 导航页脚
```

### 4.2 关键代码路径

#### 4.2.1 入口导出 (`index.ts`)

```typescript
export type {
  WizardContextValue,
  WizardProviderProps,
  WizardStepComponent,
} from './types.js'
export { useWizard } from './useWizard.js'
export { WizardDialogLayout } from './WizardDialogLayout.js'
export { WizardNavigationFooter } from './WizardNavigationFooter.js'
export { WizardProvider } from './WizardProvider.js'
```

#### 4.2.2 useWizard Hook (`useWizard.ts`)

```typescript
export function useWizard<T extends Record<string, unknown> = Record<string, unknown>>(): WizardContextValue<T> {
  const context = useContext(WizardContext) as WizardContextValue<T> | null
  if (!context) {
    throw new Error('useWizard must be used within a WizardProvider')
  }
  return context
}
```

#### 4.2.3 WizardDialogLayout (`WizardDialogLayout.tsx`)

关键逻辑：
- 从 `useWizard()` 获取当前步骤索引、总步骤数、标题
- 构建标题后缀：`(${currentStepIndex + 1}/${totalSteps})`
- 渲染 `Dialog` 组件，传入 `onCancel={goBack}`
- 默认颜色主题：`suggestion`

#### 4.2.4 WizardNavigationFooter (`WizardNavigationFooter.tsx`)

默认快捷键提示：
- `↑↓` - navigate
- `Enter` - select
- `Esc` (可配置) - go back

同时集成 `useExitOnCtrlCDWithKeybindings()` 处理 Ctrl+C/D 退出。

### 4.3 使用方代码路径

主要使用方：`src/components/agents/new-agent-creation/`

```
src/components/agents/new-agent-creation/
├── CreateAgentWizard.tsx      # 向导主入口
├── types.ts                   # AgentWizardData 类型
└── wizard-steps/
    ├── LocationStep.tsx       # 步骤 1: 选择位置
    ├── MethodStep.tsx         # 步骤 2: 选择创建方式
    ├── GenerateStep.tsx       # 步骤 3: AI 生成
    ├── TypeStep.tsx           # 步骤 4: 输入类型
    ├── PromptStep.tsx         # 步骤 5: 配置提示词
    ├── DescriptionStep.tsx    # 步骤 6: 添加描述
    ├── ToolsStep.tsx          # 步骤 7: 选择工具
    ├── ModelStep.tsx          # 步骤 8: 选择模型
    ├── ColorStep.tsx          # 步骤 9: 选择颜色
    ├── MemoryStep.tsx         # 步骤 10: 配置记忆（可选）
    ├── ConfirmStep.tsx        # 步骤 11: 确认
    └── ConfirmStepWrapper.tsx # 确认步骤包装器
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖

| 依赖模块 | 路径 | 用途 |
|----------|------|------|
| useExitOnCtrlCDWithKeybindings | `src/hooks/useExitOnCtrlCDWithKeybindings.ts` | Ctrl+C/D 退出处理 |
| Dialog | `src/components/design-system/Dialog.tsx` | 对话框基础组件 |
| Byline | `src/components/design-system/Byline.tsx` | 行内元素分隔 |
| KeyboardShortcutHint | `src/components/design-system/KeyboardShortcutHint.tsx` | 快捷键提示 |
| ConfigurableShortcutHint | `src/components/ConfigurableShortcutHint.tsx` | 可配置快捷键 |
| Theme | `src/utils/theme.ts` | 颜色主题类型 |
| ink (Box, Text) | `src/ink.js` | TUI 渲染组件 |

### 5.2 依赖详情

#### 5.2.1 useExitOnCtrlCDWithKeybindings

```typescript
// 组合 useExitOnCtrlCD 和 useKeybindings
export function useExitOnCtrlCDWithKeybindings(
  onExit?: () => void,
  onInterrupt?: () => boolean,
  isActive?: boolean,
): ExitState

interface ExitState {
  pending: boolean  // 是否等待第二次按键确认
  keyName: string   // 按键名称（如 "Ctrl+C"）
}
```

#### 5.2.2 Dialog 组件

```typescript
interface DialogProps {
  title: React.ReactNode
  subtitle?: React.ReactNode
  children: React.ReactNode
  onCancel: () => void
  color?: keyof Theme
  hideInputGuide?: boolean
  hideBorder?: boolean
  inputGuide?: (exitState: ExitState) => React.ReactNode
  isCancelActive?: boolean
}
```

#### 5.2.3 主题系统

```typescript
type Theme = {
  suggestion: string      // WizardDialogLayout 默认颜色
  permission: string      // Dialog 默认颜色
  // ... 其他颜色定义
}
```

### 5.3 外部交互

#### 5.3.1 与 Agent 创建流程的交互

```typescript
// CreateAgentWizard.tsx 中的使用
<WizardProvider
  steps={steps}
  initialData={{}}
  onComplete={handleComplete}
  onCancel={onCancel}
  title="Create new agent"
  showStepCounter={false}
/>
```

步骤数组动态构建：
- 基础步骤：LocationStep, MethodStep, GenerateStep, ...
- 条件步骤：TypeStep（依赖 existingAgents）、ToolsStep（依赖 tools）
- 可选步骤：MemoryStep（仅当 isAutoMemoryEnabled() 为 true）

#### 5.3.2 步骤组件与 Wizard 的交互

```typescript
// 典型步骤组件模式
function SomeStep() {
  const { goNext, goBack, updateWizardData, wizardData, cancel } = useWizard<AgentWizardData>()
  
  const handleSubmit = (value: string) => {
    updateWizardData({ field: value })
    goNext()
  }
  
  return (
    <WizardDialogLayout subtitle="Step Title" footerText={...}>
      {/* 步骤内容 */}
    </WizardDialogLayout>
  )
}
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 类型定义缺失

**风险**：`types.ts` 文件在编译后不存在，类型定义仅存在于源映射中。
- 影响：IDE 类型提示可能不完整
- 缓解：从源映射恢复的 TypeScript 源码已包含类型定义

#### 6.1.2 历史栈内存泄漏

**风险**：`navigationHistory` 数组在极端情况下可能无限增长（如循环跳转）。
- 当前实现：无最大长度限制
- 影响：长时间运行的向导可能占用过多内存

#### 6.1.3 非线性流程复杂性

**风险**：`goToStep` 和 `goBack` 的组合可能导致意外的历史状态。
- 场景：A → B → C → goToStep(A) → goBack()
- 行为：返回到 C（而非 B），因为历史栈记录了 [B, C, A]

### 6.2 边界情况

| 场景 | 行为 | 说明 |
|------|------|------|
| 空步骤数组 | 渲染 null | Provider 返回 null |
| 步骤索引越界 | 静默处理 | goToStep 检查边界条件 |
| 重复完成 | 无重复回调 | isCompleted 状态防止重复 |
| 快速连续导航 | 正常处理 | React state 更新队列保证顺序 |
| 取消时无回调 | 静默处理 | onCancel?.() 可选链调用 |

### 6.3 改进建议

#### 6.3.1 功能增强

1. **历史栈限制**
   ```typescript
   // 建议添加最大历史深度
   const MAX_HISTORY_DEPTH = 50
   setNavigationHistory(prev => 
     [...prev, currentStepIndex].slice(-MAX_HISTORY_DEPTH)
   )
   ```

2. **步骤验证**
   ```typescript
   // 建议添加步骤级验证
   interface WizardStep {
     component: WizardStepComponent
     validate?: (data: T) => boolean | string
     canSkip?: (data: T) => boolean
   }
   ```

3. **进度持久化**
   ```typescript
   // 建议支持本地存储恢复
   useEffect(() => {
     localStorage.setItem('wizard_state', JSON.stringify({
       currentStepIndex, wizardData, navigationHistory
     }))
   }, [currentStepIndex, wizardData, navigationHistory])
   ```

#### 6.3.2 代码质量

1. **类型定义文件**
   - 建议将类型定义从源映射提取到独立的 `types.ts` 文件
   - 便于其他模块引用和 IDE 类型提示

2. **单元测试**
   - 当前无测试覆盖
   - 建议添加：
     - 导航逻辑测试（goNext, goBack, goToStep）
     - 历史栈行为测试
     - 数据更新测试
     - 边界条件测试

3. **文档完善**
   - 添加 JSDoc 注释
   - 提供使用示例
   - 说明非线性流程的最佳实践

#### 6.3.3 性能优化

1. **大数据优化**
   ```typescript
   // 建议对大数据使用immer或分片更新
   import produce from 'immer'
   const updateWizardData = useCallback((updater: (draft: T) => void) => {
     setWizardData(prev => produce(prev, updater))
   }, [])
   ```

2. **渲染优化**
   - 当前已使用 React Compiler
   - 可考虑对步骤组件使用 `React.memo`

### 6.4 架构建议

1. **状态管理解耦**
   - 当前：状态与 UI 耦合在 WizardProvider
   - 建议：提取 `useWizardState` Hook，支持外部状态管理

2. **插件化步骤**
   - 当前：步骤数组静态构建
   - 建议：支持动态注册/注销步骤，便于扩展

---

## 附录：完整类型定义

```typescript
// types.ts（建议添加）
import type { ReactNode, ComponentType } from 'react'

export type WizardStepComponent = (() => ReactNode) | ComponentType

export interface WizardContextValue<T extends Record<string, unknown> = Record<string, unknown>> {
  currentStepIndex: number
  totalSteps: number
  wizardData: T
  setWizardData: (data: T) => void
  updateWizardData: (updates: Partial<T>) => void
  goNext: () => void
  goBack: () => void
  goToStep: (index: number) => void
  cancel: () => void
  title?: string
  showStepCounter?: boolean
}

export interface WizardProviderProps<T extends Record<string, unknown> = Record<string, unknown>> {
  steps: WizardStepComponent[]
  initialData?: T
  onComplete: (data: T) => void
  onCancel?: () => void
  children?: ReactNode
  title?: string
  showStepCounter?: boolean
}
```

---

*文档生成时间：2026-03-31*
*研究范围：src/components/wizard 及其调用方*
*执行器：kimi (k2p5)*
