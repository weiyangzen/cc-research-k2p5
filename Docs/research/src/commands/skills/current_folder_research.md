# src/commands/skills 目录深度研究文档

## 1. 场景与职责

### 1.1 定位

`src/commands/skills` 是 Claude Code CLI 中负责**技能列表展示**的本地 JSX 命令模块。它提供了一个交互式 UI 界面，让用户可以查看所有可用的技能（skills），包括：

- 项目级技能（`.claude/skills/`）
- 用户级技能（`~/.claude/skills/`）
- 策略级技能（managed policy settings）
- 插件技能（plugin skills）
- MCP 技能（MCP server-provided skills）

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| **技能展示** | 以分组形式展示不同来源的技能列表 |
| **来源标识** | 清晰标注技能来自项目、用户、插件还是 MCP |
| **元信息显示** | 显示技能的 token 估算、插件名称等元信息 |
| **交互入口** | 提供退出/关闭的键盘快捷键支持 |

### 1.3 与相关模块的关系

```
src/commands/skills/          # 本模块：技能列表命令
src/skills/                   # 技能加载与注册核心
src/tools/SkillTool/          # SkillTool：模型调用技能的执行器
src/components/skills/        # SkillsMenu 组件（本模块使用）
src/commands.ts               # 命令注册中心
```

---

## 2. 功能点目的

### 2.1 /skills 命令

用户输入 `/skills` 时触发，显示一个弹窗式对话框，列出所有可用技能。

**功能特性：**
- 按来源分组显示（Project → User → Policy → Plugin → MCP）
- 显示技能名称、描述、token 估算
- 支持插件技能的来源标注
- 空状态提示（引导用户创建技能）

### 2.2 技能分组逻辑

```typescript
// 技能来源分组顺序（src/components/skills/SkillsMenu.tsx）
const groups = {
  projectSettings: [],   // .claude/skills/
  userSettings: [],      // ~/.claude/skills/
  policySettings: [],    // managed/.claude/skills/
  localSettings: [],     // .claude/settings.local.json
  flagSettings: [],      // feature flag settings
  plugin: [],            // plugin-provided skills
  mcp: [],               // MCP server skills
}
```

### 2.3 Token 估算

为每个技能估算 frontmatter 的 token 数量（用于提示用户技能的上下文占用）：

```typescript
// src/skills/loadSkillsDir.ts
export function estimateSkillFrontmatterTokens(skill: Command): number {
  const frontmatterText = [skill.name, skill.description, skill.whenToUse]
    .filter(Boolean)
    .join(' ')
  return roughTokenCountEstimation(frontmatterText)
}
```

---

## 3. 具体技术实现

### 3.1 文件结构

```
src/commands/skills/
├── index.ts          # 命令定义与懒加载入口
└── skills.tsx        # 命令实现：渲染 SkillsMenu 组件
```

### 3.2 命令注册（index.ts）

```typescript
import type { Command } from '../../commands.js'

const skills = {
  type: 'local-jsx',           // 本地 JSX 命令类型
  name: 'skills',
  description: 'List available skills',
  load: () => import('./skills.js'),  // 懒加载实现
} satisfies Command

export default skills
```

**关键点：**
- 使用 `local-jsx` 类型，表示这是一个渲染 Ink UI 的命令
- 通过 `load()` 实现懒加载，减少启动时间
- 在 `src/commands.ts` 的 `COMMANDS` 数组中注册

### 3.3 命令实现（skills.tsx）

```typescript
import * as React from 'react'
import type { LocalJSXCommandContext } from '../../commands.js'
import { SkillsMenu } from '../../components/skills/SkillsMenu.js'
import type { LocalJSXCommandOnDone } from '../../types/command.js'

export async function call(
  onDone: LocalJSXCommandOnDone,
  context: LocalJSXCommandContext,
): Promise<React.ReactNode> {
  return <SkillsMenu onExit={onDone} commands={context.options.commands} />
}
```

**执行流程：**
1. CLI 解析 `/skills` 输入
2. 匹配到 `skills` 命令，调用 `load()` 动态导入
3. 执行 `call()` 函数，传入 `onDone` 回调和上下文
4. 渲染 `SkillsMenu` 组件，传入可用命令列表
5. 用户关闭对话框后，`onDone` 被调用，命令结束

### 3.4 SkillsMenu 组件核心逻辑

**技能过滤：**
```typescript
// 只显示 prompt 类型且来自技能源头的命令
const skills = commands.filter(cmd => 
  cmd.type === "prompt" && 
  (cmd.loadedFrom === "skills" || 
   cmd.loadedFrom === "commands_DEPRECATED" ||
   cmd.loadedFrom === "plugin" || 
   cmd.loadedFrom === "mcp")
)
```

