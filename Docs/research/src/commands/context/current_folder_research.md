# 研究报告: src/commands/context 目录

## 1. 场景与职责

### 1.1 功能定位
`src/commands/context` 目录实现了 Claude Code 的 `/context` 斜杠命令，用于**可视化展示当前会话的上下文使用情况**。该命令帮助用户理解：
- 当前会话占用了多少 Token
- 各类资源（系统提示词、工具定义、MCP 工具、自定义 Agent、记忆文件、Skills 等）的 Token 分布
- 上下文窗口的使用比例和剩余空间
- 上下文压缩策略（Context Collapse）的状态

### 1.2 使用场景
1. **交互式会话** (`context.tsx`): 在 TUI 环境中以彩色网格和表格形式展示上下文使用情况
2. **非交互式会话** (`context-noninteractive.ts`): 在 CI/CD、脚本或 SDK 集成中以 Markdown 表格形式输出

### 1.3 命令注册
在 `src/commands.ts` 中注册了两个命令变体：
- `context`: 交互式版本，类型为 `local-jsx`，使用 Ink 渲染 UI
- `contextNonInteractive`: 非交互式版本，类型为 `local`，输出纯文本 Markdown

两者通过 `getIsNonInteractiveSession()` 互斥启用，确保在正确环境下显示正确版本。

---

## 2. 功能点目的

### 2.1 核心功能

| 功能点 | 目的 | 实现文件 |
|--------|------|----------|
| **Token 计数可视化** | 以彩色网格展示各类资源的 Token 占用 | `ContextVisualization.tsx` |
| **API 视图对齐** | 确保显示的 Token 数与模型实际接收的一致 | `context.tsx`, `context-noninteractive.ts` |
| **微压缩处理** | 应用与 API 调用相同的微压缩逻辑 | `microcompactMessages()` |
| **上下文折叠支持** | 检测并显示 Context Collapse 策略状态 | `contextCollapse/operations.js` (动态导入) |
| **分类统计** | 按类别（系统提示词、工具、消息等）统计 Token | `analyzeContextUsage()` |
| **消息分解** | 详细分解工具调用、结果、附件的 Token 占用 | `analyzeContext.ts` |

### 2.2 非交互式版本的特殊功能

`context-noninteractive.ts` 提供了 `collectContextData()` 函数，该函数被：
- `/context` 命令的非交互式版本直接使用
- **SDK 的 `get_context_usage` 控制请求** 复用

这种设计确保了 CLI 和 SDK 之间的数据一致性。

---

## 3. 具体技术实现

### 3.1 关键流程

```
用户执行 /context
    │
    ▼
┌─────────────────┐
│  index.ts       │ ──► 根据会话类型选择命令版本
│  (命令分发)      │
└─────────────────┘
    │
    ├──────────────────┐
    ▼                  ▼
┌──────────────┐  ┌──────────────────┐
│ context.tsx  │  │ context-noninteractive.ts
│ (交互式)      │  │ (非交互式/SDK)    │
└──────────────┘  └──────────────────┘
    │                  │
    ▼                  ▼
┌─────────────────────────────────────┐
│ toApiView()                         │
│ - getMessagesAfterCompactBoundary() │
│ - projectView() (if CONTEXT_COLLAPSE)│
└─────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────┐
│ microcompactMessages()              │
│ - 应用微压缩逻辑                     │
│ - 时间触发压缩                       │
│ - 缓存微压缩 (Cached MC)             │
└─────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────┐
│ analyzeContextUsage()               │
│ - 系统提示词 Token 计数              │
│ - 工具定义 Token 计数                │
│ - MCP 工具 Token 计数                │
│ - 自定义 Agent Token 计数            │
│ - 记忆文件 Token 计数                │
│ - Skills Token 计数                  │
│ - 消息 Token 分解                    │
└─────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────┐
│ 渲染输出                             │
│ - 交互式: ContextVisualization      │
│ - 非交互式: Markdown 表格            │
└─────────────────────────────────────┘
```

### 3.2 关键数据结构

