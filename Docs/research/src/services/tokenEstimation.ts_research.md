# tokenEstimation.ts 研究文档

## 场景与职责

`tokenEstimation.ts` 是 Claude Code 的 Token 计算服务模块，负责为对话上下文提供精确的 Token 计数和估算能力。该模块在以下场景发挥关键作用：

1. **上下文窗口管理**：在自动压缩（auto-compact）和会话记忆（session memory）功能中，需要准确测量当前上下文大小以判断是否达到阈值
2. **成本估算**：为用户提供 API 调用成本的预估依据
3. **Bedrock 兼容性**：为 AWS Bedrock 用户提供 Token 计数能力（Bedrock SDK 不原生支持 countTokens）
4. **工具结果大小检查**：在工具结果返回前估算其 Token 占用，防止超大结果意外进入对话

## 功能点目的

### 1. API 精确计数 (`countTokensWithAPI` / `countMessagesTokensWithAPI`)
使用 Anthropic API 的 `countTokens` 端点获取精确的 Token 计数，支持：
- 多 Provider 适配（First Party、Vertex、Bedrock）
- Thinking 块处理（自动启用 thinking 模式以正确计数含 thinking 的消息）
- Tool Search Beta 字段清理（移除仅在该 Beta 下有效的字段）

### 2. Haiku 降级计数 (`countTokensViaHaikuFallback`)
当 API 计数不可用时（如网络问题），使用轻量级 Haiku 模型进行计数：
- 优先使用 Haiku 4.5（支持 thinking 块）
- Vertex Global 区域和含 thinking 的 Bedrock 场景降级到 Sonnet
- 自动清理 tool search 相关字段

### 3. 粗略估算 (`roughTokenCountEstimation` 系列)
基于字符长度的快速估算（默认 4 字节/Token）：
- 针对 JSON 文件优化（2 字节/Token，因 JSON 符号密集）
- 支持消息、附件、内容块的多层级估算
- 图片/文档使用保守估计（2000 tokens，与 microCompact 一致）

### 4. Bedrock Token 计数 (`countTokensWithBedrock`)
通过 AWS SDK 的 `CountTokensCommand` 实现 Bedrock 的 Token 计数：
- 动态导入 AWS SDK 以延迟加载（~279KB）
- 处理推理配置文件（inference profile）到基础模型的映射
- 支持 thinking 预算配置

## 具体技术实现

### 关键数据结构

```typescript
// Thinking 计数的最小配置
const TOKEN_COUNT_THINKING_BUDGET = 1024
const TOKEN_COUNT_MAX_TOKENS = 2048

// 文件类型到字节/Token 比的映射
function bytesPerTokenForFileType(fileExtension: string): number {
  switch (fileExtension) {
    case 'json':
    case 'jsonl':
    case 'jsonc':
      return 2  // JSON 符号密集
    default:
      return 4  // 默认比例
  }
}
```

### 关键流程

#### API Token 计数流程
```
countMessagesTokensWithAPI
├── 检查消息是否包含 thinking 块 (hasThinkingBlocks)
├── 根据 Provider 分支：
│   ├── Bedrock: 调用 countTokensWithBedrock
│   └── 其他: 使用 Anthropic SDK countTokens
├── 过滤 Vertex 不支持的 Beta 头
├── 构造请求（含 thinking 配置如需要）
└── 返回 input_tokens 或 null（失败时）
```

#### Tool Search 字段清理流程
```
stripToolSearchFieldsFromMessages
├── 遍历每条消息
├── 对 tool_use 块：移除 caller 字段
├── 对 tool_result 块：过滤掉 tool_reference 内容
└── 返回清理后的消息数组
```

#### 内容块 Token 估算
```
roughTokenCountEstimationForBlock
├── 字符串: 直接按长度估算
├── text 块: 估算 text 字段
├── image/document 块: 返回 2000（保守估计）
├── tool_result: 递归估算 content
├── tool_use: 估算 name + JSON.stringify(input)
├── thinking: 估算 thinking 字段
├── redacted_thinking: 估算 data 字段
└── 其他: JSON.stringify 后估算
```

### Bedrock CountTokens 实现

```typescript
async function countTokensWithBedrock({
  model,
  messages,
  tools,
  betas,
  containsThinking,
}): Promise<number | null> {
  // 1. 创建 BedrockRuntimeClient
  // 2. 将推理配置文件映射到基础模型 ID
  // 3. 构造 anthropic_version 请求体
  // 4. 使用 CountTokensCommand 发送请求
  // 5. 返回 inputTokens
}
```

## 关键代码路径与文件引用

### 核心导出函数

| 函数 | 路径 | 用途 |
|------|------|------|
| `countTokensWithAPI` | line 124-138 | 单条内容计数 |
| `countMessagesTokensWithAPI` | line 140-201 | 消息数组计数 |
| `countTokensViaHaikuFallback` | line 251-325 | Haiku 降级计数 |
| `roughTokenCountEstimation` | line 203-208 | 基础字符估算 |
| `roughTokenCountEstimationForFileType` | line 234-242 | 文件类型感知估算 |
| `roughTokenCountEstimationForMessages` | line 327-339 | 消息数组估算 |

