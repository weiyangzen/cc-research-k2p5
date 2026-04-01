# coreSchemas.ts 深度研究文档

## 场景与职责

`coreSchemas.ts` 是 Claude Code SDK 的核心类型定义文件，作为 SDK 数据类型的单一可信源（single source of truth）。该文件使用 Zod 库定义了所有可序列化的 SDK 数据类型的 schema，这些 schema 用于：

1. **运行时数据验证** - 确保进出 CLI 的消息符合预期格式
2. **TypeScript 类型生成** - 通过 `scripts/generate-sdk-types.ts` 脚本从 schema 生成 TypeScript 类型定义
3. **跨语言/跨平台通信** - 为 SDK 消费者（如 Python SDK）提供结构化的数据契约

该文件位于 `src/entrypoints/sdk/` 目录，是 SDK 类型系统的基石。与之配合的是 `coreTypes.ts`（类型导出入口）和 `controlSchemas.ts`（控制协议 schema）。

## 功能点目的

### 1. 模型使用统计 (Model Usage)
定义了 API 调用成本和令牌使用情况的追踪结构：
- `ModelUsageSchema` - 包含 input/output tokens、缓存令牌、搜索请求数、成本 USD、上下文窗口大小等

### 2. 输出格式 (Output Format)
支持结构化输出（JSON Schema）：
- `OutputFormatTypeSchema` - 目前仅支持 'json_schema'
- `JsonSchemaOutputFormatSchema` - 包含 JSON Schema 定义

### 3. 配置类型 (Config Types)
- `ApiKeySourceSchema` - API 密钥来源（user/project/org/temporary/oauth）
- `ConfigScopeSchema` - 配置作用域（local/user/project）
- `SdkBetaSchema` - Beta 功能标识
- `ThinkingConfigSchema` - 扩展思考配置（adaptive/enabled/disabled 三种模式）

### 4. MCP 服务器配置
支持多种 MCP 传输类型：
- **stdio** - 本地进程通信（命令 + 参数 + 环境变量）
- **sse** - Server-Sent Events（URL + Headers）
- **http** - HTTP 传输
- **sdk** - 进程内 SDK 服务器（名称标识）
- **claudeai-proxy** - Claude.ai 代理（仅输出）

`McpServerStatusSchema` 提供服务器连接状态的完整描述，包括工具列表、能力、错误信息等。

### 5. 权限系统 (Permission System)
精细的权限控制结构：
- `PermissionUpdateDestinationSchema` - 更新目标（userSettings/projectSettings/localSettings/session/cliArg）
- `PermissionBehaviorSchema` - 行为类型（allow/deny/ask）
- `PermissionUpdateSchema` - 支持 addRules/replaceRules/removeRules/setMode/addDirectories/removeDirectories 六种更新类型
- `PermissionResultSchema` - 权限决策结果（allow/deny）
- `PermissionModeSchema` - 权限模式（default/acceptEdits/bypassPermissions/plan/dontAsk）

### 6. Hook 系统
定义了 23 种 Hook 事件类型（`HOOK_EVENTS` 常量数组）：
- 工具生命周期：PreToolUse, PostToolUse, PostToolUseFailure
- 会话生命周期：SessionStart, SessionEnd, Setup
- 权限相关：PermissionRequest, PermissionDenied
- 任务/子代理：SubagentStart, SubagentStop, TaskCreated, TaskCompleted
- 压缩：PreCompact, PostCompact
- 文件系统：WorktreeCreate, WorktreeRemove, CwdChanged, FileChanged
- 配置：ConfigChange, InstructionsLoaded
- 其他：Notification, UserPromptSubmit, Stop, StopFailure, TeammateIdle, Elicitation, ElicitationResult

每个 Hook 事件都有对应的输入 schema（`*HookInputSchema`）和特定输出 schema（`*HookSpecificOutputSchema`）。

### 7. SDK 消息类型
定义了 CLI 与 SDK 消费者之间传递的所有消息类型：

**用户消息**：
- `SDKUserMessageSchema` - 普通用户消息
- `SDKUserMessageReplaySchema` - 重放消息（带 isReplay 标记）

