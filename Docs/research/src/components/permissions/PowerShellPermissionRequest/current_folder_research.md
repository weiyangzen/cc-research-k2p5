# PowerShellPermissionRequest 研究文档

## 1. 场景与职责

### 1.1 组件定位

`PowerShellPermissionRequest` 是 Claude Code CLI 中负责 PowerShell 命令权限请求的 UI 组件。当用户或 AI 助手尝试执行 PowerShell 命令时，如果该命令未通过自动权限检查，则会渲染此组件向用户请求授权。

### 1.2 核心职责

- **权限请求展示**: 向用户展示待执行的 PowerShell 命令及其描述
- **用户交互处理**: 提供 Yes/No 选项及反馈输入，支持"不再询问"功能
- **规则建议生成**: 基于命令前缀生成可编辑的权限规则建议
- **安全警告展示**: 显示潜在破坏性命令的警告信息
- **权限解释展示**: 集成权限解释器，说明为何需要权限确认
- **调试信息展示**: 在 debug 模式下显示权限决策的详细信息

### 1.3 调用场景

该组件在以下场景被调用：
- 用户或 AI 执行 PowerShell 命令时，`powershellToolHasPermission()` 返回 `behavior: 'ask'` 或 `'passthrough'`
- 命令匹配了显式的 "ask" 规则
- 命令未匹配任何允许规则且不属于只读命令白名单
- 命令包含潜在安全风险（如脚本块、变量展开、UNC 路径等）

---

## 2. 功能点目的

### 2.1 主要功能模块

| 功能模块 | 目的 | 用户价值 |
|---------|------|---------|
| 命令展示 | 清晰显示待执行的 PowerShell 命令 | 用户了解将要执行什么操作 |
| 选项选择 | 提供 Yes/No/Yes with prefix 选项 | 灵活的授权方式 |
| 前缀编辑 | 允许用户编辑"不再询问"的规则前缀 | 精确控制自动授权范围 |
| 反馈收集 | 支持用户输入接受/拒绝的原因 | 改善 AI 行为 |
| 破坏警告 | 标识潜在危险命令（如 Remove-Item -Recurse -Force） | 提醒用户注意风险 |
| 权限解释 | 解释为何需要权限确认 | 增强透明度和信任 |

### 2.2 与 BashPermissionRequest 的差异

| 特性 | PowerShellPermissionRequest | BashPermissionRequest |
|-----|---------------------------|---------------------|
| 沙箱支持 | 不支持（Windows 原生沙箱不可用） | 支持（bwrap/sandbox-exec） |
| 分类器 | 无（无 ANT-ONLY 分类器功能） | 有（BASH_CLASSIFIER） |
| 命令解析 | PowerShell AST 解析器 | tree-sitter + bash 解析器 |
| 大小写敏感 | 不敏感（PowerShell 特性） | 敏感 |
| 别名系统 | 内置别名映射（COMMON_ALIASES） | 无 |

---

## 3. 具体技术实现

### 3.1 组件架构

```
PowerShellPermissionRequest.tsx
├── PowerShellPermissionRequest (主组件)
│   ├── 状态管理: useState, useRef, useCallback
│   ├── 权限解释: usePermissionExplainerUI
│   ├── 反馈处理: useShellPermissionFeedback
│   ├── 前缀提取: getCompoundCommandPrefixesStatic
│   └── 选项生成: powershellToolUseOptions
│
└── powershellToolUseOptions.tsx
    ├── 选项配置: yes/no/yes-prefix-edited/yes-apply-suggestions
    └── 条件渲染: shouldShowAlwaysAllowOptions
```

### 3.2 关键数据结构

#### 3.2.1 PermissionRequestProps
```typescript
type PermissionRequestProps<Input extends AnyObject = AnyObject> = {
  toolUseConfirm: ToolUseConfirm<Input>;    // 工具使用确认对象
  toolUseContext: ToolUseContext;           // 工具使用上下文
  onDone(): void;                          // 完成回调
  onReject(): void;                        // 拒绝回调
  verbose: boolean;                         // 详细模式
  workerBadge: WorkerBadgeProps | undefined; // 工作者标识
};
```

#### 3.2.2 ToolUseConfirm
```typescript
type ToolUseConfirm<Input extends AnyObject = AnyObject> = {
  assistantMessage: AssistantMessage;
  tool: Tool<Input>;
  description: string;
  input: z.infer<Input>;
  permissionResult: PermissionDecision;     // 权限决策结果
  onAllow(updatedInput, permissionUpdates, feedback?): void;
  onReject(feedback?): void;
  // ... 其他字段
};
```

