# extractMemories 服务深度研究文档

## 1. 场景与职责

### 1.1 核心定位
`extractMemories` 是 Claude Code 的**自动记忆提取服务**，负责在每个查询循环结束时分析会话记录，将持久化的记忆写入自动记忆目录（`~/.claude/projects/<path>/memory/`）。它是系统级记忆管理架构的核心组件，与 `autoDream`（记忆整合）形成互补。

### 1.2 运行时机
- **触发点**：`handleStopHooks` 在每次完整查询循环结束时（模型产生无工具调用的最终响应后）
- **执行模式**：Fire-and-forget（非阻塞），通过 `executeExtractMemories()` 异步执行
- **Drain 机制**：`print.ts` 在响应刷新后、`gracefulShutdownSync` 前调用 `drainPendingExtraction()` 确保完成

### 1.3 设计原则
1. **最佳努力（Best-effort）**：提取失败不阻塞主流程，仅记录日志
2. **互斥性**：主代理已写入记忆时，后台提取跳过该范围（`hasMemoryWritesSince` 检测）
3. **Prompt Cache 共享**：使用 `runForkedAgent` 创建完美分叉，共享父对话的 prompt cache
4. **闭包状态隔离**：`initExtractMemories()` 创建闭包作用域状态，避免模块级状态污染（便于测试）

---

## 2. 功能点目的

### 2.1 主要功能

| 功能 | 目的 |
|------|------|
| **自动记忆提取** | 分析最近 N 条消息，识别值得保存的用户信息、反馈、项目上下文 |
| **记忆去重** | 检查现有记忆文件，避免重复创建 |
| **索引维护** | 更新 `MEMORY.md` 索引文件（可选，受 `skipIndex` 控制）|
| **团队记忆支持** | 在 `TEAMMEM` 特性开启时，支持 private/team 双目录记忆 |
| **节流控制** | 通过 `tengu_bramble_lintel` 配置控制执行频率 |

### 2.2 记忆类型分类（四类型体系）

根据 `src/memdir/memoryTypes.ts`：

1. **user**：用户角色、目标、责任、知识（始终私有）
2. **feedback**：工作方式指导（避免什么/保持什么），包含失败和成功的反馈
3. **project**：正在进行的工作、目标、bug、事件（非代码可推导信息）
4. **reference**：外部系统指针（Linear 项目、Grafana 仪表板等）

### 2.3 不保存的内容（WHAT_NOT_TO_SAVE）
- 代码模式、架构、文件路径（可通过 grep/git 推导）
- Git 历史、最近变更
- 调试解决方案（修复已在代码中）
- CLAUDE.md 中已记录的内容
- 临时任务详情

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 初始化流程（`initExtractMemories`）
```typescript
// 闭包级可变状态
const inFlightExtractions = new Set<Promise<void>>()  // 进行中的提取
let lastMemoryMessageUuid: string | undefined          // 游标位置
let hasLoggedGateFailure = false                       // 一次性日志标记
let inProgress = false                                 // 重叠保护
let turnsSinceLastExtraction = 0                       // 节流计数器
let pendingContext: {...} | undefined                  // 挂起的上下文
```

#### 3.1.2 执行入口（`executeExtractMemoriesImpl`）

**前置检查（短路条件）**：
1. 子代理执行跳过（`context.toolUseContext.agentId` 存在）
2. 特性门控 `tengu_passport_quail` 未开启
3. 自动记忆功能被禁用（`isAutoMemoryEnabled()`）
4. 远程模式（`getIsRemoteMode()`）
5. 已有提取进行中 →  stash 到 `pendingContext`

#### 3.1.3 核心提取逻辑（`runExtraction`）

**步骤 1：互斥检测**
```typescript
if (hasMemoryWritesSince(messages, lastMemoryMessageUuid)) {
  // 主代理已写入记忆，跳过并推进游标
  lastMemoryMessageUuid = lastMessage.uuid
  return
}
```

**步骤 2：节流检查**
```typescript
if (!isTrailingRun) {
  turnsSinceLastExtraction++
  if (turnsSinceLastExtraction < (tengu_bramble_lintel ?? 1)) return
}
```

**步骤 3：预加载记忆清单**
```typescript
const existingMemories = formatMemoryManifest(
  await scanMemoryFiles(memoryDir, signal)
)
```

**步骤 4：构建提示词**
- `TEAMMEM` 开启 + 团队记忆启用 → `buildExtractCombinedPrompt`
- 否则 → `buildExtractAutoOnlyPrompt`

