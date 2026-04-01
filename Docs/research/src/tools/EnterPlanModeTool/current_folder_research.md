# EnterPlanModeTool 深度研究文档

## 1. 场景与职责

### 1.1 核心定位

`EnterPlanModeTool` 是 Claude Code 中负责**进入计划模式（Plan Mode）**的核心工具。它提供了一个受控的、需要用户批准的机制，让模型能够在执行复杂任务前先进行代码库探索和方案设计。

### 1.2 使用场景

| 场景类型 | 示例 | 决策 |
|---------|------|------|
| **新功能实现** | "Add user authentication to the app" | 使用 EnterPlanMode |
| **多种可行方案** | "Add caching to the API" (Redis vs in-memory vs file-based) | 使用 EnterPlanMode |
| **代码修改** | "Update the login flow" | 使用 EnterPlanMode |
| **架构决策** | "WebSockets vs SSE vs polling" | 使用 EnterPlanMode |
| **多文件变更** | "Refactor the authentication system" | 使用 EnterPlanMode |
| **需求不明确** | "Make the app faster" | 使用 EnterPlanMode |
| **简单修复** | "Fix typo in README" | 不使用 |
| **明确指令** | "Add a console.log to debug" | 不使用 |

### 1.3 关键特性

- **需要用户批准**：`shouldDefer: true`，必须通过权限对话框获得用户同意
- **只读操作**：`isReadOnly(): true`，工具本身不修改文件
- **并发安全**：`isConcurrencySafe(): true`
- **Agent 上下文禁用**：在子 Agent 中无法使用

---

## 2. 功能点目的

### 2.1 主要功能

1. **权限模式转换**：将当前权限模式切换到 `'plan'`
2. **状态保存**：保存进入 plan 模式前的模式（`prePlanMode`），用于退出时恢复
3. **Auto 模式协调**：处理与 Auto 模式的交互（激活/停用分类器）
4. **用户引导**：向模型提供 plan 模式下的工作指引

### 2.2 双路径执行机制

EnterPlanMode 有两条执行路径：

| 路径 | 触发方式 | 核心执行者 |
|-----|---------|-----------|
| **UI 路径** | 用户通过 `/plan` 命令或权限对话框确认 | `EnterPlanModePermissionRequest` 组件 |
| **Tool 路径** | 模型调用 `EnterPlanMode` 工具 | `EnterPlanModeTool.call()` |

两条路径最终都会调用相同的底层函数：
- `handlePlanModeTransition()` - 标记模式转换状态
- `prepareContextForPlanMode()` - 准备权限上下文
- `applyPermissionUpdate()` - 应用权限更新

---

## 3. 具体技术实现

### 3.1 文件结构

```
src/tools/EnterPlanModeTool/
├── EnterPlanModeTool.ts    # 主工具实现（126行）
├── UI.tsx                  # UI 渲染组件（33行）
├── constants.ts            # 工具名称常量（1行）
└── prompt.ts               # 系统提示词（170行）
```

### 3.2 核心数据结构

#### 3.2.1 输入输出 Schema

```typescript
// 输入：空对象（无需参数）
const inputSchema = z.strictObject({})

// 输出：确认消息
const outputSchema = z.object({
  message: z.string(),
})
```

#### 3.2.2 权限更新类型

```typescript
// 进入 plan 模式时的权限更新
{
  type: 'setMode',
  mode: 'plan',
  destination: 'session'
}
```

### 3.3 关键执行流程

#### 3.3.1 Tool.call() 执行流程

```typescript
async call(_input, context) {
  // 1. 禁止在 Agent 上下文中使用
  if (context.agentId) {
    throw new Error('EnterPlanMode tool cannot be used in agent contexts')
  }

  // 2. 获取当前状态并标记模式转换
  const appState = context.getAppState()
  handlePlanModeTransition(appState.toolPermissionContext.mode, 'plan')

  // 3. 更新权限上下文
  context.setAppState(prev => ({
    ...prev,
    toolPermissionContext: applyPermissionUpdate(
      prepareContextForPlanMode(prev.toolPermissionContext),
      { type: 'setMode', mode: 'plan', destination: 'session' },
    ),
  }))

  // 4. 返回确认消息
  return {
    data: {
      message: 'Entered plan mode. You should now focus on exploring...'
    }
  }
}
```

#### 3.3.2 prepareContextForPlanMode 详细逻辑

