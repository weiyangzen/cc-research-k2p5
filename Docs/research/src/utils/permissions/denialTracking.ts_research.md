# denialTracking.ts 深度研究

## 场景与职责

`denialTracking.ts` 是 Claude Code 权限系统的**拒绝跟踪模块**，专门用于跟踪自动模式（Auto Mode）中分类器连续拒绝和总拒绝次数。当拒绝次数超过阈值时，系统会回退到传统的用户提示模式，防止分类器过度拒绝影响用户体验。

### 核心职责
1. **拒绝状态跟踪**: 跟踪连续拒绝次数和总拒绝次数
2. **阈值管理**: 定义最大连续拒绝和总拒绝阈值
3. **状态更新**: 提供记录拒绝和成功的函数
4. **回退决策**: 判断是否应该回退到用户提示

### 设计背景
自动模式使用 AI 分类器自动评估工具调用的安全性。但分类器可能：
- 过于保守，频繁拒绝安全操作
- 在特定场景下持续误判

为了避免用户被锁定在无法自动执行任何操作的状态，系统跟踪拒绝次数，在超过阈值时回退到传统提示模式，让用户可以手动批准。

---

## 功能点目的

### 1. 拒绝跟踪状态 (`DenialTrackingState`)
```typescript
export type DenialTrackingState = {
  consecutiveDenials: number  // 连续拒绝次数
  totalDenials: number        // 总拒绝次数
}
```

### 2. 阈值常量 (`DENIAL_LIMITS`)
```typescript
export const DENIAL_LIMITS = {
  maxConsecutive: 3,  // 最大连续拒绝 3 次
  maxTotal: 20,       // 最大总拒绝 20 次
} as const
```

**阈值含义**:
- **连续拒绝 3 次**: 分类器可能在当前上下文中过于保守
- **总拒绝 20 次**: 整个会话中分类器表现不佳

### 3. 状态创建 (`createDenialTrackingState`)
创建初始状态：
```typescript
export function createDenialTrackingState(): DenialTrackingState {
  return {
    consecutiveDenials: 0,
    totalDenials: 0,
  }
}
```

### 4. 记录拒绝 (`recordDenial`)
```typescript
export function recordDenial(state: DenialTrackingState): DenialTrackingState {
  return {
    ...state,
    consecutiveDenials: state.consecutiveDenials + 1,
    totalDenials: state.totalDenials + 1,
  }
}
```

### 5. 记录成功 (`recordSuccess`)
```typescript
export function recordSuccess(state: DenialTrackingState): DenialTrackingState {
  if (state.consecutiveDenials === 0) return state  // 优化：无变化时返回原状态
  return {
    ...state,
    consecutiveDenials: 0,  // 重置连续拒绝计数
  }
}
```

**注意**: 成功只重置**连续**拒绝计数，不影响总拒绝计数。

### 6. 回退检查 (`shouldFallbackToPrompting`)
```typescript
export function shouldFallbackToPrompting(state: DenialTrackingState): boolean {
  return (
    state.consecutiveDenials >= DENIAL_LIMITS.maxConsecutive ||
    state.totalDenials >= DENIAL_LIMITS.maxTotal
  )
}
```

---

## 具体技术实现

### 状态转换图

```
Initial State
    │ consecutiveDenials: 0
    │ totalDenials: 0
    ▼
┌─────────────┐     recordDenial      ┌─────────────┐
│   Normal    │ ─────────────────────→│  1st Denial │
│   State     │                       │  consecutive: 1  │
│             │ ←─────────────────────│  total: 1   │
└─────────────┘     recordSuccess     └─────────────┘
    ▲                                        │
    │                                        │ recordDenial
    │                                        ▼
    │                              ┌─────────────┐
    │                              │  2nd Denial │
    │                              │  consecutive: 2  │
    │                              │  total: 2   │
    │                              └─────────────┘
    │                                        │
    │                                        │ recordDenial
    │                                        ▼
    │                              ┌─────────────┐
    │                              │  3rd Denial │
    │                              │  consecutive: 3  │
    │                              │  total: 3   │
    │                              └─────────────┘
    │                                        │
    │                                        │ shouldFallbackToPrompting() === true
    │                                        ▼
    │                              ┌─────────────┐
    └─────────────────────────────│   Fallback  │
         recordSuccess            │   to Prompt │
                                  └─────────────┘
```

### 不可变更新模式

所有状态更新函数都返回新对象，遵循不可变数据模式：

```typescript
// 不可变更新
return {
  ...state,
  consecutiveDenials: state.consecutiveDenials + 1,
  totalDenials: state.totalDenials + 1,
}

// 优化：无变化时返回原引用
if (state.consecutiveDenials === 0) return state
```

### 使用模式