#### 3.2.1 ContextData (分析结果)
```typescript
// src/utils/analyzeContext.ts
export interface ContextData {
  readonly categories: ContextCategory[]      // 分类统计
  readonly totalTokens: number                // 总 Token 数
  readonly maxTokens: number                  // 最大上下文窗口
  readonly rawMaxTokens: number               // 原始最大 Token 数
  readonly percentage: number                 // 使用百分比
  readonly gridRows: GridSquare[][]          // 可视化网格
  readonly model: string                      // 当前模型
  readonly memoryFiles: MemoryFile[]          // 记忆文件列表
  readonly mcpTools: McpTool[]                // MCP 工具列表
  readonly deferredBuiltinTools?: DeferredBuiltinTool[]  // 延迟加载的内置工具
  readonly systemTools?: SystemToolDetail[]    // 系统工具详情 (ant-only)
  readonly systemPromptSections?: SystemPromptSectionDetail[]  // 系统提示词分段
  readonly agents: Agent[]                    // 自定义 Agent
  readonly slashCommands?: SlashCommandInfo   // 斜杠命令信息
  readonly skills?: SkillInfo                 // Skills 信息
  readonly autoCompactThreshold?: number       // 自动压缩阈值
  readonly isAutoCompactEnabled: boolean      // 是否启用自动压缩
  readonly messageBreakdown?: { ... }          // 消息分解
  readonly apiUsage: { ... } | null           // API 实际使用统计
}
```

#### 3.2.2 分类颜色映射
```typescript
// 各类别对应的颜色主题键
{
  'System prompt': 'promptBorder',
  'System tools': 'inactive',
  'MCP tools': 'cyan_FOR_SUBAGENTS_ONLY',
  'MCP tools (deferred)': 'inactive',  // 延迟加载，不计入实际使用
  'System tools (deferred)': 'inactive',
  'Custom agents': 'permission',
  'Memory files': 'claude',
  'Skills': 'warning',
  'Messages': 'purple_FOR_SUBAGENTS_ONLY',
  'Autocompact buffer': 'inactive',      // 保留缓冲区
  'Free space': 'promptBorder'           // 空闲空间
}
```

### 3.3 关键算法

#### 3.3.1 Token 计数策略

1. **系统提示词计数** (`countSystemTokens`):
   - 提取系统提示词各部分（通过 `SYSTEM_PROMPT_DYNAMIC_BOUNDARY` 分割）
   - 使用 Anthropic Token Counting API 或 Haiku 回退
   - 包含系统上下文（git 状态等）

2. **工具定义计数** (`countToolDefinitionTokens`):
   - 将工具转换为 API Schema (`toolToAPISchema`)
   - 批量调用 Token Counting API
   - 减去固定开销 (`TOOL_TOKEN_COUNT_OVERHEAD = 500`)

3. **MCP 工具计数** (`countMcpToolTokens`):
   - 批量计数所有 MCP 工具
   - 使用本地估计按比例分配 Token
   - 支持延迟加载检测（Tool Search 启用时）

4. **消息 Token 估计** (`approximateMessageTokens`):
   - 先应用 `microcompactMessages`
   - 使用 `roughTokenCountEstimation` 进行粗略估计
   - 分类统计：工具调用、工具结果、附件、助手消息、用户消息

#### 3.3.2 网格可视化算法

```typescript
// 根据上下文窗口和终端宽度确定网格尺寸
const isNarrowScreen = terminalWidth && terminalWidth < 80
const GRID_WIDTH = contextWindow >= 1_000_000
  ? (isNarrowScreen ? 5 : 20)
  : (isNarrowScreen ? 5 : 10)
const GRID_HEIGHT = contextWindow >= 1_000_000 ? 10 : (isNarrowScreen ? 5 : 10)
const TOTAL_SQUARES = GRID_WIDTH * GRID_HEIGHT

// 计算每个类别的方块数
const categorySquares = nonDeferredCats.map(cat => ({
  ...cat,
  squares: cat.name === 'Free space'
    ? Math.round((cat.tokens / contextWindow) * TOTAL_SQUARES)
    : Math.max(1, Math.round((cat.tokens / contextWindow) * TOTAL_SQUARES)),
  percentageOfTotal: Math.round((cat.tokens / contextWindow) * 100),
}))
```

### 3.4 协议与接口

#### 3.4.1 命令接口
```typescript
// src/types/command.ts
export type LocalJSXCommandCall = (
  onDone: LocalJSXCommandOnDone,
  context: ToolUseContext & LocalJSXCommandContext,
  args: string,
) => Promise<React.ReactNode>

export type LocalCommandCall = (
  args: string,
  context: ToolUseContext,
) => Promise<{ type: 'text'; value: string }>
```

