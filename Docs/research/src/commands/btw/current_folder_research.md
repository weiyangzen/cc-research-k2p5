# 研究文档：src/commands/btw

## 1. 场景与职责

### 1.1 功能定位
`/btw` 是 Claude Code CLI 的一个**即时本地 JSX 命令**（immediate local-jsx command），允许用户在主对话流中**快速提出旁支问题（side question）**，而无需中断当前与 Claude 的主对话。

### 1.2 使用场景
- 用户在等待 Claude 完成长时间任务时，想快速询问一个相关问题
- 用户需要基于当前对话上下文获取额外信息，但不想打断主流程
- 适用于"顺便问一下"类型的轻量级查询

### 1.3 核心特性
- **即时执行**：通过 `immediate: true` 标记，绕过命令队列，即使 Claude 正在处理中也能立即执行
- **独立上下文**：使用 Forked Agent 机制创建一个隔离的查询上下文
- **Prompt Cache 共享**：与主对话共享 prompt cache，减少 token 消耗
- **无工具访问**：旁支问题被严格限制，无法使用任何工具（工具调用被完全禁止）
- **单轮限制**：最多只允许一轮对话，防止陷入工具调用循环

---

## 2. 功能点目的

### 2.1 用户体验目标
| 目标 | 说明 |
|------|------|
| 零中断查询 | 用户无需等待主对话完成即可提问 |
| 上下文感知 | 旁支问题可以访问当前对话的完整上下文 |
| 资源优化 | 通过 prompt cache 共享减少 API 调用成本 |
| 安全隔离 | 旁支问题的回答不会影响主对话流程 |

### 2.2 技术目标
- 实现一个**非侵入式**的并行查询机制
- 确保旁支问题的**副作用为零**（不修改文件、不执行命令）
- 通过**forked agent** 架构实现与主循环的完全隔离

---

## 3. 具体技术实现

### 3.1 文件结构
```
src/commands/btw/
├── index.ts      # 命令定义和元数据
└── btw.tsx       # React 组件实现（UI + 业务逻辑）
```

### 3.2 命令定义（index.ts）

```typescript
const btw = {
  type: 'local-jsx',
  name: 'btw',
  description: 'Ask a quick side question without interrupting the main conversation',
  immediate: true,        // 关键：即时执行，绕过队列
  argumentHint: '<question>',
  load: () => import('./btw.js'),
} satisfies Command
```

**关键属性说明：**
- `type: 'local-jsx'`：本地 JSX 命令类型，渲染 React 组件
- `immediate: true`：标记为即时命令，即使 Claude 正在处理也能执行
- `load`：懒加载函数，减少启动时的 bundle 大小

### 3.3 核心组件实现（btw.tsx）

#### 3.3.1 组件架构
```
BtwSideQuestion (React Component)
├── 状态管理
│   ├── response: 旁支问题的回答内容
│   ├── error: 错误信息
│   └── frame: 动画帧计数（用于 Spinner）
├── 副作用
│   ├── useEffect: 触发旁支问题查询
│   └── useInterval: 动画帧更新
└── 键盘处理
    └── handleKeyDown: ESC/Enter/Space 关闭，方向键滚动
```

#### 3.3.2 核心流程

**1. 参数构建（buildCacheSafeParams）**
```typescript
async function buildCacheSafeParams(context: ProcessUserInputContext): Promise<CacheSafeParams> {
  const forkContextMessages = getMessagesAfterCompactBoundary(
    stripInProgressAssistantMessage(context.messages)
  );
  
  // 优先使用缓存的参数（从 stopHooks 中保存）
  const saved = getLastCacheSafeParams();
  if (saved) {
    return {
      systemPrompt: saved.systemPrompt,
      userContext: saved.userContext,
      systemContext: saved.systemContext,
      toolUseContext: context,
      forkContextMessages
    };
  }
  
  // 回退：重新构建（可能错过 cache）
  const [rawSystemPrompt, userContext, systemContext] = await Promise.all([
    getSystemPrompt(...),
    getUserContext(),
    getSystemContext()
  ]);
  return { ... };
}
```

**关键设计：**
- 优先使用 `getLastCacheSafeParams()` 获取主线程上次请求使用的参数
- 确保 byte-identical 的 prefix，从而实现 prompt cache hit
- 回退路径用于第一轮（stop hooks 尚未执行）

**2. 旁支问题执行（runSideQuestion）**

位于 `src/utils/sideQuestion.ts`：

```typescript
export async function runSideQuestion({
  question,
  cacheSafeParams,
}: {
  question: string
  cacheSafeParams: CacheSafeParams
}): Promise<SideQuestionResult> {
  // 包装问题，添加系统提示约束
  const wrappedQuestion = `<system-reminder>
