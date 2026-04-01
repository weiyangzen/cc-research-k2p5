# src/commands/plan 深度研究文档

## 1. 场景与职责

### 1.1 功能定位

`src/commands/plan` 是 Claude Code CLI 的 **Plan Mode（计划模式）入口命令**，负责：

1. **启用/切换 Plan Mode**：当用户执行 `/plan` 命令时，将当前会话从普通模式切换到 Plan Mode
2. **查看当前计划**：当已在 Plan Mode 时，显示当前已编写的计划内容
3. **打开外部编辑器**：支持 `/plan open` 命令，在外部编辑器中打开计划文件

### 1.2 业务场景

Plan Mode 是 Claude Code 的核心工作流之一，用于：

- **复杂任务拆解**：在正式编码前，先进行代码库探索、架构设计和方案规划
- **安全审查**：Plan Mode 下禁止直接修改文件，只能读取和规划，防止误操作
- **团队协作**：支持 Agent（子代理）模式，团队成员可以提交计划给团队负责人审批
- **计划持久化**：计划内容保存到磁盘文件（`~/.claude/plans/{slug}.md`），支持跨会话恢复

### 1.3 命令使用方式

```bash
/plan                    # 启用 Plan Mode 或查看当前计划
/plan <description>      # 启用 Plan Mode 并附带描述，触发模型查询
/plan open               # 在外部编辑器中打开计划文件
```

---

## 2. 功能点目的

### 2.1 核心功能点

| 功能点 | 目的 | 触发条件 |
|--------|------|----------|
| 启用 Plan Mode | 切换权限模式为 `plan`，禁止文件写入 | 当前不在 plan 模式，执行 `/plan` |
| 显示计划内容 | 让用户查看已编写的计划 | 已在 plan 模式，执行 `/plan` |
| 打开外部编辑器 | 提供熟悉的编辑环境 | 已在 plan 模式，执行 `/plan open` |
| 触发模型查询 | 让模型基于描述继续对话 | 启用 plan 模式时提供了非 "open" 的描述 |

### 2.2 权限模式转换

Plan 命令是权限模式转换的关键入口：

```
default/auto/bypassPermissions/acceptEdits  →  /plan  →  plan mode
```

转换时：
1. 调用 `handlePlanModeTransition()` 记录状态变更
2. 调用 `prepareContextForPlanMode()` 准备权限上下文
3. 更新 `toolPermissionContext.mode` 为 `'plan'`
4. 保存 `prePlanMode` 以便退出时恢复

---

## 3. 具体技术实现

### 3.1 文件结构

```
src/commands/plan/
├── index.ts      # 命令定义和元数据
└── plan.tsx      # 命令实现（React/Ink 组件）
```

### 3.2 命令定义（index.ts）

```typescript
const plan = {
  type: 'local-jsx',                    // 命令类型：本地 JSX 命令
  name: 'plan',                         // 命令名称
  description: 'Enable plan mode or view the current session plan',
  argumentHint: '[open|<description>]', // 参数提示
  load: () => import('./plan.js'),      // 懒加载实现
} satisfies Command
```

**关键设计决策**：
- 使用 `local-jsx` 类型：需要渲染 React UI，但非持久性交互（不像 REPL）
- 懒加载：减少启动时间，只在执行时加载实现

### 3.3 命令实现（plan.tsx）

#### 3.3.1 核心函数签名

```typescript
export async function call(
  onDone: LocalJSXCommandOnDone,           // 完成回调
  context: LocalJSXCommandContext,          // 命令上下文
  args: string,                             // 命令参数
): Promise<React.ReactNode>
```

#### 3.3.2 状态检查与模式切换

```typescript
const appState = getAppState();
const currentMode = appState.toolPermissionContext.mode;

// 如果不在 plan 模式，启用它
if (currentMode !== 'plan') {
  handlePlanModeTransition(currentMode, 'plan');
  setAppState(prev => ({
    ...prev,
    toolPermissionContext: applyPermissionUpdate(
      prepareContextForPlanMode(prev.toolPermissionContext),
      { type: 'setMode', mode: 'plan', destination: 'session' }
    )
  }));
  // ... 处理 onDone 回调
}
```

#### 3.3.3 已在 Plan 模式的处理

