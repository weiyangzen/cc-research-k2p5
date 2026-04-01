# SendMessageTool 深度研究文档

> **研究范围**: `src/tools/SendMessageTool/` 目录及其直接依赖  
> **研究执行器**: kimi (k2p5)  
> **文档生成时间**: 2026-04-01

---

## 1. 场景与职责

### 1.1 核心定位

SendMessageTool 是 Claude Code 中实现**多智能体协作（Agent Swarm）**通信的核心工具。它提供了团队成员（teammates）之间、以及跨会话（cross-session）的消息传递能力，是分布式 Agent 系统的通信基础设施。

### 1.2 使用场景

| 场景 | 描述 |
|------|------|
| **团队内通信** | 团队成员之间发送任务分配、状态更新、结果汇报 |
| **广播消息** | 向团队所有成员广播信息（`to: "*"`） |
| **跨会话通信** | 通过 UDS（Unix Domain Socket）或 Bridge 与本地/远程其他 Claude 会话通信 |
| **生命周期管理** | 发送关闭请求（shutdown_request）、计划审批（plan_approval）等结构化消息 |
| **协调器模式** | 在 Coordinator Mode 下协调多个工作节点的通信 |

### 1.3 启用条件

工具通过 `isAgentSwarmsEnabled()` 控制启用状态：
- **Ant 构建**: 始终启用 (`USER_TYPE === 'ant'`)
- **外部构建**: 需同时满足
  - 环境变量 `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=true` 或 `--agent-teams` 命令行标志
  - GrowthBook killswitch `tengu_amber_flint` 为启用状态

---

## 2. 功能点目的

### 2.1 功能矩阵

| 功能 | 目的 | 消息类型 |
|------|------|----------|
| 点对点消息 | 向指定 teammate 发送文本消息 | 普通字符串消息 |
| 广播 | 向团队所有成员发送消息 | 普通字符串消息 + `to: "*"` |
| 关闭请求 | Team Lead 请求 teammate 关闭 | `shutdown_request` |
| 关闭响应 | Teammate 响应关闭请求（同意/拒绝） | `shutdown_response` |
| 计划审批响应 | Team Lead 审批/拒绝 teammate 的计划 | `plan_approval_response` |
| UDS 通信 | 与本地其他 Claude 会话通信 | 普通字符串消息 + `uds:<socket-path>` |
| Bridge 通信 | 与远程 Claude 会话（Remote Control）通信 | 普通字符串消息 + `bridge:<session-id>` |
| Agent 唤醒 | 向已停止的 Agent 发送消息并自动恢复 | 普通字符串消息 |

### 2.2 消息类型定义

```typescript
// 普通文本消息
{ to: "researcher", summary: "任务更新", message: "完成了第一阶段" }

// 结构化消息 - 关闭请求
{ to: "worker1", message: { type: "shutdown_request", reason: "任务完成" } }

// 结构化消息 - 关闭响应
{ to: "team-lead", message: { type: "shutdown_response", request_id: "...", approve: true } }

// 结构化消息 - 计划审批响应
{ to: "worker1", message: { type: "plan_approval_response", request_id: "...", approve: true } }
```

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 消息发送主流程 (`call` 方法)

```
┌─────────────────────────────────────────────────────────────────┐
│                         SendMessageTool.call                     │
└─────────────────────────────────────────────────────────────────┘
                              │
        ┌─────────────────────┼─────────────────────┐
        ▼                     ▼                     ▼
   ┌─────────┐          ┌──────────┐         ┌──────────┐
   │ UDS/    │          │ In-Process│         │ Mailbox  │
   │ Bridge  │          │ Agent     │         │ (File)   │
   │ 路由    │          │ 路由      │         │ 路由     │
   └─────────┘          └──────────┘         └──────────┘
```

**详细流程**:

1. **UDS/Bridge 路由** (仅当 `feature('UDS_INBOX')` 启用):
   - 解析 `to` 字段地址 (`parseAddress`)
   - `bridge:<session-id>` → 调用 `postInterClaudeMessage()` 通过 Remote Control 发送
   - `uds:<socket-path>` → 调用 `sendToUdsSocket()` 通过 Unix Domain Socket 发送

