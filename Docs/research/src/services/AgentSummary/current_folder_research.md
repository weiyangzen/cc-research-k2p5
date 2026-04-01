# AgentSummary 服务研究文档

## 1. 场景与职责

### 1.1 定位
`AgentSummary` 是 Claude Code 中用于**后台子代理进度摘要**的周期性服务。它在 Coordinator 模式（多代理协作模式）下为后台运行的子代理生成简短的状态摘要，供 UI 展示。

### 1.2 核心职责
- **周期性摘要生成**：每 30 秒为后台子代理生成一次 3-5 词的进度摘要
- **UI 状态同步**：将摘要更新到 `AgentProgress` 对象，用于任务面板显示
- **Prompt Cache 共享**：利用父代理的缓存参数，避免重复计算开销
- **Fork 子代理支持**：通过 `runForkedAgent` 机制在隔离上下文中执行摘要查询

### 1.3 触发场景
1. **Coordinator 模式**：当子代理在后台异步运行时启用
2. **Fork Subagent 实验**：当 `isForkSubagentEnabled()` 返回 true 时启用
3. **SDK 进度摘要**：当 `getSdkAgentProgressSummariesEnabled()` 返回 true 时启用

---

## 2. 功能点目的

### 2.1 背景摘要功能
在 Coordinator 模式下，主代理可以启动多个子代理并行处理任务。用户需要一种方式快速了解每个子代理的当前工作状态，而不需要查看完整的对话记录。

### 2.2 摘要内容规范
摘要必须满足以下格式要求：
- **长度**：3-5 个词
- **时态**：现在进行时（-ing 形式）
- **内容**：具体文件名或函数名，而非分支名
- **示例**：
  - ✅ "Reading runAgent.ts"
  - ✅ "Fixing null check in validate.ts"
  - ❌ "Analyzed the branch diff"（过去时）
  - ❌ "Investigating the issue"（过于模糊）

### 2.3 去重机制
为避免重复生成相同的摘要，系统会：
- 保存上一次摘要 (`previousSummary`)
- 在 Prompt 中提示 "say something NEW"
- 要求模型基于最新动作生成新的描述

---

## 3. 具体技术实现

### 3.1 核心数据结构

#### 3.1.1 CacheSafeParams
```typescript
export type CacheSafeParams = {
  systemPrompt: SystemPrompt           // 系统提示词
  userContext: { [k: string]: string } // 用户上下文
  systemContext: { [k: string]: string } // 系统上下文
  toolUseContext: ToolUseContext       // 工具使用上下文
  forkContextMessages: Message[]       // Fork 上下文消息
}
```
这些参数必须与父代理的 API 请求完全一致，以确保 Prompt Cache 命中。

#### 3.1.2 AgentProgress
```typescript
export type AgentProgress = {
  toolUseCount: number
  tokenCount: number
  lastActivity?: ToolActivity
  recentActivities?: ToolActivity[]
  summary?: string  // AgentSummary 写入的字段
}
```

### 3.2 关键流程

#### 3.2.1 启动摘要服务
```typescript
export function startAgentSummarization(
  taskId: string,                    // 任务 ID
  agentId: AgentId,                  // 代理 ID
  cacheSafeParams: CacheSafeParams,  // 缓存安全参数
  setAppState: TaskContext['setAppState'],  // 状态更新函数
): { stop: () => void }
```

流程：
1. 从 `cacheSafeParams` 中移除 `forkContextMessages`（每次 tick 重新获取）
2. 初始化定时器，30 秒后首次执行 `runSummary()`
3. 返回 `stop` 函数用于停止摘要服务

#### 3.2.2 执行摘要循环
```typescript
async function runSummary(): Promise<void>
```

步骤：
1. **检查停止状态**：如果 `stopped` 为 true，直接返回
2. **获取对话记录**：调用 `getAgentTranscript(agentId)` 获取当前消息
3. **消息数量检查**：如果消息少于 3 条，跳过本次摘要
4. **清理消息状态**：调用 `filterIncompleteToolCalls()` 移除未完成的工具调用
5. **构建 Fork 参数**：使用当前消息构建 `CacheSafeParams`
6. **执行 Fork 查询**：调用 `runForkedAgent()` 生成摘要
7. **解析结果**：从返回的消息中提取文本摘要
8. **更新状态**：调用 `updateAgentSummary()` 更新 UI 状态
9. **调度下一次**：在 `finally` 块中调用 `scheduleNext()`

#### 3.2.3 Prompt 构建
```typescript
function buildSummaryPrompt(previousSummary: string | null): string
```

