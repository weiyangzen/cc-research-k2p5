# PlanApprovalMessage.tsx 技术研究报告

## 1. 场景与职责

### 1.1 使用场景

`PlanApprovalMessage` 组件是 Claude Code CLI 中 Agent Swarm 功能的核心 UI 组件，专门用于处理计划审批相关的消息显示。主要应用于以下场景：

1. **计划审批请求**: 当团队成员（worker agent）完成计划制定并需要团队负责人（team leader）审批时
2. **计划审批响应**: 显示团队负责人对计划的批准或拒绝决定
3. **队友消息格式化**: 在收件箱、消息列表等场景中格式化显示计划相关的结构化消息摘要
4. **多代理协作**: 支持 Plan Mode V2 中的多代理协作工作流

### 1.2 核心职责

- **请求渲染**: 以视觉突出的方式显示计划审批请求，包含计划内容和文件路径
- **响应渲染**: 区分显示批准（绿色）和拒绝（红色）两种状态
- **Markdown 支持**: 计划内容支持 Markdown 格式渲染
- **消息格式化**: 提供 `formatTeammateMessageContent` 工具函数，统一处理队友消息摘要
- **结构化消息解析**: 解析 JSON 格式的计划审批消息

### 1.3 在系统中的位置

该组件是 Agent Swarm 消息系统的关键组成部分，与 `ShutdownMessage`、`TaskAssignmentMessage` 等组件共同构成队友间结构化通信的 UI 层。

---

## 2. 功能点目的

### 2.1 计划审批请求显示

**视觉设计**:
- 使用 `planMode` 主题色（通常为紫色/蓝色）的圆角边框
- 显示请求者名称
- 使用 Markdown 渲染计划内容
- 显示计划文件路径

**目的**:
- 突出显示需要用户（团队负责人）注意的重要消息
- 提供完整的计划内容预览
- 明确标识消息来源

### 2.2 计划审批响应显示

#### 批准状态
```typescript
if (response.approved) {
  // 绿色边框 + 勾选标记
  // 显示 "Plan Approved by {senderName}"
  // 提示 "You can now proceed with implementation..."
}
```

#### 拒绝状态
```typescript
if (!response.approved) {
  // 红色边框 + 叉号标记
  // 显示 "Plan Rejected by {senderName}"
  // 显示反馈内容（如果有）
  // 提示 "Please revise your plan..."
}
```

**设计决策**:
- 使用颜色编码（绿色=成功，红色=失败）提供即时视觉反馈
- 批准/拒绝使用不同的边框样式和图标
- 拒绝时显示详细反馈，帮助请求者改进计划

### 2.3 消息格式化工具

**`formatTeammateMessageContent` 函数**:

该函数是队友消息系统的核心格式化工具，支持多种消息类型：

1. **计划审批消息**: 返回 `[Plan Approval Request from X]` 或 `[Plan Approved/Rejected]`
2. **关机消息**: 委托给 `getShutdownMessageSummary`
3. **空闲通知**: 显示任务完成状态和摘要
4. **任务分配**: 委托给 `getTaskAssignmentSummary`
5. **队友终止**: 解析特殊 JSON 格式

**目的**:
- 在收件箱队列等空间受限的场景提供简洁摘要
- 统一不同消息类型的显示格式
- 帮助用户快速识别消息类型和内容

---

## 3. 具体技术实现

### 3.1 组件架构

**三个主要导出函数**:

```typescript
// 1. 请求显示组件
export function PlanApprovalRequestDisplay(
  props: PlanApprovalRequestProps
): React.ReactNode;

// 2. 响应显示组件
export function PlanApprovalResponseDisplay(
  props: PlanApprovalResponseProps
): React.ReactNode;

// 3. 消息格式化工具
export function formatTeammateMessageContent(content: string): string;
```

