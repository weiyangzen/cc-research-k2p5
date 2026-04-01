# src/schemas 目录研究文档

## 目录概述

`src/schemas` 目录包含 Claude Code 的 Zod 模式定义文件，主要用于定义和验证 hooks（钩子）的数据结构。该目录通过提取共享模式来解决循环依赖问题。

---

## 场景与职责

### 核心职责

`src/schemas/hooks.ts` 文件是 Claude Code hooks 系统的核心模式定义文件，承担以下职责：

1. **打破循环依赖**：将原本位于 `src/utils/settings/types.ts` 中的 hook 相关模式提取到独立文件，解决 `settings/types.ts` 与 `plugins/schemas.ts` 之间的循环导入问题。

2. **定义 Hook 数据结构**：使用 Zod 库定义所有 hook 类型的运行时验证模式，包括：
   - 命令钩子（BashCommandHook）
   - 提示词钩子（PromptHook）
   - HTTP 钩子（HttpHook）
   - Agent 钩子（AgentHook）

3. **提供类型导出**：从 Zod 模式推断并导出 TypeScript 类型，供整个代码库使用。

### 使用场景

- **设置验证**：验证用户 `settings.json` 中的 hooks 配置
- **插件验证**：验证插件 manifest 中的 hooks 定义
- **Agent 定义**：验证 Agent  frontmatter 中的 hooks 配置
- **Skill 加载**：验证 Skill frontmatter 中的 hooks 配置
- **运行时类型安全**：为 hook 执行系统提供类型保障

---

## 功能点目的

### 1. HookCommandSchema - Hook 命令模式

**目的**：定义可持久化的 hook 命令的联合类型模式。

**包含的 Hook 类型**：
- `command`：执行 shell 命令（bash 或 PowerShell）
- `prompt`：使用 LLM 评估提示词
- `agent`：使用 Agent 执行验证任务
- `http`：发送 HTTP POST 请求

**排除的类型**：
- `callback` 类型（函数钩子）- 无法持久化到 JSON，仅在内存中使用

### 2. HookMatcherSchema - Hook 匹配器模式

**目的**：定义 hook 事件与 hook 命令列表的关联结构。

**结构**：
```typescript
{
  matcher?: string;      // 匹配模式（如工具名 "Write"）
  hooks: HookCommand[];  // 匹配的 hook 列表
}
```

### 3. HooksSchema - Hooks 配置模式

**目的**：定义完整的 hooks 配置结构，以 hook 事件为键的局部记录。

**结构**：
```typescript
Partial<Record<HookEvent, HookMatcher[]>>
```

**支持的事件**（来自 `HOOK_EVENTS`）：
- `PreToolUse` / `PostToolUse` / `PostToolUseFailure` - 工具使用前后
- `SessionStart` / `SessionEnd` - 会话生命周期
- `Setup` - 初始化设置
- `Stop` / `StopFailure` - 停止操作
- `SubagentStart` / `SubagentStop` - 子代理生命周期
- `PreCompact` / `PostCompact` - 上下文压缩
- `PermissionRequest` / `PermissionDenied` - 权限相关
- `Notification` - 通知事件
- `UserPromptSubmit` - 用户提交提示词
- `TeammateIdle` - 队友空闲
- `TaskCreated` / `TaskCompleted` - 任务生命周期
- `Elicitation` / `ElicitationResult` - 引导交互
- `ConfigChange` - 配置变更
- `WorktreeCreate` / `WorktreeRemove` - 工作树操作
- `InstructionsLoaded` - 指令加载
- `CwdChanged` / `FileChanged` - 目录/文件变更

### 4. IfConditionSchema - 条件过滤模式

**目的**：提供权限规则语法的条件过滤，支持基于工具名和输入的预过滤。

**示例**：
- `"Bash(git *)"` - 只匹配 git 相关的 Bash 命令
- `"Read(*.ts)"` - 只匹配 TypeScript 文件的读取

---

## 具体技术实现

### 关键流程

#### 1. 模式构建流程

```typescript
// 内部工厂函数构建各个 hook 类型模式
function buildHookSchemas() {
  const BashCommandHookSchema = z.object({...})
  const PromptHookSchema = z.object({...})
  const HttpHookSchema = z.object({...})
  const AgentHookSchema = z.object({...})
  return { ... }
}

// 导出联合模式
export const HookCommandSchema = lazySchema(() => {
  const { ... } = buildHookSchemas()
  return z.discriminatedUnion('type', [...])
})
```

