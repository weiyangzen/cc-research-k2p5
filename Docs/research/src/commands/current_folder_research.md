# src/commands 目录深度研究报告

## 概述

本文档是对 Claude Code 项目中 `src/commands` 目录的深入技术研究报告。该目录包含了所有用户可执行的斜杠命令（slash commands）的实现，是 Claude Code 交互系统的核心组件。

---

## 一、场景与职责

### 1.1 核心场景

`src/commands` 目录服务于以下核心场景：

| 场景类别 | 描述 | 示例命令 |
|---------|------|---------|
| **会话管理** | 控制会话生命周期、清理历史、退出应用 | `/exit`, `/clear`, `/compact` |
| **配置管理** | 管理应用设置、主题、键绑定、输出样式 | `/config`, `/theme`, `/keybindings` |
| **开发辅助** | 代码审查、Git 操作、文件管理、诊断 | `/review`, `/commit`, `/files`, `/doctor` |
| **AI 功能** | 调用 AI 能力进行代码分析、规划、建议 | `/init`, `/plan`, `/advisor` |
| **扩展管理** | 插件、技能、MCP 服务器的管理 | `/plugin`, `/skills`, `/mcp` |
| **远程协作** | 远程会话、桥接模式、移动设备支持 | `/bridge`, `/mobile`, `/remote-setup` |
| **系统工具** | 性能分析、调试、日志、状态检查 | `/heapdump`, `/status`, `/cost` |

### 1.2 架构职责

