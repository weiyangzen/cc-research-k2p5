# 研究文档：src/components/hooks

> 研究范围：src/components/hooks 目录下的 React 组件及其直接上下文依赖（调用方、被调用方、配置、类型定义、hook 执行引擎）。
> 研究时间：2026-03-31
> 执行器：kimi / model=k2p5

---

## 1. 场景与职责

`src/components/hooks` 是 Claude Code 终端 UI 中负责 **Hook 配置可视化浏览** 和 **Hook 运行时交互提示** 的组件目录。该目录包含 5 个文件：

| 文件 | 职责 |
|------|------|
| `HooksConfigMenu.tsx` | `/hooks` 命令的主入口组件，提供只读的分层菜单浏览所有已配置的 hook（按 Event → Matcher → Hook → Detail 四级钻取）。 |
| `SelectEventMode.tsx` | 第一级菜单：列出所有 HookEvent，显示每个事件下配置的 hook 数量。 |
| `SelectMatcherMode.tsx` | 第二级菜单：列出选定事件下的所有 matcher（如工具名），显示来源和 hook 数量。 |
| `SelectHookMode.tsx` | 第三级菜单：列出选定 matcher 下的所有具体 hook，显示类型和来源。 |
| `ViewHookMode.tsx` | 第四级详情页：展示单个 hook 的只读详情（event、matcher、type、source、command/prompt/URL 等）。 |
| `PromptDialog.tsx` | 运行时组件：当 command-type hook 通过 stdout 输出 prompt request 协议时，向用户弹出选择对话框并返回结果。 |

**核心设计决策**：
- `HooksConfigMenu` 及其四个子视图是 **只读** 的。注释明确说明：旧版编辑 UI 仅支持 command-type hook，而 settings.json 现在支持 command/prompt/agent/http 四种类型，在菜单内复刻编辑界面会带来维护负担。因此用户被引导直接编辑 settings.json 或询问 Claude。
- `PromptDialog` 是 **运行时交互** 组件，属于 hook 执行引擎的 UI 末端。

---

## 2. 功能点目的

### 2.1 HooksConfigMenu — 只读配置浏览器

**目的**：让用户在终端内快速查看当前会话中所有生效的 hook，包括来源（用户设置、项目设置、本地设置、插件、session、内置）和具体配置，而无需手动翻阅多个 settings.json 文件。

**状态机（ModeState）**：
```ts
type ModeState =
  | { mode: 'select-event' }
  | { mode: 'select-matcher'; event: HookEvent }
  | { mode: 'select-hook'; event: HookEvent; matcher: string }
  | { mode: 'view-hook'; event: HookEvent; hook: IndividualHookConfig }
```

导航逻辑：
- `select-event` → 选择有 matcher 的事件 → `select-matcher` → 选择 matcher → `select-hook` → 选择 hook → `view-hook`
- `select-event` → 选择无 matcher 的事件 → 直接 `select-hook`（matcher 为空字符串）
- 每一级按 `Esc`（keybinding `confirm:no`）返回上一级

**策略感知**：
- 若 `disableAllHooks === true`，整个菜单被替换为禁用提示页，显示总 hook 数量和禁用来源（是否由 managed settings 强制禁用）。
- 若 `allowManagedHooksOnly === true`，在 `SelectEventMode` 中显示策略限制横幅，说明仅 managed settings 的 hook 可运行。

### 2.2 PromptDialog — Hook 运行时提示交互

**目的**：支持 command-type hook 在执行过程中通过 stdout 向用户发起交互式提示（prompt request），并将用户的选择通过 stdin 写回 hook 进程。

**使用场景**：
- 主要在 `PreToolUse`、`PermissionRequest`、`Stop`、`UserPromptSubmit` 等事件的 command hook 执行路径中。
- 由 `src/utils/hooks.ts` 中的 `execCommandHook` 解析 stdout 中的 `PromptRequest` JSON 行，调用 `requestPrompt` 回调，最终由 REPL 渲染 `PromptDialog`。

---

## 3. 具体技术实现

### 3.1 数据结构与类型体系

#### 3.1.1 HookEvent（事件类型）

定义于 `src/entrypoints/sdk/coreSchemas.ts`（共 28 个事件）：

