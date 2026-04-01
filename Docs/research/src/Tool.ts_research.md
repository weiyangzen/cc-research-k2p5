# Tool.ts 深度研究文档

## 1. 场景与职责

### 1.1 定位
`Tool.ts` 是 Claude Code CLI 的工具系统核心类型定义模块。它定义了所有工具的接口、类型和基础工具函数，是整个工具子系统的类型基础。该模块是代码库中引用最广泛的类型文件之一。

### 1.2 核心职责
- **工具类型定义**: 定义完整的 Tool 接口，包含 30+ 个方法和属性
- **工具查找和匹配**: 提供 `findToolByName` 和 `toolMatchesName` 函数
- **工具构建器**: 提供 `buildTool` 函数，为工具提供安全的默认值
- **进度类型定义**: 定义各种工具进度数据类型
- **工具使用上下文**: 定义 `ToolUseContext`，贯穿整个工具执行流程
- **权限上下文**: 定义 `ToolPermissionContext`，管理工具权限

### 1.3 使用场景
- **工具定义**: 所有具体工具（BashTool、FileEditTool 等）实现 Tool 接口
- **工具查找**: 根据名称或别名查找工具
- **工具执行**: 传递 ToolUseContext 执行工具
- **权限检查**: 基于 ToolPermissionContext 进行权限决策
- **UI 渲染**: 工具消息的渲染和进度显示

---

## 2. 功能点目的

### 2.1 Tool 接口

#### 2.1.1 设计目标
Tool 接口是 Claude Code 工具系统的核心抽象，定义了工具必须实现的所有方法：

```typescript
export type Tool<Input extends AnyObject, Output, P extends ToolProgressData> = {
  name: string                    // 工具名称
  aliases?: string[]              // 别名（向后兼容）
  searchHint?: string             // 工具搜索提示
  call(...): Promise<ToolResult<Output>>  // 核心执行方法
  description(...): Promise<string>       // 工具描述（用于系统提示）
  prompt(...): Promise<string>            // 用户可见提示
  inputSchema: Input              // Zod 输入 schema
  inputJSONSchema?: ToolInputJSONSchema   // JSON Schema 输入定义
  outputSchema?: z.ZodType<unknown>       // 输出 schema
  // ... 30+ 其他方法和属性
}
```

#### 2.1.2 核心方法

| 方法 | 用途 |
|------|------|
| `call` | 执行工具，返回结果 |
| `description` | 生成系统提示中的工具描述 |
| `prompt` | 生成用户可见的工具提示 |
| `checkPermissions` | 检查工具执行权限 |
| `validateInput` | 验证工具输入 |
| `isReadOnly` | 判断是否只读操作 |
| `isDestructive` | 判断是否具有破坏性 |
| `isConcurrencySafe` | 判断是否支持并发执行 |

#### 2.1.3 UI 渲染方法

| 方法 | 用途 |
|------|------|
| `renderToolUseMessage` | 渲染工具使用消息 |
| `renderToolResultMessage` | 渲染工具结果消息 |
| `renderToolUseProgressMessage` | 渲染进度消息 |
| `renderToolUseRejectedMessage` | 渲染拒绝消息 |
| `renderToolUseErrorMessage` | 渲染错误消息 |
| `renderGroupedToolUse` | 渲染分组工具使用 |

### 2.2 ToolUseContext

#### 2.2.1 设计目标
`ToolUseContext` 是工具执行时的完整上下文，包含执行所需的所有依赖：

```typescript
export type ToolUseContext = {
  options: {              // 配置选项
    commands: Command[]
    tools: Tools
    mainLoopModel: string
    thinkingConfig: ThinkingConfig
    mcpClients: MCPServerConnection[]
    // ...
  }
  abortController: AbortController
  readFileState: FileStateCache
  getAppState(): AppState
  setAppState(f: (prev: AppState) => AppState): void
  // ... 20+ 其他字段
}
```

#### 2.2.2 关键字段说明

| 字段 | 用途 |
|------|------|
| `options` | 工具执行配置，包含所有可用工具和命令 |
| `abortController` | 中止信号，用于取消长时间运行的工具 |
| `readFileState` | 文件读取状态缓存，避免重复读取 |
| `getAppState/setAppState` | 应用状态访问和修改 |
| `handleElicitation` | MCP URL 引导处理回调 |
| `messages` | 当前对话消息历史 |
| `discoveredSkillNames` | 本轮发现的技能名称（遥测） |
| `contentReplacementState` | 工具结果预算的内容替换状态 |
| `renderedSystemPrompt` | 父级渲染的系统提示（fork 子代理使用） |

