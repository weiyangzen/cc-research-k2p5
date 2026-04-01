# src/skills/bundled 目录研究文档

## 1. 场景与职责

`src/skills/bundled` 目录是 Claude Code CLI 的**内置技能（Bundled Skills）**模块，负责实现随 CLI 一起打包分发的核心斜杠命令（slash commands）。这些技能是 CLI 的核心功能扩展，与文件系统加载的用户技能（`~/.claude/skills/` 或 `.claude/skills/`）形成互补。

### 核心职责

1. **内置命令实现**：提供开箱即用的斜杠命令（如 `/batch`, `/simplify`, `/debug`, `/verify` 等）
2. **功能封装**：将复杂功能封装为可复用的技能单元，通过统一的 `registerBundledSkill` API 注册
3. **条件启用**：支持基于特性标志（feature flags）、用户类型（USER_TYPE）、环境变量的条件启用/禁用
4. **动态提示生成**：根据运行时上下文（当前目录、Git 状态、会话历史等）动态生成提示内容

### 与周边模块的关系

```
┌─────────────────────────────────────────────────────────────────┐
│                         CLI 启动流程                              │
├─────────────────────────────────────────────────────────────────┤
│  main.tsx                                                       │
│    ├── initBuiltinPlugins()        # 初始化内置插件              │
│    ├── initBundledSkills()         # ← 初始化内置技能（本目录）   │
│    └── setup() / getCommands()                                  │
│           └── getBundledSkills()   # 获取已注册的内置技能         │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      src/skills/bundled/index.ts                  │
│  - 注册所有内置技能                                              │
│  - 条件性注册（基于 feature flags）                               │
└─────────────────────────────────────────────────────────────────┘
                              │
              ┌───────────────┼───────────────┐
              ▼               ▼               ▼
┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐
│  bundledSkills.ts │ │ loadSkillsDir.ts │ │  各技能文件      │
│  - 技能注册API   │ │ - 文件系统技能   │ │  (batch.ts等)   │
│  - 文件提取逻辑  │ │ - 动态发现      │ │  - 提示生成     │
└─────────────────┘ └─────────────────┘ └─────────────────┘
```

---

## 2. 功能点目的

### 2.1 已实现的内置技能清单

| 技能文件 | 命令名 | 功能描述 | 启用条件 |
|---------|--------|---------|---------|
| `updateConfig.ts` | `update-config` | 修改 Claude Code 配置（settings.json、hooks） | 始终启用 |
| `keybindings.ts` | `keybindings-help` | 帮助用户自定义键盘快捷键 | 始终启用 |
| `verify.ts` | `verify` | 验证代码变更是否按预期工作（运行应用、测试等） | `USER_TYPE === 'ant'` |
| `debug.ts` | `debug` | 调试当前会话，读取 debug 日志 | 始终启用 |
| `loremIpsum.ts` | `lorem-ipsum` | 生成指定 token 数量的填充文本（测试用） | `USER_TYPE === 'ant'` |
| `skillify.ts` | `skillify` | 将当前会话的可重复流程捕获为技能 | `USER_TYPE === 'ant'` |
| `remember.ts` | `remember` | 审查 auto-memory 条目并建议晋升到 CLAUDE.md | `isAutoMemoryEnabled()` |
| `simplify.ts` | `simplify` | 审查变更代码的可复用性、质量和效率 | 始终启用 |
| `batch.ts` | `batch` | 大规模并行变更编排（5-30 个隔离 worktree agent） | 始终启用 |
| `stuck.ts` | `stuck` | 诊断卡住的 Claude Code 会话 | `USER_TYPE === 'ant'` |
| `loop.ts` | `loop` | 设置定期执行的提示/命令（cron） | `AGENT_TRIGGERS` feature flag |
| `scheduleRemoteAgents.ts` | `schedule` | 创建/管理远程定时 agent（云端执行） | `AGENT_TRIGGERS_REMOTE` flag |
| `claudeApi.ts` | `claude-api` | 帮助用户使用 Claude API / Anthropic SDK | `BUILDING_CLAUDE_APPS` flag |
| `claudeInChrome.ts` | `claude-in-chrome` | Chrome 浏览器自动化（通过 MCP） | `shouldAutoEnableClaudeInChrome()` |

### 2.2 各技能详细功能

