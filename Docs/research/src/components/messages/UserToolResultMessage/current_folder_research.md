# UserToolResultMessage 组件研究文档

## 1. 场景与职责

### 1.1 功能定位

`UserToolResultMessage` 是 Claude Code CLI 消息渲染系统的核心组件，专门负责**渲染工具执行结果（tool_result）**的用户界面展示。它位于消息渲染链路的末端，将底层工具执行输出转换为人类可读的终端界面。

### 1.2 核心场景

| 场景 | 描述 |
|------|------|
| **工具成功执行** | 渲染工具正常完成后的输出结果（如文件内容、命令输出等） |
| **工具执行错误** | 渲染工具执行过程中发生的错误信息 |
| **用户取消操作** | 渲染用户主动中断/取消工具执行的反馈 |
| **用户拒绝执行** | 渲染用户拒绝工具权限请求后的反馈 |
| **计划模式拒绝** | 渲染用户在计划模式下拒绝 Claude 提出的方案 |

### 1.3 架构位置

```
Message.tsx (消息总入口)
  └── UserMessage() (用户消息分发)
        └── case "tool_result":
              └── UserToolResultMessage (本组件)
                    ├── UserToolSuccessMessage (成功状态)
                    ├── UserToolErrorMessage (错误状态)
                    ├── UserToolCanceledMessage (取消状态)
                    ├── UserToolRejectMessage (拒绝状态)
                    ├── RejectedPlanMessage (计划拒绝)
                    └── RejectedToolUseMessage (工具使用拒绝)
```

---

## 2. 功能点目的

### 2.1 状态分类渲染

组件通过解析 `ToolResultBlockParam` 的内容，将工具结果分类为四种主要状态：

1. **Canceled（取消）**: 内容以 `CANCEL_MESSAGE` 开头
2. **Rejected（拒绝）**: 内容以 `REJECT_MESSAGE` 开头或等于 `INTERRUPT_MESSAGE_FOR_TOOL_USE`
3. **Error（错误）**: `param.is_error === true`
4. **Success（成功）**: 默认情况，以上都不匹配

### 2.2 工具查找与关联

通过 `useGetToolFromMessages` hook，根据 `tool_use_id` 在消息历史中查找对应的工具定义（Tool）和工具使用请求（ToolUseBlockParam），为后续渲染提供工具特定的渲染逻辑。

### 2.3 分类器审批展示

在 `UserToolSuccessMessage` 中集成自动审批展示功能：
- `BASH_CLASSIFIER` 特性：显示匹配的权限规则
- `TRANSCRIPT_CLASSIFIER` 特性：显示自动模式分类器的审批原因

### 2.4 错误分类处理

`UserToolErrorMessage` 实现了细粒度的错误分类：
- 用户中断检测（`INTERRUPT_MESSAGE_FOR_TOOL_USE`）
- 计划拒绝检测（`PLAN_REJECTION_PREFIX`）
- 带原因的拒绝检测（`REJECT_MESSAGE_WITH_REASON_PREFIX`）
- 分类器拒绝检测（`isClassifierDenial`）

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 Props 定义

```typescript
type Props = {
  param: ToolResultBlockParam;           // SDK 工具结果块参数
  message: NormalizedUserMessage;        // 规范化后的用户消息
  lookups: ReturnType<typeof buildMessageLookups>;  // 消息查找表
  progressMessagesForMessage: ProgressMessage[];    // 进度消息
  style?: 'condensed';                   // 样式变体
  tools: Tools;                          // 可用工具集合
  verbose: boolean;                      // 详细模式
  width: number | string;                // 渲染宽度
  isTranscriptMode?: boolean;            // 转录模式
}
```

#### 3.1.2 工具查找结果

```typescript
// utils.tsx
function useGetToolFromMessages(
  toolUseID: string,
  tools: Tools,
  lookups: ReturnType<typeof buildMessageLookups>
): { tool: Tool; toolUse: ToolUseBlockParam } | null
```

### 3.2 关键流程

#### 3.2.1 主渲染流程 (UserToolResultMessage.tsx)