```typescript
// 获取计划内容和路径
const planContent = getPlan();
const planPath = getPlanFilePath();

// 处理 "open" 参数：打开外部编辑器
if (argList[0] === 'open') {
  const result = await editFileInEditor(planPath);
  // ... 处理结果
}

// 渲染计划显示组件
const display = <PlanDisplay 
  planContent={planContent} 
  planPath={planPath} 
  editorName={editorName} 
/>;
const output = await renderToString(display);
onDone(output);
```

### 3.4 依赖模块详解

#### 3.4.1 bootstrap/state.ts

**关键状态和函数**：

```typescript
// Plan Mode 状态跟踪
hasExitedPlanMode: boolean              // 本会话是否退出过 plan 模式
needsPlanModeExitAttachment: boolean    // 是否需要发送 plan_mode_exit 附件
needsAutoModeExitAttachment: boolean    // 是否需要发送 auto_mode_exit 附件
planSlugCache: Map<string, string>      // sessionId -> wordSlug 缓存

// 核心转换函数
export function handlePlanModeTransition(fromMode: string, toMode: string): void {
  // 切换到 plan 模式时，清除 pending exit attachment
  if (toMode === 'plan' && fromMode !== 'plan') {
    STATE.needsPlanModeExitAttachment = false;
  }
  // 退出 plan 模式时，触发 exit attachment
  if (fromMode === 'plan' && toMode !== 'plan') {
    STATE.needsPlanModeExitAttachment = true;
  }
}
```

#### 3.4.2 utils/plans.ts

**核心功能**：

```typescript
// 获取/设置 plan slug（单词组合标识符）
export function getPlanSlug(sessionId?: SessionId): string
export function setPlanSlug(sessionId: SessionId, slug: string): void
export function clearPlanSlug(sessionId?: SessionId): void

// 获取计划文件路径
export function getPlanFilePath(agentId?: AgentId): string
// 格式：{planSlug}.md（主会话）或 {planSlug}-agent-{agentId}.md（子代理）

// 读取计划内容
export function getPlan(agentId?: AgentId): string | null

// 恢复计划（用于 session resume）
export async function copyPlanForResume(log: LogOption, targetSessionId?: SessionId): Promise<boolean>

// 分叉计划（用于 fork session）
export async function copyPlanForFork(log: LogOption, targetSessionId: SessionId): Promise<boolean>

// 远程会话文件快照
export async function persistFileSnapshotIfRemote(): Promise<void>
```

**计划文件存储位置**：
- 默认：`~/.claude/plans/{slug}.md`
- 可配置：通过 `settings.json` 的 `plansDirectory` 字段

#### 3.4.3 utils/permissions/permissionSetup.ts

**核心函数**：

```typescript
// 准备 Plan Mode 上下文
export function prepareContextForPlanMode(context: ToolPermissionContext): ToolPermissionContext {
  const currentMode = context.mode;
  if (currentMode === 'plan') return context;
  
  // TRANSCRIPT_CLASSIFIER 特性：auto 模式与 plan 模式的交互
  if (feature('TRANSCRIPT_CLASSIFIER')) {
    const planAutoMode = shouldPlanUseAutoMode();
    
    if (currentMode === 'auto') {
      if (planAutoMode) {
        // 保持 auto 语义活跃
        return { ...context, prePlanMode: 'auto' };
      }
      // 停用 auto，恢复危险权限
      autoModeStateModule?.setAutoModeActive(false);
      setNeedsAutoModeExitAttachment(true);
      return {
        ...restoreDangerousPermissions(context),
        prePlanMode: 'auto',
      };
    }
    
    if (planAutoMode && currentMode !== 'bypassPermissions') {
      // 在 plan 模式下启用 auto 分类器
      autoModeStateModule?.setAutoModeActive(true);
      return {
        ...stripDangerousPermissionsForAutoMode(context),
        prePlanMode: currentMode,
      };
    }
  }
  
  return { ...context, prePlanMode: currentMode };
}
```

#### 3.4.4 utils/permissions/PermissionUpdate.ts

**权限更新机制**：

