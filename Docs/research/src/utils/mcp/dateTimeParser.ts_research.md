# dateTimeParser.ts 深度研究文档

## 1. 场景与职责

### 1.1 文件定位
`dateTimeParser.ts` 是 MCP (Model Context Protocol) 工具集中的一个实用模块，专门负责将自然语言描述的时间/日期转换为标准化的 ISO 8601 格式。

### 1.2 核心职责
- **自然语言解析**：将用户输入的模糊时间描述（如 "tomorrow at 3pm", "next Monday", "in 2 hours"）转换为机器可读的 ISO 8601 格式
- **双模式支持**：支持 `date` (YYYY-MM-DD) 和 `date-time` (完整 ISO 8601 带时区) 两种输出格式
- **ISO 8601 预检**：提供快速检测函数判断输入是否已经是 ISO 8601 格式，避免不必要的 AI 调用

### 1.3 使用场景
该模块主要用于 MCP Elicitation 流程中，当 MCP 服务器请求用户输入日期/时间类型的参数时：
1. 用户在表单中输入自然语言日期描述
2. 系统调用 `parseNaturalLanguageDateTime` 进行解析
3. 解析成功后自动填充标准化的日期值

---

## 2. 功能点目的

### 2.1 主要导出项

| 导出项 | 类型 | 用途 |
|--------|------|------|
| `DateTimeParseResult` | 类型 | 解析结果的联合类型：`{success: true; value: string} \| {success: false; error: string}` |
| `parseNaturalLanguageDateTime` | 函数 | 核心解析函数，使用 Haiku 模型进行 NL 到 ISO 8601 的转换 |
| `looksLikeISO8601` | 函数 | 快速预检函数，判断输入是否已经是 ISO 8601 格式 |

### 2.2 功能设计意图

#### 2.2.1 为什么使用 Haiku 模型？
- 日期解析是轻量级 NLP 任务，不需要大型模型
- Haiku 是 Anthropic 的轻量级快速模型，成本低、延迟低
- 通过 `queryHaiku` 统一封装，便于管理和监控

#### 2.2.2 为什么需要 `looksLikeISO8601`？
- 避免对已合规的输入进行不必要的 AI 调用
- 减少 API 成本和延迟
- 在 `elicitationValidation.ts` 中用于决定是否需要调用异步解析

---

## 3. 具体技术实现

### 3.1 核心函数流程

#### `parseNaturalLanguageDateTime(input, format, signal)`

```
输入: 自然语言字符串 + 格式类型 + AbortSignal
  │
  ▼
构建上下文信息
  - 当前时间 (ISO 8601 UTC)
  - 本地时区偏移 (±HH:MM)
  - 当前星期几
  │
  ▼
构建 System Prompt
  - 角色定义：日期/时间解析器
  - 输出格式要求：仅返回 ISO 8601 字符串
  - 歧义处理规则：优先未来日期
  - 无效输入标记："INVALID"
  │
  ▼
构建 User Prompt
  - 注入当前上下文信息
  - 明确输出格式要求
  │
  ▼
调用 queryHaiku (AI 推理)
  │
  ▼
后处理结果
  - 提取文本内容
  - 检查是否为 "INVALID"
  - 正则验证：必须以4位数字开头 (年份)
  │
  ▼
返回: DateTimeParseResult
```

### 3.2 关键代码路径

#### 3.2.1 时区计算逻辑
```typescript
const now = new Date()
const timezoneOffset = -now.getTimezoneOffset() // 分钟，符号反转
const tzHours = Math.floor(Math.abs(timezoneOffset) / 60)
const tzMinutes = Math.abs(timezoneOffset) % 60
const tzSign = timezoneOffset >= 0 ? '+' : '-'
const timezone = `${tzSign}${String(tzHours).padStart(2, '0')}:${String(tzMinutes).padStart(2, '0')}`
```
**注意**：`getTimezoneOffset()` 返回的是本地时间相对于 UTC 的偏移（分钟），东时区为负值。代码中通过 `-` 反转符号，得到 ISO 8601 标准格式所需的 ±HH:MM。