#### 2. 懒加载模式 (Lazy Schema)

使用 `lazySchema` 工具函数延迟模式构建，避免模块加载时的循环依赖：

```typescript
export const lazySchema = <T>(factory: () => T): (() => T) => {
  let cached: T | undefined
  return () => (cached ??= factory())
}
```

#### 3. 类型推断

从 Zod 模式推断 TypeScript 类型：

```typescript
export type HookCommand = z.infer<ReturnType<typeof HookCommandSchema>>
export type BashCommandHook = Extract<HookCommand, { type: 'command' }>
export type PromptHook = Extract<HookCommand, { type: 'prompt' }>
export type AgentHook = Extract<HookCommand, { type: 'agent' }>
export type HttpHook = Extract<HookCommand, { type: 'http' }>
export type HookMatcher = z.infer<ReturnType<typeof HookMatcherSchema>>
export type HooksSettings = Partial<Record<HookEvent, HookMatcher[]>>
```

### 数据结构

#### BashCommandHook 结构

| 字段 | 类型 | 描述 |
|------|------|------|
| type | `'command'` | 类型标识 |
| command | `string` | 要执行的 shell 命令 |
| if | `string?` | 条件过滤规则 |
| shell | `'bash' \| 'powershell'?` | 解释器类型 |
| timeout | `number?` | 超时时间（秒） |
| statusMessage | `string?` | 自定义状态消息 |
| once | `boolean?` | 是否只执行一次 |
| async | `boolean?` | 是否后台异步执行 |
| asyncRewake | `boolean?` | 是否后台执行并在 exit code 2 时唤醒模型 |

#### PromptHook 结构

| 字段 | 类型 | 描述 |
|------|------|------|
| type | `'prompt'` | 类型标识 |
| prompt | `string` | LLM 提示词（支持 `$ARGUMENTS` 占位符） |
| if | `string?` | 条件过滤规则 |
| timeout | `number?` | 超时时间（秒） |
| model | `string?` | 指定模型（如 "claude-sonnet-4-6"） |
| statusMessage | `string?` | 自定义状态消息 |
| once | `boolean?` | 是否只执行一次 |

#### HttpHook 结构

| 字段 | 类型 | 描述 |
|------|------|------|
| type | `'http'` | 类型标识 |
| url | `string` | POST 请求的 URL |
| if | `string?` | 条件过滤规则 |
| timeout | `number?` | 超时时间（秒） |
| headers | `Record<string, string>?` | 请求头（支持 `$VAR` 环境变量） |
| allowedEnvVars | `string[]?` | 允许插值的环境变量白名单 |
| statusMessage | `string?` | 自定义状态消息 |
| once | `boolean?` | 是否只执行一次 |

#### AgentHook 结构

| 字段 | 类型 | 描述 |
|------|------|------|
| type | `'agent'` | 类型标识 |
| prompt | `string` | Agent 验证提示词 |
| if | `string?` | 条件过滤规则 |
| timeout | `number?` | 超时时间（秒，默认 60） |
| model | `string?` | 指定模型（默认 Haiku） |
| statusMessage | `string?` | 自定义状态消息 |
| once | `boolean?` | 是否只执行一次 |

### 协议与命令

#### Hook 输出协议

Hook 可以通过 stdout 返回 JSON 输出控制执行流程：

**同步响应**：
```json
{
  "continue": false,           // 是否继续执行
  "suppressOutput": true,      // 是否隐藏 stdout
  "stopReason": "message",     // 停止原因
  "decision": "approve|block", // 权限决策
  "reason": "explanation",     // 决策解释
  "systemMessage": "warning",  // 系统警告消息
  "hookSpecificOutput": {...}  // 事件特定输出
}
```

**异步响应**：
```json
{
  "async": true,
  "asyncTimeout": 300000
}
```

---

## 关键代码路径与文件引用

### 核心文件

| 文件路径 | 职责 |
|----------|------|
| `src/schemas/hooks.ts` | 本文件 - Hook 模式定义 |
| `src/utils/lazySchema.ts` | 懒加载模式工具函数 |
| `src/utils/shell/shellProvider.ts` | Shell 类型定义 (`SHELL_TYPES`) |
| `src/entrypoints/agentSdkTypes.ts` | SDK 类型定义 (`HOOK_EVENTS`, `HookEvent`) |

### 导入本文件的模块

