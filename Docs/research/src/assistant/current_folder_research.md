# src/assistant 目录研究文档

## 概述

`src/assistant` 目录是 Claude Code CLI 中用于支持 `claude assistant` 命令的核心模块，该命令允许用户将 REPL 作为纯查看客户端附加到远程运行的 assistant 会话。此功能在内部被称为 **KAIROS** 项目。

**关键特性：**
- 该目录目前仅包含一个核心文件 `sessionHistory.ts`
- 完整功能分散在多个相关文件中，通过动态导入 (`require('./assistant/index.js')`) 方式访问
- 这是一个 feature-gated 功能，仅在 `feature('KAIROS')` 为 true 时启用

---

## 场景与职责

### 1. 核心使用场景

#### 场景 A: `claude assistant [sessionId]` 命令
用户通过 CLI 执行 `claude assistant <session-id>` 或 `claude assistant`（自动发现）来：
- 作为查看客户端连接到远程 assistant 会话
- 远程 agentic 循环在远端运行，本地仅流式接收事件和发送消息
- 历史记录通过懒加载方式按需获取（滚动时加载更旧的消息）

#### 场景 B: Assistant 模式集成
当 `.claude/settings.json` 中设置了 `assistant: true` 且 GrowthBook gate `tengu_kairos` 开启时：
- 强制启用 brief 模式（`isBriefOnly: true`）
- 初始化 assistant 团队上下文
- 添加 assistant 特定的系统提示附录

#### 场景 C: Bridge 集成
Assistant 模式与 Bridge（远程控制）功能深度集成：
- Assistant 模式使用 `perpetual=true` 的 bridge 会话，实现跨 CLI 重启的连续对话
- 会话通过 `bridge-pointer.json` 文件实现崩溃恢复
- 使用特殊的 worker 类型 `claude_code_assistant` 标识

### 2. 职责边界

| 组件 | 职责 |
|------|------|
| `sessionHistory.ts` | 提供远程会话历史分页获取功能 |
| `useAssistantHistory.ts` | React Hook，管理懒加载历史的状态和滚动锚定 |
| `main.tsx` | CLI 参数解析、KAIROS gate 检查、初始化流程 |
| `useReplBridge.tsx` | Bridge 连接管理，包含 assistant 模式特殊处理 |
| `initReplBridge.ts` | Bridge 初始化，处理 perpetual 会话 |

---

## 功能点目的

### 1. 远程历史分页加载 (`sessionHistory.ts`)

**目的：** 允许 `claude assistant` 客户端按需加载远程会话的历史消息，而不是一次性加载全部。

**关键设计决策：**
- 使用 `anchor_to_latest=true` 获取最新页面（而非基于游标的最新）
- 使用 `before_id` 游标向前翻页（获取更旧的消息）
- 每页默认 100 条事件 (`HISTORY_PAGE_SIZE`)
- 15 秒超时，非阻塞错误处理

### 2. 懒加载 Hook (`useAssistantHistory.ts`)

**目的：** 在 REPL 中实现无缝的历史消息滚动加载体验。

**功能特性：**
- 初始加载最新页面并前置到消息列表
- 滚动到顶部附近时自动加载更旧的消息
- 滚动锚定（scroll anchoring）：加载旧消息后保持视口位置不变
- 填充视口链：如果内容未填满视口，自动连续加载更多页面（最多 10 页）
- 哨兵消息：显示加载状态或"会话开始"标记

### 3. 查看器模式 (`viewerOnly`)

**目的：** 区分纯查看客户端和完全控制客户端。

**查看器模式特性：**
- Ctrl+C/Escape 不发送中断信号到远程 agent
- 禁用 60 秒重连超时检测
- 不更新会话标题（远程 agent 拥有标题所有权）
- 转换 tool_results 以显示实际内容（BriefTool 的 tool_use 渲染为空）

---

## 具体技术实现

### 1. 关键流程