```
┌─────────────────────────────────────────────────────────────────┐
│                     Command System Architecture                  │
├─────────────────────────────────────────────────────────────────┤
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────────────┐  │
│  │   Command   │───▶│   Command   │───▶│   Command Executor  │  │
│  │   Registry  │    │   Loader    │    │   (REPL/CLI)        │  │
│  └─────────────┘    └─────────────┘    └─────────────────────┘  │
│         │                  │                    │               │
│         ▼                  ▼                    ▼               │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────────────┐  │
│  │   Skills    │    │   Plugins   │    │   Built-in Commands │  │
│  │   (Dynamic) │    │   (External)│    │   (Static)          │  │
│  └─────────────┘    └─────────────┘    └─────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

**核心职责：**
1. **命令注册与发现**：统一管理内置命令、技能命令、插件命令
2. **懒加载机制**：命令实现按需加载，减少启动时间
3. **类型安全**：通过 TypeScript 类型系统确保命令实现的正确性
4. **权限控制**：支持命令级别的可用性控制（auth/provider 限制）
5. **生命周期管理**：命令执行、完成回调、错误处理

---

## 二、功能点目的

### 2.1 命令类型系统

Claude Code 支持三种核心命令类型，定义于 `src/types/command.ts`：

#### 2.1.1 Prompt Command（提示命令）

```typescript
type PromptCommand = {
  type: 'prompt'
  progressMessage: string
  contentLength: number
  argNames?: string[]
  allowedTools?: string[]
  model?: string
  source: SettingSource | 'builtin' | 'mcp' | 'plugin' | 'bundled'
  getPromptForCommand(args: string, context: ToolUseContext): Promise<ContentBlockParam[]>
}
```

**目的**：将用户输入转换为 AI 提示，由模型处理。这是技能（Skills）的主要实现方式。

**特点**：
- 支持参数替换（`$ARGUMENTS`）
- 可限制允许使用的工具
- 支持自定义模型
- 支持 hooks 注册

#### 2.1.2 Local Command（本地命令）

```typescript
type LocalCommand = {
  type: 'local'
  supportsNonInteractive: boolean
  load: () => Promise<LocalCommandModule>
}
```

**目的**：执行纯本地逻辑，不依赖 React/JSX，返回文本结果。

**典型用例**：
- `/compact`：压缩对话历史
- `/clear`：清理会话缓存

#### 2.1.3 Local JSX Command（本地 JSX 命令）

```typescript
type LocalJSXCommand = {
  type: 'local-jsx'
  load: () => Promise<LocalJSXCommandModule>
}
```

**目的**：渲染交互式 UI 组件，使用 Ink（React for CLI）构建终端界面。

**典型用例**：
- `/config`：配置面板
- `/help`：帮助界面
- `/tasks`：后台任务管理

### 2.2 命令来源层级

```
┌────────────────────────────────────────────────────────────┐
│                    Command Source Hierarchy                 │
├────────────────────────────────────────────────────────────┤
│  Level 1: Built-in Commands (src/commands/)                 │
│     - 核心功能，随应用发布                                  │
│     - 如: /help, /exit, /clear, /commit                     │
├────────────────────────────────────────────────────────────┤
│  Level 2: Bundled Skills (src/skills/bundled/)              │
│     - 内置技能，可禁用但随应用打包                          │
│     - 如: verify, remember, schedule-remote-agents          │
├────────────────────────────────────────────────────────────┤
│  Level 3: Plugin Commands (外部插件)                         │
│     - 从插件市场安装                                        │
│     - 支持 commands/ 和 skills/ 目录                        │
├────────────────────────────────────────────────────────────┤
│  Level 4: Project Skills (.claude/skills/)                  │
│     - 项目级技能，版本控制共享                              │
│     - 动态发现，按文件路径激活                              │
├────────────────────────────────────────────────────────────┤
│  Level 5: User Skills (~/.claude/skills/)                   │
│     - 用户级技能，跨项目可用                                │
│     - 个人工作流定制                                       │
├────────────────────────────────────────────────────────────┤
│  Level 6: MCP Skills (MCP 服务器提供)                        │
│     - 通过 MCP 协议动态加载                                 │
│     - 支持 prompts/resources/tools                        │
└────────────────────────────────────────────────────────────┘
```

---

## 三、具体技术实现

### 3.1 命令注册中心（src/commands.ts）

命令注册中心是命令系统的核心枢纽，负责：

#### 3.1.1 命令加载流程

```typescript
// 核心加载函数，带记忆化缓存
const loadAllCommands = memoize(async (cwd: string): Promise<Command[]> => {
  const [
    { skillDirCommands, pluginSkills, bundledSkills, builtinPluginSkills },
    pluginCommands,
    workflowCommands,
  ] = await Promise.all([
    getSkills(cwd),
    getPluginCommands(),
    getWorkflowCommands ? getWorkflowCommands(cwd) : Promise.resolve([]),
  ])

  return [
    ...bundledSkills,           // 内置技能
    ...builtinPluginSkills,     // 内置插件技能
    ...skillDirCommands,        // 目录技能
    ...workflowCommands,        // 工作流命令
    ...pluginCommands,          // 插件命令
    ...pluginSkills,            // 插件技能
    ...COMMANDS(),              // 内置命令
  ]
})
```

#### 3.1.2 可用性过滤

```typescript
export function meetsAvailabilityRequirement(cmd: Command): boolean {
  if (!cmd.availability) return true
  for (const a of cmd.availability) {
    switch (a) {
      case 'claude-ai':
        if (isClaudeAISubscriber()) return true
        break
      case 'console':
        // Console API key user = direct 1P API customer
        if (!isClaudeAISubscriber() && !isUsing3PServices() && isFirstPartyAnthropicBaseUrl())
          return true
        break
    }
  }
  return false
}
```

### 3.2 技能加载系统（src/skills/loadSkillsDir.ts）

#### 3.2.1 技能发现机制

```typescript
export const getSkillDirCommands = memoize(async (cwd: string): Promise<Command[]> => {
  const userSkillsDir = join(getClaudeConfigHomeDir(), 'skills')
  const managedSkillsDir = join(getManagedFilePath(), '.claude', 'skills')
  const projectSkillsDirs = getProjectDirsUpToHome('skills', cwd)

  // 并行加载所有来源
  const [managedSkills, userSkills, projectSkillsNested, legacyCommands] = await Promise.all([
    loadSkillsFromSkillsDir(managedSkillsDir, 'policySettings'),
    loadSkillsFromSkillsDir(userSkillsDir, 'userSettings'),
    Promise.all(projectSkillsDirs.map(dir => loadSkillsFromSkillsDir(dir, 'projectSettings'))),
    loadSkillsFromCommandsDir(cwd), // 遗留 /commands/ 目录
  ])
  
  // 去重处理（基于真实路径）
  // ...
})
```

#### 3.2.2 动态技能发现

```typescript
export async function discoverSkillDirsForPaths(
  filePaths: string[],
  cwd: string,
): Promise<string[]> {
  for (const filePath of filePaths) {
    let currentDir = dirname(filePath)
    // 向上遍历到 cwd（不包括 cwd 本身）
    while (currentDir.startsWith(resolvedCwd + pathSep)) {
      const skillDir = join(currentDir, '.claude', 'skills')
      // 检查 gitignore，避免加载 node_modules 中的技能
      if (await isPathGitignored(currentDir, resolvedCwd)) {
        continue
      }
      // ...
    }
  }
}
```

#### 3.2.3 条件技能激活

技能支持基于文件路径的条件激活（`paths` frontmatter）：

```typescript
export function activateConditionalSkillsForPaths(
  filePaths: string[],
  cwd: string,
): string[] {
  const newlyActivated: string[] = []
  
  for (const [name, skill] of conditionalSkills) {
    if (skill.type !== 'prompt' || !skill.paths) continue
    
    // 使用 ignore 库进行 gitignore 风格匹配
    const ig = ignore().add(skill.paths)
    const relativePaths = filePaths.map(p => relative(cwd, p))
    
    if (relativePaths.some(rp => ig.ignores(rp))) {
      dynamicSkills.set(name, skill)
      activatedConditionalSkillNames.add(name)
      newlyActivated.push(name)
    }
  }
  
  return newlyActivated
}
```

### 3.3 插件命令加载（src/utils/plugins/loadPluginCommands.ts）

插件命令加载支持多种格式：

#### 3.3.1 命令格式支持

```typescript
// 1. 目录格式（技能）
plugin-name/
  commands/
    command-name.md
  skills/
    skill-name/
      SKILL.md

