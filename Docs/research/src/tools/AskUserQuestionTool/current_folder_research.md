# AskUserQuestionTool 深度研究文档

## 1. 场景与职责

### 1.1 核心定位
`AskUserQuestionTool` 是 Claude Code CLI 中专门用于**向用户发起交互式多选问答**的工具。它允许 AI 在执行任务过程中暂停并收集用户的偏好、决策或澄清信息，是实现人机协作的关键组件。

### 1.2 典型使用场景
- **需求澄清**: 当用户指令存在歧义时，通过多选问题让用户明确具体需求
- **实现方案选择**: 提供 2-4 个不同的技术实现方案供用户选择
- **偏好收集**: 询问用户关于代码风格、库选择、架构决策等方面的偏好
- **计划模式面试**: 在 Plan Mode 中收集足够信息以制定完整实施计划

### 1.3 与其他工具的区别
| 特性 | AskUserQuestionTool | ExitPlanModeTool | BashTool |
|------|---------------------|------------------|----------|
| 交互方式 | 多选问答 | 计划审批 | 命令执行 |
| 返回值 | 用户选择的答案 | 同意/拒绝 | 命令输出 |
| 是否只读 | 是 | 是 | 否 |
| 需要用户交互 | 是 | 是 | 否 |

---

## 2. 功能点目的

### 2.1 核心功能

#### 2.1.1 多问题支持 (1-4 个问题)
- 允许在一次工具调用中提出最多 4 个相关问题
- 每个问题独立显示，通过 Tab/箭头键导航
- 支持单选和多选两种模式

#### 2.1.2 选项预览功能 (Preview)
- **Markdown 预览**: 支持代码片段、ASCII 图形、配置示例等
- **HTML 预览**: 支持 HTML 片段渲染（需配置 `previewFormat`）
- 预览内容与选项绑定，切换选项时实时显示对应预览

#### 2.1.3 "Other" 选项
- 系统自动为每个问题添加 "Other" 选项
- 用户可输入自定义文本作为答案
- 支持外部编辑器（ctrl+g）编辑长文本

#### 2.1.4 图片附件支持
- 用户可在回答问题时粘贴图片
- 图片作为消息附件随答案一起提交给模型

#### 2.1.5 注释功能 (Annotations)
- 用户可为选择添加文字注释
- 注释随答案一起返回给模型

### 2.2 Plan Mode 特殊功能

#### 2.2.1 计划面试流程
- 在 Plan Mode 中用于收集实施计划所需信息
- 提供 "Chat about this" 选项进行澄清讨论
- 提供 "Skip interview and plan immediately" 快速跳过

#### 2.2.2 与 ExitPlanModeTool 的协作
- 计划面试完成后调用 `ExitPlanModeTool` 提交计划
- 提示中明确禁止用本工具询问 "Is my plan ready?"

---

## 3. 具体技术实现

### 3.1 数据结构与协议

#### 3.1.1 输入 Schema (Zod)
```typescript
// 问题选项结构
interface QuestionOption {
  label: string;        // 显示文本 (1-5 词)
  description: string;  // 选项说明
  preview?: string;     // 预览内容 (markdown/html)
}

// 问题结构
interface Question {
  question: string;           // 问题文本
  header: string;             // 标签/芯片文本 (最大 12 字符)
  options: QuestionOption[];  // 2-4 个选项
  multiSelect: boolean;       // 是否多选
}

// 完整输入
interface Input {
  questions: Question[];      // 1-4 个问题
  answers?: Record<string, string>;  // 预填答案
  annotations?: Record<string, { preview?: string; notes?: string }>;
  metadata?: { source?: string };  // 追踪来源
}
```

#### 3.1.2 输出 Schema
```typescript
interface Output {
  questions: Question[];           // 原始问题
  answers: Record<string, string>; // 问题文本 -> 答案
  annotations?: Record<string, { preview?: string; notes?: string }>;
}
```

#### 3.1.3 唯一性约束
- 问题文本必须唯一（通过 `UNIQUENESS_REFINE` 验证）
- 同一问题内的选项 label 必须唯一

### 3.2 关键流程

#### 3.2.1 工具调用流程
```
1. 模型调用 AskUserQuestionTool
2. validateInput() - 验证输入格式
   └─ 若 previewFormat=html，验证 HTML 预览内容安全性
3. checkPermissions() - 返回 { behavior: 'ask', message: 'Answer questions?' }
4. 渲染 AskUserQuestionPermissionRequest 组件
5. 用户交互完成，调用 toolUseConfirm.onAllow()
6. call() 方法执行，返回 { data: { questions, answers, annotations } }
7. mapToolResultToToolResultBlockParam() 格式化结果给模型
```

#### 3.2.2 权限检查流程
- 工具声明 `requiresUserInteraction() => true`
- 在 `ALL_AGENT_DISALLOWED_TOOLS` 集合中，禁止子代理使用
- 当配置了 Channels（Telegram/Discord）时，`isEnabled()` 返回 false 防止挂起

