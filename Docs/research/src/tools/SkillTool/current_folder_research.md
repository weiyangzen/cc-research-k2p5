# SkillTool 深度研究文档

## 1. 场景与职责

### 1.1 核心定位

**SkillTool** 是 Claude Code CLI 中负责**技能（Skill）调用**的核心工具。它充当了模型与各种可复用技能（Prompt-based Commands）之间的桥梁，允许 Claude 在对话过程中动态调用预定义的技能来扩展能力。

### 1.2 使用场景

| 场景 | 描述 |
|------|------|
| **模型主动调用** | 当用户请求与某个技能匹配时，Claude 使用 SkillTool 调用相应技能 |
| **斜杠命令执行** | 用户输入 `/skill-name` 时，系统通过 SkillTool 处理 |
| **嵌套技能调用** | 在 forked 子代理中，技能可以嵌套调用其他技能 |
| **远程技能加载** | 支持从远程（AKI/GCS）加载实验性技能（ant-only） |

### 1.3 关键职责

1. **技能发现与验证**：验证技能名称有效性，检查技能是否存在且可被模型调用
2. **权限控制**：根据用户配置的权限规则决定是否允许执行技能
3. **执行模式选择**：支持两种执行模式
   - **Inline（内联）**：将技能内容展开到当前对话上下文
   - **Fork（分叉）**：在独立的子代理中执行技能，隔离上下文
4. **进度报告**：在 forked 模式下向 UI 报告执行进度
5. **遥测与追踪**：记录技能调用事件，支持技能使用统计

---

## 2. 功能点目的

### 2.1 技能调用入口

```typescript
// src/tools/SkillTool/SkillTool.ts
export const SkillTool: Tool<InputSchema, Output, Progress> = buildTool({
  name: SKILL_TOOL_NAME,  // 'Skill'
  // ...
})
```

**输入参数**：
- `skill`: 技能名称（如 `"commit"`, `"review-pr"`）
- `args`: 可选参数（如 `"-m 'Fix bug'"`）

**输出结果**：
- Inline 模式：返回 `{ success, commandName, allowedTools?, model?, status: 'inline' }`
- Forked 模式：返回 `{ success, commandName, status: 'forked', agentId, result }`

### 2.2 执行模式对比

| 特性 | Inline 模式 | Forked 模式 |
|------|-------------|-------------|
| **执行上下文** | 当前对话 | 独立子代理 |
| **Token 预算** | 共享主对话 | 独立预算 |
| **工具权限** | 继承 + 扩展 | 完全独立 |
| **进度显示** | 无 | 实时进度消息 |
| **适用场景** | 简单提示注入 | 复杂任务、需要隔离 |
| **实现函数** | `call()` 内联处理 | `executeForkedSkill()` |

### 2.3 权限控制机制

SkillTool 实现了多层次的权限检查：

1. **Deny 规则优先**：检查 `alwaysDenyRules`，匹配则拒绝
2. **远程技能白名单**：ant-only 的远程规范技能自动允许
3. **Allow 规则**：检查 `alwaysAllowRules`，匹配则允许
4. **安全属性自动允许**：仅使用安全属性的技能自动通过
5. **用户确认**：默认情况下询问用户

### 2.4 技能内容保留

通过 `addInvokedSkill()` 在全局状态中跟踪已调用技能，确保：
- 技能内容在对话压缩后仍然保留
- 支持跨代理（agent）的技能追踪
- 清理时按 agentId 精确清除

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 技能调用主流程

```
┌─────────────────────────────────────────────────────────────────┐
│  SkillTool.call(skill, args, context, canUseTool, parentMessage) │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│  1. 标准化技能名称（去除前导斜杠）                                  │
│  2. 检查远程规范技能（EXPERIMENTAL_SKILL_SEARCH）                  │
└─────────────────────────────────────────────────────────────────┘
                              │
              ┌───────────────┴───────────────┐
              ▼                               ▼
┌─────────────────────────┐      ┌─────────────────────────┐
│  远程技能 (ant-only)      │      │  本地技能               │
│  executeRemoteSkill()   │      │  获取 Command 对象       │
└─────────────────────────┘      └─────────────────────────┘
                                              │
                              ┌───────────────┴───────────────┐
                              ▼                               ▼
                    ┌─────────────────┐            ┌─────────────────┐
                    │  context: fork   │            │  context: inline│
                    │  (默认)          │            │  (显式指定)     │
                    └─────────────────┘            └─────────────────┘
                              │                               │
                              ▼                               ▼
                    ┌─────────────────┐            ┌─────────────────┐
                    │executeForkedSkill│            │ 内联展开        │
                    │  创建子代理      │            │ processPrompt   │
                    │  runAgent()     │            │ 返回 newMessages│
                    └─────────────────┘            └─────────────────┘
```

