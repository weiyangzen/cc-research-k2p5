# coordinatorHandler.ts 深度研究文档

## 1. 场景与职责

### 1.1 定位
`coordinatorHandler.ts` 是 Claude Code 权限处理系统的**协调器工作流处理器**，位于权限处理链路的中间层。它服务于**coordinator worker**（协调工作进程）的权限决策流程。

### 1.2 核心职责
- 为 coordinator worker 提供**顺序化**的自动化权限检查
- 先尝试 Permission Hooks（本地快速检查）
- 再尝试 Bash Classifier（AI 推理检查，仅 bash 命令）
- 如果自动化检查都未通过，返回 null 让调用方降级到交互式对话框

### 1.3 与其他 Handler 的关系
```
权限请求入口
    │
    ├─> coordinatorHandler.ts (本文件) ── coordinator worker 专用
    │       ├── 顺序执行 hooks → classifier
    │       └── 失败则返回 null (fall through)
    │
    ├─> swarmWorkerHandler.ts ── swarm worker 专用
    │       ├── 尝试 classifier
    │       └── 转发到 leader 审批
    │
    └─> interactiveHandler.ts ── 主代理/交互式处理
            ├── 显示 UI 对话框
            ├── 并行执行 hooks/classifier (race)
            ├── 支持 bridge (CCR) 审批
            └── 支持 channel (Telegram/iMessage) 审批
```

---

## 2. 功能点目的

### 2.1 顺序自动化检查流程

| 阶段 | 检查类型 | 目的 | 失败处理 |
|------|----------|------|----------|
| 1 | Permission Hooks | 本地规则快速匹配 | 继续下一阶段 |
| 2 | Bash Classifier | AI 判断命令安全性 | 返回 null，降级到对话框 |

### 2.2 与 Interactive Handler 的关键区别

| 特性 | coordinatorHandler | interactiveHandler |
|------|-------------------|-------------------|
| 执行模式 | 顺序 await | 并行 race |
| 用户交互 | 无 | 有 (UI 对话框) |
| 使用场景 | Coordinator Worker | Main Agent |
| 失败行为 | 返回 null (fall through) | 必须解决 (resolve) |

### 2.3 设计意图
Coordinator worker 通常运行在非交互环境（如后台任务、自动化流程），因此：
1. **不允许阻塞等待用户输入**
2. **优先自动化决策**
3. **无法自动化时优雅降级**

---

## 3. 具体技术实现

### 3.1 类型定义

```typescript
type CoordinatorPermissionParams = {
  ctx: PermissionContext           // 权限上下文
  pendingClassifierCheck?: PendingClassifierCheck  // 待处理的分类器检查
  updatedInput: Record<string, unknown> | undefined  // 更新后的输入
  suggestions: PermissionUpdate[] | undefined        // 权限建议
  permissionMode: string | undefined                 // 权限模式
}
```

### 3.2 核心函数流程

```typescript
async function handleCoordinatorPermission(
  params: CoordinatorPermissionParams,
): Promise<PermissionDecision | null>
```

**执行流程：**

```
开始
  │
  ▼
┌─────────────────────────┐
│ 1. 执行 Permission Hooks │
│    ctx.runHooks()       │
└─────────────────────────┘
  │
  ├─ 返回决策 ──> 直接返回结果 (allow/deny)
  │
  ▼ 返回 null
┌─────────────────────────┐
│ 2. 执行 Bash Classifier │
│    (feature gated)      │
│    ctx.tryClassifier()  │
└─────────────────────────┘
  │
  ├─ 返回决策 ──> 直接返回结果
  │
  ▼ 返回 null / 出错
┌─────────────────────────┐
│ 3. 降级到交互式处理     │
│    返回 null            │
└─────────────────────────┘
```

### 3.3 错误处理策略

```typescript
try {
  // 自动化检查...
} catch (error) {
  // 如果自动化检查意外失败，降级到对话框让用户手动决定
  if (error instanceof Error) {
    logError(error)
  } else {
    logError(new Error(`Automated permission check failed: ${String(error)}`))
  }
  // 关键：返回 null 让调用方显示对话框
  return null
}
```

**设计原则：**
- **Fail-open**: 自动化检查失败时不阻断，让用户有机会手动审批
- **日志记录**: 所有错误都被记录用于调试
- **非 Error 抛出**: 添加上下文前缀便于追踪

### 3.4 Feature Flag 控制

```typescript
const classifierResult = feature('BASH_CLASSIFIER')
  ? await ctx.tryClassifier?.(params.pendingClassifierCheck, updatedInput)
  : null
```

- `BASH_CLASSIFIER` feature flag 控制分类器是否启用
- 使用 `bun:bundle` 的 `feature()` 函数，支持编译时死代码消除

---

## 4. 关键代码路径与文件引用

### 4.1 调用链

```
调用方 (如 useCanUseTool.ts)
    │
    ▼
handleCoordinatorPermission()
    │
    ├──> ctx.runHooks() ───────────────┐
    │                                   ▼
    │                         src/utils/hooks.ts
    │                         executePermissionRequestHooks()
    │
    └──> ctx.tryClassifier() ──────────┐
                                        ▼
                              src/hooks/toolPermission/PermissionContext.ts
                              tryClassifier() 方法
                                        │
                                        ▼
                              src/tools/BashTool/bashPermissions.ts
                              awaitClassifierAutoApproval()
```

### 4.2 关键依赖文件

| 文件路径 | 作用 |
|----------|------|
| `src/hooks/toolPermission/PermissionContext.ts` | PermissionContext 类型定义和创建函数 |
| `src/types/permissions.ts` | PendingClassifierCheck, PermissionDecision 类型 |
| `src/utils/permissions/PermissionResult.ts` | PermissionDecision 类型定义 |
| `src/utils/permissions/PermissionUpdateSchema.ts` | PermissionUpdate 类型 |
| `src/utils/log.ts` | logError 函数 |

