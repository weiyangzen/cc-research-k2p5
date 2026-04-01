# src/services/tools 目录深度研究文档

## 1. 场景与职责

### 1.1 模块定位

`src/services/tools` 是 Claude Code 工具执行系统的核心模块，负责协调和管理 AI 助手（Claude）所请求的工具调用（Tool Use）的完整生命周期。该模块位于架构的执行层，承上启下：

- **上游调用方**：`src/query.ts`（主查询循环）、`src/QueryEngine.ts`（查询引擎）、`src/tools/` 目录下的各类工具实现
- **下游依赖**：`src/Tool.ts`（工具定义）、`src/hooks/useCanUseTool.tsx`（权限检查）、`src/utils/hooks.ts`（钩子系统）、`src/utils/permissions/permissions.ts`（权限系统）

### 1.2 核心职责

1. **工具执行编排**：管理工具调用的并发/串行执行策略
2. **流式执行支持**：在工具调用流式传输时立即执行，无需等待完整消息
3. **权限检查集成**：在工具执行前后进行权限验证
4. **钩子生命周期**：触发 PreToolUse、PostToolUse、PostToolUseFailure 等钩子
5. **错误处理与恢复**：统一处理工具执行错误，支持兄弟工具取消机制
6. **进度报告**：向 UI 层报告工具执行进度

### 1.3 使用场景

| 场景 | 描述 |
|------|------|
| 交互式 REPL | 用户在终端与 Claude 对话，工具调用需要实时显示进度和结果 |
| 非交互式/SDK 模式 | 程序化调用 Claude Code，工具执行需要自动完成 |
| 并发工具执行 | 多个只读工具（如 Glob、Grep）可并行执行 |
| 流式响应 | 工具调用随 AI 响应流式到达，需要立即处理 |
| 子代理（Subagent） | 代理工具调用其他工具，需要独立的执行上下文 |

---

## 2. 功能点目的

### 2.1 StreamingToolExecutor（流式工具执行器）

**目的**：在工具调用随 AI 响应流式到达时，立即开始执行，无需等待完整消息。

**关键功能**：
- 支持并发安全工具的并行执行
- 非并发工具独占执行（保证顺序）
- 兄弟工具错误传播（Bash 错误取消其他并行工具）
- 流式回退时的工具丢弃机制
- 进度消息即时产出

**核心状态机**：
```
queued → executing → completed → yielded
```

### 2.2 toolExecution（工具执行核心）

**目的**：处理单个工具调用的完整生命周期，包括权限检查、钩子执行、实际调用和结果处理。

**关键功能**：
- 输入验证（Zod schema）
- 工具存在性检查（支持别名回退）
- MCP 工具特殊处理
- 权限决策解析（allow/deny/ask）
- 工具结果映射和存储
- 遥测和日志记录

### 2.3 toolOrchestration（工具编排）

**目的**：将多个工具调用分组为批次，决定并发或串行执行策略。

**关键功能**：
- 工具分区（partition）：按并发安全性分组
- 并发执行（concurrent）：多个只读工具并行
- 串行执行（serial）：写操作顺序执行
- 上下文修改器收集和应用

### 2.4 toolHooks（工具钩子）

**目的**：在工具执行前后运行用户定义的钩子（shell 命令、prompt、HTTP 请求等）。

**关键功能**：
- PreToolUse 钩子：权限决策、输入修改
- PostToolUse 钩子：结果后处理、额外上下文
- PostToolUseFailure 钩子：错误恢复、重试逻辑
- 钩子权限决策解析（与权限系统集成）

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 TrackedTool（被追踪的工具）

```typescript
type TrackedTool = {
  id: string                          // tool_use_id
  block: ToolUseBlock                 // 原始工具调用块
  assistantMessage: AssistantMessage  // 关联的助手消息
  status: ToolStatus                  // 执行状态
  isConcurrencySafe: boolean          // 是否可并发
  promise?: Promise<void>             // 执行 Promise
  results?: Message[]                 // 执行结果
  pendingProgress: Message[]          // 待处理的进度消息
  contextModifiers?: Array<(context: ToolUseContext) => ToolUseContext>
}
```

