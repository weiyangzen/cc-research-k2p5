# src/utils/permissions 深度研究文档

## 1. 场景与职责

`src/utils/permissions` 是 Claude Code 的**权限控制系统核心模块**，负责管理所有工具（Tool）的执行权限决策。该模块处于系统安全架构的关键路径上，所有工具调用（Bash、FileEdit、FileRead、Agent 等）都必须经过此模块的权限检查才能执行。

### 1.1 核心场景

| 场景 | 说明 |
|------|------|
| **交互式会话** | 用户在 REPL/CLI 中操作时，实时决定是否允许工具执行 |
| **自动模式 (Auto Mode)** | 使用 AI 分类器自动判断操作安全性，无需用户确认 |
| **计划模式 (Plan Mode)** | 用户先审阅计划，再批量执行 |
| **绕过权限模式 (Bypass Permissions)** | 完全信任模式，自动允许所有操作（受组织策略限制） |
| **无头/后台代理** | 异步子代理无法显示 UI，使用 hooks 或自动拒绝 |
| **MCP 工具权限** | 外部 MCP 服务器的工具权限管理 |

### 1.2 核心职责

1. **权限规则管理**：加载、解析、持久化用户配置的权限规则
2. **工具权限检查**：为每个工具调用做出 allow/ask/deny 决策
3. **模式切换管理**：处理不同权限模式间的切换逻辑
4. **AI 安全分类**：在 auto 模式下使用分类器评估操作风险
5. **路径安全验证**：验证文件操作路径的安全性（防止目录遍历等）
6. **权限规则冲突检测**：检测不可达规则（如 ask 规则遮蔽 allow 规则）

---

## 2. 功能点目的

### 2.1 权限模式系统

| 模式 | 目的 | 适用场景 |
|------|------|----------|
| `default` | 默认模式，每个操作都需要用户确认 | 新用户、敏感操作 |
| `acceptEdits` | 自动允许工作目录内的文件编辑 | 日常开发 |
| `plan` | 先制定计划，用户审阅后执行 | 复杂任务 |
| `auto` | AI 分类器自动判断（Ant-only） | 高效开发 |
| `bypassPermissions` | 完全自动允许（受组织策略限制） | 完全信任环境 |
| `dontAsk` | 自动拒绝而非询问 | 后台任务 |

### 2.2 权限规则系统

**规则格式**：`ToolName` 或 `ToolName(content)`

- **全局规则**：`Bash` - 允许/拒绝/询问所有 Bash 命令
- **前缀规则**：`Bash(npm:*)` - 允许所有以 `npm` 开头的命令
- **通配符规则**：`Bash(git *)` - 允许匹配通配符的命令
- **精确规则**：`Bash(ls -la)` - 仅允许特定命令

**规则来源优先级**（从高到低）：
1. `cliArg` - 命令行参数 `--allowed-tools`
2. `command` - 斜杠命令前置配置
3. `session` - 当前会话内存
4. `flagSettings` - `--settings` 标志指定的设置
5. `policySettings` - 组织策略（托管设置）
6. `localSettings` - `.claude/settings.local.json`
7. `projectSettings` - `.claude/settings.json`
8. `userSettings` - `~/.claude/settings.json`

### 2.3 AI 安全分类器（Auto Mode）

**目的**：在 auto 模式下替代人工确认，自动评估操作安全性。

**两阶段 XML 分类器**：
- **Stage 1 (Fast)**：快速判断，max_tokens=64，用于明显安全/危险的操作
- **Stage 2 (Thinking)**：深度推理，用于边界情况

**分类维度**：
- 外部代码执行（curl | bash 等）
- 不可逆本地破坏（rm -rf 等）
- 敏感文件修改（.bashrc、.gitconfig 等）
- 未授权持久化（cron、systemd 等）
- 安全削弱（关闭防火墙、修改权限等）

---

## 3. 具体技术实现

### 3.1 核心数据结构与协议

#### 3.1.1 权限决策类型（PermissionDecision）

```typescript
type PermissionDecision = 
  | { behavior: 'allow'; updatedInput?; decisionReason? }
  | { behavior: 'ask'; message; suggestions?; decisionReason? }
  | { behavior: 'deny'; message; decisionReason }
```

#### 3.1.2 决策原因类型（PermissionDecisionReason）

```typescript
type PermissionDecisionReason =
  | { type: 'rule'; rule: PermissionRule }
  | { type: 'mode'; mode: PermissionMode }
  | { type: 'classifier'; classifier: string; reason: string }
  | { type: 'safetyCheck'; reason: string; classifierApprovable: boolean }
  | { type: 'hook'; hookName: string; reason?: string }
  | { type: 'workingDir'; reason: string }
  | { type: 'other'; reason: string }
```

