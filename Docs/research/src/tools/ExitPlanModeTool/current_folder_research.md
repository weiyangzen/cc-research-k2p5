# ExitPlanModeTool 深度研究文档

## 1. 场景与职责

### 1.1 核心定位

ExitPlanModeTool（退出计划模式工具）是 Claude Code 中负责**计划模式生命周期管理**的关键组件。它作为计划模式的"出口"，承担着以下核心职责：

- **计划审批流程**：当 AI 完成计划编写后，通过此工具向用户展示计划并请求审批
- **模式状态转换**：在计划模式（plan mode）与执行模式（default/auto/acceptEdits/bypassPermissions）之间进行切换
- **权限上下文管理**：处理模式切换时的权限规则恢复/剥离（特别是 auto mode 的危险权限处理）
- **团队协作支持**：支持 teammate（子代理）向 team lead（团队负责人）提交计划审批请求

### 1.2 使用场景

| 场景 | 描述 |
|------|------|
| **标准计划审批** | 用户在计划模式下完成探索后，AI 调用 ExitPlanMode 请求用户审批计划 |
| **计划编辑后审批** | 用户通过 Ctrl+G 在外部编辑器中修改计划文件后，重新提交审批 |
| **Teammate 计划提交** | 子代理完成计划后，向团队负责人发送计划审批请求（通过 Mailbox） |
| **Auto Mode 恢复** | 退出计划模式时，根据 prePlanMode 恢复到之前的模式（如 auto mode） |
| **Clear Context 执行** | 用户选择"清除上下文并执行"选项，触发上下文清理后执行计划 |

### 1.3 与 EnterPlanModeTool 的关系

ExitPlanModeTool 与 EnterPlanModeTool 形成完整的计划模式闭环：

```
EnterPlanModeTool (入口) -> [计划模式期间] -> ExitPlanModeTool (出口)
     ↓                                              ↓
设置 mode='plan'                              恢复 prePlanMode
保存 prePlanMode                              处理计划审批
```

---

## 2. 功能点目的

### 2.1 主要功能模块

#### 2.1.1 计划审批与展示

- **目的**：将 AI 编写的计划展示给用户，获取用户确认
- **实现**：通过 `ExitPlanModePermissionRequest` UI 组件渲染计划内容，支持 Markdown 渲染
- **编辑支持**：用户可通过 Ctrl+G 在外部编辑器中修改计划文件（V2 版本）

#### 2.1.2 权限模式切换

- **目的**：根据用户选择切换到适当的执行模式
- **支持的模式选项**：
  - `default`：手动批准编辑（默认）
  - `acceptEdits`：自动接受编辑
  - `bypassPermissions`：绕过权限检查（YOLO 模式）
  - `auto`：自动模式（带分类器）

#### 2.1.3 Teammate 计划提交流程

- **目的**：支持多代理协作场景下的计划审批
- **流程**：
  1. Teammate 调用 ExitPlanModeTool
  2. 检测到 `isTeammate() && isPlanModeRequired()`
  3. 通过 `writeToMailbox` 向 team-lead 发送 `plan_approval_request`
  4. 设置 `awaitingLeaderApproval` 状态
  5. Team lead 审批后通过 Mailbox 返回 `plan_approval_response`

#### 2.1.4 Auto Mode 状态管理

- **目的**：处理计划模式与自动模式之间的状态转换
- **关键逻辑**：
  - 进入计划模式前如处于 auto mode，保存 `prePlanMode='auto'`
  - 退出时如 `prePlanMode='auto'` 且 gate 开启，恢复 auto mode
  - 处理危险权限的剥离（strip）和恢复（restore）

### 2.2 功能特性矩阵

| 特性 | 说明 |
|------|------|
| **V2 版本支持** | 计划存储在磁盘文件（`~/.claude/plans/{slug}.md`），而非工具参数 |
| **Prompt-based 权限** | 支持请求基于提示的权限规则（Ant-only） |
| **Ultraplan 集成** | 支持将计划发送到 Ultraplan（CCR Web）进行细化 |
| **图片附件** | 用户可在拒绝计划时附加图片反馈 |
| **会话自动命名** | 根据计划内容自动生成会话名称 |

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 标准退出流程（非 Teammate）