```
1. 调用 useGetToolFromMessages 获取工具信息
   └─ 如果找不到工具，返回 null（不渲染）

2. 检查内容前缀匹配（按优先级顺序）：
   a. startsWith(CANCEL_MESSAGE) → UserToolCanceledMessage
   b. startsWith(REJECT_MESSAGE) || content === INTERRUPT_MESSAGE_FOR_TOOL_USE → UserToolRejectMessage
   c. param.is_error → UserToolErrorMessage
   d. 默认 → UserToolSuccessMessage
```

#### 3.2.2 成功消息渲染流程 (UserToolSuccessMessage.tsx)

```
1. 获取主题和 isBriefOnly 状态
2. 获取并清理分类器审批信息（useState + useEffect 模式）
3. 验证工具结果数据（outputSchema.safeParse）
4. 调用 tool.renderToolResultMessage 获取工具特定的渲染内容
5. 判断是否以纯文本形式渲染（userFacingName() === ''）
6. 渲染结果 + 分类器审批信息 + HookProgressMessage
```

#### 3.2.3 错误消息渲染流程 (UserToolErrorMessage.tsx)

```
1. 检查 INTERRUPT_MESSAGE_FOR_TOOL_USE → InterruptedByUser
2. 检查 PLAN_REJECTION_PREFIX → RejectedPlanMessage
3. 检查 REJECT_MESSAGE_WITH_REASON_PREFIX → RejectedToolUseMessage
4. 检查 TRANSCRIPT_CLASSIFIER + isClassifierDenial → 分类器拒绝消息
5. 默认调用 tool.renderToolUseErrorMessage 或 FallbackToolUseErrorMessage
```

### 3.3 核心常量定义

```typescript
// src/utils/messages.ts
export const INTERRUPT_MESSAGE = '[Request interrupted by user]'
export const INTERRUPT_MESSAGE_FOR_TOOL_USE = '[Request interrupted by user for tool use]'
export const CANCEL_MESSAGE = "The user doesn't want to take this action right now..."
export const REJECT_MESSAGE = "The user doesn't want to proceed with this tool use..."
export const REJECT_MESSAGE_WITH_REASON_PREFIX = REJECT_MESSAGE + " To tell you how to proceed, the user said:\n"
export const PLAN_REJECTION_PREFIX = 'The agent proposed a plan that was rejected by the user...'
```

### 3.4 工具渲染接口

工具通过实现 `Tool` 接口的渲染方法，自定义其结果显示：