```ts
export const HOOK_EVENTS = [
  'PreToolUse', 'PostToolUse', 'PostToolUseFailure', 'PermissionDenied',
  'Notification', 'UserPromptSubmit', 'SessionStart', 'SessionEnd',
  'Stop', 'StopFailure', 'SubagentStart', 'SubagentStop',
  'PreCompact', 'PostCompact', 'PermissionRequest', 'Setup',
  'TeammateIdle', 'TaskCreated', 'TaskCompleted',
  'Elicitation', 'ElicitationResult', 'ConfigChange',
  'WorktreeCreate', 'WorktreeRemove', 'InstructionsLoaded',
  'CwdChanged', 'FileChanged',
] as const
```

#### 3.1.2 HookCommand（配置类型）

定义于 `src/schemas/hooks.ts`，为 discriminated union：

```ts
export type HookCommand =
  | { type: 'command'; command: string; shell?: 'bash' | 'powershell'; if?: string; timeout?: number; statusMessage?: string; once?: boolean; async?: boolean; asyncRewake?: boolean }
  | { type: 'prompt'; prompt: string; if?: string; timeout?: number; model?: string; statusMessage?: string; once?: boolean }
  | { type: 'agent'; prompt: string; if?: string; timeout?: number; model?: string; statusMessage?: string; once?: boolean }
  | { type: 'http'; url: string; if?: string; timeout?: number; headers?: Record<string, string>; allowedEnvVars?: string[]; statusMessage?: string; once?: boolean }
```

#### 3.1.3 IndividualHookConfig（UI 展示类型）

定义于 `src/utils/hooks/hooksSettings.ts`：

```ts
export interface IndividualHookConfig {
  event: HookEvent
  config: HookCommand
  matcher?: string
  source: HookSource
  pluginName?: string
}
```

其中 `HookSource = 'userSettings' | 'projectSettings' | 'localSettings' | 'policySettings' | 'pluginHook' | 'sessionHook' | 'builtinHook'`。

#### 3.1.4 PromptRequest / PromptResponse（运行时协议）

定义于 `src/types/hooks.ts`：

```ts
export const promptRequestSchema = z.object({
  prompt: z.string(),      // request id（作为 discriminator）
  message: z.string(),
  options: z.array(z.object({ key: z.string(), label: z.string(), description: z.string().optional() })),
})

export type PromptRequest = z.infer<typeof promptRequestSchema>
export type PromptResponse = { prompt_response: string; selected: string }
```

### 3.2 关键流程

#### 3.2.1 HooksConfigMenu 数据准备流程

```
HooksConfigMenu
  ├─ 获取 toolNames = [...props.toolNames, ...mcp.tools.map(t => t.name)]
  ├─ hooksByEventAndMatcher = groupHooksByEventAndMatcher(appState, combinedToolNames)
  │   ├─ 调用 getAllHooks(appState) 从 settings + session hooks 收集
  │   ├─ 调用 getRegisteredHooks() 加入 plugin hooks / builtin hooks
  │   └─ 按 event → matcher → IndividualHookConfig[] 分组
  ├─ sortedMatchersForSelectedEvent = getSortedMatchersForEvent(grouped, event)
  │   └─ sortMatchersByPriority：按 source 优先级排序（user > project > local > plugin/builtin）
  └─ 根据 modeState.mode 渲染对应子组件
```

#### 3.2.2 PromptDialog 触发流程

```
REPL.tsx
  ├─ requestPrompt = useCallback((title, toolInputSummary) => (request) => new Promise((resolve, reject) => {
  │      setPromptQueue(prev => [...prev, { request, title, toolInputSummary, resolve, reject }])
  │   }))
  ├─ getToolUseContext 将 requestPrompt 注入 toolUseContext
  │
  └─ 渲染时：focusedInputDialog === 'prompt' 时渲染 <PromptDialog />
         key={promptQueue[0].request.prompt}
         title={promptQueue[0].title}
         toolInputSummary={promptQueue[0].toolInputSummary}
         request={promptQueue[0].request}
         onRespond={selectedKey => { item.resolve({ prompt_response, selected: selectedKey }); setPromptQueue(tail); }}
         onAbort={() => { item.reject(new Error('Prompt cancelled by user')); setPromptQueue(tail); }}

execCommandHook (src/utils/hooks.ts)
  ├─ 若提供了 requestPrompt 参数
  ├─ 在 child.stdout.on('data') 中逐行扫描 stdout
  ├─ 对每行 trim 后尝试 jsonParse + promptRequestSchema().safeParse()
  ├─ 若匹配 PromptRequest：
  │   requestPrompt(req).then(response => child.stdin.write(JSON.stringify(response) + '\n'))
  │   .catch(err => child.stdin.destroy()) // 用户取消则关闭 stdin 防止进程挂起
  └─ 若 requestPrompt 存在，stdin 在写入初始 jsonInput 后保持打开（不调用 end()）
```