```typescript
// ExitPlanModeV2Tool.ts 核心流程
async call(input, context) {
  // 1. 获取计划内容（从输入或磁盘文件）
  const plan = inputPlan ?? getPlan(context.agentId)
  
  // 2. 如计划被编辑，写回磁盘并创建快照
  if (inputPlan !== undefined && filePath) {
    await writeFile(filePath, inputPlan, 'utf-8')
    void persistFileSnapshotIfRemote()
  }
  
  // 3. 检查 Teammate 流程（如满足条件则走 Mailbox 流程）
  if (isTeammate() && isPlanModeRequired()) {
    // 发送 plan_approval_request 到 team-lead
    // 返回 awaitingLeaderApproval=true
  }
  
  // 4. 处理权限模式恢复
  context.setAppState(prev => {
    // 恢复 prePlanMode，处理 auto mode 状态
    // 剥离/恢复危险权限
  })
  
  // 5. 返回结果
  return { data: { plan, isAgent, filePath, ... } }
}
```

#### 3.1.2 Teammate 计划提交流程

```typescript
// 发送计划审批请求
const approvalRequest = {
  type: 'plan_approval_request',
  from: agentName,
  timestamp: new Date().toISOString(),
  planFilePath: filePath,
  planContent: plan,
  requestId,  // 格式: plan_approval-{timestamp}@{agentName}@{teamName}
}

await writeToMailbox('team-lead', {
  from: agentName,
  text: jsonStringify(approvalRequest),
  timestamp: new Date().toISOString(),
}, teamName)

// 更新任务状态
setAwaitingPlanApproval(agentTaskId, context.setAppState, true)
```

#### 3.1.3 权限模式转换流程

```typescript
// 处理 prePlanMode 恢复和 auto mode 状态
context.setAppState(prev => {
  setHasExitedPlanMode(true)
  setNeedsPlanModeExitAttachment(true)
  
  let restoreMode = prev.toolPermissionContext.prePlanMode ?? 'default'
  
  // Circuit breaker 检查：如 gate 关闭，fallback 到 default
  if (restoreMode === 'auto' && !isAutoModeGateEnabled()) {
    restoreMode = 'default'
  }
  
  // 设置 auto mode 活跃状态
  const autoWasUsedDuringPlan = autoModeStateModule?.isAutoModeActive() ?? false
  autoModeStateModule?.setAutoModeActive(finalRestoringAuto)
  
  // 处理危险权限
  if (restoringToAuto) {
    baseContext = stripDangerousPermissionsForAutoMode(baseContext)
  } else if (prev.toolPermissionContext.strippedDangerousRules) {
    baseContext = restoreDangerousPermissions(baseContext)
  }
  
  return {
    ...prev,
    toolPermissionContext: {
      ...baseContext,
      mode: restoreMode,
      prePlanMode: undefined,
    },
  }
})
```

### 3.2 数据结构

#### 3.2.1 输入 Schema

```typescript
// 内部输入（模型调用时）
const inputSchema = z.strictObject({
  allowedPrompts: z.array(z.object({
    tool: z.enum(['Bash']),
    prompt: z.string(),  // 语义描述，如 "run tests"
  })).optional(),
}).passthrough()

// SDK 输入（包含注入字段）
const _sdkInputSchema = inputSchema.extend({
  plan: z.string().optional(),        // 由 normalizeToolInput 注入
  planFilePath: z.string().optional(), // 由 normalizeToolInput 注入
})
```

#### 3.2.2 输出 Schema