#### 3.2.3 状态管理流程
使用 `useMultipleChoiceState` hook 管理：
```typescript
interface State {
  currentQuestionIndex: number;   // 当前问题索引
  answers: Record<string, string>; // 已回答的答案
  questionStates: Record<string, QuestionState>; // 每题状态
  isInTextInput: boolean;         // 是否在文本输入模式
}

type Action =
  | { type: 'next-question' }
  | { type: 'prev-question' }
  | { type: 'update-question-state', questionText, updates, isMultiSelect }
  | { type: 'set-answer', questionText, answer, shouldAdvance }
  | { type: 'set-text-input-mode', isInInput }
```

### 3.3 UI 组件架构

```
AskUserQuestionPermissionRequest (入口)
├── AskUserQuestionPermissionRequestBody
│   ├── QuestionNavigationBar (顶部导航栏)
│   ├── QuestionView (标准问题视图)
│   │   ├── Select / SelectMulti (选项列表)
│   │   └── Footer (Chat about this / Skip interview)
│   ├── PreviewQuestionView (带预览的问题视图)
│   │   ├── QuestionNavigationBar
│   │   ├── Left Panel: 垂直选项列表
│   │   ├── Right Panel: PreviewBox + Notes Input
│   │   └── Footer
│   └── SubmitQuestionsView (提交确认视图)
└── useMultipleChoiceState (状态管理)
```

### 3.4 HTML 预览安全验证
```typescript
function validateHtmlPreview(preview: string): string | null {
  // 禁止完整文档标签
  if (/<\s*(html|body|!doctype)\b/i.test(preview)) {
    return 'preview must be an HTML fragment...';
  }
  // 禁止 script/style 标签
  if (/<\s*(script|style)\b/i.test(preview)) {
    return 'preview must not contain <script> or <style> tags...';
  }
  // 必须包含 HTML 标签
  if (!/<[a-z][^>]*>/i.test(preview)) {
    return 'preview must contain HTML...';
  }
  return null;
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心实现文件

| 文件路径 | 职责 |
|---------|------|
| `src/tools/AskUserQuestionTool/AskUserQuestionTool.tsx` | 工具主实现，包含 schema、验证、调用逻辑 |
| `src/tools/AskUserQuestionTool/prompt.ts` | 工具名称、描述、prompt 常量 |

### 4.2 UI 组件文件

| 文件路径 | 职责 |
|---------|------|
| `src/components/permissions/AskUserQuestionPermissionRequest/AskUserQuestionPermissionRequest.tsx` | 权限请求主组件，协调各子视图 |
| `src/components/permissions/AskUserQuestionPermissionRequest/QuestionView.tsx` | 标准问题视图（无预览） |
| `src/components/permissions/AskUserQuestionPermissionRequest/PreviewQuestionView.tsx` | 带预览的左右分栏视图 |
| `src/components/permissions/AskUserQuestionPermissionRequest/SubmitQuestionsView.tsx` | 答案提交确认视图 |
| `src/components/permissions/AskUserQuestionPermissionRequest/QuestionNavigationBar.tsx` | 顶部问题导航栏 |
| `src/components/permissions/AskUserQuestionPermissionRequest/PreviewBox.tsx` | 预览内容渲染框 |
| `src/components/permissions/AskUserQuestionPermissionRequest/use-multiple-choice-state.ts` | 状态管理 hook |

### 4.3 集成点文件

| 文件路径 | 引用方式 |
|---------|---------|
| `src/tools.ts` | 导入并注册到工具列表 |
| `src/constants/tools.ts` | 导入工具名，加入 `ALL_AGENT_DISALLOWED_TOOLS` |
| `src/components/permissions/PermissionRequest.tsx` | 映射到专用权限组件 |
| `src/utils/permissions/classifierDecision.ts` | 加入 `SAFE_YOLO_ALLOWLISTED_TOOLS` |
| `src/utils/messages.ts` | 导入工具名用于消息处理 |

### 4.4 配置与状态

| 文件路径 | 职责 |
|---------|------|
| `src/bootstrap/state.ts` | `questionPreviewFormat` 状态管理 |
| `src/utils/lazySchema.ts` | Zod schema 延迟加载工具 |

---

## 5. 依赖与外部交互

### 5.1 直接依赖

#### 5.1.1 运行时依赖
- **React / Ink**: UI 渲染框架
- **Zod**: Schema 验证
- **bun:bundle**: Feature flag 检查 (`feature()`)

#### 5.1.2 内部模块依赖
```typescript
// 状态管理
import { getAllowedChannels, getQuestionPreviewFormat } from 'src/bootstrap/state.js';

// UI 组件
import { MessageResponse } from 'src/components/MessageResponse.js';
import { Box, Text } from '../../ink.js';

// 工具框架
import { buildTool, type ToolDef } from '../../Tool.js';
import { lazySchema } from '../../utils/lazySchema.js';

