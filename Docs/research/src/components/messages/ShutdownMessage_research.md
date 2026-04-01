# ShutdownMessage.tsx 技术研究报告

## 1. 场景与职责

### 1.1 使用场景

`ShutdownMessage` 组件是 Claude Code CLI 中 Agent Swarm 功能的重要组成部分，专门用于处理团队成员之间的关机请求和响应。主要应用于以下场景：

1. **关机请求**: 团队负责人（team leader）向团队成员发送关机请求，要求其优雅地停止工作
2. **关机批准**: 团队成员同意关机请求，确认正在退出
3. **关机拒绝**: 团队成员拒绝关机请求，继续工作
4. **收件箱摘要**: 在消息列表中显示关机相关消息的简短摘要

### 1.2 核心职责

- **请求渲染**: 以警告样式显示关机请求，包含请求者信息和原因
- **批准处理**: 关机批准由调用方直接处理，组件返回 null
- **拒绝渲染**: 以微妙样式显示关机拒绝消息，包含原因和后续建议
- **消息解析**: 解析 JSON 格式的关机消息
- **摘要生成**: 提供 `getShutdownMessageSummary` 工具函数

### 1.3 在系统中的位置

该组件是 Agent Swarm 通信协议的一部分，与 `PlanApprovalMessage` 等组件共同实现团队成员间的结构化通信。

---

## 2. 功能点目的

### 2.1 关机请求显示

**视觉设计**:
- 使用 `warning` 主题色（通常为黄色/橙色）的圆角边框
- 显示请求者名称
- 可选显示关机原因

**目的**:
- 突出显示重要的系统级请求
- 警告色引起用户注意
- 提供足够信息让用户做出决定

**代码实现**:
```typescript
<Box flexDirection="column" marginY={1}>
  <Box borderStyle="round" borderColor="warning" ...>
    <Box marginBottom={1}>
      <Text color="warning" bold>
        Shutdown request from {request.from}
      </Text>
    </Box>
    {request.reason && (
      <Box>
        <Text>Reason: {request.reason}</Text>
      </Box>
    )}
  </Box>
</Box>
```

### 2.2 关机拒绝显示

**视觉设计**:
- 使用 `subtle` 主题色（通常为灰色）的圆角边框
- 相比请求更加低调，表示这是一个响应而非需要行动的请求
- 显示拒绝原因（如果有）
- 提供后续行动建议

**目的**:
- 告知请求者关机被拒绝
- 提供拒绝原因
- 建议可以稍后再次请求

**代码实现**:
```typescript
<Box flexDirection="column" marginY={1}>
  <Box borderStyle="round" borderColor="subtle" ...>
    <Text color="subtle" bold>
      Shutdown rejected by {response.from}
    </Text>
    {response.reason && (
      <Box marginTop={1} borderStyle="dashed" ...>
        <Text>Reason: {response.reason}</Text>
      </Box>
    )}
    <Box marginTop={1}>
      <Text dimColor>
        Teammate is continuing to work. You may request shutdown again later.
      </Text>
    </Box>
  </Box>
</Box>
```

### 2.3 消息格式化工具

**`getShutdownMessageSummary` 函数**:

支持三种消息类型的摘要生成：

1. **关机请求**:
   ```
   [Shutdown Request from {from}] {reason}
   ```

2. **关机批准**:
   ```
   [Shutdown Approved] {from} is now exiting
   ```

3. **关机拒绝**:
   ```
   [Shutdown Rejected] {from}: {reason}
   ```

**目的**:
- 在收件箱等空间受限的场景提供简洁信息
- 统一消息摘要格式
- 帮助快速识别消息类型

---

## 3. 具体技术实现

### 3.1 组件架构

**三个主要导出函数**:

```typescript
// 1. 请求显示组件
export function ShutdownRequestDisplay(
  props: ShutdownRequestProps
): React.ReactNode;

// 2. 拒绝显示组件
export function ShutdownRejectedDisplay(
  props: ShutdownRejectedProps
): React.ReactNode;

// 3. 消息渲染分发器
export function tryRenderShutdownMessage(
  content: string
): React.ReactNode | null;

// 4. 摘要生成工具
export function getShutdownMessageSummary(
  content: string
): string | null;
```

### 3.2 React Compiler Memoization

**ShutdownRequestDisplay** (7 个缓存槽位):
```typescript
const $ = _c(7);
// $[0-1]: 标题组件（"Shutdown request from X"）
// $[2-3]: 原因组件（条件渲染）
// $[4-6]: 最终容器组件
```

**ShutdownRejectedDisplay** (8 个缓存槽位):
```typescript
const $ = _c(8);
// $[0-1]: 标题组件（"Shutdown rejected by X"）
// $[2-3]: 原因组件（条件渲染）
// $[4]: 后续建议（静态，sentinel）
// $[5-7]: 最终容器组件
```

### 3.3 消息解析流程