```typescript
const outputSchema = z.object({
  plan: z.string().nullable(),           // 展示给用户的计划
  isAgent: z.boolean(),                  // 是否来自 Agent
  filePath: z.string().optional(),       // 计划文件路径
  hasTaskTool: z.boolean().optional(),   // 是否有 Agent 工具可用
  planWasEdited: z.boolean().optional(), // 计划是否被用户编辑
  awaitingLeaderApproval: z.boolean().optional(), // Teammate 等待审批
  requestId: z.string().optional(),      // 审批请求 ID
})
```

#### 3.2.3 PlanApprovalRequestMessage 结构

```typescript
// teammateMailbox.ts 中定义
const PlanApprovalRequestMessageSchema = z.object({
  type: z.literal('plan_approval_request'),
  from: z.string(),           // 请求者 agent 名称
  timestamp: z.string(),      // ISO 8601 时间戳
  planFilePath: z.string(),   // 计划文件路径
  planContent: z.string(),    // 计划内容
  requestId: z.string(),      // 唯一请求 ID
})
```

### 3.3 关键协议与命令

#### 3.3.1 工具名称常量

```typescript
// constants.ts
export const EXIT_PLAN_MODE_TOOL_NAME = 'ExitPlanMode'
export const EXIT_PLAN_MODE_V2_TOOL_NAME = 'ExitPlanMode'  // V1/V2 共用名称
```

#### 3.3.2 Mailbox 消息类型

```typescript
// 计划审批请求（Teammate -> Team Lead）
{
  type: 'plan_approval_request',
  from: string,
  timestamp: string,
  planFilePath: string,
  planContent: string,
  requestId: string,
}

// 计划审批响应（Team Lead -> Teammate）
{
  type: 'plan_approval_response',
  requestId: string,
  approved: boolean,
  feedback: string?,       // 拒绝时的反馈
  timestamp: string,
  permissionMode: PermissionMode?, // 批准时的执行模式
}
```

#### 3.3.3 权限更新构建

```typescript
// ExitPlanModePermissionRequest.tsx
function buildPermissionUpdates(mode: PermissionMode, allowedPrompts?: AllowedPrompt[]): PermissionUpdate[] {
  const updates: PermissionUpdate[] = [{
    type: 'setMode',
    mode: toExternalPermissionMode(mode),
    destination: 'session'
  }]
  
  // 添加 prompt-based 权限规则（Ant-only）
  if (isClassifierPermissionsEnabled() && allowedPrompts?.length > 0) {
    updates.push({
      type: 'addRules',
      rules: allowedPrompts.map(p => ({
        toolName: p.tool,
        ruleContent: createPromptRuleContent(p.prompt)
      })),
      behavior: 'allow',
      destination: 'session'
    })
  }
  return updates
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心实现文件

| 文件 | 职责 |
|------|------|
| `src/tools/ExitPlanModeTool/ExitPlanModeV2Tool.ts` | 工具主实现，包含 call/validateInput/checkPermissions 逻辑 |
| `src/tools/ExitPlanModeTool/UI.tsx` | 工具结果渲染组件（Ink/React） |
| `src/tools/ExitPlanModeTool/prompt.ts` | 工具提示词（Prompt）定义 |
| `src/tools/ExitPlanModeTool/constants.ts` | 工具名称常量 |

### 4.2 权限审批 UI 文件

| 文件 | 职责 |
|------|------|
| `src/components/permissions/ExitPlanModePermissionRequest/ExitPlanModePermissionRequest.tsx` | 计划审批对话框主组件，处理用户交互 |

### 4.3 依赖工具与工具类

| 文件 | 职责 |
|------|------|
| `src/tools/EnterPlanModeTool/EnterPlanModeTool.ts` | 计划模式入口工具，与 ExitPlanMode 形成闭环 |
| `src/utils/plans.ts` | 计划文件读写、slug 管理、恢复逻辑 |
| `src/utils/teammate.ts` | Teammate 身份检测（isTeammate, isPlanModeRequired） |
| `src/utils/teammateMailbox.ts` | Mailbox 消息系统（writeToMailbox, PlanApprovalRequestMessage） |
| `src/utils/inProcessTeammateHelpers.ts` | In-process teammate 辅助函数（setAwaitingPlanApproval） |
| `src/utils/permissions/permissionSetup.ts` | 权限模式转换、危险权限剥离/恢复 |
| `src/utils/permissions/autoModeState.ts` | Auto mode 状态管理 |

### 4.4 状态管理文件

| 文件 | 职责 |
|------|------|
| `src/bootstrap/state.ts` | 全局状态管理（hasExitedPlanMode, needsPlanModeExitAttachment） |
| `src/state/AppStateStore.ts` | AppState 类型定义与状态存储 |

### 4.5 关键代码路径流程图

```
模型调用 ExitPlanMode
    ↓
