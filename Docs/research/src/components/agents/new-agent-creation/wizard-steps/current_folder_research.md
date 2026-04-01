# 研究文档: src/components/agents/new-agent-creation/wizard-steps

## 1. 场景与职责

### 1.1 模块定位
`wizard-steps` 目录是 Claude Code CLI 中**创建 Agent 向导**的核心步骤组件集合。该向导是一个多步骤表单流程，引导用户完成自定义 AI Agent 的创建过程。

### 1.2 核心职责
- **分步引导**: 将复杂的 Agent 创建过程拆分为 10-11 个可管理的步骤
- **数据收集**: 收集 Agent 的名称、描述、系统提示词、工具、模型、颜色、内存配置等属性
- **AI 生成支持**: 支持通过 Claude AI 自动生成 Agent 配置（智能模式）
- **手动配置支持**: 支持用户手动输入所有配置项（手动模式）
- **验证与确认**: 在最终保存前验证配置并展示预览

### 1.3 使用场景
- 用户通过 `/agent` 命令或类似入口启动创建 Agent 流程
- 用户选择创建方式：AI 生成（推荐）或手动配置
- 用户逐步填写 Agent 配置信息
- 用户预览并确认后保存 Agent 到项目或个人配置目录

---

## 2. 功能点目的

### 2.1 步骤组件清单与功能

| 步骤组件 | 顺序 | 功能目的 | 适用模式 |
|---------|------|---------|---------|
| `LocationStep` | 1 | 选择 Agent 存储位置（项目级 `.claude/agents/` 或个人级 `~/.claude/agents/`） | 通用 |
| `MethodStep` | 2 | 选择创建方式：AI 生成或手动配置 | 通用 |
| `GenerateStep` | 3 | AI 生成模式：用户描述需求，Claude 自动生成 Agent 配置 | AI 生成 |
| `TypeStep` | 4 | 手动模式：输入 Agent 唯一标识符（如 `test-runner`） | 手动 |
| `PromptStep` | 5 | 手动模式：输入系统提示词（System Prompt） | 手动 |
| `DescriptionStep` | 6 | 手动模式：输入 Agent 使用场景描述（whenToUse） | 手动 |
| `ToolsStep` | 7 | 选择 Agent 可用的工具集（支持分类批量选择） | 通用 |
| `ModelStep` | 8 | 选择 Agent 使用的 AI 模型（如 sonnet、opus） | 通用 |
| `ColorStep` | 9 | 选择 Agent 的颜色标识（用于终端显示） | 通用 |
| `MemoryStep` | 10 | 配置 Agent 的持久化内存范围（user/project/local/none） | 通用（条件） |
| `ConfirmStep` | 11 | 预览配置、验证并保存 Agent | 通用 |

### 2.2 条件步骤说明
- **MemoryStep**: 仅在 `isAutoMemoryEnabled()` 返回 true 时显示（通过 `memdir/paths.js` 检查）
- **GenerateStep 后的跳转**: AI 生成成功后，自动跳转到 ToolsStep（索引 6），跳过手动填写步骤

---

## 3. 具体技术实现

### 3.1 核心数据结构

#### AgentWizardData（向导状态类型）
```typescript
// 分布在各步骤中使用的核心数据结构
type AgentWizardData = {
  // 基础配置
  agentType: string;           // Agent 唯一标识符
  whenToUse: string;           // 使用场景描述
  systemPrompt: string;        // 系统提示词
  
  // 位置与方式
  location: SettingSource;     // 'projectSettings' | 'userSettings'
  method: 'generate' | 'manual';
  
  // AI 生成相关
  generationPrompt?: string;   // 用户输入的生成需求描述
  wasGenerated: boolean;       // 是否通过 AI 生成
  isGenerating?: boolean;      // 是否正在生成中
  generatedAgent?: GeneratedAgent;
  
  // 工具与模型
  selectedTools?: string[];    // 选中的工具列表
  selectedModel?: string;      // 选中的模型
  
  // 外观与内存
  selectedColor?: AgentColorName;
  selectedMemory?: AgentMemoryScope; // 'user' | 'project' | 'local'
  
  // 最终配置
  finalAgent?: CustomAgentDefinition;
}
```

#### 步骤顺序定义（CreateAgentWizard.tsx）
```typescript
const steps = [
  LocationStep,      // 0
  MethodStep,        // 1
  GenerateStep,      // 2（AI 生成模式）
  TypeStep,          // 3（手动模式入口）
  PromptStep,        // 4
  DescriptionStep,   // 5
  ToolsStep,         // 6
  ModelStep,         // 7
  ColorStep,         // 8
  MemoryStep,        // 9（条件）
  ConfirmStepWrapper // 10
];
```

