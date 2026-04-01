# QueryEngine.ts 深度研究文档

## 1. 场景与职责

### 1.1 定位
`QueryEngine.ts` 是 Claude Code CLI 的核心查询引擎模块，负责管理对话生命周期和会话状态。它是从 `ask()` 函数中提取的核心逻辑，封装为独立的类，同时支持 Headless/SDK 路径和未来的 REPL 集成。

### 1.2 核心职责
- **对话生命周期管理**: 每个 `QueryEngine` 实例管理一个完整的对话会话
- **消息提交与处理**: 通过 `submitMessage()` 方法处理用户输入，启动新的对话轮次
- **状态持久化**: 管理消息历史、文件缓存、用量统计等跨轮次状态
- **SDK 集成**: 为 SDK 提供异步生成器接口，输出标准化的 `SDKMessage`
- **预算与限制控制**: 监控轮次限制、预算限制、结构化输出重试限制

### 1.3 使用场景
- **Headless 模式**: 非交互式脚本执行，如 `claude -p "prompt"`
- **SDK 集成**: 被 Claude Code SDK 调用，提供程序化接口
- **Cowork 模式**: 与 Claude Code Desktop 集成时的后端处理

---

## 2. 功能点目的

### 2.1 QueryEngine 类

#### 2.1.1 设计目标
- 将 `ask()` 的核心逻辑提取为可复用的类
- 支持每个对话一个引擎实例，每轮调用共享状态
- 解耦 REPL 交互逻辑与核心查询逻辑

#### 2.1.2 状态管理
```typescript
private mutableMessages: Message[]           // 可变消息历史
private abortController: AbortController     // 中止控制
private permissionDenials: SDKPermissionDenial[]  // 权限拒绝记录
private totalUsage: NonNullableUsage         // 累计用量
private readFileState: FileStateCache        // 文件读取状态缓存
private discoveredSkillNames: Set<string>    // 本轮发现的技能
private loadedNestedMemoryPaths: Set<string> // 已加载的嵌套内存路径
```

### 2.2 submitMessage 方法

#### 2.2.1 核心流程
1. **初始化阶段**: 清理技能发现集合、设置工作目录、记录开始时间
2. **权限包装**: 包装 `canUseTool` 以跟踪权限拒绝
3. **系统提示构建**: 获取并组装系统提示（支持自定义提示、内存机制提示）
4. **用户输入处理**: 调用 `processUserInput` 处理斜杠命令和附件
5. **消息持久化**: 将用户消息写入会话记录（支持异步/同步模式）
6. **查询执行**: 调用 `query()` 函数与 Claude API 交互
7. **消息处理循环**: 处理 API 返回的各种消息类型
8. **结果生成**: 根据执行结果生成成功或错误结果

#### 2.2.2 特殊处理
- **Orphaned Permission**: 处理遗留权限请求（引擎生命周期内仅处理一次）
- **Snip 边界**: 支持历史裁剪功能（通过 `snipReplay` 回调）
- **结构化输出**: 监控结构化输出重试次数，防止无限循环

### 2.3 ask 函数

#### 2.3.1 定位
`ask()` 是 `QueryEngine` 的便捷包装器，用于一次性查询场景。

#### 2.3.2 特性
- 创建临时的 `QueryEngine` 实例
- 自动处理文件状态缓存的克隆和回写
- 支持 `HISTORY_SNIP` 特性（条件编译）

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 QueryEngineConfig
```typescript
export type QueryEngineConfig = {
  cwd: string
  tools: Tools
  commands: Command[]
  mcpClients: MCPServerConnection[]
  agents: AgentDefinition[]
  canUseTool: CanUseToolFn
  getAppState: () => AppState
  setAppState: (f: (prev: AppState) => AppState) => void
  initialMessages?: Message[]
  readFileCache: FileStateCache
  customSystemPrompt?: string
  appendSystemPrompt?: string
  userSpecifiedModel?: string
  fallbackModel?: string
  thinkingConfig?: ThinkingConfig
  maxTurns?: number
  maxBudgetUsd?: number
  taskBudget?: { total: number }
  jsonSchema?: Record<string, unknown>
  verbose?: boolean
  replayUserMessages?: boolean
  handleElicitation?: ToolUseContext['handleElicitation']
  includePartialMessages?: boolean
  setSDKStatus?: (status: SDKStatus) => void
  abortController?: AbortController
  orphanedPermission?: OrphanedPermission
  snipReplay?: (yieldedSystemMsg: Message, store: Message[]) => 
    { messages: Message[]; executed: boolean } | undefined
}
```

