# PermissionPromptToolResultSchema.ts 深度研究

## 场景与职责

`PermissionPromptToolResultSchema.ts` 是 Claude Code 权限系统的核心组件，负责处理 **SDK 权限提示工具 (Permission Prompt Tool)** 的结果验证和转换。该文件桥接了外部 SDK 主机（如 Claude Desktop）与内部权限决策系统，确保用户通过 UI 交互做出的权限决策能够正确地被解析、验证并应用到系统中。

### 核心职责
1. **Schema 定义与验证**: 使用 Zod 定义权限提示工具输入输出的类型安全 schema
2. **结果规范化**: 将 SDK 主机返回的权限决策转换为内部统一的 `PermissionDecision` 格式
3. **权限更新持久化**: 处理用户通过 UI 设置的权限规则更新（如"始终允许"）
4. **容错处理**: 对 SDK 主机可能发送的畸形数据进行优雅降级处理

---

## 功能点目的

### 1. 输入 Schema (`inputSchema`)
定义权限提示工具的输入参数：
- `tool_name`: 请求权限的工具名称
- `input`: 工具的输入参数（记录类型）
- `tool_use_id`: 可选的工具使用请求 ID（用于追踪）

### 2. 输出 Schema (`outputSchema`)
定义权限提示工具可能的返回结果，采用 discriminated union 区分两种行为：

#### Allow Result (`PermissionAllowResultSchema`)
- `behavior: 'allow'` - 允许执行
- `updatedInput` - 用户可能修改后的输入参数
- `updatedPermissions` - 用户选择的权限更新（如添加允许规则）
- `toolUseID` - 工具使用 ID
- `decisionClassification` - 决策分类（临时/永久/拒绝）

#### Deny Result (`PermissionDenyResultSchema`)
- `behavior: 'deny'` - 拒绝执行
- `message` - 拒绝原因消息
- `interrupt` - 是否中断当前操作
- `toolUseID` - 工具使用 ID
- `decisionClassification` - 决策分类

### 3. 决策分类字段 (`decisionClassificationField`)
支持三种用户决策类型：
- `user_temporary` - 本次会话临时允许
- `user_permanent` - 永久允许（添加到规则）
- `user_reject` - 拒绝

### 4. 结果转换函数 (`permissionPromptToolResultToPermissionDecision`)
核心转换逻辑：
1. 构建 `PermissionDecisionReason` 记录决策来源
2. **Allow 处理**:
   - 应用权限更新到应用状态
   - 持久化权限更新到设置
   - 处理移动端空输入回退（`{}` 视为使用原始输入）
3. **Deny + Interrupt 处理**:
   - 记录调试日志
   - 调用 `abortController.abort()` 中断操作

---

## 具体技术实现

### 关键数据结构

```typescript
// 输入类型
interface Input {
  tool_name: string
  input: Record<string, unknown>
  tool_use_id?: string
}

// 输出类型（联合类型）
type Output = 
  | { behavior: 'allow'; updatedInput: Record<string, unknown>; updatedPermissions?: PermissionUpdate[]; toolUseID?: string; decisionClassification?: DecisionClassification }
  | { behavior: 'deny'; message: string; interrupt?: boolean; toolUseID?: string; decisionClassification?: DecisionClassification }
```

### 关键流程

```
SDK Permission Prompt Tool Result
        ↓
[Zod Schema Validation] ← 使用 .catch() 容错
        ↓
permissionPromptToolResultToPermissionDecision()
        ↓
├─ behavior === 'allow'
│   ├─ 应用权限更新 → applyPermissionUpdates()
│   ├─ 持久化权限 → persistPermissionUpdates()
│   └─ 处理空输入回退（移动端兼容）
│
└─ behavior === 'deny' + interrupt
    └─ 调用 abortController.abort()
        ↓
返回 PermissionDecision
```

### 容错机制

1. **Malformed updatedPermissions 处理**:
   ```typescript
   .catch(ctx => {
     logForDebugging(`Malformed updatedPermissions from SDK host ignored: ${ctx.error.issues[0]?.message ?? 'unknown'}`, { level: 'warn' })
     return undefined
   })
   ```
   即使 SDK 发送了畸形的权限更新数据，也不会导致整个决策被拒绝。