#### `/batch` - 大规模并行变更
- **目的**：将大规模、可并行化的代码变更分解为 5-30 个独立工作单元
- **工作流程**：
  1. 研究阶段：进入 Plan Mode，分析变更范围
  2. 分解阶段：将工作拆分为独立的 git worktree 单元
  3. 执行阶段：并行启动多个 background agent（`isolation: "worktree"`）
  4. 跟踪阶段：渲染状态表格，跟踪每个单元的 PR 状态
- **关键约束**：必须在 git 仓库中运行

#### `/simplify` - 代码审查与清理
- **目的**：审查变更代码的质量、可复用性和效率
- **并行审查策略**：启动 3 个并行的 review agent：
  - **Agent 1**：代码复用审查（查找可替换的现有工具函数）
  - **Agent 2**：代码质量审查（冗余状态、参数膨胀、复制粘贴等）
  - **Agent 3**：效率审查（不必要的工作、错失的并发、热路径膨胀等）

#### `/claude-api` - Claude API 开发助手
- **目的**：帮助用户使用 Claude API 或 Anthropic SDK 构建应用
- **语言检测**：自动检测项目语言（Python/TypeScript/Java/Go/Ruby/C#/PHP）
- **动态文档**：根据检测到的语言内联相关文档（README、streaming、batches、tool-use 等）
- **内容来源**：`claudeApiContent.ts` 内联了 247KB 的 Markdown 文档

#### `/schedule` - 远程定时 Agent
- **目的**：在 Anthropic 云端创建定时执行的远程 agent
- **核心功能**：
  - 创建/更新/列出/立即运行 trigger
  - 支持 MCP connector 附加（Datadog、Slack 等）
  - 自动时区转换（用户本地时间 → UTC cron）
  - 环境管理（自动创建默认环境）
- **依赖**：需要 claude.ai OAuth 认证、远程环境

#### `/skillify` - 会话捕获为技能
- **目的**：将当前会话中的可重复流程转换为可复用的 SKILL.md
- **访谈流程**：
  1. 分析会话：识别可重复流程、输入参数、步骤
  2. 用户访谈（多轮 AskUserQuestion）：确认技能名称、目标、参数、执行方式
  3. 生成 SKILL.md：包含 frontmatter、步骤、成功标准
  4. 保存到指定位置（repo 或 personal）

---

## 3. 具体技术实现

### 3.1 技能注册机制

#### 核心类型定义（`bundledSkills.ts`）

```typescript
export type BundledSkillDefinition = {
  name: string                    // 命令名称（如 "batch"）
  description: string             // 命令描述
  aliases?: string[]              // 别名
  whenToUse?: string              // 使用场景说明
  argumentHint?: string           // 参数提示（如 "<instruction>"）
  allowedTools?: string[]         // 允许的工具列表
  model?: string                  // 指定模型
  disableModelInvocation?: boolean // 禁止模型自动调用
  userInvocable?: boolean         // 用户是否可手动调用
  isEnabled?: () => boolean       // 动态启用检查
  hooks?: HooksSettings           // 关联的 hooks
  context?: 'inline' | 'fork'     // 执行上下文
  agent?: string                  // fork 模式下使用的 agent 类型
  files?: Record<string, string>  // 参考文件（首次调用时提取到磁盘）
  getPromptForCommand: (args: string, context: ToolUseContext) => Promise<ContentBlockParam[]>
}
```

#### 注册流程

```typescript
// 1. 技能实现文件调用 registerBundledSkill
export function registerBatchSkill(): void {
  registerBundledSkill({
    name: 'batch',
    description: '...',
    // ... 其他配置
    async getPromptForCommand(args) {
      // 动态生成提示内容
      return [{ type: 'text', text: buildPrompt(instruction) }]
    },
  })
}

// 2. index.ts 在初始化时调用所有注册函数
export function initBundledSkills(): void {
  registerUpdateConfigSkill()
  registerKeybindingsSkill()
  registerVerifySkill()
  // ... 其他技能
  
  // 条件性注册（基于 feature flags）
  if (feature('AGENT_TRIGGERS')) {
    const { registerLoopSkill } = require('./loop.js')
    registerLoopSkill()
  }
}

// 3. main.tsx 启动时调用 initBundledSkills()
if (process.env.CLAUDE_CODE_ENTRYPOINT !== 'local-agent') {
  initBuiltinPlugins()
  initBundledSkills()
}
```

### 3.2 参考文件提取机制

对于包含 `files` 字段的技能（如 `verify`），首次调用时会将内联的文件内容提取到临时目录：

