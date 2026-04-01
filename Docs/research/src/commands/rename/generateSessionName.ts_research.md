# generateSessionName.ts 研究文档

## 场景与职责

`generateSessionName.ts` 是 Claude Code 中 `/rename` 命令的核心 AI 命名生成模块。其职责是利用 Anthropic 的 Haiku 模型（轻量级快速模型）自动为当前会话生成一个简洁的、kebab-case 格式的会话名称。

**使用场景：**
- 当用户执行 `/rename` 命令但不提供具体名称时，系统自动调用此模块
- 根据当前对话内容智能推断会话主题
- 生成的名称用于会话列表展示、文件系统存储和 Bridge 同步

## 功能点目的

1. **AI 驱动的命名生成**
   - 使用 `queryHaiku` 调用轻量级 Haiku 模型
   - 基于对话历史提取关键主题
   - 生成 2-4 个词的 kebab-case 格式名称（如 "fix-login-bug", "add-auth-feature"）

2. **对话内容提取**
   - 通过 `extractConversationText` 从消息数组中提取可读的对话文本
   - 过滤系统消息和元消息，仅保留用户和助手的实质内容

3. **结构化输出**
   - 使用 JSON Schema 约束模型输出格式
   - 确保返回结果包含 `name` 字段且为字符串类型

4. **错误处理与降级**
   - 网络/超时/限流错误静默处理，避免影响用户体验
   - 使用 `logForDebugging` 而非 `logError` 记录错误，防止错误日志泛滥
   - 返回 `null` 表示生成失败，调用方需处理降级逻辑

## 具体技术实现

### 关键流程

```
用户输入 /rename (无参数)
    ↓
调用 generateSessionName(messages, signal)
    ↓
提取对话文本 (extractConversationText)
    ↓
构建系统提示词 + 用户提示词
    ↓
调用 queryHaiku API
    ↓
解析 JSON 响应
    ↓
返回生成的名称或 null
```

### 核心数据结构

```typescript
// 函数签名
export async function generateSessionName(
  messages: Message[],
  signal: AbortSignal,
): Promise<string | null>

// 系统提示词模板
'Generate a short kebab-case name (2-4 words) that captures the main topic of this conversation. 
Use lowercase words separated by hyphens. 
Examples: "fix-login-bug", "add-auth-feature", "refactor-api-client", "debug-test-failures". 
Return JSON with a "name" field.'

// JSON Schema 约束
{
  type: 'object',
  properties: {
    name: { type: 'string' },
  },
  required: ['name'],
  additionalProperties: false,
}
```

### API 调用配置

```typescript
{
  systemPrompt: asSystemPrompt([...]),  // 系统提示词
  userPrompt: conversationText,          // 提取的对话文本
  outputFormat: { type: 'json_schema', schema: {...} },  // 结构化输出
  signal,                                // AbortSignal 支持取消
  options: {
    querySource: 'rename_generate_name', // 查询来源追踪
    agents: [],                          // 无子代理
    isNonInteractiveSession: false,      // 交互式会话
    hasAppendSystemPrompt: false,        // 无追加系统提示
    mcpTools: [],                        // 无 MCP 工具
  }
}
```

## 关键代码路径与文件引用

### 内部依赖

| 文件路径 | 用途 |
|---------|------|
| `src/services/api/claude.ts` | `queryHaiku` - 调用 Haiku 模型的 API 封装 |
| `src/types/message.ts` | `Message` 类型定义 |
| `src/utils/debug.ts` | `logForDebugging` - 调试日志记录 |
| `src/utils/errors.ts` | `errorMessage` - 错误信息提取 |
| `src/utils/json.ts` | `safeParseJSON` - 安全 JSON 解析 |
| `src/utils/messages.ts` | `extractTextContent` - 从内容块提取文本 |
| `src/utils/sessionTitle.ts` | `extractConversationText` - 提取对话文本 |
| `src/utils/systemPromptType.ts` | `asSystemPrompt` - 系统提示词类型包装 |

### 调用方

| 文件路径 | 调用方式 |
|---------|---------|
| `src/commands/rename/rename.ts` | 在 `call` 函数中调用，当用户未提供名称时自动生成 |

## 依赖与外部交互

### 外部 API 依赖

- **Anthropic Haiku 模型**: 通过 `queryHaiku` 调用，使用轻量级模型进行快速文本生成
- **模型特性**: 
  - 快速响应（相比 Sonnet/Opus）
  - 成本低
  - 适合简单文本生成任务

### 错误处理策略

```typescript
try {
  // API 调用
} catch (error) {
  // 使用 logForDebugging 而非 logError
  // 原因：此函数每第3条桥接消息自动调用（initReplBridge.ts）
  // 如果使用 logError，错误会充斥错误日志文件
  logForDebugging(`generateSessionName failed: ${errorMessage(error)}`, {
    level: 'error',
  })
  return null
}
```

### 响应验证流程

1. 提取响应文本内容
2. 安全解析 JSON
3. 类型守卫验证：
   - 是否为对象
   - 是否包含 `name` 字段
   - `name` 是否为字符串

## 风险、边界与改进建议

### 已知风险

1. **网络依赖风险**
   - 生成名称依赖外部 API，网络故障时降级为 null
   - 用户需手动提供名称

2. **提示词注入风险**
   - 对话内容直接作为用户提示词传入
   - 需确保 `extractConversationText` 已做适当过滤

3. **自动调用频率**
   - 注释说明每第3条桥接消息自动调用
   - 高频调用可能导致 API 限流

### 边界情况

| 场景 | 处理行为 |
|------|---------|
| 对话内容为空 | 返回 `null` |
| API 超时 | 返回 `null`，记录调试日志 |
| API 限流 | 返回 `null`，记录调试日志 |
| 网络错误 | 返回 `null`，记录调试日志 |
| JSON 解析失败 | 返回 `null` |
| 响应缺少 name 字段 | 返回 `null` |
| name 字段非字符串 | 返回 `null` |

### 改进建议

1. **缓存机制**
   - 考虑对相同对话内容的结果进行短期缓存
   - 避免重复调用 API 生成相同名称

2. **重试机制**
   - 当前实现无重试逻辑
   - 可考虑对瞬态网络错误添加有限重试

3. **提示词优化**
   - 当前提示词为硬编码英文
   - 可考虑根据用户语言偏好本地化

4. **可观测性**
   - 当前仅记录调试日志
   - 可考虑添加指标统计生成成功/失败率

5. **降级策略**
   - 当前完全依赖 AI 生成
   - 可考虑基于规则的降级（如提取第一个用户消息的前几个词）