#### 3.1.2 消息类型处理
引擎处理多种消息类型：
- `assistant`: 助手消息，捕获 stop_reason
- `user`: 用户消息，增加轮次计数
- `progress`: 进度消息，内联记录
- `attachment`: 附件消息，支持结构化输出提取
- `stream_event`: 流事件，处理 message_start/delta/stop
- `system`: 系统消息，处理 compact_boundary、api_error 等子类型
- `tool_use_summary`: 工具使用摘要
- `tombstone`: 墓碑消息（控制信号，跳过处理）

### 3.2 关键流程

#### 3.2.1 系统提示构建流程
```
fetchSystemPromptParts()
  ├── 默认系统提示
  ├── 用户上下文 (baseUserContext)
  └── 系统上下文 (systemContext)
      ↓
组装用户上下文（合并 coordinator 上下文）
      ↓
条件加载内存机制提示 (loadMemoryPrompt)
      ↓
asSystemPrompt() 组装最终提示
```

#### 3.2.2 消息处理循环
```typescript
for await (const message of query({...})) {
  // 1. 记录助手/用户/compact_boundary 消息
  // 2. 推送到 mutableMessages
  // 3. 持久化到会话记录
  // 4. 根据消息类型分发处理
  // 5. 检查预算和限制
}
```

#### 3.2.3 Compact Boundary 处理
当收到 `compact_boundary` 系统消息时：
1. 刷新 pre-compaction 消息到记录
2. 释放 pre-boundary 消息内存（GC）
3. 向 SDK 产出边界消息

### 3.3 协议与交互

#### 3.3.1 SDK 消息协议
引擎产出多种 `SDKMessage` 子类型：
- `SDKUserMessageReplay`: 用户消息重放
- `SDKCompactBoundaryMessage`: 压缩边界
- 各种 `result` 子类型：success、error_max_turns、error_max_budget_usd、error_max_structured_output_retries、error_during_execution

#### 3.3.2 流事件处理
- `message_start`: 重置当前消息用量
- `message_delta`: 更新用量，捕获 stop_reason
- `message_stop`: 累加到总用量

### 3.4 条件编译特性

使用 Bun 的 `feature()` 进行死代码消除：
- `COORDINATOR_MODE`: 协调器模式用户上下文
- `HISTORY_SNIP`: 历史裁剪功能

---

## 4. 关键代码路径与文件引用

### 4.1 核心依赖

| 文件 | 用途 |
|------|------|
| `src/query.ts` | 核心查询逻辑，与 Claude API 交互 |
| `src/Tool.ts` | 工具类型定义和工具查找函数 |
| `src/utils/processUserInput/processUserInput.ts` | 用户输入处理（斜杠命令、附件） |
| `src/utils/queryContext.ts` | 系统提示构建 |
| `src/utils/messages.ts` | 消息工具函数 |
| `src/utils/sessionStorage.ts` | 会话记录持久化 |
| `src/services/api/claude.ts` | API 调用和用量统计 |
| `src/utils/fileStateCache.ts` | 文件状态缓存 |

### 4.2 关键代码路径

#### 4.2.1 初始化路径
```
QueryEngine.constructor()
  └── 初始化状态（messages, abortController, permissionDenials, usage, readFileState）
```

#### 4.2.2 消息提交路径
```
submitMessage()
  ├── 初始化（清理技能集合、设置 cwd）
  ├── 包装 canUseTool（权限拒绝跟踪）
  ├── fetchSystemPromptParts() 获取系统提示
  ├── processUserInput() 处理用户输入
  ├── 消息持久化（recordTranscript）
  ├── query() 执行查询
  └── 消息处理循环（yield 各种 SDKMessage）
```

#### 4.2.3 结果生成路径
```
// 成功路径
yield result (subtype: 'success')
  ├── 提取文本结果
  ├── 计算耗时和用量
  └── 包含结构化输出（如有）

// 错误路径
yield result (subtype: 'error_during_execution')
  ├── 诊断信息（result_type, last_content_type, stop_reason）
  └── 本轮错误日志
```

### 4.3 调用关系

#### 4.3.1 被调用方
- `src/cli/print.ts`: Headless 打印模式
- `src/cli/structuredIO.ts`: 结构化 I/O 模式

#### 4.3.2 调用方
- `ask()`: 便捷包装函数
- 外部 SDK 调用者

---

## 5. 依赖与外部交互

### 5.1 直接依赖模块

