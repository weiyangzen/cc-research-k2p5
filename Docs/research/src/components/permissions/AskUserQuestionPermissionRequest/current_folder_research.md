# AskUserQuestionPermissionRequest 组件研究文档

## 1. 场景与职责

### 1.1 核心定位

`AskUserQuestionPermissionRequest` 是 Claude Code CLI 中用于处理用户交互式问答的权限请求组件。它是 `AskUserQuestionTool` 的 UI 渲染层，负责在终端中呈现多选题问卷界面，收集用户选择并返回给工具层。

### 1.2 使用场景

- **计划模式访谈阶段 (Plan Mode Interview Phase)**: 当 Claude 需要向用户询问多个问题以收集需求、澄清需求或选择实现方案时
- **常规交互**: 任何时候工具需要向用户展示多选题并收集答案
- **预览对比**: 支持选项预览功能（如代码片段、设计对比），帮助用户做出选择

### 1.3 组件架构位置

```
src/components/permissions/
├── PermissionRequest.tsx              # 权限请求分发器
├── AskUserQuestionPermissionRequest/  # 本组件目录
│   ├── AskUserQuestionPermissionRequest.tsx  # 主入口组件
│   ├── QuestionView.tsx               # 问题视图（单选/多选）
│   ├── PreviewQuestionView.tsx        # 带预览的问题视图
│   ├── SubmitQuestionsView.tsx        # 提交确认视图
│   ├── QuestionNavigationBar.tsx      # 问题导航栏
│   ├── PreviewBox.tsx                 # 预览内容展示框
│   └── use-multiple-choice-state.ts   # 状态管理 Hook
```

---

## 2. 功能点目的

### 2.1 多问题支持

- 支持 1-4 个问题的连续提问流程
- 每个问题可配置为单选或多选
- Tab 键在问题间切换导航

### 2.2 选项类型

| 类型 | 说明 |
|------|------|
| 文本选项 | 标准多选按钮，带可选描述 |
| 输入选项 | "Other" 选项，允许用户输入自定义文本 |
| 预览选项 | 选项关联预览内容（代码/设计稿等） |

### 2.3 图片附件支持

- 支持粘贴图片到问题回答中
- 图片被转换为 base64 格式存储
- 最终作为 `ImageBlockParam` 随答案提交

### 2.4 计划模式集成

- 检测当前是否处于 Plan Mode
- 提供 "Chat about this" 和 "Skip interview and plan immediately" 快捷操作
- 集成 `isPlanModeInterviewPhaseEnabled()` 特性开关

### 2.5 键盘导航

- `↑/↓` 或 `Ctrl+P/Ctrl+N`: 选项间导航
- `1-9`: 快速选择对应选项
- `Enter`: 确认选择
- `n`: 添加备注（预览模式下）
- `Tab`: 问题间切换
- `Esc`: 取消
- `Ctrl+G`: 在外部编辑器中编辑输入

---

## 3. 具体技术实现

### 3.1 数据流架构

```
AskUserQuestionTool (Tool Layer)
    ↓ (triggers permission request)
PermissionRequest.tsx (Dispatcher)
    ↓ (routes by tool type)
AskUserQuestionPermissionRequest.tsx (Main Component)
    ↓ (manages state & renders)
├─ QuestionView.tsx (Standard Q&A)
├─ PreviewQuestionView.tsx (With Preview Panel)
└─ SubmitQuestionsView.tsx (Final Review)
    ↓ (user interaction)
useMultipleChoiceState.ts (State Management)
    ↓ (submit answers)
toolUseConfirm.onAllow() / onReject()
```

### 3.2 核心数据结构

#### Question (来自 AskUserQuestionTool)
```typescript
type Question = {
  question: string;        // 问题文本
  header: string;          // 短标签（芯片显示）
  options: QuestionOption[];
  multiSelect: boolean;    // 是否多选
}

type QuestionOption = {
  label: string;           // 选项标签
  description?: string;    // 选项描述
  preview?: string;        // 预览内容（Markdown/HTML）
}
```