```typescript
export function applyPermissionUpdate(
  context: ToolPermissionContext,
  update: PermissionUpdate,
): ToolPermissionContext {
  switch (update.type) {
    case 'setMode':
      return { ...context, mode: update.mode };
    case 'addRules':
      // 添加 allow/deny/ask 规则
    case 'removeRules':
      // 移除规则
    case 'addDirectories':
      // 添加工作目录
    case 'removeDirectories':
      // 移除工作目录
  }
}
```

#### 3.4.5 utils/promptEditor.ts

**外部编辑器集成**：

```typescript
export function editFileInEditor(filePath: string): EditorResult {
  const editor = getExternalEditor();
  
  // GUI 编辑器（VS Code, Sublime 等）
  if (isGuiEditor(editor)) {
    inkInstance.pause();
    inkInstance.suspendStdin();
    // 打开编辑器，非阻塞
  } else {
    // 终端编辑器（vim, nano 等）
    inkInstance.enterAlternateScreen();
    // 打开编辑器，阻塞等待
  }
}
```

**支持的编辑器**：
- GUI: `code`, `cursor`, `windsurf`, `codium`, `subl`, `atom`, `gedit`, `notepad++`, `notepad`
- 终端: `vi`, `vim`, `nvim`, `nano`, `emacs`, `pico`, `micro`, `helix`, `hx`

#### 3.4.6 utils/staticRender.tsx

**静态渲染工具**：

```typescript
// 渲染 React 节点为 ANSI 字符串（带颜色）
export function renderToAnsiString(node: React.ReactNode, columns?: number): Promise<string>

// 渲染 React 节点为纯文本（去除 ANSI）
export async function renderToString(node: React.ReactNode, columns?: number): Promise<string> {
  const output = await renderToAnsiString(node, columns);
  return stripAnsi(output);
}
```

### 3.5 相关工具（Tools）

#### 3.5.1 EnterPlanModeTool

- **路径**: `src/tools/EnterPlanModeTool/EnterPlanModeTool.ts`
- **作用**: 模型请求进入 Plan Mode
- **触发**: 模型判断任务复杂，需要规划阶段
- **流程**: 
  1. 验证不在 Agent 上下文
  2. 调用 `handlePlanModeTransition()`
  3. 更新 `toolPermissionContext`

#### 3.5.2 ExitPlanModeV2Tool

- **路径**: `src/tools/ExitPlanModeTool/ExitPlanModeV2Tool.ts`
- **作用**: 退出 Plan Mode，提交计划审批
- **功能**:
  - 读取计划文件内容
  - 支持用户编辑计划（CCR Web UI）
  - 团队模式下发送审批请求给 leader
  - 恢复之前的权限模式（`prePlanMode`）
  - 处理 auto 模式的进入/退出

---

## 4. 关键代码路径与文件引用

### 4.1 调用链

```
用户输入 /plan
    ↓
REPL 解析命令
    ↓
commands.ts: commands 数组匹配 'plan'
    ↓
plan/index.ts: load() 动态导入
    ↓
plan/plan.tsx: call() 执行
    ├── 情况1: 不在 plan 模式
    │   ├── handlePlanModeTransition(currentMode, 'plan')
    │   ├── prepareContextForPlanMode(context)
    │   ├── applyPermissionUpdate(..., {type: 'setMode', mode: 'plan'})
    │   └── onDone('Enabled plan mode', {shouldQuery?: true})
    │
    └── 情况2: 已在 plan 模式
        ├── getPlan() / getPlanFilePath()
        ├── 参数为 'open': editFileInEditor(planPath)
        └── 否则: renderToString(<PlanDisplay .../>) + onDone(output)
```

### 4.2 关键文件引用

| 文件 | 引用内容 | 用途 |
|------|----------|------|
| `src/commands.ts` | `import plan from './commands/plan/index.js'` | 命令注册 |
| `src/bootstrap/state.ts` | `handlePlanModeTransition`, `getPlanSlugCache` | 状态管理 |
| `src/utils/plans.ts` | `getPlan`, `getPlanFilePath` | 计划文件操作 |
| `src/utils/permissions/permissionSetup.ts` | `prepareContextForPlanMode` | 权限准备 |
| `src/utils/permissions/PermissionUpdate.ts` | `applyPermissionUpdate` | 权限更新 |
| `src/utils/promptEditor.ts` | `editFileInEditor` | 外部编辑器 |
| `src/utils/staticRender.tsx` | `renderToString` | 静态渲染 |
| `src/utils/editor.ts` | `getExternalEditor` | 获取编辑器配置 |
| `src/utils/ide.ts` | `toIDEDisplayName` | IDE 名称显示 |
| `src/ink.ts` | `Box`, `Text` | UI 组件 |