```typescript
export function prepareContextForPlanMode(context: ToolPermissionContext): ToolPermissionContext {
  const currentMode = context.mode
  if (currentMode === 'plan') return context

  if (feature('TRANSCRIPT_CLASSIFIER')) {
    const planAutoMode = shouldPlanUseAutoMode()

    // 场景1：当前是 auto 模式
    if (currentMode === 'auto') {
      if (planAutoMode) {
        // 用户在 plan 中也使用 auto，保持 auto 激活
        return { ...context, prePlanMode: 'auto' }
      }
      // 停用 auto，恢复危险权限
      autoModeStateModule?.setAutoModeActive(false)
      setNeedsAutoModeExitAttachment(true)
      return {
        ...restoreDangerousPermissions(context),
        prePlanMode: 'auto',
      }
    }

    // 场景2：非 auto 模式，但用户在 plan 中启用 auto
    if (planAutoMode && currentMode !== 'bypassPermissions') {
      autoModeStateModule?.setAutoModeActive(true)
      return {
        ...stripDangerousPermissionsForAutoMode(context),
        prePlanMode: currentMode,
      }
    }
  }

  // 场景3：普通 plan 进入
  return { ...context, prePlanMode: currentMode }
}
```

### 3.4 提示词策略

工具提供两套提示词，根据 `USER_TYPE` 环境变量切换：

#### 3.4.1 外部用户提示词（`getEnterPlanModeToolPromptExternal`）

- **使用门槛较低**：建议对任何非平凡任务使用
- **详细的工作流程说明**：6步 plan 模式工作流程
- **丰富的使用示例**：7个 GOOD 示例，3个 BAD 示例

#### 3.4.2 Ant 内部提示词（`getEnterPlanModeToolPromptAnt`）

- **使用门槛较高**：仅在真正存在架构歧义时使用
- **鼓励直接开始**："When in doubt, prefer starting work"
- **简化的示例**：2个 GOOD 示例，4个 BAD 示例

#### 3.4.3 Interview Phase 适配

当 `isPlanModeInterviewPhaseEnabled()` 返回 true 时：
- 省略 "What Happens in Plan Mode" 章节
- 详细的工作流程通过 `plan_mode` attachment 提供

### 3.5 UI 渲染

#### 3.5.1 工具使用消息

```typescript
export function renderToolUseMessage(): React.ReactNode {
  return null  // 不显示工具使用消息
}
```

#### 3.5.2 工具结果消息

```typescript
export function renderToolResultMessage(): React.ReactNode {
  return (
    <Box flexDirection="column" marginTop={1}>
      <Box flexDirection="row">
        <Text color={getModeColor('plan')}>{BLACK_CIRCLE}</Text>
        <Text> Entered plan mode</Text>
      </Box>
      <Box paddingLeft={2}>
        <Text dimColor>
          Claude is now exploring and designing an implementation approach.
        </Text>
      </Box>
    </Box>
  )
}
```

#### 3.5.3 被拒绝消息

```typescript
export function renderToolUseRejectedMessage(): React.ReactNode {
  return (
    <Box flexDirection="row" marginTop={1}>
      <Text color={getModeColor('default')}>{BLACK_CIRCLE}</Text>
      <Text> User declined to enter plan mode</Text>
    </Box>
  )
}
```

### 3.6 结果映射到 API

```typescript
mapToolResultToToolResultBlockParam({ message }, toolUseID) {
  const instructions = isPlanModeInterviewPhaseEnabled()
    ? `${message}\n\nDO NOT write or edit any files except the plan file...`
    : `${message}\n\nIn plan mode, you should:\n1. Thoroughly explore...\n2. Identify patterns...`

  return {
    type: 'tool_result',
    content: instructions,
    tool_use_id: toolUseID,
  }
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 调用链

```
用户输入: "Add user authentication"
    ↓
模型决策：任务复杂，需要规划
    ↓
EnterPlanModeTool.call()
    ├── 检查：agentId ? throw Error : continue
    ├── handlePlanModeTransition(fromMode, 'plan')
    │   └── src/bootstrap/state.ts:1349
    ├── prepareContextForPlanMode(context)
    │   └── src/utils/permissions/permissionSetup.ts:1462
    ├── applyPermissionUpdate(context, {type: 'setMode', mode: 'plan'})
    │   └── src/utils/permissions/PermissionUpdate.ts:55
    └── context.setAppState(...)
