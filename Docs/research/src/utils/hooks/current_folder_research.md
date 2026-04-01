# 研究文档：src/utils/hooks

> 研究范围：代码、脚本、配置、测试及必要实现上下文  
> 生成时间：2026-04-01  
> 执行器：kimi (k2p5)

---

## 1. 场景与职责

`src/utils/hooks` 是 Claude Code 的 **Hook 执行与治理子系统**，负责在会话生命周期、工具调用、用户输入、文件变更等关键节点触发用户或系统定义的可扩展逻辑。该目录不直接暴露给终端用户，而是作为 `src/utils/hooks.ts`（主执行器）的实现支撑层，共同构成完整的 Hook 架构。

### 1.1 核心职责

| 职责 | 说明 |
|------|------|
| **Hook 执行引擎** | 支持 6 种 Hook 类型（command / prompt / agent / http / callback / function）的并行执行、超时控制、结果聚合 |
| **生命周期事件广播** | 覆盖 27 种 HookEvent（PreToolUse、PostToolUse、Stop、SessionStart、FileChanged 等） |
| **异步 Hook 治理** | 对声明 `async: true` 或 `asyncRewake: true` 的命令 Hook 进行后台化注册、进度轮询、结果回收 |
| **会话级 Hook 管理** | 通过 `sessionHooks.ts` 为子 Agent、Skill、前端 matter 提供临时的内存级 Hook 注册与隔离 |
| **文件变更监听** | 通过 `fileChangedWatcher.ts` 基于 `chokidar` 动态监视 `.envrc`、`.env` 等文件，触发 CwdChanged / FileChanged Hook |
| **安全与合规** | SSRF 防护（`ssrfGuard.ts`）、HTTP Hook 域名白名单、环境变量插值限制、Workspace Trust 前置校验 |
| **Skill 自改进** | 通过 `skillImprovement.ts` 在后台分析用户反馈并自动重写 Skill 定义文件 |

### 1.2 在系统中的位置

- **上游调用方**：`src/utils/hooks.ts`（主执行器）、`src/query.ts`（PostSampling）、`src/setup.ts`（初始化文件监听）、`src/tools/AgentTool/runAgent.ts`（注册 Agent frontmatter hooks）、`src/tools/SkillTool/SkillTool.ts`（注册 Skill hooks）、`src/main.tsx`（初始化 Skill 改进）
- **下游依赖**：`src/utils/ShellCommand.ts`（子进程封装）、`src/services/api/claude.ts`（LLM 查询）、`src/state/AppState.tsx`（会话状态）、`src/utils/settings/settings.ts`（配置源）

---

## 2. 功能点目的

### 2.1 按文件划分的功能矩阵

| 文件 | 功能目的 | 关键能力 |
|------|----------|----------|
| `AsyncHookRegistry.ts` | 异步 Hook 进程治理 | 注册后台进程、定时轮询 stdout、回收结果、清理资源 |
| `apiQueryHookHelper.ts` | 封装面向 LLM 的 API 查询 Hook 工厂 | 统一构造 messages、systemPrompt、工具调用、结果解析 |
| `execAgentHook.ts` | 执行 `agent` 类型 Hook | 启动多轮 LLM 子代理，最多 50 轮，强制结构化输出（SyntheticOutputTool） |
| `execHttpHook.ts` | 执行 `http` 类型 Hook | axios POST、沙箱代理路由、URL 白名单、环境变量插值、SSRF 跳过代理场景 |
| `execPromptHook.ts` | 执行 `prompt` 类型 Hook | 单轮 LLM 查询，JSON Schema 约束输出，阻塞/非阻塞结果判定 |
| `fileChangedWatcher.ts` | 文件系统监听与 Env Hook 触发 | chokidar 动态路径管理、CwdChanged / FileChanged 联动、通知回调 |
| `hookEvents.ts` | Hook 执行事件广播 | started / progress / response 三类事件，支持 SDK 消费与 pending 事件缓冲（上限 100） |
| `hookHelpers.ts` | 通用辅助函数 | `$ARGUMENTS` 替换、StructuredOutputTool 构造、结构化输出强制 enforcement |
| `hooksConfigManager.ts` | Hook 事件元数据与分组 | 27 种事件的描述、matcher 元数据、按 event + matcher 分组排序 |
| `hooksConfigSnapshot.ts` | 配置快照与权限策略 | 启动时捕获 allowed sources、支持 `allowManagedHooksOnly` / `disableAllHooks` 策略 |
| `hooksSettings.ts` | Hook 设置聚合与去重 | 合并 user/project/local/policy/session/plugin 源、按 source priority 排序 matcher |
| `postSamplingHooks.ts` | 后采样 Hook 注册器 | 内部 API，模型采样完成后执行，用于 Skill 改进等场景 |
| `registerFrontmatterHooks.ts` | Agent frontmatter Hook 注册 | 将 Agent 定义的 hooks 转为 session hooks，Stop → SubagentStop 自动转换 |
| `registerSkillHooks.ts` | Skill frontmatter Hook 注册 | 支持 `once: true` 一次性 Hook，执行成功后自动移除 |
| `sessionHooks.ts` | 会话级 Hook 存储与操作 | Map 结构避免 React 状态监听风暴，支持 command / function hook 的增删查 |
| `skillImprovement.ts` | Skill 自动改进 | 每 5 条用户消息触发一次分类器，检测用户偏好并异步重写 `SKILL.md` |
| `ssrfGuard.ts` | HTTP Hook 的 SSRF 防护 | DNS 解析后 IP 校验，阻断私有/链路本地地址，允许 loopback |