#### 3.1.2 Forked 执行详细流程

```typescript
// src/tools/SkillTool/SkillTool.ts:122-289
async function executeForkedSkill(
  command: Command & { type: 'prompt' },
  commandName: string,
  args: string | undefined,
  context: ToolUseContext,
  canUseTool: CanUseToolFn,
  parentMessage: AssistantMessage,
  onProgress?: ToolCallProgress<Progress>,
): Promise<ToolResult<Output>>
```

执行步骤：
1. **创建 Agent ID**：`createAgentId()`
2. **遥测记录**：`logEvent('tengu_skill_tool_invocation', {...})`
3. **准备上下文**：`prepareForkedCommandContext()`
   - 替换 `$ARGUMENTS`
   - 解析允许的工具列表
   - 创建修改后的 `getAppState`
   - 确定使用的 Agent 类型
4. **运行子代理**：`runAgent({...})`
   - 异步迭代消息流
   - 报告进度（tool_use/tool_result）
5. **提取结果**：`extractResultText()`
6. **清理**：`clearInvokedSkillsForAgent(agentId)`

### 3.2 数据结构

#### 3.2.1 输入/输出 Schema

```typescript
// 输入
const inputSchema = z.object({
  skill: z.string().describe('The skill name'),
  args: z.string().optional().describe('Optional arguments'),
})

// 输出（联合类型）
const inlineOutputSchema = z.object({
  success: z.boolean(),
  commandName: z.string(),
  allowedTools: z.array(z.string()).optional(),
  model: z.string().optional(),
  status: z.literal('inline').optional(),
})

const forkedOutputSchema = z.object({
  success: z.boolean(),
  commandName: z.string(),
  status: z.literal('forked'),
  agentId: z.string(),
  result: z.string(),
})
```

#### 3.2.2 进度类型

```typescript
// src/tools/SkillTool/SkillTool.ts:97-99
export type { SkillToolProgress as Progress } from '../../types/tools.js'
import type { SkillToolProgress as Progress } from '../../types/tools.js'

// 实际定义在 types/tools.js（构建时生成）
// 包含 skill_progress 类型的消息
```

#### 3.2.3 安全属性白名单

```typescript
// src/tools/SkillTool/SkillTool.ts:875-908
const SAFE_SKILL_PROPERTIES = new Set([
  'type', 'progressMessage', 'contentLength', 'argNames', 'model', 'effort',
  'source', 'pluginInfo', 'disableNonInteractive', 'skillRoot', 'context',
  'agent', 'getPromptForCommand', 'frontmatterKeys',
  'name', 'description', 'hasUserSpecifiedDescription', 'isEnabled', 
  'isHidden', 'aliases', 'isMcp', 'argumentHint', 'whenToUse', 'paths',
  'version', 'disableModelInvocation', 'userInvocable', 'loadedFrom',
  'immediate', 'userFacingName',
])
```

### 3.3 关键协议与命令

#### 3.3.1 技能发现协议

```typescript
// src/tools/SkillTool/SkillTool.ts:81-94
async function getAllCommands(context: ToolUseContext): Promise<Command[]> {
  // 包含 MCP 技能（loadedFrom === 'mcp'）
  const mcpSkills = context
    .getAppState()
    .mcp.commands.filter(
      cmd => cmd.type === 'prompt' && cmd.loadedFrom === 'mcp',
    )
  const localCommands = await getCommands(getProjectRoot())
  return uniqBy([...localCommands, ...mcpSkills], 'name')
}
```

#### 3.3.2 远程技能加载（ant-only）

```typescript
// src/tools/SkillTool/SkillTool.ts:969-1108
async function executeRemoteSkill(
  slug: string,
  commandName: string,
  parentMessage: AssistantMessage,
  context: ToolUseContext,
): Promise<ToolResult<Output>>
```