2. **In-Process Agent 路由**:
   - 查找 `agentNameRegistry` 获取 agentId
   - 如果 Agent 正在运行 → 调用 `queuePendingMessage()` 将消息加入队列
   - 如果 Agent 已停止 → 调用 `resumeAgentBackground()` 自动恢复并传递消息
   - 如果 Agent 无活跃任务 → 尝试从磁盘 transcript 恢复

3. **Mailbox 路由** (默认):
   - `to: "*"` → 调用 `handleBroadcast()` 向所有团队成员广播
   - 普通 teammate 名称 → 调用 `handleMessage()` 写入对应 mailbox

#### 3.1.2 广播流程 (`handleBroadcast`)

```typescript
// 伪代码流程
async function handleBroadcast(content, summary, context) {
  1. 验证 teamName 存在
  2. 读取 teamFile 获取所有成员列表
  3. 过滤掉发送者自己
  4. 对每个 recipient 调用 writeToMailbox()
  5. 返回 BroadcastOutput { success, message, recipients, routing }
}
```

#### 3.1.3 关闭审批流程

**Team Lead 发起关闭**:
```
handleShutdownRequest()
  → createShutdownRequestMessage()  // 创建结构化消息
  → writeToMailbox()                // 写入目标 teammate 的 inbox
```

**Teammate 响应关闭**:
```
handleShutdownApproval() / handleShutdownRejection()
  → createShutdownApprovedMessage() / createShutdownRejectedMessage()
  → writeToMailbox(TEAM_LEAD_NAME)  // 回复给 team-lead
  → 如果是 in-process teammate: abortController.abort()  // 终止任务
  → 否则: gracefulShutdown(0)       // 优雅退出进程
```

### 3.2 数据结构

#### 3.2.1 输入 Schema

```typescript
const inputSchema = z.object({
  to: z.string().describe('Recipient: teammate name, "*" for broadcast, "uds:<socket-path>", or "bridge:<session-id>"'),
  summary: z.string().optional().describe('5-10 word summary for UI preview'),
  message: z.union([
    z.string().describe('Plain text message content'),
    StructuredMessage()  // 结构化消息联合类型
  ]),
});

// 结构化消息类型
const StructuredMessage = z.discriminatedUnion('type', [
  z.object({ type: z.literal('shutdown_request'), reason: z.string().optional() }),
  z.object({ type: z.literal('shutdown_response'), request_id: z.string(), approve: semanticBoolean(), reason: z.string().optional() }),
  z.object({ type: z.literal('plan_approval_response'), request_id: z.string(), approve: semanticBoolean(), feedback: z.string().optional() }),
]);
```

#### 3.2.2 输出类型

```typescript
export type SendMessageToolOutput =
  | MessageOutput      // 普通消息发送结果
  | BroadcastOutput    // 广播发送结果
  | RequestOutput      // 请求类消息结果（含 request_id）
  | ResponseOutput;    // 响应类消息结果

export type MessageRouting = {
  sender: string;
  senderColor?: string;
  target: string;
  targetColor?: string;
  summary?: string;
  content?: string;
};
```

### 3.3 协议与通信机制

#### 3.3.1 Mailbox 文件协议

基于文件的异步消息队列：

```
文件位置: ~/.claude/teams/{team_name}/inboxes/{agent_name}.json
```

**消息格式** (`TeammateMessage`):
```typescript
{
  from: string;        // 发送者名称
  text: string;        // 消息内容
  timestamp: string;   // ISO 8601 时间戳
  read: boolean;       // 是否已读
  color?: string;      // 发送者颜色（UI 展示）
  summary?: string;    // 消息摘要
}
```

**并发控制**: 使用 `proper-lockfile` 实现文件级锁，配置重试策略：
```typescript
const LOCK_OPTIONS = {
  retries: { retries: 10, minTimeout: 5, maxTimeout: 100 }
};
```

#### 3.3.2 跨会话协议

**UDS 通信**:
- 地址格式: `uds:/path/to/socket.sock`
- 底层通过 `src/utils/udsClient.ts` 的 `sendToUdsSocket()` 实现
- 仅支持普通文本消息（不支持结构化消息）

**Bridge 通信**:
- 地址格式: `bridge:<session-id>`
- 底层通过 `src/bridge/peerSessions.ts` 的 `postInterClaudeMessage()` 实现
- 需要 Remote Control 连接 (`isReplBridgeActive()`)
- 仅支持普通文本消息