#### 流程 A: 历史分页获取流程

```
┌─────────────────┐     ┌──────────────────────┐     ┌─────────────────┐
│   REPL 滚动     │────▶│  maybeLoadOlder()    │────▶│   loadOlder()   │
│   到顶部附近    │     │  (PREFETCH_THRESHOLD)│     │                 │
└─────────────────┘     └──────────────────────┘     └────────┬────────┘
                                                             │
                    ┌────────────────────────────────────────┘
                    ▼
┌─────────────────────────────────────────────────────────────────────┐
│ 1. 检查 enabled && !inflight && cursor !== null                     │
│ 2. 显示 "loading older messages…" 哨兵                               │
│ 3. 调用 fetchOlderEvents(ctx, cursor)                               │
│ 4. 转换 SDKMessage → Message (pageToMessages)                       │
│ 5. 更新 cursorRef (firstId 或 null)                                  │
│ 6. 前置消息到列表，触发滚动锚定补偿                                   │
│ 7. 调用 onPrepend 回调调整 divider 位置                              │
└─────────────────────────────────────────────────────────────────────┘
```

**关键代码路径：**
- `src/assistant/sessionHistory.ts:81-87` - `fetchOlderEvents` 函数
- `src/hooks/useAssistantHistory.ts:163-192` - `loadOlder` 回调
- `src/hooks/useAssistantHistory.ts:199-208` - 滚动锚定补偿

#### 流程 B: Assistant 模式初始化流程

```
┌──────────────────────────────────────────────────────────────────────┐
│ main.tsx 启动流程                                                     │
└──────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────┐
│ 1. 检查 feature('KAIROS') && options.assistant                       │
│    - 如果 --assistant 标志，调用 markAssistantForced()               │
│    - 跳过 GrowthBook gate 检查（daemon 已预授权）                     │
└─────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────┐
│ 2. 检查 feature('KAIROS') && assistantModule?.isAssistantMode()      │
│    - 排除 spawned teammates (--agent-id 已设置)                      │
│    - 检查目录信任状态                                                │
│    - 调用 kairosGate.isKairosEnabled() (缓存或 GrowthBook)           │
└─────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────┐
│ 3. 如果启用:                                                         │
│    - 强制启用 brief 模式                                             │
│    - 调用 initializeAssistantTeam()                                  │
│    - 添加 assistant 系统提示附录                                     │
│    - 设置 kairosEnabled=true                                         │
└─────────────────────────────────────────────────────────────────────┘
```

**关键代码路径：**
- `src/main.tsx:1050-1088` - KAIROS 初始化逻辑
- `src/main.tsx:2206-2208` - 系统提示附录添加
- `src/main.tsx:3035` - teamContext 设置

#### 流程 C: `claude assistant` 命令执行流程

```
┌─────────────────────────────────────────────────────────────────────┐
│ 用户执行: claude assistant [sessionId]                               │
└─────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────┐
│ 1. argv 重写 (main.tsx:679-700)                                      │
│    - 提取 sessionId 或 discover 标志                                 │
│    - 从 process.argv 中移除 'assistant' 和 sessionId                 │
└─────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────┐
│ 2. 会话发现 (main.tsx:3265-3293)                                     │
│    - 如果没有 sessionId，调用 discoverAssistantSessions()            │
│    - 如果没有发现会话，启动安装向导                                  │
│    - 如果有多会话，显示选择器                                        │
└─────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────┐
│ 3. 启动 REPL 查看器模式 (main.tsx:3327-3342)                         │
│    - setUserMsgOptIn(true)                                           │
│    - setIsRemoteMode(true)                                           │
│    - createRemoteSessionConfig(..., viewerOnly=true)                 │
│    - 启动 REPL 使用 assistantInitialState                            │
└─────────────────────────────────────────────────────────────────────┘
```

### 2. 数据结构

#### 2.1 HistoryPage

