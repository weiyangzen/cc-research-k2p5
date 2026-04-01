# AsyncHookRegistry.ts 研究文档

## 场景与职责

`AsyncHookRegistry.ts` 是 Claude Code 中异步 Hook 执行的核心注册表模块。它负责管理所有正在运行的异步 Hook 进程的生命周期，包括注册、状态监控、结果收集和清理。

异步 Hook 是一种特殊的 Hook 类型，允许在后台执行长时间运行的任务而不会阻塞主流程。当 Hook 配置中设置了 `async: true` 或 `asyncRewake: true` 时，Hook 会以异步方式执行。

**核心职责：**
1. 维护异步 Hook 的全局注册表 (`pendingHooks` Map)
2. 跟踪 Hook 执行状态和超时
3. 定期检查并收集已完成的异步 Hook 结果
4. 处理 Hook 进程的清理和终止
5. 支持进度事件的发送（通过 `hookEvents.ts`）

## 功能点目的

### 1. PendingAsyncHook 类型定义

```typescript
export type PendingAsyncHook = {
  processId: string          // 唯一进程标识
  hookId: string            // Hook 实例标识
  hookName: string          // Hook 名称
  hookEvent: HookEvent | 'StatusLine' | 'FileSuggestion'
  toolName?: string         // 关联的工具名称
  pluginId?: string         // 关联的插件ID
  startTime: number         // 启动时间戳
  timeout: number           // 超时时间（毫秒）
  command: string           // 执行的命令
  responseAttachmentSent: boolean  // 结果是否已发送
  shellCommand?: ShellCommand      // Shell 命令实例
  stopProgressInterval: () => void // 停止进度轮询的函数
}
```

### 2. 主要功能函数

| 函数 | 目的 |
|------|------|
| `registerPendingAsyncHook` | 将新启动的异步 Hook 注册到全局注册表 |
| `getPendingAsyncHooks` | 获取所有未发送响应的待处理 Hook |
| `checkForAsyncHookResponses` | 核心轮询函数，检查所有 Hook 的完成状态 |
| `removeDeliveredAsyncHooks` | 批量移除已交付的 Hook |
| `finalizePendingAsyncHooks` | 应用关闭时强制终止所有待处理 Hook |
| `clearAllAsyncHooks` | 测试工具函数，清空所有 Hook |

## 具体技术实现

### 注册异步 Hook

```typescript
export function registerPendingAsyncHook({...}): void {
  const timeout = asyncResponse.asyncTimeout || 15000 // 默认15秒
  const stopProgressInterval = startHookProgressInterval({...})
  pendingHooks.set(processId, {
    processId, hookId, hookName, hookEvent,
    toolName, pluginId, command,
    startTime: Date.now(),
    timeout,
    responseAttachmentSent: false,
    shellCommand,
    stopProgressInterval,
  })
}
```

**关键流程：**
1. 解析超时配置（默认15秒）
2. 启动进度轮询定时器（每秒获取 stdout/stderr）
3. 将 Hook 信息存入全局 Map

### 检查异步 Hook 响应

```typescript
export async function checkForAsyncHookResponses(): Promise<...> {
  const hooks = Array.from(pendingHooks.values())
  const settled = await Promise.allSettled(
    hooks.map(async hook => {
      // 检查 shellCommand 状态
      if (hook.shellCommand.status === 'killed') {
        return { type: 'remove', processId: hook.processId }
      }
      if (hook.shellCommand.status !== 'completed') {
        return { type: 'skip' }
      }
      // 解析 JSON 输出
      for (const line of lines) {
        if (line.trim().startsWith('{')) {
          const parsed = jsonParse(line.trim())
          if (!('async' in parsed)) {
            response = parsed
            break
          }
        }
      }
      // 完成处理
      hook.responseAttachmentSent = true
      await finalizeHook(hook, exitCode, exitCode === 0 ? 'success' : 'error')
      return { type: 'response', processId, payload: {...} }
    })
  )
  // 处理结果，清理已完成 Hook
}
```

**关键流程：**
1. 获取所有待处理 Hook 的快照
2. 使用 `Promise.allSettled` 并行检查所有 Hook 状态
3. 对每个 Hook：
   - 检查 `shellCommand.status`（killed/completed/running）
   - 解析 stdout 中的 JSON 响应（跳过包含 `"async"` 的标记行）
   - 调用 `finalizeHook` 发送响应事件