```typescript
// src/Tool.ts
interface Tool {
  // 渲染工具执行结果
  renderToolResultMessage?(
    content: Output,
    progressMessagesForMessage: ProgressMessage<P>[],
    options: {
      style?: 'condensed'
      theme: ThemeName
      tools: Tools
      verbose: boolean
      isTranscriptMode?: boolean
      isBriefOnly?: boolean
      input?: unknown
    }
  ): React.ReactNode

  // 渲染工具执行错误
  renderToolUseErrorMessage?(
    result: ToolResultBlockParam['content'],
    options: {
      progressMessagesForMessage: ProgressMessage<P>[]
      tools: Tools
      verbose: boolean
      isTranscriptMode?: boolean
    }
  ): React.ReactNode

  // 渲染工具被拒绝
  renderToolUseRejectedMessage?(
    input: z.infer<Input>,
    options: {
      columns: number
      messages: Message[]
      style?: 'condensed'
      theme: ThemeName
      tools: Tools
      verbose: boolean
      progressMessagesForMessage: ProgressMessage<P>[]
      isTranscriptMode?: boolean
    }
  ): React.ReactNode
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 组件文件结构

```
src/components/messages/UserToolResultMessage/
├── UserToolResultMessage.tsx      # 主入口组件
├── UserToolSuccessMessage.tsx     # 成功状态渲染
├── UserToolErrorMessage.tsx       # 错误状态渲染
├── UserToolCanceledMessage.tsx    # 取消状态渲染
├── UserToolRejectMessage.tsx      # 拒绝状态渲染
├── RejectedPlanMessage.tsx        # 计划拒绝渲染
├── RejectedToolUseMessage.tsx     # 工具使用拒绝渲染
└── utils.tsx                      # 工具查找 hook
```

### 4.2 调用链

#### 4.2.1 调用方

| 文件 | 函数/组件 | 调用方式 |
|------|----------|----------|
| `src/components/Message.tsx` | `UserMessage()` | `<UserToolResultMessage ... />` |

#### 4.2.2 被调用方

| 组件 | 用途 |
|------|------|
| `UserToolSuccessMessage` | 成功结果渲染 |
| `UserToolErrorMessage` | 错误结果渲染 |
| `UserToolCanceledMessage` | 取消状态渲染 |
| `UserToolRejectMessage` | 拒绝状态渲染 |
| `RejectedPlanMessage` | 计划拒绝专用 |
| `RejectedToolUseMessage` | 工具拒绝专用 |
| `useGetToolFromMessages` | 工具查找 hook |

### 4.3 依赖文件

| 文件路径 | 用途 |
|----------|------|
| `src/Tool.ts` | Tool 类型定义、filterToolProgressMessages、findToolByName |
| `src/types/message.ts` | NormalizedUserMessage、ProgressMessage 类型 |
| `src/utils/messages.ts` | 消息常量、buildMessageLookups |
| `src/utils/classifierApprovals.ts` | 分类器审批状态管理 |
| `src/components/InterruptedByUser.tsx` | 中断提示组件 |
| `src/components/MessageResponse.tsx` | 消息响应容器 |
| `src/components/HookProgressMessage.tsx` | Hook 进度显示 |
| `src/components/FallbackToolUseErrorMessage.tsx` | 默认错误渲染 |
| `src/components/FallbackToolUseRejectedMessage.tsx` | 默认拒绝渲染 |

---

## 5. 依赖与外部交互

### 5.1 外部依赖

#### 5.1.1 SDK 类型

```typescript
import type { ToolResultBlockParam } from '@anthropic-ai/sdk/resources/index.mjs'
```

#### 5.1.2 编译时特性

```typescript
import { feature } from 'bun:bundle'
// 使用: feature('BASH_CLASSIFIER'), feature('TRANSCRIPT_CLASSIFIER'), feature('KAIROS'), feature('KAIROS_BRIEF')
```

### 5.2 状态管理

#### 5.2.1 分类器审批状态

```typescript
// src/utils/classifierApprovals.ts
- getClassifierApproval(toolUseID): string | undefined
- getYoloClassifierApproval(toolUseID): string | undefined
- deleteClassifierApproval(toolUseID): void
```

状态存储在模块级 Map 中，通过 useState 的懒加载初始化器在组件挂载时读取，useEffect 中清理。

#### 5.2.2 App 状态

```typescript
// src/state/AppState.ts
- useAppState(s => s.isBriefOnly): boolean
```

### 5.3 消息查找系统

`buildMessageLookups` 提供 O(1) 复杂度的消息关系查找：

```typescript
type MessageLookups = {
  siblingToolUseIDs: Map<string, Set<string>>          // 同组工具使用 ID
  progressMessagesByToolUseID: Map<string, ProgressMessage[]>  // 进度消息
  inProgressHookCounts: Map<string, Map<HookEvent, number>>    // 进行中 Hook 计数
  resolvedHookCounts: Map<string, Map<HookEvent, number>>      // 已完成 Hook 计数
  toolResultByToolUseID: Map<string, NormalizedMessage>        // 工具结果消息
  toolUseByToolUseID: Map<string, ToolUseBlockParam>            // 工具使用请求
  normalizedMessageCount: number
  resolvedToolUseIDs: Set<string>                      // 已解决工具 ID
  erroredToolUseIDs: Set<string>                       // 错误工具 ID
}
```

### 5.4 主题系统

```typescript
// src/ink.ts
- useTheme(): [ThemeName]
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 数据验证风险

```typescript
// UserToolSuccessMessage.tsx (line 60-63)
const parsedOutput = tool.outputSchema?.safeParse(message.toolUseResult)
if (parsedOutput && !parsedOutput.success) {
  return null
}
```

**风险**: 恢复的会话可能包含旧格式或损坏的 toolUseResult，验证失败会导致结果完全消失（返回 null）。

**缓解**: 已添加注释说明这是为了处理 anthropic/claude-code#39817 问题，与 CollapsedReadSearchContent 采用相同策略。

#### 6.1.2 Hook 位置警告

```typescript
// UserToolSuccessMessage.tsx (line 41-43)
const isBriefOnly = feature('KAIROS') || feature('KAIROS_BRIEF') ?
  // biome-ignore lint/correctness/useHookAtTopLevel: feature() is a compile-time constant
  useAppState(s => s.isBriefOnly) : false
```

