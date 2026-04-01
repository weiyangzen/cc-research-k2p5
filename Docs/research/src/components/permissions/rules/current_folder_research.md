# 权限规则管理组件研究文档

## 1. 场景与职责

### 1.1 目录定位

`src/components/permissions/rules/` 是 Claude Code 权限系统的**交互式管理界面**，提供用户通过 TUI（终端用户界面）查看、添加、删除权限规则和工作空间目录的能力。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| **规则可视化** | 以标签页形式展示 allow/ask/deny 三类规则，支持搜索过滤 |
| **规则编辑** | 添加新规则（带语法验证）、删除已有规则（带确认对话框） |
| **工作空间管理** | 添加/移除额外工作目录，控制文件访问范围 |
| **最近拒绝查看** | 展示 Auto Mode 分类器拒绝的命令历史，支持快速授权重试 |
| **阴影规则检测** | 添加规则时检测不可达规则（被 ask/deny 遮蔽的 allow 规则） |
| **持久化选择** | 支持选择规则保存位置（localSettings/projectSettings/userSettings） |

### 1.3 调用入口

```typescript
// src/commands/permissions/permissions.tsx
export const call: LocalJSXCommandCall = async (onDone, context) => {
  return <PermissionRuleList 
    onExit={onDone} 
    onRetryDenials={commands => {
      context.setMessages(prev => [...prev, createPermissionRetryMessage(commands)])
    }} 
  />
}
```

用户通过 `/permissions` 命令触发，进入交互式权限管理界面。

---

## 2. 功能点目的

### 2.1 功能矩阵

| 组件 | 功能 | 用户价值 |
|------|------|----------|
| `PermissionRuleList` | 主容器，5个标签页导航 | 统一入口管理所有权限配置 |
| `RecentDenialsTab` | 查看被 Auto Mode 拒绝的命令 | 快速发现并授权被误拦的操作 |
| `PermissionRulesTab` | 浏览/搜索 allow/ask/deny 规则 | 了解当前权限配置全貌 |
| `PermissionRuleInput` | 输入新规则（语法验证） | 精确控制工具使用权限 |
| `AddPermissionRules` | 选择规则保存位置 | 区分个人/项目/本地配置 |
| `WorkspaceTab` | 管理额外工作目录 | 扩展文件访问范围到项目外 |
| `AddWorkspaceDirectory` | 目录输入与验证 | 安全地添加外部目录 |
| `RemoveWorkspaceDirectory` | 确认移除目录 | 撤销不再需要的访问权限 |
| `PermissionRuleDescription` | 规则语义化描述 | 理解规则实际作用 |
| `RuleDetails` | 规则详情与删除确认 | 防止误删重要规则 |

### 2.2 规则行为语义

| 行为 | 含义 | 示例场景 |
|------|------|----------|
| `allow` | 自动允许，不提示 | 信任 `Bash(ls:*)` 列出文件 |
| `ask` | 强制询问，每次确认 | 敏感操作如 `Bash(rm:*)` |
| `deny` | 完全禁止，直接拒绝 | 禁用危险工具如 `WebFetch` |

---

## 3. 具体技术实现

### 3.1 核心数据类型

```typescript
// src/types/permissions.ts

// 权限行为
export type PermissionBehavior = 'allow' | 'deny' | 'ask'

// 规则值（工具+可选内容限定）
export type PermissionRuleValue = {
  toolName: string        // 如 "Bash", "Read"
  ruleContent?: string    // 如 "ls:*", "/home/user/*.md"
}

// 完整规则（含来源和行为）
export type PermissionRule = {
  source: PermissionRuleSource           // 来源设置
  ruleBehavior: PermissionBehavior       // allow/ask/deny
  ruleValue: PermissionRuleValue         // 规则内容
}

// 规则来源
export type PermissionRuleSource = 
  | 'userSettings'      // ~/.claude/settings.json
  | 'projectSettings'   // .claude/settings.json (git tracked)
  | 'localSettings'     // .claude/settings.local.json (gitignored)
  | 'flagSettings'      // --settings flag
  | 'policySettings'    // managed-settings.json (企业策略)
  | 'cliArg'            // 命令行参数
  | 'command'           // 命令 frontmatter
  | 'session'           // 当前会话（内存）

// 权限更新操作
export type PermissionUpdate =
  | { type: 'addRules', destination: PermissionUpdateDestination, rules: PermissionRuleValue[], behavior: PermissionBehavior }
  | { type: 'removeRules', destination: PermissionUpdateDestination, rules: PermissionRuleValue[], behavior: PermissionBehavior }
  | { type: 'addDirectories', destination: PermissionUpdateDestination, directories: string[] }
  | { type: 'removeDirectories', destination: PermissionUpdateDestination, directories: string[] }
```

