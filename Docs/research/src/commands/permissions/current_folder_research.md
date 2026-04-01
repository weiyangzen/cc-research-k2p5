# src/commands/permissions 深度研究文档

## 1. 场景与职责

### 1.1 功能定位

`src/commands/permissions` 目录实现了 **Claude Code 的权限管理命令** (`/permissions` 或 `/allowed-tools`)。这是一个交互式命令，为用户提供了一个基于终端 UI 的权限规则管理界面，允许用户查看、添加、删除和管理工具使用权限规则。

### 1.2 使用场景

- **权限规则管理**：用户需要查看当前配置的 allow/ask/deny 规则
- **最近拒绝处理**：查看和恢复被 Auto Mode 分类器拒绝的命令
- **工作区目录管理**：添加或移除额外的工作区目录，扩展文件访问范围
- **权限问题排查**：当工具使用被意外拒绝时，检查规则冲突

### 1.3 核心职责

1. 提供交互式权限规则列表界面（Tab 切换：Recent/Allow/Ask/Deny/Workspace）
2. 支持添加新的权限规则（allow/ask/deny）
3. 支持删除现有权限规则
4. 显示最近被 Auto Mode 拒绝的命令并允许快速恢复
5. 管理工作区目录（additional working directories）
6. 检测并警告不可达规则（规则被 shadow）

---

## 2. 功能点目的

### 2.1 权限规则类型

| 规则类型 | 行为 | 用途 |
|---------|------|------|
| **Allow** | 自动允许 | 对可信工具/命令跳过确认提示 |
| **Ask** | 总是询问 | 对敏感操作强制人工确认 |
| **Deny** | 自动拒绝 | 禁止特定工具或命令模式 |

### 2.2 规则来源（Source）

规则可以来自多个来源，按优先级排序：

1. **`policySettings`** - 企业策略设置（最高优先级，只读）
2. **`flagSettings`** - 命令行 flag 设置
3. **`projectSettings`** - 项目级设置（提交到 git）
4. **`localSettings`** - 本地设置（gitignored）
5. **`userSettings`** - 用户全局设置（~/.claude/settings.json）
6. **`cliArg`** - 命令行参数
7. **`command`** - 命令 frontmatter
8. **`session`** - 当前会话（内存中，不持久化）

### 2.3 工作区目录管理

- **原始工作目录**：启动时的当前目录（只读显示）
- **额外工作目录**：通过 `/add-dir` 或 Permissions 命令添加
- 额外目录可以仅对当前会话生效，或持久化到 localSettings

### 2.4 最近拒绝（Recent Denials）

- 仅在 `TRANSCRIPT_CLASSIFIER` feature flag 开启时可用
- 显示最近被 Auto Mode 分类器拒绝的命令
- 允许用户：
  - 批准（Approve）：临时允许该命令
  - 重试（Retry）：批准并立即重试执行

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 PermissionRuleValue
```typescript
// src/types/permissions.ts
export type PermissionRuleValue = {
  toolName: string      // 工具名称，如 "Bash", "Read", "WebFetch"
  ruleContent?: string  // 可选的内容限定，如 "ls:*", "npm install"
}
```

#### 3.1.2 PermissionRule
```typescript
// src/types/permissions.ts
export type PermissionRule = {
  source: PermissionRuleSource      // 规则来源
  ruleBehavior: PermissionBehavior  // 'allow' | 'deny' | 'ask'
  ruleValue: PermissionRuleValue    // 规则值
}
```

#### 3.1.3 ToolPermissionContext
```typescript
// src/Tool.ts
export type ToolPermissionContext = DeepImmutable<{
  mode: PermissionMode
  additionalWorkingDirectories: Map<string, AdditionalWorkingDirectory>
  alwaysAllowRules: ToolPermissionRulesBySource
  alwaysDenyRules: ToolPermissionRulesBySource
  alwaysAskRules: ToolPermissionRulesBySource
  isBypassPermissionsModeAvailable: boolean
  // ... 其他字段
}>
```

### 3.2 规则解析与序列化

#### 3.2.1 规则字符串格式

规则使用特定格式存储：
- 工具级规则：`ToolName`（如 `Bash`, `Read`）
- 内容限定规则：`ToolName(content)`（如 `Bash(ls:*)`, `Read(/*.md)`）

#### 3.2.2 转义处理