### 2.2 Hook 类型语义

- **command**：本地 shell 命令（bash / powershell），通过 `child_process.spawn` 执行，stdin 注入 JSON 输入
- **prompt**：单轮 LLM 查询，用于轻量级条件验证
- **agent**：多轮 LLM 子代理，可调用工具验证复杂停止条件
- **http**：HTTP POST 到外部端点，返回 JSON 响应
- **callback**：TypeScript 回调，供 SDK / 插件 / 内部系统使用
- **function**：内存函数回调，仅存在于 session hooks，用于结构化输出强制等运行时校验

---

## 3. 具体技术实现

### 3.1 Hook 执行主流程（以 `src/utils/hooks.ts` 为入口）

```
调用方（如 executePreToolHooks）
    │
    ▼
createBaseHookInput ──► getMatchingHooks ──► executeHooks
                                                  │
                    ┌─────────────────────────────┼─────────────────────────────┐
                    ▼                             ▼                             ▼
            execCommandHook               execPromptHook                  execHttpHook
            (spawn + stdout)              (queryModelWithoutStreaming)    (axios.post)
                    │                             │                             │
                    ▼                             ▼                             ▼
            parseHookOutput               hookResponseSchema              parseHttpHookOutput
            (JSON / plainText)            (Zod safeParse)                 (Zod validation)
                    │                             │                             │
                    ▼                             ▼                             ▼
            processHookJSONOutput           yield HookResult                yield HookResult
            (decision / permission /
             additionalContext / ...)
```

### 3.2 异步 Hook 后台化机制（`AsyncHookRegistry.ts`）

当命令 Hook 在配置中声明 `async: true` 或在运行时 stdout 首行输出 `{"async": true}` 时，系统将其后台化：

1. **注册**：`registerPendingAsyncHook` 将 `ShellCommand` 存入全局 `Map<string, PendingAsyncHook>`
2. **进度轮询**：`startHookProgressInterval` 每秒读取 `taskOutput.getStdout() / getStderr()`，通过 `hookEvents.ts` 广播 progress 事件
3. **结果回收**：`checkForAsyncHookResponses` 在 REPL 主循环中被周期性调用，扫描已完成进程，解析 stdout 中首个非 `{"async": ...}` 的 JSON 行作为同步响应
4. **清理**：`finalizeHook` 停止轮询、调用 `shellCommand.cleanup()`、广播 response 事件；`SessionStart` 完成后会触发 `invalidateSessionEnvCache()`

**关键数据结构**（`AsyncHookRegistry.ts:12-25`）：

```typescript
export type PendingAsyncHook = {
  processId: string
  hookId: string
  hookName: string
  hookEvent: HookEvent | 'StatusLine' | 'FileSuggestion'
  toolName?: string
  pluginId?: string
  startTime: number
  timeout: number
  command: string
  responseAttachmentSent: boolean
  shellCommand?: ShellCommand
  stopProgressInterval: () => void
}
```

