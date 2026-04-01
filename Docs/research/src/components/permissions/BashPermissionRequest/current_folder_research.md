# BashPermissionRequest 研究文档

## 目录
- [场景与职责](#场景与职责)
- [功能点目的](#功能点目的)
- [具体技术实现](#具体技术实现)
- [关键代码路径与文件引用](#关键代码路径与文件引用)
- [依赖与外部交互](#依赖与外部交互)
- [风险、边界与改进建议](#风险边界与改进建议)

---

## 场景与职责

### 1.1 组件定位

`BashPermissionRequest` 是 Claude Code CLI 中负责 **Bash 命令权限请求 UI** 的核心组件。当 AI 助手尝试执行 Bash 命令且该命令需要用户确认时，此组件负责渲染交互式权限对话框。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| **权限请求展示** | 向用户展示待执行的 Bash 命令及其描述 |
| **用户交互处理** | 处理用户的允许/拒绝/编辑规则等操作 |
| **规则建议生成** | 根据命令特征生成"下次不再询问"的规则建议 |
| **分类器集成** | 支持基于 AI 分类器的自动审批流程 |
| **Sed 编辑特殊处理** | 检测 sed 就地编辑命令并展示文件 diff |

### 1.3 调用时机

```
AI 生成 Bash 命令
    ↓
bashToolHasPermission() 检查权限
    ↓
决策为 'ask' 或 'passthrough'
    ↓
PermissionRequest 组件路由
    ↓
BashPermissionRequest 渲染
```

---

## 功能点目的

### 2.1 主要功能模块

#### 2.1.1 命令展示与确认
- **目的**: 清晰展示 AI 想要执行的 Bash 命令
- **关键特性**:
  - 完整命令文本显示
  - 命令描述展示
  - 沙箱状态指示（sandboxed/unsandboxed）
  - 破坏性命令警告

#### 2.1.2 智能规则建议
- **目的**: 允许用户一键设置"下次不再询问"规则
- **建议类型**:
  - **前缀规则**: `npm run:*` - 允许所有 npm run 子命令
  - **精确规则**: 仅允许完全相同的命令
  - **分类器规则**: 基于自然语言描述的规则（ANT-ONLY）

#### 2.1.3 分类器自动审批（BASH_CLASSIFIER）
- **目的**: 减少用户打断，自动批准低风险的熟悉命令
- **流程**:
  1. 后台异步运行分类器检查
  2. 若高置信度匹配，自动批准并显示勾选标记
  3. 用户可手动覆盖自动批准

#### 2.1.4 Sed 编辑特殊 UI
- **目的**: 将 sed 就地编辑命令展示为文件编辑 diff
- **触发条件**: 命令匹配 `sed -i 's/pattern/replacement/' file` 模式
- **实现**: 委托给 `SedEditPermissionRequest` 组件

#### 2.1.5 反馈收集
- **目的**: 收集用户对命令的额外指示
- **功能**:
  - Tab 键展开输入模式
  - 接受时附加指示（"告诉 Claude 接下来做什么"）
  - 拒绝时提供反馈（"告诉 Claude 应该怎么做不同"）

---

## 具体技术实现

### 3.1 组件架构

```
BashPermissionRequest (入口)
    ├── parseSedEditCommand() 检测
    ├── 若是 sed 编辑 → SedEditPermissionRequest
    └── 否则 → BashPermissionRequestInner
            ├── ClassifierCheckingSubtitle ( shimmer 动画 )
            ├── PermissionDialog ( 容器 )
            │   ├── 命令展示
            │   ├── PermissionExplainerContent ( AI 解释 )
            │   ├── PermissionRuleExplanation ( 规则原因 )
            │   ├── 破坏性警告
            │   └── Select ( 选项列表 )
            └── 选项处理逻辑
```

### 3.2 关键数据结构

#### 3.2.1 PermissionRequestProps
```typescript
// src/components/permissions/PermissionRequest.tsx:83-102
export type PermissionRequestProps<Input extends AnyObject = AnyObject> = {
  toolUseConfirm: ToolUseConfirm<Input>;
  toolUseContext: ToolUseContext;
  onDone(): void;
  onReject(): void;
  verbose: boolean;
  workerBadge: WorkerBadgeProps | undefined;
  setStickyFooter?: (jsx: React.ReactNode | null) => void;
};
```

#### 3.2.2 ToolUseConfirm
```typescript
// src/components/permissions/PermissionRequest.tsx:103-127
export type ToolUseConfirm<Input extends AnyObject = AnyObject> = {
  assistantMessage: AssistantMessage;
  tool: Tool<Input>;
  description: string;
  input: z.infer<Input>;
  toolUseContext: ToolUseContext;
  toolUseID: string;
  permissionResult: PermissionDecision;
  permissionPromptStartTimeMs: number;
  classifierCheckInProgress?: boolean;
  classifierAutoApproved?: boolean;
  classifierMatchedRule?: string;
  onUserInteraction(): void;
  onAbort(): void;
  onDismissCheckmark?(): void;
  onAllow(updatedInput, permissionUpdates, feedback?, contentBlocks?): void;
  onReject(feedback?, contentBlocks?): void;
  recheckPermission(): Promise<void>;
};
```

#### 3.2.3 BashToolUseOption
```typescript
// src/components/permissions/BashPermissionRequest/bashToolUseOptions.tsx:9
export type BashToolUseOption = 
  | 'yes' 
  | 'yes-apply-suggestions' 
  | 'yes-prefix-edited' 
  | 'yes-classifier-reviewed' 
  | 'no';
```

### 3.3 核心流程

#### 3.3.1 组件初始化流程
```typescript
// BashPermissionRequest.tsx:71-133
export function BashPermissionRequest(props) {
  // 1. 解析命令和描述
  const { command, description } = BashTool.inputSchema.parse(
    toolUseConfirm.input
  );
  
  // 2. 检测是否为 sed 编辑命令
  const sedInfo = parseSedEditCommand(command);
  if (sedInfo) {
    return <SedEditPermissionRequest ... />;
  }
  
  // 3. 渲染主权限请求 UI
  return <BashPermissionRequestInner ... />;
}
```

#### 3.3.2 选项生成流程
```typescript
// bashToolUseOptions.tsx:31-145
export function bashToolUseOptions({
  suggestions,
  decisionReason,
  editablePrefix,
  classifierDescription,
  ...
}): OptionWithDescription<BashToolUseOption>[] {
  const options = [];
  
  // 1. 基础 Yes 选项
  options.push({ label: 'Yes', value: 'yes' });
  
  // 2. 可编辑前缀选项（如果适用）
  if (editablePrefix !== undefined && !hasNonBashSuggestions) {
    options.push({
      type: 'input',
      label: 'Yes, and don't ask again for',
      value: 'yes-prefix-edited',
      initialValue: editablePrefix,  // 如 "npm run:*"
      ...
    });
  }
  // 3. 或标准建议选项
  else if (suggestions.length > 0) {
    options.push({
      label: generateShellSuggestionsLabel(suggestions, ...),
      value: 'yes-apply-suggestions'
    });
  }
  
  // 4. 分类器审核选项（ANT-ONLY）
  if (isClassifierPermissionsEnabled() && ...) {
    options.push({
      type: 'input',
      label: 'Yes, and don't ask again for',
      value: 'yes-classifier-reviewed',
      initialValue: classifierDescription,
      ...
    });
  }
  
  // 5. No 选项
  options.push({ label: 'No', value: 'no' });
  
  return options;
}
```

#### 3.3.3 用户选择处理流程
```typescript
// BashPermissionRequest.tsx:320-426
function onSelect(value: string) {
  switch (value) {
    case 'yes-prefix-edited':
      // 用户编辑了前缀规则
      const prefixUpdates = [{
        type: 'addRules',
        rules: [{ toolName: BashTool.name, ruleContent: trimmedPrefix }],
        behavior: 'allow',
        destination: 'localSettings'
      }];
      toolUseConfirm.onAllow(toolUseConfirm.input, prefixUpdates);
      break;
      
    case 'yes-classifier-reviewed':
      // 用户确认了分类器描述
      const permissionUpdates = [{
        type: 'addRules',
        rules: [{ 
          toolName: BashTool.name, 
          ruleContent: createPromptRuleContent(trimmedDescription) 
        }],
        behavior: 'allow',
        destination: 'session'
      }];
      toolUseConfirm.onAllow(toolUseConfirm.input, permissionUpdates);
      break;
      
    case 'yes-apply-suggestions':
      // 应用后端建议的规则
      toolUseConfirm.onAllow(toolUseConfirm.input, permissionUpdates_0);
      break;
      
    case 'yes':
      // 普通允许
      toolUseConfirm.onAllow(toolUseConfirm.input, [], trimmedFeedback_0);
      break;
      
    case 'no':
      // 拒绝
      handleReject(trimmedFeedback);
      break;
  }
}
```

### 3.4 前缀提取算法

#### 3.4.1 简单命令前缀提取
```typescript
// src/tools/BashTool/bashPermissions.ts:161-188
export function getSimpleCommandPrefix(command: string): string | null {
  const tokens = command.trim().split(/\s+/).filter(Boolean);
  
  // 跳过安全的环境变量赋值
  let i = 0;
  while (i < tokens.length && ENV_VAR_ASSIGN_RE.test(tokens[i])) {
    const varName = tokens[i].split('=')[0];
    if (!SAFE_ENV_VARS.has(varName)) return null;
    i++;
  }
  
  const remaining = tokens.slice(i);
  if (remaining.length < 2) return null;
  
  const subcmd = remaining[1];
  // 子命令必须是小写字母数字（排除 flags、路径、数字）
  if (!/^[a-z][a-z0-9]*(-[a-z0-9]+)*$/.test(subcmd)) return null;
  
  return remaining.slice(0, 2).join(' ');  // 如 "git commit"
}
```

#### 3.4.2 首词前缀提取（UI 降级）
```typescript
// src/tools/BashTool/bashPermissions.ts:243-264
export function getFirstWordPrefix(command: string): string | null {
  // 类似 getSimpleCommandPrefix，但只取第一个词
  // 用于外部构建（无 tree-sitter）时的 UI 降级
  const cmd = tokens[i];
  if (!/^[a-z][a-z0-9]*(-[a-z0-9]+)*$/.test(cmd)) return null;
  if (BARE_SHELL_PREFIXES.has(cmd)) return null;  // 排除 sh、bash、sudo 等
  return cmd;
}
```

### 3.5 复合命令处理

```typescript
// BashPermissionRequest.tsx:209-254
const isCompound = toolUseConfirm.permissionResult.decisionReason?.type === 'subcommandResults';

const [editablePrefix, setEditablePrefix] = useState<string | undefined>(() => {
  if (isCompound) {
    // 后端已为复合命令计算了每个子命令的建议
    const backendBashRules = extractRules(suggestions)
      .filter(r => r.toolName === BashTool.name && r.ruleContent);
    
    // 单条规则 → 种子化可编辑输入
    // 多条规则 → undefined → yes-apply-suggestions 原子性保存所有规则
    return backendBashRules.length === 1 
      ? backendBashRules[0].ruleContent 
      : undefined;
  }
  // 简单命令：使用同步前缀启发式
  const two = getSimpleCommandPrefix(command);
  if (two) return `${two}:*`;
  const one = getFirstWordPrefix(command);
  if (one) return `${one}:*`;
  return command;
});
```

---

## 关键代码路径与文件引用

### 4.1 核心文件

| 文件路径 | 职责 | 关键导出 |
|---------|------|---------|
| `src/components/permissions/BashPermissionRequest/BashPermissionRequest.tsx` | 主组件实现 | `BashPermissionRequest`, `ClassifierCheckingSubtitle` |
| `src/components/permissions/BashPermissionRequest/bashToolUseOptions.tsx` | 选项生成逻辑 | `bashToolUseOptions`, `BashToolUseOption` |
| `src/components/permissions/PermissionRequest.tsx` | 权限请求路由 | `PermissionRequest`, `PermissionRequestProps`, `ToolUseConfirm` |
| `src/components/permissions/PermissionDialog.tsx` | 对话框容器 | `PermissionDialog` |
| `src/components/permissions/PermissionExplanation.tsx` | AI 解释功能 | `usePermissionExplainerUI`, `PermissionExplainerContent` |

### 4.2 依赖文件

| 文件路径 | 职责 | 关键导出 |
|---------|------|---------|
| `src/tools/BashTool/bashPermissions.ts` | 权限检查核心 | `bashToolHasPermission`, `getSimpleCommandPrefix`, `getFirstWordPrefix` |
| `src/tools/BashTool/sedEditParser.ts` | Sed 命令解析 | `parseSedEditCommand`, `SedEditInfo` |
| `src/components/permissions/SedEditPermissionRequest/SedEditPermissionRequest.tsx` | Sed 编辑 UI | `SedEditPermissionRequest` |
| `src/components/permissions/shellPermissionHelpers.tsx` | 通用 shell 辅助 | `generateShellSuggestionsLabel` |
| `src/components/permissions/useShellPermissionFeedback.ts` | 反馈状态管理 | `useShellPermissionFeedback` |
| `src/components/permissions/hooks.ts` | 通用 hooks | `usePermissionRequestLogging` |
| `src/utils/permissions/bashClassifier.ts` | 分类器接口 | `isClassifierPermissionsEnabled`, `classifyBashCommand` |
| `src/utils/permissions/shellRuleMatching.ts` | 规则匹配 | `parsePermissionRule`, `matchWildcardPattern` |

### 4.3 调用链

```
PermissionRequest.tsx:146
    └── permissionComponentForTool(tool)
            └── case BashTool: return BashPermissionRequest
                    └── BashPermissionRequest.tsx:71
                            ├── parseSedEditCommand (sed 检测)
                            └── BashPermissionRequestInner
                                    ├── useShellPermissionFeedback (反馈状态)
                                    ├── usePermissionExplainerUI (AI 解释)
                                    ├── bashToolUseOptions (选项生成)
                                    └── PermissionDialog (渲染)
```

---

## 依赖与外部交互

### 5.1 状态依赖

```typescript
// AppState 中的权限上下文
const toolPermissionContext = useAppState(s => s.toolPermissionContext);
```

### 5.2 外部服务

| 服务 | 用途 | 调用位置 |
|-----|------|---------|
| `classifyBashCommand` | AI 分类器检查命令 | `bashPermissions.ts:1605-1658` |
| `generatePermissionExplanation` | 生成命令解释 | `PermissionExplanation.tsx:77-84` |
| `logEvent` | 分析日志 | 多处 |

### 5.3 特性开关（GrowthBook）

| 特性 | 用途 | 文件 |
|-----|------|------|
| `BASH_CLASSIFIER` | 启用分类器自动审批 | `BashPermissionRequest.tsx` |
| `TREE_SITTER_BASH` | 启用 tree-sitter 解析 | `bashPermissions.ts` |
| `TREE_SITTER_BASH_SHADOW` | tree-sitter 影子模式 | `bashPermissions.ts` |
| `tengu_destructive_command_warning` | 破坏性命令警告 | `BashPermissionRequest.tsx` |

### 5.4 子组件依赖

```
BashPermissionRequest
    ├── PermissionDialog (容器)
    ├── PermissionExplainerContent (AI 解释)
    ├── PermissionRuleExplanation (规则原因)
    ├── PermissionDecisionDebugInfo (调试信息)
    ├── Select (选项选择器)
    ├── ShimmerChar + useShimmerAnimation (加载动画)
    └── SedEditPermissionRequest (sed 专用)
```

---

## 风险、边界与改进建议

### 6.1 安全风险

#### 6.1.1 前缀规则过于宽泛
- **风险**: `Bash(sh:*)` 或 `Bash(bash:*)` 会允许任意代码执行
- **缓解**: `BARE_SHELL_PREFIXES` 集合阻止这些前缀的建议
- **代码**: `bashPermissions.ts:196-226`

#### 6.1.2 环境变量绕过
- **风险**: `FOO=bar denied_command` 可能绕过拒绝规则
- **缓解**: `stripAllLeadingEnvVars` 用于 deny/ask 规则匹配
- **代码**: `bashPermissions.ts:733-776`

#### 6.1.3 复合命令前缀匹配
- **风险**: `Bash(cd:*)` 错误匹配 `cd /path && rm -rf /`
- **缓解**: `isCompoundCommand` 检查阻止前缀规则匹配复合命令
- **代码**: `bashPermissions.ts:861-867`

### 6.2 性能边界

#### 6.2.1 shimmer 动画重渲染
- **问题**: 20fps 的 shimmer 时钟导致整个对话框重渲染
- **修复**: `ClassifierCheckingSubtitle` 组件提取隔离时钟
- **代码**: `BashPermissionRequest.tsx:42-70`

#### 6.2.2 子命令数量限制
- **限制**: `MAX_SUBCOMMANDS_FOR_SECURITY_CHECK = 50`
- **原因**: 防止 splitCommand + 验证器导致的事件循环饥饿
- **代码**: `bashPermissions.ts:103`

#### 6.2.3 复合命令建议限制
- **限制**: `MAX_SUGGESTED_RULES_FOR_COMPOUND = 5`
- **原因**: 防止过多规则建议导致 UI 混乱
- **代码**: `bashPermissions.ts:110`

### 6.3 已知边界情况

#### 6.3.1 外部构建限制
- **限制**: 无 tree-sitter，前缀提取降级为 `getFirstWordPrefix`
- **影响**: 复杂命令的前缀建议可能不够精确

#### 6.3.2 分类器仅 ANT-ONLY
- **限制**: `isClassifierPermissionsEnabled()` 在外部构建返回 false
- **影响**: 外部用户无法使用基于描述的自动审批

#### 6.3.3 Sed 编辑解析限制
- **限制**: 仅支持简单 `s/pattern/replacement/` 语法
- **不支持**: 多文件、复杂表达式、非 `/` 分隔符
- **代码**: `sedEditParser.ts`

### 6.4 改进建议

#### 6.4.1 代码组织
1. **提取业务逻辑**: `bashToolUseOptions` 中的选项生成逻辑较复杂，可考虑提取为纯函数模块
2. **统一前缀提取**: `getSimpleCommandPrefix` 和 `getFirstWordPrefix` 有重复代码，可抽象共用逻辑

#### 6.4.2 用户体验
1. **分类器反馈**: 当前分类器自动批准后仅显示勾选标记，可考虑添加"为什么批准"的展开说明
2. **规则预览**: 在"Yes, and don't ask again"选项旁展示将创建的具体规则

#### 6.4.3 性能优化
1. **useMemo 优化**: `BashPermissionRequestInner` 中的多个 `useMemo` 依赖数组较大，可细粒度拆分
2. **虚拟列表**: 若建议规则数量可能很大，Select 组件可考虑虚拟化

#### 6.4.4 可测试性
1. **提取纯函数**: 将选项生成逻辑提取为纯函数便于单元测试
2. **模拟分类器**: 添加分类器结果的模拟注入点便于测试不同置信度场景

### 6.5 维护注意事项

1. **Bun DCE 限制**: `bashPermissions.ts` 中多处提到 Bun 的 `feature()` DCE 复杂度限制，修改时需注意不要破坏特性开关
2. **安全同步**: 修改 `stripSafeWrappers` 时需同步更新 `stripWrappersFromArgv` 和 `checkSemantics`
3. **ANT-ONLY 代码**: 分类器相关代码标记为 ANT-ONLY，外部构建不应启用

---

## 附录：关键常量

```typescript
// bashPermissions.ts
const MAX_SUBCOMMANDS_FOR_SECURITY_CHECK = 50;
const MAX_SUGGESTED_RULES_FOR_COMPOUND = 5;
const ENV_VAR_ASSIGN_RE = /^[A-Za-z_]\w*=/;

// bashToolUseOptions.tsx
const CHECKING_TEXT = 'Attempting to auto-approve…';
```

## 附录：类型定义速查

```typescript
// PermissionUpdate 类型
type PermissionUpdate =
  | { type: 'addRules'; rules: PermissionRuleValue[]; behavior: string; destination: string }
  | { type: 'replaceRules'; ... }
  | { type: 'removeRules'; ... }
  | { type: 'setMode'; mode: string; destination: string }
  | { type: 'addDirectories'; directories: string[]; destination: string }
  | { type: 'removeDirectories'; ... };

// ShellPermissionRule 类型
type ShellPermissionRule =
  | { type: 'exact'; command: string }
  | { type: 'prefix'; prefix: string }
  | { type: 'wildcard'; pattern: string };
```