### 2.3 ToolPermissionContext

#### 2.3.1 设计目标
管理工具权限的完整上下文，支持多种权限模式和规则：

```typescript
export type ToolPermissionContext = DeepImmutable<{
  mode: PermissionMode                    // 当前权限模式
  additionalWorkingDirectories: Map<string, AdditionalWorkingDirectory>
  alwaysAllowRules: ToolPermissionRulesBySource
  alwaysDenyRules: ToolPermissionRulesBySource
  alwaysAskRules: ToolPermissionRulesBySource
  isBypassPermissionsModeAvailable: boolean
  isAutoModeAvailable?: boolean
  shouldAvoidPermissionPrompts?: boolean  // 避免权限提示（后台代理）
  awaitAutomatedChecksBeforeDialog?: boolean  // 等待自动检查（协调器工作器）
  prePlanMode?: PermissionMode            // 计划模式前的权限模式
}>
```

#### 2.3.2 权限模式
- `default`: 默认模式，根据规则决定
- `acceptEdits`: 自动接受编辑操作
- `bypassPermissions`: 绕过权限检查
- `dontAsk`: 不询问，使用默认行为
- `plan`: 计划模式
- `auto`: 自动模式（基于分类器）
- `bubble`: 气泡模式（协调器）

### 2.4 工具查找和匹配

#### 2.4.1 toolMatchesName
```typescript
export function toolMatchesName(
  tool: { name: string; aliases?: string[] },
  name: string,
): boolean {
  return tool.name === name || (tool.aliases?.includes(name) ?? false)
}
```

支持主名称和别名匹配。

#### 2.4.2 findToolByName
```typescript
export function findToolByName(tools: Tools, name: string): Tool | undefined {
  return tools.find(t => toolMatchesName(t, name))
}
```

在工具列表中查找匹配的工具。

### 2.5 buildTool 构建器

#### 2.5.1 设计目标
为工具提供安全的默认值，避免每个工具重复实现相同逻辑：

```typescript
export function buildTool<D extends AnyToolDef>(def: D): BuiltTool<D> {
  return {
    ...TOOL_DEFAULTS,
    userFacingName: () => def.name,
    ...def,
  } as BuiltTool<D>
}
```

#### 2.5.2 默认值（Fail-Closed）

| 属性 | 默认值 | 说明 |
|------|--------|------|
| `isEnabled` | `() => true` | 默认启用 |
| `isConcurrencySafe` | `() => false` | 假设不安全（保守） |
| `isReadOnly` | `() => false` | 假设写入操作（保守） |
| `isDestructive` | `() => false` | 假设非破坏性 |
| `checkPermissions` | `allow` | 允许，依赖通用权限系统 |
| `toAutoClassifierInput` | `''` | 跳过分类器 |
| `userFacingName` | `name` | 使用工具名称 |

### 2.6 工具进度系统

#### 2.6.1 ToolProgressData 类型
```typescript
export type ToolProgressData =
  | BashProgress
  | MCPProgress
  | AgentToolProgress
  | SkillToolProgress
  | REPLToolProgress
  | TaskOutputProgress
  | WebSearchProgress
```

#### 2.6.2 ToolProgress 和 ToolCallProgress
```typescript
export type ToolProgress<P extends ToolProgressData> = {
  toolUseID: string
  data: P
}

export type ToolCallProgress<P extends ToolProgressData = ToolProgressData> = (
  progress: ToolProgress<P>,
) => void
```

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 ToolResult
```typescript
export type ToolResult<T> = {
  data: T                                    // 工具输出数据
  newMessages?: (UserMessage | AssistantMessage | AttachmentMessage | SystemMessage)[]
  contextModifier?: (context: ToolUseContext) => ToolUseContext  // 上下文修改器
  mcpMeta?: {                                // MCP 协议元数据
    _meta?: Record<string, unknown>
    structuredContent?: Record<string, unknown>
  }
}
```

#### 3.1.2 ValidationResult
```typescript
export type ValidationResult =
  | { result: true }
  | { result: false; message: string; errorCode: number }
```