### 3.4 权限与安全

#### 3.4.1 权限检查 (`checkPermissions`)

```typescript
async checkPermissions(input, _context) {
  // Bridge 消息需要用户显式确认（跨机器注入风险）
  if (feature('UDS_INBOX') && parseAddress(input.to).scheme === 'bridge') {
    return {
      behavior: 'ask',
      message: `Send a message to Remote Control session ${input.to}?`,
      decisionReason: {
        type: 'safetyCheck',
        reason: 'Cross-machine bridge message requires explicit user consent',
        classifierApprovable: false,
      },
    };
  }
  return { behavior: 'allow', updatedInput: input };
}
```

#### 3.4.2 输入验证 (`validateInput`)

- `to` 字段不能为空
- `to` 不能包含 `@`（强制使用 bare teammate name）
- Bridge/UDS 地址必须有非空的 target
- 普通字符串消息必须提供 `summary`
- 结构化消息不能广播（`to: "*"` 被禁止）
- 结构化消息不能跨会话发送
- `shutdown_response` 必须发送给 `team-lead`
- 拒绝关闭时必须提供 `reason`

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件

| 文件 | 职责 | 关键导出 |
|------|------|----------|
| `SendMessageTool.ts` | 主实现 | `SendMessageTool`, `SendMessageToolOutput` |
| `UI.tsx` | UI 渲染 | `renderToolUseMessage`, `renderToolResultMessage` |
| `constants.ts` | 常量定义 | `SEND_MESSAGE_TOOL_NAME` |
| `prompt.ts` | 工具提示词 | `DESCRIPTION`, `getPrompt()` |

### 4.2 依赖文件

| 文件 | 依赖类型 | 用途 |
|------|----------|------|
| `src/utils/teammateMailbox.ts` | 核心依赖 | Mailbox 读写、结构化消息创建/解析 |
| `src/utils/teammate.ts` | 核心依赖 | 获取当前 agent 身份、team 信息 |
| `src/utils/peerAddress.ts` | 核心依赖 | 地址解析（UDS/Bridge/Other） |
| `src/utils/agentSwarmsEnabled.ts` | 核心依赖 | 功能开关检查 |
| `src/tasks/LocalAgentTask/LocalAgentTask.tsx` | 核心依赖 | Agent 任务管理、消息队列 |
| `src/tasks/InProcessTeammateTask/InProcessTeammateTask.tsx` | 核心依赖 | In-process teammate 任务查找 |
| `src/tools/AgentTool/resumeAgent.ts` | 核心依赖 | 恢复已停止的 Agent |
| `src/utils/swarm/constants.ts` | 常量依赖 | `TEAM_LEAD_NAME` |
| `src/utils/swarm/teamHelpers.ts` | 工具依赖 | 读取 teamFile |
| `src/utils/gracefulShutdown.ts` | 工具依赖 | 优雅退出进程 |
| `src/constants/tools.ts` | 配置依赖 | 工具白名单配置 |

### 4.3 调用方文件

| 文件 | 调用场景 |
|------|----------|
| `src/tools.ts` | 工具注册 (`getSendMessageTool()`) |
| `src/tools/AgentTool/built-in/claudeCodeGuideAgent.ts` | 内置 Agent 引用工具名 |
| `src/tools/AgentTool/prompt.ts` | Agent 提示词引用 |
| `src/coordinator/coordinatorMode.ts` | Coordinator 模式工具白名单 |
| `src/utils/swarm/inProcessRunner.ts` | In-process teammate 工具过滤 |
| `src/utils/permissions/classifierDecision.ts` | 权限分类器引用 |
| `src/utils/messages.ts` | 消息处理引用 |
| `src/utils/teammateMailbox.ts` | Mailbox 引用工具名 |

### 4.4 关键代码片段

#### 4.4.1 工具定义 (SendMessageTool.ts:520-917)