**助手消息**：
- `SDKAssistantMessageSchema` - 完整助手消息
- `SDKPartialAssistantMessageSchema` - 流式事件（stream_event）
- `SDKStreamlinedTextMessageSchema` - 简化文本（移除 thinking 和 tool_use）
- `SDKStreamlinedToolUseSummaryMessageSchema` - 工具使用摘要

**系统消息**：
- `SDKSystemMessageSchema` - 初始化消息（subtype: init）
- `SDKCompactBoundaryMessageSchema` - 压缩边界（subtype: compact_boundary）
- `SDKStatusMessageSchema` - 状态更新（subtype: status）
- `SDKPostTurnSummaryMessageSchema` - 回合后摘要（subtype: post_turn_summary）
- `SDKAPIRetryMessageSchema` - API 重试通知（subtype: api_retry）
- `SDKLocalCommandOutputMessageSchema` - 本地命令输出（subtype: local_command_output）
- `SDKHookStartedMessageSchema` / `SDKHookProgressMessageSchema` / `SDKHookResponseMessageSchema` - Hook 执行事件
- `SDKTaskStartedMessageSchema` / `SDKTaskProgressMessageSchema` / `SDKTaskNotificationMessageSchema` - 任务生命周期
- `SDKSessionStateChangedMessageSchema` - 会话状态变化
- `SDKElicitationCompleteMessageSchema` - MCP 引导完成
- `SDKPromptSuggestionMessageSchema` - 提示建议

**结果消息**：
- `SDKResultSuccessSchema` / `SDKResultErrorSchema` - 执行结果（成功/错误）

**速率限制**：
- `SDKRateLimitInfoSchema` / `SDKRateLimitEventSchema` - 详细的速率限制信息

### 8. 代理定义 (Agent Definition)
`AgentDefinitionSchema` 定义了子代理的完整配置：
- 描述、允许/禁止的工具列表
- 系统提示词、模型选择
- MCP 服务器配置
- 关键系统提醒（实验性）
- 技能预加载、初始提示词
- 最大回合数、后台运行、内存作用域
- 推理努力级别、权限模式

### 9. 会话信息
`SDKSessionInfoSchema` 提供会话元数据：
- sessionId、summary、lastModified
- fileSize、customTitle、firstPrompt
- gitBranch、cwd、tag、createdAt

## 具体技术实现

### Lazy Schema 模式
所有 schema 都使用 `lazySchema()` 包装，这是一个延迟求值工厂模式：

```typescript
export const ModelUsageSchema = lazySchema(() =>
  z.object({
    inputTokens: z.number(),
    // ...
  })
)
```

**目的**：
- 避免模块加载时的循环依赖问题
- 延迟 schema 构造到首次访问时
- 支持 schema 之间的交叉引用

`lazySchema` 实现（`src/utils/lazySchema.ts`）：
```typescript
export function lazySchema<T>(factory: () => T): () => T {
  let cached: T | undefined
  return () => (cached ??= factory())
}
```

### Discriminated Unions
Hook 输入使用 Zod 的 `z.discriminatedUnion` 实现类型安全的多态：

```typescript
export const PermissionUpdateSchema = lazySchema(() =>
  z.discriminatedUnion('type', [
    z.object({ type: z.literal('addRules'), ... }),
    z.object({ type: z.literal('replaceRules'), ... }),
    // ...
  ])
)
```

### 类型推断
所有类型都通过 Zod 的 `z.infer` 推导：

```typescript
export type ModelUsage = z.infer<ReturnType<typeof ModelUsageSchema>>
```

### 外部类型占位符
对于无法直接序列化的外部类型（如 Anthropic SDK 的消息类型），使用 `z.unknown()` 占位：

```typescript
export const APIUserMessagePlaceholder = lazySchema(() => z.unknown())
```

类型生成脚本使用 `TypeOverrideMap` 在生成时替换为正确的 TypeScript 类型引用。

## 关键代码路径与文件引用

### 导入依赖
- `zod/v4` - Zod schema 验证库
- `../../utils/lazySchema.js` - 延迟 schema 工厂