#### 3.2.3 PowerShellToolUseOption
```typescript
type PowerShellToolUseOption = 
  | 'yes'                    // 仅允许本次
  | 'yes-apply-suggestions'  // 允许并应用建议规则
  | 'yes-prefix-edited'      // 允许并添加自定义前缀规则
  | 'no';                    // 拒绝
```

### 3.3 关键流程

#### 3.3.1 组件初始化流程

1. **输入解析**: 使用 `PowerShellTool.inputSchema.parse()` 解析命令和描述
2. **解释器初始化**: `usePermissionExplainerUI` 创建权限解释状态
3. **反馈状态初始化**: `useShellPermissionFeedback` 设置反馈模式状态
4. **前缀计算**: 
   - 同步初始化：`command.includes('\n') ? undefined : command`
   - 异步更新：`getCompoundCommandPrefixesStatic()` 提取静态前缀
5. **选项生成**: `powershellToolUseOptions()` 根据状态生成选项列表

#### 3.3.2 用户选择处理流程 (onSelect)

```
onSelect(value)
├── 'yes'
│   ├── 记录分析事件
│   ├── 调用 toolUseConfirm.onAllow()
│   └── 调用 onDone()
│
├── 'yes-apply-suggestions'
│   ├── 提取 permissionResult.suggestions
│   ├── 调用 onAllow(input, suggestions)
│   └── 调用 onDone()
│
├── 'yes-prefix-edited'
│   ├── 获取 editablePrefix
│   ├── 构建 PermissionUpdate 规则
│   ├── 调用 onAllow(input, prefixUpdates)
│   └── 调用 onDone()
│
└── 'no'
    ├── 记录拒绝分析事件
    ├── 调用 handleReject(feedback)
    └── 处理反馈（如有）
```

#### 3.3.3 前缀编辑流程

```typescript
// 1. 初始化可编辑前缀
const [editablePrefix, setEditablePrefix] = useState<string | undefined>(
  command.includes('\n') ? undefined : command
);

// 2. 异步提取复合命令前缀
useEffect(() => {
  getCompoundCommandPrefixesStatic(command, element => 
    isAllowlistedCommand(element, element.text)
  ).then(prefixes => {
    if (prefixes.length > 0) {
      setEditablePrefix(`${prefixes[0]}:*`);
    }
  });
}, [command]);

// 3. 用户编辑处理
const onEditablePrefixChange = useCallback((value: string) => {
  hasUserEditedPrefix.current = true;
  setEditablePrefix(value);
}, []);
```

### 3.4 核心依赖模块

#### 3.4.1 useShellPermissionFeedback
位置：`src/components/permissions/useShellPermissionFeedback.ts`

功能：管理 shell 权限对话框的反馈模式状态
- `yesInputMode` / `noInputMode`: 是否处于输入模式
- `acceptFeedback` / `rejectFeedback`: 反馈文本
- `handleInputModeToggle()`: Tab 键切换输入模式
- `handleReject()`: 处理拒绝操作，支持反馈
- `handleFocus()`: 处理选项焦点变化

#### 3.4.2 usePermissionExplainerUI
位置：`src/components/permissions/PermissionExplanation.tsx`

功能：管理权限解释器 UI 状态
- `visible`: 解释器是否可见
- `enabled`: 解释器功能是否启用
- `promise`: 解释内容获取 Promise
- 快捷键：`Ctrl+E` 切换解释器显示

#### 3.4.3 getCompoundCommandPrefixesStatic
位置：`src/utils/powershell/staticPrefix.ts`

功能：从 PowerShell 命令中提取静态前缀
- 解析命令 AST
- 提取每个子命令的前缀
- 过滤已自动允许的命令
- 使用最长公共前缀算法合并相似前缀

### 3.5 安全相关实现

#### 3.5.1 破坏性命令检测
```typescript
const destructiveWarning = getFeatureValue_CACHED_MAY_BE_STALE(
  'tengu_destructive_command_warning', 
  false
) ? getDestructiveCommandWarning(command) : null;
```

检测模式包括：
- `Remove-Item` + `-Recurse` + `-Force`
- `Clear-Content` + `*`
- `Format-Volume`, `Clear-Disk`
- `git reset --hard`, `git push --force`
- `DROP/TRUNCATE TABLE/DATABASE`
- `Stop-Computer`, `Restart-Computer`

#### 3.5.2 多行命令处理
```typescript
// 多行命令不显示"不再询问"选项
const [editablePrefix, setEditablePrefix] = useState<string | undefined>(
  command.includes('\n') ? undefined : command
);
```

