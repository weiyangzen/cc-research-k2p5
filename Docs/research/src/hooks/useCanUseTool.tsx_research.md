# useCanUseTool.tsx 深度研究文档

## 场景与职责

`useCanUseTool` 是 Claude Code 工具权限系统的核心 Hook，负责在工具执行前进行权限检查与决策。它是整个工具使用流程的"守门员"，决定了：

1. **是否允许工具执行**（allow/deny/ask）
2. **如何与用户交互**（交互式对话框、自动模式、Swarm 转发）
3. **权限决策的持久化**（记录用户选择、更新权限规则）

该 Hook 在 REPL 主界面通过 `useCanUseTool(setToolUseConfirmQueue, setToolPermissionContext)` 初始化，返回的 `CanUseToolFn` 被传递给工具执行层使用。

## 功能点目的

### 1. 权限决策流程编排
- 协调多个权限处理器的执行顺序：配置规则检查 → 协调器自动检查 → Swarm Worker 转发 → 交互式对话框
- 支持强制决策（`forceDecision`）用于测试和特殊场景

### 2. 多模式权限处理
- **自动模式（Auto Mode）**：使用 AI 分类器自动批准/拒绝工具使用，无需用户交互
- **接受编辑模式（acceptEdits）**：自动批准安全的文件编辑操作
- **询问模式（Ask Mode）**：显示权限对话框等待用户确认
- **无需询问模式（DontAsk）**：自动拒绝需要询问的操作

### 3. 分类器集成
- 集成 `BASH_CLASSIFIER` 功能，对 Bash 命令进行智能风险评估
- 支持预检分类器（`peekSpeculativeClassifierCheck`）实现快速自动批准
- 与 `TRANSCRIPT_CLASSIFIER` 功能联动，支持自动模式的 YOLO 分类器

### 4. 跨平台权限同步
- 支持 Swarm 工作流：子 Agent 将权限请求转发给主 Agent
- 支持 Bridge 模式：与 Claude.ai Web 界面同步权限请求
- 支持 Channel 模式：通过 Telegram/iMessage 等渠道发送权限请求

## 具体技术实现

### 关键流程

```
useCanUseTool 调用流程:
│
├─► 创建 PermissionContext（权限上下文）
│   ├─ 检查 abort 信号，若已中止直接返回
│   └─ 初始化队列操作（push/remove/update）
│
├─► hasPermissionsToUseTool() - 配置层权限检查
│   ├─ 检查 alwaysAllow/alwaysDeny/alwaysAsk 规则
│   ├─ 执行工具特定的 checkPermissions()
│   ├─ 运行 PermissionRequest hooks
│   └─ 返回: { behavior: 'allow' | 'deny' | 'ask', ... }
│
├─► 根据 behavior 分支处理:
│   │
│   ├─ 'allow' → 直接批准，记录决策原因
│   │
│   ├─ 'deny' → 直接拒绝，支持 auto-mode 拒绝记录
│   │
│   └─ 'ask' → 进入交互式流程:
│       │
│       ├─ handleCoordinatorPermission() - 协调器自动检查
│       │   ├─ 运行 hooks
│       │   └─ 尝试 classifier 自动批准
│       │
│       ├─ handleSwarmWorkerPermission() - Swarm 转发
│       │   └─ 将权限请求发送到主 Agent
│       │
│       ├─ 尝试预检分类器（speculative classifier）
│       │   └─ 2秒超时竞速，高置信度匹配则自动批准
│       │
│       └─ handleInteractivePermission() - 交互式对话框
│           ├─ 推送 ToolUseConfirm 到队列
│           ├─ 启动异步 classifier 检查（后台）
│           ├─ 设置 Bridge/Channel 回调
│           └─ 等待用户响应/自动批准/远程响应
│
└─► 清理 classifier 检查状态
```

### 核心数据结构

```typescript
// 返回的函数类型
export type CanUseToolFn<Input extends Record<string, unknown> = Record<string, unknown>> = (
  tool: ToolType,
  input: Input,
  toolUseContext: ToolUseContext,
  assistantMessage: AssistantMessage,
  toolUseID: string,
  forceDecision?: PermissionDecision<Input>
) => Promise<PermissionDecision<Input>>;

// PermissionDecision 可能的结果
interface PermissionDecision {
  behavior: 'allow' | 'deny' | 'ask';
  updatedInput?: Record<string, unknown>;  // 用户修改后的输入
  message?: string;                        // 拒绝原因（deny 时）
  decisionReason?: PermissionDecisionReason;
}
```

### 关键代码路径

1. **Hook 初始化**（lines 28-191）
   - 使用 React Compiler 的 `_c` 缓存机制
   - 返回记忆化的 `CanUseToolFn`