流程：
1. 从会话状态获取远程技能元数据
2. 加载远程技能（带本地缓存）
3. 解析 YAML frontmatter
4. 替换变量：`${CLAUDE_SKILL_DIR}`, `${CLAUDE_SESSION_ID}`
5. 注册到 `invokedSkills` 以支持压缩保留
6. 包装为 user message 注入对话

#### 3.3.3 权限检查规则匹配

```typescript
// src/tools/SkillTool/SkillTool.ts:451-467
const ruleMatches = (ruleContent: string): boolean => {
  const normalizedRule = ruleContent.startsWith('/')
    ? ruleContent.substring(1)
    : ruleContent
  
  // 精确匹配
  if (normalizedRule === commandName) return true
  
  // 前缀匹配（如 "review:*" 匹配 "review-pr 123"）
  if (normalizedRule.endsWith(':*')) {
    const prefix = normalizedRule.slice(0, -2)
    return commandName.startsWith(prefix)
  }
  return false
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件

| 文件路径 | 职责 |
|---------|------|
| `src/tools/SkillTool/SkillTool.ts` | 主实现，包含 `executeForkedSkill`, `executeRemoteSkill`, `skillHasOnlySafeProperties` |
| `src/tools/SkillTool/UI.tsx` | React 组件，渲染工具使用消息、进度、结果 |
| `src/tools/SkillTool/prompt.ts` | 工具提示（prompt）生成，技能列表预算管理 |
| `src/tools/SkillTool/constants.ts` | 工具名称常量 `SKILL_TOOL_NAME = 'Skill'` |

### 4.2 依赖文件

| 文件路径 | 依赖用途 |
|---------|---------|
| `src/Tool.ts` | `Tool` 接口定义，`ToolUseContext`, `ToolResult`, `ValidationResult` 类型 |
| `src/commands.ts` | `getCommands()`, `findCommand()`, `PromptCommand` 类型，技能注册 |
| `src/utils/forkedAgent.ts` | `prepareForkedCommandContext()`, `runForkedAgent()`, `CacheSafeParams` |
| `src/tools/AgentTool/runAgent.ts` | `runAgent()` 用于 forked 模式执行 |
| `src/bootstrap/state.ts` | `addInvokedSkill()`, `clearInvokedSkillsForAgent()`, `getSessionId()` |
| `src/utils/processUserInput/processSlashCommand.tsx` | `processPromptSlashCommand()` 用于内联技能处理 |
| `src/types/command.ts` | `PromptCommand`, `Command` 类型定义 |

### 4.3 调用关系图

```
src/tools/SkillTool/SkillTool.ts
    │
    ├──► src/tools/SkillTool/UI.tsx (渲染)
    │
    ├──► src/tools/SkillTool/prompt.ts (提示生成)
    │
    ├──► src/Tool.ts (基础类型)
    │
    ├──► src/commands.ts (技能发现)
    │
    ├──► src/utils/forkedAgent.ts (forked 执行上下文)
    │       └──► src/tools/AgentTool/runAgent.ts (子代理运行)
    │
    ├──► src/bootstrap/state.ts (技能状态管理)
    │
    └──► src/utils/processUserInput/processSlashCommand.tsx (内联处理)
```

### 4.4 关键函数调用链

#### 4.4.1 Inline 模式调用链

```
SkillTool.call()
    └──► processPromptSlashCommand() [processSlashCommand.tsx:635-643]
            └──► getMessagesForPromptSlashCommand()
                    └──► addInvokedSkill() [bootstrap/state.ts:1510]
```

#### 4.4.2 Forked 模式调用链

```
SkillTool.call()
    └──► executeForkedSkill() [SkillTool.ts:122]
            ├──► prepareForkedCommandContext() [forkedAgent.ts:191]
            │       ├──► command.getPromptForCommand()
            │       └──► createGetAppStateWithAllowedTools()
            ├──► runAgent() [runAgent.ts]
            │       └──► query() [query.ts]
            ├──► extractResultText() [forkedAgent.ts:237]
            └──► clearInvokedSkillsForAgent() [bootstrap/state.ts:1557]
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖 | 用途 |
|------|------|
| `@anthropic-ai/sdk` | `ToolResultBlockParam` 类型 |
| `zod/v4` | Schema 验证 |
| `lodash-es/uniqBy` | 命令去重 |
| `bun:bundle` | `feature()` 功能标志检查 |

