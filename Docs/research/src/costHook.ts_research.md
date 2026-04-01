# src/costHook.ts 研究文档

## 场景与职责

`src/costHook.ts` 是一个轻量级的 React Hook 模块，负责：

1. **成本摘要显示**：在进程退出时自动显示会话成本摘要
2. **成本状态持久化**：在进程退出时自动保存当前会话成本
3. **计费访问控制**：根据用户计费权限决定是否显示成本信息

该模块是成本跟踪功能的 UI 层入口，将成本跟踪与 React 生命周期绑定。

## 功能点目的

### 1. 成本摘要 Hook

**目的**：在组件挂载时注册进程退出回调，实现自动成本显示和持久化。

**实现逻辑**：
```typescript
export function useCostSummary(getFpsMetrics?: () => FpsMetrics | undefined): void {
  useEffect(() => {
    const f = () => {
      // 1. 检查计费访问权限
      if (hasConsoleBillingAccess()) {
        // 2. 输出成本摘要到 stdout
        process.stdout.write('\n' + formatTotalCost() + '\n')
      }
      
      // 3. 保存成本状态（无论权限如何都保存）
      saveCurrentSessionCosts(getFpsMetrics?.())
    }
    
    // 注册进程退出回调
    process.on('exit', f)
    
    // 清理函数
    return () => {
      process.off('exit', f)
    }
  }, [])
}
```

### 2. 计费权限控制

**目的**：仅对有权限的用户显示成本信息。

**权限检查**：
```typescript
import { hasConsoleBillingAccess } from './utils/billing.js'

if (hasConsoleBillingAccess()) {
  process.stdout.write('\n' + formatTotalCost() + '\n')
}
```

## 具体技术实现

### Hook 使用模式

```typescript
// 在顶层组件中使用
function App() {
  useCostSummary(getFpsMetrics)
  // ... 其他逻辑
}
```

**参数**：
- `getFpsMetrics?: () => FpsMetrics | undefined` - 可选的帧率指标获取函数

**副作用**：
- 组件挂载时注册 `process.on('exit', callback)`
- 组件卸载时移除监听器
- 进程退出时执行成本显示和保存

### 进程退出处理

```
process 'exit' 事件
    └── callback()
        ├── hasConsoleBillingAccess() → 权限检查
        │   └── 有权限 → formatTotalCost() → stdout
        └── saveCurrentSessionCosts(fpsMetrics) → 持久化
```

## 关键代码路径与文件引用

### 核心依赖

| 文件 | 用途 |
|------|------|
| `react` | `useEffect` Hook |
| `src/cost-tracker.ts` | `formatTotalCost`, `saveCurrentSessionCosts` |
| `src/utils/billing.ts` | `hasConsoleBillingAccess` |
| `src/utils/fpsTracker.ts` | `FpsMetrics` 类型 |

### 调用关系

```
React 组件 (如 main.tsx)
    └── useCostSummary(getFpsMetrics)
        ├── useEffect
        │   ├── process.on('exit', callback)
        │   └── return cleanup → process.off('exit', callback)
        └── callback on exit
            ├── hasConsoleBillingAccess()
            │   └── true → formatTotalCost() → stdout
            └── saveCurrentSessionCosts(getFpsMetrics?.())
```

## 依赖与外部交互

### 计费权限检查

```typescript
// src/utils/billing.ts
export function hasConsoleBillingAccess(): boolean {
  // 检查用户是否有 Console 计费访问权限
  // 通常基于用户类型、订阅状态等
}
```

### 成本跟踪集成

```typescript
// src/cost-tracker.ts
export function formatTotalCost(): string {
  // 生成格式化的成本摘要
  // 包含总成本、耗时、代码变更、各模型使用统计
}

export function saveCurrentSessionCosts(fpsMetrics?: FpsMetrics): void {
  // 将成本状态保存到项目配置
  // 用于会话恢复时的成本还原
}
```

## 风险、边界与改进建议

### 风险点

1. **进程退出时机**
   - `process.on('exit')` 事件不允许异步操作
   - `saveCurrentSessionCosts` 必须是同步操作或快速完成
   - 如果保存操作耗时过长，可能被强制终止

2. **多次注册**
   - 如果组件多次挂载/卸载，可能注册多个监听器
   - 虽然清理函数会移除，但快速重渲染时可能有竞态条件

3. **权限检查时机**
   - `hasConsoleBillingAccess()` 在进程退出时检查
   - 如果权限状态在会话期间变化，可能使用过期状态

4. **stdout 写入**
   - `process.stdout.write` 在进程退出时可能不完整
   - 大量成本数据可能被截断

### 边界情况

1. **无 FPS 指标**：`getFpsMetrics` 未提供时，保存操作跳过 FPS 数据
2. **权限变化**：会话期间权限变化，退出时以当前权限为准
3. **快速退出**：进程快速退出时，Hook 可能来不及注册
4. **异常退出**：进程崩溃时，`exit` 事件可能不触发

### 改进建议

1. **可靠性增强**
   - 考虑同时监听 `beforeExit` 事件处理异步保存
   - 添加 `SIGINT`/`SIGTERM` 信号处理
   - 使用 `process.exitCode` 检查确保保存完成

2. **性能优化**
   - 如果成本状态未变化，跳过保存操作
   - 添加防抖避免频繁注册/注销

3. **可观测性**
   - 添加日志记录保存成功/失败
   - 在 verbose 模式下显示保存详情

4. **测试覆盖**
   - 添加单元测试验证 Hook 行为
   - 测试进程退出时的回调执行
   - 模拟权限变化场景

5. **代码简化**
   - 当前实现非常简洁，保持现状即可
   - 如需扩展，考虑拆分为 `useCostDisplay` 和 `useCostPersistence`