**步骤 5：执行 Forked Agent**
```typescript
const result = await runForkedAgent({
  promptMessages: [createUserMessage({ content: userPrompt })],
  cacheSafeParams,
  canUseTool,
  querySource: 'extract_memories',
  forkLabel: 'extract_memories',
  skipTranscript: true,    // 不记录到 transcript，避免竞态
  maxTurns: 5,             // 硬限制防止无限循环
})
```

**步骤 6：后处理**
- 推进游标：`lastMemoryMessageUuid = lastMessage.uuid`
- 提取写入的文件路径：`extractWrittenPaths(result.messages)`
- 过滤索引文件（`MEMORY.md`）
- 发送系统消息：`createMemorySavedMessage(memoryPaths)`
- 记录分析事件：`tengu_extract_memories_extraction`

**步骤 7：Trailing Run 处理**
```typescript
if (pendingContext) {
  await runExtraction({
    context: trailing.context,
    appendSystemMessage: trailing.appendSystemMessage,
    isTrailingRun: true,  // 跳过节流检查
  })
}
```

### 3.2 关键数据结构

#### 3.2.1 闭包状态（`initExtractMemories` 内部）

| 变量 | 类型 | 用途 |
|------|------|------|
| `inFlightExtractions` | `Set<Promise<void>>` | 跟踪进行中的提取 Promise |
| `lastMemoryMessageUuid` | `string \| undefined` | 游标：上次处理的消息 UUID |
| `hasLoggedGateFailure` | `boolean` | 防止重复记录门控失败日志 |
| `inProgress` | `boolean` | 互斥锁，防止重叠执行 |
| `turnsSinceLastExtraction` | `number` | 距离上次提取的轮数 |
| `pendingContext` | `{context, appendSystemMessage} \| undefined` | 挂起的上下文（用于 trailing run）|

#### 3.2.2 模块级导出状态

```typescript
let extractor: ((context, appendSystemMessage) => Promise<void>) | null = null
let drainer: (timeoutMs?: number) => Promise<void> = async () => {}
```

### 3.3 工具权限控制（`createAutoMemCanUseTool`）

**允许的工具**：
- `REPL_TOOL_NAME`：REPL 模式代理
- `FILE_READ_TOOL_NAME`、`GREP_TOOL_NAME`、`GLOB_TOOL_NAME`：只读工具（无限制）
- `BASH_TOOL_NAME`：仅只读命令（`ls`, `find`, `grep`, `cat`, `stat`, `wc`, `head`, `tail` 等）
- `FILE_EDIT_TOOL_NAME` / `FILE_WRITE_TOOL_NAME`：仅限 `memoryDir` 内的路径

**拒绝策略**：
- 非只写 Bash 命令 → 返回拒绝消息
- 非记忆目录的写操作 → 返回拒绝消息
- 其他所有工具（MCP、Agent 等）→ 拒绝

### 3.4 Prompt 构建（`prompts.ts`）

#### 3.4.1 共享开场（`opener`）
- 角色定义："You are now acting as the memory extraction subagent"
- 可用工具列表
- 回合预算提示（2-4 回合策略：第 1 回合并行读取，第 2 回合并行写入）
- 内容限制：仅使用最近 N 条消息，禁止进一步调查

#### 3.4.2 Auto-Only Prompt（`buildExtractAutoOnlyPrompt`）
- 四类型分类法（无 scope 标签）
- 可选的两步保存流程（当 `skipIndex=false`）
- `MEMORY.md` 索引维护说明

#### 3.4.3 Combined Prompt（`buildExtractCombinedPrompt`）
- 四类型分类法 + `<scope>` 标签（private/team）
- 每个类型包含 scope 指导
- 敏感数据警告：禁止在团队记忆中保存 API 密钥或用户凭证

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件

| 文件 | 职责 |
|------|------|
| `src/services/extractMemories/extractMemories.ts` | 主逻辑：初始化、执行、状态管理 |
| `src/services/extractMemories/prompts.ts` | Prompt 模板构建 |

### 4.2 调用方（入口点）

| 文件 | 调用点 | 说明 |
|------|--------|------|
| `src/utils/backgroundHousekeeping.ts` | `initExtractMemories()` | 启动时初始化（L34-36）|
| `src/query/stopHooks.ts` | `executeExtractMemories()` | 每次查询循环结束时触发（L141-153）|
| `src/cli/print.ts` | `drainPendingExtraction()` | Headless 模式关闭前 drain（L967-969）|