**来源标题映射：**
```typescript
function getSourceTitle(source: SkillSource): string {
  if (source === 'plugin') return 'Plugin skills'
  if (source === 'mcp') return 'MCP skills'
  return `${capitalize(getSettingSourceName(source))} skills`
}
```

**MCP 技能特殊处理：**
```typescript
// MCP 技能显示服务器名称（格式：server:skill）
if (source === 'mcp') {
  const servers = [...new Set(skills.map(s => {
    const idx = s.name.indexOf(':')
    return idx > 0 ? s.name.slice(0, idx) : null
  }).filter((n): n is string => n != null))]
  return servers.length > 0 ? servers.join(', ') : undefined
}
```

### 3.5 数据结构

**SkillCommand 类型：**
```typescript
type SkillCommand = CommandBase & PromptCommand

type SkillSource = SettingSource | 'plugin' | 'mcp'

interface Props {
  onExit: (result?: string, options?: { display?: CommandResultDisplay }) => void
  commands: Command[]
}
```

**PromptCommand 关键字段（src/types/command.ts）：**
```typescript
type PromptCommand = {
  type: 'prompt'
  progressMessage: string
  contentLength: number
  argNames?: string[]
  allowedTools?: string[]
  model?: string
  source: SettingSource | 'builtin' | 'mcp' | 'plugin' | 'bundled'
  pluginInfo?: { pluginManifest: PluginManifest; repository: string }
  skillRoot?: string
  context?: 'inline' | 'fork'
  agent?: string
  effort?: EffortValue
  paths?: string[]  // 条件技能路径模式
  getPromptForCommand(args: string, context: ToolUseContext): Promise<ContentBlockParam[]>
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 调用链

```
用户输入 /skills
    ↓
src/commands.ts: findCommand('skills', commands)
    ↓
src/commands/skills/index.ts: load()
    ↓
src/commands/skills/skills.tsx: call(onDone, context)
    ↓
src/components/skills/SkillsMenu.tsx: SkillsMenu 组件渲染
    ↓
用户按 Esc/Enter 关闭 → onDone() 回调
```

### 4.2 依赖文件清单

| 文件路径 | 用途 |
|---------|------|
| `src/commands.ts` | 命令注册中心，getCommands() 提供 commands 列表 |
| `src/components/skills/SkillsMenu.tsx` | UI 组件，实际渲染技能列表 |
| `src/skills/loadSkillsDir.ts` | 技能加载逻辑，estimateSkillFrontmatterTokens() |
| `src/types/command.ts` | Command、PromptCommand 类型定义 |
| `src/utils/settings/constants.ts` | getSettingSourceName() 来源名称映射 |
| `src/utils/file.ts` | getDisplayPath() 路径格式化 |
| `src/utils/format.ts` | formatTokens() token 格式化 |
| `src/components/design-system/Dialog.tsx` | 对话框容器组件 |
| `src/components/ConfigurableShortcutHint.tsx` | 快捷键提示组件 |

### 4.3 被调用方

本模块主要被以下模块调用/使用：

| 调用方 | 用途 |
|--------|------|
| `src/commands.ts` | 注册 skills 命令到命令列表 |
| `src/cli/handlers/plugins.ts` | 插件重载后可能需要刷新技能列表 |
| `src/hooks/useSkillsChange.ts` | 技能变更时刷新命令列表 |

---

## 5. 依赖与外部交互

### 5.1 运行时依赖

```typescript
// React & Ink
import * as React from 'react'
import { Box, Text } from '../../ink.js'

// 内部工具
import { estimateSkillFrontmatterTokens, getSkillsPath } from '../../skills/loadSkillsDir.js'
import { getDisplayPath } from '../../utils/file.js'
import { formatTokens } from '../../utils/format.js'
import { getSettingSourceName } from '../../utils/settings/constants.js'
import { plural } from '../../utils/stringUtils.js'

// 组件
import { ConfigurableShortcutHint } from '../ConfigurableShortcutHint.js'
import { Dialog } from '../design-system/Dialog.js'
```

### 5.2 与技能系统的交互

```
src/commands/skills/
    ↓ 使用 context.options.commands（来自 getCommands()）
src/commands.ts: getCommands()
    ↓ 聚合所有技能源