原因：多行命令的字面量规则几乎不会重复匹配（设置库中 14 条多行规则，无重复匹配）。

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件

| 文件路径 | 职责 | 关键导出 |
|---------|------|---------|
| `src/components/permissions/PowerShellPermissionRequest/PowerShellPermissionRequest.tsx` | 主组件实现 | `PowerShellPermissionRequest` |
| `src/components/permissions/PowerShellPermissionRequest/powershellToolUseOptions.tsx` | 选项生成逻辑 | `powershellToolUseOptions`, `PowerShellToolUseOption` |
| `src/components/permissions/useShellPermissionFeedback.ts` | 反馈状态管理 | `useShellPermissionFeedback` |
| `src/components/permissions/PermissionExplanation.tsx` | 权限解释 UI | `usePermissionExplainerUI`, `PermissionExplainerContent` |
| `src/components/permissions/PermissionDialog.tsx` | 权限对话框容器 | `PermissionDialog` |
| `src/components/permissions/PermissionRuleExplanation.tsx` | 规则解释组件 | `PermissionRuleExplanation` |
| `src/components/permissions/PermissionDecisionDebugInfo.tsx` | 调试信息展示 | `PermissionDecisionDebugInfo` |

### 4.2 工具层依赖

| 文件路径 | 职责 | 关键导出 |
|---------|------|---------|
| `src/tools/PowerShellTool/PowerShellTool.tsx` | PowerShell 工具实现 | `PowerShellTool`, `PowerShellToolInput`, `Out` |
| `src/tools/PowerShellTool/powershellPermissions.ts` | 权限检查核心 | `powershellToolHasPermission`, `powershellToolCheckPermission` |
| `src/tools/PowerShellTool/readOnlyValidation.ts` | 只读命令验证 | `isReadOnlyCommand`, `isAllowlistedCommand`, `CMDLET_ALLOWLIST` |
| `src/tools/PowerShellTool/destructiveCommandWarning.ts` | 破坏性命令检测 | `getDestructiveCommandWarning` |
| `src/tools/PowerShellTool/UI.tsx` | 工具 UI 渲染 | `renderToolUseMessage`, `renderToolResultMessage` |
| `src/tools/PowerShellTool/toolName.ts` | 工具名称常量 | `POWERSHELL_TOOL_NAME` |

### 4.3 工具函数依赖

| 文件路径 | 职责 | 关键导出 |
|---------|------|---------|
| `src/utils/powershell/staticPrefix.ts` | 前缀提取 | `getCompoundCommandPrefixesStatic`, `getCommandPrefixStatic` |
| `src/utils/powershell/parser.ts` | PowerShell AST 解析 | `parsePowerShellCommand`, `getAllCommandNames`, `ParsedCommandElement` |
| `src/utils/permissions/shellRuleMatching.ts` | 规则匹配 | `parsePermissionRule`, `matchWildcardPattern` |
| `src/utils/permissions/PermissionUpdateSchema.ts` | 权限更新类型 | `PermissionUpdate` |

### 4.4 关键代码片段

#### 4.4.1 主组件渲染结构
```tsx
// PowerShellPermissionRequest.tsx:195-233
<PermissionDialog workerBadge={workerBadge} title="PowerShell command">
  <Box flexDirection="column" paddingX={2} paddingY={1}>
    <Text dimColor={explainerState.visible}>
      {PowerShellTool.renderToolUseMessage({command, description}, {theme, verbose: true})}
    </Text>
    {!explainerState.visible && <Text dimColor>{toolUseConfirm.description}</Text>}
    <PermissionExplainerContent visible={explainerState.visible} promise={explainerState.promise} />
  </Box>
  
  {showPermissionDebug ? (
    <PermissionDecisionDebugInfo permissionResult={toolUseConfirm.permissionResult} toolName="PowerShell" />
  ) : (
    <Box flexDirection="column">
      <PermissionRuleExplanation permissionResult={toolUseConfirm.permissionResult} toolType="command" />
      {destructiveWarning && <Text color="warning">{destructiveWarning}</Text>}
      <Text>Do you want to proceed?</Text>
      <Select options={options} inlineDescriptions onChange={onSelect} ... />
    </Box>
  )}
</PermissionDialog>
```

