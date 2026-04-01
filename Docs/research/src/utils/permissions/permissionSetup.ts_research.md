# permissionSetup.ts 研究文档

## 场景与职责

Permission Setup（权限设置）是 Claude Code 权限系统的核心协调模块，负责：

1. **权限模式管理**: 初始化、切换和管理各种权限模式（default、acceptEdits、plan、bypassPermissions、auto）
2. **危险权限检测与剥离**: 识别和移除可能绕过安全分类器的危险权限规则
3. **Auto 模式门控**: 控制 Auto 模式的可用性，包括断路器、设置检查和模型兼容性
4. **CLI 参数解析**: 解析 `--allowed-tools`、`--permission-mode` 等 CLI 参数
5. **权限上下文初始化**: 构建完整的 `ToolPermissionContext` 对象

该模块是权限系统的"指挥中心"，协调多个子系统的交互。

## 功能点目的

### 1. 危险权限检测

#### Bash 危险权限 (`isDangerousBashPermission`)

检测可能绕过 Auto 模式分类器的 Bash 权限规则：

**危险模式**:
- 工具级允许（无内容限制）: `Bash` 或 `Bash(*)`
- 解释器前缀: `python:*`, `node:*`, `bash:*` 等
- 通配符匹配: `python*`, `node*` 等
- 带空格通配符: `python *` 匹配 `python script.py`
- 选项通配符: `python -*` 匹配 `python -c 'code'`

**检测的代码执行入口**: Python、Node、Deno、Ruby、Perl、PHP、Lua、Shell、SSH、npm/yarn/bun 运行器等

#### PowerShell 危险权限 (`isDangerousPowerShellPermission`)

检测 PowerShell 特定的危险模式：

**额外检测**:
- PowerShell 特定命令: `pwsh`, `powershell`, `cmd`, `wsl`
- 表达式执行: `iex`/`Invoke-Expression`, `icm`/`Invoke-Command`
- 进程启动: `Start-Process`, `Start-Job`, `Start-ThreadJob`
- 事件注册: `Register-ObjectEvent`, `Register-EngineEvent`
- .NET 逃逸: `Add-Type`, `New-Object`
- `.exe` 变体: 处理 Windows 可执行文件命名

#### Agent 危险权限 (`isDangerousTaskPermission`)

任何 Agent 允许规则都被视为危险，因为它会在分类器评估子代理提示之前自动批准子代理生成。

### 2. 危险权限管理

#### 剥离危险权限 (`stripDangerousPermissionsForAutoMode`)

进入 Auto 模式时：
1. 扫描所有 allow 规则
2. 识别危险规则（Bash、PowerShell、Agent）
3. 从上下文中移除这些规则
4. 将被剥离的规则保存到 `strippedDangerousRules`

#### 恢复危险权限 (`restoreDangerousPermissions`)

离开 Auto 模式时：
1. 从 `strippedDangerousRules` 读取保存的规则
2. 将规则重新应用到上下文
3. 清除 `strippedDangerousRules`

#### 移除危险权限 (`removeDangerousPermissions`)

持久化移除危险权限到设置文件：
- 按来源分组规则
- 对每个来源应用 `applyPermissionUpdate`
- 支持 `userSettings`、`projectSettings`、`localSettings`、`session`、`cliArg`

### 3. 权限模式转换

#### 核心转换函数 (`transitionPermissionMode`)

处理模式切换的所有副作用：

**Plan 模式处理**:
- 进入 Plan 模式: 调用 `prepareContextForPlanMode`
- 离开 Plan 模式: 清除 `prePlanMode`，设置退出标记

**Auto 模式处理**:
- 进入 Auto 模式: 检查门控，激活分类器，剥离危险权限
- 离开 Auto 模式: 停用分类器，恢复危险权限，设置退出附件标记

**Plan + Auto 组合**:
- Plan 模式期间保持 Auto 激活（如果用户从 Auto 进入或启用了 `useAutoModeDuringPlan`）

### 4. Auto 模式门控

#### 门控检查 (`verifyAutoModeGateAccess`)

异步检查 Auto 模式可用性：

**检查项**:
1. **断路器**: `tengu_auto_mode_config.enabled === 'disabled'`
2. **设置禁用**: `disableAutoMode` 设置
3. **模型支持**: `modelSupportsAutoMode()` 检查
4. **Fast 模式断路器**: `disableFastMode` 配置 + 当前 Fast 模式状态

**返回值设计**:
- 返回变换函数而非预计算上下文
- 防止异步检查期间的竞态条件（用户可能在等待期间切换模式）

#### 同步门控检查 (`isAutoModeGateEnabled`)