```typescript
// bundledSkills.ts
async function extractBundledSkillFiles(
  skillName: string,
  files: Record<string, string>,
): Promise<string | null> {
  const dir = getBundledSkillExtractDir(skillName)  // /tmp/claude-{uid}/bundled-skills/{VERSION}/{nonce}/{skillName}
  await writeSkillFiles(dir, files)
  return dir
}

// 安全写入：使用 O_NOFOLLOW | O_EXCL 防止 symlink 攻击
const SAFE_WRITE_FLAGS = process.platform === 'win32'
  ? 'wx'
  : fsConstants.O_WRONLY | fsConstants.O_CREAT | fsConstants.O_EXCL | O_NOFOLLOW

async function safeWriteFile(p: string, content: string): Promise<void> {
  const fh = await open(p, SAFE_WRITE_FLAGS, 0o600)
  try {
    await fh.writeFile(content, 'utf8')
  } finally {
    await fh.close()
  }
}
```

### 3.3 提示生成模式

#### 静态提示（`remember.ts`, `simplify.ts`）

```typescript
const SKILL_PROMPT = `# Memory Review
## Goal
...
## Steps
...`

async getPromptForCommand(args) {
  let prompt = SKILL_PROMPT
  if (args) {
    prompt += `\n## Additional context from user\n\n${args}`
  }
  return [{ type: 'text', text: prompt }]
}
```

#### 动态上下文提示（`skillify.ts`）

```typescript
async getPromptForCommand(args, context) {
  const sessionMemory = await getSessionMemoryContent()
  const userMessages = extractUserMessages(
    getMessagesAfterCompactBoundary(context.messages)
  )
  
  const prompt = SKILLIFY_PROMPT
    .replace('{{sessionMemory}}', sessionMemory)
    .replace('{{userMessages}}', userMessages.join('\n\n---\n\n'))
    .replace('{{userDescriptionBlock}}', userDescriptionBlock)
  
  return [{ type: 'text', text: prompt }]
}
```

#### 语言检测与文档内联（`claudeApi.ts`）

```typescript
const LANGUAGE_INDICATORS: Record<DetectedLanguage, string[]> = {
  python: ['.py', 'requirements.txt', 'pyproject.toml', ...],
  typescript: ['.ts', '.tsx', 'tsconfig.json', 'package.json'],
  // ...
}

async function detectLanguage(): Promise<DetectedLanguage | null> {
  const entries = await readdir(cwd)
  // 基于文件扩展名和配置文件检测语言
}

function buildPrompt(lang, args, content) {
  const filePaths = getFilesForLanguage(lang, content)
  const inlineReference = buildInlineReference(filePaths, content)
  // 组合提示：基础提示 + 阅读指南 + 内联文档 + 用户请求
}
```

### 3.4 条件启用机制

```typescript
// 1. 基于环境变量
export function registerLoremIpsumSkill(): void {
  if (process.env.USER_TYPE !== 'ant') {
    return  // ant 用户专用
  }
  registerBundledSkill({...})
}

// 2. 基于 feature flag（运行时检查）
export function registerLoopSkill(): void {
  registerBundledSkill({
    name: 'loop',
    isEnabled: isKairosCronEnabled,  // 每次调用时检查
    // ...
  })
}

// 3. 基于复杂条件（scheduleRemoteAgents.ts）
isEnabled: () =>
  getFeatureValue_CACHED_MAY_BE_STALE('tengu_surreal_dali', false) &&
  isPolicyAllowed('allow_remote_sessions')
