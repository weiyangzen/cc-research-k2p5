# 研究文档：src/components/agents/new-agent-creation

## 1. 场景与职责

`src/components/agents/new-agent-creation` 是 Claude Code 应用中负责**交互式创建新 Agent（子代理）**的向导式 UI 模块。它以一个多步骤向导（Wizard）的形式，引导用户完成从选择存储位置、输入元数据、配置工具与模型，到最终保存 Agent 定义文件的完整流程。

该模块的核心职责包括：
- **引导式配置**：通过分步界面降低 Agent 配置的认知负担。
- **AI 辅助生成**：支持用户用自然语言描述需求，由 Claude 自动生成 Agent 的标识符、使用场景描述和系统提示词。
- **手动精细配置**：支持用户完全手动输入所有字段。
- **持久化与状态同步**：将最终配置写入文件系统（项目级或个人级），并同步更新全局应用状态（`AppState`）。
- **验证与预览**：在保存前对 Agent 定义进行合法性校验，并展示摘要供用户确认。

调用入口为 `src/components/agents/AgentsMenu.tsx`，当用户选择"Create new agent"时，模式切换为 `mode: "create-agent"`，此时渲染 `CreateAgentWizard`。

---

## 2. 功能点目的

### 2.1 分步向导流程

向导由 `CreateAgentWizard.tsx` 组装，步骤顺序固定为：

| 步骤 | 组件 | 目的 |
|------|------|------|
| 1 | `LocationStep` | 选择 Agent 配置文件的存储位置：`projectSettings`（`.claude/agents/`）或 `userSettings`（`~/.claude/agents/`）。 |
| 2 | `MethodStep` | 选择创建方式：`generate`（AI 生成）或 `manual`（手动配置）。 |
| 3 | `GenerateStep` | （仅 generate 路径）接收自然语言描述，调用模型生成 Agent 配置。生成成功后直接跳转到步骤 6（`ToolsStep`）。 |
| 4 | `TypeStep` | 输入 Agent 唯一标识符（`agentType`），需满足正则 `^[a-zA-Z0-9][a-zA-Z0-9-]*[a-zA-Z0-9]$`，长度 3-50。 |
| 5 | `PromptStep` | 输入系统提示词（`systemPrompt`），支持在终端内编辑或调用外部编辑器（`ctrl+g`）。 |
| 6 | `DescriptionStep` | 输入使用场景描述（`whenToUse`），即告诉 Claude 何时调用该 Agent。 |
| 7 | `ToolsStep` | 选择该 Agent 可用的工具列表，支持按桶（Read-only / Edit / Execution / MCP / Other）批量选择，或展开选择单个工具。 |
| 8 | `ModelStep` | 选择 Agent 使用的模型（`sonnet` / `opus` / `haiku` / `inherit`）。 |
| 9 | `ColorStep` | 选择 Agent 在 UI 中显示的背景色（8 种预设色或自动）。 |
| 10 | `MemoryStep` | （条件渲染，仅当 `isAutoMemoryEnabled()` 为 true 时显示）选择持久化记忆范围：`user` / `project` / `local` / `none`。 |
| 11 | `ConfirmStepWrapper` | 汇总展示所有配置，执行验证，提供 "Save"（`s` / Enter）和 "Save and Edit"（`e`）操作。 |

### 2.2 双路径逻辑

- **Generate 路径**：`Location -> Method(generate) -> Generate -> Tools -> Model -> Color -> [Memory] -> Confirm`
- **Manual 路径**：`Location -> Method(manual) -> Type -> Prompt -> Description -> Tools -> Model -> Color -> [Memory] -> Confirm`

`MethodStep` 通过 `goToStep(3)` 在手动模式下跳过 `GenerateStep`。

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### AgentWizardData（推断自各步骤使用）

由于源码中 `types.ts` 文件缺失，通过逆向分析各步骤对 `wizardData` 的读写，推断出向导数据对象结构如下：