### 3.3 命令 Hook 的跨平台 Shell 执行（`execCommandHook`）

`src/utils/hooks.ts:747-1335` 实现了复杂的跨平台子进程管理：

- **Shell 选择**：`hook.shell ?? DEFAULT_HOOK_SHELL`（默认 `bash`），支持 `powershell`
- **Windows 路径转换**：非 PowerShell 场景下，通过 `windowsPathToPosixPath` 将 `C:\Users\foo` 转为 `/c/Users/foo`，适配 Git Bash
- **环境变量注入**：
  - `CLAUDE_PROJECT_DIR`：稳定项目根目录
  - `CLAUDE_PLUGIN_ROOT` / `CLAUDE_PLUGIN_DATA`：插件根目录与数据目录
  - `CLAUDE_PLUGIN_OPTION_*`：插件用户配置选项
  - `CLAUDE_ENV_FILE`：SessionStart / Setup / CwdChanged / FileChanged 事件专用，Hook 可向该文件写入 bash export，后续 BashTool 自动注入
- **PowerShell 路径**：显式 `spawn(pwshPath, ['-NoProfile', '-NonInteractive', '-Command', cmd])`，不使用 `shell: true`
- **Bash 路径**：`spawn(finalCommand, [], { shell: isWindows ? findGitBashPath() : true })`
- **Prompt 协议**：若 Hook 输出符合 `promptRequestSchema`，系统会拦截并向子进程 stdin 写入用户选择结果（`PromptResponse`），实现交互式命令 Hook

### 3.4 HTTP Hook 安全模型（`execHttpHook.ts` + `ssrfGuard.ts`）

#### 3.4.1 URL 白名单

`getHttpHookPolicy` 从合并配置中读取 `allowedHttpHookUrls`：
- `undefined`：无限制
- `[]`：全部阻断
- 非空数组：Hook URL 必须匹配至少一个通配符模式（`*` 语义）

#### 3.4.2 环境变量插值

Header 值支持 `$VAR_NAME` 和 `${VAR_NAME}` 插值，但仅限 `hook.allowedEnvVars` 与全局 `httpHookAllowedEnvVars` 的交集。未授权变量被替换为空字符串，且结果经过 `sanitizeHeaderValue` 去除 `\r\n\x00` 防止 CRLF 注入。

#### 3.4.3 SSRF 防护

`ssrfGuardedLookup` 作为 axios 的 `lookup` 选项：
- 对 hostname 做 DNS 解析（`dns.lookup(..., { all: true })`）
- 对每个解析结果调用 `isBlockedAddress`
- **阻断的 IPv4 段**：`0.0.0.0/8`、`10.0.0.0/8`、`100.64.0.0/10`、`169.254.0.0/16`、`172.16.0.0/12`、`192.168.0.0/16`
- **允许的 IPv4 段**：`127.0.0.0/8`（本地开发）
- **阻断的 IPv6 段**：`::`、`fc00::/7`、`fe80::/10`
- **IPv4-mapped IPv6**：通过 `expandIPv6Groups` + `extractMappedIPv4` 展开后回退到 v4 检查，防止 `::ffff:169.254.169.254` 绕过

**代理场景绕过 SSRF**：当沙箱网络代理或环境变量代理（`HTTP_PROXY`/`HTTPS_PROXY`）生效时，axios 使用代理的 `lookup`，此时跳过 `ssrfGuardedLookup`，避免误阻断企业内网代理。

### 3.5 Session Hook 的内存存储模型（`sessionHooks.ts`）

为避免高并发工作流（如 `parallel()` 启动 N 个 schema-mode agent）中每次 `addFunctionHook` 都触发 React 状态监听器风暴，`sessionHooks.ts` 使用 `Map` 而非 `Record`：

```typescript
export type SessionHooksState = Map<string, SessionStore>
```

`addHookToSession` 直接 `prev.sessionHooks.set(sessionId, { hooks: newHooks })` 并返回 `prev`，使 `store.ts` 的 `Object.is(next, prev)` 短路，跳过监听器通知。这是有意的设计决策（见文件内注释 L55-61）。

**Function Hook 结构**：