```

### 3.5 关键数据结构

#### 技能命令统一接口（`src/types/command.ts`）

```typescript
export type PromptCommand = {
  type: 'prompt'
  progressMessage: string
  contentLength: number
  argNames?: string[]
  allowedTools?: string[]
  model?: string
  source: SettingSource | 'builtin' | 'mcp' | 'plugin' | 'bundled'
  hooks?: HooksSettings
  skillRoot?: string          // 技能资源根目录
  context?: 'inline' | 'fork'
  agent?: string
  effort?: EffortValue
  paths?: string[]            // 条件技能的路径模式
  getPromptForCommand(args: string, context: ToolUseContext): Promise<ContentBlockParam[]>
}
```

#### 内置技能与文件系统技能的对比

| 特性 | 内置技能（bundled） | 文件系统技能（skills dir） |
|-----|-------------------|-------------------------|
| 加载时机 | 启动时同步注册 | 按需异步加载 |
| 存储位置 | 编译进二进制 | `~/.claude/skills/` 或 `.claude/skills/` |
| 内容来源 | TypeScript 代码 + 内联 Markdown | SKILL.md 文件 |
| 动态更新 | 需要重新编译 | 实时更新 |
| 适用场景 | 核心功能、复杂逻辑 | 用户自定义、项目特定 |
| 参考文件 | 通过 `files` 字段内联 | 直接放在技能目录 |

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件结构

```
src/skills/
├── bundled/                          # 内置技能目录
│   ├── index.ts                      # 技能注册入口，initBundledSkills()
│   ├── batch.ts                      # /batch 命令
│   ├── claudeApi.ts                  # /claude-api 命令
│   ├── claudeApiContent.ts           # Claude API 文档内容（247KB）
│   ├── claudeInChrome.ts             # /claude-in-chrome 命令
│   ├── debug.ts                      # /debug 命令
│   ├── keybindings.ts                # /keybindings-help 命令
│   ├── loop.ts                       # /loop 命令
│   ├── loremIpsum.ts                 # /lorem-ipsum 命令
│   ├── remember.ts                   # /remember 命令
│   ├── scheduleRemoteAgents.ts       # /schedule 命令
│   ├── simplify.ts                   # /simplify 命令
│   ├── skillify.ts                   # /skillify 命令
│   ├── stuck.ts                      # /stuck 命令
│   ├── updateConfig.ts               # /update-config 命令
│   ├── verify.ts                     # /verify 命令
│   └── verifyContent.ts              # verify 技能内容
├── bundledSkills.ts                  # 内置技能注册 API
├── loadSkillsDir.ts                  # 文件系统技能加载
└── mcpSkillBuilders.ts               # MCP 技能构建器注册
```

### 4.2 关键代码路径

#### 启动注册路径

```
main.tsx:1925
  initBundledSkills()                    # src/skills/bundled/index.ts:24
    ├── registerUpdateConfigSkill()      # updateConfig.ts:445
    ├── registerKeybindingsSkill()       # keybindings.ts:292
    ├── registerVerifySkill()            # verify.ts:12
    ├── registerDebugSkill()             # debug.ts:12
    ├── registerLoremIpsumSkill()        # loremIpsum.ts:234
    ├── registerSkillifySkill()          # skillify.ts:158
    ├── registerRememberSkill()          # remember.ts:4
    ├── registerSimplifySkill()          # simplify.ts:55
    ├── registerBatchSkill()             # batch.ts:100
    ├── registerStuckSkill()             # stuck.ts:61
    └── 条件注册...
        ├── registerLoopSkill()          # loop.ts:74 (AGENT_TRIGGERS)
        ├── registerScheduleRemoteAgentsSkill()  # scheduleRemoteAgents.ts:324 (AGENT_TRIGGERS_REMOTE)
        ├── registerClaudeApiSkill()     # claudeApi.ts:180 (BUILDING_CLAUDE_APPS)
        ├── registerClaudeInChromeSkill() # claudeInChrome.ts:16 (shouldAutoEnableClaudeInChrome)
        └── registerRunSkillGeneratorSkill()  # (RUN_SKILL_GENERATOR)
```

#### 技能调用路径

```
用户输入 /batch migrate to TypeScript
        │
        ▼
commands.ts:375
  getBundledSkills()                     # bundledSkills.ts:106
    返回 bundledSkills 数组（启动时注册）
        │
        ▼
技能匹配（name === 'batch'）
        │
        ▼
执行 getPromptForCommand(args, context)  # batch.ts:110
    ├── 检查 git 仓库状态                 # getIsGit()
    ├── 构建动态提示                      # buildPrompt(instruction)
    └── 返回 ContentBlockParam[]
        │
        ▼
提示发送到模型，模型执行提示中的指令
```

#### 参考文件提取路径（以 verify 为例）

```
verify.ts:21
  files: SKILL_FILES                      # verifyContent.ts:10
    { 'examples/cli.md': ..., 'examples/server.md': ... }
        │
        ▼
bundledSkills.ts:53
  registerBundledSkill({ files })
    ├── 包装 getPromptForCommand         # 添加文件提取逻辑
    │       extractionPromise ??= extractBundledSkillFiles(name, files)
    │       const extractedDir = await extractionPromise
    │       return prependBaseDir(blocks, extractedDir)
    │
    └── 构建 Command 对象
            skillRoot: skillRoot          # 指向提取目录
        │
        ▼