#### QuestionState (本地状态)
```typescript
type QuestionState = {
  selectedValue?: string | string[];  // 选中的值
  textInputValue: string;             // 文本输入值（Other选项）
}
```

#### State (useMultipleChoiceState)
```typescript
type State = {
  currentQuestionIndex: number;       // 当前问题索引
  answers: Record<string, AnswerValue>; // 问题文本 → 答案
  questionStates: Record<string, QuestionState>; // 问题文本 → 状态
  isInTextInput: boolean;             // 是否在文本输入模式
}
```

### 3.3 状态管理 (useMultipleChoiceState)

使用 React `useReducer` 实现，支持以下 Action：

| Action | 说明 |
|--------|------|
| `next-question` | 进入下一题 |
| `prev-question` | 返回上一题 |
| `update-question-state` | 更新问题状态（选择值、文本输入） |
| `set-answer` | 设置答案，可选自动前进 |
| `set-text-input-mode` | 设置文本输入模式 |

### 3.4 视图切换逻辑

```typescript
// AskUserQuestionPermissionRequest.tsx
if (currentQuestion) {
  // 显示当前问题
  if (hasAnyPreview) {
    return <PreviewQuestionView />;  // 带预览的左右分栏布局
  }
  return <QuestionView />;           // 标准垂直列表布局
}

if (isInSubmitView) {
  return <SubmitQuestionsView />;    // 答案汇总和提交
}
```

### 3.5 预览框实现 (PreviewBox)

- 使用 Unicode 框线字符绘制边框 (`┌─┐│└┘`)
- 支持 Markdown 渲染和语法高亮
- 内容超长时显示截断指示器 (`✂ N lines hidden`)
- 通过 `applyMarkdown()` 和 `getCliHighlightPromise()` 实现代码高亮

### 3.6 图片处理流程

```typescript
// 1. 粘贴图片
onImagePaste(base64Image, mediaType, filename, dimensions, sourcePath)
  → 生成 PastedContent 对象
  → cacheImagePath() + storeImage()
  → 更新 pastedContentsByQuestion 状态

// 2. 提交时转换
convertImagesToBlocks(images: PastedContent[])
  → 转换为 ImageBlockParam[]
  → maybeResizeAndDownsampleImageBlock() 调整大小
  → 随答案一起提交给 toolUseConfirm.onAllow()
```

### 3.7 计划模式特殊处理

```typescript
// 检测计划模式
const isInPlanMode = toolPermissionContextMode === "plan";
const planFilePath = isInPlanMode ? getPlanFilePath() : undefined;

// 特殊操作
handleRespondToClaude()    // "Chat about this" - 拒绝并附带反馈
handleFinishPlanInterview() // "Skip interview" - 跳过访谈直接生成计划
```

---

## 4. 关键代码路径与文件引用

### 4.1 入口与路由

| 文件 | 职责 |
|------|------|
| `src/components/permissions/PermissionRequest.tsx:69-70` | 工具到组件的路由映射 |
| `src/tools/AskUserQuestionTool/AskUserQuestionTool.tsx:109` | 工具定义和 schema |

### 4.2 核心组件文件

| 文件 | 关键导出 | 行数 |
|------|----------|------|
| `AskUserQuestionPermissionRequest.tsx` | `AskUserQuestionPermissionRequest` | ~645 |
| `QuestionView.tsx` | `QuestionView` | ~465 |
| `PreviewQuestionView.tsx` | `PreviewQuestionView` | ~328 |
| `SubmitQuestionsView.tsx` | `SubmitQuestionsView` | ~144 |
| `QuestionNavigationBar.tsx` | `QuestionNavigationBar` | ~178 |
| `PreviewBox.tsx` | `PreviewBox` | ~229 |
| `use-multiple-choice-state.ts` | `useMultipleChoiceState` | ~179 |

### 4.3 依赖工具函数