#### 4.4.2 前缀规则提交处理
```tsx
// PowerShellPermissionRequest.tsx:130-148
if (value === 'yes-prefix-edited') {
  const trimmedPrefix = (editablePrefix ?? '').trim();
  logUnaryPermissionEvent('tool_use_single', toolUseConfirm, 'accept');
  if (!trimmedPrefix) {
    toolUseConfirm.onAllow(toolUseConfirm.input, []);
  } else {
    const prefixUpdates: PermissionUpdate[] = [{
      type: 'addRules',
      rules: [{ toolName: PowerShellTool.name, ruleContent: trimmedPrefix }],
      behavior: 'allow',
      destination: 'localSettings'
    }];
    toolUseConfirm.onAllow(toolUseConfirm.input, prefixUpdates);
  }
  onDone();
  return;
}
```

#### 4.4.3 选项生成逻辑
```tsx
// powershellToolUseOptions.tsx:49-72
if (shouldShowAlwaysAllowOptions() && suggestions.length > 0) {
  const hasNonPowerShellSuggestions = suggestions.some(
    s => s.type === 'addDirectories' || 
         (s.type === 'addRules' && s.rules?.some(r => r.toolName !== POWERSHELL_TOOL_NAME))
  );
  
  if (editablePrefix !== undefined && onEditablePrefixChange && !hasNonPowerShellSuggestions) {
    options.push({
      type: 'input',
      label: 'Yes, and don't ask again for',
      value: 'yes-prefix-edited',
      placeholder: 'command prefix (e.g., Get-Process:*)',
      initialValue: editablePrefix,
      onChange: onEditablePrefixChange,
      allowEmptySubmitToCancel: true,
      showLabelWithValue: true,
      labelValueSeparator: ': ',
      resetCursorOnUpdate: true
    });
  }
}
```

---

## 5. 依赖与外部交互

### 5.1 上游调用方

```
PermissionRequest.tsx:permissionComponentForTool()
└── 当 tool === PowerShellTool 时返回 PowerShellPermissionRequest

调用链：
ToolRunner → Tool.checkPermissions() → PermissionRequest → PowerShellPermissionRequest
```

### 5.2 下游被调用方

| 被调用模块 | 调用目的 | 调用方式 |
|-----------|---------|---------|
| `PowerShellTool.inputSchema.parse()` | 解析输入参数 | 函数调用 |
| `usePermissionExplainerUI()` | 初始化解释器状态 | React Hook |
| `useShellPermissionFeedback()` | 初始化反馈状态 | React Hook |
| `getCompoundCommandPrefixesStatic()` | 提取命令前缀 | 异步函数 |
| `powershellToolUseOptions()` | 生成选项列表 | 函数调用 |
| `PowerShellTool.renderToolUseMessage()` | 渲染命令展示 | 函数调用 |
| `logEvent()` | 记录分析事件 | 函数调用 |
| `useKeybinding()` | 注册快捷键 | React Hook |

### 5.3 跨组件共享逻辑

| 共享逻辑 | 位置 | 共享方 |
|---------|------|-------|
| `useShellPermissionFeedback` | `src/components/permissions/useShellPermissionFeedback.ts` | BashPermissionRequest, PowerShellPermissionRequest |
| `shellPermissionHelpers.tsx` | `src/components/permissions/shellPermissionHelpers.tsx` | BashPermissionRequest, PowerShellPermissionRequest |
| `PermissionDialog` | `src/components/permissions/PermissionDialog.tsx` | 所有权限请求组件 |
| `PermissionExplanation` | `src/components/permissions/PermissionExplanation.tsx` | 所有权限请求组件 |
| `PermissionRuleExplanation` | `src/components/permissions/PermissionRuleExplanation.tsx` | 所有权限请求组件 |
| `PermissionDecisionDebugInfo` | `src/components/permissions/PermissionDecisionDebugInfo.tsx` | 所有权限请求组件 |

### 5.4 配置与特性开关

| 特性开关 | 来源 | 用途 |
|---------|------|------|
| `tengu_destructive_command_warning` | GrowthBook | 控制破坏性命令警告显示 |
| `allowManagedPermissionRulesOnly` | 权限配置 | 控制是否仅显示托管规则选项 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 安全风险

| 风险点 | 描述 | 当前缓解措施 |
|-------|------|-------------|
| 脚本路径欺骗 | `scripts\Get-Process` 会被解析为本地脚本而非 cmdlet | `nameType === 'application'` 检查拒绝自动允许 |
| 变量泄露 | `Write-Output $env:SECRET` 可能泄露环境变量 | `argLeaksValue()` 检查拒绝包含变量的参数 |
| 模块限定绕过 | `Microsoft.PowerShell.Management\Remove-Item` 可能绕过别名检查 | `stripModulePrefix` 统一处理模块前缀 |
| 多语句命令 | `Get-Process; Remove-Item /` 可能部分执行 | 子命令独立权限检查 |
| cd + 命令组合 | `Set-Location ~; Get-Content ./.ssh/id_rsa` 路径解析差异 | `hasCdSubCommand` 检测强制询问 |