**辅助函数**:
```typescript
// 尝试渲染计划审批消息
export function tryRenderPlanApprovalMessage(
  content: string, 
  senderName: string
): React.ReactNode | null;

// 获取计划审批摘要（内部使用）
function getPlanApprovalSummary(content: string): string | null;

// 获取空闲通知摘要（内部使用）
function getIdleNotificationSummary(msg: IdleNotificationMessage): string;
```

### 3.2 React Compiler Memoization

**PlanApprovalRequestDisplay** (10 个缓存槽位):
```typescript
const $ = _c(10);
// $[0-1]: 头部组件（"Plan Approval Request from X"）
// $[2-3]: Markdown 内容区域
// $[4-5]: 计划文件路径
// $[6-9]: 最终容器组件
```

**PlanApprovalResponseDisplay** (13 个缓存槽位):
```typescript
const $ = _c(13);
// 批准分支:
//   $[0-1]: 批准标题
//   $[2]: 成功提示（静态，sentinel）
//   $[3-4]: 批准容器
// 拒绝分支:
//   $[5-6]: 拒绝标题
//   $[7-8]: 反馈内容（条件渲染）
//   $[9]: 修订提示（静态，sentinel）
//   $[10-12]: 拒绝容器
```

### 3.3 消息解析流程

```
原始消息内容（JSON 字符串）
         │
         ▼
isPlanApprovalRequest() ──► PlanApprovalRequestMessage?
         │
         ▼
isPlanApprovalResponse() ──► PlanApprovalResponseMessage?
         │
         ▼
   解析结果
         │
    ┌────┴────┐
    ▼         ▼
 请求类型    响应类型
    │         │
    ▼         ▼
Request    Response
Display    Display
```

### 3.4 关键数据结构

**计划审批请求消息**:
```typescript
type PlanApprovalRequestMessage = {
  type: 'plan_approval_request';
  from: string;
  timestamp: string;
  planFilePath: string;
  planContent: string;
  requestId: string;
};
```

**计划审批响应消息**:
```typescript
type PlanApprovalResponseMessage = {
  type: 'plan_approval_response';
  requestId: string;
  approved: boolean;
  feedback?: string;
  timestamp: string;
  permissionMode?: PermissionMode;
};
```

**空闲通知消息**:
```typescript
type IdleNotificationMessage = {
  type: 'idle_notification';
  from: string;
  timestamp: string;
  idleReason?: 'available' | 'interrupted' | 'failed';
  summary?: string;
  completedTaskId?: string;
  completedStatus?: 'resolved' | 'blocked' | 'failed';
  failureReason?: string;
};
```

---

## 4. 关键代码路径与文件引用

### 4.1 组件文件

| 文件路径 | 职责 |
|---------|------|
| `/src/components/messages/PlanApprovalMessage.tsx` | 组件主实现 |

### 4.2 依赖文件

| 文件路径 | 用途 |
|---------|------|
| `/src/ink.ts` | UI 基础组件（Box, Text） |
| `/src/components/Markdown.tsx` | Markdown 内容渲染 |
| `/src/utils/teammateMailbox.ts` | 消息类型定义和解析函数 |
| `/src/utils/slowOperations.ts` | JSON 解析（jsonParse） |
| `/src/components/messages/ShutdownMessage.tsx` | getShutdownMessageSummary |
| `/src/components/messages/TaskAssignmentMessage.tsx` | getTaskAssignmentSummary |

### 4.3 关键代码路径

**路径 1: 请求渲染**
```
PlanApprovalRequestDisplay({ request })
  → Box(flexDirection="column", marginY={1})
    → Box(borderStyle="round", borderColor="planMode")
      → Box(marginBottom={1})
        → Text(color="planMode", bold) ["Plan Approval Request from {from}"]
      → Box(borderStyle="dashed", borderLeft=false, borderRight=false)
        → Markdown [planContent]
      → Text(dimColor) ["Plan file: {planFilePath}"]
```