### 3.3 渲染细节

- **HooksConfigMenu** 使用 React Compiler（`_c` 缓存数组），大量依赖 memo 缓存避免重渲染。
- **SelectEventMode** 使用 `figures.info` 显示只读提示和策略限制提示；每个选项的 label 若该事件有 hook 则显示带颜色计数（如 `PreToolUse (3)`）。
- **SelectMatcherMode** 对每个 matcher 显示来源缩写（如 `[User] Write`）和 hook 数量描述。
- **SelectHookMode** 对每个 hook 显示 `[type] 内容`，描述为来源（如 `User Settings` 或 `Plugin Hooks (plugin-name)`）。
- **ViewHookMode** 使用 `getContentFieldLabel` / `getContentFieldValue` 根据 hook type 显示对应字段：
  - `command` → Command: `<command>`
  - `prompt` / `agent` → Prompt: `<prompt>`
  - `http` → URL: `<url>`
- **PromptDialog** 包装在 `PermissionDialog` 中，使用 `Select` 组件展示选项，支持 `app:interrupt` 键绑定取消。

---

## 4. 关键代码路径与文件引用

### 4.1 本目录文件

| 文件 | 行数 | 导出 | 被谁导入 |
|------|------|------|----------|
| `HooksConfigMenu.tsx` | ~578 | `HooksConfigMenu` | `src/commands/hooks/hooks.tsx` |
| `SelectEventMode.tsx` | ~127 | `SelectEventMode` | `HooksConfigMenu.tsx` |
| `SelectMatcherMode.tsx` | ~144 | `SelectMatcherMode` | `HooksConfigMenu.tsx` |
| `SelectHookMode.tsx` | ~112 | `SelectHookMode` | `HooksConfigMenu.tsx` |
| `ViewHookMode.tsx` | ~199 | `ViewHookMode` | `HooksConfigMenu.tsx` |
| `PromptDialog.tsx` | ~90 | `PromptDialog` | `src/screens/REPL.tsx` |

### 4.2 上游调用方

- **`src/commands/hooks/hooks.tsx`**
  - `/hooks` 命令的实现。
  - 调用 `logEvent('tengu_hooks_command', {})` 记录分析事件。
  - 从 `context.getAppState().toolPermissionContext` 获取可用工具列表，传给 `HooksConfigMenu`。

- **`src/screens/REPL.tsx`**
  - 主 REPL 屏幕，负责渲染 `PromptDialog`。
  - `requestPrompt` 回调在此定义，通过 `getToolUseContext` 注入到 `toolUseContext`，最终传递给 `executeHooks` / `execCommandHook`。
  - `promptQueue` 状态管理队列，按 FIFO 处理多个 prompt 请求。
  - 焦点对话框优先级：`message-selector` > `sandbox-permission` > `tool-permission` > `prompt` > `worker-sandbox-permission` > `elicitation` > ...

### 4.3 下游依赖（核心工具函数与类型）

- **`src/utils/hooks/hooksConfigManager.ts`**
  - `getHookEventMetadata(toolNames)`：返回每个 HookEvent 的元数据（summary、description、matcherMetadata）。
  - `groupHooksByEventAndMatcher(appState, toolNames)`：核心分组函数。
  - `getSortedMatchersForEvent(...)` / `getHooksForMatcher(...)` / `getMatcherMetadata(...)`。

- **`src/utils/hooks/hooksSettings.ts`**
  - `IndividualHookConfig` 类型定义。
  - `getAllHooks(appState)`：从 editable settings + session hooks 读取。
  - `getHookDisplayText(hook)` / `hookSourceDescriptionDisplayString(source)` / `hookSourceHeaderDisplayString(source)` / `hookSourceInlineDisplayString(source)` / `sortMatchersByPriority(...)`。