// 常量
import { BLACK_CIRCLE } from 'src/constants/figures.js';
import { getModeColor } from 'src/utils/permissions/PermissionMode.js';
```

### 5.2 外部交互

#### 5.2.1 与权限系统集成
- 实现 `requiresUserInteraction()` 返回 `true`
- 在 `interactiveHandler.ts` 中被特殊处理
- Channel 权限转发会跳过本工具（因需要复杂 UI 交互）

#### 5.2.2 与 Plan Mode 集成
- 检测 `toolPermissionContext.mode === 'plan'`
- 显示 Plan Mode 专用的 footer 选项
- 记录 analytics 事件（`isPlanModeInterviewPhaseEnabled`）

#### 5.2.3 与 Analytics 集成
记录的事件类型：
- `tengu_ask_user_question_accepted` - 用户接受
- `tengu_ask_user_question_rejected` - 用户拒绝
- `tengu_ask_user_question_respond_to_claude` - 选择 "Chat about this"
- `tengu_ask_user_question_finish_plan_interview` - 选择 "Skip interview"

### 5.3 SDK 导出
```typescript
// 供外部 SDK 使用的 schema
export const _sdkInputSchema = inputSchema;
export const _sdkOutputSchema = outputSchema;
export type Question = z.infer<ReturnType<typeof questionSchema>>;
export type QuestionOption = z.infer<ReturnType<typeof questionOptionSchema>>;
export type Output = z.infer<OutputSchema>;
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 Channels 兼容性问题
- **风险**: 当用户配置了 Channels（Telegram/Discord）时，本工具被禁用
- **原因**: 多选对话框需要 TUI 交互，远程用户无法响应
- **代码**: `isEnabled()` 检查 `getAllowedChannels().length > 0`
- **影响**: 在 Channels 模式下无法使用本工具收集用户偏好

#### 6.1.2 HTML 预览 XSS 风险
- **缓解**: `validateHtmlPreview()` 禁止 `<script>`, `<style>`, `<html>`, `<body>` 标签
- **残余风险**: 内联事件处理器（onclick 等）仍可能通过
- **建议**: 消费者应额外进行 HTML 消毒

#### 6.1.3 子代理滥用风险
- **缓解**: 工具在 `ALL_AGENT_DISALLOWED_TOOLS` 中，子代理无法调用
- **原因**: 防止子代理在后台无限期等待用户输入

### 6.2 边界条件

#### 6.2.1 输入限制
| 限制项 | 值 | 说明 |
|-------|-----|------|
| 最大问题数 | 4 | 超过则 schema 验证失败 |
| 最小问题数 | 1 | 至少提一个问题 |
| 最大选项数 | 4 | 每问题最多 4 个选项 |
| 最小选项数 | 2 | 每问题至少 2 个选项（不含 Other）|
| Header 长度 | 12 字符 | 导航标签最大长度 |

#### 6.2.2 预览限制
- Markdown 预览: 支持代码高亮、多行文本
- HTML 预览: 必须是片段（无文档级标签），使用内联样式
- 预览仅在单选模式下显示，多选不支持预览

### 6.3 改进建议

#### 6.3.1 功能增强
1. **异步支持**: 当前工具会阻塞直到用户响应，考虑添加超时机制
2. **默认值支持**: 允许模型指定默认选中项
3. **条件问题**: 支持基于前面答案的条件显示后续问题
4. **富文本问题**: 支持在问题描述中使用 Markdown/HTML

#### 6.3.2 代码质量
1. **测试覆盖**: 添加单元测试验证 schema 约束
2. **国际化**: 当前 UI 文本硬编码为英文，需 i18n 支持
3. **无障碍**: 增强键盘导航和屏幕阅读器支持

#### 6.3.3 架构优化
1. **状态持久化**: 考虑在会话恢复时恢复未完成的问答状态
2. **Channels 支持**: 设计适用于 Channels 的简化问答协议
3. **预览缓存**: 大预览内容可考虑缓存避免重复渲染

### 6.4 相关配置项

| 配置 | 位置 | 说明 |
|-----|------|------|
| `questionPreviewFormat` | `src/bootstrap/state.ts` | 预览格式：'markdown' \| 'html' \| undefined |
| `ASK_USER_QUESTION_TOOL_CHIP_WIDTH` | `prompt.ts` | Header 最大长度常量 (12) |
| `PREVIEW_FEATURE_PROMPT` | `prompt.ts` | 不同预览格式的 prompt 补充 |

---

## 7. 附录

### 7.1 工具元数据

```typescript
{
  name: 'AskUserQuestion',
  searchHint: 'prompt the user with a multiple-choice question',
  maxResultSizeChars: 100_000,
  shouldDefer: true,
  isEnabled: () => boolean,  // 受 Channels 配置影响
  isConcurrencySafe: () => true,
  isReadOnly: () => true,
  requiresUserInteraction: () => true,
}
```

### 7.2 Prompt 模板

完整 prompt 见 `src/tools/AskUserQuestionTool/prompt.ts`，包含：
- 使用场景说明（收集偏好、澄清歧义、获取决策）
- 使用注意事项（Other 选项、multiSelect、推荐选项标记）
- Plan Mode 特殊说明（与 ExitPlanModeTool 的协作）
- 预览功能说明（markdown/html 两种格式）