### 3.2 关键流程

#### 3.2.1 向导初始化流程
```
CreateAgentWizard
  └─ WizardProvider (提供 wizard 上下文)
       ├─ steps: 步骤组件数组
       ├─ initialData: {}
       ├─ onComplete: 完成回调
       └─ onCancel: 取消回调
```

#### 3.2.2 步骤导航流程
```
useWizard() 提供导航方法:
  ├─ goNext(): 前进到下一步
  ├─ goBack(): 返回上一步（支持历史栈）
  ├─ goToStep(index): 跳转到指定步骤
  └─ cancel(): 取消向导
```

#### 3.2.3 AI 生成流程（GenerateStep）
```
1. 用户输入需求描述
2. 调用 generateAgent(prompt, model, existingIdentifiers, signal)
3. 生成成功后更新 wizardData:
   - agentType: generated.identifier
   - whenToUse: generated.whenToUse
   - systemPrompt: generated.systemPrompt
   - wasGenerated: true
4. 调用 goToStep(6) 跳转到 ToolsStep
```

#### 3.2.4 配置确认与保存流程（ConfirmStepWrapper/ConfirmStep）
```
ConfirmStepWrapper:
  1. 从 wizardData 获取 finalAgent
  2. 调用 saveAgentToFile() 保存到文件系统
  3. 更新 AppState 中的 agentDefinitions
  4. 可选：调用 editFileInEditor() 打开编辑器
  5. 记录 analytics 事件
  6. 调用 onComplete(message)
```

### 3.3 关键技术实现细节

#### 3.3.1 React Compiler 优化
所有步骤组件都经过 React Compiler 编译，使用 `_c(n)` 创建 memoization cache，通过 `$[index]` 访问缓存值，实现细粒度的重新渲染控制。

#### 3.3.2 键盘快捷键绑定
使用 `useKeybinding` hook 绑定键盘事件：
```typescript
// 通用返回绑定
useKeybinding("confirm:no", goBack, { context: "Settings" });

// 外部编辑器绑定（ctrl+g）
useKeybinding("chat:externalEditor", handleExternalEditor, { context: "Chat" });
```

#### 3.3.3 工具选择器分类逻辑（ToolSelector）
工具按类别分组：
- **Read-only**: GlobTool, GrepTool, FileReadTool, WebSearchTool 等
- **Edit**: FileEditTool, FileWriteTool, NotebookEditTool
- **Execution**: BashTool, TungstenTool（条件）
- **MCP**: 动态检测的 MCP 工具
- **Other**: 未分类工具

#### 3.3.4 内存配置动态调整（MemoryStep）
根据 location 动态调整推荐选项：
- `userSettings` → 推荐 "User scope"
- `projectSettings` → 推荐 "Project scope"

#### 3.3.5 颜色选择器（ColorPicker）
- 支持 8 种预设颜色 + Automatic
- 实时预览 Agent 名称显示效果
- 使用 `AGENT_COLOR_TO_THEME_COLOR` 映射到终端颜色

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件结构

```
src/components/agents/new-agent-creation/
├── CreateAgentWizard.tsx          # 向导入口，定义步骤顺序
├── types.ts                       # AgentWizardData 类型定义
└── wizard-steps/
    ├── LocationStep.tsx           # 步骤 1: 选择存储位置
    ├── MethodStep.tsx             # 步骤 2: 选择创建方式
    ├── GenerateStep.tsx           # 步骤 3: AI 生成
    ├── TypeStep.tsx               # 步骤 4: 输入 Agent 名称
    ├── PromptStep.tsx             # 步骤 5: 输入系统提示词
    ├── DescriptionStep.tsx        # 步骤 6: 输入使用描述
    ├── ToolsStep.tsx              # 步骤 7: 选择工具
    ├── ModelStep.tsx              # 步骤 8: 选择模型
    ├── ColorStep.tsx              # 步骤 9: 选择颜色
    ├── MemoryStep.tsx             # 步骤 10: 配置内存
    ├── ConfirmStep.tsx            # 步骤 11: 确认预览
    └── ConfirmStepWrapper.tsx     # 确认步骤的业务逻辑包装
```

### 4.2 依赖的共享组件