- **`src/utils/hooks.ts`**
  - `execCommandHook(..., requestPrompt?)`：command hook 执行引擎，负责扫描 stdout 中的 PromptRequest 并调用回调。
  - `executeHooks(...)`：通用 hook 执行入口，将 `requestPrompt` 绑定到 `boundRequestPrompt` 后传入 `execCommandHook`。
  - `executePreToolHooks` / `executeUserPromptSubmitHooks` / `executePermissionRequestHooks` / `executeStopHooks` 等：各类事件的专用入口。

- **`src/types/hooks.ts`**
  - `PromptRequest`、`PromptResponse`、`HookResult`、`AggregatedHookResult`、`HookCallback`、`HookProgress` 等类型。
  - `promptRequestSchema`、`hookJSONOutputSchema`、`syncHookResponseSchema`。

- **`src/schemas/hooks.ts`**
  - `HookCommandSchema`、`HookMatcherSchema`、`HooksSchema`。
  - `HookCommand`、`PromptHook`、`AgentHook`、`HttpHook`、`HookMatcher`、`HooksSettings` 类型。

- **`src/entrypoints/sdk/coreSchemas.ts`**
  - `HOOK_EVENTS` 常量、`HookEventSchema`、各类 `*HookInputSchema`。

### 4.4 UI 基础组件依赖

- **`src/components/design-system/Dialog.tsx`**：提供带标题、副标题、取消键绑定、输入引导的对话框容器。
- **`src/components/CustomSelect/select.tsx`**：提供终端内的选项列表选择器，支持 label、description、input 类型选项。
- **`src/components/permissions/PermissionDialog.tsx`**：`PromptDialog` 的包装层，提供统一的权限/提示对话框样式。

---

## 5. 依赖与外部交互

### 5.1 状态与配置依赖

| 依赖 | 来源 | 用途 |
|------|------|------|
| `AppState` | `src/state/AppState.js` | 获取 MCP tools、settings、session hooks、plugins 等状态。 |
| `getSettings_DEPRECATED()` / `getSettingsForSource()` | `src/utils/settings/settings.js` | 读取 `disableAllHooks`、`allowManagedHooksOnly` 策略。 |
| `useSettingsChange` | `src/hooks/useSettingsChange.js` | 监听 settings 变更，动态更新 `disabledByPolicy` / `restrictedByPolicy`。 |
| `getRegisteredHooks()` | `src/bootstrap/state.js` | 获取运行时注册的 plugin hooks / builtin hooks。 |
| `getSessionId()` / `getSessionHooks()` | `src/bootstrap/state.js` / `src/utils/hooks/sessionHooks.js` | 获取当前会话的临时 hook。 |

### 5.2 键绑定依赖

- `useKeybinding('confirm:no', handler, { context: 'Confirmation', isActive })`：处理 Esc/n 返回/取消。
- `useKeybinding('app:interrupt', onAbort, { isActive: true })`：`PromptDialog` 中处理中断取消。

### 5.3 运行时进程交互

`PromptDialog` 并非独立发起网络或进程请求，而是通过 React 状态队列与 `execCommandHook` 形成 **CSP 风格的请求-响应管道**：

1. `execCommandHook` 在子进程 stdout 中检测到 `PromptRequest` JSON。
2. 调用 `requestPrompt(req)`，该 Promise 的 resolve/reject 由 REPL 中的 `PromptDialog` 用户交互触发。
3. 用户选择后，REPL 将 `PromptResponse` 通过 `child.stdin.write()` 写回子进程。
4. 若用户取消（按 Esc 或 Ctrl+C），REPL 调用 `reject()`，`execCommandHook` 捕获后 `child.stdin.destroy()`，防止 hook 进程无限挂起。

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### R1：PromptDialog 的 FIFO 队列无超时机制
- `promptQueue` 是简单的数组队列，先入先出。若某个 command hook 发起 prompt request 后进程异常退出或挂起，REPL 不会自动清理队列中的 pending prompt，可能导致后续 prompt 被阻塞。
- **缓解**：用户可通过 `Esc` / `Ctrl+C` 手动取消当前 prompt，从而触发 `reject` 并移除队列头部。