```typescript
type AgentWizardData = {
  // 基础信息
  agentType?: string
  location?: SettingSource // 'projectSettings' | 'userSettings'
  method?: 'generate' | 'manual'
  wasGenerated?: boolean

  // AI 生成相关
  generationPrompt?: string
  generatedAgent?: GeneratedAgent // { identifier, whenToUse, systemPrompt }
  isGenerating?: boolean

  // 手动输入
  systemPrompt?: string
  whenToUse?: string

  // 工具与模型
  selectedTools?: string[] | undefined
  selectedModel?: string

  // 外观与记忆
  selectedColor?: AgentColorName
  selectedMemory?: AgentMemoryScope | undefined

  // 最终聚合对象（在 ColorStep 中组装）
  finalAgent?: {
    agentType: string
    whenToUse: string
    getSystemPrompt: () => string
    tools?: string[]
    model?: string
    color?: AgentColorName
    memory?: AgentMemoryScope
    source: SettingSource
  }
}
```

#### 最终保存格式

`saveAgentToFile`（位于 `src/components/agents/agentFileUtils.ts`）将 Agent 数据格式化为 Markdown 文件，采用 YAML Frontmatter：

```markdown
---
name: <agentType>
description: "<escapedWhenToUse>"
tools: <tool1>, <tool2>  <!-- 省略表示全部工具 -->
model: <model>
color: <color>
memory: <user|project|local>
---

<systemPrompt>
```

文件保存路径：
- 项目级：`./.claude/agents/<agentType>.md`
- 个人级：`~/.claude/agents/<agentType>.md`

### 3.2 关键流程

#### 3.2.1 AI 生成流程（GenerateStep）

`GenerateStep.tsx` 调用 `src/components/agents/generateAgent.ts` 中的 `generateAgent()`：

1. **构造 Prompt**：将用户输入包装为 `"Create an agent configuration based on this request: ..."`，并附加已存在标识符列表避免冲突。
2. **调用模型**：通过 `queryModelWithoutStreaming` 向 Claude 发送请求，使用固定的系统提示词 `AGENT_CREATION_SYSTEM_PROMPT`（约 100 行），要求返回严格 JSON：
   ```json
   { "identifier": "...", "whenToUse": "...", "systemPrompt": "..." }
   ```
3. **解析响应**：使用 `jsonParse` 解析文本块；若直接解析失败，则尝试正则提取 `{}` 包裹的 JSON。
4. **更新向导数据**：将解析结果写入 `wizardData` 的 `agentType`、`whenToUse`、`systemPrompt`、`generatedAgent` 字段。
5. **跳转**：成功后调用 `goToStep(6)` 直接跳到 `ToolsStep`。

生成过程中支持通过 `AbortController` 取消（按 Esc 键）。

#### 3.2.2 保存流程（ConfirmStepWrapper）

`ConfirmStepWrapper.tsx` 是实际执行持久化的组件：

1. **调用 `saveAgentToFile`**：传入 `location`、`agentType`、`whenToUse`、`tools`、`getSystemPrompt()`、`color`、`model`、`memory`。
2. **更新 AppState**：通过 `useSetAppState` 将新 Agent 追加到 `state.agentDefinitions.allAgents`，并重新计算 `activeAgents`（通过 `getActiveAgentsFromList`）。
3. **可选外部编辑**：若用户选择 "Save and Edit"，则调用 `editFileInEditor` 打开刚保存的 `.md` 文件。
4. **埋点**：调用 `logEvent('tengu_agent_created', { ... })` 记录创建方式、工具数量、是否自定义模型/颜色/记忆等元数据。
5. **回调**：通过 `onComplete(message)` 通知上层 `AgentsMenu`，显示成功信息并返回列表页。

#### 3.2.3 验证流程

`ConfirmStep.tsx` 在渲染时调用 `validateAgent()`（来自 `src/components/agents/validateAgent.ts`），校验规则包括：
- `agentType` 非空、格式合法、不与已存在 Agent 重复（排除同 source）。
- `whenToUse` 非空，长度建议 10-5000 字符。
- `tools` 若为数组需全部合法（通过 `resolveAgentTools` 检查）；若为 `undefined` 则警告"拥有全部工具"。
- `systemPrompt` 非空且至少 20 字符，超过 10000 字符则警告。