```
原始消息内容（JSON 字符串）
         │
         ▼
isShutdownRequest() ──► ShutdownRequestMessage?
         │
         ▼
isShutdownApproved() ──► ShutdownApprovedMessage?
（由调用方处理，组件返回 null）
         │
         ▼
isShutdownRejected() ──► ShutdownRejectedMessage?
         │
         ▼
   解析结果
         │
    ┌────┴────┐
    ▼         ▼
  请求类型   拒绝类型
    │         │
    ▼         ▼
Request    Rejected
Display    Display
```

### 3.4 关键数据结构

**关机请求消息**:
```typescript
type ShutdownRequestMessage = {
  type: 'shutdown_request';
  requestId: string;
  from: string;
  reason?: string;
  timestamp: string;
};
```

**关机批准消息**:
```typescript
type ShutdownApprovedMessage = {
  type: 'shutdown_approved';
  requestId: string;
  from: string;
  timestamp: string;
  paneId?: string;        // 可选的终端面板 ID
  backendType?: string;   // 可选的后端类型
};
```

**关机拒绝消息**:
```typescript
type ShutdownRejectedMessage = {
  type: 'shutdown_rejected';
  requestId: string;
  from: string;
  reason: string;
  timestamp: string;
};
```

---

## 4. 关键代码路径与文件引用

### 4.1 组件文件

| 文件路径 | 职责 |
|---------|------|
| `/src/components/messages/ShutdownMessage.tsx` | 组件主实现 |

### 4.2 依赖文件

| 文件路径 | 用途 |
|---------|------|
| `/src/ink.ts` | UI 基础组件（Box, Text） |
| `/src/utils/teammateMailbox.ts` | 消息类型定义和解析函数 |

### 4.3 关键代码路径

**路径 1: 请求渲染**
```
ShutdownRequestDisplay({ request })
  → Box(flexDirection="column", marginY={1})
    → Box(borderStyle="round", borderColor="warning", paddingX={1}, paddingY={1})
      → Box(marginBottom={1})
        → Text(color="warning", bold) ["Shutdown request from {from}"]
      → request.reason && Box
        → Text ["Reason: {reason}"]
```

**路径 2: 拒绝渲染**
```
ShutdownRejectedDisplay({ response })
  → Box(flexDirection="column", marginY={1})
    → Box(borderStyle="round", borderColor="subtle", paddingX={1}, paddingY={1})
      → Text(color="subtle", bold) ["Shutdown rejected by {from}"]
      → response.reason && Box(marginTop={1}, borderStyle="dashed"...)
        → Text ["Reason: {response.reason}"]
      → Box(marginTop={1})
        → Text(dimColor) ["Teammate is continuing to work..."]
```

**路径 3: 消息分发**
```
tryRenderShutdownMessage(content)
  → isShutdownRequest(content)
    → true: 返回 <ShutdownRequestDisplay request={request} />
  → isShutdownApproved(content)
    → true: 返回 null（由调用方处理）
  → isShutdownRejected(content)
    → true: 返回 <ShutdownRejectedDisplay response={rejected} />
  → 返回 null
```

**路径 4: 摘要生成**
```
getShutdownMessageSummary(content)
  → isShutdownRequest(content)
    → 返回 `[Shutdown Request from ${from}]${reason ? ` ${reason}` : ''}`
  → isShutdownApproved(content)
    → 返回 `[Shutdown Approved] ${from} is now exiting`
  → isShutdownRejected(content)
    → 返回 `[Shutdown Rejected] ${from}: ${reason}`
  → 返回 null
```

---

## 5. 依赖与外部交互

### 5.1 类型依赖

**来自 teammateMailbox.ts**:
```typescript
import {
  isShutdownApproved,
  isShutdownRejected,
  isShutdownRequest,
  type ShutdownRejectedMessage,
  type ShutdownRequestMessage,
} from '../../utils/teammateMailbox.js';
```

### 5.2 UI 组件依赖

```typescript
import { Box, Text } from '../../ink.js';
```

### 5.3 交互关系图

```
┌─────────────────────────────────────────┐
│ ShutdownMessage.tsx                     │
├─────────────────────────────────────────┤
│ 组件:                                   │
│   - ShutdownRequestDisplay              │
│   - ShutdownRejectedDisplay             │
│ 工具函数:                               │
│   - tryRenderShutdownMessage            │
│   - getShutdownMessageSummary           │
├─────────────────────────────────────────┤
│ 依赖:                                   │
│ ◄── ink.ts (Box, Text)                  │
│ ◄── teammateMailbox.ts                  │
│     - ShutdownRequestMessage            │
│     - ShutdownRejectedMessage           │
│     - ShutdownApprovedMessage           │
│     - isShutdownRequest                 │
│     - isShutdownApproved                │
│     - isShutdownRejected                │
└─────────────────────────────────────────┘
              │
              ▼
┌─────────────────────────────────────────┐
│ 调用方                                  │
│ - 消息渲染管线                          │
│ - 收件箱队列                            │
│ - PlanApprovalMessage.tsx               │
│   (formatTeammateMessageContent)        │
└─────────────────────────────────────────┘
```