// 2. 元数据映射格式
{
  "commands": {
    "command-name": {
      "source": "./path/to/file.md",
      "description": "...",
      "allowedTools": [...]
    }
  }
}

// 3. 内联内容格式
{
  "commands": {
    "command-name": {
      "content": "# Command\n...",
      "description": "..."
    }
  }
}
```

#### 3.3.2 变量替换系统

```typescript
async getPromptForCommand(args, context) {
  let finalContent = content
  
  // 1. 参数替换
  finalContent = substituteArguments(finalContent, args, true, argumentNames)
  
  // 2. 插件变量替换
  finalContent = substitutePluginVariables(finalContent, { path: pluginPath, source: sourceName })
  
  // 3. 用户配置替换
  finalContent = substituteUserConfigInContent(finalContent, loadPluginOptions(sourceName), pluginManifest.userConfig)
  
  // 4. 技能目录替换
  finalContent = finalContent.replace(/\$\{CLAUDE_SKILL_DIR\}/g, skillDir)
  
  // 5. 会话 ID 替换
  finalContent = finalContent.replace(/\$\{CLAUDE_SESSION_ID\}/g, getSessionId())
  
  // 6. 执行内联 shell 命令 (!`...`)
  finalContent = await executeShellCommandsInPrompt(finalContent, context, `/${commandName}`, shell)
  
  return [{ type: 'text', text: finalContent }]
}
```

### 3.4 具体命令实现示例

#### 3.4.1 /init 命令（Prompt Command）

```typescript
const command = {
  type: 'prompt',
  name: 'init',
  description: 'Initialize new CLAUDE.md file(s)',
  contentLength: 0, // 动态内容
  progressMessage: 'analyzing your codebase',
  source: 'builtin',
  async getPromptForCommand() {
    maybeMarkProjectOnboardingComplete()
    return [{ type: 'text', text: NEW_INIT_PROMPT }]
  },
} satisfies Command
```

**技术要点**：
- 使用大型系统提示（prompt）指导 AI 完成多阶段初始化流程
- 支持特性开关（`feature('NEW_INIT')`）控制行为
- 包含详细的分阶段指令（Phase 1-8）

#### 3.4.2 /compact 命令（Local Command）

```typescript
const compact = {
  type: 'local',
  name: 'compact',
  description: 'Clear conversation history but keep a summary',
  isEnabled: () => !isEnvTruthy(process.env.DISABLE_COMPACT),
  supportsNonInteractive: true,
  load: () => import('./compact.js'),
} satisfies Command
```

**技术要点**：
- 支持多种压缩模式：session memory、reactive、traditional
- 执行预压缩 hooks
- 处理缓存共享参数
- 支持自定义压缩指令

#### 3.4.3 /config 命令（Local JSX Command）

```typescript
const config = {
  aliases: ['settings'],
  type: 'local-jsx',
  name: 'config',
  description: 'Open config panel',
  load: () => import('./config.js'),
} satisfies Command
```

**实现**：
```typescript
export const call: LocalJSXCommandCall = async (onDone, context) => {
  return <Settings onClose={onDone} context={context} defaultTab="Config" />
}
```

**技术要点**：
- 使用 Ink（React for CLI）渲染交互式 UI
- 通过 `load()` 实现懒加载
- 通过 `onDone` 回调通知命令完成

### 3.5 远程安全命令

```typescript
export const REMOTE_SAFE_COMMANDS: Set<Command> = new Set([
  session,    // 显示远程会话 QR 码/URL
  exit,       // 退出 TUI
  clear,      // 清屏
  help,       // 显示帮助
  theme,      // 更改终端主题
  color,      // 更改代理颜色
  vim,        // 切换 vim 模式
  cost,       // 显示会话成本
  usage,      // 显示使用信息
  copy,       // 复制最后一条消息
  btw,        // 快速笔记
  feedback,   // 发送反馈
  plan,       // 计划模式切换
  keybindings,// 键绑定管理
  statusline, // 状态栏切换
  stickers,   // 贴纸
  mobile,     // 移动设备 QR 码
])
```

---

## 四、关键代码路径与文件引用

### 4.1 核心文件结构

```
src/commands/
├── commands.ts                    # 命令注册中心
├── types/command.ts               # 命令类型定义
│
├── init.ts                        # /init - 项目初始化
├── commit.ts                      # /commit - Git 提交
├── review.ts                      # /review - 代码审查
├── advisor.ts                     # /advisor - 建议
│
├── add-dir/                       # /add-dir
├── agents/                        # /agents
├── branch/                        # /branch
├── bridge/                        # /bridge (feature flag)
├── btw/                           # /btw
├── chrome/                        # /chrome
├── clear/                         # /clear
│   ├── index.ts
│   ├── clear.ts
│   ├── caches.ts
│   └── conversation.ts
├── color/                         # /color
├── compact/                       # /compact
├── config/                        # /config
├── context/                       # /context
├── copy/                          # /copy
├── cost/                          # /cost
├── desktop/                       # /desktop
├── diff/                          # /diff
├── doctor/                        # /doctor
├── effort/                        # /effort
├── exit/                          # /exit
├── export/                        # /export
├── extra-usage/                   # /extra-usage
├── fast/                          # /fast
├── feedback/                      # /feedback
├── files/                         # /files
├── heapdump/                      # /heapdump
├── help/                          # /help
├── hooks/                         # /hooks
├── ide/                           # /ide
├── install-github-app/            # /install-github-app
├── install-slack-app/             # /install-slack-app
├── keybindings/                   # /keybindings
├── login/                         # /login
├── logout/                        # /logout
├── mcp/                           # /mcp
├── memory/                        # /memory
├── mobile/                        # /mobile
├── model/                         # /model
├── output-style/                  # /output-style
├── passes/                        # /passes
├── permissions/                   # /permissions
├── plan/                          # /plan
├── plugin/                        # /plugin
├── pr_comments/                   # /pr_comments
├── privacy-settings/              # /privacy-settings
├── rate-limit-options/            # /rate-limit-options
├── release-notes/                 # /release-notes
├── reload-plugins/                # /reload-plugins
├── remote-env/                    # /remote-env
├── remote-setup/                  # /remote-setup
├── rename/                        # /rename
├── resume/                        # /resume
├── rewind/                        # /rewind
├── sandbox-toggle/                # /sandbox-toggle
├── session/                       # /session
├── skills/                        # /skills
├── stats/                         # /stats
├── status/                        # /status
├── stickers/                      # /stickers
├── tag/                           # /tag
├── tasks/                         # /tasks
├── terminalSetup/                 # /terminalSetup
├── theme/                         # /theme
├── thinkback/                     # /thinkback
├── thinkback-play/                # /thinkback-play
├── upgrade/                       # /upgrade
├── usage/                         # /usage
├── vim/                           # /vim
└── voice/                         # /voice (feature flag)
```

### 4.2 关键调用链

#### 4.2.1 命令执行流程

```
用户输入 /command
    │
    ▼