ToolExecutor.executeTool
    ↓
ExitPlanModeV2Tool.call()
    ├── 获取计划内容 (getPlan / input.plan)
    ├── 检查 Teammate 流程
    │   └── 是 -> writeToMailbox('team-lead', plan_approval_request)
    │   └── 更新任务状态 (setAwaitingPlanApproval)
    └── 非 Teammate -> 权限模式恢复
        ├── 计算 restoreMode
        ├── 处理 auto mode 状态
        ├── 剥离/恢复危险权限
        └── 更新 AppState
    ↓
返回 Output -> mapToolResultToToolResultBlockParam
    ↓
UI.tsx renderToolResultMessage 渲染结果
```

### 4.6 权限审批 UI 流程

```
PermissionRequest.tsx 检测到 ExitPlanModeTool
    ↓
渲染 ExitPlanModePermissionRequest 组件
    ↓
用户选择选项
    ├── Yes + 模式选项 -> onAllow(updatedInput, permissionUpdates)
    ├── No + 反馈 -> onReject(feedback)
    └── Ultraplan -> launchUltraplan()
```

---

## 5. 依赖与外部交互

### 5.1 直接依赖模块

```typescript
// ExitPlanModeV2Tool.ts 导入依赖
import { feature } from 'bun:bundle'
import { writeFile } from 'fs/promises'
import { z } from 'zod/v4'

// 内部状态与工具
import { getAllowedChannels, hasExitedPlanModeInSession, ... } from '../../bootstrap/state.js'
import { logEvent } from '../../services/analytics/index.js'
import { buildTool, type Tool, type ToolDef } from '../../Tool.js'
import { formatAgentId, generateRequestId } from '../../utils/agentId.js'
import { isAgentSwarmsEnabled } from '../../utils/agentSwarmsEnabled.js'
import { findInProcessTeammateTaskId, setAwaitingPlanApproval } from '../../utils/inProcessTeammateHelpers.js'
import { getPlan, getPlanFilePath, persistFileSnapshotIfRemote } from '../../utils/plans.js'
import { getAgentName, getTeamName, isPlanModeRequired, isTeammate } from '../../utils/teammate.js'
import { writeToMailbox } from '../../utils/teammateMailbox.js'

// 条件导入（TRANSCRIPT_CLASSIFIER feature）
const autoModeStateModule = feature('TRANSCRIPT_CLASSIFIER')
  ? require('../../utils/permissions/autoModeState.js')
  : null
const permissionSetupModule = feature('TRANSCRIPT_CLASSIFIER')
  ? require('../../utils/permissions/permissionSetup.js')
  : null
```

### 5.2 外部交互接口

#### 5.2.1 Mailbox 系统

```typescript
// 写入团队负责人邮箱
await writeToMailbox(
  'team-lead',
  {
    from: agentName,
    text: jsonStringify(approvalRequest),
    timestamp: new Date().toISOString(),
  },
  teamName,
)
```

#### 5.2.2 文件系统交互

```typescript
// 计划文件写入
await writeFile(filePath, inputPlan, 'utf-8').catch(e => logError(e))

// 远程会话文件快照
void persistFileSnapshotIfRemote()
```

#### 5.2.3 Analytics 事件

```typescript
// 退出计划模式事件
logEvent('tengu_exit_plan_mode_called_outside_plan', {
  model: options.mainLoopModel,
  mode: mode,
  hasExitedPlanModeInSession: hasExitedPlanModeInSession(),
})