首次调用 /verify 时
    ├── extractBundledSkillFiles()       # bundledSkills.ts:131
    │       dir = getBundledSkillExtractDir(name)
    │       await writeSkillFiles(dir, files)  # 安全写入
    │
    └── prependBaseDir()                 # bundledSkills.ts:208
            在提示前添加: "Base directory for this skill: {dir}\n\n"
```

### 4.3 安全关键代码

#### 文件提取安全（`bundledSkills.ts:169-193`）

```typescript
// 防御预创建 symlink 攻击：
// 1. 使用 per-process nonce 路径（getBundledSkillsRoot 包含随机数）
// 2. 显式 0o700/0o600 模式，即使 umask=0 也保持仅所有者可访问
// 3. O_NOFOLLOW | O_EXCL：拒绝跟随 symlink，文件已存在时失败

const O_NOFOLLOW = fsConstants.O_NOFOLLOW ?? 0
const SAFE_WRITE_FLAGS = process.platform === 'win32'
  ? 'wx'
  : fsConstants.O_WRONLY | fsConstants.O_CREAT | fsConstants.O_EXCL | O_NOFOLLOW

async function safeWriteFile(p: string, content: string): Promise<void> {
  const fh = await open(p, SAFE_WRITE_FLAGS, 0o600)
  // ...
}
```

#### 路径遍历防护（`bundledSkills.ts:196-206`）

```typescript
function resolveSkillFilePath(baseDir: string, relPath: string): string {
  const normalized = normalize(relPath)
  if (
    isAbsolute(normalized) ||
    normalized.split(pathSep).includes('..') ||
    normalized.split('/').includes('..')
  ) {
    throw new Error(`bundled skill file path escapes skill dir: ${relPath}`)
  }
  return join(baseDir, normalized)
}
```

---

## 5. 依赖与外部交互

### 5.1 模块依赖图

```
src/skills/bundled/*.ts
        │
        ├──► ../bundledSkills.ts          # 注册 API
        │         ├──► ../../types/command.ts
        │         ├──► ../../utils/permissions/filesystem.ts  # getBundledSkillsRoot
        │         └──► ../../utils/debug.ts
        │
        ├──► ../../tools/*/constants.js   # 工具名称常量
        │         ├── AgentTool/constants.js
        │         ├── AskUserQuestionTool/prompt.js
        │         ├── EnterPlanModeTool/constants.js
        │         ├── ExitPlanModeTool/constants.js
        │         ├── ScheduleCronTool/prompt.js
        │         ├── RemoteTriggerTool/prompt.js
        │         └── SkillTool/constants.js
        │
        ├──► ../../utils/*                # 各种工具函数
        │         ├── git.ts              # getIsGit, getRemoteUrl
        │         ├── debug.ts            # enableDebugLogging, getDebugLogPath
        │         ├── claudeInChrome/setup.ts
        │         ├── argumentSubstitution.ts
        │         ├── settings/types.ts   # HooksSettings
        │         └── ...
        │
        ├──► ../../services/*             # 服务层
        │         ├── SessionMemory/sessionMemoryUtils.ts  # skillify
        │         ├── analytics/growthbook.ts              # feature flags
        │         ├── mcp/types.ts                         # MCP connectors
        │         └── policyLimits/index.ts                # 策略检查
        │
        └──► 外部依赖
                  ├── @anthropic-ai/sdk/resources/index.mjs  # ContentBlockParam
                  └── @ant/claude-for-chrome-mcp             # BROWSER_TOOLS
```

### 5.2 关键外部依赖

| 依赖 | 用途 | 相关技能 |
|-----|------|---------|
| `@anthropic-ai/sdk/resources/index.mjs` | `ContentBlockParam` 类型 | 所有技能 |
| `@ant/claude-for-chrome-mcp` | `BROWSER_TOOLS` 常量 | `claudeInChrome.ts` |
| `bun:bundle` | `feature()` 特性标志检查 | `index.ts` |
| `zod/v4` | `toJSONSchema` | `updateConfig.ts` |
| `ignore` | gitignore 风格路径匹配 | `loadSkillsDir.ts` |

### 5.3 运行时环境依赖

| 环境变量/条件 | 影响 | 相关技能 |
|-------------|------|---------|
| `USER_TYPE === 'ant'` | 启用 ant 专用技能 | `verify`, `lorem-ipsum`, `skillify`, `stuck` |
| `feature('AGENT_TRIGGERS')` | 启用 `/loop` | `loop.ts` |
| `feature('AGENT_TRIGGERS_REMOTE')` | 启用 `/schedule` | `scheduleRemoteAgents.ts` |
| `feature('BUILDING_CLAUDE_APPS')` | 启用 `/claude-api` | `claudeApi.ts` |
| `feature('KAIROS')` / `feature('KAIROS_DREAM')` | 启用 `/dream` | `index.ts` |
| `feature('REVIEW_ARTIFACT')` | 启用 `/hunter` | `index.ts` |
| `shouldAutoEnableClaudeInChrome()` | 启用 `/claude-in-chrome` | `claudeInChrome.ts` |
| `isAutoMemoryEnabled()` | 启用 `/remember` | `remember.ts` |
| `isKairosCronEnabled()` | `/loop` 可用性检查 | `loop.ts` |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 安全风险

1. **文件提取的 symlink 攻击**
   - **风险**：攻击者可能预创建 symlink 指向敏感文件，导致技能文件写入到非预期位置
   - **现有防护**：
     - Per-process nonce 路径（随机数）
     - `O_NOFOLLOW | O_EXCL` 标志拒绝跟随 symlink
     - 严格的 0o700/0o600 文件权限
   - **建议**：定期审计文件提取逻辑，特别是 Bun/Node 升级后

2. **路径遍历**
   - **风险**：`files` 字段中的恶意路径可能逃逸技能目录
   - **现有防护**：`resolveSkillFilePath` 函数检查 `..` 和绝对路径
   - **建议**：考虑使用 `path.resolve` + `startsWith` 进行更严格的校验

3. **动态导入的安全性**
   - **风险**：`claudeApi.ts` 使用 `await import('./claudeApiContent.js')` 延迟加载 247KB 内容
   - **现状**：路径是硬编码的，不存在用户控制的风险
   - **建议**：确保永远不要使用用户输入构造动态导入路径

#### 功能风险

1. **内存占用**
   - **风险**：`claudeApiContent.ts` 内联 247KB 文档，即使不使用也占用内存
   - **缓解**：使用动态导入，仅在 `/claude-api` 调用时加载
   - **改进建议**：考虑将大型内容拆分为更细的粒度，按需加载子集

2. **Feature Flag 一致性**
   - **风险**：`index.ts` 在启动时检查 feature flag，但某些技能（如 `loop`）使用 `isEnabled` 回调进行运行时检查
   - **潜在问题**：启动时和运行时的 flag 值可能不一致（尽管 GrowthBook 值通常是静态的）
   - **建议**：统一使用 `isEnabled` 回调进行运行时检查，避免启动时条件注册

3. **错误处理**
   - **风险**：`scheduleRemoteAgents.ts` 中的多个异步操作（fetchEnvironments、createDefaultCloudEnvironment）有各自的错误处理，但可能遗漏边界情况
   - **建议**：增加更详细的错误分类和用户友好的错误消息

### 6.2 边界情况

1. **参考文件提取失败**
   - 当磁盘满或权限问题时，`extractBundledSkillFiles` 返回 `null`
   - 技能继续工作，但没有 base-directory 前缀，模型无法读取参考文件
   - **日志**：通过 `logForDebugging` 记录失败原因

2. **并发调用**
   - 使用 `extractionPromise` memoization 确保并发调用不会重复写入
   - 所有调用者等待同一个 extraction promise

3. **Windows 兼容性**
   - `safeWriteFile` 使用 `'wx'` 标志（字符串）而非数值标志，避免 Windows 上的 `EINVAL`
   - 路径处理使用 `normalize` 和 `pathSep` 处理不同分隔符

### 6.3 改进建议

#### 架构改进

1. **技能元数据分离**
   - **现状**：技能名称、描述、启用条件分散在各技能文件的 `registerBundledSkill` 调用中
   - **建议**：考虑将元数据（名称、描述、aliases、isEnabled）与实现（getPromptForCommand）分离
   - **好处**：便于生成技能文档、自动化测试、IDE 自动完成

2. **统一的条件启用机制**
   - **现状**：部分技能在 `initBundledSkills` 中条件注册，部分使用 `isEnabled` 回调
   - **建议**：统一使用 `isEnabled` 回调，简化启动逻辑
   - **注意**：需要确保 `isEnabled` 检查的性能（避免阻塞启动）

3. **技能版本控制**
   - **现状**：技能与 CLI 版本绑定，无法独立更新
   - **建议**：考虑支持技能的热更新机制，或至少支持技能版本标记

#### 代码质量改进

1. **提示模板类型安全**
   - **现状**：提示模板使用字符串拼接和 `replace`，容易出现拼写错误
   - **建议**：考虑使用模板字面量类型或专门的模板引擎，在编译时检查占位符

2. **测试覆盖**
   - **建议**：为各技能的 `getPromptForCommand` 添加单元测试，验证：
     - 提示内容包含关键指令
     - 参数正确处理
     - 边界情况（空参数、无效参数）

3. **文档生成**
   - **建议**：从技能元数据自动生成用户文档，避免文档与实现不同步

#### 性能改进

1. **延迟加载优化**
   - **现状**：`claudeApiContent.ts` 已使用动态导入，但 `verifyContent.ts` 是同步导入
   - **建议**：评估 `verifyContent.ts` 的大小，如果较大也改为动态导入

2. **缓存策略**
   - **现状**：`detectLanguage` 在每次 `/claude-api` 调用时重新读取目录
   - **建议**：考虑缓存语言检测结果（在会话期间项目语言通常不变）

### 6.4 监控与可观测性

1. **技能使用统计**
   - **建议**：添加技能调用次数、延迟、成功率的指标
   - **用途**：识别热门技能、发现性能问题、指导功能优化

2. **错误追踪**
   - **现状**：错误通过 `logForDebugging` 记录
   - **建议**：关键错误（如文件提取失败）考虑上报到遥测系统

---

## 附录：关键代码片段

### A.1 技能注册模板

```typescript
import { registerBundledSkill } from '../bundledSkills.js'

export function registerXxxSkill(): void {
  // 可选：条件注册
  if (process.env.USER_TYPE !== 'ant') {
    return
  }
  
  registerBundledSkill({
    name: 'xxx',
    description: 'One-line description',
    whenToUse: 'Detailed usage scenarios...',
    argumentHint: '[optional-args]',
    allowedTools: ['Read', 'Grep'],  // 限制可用工具
    userInvocable: true,
    disableModelInvocation: false,
    isEnabled: () => checkFeatureFlag(),  // 可选：动态启用
    
    // 可选：参考文件（首次调用时提取到磁盘）
    files: {
      'template.md': '# Template content...',
    },
    
    async getPromptForCommand(args, context) {
      // 动态生成提示内容
      const prompt = buildPrompt(args)
      return [{ type: 'text', text: prompt }]
    },
  })
}
```

### A.2 启动时注册顺序

```typescript
// src/skills/bundled/index.ts
export function initBundledSkills(): void {
  // 始终启用的核心技能
  registerUpdateConfigSkill()
  registerKeybindingsSkill()
  registerVerifySkill()
  registerDebugSkill()
  registerLoremIpsumSkill()
  registerSkillifySkill()
  registerRememberSkill()
  registerSimplifySkill()
  registerBatchSkill()
  registerStuckSkill()
  
  // 特性标志控制的技能
  if (feature('KAIROS') || feature('KAIROS_DREAM')) {
    const { registerDreamSkill } = require('./dream.js')
    registerDreamSkill()
  }
  
  if (feature('AGENT_TRIGGERS')) {
    const { registerLoopSkill } = require('./loop.js')
    registerLoopSkill()
  }
  
  // ... 其他条件技能
}
```

### A.3 安全文件提取流程

```typescript
// 1. 获取带 nonce 的提取目录
const dir = join(getClaudeTempDir(), 'bundled-skills', MACRO.VERSION, nonce, skillName)

// 2. 创建父目录（0o700 权限）
await mkdir(parent, { recursive: true, mode: 0o700 })

// 3. 安全写入（O_NOFOLLOW | O_EXCL | 0o600）
const fh = await open(path, SAFE_WRITE_FLAGS, 0o600)
await fh.writeFile(content, 'utf8')
await fh.close()

// 4. 在提示前添加基础目录信息
return [{ 
  type: 'text', 
  text: `Base directory for this skill: ${dir}\n\n${originalPrompt}` 
}]
```

---

*文档生成时间：2026-04-01*
*研究范围：src/skills/bundled/*, src/skills/bundledSkills.ts, src/skills/loadSkillsDir.ts, src/commands.ts, src/main.tsx*