#### 3.1.2 MessageUpdateLazy（延迟消息更新）

```typescript
export type MessageUpdateLazy<M extends Message = Message> = {
  message: M
  contextModifier?: {
    toolUseID: string
    modifyContext: (context: ToolUseContext) => ToolUseContext
  }
}
```

#### 3.1.3 Tool 类型定义（来自 Tool.ts）

```typescript
export type Tool<
  Input extends AnyObject = AnyObject,
  Output = unknown,
  P extends ToolProgressData = ToolProgressData,
> = {
  name: string
  aliases?: string[]
  call: (args: z.infer<Input>, context: ToolUseContext, canUseTool: CanUseToolFn, ...) => Promise<ToolResult<Output>>
  inputSchema: Input
  isConcurrencySafe(input: z.infer<Input>): boolean
  isReadOnly(input: z.infer<Input>): boolean
  isDestructive?(input: z.infer<Input>): boolean
  interruptBehavior?(): 'cancel' | 'block'
  checkPermissions: (...) => Promise<PermissionResult>
  // ... 更多方法
}
```

### 3.2 关键流程

#### 3.2.1 流式工具执行流程（StreamingToolExecutor）

```
1. addTool(toolUseBlock, assistantMessage)
   └─ 解析工具定义
   └─ 检查并发安全性（isConcurrencySafe）
   └─ 加入 trackedTools 列表
   └─ 触发 processQueue()

2. processQueue()
   └─ 遍历 queued 状态的工具
   └─ 检查 canExecuteTool()（当前执行状态）
   └─ 如果可执行：executeTool(tool)
   └─ 如果不可执行且非并发安全：停止处理（保持顺序）

3. executeTool(tool)
   └─ 设置状态为 executing
   └─ 创建 toolAbortController（子控制器）
   └─ 调用 runToolUse()（实际执行）
   └─ 收集结果和进度
   └─ 设置状态为 completed
   └─ 触发 processQueue()（处理下一个）

4. getCompletedResults() / getRemainingResults()
   └─ 产出已完成的工具结果
   └─ 立即产出 pendingProgress
   └─ 标记 yielded 状态
```

#### 3.2.2 工具执行流程（runToolUse）

```
1. 查找工具定义（支持别名回退）
2. 检查 abortController 是否已取消
3. 调用 streamedCheckPermissionsAndCallTool()
   └─ 输入验证（Zod schema）
   └─ 构建 schemaNotSentHint（延迟工具）
   └─ 调用 validateInput()（工具特定验证）
   └─ 运行 PreToolUse 钩子
   └─ 解析权限决策（resolveHookPermissionDecision）
   └─ 如果权限被拒绝：返回错误结果
   └─ 如果权限通过：
      - 调用 tool.call()（实际执行工具）
      - 运行 PostToolUse 钩子
      - 处理工具结果
      - 遥测记录
4. 错误处理：
   └─ MCP 认证错误 → 更新客户端状态为 'needs-auth'
   └─ 其他错误 → 运行 PostToolUseFailure 钩子
```

#### 3.2.3 权限决策解析流程（resolveHookPermissionDecision）

```
输入：hookPermissionResult（来自 PreToolUse 钩子）

1. 如果 hook 返回 'allow'：
   └─ 检查是否需要用户交互（requiresUserInteraction）
   └─ 检查 requireCanUseTool 标志
   └─ 如果需要：调用 canUseTool()（正常权限流程）
   └─ 如果不需要：检查规则（deny/ask rules）
   └─ 如果规则通过：允许执行

2. 如果 hook 返回 'deny'：
   └─ 直接拒绝

3. 如果 hook 返回 'ask' 或无决策：
   └─ 调用 canUseTool()（正常权限流程，可能携带 forceDecision）
```

#### 3.2.4 工具编排流程（runTools）

```
1. partitionToolCalls()
   └─ 将工具调用分组为批次
   └─ 每个批次标记 isConcurrencySafe
   └─ 非并发工具单独成组

2. 遍历每个批次：
   如果 isConcurrencySafe：
      └─ 调用 runToolsConcurrently()
         └─ 使用 all() 并发执行（有并发上限）
   否则：
      └─ 调用 runToolsSerially()
         └─ 顺序执行，应用上下文修改器
```