#### 3.1.3 权限上下文（ToolPermissionContext）

```typescript
type ToolPermissionContext = {
  mode: PermissionMode
  additionalWorkingDirectories: Map<string, AdditionalWorkingDirectory>
  alwaysAllowRules: ToolPermissionRulesBySource
  alwaysDenyRules: ToolPermissionRulesBySource
  alwaysAskRules: ToolPermissionRulesBySource
  isBypassPermissionsModeAvailable: boolean
  isAutoModeAvailable?: boolean
  strippedDangerousRules?: ToolPermissionRulesBySource
  shouldAvoidPermissionPrompts?: boolean
  awaitAutomatedChecksBeforeDialog?: boolean
  prePlanMode?: PermissionMode
}
```

### 3.2 关键流程

#### 3.2.1 主权限检查流程（hasPermissionsToUseTool）

```
┌─────────────────────────────────────────────────────────────────┐
│                    hasPermissionsToUseTool                      │
└─────────────────────────────────────────────────────────────────┘
                                │
        ┌───────────────────────┼───────────────────────┐
        ▼                       ▼                       ▼
┌───────────────┐      ┌───────────────┐      ┌───────────────┐
│  1. 规则检查   │      │  2. 工具检查   │      │  3. 模式处理   │
└───────────────┘      └───────────────┘      └───────────────┘
        │                       │                       │
   ┌────┴────┐             ┌────┴────┐             ┌────┴────┐
   ▼         ▼             ▼         ▼             ▼         ▼
 deny     ask          deny     ask          bypass   allow
 rule    rule        tool     tool         mode?    rule?
```

**详细步骤**：

1. **步骤 1a - 拒绝规则检查**：检查是否有针对整个工具的 deny 规则
2. **步骤 1b - 询问规则检查**：检查是否有 ask 规则（sandbox 自动允许除外）
3. **步骤 1c - 工具权限检查**：调用 `tool.checkPermissions()` 进行细粒度检查
4. **步骤 1d - 工具拒绝处理**：处理工具的 deny 决策
5. **步骤 1e - 交互需求检查**：检查工具是否强制需要用户交互
6. **步骤 1f - 询问规则优先级**：内容特定的 ask 规则优先于 bypass 模式
7. **步骤 1g - 安全检查**：敏感路径检查（.git/、.claude/ 等）免疫 bypass
8. **步骤 2a - 绕过权限模式**：检查是否处于 bypassPermissions 模式
9. **步骤 2b - 允许规则检查**：检查是否有针对整个工具的 allow 规则

#### 3.2.2 Auto Mode 决策流程

```
┌─────────────────────────────────────────────────────────────────┐
│                      Auto Mode 处理流程                          │
└─────────────────────────────────────────────────────────────────┘
                                │
                    ┌───────────┴───────────┐
                    ▼                       ▼
            ┌─────────────┐         ┌─────────────┐
            │ acceptEdits │         │  安全工具    │
            │ 快速检查    │         │  白名单检查  │
            └─────────────┘         └─────────────┘
                    │                       │
            ┌───────┴───────┐       ┌───────┴───────┐
            ▼               ▼       ▼               ▼
         allow           继续    allow            继续
                        │                           │
                        ▼                           ▼
                ┌───────────────┐           ┌───────────────┐
                │  2阶段XML分类器 │           │  拒绝限制检查  │
                │ classifyYolo  │           │ denialTracking│
                └───────────────┘           └───────────────┘
                        │                           │
            ┌───────────┼───────────┐               │
            ▼           ▼           ▼               ▼
         allow       block      unavailable    超限→ask
```

#### 3.2.3 文件权限检查流程（checkReadPermissionForTool / checkWritePermissionForTool）

```
┌─────────────────────────────────────────────────────────────────┐
│                    文件权限检查流程                              │
└─────────────────────────────────────────────────────────────────┘
                                │
        ┌───────────────────────┼───────────────────────┐
        ▼                       ▼                       ▼
┌───────────────┐      ┌───────────────┐      ┌───────────────┐
│  1. 安全检查   │      │  2. 规则检查   │      │  3. 位置检查   │
└───────────────┘      └───────────────┘      └───────────────┘
        │                       │                       │
   ┌────┴────┐             ┌────┴────┐             ┌────┴────┐
   ▼         ▼             ▼         ▼             ▼         ▼
 UNC路径  Windows      deny规则  ask规则      工作目录   allow规则
 检查    可疑模式       (拒绝)    (询问)       检查      (允许)
```