内容中的特殊字符需要转义（`src/utils/permissions/permissionRuleParser.ts`）：
- `\` → `\\`
- `(` → `\(`
- `)` → `\)`

解析时反向处理。

#### 3.2.3 核心函数

```typescript
// src/utils/permissions/permissionRuleParser.ts
export function permissionRuleValueFromString(ruleString: string): PermissionRuleValue
export function permissionRuleValueToString(ruleValue: PermissionRuleValue): string
export function normalizeLegacyToolName(name: string): string  // 处理工具名别名
```

### 3.3 权限更新机制

#### 3.3.1 PermissionUpdate 类型

```typescript
// src/types/permissions.ts
export type PermissionUpdate =
  | { type: 'addRules'; destination: PermissionUpdateDestination; rules: PermissionRuleValue[]; behavior: PermissionBehavior }
  | { type: 'replaceRules'; destination: PermissionUpdateDestination; rules: PermissionRuleValue[]; behavior: PermissionBehavior }
  | { type: 'removeRules'; destination: PermissionUpdateDestination; rules: PermissionRuleValue[]; behavior: PermissionBehavior }
  | { type: 'setMode'; destination: PermissionUpdateDestination; mode: ExternalPermissionMode }
  | { type: 'addDirectories'; destination: PermissionUpdateDestination; directories: string[] }
  | { type: 'removeDirectories'; destination: PermissionUpdateDestination; directories: string[] }
```

#### 3.3.2 应用更新

```typescript
// src/utils/permissions/PermissionUpdate.ts
export function applyPermissionUpdate(
  context: ToolPermissionContext,
  update: PermissionUpdate
): ToolPermissionContext

export function persistPermissionUpdate(update: PermissionUpdate): void
```

更新流程：
1. 应用更新到内存中的 `ToolPermissionContext`
2. 如果目标支持持久化（userSettings/projectSettings/localSettings），写入磁盘

### 3.4 不可达规则检测

```typescript
// src/utils/permissions/shadowedRuleDetection.ts
export function detectUnreachableRules(
  context: ToolPermissionContext,
  options: DetectUnreachableRulesOptions
): UnreachableRule[]
```

检测两种 shadow 情况：
1. **Deny Shadow**：`Bash` deny 规则使 `Bash(ls:*)` allow 规则不可达
2. **Ask Shadow**：`Bash` ask 规则使 `Bash(ls:*)` allow 规则不可达（会优先提示）

特殊处理：当 sandbox auto-allow 开启时，个人设置的 Bash ask 规则不会 shadow 特定的 allow 规则。

### 3.5 UI 组件架构

```
PermissionRuleList (主组件)
├── Tabs
│   ├── RecentDenialsTab    - 最近拒绝的命令
│   ├── PermissionRulesTab  - Allow 规则列表
│   ├── PermissionRulesTab  - Ask 规则列表
│   ├── PermissionRulesTab  - Deny 规则列表
│   └── WorkspaceTab        - 工作区目录管理
├── RuleDetails             - 规则详情/删除确认
├── PermissionRuleInput     - 添加规则输入
├── AddPermissionRules      - 选择保存位置
├── AddWorkspaceDirectory   - 添加工作区目录
└── RemoveWorkspaceDirectory - 移除工作区目录确认
```

---

## 4. 关键代码路径与文件引用

### 4.1 命令入口

| 文件 | 职责 |
|------|------|
| `src/commands/permissions/index.ts` | 命令定义，类型为 `local-jsx` |
| `src/commands/permissions/permissions.tsx` | 命令实现，渲染 `PermissionRuleList` |
| `src/commands.ts` | 命令注册（`permissions` 和别名 `allowed-tools`） |

### 4.2 核心组件

| 文件 | 职责 |
|------|------|
| `src/components/permissions/rules/PermissionRuleList.tsx` | 主列表界面，管理所有状态 |
| `src/components/permissions/rules/PermissionRuleInput.tsx` | 规则输入组件 |
| `src/components/permissions/rules/AddPermissionRules.tsx` | 选择保存位置对话框 |
| `src/components/permissions/rules/PermissionRuleDescription.tsx` | 规则描述显示 |
| `src/components/permissions/rules/RecentDenialsTab.tsx` | 最近拒绝列表 |
| `src/components/permissions/rules/WorkspaceTab.tsx` | 工作区目录列表 |
| `src/components/permissions/rules/AddWorkspaceDirectory.tsx` | 添加目录对话框 |
| `src/components/permissions/rules/RemoveWorkspaceDirectory.tsx` | 移除目录确认 |

### 4.3 权限工具函数

| 文件 | 职责 |
|------|------|
| `src/utils/permissions/permissions.ts` | 核心权限检查逻辑（`hasPermissionsToUseTool`） |
| `src/utils/permissions/PermissionRule.ts` | 规则类型和 schema |
| `src/utils/permissions/permissionRuleParser.ts` | 规则字符串解析/序列化 |
| `src/utils/permissions/PermissionUpdate.ts` | 权限更新应用和持久化 |
| `src/utils/permissions/PermissionUpdateSchema.ts` | 更新操作的 Zod schema |
| `src/utils/permissions/shadowedRuleDetection.ts` | 不可达规则检测 |
| `src/utils/autoModeDenials.ts` | 最近拒绝记录管理 |

### 4.4 类型定义

| 文件 | 职责 |
|------|------|
| `src/types/permissions.ts` | 权限相关类型（打破循环依赖） |
| `src/Tool.ts` | `ToolPermissionContext` 定义 |

### 4.5 关键调用链

#### 4.5.1 添加规则流程
```
PermissionRuleList
  → setAddingRuleToTab(tab)           // 显示输入界面
  → PermissionRuleInput
    → onSubmit(ruleValue, behavior)
    → setValidatedRule({ruleValue, ruleBehavior})
  → AddPermissionRules
    → onSelect(destination)
    → applyPermissionUpdate()         // 应用到 context
    → persistPermissionUpdate()       // 持久化到设置
    → detectUnreachableRules()        // 检测冲突
    → onAddRules(rules, unreachable)  // 回调更新 UI