### 4.3 被调用方（依赖）

| 文件 | 用途 |
|------|------|
| `src/utils/forkedAgent.ts` | `runForkedAgent`, `createCacheSafeParams` |
| `src/memdir/paths.ts` | `getAutoMemPath`, `isAutoMemoryEnabled`, `isAutoMemPath`, `isExtractModeActive` |
| `src/memdir/memoryScan.ts` | `scanMemoryFiles`, `formatMemoryManifest` |
| `src/memdir/memoryTypes.ts` | `MEMORY_FRONTMATTER_EXAMPLE`, `TYPES_SECTION_*`, `WHAT_NOT_TO_SAVE_SECTION` |
| `src/utils/messages.ts` | `createUserMessage`, `createMemorySavedMessage` |
| `src/utils/hooks/postSamplingHooks.ts` | `REPLHookContext` 类型 |
| `src/services/analytics/index.ts` | `logEvent` |
| `src/services/analytics/growthbook.ts` | `getFeatureValue_CACHED_MAY_BE_STALE` |

### 4.4 相关消费者

| 文件 | 关系 |
|------|------|
| `src/services/autoDream/autoDream.ts` | 复用 `createAutoMemCanUseTool` 进行工具权限控制 |

---

## 5. 依赖与外部交互

### 5.1 特性门控（Feature Flags）

| Flag | 用途 | 默认值 |
|------|------|--------|
| `EXTRACT_MEMORIES` | 功能总开关（编译时）| - |
| `TEAMMEM` | 团队记忆支持（编译时）| - |
| `tengu_passport_quail` | 运行时主开关 | `false` |
| `tengu_slate_thimble` | 非交互模式启用 | `false` |
| `tengu_bramble_lintel` | 节流间隔（轮数）| `1` |
| `tengu_moth_copse` | 跳过索引 | `false` |

### 5.2 环境变量

| 变量 | 影响 |
|------|------|
| `CLAUDE_CODE_DISABLE_AUTO_MEMORY` | 禁用自动记忆（`1`/`true` 关闭，`0`/`false` 开启）|
| `CLAUDE_CODE_SIMPLE` / `--bare` | 禁用所有自动记忆功能 |
| `CLAUDE_CODE_REMOTE` | 远程模式（需配合 `CLAUDE_CODE_REMOTE_MEMORY_DIR`）|
| `CLAUDE_COWORK_MEMORY_PATH_OVERRIDE` | 记忆目录覆盖（Cowork 使用）|
| `USER_TYPE=ant` | 内部用户类型，影响日志记录 |

### 5.3 配置项（settings.json）

| 配置 | 来源 | 说明 |
|------|------|------|
| `autoMemoryEnabled` | user/project/local | 启用/禁用自动记忆 |
| `autoMemoryDirectory` | policy/local/user（**排除 projectSettings**）| 自定义记忆目录 |

### 5.4 文件系统交互

**读取**：
- 扫描 `memoryDir` 下的 `.md` 文件（`scanMemoryFiles`）
- 读取文件 frontmatter（`readFileInRange` + `parseFrontmatter`）

**写入**（通过 forked agent）：
- 记忆文件：`<memoryDir>/<topic>.md`
- 索引文件：`<memoryDir>/MEMORY.md`（可选）

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 竞态条件
- **风险**：`skipTranscript: true` 避免与主线程的 transcript 竞态，但 `recordSidechainTranscript` 仍可能产生 I/O 竞争
- **缓解**：`forkLabel` 和独立 `agentId` 隔离状态

#### 6.1.2 游标丢失
- **风险**：`lastMemoryMessageUuid` 指向的消息被上下文压缩移除后，`countModelVisibleMessagesSince` 会回退到计数所有消息
- **影响**：可能重复处理已提取的消息
- **缓解**：回退逻辑确保不会永久禁用提取

#### 6.1.3 节流配置风险
- **风险**：`tengu_bramble_lintel` 配置错误可能导致过于频繁或稀疏的提取
- **边界**：`null` 值被视为 `1`，负数或非数字值也被视为 `1`

#### 6.1.4 工具权限绕过
- **风险**：`REPL_TOOL_NAME` 被允许，其内部工具通过 `toolWrappers.ts` 的 `createToolWrapper` 重新调用 `canUseTool`
- **缓解**：REPL 的 VM 上下文会重新验证每个内部原语工具