**安全检查内容**：
- UNC 路径检查（防止网络资源访问）
- Windows 可疑模式（NTFS 备用数据流、8.3 短名、长路径前缀等）
- 危险文件/目录（.git/、.vscode/、.bashrc 等）
- Claude 配置文件保护

### 3.3 关键算法实现

#### 3.3.1 规则匹配算法（shellRuleMatching.ts）

```typescript
// 通配符匹配算法
function matchWildcardPattern(pattern: string, command: string): boolean {
  // 1. 处理转义序列：\* → 占位符，\\ → 占位符
  // 2. 转义正则特殊字符（除 * 外）
  // 3. 将未转义的 * 替换为 .* 
  // 4. 特殊处理：单通配符且以 ' *' 结尾时，使尾部参数可选
  // 5. 创建 RegExp，使用 's' 标志（dotAll）
}
```

#### 3.3.2 路径匹配算法（filesystem.ts）

```typescript
// 使用 ignore 库进行 gitignore 风格的模式匹配
function matchingRuleForInput(
  path: string,
  context: ToolPermissionContext,
  toolType: 'edit' | 'read',
  behavior: 'allow' | 'deny' | 'ask'
): PermissionRule | null {
  // 1. 将路径转换为 POSIX 格式（Windows）
  // 2. 按 root 分组获取模式
  // 3. 对每个 root：
  //    - 移除 /** 后缀（ignore 库自动匹配子目录）
  //    - 使用 ignore().add(patterns) 创建匹配器
  //    - 计算相对路径，使用 ig.test() 测试
  // 4. 返回匹配的原始规则
}
```

#### 3.3.3 危险权限检测（permissionSetup.ts）

```typescript
// 检测会绕过分类器的危险权限
function isDangerousClassifierPermission(
  toolName: string,
  ruleContent: string | undefined
): boolean {
  // Bash 危险模式：
  // - 全局允许（无内容）
  // - 解释器前缀：python:*、node:*、npx:* 等
  // - 通配符：python*、node * 等
  
  // PowerShell 危险模式：
  // - iex、Invoke-Expression
  // - Start-Process、Start-Job
  // - Add-Type（C# 代码执行）
  
  // Agent 危险模式：
  // - 任何 Agent 允许规则（会绕过子代理评估）
}
```

### 3.4 关键文件职责

| 文件 | 核心职责 | 关键导出 |
|------|----------|----------|
| `permissions.ts` | 主权限检查入口、规则管理 | `hasPermissionsToUseTool`, `checkRuleBasedPermissions` |
| `PermissionMode.ts` | 权限模式定义与配置 | `PermissionMode`, `getNextPermissionMode`, `permissionModeTitle` |
| `PermissionRule.ts` | 规则类型定义 | `PermissionRule`, `PermissionRuleValue`, `PermissionBehavior` |
| `PermissionResult.ts` | 决策结果类型 | `PermissionDecision`, `PermissionDecisionReason` |
| `PermissionUpdate.ts` | 权限更新应用与持久化 | `applyPermissionUpdate`, `persistPermissionUpdate` |
| `PermissionUpdateSchema.ts` | Zod 校验模式 | `permissionUpdateSchema` |
| `filesystem.ts` | 文件路径权限检查 | `checkReadPermissionForTool`, `checkWritePermissionForTool`, `matchingRuleForInput` |
| `pathValidation.ts` | 路径验证工具 | `validatePath`, `isPathAllowed`, `isDangerousRemovalPath` |
| `permissionSetup.ts` | 权限上下文初始化、危险权限处理 | `initializeToolPermissionContext`, `stripDangerousPermissionsForAutoMode` |
| `permissionsLoader.ts` | 从磁盘加载权限规则 | `loadAllPermissionRulesFromDisk`, `addPermissionRulesToSettings` |
| `permissionRuleParser.ts` | 规则字符串解析 | `permissionRuleValueFromString`, `permissionRuleValueToString` |
| `yoloClassifier.ts` | Auto Mode AI 分类器 | `classifyYoloAction`, `buildYoloSystemPrompt` |
| `classifierDecision.ts` | 安全工具白名单 | `isAutoModeAllowlistedTool` |
| `denialTracking.ts` | 拒绝计数与限制 | `recordDenial`, `shouldFallbackToPrompting` |
| `shellRuleMatching.ts` | Shell 命令规则匹配 | `matchWildcardPattern`, `parsePermissionRule` |
| `shadowedRuleDetection.ts` | 不可达规则检测 | `detectUnreachableRules` |
| `dangerousPatterns.ts` | 危险命令模式定义 | `DANGEROUS_BASH_PATTERNS`, `CROSS_PLATFORM_CODE_EXEC` |
| `autoModeState.ts` | Auto Mode 状态管理 | `setAutoModeActive`, `isAutoModeCircuitBroken` |
| `bypassPermissionsKillswitch.ts` | Bypass 权限 killswitch | `checkAndDisableBypassPermissionsIfNeeded` |
| `getNextPermissionMode.ts` | 模式切换逻辑 | `getNextPermissionMode`, `cyclePermissionMode` |
| `permissionExplainer.ts` | 权限解释生成 | `generatePermissionExplanation` |
| `bashClassifier.ts` | Bash 命令分类器（stub）| `classifyBashCommand` |
| `classifierShared.ts` | 分类器共享工具 | `extractToolUseBlock`, `parseClassifierResponse` |