REPL 解析输入
    │
    ▼
findCommand(commandName, commands)
    │
    ▼
根据 command.type 分发:
    │
    ├──▶ 'prompt' ──────▶ getPromptForCommand(args, context)
    │                         │
    │                         ▼
    │                    生成提示内容
    │                         │
    │                         ▼
    │                    发送到模型
    │
    ├──▶ 'local' ───────▶ load() → call(args, context)
    │                         │
    │                         ▼
    │                    执行本地逻辑
    │                         │
    │                         ▼
    │                    返回 LocalCommandResult
    │
    └──▶ 'local-jsx' ───▶ load() → call(onDone, context, args)
                              │
                              ▼
                         渲染 React 组件
                              │
                              ▼
                         用户交互
                              │
                              ▼
                         onDone(result, options)
```

#### 4.2.2 技能加载流程

```
应用启动 / 工作目录变更
    │
    ▼
getSkillDirCommands(cwd)
    │
    ├──▶ loadSkillsFromSkillsDir(managedSkillsDir)
    ├──▶ loadSkillsFromSkillsDir(userSkillsDir)
    ├──▶ loadSkillsFromSkillsDir(projectSkillsDir)
    └──▶ loadSkillsFromCommandsDir(cwd) [legacy]
              │
              ▼
         解析 SKILL.md / *.md
              │
              ▼
         parseFrontmatter()
              │
              ▼
         createSkillCommand()
              │
              ▼
         去重（基于 realpath）
              │
              ▼
         分离条件技能 / 无条件技能
              │
              ▼
         返回 Command[]