### 3.3 协议与接口

#### 3.3.1 权限决策接口（PermissionDecision）

```typescript
type PermissionDecision<Input extends { [key: string]: unknown } = { [key: string]: unknown }> =
  | { behavior: 'allow'; updatedInput?: Input; decisionReason?: PermissionDecisionReason; ... }
  | { behavior: 'ask'; message: string; updatedInput?: Input; ... }
  | { behavior: 'deny'; message: string; decisionReason: PermissionDecisionReason; ... }
```

#### 3.3.2 CanUseToolFn 类型

```typescript
export type CanUseToolFn<Input extends Record<string, unknown> = Record<string, unknown>> = (
  tool: ToolType,
  input: Input,
  toolUseContext: ToolUseContext,
  assistantMessage: AssistantMessage,
  toolUseID: string,
  forceDecision?: PermissionDecision<Input>,
) => Promise<PermissionDecision<Input>>
```

#### 3.3.3 钩子结果类型（AggregatedHookResult）

```typescript
export type AggregatedHookResult = {
  message?: HookResultMessage
  blockingError?: HookBlockingError
  preventContinuation?: boolean
  stopReason?: string
  permissionBehavior?: PermissionResult['behavior']
  additionalContexts?: string[]
  updatedInput?: Record<string, unknown>
  updatedMCPToolOutput?: unknown
  retry?: boolean
  // ...
}
```

### 3.4 并发控制机制

#### 3.4.1 StreamingToolExecutor 并发控制

```typescript
private canExecuteTool(isConcurrencySafe: boolean): boolean {
  const executingTools = this.tools.filter(t => t.status === 'executing')
  return (
    executingTools.length === 0 ||
    (isConcurrencySafe && executingTools.every(t => t.isConcurrencySafe))
  )
}
```

**规则**：
- 如果没有工具在执行：任何工具都可以开始
- 如果有工具在执行：
  - 只有并发安全工具可以并行执行
  - 非并发工具必须等待所有执行中的工具完成

#### 3.4.2 toolOrchestration 并发控制

```typescript
async function* runToolsConcurrently(...): AsyncGenerator<MessageUpdateLazy, void> {
  yield* all(
    toolUseMessages.map(async function* (toolUse) { ... }),
    getMaxToolUseConcurrency(), // 默认 10
  )
}
```

使用 `all()` 辅助函数实现带并发上限的并行执行。

### 3.5 错误传播机制

#### 3.5.1 兄弟工具错误取消（Sibling Abort）

```typescript
// 当 Bash 工具出错时
if (tool.block.name === BASH_TOOL_NAME) {
  this.hasErrored = true
  this.erroredToolDescription = this.getToolDescription(tool)
  this.siblingAbortController.abort('sibling_error')
}
```

**机制**：
- Bash 错误会触发 `siblingAbortController.abort()`
- 所有正在执行的并行工具会收到取消信号
- 这些工具会生成合成错误消息（"Cancelled: parallel tool call errored"）
- 非 Bash 工具的错误不会触发兄弟取消

#### 3.5.2 流式回退丢弃（Streaming Fallback Discard）

```typescript
discard(): void {
  this.discarded = true
}
```

当流式响应需要回退（如模型切换）时，丢弃所有待处理和执行中的工具。

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件

| 文件 | 职责 | 关键导出 |
|------|------|----------|
| `StreamingToolExecutor.ts` | 流式工具执行管理 | `StreamingToolExecutor` 类 |
| `toolExecution.ts` | 单个工具执行逻辑 | `runToolUse()`, `checkPermissionsAndCallTool()` |
| `toolOrchestration.ts` | 多工具编排 | `runTools()`, `partitionToolCalls()` |
| `toolHooks.ts` | 工具钩子执行 | `runPreToolUseHooks()`, `runPostToolUseHooks()`, `resolveHookPermissionDecision()` |

### 4.2 关键代码路径

#### 4.2.1 流式执行入口

```
src/query.ts:query()
  └─> StreamingToolExecutor.addTool()
      └─> StreamingToolExecutor.processQueue()
          └─> StreamingToolExecutor.executeTool()
              └─> runToolUse()
                  └─> checkPermissionsAndCallTool()
                      └─> tool.call()
```