```typescript
export type FunctionHook = {
  type: 'function'
  id?: string
  timeout?: number
  callback: FunctionHookCallback  // (messages: Message[], signal?: AbortSignal) => boolean | Promise<boolean>
  errorMessage: string
  statusMessage?: string
}
```

### 3.6 Agent Hook 的多轮执行（`execAgentHook.ts`）

Agent Hook 用于验证复杂停止条件（如"检查计划是否已执行"）：

1. **子代理隔离**：创建独立 `hookAgentId`，修改 `toolUseContext.agentId` 和权限上下文（`mode: 'dontAsk'`）
2. **工具过滤**：移除父上下文的 `SyntheticOutputTool` 避免 schema 冲突，再注入本 Hook 专用的结构化输出工具；同时过滤 `ALL_AGENT_DISALLOWED_TOOLS` 防止子代理进入计划模式或递归 spawn
3. **结构化输出强制**：通过 `registerStructuredOutputEnforcement` 注册 Stop function hook，若子代理未调用 SyntheticOutputTool 则自动提示
4. **轮次限制**：`MAX_AGENT_TURNS = 50`，超限后 `hookAbortController.abort()`
5. **结果解析**：从 attachment 中提取 `structured_output` 数据，校验 `hookResponseSchema`（`{ ok: boolean, reason?: string }`）

### 3.7 Skill 改进流水线（`skillImprovement.ts`）

1. **触发条件**：`initSkillImprovement()` 在 `SKILL_IMPROVEMENT` feature flag 与 `tengu_copper_panda` growthbook 开关同时开启时生效
2. **注册方式**：通过 `registerPostSamplingHook` 挂载到主查询循环的采样后阶段
3. **运行频率**：每 `TURN_BATCH_SIZE = 5` 条用户消息触发一次
4. **分类阶段**：调用 `queryModelWithoutStreaming`，分析最近消息是否包含对 Skill 的偏好/修正/补充请求
5. **应用阶段**：`applySkillImprovement` 读取 `.claude/skills/<name>/SKILL.md`，再次调用 LLM 将改进点融入原文，要求保留 frontmatter，输出包裹在 `<updated_file>` 标签中

---

## 4. 关键代码路径与文件引用

### 4.1 核心执行链路

| 阶段 | 文件 | 函数/类 | 行号范围 |
|------|------|---------|----------|
| 入口分发 | `src/utils/hooks.ts` | `executeHooks` | 1952-2972 |
| 命令执行 | `src/utils/hooks.ts` | `execCommandHook` | 747-1335 |
| Prompt 执行 | `src/utils/hooks/execPromptHook.ts` | `execPromptHook` | 21-211 |
| Agent 执行 | `src/utils/hooks/execAgentHook.ts` | `execAgentHook` | 36-339 |
| HTTP 执行 | `src/utils/hooks/execHttpHook.ts` | `execHttpHook` | 123-242 |
| 异步治理 | `src/utils/hooks/AsyncHookRegistry.ts` | `registerPendingAsyncHook` / `checkForAsyncHookResponses` | 30-267 |
| 事件广播 | `src/utils/hooks/hookEvents.ts` | `emitHookStarted` / `emitHookProgress` / `emitHookResponse` | 93-177 |

### 4.2 配置与匹配链路

| 阶段 | 文件 | 函数 | 行号范围 |
|------|------|------|----------|
| 快照捕获 | `src/utils/hooks/hooksConfigSnapshot.ts` | `captureHooksConfigSnapshot` | 95-97 |
| 权限策略 | `src/utils/hooks/hooksConfigSnapshot.ts` | `shouldAllowManagedHooksOnly` / `shouldDisableAllHooksIncludingManaged` | 62-88 |
| 设置聚合 | `src/utils/hooks/hooksSettings.ts` | `getAllHooks` | 92-161 |
| 事件分组 | `src/utils/hooks/hooksConfigManager.ts` | `groupHooksByEventAndMatcher` | 270-365 |
| 匹配查询 | `src/utils/hooks.ts` | `getMatchingHooks` | 1603-1874 |
| 模式匹配 | `src/utils/hooks.ts` | `matchesPattern` | 1346-1381 |

### 4.3 文件监听链路