快速同步检查：
- 检查断路器状态
- 检查设置禁用
- 检查模型支持

#### 不可用原因 (`getAutoModeUnavailableReason`)

返回 Auto 不可用的具体原因：
- `'settings'`: 用户设置禁用
- `'circuit-breaker'`: 断路器激活
- `'model'`: 模型不支持

### 5. CLI 参数解析

#### 初始模式解析 (`initialPermissionModeFromCLI`)

解析 CLI 指定的初始权限模式：

**优先级**（从高到低）:
1. `--dangerously-skip-permissions` → `bypassPermissions`
2. `--permission-mode` 参数
3. `settings.permissions.defaultMode`

**门控检查**:
- `bypassPermissions` 可能被 Statsig gate 或设置禁用
- `auto` 需要门控检查

#### 工具列表解析 (`parseToolListFromCLI`)

解析逗号或空格分隔的工具列表：
- 处理括号内的分隔符（不分割）
- 支持 `"Bash(python:*), Read, Edit"`

#### 基础工具解析 (`parseBaseToolsFromCLI`)

解析 `--base-tools` 参数：
- 支持预设名称（`default`、`none`）
- 或自定义工具列表

### 6. 权限上下文初始化

#### 主初始化函数 (`initializeToolPermissionContext`)

构建完整的 `ToolPermissionContext`：

**步骤**:
1. 解析 CLI 允许/拒绝工具列表
2. 处理基础工具（自动拒绝不在基础集合中的工具）
3. 检测符号链接工作目录
4. 检查 `bypassPermissions` 可用性
5. 从磁盘加载权限规则
6. 检测过度宽泛的 Bash 权限（Ant-only）
7. 检测危险权限（Auto 模式）
8. 应用规则到上下文
9. 验证并添加额外目录

## 具体技术实现

### 关键流程

```
initializeToolPermissionContext({ allowedToolsCli, disallowedToolsCli, ... })
├── 解析 CLI 工具列表
├── 处理基础工具（如指定）
├── 检测符号链接工作目录
├── 检查 bypassPermissions 可用性
├── loadAllPermissionRulesFromDisk()
├── 检测过度宽泛权限（Ant-only）
├── 检测危险权限（Auto 模式）
├── applyPermissionRulesToPermissionContext()
├── 验证并添加额外目录
└── 返回 { toolPermissionContext, warnings, dangerousPermissions, overlyBroadBashPermissions }

transitionPermissionMode(fromMode, toMode, context)
├── 同模式 → 返回原上下文
├── handlePlanModeTransition()
├── handleAutoModeTransition()
├── Plan 模式进入 → prepareContextForPlanMode()
├── Plan 模式退出 → 清除 prePlanMode
├── Auto 模式进入 → stripDangerousPermissionsForAutoMode()
├── Auto 模式退出 → restoreDangerousPermissions()
└── 返回更新后的上下文

verifyAutoModeGateAccess(currentContext, fastMode?)
├── 获取 Auto 模式配置
├── 解析 enabled 状态
├── 检查设置禁用
├── 设置断路器状态
├── 检查模型支持
├── 检查 Fast 模式断路器
├── 计算 carouselAvailable 和 canEnterAuto
└── 返回变换函数 { updateContext, notification? }
```

### 数据结构

```typescript
// 危险权限信息
export type DangerousPermissionInfo = {
  ruleValue: PermissionRuleValue
  source: PermissionRuleSource
  ruleDisplay: string      // 如 "Bash(*)" 或 "Bash(python:*)"
  sourceDisplay: string    // 如文件路径或 "--allowed-tools"
}

// Auto 模式门控检查结果
export type AutoModeGateCheckResult = {
  updateContext: (ctx: ToolPermissionContext) => ToolPermissionContext
  notification?: string
}

// Auto 模式不可用原因
export type AutoModeUnavailableReason = 'settings' | 'circuit-breaker' | 'model'

// Auto 模式启用状态
type AutoModeEnabledState = 'enabled' | 'disabled' | 'opt-in'
```

### 复杂状态机

```
权限模式状态转换:

                    ┌─────────────────────────────────────┐
                    │                                     ▼
default ──► acceptEdits ──► plan ──► bypassPermissions ──► auto
   ▲           │              │              │               │
   │           │              │              │               │
   └───────────┴──────────────┴──────────────┴───────────────┘
   
Plan 模式特殊处理:
- 进入 Plan 时保存 prePlanMode
- 如果从 auto 进入且 useAutoModeDuringPlan，保持分类器激活
- 退出 Plan 时恢复到 prePlanMode

Auto 模式特殊处理:
- 进入时剥离危险权限
- 离开时恢复危险权限
- 断路器可强制踢出用户
```