---

## 4. 关键代码路径与文件引用

### 4.1 权限检查调用链

```
工具调用入口
    │
    ▼
┌─────────────────────┐
│ useCanUseTool.tsx   │  React Hook，权限检查入口
│ (hooks/)            │  - 创建权限上下文
└─────────────────────┘  - 分发到不同处理器
    │
    ▼
┌─────────────────────┐
│ hasPermissionsToUseTool│  主权限检查函数
│ (permissions.ts)    │  - 规则检查
└─────────────────────┘  - 模式处理
    │                    - Auto Mode 分类器调用
    ▼
┌─────────────────────┐
│ tool.checkPermissions│  工具特定权限检查
│ (各 Tool 文件)      │  - Bash: 子命令分析
└─────────────────────┘  - FileEdit: 路径检查
    │                    - Agent: 子代理评估
    ▼
┌─────────────────────┐
│ checkRead/Write     │  文件系统权限检查
│ PermissionForTool   │  - 规则匹配
│ (filesystem.ts)     │  - 路径安全验证
└─────────────────────┘  - 工作目录检查
```

### 4.2 关键调用方

| 调用方 | 用途 |
|--------|------|
| `src/hooks/useCanUseTool.tsx` | React 组件层权限检查入口 |
| `src/services/tools/toolExecution.ts` | 工具执行前的权限验证 |
| `src/utils/swarm/inProcessRunner.ts` | Swarm 子代理权限检查 |
| `src/cli/print.ts` | 非交互式打印模式权限检查 |
| `src/cli/structuredIO.ts` | 结构化 IO 模式权限处理 |
| `src/entrypoints/mcp.ts` | MCP 入口权限检查 |

### 4.3 关键被调用方

| 被调用方 | 用途 |
|----------|------|
| `src/tools/BashTool/bashPermissions.ts` | Bash 命令权限检查 |
| `src/tools/FileEditTool/FileEditTool.ts` | 文件编辑权限检查 |
| `src/tools/FileReadTool/FileReadTool.ts` | 文件读取权限检查 |
| `src/tools/AgentTool/AgentTool.tsx` | 子代理权限检查 |
| `src/utils/sandbox/sandbox-adapter.ts` | Sandbox 配置集成 |
| `src/services/analytics/growthbook.ts` | 功能开关检查 |

---

## 5. 依赖与外部交互

### 5.1 内部依赖

```
permissions/
    ├── 依赖 src/types/permissions.ts （类型定义，打破循环依赖）
    ├── 依赖 src/Tool.ts （Tool 接口定义）
    ├── 依赖 src/hooks/useCanUseTool.tsx （权限检查入口）
    ├── 依赖 src/utils/settings/ （设置持久化）
    ├── 依赖 src/utils/fsOperations.ts （文件系统操作）
    ├── 依赖 src/utils/sandbox/sandbox-adapter.ts （沙箱集成）
    ├── 依赖 src/services/analytics/ （分析遥测）
    └── 依赖 src/services/api/claude.ts （API 调用，用于分类器）
```

### 5.2 外部依赖

| 包 | 用途 |
|----|------|
| `ignore` | gitignore 风格的路径模式匹配 |
| `zod` | 权限更新数据的校验 |
| `@anthropic-ai/sdk` | AI 分类器 API 调用 |
| `lodash-es/memoize` | 路径解析结果缓存 |

### 5.3 配置集成

**GrowthBook 功能开关**：
- `tengu_auto_mode_config` - Auto Mode 配置（enabled、model、twoStageClassifier）
- `tengu_disable_bypass_permissions_mode` - 禁用绕过权限模式
- `tengu_iron_gate_closed` - 分类器失败时关闭（fail closed）
- `tengu_scratch` - Scratchpad 功能开关