| 阶段 | 文件 | 函数 | 行号范围 |
|------|------|------|----------|
| 初始化 | `src/utils/hooks/fileChangedWatcher.ts` | `initializeFileChangedWatcher` | 28-46 |
| Cwd 变更 | `src/utils/hooks/fileChangedWatcher.ts` | `onCwdChangedForHooks` | 133-175 |
| 路径更新 | `src/utils/hooks/fileChangedWatcher.ts` | `updateWatchPaths` / `restartWatching` | 108-131 |

### 4.4 Session Hook 管理链路

| 阶段 | 文件 | 函数 | 行号范围 |
|------|------|------|----------|
| 添加 | `src/utils/hooks/sessionHooks.ts` | `addSessionHook` / `addFunctionHook` | 68-115 |
| 移除 | `src/utils/hooks/sessionHooks.ts` | `removeSessionHook` / `removeFunctionHook` | 120-162 |
| 查询 | `src/utils/hooks/sessionHooks.ts` | `getSessionHooks` / `getSessionFunctionHooks` | 302-392 |
| 清理 | `src/utils/hooks/sessionHooks.ts` | `clearSessionHooks` | 437-447 |
| Agent 注册 | `src/utils/hooks/registerFrontmatterHooks.ts` | `registerFrontmatterHooks` | 18-67 |
| Skill 注册 | `src/utils/hooks/registerSkillHooks.ts` | `registerSkillHooks` | 20-64 |

### 4.5 安全相关链路

| 阶段 | 文件 | 函数 | 行号范围 |
|------|------|------|----------|
| SSRF IP 检查 | `src/utils/hooks/ssrfGuard.ts` | `isBlockedAddress` / `ssrfGuardedLookup` | 42-283 |
| HTTP 策略 | `src/utils/hooks/execHttpHook.ts` | `getHttpHookPolicy` / `interpolateEnvVars` | 49-108 |
| Trust 校验 | `src/utils/hooks.ts` | `shouldSkipHookDueToTrust` | 286-296 |

---

## 5. 依赖与外部交互

### 5.1 直接依赖的模块/库

| 依赖 | 用途 |
|------|------|
| `chokidar` | `fileChangedWatcher.ts` 的文件系统事件监听 |
| `axios` | `execHttpHook.ts` 的 HTTP 请求 |
| `zod/v4` | `hookHelpers.ts`、`src/types/hooks.ts` 的 schema 校验 |
| `child_process` | `src/utils/hooks.ts` 的 `spawn` |
| `dns` / `net` | `ssrfGuard.ts` 的 DNS 解析与 IP 校验 |
| `lodash-es/memoize.js` | `hooksConfigManager.ts` 的元数据缓存 |

### 5.2 项目内部关键依赖

| 模块 | 交互方式 |
|------|----------|
| `src/utils/ShellCommand.ts` | `wrapSpawn` 封装子进程，提供 `result`、`taskOutput`、`cleanup`、`kill`、`background` 能力 |
| `src/utils/task/TaskOutput.ts` | 命令 Hook 的 stdout/stderr 内存缓冲区 |
| `src/services/api/claude.ts` | `queryModelWithoutStreaming` 供 prompt / agent / skillImprovement Hook 调用 |
| `src/query.ts` | 主查询循环，调用 `executePostSamplingHooks` |
| `src/state/AppState.tsx` / `src/state/AppStateStore.ts` | `sessionHooks` 作为 `AppState` 的字段存储 |
| `src/utils/settings/settings.ts` | 读取 user/project/local/policy 配置源 |
| `src/utils/sessionEnvironment.ts` | `getHookEnvFilePath` / `invalidateSessionEnvCache` / `clearCwdEnvFiles` |
| `src/utils/sandbox/sandbox-adapter.js` | `SandboxManager` 为 HTTP Hook 提供网络代理端口 |
| `src/tools/SyntheticOutputTool/SyntheticOutputTool.ts` | Agent Hook 强制结构化输出的工具定义 |

### 5.3 配置源优先级

`hooksSettings.ts:230-271` 定义了 matcher 的 source priority：

1. `userSettings`
2. `projectSettings`
3. `localSettings`
4. `policySettings`
5. `pluginHook` / `builtinHook`（最低优先级，固定值 999）