```typescript
export const SendMessageTool: Tool<InputSchema, SendMessageToolOutput> = buildTool({
  name: SEND_MESSAGE_TOOL_NAME,
  searchHint: 'send messages to agent teammates (swarm protocol)',
  maxResultSizeChars: 100_000,
  shouldDefer: true,
  
  isEnabled() { return isAgentSwarmsEnabled(); },
  
  isReadOnly(input) { return typeof input.message === 'string'; },
  
  async call(input, context, canUseTool, assistantMessage) {
    // UDS/Bridge 路由
    if (feature('UDS_INBOX') && typeof input.message === 'string') {
      const addr = parseAddress(input.to);
      if (addr.scheme === 'bridge') { /* ... */ }
      if (addr.scheme === 'uds') { /* ... */ }
    }
    
    // In-Process Agent 路由
    if (typeof input.message === 'string' && input.to !== '*') {
      // 尝试查找并唤醒 Agent
    }
    
    // Mailbox 路由
    if (typeof input.message === 'string') {
      if (input.to === '*') return handleBroadcast(/* ... */);
      return handleMessage(/* ... */);
    }
    
    // 结构化消息路由
    switch (input.message.type) {
      case 'shutdown_request': /* ... */
      case 'shutdown_response': /* ... */
      case 'plan_approval_response': /* ... */
    }
  },
  
  renderToolUseMessage,
  renderToolResultMessage,
});
```

#### 4.4.2 消息写入 Mailbox (teammateMailbox.ts:134-192)

```typescript
export async function writeToMailbox(
  recipientName: string,
  message: Omit<TeammateMessage, 'read'>,
  teamName?: string,
): Promise<void> {
  await ensureInboxDir(teamName);
  const inboxPath = getInboxPath(recipientName, teamName);
  const lockFilePath = `${inboxPath}.lock`;
  
  // 确保文件存在
  try { await writeFile(inboxPath, '[]', { flag: 'wx' }); } catch { /* ... */ }
  
  let release: (() => Promise<void>) | undefined;
  try {
    release = await lockfile.lock(inboxPath, { lockfilePath: lockFilePath, ...LOCK_OPTIONS });
    const messages = await readMailbox(recipientName, teamName);
    messages.push({ ...message, read: false });
    await writeFile(inboxPath, jsonStringify(messages, null, 2), 'utf-8');
  } finally {
    if (release) await release();
  }
}
```

---

## 5. 依赖与外部交互

### 5.1 模块依赖图

```
SendMessageTool
├── 核心依赖
│   ├── teammateMailbox.ts      (Mailbox 操作)
│   ├── teammate.ts             (身份识别)
│   ├── peerAddress.ts          (地址解析)
│   ├── agentSwarmsEnabled.ts   (功能开关)
│   └── gracefulShutdown.ts     (优雅退出)
├── 任务系统
│   ├── LocalAgentTask.tsx      (Agent 任务管理)
│   ├── InProcessTeammateTask.tsx (In-process 任务)
│   └── LocalMainSessionTask.ts (主会话任务识别)
├── Agent 系统
│   ├── resumeAgent.ts          (Agent 恢复)
│   └── AgentTool/              (Agent 工具)
├── Swarm 系统
│   ├── swarm/constants.ts      (常量)
│   ├── swarm/teamHelpers.ts    (Team 文件操作)
│   └── swarm/backends/types.ts (后端类型)
└── 基础设施
    ├── Tool.ts                 (工具基类)
    ├── bridge/                 (Remote Control)
    └── utils/udsClient.ts      (UDS 客户端)
```

### 5.2 外部交互

| 交互对象 | 交互方式 | 说明 |
|----------|----------|------|
| File System | 文件读写 | Mailbox 基于 JSON 文件存储 |
| proper-lockfile | 库调用 | 文件锁实现并发安全 |
| Remote Control | Bridge 协议 | 跨机器消息传递 |
| UDS Socket | Unix Domain Socket | 同机器跨进程通信 |
| GrowthBook | Feature Flag | `tengu_amber_flint` killswitch |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 并发与一致性风险

| 风险点 | 描述 | 缓解措施 |
|--------|------|----------|
| 文件锁竞争 | 多个 Agent 同时写入同一 Mailbox | 使用 `proper-lockfile` 配置 10 次重试 |
| 消息丢失 | 写入过程中进程崩溃 | 文件锁保证原子性，但已写入部分可能损坏 |
| 消息重复 | 网络重试或逻辑错误 | 依赖上层业务幂等处理 |

#### 6.1.2 安全风险

| 风险点 | 描述 | 缓解措施 |
|--------|------|----------|
| 跨机器注入 | Bridge 消息可能被恶意利用 | 强制用户确认 (`behavior: 'ask'`)，分类器不可绕过 |
| 路径遍历 | Mailbox 文件路径拼接 | `sanitizePathComponent` 净化 team/agent 名称 |
| 消息伪造 | 恶意构造结构化消息 | Schema 验证 + 权限检查 |