**风险**: useAppState hook 不在组件顶部调用，虽然 feature() 是编译时常量，但仍存在 React 规则违反。

#### 6.1.3 分类器状态泄漏

分类器审批状态存储在模块级 Map 中，如果在组件卸载前未调用 `deleteClassifierApproval`，可能导致内存泄漏或状态残留。

### 6.2 边界情况

| 场景 | 行为 |
|------|------|
| 找不到工具定义 | 返回 null，不渲染任何内容 |
| 工具无 renderToolResultMessage | 返回 null（工具选择不在转录中显示结果） |
| userFacingName 返回空字符串 | 以纯文本形式渲染，不应用工具结果宽度约束 |
| 旧会话恢复（无 toolUseResult） | 通过 outputSchema 验证，失败则返回 null |
| 转录模式 + 详细模式 | 显示 Hook 执行统计信息 |

### 6.3 改进建议

#### 6.3.1 错误处理增强

当前 `UserToolErrorMessage` 对特定错误类型的检测依赖字符串前缀匹配，建议：

```typescript
// 建议：添加结构化错误类型
interface ToolErrorMetadata {
  type: 'interrupt' | 'cancel' | 'reject' | 'classifier_denial' | 'plan_rejection' | 'unknown'
  reason?: string
  originalContent: string
}
```

#### 6.3.2 渲染回退优化

当前当 `renderToolResultMessage` 返回 null 时直接不显示，建议添加调试信息：

```typescript
// 建议：在 verbose 模式下显示工具结果被隐藏的提示
if (renderedMessage === null && verbose) {
  return <Text dimColor>[Tool result hidden: {tool.name}]</Text>
}
```

#### 6.3.3 分类器状态管理

建议将分类器审批状态与消息 UUID 绑定，而非 toolUseID，避免以下场景问题：
- 会话恢复后 toolUseID 重复
- 长时间运行的会话中 toolUseID 冲突

#### 6.3.4 类型安全

`UserToolSuccessMessage` 中 `toolResult` 的类型断言 `as never` 存在风险：

```typescript
// 当前代码
const toolResult = parsedOutput?.data ?? message.toolUseResult
const renderedMessage = tool.renderToolResultMessage?.(toolResult as never, ...)
```

建议通过泛型约束确保类型安全。

#### 6.3.5 性能优化

`useGetToolFromMessages` 使用 useMemo 缓存结果，但依赖数组包含整个 `lookups` 对象。如果 lookups 频繁更新（如每来一条进度消息），会导致不必要的重新计算。

建议：
```typescript
// 只依赖需要的具体查找表
const toolUse = lookups.toolUseByToolUseID.get(toolUseID)
const tool = useMemo(() => 
  toolUse ? findToolByName(tools, toolUse.name) : null,
  [toolUse?.name, tools]  // 更细粒度的依赖
)
```

---

## 7. 测试相关

### 7.1 测试文件位置

项目中的测试文件通常位于 `test/` 目录，建议检查以下测试覆盖：

```
test/components/messages/  # 消息组件测试
test/utils/messages.test.ts # 消息工具函数测试
```

### 7.2 关键测试场景

1. **状态分类测试**: 验证 CANCEL/REJECT/ERROR/SUCCESS 的正确分类
2. **工具查找测试**: 验证 useGetToolFromMessages 在各种边界条件下的行为
3. **渲染回退测试**: 验证当工具无自定义渲染器时的回退行为
4. **分类器审批测试**: 验证 BASH_CLASSIFIER 和 TRANSCRIPT_CLASSIFIER 的显示逻辑

---

## 8. 版本历史与变更

| 日期 | 变更 | 文件 |
|------|------|------|
| 2024 | 初始实现 | UserToolResultMessage.tsx |
| 2024 | 添加分类器审批显示 | UserToolSuccessMessage.tsx |
| 2024 | 添加 outputSchema 验证 | UserToolSuccessMessage.tsx |
| 2024 | 添加 HookProgressMessage 集成 | UserToolSuccessMessage.tsx |

---

*文档生成时间: 2026-03-31*
*研究范围: src/components/messages/UserToolResultMessage/**/* + 直接依赖*
