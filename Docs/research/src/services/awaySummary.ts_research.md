# awaySummary.ts 深度研究文档

## 场景与职责

`awaySummary.ts` 是 Claude Code CLI 的**会话恢复摘要生成服务**，负责在用户离开终端一段时间后返回时，自动生成简洁的会话摘要。该功能被称为 "While You Were Away"（当你离开时）特性。

### 核心场景
1. **终端失焦检测**：当用户终端失焦超过 5 分钟后重新获得焦点
2. **会话上下文恢复**：帮助用户快速了解之前的对话状态和下一步任务
3. **智能摘要生成**：使用轻量级 AI 模型生成 1-3 句话的会话回顾

### 职责边界
- 仅生成文本摘要，不处理 UI 渲染
- 不直接监听终端焦点事件（由调用方 `useAwaySummary.ts` 处理）
- 不持久化存储摘要内容

---

## 功能点目的

### 1. 会话摘要生成 (`generateAwaySummary`)
**目的**：在用户返回终端时提供上下文连续性，避免用户需要手动滚动查看历史消息。

**触发条件**：
- 终端失焦超过 5 分钟（`BLUR_DELAY_MS = 5 * 60_000`）
- 当前没有正在进行的 AI 回复
- 自上次用户消息以来没有生成过摘要

**摘要内容要求**：
- 1-3 句简短描述
- 首句说明高级任务（正在构建/调试什么）
- 次句说明具体下一步
- 跳过状态报告和提交记录

### 2. 消息窗口截断
**目的**：避免在大型会话中因提示过长导致 API 错误。

**实现**：仅使用最近 30 条消息（`RECENT_MESSAGE_WINDOW = 30`），约等于 15 轮对话交换。

---

## 具体技术实现

### 关键流程

```
调用方 (useAwaySummary.ts)
    ↓
检测终端失焦 5 分钟
    ↓
generateAwaySummary(messages, signal)
    ├── 检查消息非空
    ├── 获取 Session Memory 内容
    ├── 截取最近 30 条消息
    ├── 添加系统提示词 (buildAwaySummaryPrompt)
    ├── 调用轻量级模型 (queryModelWithoutStreaming)
    └── 返回摘要文本或 null
```

### 数据结构

```typescript
// 核心函数签名
export async function generateAwaySummary(
  messages: readonly Message[],
  signal: AbortSignal,
): Promise<string | null>
```

**Prompt 构建逻辑**：
```typescript
function buildAwaySummaryPrompt(memory: string | null): string {
  const memoryBlock = memory
    ? `Session memory (broader context):\n${memory}\n\n`
    : ''
  return `${memoryBlock}The user stepped away and is coming back. Write exactly 1-3 short sentences. Start by stating the high-level task — what they are building or debugging, not implementation details. Next: the concrete next step. Skip status reports and commit recaps.`
}
```

### API 调用配置

| 参数 | 值 | 说明 |
|------|-----|------|
| 模型 | `getSmallFastModel()` | 轻量级快速模型 |
| 流式 | 禁用 | `thinkingConfig: { type: 'disabled' }` |
| 工具 | 空数组 | 不需要工具调用 |
| 缓存 | 跳过写入 | `skipCacheWrite: true` |
| 查询源 | `'away_summary'` | 用于追踪和日志 |

### 错误处理策略

| 错误类型 | 处理方式 | 返回值 |
|----------|----------|--------|
| 消息为空 | 提前返回 | `null` |
| 用户中止 (`APIUserAbortError`) | 静默处理 | `null` |
| 信号中止 (`signal.aborted`) | 静默处理 | `null` |
| API 错误 | 记录调试日志 | `null` |
| 其他异常 | 记录调试日志 | `null` |

---

## 关键代码路径与文件引用

### 核心文件

| 文件路径 | 职责 |
|----------|------|
| `src/services/awaySummary.ts` | 摘要生成服务实现 |
| `src/hooks/useAwaySummary.ts` | React Hook，管理焦点检测和触发逻辑 |

### 依赖文件