```typescript
// src/assistant/sessionHistory.ts:9-16
export type HistoryPage = {
  /** Chronological order within the page. */
  events: SDKMessage[]
  /** Oldest event ID in this page → before_id cursor for next-older page. */
  firstId: string | null
  /** true = older events exist. */
  hasMore: boolean
}
```

#### 2.2 HistoryAuthCtx

```typescript
// src/assistant/sessionHistory.ts:25-28
export type HistoryAuthCtx = {
  baseUrl: string
  headers: Record<string, string>
}
```

**Headers 包含：**
- OAuth 认证头
- `anthropic-beta: ccr-byoc-2025-07-29`
- `x-organization-uuid`: 组织 UUID

#### 2.3 SessionEventsResponse (API 响应)

```typescript
// src/assistant/sessionHistory.ts:18-23
type SessionEventsResponse = {
  data: SDKMessage[]
  has_more: boolean
  first_id: string | null
  last_id: string | null
}
```

#### 2.4 RemoteSessionConfig

```typescript
// src/remote/RemoteSessionManager.ts:50-62
export type RemoteSessionConfig = {
  sessionId: string
  getAccessToken: () => string
  orgUuid: string
  hasInitialPrompt?: boolean
  viewerOnly?: boolean  // <-- 关键标志
}
```

### 3. 协议与 API

#### 3.1 会话事件 API

**端点：** `GET ${BASE_API_URL}/v1/sessions/${sessionId}/events`

**查询参数：**
| 参数 | 类型 | 描述 |
|------|------|------|
| `limit` | number | 每页事件数（默认 100） |
| `anchor_to_latest` | boolean | 获取最新页面（用于初始加载） |
| `before_id` | string | 游标，获取此 ID 之前的事件 |

**API 版本头：**
```
anthropic-beta: ccr-byoc-2025-07-29
```

#### 3.2 SDKMessage 转换

历史加载的 SDKMessage 通过 `convertSDKMessage` 转换为内部 Message 类型：

```typescript
// src/remote/sdkMessageAdapter.ts:150-176
export function convertSDKMessage(
  msg: SDKMessage,
  opts?: ConvertOptions,
): ConvertedMessage
```

**转换选项（viewerOnly 模式）：**
```typescript
{
  convertToolResults: true,      // 转换 tool_results 以显示内容
  convertUserTextMessages: true   // 转换用户文本消息
}
```

### 4. 命令与接口

#### 4.1 CLI 命令定义

```typescript
// src/main.tsx:4335-4342
program.command('assistant [sessionId]')
  .description('Attach the REPL as a client to a running bridge session. Discovers sessions via API if no sessionId given.')
  .action(() => {
    // Argv 重写应该已经消费了 `assistant [id]`
    // 如果到达这里，说明有根标志在前（如 `--debug assistant`）
    process.stderr.write('Usage: claude assistant [sessionId]\n\n' + 
      'Attach the REPL as a viewer client to a running bridge session.\n' + 
      'Omit sessionId to discover and pick from available sessions.\n');
    process.exit(1);
  });
```

#### 4.2 导出的 API 函数

```typescript
// src/assistant/sessionHistory.ts
export const HISTORY_PAGE_SIZE = 100

export async function createHistoryAuthCtx(sessionId: string): Promise<HistoryAuthCtx>
export async function fetchLatestEvents(ctx: HistoryAuthCtx, limit?: number): Promise<HistoryPage | null>
export async function fetchOlderEvents(ctx: HistoryAuthCtx, beforeId: string, limit?: number): Promise<HistoryPage | null>
```

---

## 关键代码路径与文件引用

### 核心文件