```

### 4.3 依赖关系图

```
src/commands/
    │
    ├──▶ src/types/command.ts (类型定义)
    │
    ├──▶ src/skills/loadSkillsDir.ts (技能加载)
    │
    ├──▶ src/utils/plugins/loadPluginCommands.ts (插件命令)
    │
    ├──▶ src/plugins/builtinPlugins.ts (内置插件)
    │
    ├──▶ src/services/mcp/ (MCP 集成)
    │
    └──▶ src/components/ (UI 组件，用于 local-jsx)
```

---

## 五、依赖与外部交互

### 5.1 核心依赖

| 依赖类别 | 模块/库 | 用途 |
|---------|--------|------|
| **CLI 框架** | `ink` (React for CLI) | 渲染交互式终端 UI |
| **类型系统** | `@anthropic-ai/sdk` | AI 模型交互类型 |
| **工具库** | `lodash-es` | 实用函数（memoize, sample 等） |
| **文件系统** | `fs/promises` | 异步文件操作 |
| **路径处理** | `path` | 跨平台路径操作 |
| **Git 操作** | `ignore` | gitignore 风格匹配 |
| **状态管理** | `src/state/` | 应用状态访问 |

### 5.2 外部服务交互

#### 5.2.1 AI 模型服务

```typescript
// 通过 getPromptForCommand 生成的提示发送到 AI 服务
async getPromptForCommand(args, context): Promise<ContentBlockParam[]> {
  // 返回的内容直接传递给模型 API
  return [{ type: 'text', text: finalContent }]
}
```

#### 5.2.2 MCP 服务器

```typescript
// MCP 技能命令特殊处理
if (loadedFrom !== 'mcp') {
  // 非 MCP 技能：执行内联 shell 命令
  finalContent = await executeShellCommandsInPrompt(finalContent, context, ...)
}
// MCP 技能：跳过 shell 执行（安全考虑）
```

#### 5.2.3 插件市场

```typescript
// 从插件加载命令
const { enabled, errors } = await loadAllPluginsCacheOnly()