#### 3.1.3 ToolInputJSONSchema
```typescript
export type ToolInputJSONSchema = {
  [x: string]: unknown
  type: 'object'
  properties?: { [x: string]: unknown }
}
```

### 3.2 工具特性标志

#### 3.2.1 延迟加载 (Deferred Loading)
```typescript
readonly shouldDefer?: boolean       // 需要 ToolSearch 后才能使用
readonly alwaysLoad?: boolean        // 始终加载，不延迟
```

#### 3.2.2 MCP 工具信息
```typescript
readonly isMcp?: boolean
readonly isLsp?: boolean
mcpInfo?: { serverName: string; toolName: string }
```

#### 3.2.3 严格模式
```typescript
readonly strict?: boolean  // 启用严格的工具指令遵循
```

### 3.3 类型级联系统

#### 3.3.1 ToolDef 和 BuiltTool
```typescript
// 工具定义（可省略默认值）
export type ToolDef<Input, Output, P> = 
  Omit<Tool<Input, Output, P>, DefaultableToolKeys> &
  Partial<Pick<Tool<Input, Output, P>, DefaultableToolKeys>>

// 构建后的工具（包含所有默认值）
type BuiltTool<D> = Omit<D, DefaultableToolKeys> & {
  [K in DefaultableToolKeys]-?: K extends keyof D
    ? undefined extends D[K]
      ? ToolDefaults[K]
      : D[K]
    : ToolDefaults[K]
}
```

使用 TypeScript 的条件类型和映射类型在类型级别实现默认值填充。

### 3.4 中断行为

```typescript
interruptBehavior?(): 'cancel' | 'block'
```

- `cancel`: 用户提交新消息时停止工具并丢弃结果
- `block`: 继续运行，新消息等待

---

## 4. 关键代码路径与文件引用

### 4.1 核心依赖

| 文件 | 用途 |
|------|------|
| `src/types/message.ts` | 消息类型定义 |
| `src/types/permissions.ts` | 权限类型定义 |
| `src/state/AppState.ts` | 应用状态类型 |
| `src/services/mcp/types.ts` | MCP 类型定义 |
| `src/utils/fileStateCache.ts` | 文件状态缓存 |

### 4.2 引用本模块的文件

本模块是代码库中引用最广泛的类型文件之一，被 100+ 文件引用：

| 类别 | 示例文件 |
|------|----------|
| 工具实现 | `src/tools/BashTool/BashTool.tsx` |
| 工具实现 | `src/tools/FileEditTool/FileEditTool.ts` |
| 工具实现 | `src/tools/AgentTool/AgentTool.tsx` |
| 查询引擎 | `src/query.ts` |
| 查询引擎 | `src/QueryEngine.ts` |
| 权限系统 | `src/utils/permissions/permissions.ts` |
| 权限系统 | `src/hooks/useCanUseTool.tsx` |
| UI 组件 | `src/components/messages/AssistantToolUseMessage.tsx` |
| CLI | `src/cli/print.ts` |
| 状态管理 | `src/state/AppStateStore.ts` |

### 4.3 关键代码路径

#### 4.3.1 工具构建路径
```
buildTool(def)
  ├── 合并 TOOL_DEFAULTS
  ├── 设置 userFacingName 默认值为 name
  └── 返回完整 Tool 对象
```

#### 4.3.2 工具查找路径
```
findToolByName(tools, name)
  └── tools.find(t => toolMatchesName(t, name))
        └── tool.name === name || tool.aliases?.includes(name)
```

#### 4.3.3 工具执行路径（外部）
```
Tool.call(args, context, canUseTool, parentMessage, onProgress)
  ├── validateInput (可选)
  ├── checkPermissions
  ├── 执行工具逻辑
  └── 返回 ToolResult
```

---

## 5. 依赖与外部交互

### 5.1 直接依赖模块

```typescript
// Anthropic SDK
import type { ToolResultBlockParam, ToolUseBlockParam } from '@anthropic-ai/sdk/resources/index.mjs'

// MCP SDK
import type { ElicitRequestURLParams, ElicitResult } from '@modelcontextprotocol/sdk/types.js'

// Zod
import type { z } from 'zod/v4'

// 内部类型
import type { Message, AssistantMessage, UserMessage, ProgressMessage, SystemMessage } from './types/message.js'
import type { PermissionMode, PermissionResult, ToolPermissionRulesBySource } from './types/permissions.js'
import type { MCPServerConnection, ServerResource } from './services/mcp/types.js'
import type { AppState } from './state/AppState.js'
import type { FileStateCache } from './utils/fileStateCache.js'
```