#### 6.1.2 功能风险

| 风险点 | 描述 | 影响 |
|-------|------|------|
| 解析失败降级 | PowerShell 不可用时解析失败，降级为通用询问 | 用户体验下降，但安全性保持 |
| 前缀建议过宽 | `git` 单独作为前缀会允许所有 git 子命令 | `extractPrefixFromElement` 拒绝单字根命令 |
| 多行命令无建议 | 多行命令不提供"不再询问"选项 | 用户需要每次都确认 |

### 6.2 边界情况

#### 6.2.1 已处理的边界

1. **空命令**: 空字符串命令被 `powershellToolHasPermission` 直接允许
2. **解析失败**: 解析失败时进入降级流程，仍执行 deny/ask 规则检查
3. **用户编辑前缀**: 用户编辑后不再接受异步提取的前缀更新
4. **取消操作**: ESC 键触发 `handleReject()`，记录逃逸计数

#### 6.2.2 未处理的边界

1. **超长命令**: 超过 `MAX_COMMAND_LENGTH` 的命令解析失败
2. **特殊字符**: 包含 Unicode 破折号（en-dash/em-dash）的参数可能解析异常
3. **动态表达式**: 包含 `$(...)` 的子表达式被安全检测拒绝，但提示信息可能不够友好

### 6.3 改进建议

#### 6.3.1 高优先级

1. **增强前缀验证**
   - 当前：用户可输入任意前缀
   - 建议：添加前缀语法验证，确保 `cmdlet:*` 或 `cmdlet subcmd:*` 格式正确
   - 收益：减少无效规则创建

2. **改进多行命令处理**
   - 当前：多行命令不提供"不再询问"选项
   - 建议：为每行独立生成前缀建议
   - 收益：提升复杂命令的用户体验

3. **添加命令预览**
   - 当前：仅显示原始命令
   - 建议：添加命令展开预览（别名解析后）
   - 收益：帮助用户理解实际执行内容

#### 6.3.2 中优先级

4. **统一沙箱提示**
   - 当前：PowerShell 不支持沙箱，但 UI 未明确说明
   - 建议：添加"沙箱不可用"提示
   - 收益：减少用户困惑

5. **优化反馈输入**
   - 当前：反馈输入框在选项内嵌
   - 建议：考虑独立反馈弹窗，支持多行输入
   - 收益：提升反馈质量

6. **命令分组展示**
   - 当前：复合命令显示为一个整体
   - 建议：分组展示每个子命令及其权限状态
   - 收益：提升透明度

#### 6.3.3 低优先级

7. **历史命令建议**
   - 建议：基于用户历史授权模式智能建议规则
   - 收益：减少重复授权操作

8. **规则冲突检测**
   - 建议：创建规则前检测与现有规则的冲突
   - 收益：避免规则冗余

### 6.4 测试建议

| 测试场景 | 测试内容 | 预期结果 |
|---------|---------|---------|
| 基本权限请求 | 执行未授权的 `Get-Process` | 显示权限对话框 |
| 前缀编辑 | 修改"不再询问"前缀 | 创建自定义规则 |
| 破坏性命令 | 执行 `Remove-Item -Recurse -Force` | 显示警告信息 |
| 多行命令 | 执行 `Get-Process; Get-Service` | 不提供前缀建议选项 |
| 脚本路径 | 执行 `scripts\test.ps1` | 不自动允许，显示询问 |
| 变量参数 | 执行 `Write-Output $env:PATH` | 不自动允许 |
| 取消操作 | 按 ESC 键 | 记录逃逸，关闭对话框 |

---

## 7. 附录

### 7.1 相关文档链接

- [PowerShell 工具实现](../../../../../src/tools/PowerShellTool/)
- [权限系统概述](../../../../../src/utils/permissions/)
- [PowerShell 解析器](../../../../../src/utils/powershell/)

### 7.2 变更历史

| 日期 | 变更内容 | 相关 PR |
|-----|---------|--------|
| 2024-XX | 初始实现 | - |
| 2024-XX | 添加前缀编辑功能 | - |
| 2024-XX | 添加破坏性命令警告 | - |
| 2024-XX | 修复 cd+命令组合安全问题 | - |
| 2024-XX | 添加权限解释器集成 | - |

---

*文档生成时间: 2026-03-31*
*研究范围: src/components/permissions/PowerShellPermissionRequest/*