### 3.2 规则字符串格式协议

```typescript
// src/utils/permissions/permissionRuleParser.ts

// 格式: "ToolName" 或 "ToolName(content)"
// 示例:
"Bash"                    // { toolName: "Bash" }
"Bash(ls:*)"             // { toolName: "Bash", ruleContent: "ls:*" }
"Read(/*.md)"             // { toolName: "Read", ruleContent: "/*.md" }
"Bash(python -c \"print\\(1\\)\")"  // 括号转义

// 转义规则:
// - \( → (
// - \) → )
// - \\ → \
```

### 3.3 关键流程

#### 3.3.1 规则列表加载流程

```
PermissionRuleList 渲染
  → useAppState(s => s.toolPermissionContext)
  → getAllowRules(context) / getDenyRules(context) / getAskRules(context)
    → PERMISSION_RULE_SOURCES.flatMap(source => 
         context.alwaysAllowRules[source].map(ruleString => ({
           source,
           ruleBehavior: 'allow',
           ruleValue: permissionRuleValueFromString(ruleString)
         }))
       )
  → 构建 Map<ruleKey, PermissionRule> 用于快速查找
  → 按规则字符串字母排序
  → 渲染 Select 组件
```

#### 3.3.2 添加规则流程

```
用户选择 "Add a new rule"
  → PermissionRuleInput 渲染
  → 用户输入规则字符串（如 "Bash(npm install)"）
  → permissionRuleValueFromString() 解析
  → onSubmit(ruleValue, ruleBehavior)
  → setValidatedRule({ruleValue, ruleBehavior})
  → AddPermissionRules 渲染
  → 用户选择保存位置（localSettings/projectSettings/userSettings）
  → applyPermissionUpdate(context, {type: 'addRules', ...})
    → 更新内存中的 context
  → persistPermissionUpdate({type: 'addRules', ...})
    → addPermissionRulesToSettings() 写入磁盘
  → detectUnreachableRules(updatedContext, {sandboxAutoAllowEnabled})
    → 检测新规则是否被遮蔽
  → onAddRules(rules, newUnreachable)
  → 显示成功/警告消息
```

#### 3.3.3 删除规则流程

```
用户选择某条规则
  → RuleDetails 渲染（显示规则详情和来源）
  → 用户确认删除
  → deletePermissionRule({rule, initialContext, setToolPermissionContext})
    → 检查 source 是否可编辑（非 policySettings/flagSettings/command）
    → applyPermissionUpdate({type: 'removeRules', ...})
    → 如果是持久化来源：deletePermissionRuleFromSettings(rule)
      → 从 settings.json 中移除对应条目
    → setToolPermissionContext(updatedContext)
  → 返回规则列表，显示删除成功消息
```

#### 3.3.4 工作空间目录添加流程

```
用户选择 "Add directory..."
  → AddWorkspaceDirectory 渲染
  → 用户输入目录路径
  → debouncedFetchSuggestions() 提供自动补全
  → handleSubmit(path)
    → validateDirectoryForWorkspace(path, permissionContext)
      → stat(absolutePath) 验证存在且为目录
      → 检查是否已在工作目录内（避免重复）
    → 返回 AddDirectoryResult
  → 用户选择 "Yes, for this session" 或 "Yes, and remember"
  → applyPermissionUpdate({type: 'addDirectories', destination: remember ? 'localSettings' : 'session'})
  → 如需持久化：persistPermissionUpdate() 写入 localSettings
```

#### 3.3.5 最近拒绝处理流程

```
RecentDenialsTab 渲染
  → getAutoModeDenials() 获取内存中的拒绝记录
  → 渲染为 Select 选项（带 StatusIcon 状态图标）
  → 用户按 Enter 切换 approved 状态
  → 用户按 'r' 切换 retry 状态（同时自动 approved）
  → onStateChange({approved, retry, denials}) 通知父组件
  → 用户退出时：
    - retry 非空 → onRetryDenials(commands) → 发送重试消息
    - approved 非空 → onExit(approvedMsg + changes)
```

### 3.4 阴影规则检测算法

