# ExitPlanModePermissionRequest 组件研究文档

## 1. 场景与职责

### 1.1 组件定位

`ExitPlanModePermissionRequest` 是 Claude Code CLI 中负责处理**退出计划模式 (Plan Mode)** 权限请求的核心 UI 组件。当 AI 完成代码实现计划的编写并准备进入执行阶段时，该组件向用户展示计划内容并收集用户的执行偏好。

### 1.2 核心职责

1. **计划展示**: 渲染 Markdown 格式的计划内容供用户审阅
2. **执行模式选择**: 提供多种执行模式选项（默认模式、自动接受编辑、绕过权限、自动模式等）
3. **计划编辑**: 支持通过外部编辑器 (Ctrl+G) 修改计划内容
4. **反馈收集**: 允许用户拒绝计划并提供修改建议
5. **图像附件**: 支持粘贴图像作为计划反馈的附件
6. **Ultraplan 集成**: 支持将计划发送到远程 Claude Code Web 会话进行优化

### 1.3 使用场景

| 场景 | 描述 |
|------|------|
| 计划审批 | AI 完成计划编写后请求用户确认 |
| 模式切换 | 用户选择以何种权限模式执行计划 |
| 计划编辑 | 用户发现计划问题需要修改 |
| 远程优化 | 用户选择使用 Ultraplan 功能优化计划 |
| 团队协作 | Teammate 模式下向 leader 提交计划审批 |

---

## 2. 功能点目的

### 2.1 计划展示与审批

- **目的**: 让用户审阅 AI 生成的实现计划
- **实现**: 通过 `Markdown` 组件渲染计划内容，支持语法高亮
- **文件关联**: `src/tools/ExitPlanModeTool/ExitPlanModeV2Tool.ts` 从磁盘读取计划文件

### 2.2 执行模式选择

- **目的**: 允许用户选择执行计划时的权限模式
- **可选模式**:
  - `default`: 默认模式，每个工具使用都需要审批
  - `acceptEdits`: 自动接受文件编辑
  - `bypassPermissions`: 绕过所有权限检查（YOLO 模式）
  - `auto`: 自动模式（Ant-only，基于分类器自动审批）

### 2.3 上下文清理选项

- **目的**: 允许用户在执行计划前清理对话上下文，避免 token 超限
- **实现**: `showClearContext` 设置控制是否显示清理选项
- **触发**: 通过 `initialMessage.clearContext` 标志传递给 REPL

### 2.4 计划编辑功能

- **目的**: 允许用户在执行前修改计划
- **快捷键**: `Ctrl+G` 打开外部编辑器
- **支持编辑器**: VS Code、Cursor、Zed 等（通过 `getExternalEditor()` 获取）
- **V1/V2 差异**: 
  - V1: 编辑内存中的计划内容
  - V2: 直接编辑磁盘上的计划文件

### 2.5 Ultraplan 集成

- **目的**: 将计划发送到远程 Claude Code Web 会话进行多智能体优化
- **触发**: 用户选择 "No, refine with Ultraplan" 选项
- **实现**: 调用 `launchUltraplan()` 函数创建远程会话

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 ResponseValue 类型

```typescript
type ResponseValue = 
  | 'yes-bypass-permissions'      // 绕过权限执行
  | 'yes-accept-edits'            // 自动接受编辑（清理上下文）
  | 'yes-accept-edits-keep-context' // 自动接受编辑（保留上下文）
  | 'yes-default-keep-context'    // 默认模式（保留上下文）
  | 'yes-resume-auto-mode'        // 恢复自动模式
  | 'yes-auto-clear-context'      // 自动模式 + 清理上下文
  | 'ultraplan'                   // 发送到 Ultraplan
  | 'no';                         // 拒绝，继续计划模式
```

#### 3.1.2 PermissionUpdate 结构

```typescript
interface PermissionUpdate {
  type: 'setMode' | 'addRules' | 'removeRules' | 'replaceRules';
  mode?: ExternalPermissionMode;
  rules?: Array<{ toolName: string; ruleContent?: string }>;
  behavior?: 'allow' | 'deny' | 'ask';
  destination: 'userSettings' | 'projectSettings' | 'localSettings' | 'session' | 'cliArg';
}
```

#### 3.1.3 AllowedPrompt 结构（Ant-only）

```typescript
interface AllowedPrompt {
  tool: 'Bash';                    // 目前仅支持 Bash
  prompt: string;                  // 语义描述，如 "run tests"
}
```

### 3.2 关键流程

#### 3.2.1 计划审批流程