### 5.2 内部模块交互

#### 5.2.1 与 AgentTool 的交互

- **调用**：`executeForkedSkill()` 使用 `runAgent()` 运行子代理
- **区别**：AgentTool 用于通用子代理创建，SkillTool 专门用于技能执行
- **共享**：两者都使用 `forkedAgent.ts` 中的上下文准备逻辑

#### 5.2.2 与权限系统的交互

```typescript
// src/tools/SkillTool/SkillTool.ts:432-578
async checkPermissions({ skill, args }, context): Promise<PermissionDecision> {
  // 1. 获取权限上下文
  const permissionContext = appState.toolPermissionContext
  
  // 2. 检查 deny 规则
  const denyRules = getRuleByContentsForTool(permissionContext, SkillTool as Tool, 'deny')
  
  // 3. 检查 allow 规则
  const allowRules = getRuleByContentsForTool(permissionContext, SkillTool as Tool, 'allow')
  
  // 4. 安全属性检查
  if (skillHasOnlySafeProperties(commandObj)) { ... }
  
  // 5. 返回决策（allow/deny/ask）
}
```

#### 5.2.3 与 MCP 的交互

```typescript
// src/tools/SkillTool/SkillTool.ts:86-90
const mcpSkills = context
  .getAppState()
  .mcp.commands.filter(
    cmd => cmd.type === 'prompt' && cmd.loadedFrom === 'mcp',
  )
```

MCP 提供的技能被纳入 SkillTool 的发现范围，但仅包含 `loadedFrom === 'mcp'` 的 prompt 类型命令。

### 5.3 遥测事件

| 事件名 | 触发时机 | 关键字段 |
|--------|---------|---------|
| `tengu_skill_tool_invocation` | 技能调用时 | `command_name`, `execution_context` (inline/fork/remote), `invocation_trigger`, `query_depth` |
| `tengu_skill_tool_slash_prefix` | 技能名带前导斜杠时 | - |
| `tengu_skill_descriptions_truncated` | 技能描述被截断时（ant-only） | `skill_count`, `budget`, `truncation_mode` |
| `tengu_fork_agent_query` | forked 代理完成时 | `forkLabel`, `durationMs`, `cacheHitRate` |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 安全风险

| 风险 | 描述 | 缓解措施 |
|------|------|---------|
| **任意代码执行** | 技能可能包含 shell 命令（通过 `!command` 语法） | 权限系统控制，用户确认 |
| **权限提升** | `allowedTools` 可能授予危险工具权限 | 安全属性白名单检查 |
| **远程技能加载** | ant-only 功能，加载外部内容 | 仅限于 `_canonical_` 前缀技能，需先发现 |

#### 6.1.2 性能风险

| 风险 | 描述 | 缓解措施 |
|------|------|---------|
| **Token 爆炸** | 大型技能内容可能占用大量上下文 | 技能列表预算管理（1% 上下文窗口） |
| **Fork 开销** | 每个 forked 技能创建独立代理 | 用户显式选择 fork 模式 |
| **内存泄漏** | `invokedSkills` 无限增长 | 按 agentId 清理，压缩时清理 |

### 6.2 边界情况

#### 6.2.1 输入处理边界

```typescript
// 前导斜杠兼容性处理
const hasLeadingSlash = trimmed.startsWith('/')
if (hasLeadingSlash) {
  logEvent('tengu_skill_tool_slash_prefix', {})
}
const normalizedCommandName = hasLeadingSlash
  ? trimmed.substring(1)
  : trimmed
```

#### 6.2.2 远程技能边界

- 需要 `EXPERIMENTAL_SKILL_SEARCH` 功能标志
- 仅限 `USER_TYPE === 'ant'`
- 技能必须先通过 `DiscoverSkills` 发现
- 使用 `_canonical_<slug>` 命名约定

#### 6.2.3 MCP 技能边界

- 仅包含 `type === 'prompt' && loadedFrom === 'mcp'` 的命令
- 纯 MCP prompts（非技能）被过滤掉