```typescript
// src/utils/permissions/shadowedRuleDetection.ts

// 检测不可达规则的核心逻辑
export function detectUnreachableRules(
  context: ToolPermissionContext,
  options: { sandboxAutoAllowEnabled: boolean }
): UnreachableRule[] {
  const unreachable: UnreachableRule[] = []
  const allowRules = getAllowRules(context)
  const askRules = getAskRules(context)
  const denyRules = getDenyRules(context)

  for (const allowRule of allowRules) {
    // 1. 检查是否被 deny 规则完全阻塞（更严重）
    const denyResult = isAllowRuleShadowedByDenyRule(allowRule, denyRules)
    if (denyResult.shadowed) {
      unreachable.push({
        rule: allowRule,
        reason: `Blocked by "${denyResult.shadowedBy.ruleValue.toolName}" deny rule`,
        shadowedBy: denyResult.shadowedBy,
        shadowType: 'deny',
        fix: generateFixSuggestion('deny', denyResult.shadowedBy, allowRule)
      })
      continue
    }

    // 2. 检查是否被 ask 规则遮蔽（总是提示，allow 不生效）
    const askResult = isAllowRuleShadowedByAskRule(allowRule, askRules, options)
    if (askResult.shadowed) {
      // 特殊例外：Bash + sandbox + 个人设置 → 不视为遮蔽
      if (toolName === 'Bash' && options.sandboxAutoAllowEnabled && 
          !isSharedSettingSource(shadowingAskRule.source)) {
        continue
      }
      unreachable.push({...})
    }
  }
  return unreachable
}
```

### 3.5 数据结构

#### 3.5.1 ToolPermissionContext 结构

```typescript
// src/Tool.ts
export type ToolPermissionContext = DeepImmutable<{
  mode: PermissionMode                                    // 当前权限模式
  additionalWorkingDirectories: Map<string, AdditionalWorkingDirectory>
  alwaysAllowRules: ToolPermissionRulesBySource          // { [source]: string[] }
  alwaysDenyRules: ToolPermissionRulesBySource
  alwaysAskRules: ToolPermissionRulesBySource
  isBypassPermissionsModeAvailable: boolean
  shouldAvoidPermissionPrompts?: boolean                  // headless 模式
  awaitAutomatedChecksBeforeDialog?: boolean              // coordinator workers
}>

// 示例数据结构
{
  mode: 'auto',
  additionalWorkingDirectories: Map {
    '/home/user/project' => { path: '/home/user/project', source: 'localSettings' }
  },
  alwaysAllowRules: {
    localSettings: ['Bash(ls:*)', 'Read(/*.md)'],
    userSettings: ['WebFetch']
  },
  alwaysDenyRules: {
    userSettings: ['Bash(rm:*)']
  },
  alwaysAskRules: {
    projectSettings: ['Bash']
  }
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 组件文件清单

| 文件 | 行数 | 导出 | 职责 |
|------|------|------|------|
| `PermissionRuleList.tsx` | ~1179 | `PermissionRuleList` | 主容器，管理5个标签页状态 |
| `AddPermissionRules.tsx` | ~180 | `AddPermissionRules` | 保存位置选择对话框 |
| `PermissionRuleInput.tsx` | ~138 | `PermissionRuleInput` | 规则输入与语法验证 |
| `PermissionRuleDescription.tsx` | ~76 | `PermissionRuleDescription` | 规则语义化描述渲染 |
| `RecentDenialsTab.tsx` | ~207 | `RecentDenialsTab` | 最近拒绝列表与操作 |
| `WorkspaceTab.tsx` | ~150 | `WorkspaceTab` | 工作空间目录列表 |
| `AddWorkspaceDirectory.tsx` | ~340 | `AddWorkspaceDirectory` | 目录输入与验证 |
| `RemoveWorkspaceDirectory.tsx` | ~110 | `RemoveWorkspaceDirectory` | 移除确认对话框 |

### 4.2 核心依赖工具函数

| 文件 | 关键函数 | 用途 |
|------|----------|------|
| `src/utils/permissions/permissions.ts` | `getAllowRules`, `getDenyRules`, `getAskRules`, `deletePermissionRule` | 规则查询与删除 |
| `src/utils/permissions/PermissionUpdate.ts` | `applyPermissionUpdate`, `persistPermissionUpdate` | 规则变更应用与持久化 |
| `src/utils/permissions/permissionRuleParser.ts` | `permissionRuleValueFromString`, `permissionRuleValueToString` | 规则字符串解析与序列化 |
| `src/utils/permissions/shadowedRuleDetection.ts` | `detectUnreachableRules` | 不可达规则检测 |
| `src/utils/permissions/permissionsLoader.ts` | `addPermissionRulesToSettings`, `deletePermissionRuleFromSettings` | 磁盘读写 |
| `src/utils/autoModeDenials.ts` | `getAutoModeDenials`, `recordAutoModeDenial` | 拒绝记录管理 |
| `src/commands/add-dir/validation.ts` | `validateDirectoryForWorkspace` | 目录验证 |

### 4.3 状态管理

```typescript
// 全局状态（Zustand）
interface AppState {
  toolPermissionContext: ToolPermissionContext
  denialTracking?: DenialTrackingState
}