```
┌─────────────────┐     ┌──────────────────────────┐     ┌─────────────────┐
│ ExitPlanModeV2  │────▶│ ExitPlanModePermission   │────▶│ 用户选择选项    │
│ Tool.call()     │     │ Request 组件渲染         │     │                 │
└─────────────────┘     └──────────────────────────┘     └─────────────────┘
                                                                   │
           ┌───────────────────────────────────────────────────────┘
           ▼
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│ handleResponse  │────▶│ 设置 initial    │────▶│ REPL 检测并     │
│ 处理用户选择    │     │ Message         │     │ 触发执行        │
└─────────────────┘     └─────────────────┘     └─────────────────┘
```

#### 3.2.2 清理上下文执行流程

当用户选择清理上下文选项时：

1. 调用 `autoNameSessionFromPlan()` 自动生成会话名称
2. 构造 `initialMessage` 包含：
   - `message`: 用户消息 "Implement the following plan:\n\n{plan}"
   - `clearContext: true`: 标记需要清理上下文
   - `mode`: 选定的权限模式
   - `allowedPrompts`: 计划请求的语义权限
3. 调用 `onReject()` 关闭权限对话框
4. REPL 检测到 `initialMessage` 后触发上下文清理和新查询

#### 3.2.3 保留上下文执行流程

当用户选择保留上下文选项时：

1. 调用 `setHasExitedPlanMode(true)` 标记已退出计划模式
2. 调用 `setNeedsPlanModeExitAttachment(true)` 触发退出附件
3. 调用 `toolUseConfirm.onAllow()` 传递：
   - `updatedInput`: 更新后的工具输入（包含编辑后的计划）
   - `permissionUpdates`: 权限更新列表
   - `acceptFeedback`: 用户反馈（如有）

### 3.3 权限模式转换

```typescript
// 模式映射关系
const standardModes: Record<string, PermissionMode> = {
  'yes-bypass-permissions': 'bypassPermissions',
  'yes-accept-edits': 'acceptEdits'
};

const keepContextModes: Record<string, PermissionMode> = {
  'yes-accept-edits-keep-context': toolPermissionContext.isBypassPermissionsModeAvailable ? 'bypassPermissions' : 'acceptEdits',
  'yes-default-keep-context': 'default',
  'yes-resume-auto-mode': 'default'  // 当 auto gate 关闭时的回退
};
```

### 3.4 自动模式状态管理

