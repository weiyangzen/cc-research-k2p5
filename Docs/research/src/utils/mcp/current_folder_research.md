# 研究文档：src/utils/mcp

## 目录结构

```
src/utils/mcp/
├── dateTimeParser.ts        # 自然语言日期时间解析器
└── elicitationValidation.ts # MCP 表单验证工具
```

---

## 场景与职责

`src/utils/mcp` 目录包含 **MCP (Model Context Protocol) 交互中的实用工具函数**，专门处理 MCP 服务器与用户之间的交互场景：

1. **日期时间解析场景**：当 MCP 服务器请求用户输入日期/时间参数时，支持用户用自然语言（如 "tomorrow at 3pm"）而非严格的 ISO 8601 格式输入
2. **表单验证场景**：当 MCP 服务器通过 `ElicitRequest` 向用户展示表单时，提供完整的输入验证、类型转换和错误提示

这些工具主要服务于 `ElicitationDialog` 组件（`src/components/mcp/ElicitationDialog.tsx`），该组件处理 MCP 服务器的用户交互请求。

---

## 功能点目的

### 1. dateTimeParser.ts - 自然语言日期时间解析

**核心功能**：
- 使用 Haiku 模型将自然语言转换为 ISO 8601 格式
- 支持两种格式：`date` (YYYY-MM-DD) 和 `date-time` (完整 ISO 8601)
- 提供启发式检测 `looksLikeISO8601()` 避免对已经是标准格式的输入进行不必要的 AI 调用

**典型用例**：
```typescript
// 用户输入 "tomorrow at 3pm" → "2025-10-15T15:00:00-07:00"
// 用户输入 "next Monday" → "2025-10-20"
// 用户输入 "in 2 hours" → "2025-10-14T12:30:00-07:00"
```

### 2. elicitationValidation.ts - 表单输入验证

**核心功能**：
- 支持多种 schema 类型的验证：string、number、integer、boolean、enum、array (multi-select)
- 集成 Zod 进行强类型验证
- 支持字符串格式验证：email、uri、date、date-time
- 支持数值范围验证：minimum、maximum
- 支持字符串长度验证：minLength、maxLength
- 异步验证支持（用于自然语言日期时间解析）

**验证结果类型**：
```typescript
type ValidationResult = {
  value?: string | number | boolean  // 转换后的值
  isValid: boolean                    // 验证是否通过
  error?: string                      // 错误提示信息
}
```

---

## 具体技术实现

### 关键流程

#### 1. 自然语言日期时间解析流程 (dateTimeParser.ts)

```
parseNaturalLanguageDateTime(input, format, signal)
├── 构建系统提示词（要求 Haiku 只返回 ISO 8601 格式或 "INVALID"）
├── 构建用户提示词（包含当前时间、时区、星期几等上下文）
├── 调用 queryHaiku() 进行 AI 推理
├── 提取并清理返回文本
├── 基本格式验证（必须以 4 位数字开头）
└── 返回 {success: true, value} 或 {success: false, error}
```

**关键实现细节**：
- 使用 `asSystemPrompt()` 包装系统提示词
- 使用 `extractTextContent()` 从 AI 响应中提取纯文本
- 错误处理采用"静默失败"策略：记录错误但不向用户暴露细节
- 查询源标记为 `'mcp_datetime_parse'` 用于追踪

#### 2. 表单验证流程 (elicitationValidation.ts)

```
validateElicitationInput(stringValue, schema)
├── 根据 schema 类型构建对应的 Zod schema
│   ├── enum/oneOf → z.enum()
│   ├── string → z.string() + 格式验证
│   ├── number/integer → z.coerce.number() + 范围验证
│   └── boolean → z.coerce.boolean()
├── 执行 Zod 安全解析 safeParse()
└── 返回 ValidationResult

validateElicitationInputAsync(stringValue, schema, signal)
├── 先执行同步验证
├── 如果是日期时间 schema 且不像 ISO 8601
│   └── 调用 parseNaturalLanguageDateTime() 进行异步解析
└── 返回最终验证结果
```

**Zod Schema 构建细节**：

