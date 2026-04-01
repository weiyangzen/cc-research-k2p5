# SkillPermissionRequest 组件研究文档

## 1. 场景与职责

### 1.1 功能定位

`SkillPermissionRequest` 是 Claude Code 权限系统中的一个专用权限请求组件，负责处理 **Skill 工具**（即 slash command skills，如 `/commit`, `/review-pr`, `/pdf` 等）的执行权限确认。

### 1.2 使用场景

当 Claude 需要执行一个 Skill 工具时，系统会检查权限规则：
- 如果没有匹配的允许/拒绝规则 → 显示 `SkillPermissionRequest` 弹窗
- 用户需要确认是否允许执行该 Skill
- 支持"始终允许"选项，可将规则持久化到本地设置

### 1.3 在权限架构中的位置

```
PermissionRequest.tsx (权限请求路由器)
├── SkillPermissionRequest.tsx ← 本组件
├── BashPermissionRequest.tsx
├── FileEditPermissionRequest.tsx
├── FallbackPermissionRequest.tsx
└── ... 其他专用权限组件
```

`SkillPermissionRequest` 在 `PermissionRequest.tsx` 中通过 `permissionComponentForTool` 函数映射到 `SkillTool`（第 67-68 行）。

---

## 2. 功能点目的

### 2.1 核心功能

| 功能 | 说明 |
|------|------|
| **技能名称解析** | 从工具输入中解析 skill 名称（如 `"commit"`, `"review-pr"`） |
| **权限选项渲染** | 提供 "Yes"/"Yes, and don't ask again"/"No" 选项 |
| **前缀规则支持** | 支持 `skill:*` 格式的通配符规则（如 `review:*` 匹配所有 review 开头的技能） |
| **规则持久化** | 用户选择"不再询问"时，自动添加权限规则到 `localSettings` |
| **分析日志** | 记录用户接受/拒绝 skill 执行的分析事件 |

### 2.2 与其他权限组件的差异

| 特性 | SkillPermissionRequest | FallbackPermissionRequest |
|------|------------------------|---------------------------|
| 规则内容格式 | 纯技能名称（如 `"commit"`） | 工具名称 |
| 前缀通配符 | 支持 `skill:*` 格式 | 不支持 |
| 描述展示 | 展示 skill 描述 | 展示通用工具描述 |
| 专用解析 | 使用 `SkillTool.inputSchema` | 通用处理 |

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 选项值类型
```typescript
// SkillPermissionRequest.tsx 第 17 行
type SkillOptionValue = 'yes' | 'yes-exact' | 'yes-prefix' | 'no';
```

- `yes`: 仅允许本次执行
- `yes-exact`: 允许并添加精确匹配规则（如 `"commit"`）
- `yes-prefix`: 允许并添加前缀通配规则（如 `"review:*"`）
- `no`: 拒绝执行

#### 3.1.2 权限更新结构
```typescript
// PermissionUpdateSchema.ts
{
  type: 'addRules',
  rules: [{
    toolName: 'Skill',  // SKILL_TOOL_NAME
    ruleContent: string  // skill 名称或 "prefix:*"
  }],
  behavior: 'allow',
  destination: 'localSettings'
}
```

### 3.2 关键流程

#### 3.2.1 输入解析流程
```typescript
// SkillPermissionRequest.tsx 第 361-368 行
function parseInput(input) {
  const result = SkillTool.inputSchema.safeParse(input);
  if (!result.success) {
    logError(new Error(`Failed to parse skill tool input: ${result.error.message}`));
    return "";
  }
  return result.data.skill;  // 提取 skill 名称
}
```

#### 3.2.2 选项构建流程

1. **基础选项**（始终显示）：
   - `"Yes"` → `value: "yes"`

2. **"始终允许"选项**（条件显示，当 `showAlwaysAllowOptions` 为 true）：
   - `"Yes, and don't ask again for {skill} in {cwd}"` → `value: "yes-exact"`
   - 如果 skill 名称包含空格（如 `"review-pr 123"`）：
     - 提取前缀（`"review-pr"`）
     - 添加 `"Yes, and don't ask again for {prefix}:* commands in {cwd}"` → `value: "yes-prefix"`

3. **拒绝选项**（始终显示）：
   - `"No"` → `value: "no"`