```typescript
// 检查计划期间是否使用了自动模式
const autoWasUsedDuringPlan = autoModeStateModule?.isAutoModeActive() ?? false;

if (autoWasUsedDuringPlan && !goingToAuto) {
  // 退出自动模式，恢复权限
  autoModeStateModule?.setAutoModeActive(false);
  setNeedsAutoModeExitAttachment(true);
  setAppState(prev => ({
    ...prev,
    toolPermissionContext: {
      ...restoreDangerousPermissions(prev.toolPermissionContext),
      prePlanMode: undefined
    }
  }));
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件

| 文件路径 | 职责 |
|---------|------|
| `src/components/permissions/ExitPlanModePermissionRequest/ExitPlanModePermissionRequest.tsx` | 主组件实现 |
| `src/tools/ExitPlanModeTool/ExitPlanModeV2Tool.ts` | 工具定义和调用逻辑 |
| `src/tools/ExitPlanModeTool/constants.ts` | 工具名称常量 |
| `src/tools/ExitPlanModeTool/prompt.ts` | 工具提示词 |
| `src/tools/ExitPlanModeTool/UI.tsx` | 工具结果渲染 |

### 4.2 依赖文件

| 文件路径 | 用途 |
|---------|------|
| `src/components/permissions/PermissionRequest.tsx` | 权限请求基础组件和类型定义 |
| `src/components/permissions/PermissionDialog.tsx` | 权限对话框 UI 组件 |
| `src/components/permissions/PermissionRuleExplanation.tsx` | 权限规则解释组件 |
| `src/components/CustomSelect/index.ts` | 选择器组件 |
| `src/utils/plans.ts` | 计划文件读写工具 |
| `src/utils/permissions/PermissionMode.ts` | 权限模式类型和转换 |
| `src/utils/permissions/permissionSetup.ts` | 权限设置和转换工具 |
| `src/utils/permissions/PermissionUpdateSchema.ts` | 权限更新 schema |
| `src/bootstrap/state.ts` | 全局状态管理（plan mode 状态） |
| `src/state/AppStateStore.ts` | AppState 类型定义 |
| `src/state/onChangeAppState.ts` | 状态变更监听（模式同步） |
| `src/commands/ultraplan.tsx` | Ultraplan 功能实现 |

### 4.3 关键代码片段

#### 4.3.1 组件入口

```typescript
// src/components/permissions/ExitPlanModePermissionRequest/ExitPlanModePermissionRequest.tsx
export function ExitPlanModePermissionRequest({
  toolUseConfirm,
  onDone,
  onReject,
  workerBadge,
  setStickyFooter
}: PermissionRequestProps): React.ReactNode {
  // ...
}
```

#### 4.3.2 权限更新构建

```typescript
export function buildPermissionUpdates(
  mode: PermissionMode, 
  allowedPrompts?: AllowedPrompt[]
): PermissionUpdate[] {
  const updates: PermissionUpdate[] = [{
    type: 'setMode',
    mode: toExternalPermissionMode(mode),
    destination: 'session'
  }];

  // Ant-only: 添加语义权限规则
  if (isClassifierPermissionsEnabled() && allowedPrompts?.length > 0) {
    updates.push({
      type: 'addRules',
      rules: allowedPrompts.map(p => ({
        toolName: p.tool,
        ruleContent: createPromptRuleContent(p.prompt)
      })),
      behavior: 'allow',
      destination: 'session'
    });
  }
  return updates;
}
```

#### 4.3.3 选项构建

```typescript
export function buildPlanApprovalOptions({
  showClearContext,
  showUltraplan,
  usedPercent,
  isAutoModeAvailable,
  isBypassPermissionsModeAvailable,
  onFeedbackChange
}): OptionWithDescription<ResponseValue>[] {
  const options: OptionWithDescription<ResponseValue>[] = [];
  
  if (showClearContext) {
    if (feature('TRANSCRIPT_CLASSIFIER') && isAutoModeAvailable) {
      options.push({
        label: `Yes, clear context${usedLabel} and use auto mode`,
        value: 'yes-auto-clear-context'
      });
    } else if (isBypassPermissionsModeAvailable) {
      options.push({
        label: `Yes, clear context${usedLabel} and bypass permissions`,
        value: 'yes-bypass-permissions'
      });
    } else {
      options.push({
        label: `Yes, clear context${usedLabel} and auto-accept edits`,
        value: 'yes-accept-edits'
      });
    }
  }
  // ... 更多选项
}
```

---

## 5. 依赖与外部交互

### 5.1 组件依赖图

```
ExitPlanModePermissionRequest
├── PermissionRequest.tsx (基础类型和组件分发)
├── PermissionDialog.tsx (UI 容器)
├── CustomSelect/ (选择器组件)
├── Markdown.tsx (计划渲染)
├── ExitPlanModeV2Tool.ts (工具调用)
│   └── plans.ts (计划文件操作)
├── permissionSetup.ts (权限转换)
├── PermissionMode.ts (模式类型)
├── ultraplan.tsx (远程优化)
└── bootstrap/state.ts (全局状态)
```

### 5.2 与 REPL 的交互

组件通过 `initialMessage` 与 REPL 通信：

```typescript
// 设置初始消息触发 REPL 执行
setAppState(prev => ({
  ...prev,
  initialMessage: {
    message: createUserMessage({
      content: `Implement the following plan:\n\n${currentPlan}`
    }),
    clearContext: true,  // 或 false
    mode,                // 选定的权限模式
    allowedPrompts       // 语义权限列表
  }
}));
```

REPL 通过 `useEffect` 监听 `initialMessage` 变化：

```typescript
// src/screens/REPL.tsx
useEffect(() => {
  if (initialMessage) {
    // 处理初始消息，可能清理上下文
    if (initialMessage.clearContext) {
      // 执行上下文清理
    }
    // 触发新查询
  }
}, [initialMessage]);
```

### 5.3 与 ExitPlanModeV2Tool 的交互

```typescript
// src/tools/ExitPlanModeTool/ExitPlanModeV2Tool.ts
checkPermissions(input, context) {
  // 对于普通用户，显示权限对话框
  return {
    behavior: 'ask' as const,
    message: 'Exit plan mode?',
    updatedInput: input,
  };
}
```

工具调用后，组件通过 `toolUseConfirm.onAllow()` 或 `toolUseConfirm.onReject()` 回调通知工具执行结果。

### 5.4 与权限系统的交互

```typescript
// 应用权限更新
import { applyPermissionUpdates } from '../utils/permissions/PermissionUpdate.js';

// 在 REPL 中应用更新
const updatedToolPermissionContext = applyPermissionUpdates(
  appState.toolPermissionContext,
  permissionUpdates
);
```

### 5.5 与 Ultraplan 的交互

```typescript
// 启动 Ultraplan 会话
void launchUltraplan({
  blurb: '',
  seedPlan: currentPlan,
  getAppState: store.getState,
  setAppState: store.setState,
  signal: new AbortController().signal
}).then(msg => enqueuePendingNotification({
  value: msg,
  mode: 'task-notification'
}));
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 模式切换竞态条件