**路径 2: 批准响应渲染**
```
PlanApprovalResponseDisplay({ response, senderName })
  → response.approved === true
  → Box(flexDirection="column", marginY={1})
    → Box(borderStyle="round", borderColor="success")
      → Text(color="success", bold) ["✓ Plan Approved by {senderName}"]
      → Box(marginTop={1})
        → Text ["You can now proceed with implementation..."]
```

**路径 3: 拒绝响应渲染**
```
PlanApprovalResponseDisplay({ response, senderName })
  → response.approved === false
  → Box(flexDirection="column", marginY={1})
    → Box(borderStyle="round", borderColor="error")
      → Text(color="error", bold) ["✗ Plan Rejected by {senderName}"]
      → response.feedback && Box(...)
        → Text ["Feedback: {feedback}"]
      → Box(marginTop={1})
        → Text(dimColor) ["Please revise your plan..."]
```

**路径 4: 消息格式化**
```
formatTeammateMessageContent(content)
  → getPlanApprovalSummary(content)
    → isPlanApprovalRequest(content) → 返回请求摘要
    → isPlanApprovalResponse(content) → 返回响应摘要
  → getShutdownMessageSummary(content)
  → isIdleNotification(content) → getIdleNotificationSummary
  → getTaskAssignmentSummary(content)
  → 尝试解析 teammate_terminated JSON
  → 返回原始内容
```

---

## 5. 依赖与外部交互

### 5.1 类型依赖

**来自 teammateMailbox.ts**:
```typescript
import {
  type IdleNotificationMessage,
  isIdleNotification,
  isPlanApprovalRequest,
  isPlanApprovalResponse,
  type PlanApprovalRequestMessage,
  type PlanApprovalResponseMessage,
} from '../../utils/teammateMailbox.js';
```

**来自其他消息组件**:
```typescript
import { getShutdownMessageSummary } from './ShutdownMessage.js';
import { getTaskAssignmentSummary } from './TaskAssignmentMessage.js';
```

### 5.2 UI 组件依赖

```typescript
import { Markdown } from '../../components/Markdown.js';
import { Box, Text } from '../../ink.js';
```

### 5.3 工具函数依赖

```typescript
import { jsonParse } from '../../utils/slowOperations.js';
```

使用 `jsonParse` 而非原生 `JSON.parse` 的原因:
- `jsonParse` 是慢操作包装器，用于追踪性能
- 提供统一的错误处理
- 支持大型 JSON 的流式解析

### 5.4 交互关系图

