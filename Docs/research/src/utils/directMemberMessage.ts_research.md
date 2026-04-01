# Research: src/utils/directMemberMessage.ts

## 场景与职责

该模块实现“直接给团队成员发消息”的语法解析与发送逻辑。用户在输入框中以 `@agent-name message` 格式输入内容时，系统绕过主模型，直接将消息投递到对应团队成员的 mailbox。这是多智能体（multi-agent / team）协作功能的一部分。

## 功能点目的

1. **解析直接成员消息 (`parseDirectMemberMessage`)**
   - 正则匹配 `^@([\w-]+)\s+(.+)$s`（`s` flag 使 `.` 匹配换行符）。
   - 提取 `recipientName` 与 `message`。
   - 对 message 做 `trim()`，空消息返回 `null`。

2. **发送直接成员消息 (`sendDirectMemberMessage`)**
   - 检查 `teamContext` 与 `writeToMailbox` 函数是否存在；缺失则返回 `no_team_context` 错误。
   - 在 `teamContext.teammates` 中按 `name` 精确查找接收者；未找到则返回 `unknown_recipient`。
   - 构造 mailbox 消息对象：`{ from: 'user', text: message, timestamp: ISO 时间戳 }`。
   - 调用 `writeToMailbox(recipientName, message, teamContext.teamName)` 完成投递。
   - 返回 `success: true` 与 `recipientName`。

## 具体技术实现

- **正则约束**：recipient name 限定为 `[\w-]+`，即字母、数字、下划线、连字符。
- **类型设计**：
  - `DirectMessageResult` 为联合类型，区分成功与两种失败原因。
  - `WriteToMailboxFn` 为抽象写入函数，由调用方注入，实现层解耦。
- **无状态**：模块不维护任何内部状态，纯函数 + 单次异步调用。

## 关键代码路径与文件引用

- 当前文件：`src/utils/directMemberMessage.ts`
- 被调用方：
  - `src/components/PromptInput/PromptInput.tsx`（用户输入提交时检测 `@` 语法并调用发送）
- 依赖：
  - `src/state/AppState.js` → `AppState['teamContext']` 类型

## 依赖与外部交互

| 依赖 | 说明 |
|------|------|
| `AppState.teamContext` | 包含当前团队名称与队友列表 |
| `writeToMailbox` (注入) | 实际的 mailbox 写入实现，由 PromptInput 层传入 |

## 风险、边界与改进建议

- **风险**：正则仅支持单 `@` 提及；若用户输入 `@agent1 @agent2 message`，只有第一个 agent 被识别，第二个会被当作 message 内容的一部分。
- **边界**：`sendDirectMemberMessage` 按 `name` 做精确匹配，大小写敏感；若队友名大小写不一致会导致 `unknown_recipient`。
- **边界**：模块本身不做任何权限检查，完全依赖调用方在注入 `writeToMailbox` 前完成鉴权。
- **改进建议**：
  1. 支持多 recipient 解析（如 `@agent1 @agent2 message`）。
  2. 增加大小写不敏感的 fallback 匹配，提升用户体验。
  3. 在 `DirectMessageResult` 中增加 `message` 字段回显，便于 UI 层显示发送内容确认。