#### 3.2.3 选择处理流程

```typescript
// 伪代码表示 handleSelect 逻辑
switch (value) {
  case "yes":
    logUnaryEvent({ event: "accept", ... });
    toolUseConfirm.onAllow(toolUseConfirm.input, [], feedback);
    onDone();
    break;
    
  case "yes-exact":
    logUnaryEvent({ event: "accept", ... });
    toolUseConfirm.onAllow(toolUseConfirm.input, [{
      type: "addRules",
      rules: [{ toolName: SKILL_TOOL_NAME, ruleContent: skill }],
      behavior: "allow",
      destination: "localSettings"
    }]);
    onDone();
    break;
    
  case "yes-prefix":
    logUnaryEvent({ event: "accept", ... });
    const prefix = skill.substring(0, skill.indexOf(" "));
    toolUseConfirm.onAllow(toolUseConfirm.input, [{
      type: "addRules",
      rules: [{ toolName: SKILL_TOOL_NAME, ruleContent: `${prefix}:*` }],
      behavior: "allow",
      destination: "localSettings"
    }]);
    onDone();
    break;
    
  case "no":
    logUnaryEvent({ event: "reject", ... });
    toolUseConfirm.onReject(feedback);
    onReject();
    onDone();
    break;
}
```

### 3.3 协议与接口

#### 3.3.1 Props 接口
继承自 `PermissionRequestProps`（PermissionRequest.tsx 第 83-102 行）：

```typescript
type PermissionRequestProps<Input extends AnyObject = AnyObject> = {
  toolUseConfirm: ToolUseConfirm<Input>;    // 工具使用确认对象
  toolUseContext: ToolUseContext;           // 工具使用上下文
  onDone(): void;                          // 完成回调
  onReject(): void;                        // 拒绝回调
  verbose: boolean;                         // 详细模式
  workerBadge: WorkerBadgeProps | undefined; // Worker 标识
  setStickyFooter?: (jsx: React.ReactNode | null) => void; // 粘性页脚设置
};
```

#### 3.3.2 ToolUseConfirm 关键字段
```typescript
type ToolUseConfirm<Input> = {
  assistantMessage: AssistantMessage;
  tool: Tool<Input>;
  input: Input;                              // 工具输入（含 skill 名称）
  permissionResult: PermissionDecision;      // 权限检查结果
  onAllow(updatedInput, permissionUpdates, feedback): void;
  onReject(feedback?): void;
  // ... 其他字段
};
```

### 3.4 渲染输出

组件渲染结构：
```jsx
<PermissionDialog title={`Use skill "${skill}"?`} workerBadge={workerBadge}>
  {/* 说明文本 */}
  <Text>Claude may use instructions, code, or files from this Skill.</Text>
  
  {/* Skill 描述（如果有） */}
  {commandObj?.description && (
    <Box paddingX={2} paddingY={1}>
      <Text dimColor>{commandObj.description}</Text>
    </Box>
  )}
  
  {/* 权限规则解释 */}
  <PermissionRuleExplanation permissionResult={...} toolType="tool" />
  
  {/* 选项选择器 */}
  <PermissionPrompt 
    options={options}
    onSelect={handleSelect}
    onCancel={handleCancel}
    toolAnalyticsContext={toolAnalyticsContext}
  />
</PermissionDialog>
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件

| 文件路径 | 职责 |
|----------|------|
| `src/components/permissions/SkillPermissionRequest/SkillPermissionRequest.tsx` | 主组件实现 |
| `src/components/permissions/PermissionRequest.tsx` | 权限请求路由器，映射 SkillTool → SkillPermissionRequest |
| `src/components/permissions/PermissionDialog.tsx` | 权限对话框容器 |
| `src/components/permissions/PermissionPrompt.tsx` | 通用权限选项选择器 |
| `src/components/permissions/PermissionRuleExplanation.tsx` | 权限规则解释展示 |
| `src/components/permissions/hooks.ts` | `usePermissionRequestLogging` Hook |

### 4.2 Skill 工具相关

| 文件路径 | 职责 |
|----------|------|
| `src/tools/SkillTool/SkillTool.ts` | Skill 工具实现，含 `checkPermissions` 方法 |
| `src/tools/SkillTool/constants.ts` | `SKILL_TOOL_NAME = 'Skill'` |
| `src/tools/SkillTool/prompt.ts` | Skill 工具提示词生成 |
| `src/tools/SkillTool/UI.tsx` | Skill 工具消息渲染 |

### 4.3 权限系统相关

| 文件路径 | 职责 |
|----------|------|
| `src/utils/permissions/permissions.ts` | 权限检查核心逻辑 |
| `src/utils/permissions/permissionsLoader.ts` | 权限规则加载，`shouldShowAlwaysAllowOptions()` |
| `src/utils/permissions/PermissionResult.ts` | 权限决策类型定义 |
| `src/utils/permissions/PermissionUpdateSchema.ts` | 权限更新结构定义 |
| `src/types/permissions.ts` | 权限相关类型定义 |

### 4.4 分析日志相关

| 文件路径 | 职责 |
|----------|------|
| `src/utils/unaryLogging.ts` | `logUnaryEvent` 函数 |
| `src/services/analytics/metadata.ts` | `sanitizeToolNameForAnalytics` 函数 |

### 4.5 关键代码行号

```
SkillPermissionRequest.tsx
├── 第 17 行: SkillOptionValue 类型定义
├── 第 18-360 行: 主组件函数
├── 第 36 行: commandObj 提取（从 permissionResult.metadata）
├── 第 65-140 行: alwaysAllowOptions 构建逻辑
├── 第 103-134 行: 前缀通配符选项逻辑
├── 第 186-278 行: handleSelect 回调实现
├── 第 279-302 行: handleCancel 回调实现
└── 第 361-368 行: parseInput 辅助函数
```

---

## 5. 依赖与外部交互

### 5.1 直接依赖

```typescript
// React 相关
import React, { useCallback, useMemo } from 'react';