This is a side question from the user. You must answer this question directly in a single response.
...
CRITICAL CONSTRAINTS:
- You have NO tools available
- This is a one-off response - there will be no follow-up turns
...
</system-reminder>

${question}`

  const agentResult = await runForkedAgent({
    promptMessages: [createUserMessage({ content: wrappedQuestion })],
    cacheSafeParams,
    canUseTool: async () => ({
      behavior: 'deny' as const,
      message: 'Side questions cannot use tools',
      decisionReason: { type: 'other' as const, reason: 'side_question' },
    }),
    querySource: 'side_question',
    forkLabel: 'side_question',
    maxTurns: 1,           // 单轮限制
    skipCacheWrite: true,  // 不写入 cache（一次性查询）
  })

  return {
    response: extractSideQuestionResponse(agentResult.messages),
    usage: agentResult.totalUsage,
  }
}
```

**约束机制：**
- `canUseTool` 始终返回 `deny`，禁止所有工具调用
- `maxTurns: 1` 确保只有一轮对话
- `skipCacheWrite: true` 避免不必要的 cache 写入

**3. 响应提取（extractSideQuestionResponse）**

处理多种响应情况：
- 正常文本响应：直接返回
- Thinking + Text 响应：提取所有 text blocks（关键修复）
- 工具调用尝试：返回提示信息
- API 错误：格式化错误信息

### 3.4 Forked Agent 架构

位于 `src/utils/forkedAgent.ts`：

#### 3.4.1 CacheSafeParams 定义
```typescript
export type CacheSafeParams = {
  systemPrompt: SystemPrompt      // 必须与父级匹配以命中 cache
  userContext: { [k: string]: string }
  systemContext: { [k: string]: string }
  toolUseContext: ToolUseContext  // 包含 tools、model 等
  forkContextMessages: Message[]  // 父级上下文消息
}
```

#### 3.4.2 子代理上下文创建（createSubagentContext）
```typescript
export function createSubagentContext(
  parentContext: ToolUseContext,
  overrides?: SubagentContextOverrides,
): ToolUseContext {
  return {
    // 可变状态：默认克隆以保持隔离
    readFileState: cloneFileStateCache(...),
    nestedMemoryAttachmentTriggers: new Set(),
    // ...
    
    // AbortController：链接到父级（父级取消会传播）
    abortController: createChildAbortController(parentContext.abortController),
    
    // 状态变更回调：默认 no-op
    setAppState: () => {},
    setResponseLength: () => {},
    
    // UI 回调：子代理无法控制父级 UI
    addNotification: undefined,
    setToolJSX: undefined,
    
    // 生成新的 agentId
    agentId: createAgentId(),
    
    // 查询追踪链
    queryTracking: {
      chainId: randomUUID(),
      depth: (parentContext.queryTracking?.depth ?? -1) + 1,
    },
  }
}
```

### 3.5 UI 集成

#### 3.5.1 即时命令处理（REPL.tsx）
```typescript
// 处理即时命令
if (!speculationAccept && input.trim().startsWith('/')) {
  const trimmedInput = expandPastedTextRefs(input, pastedContents).trim();
  // ...
  const shouldTreatAsImmediate = queryGuard.isActive && 
    (matchingCommand?.immediate || options?.fromKeybinding);
  
  if (matchingCommand && shouldTreatAsImmediate && matchingCommand.type === 'local-jsx') {
    // 清空输入
    setInputValue('');
    
    // 直接执行命令
    const executeImmediateCommand = async (): Promise<void> => {
      const module = await matchingCommand.load();
      const jsx = await module.call(onDone, context, commandArgs);
      
      // 设置 JSX，标记为 local JSX command
      setToolJSX({
        jsx,
        shouldHidePromptInput: true,
        isLocalJSXCommand: true,  // 关键：防止被工具更新覆盖
      });
    };
  }
}
```

#### 3.5.2 Local JSX Command 保护机制
```typescript
const setToolJSX = useCallback((args: {
  jsx: React.ReactNode | null;
  shouldHidePromptInput: boolean;
  isLocalJSXCommand?: boolean;
  clearLocalJSX?: boolean;
} | null) => {
  // 如果是 local JSX command，存入 ref
  if (args?.isLocalJSXCommand) {
    localJSXCommandRef.current = { ...args, isLocalJSXCommand: true };
    setToolJSXInternal(rest);
    return;
  }
  
  // 如果有活动的 local JSX command
  if (localJSXCommandRef.current) {
    // 只有显式请求清除时才清除
    if (args?.clearLocalJSX) {
      localJSXCommandRef.current = null;
      setToolJSXInternal(null);
      return;
    }
    // 否则忽略工具更新，保持 local JSX command 可见
    return;
  }
  // ...
}, []);
```

### 3.6 输入高亮

位于 `src/components/PromptInput/PromptInput.tsx`：