```typescript
// 核心依赖
import { query } from './query.js'
import { type Tools, type ToolUseContext, toolMatchesName } from './Tool.js'
import { processUserInput } from './utils/processUserInput/processUserInput.js'
import { fetchSystemPromptParts } from './utils/queryContext.js'
import { recordTranscript, flushSessionStorage } from './utils/sessionStorage.js'

// 用量和成本
import { accumulateUsage, updateUsage } from 'src/services/api/claude.js'
import { getModelUsage, getTotalAPIDuration, getTotalCost } from './cost-tracker.js'

// 状态和配置
import { getSessionId, isSessionPersistenceDisabled } from 'src/bootstrap/state.js'
import { getGlobalConfig } from './utils/config.js'
import { getCwd, setCwd } from './utils/cwd.js'
```

### 5.2 外部服务交互

| 服务 | 交互方式 | 用途 |
|------|----------|------|
| Claude API | `query()` 函数 | 发送消息流，接收响应 |
| 会话存储 | `recordTranscript()`, `flushSessionStorage()` | 持久化对话历史 |
| MCP 服务器 | `mcpClients` 配置 | 工具和资源提供 |
| 技能系统 | `getSlashCommandToolSkills()` | 加载技能 |
| 插件系统 | `loadAllPluginsCacheOnly()` | 加载插件缓存 |

### 5.3 环境变量依赖

| 变量 | 用途 |
|------|------|
| `CLAUDE_CODE_EAGER_FLUSH` | 急切刷新会话存储 |
| `CLAUDE_CODE_IS_COWORK` | Cowork 模式检测 |
| `MAX_STRUCTURED_OUTPUT_RETRIES` | 结构化输出最大重试次数 |
| `CLAUDE_COWORK_MEMORY_PATH_OVERRIDE` | 内存路径覆盖 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 内存管理风险
- **问题**: `mutableMessages` 数组在长时间会话中可能无限增长
- **缓解**: Compact Boundary 机制会裁剪历史，但依赖外部触发
- **代码位置**: `submitMessage()` 中的 `this.mutableMessages.push()`

#### 6.1.2 异步持久化风险
- **问题**: 助手消息的 `recordTranscript` 是 fire-and-forget，可能在进程被杀时丢失数据
- **缓解**: 结果生成前强制刷新（`flushSessionStorage`）
- **代码位置**: 行 727-731

#### 6.1.3 权限拒绝累积
- **问题**: `permissionDenials` 数组在引擎生命周期内累积，可能占用大量内存
- **缓解**: 通常拒绝数量较少，实际风险低

### 6.2 边界情况

#### 6.2.1 空消息处理
- 用户输入处理后可能产生空消息（纯斜杠命令）
- `shouldQuery` 标志控制是否调用 API

#### 6.2.2 中止处理
- `interrupt()` 方法中止 `abortController`
- 依赖下层 `query()` 和工具的正确中止处理

#### 6.2.3 模型切换
- 支持通过斜杠命令在轮次间切换模型
- `mainLoopModel` 在 `processUserInput` 后可能更新

### 6.3 改进建议

#### 6.3.1 性能优化
1. **消息压缩**: 考虑在内存中保持压缩的消息历史
2. **懒加载**: 大附件的懒加载和流式处理
3. **缓存优化**: 文件状态缓存的 LRU 策略调优

#### 6.3.2 可维护性改进
1. **拆分方法**: `submitMessage` 超过 900 行，可按阶段拆分为私有方法
2. **类型安全**: 减少 `any` 使用，特别是消息处理部分
3. **测试覆盖**: 增加单元测试，特别是边界条件和错误路径

#### 6.3.3 功能增强
1. **更细粒度的进度报告**: 当前进度消息较为简单
2. **更好的错误恢复**: API 错误后的自动重试策略
3. **会话恢复优化**: 更快的会话恢复机制

### 6.4 技术债务

1. **类型断言**: 多处使用 `as` 类型断言（如 `PermissionMode` 转换）
2. **条件导入**: `feature()` 条件导入增加了代码复杂度
3. **注释中的行号**: 部分注释引用了可能已过时的行号

---

## 7. 附录

### 7.1 文件统计
- **总行数**: 1295 行
- **代码风格**: TypeScript，使用严格类型检查
- **模块系统**: ES Modules

### 7.2 相关测试
- 无直接单元测试文件（需搜索测试引用）
- 集成测试通过 `ask()` 函数进行

### 7.3 变更历史参考
- 提取自 `ask()` 函数（PR 参考: #22546）
- Snip 边界处理（HISTORY_SNIP 特性）
- Orphaned permission 处理