### 被引用路径
| 文件 | 用途 |
|------|------|
| `src/entrypoints/sdk/coreTypes.ts` | 重新导出生成的类型 |
| `src/entrypoints/sdk/controlSchemas.ts` | 导入基础 schema（PermissionModeSchema, HookEventSchema 等）|
| `src/entrypoints/agentSdkTypes.ts` | 聚合导出 SDK 公共 API |
| `src/cli/structuredIO.ts` | 使用 schema 进行消息验证 |
| `src/utils/hooks/hookEvents.ts` | 使用 HOOK_EVENTS 常量 |
| `src/cli/print.ts` | 处理 SDK 消息类型 |

### 类型生成流程
```
coreSchemas.ts (Zod schemas)
    ↓
scripts/generate-sdk-types.ts (生成脚本)
    ↓
coreTypes.generated.ts (生成的 TypeScript 类型)
    ↓
coreTypes.ts (重新导出)
```

## 依赖与外部交互

### 运行时依赖
- **zod/v4** - Schema 定义和验证
- **@anthropic-ai/sdk** - 外部消息类型（通过占位符引用）
- **@modelcontextprotocol/sdk** - MCP 相关类型

### 内部依赖
- `src/utils/lazySchema.ts` - 延迟加载工具
- `src/entrypoints/sandboxTypes.ts` - 沙箱配置类型

### 消费者
- SDK 实现者（Python SDK 等）通过控制协议使用这些 schema
- CLI 内部模块（structuredIO, print.ts 等）用于消息序列化/反序列化
- Bridge 模块用于 claude.ai 集成

## 风险、边界与改进建议

### 潜在风险

1. **循环依赖风险**
   - 虽然使用 `lazySchema` 缓解了模块加载时的循环依赖，但运行时交叉引用仍可能导致问题
   - 建议：定期运行依赖分析工具检测循环

2. **Schema 与生成类型不同步**
   - 如果开发者修改了 schema 但没有重新运行生成脚本，类型定义会过时
   - 建议：在 CI 中添加检查，确保生成的文件与 schema 一致

3. **Zod v4 兼容性**
   - 项目使用 Zod v4（较新版本），API 与 v3 有差异
   - 建议：锁定版本，避免自动升级导致破坏

4. **外部类型占位符的脆弱性**
   - `z.unknown()` 占位符在运行时不提供任何验证
   - 建议：考虑使用更严格的 branded types 或自定义验证

### 边界情况

1. **大消息处理**
   - `SDKMessageSchema` 是一个巨大的 union 类型，包含 20+ 种消息变体
   - Zod 的 union 验证在大量消息时可能有性能开销

2. **Hook 事件扩展**
   - 新增 Hook 事件需要在多个地方同步更新：
     - `HOOK_EVENTS` 常量数组
     - 对应的 `*HookInputSchema`
     - `HookInputSchema` union
     - 可能还需要 `*HookSpecificOutputSchema`

3. **MCP 服务器配置演进**
   - 新的传输类型需要更新 `McpServerConfigForProcessTransportSchema`
   - 注意 `claudeai-proxy` 是输出专用的，不应出现在输入配置中

### 改进建议

1. **模块化拆分**
   - 当前文件约 1900 行，可考虑按功能拆分为：
     - `messageSchemas.ts` - 消息相关 schema
     - `permissionSchemas.ts` - 权限相关 schema
     - `hookSchemas.ts` - Hook 相关 schema
     - `mcpSchemas.ts` - MCP 相关 schema

2. **文档生成**
   - 利用 Zod schema 的 `.describe()` 注释自动生成 API 文档
   - 目前很多 schema 已有描述，可以进一步利用

3. **版本控制**
   - 考虑为 schema 添加版本标识，便于 SDK 消费者处理兼容性

4. **测试覆盖**
   - 为复杂 schema（如 `PermissionUpdateSchema` 的 discriminated union）添加单元测试
   - 验证边界情况（空数组、可选字段缺失等）

5. **性能优化**
   - 对于高频消息类型（如 `SDKPartialAssistantMessageSchema`），考虑使用更轻量的验证策略
   - 评估是否需要预编译 schema