### 5.4 数据流

```
团队负责人
     │
     ▼
sendShutdownRequestToMailbox()
     │
     ▼
写入目标成员邮箱
     │
     ▼
目标成员读取消息
     │
     ▼
tryRenderShutdownMessage()
     │
     ├──► ShutdownRequest ──► 渲染警告边框请求
     │
     ├──► ShutdownApproved ──► 返回 null（调用方处理）
     │
     └──► ShutdownRejected ──► 渲染微妙边框拒绝
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

**安全风险**:
1. **消息伪造**: 如果邮箱文件被篡改，可能显示虚假的关机请求
   - 缓解: 邮箱系统使用文件锁和权限控制

**用户体验风险**:
2. **误操作**: 用户可能误点或误操作导致意外关机
   - 缓解: 关机请求需要显式响应（批准/拒绝）

**技术风险**:
3. **消息解析失败**: JSON 解析可能失败
   - 缓解: 所有解析函数都使用 try-catch

### 6.2 边界情况

| 场景 | 当前行为 | 评估 |
|------|---------|------|
| `reason` 为空字符串 | 不显示原因区域 | ✅ 合理 |
| `from` 为空字符串 | 显示 "from " 或 "by " 后无名称 | ⚠️ 应使用默认值 |
| 无效 JSON 内容 | `tryRenderShutdownMessage` 返回 null | ✅ 安全 |
| 消息类型不匹配 | `getShutdownMessageSummary` 返回 null | ✅ 安全 |
| 关机批准消息 | 组件返回 null，由调用方处理 | ⚠️ 应在文档中明确说明 |

### 6.3 改进建议

**功能增强**:

1. **添加时间显示**:
```typescript
// 显示请求发送时间
<Text dimColor>Received {formatRelativeTime(timestamp)}</Text>
```

2. **支持批量关机请求**:
```typescript
// 当向多个成员发送关机请求时，显示批量状态
type BatchShutdownRequest = {
  type: 'batch_shutdown_request';
  targets: string[];
  // ...
};
```

3. **添加确认倒计时**:
```typescript
// 自动关机倒计时，除非用户明确拒绝
const [countdown, setCountdown] = useState(30);
useEffect(() => {
  const timer = setInterval(() => {
    setCountdown(c => c > 0 ? c - 1 : 0);
  }, 1000);
  return () => clearInterval(timer);
}, []);
```

**代码质量**:

1. **添加 Props 校验**:
```typescript
import { z } from 'zod';

const ShutdownRequestSchema = z.object({
  type: z.literal('shutdown_request'),
  requestId: z.string().uuid(),
  from: z.string().min(1),
  reason: z.string().optional(),
  timestamp: z.string().datetime(),
});
```

2. **提取样式常量**:
```typescript
const SHUTDOWN_STYLES = {
  request: {
    borderColor: 'warning',
    titleColor: 'warning',
    icon: '⚠',
  },
  rejected: {
    borderColor: 'subtle',
    titleColor: 'subtle',
    icon: '✗',
  },
} as const;
```

3. **单元测试**:
```typescript
describe('ShutdownMessage', () => {
  it('renders request with warning border', () => {
    // ...
  });
  
  it('renders rejected with subtle border', () => {
    // ...
  });
  
  it('handles missing reason gracefully', () => {
    // ...
  });
  
  it('getShutdownMessageSummary handles all types', () => {
    // ...
  });
});
```

**可访问性**:

1. **ARIA 标签**:
```typescript
<Box 
  borderStyle="round" 
  borderColor="warning"
  role="alertdialog"
  aria-label="Shutdown request"
>
```

2. **键盘导航**: 支持 Tab 键聚焦到操作按钮

**架构改进**:

1. **统一消息渲染器注册**:
```typescript
// 与 PlanApprovalMessage 类似的插件式架构
messageRenderers.register('shutdown_request', {
  component: ShutdownRequestDisplay,
  summary: getShutdownMessageSummary,
});
```

2. **国际化支持**:
```typescript
const { t } = useTranslation();
<Text color="warning" bold>
  {t('shutdown.requestTitle', { from })}
</Text>
```

### 6.4 设计决策说明

**为什么关机批准由调用方处理？**

代码注释说明:
```typescript
// Shutdown approved is handled inline by the caller — skip it here
if (isShutdownApproved(content)) {
  return null;
}
```

原因:
1. 关机批准通常伴随着实际的关机动作
2. 调用方需要将批准消息与系统状态同步
3. 避免重复渲染或状态不一致

**为什么拒绝使用 subtle 颜色而非 error？**

设计考量:
1. 拒绝关机是正常的工作流程，不是错误
2. subtle 颜色表示"信息性"而非"警告性"
3. 避免给用户造成负面情绪

### 6.5 相关 Issue 追踪

- 需要监控的指标: 关机请求响应率、平均响应时间
- 需要收集的反馈: 关机流程的易用性、是否需要更多上下文信息