| 文件 | 职责 | 关键行号 |
|------|------|----------|
| `src/assistant/sessionHistory.ts` | 底层 API 调用，历史事件获取 | 1-87 |
| `src/hooks/useAssistantHistory.ts` | React Hook，懒加载状态管理 | 1-250 |
| `src/remote/RemoteSessionManager.ts` | 远程会话 WebSocket 管理 | 50-62 (viewerOnly) |
| `src/remote/sdkMessageAdapter.ts` | SDKMessage 转换适配器 | 150-176 |
| `src/hooks/useRemoteSession.ts` | 远程会话 Hook | 269-278 (viewerOnly 转换) |

### 集成点

| 文件 | 集成内容 | 关键行号 |
|------|----------|----------|
| `src/main.tsx` | KAIROS 初始化、命令处理 | 80-81, 679-700, 1050-1088, 2206-2208, 3259-3342 |
| `src/hooks/useReplBridge.tsx` | Assistant 模式 perpetual 桥接 | 164-170 |
| `src/bridge/initReplBridge.ts` | Bridge 初始化，worker 类型 | 473-485 |
| `src/commands/bridge/bridge.tsx` | Bridge 命令，v1/v2 路径选择 | 482-494 |
| `src/commands.ts` | Assistant 命令注册 | 70-72, 325 |
| `src/dialogLaunchers.tsx` | Assistant 会话选择器对话框 | 58-65, 73-85 |

### 依赖文件（被调用方）

```
src/assistant/sessionHistory.ts
  ├── ../constants/oauth.js (getOauthConfig)
  ├── ../entrypoints/agentSdkTypes.js (SDKMessage 类型)
  ├── ../utils/debug.js (logForDebugging)
  └── ../utils/teleport/api.js (getOAuthHeaders, prepareApiRequest)

src/hooks/useAssistantHistory.ts
  ├── ../assistant/sessionHistory.js (核心 API)
  ├── ../ink/components/ScrollBox.js (滚动处理)
  ├── ../remote/RemoteSessionManager.js (RemoteSessionConfig 类型)
  ├── ../remote/sdkMessageAdapter.js (convertSDKMessage)
  └── ../types/message.js (Message 类型)
```

### 调用方（依赖 assistant 功能）

```
src/main.tsx
  ├── ./assistant/sessionDiscovery.js (动态导入)
  ├── ./assistant/index.js (动态导入: isAssistantMode, markAssistantForced, initializeAssistantTeam, getAssistantSystemPromptAddendum, getAssistantActivationPath)
  └── ./assistant/gate.js (动态导入: isKairosEnabled)

src/hooks/useReplBridge.tsx
  └── ../assistant/index.js (isAssistantMode)

src/bridge/initReplBridge.ts
  └── ../assistant/index.js (isAssistantMode)

src/commands/bridge/bridge.tsx
  └── ../../assistant/index.js (isAssistantMode)
```

---

## 依赖与外部交互

### 1. 外部依赖

| 依赖 | 用途 | 位置 |
|------|------|------|
| `axios` | HTTP 请求（历史事件获取） | `sessionHistory.ts:1` |
| `react` | React Hooks | `useAssistantHistory.ts` |

### 2. 内部模块依赖图

```
┌─────────────────────────────────────────────────────────────────────┐
│                        src/assistant/                               │
│                    ┌──────────────────┐                             │
│                    │ sessionHistory.ts │                             │
│                    └────────┬─────────┘                             │
│                             │ axios, oauth, teleport/api            │
└─────────────────────────────┼───────────────────────────────────────┘
                              │
              ┌───────────────┼───────────────┐
              ▼               ▼               ▼
┌─────────────────────┐ ┌──────────────┐ ┌─────────────────────────┐
│ useAssistantHistory │ │ main.tsx     │ │ useReplBridge.tsx       │
│ (REPL 集成)          │ │ (CLI 入口)    │ │ (Bridge 集成)            │
└─────────────────────┘ └──────────────┘ └─────────────────────────┘
                              │
              ┌───────────────┼───────────────┐
              ▼               ▼               ▼
┌─────────────────────┐ ┌──────────────┐ ┌─────────────────────────┐
│ initReplBridge.ts   │ │ dialogLaunchers│ │ RemoteSessionManager   │
│ (Bridge 初始化)      │ │ (对话框)       │ │ (WebSocket 管理)        │
└─────────────────────┘ └──────────────┘ └─────────────────────────┘
```