| 文件路径 | 用途 |
|----------|------|
| `src/utils/settings/types.ts` | 重新导出 hook 模式和类型，用于设置验证 |
| `src/utils/plugins/schemas.ts` | 在 `PluginHooksSchema` 中使用 `HooksSchema` |

### 通过 settings/types.ts 间接使用的模块

| 文件路径 | 用途 |
|----------|------|
| `src/utils/hooks.ts` | Hook 执行系统，使用 `HookCommand` 类型 |
| `src/utils/hooks/sessionHooks.ts` | 会话 hook 管理 |
| `src/utils/hooks/hooksSettings.ts` | Hook 设置管理 |
| `src/tools/AgentTool/loadAgentsDir.ts` | Agent 定义中的 hooks 验证 |
| `src/skills/loadSkillsDir.ts` | Skill frontmatter hooks 解析 |
| `src/utils/plugins/pluginLoader.ts` | 插件 hooks 加载 |
| `src/utils/plugins/validatePlugin.ts` | 插件验证 |

### Hook 执行流程路径

```
1. 配置加载
   src/utils/settings/settings.ts 
   → src/utils/settings/types.ts (HooksSchema 验证)
   → src/schemas/hooks.ts (模式定义)

2. Hook 匹配
   src/utils/hooks.ts:getMatchingHooks()
   → 使用 HookMatcher 类型匹配事件和工具

3. Hook 执行
   src/utils/hooks.ts:executeHooks()
   → src/utils/hooks.ts:execCommandHook() (command 类型)
   → src/utils/hooks/execPromptHook.ts (prompt 类型)
   → src/utils/hooks/execAgentHook.ts (agent 类型)
   → src/utils/hooks/execHttpHook.ts (http 类型)

4. 输出处理
   src/utils/hooks.ts:parseHookOutput()
   → src/types/hooks.ts:hookJSONOutputSchema (验证)
```

---

## 依赖与外部交互

### 直接依赖

```typescript
// Zod v4 用于模式定义
import { z } from 'zod/v4'

// SDK 事件和类型
import { HOOK_EVENTS, type HookEvent } from 'src/entrypoints/agentSdkTypes.js'

// 懒加载工具
import { lazySchema } from '../utils/lazySchema.js'

// Shell 类型定义
import { SHELL_TYPES } from '../utils/shell/shellProvider.js'
```

### 依赖关系图

```
src/schemas/hooks.ts
├── zod/v4 (外部库)
├── src/entrypoints/agentSdkTypes.js
│   └── HOOK_EVENTS (常量数组)
│   └── HookEvent (类型)
├── src/utils/lazySchema.js
│   └── lazySchema (工具函数)
└── src/utils/shell/shellProvider.js
    └── SHELL_TYPES (['bash', 'powershell'])
```

### 被依赖关系图

```
src/schemas/hooks.ts
├── src/utils/settings/types.ts (重新导出)
│   ├── src/utils/hooks.ts
│   ├── src/utils/hooks/sessionHooks.ts
│   ├── src/utils/hooks/hooksSettings.ts
│   └── ... (所有使用 hook 类型的模块)
└── src/utils/plugins/schemas.ts
    ├── PluginHooksSchema
    └── PluginManifestHooksSchema
```

### 与 Hook 事件系统的交互

- **事件定义**：`HOOK_EVENTS` 来自 `src/entrypoints/agentSdkTypes.ts`
- **事件处理**：`src/utils/hooks/hookEvents.ts` 处理 hook 执行事件广播
- **会话 Hook**：`src/utils/hooks/sessionHooks.ts` 管理内存中的 session 级别 hooks

---

## 风险、边界与改进建议

### 已知风险

#### 1. 循环依赖风险

**现状**：虽然本文件旨在打破循环依赖，但仍存在复杂的依赖关系。

**风险点**：
- `src/utils/settings/types.ts` 导入并重新导出本文件
- `src/utils/plugins/schemas.ts` 导入本文件用于 `PluginHooksSchema`
- 多个模块通过 settings/types.ts 间接依赖本文件

**缓解措施**：
- 使用 `lazySchema` 延迟模式构建
- 类型导入与值导入分离

#### 2. AgentHook prompt 字段限制

**问题**：代码注释明确指出不要在 `AgentHookSchema.prompt` 上添加 `.transform()`：

```typescript
// DO NOT add .transform() here. This schema is used by parseSettingsFile,
// and updateSettingsForSource round-trips the parsed result through
// JSON.stringify — a transformed function value is silently dropped,
// deleting the user's prompt from settings.json (gh-24920, CC-79).
```