#### 6.1.3 可靠性风险

| 风险点 | 描述 | 缓解措施 |
|--------|------|----------|
| Bridge 连接断开 | 发送时连接已断开 | 调用前检查 `isReplBridgeActive()` |
| UDS Socket 不存在 | 目标 socket 已关闭 | 异常捕获返回失败结果 |
| Agent 恢复失败 | 停止的 Agent 无法恢复 | 返回错误信息，不阻塞发送方 |

### 6.2 边界情况

#### 6.2.1 输入边界

- `to` 为空字符串 → 验证失败 (errorCode: 9)
- `to` 包含 `@` → 验证失败（强制 bare name）
- `summary` 缺失（普通消息）→ 验证失败
- `message` 为空字符串 → 允许（业务层处理）

#### 6.2.2 运行时边界

- **广播给空团队**: 返回 `success: true`，消息为 "No teammates to broadcast to"
- **发送给自己**: 广播时自动过滤，点对点允许（可能产生循环）
- **Team 不存在**: `handleBroadcast` 抛出错误 "Team does not exist"
- **Bridge 未连接**: 验证失败，提示用户先执行 `/remote-control`

#### 6.2.3 状态边界

- **In-process teammate 已停止**: 尝试恢复，失败则返回错误
- **Local Agent 已停止**: 尝试从 transcript 恢复
- **Mailbox 文件损坏**: `readMailbox` 返回空数组（静默处理）

### 6.3 改进建议

#### 6.3.1 架构层面

1. **消息持久化优化**
   - 当前: 每个 Mailbox 一个 JSON 文件，大团队时性能下降
   - 建议: 考虑分片或引入轻量级队列（如 SQLite）

2. **消息确认机制**
   - 当前: 写入 Mailbox 即视为成功，不保证对方处理
   - 建议: 增加消息 ACK 机制，支持幂等重试

3. **跨会话协议标准化**
   - 当前: UDS/Bridge 仅支持文本消息
   - 建议: 统一协议支持结构化消息，增强互操作性

#### 6.3.2 代码层面

1. **错误处理细化**
   - 当前: 部分错误统一返回 "Failed to send"
   - 建议: 细化错误码，区分网络、文件、权限等问题

2. **日志增强**
   - 当前: 仅调试日志
   - 建议: 增加消息追踪 ID，便于问题排查

3. **测试覆盖**
   - 当前: 未发现直接测试文件
   - 建议: 增加单元测试，覆盖各路由分支和边界情况

#### 6.3.3 安全层面

1. **消息签名**
   - 当前: 依赖文件系统权限保护 Mailbox
   - 建议: 敏感操作增加消息签名验证

2. **速率限制**
   - 当前: 无限制
   - 建议: 增加发送频率限制，防止消息风暴

---

## 7. 附录

### 7.1 相关常量

```typescript
// constants.ts
export const SEND_MESSAGE_TOOL_NAME = 'SendMessage';

// swarm/constants.ts
export const TEAM_LEAD_NAME = 'team-lead';
```

### 7.2 工具白名单

```typescript
// constants/tools.ts
export const IN_PROCESS_TEAMMATE_ALLOWED_TOOLS = new Set([
  TASK_CREATE_TOOL_NAME,
  TASK_GET_TOOL_NAME,
  TASK_LIST_TOOL_NAME,
  TASK_UPDATE_TOOL_NAME,
  SEND_MESSAGE_TOOL_NAME,
  // ...
]);

export const COORDINATOR_MODE_ALLOWED_TOOLS = new Set([
  AGENT_TOOL_NAME,
  TASK_STOP_TOOL_NAME,
  SEND_MESSAGE_TOOL_NAME,
  SYNTHETIC_OUTPUT_TOOL_NAME,
]);
```

### 7.3 参考文档

- `src/utils/teammateMailbox.ts`: Mailbox 完整实现（1000+ 行）
- `src/utils/swarm/`: Swarm 系统完整实现
- `src/tasks/LocalAgentTask/LocalAgentTask.tsx`: Agent 任务系统
- `src/Tool.ts`: 工具基类定义

---

*文档结束*