| 文件 | 使用的函数 |
|------|-----------|
| `src/utils/planModeV2.ts:50` | `isPlanModeInterviewPhaseEnabled()` |
| `src/utils/plans.ts:119` | `getPlanFilePath()` |
| `src/utils/imageResizer.ts` | `maybeResizeAndDownsampleImageBlock()` |
| `src/utils/imageStore.ts` | `cacheImagePath()`, `storeImage()` |
| `src/utils/markdown.ts` | `applyMarkdown()` |
| `src/utils/cliHighlight.ts` | `getCliHighlightPromise()` |
| `src/utils/promptEditor.ts` | `editPromptInEditor()` |

### 4.4 依赖组件

| 文件 | 组件 |
|------|------|
| `src/components/CustomSelect/select.tsx` | `Select`, `OptionWithDescription` |
| `src/components/CustomSelect/SelectMulti.tsx` | `SelectMulti` |
| `src/components/permissions/PermissionRequestTitle.tsx` | `PermissionRequestTitle` |
| `src/components/permissions/PermissionRuleExplanation.tsx` | `PermissionRuleExplanation` |
| `src/components/design-system/Divider.tsx` | `Divider` |
| `src/components/FilePathLink.tsx` | `FilePathLink` |
| `src/components/TextInput.tsx` | `TextInput` |

---

## 5. 依赖与外部交互

### 5.1 上游依赖 (调用方)

```
PermissionRequest.tsx
└── 通过 permissionComponentForTool() 映射
    └── AskUserQuestionTool 触发时路由到本组件
```

### 5.2 下游依赖 (被调用方)

```
工具层回调:
├── toolUseConfirm.onAllow(updatedInput, [], undefined, contentBlocks)
│   └── 提交用户答案和可选图片附件
├── toolUseConfirm.onReject(feedback, contentBlocks)
│   └── 用户拒绝或选择"Chat about this"
└── toolUseConfirm.onReject(feedback_0, contentBlocks_0)
    └── 用户选择"Skip interview and plan immediately"
```

### 5.3 状态管理依赖

```
React Hooks:
├── useSettings() - 获取语法高亮设置
├── useTerminalSize() - 终端尺寸适配
├── useTheme() - 主题颜色
├── useKeybindings() - 键盘快捷键
├── useAppState() - 全局应用状态（计划模式检测）
└── useMultipleChoiceState() - 本地状态管理
```

### 5.4 工具 Schema 依赖

```typescript
// src/tools/AskUserQuestionTool/AskUserQuestionTool.tsx
inputSchema: {
  questions: z.array(questionSchema()).min(1).max(4),
  answers: z.record(z.string(), z.string()).optional(),
  annotations: annotationsSchema(),
  metadata: z.object({ source: z.string().optional() })
}
```

### 5.5 特性开关依赖

| 特性 | 来源 |
|------|------|
| `isPlanModeInterviewPhaseEnabled` | `src/utils/planModeV2.ts:50` |
| `feature('KAIROS')` / `feature('KAIROS_CHANNELS')` | `bun:bundle` |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 终端尺寸边界
- **风险**: 预览内容可能超出终端可视区域
- **处理**: 通过 `MIN_CONTENT_HEIGHT` (12)、`MIN_CONTENT_WIDTH` (40) 和 `CONTENT_CHROME_OVERHEAD` (15) 计算可用空间
- **代码**: `AskUserQuestionPermissionRequest.tsx:26-29`

#### 6.1.2 图片附件内存
- **风险**: 大量或超大图片粘贴可能导致内存问题
- **处理**: `convertImagesToBlocks()` 调用 `maybeResizeAndDownsampleImageBlock()` 进行尺寸限制
- **代码**: `AskUserQuestionPermissionRequest.tsx:630-644`

#### 6.1.3 并发状态更新
- **风险**: 快速切换问题可能导致状态不一致
- **处理**: 使用 React Compiler 的 `useMemoCache` 模式 (`_c`) 进行细粒度更新控制

### 6.2 边界条件