去重键 `hookDedupKey` 使用 `\0` 分隔符，将 `pluginRoot` / `skillRoot` 纳入命名空间，防止不同插件的同名模板命令被误去重。

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 位置 | 说明 |
|------|------|------|
| **Workspace Trust 绕过历史漏洞** | `src/utils/hooks.ts:286-296` | 早期 SessionEnd / SubagentStop 在 Trust 弹窗前执行，现已统一前置校验，但未来新增事件需确保走 `executeHooks` / `executeHooksOutsideREPL` |
| **PowerShell 环境变量文件不兼容** | `src/utils/hooks.ts:917-926` | `CLAUDE_ENV_FILE` 仅对 bash 写入，PowerShell Hook 无法通过该机制向 BashTool 注入环境变量 |
| **Agent Hook 无限递归风险** | `execAgentHook.ts:99-104` | 虽已过滤 `ALL_AGENT_DISALLOWED_TOOLS`，但子代理仍可能通过其他工具（如 Bash）间接触发新进程，依赖 50 轮硬限制兜底 |
| **HTTP Hook 代理绕过 SSRF** | `execHttpHook.ts:184-216` | 企业代理场景下 SSRF  guard 被跳过，若代理本身未做域名限制，则存在内网探测风险 |
| **asyncRewake Hook 的 EPIPE 静默** | `src/utils/hooks.ts:218-244` | `asyncRewake` 路径故意不调用 `shellCommand.background()`，但硬取消（Escape）仍会杀死进程，用户可能丢失后台任务 |
| **Session Hook Map 的并发修改** | `sessionHooks.ts:176-210` | 虽然返回 `prev` 短路了 React 监听器，但同一 tick 内的并发 `setAppState` 调用仍可能覆盖彼此，当前依赖调用方串行化 |

### 6.2 边界行为

| 边界 | 行为 |
|------|------|
| **空 matcher** | `matchesPattern` 中 `!matcher || matcher === '*'` 视为匹配所有 |
| **无效 regex** | 捕获异常后记录 debug log 并返回 `false`，不阻断其他 Hook |
| **HTTP Hook 空 body** | 视为空 JSON 对象 `{}`，通过校验 |
| **命令 Hook 首行非 JSON** | 视为 plainText，走非 JSON 分支（exit 0 输出 stdout，exit 2 阻塞） |
| **SessionStart / Setup 禁用 HTTP** | `executeHooks` 中显式过滤，防止 headless 模式下 sandbox ask callback 死锁 |
| **Function Hook 无 messages** | 返回 `non_blocking_error`，要求调用方必须传入 messages |

### 6.3 改进建议

1. **统一超时治理**
   - 当前 command / prompt / agent / callback 的超时通过 `createCombinedAbortSignal` 在 `executeHooks` 中叠加，而 http 在 `execHttpHook` 内部管理。建议将超时策略收敛到单一装饰器，避免双重 timeout 叠加或遗漏。

2. **PowerShell 生态补全**
   - 设计 `CLAUDE_CODE_PS_SHELL_PREFIX` 与 PowerShell 版环境变量文件（如 `.ps1` 临时脚本），使 PowerShell Hook 与 Bash Hook 在环境注入能力上对等。

3. **Session Hook 并发安全**
   - 将 `addHookToSession` 的 `setAppState(prev => { prev.sessionHooks.set(...); return prev })` 改为基于 immutable 的 `produce` 或至少使用 `Map` 的浅拷贝，避免并发 set 覆盖。

4. **Agent Hook 可观测性**
   - 当前仅记录 `turnCount` 与 `durationMs`，建议增加 LLM token 消耗、工具调用次数、结构化输出重试次数等细粒度指标，便于诊断 50 轮上限命中原因。

5. **Skill 改进的冲突处理**
   - `applySkillImprovement` 是 fire-and-forget，若用户在 Skill 改进写入期间手动编辑 `SKILL.md`，可能导致内容覆盖。建议增加文件修改时间校验或基于 Git 的冲突检测。

6. **测试覆盖**
   - 当前未在仓库中找到针对 `src/utils/hooks` 子目录的独立单元测试。建议为 `ssrfGuard.ts`、`hooksConfigSnapshot.ts`、`sessionHooks.ts` 增加纯逻辑单元测试；为 `execCommandHook` 的 prompt 协议增加集成测试。

---

*文档结束*