for (const plugin of enabled) {
  if (plugin.commandsPath) {
    const commands = await loadCommandsFromDirectory(
      plugin.commandsPath,
      plugin.name,
      plugin.source,
      plugin.manifest,
      plugin.path,
      { isSkillMode: false },
      loadedPaths,
    )
  }
}
```

### 5.3 配置依赖

| 配置来源 | 路径/变量 | 用途 |
|---------|----------|------|
| 用户配置 | `~/.claude/` | 用户技能、设置 |
| 项目配置 | `./.claude/` | 项目技能、CLAUDE.md |
| 托管配置 | `~/.claude/managed/` | 企业策略设置 |
| 环境变量 | `CLAUDE_CODE_*` | 功能开关、调试选项 |
| 特性开关 | `feature('FLAG')` | 运行时功能控制 |

---

## 六、风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 安全风险

| 风险 | 描述 | 缓解措施 |
|-----|------|---------|
| **Shell 注入** | 技能中的 `!`command`` 可能执行恶意代码 | 1. MCP 技能禁用 shell 执行<br>2. 沙箱模式限制 |
| **路径遍历** | 恶意插件可能访问敏感文件 | 1. 路径验证<br>2. gitignore 检查 |
| **秘密泄露** | 技能内容可能包含敏感信息 | 1. 秘密扫描<br>2. 用户配置占位符替换 |

#### 6.1.2 性能风险

| 风险 | 描述 | 缓解措施 |
|-----|------|---------|
| **启动延迟** | 大量技能/插件增加启动时间 | 1. 懒加载机制<br>2. 记忆化缓存 |
| **内存泄漏** | 动态技能缓存无限增长 | 1. 缓存大小限制<br>2. 定期清理 |
| **文件描述符** | 大量文件监控消耗资源 | 1. 按需发现<br>2. 批量处理 |

#### 6.1.3 兼容性风险

| 风险 | 描述 | 缓解措施 |
|-----|------|---------|
| **命令冲突** | 同名命令覆盖 | 1. 命名空间前缀（plugin:name）<br>2. 去重逻辑 |
| **版本不匹配** | 插件与核心版本不兼容 | 1. 版本检查<br>2. 错误隔离 |
| **平台差异** | Windows/Unix 路径问题 | 1. path 模块统一处理<br>2. 平台检测 |

### 6.2 边界情况

#### 6.2.1 命令执行边界

```typescript
// 1. 远程模式限制
export const REMOTE_SAFE_COMMANDS: Set<Command> = new Set([...])
// 远程会话仅允许安全命令