// PermissionRuleList 本地状态
const [selectedRule, setSelectedRule] = useState<PermissionRule>()
const [addingRuleToTab, setAddingRuleToTab] = useState<TabType | null>(null)
const [validatedRule, setValidatedRule] = useState<{ruleValue, ruleBehavior}>()
const [isAddingWorkspaceDirectory, setIsAddingWorkspaceDirectory] = useState(false)
const [removingDirectory, setRemovingDirectory] = useState<string | null>(null)
const [isSearchMode, setIsSearchMode] = useState(false)
const [changes, setChanges] = useState<string[]>([])  // 操作记录
```

### 4.4 关键渲染路径

```
PermissionRuleList
├── selectedRule ? RuleDetails
├── addingRuleToTab ? PermissionRuleInput
├── validatedRule ? AddPermissionRules
├── isAddingWorkspaceDirectory ? AddWorkspaceDirectory
├── removingDirectory ? RemoveWorkspaceDirectory
└── Tabs
    ├── Tab "recent" → RecentDenialsTab
    ├── Tab "allow" → PermissionRulesTab(tab="allow")
    ├── Tab "ask" → PermissionRulesTab(tab="ask")
    ├── Tab "deny" → PermissionRulesTab(tab="deny")
    └── Tab "workspace" → WorkspaceTab
```

---

## 5. 依赖与外部交互

### 5.1 直接依赖

```typescript
// UI 组件
import { Select } from '../../../components/CustomSelect/select.js'
import { Box, Text } from '../../../ink.js'
import { Dialog } from '../../design-system/Dialog.js'
import { Tab, Tabs } from '../../design-system/Tabs.js'
import { Pane } from '../../design-system/Pane.js'
import { SearchBox } from '../../SearchBox.js'
import TextInput from '../../../components/TextInput.js'

// 权限工具
import { 
  deletePermissionRule, 
  getAllowRules, 
  getAskRules, 
  getDenyRules 
} from '../../../utils/permissions/permissions.js'
import { 
  applyPermissionUpdate, 
  persistPermissionUpdate 
} from '../../../utils/permissions/PermissionUpdate.js'
import { detectUnreachableRules } from '../../../utils/permissions/shadowedRuleDetection.js'
import { permissionRuleValueToString } from '../../../utils/permissions/permissionRuleParser.js'

// 状态管理
import { useAppState, useSetAppState } from 'src/state/AppState.js'

