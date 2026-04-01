# src/skills 目录深度研究文档

## 1. 场景与职责

`src/skills` 是 Claude Code CLI 的**技能系统核心模块**，负责管理所有可扩展的、可复用的 AI 能力单元。技能（Skills）是用户或系统定义的提示词模板，允许 Claude 在特定场景下执行预定义的工作流程。

### 核心职责

1. **技能加载与发现**：从多个来源加载技能（用户目录、项目目录、内置技能、MCP 技能等）
2. **技能生命周期管理**：技能的注册、缓存、去重、动态发现与热重载
3. **条件技能激活**：基于文件路径模式匹配自动激活相关技能
4. **内置技能注册**：提供开箱即用的技能集合（如 `/simplify`, `/batch`, `/debug` 等）
5. **技能元数据解析**：解析 SKILL.md 文件的 frontmatter，提取名称、描述、权限、参数等信息

### 技能类型

| 类型 | 来源 | 示例路径 |
|------|------|----------|
| 用户技能 | `~/.claude/skills/` | `~/.claude/skills/my-skill/SKILL.md` |
| 项目技能 | `.claude/skills/` | `./.claude/skills/project-specific/SKILL.md` |
| 托管策略技能 | `~/.claude-managed/.claude/skills/` | 企业策略下发的技能 |
| 内置技能 | 代码内联 | `/simplify`, `/batch`, `/debug` |
| MCP 技能 | 远程 MCP 服务器 | 通过 MCP 协议动态发现 |
| 插件技能 | 已启用插件 | 插件提供的技能 |

---

## 2. 功能点目的

### 2.1 技能发现与加载 (`loadSkillsDir.ts`)

**目的**：提供统一的技能发现机制，支持多层级、多来源的技能加载。

**关键功能**：
- **目录遍历**：从用户目录、项目目录、额外目录（`--add-dir`）扫描技能
- **去重机制**：使用 `realpath` 解析符号链接，避免重复加载同一文件
- **条件技能**：支持 `paths` frontmatter，仅当操作匹配文件模式时激活技能
- **动态发现**：文件操作时自动发现嵌套目录中的技能（如 `src/.claude/skills/`）
- **Git 忽略检查**：跳过被 `.gitignore` 忽略目录中的技能

### 2.2 内置技能注册 (`bundledSkills.ts` + `bundled/`)

**目的**：提供开箱即用的核心能力，无需用户配置即可使用。

**内置技能列表**：

| 技能名 | 功能 | 触发条件 |
|--------|------|----------|
| `/update-config` | 配置 Claude Code 设置（hooks、权限、环境变量） | 用户主动调用 |
| `/keybindings-help` | 帮助用户自定义键盘快捷键 | 用户主动调用 |
| `/verify` | 验证代码变更（Ant 内部） | `USER_TYPE=ant` |
| `/debug` | 调试会话诊断 | 用户主动调用 |
| `/lorem-ipsum` | 生成测试用的填充文本 | `USER_TYPE=ant` |
| `/skillify` | 将当前会话转换为可复用技能 | `USER_TYPE=ant` |
| `/remember` | 管理自动记忆条目 | `USER_TYPE=ant` |
| `/simplify` | 代码审查与清理（重用、质量、效率） | 用户主动调用 |
| `/batch` | 大规模并行代码变更 | 用户主动调用 |
| `/stuck` | 诊断卡住的 Claude Code 会话 | `USER_TYPE=ant` |
| `/claude-in-chrome` | Chrome 浏览器自动化 | 检测到 Chrome 扩展 |
| `/claude-api` | Claude API 开发指导 | 检测到 API 相关代码 |
| `/loop` | 定时循环执行任务 | Feature flag `AGENT_TRIGGERS` |
| `/schedule` | 远程定时代理管理 | Feature flag `AGENT_TRIGGERS_REMOTE` |

### 2.3 MCP 技能构建器注册 (`mcpSkillBuilders.ts`)

**目的**：解决循环依赖问题，允许 MCP 模块使用技能构建函数而不形成导入循环。

**设计模式**：Write-once Registry（一次性注册表）
- `loadSkillsDir.ts` 在模块初始化时注册构建器
- MCP 模块通过 `getMCPSkillBuilders()` 获取构建器
- 避免动态导入在 Bun 打包环境中失效的问题

---

## 3. 具体技术实现

### 3.1 技能加载流程