```

### 4.2 核心依赖文件

| 文件 | 导出/功能 | 在本工具中的用途 |
|-----|----------|----------------|
| `src/bootstrap/state.ts` | `handlePlanModeTransition`, `getAllowedChannels` | 全局状态管理，模式转换标记 |
| `src/Tool.ts` | `Tool`, `buildTool`, `ToolDef` | 工具基类和构建函数 |
| `src/utils/permissions/permissionSetup.ts` | `prepareContextForPlanMode` | Plan 模式上下文准备 |
| `src/utils/permissions/PermissionUpdate.ts` | `applyPermissionUpdate` | 应用权限更新 |
| `src/utils/planModeV2.ts` | `isPlanModeInterviewPhaseEnabled` | Interview phase 检测 |
| `src/utils/lazySchema.ts` | `lazySchema` | 延迟加载 Zod schema |

### 4.3 相关组件

| 文件 | 功能 | 关系 |
|-----|------|------|
| `src/components/permissions/EnterPlanModePermissionRequest/EnterPlanModePermissionRequest.tsx` | 权限请求对话框 | UI 路径执行者 |
| `src/tools/ExitPlanModeTool/ExitPlanModeV2Tool.ts` | 退出 Plan 模式 | 配对工具 |
| `src/commands/plan/plan.tsx` | `/plan` 命令 | 命令行入口 |

---

## 5. 依赖与外部交互

### 5.1 权限系统集成

```
EnterPlanModeTool
    ↓
ToolPermissionContext (mode: 'plan')
    ↓
PermissionMode: 'default' | 'plan' | 'acceptEdits' | 'bypassPermissions' | 'auto'
    ↓
PermissionUpdate: {type: 'setMode', mode: 'plan', destination: 'session'}
```

### 5.2 Auto Mode 交互

当 `TRANSCRIPT_CLASSIFIER` 特性启用时：

```
进入 Plan 模式
    ├── 从 auto 进入
    │   ├── planAutoMode=true: 保持 auto 激活
    │   └── planAutoMode=false: 停用 auto，恢复权限
    ├── 从非 auto 进入
    │   ├── planAutoMode=true: 激活 auto，剥离危险权限
    │   └── planAutoMode=false: 普通 plan 进入
    └── 从 bypassPermissions 进入
        └── 永远不在 plan 中启用 auto
```

### 5.3 与 ExitPlanModeV2Tool 的协作

```
EnterPlanModeTool                    ExitPlanModeV2Tool
       ↓                                      ↓
  保存 prePlanMode                    读取 prePlanMode
       ↓                                      ↓
  设置 mode='plan'                    恢复 mode=prePlanMode
       ↓                                      ↓
  剥离/恢复危险权限                   恢复/保持危险权限
       ↓                                      ↓
  设置 autoModeActive                 恢复 autoModeActive
```

### 5.4 KAIROS 通道禁用

当 `--channels` 标志激活时：

```typescript
isEnabled() {
  if ((feature('KAIROS') || feature('KAIROS_CHANNELS')) &&
      getAllowedChannels().length > 0) {
    return false  // 禁用 EnterPlanMode
  }
  return true
}
```

原因：ExitPlanMode 的批准对话框需要终端，而通道用户可能在 Telegram/Discord 上。

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 双轨执行风险

**问题**：UI 路径（`EnterPlanModePermissionRequest`）和 Tool 路径（`EnterPlanModeTool.call()`）都执行相同的权限更新逻辑。

**潜在问题**：
- 虽然 `handlePlanModeTransition` 是幂等的，但重复执行增加了理解成本
- 如果两条路径的实现出现分歧，会导致不一致的行为

**代码示例**：
```typescript
// EnterPlanModePermissionRequest.tsx
handleResponse("yes") {
  handlePlanModeTransition(toolPermissionContextMode, "plan");
  toolUseConfirm.onAllow({}, [{type: "setMode", mode: "plan", destination: "session"}]);
}