### 4.3 被调用位置

通过搜索 `handleCoordinatorPermission` 的引用，该函数主要在以下场景被调用：
- `src/hooks/useCanUseTool.ts` - 工具权限检查主入口
- 当检测到当前运行模式为 coordinator worker 时调用

---

## 5. 依赖与外部交互

### 5.1 输入依赖

| 依赖 | 来源 | 说明 |
|------|------|------|
| `PermissionContext` | 上层创建 | 包含 tool, input, queueOps 等上下文 |
| `pendingClassifierCheck` | 权限预检查阶段 | bash 命令的分类器检查元数据 |
| `permissionMode` | 应用状态 | 当前权限模式 (auto/ask/acceptEdits 等) |

### 5.2 外部交互

| 交互对象 | 交互方式 | 目的 |
|----------|----------|------|
| Permission Hooks | 调用 `ctx.runHooks()` | 本地规则匹配 |
| Bash Classifier | 调用 `ctx.tryClassifier()` | AI 安全判断 |
| 日志系统 | `logError()` | 错误记录 |

### 5.3 运行时特性

- **Bun 特性标志**: 使用 `bun:bundle` 的 `feature()` 进行条件编译
- **异步/等待**: 全异步流程，使用 async/await
- **无 React 依赖**: 纯逻辑函数，不依赖 React 生命周期

---

## 6. 风险、边界与改进建议

### 6.1 风险点

#### 风险 1: 自动化检查失败后的降级行为
- **描述**: 当 hooks 或 classifier 抛出异常时，函数返回 null 让调用方降级到交互式处理
- **潜在问题**: 如果 coordinator worker 运行在无交互环境，降级后的对话框可能永远无法得到响应
- **缓解**: 确保 coordinator worker 的部署环境要么完全信任自动化检查，要么有超时机制

#### 风险 2: Feature Flag 不一致
- **描述**: `BASH_CLASSIFIER` flag 在多处使用，如果配置不一致可能导致行为差异
- **示例**: coordinatorHandler 检查 flag，但 PermissionContext.ts 中的 tryClassifier 也检查

#### 风险 3: 顺序执行的延迟累积
- **描述**: hooks 和 classifier 顺序执行，如果两者都慢，累积延迟可能影响用户体验
- **对比**: interactiveHandler 采用并行 race 模式

### 6.2 边界条件

| 边界条件 | 行为 |
|----------|------|
| `ctx.runHooks()` 抛出异常 | 捕获异常，记录日志，继续尝试 classifier |
| `ctx.tryClassifier()` 抛出异常 | 捕获异常，记录日志，返回 null |
| `feature('BASH_CLASSIFIER')` 为 false | 跳过 classifier 检查，直接返回 null |
| `pendingClassifierCheck` 为 undefined | `tryClassifier` 返回 null |
| 非 Error 类型抛出 | 包装为 Error 并添加上下文前缀 |

### 6.3 改进建议

#### 建议 1: 添加超时机制
```typescript
// 当前实现没有超时，如果 hooks 或 classifier 挂起，会永远等待
// 建议添加超时控制
const hookResult = await Promise.race([
  ctx.runHooks(...),
  sleep(MAX_HOOKS_WAIT_MS).then(() => null)
])
```

#### 建议 2: 更明确的降级策略
当前返回 null 的语义不够明确，建议：
```typescript
// 当前
return null  // 调用方需要知道这意味着"降级到交互式"

// 建议
return { 
  type: 'fallthrough', 
  reason: 'automated_checks_failed',
  fallback: 'interactive'
}
```

#### 建议 3: 添加 metrics/telemetry
```typescript
// 记录各阶段耗时和成功率
logEvent('tengu_coordinator_permission', {
  hooksDurationMs,
  hooksResult: hookResult ? 'resolved' : 'null',
  classifierDurationMs,
  classifierResult: classifierResult ? 'resolved' : 'null',
  finalOutcome: 'automated' | 'fallthrough'
})
```

#### 建议 4: 考虑并行化
对于 coordinator worker，如果延迟敏感，可以考虑：
```typescript
// 当前：顺序执行
const hookResult = await ctx.runHooks(...)
if (hookResult) return hookResult
const classifierResult = await ctx.tryClassifier(...)
if (classifierResult) return classifierResult

// 优化：并行执行，但 hooks 优先级更高
const [hookResult, classifierResult] = await Promise.all([
  ctx.runHooks(...),
  ctx.tryClassifier(...)
])
// 如果 hooks 返回结果，优先使用；否则使用 classifier
```

### 6.4 测试建议

1. **单元测试**: 测试 hooks 返回结果、classifier 返回结果、两者都失败的情况
2. **异常测试**: 测试 hooks 抛出异常、classifier 抛出异常的处理
3. **Feature Flag 测试**: 测试 `BASH_CLASSIFIER` 开启和关闭时的行为
4. **集成测试**: 测试与 useCanUseTool.ts 的集成，确保降级链路正确

---

## 7. 总结

`coordinatorHandler.ts` 是一个**简洁但关键**的权限处理组件，它实现了 coordinator worker 的**自动化优先**权限决策策略。其核心设计哲学是：

1. **自动化优先**: 先尝试 hooks，再尝试 classifier
2. **优雅降级**: 自动化失败时不阻断，让调用方决定下一步
3. **错误容忍**: 任何阶段的错误都不应该阻断整个流程

理解这个 handler 的关键在于认识到 coordinator worker **不应该阻塞等待用户输入**，因此它的设计目标与 interactiveHandler 有本质区别。