```typescript
import { findBtwTriggerPositions } from '../../utils/sideQuestion.js';

// 检测 /btw 触发位置
const btwTriggers = useMemo(() => findBtwTriggerPositions(displayedValue), [displayedValue]);

// 合并到高亮数组
for (const trigger of btwTriggers) {
  highlights.push({
    start: trigger.start,
    end: trigger.end,
    color: 'warning',    // 黄色高亮
    priority: 15
  });
}
```

`findBtwTriggerPositions` 实现：
```typescript
const BTW_PATTERN = /^\/btw\b/gi

export function findBtwTriggerPositions(text: string): Array<{
  word: string
  start: number
  end: number
}> {
  const positions = []
  const matches = text.matchAll(BTW_PATTERN)
  for (const match of matches) {
    if (match.index !== undefined) {
      positions.push({
        word: match[0],
        start: match.index,
        end: match.index + match[0].length,
      })
    }
  }
  return positions
}
```

### 3.7 使用统计

位于 `src/utils/config.ts`：
```typescript
export type GlobalConfig = {
  // ...
  btwUseCount: number  // 使用次数统计
}

// 默认值
function createDefaultGlobalConfig(): GlobalConfig {
  return {
    // ...
    btwUseCount: 0,
  }
}
```

位于 `src/commands/btw/btw.tsx`：
```typescript
export async function call(onDone: LocalJSXCommandOnDone, context: ProcessUserInputContext, args: string): Promise<React.ReactNode> {
  // ...
  saveGlobalConfig(current => ({
    ...current,
    btwUseCount: current.btwUseCount + 1
  }));
  return <BtwSideQuestion question={question} context={context} onDone={onDone} />;
}
```

### 3.8 提示显示

位于 `src/components/Spinner.tsx`：
```typescript
const showBtwTip = tipsEnabled && elapsedSnapshot > 30_000 && !getGlobalConfig().btwUseCount;
const effectiveTip = showClearTip && !nextTask 
  ? 'Use /clear to start fresh when switching topics...'
  : showBtwTip && !nextTask 
    ? "Use /btw to ask a quick side question without interrupting Claude's current work"
    : spinnerTip;
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件
| 文件 | 职责 |
|------|------|
| `src/commands/btw/index.ts` | 命令定义、元数据、懒加载配置 |
| `src/commands/btw/btw.tsx` | React 组件实现、查询触发、UI 渲染 |
| `src/utils/sideQuestion.ts` | 旁支问题业务逻辑、响应提取 |
| `src/utils/forkedAgent.ts` | Forked Agent 基础设施、CacheSafeParams 管理 |

### 4.2 集成点
| 文件 | 集成内容 |
|------|----------|
| `src/commands.ts` | 命令注册、REMOTE_SAFE_COMMANDS 包含 btw |
| `src/screens/REPL.tsx` | 即时命令处理、Local JSX Command 保护机制 |
| `src/components/PromptInput/PromptInput.tsx` | 输入高亮、ESC 键关闭处理 |
| `src/query/stopHooks.ts` | CacheSafeParams 保存（saveCacheSafeParams） |
| `src/utils/config.ts` | btwUseCount 统计字段定义 |
| `src/components/Spinner.tsx` | 新用户提示显示 |

### 4.3 调用流程图

```
用户输入 /btw <question>
         │
         ▼
PromptInput.tsx
- findBtwTriggerPositions: 高亮输入
         │
         ▼
REPL.tsx: handleSubmit
- 检测 immediate: true
- 调用 btw.tsx: call()
         │
         ▼
btw.tsx: call()
- 参数验证
- btwUseCount++
- 渲染 BtwSideQuestion
         │
         ▼
BtwSideQuestion (useEffect)
- buildCacheSafeParams()
  - getLastCacheSafeParams() [优先]
  - 或重新构建
         │
         ▼
sideQuestion.ts: runSideQuestion()
- 包装问题（添加约束）
         │
         ▼
forkedAgent.ts: runForkedAgent()
- createSubagentContext() [隔离上下文]
- query() [执行查询]
         │
         ▼
返回响应
- extractSideQuestionResponse()
- 处理 thinking/text blocks
- 处理错误情况
         │
         ▼
UI 渲染
- Markdown 渲染响应
- Spinner 显示加载状态
- 键盘事件处理（ESC/Enter 关闭）
```

---

## 5. 依赖与外部交互

### 5.1 直接依赖
```typescript
// React 生态
import * as React from 'react';
import { useEffect, useRef, useState } from 'react';
import { useInterval } from 'usehooks-ts';

// 内部组件
import { Markdown } from '../../components/Markdown.js';
import { SpinnerGlyph } from '../../components/Spinner/SpinnerGlyph.js';
import ScrollBox from '../../ink/components/ScrollBox.js';