4. 批量处理结果，从注册表中移除已完成 Hook
5. 如果 SessionStart Hook 完成，调用 `invalidateSessionEnvCache()`

### 最终化 Hook

```typescript
async function finalizeHook(
  hook: PendingAsyncHook,
  exitCode: number,
  outcome: 'success' | 'error' | 'cancelled',
): Promise<void> {
  hook.stopProgressInterval()
  const stdout = await hook.shellCommand?.taskOutput.getStdout() ?? ''
  const stderr = hook.shellCommand?.taskOutput.getStderr() ?? ''
  hook.shellCommand?.cleanup()
  emitHookResponse({ hookId, hookName, hookEvent, output, stdout, stderr, exitCode, outcome })
}
```

## 关键代码路径与文件引用

### 依赖关系

**导入依赖：**
- `src/entrypoints/agentSdkTypes.js` - HookEvent 类型定义
- `../debug.js` - `logForDebugging` 调试日志
- `../ShellCommand.js` - ShellCommand 类型
- `../sessionEnvironment.js` - `invalidateSessionEnvCache`
- `../slowOperations.js` - JSON 解析/序列化
- `./hookEvents.js` - 进度事件和响应事件发射

**被调用方：**
- `src/utils/hooks.ts` - 主要的 Hook 执行逻辑，调用 `registerPendingAsyncHook` 和 `checkForAsyncHookResponses`

### 关键数据结构

```typescript
// 全局注册表
const pendingHooks = new Map<string, PendingAsyncHook>()

// 响应类型
export type SyncHookJSONOutput = {
  hookSpecificOutput?: Record<string, unknown>
  // 其他字段...
}
```

## 依赖与外部交互

### 与 ShellCommand 的交互

`AsyncHookRegistry` 依赖 `ShellCommand` 对象来：
- 获取执行状态 (`shellCommand.status`)
- 获取 stdout/stderr 输出 (`taskOutput.getStdout()`, `taskOutput.getStderr()`)
- 清理资源 (`shellCommand.cleanup()`, `shellCommand.kill()`)

### 与 HookEvents 的交互

通过 `startHookProgressInterval` 和 `emitHookResponse` 发送事件：
- `started` - Hook 开始执行
- `progress` - 定期输出更新
- `response` - Hook 完成并返回结果

### 与会话环境的交互

当 `SessionStart` Hook 完成时，调用 `invalidateSessionEnvCache()` 使会话环境缓存失效。

## 风险、边界与改进建议

### 已知风险

1. **内存泄漏风险**
   - 如果 Hook 进程永不结束，会一直占用注册表条目
   - 虽然有超时机制，但默认15秒可能过长
   - 建议：添加更严格的默认超时，或实现 Hook 数量上限

2. **竞态条件**
   - `responseAttachmentSent` 标志在多个异步操作中可能被并发修改
   - 虽然使用 `Promise.allSettled` 隔离了失败，但仍需小心

3. **JSON 解析脆弱性**
   - 通过检查行是否以 `{` 开头来识别 JSON，可能误判
   - 如果输出包含多行 JSON 或嵌套结构，解析可能失败

### 边界情况

1. **超时处理**
   - 当前超时仅用于进度轮询，不强制终止进程
   - 实际进程终止由调用方控制

2. **大量 Hook 并发**
   - 使用 `Promise.allSettled` 确保单个 Hook 失败不影响其他
   - 但如果 Hook 数量过多，可能导致内存压力

3. **SessionStart 特殊处理**
   - 只有 SessionStart Hook 完成会触发环境缓存失效
   - 其他事件类型不会触发此行为

### 改进建议

1. **添加 Hook 数量限制**
   ```typescript
   const MAX_PENDING_HOOKS = 100
   if (pendingHooks.size >= MAX_PENDING_HOOKS) {
     // 拒绝新 Hook 或清理最旧的
   }
   ```

2. **改进 JSON 检测**
   - 使用更可靠的 JSON 检测机制，如尝试解析后验证
   - 支持多行 JSON 输出

3. **增强超时控制**
   - 实现强制终止超时的机制
   - 区分 "软超时"（警告）和 "硬超时"（强制终止）

4. **添加指标收集**
   - Hook 执行时间分布
   - 超时率统计
   - 内存使用监控

5. **改进错误处理**
   - 为不同类型的失败（超时、解析错误、进程错误）提供更详细的错误信息