**设置文件**：
- `~/.claude/settings.json` - 用户全局设置
- `.claude/settings.json` - 项目设置
- `.claude/settings.local.json` - 本地（gitignored）设置

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 安全风险

| 风险 | 描述 | 缓解措施 |
|------|------|----------|
| **路径遍历攻击** | 使用 `../` 绕过目录限制 | `containsPathTraversal()` 检查 + 路径规范化 |
| **符号链接攻击** | 通过 symlink 访问受保护文件 | `getPathsForPermissionCheck()` 解析 symlink |
| **Windows 路径绕过** | 使用 8.3 短名、NTFS 流等 | `hasSuspiciousWindowsPathPattern()` 检测 |
| **UNC 路径泄露** | 访问网络资源泄露凭证 | `containsVulnerableUncPath()` 检测 |
| **危险权限绕过分类器** | Bash(python:*) 等规则绕过 AI 检查 | `stripDangerousPermissionsForAutoMode()` 剥离 |
| **提示词注入** | 通过工具输入影响分类器决策 | 转义处理 + 结构化输出 |

#### 6.1.2 功能风险

| 风险 | 描述 | 缓解措施 |
|------|------|----------|
| **分类器不可用** | API 错误导致无法评估 | `unavailable` 标志 + `tengu_iron_gate_closed` 配置 |
| **上下文窗口溢出** | 长对话导致分类器失败 | `transcriptTooLong` 检测 + 回退到人工确认 |
| **连续拒绝循环** | 分类器连续拒绝合法操作 | `denialTracking.ts` 计数 + 超限回退到人工确认 |
| **模式切换竞态** | 异步检查期间用户切换模式 | `verifyAutoModeGateAccess` 返回变换函数而非快照 |

### 6.2 边界情况

1. **空规则内容处理**：`Bash()`、`Bash(*)` 被视为全局规则
2. **转义字符处理**：支持 `\*`（字面量 *）、`\(`、`\)` 等转义
3. **遗留工具名映射**：`Task` → `Agent`、`KillShell` → `TaskStop` 等
4. **MCP 工具权限**：`mcp__serverName` 格式支持服务器级权限
5. **跨平台路径**：Windows 路径自动转换为 POSIX 进行匹配

### 6.3 改进建议

#### 6.3.1 架构改进

1. **权限缓存层**：对频繁检查的相同路径/命令添加缓存
2. **规则编译优化**：将通配符规则预编译为正则表达式
3. **分类器结果缓存**：相同操作在短时间内可直接复用分类结果

#### 6.3.2 安全增强

1. **更细粒度的路径规则**：支持行号范围、文件哈希等
2. **时间窗口规则**：支持仅在特定时间段允许某些操作
3. **操作速率限制**：防止自动化攻击（如快速连续删除）

#### 6.3.3 可观测性

1. **权限决策日志**：更详细的决策链路追踪
2. **规则使用统计**：识别从未匹配的死规则
3. **分类器置信度**：暴露分类器的置信度分数供用户参考

#### 6.3.4 用户体验

1. **规则冲突可视化**：在 UI 中显示规则冲突和遮蔽关系
2. **自然语言规则**：允许用户用自然语言描述权限意图
3. **智能规则建议**：基于使用模式自动建议权限规则

---

## 7. 附录：关键常量与配置

### 7.1 危险文件列表（DANGEROUS_FILES）

```typescript
[
  '.gitconfig', '.gitmodules', '.bashrc', '.bash_profile',
  '.zshrc', '.zprofile', '.profile', '.ripgreprc',
  '.mcp.json', '.claude.json'
]
```

### 7.2 危险目录列表（DANGEROUS_DIRECTORIES）

```typescript
['.git', '.vscode', '.idea', '.claude']
```

### 7.3 跨平台代码执行命令（CROSS_PLATFORM_CODE_EXEC）

```typescript
[
  'python', 'python3', 'python2', 'node', 'deno', 'tsx',
  'ruby', 'perl', 'php', 'lua', 'npx', 'bunx',
  'npm run', 'yarn run', 'pnpm run', 'bun run',
  'bash', 'sh', 'ssh'
]
```

### 7.4 拒绝限制（DENIAL_LIMITS）

```typescript
{
  maxConsecutive: 3,  // 连续拒绝 3 次后回退到人工确认
  maxTotal: 20        // 总会话拒绝 20 次后回退
}
```

---

*文档生成时间：2026-04-01*
*研究范围：src/utils/permissions/*
*研究执行器：kimi (k2p5)*