### 3. 与 Bridge 系统的交互

Assistant 模式与 Bridge 系统深度集成：

```
┌─────────────────────────────────────────────────────────────────────┐
│                         Bridge 集成                                  │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌─────────────────┐      ┌─────────────────┐      ┌─────────────┐ │
│  │  bridge-pointer │─────▶│  initReplBridge │─────▶│  WebSocket  │ │
│  │  .json (恢复)    │      │  perpetual=true │      │  连接       │ │
│  └─────────────────┘      └─────────────────┘      └─────────────┘ │
│                                                                     │
│  特性:                                                              │
│  - 会话在干净退出时保持注册状态（不清除 pointer）                     │
│  - 崩溃后通过 bridge-pointer.json 恢复                              │
│  - 使用 worker_type='claude_code_assistant' 标识                    │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### 4. 与 GrowthBook 的交互

| Gate 名称 | 用途 | 默认值 |
|-----------|------|--------|
| `tengu_kairos` | 主 KAIROS 功能开关 | false |
| `tengu_kairos_cron` | Cron 调度功能 | true |
| `tengu_kairos_cron_durable` | 持久化 cron 任务 | true |
| `tengu_bridge_repl_v2_config` | Bridge v2 配置 | - |

---

## 风险、边界与改进建议

### 1. 已知风险

#### 风险 A: 动态导入失败

**问题：** 多个文件使用 `require('./assistant/index.js')` 动态导入，但该文件不存在于当前目录中。

**影响：** 如果 `src/assistant/index.js` 不存在，KAIROS 功能将完全无法工作。

**代码位置：**
- `src/main.tsx:80-81`
- `src/hooks/useReplBridge.tsx:167-168`
- `src/bridge/initReplBridge.ts:479-480`

**缓解：** 代码使用 `feature('KAIROS')` 进行编译时保护，非 KAIROS 构建不会尝试加载这些模块。

#### 风险 B: 历史加载竞争条件

**问题：** `useAssistantHistory` 中的 `fillBudgetRef` 和 `inflightRef` 需要仔细管理，避免重复加载。

**边界情况：**
- 用户快速滚动可能导致多次触发 `loadOlder`
- 初始加载时如果内容不足以填满视口，可能连续加载多达 10 页

**缓解：**
- `inflightRef` 防止并发请求
- `fillBudgetRef` 限制最大链式加载页数（`MAX_FILL_PAGES = 10`）

#### 风险 C: 查看器模式权限边界

**问题：** `viewerOnly` 模式禁用某些交互功能（如中断发送），但需要确保这些限制被正确实施。

**关键检查点：**
- `src/hooks/useRemoteSession.ts:576-580` - 取消请求时检查 viewerOnly
- `src/hooks/useRemoteSession.ts:505-510` - 更新标题时跳过 viewerOnly
- `src/hooks/useRemoteSession.ts:534-561` - 跳过重连超时检测

### 2. 边界条件

#### 边界 A: 空历史

当远程会话没有历史事件时：
- `fetchLatestEvents` 返回空数组
- `hasMore=false` 触发 "start of session" 哨兵
- 用户看到空会话提示

#### 边界 B: API 失败

历史获取失败时：
- 显示 "failed to load older messages — scroll up to retry" 哨兵
- Cursor 不清零，允许重试
- 错误通过 `logForDebugging` 记录

#### 边界 C: 消息转换过滤

`pageToMessages` 过滤逻辑：
```typescript
if (c.type === 'message') out.push(c.message)
```

某些 SDKMessage 可能转换为 `type: 'ignored'`，这些消息不会显示在 REPL 中。

### 3. 改进建议

#### 建议 A: 完善错误处理

**当前：** API 失败仅记录调试日志，用户只看到通用错误消息。

**建议：**
```typescript
// 添加更具体的错误类型
export type HistoryError = 
  | { type: 'network'; message: string }
  | { type: 'auth'; message: string }
  | { type: 'not_found'; message: string }

