# agents.ts 深度研究文档

## 文件信息
- **路径**: `src/cli/handlers/agents.ts`
- **大小**: 2,089 bytes
- **类型**: CLI 子命令处理器

---

## 场景与职责

`agents.ts` 是 Claude Code CLI 的 `claude agents` 子命令处理器，负责**列出所有已配置的 Agent 定义**。这是 Agent 系统的管理入口，让用户能够查看：

1. **当前活跃的 Agent**（按优先级排序后实际生效的）
2. **被覆盖的 Agent**（同名但优先级较低的 Agent）
3. **Agent 的来源**（内置、用户配置、项目配置等）

该模块采用**动态导入**设计，仅在执行 `claude agents` 命令时加载，优化启动性能。

---

## 功能点目的

### 1. Agent 列表展示
- **目的**: 提供清晰的 Agent 配置概览
- **分组显示**: 按来源分组（User agents → Project agents → Local agents → Managed agents → Plugin agents → CLI arg agents → Built-in agents）
- **覆盖标记**: 显示被高优先级配置覆盖的 Agent

### 2. Agent 信息格式化
- **显示内容**: Agent 类型、模型、内存配置
- **格式示例**: `Explore · claude-sonnet-4-20250514 · project memory`

---

## 具体技术实现

### 核心数据结构

```typescript
// Agent 来源分组定义 (来自 agentDisplay.ts)
const AGENT_SOURCE_GROUPS: AgentSourceGroup[] = [
  { label: 'User agents', source: 'userSettings' },
  { label: 'Project agents', source: 'projectSettings' },
  { label: 'Local agents', source: 'localSettings' },
  { label: 'Managed agents', source: 'policySettings' },
  { label: 'Plugin agents', source: 'plugin' },
  { label: 'CLI arg agents', source: 'flagSettings' },
  { label: 'Built-in agents', source: 'built-in' },
]

// 解析后的 Agent 类型 (来自 agentDisplay.ts)
type ResolvedAgent = AgentDefinition & {
  overriddenBy?: AgentSource  // 标记被哪个来源覆盖
}
```

### 关键流程

```
agentsHandler()
  ├── getCwd()                              # 获取当前工作目录
  ├── getAgentDefinitionsWithOverrides()    # 加载所有 Agent 定义
  │   ├── getBuiltInAgents()               # 加载内置 Agent
  │   ├── loadPluginAgents()               # 加载插件 Agent
  │   └── 解析 agents/ 目录下的 Markdown 文件
  ├── getActiveAgentsFromList()            # 按优先级筛选活跃 Agent
  ├── resolveAgentOverrides()              # 标记被覆盖的 Agent
  └── 按来源分组输出
```

### Agent 优先级规则

Agent 优先级（高 → 低）：
1. `built-in` - 内置 Agent
2. `plugin` - 插件提供的 Agent
3. `userSettings` - 用户级配置 (~/.claude/agents/)
4. `projectSettings` - 项目级配置 (./agents/)
5. `flagSettings` - CLI 参数传入
6. `policySettings` - 企业策略配置

**覆盖逻辑**: 同名 Agent 中，优先级高的生效，低优先级的被标记为 `overriddenBy`。

### 关键代码路径

```typescript
// agents.ts 主函数
export async function agentsHandler(): Promise<void> {
  const cwd = getCwd()
  const { allAgents } = await getAgentDefinitionsWithOverrides(cwd)
  const activeAgents = getActiveAgentsFromList(allAgents)
  const resolvedAgents = resolveAgentOverrides(allAgents, activeAgents)

  // 按来源分组并输出
  for (const { label, source } of AGENT_SOURCE_GROUPS) {
    const groupAgents = resolvedAgents
      .filter(a => a.source === source)
      .sort(compareAgentsByName)
    // ... 输出逻辑
  }
}

// Agent 格式化显示
function formatAgent(agent: ResolvedAgent): string {
  const model = resolveAgentModelDisplay(agent)
  const parts = [agent.agentType]
  if (model) parts.push(model)
  if (agent.memory) parts.push(`${agent.memory} memory`)
  return parts.join(' · ')
}
```