// 计划退出事件（ExitPlanModePermissionRequest）
logEvent('tengu_plan_exit', {
  planLengthChars: currentPlan.length,
  outcome: value,
  clearContext: true,
  interviewPhaseEnabled: isPlanModeInterviewPhaseEnabled(),
  planStructureVariant,
  hasFeedback: !!acceptFeedback,
})
```

### 5.3 Feature Flag 依赖

| Feature Flag | 用途 |
|--------------|------|
| `TRANSCRIPT_CLASSIFIER` | Auto mode 功能开关，控制危险权限剥离/恢复逻辑 |
| `KAIROS` / `KAIROS_CHANNELS` | 控制工具启用（channels 激活时禁用计划模式） |
| `ULTRAPLAN` | Ultraplan 按钮显示控制 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 模式状态不一致风险

**风险描述**：在权限模式转换过程中，如发生异常或并发操作，可能导致 `prePlanMode` 与 actual mode 不一致。

**代码中的防御措施**：
```typescript
// 检查当前 mode 是否为 plan，避免重复处理
context.setAppState(prev => {
  if (prev.toolPermissionContext.mode !== 'plan') return prev
  // ...
})
```

#### 6.1.2 Teammate 审批请求丢失风险

**风险描述**：Mailbox 写入可能失败，导致 team lead 未收到计划审批请求。

**当前处理**：`writeToMailbox` 内部有错误日志，但无重试机制。

#### 6.1.3 Auto Mode Gate 状态竞态

**风险描述**：`isAutoModeGateEnabled()` 是同步检查，但实际的 gate 状态可能正在异步更新中。

**防御措施**：使用 `verifyAutoModeGateAccess` 进行异步验证，返回 transform function 而非直接修改状态。

### 6.2 边界条件

| 边界条件 | 处理逻辑 |
|----------|----------|
| **空计划** | UI 显示简化对话框，仅询问是否退出计划模式 |
| **非计划模式调用** | `validateInput` 返回错误，提示"You are not in plan mode" |
| **Channels 激活** | `isEnabled()` 返回 false，禁用工具 |
| **Teammate + 非 planModeRequired** | 直接退出，无需审批（自愿计划模式） |
| **Gate 关闭时恢复 auto** | Fallback 到 default 模式，显示通知 |

### 6.3 改进建议

#### 6.3.1 增强错误处理

```typescript
// 建议：为 Mailbox 写入添加重试机制
async function writeToMailboxWithRetry(recipient, message, teamName, maxRetries = 3) {
  for (let i = 0; i < maxRetries; i++) {
    try {
      await writeToMailbox(recipient, message, teamName)
      return
    } catch (e) {
      if (i === maxRetries - 1) throw e
      await sleep(100 * Math.pow(2, i))
    }
  }
}
```

#### 6.3.2 计划审批超时机制

当前 Teammate 的计划审批请求无超时机制，建议添加：
- 审批请求超时（如 30 分钟）
- 超时后自动取消任务或通知用户

#### 6.3.3 计划版本管理

当前计划文件被编辑后无版本历史，建议：
- 保留计划文件的历史版本
- 在审批 UI 中显示修改对比

#### 6.3.4 权限模式转换原子性

当前权限模式转换涉及多个状态更新（mode, prePlanMode, strippedDangerousRules, autoModeActive），建议：
- 使用事务性更新确保原子性
- 或添加状态一致性检查机制

### 6.4 测试建议

| 测试场景 | 优先级 |
|----------|--------|
| 标准计划审批流程 | P0 |
| Teammate 计划提交流程 | P0 |
| Auto mode 进入/退出 | P1 |
| 危险权限剥离/恢复 | P1 |
| 空计划处理 | P1 |
| 非计划模式调用拒绝 | P1 |
| Gate 关闭时 fallback | P2 |
| 计划文件编辑后同步 | P2 |