**风险**: 快速切换权限模式可能导致状态不一致。

**缓解**: 
- `onChangeAppState.ts` 中集中处理模式变更
- 使用 `transitionPermissionMode()` 函数确保原子性转换

#### 6.1.2 自动模式 Gate 绕过

**风险**: 如果 auto mode gate 在计划期间关闭，退出时可能错误地恢复 auto 模式。

**缓解**:
```typescript
// 检查 gate 状态，如关闭则回退到 default
if (restoreMode === 'auto' && !isAutoModeGateEnabled()) {
  restoreMode = 'default';
}
```

#### 6.1.3 计划文件并发修改

**风险**: V2 模式下，用户通过 Ctrl+G 编辑计划文件时，可能与 AI 的写入操作冲突。

**缓解**: 
- 使用文件系统原子写入
- 编辑后重新读取文件内容

### 6.2 边界情况

#### 6.2.1 空计划处理

```typescript
const isEmpty = !rawPlan || rawPlan.trim() === '';
if (isEmpty) {
  // 简化 UI，仅显示 "Exit plan mode?" 和 Yes/No 选项
}
```

#### 6.2.2 超长计划

- 使用 `setStickyFooter` 保持选项按钮可见
- 计划内容区域可滚动

#### 6.2.3 图像附件限制

- 图像通过 `pastedContents` 状态管理
- 上传前进行尺寸调整和压缩 (`maybeResizeAndDownsampleImageBlock`)

### 6.3 改进建议

#### 6.3.1 代码组织

1. **拆分大文件**: 当前组件约 768 行，可考虑将选项构建逻辑拆分到单独文件
2. **提取 Hook**: 将计划编辑、图像处理逻辑提取为自定义 Hook
3. **类型增强**: 为 `ResponseValue` 添加更精确的类型约束

#### 6.3.2 功能增强

1. **计划版本对比**: 显示计划修改历史，方便用户追踪变更
2. **快捷键自定义**: 允许用户自定义 Ctrl+G 快捷键
3. **计划模板**: 支持保存和加载常用计划模板

#### 6.3.3 性能优化

1. **虚拟滚动**: 对于超长计划，考虑使用虚拟滚动优化渲染性能
2. **懒加载**: Ultraplan 相关代码可延迟加载
3. **缓存优化**: 计划内容的 Markdown 渲染结果可缓存

#### 6.3.4 可测试性

1. **单元测试**: 为 `buildPlanApprovalOptions` 和 `buildPermissionUpdates` 添加单元测试
2. **集成测试**: 测试与 REPL、权限系统的集成
3. **Mock 工具**: 提供工具使用确认的 Mock 实现

### 6.4 技术债务

1. **V1/V2 兼容代码**: TODO 注释标记了需要删除的 V1 兼容代码
   ```typescript
   // TODO: Delete the branch after moving to V2
   const isV2 = toolUseConfirm.tool.name === EXIT_PLAN_MODE_V2_TOOL_NAME;
   ```

2. **功能标志检查**: 多处使用 `feature('TRANSCRIPT_CLASSIFIER')` 进行条件编译，增加了代码复杂度

3. **循环依赖风险**: 通过 `autoModeStateModule` 的动态 require 避免循环依赖，但降低了类型安全性

---

## 7. 附录

### 7.1 相关常量

```typescript
// src/tools/ExitPlanModeTool/constants.ts
export const EXIT_PLAN_MODE_TOOL_NAME = 'ExitPlanMode';
export const EXIT_PLAN_MODE_V2_TOOL_NAME = 'ExitPlanMode';
```

### 7.2 环境变量

| 变量名 | 用途 |
|--------|------|
| `CLAUDE_CODE_PLAN_MODE_INTERVIEW_PHASE` | 启用计划模式访谈阶段 |
| `CLAUDE_CODE_PLAN_V2_AGENT_COUNT` | 设置计划模式智能体数量 |
| `CLAUDE_CODE_VERIFY_PLAN` | 启用计划执行验证 |

### 7.3 分析事件

```typescript
// 计划退出事件
logEvent('tengu_plan_exit', {
  planLengthChars: currentPlan.length,
  outcome: value,                    // 用户选择的结果
  clearContext: true,               // 是否清理上下文
  interviewPhaseEnabled: isPlanModeInterviewPhaseEnabled(),
  planStructureVariant,
  hasFeedback: !!acceptFeedback
});
```