### 4.3 类型定义

```typescript
// src/types/command.ts
export type LocalJSXCommandContext = ToolUseContext & {
  canUseTool?: CanUseToolFn
  setMessages: (updater: (prev: Message[]) => Message[]) => void
  options: {
    dynamicMcpConfig?: Record<string, ScopedMcpServerConfig>
    ideInstallationStatus: IDEExtensionInstallationStatus | null
    theme: ThemeName
  }
  onChangeAPIKey: () => void
  onChangeDynamicMcpConfig?: (...)
  onInstallIDEExtension?: (ide: IdeType) => void
  resume?: (...) => Promise<void>
}

export type LocalJSXCommandOnDone = (
  result?: string,
  options?: {
    display?: CommandResultDisplay
    shouldQuery?: boolean
    metaMessages?: string[]
    nextInput?: string
    submitNextInput?: boolean
  },
) => void
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖

```
plan/
├── index.ts
│   └── ../../commands.js (Command type)
│
└── plan.tsx
    ├── react (React)
    ├── ../../bootstrap/state.js (handlePlanModeTransition)
    ├── ../../commands.js (LocalJSXCommandContext)
    ├── ../../ink.js (Box, Text)
    ├── ../../types/command.js (LocalJSXCommandOnDone)
    ├── ../../utils/editor.js (getExternalEditor)
    ├── ../../utils/ide.js (toIDEDisplayName)
    ├── ../../utils/permissions/PermissionUpdate.js (applyPermissionUpdate)
    ├── ../../utils/permissions/permissionSetup.js (prepareContextForPlanMode)
    ├── ../../utils/plans.js (getPlan, getPlanFilePath)
    ├── ../../utils/promptEditor.js (editFileInEditor)
    └── ../../utils/staticRender.js (renderToString)