### 依赖文件

| 文件 | 用途 |
|------|------|
| `src/utils/model/bedrock.ts` | Bedrock 客户端创建、推理配置文件处理 |
| `src/utils/model/model.ts` | 模型选择（getMainLoopModel、getSmallFastModel 等） |
| `src/utils/betas.ts` | Beta 头管理（getModelBetas） |
| `src/constants/betas.ts` | VERTEX_COUNT_TOKENS_ALLOWED_BETAS 常量 |
| `src/services/api/client.ts` | getAnthropicClient |
| `src/services/vcr.ts` | withTokenCountVCR（测试夹具） |
| `src/utils/messages.ts` | normalizeAttachmentForAPI |
| `src/utils/toolSearch.ts` | isToolReferenceBlock |

### 调用方

| 文件 | 用途 |
|------|------|
| `src/utils/tokens.ts` | tokenCountWithEstimation 使用 roughTokenCountEstimationForMessages |
| `src/services/compact/microCompact.ts` | calculateToolResultTokens 使用 roughTokenCountEstimationForFileType |
| `src/services/compact/compact.ts` | 上下文压缩 Token 计算 |
| `src/utils/contextAnalysis.ts` | 上下文分析 |
| `src/utils/mcpValidation.ts` | MCP 工具验证 |
| `src/tools/FileReadTool/FileReadTool.ts` | 文件读取前的 Token 预估 |

## 依赖与外部交互

### 外部 API/SDK

1. **Anthropic SDK** (`@anthropic-ai/sdk`)
   - `anthropic.beta.messages.countTokens()` - 精确计数端点
   - 支持 Beta 头和 thinking 配置

2. **AWS SDK** (`@aws-sdk/client-bedrock-runtime`)
   - `CountTokensCommand` - Bedrock Token 计数
   - 动态导入以延迟加载（约 279KB）

3. **Vertex AI**
   - 通过 Anthropic SDK 的 Vertex 客户端
   - 需要过滤特定 Beta 头（VERTEX_COUNT_TOKENS_ALLOWED_BETAS）

### 环境变量

| 变量 | 用途 |
|------|------|
| `CLAUDE_CODE_USE_BEDROCK` | 启用 Bedrock 路径 |
| `CLAUDE_CODE_USE_VERTEX` | 启用 Vertex 路径 |
| `CLAUDE_CODE_USE_VERTEX_GLOBAL` | Vertex Global 区域标志 |
| `ANTHROPIC_SMALL_FAST_MODEL` | 自定义快速模型 |

## 风险、边界与改进建议

### 已知风险

1. **Bedrock CountTokens 限制**
   - Bedrock SDK 返回 `{ Output: { __type: 'UnknownOperationException' } }` 而非抛出错误
   - 代码中需要特殊处理这种响应（line 191-193）

2. **Thinking 块计数复杂性**
   - 需要启用 thinking 模式才能正确计数含 thinking 的消息
   - 不同模型对 thinking 的支持不同（Haiku 3.5 不支持，4.5 支持）
   - 需要复杂的降级逻辑（line 258-277）

3. **Vertex Beta 头限制**
   - 某些 Beta 头（如 web-search）会导致 400 错误
   - 需要过滤允许列表（VERTEX_COUNT_TOKENS_ALLOWED_BETAS）

4. **图片/文档 Token 估算不准确**
   - 使用固定的 2000 tokens 估计（实际取决于尺寸）
   - 可能导致自动压缩触发过早或过晚

### 边界条件

1. **空内容处理**
   - API 不接受空消息，空内容直接返回 0（line 127-130）

2. **仅工具无消息场景**
   - 需要插入虚拟消息 `'foo'` 以获取准确的工具 Token 计数（line 177）

3. **VCR 测试模式**
   - 通过 `withTokenCountVCR` 包装实现测试夹具缓存
   - 输入被脱水（dehydrate）以消除路径/UUID 差异

### 改进建议

1. **缓存优化**
   - Token 计数结果可以按消息内容哈希缓存，减少重复 API 调用
   - 当前仅通过 VCR 在测试模式下缓存

2. **更准确的图片 Token 估算**
   - 可以基于实际图片尺寸计算：`(width * height) / 750`
   - 需要访问图片元数据（当前仅基于文件类型）

3. **Bedrock CountTokens 可用性检测**
   - 当前依赖错误响应检测，可以预先检查端点可用性

4. **并发控制**
   - 大量消息的 Token 计数可能触发 API 限流
   - 可以添加批量请求或客户端限流

5. **监控与可观测性**
   - 添加 Token 计数成功率、延迟的指标上报
   - 当前仅通过 logError 记录失败