| Schema 类型 | Zod 构建方式 | 特殊处理 |
|------------|-------------|---------|
| Enum (legacy) | `z.enum([...schema.enum])` | 支持 `enumNames` 显示标签 |
| Enum (new oneOf) | `z.enum([...schema.oneOf.map(i => i.const)])` | 使用 `title` 作为显示标签 |
| Multi-select | 验证数组元素在允许值范围内 | 支持 `minItems`/`maxItems` |
| String + format=email | `z.string().email()` | 自定义错误消息 |
| String + format=uri | `z.string().url()` | 自定义错误消息 |
| String + format=date | `z.string().date()` | 支持自然语言解析 |
| String + format=date-time | `z.string().datetime({offset: true})` | 支持自然语言解析 |
| Number/Integer | `z.coerce.number()` | 统一范围错误消息 |

#### 3. 辅助函数

**枚举处理函数**：
- `isEnumSchema()` - 检测单选枚举 schema（支持 legacy `enum` 和 new `oneOf`）
- `isMultiSelectEnumSchema()` - 检测多选枚举 schema
- `getEnumValues()` / `getEnumLabels()` - 获取枚举值和显示标签
- `getMultiSelectValues()` / `getMultiSelectLabels()` - 获取多选值和标签
- `getEnumLabel()` / `getMultiSelectLabel()` - 根据值获取显示标签

**格式提示函数**：
- `getFormatHint()` - 为输入框生成占位符提示（如 "email address, e.g. user@example.com"）
- `isDateTimeSchema()` - 检测是否支持自然语言解析的日期时间 schema

---

## 关键代码路径与文件引用

### 调用方（被谁使用）

| 调用方 | 使用内容 | 用途 |
|-------|---------|------|
| `src/components/mcp/ElicitationDialog.tsx` | `validateElicitationInput`, `validateElicitationInputAsync`, `isEnumSchema`, `isMultiSelectEnumSchema`, `isDateTimeSchema`, `getEnumLabel`, `getEnumValues`, `getMultiSelectLabel`, `getMultiSelectValues` | 表单输入验证和渲染 |
| `src/services/mcp/elicitationHandler.ts` | 通过 ElicitationDialog 间接使用 | 处理 MCP 服务器的 elicitation 请求 |

### 依赖方（依赖谁）

| 被依赖文件 | 依赖内容 |
|-----------|---------|
| `src/services/api/claude.ts` | `queryHaiku()` - 用于自然语言日期时间解析 |
| `src/utils/messages.ts` | `extractTextContent()` - 提取 AI 响应文本 |
| `src/utils/systemPromptType.ts` | `asSystemPrompt()` - 包装系统提示词 |
| `src/utils/log.ts` | `logError()` - 错误日志 |
| `src/utils/slowOperations.ts` | `jsonStringify()` - JSON 序列化 |
| `src/utils/stringUtils.ts` | `plural()` - 复数形式处理 |
| `@modelcontextprotocol/sdk/types.js` | `EnumSchema`, `MultiSelectEnumSchema`, `PrimitiveSchemaDefinition`, `StringSchema` - MCP 类型定义 |
| `zod/v4` | Zod 验证库 |

### 相关 MCP 工具文件

| 文件 | 职责 |
|-----|------|
| `src/utils/mcpValidation.ts` | MCP 工具结果验证和截断（token 限制） |
| `src/utils/mcpOutputStorage.ts` | MCP 二进制输出持久化到磁盘 |
| `src/utils/mcpInstructionsDelta.ts` | MCP 服务器指令的增量更新 |
| `src/utils/mcpWebSocketTransport.ts` | MCP WebSocket 传输层实现 |

---

## 依赖与外部交互

### 外部依赖

1. **@modelcontextprotocol/sdk**
   - 使用 SDK 的类型定义：`EnumSchema`, `MultiSelectEnumSchema`, `PrimitiveSchemaDefinition`, `StringSchema`
   - 这些类型用于 MCP 表单 schema 的结构化验证

2. **zod/v4**
   - 运行时类型验证库
   - 用于构建动态验证 schema