// 工具函数
import { logError } from 'src/utils/log.js';
import { getOriginalCwd } from '../../../bootstrap/state.js';
import { sanitizeToolNameForAnalytics } from '../../../services/analytics/metadata.js';
import { shouldShowAlwaysAllowOptions } from '../../../utils/permissions/permissionsLoader.js';
import { logUnaryEvent } from '../../../utils/unaryLogging.js';

// UI 组件
import { Box, Text } from '../../../ink.js';
import { PermissionDialog } from '../PermissionDialog.js';
import { PermissionPrompt } from '../PermissionPrompt.js';
import { PermissionRuleExplanation } from '../PermissionRuleExplanation.js';
import { usePermissionRequestLogging } from '../hooks.js';

// Skill 工具
import { SKILL_TOOL_NAME } from '../../../tools/SkillTool/constants.js';
import { SkillTool } from '../../../tools/SkillTool/SkillTool.js';
import { env } from '../../../utils/env.js';
```

### 5.2 依赖注入（通过 Props）

| 依赖 | 来源 | 用途 |
|------|------|------|
| `toolUseConfirm` | PermissionRequest.tsx | 工具确认状态与回调 |
| `onDone` / `onReject` | 父组件 | 完成/拒绝通知 |
| `workerBadge` | 父组件 | Worker 标识展示 |

### 5.3 外部交互

#### 5.3.1 权限规则持久化
通过 `toolUseConfirm.onAllow` 的第二个参数传递 `PermissionUpdate[]`，由父组件处理持久化。

#### 5.3.2 分析事件
- `logUnaryEvent`: 记录接受/拒绝事件（unary 日志）
- `usePermissionRequestLogging`: 记录权限请求展示事件

#### 5.3.3 全局状态
- `getOriginalCwd()`: 获取原始工作目录（用于"始终允许"选项文案）
- `shouldShowAlwaysAllowOptions()`: 检查是否显示"始终允许"选项

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 输入解析失败风险
```typescript
// 第 361-368 行
function parseInput(input) {
  const result = SkillTool.inputSchema.safeParse(input);
  if (!result.success) {
    logError(new Error(`Failed to parse skill tool input: ${result.error.message}`));
    return "";  // 返回空字符串，可能导致空标题
  }
  return result.data.skill;
}
```
**风险**: 如果输入解析失败，skill 名称为空字符串，标题显示为 `Use skill ""?`。

#### 6.1.2 前缀提取逻辑局限
```typescript
// 第 103-134 行
const spaceIndex = skill.indexOf(" ");
if (spaceIndex > 0) {
  const commandPrefix = skill.substring(0, spaceIndex);
  // ...
}
```
**风险**: 仅按空格分割，对于 `"skill-name arg1 arg2"` 会提取 `"skill-name"`，但对于 `"skill:name arg"` 不会按 `:` 分割。

#### 6.1.3 规则冲突
用户可能通过其他方式（如手动编辑设置文件）添加冲突规则，组件本身不检查规则冲突。

### 6.2 边界情况

| 场景 | 行为 |
|------|------|
| skill 名称为空 | 标题显示 `Use skill ""?`，描述为空 |
| skill 名称带前导斜杠（如 `"/commit"`） | SkillTool.validateInput 会处理，但组件显示原样 |
| `showAlwaysAllowOptions` 为 false | 仅显示 "Yes"/"No" 选项，无持久化选项 |
| `commandObj` 不存在 | 不显示描述区域 |
| `commandObj.description` 为空 | 不显示描述区域 |

### 6.3 改进建议

#### 6.3.1 输入验证增强
建议添加输入验证，当 skill 名称为空时显示错误状态或回退到 `FallbackPermissionRequest`：

```typescript
const skill = parseInput(toolUseConfirm.input);
if (!skill) {
  // 回退到 FallbackPermissionRequest 或显示错误
  return <FallbackPermissionRequest {...props} />;
}
```

#### 6.3.2 前缀规则优化
当前前缀提取仅基于空格，建议考虑更智能的前缀识别：

```typescript
// 当前实现
const spaceIndex = skill.indexOf(" ");