#### 3.4.2 与 Context Collapse 集成
通过动态导入访问 Context Collapse 服务：
```typescript
if (feature('CONTEXT_COLLAPSE')) {
  const { projectView } = require('../../services/contextCollapse/operations.js')
  view = projectView(view)
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件结构

```
src/commands/context/
├── index.ts                    # 命令定义与导出
├── context.tsx                 # 交互式实现 (Ink UI)
└── context-noninteractive.ts   # 非交互式实现 + SDK 共享逻辑
```

### 4.2 关键依赖文件

| 文件路径 | 用途 |
|----------|------|
| `src/commands.ts` | 命令注册、类型导出 |
| `src/components/ContextVisualization.tsx` | Ink 组件渲染彩色网格 |
| `src/components/ContextSuggestions.tsx` | 上下文使用建议 |
| `src/utils/analyzeContext.ts` | **核心分析逻辑** |
| `src/utils/messages.ts` | `getMessagesAfterCompactBoundary()` |
| `src/utils/staticRender.tsx` | `renderToAnsiString()` 用于静态渲染 |
| `src/services/compact/microCompact.ts` | 微压缩逻辑 |
| `src/services/compact/autoCompact.ts` | 自动压缩配置 |
| `src/services/contextCollapse/operations.js` | 上下文折叠 (动态导入) |
| `src/bootstrap/state.ts` | `getIsNonInteractiveSession()` |
| `src/Tool.ts` | `ToolUseContext` 类型定义 |
| `src/types/command.ts` | 命令类型定义 |

### 4.3 关键代码路径

#### 4.3.1 交互式路径
```
src/commands/context/index.ts:10
  → import('./context.js')
    → src/commands/context/context.tsx:call()
      → toApiView()
        → getMessagesAfterCompactBoundary() [src/utils/messages.ts:4643]
        → projectView() [动态导入]
      → microcompactMessages() [src/services/compact/microCompact.ts:253]
      → analyzeContextUsage() [src/utils/analyzeContext.ts:918]
      → renderToAnsiString() [src/utils/staticRender.tsx:74]
        → ContextVisualization [src/components/ContextVisualization.tsx:105]
```

#### 4.3.2 非交互式路径
```
src/commands/context/index.ts:23
  → import('./context-noninteractive.js')
    → src/commands/context/context-noninteractive.ts:call()
      → collectContextData() [共享函数，也被 SDK 使用]
        → [与交互式路径相同的分析流程]
      → formatContextAsMarkdownTable()
```

#### 4.3.3 SDK 复用路径
```
SDK get_context_usage 控制请求
  → collectContextData() [src/commands/context/context-noninteractive.ts:34]
    → [与非交互式命令相同的分析流程]
```

---

## 5. 依赖与外部交互

### 5.1 直接依赖

```
上下文命令
    │
    ├──► React / Ink (UI 渲染)
    │
    ├──► 核心工具函数
    │    ├── analyzeContext.ts (Token 分析)
    │    ├── messages.ts (消息边界处理)
    │    ├── staticRender.tsx (静态渲染)
    │    └── format.ts (Token 格式化)
    │
    ├──► 压缩服务
    │    ├── microCompact.ts (微压缩)
    │    ├── autoCompact.ts (自动压缩配置)
    │    └── contextCollapse/ (动态导入，上下文折叠)
    │
    ├──► 状态管理
    │    └── bootstrap/state.ts (会话状态)
    │
    └──► 类型定义
         ├── types/command.ts
         ├── Tool.ts
         └── types/message.ts
```

### 5.2 外部交互

| 交互对象 | 交互方式 | 用途 |
|----------|----------|------|
| **Anthropic Token Counting API** | HTTP API | 精确的 Token 计数 |
| **GrowthBook** | 功能开关 | `feature('CONTEXT_COLLAPSE')` 等 |
| **Context Collapse 服务** | 动态 `require()` | 应用上下文折叠视图转换 |
| **SDK** | 函数导出 (`collectContextData`) | 提供上下文使用数据 |

### 5.3 动态导入模式

为避免在 Context Collapse 功能禁用时加载相关代码（代码消除），使用动态导入：

```typescript
// context.tsx 和 context-noninteractive.ts 中的模式
if (feature('CONTEXT_COLLAPSE')) {
  /* eslint-disable @typescript-eslint/no-require-imports */
  const { projectView } =
    require('../../services/contextCollapse/operations.js') as typeof import('../../services/contextCollapse/operations.js')
  /* eslint-enable @typescript-eslint/no-require-imports */
  view = projectView(view)
}
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 Token 计数准确性
- **风险**: API 返回的 Token 计数与本地估计可能存在偏差
- **缓解**: 
  - 优先使用 API Token Counting
  - 使用 Haiku 模型作为回退
  - 使用 `roughTokenCountEstimation` 作为最后手段
  - 通过 `apiUsage` 字段显示 API 实际使用统计

#### 6.1.2 动态导入的脆弱性
- **风险**: `contextCollapse/operations.js` 的动态导入假设文件存在，如果重构可能导致运行时错误
- **缓解**: 功能开关 `feature('CONTEXT_COLLAPSE')` 确保只在功能启用时加载

