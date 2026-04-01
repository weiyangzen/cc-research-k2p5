# Research: src/commands/compact/compact.ts

## 场景与职责

本文件是 `/compact` 命令的核心实现模块，负责处理用户手动触发的对话压缩（compaction）请求。它是 Claude Code 上下文管理系统的关键入口点，当对话历史过长接近模型上下文窗口限制时，通过智能 summarization 减少 token 使用量。

**主要职责：**
1. 处理用户手动发起的 `/compact [optional instructions]` 命令
2. 协调多种压缩策略的优先级执行（Session Memory → Reactive → Traditional）
3. 管理压缩前的消息预处理（microcompact、边界过滤）
4. 处理压缩后的状态清理和缓存重置
5. 提供用户反馈和进度通知

**调用场景：**
- 用户主动输入 `/compact` 或 `/compact [自定义指令]`
- 通过 BRIDGE_SAFE_COMMANDS 支持远程控制（移动端）触发
- 作为自动压缩（autoCompact）失败后的手动回退方案

---

## 功能点目的

### 1. 多层级压缩策略路由

文件实现了三层压缩策略的优先级路由：

| 策略 | 优先级 | 适用条件 | 特点 |
|------|--------|----------|------|
| Session Memory Compaction | 最高 | 无自定义指令 + feature flag 启用 | 零 API 调用，使用预提取的 session memory |
| Reactive Compaction | 中 | REACTIVE_COMPACT feature 启用 + isReactiveOnlyMode() | 响应式压缩，按需分组 summarization |
| Traditional Compaction | 最低 | 其他情况 | 传统 forked-agent 或 streaming 路径 |

### 2. 消息预处理与边界处理

```typescript
messages = getMessagesAfterCompactBoundary(messages)
```

- 过滤掉已被 snip/compact 的旧消息（REPL 保留用于 UI 滚动但不应参与 summarization）
- 确保压缩模型不会总结已被有意移除的内容

### 3. Microcompact 前置优化

```typescript
const microcompactResult = await microcompactMessages(messages, context)
```

在主要 summarization 之前，先通过 microcompact 清理工具结果，减少待总结的 token 数量。

### 4. 缓存参数构建

```typescript
async function getCacheSharingParams(...)
```

构建 `CacheSafeParams`，用于：
- Forked agent 路径：与主对话共享 prompt cache
- 包含 system prompt、user context、system context、tool context

### 5. 响应式压缩路径 (compactViaReactive)

当 `REACTIVE_COMPACT` feature 启用且处于 reactive-only 模式时：
- 并发执行 PreCompact hooks 和 cache 参数构建
- 调用 `reactiveCompactOnPromptTooLong` 进行智能分组压缩
- 合并 hook 结果的用户显示消息

### 6. 结果展示与反馈

```typescript
function buildDisplayText(context, userDisplayMessage?): string
```

- 生成压缩成功的用户可见反馈
- 包含升级提示（context window upgrade）
- 显示展开快捷键提示（verbose 模式外）

---

## 具体技术实现

### 核心数据结构

```typescript
// 命令结果类型
LocalCommandResult = 
  | { type: 'text'; value: string }
  | { type: 'compact'; compactionResult: CompactionResult; displayText?: string }
  | { type: 'skip' }
```

### 关键流程

#### 主入口流程 (`call` 函数)

```
1. 获取消息列表并过滤 compact boundary 之前的消息
2. 检查消息非空
3. 提取自定义指令（args.trim()）
4. 尝试 Session Memory Compaction（如果无自定义指令）
   ├─ 成功：清理缓存、运行 post-compact cleanup、返回结果
   └─ 失败：继续下一步
5. 检查 Reactive-only 模式
   ├─ 启用：调用 compactViaReactive()
   └─ 禁用：继续传统路径
6. 传统压缩路径
   ├─ 运行 microcompactMessages() 预清理
   ├─ 调用 compactConversation() 执行主要压缩
   ├─ 重置 lastSummarizedMessageId
   ├─ 清理缓存和运行 cleanup
   └─ 返回结果
7. 错误处理与转换
```

#### Reactive 压缩流程 (`compactViaReactive`)

```
1. 设置进度回调和 SDK 状态
2. 并发执行：
   ├─ executePreCompactHooks() - 获取 hook 结果
   └─ getCacheSharingParams() - 构建缓存参数
3. 合并自定义指令与 hook 指令
4. 设置流式模式为 'requesting'
5. 调用 reactiveCompactOnPromptTooLong()
6. 处理结果状态（ok/aborted/too_few_groups/exhausted/error）
7. 成功后：
   ├─ 重置 lastSummarizedMessageId
   ├─ 运行 post-compact cleanup
   ├─ 抑制 compact 警告
   ├─ 清理用户上下文缓存
   └─ 合并 hook 显示消息
8. finally 块恢复状态
```

### 错误处理映射

| 原始错误 | 转换后消息 | 触发条件 |
|----------|------------|----------|
| abortController.signal.aborted | "Compaction canceled." | 用户取消 |
| ERROR_MESSAGE_NOT_ENOUGH_MESSAGES | "Not enough messages to compact." | 消息不足 |
| ERROR_MESSAGE_INCOMPLETE_RESPONSE | "Compaction interrupted..." | 响应不完整 |
| 其他 | "Error during compaction: ${error}" | 一般错误 |

### 关键依赖导入