```
getSkillDirCommands(cwd)
├── loadSkillsFromSkillsDir(managedSkillsDir)     // 托管策略技能
├── loadSkillsFromSkillsDir(userSkillsDir)        // 用户技能
├── loadSkillsFromSkillsDir(projectSkillsDirs)    // 项目技能
├── loadSkillsFromSkillsDir(additionalDirs)       // --add-dir 技能
└── loadSkillsFromCommandsDir(cwd)                // 遗留 /commands/
    └── transformSkillFiles()                     // SKILL.md 转换

// 后处理
deduplicateByRealpath()                           // 去重
separateConditionalSkills()                       // 分离条件技能
return unconditionalSkills
```

### 3.2 技能文件解析

**SKILL.md 格式**：
```markdown
---
name: 显示名称
description: 一句话描述
when_to_use: 详细使用场景
allowed-tools: ["Read", "Bash(git:*)"]
arguments: [arg1, arg2]
argument-hint: "<arg1> <arg2>"
context: inline | fork
agent: agent-type
paths: ["src/**/*.ts"]
effort: low | medium | high
shell: bash | zsh
---

# 技能内容

实际提示词内容...
```

**解析函数**：`parseSkillFrontmatterFields()`
- 提取 frontmatter 元数据
- 解析参数名、工具权限、执行上下文
- 验证并转换数据类型

### 3.3 条件技能激活机制

**数据结构**：
```typescript
const conditionalSkills = new Map<string, Command>()  // 待激活技能
const activatedConditionalSkillNames = new Set<string>() // 已激活技能名
```

**激活流程**：
1. 文件操作（Read/Write/Edit）触发 `activateConditionalSkillsForPaths()`
2. 使用 `ignore` 库进行 gitignore 风格的路径匹配
3. 匹配成功的技能移至 `dynamicSkills` Map
4. 触发 `skillsLoaded` 信号，通知监听器刷新缓存

### 3.4 动态技能发现

**触发时机**：文件操作时（Read/Write/Edit）

**发现流程**：
```typescript
discoverSkillDirsForPaths(filePaths, cwd)
├── 从文件路径向上遍历至 cwd
├── 检查每个目录的 `.claude/skills/` 子目录
├── 跳过已检查路径（避免重复 stat）
├── 检查 gitignore 状态
└── 返回新发现的技能目录（按深度排序）
```

**加载优先级**：深层目录优先（离文件更近的技能优先）

### 3.5 技能变更监控

**实现文件**：`src/utils/skills/skillChangeDetector.ts`

**监控范围**：
- `~/.claude/skills/`
- `~/.claude/commands/`
- `./.claude/skills/`
- `./.claude/commands/`
- `--add-dir` 指定的额外目录

**技术细节**：
- 使用 `chokidar` 库进行文件监控
- Bun 环境下使用 stat 轮询（避免 Bun 的 FSWatcher 死锁问题）
- 防抖处理（300ms）避免批量变更时的重复重载
- 文件稳定性检查（1s 阈值）确保写入完成后再重载

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件

| 文件 | 职责 | 关键导出 |
|------|------|----------|
| `loadSkillsDir.ts` | 技能加载主逻辑 | `getSkillDirCommands`, `activateConditionalSkillsForPaths`, `addSkillDirectories` |
| `bundledSkills.ts` | 内置技能注册机制 | `registerBundledSkill`, `getBundledSkills` |
| `mcpSkillBuilders.ts` | MCP 技能构建器注册 | `registerMCPSkillBuilders`, `getMCPSkillBuilders` |
| `bundled/index.ts` | 内置技能初始化入口 | `initBundledSkills` |

### 4.2 内置技能文件

| 文件 | 技能 | 功能概述 |
|------|------|----------|
| `bundled/updateConfig.ts` | `/update-config` | 设置管理（hooks、权限、环境变量） |
| `bundled/verify.ts` | `/verify` | 代码变更验证 |
| `bundled/debug.ts` | `/debug` | 调试日志分析 |
| `bundled/keybindings.ts` | `/keybindings-help` | 键盘快捷键配置帮助 |
| `bundled/skillify.ts` | `/skillify` | 会话转技能 |
| `bundled/remember.ts` | `/remember` | 自动记忆管理 |
| `bundled/simplify.ts` | `/simplify` | 代码审查与清理 |
| `bundled/batch.ts` | `/batch` | 大规模并行变更 |
| `bundled/stuck.ts` | `/stuck` | 会话诊断 |
| `bundled/loremIpsum.ts` | `/lorem-ipsum` | 填充文本生成 |
| `bundled/claudeInChrome.ts` | `/claude-in-chrome` | Chrome 自动化 |
| `bundled/claudeApi.ts` | `/claude-api` | API 开发指导 |
| `bundled/loop.ts` | `/loop` | 定时循环任务 |
| `bundled/scheduleRemoteAgents.ts` | `/schedule` | 远程定时代理 |