#### 3.2.2 System Prompt 设计
```typescript
const systemPrompt = asSystemPrompt([
  'You are a date/time parser that converts natural language into ISO 8601 format.',
  'You MUST respond with ONLY the ISO 8601 formatted string, with no explanation or additional text.',
  'If the input is ambiguous, prefer future dates over past dates.',
  "For times without dates, use today's date.",
  'For dates without times, do not include a time component.',
  'If the input is incomplete or you cannot confidently parse it into a valid date, respond with exactly "INVALID" (nothing else).',
  'Examples of INVALID input: partial dates like "2025-01-", lone numbers like "13", gibberish.',
  'Examples of valid natural language: "tomorrow", "next Monday", "jan 1st 2025", "in 2 hours", "yesterday".',
])
```

**设计要点**：
- 严格限制输出格式，避免模型产生解释性文字
- 明确歧义处理规则（优先未来日期）
- 定义明确的无效输入标记 `"INVALID"`

#### 3.2.3 ISO 8601 预检正则
```typescript
export function looksLikeISO8601(input: string): boolean {
  // ISO 8601 date: YYYY-MM-DD
  // ISO 8601 datetime: YYYY-MM-DDTHH:MM:SS...
  return /^\d{4}-\d{2}-\d{2}(T|$)/.test(input.trim())
}
```

**匹配规则**：
- 必须以 4 位数字开头（年份）
- 后跟 `-MM-DD` 日期部分
- 可选的 `T` 开头的时间部分

### 3.3 数据结构

#### 3.3.1 DateTimeParseResult
```typescript
export type DateTimeParseResult =
  | { success: true; value: string }   // 解析成功，返回 ISO 8601 字符串
  | { success: false; error: string }  // 解析失败，返回错误信息
```

#### 3.3.2 queryHaiku 调用参数
```typescript
const result = await queryHaiku({
  systemPrompt,
  userPrompt,
  signal,
  options: {
    querySource: 'mcp_datetime_parse',  // 用于追踪和监控
    agents: [],
    isNonInteractiveSession: false,
    hasAppendSystemPrompt: false,
    mcpTools: [],
    enablePromptCaching: false,  // 禁用缓存，确保实时解析
  },
})
```

---

## 4. 关键代码路径与文件引用

### 4.1 内部依赖

| 依赖文件 | 导入内容 | 用途 |
|----------|----------|------|
| `src/services/api/claude.ts` | `queryHaiku` | 调用 Haiku 模型进行 NLP 解析 |
| `src/utils/log.ts` | `logError` | 错误日志记录 |
| `src/utils/messages.ts` | `extractTextContent` | 从 AI 响应中提取文本内容 |
| `src/utils/systemPromptType.ts` | `asSystemPrompt` | 构建类型安全的 system prompt |

### 4.2 被调用方

| 调用文件 | 调用方式 | 用途 |
|----------|----------|------|
| `src/utils/mcp/elicitationValidation.ts` | `import { looksLikeISO8601, parseNaturalLanguageDateTime }` | 在表单验证中解析日期/时间输入 |
| `src/components/mcp/ElicitationDialog.tsx` | 通过 `elicitationValidation.ts` 间接使用 | 表单日期字段的异步解析 |

### 4.3 调用链完整路径

```
ElicitationDialog.tsx (用户输入)
    │
    ▼
elicitationValidation.ts:validateElicitationInputAsync()
    │
    ├── 同步验证失败？
    │       ├── 是 → 检查是否为日期时间类型
    │       │              ├── 是 → 调用 parseNaturalLanguageDateTime()
    │       │              └── 否 → 返回同步验证结果
    │       └── 否 → 返回同步验证结果
    │
    ▼
dateTimeParser.ts:parseNaturalLanguageDateTime()
    │
    ▼
claude.ts:queryHaiku() → Anthropic API
```