| 组件 | 路径 | 用途 |
|-----|------|-----|
| WizardProvider | `src/components/wizard/WizardProvider.tsx` | 提供向导状态管理 |
| useWizard | `src/components/wizard/useWizard.ts` | 访问向导上下文 |
| WizardDialogLayout | `src/components/wizard/WizardDialogLayout.tsx` | 统一对话框布局 |
| Select | `src/components/CustomSelect/select.tsx` | 选项选择器 |
| TextInput | `src/components/TextInput.tsx` | 文本输入 |
| ColorPicker | `src/components/agents/ColorPicker.tsx` | 颜色选择 |
| ModelSelector | `src/components/agents/ModelSelector.tsx` | 模型选择 |
| ToolSelector | `src/components/agents/ToolSelector.tsx` | 工具选择 |
| KeyboardShortcutHint | `src/components/design-system/KeyboardShortcutHint.tsx` | 快捷键提示 |
| ConfigurableShortcutHint | `src/components/ConfigurableShortcutHint.tsx` | 可配置快捷键提示 |
| Byline | `src/components/design-system/Byline.tsx` | 中点分隔的元数据行 |

### 4.3 依赖的工具函数

| 函数/模块 | 路径 | 用途 |
|----------|------|-----|
| generateAgent | `src/components/agents/generateAgent.ts` | AI 生成 Agent 配置 |
| validateAgentType | `src/components/agents/validateAgent.ts` | 验证 Agent 名称格式 |
| validateAgent | `src/components/agents/validateAgent.ts` | 完整配置验证 |
| saveAgentToFile | `src/components/agents/agentFileUtils.ts` | 保存 Agent 到文件 |
| getNewAgentFilePath | `src/components/agents/agentFileUtils.ts` | 获取 Agent 文件路径 |
| isAutoMemoryEnabled | `src/memdir/paths.ts` | 检查内存功能是否启用 |
| loadAgentMemoryPrompt | `src/tools/AgentTool/agentMemory.ts` | 加载内存提示词 |
| useKeybinding | `src/keybindings/useKeybinding.ts` | 键盘快捷键绑定 |
| editPromptInEditor | `src/utils/promptEditor.ts` | 打开外部编辑器 |

---

## 5. 依赖与外部交互

### 5.1 上游调用方

```
src/components/agents/AgentsMenu.tsx
  └─ 用户选择 "Create new agent"
       └─ src/commands/agents/createAgentCommand.ts
            └─ CreateAgentWizard
```

### 5.2 下游依赖

#### 5.2.1 文件系统交互
- **读取**: 通过 `agentFileUtils.ts` 检查现有 Agent 避免重复
- **写入**: 保存 Agent 到 `.claude/agents/{agentType}.md` 或 `~/.claude/agents/{agentType}.md`

#### 5.2.2 AI API 交互
- **生成 Agent**: 调用 `generateAgent()` → `queryModelWithoutStreaming()`
- 使用系统提示词 `AGENT_CREATION_SYSTEM_PROMPT` 指导 AI 生成配置

#### 5.2.3 状态管理交互
```typescript
// ConfirmStepWrapper 中更新全局状态
const setAppState = useSetAppState();
setAppState(state => {
  const allAgents = state.agentDefinitions.allAgents.concat(wizardData.finalAgent);
  return {
    ...state,
    agentDefinitions: {
      ...state.agentDefinitions,
      activeAgents: getActiveAgentsFromList(allAgents),
      allAgents
    }
  };
});
```

#### 5.2.4 Analytics 交互
```typescript
logEvent('tengu_agent_created', {
  agent_type: wizardData.finalAgent.agentType,
  generation_method: wizardData.wasGenerated ? 'generated' : 'manual',
  source: wizardData.location,
  tool_count: wizardData.finalAgent.tools?.length ?? 'all',
  has_custom_model: !!wizardData.finalAgent.model,
  has_custom_color: !!wizardData.finalAgent.color,
  has_memory: !!wizardData.finalAgent.memory,
  memory_scope: wizardData.finalAgent.memory ?? 'none',
  opened_in_editor: openInEditor
});
```

### 5.3 配置依赖

| 配置项 | 来源 | 用途 |
|-------|------|-----|
| CLAUDE_CODE_SIMPLE | 环境变量 | 简化模式（跳过自定义 Agent） |
| AGENT_MEMORY_SNAPSHOT | feature flag | 启用内存快照功能 |
| CLAUDE_CODE_REMOTE_MEMORY_DIR | 环境变量 | 远程内存目录 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 硬编码步骤索引
```typescript
// GenerateStep.tsx 中硬编码跳转到步骤 6
goToStep(6); // Skip directly to ToolsStep

// MethodStep.tsx 中硬编码跳转到步骤 3
goToStep(3); // 手动模式跳过 GenerateStep
```
**风险**: 如果步骤顺序调整，这些硬编码索引会导致跳转错误。