```

#### 4.5.2 删除规则流程
```
PermissionRuleList
  → setSelectedRule(rule)
  → RuleDetails
    → onDelete()
    → deletePermissionRule()
      → applyPermissionUpdate({type: 'removeRules'})
      → deletePermissionRuleFromSettings()  // 从磁盘删除
    → setSelectedRule(undefined)
```

#### 4.5.3 最近拒绝处理流程
```
RecentDenialsTab
  → useInput('r')                     // 监听 'r' 键
  → setRetry() / setApproved()
  → onStateChange({approved, retry, denials})
  → PermissionRuleList 更新 denialStateRef
  → onExit() / onRetryDenials()
    → createPermissionRetryMessage()  // 创建重试消息
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖

#### 5.1.1 状态管理
- `src/state/AppState.tsx` - 全局状态，包含 `toolPermissionContext`
- `useAppState`, `useSetAppState` - 读取和更新权限上下文

#### 5.1.2 设置系统
- `src/utils/settings/settings.ts` - 设置读写
- `src/utils/settings/constants.ts` - 设置源常量
- `src/utils/permissions/permissionsLoader.ts` - 权限规则加载

#### 5.1.3 UI 组件
- `src/components/CustomSelect/select.tsx` - 选择器组件
- `src/components/design-system/Tabs.tsx` - Tab 切换
- `src/components/design-system/Dialog.tsx` - 对话框
- `src/components/design-system/Pane.tsx` - 面板容器

#### 5.1.4 输入处理
- `src/hooks/useSearchInput.ts` - 搜索输入管理
- `src/hooks/useExitOnCtrlCDWithKeybindings.ts` - Ctrl+C/D 退出处理
- `src/keybindings/useKeybinding.ts` - 键盘绑定

### 5.2 外部依赖

#### 5.2.1 React/INK
- `react` - UI 框架（使用 React Compiler 优化）
- `ink` - 终端渲染（项目自定义版本 `src/ink.js`）

#### 5.2.2 工具库
- `chalk` - 终端颜色
- `figures` - 终端图标
- `usehooks-ts` - React hooks（`useDebounceCallback`）

### 5.3 交互接口

#### 5.3.1 与权限检查系统的交互
```typescript
// src/utils/permissions/permissions.ts
export const hasPermissionsToUseTool: CanUseToolFn = async (
  tool,
  input,
  context,
  assistantMessage,
  toolUseID,
): Promise<PermissionDecision>
```

#### 5.3.2 与 Auto Mode 的交互
```typescript
// src/utils/autoModeDenials.ts
export function recordAutoModeDenial(denial: AutoModeDenial): void
export function getAutoModeDenials(): readonly AutoModeDenial[]
```