// 2. 桥接模式限制
export const BRIDGE_SAFE_COMMANDS: Set<Command> = new Set([...])
// 移动端仅允许特定命令

// 3. 非交互模式限制
supportsNonInteractive: boolean
// 某些命令在 CI/脚本模式下不可用
```

#### 6.2.2 技能加载边界

```typescript
// 1. --bare 模式：跳过自动发现
if (isBareMode()) {
  if (additionalDirs.length === 0 || !projectSettingsEnabled) {
    return []
  }
}

// 2. 策略锁定：仅允许插件技能
if (isRestrictedToPluginOnly('skills')) {
  return []
}

// 3. 重复检测：基于真实路径
const fileId = await getFileIdentity(filePath)
if (seenFileIds.has(fileId)) {
  // 跳过重复
}
```

### 6.3 改进建议

#### 6.3.1 架构改进

1. **命令注册表重构**
   ```typescript
   // 建议：引入命令优先级系统
   interface CommandPriority {
     level: 'builtin' | 'bundled' | 'plugin' | 'project' | 'user'
     allowOverride: boolean
   }
   ```

2. **技能热重载**
   ```typescript
   // 建议：文件系统监听实现热重载
   export function watchSkillChanges(skillDir: string, onChange: () => void)
   ```

3. **命令依赖注入**
   ```typescript
   // 建议：明确的依赖声明
   interface CommandDependencies {
     tools: string[]
     permissions: string[]
     context: 'local' | 'remote' | 'both'
   }
   ```

#### 6.3.2 性能改进

1. **增量技能加载**
   - 仅加载最近修改的技能
   - 使用文件哈希而非内容比较

2. **并行命令执行**
   ```typescript
   // 建议：支持命令管道
   /command1 | /command2
   ```

3. **智能缓存策略**
   - LRU 缓存替代无限记忆化
   - 按工作目录分离缓存

#### 6.3.3 安全改进

1. **命令签名验证**
   ```typescript
   // 建议：插件命令签名验证
   interface SignedCommand {
     command: Command
     signature: string
     publisher: string
   }
   ```

2. **权限粒度细化**
   ```typescript
   // 建议：命令级权限控制
   interface CommandPermissions {
     read: string[]
     write: string[]
     execute: string[]
     network: boolean
   }
   ```

3. **审计日志**
   ```typescript
   // 建议：命令执行审计
   logCommandExecution({
     command: string,
     args: string,
     user: string,
     timestamp: Date,
     result: 'success' | 'failure'
   })
   ```

#### 6.3.4 开发者体验改进

1. **命令开发 SDK**
   ```typescript
   // 建议：类型安全的命令定义
   defineCommand({
     name: 'my-command',
     schema: z.object({ arg1: z.string() }),
     handler: async (args, context) => { ... }
   })
   ```

2. **本地测试工具**
   ```typescript
   // 建议：命令单元测试框架
   testCommand('/my-command arg1', {
     expectOutput: 'expected result',
     mockTools: { Bash: mockBash }
   })
   ```

3. **命令文档生成**
   ```typescript
   // 建议：自动生成命令文档
   generateCommandDocs('./commands', './docs')
   ```

---

## 七、总结

`src/commands` 目录是 Claude Code 的交互核心，其设计体现了以下关键原则：

1. **分层架构**：内置命令 → 捆绑技能 → 插件 → 项目技能 → 用户技能，层级清晰
2. **懒加载优化**：所有非核心命令按需加载，保证启动性能
3. **类型安全**：完整的 TypeScript 类型覆盖，编译时错误检测
4. **扩展友好**：支持多种扩展方式（技能、插件、MCP），满足不同场景
5. **安全优先**：MCP 技能禁用 shell 执行、gitignore 检查、路径验证等多重防护

该系统成功平衡了功能丰富性与性能、安全性之间的关系，为 Claude Code 提供了强大的可扩展性基础。