src/skills/loadSkillsDir.ts: getSkillDirCommands()      // 文件系统技能
src/skills/bundledSkills.ts: getBundledSkills()         // 内置技能
src/utils/plugins/loadPluginCommands.ts: getPluginSkills() // 插件技能
src/services/mcp/client.ts: MCP skills (via AppState)   // MCP 技能
```

### 5.3 与权限系统的交互

技能命令本身不涉及权限检查，但技能列表中显示的技能可能受以下影响：

- `isCommandEnabled()` - 特性开关控制
- `meetsAvailabilityRequirement()` - 认证/提供商可用性
- `isRestrictedToPluginOnly('skills')` - 仅插件策略限制

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险点 | 描述 | 缓解措施 |
|--------|------|---------|
| **技能数量过多** | 大量技能可能导致 UI 渲染性能问题 | 已实现分组和滚动支持 |
| **MCP 技能命名** | MCP 技能使用 `server:skill` 格式，冒号解析可能出错 | 代码中已处理冒号分割逻辑 |
| **Token 估算不准** | estimateSkillFrontmatterTokens 是粗略估算 | 仅用于显示，不影响实际使用 |
| **缓存不一致** | 动态技能加载后 UI 可能未立即刷新 | useSkillsChange hook 监听变更 |

### 6.2 边界情况

1. **空技能列表**
   - 显示引导文本："Create skills in .claude/skills/ or ~/.claude/skills/"
   - 显示关闭快捷键提示

2. **重复技能**
   - `getSkillDirCommands()` 通过 `realpath` 去重
   - 优先保留先加载的技能

3. **条件技能（paths frontmatter）**
   - 未激活的条件技能不在列表中显示
   - 只有匹配文件路径后才通过 `activateConditionalSkillsForPaths()` 激活

4. **权限限制**
   - `--bare` 模式下跳过技能目录发现
   - `skillsLocked` 策略限制时只加载插件技能

### 6.3 改进建议

#### 6.3.1 功能增强

1. **搜索/过滤功能**
   ```typescript
   // 建议：添加实时搜索框
   <TextInput 
     placeholder="Search skills..."
     onChange={filterSkills}
   />
   ```

2. **技能详情展开**
   - 支持选中技能后查看完整描述、可用工具、参数等信息
   - 类似 `AgentDetail` 组件的交互模式

3. **快捷执行**
   - 在技能列表中直接选择并执行技能
   - 减少用户输入 `/skill-name` 的操作

#### 6.3.2 性能优化

1. **虚拟滚动**
   - 技能数量 > 50 时启用虚拟滚动
   - 参考 `src/components/VirtualMessageList.tsx` 实现

2. **懒加载技能详情**
   - 只加载技能的 frontmatter 用于列表显示
   - 详情展开时再加载完整内容

#### 6.3.3 可维护性改进

1. **类型安全**
   - `SkillsMenu.tsx` 使用编译后代码（含 React Compiler 标记）
   - 建议保持原始 TSX 源码可读性

2. **测试覆盖**
   - 当前无直接测试文件
   - 建议添加：
     - 技能过滤逻辑测试
     - 分组排序测试
     - Token 估算测试

3. **文档完善**
   - 添加技能开发指南链接
   - 在空状态提示中显示文档链接

### 6.4 相关配置项

| 环境变量/配置 | 影响 |
|--------------|------|
| `CLAUDE_CODE_DISABLE_POLICY_SKILLS` | 禁用策略级技能加载 |
| `--bare` 模式 | 跳过自动技能发现 |
| `projectSettings` | 控制项目级技能启用 |
| `userSettings` | 控制用户级技能启用 |
| `skillsLocked` | 仅允许插件技能 |

---

## 7. 附录：关键类型定义

### 7.1 Command 类型（简化）

```typescript
type Command = CommandBase & (PromptCommand | LocalCommand | LocalJSXCommand)

type CommandBase = {
  name: string
  description: string
  isEnabled?: () => boolean
  isHidden?: boolean
  aliases?: string[]
  loadedFrom?: 'commands_DEPRECATED' | 'skills' | 'plugin' | 'managed' | 'bundled' | 'mcp'
  userFacingName?: () => string
}

type LocalJSXCommand = {
  type: 'local-jsx'
  load: () => Promise<{ call: LocalJSXCommandCall }>
}
```

### 7.2 LoadedFrom 枚举

```typescript
export type LoadedFrom =
  | 'commands_DEPRECATED'  // 遗留 /commands/ 目录
  | 'skills'               // /skills/ 目录
  | 'plugin'               // 插件提供
  | 'managed'              // 托管策略
  | 'bundled'              // 内置技能
  | 'mcp'                  // MCP 服务器
```

---

## 8. 总结

`src/commands/skills` 是一个轻量级的**展示型命令模块**，核心职责是：

1. **聚合**来自多个源的技能数据
2. **分组**展示以便用户理解技能来源
3. **提供**交互式浏览界面

它不直接处理技能的加载、执行或管理，而是依赖：
- `src/skills/` 处理技能加载
- `src/tools/SkillTool/` 处理技能执行
- `src/components/skills/` 处理 UI 渲染

这种分层设计保持了职责清晰，但也意味着任何技能系统的变更需要协调多个模块。