// 工具函数
import { runSideQuestion } from '../../utils/sideQuestion.js';
import { getLastCacheSafeParams } from '../../utils/forkedAgent.js';
import { saveGlobalConfig } from '../../utils/config.js';
import { getMessagesAfterCompactBoundary } from '../../utils/messages.js';

// 上下文和类型
import { getSystemContext, getUserContext } from '../../context.js';
import type { ProcessUserInputContext } from '../../utils/processUserInput/processUserInput.js';
```

### 5.2 共享基础设施

| 依赖 | 用途 |
|------|------|
| `runForkedAgent` | 创建隔离的 agent 查询上下文 |
| `CacheSafeParams` | 确保 prompt cache 命中的关键数据结构 |
| `createSubagentContext` | 创建隔离的 ToolUseContext |
| `query()` | 核心查询循环（来自 `src/query.ts`） |
| `stopHooks.ts` | 保存 cache-safe 参数供后续 fork 使用 |

### 5.3 配置项
- `btwUseCount`：全局配置中统计使用次数
- `REMOTE_SAFE_COMMANDS`：标记为远程模式安全命令

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 Prompt Cache 未命中风险
**风险描述：** 如果 `getLastCacheSafeParams()` 返回 null（如第一轮对话），回退路径构建的参数可能与主线程不完全一致，导致 cache miss。

**缓解措施：**
- 代码注释明确说明了这一 trade-off
- 对于大上下文仓库，prompt suggestion 通常会在 btw 之前触发，确保参数已保存

#### 6.1.2 Thinking 模式兼容性问题
**历史问题：** 当 adaptive thinking 启用时，响应可能分为两个 assistant message：
- `messages[0]`: thinking block
- `messages[1]`: text block

旧代码使用 `.find(m => m.type === 'assistant')` 只获取第一个 message，导致返回 null（"No response received"）。

**修复：** `extractSideQuestionResponse` 现在使用 `flatMap` 提取所有 assistant content blocks。

#### 6.1.3 工具调用尝试
**风险：** 尽管系统提示明确禁止，模型仍可能尝试调用工具。

**缓解：**
- `canUseTool` 始终返回 `deny`
- 响应提取逻辑检测 tool_use blocks 并返回提示信息

### 6.2 边界情况

| 场景 | 行为 |
|------|------|
| 空问题 | 显示用法提示：`Usage: /btw <your question>` |
| API 错误 | 显示格式化错误信息，不崩溃 |
| 用户快速 ESC | 通过 `createAbortController` 取消正在进行的请求 |
| 主对话 compact | `getMessagesAfterCompactBoundary` 确保只使用 compact 后的消息 |
| 多轮尝试 | `maxTurns: 1` 严格限制为单轮 |

### 6.3 改进建议

#### 6.3.1 短期改进
1. **历史记录**：考虑将旁支问题及其回答保存到会话历史中，允许用户回顾
2. **复制功能**：添加复制旁支问题回答的快捷键
3. **使用分析**：添加更详细的 analytics 事件（如平均响应时间、cache hit 率）

#### 6.3.2 中期改进
1. **多轮旁支对话**：允许用户在旁支上下文中进行有限的多轮对话（如 3 轮）
2. **工具白名单**：允许某些安全工具（如 `ReadFile`）在旁支问题中使用
3. **响应缓存**：本地缓存常见旁支问题的回答

#### 6.3.3 长期改进
1. **智能触发**：基于用户输入模式自动建议旁支问题
2. **并行多问题**：允许同时提出多个旁支问题
3. **上下文选择性**：允许用户选择旁支问题可见的上下文范围

### 6.4 测试建议
当前代码缺少专门的单元测试，建议添加：
- `findBtwTriggerPositions` 的边界测试
- `extractSideQuestionResponse` 的各种响应格式测试
- `buildCacheSafeParams` 的 cache hit/miss 场景测试
- 组件级别的键盘交互测试

---

## 7. 附录

### 7.1 相关常量
```typescript
// btw.tsx
const CHROME_ROWS = 5;        // 内部边距行数
const OUTER_CHROME_ROWS = 6;  // 外部边距行数
const SCROLL_LINES = 3;       // 每次滚动行数
```

### 7.2 键盘快捷键
| 按键 | 动作 |
|------|------|
| ESC / Enter / Space | 关闭旁支问题回答 |
| ↑ / Ctrl+P | 向上滚动 |
| ↓ / Ctrl+N | 向下滚动 |
| Ctrl+C / Ctrl+D | 关闭 |

### 7.3 日志事件
当前实现未添加特定的 analytics 事件，但继承了 forked agent 的通用事件：
- `tengu_fork_agent_query`：在 `forkedAgent.ts` 中记录

### 7.4 版本历史
- **初始实现**：基础旁支问题功能
- **Thinking 修复**：处理 adaptive thinking 下的多 block 响应
- **Cache 优化**：使用 `getLastCacheSafeParams` 提高 cache 命中率