3. **内部服务**
   - `queryHaiku()` - Anthropic API 调用（Haiku 模型）
   - 用于自然语言理解任务

### 配置与环境变量

本模块不直接读取环境变量，但依赖的上层组件可能使用：
- `CLAUDE_CODE_MCP_INSTR_DELTA` - 控制 MCP 指令增量更新（在 `mcpInstructionsDelta.ts` 中）

---

## 风险、边界与改进建议

### 已知风险

1. **AI 解析不确定性**
   - `parseNaturalLanguageDateTime` 依赖 Haiku 模型，可能产生不可预测的解析结果
   - 缓解措施：有启发式预检查 `looksLikeISO8601()`，失败时返回友好错误消息

2. **时区处理**
   - 使用本地时区偏移，可能在夏令时转换期间产生歧义
   - 代码中通过 `getTimezoneOffset()` 计算偏移量

3. **验证错误消息一致性**
   - Zod 错误消息和自定义错误消息可能存在风格不一致
   - 例如：Zod 的 `"Invalid email"` vs 自定义的 `"Must be a valid email address, e.g. user@example.com"`

### 边界情况

1. **空枚举处理**
   ```typescript
   if (!first) {
     return z.never()  // 空枚举返回 never schema
   }
   ```

2. **日期时间格式边界**
   - `date` 格式：只验证是有效日期，不包含时间
   - `date-time` 格式：要求 ISO 8601 完整格式，带时区偏移

3. **数值类型强制转换**
   - 使用 `z.coerce.number()` 会将字符串 `"123"` 转换为数字 `123`
   - 整数验证使用 `z.number().int()`

4. **异步验证竞态条件**
   - `validateElicitationInputAsync` 可能被快速连续调用
   - ElicitationDialog 使用 `AbortController` 取消之前的异步验证

### 改进建议

1. **缓存 AI 解析结果**
   - 相同的自然语言输入（如 "tomorrow"）可能被重复解析
   - 建议添加 LRU 缓存，TTL 设为 1 分钟（因为 "tomorrow" 是相对概念）

2. **增强时区支持**
   - 当前只使用本地时区
   - 可考虑支持用户指定时区（通过环境变量或配置）

3. **验证性能优化**
   - `getZodSchema()` 每次调用都重新构建 Zod schema
   - 对于重复的 schema，可使用 memoization 缓存

4. **错误消息国际化**
   - 当前错误消息都是英文硬编码
   - 可考虑支持多语言错误消息

5. **更严格的日期时间验证**
   - 当前 `looksLikeISO8601()` 只检查前缀格式
   - 可考虑使用更严格的正则或日期库验证（如 `date-fns`）

6. **测试覆盖**
   - 当前未发现针对这两个文件的单元测试
   - 建议添加测试用例，特别是边界情况：
     - 各种自然语言日期表达
     - 不同枚举 schema 格式（legacy vs new）
     - 数值边界（minimum/maximum）
     - 字符串长度限制

---

## 附录：类型定义参考

### MCP Schema 类型（来自 @modelcontextprotocol/sdk）

```typescript
// 基础类型定义（简化）
interface StringSchema {
  type: 'string'
  format?: 'email' | 'uri' | 'date' | 'date-time'
  minLength?: number
  maxLength?: number
}

interface EnumSchema {
  type: 'string'
  enum?: string[]           // legacy format
  enumNames?: string[]      // optional display names
  oneOf?: Array<{           // new format
    const: string
    title: string
  }>
}

interface MultiSelectEnumSchema {
  type: 'array'
  items: {
    enum?: string[]
    anyOf?: Array<{
      const: string
      title: string
    }>
  }
  minItems?: number
  maxItems?: number
}

type PrimitiveSchemaDefinition = 
  | StringSchema 
  | EnumSchema 
  | MultiSelectEnumSchema 
  | { type: 'number' | 'integer', minimum?: number, maximum?: number }
  | { type: 'boolean' }
```

---

*文档生成时间：2026-04-01*
*研究范围：src/utils/mcp/*
*执行器：kimi (k2p5)*