```typescript
// permissions.ts
import { createDenialTrackingState, recordDenial, recordSuccess, shouldFallbackToPrompting } from './denialTracking.js'

// 获取或创建拒绝跟踪状态
const denialState = context.localDenialTracking ?? appState.denialTracking ?? createDenialTrackingState()

// 分类器拒绝时
if (classifierResult.shouldBlock) {
  const newDenialState = recordDenial(denialState)
  persistDenialState(context, newDenialState)
  
  // 检查是否需要回退
  if (shouldFallbackToPrompting(newDenialState)) {
    return {
      ...result,
      decisionReason: {
        type: 'other',
        reason: 'Auto mode has denied too many actions. Falling back to manual approval.',
      },
    }
  }
  
  return {
    behavior: 'deny',
    decisionReason: { type: 'classifier', classifier: 'auto-mode', reason: classifierResult.reason },
    message: buildYoloRejectionMessage(classifierResult.reason),
  }
}

// 分类器允许时
const newDenialState = recordSuccess(denialState)
persistDenialState(context, newDenialState)
```

---

## 关键代码路径与文件引用

### 调用方

| 调用方 | 路径 | 场景 |
|--------|------|------|
| `permissions.ts` | `src/utils/permissions/permissions.ts` | 自动模式权限检查、拒绝跟踪更新 |

### 使用位置

```typescript
// permissions.ts
import {
  createDenialTrackingState,
  DENIAL_LIMITS,
  type DenialTrackingState,
  recordDenial,
  recordSuccess,
  shouldFallbackToPrompting,
} from './denialTracking.js'
```

### 状态持久化

```typescript
// permissions.ts
function persistDenialState(context: ToolUseContext, newState: DenialTrackingState): void {
  if (context.localDenialTracking) {
    // 异步子代理：直接修改本地状态
    Object.assign(context.localDenialTracking, newState)
  } else {
    // 主应用：通过 setAppState 更新
    context.setAppState(prev => {
      if (prev.denialTracking === newState) return prev
      return { ...prev, denialTracking: newState }
    })
  }
}
```

---

## 依赖与外部交互

### 模块依赖图

```
denialTracking.ts
    ← 无依赖（纯逻辑模块）
    ↓
permissions.ts
```

### 与应用状态的交互

```typescript
// AppState 中的拒绝跟踪状态
type AppState = {
  // ...
  denialTracking?: DenialTrackingState
  // ...
}

// 更新方式
context.setAppState(prev => ({
  ...prev,
  denialTracking: recordDenial(prev.denialTracking ?? createDenialTrackingState()),
}))
```

### 遥测集成

```typescript
// permissions.ts
logEvent('tengu_auto_mode_decision', {
  decision: 'blocked',
  consecutiveDenials: denialState.consecutiveDenials + 1,
  totalDenials: denialState.totalDenials + 1,
  // ...
})
```

---

## 风险、边界与改进建议

### 当前风险

1. **阈值硬编码**:
   - `maxConsecutive: 3` 和 `maxTotal: 20` 是经验值
   - 可能对某些用户场景过于严格或宽松

2. **总拒绝计数不重置**:
   - 总拒绝计数只增不减
   - 长会话中可能过早触发回退

3. **状态丢失**:
   - 状态只存在于内存中
   - 页面刷新后重置

4. **并发更新**:
   - 多个异步操作可能同时更新状态
   - 可能导致计数不准确

### 边界情况

1. **零拒绝状态**:
   ```typescript
   const state = createDenialTrackingState()
   recordSuccess(state) // 返回原状态（优化）
   ```

2. **阈值边界**:
   ```typescript
   const state = { consecutiveDenials: 3, totalDenials: 5 }
   shouldFallbackToPrompting(state) // true（等于阈值）
   
   const state2 = { consecutiveDenials: 2, totalDenials: 20 }
   shouldFallbackToPrompting(state2) // true（等于阈值）
   ```

3. **负值处理**:
   ```typescript
   // 如果状态被错误地设置为负值
   const state = { consecutiveDenials: -1, totalDenials: -5 }
   shouldFallbackToPrompting(state) // false（意外行为）
   ```

4. **大数值**:
   ```typescript
   // 如果计数器溢出
   const state = { consecutiveDenials: Infinity, totalDenials: Infinity }
   shouldFallbackToPrompting(state) // true
   ```

### 改进建议

1. **可配置阈值**:
   ```typescript
   // 从配置或功能标志读取
   export const DENIAL_LIMITS = {
     maxConsecutive: getFeatureValue('tengu_auto_mode_max_consecutive_denials') ?? 3,
     maxTotal: getFeatureValue('tengu_auto_mode_max_total_denials') ?? 20,
   } as const
   ```