| 边界 | 处理 |
|------|------|
| 单问题单选 | `hideSubmitTab = true`，选择后立即提交 |
| 无预览问题 | 使用标准 `QuestionView`，垂直列表布局 |
| 有预览问题 | 使用 `PreviewQuestionView`，左右分栏布局 |
| 终端宽度不足 | `QuestionNavigationBar` 自动截断标签文本 |
| 空答案提交 | `SubmitQuestionsView` 显示警告提示 |

### 6.3 改进建议

#### 6.3.1 性能优化
- **建议**: 对大型预览内容实现虚拟滚动
- **现状**: 预览内容全部渲染，通过 `maxLines` 截断显示
- **影响**: 文件 `PreviewBox.tsx`

#### 6.3.2 可访问性
- **建议**: 增加屏幕阅读器支持（ARIA 标签）
- **现状**: 依赖终端模拟器的文本输出
- **影响**: 需要 Ink 框架层面的支持

#### 6.3.3 错误处理
- **建议**: 增加输入验证错误提示
- **现状**: 依赖 Zod schema 在工具层验证
- **影响**: 可在 UI 层提前验证并给出友好提示

#### 6.3.4 导航优化
- **建议**: 支持问题跳转（直接点击导航栏标签）
- **现状**: 仅支持顺序导航（Tab/箭头）
- **影响**: 需要修改 `QuestionNavigationBar` 交互逻辑

#### 6.3.5 状态持久化
- **建议**: 意外中断后恢复未完成的问卷
- **现状**: 状态仅存于内存，刷新后丢失
- **影响**: 需要集成会话存储机制

### 6.4 测试建议

- **单元测试**: `useMultipleChoiceState` 的状态转换逻辑
- **集成测试**: 多问题流程的完整用户交互路径
- **边界测试**: 极端终端尺寸下的布局适配
- **E2E测试**: 图片粘贴和提交流程

---

## 7. 附录

### 7.1 相关文件清单

```
src/components/permissions/AskUserQuestionPermissionRequest/
├── AskUserQuestionPermissionRequest.tsx   # 主组件
├── PreviewBox.tsx                         # 预览框
├── PreviewQuestionView.tsx                # 预览问题视图
├── QuestionNavigationBar.tsx              # 导航栏
├── QuestionView.tsx                       # 标准问题视图
├── SubmitQuestionsView.tsx                # 提交视图
└── use-multiple-choice-state.ts           # 状态管理

依赖文件:
src/components/permissions/PermissionRequest.tsx
src/components/permissions/PermissionRequestTitle.tsx
src/components/permissions/PermissionRuleExplanation.tsx
src/components/CustomSelect/select.tsx
src/components/CustomSelect/SelectMulti.tsx
src/tools/AskUserQuestionTool/AskUserQuestionTool.tsx
src/utils/planModeV2.ts
src/utils/plans.ts
```

### 7.2 类型定义汇总

```typescript
// 核心类型（来自各文件）
type PermissionRequestProps = {
  toolUseConfirm: ToolUseConfirm;
  toolUseContext: ToolUseContext;
  onDone(): void;
  onReject(): void;
  verbose: boolean;
  workerBadge: WorkerBadgeProps | undefined;
}

type Question = {
  question: string;
  header: string;
  options: QuestionOption[];
  multiSelect: boolean;
}

type QuestionOption = {
  label: string;
  description?: string;
  preview?: string;
}

type QuestionState = {
  selectedValue?: string | string[];
  textInputValue: string;
}

type MultipleChoiceState = {
  currentQuestionIndex: number;
  answers: Record<string, string>;
  questionStates: Record<string, QuestionState>;
  isInTextInput: boolean;
  nextQuestion: () => void;
  prevQuestion: () => void;
  updateQuestionState: (questionText: string, updates: Partial<QuestionState>, isMultiSelect: boolean) => void;
  setAnswer: (questionText: string, answer: string, shouldAdvance?: boolean) => void;
  setTextInputMode: (isInInput: boolean) => void;
}
```

---

*文档生成时间: 2026-03-31*
*研究范围: src/components/permissions/AskUserQuestionPermissionRequest/*
*执行器: kimi (k2p5)*