```typescript
// 核心压缩服务
import { compactConversation, ... } from '../../services/compact/compact.js'

// 微压缩优化
import { microcompactMessages } from '../../services/compact/microCompact.js'

// Session Memory 压缩
import { trySessionMemoryCompaction } from '../../services/compact/sessionMemoryCompact.js'

// 后压缩清理
import { runPostCompactCleanup } from '../../services/compact/postCompactCleanup.js'

// Hooks 执行
import { executePreCompactHooks } from '../../utils/hooks.js'

// 响应式压缩（条件加载）
const reactiveCompact = feature('REACTIVE_COMPACT')
  ? require('../../services/compact/reactiveCompact.js')
  : null
```

---

## 关键代码路径与文件引用

### 直接依赖文件

| 文件路径 | 用途 |
|----------|------|
| `src/services/compact/compact.ts` | 核心压缩逻辑（compactConversation, partialCompactConversation） |
| `src/services/compact/microCompact.ts` | 微压缩优化（microcompactMessages） |
| `src/services/compact/sessionMemoryCompact.ts` | Session Memory 压缩策略 |
| `src/services/compact/postCompactCleanup.ts` | 压缩后状态清理 |
| `src/services/compact/compactWarningState.ts` | 压缩警告状态管理 |
| `src/utils/hooks.ts` | PreCompact/PostCompact hooks 执行 |
| `src/utils/forkedAgent.ts` | Forked agent 运行（cache sharing） |
| `src/bootstrap/state.ts` | markPostCompaction 状态标记 |
| `src/context.ts` | getUserContext, getSystemContext |
| `src/services/api/promptCacheBreakDetection.ts` | notifyCompaction 缓存断点通知 |
| `src/services/SessionMemory/sessionMemoryUtils.ts` | setLastSummarizedMessageId |

### 条件加载依赖

```typescript
// REACTIVE_COMPACT feature 控制
const reactiveCompact = feature('REACTIVE_COMPACT')
  ? (require('../../services/compact/reactiveCompact.js') as typeof import('../../services/compact/reactiveCompact.js'))
  : null
```

### 调用方

| 调用方 | 路径 |
|--------|------|
| 命令注册 | `src/commands/compact/index.ts` |
| 命令总线 | `src/commands.ts` (BRIDGE_SAFE_COMMANDS 包含 compact) |

---

## 依赖与外部交互

### Feature Flags

| Flag | 用途 |
|------|------|
| `REACTIVE_COMPACT` | 启用响应式压缩路径 |
| `PROMPT_CACHE_BREAK_DETECTION` | 启用缓存断点检测通知 |

### 环境变量

| 变量 | 用途 |
|------|------|
| `DISABLE_COMPACT` | 禁用 compact 命令（由 index.ts 检查） |

### 外部服务交互

1. **Analytics**: 通过 `logEvent` 记录压缩事件
2. **API**: 通过 `compactConversation` → `streamCompactSummary` 调用 Claude API
3. **Hooks**: 执行用户定义的 PreCompact/PostCompact hooks
4. **State Management**: 更新全局状态（lastSummarizedMessageId, userContext cache）

### 上下文交互 (ToolUseContext)

```typescript
interface ToolUseContext {
  abortController: AbortController
  getAppState(): AppState
  setStreamMode?(mode: 'requesting' | 'responding'): void
  setResponseLength?(updater: (length: number) => number): void
  onCompactProgress?(event: CompactProgressEvent): void
  setSDKStatus?(status: 'compacting' | null): void
  addNotification?(notification: Notification): void
  // ... 其他字段
}
```

---

## 风险、边界与改进建议

### 已知风险

1. **并发状态竞争**
   - `getUserContext.cache.clear()` 和 `runPostCompactCleanup()` 在多个代码路径重复调用
   - 子代理（subagent）compact 可能污染主线程状态（通过 `querySource` 检查缓解）

2. **Feature Flag 依赖**
   - `REACTIVE_COMPACT` 路径使用 `require()` 动态加载，可能延迟发现模块错误
   - `isReactiveOnlyMode()` 行为变化可能导致策略路由错误

3. **Session Memory 限制**
   - 不支持自定义指令（设计限制）
   - 依赖外部 session memory 提取完成（`waitForSessionMemoryExtraction`）

4. **错误处理粒度**
   - 所有非特定错误统一包装为 "Error during compaction: ${error}"
   - 可能丢失原始错误堆栈信息

### 边界条件

| 边界 | 处理 |
|------|------|
| messages.length === 0 | 抛出 "No messages to compact" |
| abortController 已取消 | 抛出 "Compaction canceled." |
| customInstructions 超长 | 直接传递，无长度检查 |
| reactiveCompact 返回非 ok | 映射到特定错误消息 |

### 改进建议

1. **代码结构**
   - 将策略路由逻辑（Session → Reactive → Traditional）提取为独立策略选择器
   - 统一错误处理，保留原始错误上下文

2. **可观测性**
   - 添加更细粒度的性能计时（各阶段耗时）
   - 记录策略选择决策原因

3. **健壮性**
   - 为 `customInstructions` 添加长度限制和验证
   - 添加 reactiveCompact 模块加载失败的优雅降级

4. **测试覆盖**
   - 三种策略的优先级交互测试
   - 错误路径和边界条件测试
   - 并发取消场景测试

5. **文档**
   - 三种压缩策略的决策流程图
   - Hook 结果合并规则文档