// 在 fetchPage 中返回错误详情而非 null
```

#### 建议 B: 优化初始加载性能

**当前：** 初始加载单页 100 条事件，可能不足以填满高分辨率屏幕。

**建议：**
- 根据终端高度动态计算初始页面大小
- 或使用更大的初始页面大小（如 200）

#### 建议 C: 添加历史加载进度指示

**当前：** 仅在加载失败时显示哨兵消息。

**建议：**
- 添加加载进度指示器（如 "Loading message 150 of 500..."）
- 显示已加载消息总数估计

#### 建议 D: 代码结构改进

**当前：** `src/assistant/` 目录仅包含 `sessionHistory.ts`，但逻辑上属于 assistant 的功能分散在多个文件中。

**建议：**
- 将 `useAssistantHistory.ts` 移动到 `src/assistant/hooks/`
- 创建 `src/assistant/index.ts` 作为统一入口
- 将 assistant 相关的类型定义集中到 `src/assistant/types.ts`

#### 建议 E: 文档完善

**当前：** 缺少关于 `viewerOnly` 模式的详细文档。

**建议：**
- 添加架构图说明 viewer 与 full-control 模式的区别
- 文档化权限委托流程（远程 agent 请求权限 → 本地用户批准）

### 4. 测试建议

| 测试场景 | 验证点 |
|----------|--------|
| 滚动加载 | 验证滚动锚定、哨兵消息、光标更新 |
| 网络失败 | 验证重试机制、错误哨兵、光标保留 |
| 空会话 | 验证 "start of session" 显示 |
| 大历史 | 验证 MAX_FILL_PAGES 限制、内存使用 |
| viewerOnly | 验证 Ctrl+C 不发送中断、不更新标题 |
| 并发加载 | 验证 inflightRef 防止重复请求 |

---

## 附录

### A. 相关常量

```typescript
// src/assistant/sessionHistory.ts
export const HISTORY_PAGE_SIZE = 100

// src/hooks/useAssistantHistory.ts
const PREFETCH_THRESHOLD_ROWS = 40
const MAX_FILL_PAGES = 10
const BRIDGE_FAILURE_DISMISS_MS = 10_000
const MAX_CONSECUTIVE_INIT_FAILURES = 3
```

### B. Feature Flags

```typescript
// 编译时特性（bun:bundle）
feature('KAIROS')           // 主 KAIROS 功能
feature('KAIROS_CHANNELS')  // Channel 通知
feature('KAIROS_BRIEF')     // Brief 模式集成
feature('KAIROS_GITHUB_WEBHOOKS')  // GitHub Webhook 支持

// 运行时特性（GrowthBook）
'tengu_kairos'              // 主 gate
'tengu_kairos_cron'         // Cron 调度
'tengu_bridge_system_init'  // Bridge 系统初始化消息
```

### C. 文件清单

```
src/assistant/
└── sessionHistory.ts          # 核心历史获取 API

相关文件（逻辑上属于 assistant 功能）：
src/hooks/useAssistantHistory.ts    # 懒加载 Hook
src/hooks/useRemoteSession.ts       # 远程会话管理
src/hooks/useReplBridge.tsx         # Bridge 集成
src/remote/RemoteSessionManager.ts  # WebSocket 管理
src/remote/sdkMessageAdapter.ts     # 消息转换
src/main.tsx                        # CLI 入口、初始化
src/dialogLaunchers.tsx             # 对话框启动器
src/bridge/initReplBridge.ts        # Bridge 初始化
src/commands/bridge/bridge.tsx      # Bridge 命令
```