## 关键代码路径与文件引用

### 内部依赖

- `src/utils/permissions/dangerousPatterns.ts`: `DANGEROUS_BASH_PATTERNS`, `CROSS_PLATFORM_CODE_EXEC`
- `src/utils/permissions/PermissionMode.ts`: `permissionModeFromString`
- `src/utils/permissions/permissions.ts`: `applyPermissionRulesToPermissionContext`
- `src/utils/permissions/permissionsLoader.ts`: `loadAllPermissionRulesFromDisk`
- `src/utils/permissions/PermissionUpdate.ts`: `applyPermissionUpdate`, `AdditionalWorkingDirectory`
- `src/utils/permissions/permissionRuleParser.ts`: `normalizeLegacyToolName`, `permissionRuleValueFromString`, `permissionRuleValueToString`
- `src/utils/permissions/autoModeState.ts`: Auto 模式状态管理

### 外部调用方

- `src/cli/print.ts`: CLI 初始化
- `src/hooks/useReplBridge.tsx`: REPL 桥接
- `src/interactiveHelpers.tsx`: 交互式帮助
- `src/hooks/notifs/useAutoModeUnavailableNotification.ts`: 通知
- `src/bridge/replBridge.ts`: REPL 桥接
- `src/main.tsx`: 主入口
- `src/screens/REPL.tsx`: REPL 屏幕
- `src/components/PromptInput/PromptInput.tsx`: 提示输入
- `src/tools/ExitPlanModeTool/ExitPlanModeV2Tool.ts`: 退出 Plan 模式工具
- `src/utils/permissions/getNextPermissionMode.ts`: 模式切换
- `src/utils/permissions/bypassPermissionsKillswitch.ts`: 旁路权限开关
- `src/components/permissions/ExitPlanModePermissionRequest/ExitPlanModePermissionRequest.tsx`: 权限请求 UI

### 服务依赖

- `src/services/analytics/growthbook.ts`: Statsig/GrowthBook 集成
- `src/services/analytics/index.ts`: 分析事件
- `src/bootstrap/state.ts`: 应用状态管理
- `src/utils/settings/settings.ts`: 设置管理
- `src/utils/settings/constants.ts`: 设置常量
- `src/utils/model/model.ts`: 模型管理
- `src/utils/betas.ts`: Beta 功能
- `src/utils/gracefulShutdown.ts`: 优雅关闭

## 依赖与外部交互

### 运行时依赖

```typescript
// 核心依赖
import { feature } from 'bun:bundle'
import { relative } from 'path'
import {
  getOriginalCwd,
  handleAutoModeTransition,
  handlePlanModeTransition,
  setHasExitedPlanMode,
  setNeedsAutoModeExitAttachment,
} from '../../bootstrap/state.js'
import type {
  ToolPermissionContext,
  ToolPermissionRulesBySource,
} from '../../Tool.js'

// 权限相关
import { PermissionMode, permissionModeFromString } from './PermissionMode.js'
import { DangerousPermissionInfo, PermissionRule, PermissionRuleValue } from './PermissionRule.js'
import { applyPermissionUpdate, AdditionalWorkingDirectory } from './PermissionUpdate.js'
import type { PermissionUpdateDestination } from './PermissionUpdateSchema.js'
import {
  normalizeLegacyToolName,
  permissionRuleValueFromString,
  permissionRuleValueToString,
} from './permissionRuleParser.js'

// 外部服务
import {
  checkSecurityRestrictionGate,
  checkStatsigFeatureGate_CACHED_MAY_BE_STALE,
  getDynamicConfig_BLOCKS_ON_INIT,
  getFeatureValue_CACHED_MAY_BE_STALE,
} from 'src/services/analytics/growthbook.js'
import { logEvent } from '../../services/analytics/index.js'
```

### 功能标志依赖

| 功能标志 | 用途 |
|---------|------|
| `TRANSCRIPT_CLASSIFIER` | Auto 模式功能总开关 |
| `KAIROS` / `KAIROS_BRIEF` | Brief 工具支持 |

### 环境变量依赖

| 变量 | 用途 |
|-----|------|
| `USER_TYPE` | 区分 ant 用户和普通用户 |
| `CLAUDE_CODE_REMOTE` | 远程环境检测 |
| `CLAUDE_CODE_ENTRYPOINT` | 入口点检测 |

### 配置键