验证结果分为 `errors`（红色）和 `warnings`（黄色），在确认页直接展示。

### 3.3 键盘交互与快捷键

所有步骤均基于 `ink` 终端 UI 框架，键盘交互通过 `useKeybinding` 注册：
- **Enter**：提交/继续（在 `Select` 组件中为选择）。
- **Esc / `confirm:no`**：返回上一步或取消。
- **Ctrl+G / `chat:externalEditor`**：在 `PromptStep`、`DescriptionStep`、`GenerateStep` 中打开系统默认编辑器编辑长文本。
- **S / Enter**（ConfirmStep）：保存。
- **E**（ConfirmStep）：保存并打开编辑器。

### 3.4 记忆（Memory）集成

`MemoryStep` 仅在 `isAutoMemoryEnabled()` 返回 true 时出现。选择记忆范围后，`finalAgent.getSystemPrompt` 会被动态包装：

```typescript
() => wizardData.systemPrompt + "\n\n" + loadAgentMemoryPrompt(agentType, memory)
```

`loadAgentMemoryPrompt` 会读取对应记忆目录下的 `MEMORY.md`，并返回一段引导 Agent 更新记忆的附加提示词。

---

## 4. 关键代码路径与文件引用

### 4.1 本目录文件清单

```
src/components/agents/new-agent-creation/
├── CreateAgentWizard.tsx
└── wizard-steps/
    ├── ColorStep.tsx
    ├── ConfirmStep.tsx
    ├── ConfirmStepWrapper.tsx
    ├── DescriptionStep.tsx
    ├── GenerateStep.tsx
    ├── LocationStep.tsx
    ├── MemoryStep.tsx
    ├── MethodStep.tsx
    ├── ModelStep.tsx
    ├── PromptStep.tsx
    ├── ToolsStep.tsx
    └── TypeStep.tsx
```

### 4.2 核心调用链

```
AgentsMenu.tsx (mode: "create-agent")
  └── CreateAgentWizard.tsx
        └── WizardProvider (src/components/wizard/WizardProvider.tsx)
              ├── LocationStep
              ├── MethodStep
              │     └── goToStep(3) [manual] / goNext() [generate]
              ├── GenerateStep
              │     └── generateAgent() [src/components/agents/generateAgent.ts]
              │           └── queryModelWithoutStreaming() [src/services/api/claude.ts]
              ├── TypeStep
              ├── PromptStep
              ├── DescriptionStep
              ├── ToolsStep
              │     └── ToolSelector [src/components/agents/ToolSelector.tsx]
              ├── ModelStep
              │     └── ModelSelector [src/components/agents/ModelSelector.tsx]
              ├── ColorStep
              │     └── ColorPicker [src/components/agents/ColorPicker.tsx]
              ├── MemoryStep (conditional)
              └── ConfirmStepWrapper
                    └── ConfirmStep
                          ├── validateAgent() [src/components/agents/validateAgent.ts]
                          └── onSave / onSaveAndEdit
                                └── saveAgentToFile() [src/components/agents/agentFileUtils.ts]
                                      └── fs/promises (mkdir, open, write, datasync)
```

### 4.3 关键外部依赖文件