### 4.3 调用方引用

| 调用方 | 引用内容 | 用途 |
|--------|----------|------|
| `src/commands.ts` | `getSkillDirCommands`, `getBundledSkills`, `getDynamicSkills` | 命令聚合与分发 |
| `src/utils/skills/skillChangeDetector.ts` | `clearSkillCaches`, `onDynamicSkillsLoaded` | 技能变更监控 |
| `src/utils/analyzeContext.ts` | `estimateSkillFrontmatterTokens` | 上下文分析（Token 计数） |
| `src/tools/FileReadTool/FileReadTool.ts` | `activateConditionalSkillsForPaths`, `addSkillDirectories` | 文件读取时激活技能 |
| `src/tools/FileWriteTool/FileWriteTool.ts` | `activateConditionalSkillsForPaths`, `addSkillDirectories` | 文件写入时激活技能 |
| `src/tools/FileEditTool/FileEditTool.ts` | `activateConditionalSkillsForPaths`, `addSkillDirectories` | 文件编辑时激活技能 |

---

## 5. 依赖与外部交互

### 5.1 内部依赖

```
skills/
├── loadSkillsDir.ts
│   ├── ../types/command.js              # Command 类型定义
│   ├── ../utils/frontmatterParser.js    # Frontmatter 解析
│   ├── ../utils/markdownConfigLoader.js # Markdown 文件加载
│   ├── ../utils/settings/constants.js   # 设置源常量
│   ├── ../utils/settings/types.js       # Hooks 类型
│   ├── ../utils/settings/managedPath.js # 托管路径
│   ├── ../utils/settings/pluginOnlyPolicy.js # 插件限制策略
│   ├── ../utils/argumentSubstitution.js # 参数替换
│   ├── ../utils/promptShellExecution.js # 提示词中的 shell 执行
│   ├── ../utils/effort.js               # Effort 级别
│   ├── ../utils/model/model.js          # 模型解析
│   ├── ../utils/envUtils.js             # 环境变量工具
│   ├── ../utils/git/gitignore.js        # Gitignore 检查
│   ├── ../utils/fsOperations.js         # FS 抽象
│   ├── ../utils/debug.js                # 调试日志
│   ├── ../utils/log.js                  # 错误日志
│   ├── ../utils/signal.js               # 信号系统
│   ├── ../services/analytics/index.js   # 分析事件
│   ├── ../services/tokenEstimation.js   # Token 估算
│   └── ../bootstrap/state.js            # 会话状态
├── bundledSkills.ts
│   ├── ../types/command.js
│   ├── ../Tool.js                       # ToolUseContext
│   ├── ../utils/debug.js
│   └── ../utils/permissions/filesystem.js # 技能根目录
└── mcpSkillBuilders.ts
    └── ./loadSkillsDir.js (types only)
```

### 5.2 外部依赖

| 包名 | 用途 |
|------|------|
| `ignore` | Gitignore 风格的路径匹配（条件技能） |
| `lodash-es/memoize.js` | 函数记忆化（缓存技能加载结果） |
| `chokidar` | 文件系统监控（技能变更检测） |
| `zod/v4` | 配置验证（settings schema） |

### 5.3 被调用方

| 模块 | 调用方式 | 用途 |
|------|----------|------|
| `src/commands.ts` | 直接导入 | 聚合所有命令来源 |
| `src/utils/skills/skillChangeDetector.ts` | 直接导入 | 监控技能文件变更 |
| `src/utils/analyzeContext.ts` | 直接导入 | 分析技能 Token 占用 |
| `src/tools/FileReadTool/*.ts` | 直接导入 | 文件操作时激活技能 |
| `src/tools/FileWriteTool/*.ts` | 直接导入 | 文件操作时激活技能 |
| `src/tools/FileEditTool/*.ts` | 直接导入 | 文件操作时激活技能 |
| `src/components/skills/SkillsMenu.tsx` | 直接导入 | 技能菜单 UI |
| `src/plugins/builtinPlugins.ts` | 直接导入 | 内置插件技能 |
| `src/commands/clear/caches.ts` | 直接导入 | 清除技能缓存 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 Bun FSWatcher 死锁问题

**风险**：Bun 的 `fs.watch()` 存在 PathWatcherManager 死锁（oven-sh/bun#27469），在关闭 watcher 时可能无限等待。