| 文件路径 | 用途 |
|----------|------|
| `src/services/api/claude.ts` | `queryModelWithoutStreaming` API 调用 |
| `src/services/SessionMemory/sessionMemoryUtils.ts` | `getSessionMemoryContent` 获取会话记忆 |
| `src/utils/messages.ts` | `createUserMessage`, `getAssistantMessageText` |
| `src/utils/model/model.ts` | `getSmallFastModel` 获取轻量模型 |
| `src/utils/systemPromptType.ts` | `asSystemPrompt` 系统提示类型 |
| `src/utils/debug.ts` | `logForDebugging` 调试日志 |
| `src/Tool.ts` | `getEmptyToolPermissionContext` |

### 调用链

```
REPL.tsx
  └── useAwaySummary hook
        ├── subscribeTerminalFocus (焦点订阅)
        ├── 5分钟延迟检测
        └── generateAwaySummary
              ├── getSessionMemoryContent
              ├── queryModelWithoutStreaming
              │     └── 轻量级模型 API 调用
              └── createAwaySummaryMessage (返回结果)
```

---

## 依赖与外部交互

### 外部依赖

| 依赖 | 类型 | 说明 |
|------|------|------|
| `@anthropic-ai/sdk` | npm | `APIUserAbortError` 错误类型 |

### 内部服务依赖

```typescript
// API 层
import { queryModelWithoutStreaming } from './api/claude.js'

// 会话记忆
import { getSessionMemoryContent } from './SessionMemory/sessionMemoryUtils.js'

// 消息工具
import { createUserMessage, getAssistantMessageText } from '../utils/messages.js'

// 模型选择
import { getSmallFastModel } from '../utils/model/model.js'

// 系统提示
import { asSystemPrompt } from '../utils/systemPromptType.js'

// 调试
import { logForDebugging } from '../utils/debug.js'

// 工具权限
import { getEmptyToolPermissionContext } from '../Tool.js'
```

### 配置开关

该功能受两个配置控制：
1. **编译时特性开关**：`feature('AWAY_SUMMARY')` - Bun 编译时特性标志
2. **运行时功能开关**：`getFeatureValue_CACHED_MAY_BE_STALE('tengu_sedge_lantern', false)` - GrowthBook 功能标志

---

## 风险、边界与改进建议

### 已知风险

1. **API 调用成本**
   - 每次用户离开 5 分钟后返回都会触发一次 API 调用
   - 使用轻量级模型降低成本，但仍需考虑高频使用场景

2. **提示长度限制**
   - 虽然截断到 30 条消息，但在极端长消息场景下仍可能触发 "prompt too long"
   - 当前实现依赖 `RECENT_MESSAGE_WINDOW` 硬编码值

3. **竞态条件**
   - 用户快速切换焦点可能导致多个并发生成请求
   - 已通过 `AbortController` 和 `signal` 机制缓解

### 边界情况

| 场景 | 行为 |
|------|------|
| 空消息历史 | 返回 `null`，不生成摘要 |
| 用户快速返回（<5分钟） | 不触发摘要生成 |
| 正在进行 AI 回复时返回 | 延迟到回复完成后生成 |
| 已存在摘要 | 跳过，避免重复生成 |
| Session Memory 不存在 | 正常生成，不包含记忆上下文 |
| API 限流 | 静默失败，不打扰用户 |

### 改进建议

1. **自适应消息窗口**
   - 根据消息平均长度动态调整 `RECENT_MESSAGE_WINDOW`
   - 避免在长消息场景下超出 token 限制

2. **摘要质量反馈**
   - 添加用户反馈机制，用于改进摘要质量
   - 可考虑在摘要消息旁添加 "有帮助/无帮助" 按钮

3. **缓存机制**
   - 对相同消息历史缓存摘要结果
   - 避免用户频繁切换焦点导致的重复 API 调用

4. **离线支持**
   - 当前实现完全依赖 API，可考虑本地轻量级摘要作为降级方案

5. **多语言支持**
   - 当前提示词为英文，应根据用户设置使用对应语言生成摘要

### 测试要点

- 焦点切换时序测试（边界 5 分钟）
- 消息历史为空/少量/大量场景
- API 错误处理（网络中断、限流）
- 用户中止操作（快速切换焦点）
- Session Memory 存在/不存在场景