#### 6.1.2 内存功能条件渲染
```typescript
// CreateAgentWizard.tsx
const t3 = isAutoMemoryEnabled() ? [MemoryStep] : [];
```
**风险**: 条件步骤导致步骤索引动态变化，可能与硬编码索引冲突。

#### 6.1.3 AI 生成失败处理
```typescript
// GenerateStep.tsx
catch (err) {
  if (err instanceof APIUserAbortError) {
    // User cancelled - no error to show
  } else if (err instanceof Error && !err.message.includes('No assistant message found')) {
    setError(err.message || 'Failed to generate agent');
  }
}
```
**风险**: "No assistant message found" 错误被静默忽略，用户可能不知道生成失败原因。

#### 6.1.4 工具选择器的"All tools"语义
```typescript
// ToolsStep.tsx
// Pass through undefined to preserve "all tools" semantic
const initialTools = wizardData.selectedTools;
```
**风险**: `undefined` 和 `['*']` 都表示"所有工具"，但在不同地方处理可能不一致。

### 6.2 边界情况

| 边界情况 | 处理方式 |
|---------|---------|
| Agent 名称已存在 | `validateAgent` 检查并显示错误 |
| 文件已存在 | `saveAgentToFile` 使用 `wx` flag，抛出 EEXIST 错误 |
| AI 生成超时/中断 | AbortController 信号传递，显示取消状态 |
| 空工具选择 | 允许但显示警告 "No tools selected" |
| 超长系统提示词 | 显示警告 "System prompt is very long" |
| 外部编辑器失败 | `editPromptInEditor` 返回 null，保持原值 |

### 6.3 改进建议

#### 6.3.1 消除硬编码索引
```typescript
// 建议：使用步骤名称而非索引
const STEP_INDICES = {
  location: 0,
  method: 1,
  generate: 2,
  type: 3,
  prompt: 4,
  description: 5,
  tools: 6,
  model: 7,
  color: 8,
  memory: 9,
  confirm: 10
} as const;

// 或者使用动态查找
const getStepIndex = (stepComponent: WizardStepComponent) => 
  steps.findIndex(s => s === stepComponent);
```

#### 6.3.2 统一步骤数据验证
当前各步骤自行验证输入（如 `TypeStep` 验证名称格式），建议统一在 `goNext` 前进行验证：
```typescript
// 建议：在 WizardProvider 中支持步骤级验证
const steps = [
  { component: TypeStep, validate: validateAgentType },
  // ...
];
```

#### 6.3.3 支持步骤回退时保留数据
当前回退到上一步时数据会保留，但某些步骤（如 GenerateStep）在 `handleGoBack` 中会清空相关数据：
```typescript
updateWizardData({
  generationPrompt: '',
  agentType: '',
  systemPrompt: '',
  whenToUse: '',
  generatedAgent: undefined,
  wasGenerated: false
});
```
**建议**: 考虑保留这些数据，允许用户修改而非完全重新输入。

#### 6.3.4 改进错误处理
AI 生成时的特定错误消息过滤可能掩盖真正的问题：
```typescript
// 当前代码
else if (err instanceof Error && !err.message.includes('No assistant message found')) {
  setError(err.message || 'Failed to generate agent');
}
```
**建议**: 添加日志记录被忽略的错误，便于调试。

#### 6.3.5 支持步骤跳过
对于高级用户，可以考虑支持跳过某些步骤的快捷方式（如直接按数字键跳转到对应步骤）。

#### 6.3.6 内存步骤的条件渲染优化
当前 `MemoryStep` 的条件渲染基于 `isAutoMemoryEnabled()`，但该检查在组件渲染时执行：
```typescript
// CreateAgentWizard.tsx
const t3 = isAutoMemoryEnabled() ? [MemoryStep] : [];
```
**建议**: 如果内存功能状态可能在向导运行期间变化，考虑在 `WizardProvider` 中动态处理。

---

## 7. 附录

### 7.1 文件格式示例

生成的 Agent 文件格式（Markdown + YAML frontmatter）：
```markdown
---
name: test-runner
description: "Use this agent when you need to run tests for your code."
tools: BashTool, FileReadTool
model: sonnet
color: blue
memory: project
---

You are a test-running assistant. Your job is to execute test suites and provide clear feedback on results...
```

### 7.2 相关测试文件位置
（根据项目结构，测试文件应位于）
```
src/components/agents/__tests__/
src/components/wizard/__tests__/
```

### 7.3 相关文档
- `src/tools/AgentTool/loadAgentsDir.ts` - Agent 定义加载逻辑
- `src/components/agents/README.md`（如果存在）- Agent 组件文档