// EnterPlanModeTool.ts
call() {
  handlePlanModeTransition(appState.toolPermissionContext.mode, 'plan')
  context.setAppState(prev => ({
    toolPermissionContext: applyPermissionUpdate(
      prepareContextForPlanMode(prev.toolPermissionContext),
      {type: 'setMode', mode: 'plan', destination: 'session'}
    )
  }))
}
```

#### 6.1.2 Agent 上下文禁用但不明确

**问题**：工具在 Agent 上下文中会抛出错误，但这个限制没有在提示词中说明。

**潜在问题**：
- 子 Agent 可能尝试调用该工具，导致意外错误
- 用户可能不清楚为什么 plan 模式在 Agent 中不可用

#### 6.1.3 无测试覆盖

**问题**：经全局检索，`EnterPlanModeTool` 及其相关组件**没有任何 `.test.*` 或 `.spec.*` 文件覆盖**。

**风险**：
- 回归风险高
- 重构时缺乏安全保障

### 6.2 边界情况

#### 6.2.1 快速模式切换

`handlePlanModeTransition` 处理了快速切换场景：

```typescript
export function handlePlanModeTransition(fromMode: string, toMode: string): void {
  // 进入 plan 模式时清除 pending exit attachment
  if (toMode === 'plan' && fromMode !== 'plan') {
    STATE.needsPlanModeExitAttachment = false
  }
  // 退出 plan 模式时触发 exit attachment
  if (fromMode === 'plan' && toMode !== 'plan') {
    STATE.needsPlanModeExitAttachment = true
  }
}
```

这防止了用户快速切换时同时发送进入和退出附件。

#### 6.2.2 从 bypassPermissions 进入 Plan

`prepareContextForPlanMode` 明确排除了这种情况：

```typescript
if (planAutoMode && currentMode !== 'bypassPermissions') {
  // 在 plan 中启用 auto
}
```

这是安全设计：从 bypassPermissions 进入 plan 时，绝不启用 auto 模式。

### 6.3 改进建议

#### 6.3.1 增加测试覆盖

建议新增测试文件 `src/tools/EnterPlanModeTool/EnterPlanModeTool.test.ts`，覆盖：

```typescript
// 建议测试用例
describe('EnterPlanModeTool', () => {
  it('should throw error when called in agent context')
  it('should transition to plan mode from default mode')
  it('should transition to plan mode from auto mode (with planAutoMode=false)')
  it('should keep auto active when planAutoMode=true')
  it('should save prePlanMode correctly')
  it('should be disabled when channels are active')
  it('should render correct UI for success')
  it('should render correct UI for rejection')
})
```

#### 6.3.2 统一执行路径

建议将权限更新逻辑提取到单一函数：

```typescript
// 建议新增函数
export function enterPlanMode(
  context: ToolUseContext,
  entryMethod: 'tool' | 'ui' | 'command'
): void {
  const appState = context.getAppState()
  handlePlanModeTransition(appState.toolPermissionContext.mode, 'plan')
  
  context.setAppState(prev => ({
    ...prev,
    toolPermissionContext: applyPermissionUpdate(
      prepareContextForPlanMode(prev.toolPermissionContext),
      { type: 'setMode', mode: 'plan', destination: 'session' }
    ),
  }))
  
  logEvent('tengu_plan_enter', { entryMethod })
}
```

#### 6.3.3 改进 Agent 上下文处理

建议：
1. 在提示词中明确说明 Agent 上下文限制
2. 或者考虑支持子 Agent 的 plan 模式（需要重新设计）

#### 6.3.4 添加输入验证

虽然当前输入为空对象，但建议添加验证：

```typescript
validateInput(_input, context) {
  if (context.agentId) {
    return {
      result: false,
      message: 'EnterPlanMode cannot be used in agent contexts',
      errorCode: 1
    }
  }
  return { result: true }
}
```

### 6.4 监控建议

建议添加以下指标监控：

```typescript
// 进入 plan 模式
logEvent('tengu_plan_enter', {
  entryMethod: 'tool' | 'command',
  fromMode: string,
  interviewPhaseEnabled: boolean,
})

// 被拒绝进入
logEvent('tengu_plan_enter_rejected', {
  fromMode: string,
})

// Agent 上下文错误
logEvent('tengu_plan_enter_agent_error', {
  agentId: string,
})
```

---

## 7. 附录

### 7.1 相关常量和类型

```typescript
// src/tools/EnterPlanModeTool/constants.ts
export const ENTER_PLAN_MODE_TOOL_NAME = 'EnterPlanMode'

// src/types/permissions.ts
export type PermissionMode = 
  | 'default' 
  | 'plan' 
  | 'acceptEdits' 
  | 'bypassPermissions' 
  | 'auto'
```

### 7.2 相关环境变量

| 环境变量 | 作用 |
|---------|------|
| `USER_TYPE` | 决定使用哪套提示词（`'ant'` 或其他） |
| `CLAUDE_CODE_PLAN_MODE_INTERVIEW_PHASE` | 控制 interview phase 开关 |
| `KAIROS` / `KAIROS_CHANNELS` | 控制通道功能 |

### 7.3 特性开关

| 特性 | 作用 |
|-----|------|
| `TRANSCRIPT_CLASSIFIER` | 启用 Auto 模式相关功能 |
| `tengu_plan_mode_interview_phase` | 启用 interview phase |
| `tengu_auto_mode_config` | Auto 模式配置 |

---

*文档生成时间：2026-04-01*
*基于代码版本：src/tools/EnterPlanModeTool/*