生成的 Prompt 示例：
```
Describe your most recent action in 3-5 words using present tense (-ing). Name the file or function, not the branch. Do not use tools.

Previous: "Reading runAgent.ts" — say something NEW.

Good: "Reading runAgent.ts"
Good: "Fixing null check in validate.ts"
...
```

### 3.3 工具调用控制

#### 3.3.1 工具禁用策略
```typescript
const canUseTool = async () => ({
  behavior: 'deny' as const,
  message: 'No tools needed for summary',
  decisionReason: { type: 'other' as const, reason: 'summary only' },
})
```

**关键点**：
- 通过 `canUseTool` 回调拒绝所有工具调用
- **不**通过 `tools:[]` 禁用（这会破坏 Cache Key 匹配）
- 保持工具定义在请求中，仅通过权限回调阻止执行

### 3.4 并发控制

#### 3.4.1 单次执行保证
- 每次 `runSummary()` 执行时创建新的 `AbortController`
- 完成后在 `finally` 块中清空 `summaryAbortController`
- 下次执行时创建新的控制器，避免重叠执行

#### 3.4.2 停止机制
```typescript
function stop(): void
```
- 设置 `stopped = true` 标志
- 清除定时器 `timeoutId`
- 中止正在进行的摘要请求 `summaryAbortController.abort()`

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件

| 文件路径 | 职责 |
|---------|------|
| `src/services/AgentSummary/agentSummary.ts` | 摘要服务主实现 |
| `src/utils/forkedAgent.ts` | Fork 代理执行框架 |
| `src/utils/sessionStorage.ts` | 代理对话记录存储与读取 |
| `src/tools/AgentTool/runAgent.ts` | 代理运行主逻辑，触发摘要服务 |
| `src/tasks/LocalAgentTask/LocalAgentTask.tsx` | 本地代理任务管理，更新摘要状态 |

### 4.2 调用链

#### 4.2.1 启动路径
```
AgentTool.tsx:call() 
  → runAgent() 
    → onCacheSafeParams callback
      → startAgentSummarization() [agentSummary.ts:46]
```

具体代码位置：
- `src/tools/AgentTool/AgentTool.tsx:852-856`（同步代理前台摘要）
- `src/tools/AgentTool/agentToolUtils.ts:543-551`（异步代理摘要）

#### 4.2.2 执行路径
```
startAgentSummarization()
  → scheduleNext() 
    → setTimeout(runSummary, 30_000)
      → runSummary()
        → getAgentTranscript() [sessionStorage.ts:4190]
        → filterIncompleteToolCalls() [runAgent.ts:866]
        → runForkedAgent() [forkedAgent.ts:489]
        → updateAgentSummary() [LocalAgentTask.tsx:359]
```

#### 4.2.3 停止路径
```
stop() 
  → clearTimeout(timeoutId)
  → summaryAbortController.abort()
```

### 4.3 关键常量

```typescript
const SUMMARY_INTERVAL_MS = 30_000  // 摘要间隔：30 秒
```

---

## 5. 依赖与外部交互

### 5.1 依赖模块

#### 5.1.1 上游依赖（被调用）
| 模块 | 功能 |
|------|------|
| `src/utils/forkedAgent.ts` | `runForkedAgent`, `CacheSafeParams` |
| `src/utils/sessionStorage.ts` | `getAgentTranscript` |
| `src/tools/AgentTool/runAgent.ts` | `filterIncompleteToolCalls` |
| `src/tasks/LocalAgentTask/LocalAgentTask.tsx` | `updateAgentSummary` |
| `src/utils/messages.ts` | `createUserMessage` |
| `src/utils/debug.ts` | `logForDebugging` |
| `src/utils/log.ts` | `logError` |

#### 5.1.2 下游依赖（调用方）
| 模块 | 调用位置 |
|------|---------|
| `src/tools/AgentTool/AgentTool.tsx` | 同步代理前台摘要启动 |
| `src/tools/AgentTool/agentToolUtils.ts` | 异步代理生命周期摘要启动 |

### 5.2 外部交互

#### 5.2.1 与 Fork 代理框架的交互
`AgentSummary` 是 `runForkedAgent` 的典型用例：
- 使用相同的 `CacheSafeParams` 确保 Cache 命中
- 在隔离上下文中执行（不干扰主代理）
- 通过 `skipTranscript: true` 避免记录摘要消息到对话历史

#### 5.2.2 与 UI 状态的交互
通过 `updateAgentSummary()` 将摘要写入 `AppState`：
```typescript
updateAgentSummary(taskId, summaryText, setAppState)
```

更新后的 `AgentProgress` 会被 UI 组件读取，显示在任务面板中。