---

## 依赖与外部交互

### 直接依赖

| 模块 | 路径 | 用途 |
|------|------|------|
| agentDisplay | `src/tools/AgentTool/agentDisplay.ts` | Agent 显示工具函数 |
| loadAgentsDir | `src/tools/AgentTool/loadAgentsDir.ts` | Agent 定义加载 |
| cwd | `src/utils/cwd.js` | 获取当前工作目录 |

### 依赖模块详解

#### 1. agentDisplay.ts
- **`AGENT_SOURCE_GROUPS`**: 定义了 Agent 来源的显示顺序
- **`resolveAgentOverrides()`**: 比较所有 Agent 与活跃 Agent，标记被覆盖的
- **`resolveAgentModelDisplay()`**: 解析 Agent 使用的模型显示字符串
- **`getOverrideSourceLabel()`**: 获取覆盖来源的可读标签
- **`compareAgentsByName()`**: 按名称字母排序

#### 2. loadAgentsDir.ts
- **`getAgentDefinitionsWithOverrides()`**: 主加载函数，返回所有 Agent 和活跃 Agent
- **`getActiveAgentsFromList()`**: 按优先级规则筛选活跃 Agent
- Agent 定义来源：
  - 内置 Agent（代码定义）
  - 插件 Agent
  - Markdown 文件（agents/ 目录下的 .md 文件）

### Agent 定义加载流程

```
getAgentDefinitionsWithOverrides(cwd)
  ├── 检查 CLAUDE_CODE_SIMPLE 环境变量（简化模式只返回内置 Agent）
  ├── loadMarkdownFilesForSubdir('agents', cwd)
  │   └── 遍历 .claude/agents/, ~/.claude/agents/ 等目录
  ├── 解析每个 Markdown 文件的 frontmatter
  ├── getBuiltInAgents()
  ├── loadPluginAgents()
  └── getActiveAgentsFromList()
```

---

## 风险、边界与改进建议

### 风险点

1. **Git Worktree 重复加载**
   - 问题: 同一 Agent 文件可能从 worktree 和主仓库同时加载
   - 缓解: `resolveAgentOverrides()` 使用 `(agentType, source)` 去重

2. **Agent 解析失败静默处理**
   - 问题: 解析失败的 Agent 文件被静默跳过（仅记录 debug 日志）
   - 影响: 用户可能不知道配置有误

3. **无 Agent 时的空状态**
   - 当前行为: 输出 "No agents found."
   - 建议: 可提供添加 Agent 的指引

### 边界情况

| 场景 | 行为 |
|------|------|
| 无 Agent 配置 | 输出 "No agents found." |
| 所有 Agent 被覆盖 | 显示覆盖标记，totalActive = 0 |
| Agent 文件解析错误 | 记录 debug 日志，跳过该文件 |
| 同名 Agent 多来源 | 高优先级生效，低优先级标记覆盖 |

### 改进建议

1. **错误可见性**
   - 添加 `--verbose` 选项显示解析失败的文件
   - 在输出中提示配置错误的数量

2. **交互增强**
   - 支持 `claude agents <name>` 查看单个 Agent 详情
   - 添加 `--json` 输出格式便于脚本处理

3. **性能优化**
   - 当前每次命令都重新加载所有 Agent
   - 可考虑缓存（但 Agent 文件可能频繁修改）

4. **测试覆盖**
   - 建议添加单元测试验证优先级规则
   - 测试覆盖场景：worktree 重复、多来源覆盖、空配置

---

## 相关文件引用

```
src/cli/handlers/agents.ts
├── src/tools/AgentTool/agentDisplay.ts
│   └── AGENT_SOURCE_GROUPS, resolveAgentOverrides, etc.
├── src/tools/AgentTool/loadAgentsDir.ts
│   └── getAgentDefinitionsWithOverrides, getActiveAgentsFromList
└── src/utils/cwd.js
    └── getCwd()
```