#### 5.3.3 与消息系统的交互
```typescript
// src/utils/messages.ts
export function createPermissionRetryMessage(
  commands: string[],
): SystemPermissionRetryMessage
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 规则 Shadow 风险
- **问题**：用户可能配置了互相冲突的规则而不自知
- **缓解**：添加规则时检测并警告不可达规则（`detectUnreachableRules`）
- **边界**：仅检测 tool-wide 规则对 specific 规则的 shadow，不检测相同 specificity 的冲突

#### 6.1.2 持久化源限制
- **问题**：`session` 和 `cliArg` 源的规则无法从 UI 删除（内存中）
- **表现**：删除按钮对这些规则不可用

#### 6.1.3 企业策略规则只读
- **问题**：`policySettings` 源的规则无法修改
- **表现**：显示为只读，删除操作会抛出错误

#### 6.1.4 Auto Mode 依赖
- **问题**：Recent Denials 功能依赖 `TRANSCRIPT_CLASSIFIER` feature flag
- **影响**：flag 关闭时该 Tab 始终为空

### 6.2 边界情况

#### 6.2.1 规则字符串解析
- 畸形规则字符串（如 `ToolName(` 未闭合）会被当作完整工具名处理
- 空内容 `ToolName()` 或通配符 `ToolName(*)` 被归一化为工具级规则

#### 6.2.2 工作区目录
- 根目录 `/` 不能被添加（太宽泛）
- 添加目录时进行验证，确保目录存在且可访问

#### 6.2.3 并发编辑
- 设置文件可能被外部编辑，存在竞态条件
- 当前实现没有文件锁机制

### 6.3 改进建议

#### 6.3.1 功能增强
1. **规则排序**：当前规则按字符串排序，可改为按添加时间或优先级排序
2. **批量操作**：支持多选删除规则
3. **规则测试**：添加测试功能，验证规则是否按预期匹配特定命令
4. **导入/导出**：支持从文件批量导入/导出规则

#### 6.3.2 用户体验
1. **搜索优化**：当前搜索是简单字符串包含，可支持正则或模糊匹配
2. **规则预览**：添加规则前预览其效果
3. **冲突可视化**：图形化展示规则冲突关系
4. **快捷键提示**：更多上下文相关的快捷键提示

#### 6.3.3 技术债务
1. **React Compiler**：组件已使用 React Compiler 优化，但部分缓存逻辑较复杂，可考虑简化
2. **类型安全**：部分 `any` 类型可收紧
3. **测试覆盖**：添加更多单元测试，特别是规则解析和 shadow 检测

#### 6.3.4 架构优化
1. **状态管理**：当前使用 React state + ref 混合管理，可考虑统一
2. **错误处理**：持久化失败时的错误提示可以更详细
3. **性能优化**：规则数量很大时的渲染性能（当前限制显示数量但未做虚拟化）

### 6.4 安全考虑

1. **规则持久化**：确保敏感规则不会被意外提交到 git（`localSettings` vs `projectSettings`）
2. **路径验证**：添加工作区目录时验证路径合法性，防止路径遍历
3. **沙箱交互**：sandbox auto-allow 逻辑需要持续测试确保安全性

---

## 附录：文件清单

### 命令实现
- `src/commands/permissions/index.ts` (11 lines)
- `src/commands/permissions/permissions.tsx` (10 lines)

### 组件实现
- `src/components/permissions/rules/PermissionRuleList.tsx` (~1179 lines)
- `src/components/permissions/rules/PermissionRuleInput.tsx` (~138 lines)
- `src/components/permissions/rules/AddPermissionRules.tsx` (~180 lines)
- `src/components/permissions/rules/PermissionRuleDescription.tsx` (~76 lines)
- `src/components/permissions/rules/RecentDenialsTab.tsx` (~207 lines)
- `src/components/permissions/rules/WorkspaceTab.tsx` (~150 lines)
- `src/components/permissions/rules/AddWorkspaceDirectory.tsx` (~340 lines)
- `src/components/permissions/rules/RemoveWorkspaceDirectory.tsx` (~110 lines)

### 权限工具
- `src/utils/permissions/permissions.ts` (~1487 lines)
- `src/utils/permissions/PermissionRule.ts` (~40 lines)
- `src/utils/permissions/permissionRuleParser.ts` (~198 lines)
- `src/utils/permissions/PermissionUpdate.ts` (~389 lines)
- `src/utils/permissions/PermissionUpdateSchema.ts` (~78 lines)
- `src/utils/permissions/shadowedRuleDetection.ts` (~234 lines)
- `src/utils/autoModeDenials.ts` (~26 lines)

### 类型定义
- `src/types/permissions.ts` (~441 lines)