2. **权限决策执行**（lines 32-183）
   - 创建 `PermissionContext` 封装所有权限相关操作
   - 调用 `hasPermissionsToUseTool()` 进行初始权限检查
   - 根据结果行为分支处理

3. **自动模式处理**（lines 43-53, 77-89）
   - `TRANSCRIPT_CLASSIFIER` 功能下记录分类器批准/拒绝
   - 显示 auto-mode 拒绝通知

4. **预检分类器竞速**（lines 126-158）
   - 使用 `Promise.race` 在分类器结果和 2 秒超时之间竞速
   - 高置信度匹配时自动批准并消费预检检查

5. **错误处理**（lines 171-182）
   - 区分 `AbortError` 和 `APIUserAbortError`
   - 记录调试日志并返回取消决策
   - 确保 `clearClassifierChecking` 在 finally 中执行

## 依赖与外部交互

### 直接依赖模块

| 模块 | 用途 |
|------|------|
| `PermissionContext.ts` | 创建权限上下文，封装权限操作 |
| `coordinatorHandler.ts` | 协调器权限处理（hooks + classifier） |
| `swarmWorkerHandler.ts` | Swarm 工作流权限转发 |
| `interactiveHandler.ts` | 交互式权限对话框处理 |
| `permissions.ts` | 核心权限检查逻辑 `hasPermissionsToUseTool` |
| `bashPermissions.ts` | Bash 工具分类器相关函数 |
| `classifierApprovals.ts` | 分类器批准状态管理 |

### React 状态交互

```typescript
// 从父组件传入的 state setters
setToolUseConfirmQueue: React.Dispatch<React.SetStateAction<ToolUseConfirm[]>>
setToolPermissionContext: (context: ToolPermissionContext) => void
```

### 工具上下文

```typescript
toolUseContext: ToolUseContext
// 包含: abortController, getAppState, setAppState, messages, options, addNotification 等
```

### 调用方

- `src/Tool.ts` - 工具基类的 `canUse()` 方法
- `src/services/tools/toolExecution.ts` - 工具执行服务
- `src/services/tools/StreamingToolExecutor.ts` - 流式工具执行器
- `src/tools/BashTool/BashTool.tsx` - Bash 工具
- `src/tools/PowerShellTool/PowerShellTool.tsx` - PowerShell 工具
- `src/tools/AgentTool/` - Agent 工具（resumeAgent, runAgent）

## 风险、边界与改进建议

### 已知风险

1. **竞态条件**
   - 预检分类器的 2 秒超时是硬编码，可能在慢网络上导致不一致体验
   - 多个权限处理器之间使用 `claim()` 原子操作避免重复 resolve，但复杂流程中仍有潜在竞态

2. **错误处理**
   - 分类器错误被静默捕获并记录，用户可能不知道自动模式出了什么问题
   - `APIUserAbortError` 和 `AbortError` 处理逻辑重复

3. **状态管理复杂性**
   - `PermissionContext` 包含大量方法（buildAllow, buildDeny, runHooks 等），职责边界模糊
   - 分类器检查状态（setClassifierChecking/clearClassifierChecking）是全局的，可能泄露

### 边界情况

1. **Abort 信号处理**
   - 在多个 await 点检查 `resolveIfAborted()`，确保及时响应取消
   - 但 `tool.description()` 调用前没有 abort 检查，可能执行不必要的描述生成

2. **Auto Mode 拒绝限制**
   - 连续拒绝计数达到上限后会回退到询问模式，这个逻辑在 `permissions.ts` 中
   - 长会话中 transcript 过长会导致分类器失败

3. **Swarm 模式限制**
   - Swarm Worker 权限转发失败时静默回退到本地处理，可能丢失权限决策

### 改进建议

1. **配置化超时**
   ```typescript
   // 建议将硬编码超时改为配置
   const SPECULATIVE_CLASSIFIER_TIMEOUT_MS = 
     process.env.CLAUDE_SPECULATIVE_TIMEOUT ?? 2000;
   ```

2. **简化 PermissionContext**
   - 将 `PermissionContext` 拆分为更小的专用上下文
   - 分离构建决策、执行 hooks、队列操作等职责

3. **增强可观测性**
   - 添加权限决策的完整链路追踪
   - 分类器失败时向用户显示更明确的提示

4. **统一错误处理**
   - 创建统一的权限错误类型层次结构
   - 区分用户取消、系统错误、网络错误

5. **测试建议**
   - 当前代码高度依赖全局状态和副作用，难以单元测试
   - 建议将核心决策逻辑提取为纯函数，便于测试