2. **总拒绝计数衰减**:
   ```typescript
   export function recordSuccess(state: DenialTrackingState): DenialTrackingState {
     const newState = {
       ...state,
       consecutiveDenials: 0,
       // 每 5 次成功减少 1 次总拒绝（但不低于 0）
       totalDenials: Math.max(0, state.totalDenials - Math.floor((state.consecutiveDenials + 1) / 5)),
     }
     return newState
   }
   ```

3. **状态验证**:
   ```typescript
   export function validateDenialState(state: unknown): DenialTrackingState {
     if (
       typeof state === 'object' &&
       state !== null &&
       'consecutiveDenials' in state &&
       'totalDenials' in state &&
       typeof (state as DenialTrackingState).consecutiveDenials === 'number' &&
       typeof (state as DenialTrackingState).totalDenials === 'number' &&
       (state as DenialTrackingState).consecutiveDenials >= 0 &&
       (state as DenialTrackingState).totalDenials >= 0
     ) {
       return state as DenialTrackingState
     }
     return createDenialTrackingState()
   }
   ```

4. **持久化**:
   ```typescript
   export function persistDenialStateToStorage(state: DenialTrackingState): void {
     if (typeof localStorage !== 'undefined') {
       localStorage.setItem('claude:denialTracking', JSON.stringify(state))
     }
   }
   
   export function loadDenialStateFromStorage(): DenialTrackingState {
     if (typeof localStorage !== 'undefined') {
       const stored = localStorage.getItem('claude:denialTracking')
       if (stored) {
         return validateDenialState(JSON.parse(stored))
       }
     }
     return createDenialTrackingState()
   }
   ```

5. **结构化日志**:
   ```typescript
   export function recordDenial(state: DenialTrackingState, context?: { toolName: string; reason: string }): DenialTrackingState {
     const newState = {
       ...state,
       consecutiveDenials: state.consecutiveDenials + 1,
       totalDenials: state.totalDenials + 1,
     }
     
     logEvent('tengu_denial_recorded', {
       consecutiveDenials: newState.consecutiveDenials,
       totalDenials: newState.totalDenials,
       toolName: context?.toolName,
       reason: context?.reason,
       timestamp: Date.now(),
     })
     
     return newState
   }
   ```

6. **渐进式阈值**:
   ```typescript
   export function shouldFallbackToPrompting(state: DenialTrackingState): boolean {
     // 渐进式：连续拒绝阈值随总拒绝增加而降低
     const adjustedMaxConsecutive = Math.max(
       1,
       DENIAL_LIMITS.maxConsecutive - Math.floor(state.totalDenials / 10)
     )
     
     return (
       state.consecutiveDenials >= adjustedMaxConsecutive ||
       state.totalDenials >= DENIAL_LIMITS.maxTotal
     )
   }
   ```

7. **用户通知**:
   ```typescript
   export function getFallbackReason(state: DenialTrackingState): string {
     if (state.consecutiveDenials >= DENIAL_LIMITS.maxConsecutive) {
       return `Auto mode has denied ${state.consecutiveDenials} actions in a row. Switching to manual approval to ensure you stay in control.`
     }
     if (state.totalDenials >= DENIAL_LIMITS.maxTotal) {
       return `Auto mode has denied ${state.totalDenials} actions in this session. Switching to manual approval for better accuracy.`
     }
     return ''
   }
   ```

### 测试建议

1. **单元测试**:
   ```typescript
   describe('denialTracking', () => {
     it('creates initial state', () => {
       const state = createDenialTrackingState()
       expect(state.consecutiveDenials).toBe(0)
       expect(state.totalDenials).toBe(0)
     })
     
     it('increments on denial', () => {
       const state = createDenialTrackingState()
       const newState = recordDenial(state)
       expect(newState.consecutiveDenials).toBe(1)
       expect(newState.totalDenials).toBe(1)
     })
     
     it('resets consecutive on success', () => {
       const state = { consecutiveDenials: 2, totalDenials: 5 }
       const newState = recordSuccess(state)
       expect(newState.consecutiveDenials).toBe(0)
       expect(newState.totalDenials).toBe(5) // 不变
     })
     
     it('triggers fallback at consecutive threshold', () => {
       const state = { consecutiveDenials: 3, totalDenials: 5 }
       expect(shouldFallbackToPrompting(state)).toBe(true)
     })
     
     it('triggers fallback at total threshold', () => {
       const state = { consecutiveDenials: 0, totalDenials: 20 }
       expect(shouldFallbackToPrompting(state)).toBe(true)
     })
     
     it('does not trigger fallback below thresholds', () => {
       const state = { consecutiveDenials: 2, totalDenials: 19 }
       expect(shouldFallbackToPrompting(state)).toBe(false)
     })
   })
   ```

2. **集成测试**:
   - 测试与 `permissions.ts` 的集成
   - 测试状态持久化
   - 测试遥测事件发送

3. **边界测试**:
   - 测试极大值
   - 测试负值处理
   - 测试并发更新