#### 5.2.3 与 SDK 的交互
当 `getSdkAgentProgressSummariesEnabled()` 为 true 时，摘要还会通过 `emitTaskProgress` 发送到 SDK 消费者（如 VS Code 子代理面板）。

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 消息数量不足跳过
```typescript
if (!transcript || transcript.messages.length < 3) {
  // Not enough context yet — finally block will schedule next attempt
  return
}
```
**风险**：代理启动初期（<3 条消息）不会生成摘要，用户可能看到空白状态。

#### 6.1.2 API 错误消息处理
```typescript
if (msg.isApiErrorMessage) {
  logForDebugging(`[AgentSummary] Skipping API error message for ${taskId}`)
  continue
}
```
**风险**：如果摘要生成遇到 API 错误，会静默跳过，可能导致摘要更新延迟。

#### 6.1.3 Cache Key 不匹配
注释中明确警告：
```typescript
// DO NOT set maxOutputTokens here. The fork piggybacks on the main
// thread's prompt cache by sending identical cache-key params...
// Setting maxOutputTokens would clamp budget_tokens, creating a 
// thinking config mismatch that invalidates the cache.
```
**风险**：如果错误地修改了 `maxOutputTokens`，会导致 Cache 失效，增加 API 成本。

### 6.2 边界条件

#### 6.2.1 并发边界
- 摘要服务在 `runSummary()` 完成（而非启动）后才调度下一次执行
- 这防止了摘要请求的重叠执行，但可能导致 30s 间隔不精确

#### 6.2.2 停止边界
- `stop()` 函数设置 `stopped` 标志后，正在执行的 `runSummary()` 会在下一个检查点退出
- `summaryAbortController.abort()` 会中止正在进行的 API 请求

#### 6.2.3 消息过滤边界
- `filterIncompleteToolCalls` 会移除包含未完成工具调用的 Assistant 消息
- 如果代理正在执行多步骤工具调用，摘要可能基于不完整的状态

### 6.3 改进建议

#### 6.3.1 可配置间隔
当前间隔固定为 30 秒：
```typescript
const SUMMARY_INTERVAL_MS = 30_000
```
**建议**：根据代理复杂度或用户偏好动态调整间隔。

#### 6.3.2 摘要质量监控
当前仅在调试日志中记录摘要结果：
```typescript
logForDebugging(`[AgentSummary] Summary result for ${taskId}: ${summaryText}`)
```
**建议**：添加摘要质量指标（如长度检查、重复检测）到分析系统。

#### 6.3.3 错误恢复机制
当前错误处理仅记录日志：
```typescript
if (!stopped && e instanceof Error) {
  logError(e)
}
```
**建议**：实现指数退避重试，避免因临时 API 故障导致摘要服务中断。

#### 6.3.4 内存优化
`runSummary()` 每次执行都会加载完整的对话记录：
```typescript
const transcript = await getAgentTranscript(agentId)
```
**建议**：对于长对话，考虑只加载最近 N 条消息，减少内存和 I/O 开销。

### 6.4 测试建议

1. **单元测试**：
   - 验证 `buildSummaryPrompt` 生成正确的 Prompt 格式
   - 验证 `filterIncompleteToolCalls` 正确处理各种消息状态
   - 验证 `stop()` 正确中止正在进行的摘要请求

2. **集成测试**：
   - 验证摘要服务在代理生命周期内正确启动和停止
   - 验证摘要正确更新到 `AgentProgress`
   - 验证 Prompt Cache 命中（通过监控 API 调用成本）

3. **边界测试**：
   - 代理快速启动/停止时的行为
   - 消息数量不足时的跳过逻辑
   - API 错误时的恢复行为

---

## 7. 附录

### 7.1 相关配置项

| 配置 | 说明 |
|------|------|
| `CLAUDE_CODE_COORDINATOR_MODE` | 启用 Coordinator 模式 |
| `getSdkAgentProgressSummariesEnabled()` | SDK 进度摘要开关 |
| `isForkSubagentEnabled()` | Fork 子代理实验开关 |

### 7.2 日志标记

| 标记 | 含义 |
|------|------|
| `[AgentSummary] Timer fired for agent ${agentId}` | 摘要定时器触发 |
| `[AgentSummary] Skipping summary for ${taskId}: not enough messages` | 消息不足跳过 |
| `[AgentSummary] Forking for summary, ${cleanMessages.length} messages in context` | 开始 Fork 摘要 |
| `[AgentSummary] Summary result for ${taskId}: ${summaryText}` | 摘要结果 |
| `[AgentSummary] Stopping summarization for ${taskId}` | 停止摘要服务 |

### 7.3 版本历史

- **初始实现**：引入周期性后台摘要机制
- **Fork 子代理支持**：添加 `runForkedAgent` 集成以支持 Prompt Cache 共享
- **SDK 进度摘要**：添加 `getSdkAgentProgressSummariesEnabled` 门控