**缓解措施**：
- 使用 `chokidar` 的 stat 轮询模式（`usePolling: true`）
- 轮询间隔设为 2 秒（减少 stat 调用）

**改进建议**：
- 跟踪 Bun 上游修复进展，修复后切换回原生 FSWatcher
- 考虑使用 `fs.watchFile` 作为替代方案

#### 6.1.2 符号链接与去重

**风险**：同一技能可能通过不同路径（符号链接、重叠父目录）被多次加载。

**当前方案**：使用 `realpath` 解析为规范路径进行去重。

**边界情况**：
- 跨文件系统的符号链接可能解析失败
- 某些虚拟/容器/NFS 文件系统报告不可靠的 inode

#### 6.1.3 条件技能路径匹配

**风险**：`ignore` 库对绝对路径和相对路径的处理有差异。

**当前处理**：
- 将绝对路径转为相对于 cwd 的相对路径
- 跳过空字符串、`../` 开头的路径、跨驱动器路径

#### 6.1.4 MCP 技能安全

**风险**：MCP 技能来自远程服务器，可能包含恶意 shell 命令。

**安全措施**：
- MCP 技能的 markdown 内容不执行内联 shell 命令（`!`...``）
- `${CLAUDE_SKILL_DIR}` 对 MCP 技能无意义，不进行替换

### 6.2 性能边界

| 场景 | 边界 | 说明 |
|------|------|------|
| 技能数量 | 无硬性限制 | 但技能过多会影响 Token 计数性能 |
| 技能文件大小 | 无限制 | 大文件会占用更多上下文窗口 |
| 条件技能匹配 | O(N×M) | N=条件技能数，M=文件路径数 |
| 文件监控 | 深度 2 | 仅监控 `skill-name/SKILL.md` 格式 |
| 防抖延迟 | 300ms | 批量变更时的重载延迟 |

### 6.3 改进建议

#### 6.3.1 技能索引优化

**现状**：每次文件操作都遍历所有条件技能进行路径匹配。

**建议**：
- 构建倒排索引（路径模式 → 技能）
- 使用更高效的路径匹配算法（如 Radix Tree）

#### 6.3.2 技能缓存持久化

**现状**：技能缓存仅存在于内存，重启后需重新加载。

**建议**：
- 考虑磁盘缓存（如 SQLite）存储技能元数据
- 加速大项目的启动时间

#### 6.3.3 技能依赖管理

**现状**：技能之间无显式依赖关系。

**建议**：
- 支持 `depends-on` frontmatter 字段
- 自动加载依赖的技能

#### 6.3.4 技能版本控制

**现状**：`version` frontmatter 存在但无实际用途。

**建议**：
- 实现技能版本检查
- 支持技能自动更新

#### 6.3.5 技能测试框架

**现状**：无内置的技能测试机制。

**建议**：
- 提供技能测试 DSL
- 支持模拟工具调用和断言

#### 6.3.6 技能市场集成

**现状**：技能需手动安装到目录。

**建议**：
- 集成技能市场（marketplace）
- 支持 `claude skills install <name>` 命令

---

## 附录：关键数据结构

### Command 类型（简化）

```typescript
type PromptCommand = {
  type: 'prompt'
  name: string
  description: string
  source: SettingSource | 'builtin' | 'mcp' | 'plugin' | 'bundled'
  loadedFrom: 'commands_DEPRECATED' | 'skills' | 'plugin' | 'managed' | 'bundled' | 'mcp'
  
  // 可选元数据
  allowedTools?: string[]
  argNames?: string[]
  argumentHint?: string
  whenToUse?: string
  model?: string
  effort?: EffortValue
  paths?: string[]           // 条件技能路径模式
  context?: 'inline' | 'fork'
  agent?: string
  hooks?: HooksSettings
  skillRoot?: string
  
  // 运行时
  getPromptForCommand(args: string, context: ToolUseContext): Promise<ContentBlockParam[]>
}
```

### BundledSkillDefinition 类型

```typescript
type BundledSkillDefinition = {
  name: string
  description: string
  aliases?: string[]
  whenToUse?: string
  argumentHint?: string
  allowedTools?: string[]
  model?: string
  disableModelInvocation?: boolean
  userInvocable?: boolean
  isEnabled?: () => boolean
  hooks?: HooksSettings
  context?: 'inline' | 'fork'
  agent?: string
  files?: Record<string, string>  // 随技能提取的参考文件
  getPromptForCommand: (args: string, context: ToolUseContext) => Promise<ContentBlockParam[]>
}
```

---

*文档生成时间：2026-04-01*
*研究范围：src/skills 目录及其直接依赖*