2. **Malformed decisionClassification 处理**:
   使用 `.catch(undefined)` 将无效值回退为 `undefined`。

3. **移动端空输入兼容**:
   ```typescript
   const updatedInput = Object.keys(result.updatedInput).length > 0 ? result.updatedInput : input
   ```
   移动端从推送通知响应时没有原始工具输入，会发送 `{}`，此时回退到原始输入。

---

## 关键代码路径与文件引用

### 内部依赖

| 依赖 | 路径 | 用途 |
|------|------|------|
| `Tool`, `ToolUseContext` | `src/Tool.js` | 工具类型和上下文 |
| `lazySchema` | `src/utils/lazySchema.js` | 延迟加载 Zod schema |
| `logForDebugging` | `src/utils/debug.js` | 调试日志 |
| `PermissionDecision` 类型 | `src/utils/permissions/PermissionResult.js` | 权限决策类型 |
| `applyPermissionUpdates`, `persistPermissionUpdates` | `src/utils/permissions/PermissionUpdate.js` | 权限更新应用与持久化 |
| `permissionUpdateSchema` | `src/utils/permissions/PermissionUpdateSchema.js` | 权限更新 schema |

### 调用方

| 调用方 | 路径 | 场景 |
|--------|------|------|
| `structuredIO.ts` | `src/cli/structuredIO.ts` | CLI 结构化输出模式处理权限提示结果 |
| `print.ts` | `src/cli/print.ts` | 打印模式处理权限提示 |

### 类型定义源头

权限相关的核心类型定义已迁移至 `src/types/permissions.ts` 以打破循环依赖：
- `PermissionDecision`
- `PermissionDecisionReason`
- `PermissionAllowDecision`
- `PermissionAskDecision`
- `PermissionDenyDecision`
- `PermissionMetadata`
- `PermissionResult`

---

## 依赖与外部交互

### 与 PermissionUpdate 模块的交互

```typescript
// 应用权限更新到上下文
applyPermissionUpdates(context, updatedPermissions)

// 持久化权限更新到设置文件
persistPermissionUpdates(updatedPermissions)
```

### 与 AppState 的交互

通过 `ToolUseContext.setAppState` 更新应用状态：
```typescript
toolUseContext.setAppState(prev => ({
  ...prev,
  toolPermissionContext: applyPermissionUpdates(
    prev.toolPermissionContext,
    updatedPermissions,
  ),
}))
```

### 与 AbortController 的交互

当收到 `deny` + `interrupt` 时，通过 `toolUseContext.abortController.abort()` 中断当前操作流。

---

## 风险、边界与改进建议

### 安全风险

1. **Schema 宽松性风险**:
   - 使用 `.catch()` 容错可能导致某些畸形数据被静默忽略
   - 建议增加更严格的 SDK 版本兼容性检查

2. **权限更新原子性**:
   - `applyPermissionUpdates` 和 `persistPermissionUpdates` 是分开调用的
   - 如果应用成功但持久化失败，可能导致状态不一致

### 边界情况

1. **空对象输入处理**:
   - 代码明确处理了移动端 `{}` 的情况
   - 但如果 `updatedInput` 包含空字符串键或其他边缘情况，行为可能不一致

2. **AbortController 状态**:
   - 如果 `abortController` 已经被触发，再次调用 `abort()` 是安全的（无操作）
   - 但需要确保 `toolUseContext` 始终提供有效的 `abortController`

### 改进建议

1. **增强类型安全**:
   ```typescript
   // 考虑使用更精确的 branded types
   type ToolUseID = string & { __brand: 'ToolUseID' }
   ```

2. **事务性权限更新**:
   ```typescript
   // 建议将应用和持久化包装在事务中
   await transaction(async () => {
     applyPermissionUpdates(...)
     persistPermissionUpdates(...)
   })
   ```

3. **Metrics 收集**:
   - 添加对 SDK 主机响应时间的监控
   - 记录权限更新类型分布（临时/永久/拒绝）

4. **测试覆盖**:
   - 增加对畸形 `updatedPermissions` 的单元测试
   - 测试移动端 `{}` 输入场景
   - 测试 `interrupt` 场景的 abort 行为

5. **文档完善**:
   - SDK 主机开发者文档应明确说明 `updatedInput` 的语义
   - 说明 `decisionClassification` 的有效值和含义