| 依赖文件 | 作用 |
|----------|------|
| `src/components/wizard/WizardProvider.tsx` | 提供向导上下文，管理步骤索引、历史栈、数据对象。 |
| `src/components/wizard/useWizard.ts` | Hook，供各步骤读写向导状态。 |
| `src/components/wizard/WizardDialogLayout.tsx` | 统一对话框布局（标题、步骤计数、取消回调）。 |
| `src/components/agents/generateAgent.ts` | AI 生成 Agent 配置的核心逻辑。 |
| `src/components/agents/validateAgent.ts` | Agent 定义合法性校验。 |
| `src/components/agents/agentFileUtils.ts` | 文件路径解析、Markdown 格式化、持久化写入。 |
| `src/components/agents/ToolSelector.tsx` | 工具选择 UI，支持桶选择和单个工具选择。 |
| `src/components/agents/ModelSelector.tsx` | 模型选择 UI，基于 `CustomSelect`。 |
| `src/components/agents/ColorPicker.tsx` | 颜色选择 UI，带实时预览。 |
| `src/tools/AgentTool/loadAgentsDir.ts` | 定义 `AgentDefinition`、`CustomAgentDefinition` 类型。 |
| `src/tools/AgentTool/agentMemory.ts` | 记忆范围类型、记忆提示词加载、路径计算。 |
| `src/tools/AgentTool/agentColorManager.ts` | 颜色名称到主题色的映射。 |
| `src/utils/model/agent.ts` | 模型显示名称、Agent 可用模型选项。 |
| `src/utils/promptEditor.ts` | 调用外部编辑器（`$EDITOR`）编辑文本。 |
| `src/services/analytics/index.ts` | 埋点上报。 |
| `src/state/AppState.ts` | 全局状态管理，保存后更新 Agent 列表。 |

---

## 5. 依赖与外部交互

### 5.1 UI 框架依赖

- **`ink`**：终端 React 渲染框架。大量使用 `Box`、`Text`、`useInput`（封装在 `useKeybinding` 中）。
- **`react/compiler-runtime`**：当前工作目录中的文件均为 React Compiler 编译后的产物，包含大量 `_c`（memo cache）调用和 `Symbol.for("react.memo_cache_sentinel")`，这是构建产物特征，非手写代码风格。

### 5.2 模型 API 依赖

- **`@anthropic-ai/sdk`**：`GenerateStep` 中通过 `APIUserAbortError` 识别用户取消。
- **`src/services/api/claude.ts`**：`queryModelWithoutStreaming` 是实际发起模型请求的入口。

### 5.3 文件系统交互

- **`fs/promises`**：`agentFileUtils.ts` 中使用 `mkdir(..., { recursive: true })` 和 `open(filePath, 'wx')` 创建并写入 `.md` 文件，随后调用 `handle.datasync()` 确保落盘。
- **路径计算**：区分 `projectSettings`（基于 `getCwd()`）和 `userSettings`（基于 `getClaudeConfigHomeDir()`）。

### 5.4 状态管理交互

- **单向数据流**：向导内部数据通过 `WizardContext` 传递；保存成功后，`ConfirmStepWrapper` 调用 `setAppState` 将新 Agent 注入全局 `agentDefinitions`，实现 UI 列表即时刷新。

### 5.5 分析/埋点交互

- 在 `generateAgent.ts` 中上报 `tengu_agent_definition_generated`。
- 在 `ConfirmStepWrapper.tsx` 中上报 `tengu_agent_created`，携带丰富的创建元数据。

---

## 6. 风险、边界与改进建议

### 6.1 代码可维护性风险

- **编译产物可读性差**：当前目录下所有 `.tsx` 文件均为 React Compiler 编译输出，充斥着 `_c`、`$[n]`、`Symbol.for(react.memo_cache_sentinel")` 等机器生成的缓存逻辑。直接修改这些文件极易引入难以调试的渲染 bug，且与原始 TypeScript 源码差异巨大。
- **类型定义缺失**：`AgentWizardData` 的类型定义文件 `types.ts` 在当前目录中不存在，所有步骤通过隐式类型使用 `wizardData`，缺乏编译期类型保护。

### 6.2 逻辑硬编码与脆弱性

- **步骤索引硬编码**：`GenerateStep.tsx` 中 `goToStep(6)` 和 `MethodStep.tsx` 中 `goToStep(3)` 均使用魔法数字。若未来增删步骤（如在 `ToolsStep` 前增加新步骤），这些硬编码索引将失效，导致流程跳转错误。
- **MemoryStep 条件缓存**：`CreateAgentWizard.tsx` 中 `isAutoMemoryEnabled() ? [MemoryStep] : []` 的结果被 memo cache 缓存（`$[4]`），若运行时环境变量变化，不会动态响应。