| 配置 | 用途 |
|-----|------|
| `tengu_auto_mode_config` | Auto 模式启用状态和断路器 |
| `tengu_disable_bypass_permissions_mode` | 禁用 bypassPermissions 模式 |
| `permissions.defaultMode` | 默认权限模式 |
| `permissions.disableBypassPermissionsMode` | 设置中禁用 bypass |
| `disableAutoMode` | 禁用 Auto 模式 |
| `skipAutoPermissionPrompt` | 跳过 Auto 权限提示 |
| `useAutoModeDuringPlan` | Plan 模式期间使用 Auto |

## 风险、边界与改进建议

### 潜在风险

1. **竞态条件复杂性**:
   - `verifyAutoModeGateAccess` 的设计非常复杂，为了处理异步检查期间的竞态条件
   - 返回变换函数而非直接修改状态增加了认知负担
   - 多处状态同步（`autoModeStateModule`、`toolPermissionContext`、`prePlanMode`）可能不一致

2. **断路器逻辑分散**:
   - 断路器状态在多个地方设置和检查
   - `setAutoModeCircuitBroken` 在 `verifyAutoModeGateAccess` 中调用
   - 但 `isAutoModeGateEnabled` 也检查断路器

3. **危险权限检测遗漏**:
   - 依赖 `DANGEROUS_BASH_PATTERNS` 列表，新的代码执行方式可能未覆盖
   - 复杂的 shell 命令可能绕过前缀检测

4. **CLI 解析复杂性**:
   - `parseToolListFromCLI` 使用字符级解析，容易出错
   - 嵌套括号和转义的处理可能不完善

### 边界情况

1. **模式切换嵌套**:
   ```typescript
   // 从 plan 进入 auto，再进入 plan
   // prePlanMode 的处理是否正确？
   ```

2. **异步检查期间的快速切换**:
   ```typescript
   // 用户在 verifyAutoModeGateAccess 等待期间快速按 Shift+Tab
   // 变换函数是否能正确处理？
   ```

3. **权限来源过滤**:
   ```typescript
   // isPermissionUpdateDestination 过滤某些来源
   // 这可能导致用户期望的持久化没有发生
   ```

4. **重复代码**:
   ```typescript
   // 代码中有明显的重复:
   // if (!result) { result = { mode: 'default', notification } }
   // if (!result) { result = { mode: 'default', notification } }
   // 第 802-804 行重复了第 798-800 行
   ```

### 改进建议

1. **状态机重构**:
   ```typescript
   // 使用显式状态机管理权限模式
   type PermissionState = 
     | { type: 'default' }
     | { type: 'acceptEdits' }
     | { type: 'plan', preMode: PermissionMode, autoActive: boolean }
     | { type: 'bypassPermissions' }
     | { type: 'auto', strippedRules: ToolPermissionRulesBySource }
   
   const transitions: Record<PermissionState['type'], PermissionMode[]> = {
     default: ['acceptEdits', 'bypassPermissions', 'auto'],
     acceptEdits: ['plan', 'default'],
     plan: ['bypassPermissions', 'auto', 'default'],
     bypassPermissions: ['auto', 'default'],
     auto: ['default']
   }
   ```

2. **统一权限检查**:
   ```typescript
   // 将分散的危险权限检查统一
   export function isDangerousPermission(
     toolName: string,
     ruleContent: string | undefined
   ): { dangerous: boolean; reason?: string; category?: 'interpreter' | 'wildcard' | 'agent' }
   ```

3. **修复重复代码**:
   ```typescript
   // 第 802-804 行应该删除
   // 或者添加注释说明为什么需要重复（如果有特殊原因）
   ```

4. **增强测试**:
   ```typescript
   // 需要测试场景:
   // - 快速模式切换
   // - 断路器触发
   // - 异步检查期间的竞态条件
   // - 各种危险权限组合
   // - Plan + Auto 组合状态
   ```

5. **文档完善**:
   ```typescript
   // 添加状态转换图注释
   // 解释为什么使用变换函数模式
   // 记录每个门控检查的优先级
   ```

6. **性能优化**:
   ```typescript
   // 缓存危险权限检查结果
   const dangerousPermissionCache = new Map<string, boolean>()
   
   // 避免重复解析相同的规则
   const parsedRuleCache = new Map<string, PermissionRuleValue>()
   ```

7. **错误处理增强**:
   ```typescript
   // 当前某些错误只是记录日志，建议增加用户可见的反馈
   if (dangerousPermissions.length > 0) {
     warnings.push(`Removed ${dangerousPermissions.length} dangerous permissions for auto mode`)
   }
   ```

8. **配置验证**:
   ```typescript
   // 添加配置验证函数
   export function validatePermissionConfig(config: unknown): {
     valid: boolean
     errors: string[]
     warnings: string[]
   }
   ```