### 6.2 边界条件

| 场景 | 行为 |
|------|------|
| 消息历史为空 | `newMessageCount = 0`，提示词显示 "~0 messages" |
| 记忆目录不存在 | `scanMemoryFiles` 返回 `[]`，`existingMemories` 为空字符串 |
| 提取超时 | `drainPendingExtraction` 默认 60s 超时 |
| 连续快速调用 | 第二次调用 stash 到 `pendingContext`，第一次完成后执行 trailing run |
| 主代理写入记忆 | 检测 `isAutoMemPath` 的文件写入，跳过该范围 |

### 6.3 改进建议

#### 6.3.1 可观测性
- **建议**：添加提取质量的指标（如每轮保存的记忆数/拒绝的记忆数）
- **建议**：记录记忆更新类型（新增 vs 更新 vs 删除）

#### 6.3.2 性能优化
- **建议**：`scanMemoryFiles` 可添加缓存，避免每轮重复扫描（文件变更检测）
- **建议**：大记忆目录下的 `formatMemoryManifest` 可能产生大量 tokens，考虑分页或摘要

#### 6.3.3 可靠性
- **建议**：考虑为 `lastMemoryMessageUuid` 添加持久化，避免进程重启后重复提取
- **建议**：添加提取结果的验证机制（如检查 frontmatter 完整性）

#### 6.3.4 功能扩展
- **建议**：支持记忆过期机制（TTL）
- **建议**：支持用户显式标记记忆重要性（影响保留优先级）

---

## 附录：关键代码片段

### A.1 互斥检测实现
```typescript
function hasMemoryWritesSince(messages, sinceUuid): boolean {
  let foundStart = sinceUuid === undefined
  for (const message of messages) {
    if (!foundStart) {
      if (message.uuid === sinceUuid) foundStart = true
      continue
    }
    if (message.type !== 'assistant') continue
    const content = message.message.content
    if (!Array.isArray(content)) continue
    for (const block of content) {
      const filePath = getWrittenFilePath(block)
      if (filePath !== undefined && isAutoMemPath(filePath)) return true
    }
  }
  return false
}
```

### A.2 工具权限控制核心
```typescript
export function createAutoMemCanUseTool(memoryDir: string): CanUseToolFn {
  return async (tool: Tool, input: Record<string, unknown>) => {
    // Allow REPL - VM context re-invokes canUseTool for inner primitives
    if (tool.name === REPL_TOOL_NAME) return { behavior: 'allow', updatedInput: input }
    
    // Allow Read/Grep/Glob unrestricted
    if ([FILE_READ_TOOL_NAME, GREP_TOOL_NAME, GLOB_TOOL_NAME].includes(tool.name)) {
      return { behavior: 'allow', updatedInput: input }
    }
    
    // Allow Bash only for read-only commands
    if (tool.name === BASH_TOOL_NAME) {
      const parsed = tool.inputSchema.safeParse(input)
      if (parsed.success && tool.isReadOnly(parsed.data)) {
        return { behavior: 'allow', updatedInput: input }
      }
      return denyAutoMemTool(tool, 'Only read-only shell commands are permitted...')
    }
    
    // Allow Edit/Write only within memory directory
    if ([FILE_EDIT_TOOL_NAME, FILE_WRITE_TOOL_NAME].includes(tool.name) && 'file_path' in input) {
      const filePath = input.file_path
      if (typeof filePath === 'string' && isAutoMemPath(filePath)) {
        return { behavior: 'allow', updatedInput: input }
      }
    }
    
    return denyAutoMemTool(tool, `only ... within ${memoryDir} are allowed`)
  }
}
```

### A.3 Prompt 核心结构
```typescript
function opener(newMessageCount: number, existingMemories: string): string {
  const manifest = existingMemories.length > 0
    ? `\n\n## Existing memory files\n\n${existingMemories}\n\nCheck this list before writing...`
    : ''
  return [
    `You are now acting as the memory extraction subagent. Analyze the most recent ~${newMessageCount} messages...`,
    `Available tools: ${FILE_READ_TOOL_NAME}, ${GREP_TOOL_NAME}, ${GLOB_TOOL_NAME}, read-only ${BASH_TOOL_NAME}...`,
    `You have a limited turn budget...`,
    `You MUST only use content from the last ~${newMessageCount} messages...` + manifest,
  ].join('\n')
}
```