---

## 5. 依赖与外部交互

### 5.1 外部 API 依赖

#### Anthropic Haiku API
- **调用方式**：通过 `queryHaiku` 函数
- **用途**：自然语言日期/时间解析
- **成本考虑**：Haiku 是轻量级模型，成本较低
- **延迟**：通常在数百毫秒内完成

### 5.2 环境依赖
- **时区信息**：使用 JavaScript 运行时的本地时区
- **当前时间**：基于 `new Date()` 获取系统时间

### 5.3 类型依赖
- `@modelcontextprotocol/sdk/types.js`：通过调用方传递的 schema 类型间接依赖

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 时区处理风险
- **问题**：当前实现使用 JavaScript 运行时的本地时区
- **风险**：如果服务器和用户处于不同时区，可能导致解析结果不符合用户预期
- **示例**：用户在 UTC+8 输入 "tomorrow at 3pm"，但服务器在 UTC，可能解析错误

#### 6.1.2 AI 解析不确定性
- **问题**：依赖 LLM 进行解析，存在不确定性
- **风险**：
  - 某些模糊表达可能被错误解析
  - 模型可能偶尔不遵守 "仅返回 ISO 8601" 的指令
  - 网络延迟或 API 故障导致解析失败

#### 6.1.3 错误信息不够具体
- **问题**：所有解析失败都返回相同的错误信息 "Unable to parse date/time from input"
- **影响**：用户无法知道是格式问题、网络问题还是其他原因

### 6.2 边界情况

| 边界情况 | 当前行为 | 评估 |
|----------|----------|------|
| 空字符串输入 | 同步验证失败，不会进入此模块 | 合理 |
| 已经是 ISO 8601 格式 | `looksLikeISO8601` 返回 true，跳过 AI 调用 | 合理 |
| 网络超时 | 返回错误，提示用户手动输入 | 合理 |
| 用户取消 (AbortSignal) | 请求被取消，返回错误 | 合理 |
| 跨年边界 (如 "next year") | 依赖 AI 判断，可能受上下文影响 | 可接受 |
| 闰年/闰秒 | 依赖 JavaScript Date 实现 | 标准行为 |

### 6.3 改进建议

#### 6.3.1 增强时区处理
```typescript
// 建议：支持显式时区参数
export async function parseNaturalLanguageDateTime(
  input: string,
  format: 'date' | 'date-time',
  signal: AbortSignal,
  timezone?: string,  // 新增：显式时区，如 'America/New_York'
): Promise<DateTimeParseResult>
```

#### 6.3.2 添加更多预检规则
```typescript
// 建议：添加常见自然语言模式的快速匹配
const COMMON_PATTERNS = {
  tomorrow: () => { /* 直接计算明天日期，无需 AI */ },
  yesterday: () => { /* 直接计算昨天日期，无需 AI */ },
  today: () => { /* 直接返回今天日期，无需 AI */ },
  // ...
}
```

#### 6.3.3 改进错误信息
```typescript
// 建议：区分不同类型的错误
return {
  success: false,
  error: 'UNPARSEABLE',  // 无法解析
  // 或
  error: 'NETWORK_ERROR',  // 网络问题
  // 或
  error: 'AMBIGUOUS',  // 过于模糊
}
```

#### 6.3.4 添加缓存机制
对于常见的日期表达（如 "tomorrow", "today"），可以添加短期缓存减少 API 调用：
```typescript
const parseCache = new Map<string, { result: string; expiry: number }>()
```

#### 6.3.5 添加单元测试
当前模块缺乏单元测试，建议添加：
- 各种自然语言表达的解析测试
- 时区边界测试
- 错误处理测试
- `looksLikeISO8601` 的正则测试

### 6.4 监控建议
- 添加解析成功率指标
- 监控平均解析延迟
- 追踪最常见的自然语言表达模式
- 记录解析失败的具体输入（脱敏后）用于模型优化