```
┌─────────────────────────────────────────┐
│ PlanApprovalMessage.tsx                 │
├─────────────────────────────────────────┤
│ 组件:                                   │
│   - PlanApprovalRequestDisplay          │
│   - PlanApprovalResponseDisplay         │
│ 工具函数:                               │
│   - tryRenderPlanApprovalMessage        │
│   - formatTeammateMessageContent        │
├─────────────────────────────────────────┤
│ 依赖:                                   │
│ ◄── teammateMailbox.ts                  │
│     - PlanApprovalRequestMessage        │
│     - PlanApprovalResponseMessage       │
│     - isPlanApprovalRequest             │
│     - isPlanApprovalResponse            │
│     - IdleNotificationMessage           │
│ ◄── Markdown.tsx                        │
│ ◄── ink.ts (Box, Text)                  │
│ ◄── slowOperations.ts (jsonParse)       │
│ ◄── ShutdownMessage.tsx                 │
│ ◄── TaskAssignmentMessage.tsx           │
└─────────────────────────────────────────┘
              │
              ▼
┌─────────────────────────────────────────┐
│ 调用方                                  │
│ - 消息渲染管线                          │
│ - 收件箱队列                            │
│ - Transcript 视图                       │
└─────────────────────────────────────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

**安全风险**:
1. **Markdown 注入**: 计划内容直接传递给 Markdown 组件渲染
   - 如果计划内容包含恶意 Markdown，可能导致 UI 问题
   - 缓解: Markdown 组件应已处理 XSS 防护

**数据风险**:
2. **JSON 解析失败**: `jsonParse` 可能抛出异常
   - 缓解: 所有解析函数都包裹在 try-catch 中

**性能风险**:
3. **长计划内容**: 如果 `planContent` 非常长，Markdown 渲染可能耗时
   - 缓解: Markdown 组件有 token 缓存机制

### 6.2 边界情况

| 场景 | 当前行为 | 评估 |
|------|---------|------|
| `planContent` 为空字符串 | 渲染空 Markdown 区域 | ⚠️ 应显示占位符 |
| `planFilePath` 为空 | 显示 "Plan file: " 后无内容 | ⚠️ 应隐藏该行 |
| `feedback` 为空字符串 | 不显示反馈区域 | ✅ 合理 |
| `senderName` 为空 | 显示 "by " 后无名称 | ⚠️ 应使用默认值 |
| 无效 JSON 内容 | `formatTeammateMessageContent` 返回原始内容 | ✅ 合理 |
| 嵌套 Markdown 代码块 | 正常渲染 | ✅ 支持 |

### 6.3 改进建议

**功能增强**:

1. **计划内容截断**:
```typescript
const MAX_PLAN_LENGTH = 5000;
const displayContent = planContent.length > MAX_PLAN_LENGTH 
  ? planContent.slice(0, MAX_PLAN_LENGTH) + '\n\n... (content truncated)'
  : planContent;
```

2. **添加时间戳显示**:
```typescript
// 在请求/响应中显示相对时间（如 "2 minutes ago"）
<Text dimColor>{formatRelativeTime(timestamp)}</Text>
```

3. **支持计划版本对比**:
```typescript
// 显示与之前版本的差异
{previousVersion && <PlanDiff previous={previousVersion} current={planContent} />}
```

**代码质量**:

1. **添加 Props 校验**:
```typescript
import { z } from 'zod';

const PlanApprovalRequestPropsSchema = z.object({
  request: z.object({
    from: z.string().min(1),
    timestamp: z.string().datetime(),
    planFilePath: z.string(),
    planContent: z.string(),
    requestId: z.string().uuid(),
  }),
});
```

2. **提取常量**:
```typescript
const BORDER_STYLES = {
  request: { color: 'planMode', icon: '' },
  approved: { color: 'success', icon: '✓' },
  rejected: { color: 'error', icon: '✗' },
} as const;
```

3. **单元测试覆盖**:
```typescript
describe('PlanApprovalMessage', () => {
  it('renders request correctly', () => {
    // ...
  });
  
  it('renders approval with correct styling', () => {
    // ...
  });
  
  it('renders rejection with feedback', () => {
    // ...
  });
  
  it('formatTeammateMessageContent handles all message types', () => {
    // ...
  });
});
```

**可访问性**:

1. **ARIA 标签**:
```typescript
<Box 
  borderStyle="round" 
  borderColor="planMode"
  aria-label="Plan approval request"
  role="article"
>
```

2. **键盘导航**: 支持 Tab 键聚焦和 Enter 键操作

**架构改进**:

1. **统一消息渲染器注册**:
```typescript
// 使用插件式架构注册消息渲染器
const messageRenderers = new Map<string, MessageRenderer>();

messageRenderers.register('plan_approval_request', {
  component: PlanApprovalRequestDisplay,
  summary: getPlanApprovalSummary,
});
```

2. **国际化支持**:
```typescript
import { useTranslation } from 'react-i18n';

const { t } = useTranslation();
<Text>{t('planApproval.requestTitle', { from })}</Text>
```

### 6.4 相关 Issue 追踪

- 需要监控的指标: 计划内容平均长度、审批响应时间
- 需要收集的反馈: 计划显示的可读性、审批流程的易用性