#### 6.1.3 循环依赖风险
- **风险**: `analyzeContext.ts` 导入众多模块，容易形成循环依赖
- **现状**: 项目使用自定义 ESLint 规则 `bootstrap-isolation` 防止循环依赖

#### 6.1.4 性能问题
- **风险**: 大型会话的消息分解涉及大量计算
- **缓解**: 
  - 使用 `microcompactMessages` 先减少消息量
  - 批量 API 调用计数
  - 异步并行处理各类 Token 计数

### 6.2 边界情况

| 边界情况 | 处理方式 |
|----------|----------|
| **无消息会话** | `getMessagesAfterCompactBoundary` 返回原始数组 |
| **紧凑边界后无消息** | 显示空上下文（0 Token） |
| **Context Collapse 禁用** | 跳过 `projectView` 转换 |
| **API Token 计数失败** | 使用 Haiku 回退，再失败返回 null |
| **非 ant 用户** | 隐藏 `systemTools`, `systemPromptSections`, `messageBreakdown` |
| **延迟加载工具** | 标记 `isDeferred: true`，不计入实际使用 |
| **终端宽度 < 80** | 使用窄屏网格配置（5x5 或 5x10） |

### 6.3 改进建议

#### 6.3.1 短期改进

1. **缓存 Token 计数结果**
   - 当前每次执行 `/context` 都重新计数所有 Token
   - 建议: 添加缓存机制，在消息未变化时复用上次结果

2. **增量更新**
   - 只重新计算变化部分的 Token 计数
   - 适用于大型会话的频繁查询

3. **错误处理增强**
   - 当前 API 失败时静默回退到估计值
   - 建议: 添加警告提示用户 Token 计数可能不准确

#### 6.3.2 中期改进

1. **历史趋势图**
   - 展示上下文使用随时间的变化
   - 帮助用户理解会话增长模式

2. **智能建议**
   - 基于使用模式主动建议压缩或清理
   - 集成 `generateContextSuggestions` 的更多场景

3. **工具使用热点**
   - 显示哪些工具消耗最多 Token
   - 帮助用户优化工具调用策略

#### 6.3.3 长期改进

1. **预测性压缩**
   - 基于当前增长速率预测何时需要压缩
   - 提前警告用户

2. **上下文健康评分**
   - 综合 Token 使用、消息数量、工具多样性等指标
   - 提供会话健康度评分

3. **跨会话对比**
   - 对比不同会话的上下文使用模式
   - 识别效率优化的机会

### 6.4 测试建议

当前未发现针对 `context` 命令的专门测试文件。建议添加：

1. **单元测试**
   - `toApiView()` 的边界情况
   - `collectContextData()` 的数据准确性
   - 网格计算的正确性

2. **集成测试**
   - 与 `microcompactMessages` 的集成
   - 与 Context Collapse 的集成

3. **性能测试**
   - 大型会话（10k+ 消息）的响应时间
   - 内存使用监控

---

## 7. 附录

### 7.1 相关配置项

| 环境变量 | 用途 |
|----------|------|
| `DISABLE_COMPACT` | 禁用自动压缩 |
| `CLAUDE_CODE_AUTO_COMPACT_WINDOW` | 覆盖自动压缩窗口大小 |
| `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE` | 覆盖自动压缩百分比阈值 |
| `CLAUDE_CODE_BLOCKING_LIMIT_OVERRIDE` | 覆盖阻塞限制 |
| `CLAUDE_CODE_SIMPLE` | 简化模式（禁用 CLAUDE.md 加载） |

### 7.2 功能开关

| 开关 | 描述 |
|------|------|
| `CONTEXT_COLLAPSE` | 启用上下文折叠策略 |
| `REACTIVE_COMPACT` | 启用响应式压缩 |
| `CACHED_MICROCOMPACT` | 启用缓存微压缩 |
| `HISTORY_SNIP` | 启用历史片段裁剪 |

### 7.3 关键常量

```typescript
// src/services/compact/autoCompact.ts
const AUTOCOMPACT_BUFFER_TOKENS = 13_000
const WARNING_THRESHOLD_BUFFER_TOKENS = 20_000
const ERROR_THRESHOLD_BUFFER_TOKENS = 20_000
const MANUAL_COMPACT_BUFFER_TOKENS = 3_000

// src/utils/analyzeContext.ts
const TOOL_TOKEN_COUNT_OVERHEAD = 500
```

---

*文档生成时间: 2026-03-31*
*研究范围: src/commands/context 及其直接依赖*
*排除范围: README、Docs 目录、测试文件（未发现）*