// 其他
import { validateDirectoryForWorkspace } from '../../../commands/add-dir/validation.js'
import { getAutoModeDenials } from '../../../utils/autoModeDenials.js'
import { SandboxManager } from '../../../utils/sandbox/sandbox-adapter.js'
```

### 5.2 外部调用方

| 调用方 | 用途 |
|--------|------|
| `src/commands/permissions/permissions.tsx` | 将 PermissionRuleList 包装为可执行命令 |

### 5.3 配置依赖

| 配置项 | 来源 | 用途 |
|--------|------|------|
| `permissions.allow` | settings.json | allow 规则列表 |
| `permissions.deny` | settings.json | deny 规则列表 |
| `permissions.ask` | settings.json | ask 规则列表 |
| `permissions.additionalDirectories` | settings.json | 额外工作目录 |
| `allowManagedPermissionRulesOnly` | managed-settings.json | 企业策略：仅允许托管规则 |
| `TRANSCRIPT_CLASSIFIER` feature flag | bundle feature | 是否启用 Auto Mode |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 规则遮蔽风险

**问题**: 用户可能添加永远不会生效的 allow 规则（被 ask/deny 遮蔽）。

**当前缓解**: 
- `detectUnreachableRules` 检测并警告
- 添加规则时显示警告信息（黄色）
- 提供修复建议

**边界情况**:
- Bash + Sandbox 模式下，个人 ask 规则不遮蔽 allow 规则（预期行为）
- 共享设置（projectSettings/policySettings）始终警告，因为其他团队成员可能无 sandbox

#### 6.1.2 设置损坏风险

**问题**: 并发写入 settings.json 可能导致数据丢失。

**当前缓解**:
- `updateSettingsForSource` 内部有文件锁机制
- `getSettingsForSourceLenient_FOR_EDITING_ONLY_NOT_FOR_READING` 容错读取

#### 6.1.3 策略限制绕过

**问题**: `allowManagedPermissionRulesOnly` 启用时，用户仍可通过 session 添加临时规则。

**当前行为**: 
- 持久化被阻止（`addPermissionRulesToSettings` 返回 false）
- 但内存中的 session 规则仍生效

### 6.2 边界情况

| 场景 | 行为 |
|------|------|
| 输入无效规则字符串 | `permissionRuleValueFromString` 回退为 toolName 模式 |
| 删除 policySettings 规则 | 抛出错误："Cannot delete permission rules from read-only settings" |
| 添加重复规则 | 自动去重，静默成功 |
| 目录已在工作区内 | 验证失败，提示已存在 |
| 目录不存在 | 验证失败，提示路径未找到 |
| Auto Mode 未启用 | `getAutoModeDenials()` 返回空数组，RecentDenialsTab 显示空状态 |
| 超过最大拒绝记录数（20） | 新记录替换最旧记录（FIFO） |

### 6.3 改进建议

#### 6.3.1 规则语法高亮与补全

**现状**: `PermissionRuleInput` 是纯文本输入，无语法高亮。

**建议**: 
- 添加工具名自动补全（已知工具列表）
- 实时语法验证反馈（红色边框）
- 规则模板选择（常见模式如 `Bash(git:*)`）

#### 6.3.2 批量操作支持

**现状**: 只能单条添加/删除规则。

**建议**:
- 支持多选删除（Shift/Ctrl 选择）
- 导入/导出规则为 JSON/CSV

#### 6.3.3 规则影响预览

**现状**: 添加规则后才知道是否被遮蔽。

**建议**:
- 输入规则时实时显示影响（"此规则将允许 X 个待处理请求"）
- 可视化规则优先级（deny > ask > allow）

#### 6.3.4 测试覆盖

**现状**: 未找到针对此目录的单元测试。

**建议**:
- 添加 `PermissionRuleList.test.tsx` 测试状态流转
- 添加 `permissionRuleParser.test.ts` 测试边界情况（转义、遗留别名）
- 添加集成测试验证完整增删改查流程

#### 6.3.5 性能优化

**现状**: 每次渲染都重新构建规则 Map。

**建议**:
- 使用 `useMemo` 缓存 `getRulesOptions` 结果
- 虚拟化长列表（超过100条规则时）

### 6.4 技术债务

| 位置 | 问题 | 建议 |
|------|------|------|
| `PermissionRuleList.tsx` | React Compiler 缓存代码冗长（`$[n]` 模式） | 考虑提取自定义 hook |
| `AddWorkspaceDirectory.tsx` | 输入验证与 UI 耦合 | 提取验证逻辑到独立模块 |
| `permissionRuleParser.ts` | 遗留工具名别名硬编码 | 改为配置驱动 |
| `shadowedRuleDetection.ts` | Bash 特殊逻辑硬编码 | 考虑插件化工具特定规则 |

---

## 7. 附录

### 7.1 快捷键参考

| 快捷键 | 上下文 | 功能 |
|--------|--------|------|
| `/` | 规则列表 | 进入搜索模式 |
| `Esc` | 搜索模式 | 退出搜索 |
| `↑/↓` | 规则列表 | 导航选项 |
| `Enter` | 规则列表 | 选择规则 |
| `r` | RecentDenialsTab | 标记重试 |
| `←/→` | Tabs | 切换标签页 |
| `Tab` | 目录输入 | 自动补全 |
| `Ctrl+C` (x2) | 任意 | 强制退出 |

### 7.2 文件路径速查

```
src/components/permissions/rules/
├── PermissionRuleList.tsx          # 主入口
├── AddPermissionRules.tsx          # 保存位置选择
├── PermissionRuleInput.tsx         # 规则输入
├── PermissionRuleDescription.tsx   # 规则描述
├── RecentDenialsTab.tsx            # 最近拒绝
├── WorkspaceTab.tsx                # 工作空间
├── AddWorkspaceDirectory.tsx       # 添加目录
└── RemoveWorkspaceDirectory.tsx    # 移除目录

src/utils/permissions/
├── PermissionRule.ts               # 类型定义
├── PermissionUpdate.ts             # 更新逻辑
├── permissions.ts                  # 核心权限检查
├── permissionRuleParser.ts         # 字符串解析
├── shadowedRuleDetection.ts        # 不可达检测
└── permissionsLoader.ts            # 磁盘读写

src/types/permissions.ts            # 纯类型定义
src/commands/permissions/permissions.tsx  # 命令入口
```