#### 4.2.2 批量执行入口

```
src/query.ts:query()
  └─> runTools()
      ├─> partitionToolCalls()
      ├─> runToolsConcurrently() / runToolsSerially()
          └─> runToolUse()
```

#### 4.2.3 权限检查入口

```
runToolUse()
  └─> streamedCheckPermissionsAndCallTool()
      ├─> runPreToolUseHooks()
      ├─> resolveHookPermissionDecision()
      │   └─> canUseTool (from useCanUseTool.tsx)
      │       └─> hasPermissionsToUseTool (from permissions.ts)
      └─> tool.call()
          └─> runPostToolUseHooks()
```

### 4.3 依赖文件

| 文件 | 用途 |
|------|------|
| `src/Tool.ts` | Tool 类型定义、buildTool 工厂函数 |
| `src/hooks/useCanUseTool.tsx` | CanUseToolFn 实现、权限检查 hook |
| `src/utils/permissions/permissions.ts` | hasPermissionsToUseTool 实现 |
| `src/utils/hooks.ts` | 钩子执行基础设施 |
| `src/utils/generators.ts` | all() 并发辅助函数 |
| `src/utils/stream.ts` | Stream 类（用于进度报告） |
| `src/types/permissions.ts` | PermissionDecision 类型定义 |

---

## 5. 依赖与外部交互

### 5.1 上游依赖（调用方）

```
src/query.ts
├── StreamingToolExecutor (流式执行)
└── runTools (批量执行)

src/QueryEngine.ts
└── runToolUse (直接工具执行)

src/tools/AgentTool/runAgent.ts
└── runToolUse (子代理工具执行)
```

### 5.2 下游依赖（被调用方）

```
src/services/tools/*
├── src/Tool.ts (工具定义)
├── src/hooks/useCanUseTool.tsx (权限检查)
├── src/utils/permissions/permissions.ts (权限逻辑)
├── src/utils/hooks.ts (钩子系统)
├── src/services/mcp/* (MCP 工具支持)
├── src/services/analytics/* (遥测)
└── src/utils/telemetry/* (链路追踪)
```

### 5.3 外部服务交互

| 服务 | 用途 | 文件 |
|------|------|------|
| Anthropic API | 工具分类器（auto mode） | `src/utils/permissions/permissions.ts` |
| MCP 服务器 | 外部工具执行 | `src/services/mcp/client.ts` |
| 遥测系统 | 事件记录 | `src/services/analytics/index.ts` |
| OTel 链路追踪 | 性能追踪 | `src/utils/telemetry/sessionTracing.ts` |

### 5.4 配置依赖

| 配置项 | 用途 |
|--------|------|
| `CLAUDE_CODE_MAX_TOOL_USE_CONCURRENCY` | 最大工具并发数（默认 10） |
| `TRANSCRIPT_CLASSIFIER` | 启用 auto mode 分类器 |
| `BASH_CLASSIFIER` | 启用 Bash 分类器 |
| `tengu_iron_gate_closed` | 分类器不可用时是否拒绝 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 并发安全风险

**风险**：`isConcurrencySafe` 判断依赖工具的自我声明，如果工具实现错误地声明为并发安全，可能导致数据竞争。

**缓解**：
- 默认 `isConcurrencySafe` 返回 `false`（buildTool 默认值）
- 写操作工具必须显式覆盖此行为

#### 6.1.2 兄弟取消误伤

**风险**：Bash 错误会取消所有并行工具，可能误伤无关的读操作。

**缓解**：
- 仅 Bash 工具触发兄弟取消
- 读操作工具（Glob、Grep、Read）通常快速完成，被影响概率低

#### 6.1.3 钩子执行超时

**风险**：PreToolUse 钩子默认超时 10 分钟，可能阻塞用户交互。

**缓解**：
- 支持异步钩子（async: true）后台执行
- 支持配置超时时间（timeout 字段）

#### 6.1.4 MCP 工具状态不一致

**风险**：MCP 认证错误时更新客户端状态，可能存在竞态条件。