### 6.3 输入与快捷键冲突

- **ConfirmStep 的键盘监听**：`ConfirmStep.tsx` 在 `Box` 上监听 `onKeyDown`，对 `e.key === "s"` 和 `e.key === "e"` 做全局拦截。虽然 ConfirmStep 没有文本输入框，但这种在容器级别监听单字符键的方式，若未来增加搜索/过滤输入框，极易产生冲突。

### 6.4 测试覆盖缺失

- **零单元测试**：在 `src` 目录下未找到针对 `new-agent-creation` 模块或其依赖（`generateAgent.ts`、`validateAgent.ts`、`agentFileUtils.ts`）的任何 `.test.*` 或 `.spec.*` 文件。
- **关键路径无测试**：AI 生成结果的 JSON 解析容错、`saveAgentToFile` 的文件写入与冲突检测、`validateAgent` 的边界条件（如长度限制、重复检测）均缺乏自动化验证。

### 6.5 边界情况

- **生成失败处理**：`GenerateStep` 对 `APIUserAbortError` 静默处理，对其他错误展示消息；但若模型返回的 JSON 缺少字段，仅抛出 `"Invalid agent configuration generated"`，未向用户展示具体缺失字段，调试信息不足。
- **文件名冲突**：`saveAgentToFile` 使用 `wx` 标志创建文件，若文件已存在则抛出 `EEXIST` 错误。但 `ConfirmStepWrapper` 仅展示通用错误消息 `"Failed to save agent"`，用户无法直观得知是同名 Agent 已存在。
- **外部编辑器依赖**：`editPromptInEditor` 和 `editFileInEditor` 依赖 `$EDITOR` 环境变量。若未设置，行为未在当前代码中显式兜底（依赖底层实现）。

### 6.6 改进建议

1. **恢复/重建源码与类型定义**：
   - 重建 `types.ts` 以显式定义 `AgentWizardData`、`GeneratedAgent` 等类型，消除隐式类型风险。
   - 若当前目录为编译产物，应在构建流程中保留原始 `.ts` 源码或 source map，以便后续维护。

2. **消除魔法数字**：
   - 将步骤索引替换为命名常量或步骤 ID 映射，例如：
     ```typescript
     const STEP_INDEX = {
       LOCATION: 0,
       METHOD: 1,
       GENERATE: 2,
       TYPE: 3,
       // ...
     } as const
     ```
   - 或重构 `WizardProvider` 支持通过步骤名称（如 `goToStep('tools')`）跳转。

3. **增强测试覆盖**：
   - 为 `validateAgent.ts` 编写单元测试，覆盖正常、重复、非法字符、长度超限、工具非法等场景。
   - 为 `agentFileUtils.ts` 编写集成测试（使用临时目录），验证 Markdown 格式化、文件写入、冲突检测。
   - 为 `generateAgent.ts` 编写 mock 测试，验证 JSON 解析容错逻辑（正常 JSON、包裹文本的 JSON、非法 JSON、缺字段）。

4. **优化错误提示**：
   - 在 `ConfirmStepWrapper` 中细化 `saveAgent` 的 catch 分支，对 `EEXIST` 返回更友好的 `"Agent '<name>' already exists at <path>"`。
   - 在 `generateAgent.ts` 的校验中，明确指出缺失的是 `identifier`、`whenToUse` 还是 `systemPrompt`。

5. **键盘交互改进**：
   - 将 ConfirmStep 的 `s`/`e` 快捷键改为组合键（如 `Ctrl+S`、`Ctrl+E`），或仅在非输入焦点时生效，降低未来扩展的冲突风险。

6. **动态步骤响应**：
   - 将 `isAutoMemoryEnabled()` 的调用从 `CreateAgentWizard` 的顶层缓存中移出，改为在渲染周期内动态计算，或监听配置变化重新构建步骤数组。

---

*文档生成时间：2026-03-31*  
*研究范围：代码、脚本、配置、测试及必要实现上下文（未将 README/docs/Docs/markdown 作为研究目标）*