**影响**：无法对 prompt 进行运行时转换，限制了程序化构造 AgentHook 的灵活性。

#### 3. 模式版本兼容性

**风险**：Zod v4 与 v3 的 API 差异可能导致升级问题。

**现状**：项目使用 `zod/v4` 子路径导入。

### 边界情况

#### 1. Hook 类型扩展

**边界**：添加新的 hook 类型需要修改：
- `buildHookSchemas()` 工厂函数
- `HookCommandSchema` 联合类型
- 相关类型导出

#### 2. 事件类型扩展

**边界**：`HOOK_EVENTS` 数组定义在 `agentSdkTypes.ts`，添加新事件需要：
- 更新 `HOOK_EVENTS` 常量
- 更新 `src/types/hooks.ts` 中的响应模式（`hookSpecificOutput`）
- 更新 hook 执行逻辑以处理新事件

#### 3. 条件过滤限制

**边界**：`if` 条件仅支持权限规则语法，仅适用于工具相关事件：
- `PreToolUse`
- `PostToolUse`
- `PostToolUseFailure`
- `PermissionRequest`

### 改进建议

#### 1. 模式文档化

**建议**：为每个模式字段添加更详细的 JSDoc 注释，包括：
- 字段用途说明
- 有效值范围
- 使用示例

#### 2. 验证错误改进

**建议**：添加自定义错误消息，帮助用户理解配置错误：

```typescript
// 示例改进
const BashCommandHookSchema = z.object({
  command: z.string().min(1, "Command cannot be empty"),
  timeout: z.number().positive().max(3600, "Timeout cannot exceed 1 hour"),
})
```

#### 3. 类型安全增强

**建议**：考虑使用 `z.strictObject()` 替代 `z.object()` 防止意外字段：

```typescript
// 当前
const BashCommandHookSchema = z.object({...})

// 建议（需要评估兼容性影响）
const BashCommandHookSchema = z.strictObject({...})
```

#### 4. Hook 执行超时默认

**建议**：为所有 hook 类型添加合理的默认超时，避免无限挂起：

```typescript
timeout: z.number().positive().default(60).describe('Timeout in seconds (default: 60)')
```

#### 5. URL 验证增强

**建议**：为 `HttpHookSchema.url` 添加更严格的 URL 协议限制：

```typescript
url: z.string().url().refine(
  url => url.startsWith('https://'),
  "HTTP hooks must use HTTPS for security"
)
```

#### 6. 测试覆盖

**建议**：添加专门的单元测试验证：
- 各 hook 类型的序列化/反序列化
- 模式验证错误消息
- 边界值处理

### 监控与调试

**现有机制**：
- `src/utils/hooks/hookEvents.ts` 提供 hook 执行事件广播
- `src/utils/debug.ts` 提供调试日志记录

**建议增强**：
- 添加 hook 模式验证失败的指标收集
- 提供 hook 配置健康检查工具

---

## 附录：类型定义速查

### HookCommand 联合类型

```typescript
type HookCommand = 
  | { type: 'command'; command: string; shell?: 'bash' | 'powershell'; ... }
  | { type: 'prompt'; prompt: string; model?: string; ... }
  | { type: 'agent'; prompt: string; model?: string; ... }
  | { type: 'http'; url: string; headers?: Record<string, string>; ... }
```

### HooksSettings 类型

```typescript
type HooksSettings = Partial<Record<
  'PreToolUse' | 'PostToolUse' | 'SessionStart' | ...,
  Array<{ matcher?: string; hooks: HookCommand[] }>
>>
```

### 相关常量

```typescript
// 来自 agentSdkTypes.ts
const HOOK_EVENTS = [
  'PreToolUse', 'PostToolUse', 'PostToolUseFailure',
  'Notification', 'UserPromptSubmit', 'SessionStart',
  'SessionEnd', 'Stop', 'StopFailure', 'SubagentStart',
  'SubagentStop', 'PreCompact', 'PostCompact',
  'PermissionRequest', 'PermissionDenied', 'Setup',
  'TeammateIdle', 'TaskCreated', 'TaskCompleted',
  'Elicitation', 'ElicitationResult', 'ConfigChange',
  'WorktreeCreate', 'WorktreeRemove', 'InstructionsLoaded',
  'CwdChanged', 'FileChanged',
] as const

// 来自 shellProvider.ts
const SHELL_TYPES = ['bash', 'powershell'] as const
```