### 6.3 改进建议

#### 6.3.1 代码结构改进

1. **拆分远程技能逻辑**
   - 当前 `executeRemoteSkill` 与主逻辑耦合
   - 建议：提取到单独的 `remoteSkillExecutor.ts` 模块

2. **统一进度类型定义**
   - `SkillToolProgress` 类型定义在构建时生成的 `types/tools.js`
   - 建议：将类型定义移到源码中的 `src/types/tools.ts`

3. **减少条件导入**
   - 远程技能模块使用 `require()` 条件导入
   - 建议：使用更清晰的依赖注入模式

#### 6.3.2 功能改进

1. **技能缓存优化**
   - 当前：每次调用都重新处理技能内容
   - 建议：对静态技能添加内容哈希缓存

2. **权限规则预热**
   - 当前：每次调用都重新解析规则
   - 建议：权限规则变化时预编译匹配器

3. **Forked 模式监控**
   - 当前：仅基本遥测
   - 建议：添加更多性能指标（内存、token 使用趋势）

#### 6.3.3 可观测性改进

1. **技能调用链路追踪**
   - 当前：仅记录调用事件
   - 建议：添加 OpenTelemetry span 追踪完整调用链路

2. **技能内容分析**
   - 当前：仅记录名称和来源
   - 建议：记录技能内容大小、工具使用模式

### 6.4 测试建议

| 测试类型 | 覆盖点 |
|---------|--------|
| **单元测试** | `skillHasOnlySafeProperties`, `ruleMatches`, 输入验证 |
| **集成测试** | Inline 模式消息生成、Forked 模式代理创建 |
| **权限测试** | Allow/Deny 规则匹配、安全属性检查 |
| **边界测试** | 空参数、前导斜杠、未知技能、禁用技能 |

---

## 附录：关键代码片段

### A.1 技能安全属性检查

```typescript
// src/tools/SkillTool/SkillTool.ts:910-933
function skillHasOnlySafeProperties(command: Command): boolean {
  for (const key of Object.keys(command)) {
    if (SAFE_SKILL_PROPERTIES.has(key)) {
      continue
    }
    // 检查是否有非空值的不安全属性
    const value = (command as Record<string, unknown>)[key]
    if (value === undefined || value === null) continue
    if (Array.isArray(value) && value.length === 0) continue
    if (typeof value === 'object' && !Array.isArray(value) && Object.keys(value).length === 0) continue
    return false
  }
  return true
}
```

### A.2 上下文修改器（Context Modifier）

```typescript
// src/tools/SkillTool/SkillTool.ts:775-839
contextModifier(ctx) {
  let modifiedContext = ctx
  
  // 1. 更新允许的工具
  if (allowedTools.length > 0) {
    const previousGetAppState = modifiedContext.getAppState
    modifiedContext = {
      ...modifiedContext,
      getAppState() {
        const appState = previousGetAppState()
        return {
          ...appState,
          toolPermissionContext: {
            ...appState.toolPermissionContext,
            alwaysAllowRules: {
              ...appState.toolPermissionContext.alwaysAllowRules,
              command: [...new Set([...existing, ...allowedTools])],
            },
          },
        }
      },
    }
  }
  
  // 2. 覆盖模型
  if (model) {
    modifiedContext = {
      ...modifiedContext,
      options: {
        ...modifiedContext.options,
        mainLoopModel: resolveSkillModelOverride(model, ctx.options.mainLoopModel),
      },
    }
  }
  
  // 3. 覆盖 effort
  if (effort !== undefined) { ... }
  
  return modifiedContext
}
```

### A.3 远程技能 URL 方案提取

```typescript
// src/tools/SkillTool/SkillTool.ts:949-955
function extractUrlScheme(url: string): 'gs' | 'http' | 'https' | 's3' {
  if (url.startsWith('gs://')) return 'gs'
  if (url.startsWith('https://')) return 'https'
  if (url.startsWith('http://')) return 'http'
  if (url.startsWith('s3://')) return 's3'
  return 'gs'  // 默认 gs，因为 AKI 是唯一生产路径
}
```

---

*文档生成时间：2026-04-01*
*研究范围：src/tools/SkillTool/ 及其直接依赖*