#### R2：execCommandHook 的 stdout 行扫描存在边界情况
- `lineBuffer` 按 `\n` 分割，若 `PromptRequest` JSON 被拆分到两个 `data` 事件之间（即不含换行符的超大 JSON 跨包），可能无法被正确识别。
- **现状**：`lineBuffer` 会保留最后一个不完整行，但要求 JSON 必须在一行内完整出现。这符合当前协议设计（JSON 行协议），但文档未明确约束。

#### R3：HooksConfigMenu 的只读设计导致用户体验断层
- 用户可以在菜单中浏览到问题 hook，但无法直接修改，必须退出菜单手动编辑 JSON。
- 这是明确的工程权衡（维护负担 vs. 功能完整度），但对于不熟悉 settings.json 结构的用户不够友好。

#### R4：React Compiler 缓存数组的隐式约束
- 所有组件都经过 React Compiler 编译，使用 `_c(N)` 和 `$[index]` 缓存模式。若未来手动修改这些文件但未重新编译，缓存数组大小（如 `HooksConfigMenu` 的 `_c(100)`）可能与新逻辑不匹配，导致运行时错误。
- **现状**：这些文件看起来是编译后的产物（`.tsx` 扩展名但内容是编译输出），说明构建流程中 React Compiler 是必需步骤。

#### R5：pluginRoot 缺失时的安全处理
- `execCommandHook` 在插件目录不存在时会抛出 Error，上游捕获后返回 non-blocking error。但若插件 hook 配置了 `asyncRewake: true`，其后台路径不经过 `shellCommand.background()`，而是直接监听 `result` Promise，此时目录缺失的预检查是否同样生效需要确认。

### 6.2 边界条件

| 边界 | 行为 |
|------|------|
| `disableAllHooks === true` | `HooksConfigMenu` 直接渲染禁用提示页，不进入任何选择模式。 |
| `allowManagedHooksOnly === true` | `SelectEventMode` 显示策略限制横幅；`getAllHooks` 会跳过所有 editable source 的 hook。 |
| 事件无 matcher | `getMatcherMetadata(event, toolNames)` 返回 `undefined`，状态机跳过 `select-matcher` 直接进入 `select-hook`（matcher 为空字符串）。 |
| matcher 下无 hook | `SelectHookMode` 显示 "No hooks configured for this event" 提示。 |
| `requestPrompt` 未提供 | `execCommandHook` 不扫描 stdout 中的 prompt request，stdin 写入后正常关闭。 |
| 用户取消 prompt | `child.stdin.destroy()`，hook 进程可能因 stdin 关闭而收到 SIGPIPE 或异常退出。 |

### 6.3 改进建议

#### S1：为 PromptDialog 增加队列健康监控
- 在 REPL 的 `promptQueue` 状态上增加超时清理：若某个 prompt 在队列头部停留超过 `hook.timeout`（或一个合理的默认值如 60s），自动 reject 并记录警告日志，防止僵尸 prompt 阻塞队列。

#### S2：明确 PromptRequest 协议约束
- 在 `src/types/hooks.ts` 的注释或 SDK 文档中明确说明：`PromptRequest` 必须以单行 JSON 形式输出到 stdout，且以 `\n` 结尾。这可以减少 hook 开发者的调试成本。

#### S3：考虑 HooksConfigMenu 的有限编辑能力
- 虽然完整编辑四种 hook 类型负担重，但可以考虑增加 "删除" 或 "禁用" 快捷操作（仅对 userSettings / localSettings 来源的 hook），通过调用现有的 settings API 实现。这能在不引入复杂表单的情况下提升用户体验。

#### S4：统一编译产物与源码管理
- 当前 `.tsx` 文件内容是 React Compiler 编译后的产物，与常规 TypeScript 源码混合存放。建议将编译步骤明确化（如通过 CI 检查编译后文件是否最新），或考虑将编译输出分离到 `dist/` 目录，避免开发者直接编辑编译产物。

#### S5：增强 matcher 排序的可解释性
- `sortMatchersByPriority` 目前按 source 优先级排序，但 UI 未向用户解释为何某个 matcher 排在前面。可在 `SelectMatcherMode` 的选项描述中增加来源优先级提示（如 "Highest priority: User Settings"）。

---

*文档结束*