**代码位置**：`toolExecution.ts:1601-1628`

### 6.2 边界情况

#### 6.2.1 流式回退时的工具状态

当流式响应需要回退（如模型切换）时：
- `discard()` 被调用
- 所有 queued 工具不会开始执行
- 所有 executing 工具会收到合成错误
- 已完成的工具结果会被忽略

#### 6.2.2 权限检查中断

用户在权限对话框显示时提交新消息：
- `abortController` 触发 'interrupt' 原因
- 根据工具的 `interruptBehavior` 决定：
  - `'cancel'`：工具停止，结果丢弃
  - `'block'`（默认）：工具继续执行

#### 6.2.3 上下文修改器应用

- 并发工具的上下文修改器**不生效**（设计限制）
- 串行工具的上下文修改器按顺序应用

### 6.3 改进建议

#### 6.3.1 增强并发控制

**建议**：引入更细粒度的并发控制，基于资源类型（文件系统、网络、Git 等）而非简单的布尔标志。

```typescript
// 可能的改进
type ResourceType = 'filesystem' | 'network' | 'git' | 'shell'
type ConcurrencyProfile = {
  allowedParallel: ResourceType[]
  exclusive: boolean
}
```

#### 6.3.2 优化兄弟取消策略

**建议**：
- 引入依赖图分析，只取消真正依赖失败工具的工具
- 或提供工具级别的 `cascadeCancel` 配置

#### 6.3.3 改进错误分类

**建议**：`classifyToolError` 函数目前依赖错误名称和代码，可以扩展为更结构化的错误类型系统。

#### 6.3.4 测试覆盖

**现状**：`src/services/tools` 目录目前没有专门的测试文件。

**建议**：
- 添加单元测试覆盖核心逻辑
- 模拟工具执行、权限检查、钩子执行
- 测试并发场景和边界情况

#### 6.3.5 代码简化

**建议**：`toolExecution.ts` 超过 1700 行，可以考虑：
- 将遥测相关代码提取到单独模块
- 将 MCP 特殊处理提取到 MCP 工具包装器
- 将权限决策逻辑进一步解耦

#### 6.3.6 文档完善

**建议**：
- 添加工具执行流程的序列图
- 明确并发安全性契约
- 记录钩子执行顺序和优先级

---

## 7. 附录

### 7.1 工具执行状态转换图

```
┌─────────┐    addTool()    ┌─────────┐
│  init   │ ──────────────> │ queued  │
└─────────┘                 └────┬────┘
                                 │
                    processQueue │ canExecute
                                 ▼
                          ┌───────────┐
                          │ executing │
                          └─────┬─────┘
                                │
              ┌─────────────────┼─────────────────┐
              │                 │                 │
              ▼                 ▼                 ▼
        ┌──────────┐     ┌──────────┐     ┌──────────┐
        │completed │     │  error   │     │discarded │
        │(success) │     │(sibling) │     │(fallback)│
        └────┬─────┘     └────┬─────┘     └────┬─────┘
             │                │                │
             ▼                ▼                ▼
        ┌──────────┐     ┌──────────┐     ┌──────────┐
        │ yielded  │     │ yielded  │     │ yielded  │
        │(results) │     │(error)   │     │(discard) │
        └──────────┘     └──────────┘     └──────────┘
```

### 7.2 权限决策优先级

1. 已取消（abort）→ 返回取消消息
2. Hook 返回 'deny' → 拒绝
3. Hook 返回 'allow' + 规则检查 → 可能拒绝/询问
4. 正常权限流程（canUseTool）
   - 自动模式分类器
   - 交互式权限对话框
   - 无头模式自动拒绝

### 7.3 钩子执行顺序

```
PreToolUse
├── 并行执行所有匹配的钩子
├── 收集权限决策、输入修改、阻塞错误
└── 解析最终决策

Tool.call()
└── 实际工具执行

PostToolUse
├── 并行执行所有匹配的钩子
├── 收集结果修改、额外上下文、阻塞错误
└── 应用到最终结果

PostToolUseFailure（仅在出错时）
├── 并行执行所有匹配的钩子
├── 收集重试建议、额外上下文
└── 返回错误结果
```