### 5.2 外部服务交互

本模块为纯类型定义模块，不直接与外部服务交互。

### 5.3 框架依赖

- **React**: UI 渲染方法返回 `React.ReactNode`
- **Zod**: 输入/输出 schema 验证
- **Anthropic SDK**: 工具结果块参数类型

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 类型复杂性
- **问题**: Tool 接口包含 30+ 个方法和属性，实现复杂
- **影响**: 新工具开发者需要理解大量概念
- **缓解**: `buildTool` 提供默认值，`ToolDef` 简化定义

#### 6.1.2 循环依赖风险
- **问题**: Tool.ts 导入大量其他模块，可能被循环依赖
- **缓解**: 使用类型导入 (`import type`)，运行时无依赖

#### 6.1.3 Any 类型使用
```typescript
// eslint-disable-next-line @typescript-eslint/no-explicit-any
type AnyToolDef = ToolDef<any, any, any>
```
- **问题**: `buildTool` 使用 `any` 约束
- **缓解**: 注释说明类型语义已通过类型检查验证

### 6.2 边界情况

#### 6.2.1 工具别名冲突
- 两个工具可能定义相同的别名
- `findToolByName` 返回第一个匹配项

#### 6.2.2 输入 Schema 兼容性
- `inputSchema` (Zod) 和 `inputJSONSchema` (JSON Schema) 可能不一致
- 当前无运行时验证确保一致性

#### 6.2.3 MCP 工具名称规范化
- MCP 工具名称可能包含特殊字符
- `mcpInfo` 保留原始名称用于调试

### 6.3 改进建议

#### 6.3.1 类型安全增强
1. **Branded Types**: 为工具名称使用 branded types
   ```typescript
   type ToolName = string & { __brand: 'ToolName' }
   ```

2. **严格输入验证**: 运行时验证 `inputSchema` 和 `inputJSONSchema` 一致性

3. **条件类型优化**: 使用更精确的条件类型替代 `any`

#### 6.3.2 功能增强
1. **工具版本控制**: 添加版本字段支持工具演进
2. **工具依赖声明**: 显式声明工具间的依赖关系
3. **工具性能指标**: 内置性能监控字段

#### 6.3.3 开发者体验
1. **工具模板**: 提供常用工具模式的模板
2. **类型推导测试**: 验证 `buildTool` 的类型推导正确性
3. **文档生成**: 从类型定义自动生成工具文档

### 6.4 技术债务

1. **TungstenTool 遗留**: 注释提到 `inputJSONSchema` 因 TungstenTool 而可选
2. **TODO 注释**: 多个 TODO 需要跟进
   - `userFacingName` 默认值的改进
   - `outputSchema` 的类型安全增强

---

## 7. 附录

### 7.1 文件统计
- **总行数**: 792 行
- **代码风格**: TypeScript，重度使用类型系统
- **模块系统**: ES Modules

### 7.2 类型导出矩阵

| 导出类型 | 用途 |
|----------|------|
| `Tool` | 完整工具接口 |
| `Tools` | 工具集合类型 |
| `ToolDef` | 工具定义（可省略默认值） |
| `ToolUseContext` | 工具执行上下文 |
| `ToolPermissionContext` | 权限上下文 |
| `ToolResult` | 工具结果 |
| `ToolProgressData` | 进度数据联合类型 |
| `ToolCallProgress` | 进度回调类型 |
| `ValidationResult` | 验证结果 |
| `QueryChainTracking` | 查询链跟踪 |

### 7.3 工具实现统计

代码库中实现了 60+ 个工具，包括：

| 类别 | 工具示例 |
|------|----------|
| 文件操作 | Read, Edit, Write, Glob, Grep |
| Shell 执行 | Bash, PowerShell |
| Agent 管理 | Agent, SendMessage, TaskCreate, TaskStop |
| MCP | MCPTool, ReadMcpResource, ListMcpResources |
| 系统 | Config, TodoWrite, Brief |
| 网络 | WebSearch, WebFetch |
| 开发 | LSPTool, NotebookEdit, REPLTool |