```

### 5.2 外部交互

#### 5.2.1 文件系统

- **读取**: `getPlan()` 读取 `~/.claude/plans/{slug}.md`
- **路径**: `getPlanFilePath()` 返回绝对路径

#### 5.2.2 外部编辑器

- **检测**: `VISUAL` / `EDITOR` 环境变量，或默认尝试 `code`, `vi`, `nano`
- **打开**: `editFileInEditor()` 调用 `execSync_DEPRECATED`
- **等待**: GUI 编辑器非阻塞，终端编辑器阻塞并接管屏幕

#### 5.2.3 Ink（终端 UI 框架）

- **暂停/恢复**: `inkInstance.pause()`, `inkInstance.resume()`
- **备用屏幕**: `inkInstance.enterAlternateScreen()`, `inkInstance.exitAlternateScreen()`
- **渲染**: `renderToString()` 使用 Ink 的 `render()` 到 PassThrough 流

### 5.3 配置依赖

| 配置项 | 来源 | 用途 |
|--------|------|------|
| `plansDirectory` | `settings.json` | 自定义计划文件存储路径 |
| `VISUAL` / `EDITOR` | 环境变量 | 外部编辑器选择 |
| `useAutoModeDuringPlan` | `settings.json` | Plan 模式下是否启用 auto 分类器 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 竞态条件

**风险**: 模式切换期间的并发操作

```typescript
// 问题场景：用户在 mode 切换期间快速执行 /plan
const currentMode = appState.toolPermissionContext.mode;
// ... 异步操作 ...
setAppState(prev => ({
  ...prev,
  toolPermissionContext: applyPermissionUpdate(...)
}));
```

**缓解**: 使用函数式 `setAppState(prev => ...)` 确保基于最新状态更新

#### 6.1.2 编辑器检测失败

**风险**: `getExternalEditor()` 使用 `memoize`，进程生命周期内只检测一次

```typescript
export const getExternalEditor = memoize((): string | undefined => {
  // 只执行一次
});
```

**影响**: 如果启动时未检测到编辑器，后续即使安装也无法使用 `/plan open`

#### 6.1.3 远程会话文件丢失

**风险**: CCR（Claude Code Remote）环境不持久化本地文件

**缓解**: `persistFileSnapshotIfRemote()` 将计划内容快照到 transcript

### 6.2 边界情况

#### 6.2.1 空计划文件

```typescript
const planContent = getPlan();
if (!planContent) {
  onDone('Already in plan mode. No plan written yet.');
  return null;
}
```

#### 6.2.2 编辑器打开失败

```typescript
if (result.error) {
  onDone(`Failed to open plan in editor: ${result.error}`);
} else {
  onDone(`Opened plan in editor: ${planPath}`);
}
```

#### 6.2.3 参数解析

```typescript
const argList = args.trim().split(/\s+/);
if (argList[0] === 'open') { ... }
```

- 多个空格会被合并
- 不支持带空格的子命令

### 6.3 改进建议

#### 6.3.1 功能增强

1. **计划模板支持**
   - 当前：空白文件
   - 建议：支持 `~/.claude/plan-template.md` 作为默认模板

2. **计划历史版本**
   - 当前：单文件覆盖
   - 建议：保留最近 N 个版本，支持 `/plan history`

3. **计划验证**
   - 当前：无格式验证
   - 建议：支持 frontmatter 元数据（标题、日期、状态）

#### 6.3.2 代码质量

1. **编辑器热重载**
   ```typescript
   // 当前
   export const getExternalEditor = memoize(...)
   
   // 建议：支持信号触发重新检测
   export function refreshExternalEditor(): void
   ```

2. **参数解析增强**
   ```typescript
   // 当前
   const argList = args.trim().split(/\s+/);
   
   // 建议：使用结构化解析
   const parsed = parsePlanArgs(args); // {command?: 'open', description?: string}
   ```

3. **错误处理细化**
   ```typescript
   // 当前：统一返回 null
   if (!planContent) {
     onDone('Already in plan mode. No plan written yet.');
     return null;
   }
   
   // 建议：区分 "文件不存在" vs "文件为空" vs "读取失败"
   ```

#### 6.3.3 测试覆盖

当前未发现针对 `/plan` 命令的单元测试。建议添加：

1. **模式切换测试**
   - 从各模式（default/auto/bypassPermissions/acceptEdits）切换到 plan
   - 验证 `prePlanMode` 正确保存

2. **文件操作测试**
   - Mock 文件系统，测试 `getPlan()` / `getPlanFilePath()`
   - 测试计划恢复逻辑

3. **编辑器集成测试**
   - Mock `editFileInEditor`，测试成功/失败路径

4. **UI 渲染测试**
   - 测试 `PlanDisplay` 组件输出
   - 验证 `renderToString` 正确调用

### 6.4 架构观察

#### 6.4.1 设计亮点

1. **清晰的职责分离**: `index.ts` 定义元数据，`plan.tsx` 处理实现
2. **懒加载**: 减少启动时间
3. **类型安全**: 完整的 TypeScript 类型定义
4. **权限系统集成**: 与权限模式系统深度整合

#### 6.4.2 潜在技术债务

1. **React Compiler 产物**: `plan.tsx` 包含 React Compiler 生成的缓存代码（`$[0]`, `_c` 等），可读性较差
2. **同步编辑器调用**: `editFileInEditor` 使用 `execSync_DEPRECATED`，阻塞事件循环
3. **全局状态依赖**: 直接依赖 `bootstrap/state.ts` 的 `STATE`，测试时需要 mock

---

## 7. 总结

`src/commands/plan` 是 Claude Code Plan Mode 的核心入口，虽然代码量不大（~130 行），但涉及：

- 权限模式转换的完整生命周期
- 文件系统与持久化
- 外部编辑器集成
- React/Ink UI 渲染
- 与 EnterPlanModeTool / ExitPlanModeV2Tool 的协同

理解该模块需要掌握 Claude Code 的权限系统、状态管理和工具调用机制。建议结合 `ExitPlanModeV2Tool` 和 `prepareContextForPlanMode` 的实现，完整理解 Plan Mode 的进入-退出-恢复流程。