// 建议：支持多种分隔符
const separators = [' ', ':', '/'];
const firstSeparatorIndex = Math.min(
  ...separators.map(s => skill.indexOf(s)).filter(i => i > 0)
);
```

#### 6.3.3 规则预览
在添加"始终允许"规则前，可以展示将要添加的规则详情，帮助用户理解：

```typescript
// 添加提示文本
<Text dimColor>
  This will add a rule: Skill({skill}) → allow
</Text>
```

#### 6.3.4 测试覆盖
当前未发现针对 `SkillPermissionRequest` 的单元测试。建议添加：

1. **输入解析测试**: 验证各种 skill 名称格式
2. **选项渲染测试**: 验证不同场景下的选项展示
3. **回调测试**: 验证选择后的回调调用与参数
4. **边界测试**: 空输入、超长名称、特殊字符等

#### 6.3.5 与 SkillTool.checkPermissions 的协调
`SkillTool.checkPermissions`（第 432-578 行）已生成建议规则，但 `SkillPermissionRequest` 重新构建了规则。建议统一规则生成逻辑，避免不一致：

```typescript
// SkillTool.checkPermissions 返回的 suggestions
const suggestions = toolUseConfirm.permissionResult.suggestions;
// 可直接使用 suggestions，而非重新构建
```

### 6.4 相关 Issue 风险

1. **规则同步延迟**: 规则添加到 `localSettings` 后，可能需要重新加载才能生效，期间重复请求同一 skill 可能再次弹窗。

2. **多工作区冲突**: 如果用户在多个工作区使用相同的 skill，每个工作区的 `localSettings` 是独立的，需要分别授权。

3. **MCP Skill 支持**: 当前组件未针对 MCP skills 做特殊处理，但 `SkillTool` 已支持（通过 `getAllCommands` 包含 MCP skills）。

---

## 7. 附录

### 7.1 相关常量

```typescript
// src/tools/SkillTool/constants.ts
export const SKILL_TOOL_NAME = 'Skill';
```

### 7.2 权限规则格式

```typescript
// 精确匹配规则
{ toolName: 'Skill', ruleContent: 'commit' }

// 前缀通配规则
{ toolName: 'Skill', ruleContent: 'review:*' }
```

### 7.3 分析事件

```typescript
// 权限请求展示
{ event: 'tengu_tool_use_show_permission_request', toolName: 'Skill', ... }

// 接受
{ event: 'tengu_unary_event', event: 'accept', completion_type: 'tool_use_single', ... }

// 拒绝
{ event: 'tengu_unary_event', event: 'reject', completion_type: 'tool_use_single', ... }
```

---

*文档生成时间: 2026-03-31*
*研究范围: src/components/permissions/SkillPermissionRequest 及其直接依赖*
