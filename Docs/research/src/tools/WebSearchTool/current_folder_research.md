# WebSearchTool 深度研究文档

## 1. 场景与职责

### 1.1 核心定位
WebSearchTool 是 Claude Code CLI 的内置工具，允许 Claude 在对话中执行网络搜索，获取最新信息以补充其知识库。该工具通过 Anthropic API 的 `web_search_20250305` 原生搜索能力实现，为用户提供实时、准确的网络信息检索服务。

### 1.2 使用场景
- **当前事件查询**：获取知识截止日期后的最新新闻和事件
- **技术文档检索**：搜索最新的 API 文档、库版本信息
- **事实核实**：验证特定声明或获取最新数据
- **研究辅助**：为复杂问题收集多源信息

### 1.3 使用限制
- **地域限制**：仅在美国可用（API 端限制）
- **模型限制**：
  - First Party (Anthropic API)：所有模型支持
  - Vertex AI：仅 Claude 4.0+ 模型（opus-4、sonnet-4、haiku-4）
  - Foundry：所有模型支持
- **调用次数限制**：单次工具调用最多 8 次搜索（硬编码限制）

---

## 2. 功能点目的

### 2.1 主要功能

| 功能 | 描述 | 实现文件 |
|------|------|----------|
| 网络搜索 | 执行搜索查询并返回结果 | `WebSearchTool.ts` |
| 域名过滤 | 支持允许/阻止特定域名 | `WebSearchTool.ts` |
| 进度反馈 | 实时显示搜索进度和结果计数 | `UI.tsx` |
| 结果格式化 | 将搜索结果格式化为 Markdown 链接 | `WebSearchTool.ts` |
| 来源引用 | 强制要求模型在回复中包含来源 | `prompt.ts` |

### 2.2 输入参数

```typescript
// src/tools/WebSearchTool/WebSearchTool.ts
{
  query: string;              // 搜索查询（最少 2 个字符）
  allowed_domains?: string[]; // 仅包含这些域名的结果
  blocked_domains?: string[]; // 排除这些域名的结果
}
```

**约束条件**：
- `query` 必须至少 2 个字符
- 不能同时指定 `allowed_domains` 和 `blocked_domains`

### 2.3 输出结构

```typescript
{
  query: string;              // 执行的搜索查询
  results: (SearchResult | string)[];  // 搜索结果或文本说明
  durationSeconds: number;    // 搜索耗时（秒）
}

// SearchResult 结构
{
  tool_use_id: string;
  content: Array<{ title: string; url: string }>;
}
```

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 工具调用流程

```
┌─────────────────────────────────────────────────────────────────┐
│  用户请求搜索                                                    │
└──────────────────────┬──────────────────────────────────────────┘
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│  WebSearchTool.call()                                            │
│  ├── 创建用户消息: "Perform a web search for the query: {query}" │
│  ├── 构建工具 Schema (web_search_20250305)                       │
│  └── 调用 queryModelWithStreaming()                              │
└──────────────────────┬──────────────────────────────────────────┘
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│  Anthropic API 处理                                              │
│  ├── 模型生成搜索查询 (server_tool_use)                          │
│  ├── 执行网络搜索                                                │
│  └── 返回搜索结果 (web_search_tool_result)                       │
└──────────────────────┬──────────────────────────────────────────┘
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│  结果处理                                                        │
│  ├── 解析 content blocks                                         │
│  ├── 提取搜索结果和文本                                          │
│  └── 格式化为 Output 对象                                        │
└─────────────────────────────────────────────────────────────────┘
```

#### 3.1.2 进度更新流程

```typescript
// 在流式响应中跟踪进度
for await (const event of queryStream) {
  // 1. 跟踪 server_tool_use 开始
  if (event.type === 'content_block_start' && 
      contentBlock.type === 'server_tool_use') {
    currentToolUseId = contentBlock.id;
  }
  
  // 2. 从 input_json_delta 提取查询文本
  if (event.type === 'content_block_delta' && 
      delta.type === 'input_json_delta') {
    // 解析 partial_json 提取 query 字段
    // 发送 query_update 进度
  }
  
  // 3. 搜索结果返回时
  if (event.type === 'content_block_start' && 
      contentBlock.type === 'web_search_tool_result') {
    // 发送 search_results_received 进度
  }
}
```

### 3.2 数据结构

#### 3.2.1 进度类型定义

```typescript
// src/types/tools.js (通过 Tool.ts 导入)
type WebSearchProgress = 
  | { type: 'query_update'; query: string }
  | { type: 'search_results_received'; resultCount: number; query: string };
```

#### 3.2.2 API Schema 定义

```typescript
// Anthropic SDK: BetaWebSearchTool20250305
{
  type: 'web_search_20250305',
  name: 'web_search',
  allowed_domains?: string[],
  blocked_domains?: string[],
  max_uses: 8  // 硬编码限制
}
```

### 3.3 关键算法

#### 3.3.1 结果解析算法

```typescript
// makeOutputFromSearchResponse - 解析 API 返回的 content blocks
function makeOutputFromSearchResponse(
  result: BetaContentBlock[],
  query: string,
  durationSeconds: number
): Output {
  const results: (SearchResult | string)[] = [];
  let textAcc = '';
  let inText = true;

  for (const block of result) {
    switch (block.type) {
      case 'server_tool_use':
        // 切换状态，保存累积的文本
        if (inText && textAcc.trim()) {
          results.push(textAcc.trim());
        }
        inText = false;
        textAcc = '';
        break;
        
      case 'web_search_tool_result':
        // 处理错误或成功结果
        if (!Array.isArray(block.content)) {
          results.push(`Web search error: ${block.content.error_code}`);
        } else {
          results.push({
            tool_use_id: block.tool_use_id,
            content: block.content.map(r => ({ title: r.title, url: r.url }))
          });
        }
        break;
        
      case 'text':
        // 累积文本内容
        if (inText) textAcc += block.text;
        else { inText = true; textAcc = block.text; }
        break;
    }
  }
  
  return { query, results, durationSeconds };
}
```

#### 3.3.2 部分 JSON 解析

```typescript
// 从 input_json_delta 中提取 query 字段
const queryMatch = currentToolUseJson.match(/"query"\s*:\s*"((?:[^"\\]|\\.)*)"/);
if (queryMatch && queryMatch[1]) {
  const query = jsonParse('"' + queryMatch[1] + '"');
  // 发送进度更新...
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件

| 文件 | 职责 | 关键导出 |
|------|------|----------|
| `src/tools/WebSearchTool/WebSearchTool.ts` | 工具主逻辑 | `WebSearchTool`, `Output`, `SearchResult` |
| `src/tools/WebSearchTool/UI.tsx` | UI 渲染 | `renderToolUseMessage`, `renderToolResultMessage`, `renderToolUseProgressMessage` |
| `src/tools/WebSearchTool/prompt.ts` | 工具提示词 | `getWebSearchPrompt()`, `WEB_SEARCH_TOOL_NAME` |

### 4.2 依赖文件

| 文件 | 用途 |
|------|------|
| `src/Tool.ts` | `Tool` 类型定义，`buildTool()` 工厂函数 |
| `src/tools.ts` | 工具注册，`getAllBaseTools()` |
| `src/constants/tools.ts` | 工具名称常量，`ASYNC_AGENT_ALLOWED_TOOLS` |
| `src/services/api/claude.ts` | `queryModelWithStreaming()` API 调用 |
| `src/utils/betas.ts` | Web Search Beta 头管理 |
| `src/constants/betas.ts` | `WEB_SEARCH_BETA_HEADER` |

### 4.3 代码调用链

```
工具注册:
src/tools.ts:209 ──> WebSearchTool 实例注册到工具列表

工具调用:
src/tools/WebSearchTool/WebSearchTool.ts:254 call()
  ├── queryModelWithStreaming() (line 268)
  │     └── src/services/api/claude.ts:752
  └── makeOutputFromSearchResponse() (line 394)

UI 渲染:
src/tools/WebSearchTool/UI.tsx
  ├── renderToolUseMessage() (line 25)
  ├── renderToolUseProgressMessage() (line 55)
  └── renderToolResultMessage() (line 79)
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

#### 5.1.1 Anthropic SDK
```typescript
import type {
  BetaContentBlock,
  BetaWebSearchTool20250305,
} from '@anthropic-ai/sdk/resources/beta/messages/messages.mjs'
```

#### 5.1.2 内部服务

| 服务 | 用途 |
|------|------|
| `queryModelWithStreaming` | 流式 API 调用 |
| `getFeatureValue_CACHED_MAY_BE_STALE` | GrowthBook 特性开关 |
| `getMainLoopModel` / `getSmallFastModel` | 模型选择 |
| `getAPIProvider` | 检测 API 提供商 |

### 5.2 特性开关

| 特性 | 环境变量/GrowthBook | 用途 |
|------|---------------------|------|
| `tengu_plum_vx3` | GrowthBook | 使用 Haiku 模型执行搜索以降低成本 |
| Web Search Beta | `WEB_SEARCH_BETA_HEADER` | Vertex AI 启用搜索功能 |

### 5.3 模型支持矩阵

| 提供商 | 支持模型 | Beta 头 |
|--------|----------|---------|
| First Party | 全部 | 不需要 |
| Vertex | Claude 4.0+ | `web-search-2025-03-05` |
| Foundry | 全部 | 不需要 |
| Bedrock | 不支持 | - |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 地域限制风险
- **风险**：仅在美国可用，国际用户可能遇到功能不可用
- **位置**：`prompt.ts:28` - "Web search is only available in the US"

#### 6.1.2 模型兼容性风险
- **风险**：不同提供商的模型支持不一致
- **缓解**：`isEnabled()` 方法动态检测支持情况

#### 6.1.3 搜索次数限制
- **风险**：硬编码 8 次搜索限制可能不足以完成复杂研究
- **位置**：`WebSearchTool.ts:82` - `max_uses: 8`

#### 6.1.4 部分 JSON 解析脆弱性
- **风险**：使用正则表达式解析部分 JSON 可能失败
- **位置**：`WebSearchTool.ts:333-339`
- **代码**：
  ```typescript
  const queryMatch = currentToolUseJson.match(/"query"\s*:\s*"((?:[^"\\]|\\.)*)"/);
  ```

### 6.2 边界条件

| 边界条件 | 处理 | 位置 |
|----------|------|------|
| 空查询 | `validateInput` 返回错误 | line 237-243 |
| 同时指定允许/阻止域名 | 返回验证错误 | line 244-251 |
| API 返回错误 | 记录错误并继续 | line 117-122 |
| 结果为空 | 显示 "No links found" | `mapToolResultToToolResultBlockParam` |

### 6.3 改进建议

#### 6.3.1 高优先级

1. **增强错误处理**
   - 当前仅记录错误代码，应提供更详细的错误信息给用户
   - 建议添加重试机制处理临时性搜索失败

2. **国际化支持**
   - 解除地域限制或提供清晰的错误提示
   - 支持多语言搜索结果

3. **配置化搜索限制**
   - 将 `max_uses: 8` 改为可配置参数
   - 允许用户根据需求调整搜索深度

#### 6.3.2 中优先级

4. **改进进度跟踪**
   - 当前仅显示查询更新和结果计数
   - 可添加搜索耗时预估、来源域名显示等

5. **结果缓存**
   - 相同查询在短时间内可复用结果
   - 减少 API 调用成本和延迟

6. **搜索结果排序**
   - 允许按相关性、时间、域名权威度排序
   - 提供更精准的信息检索

#### 6.3.3 低优先级

7. **批量搜索优化**
   - 支持并行执行多个独立搜索
   - 减少总体等待时间

8. **搜索历史记录**
   - 保存搜索历史供用户参考
   - 支持搜索结果的导出和分享

### 6.4 测试建议

| 测试场景 | 预期行为 |
|----------|----------|
| 空查询 | 返回验证错误 |
| 同时指定 allowed_domains 和 blocked_domains | 返回验证错误 |
| API 返回错误 | 记录错误，结果中包含错误信息 |
| 8 次以上搜索 | API 层限制，工具端正常处理 |
| 部分 JSON 解析失败 | 静默忽略，不中断流程 |
| 地域限制 | 根据 API 响应处理 |

---

## 7. 附录

### 7.1 工具元数据

| 属性 | 值 |
|------|-----|
| 工具名称 | `WebSearch` |
| 用户显示名称 | `Web Search` |
| 搜索提示 | `search the web for current information` |
| 最大结果大小 | 100,000 字符 |
| 是否延迟加载 | 是 (`shouldDefer: true`) |
| 并发安全 | 是 (`isConcurrencySafe: true`) |
| 只读工具 | 是 (`isReadOnly: true`) |

### 7.2 相关常量

```typescript
// src/tools/WebSearchTool/prompt.ts
export const WEB_SEARCH_TOOL_NAME = 'WebSearch';

// src/constants/betas.ts
export const WEB_SEARCH_BETA_HEADER = 'web-search-2025-03-05';
```

### 7.3 异步代理支持

WebSearchTool 被列入 `ASYNC_AGENT_ALLOWED_TOOLS`，允许在异步代理中使用：

```typescript
// src/constants/tools.ts:55-71
export const ASYNC_AGENT_ALLOWED_TOOLS = new Set([
  FILE_READ_TOOL_NAME,
  WEB_SEARCH_TOOL_NAME,  // <-- 允许异步代理使用
  // ...
]);
```

### 7.4 微压缩支持

WebSearchTool 结果被纳入微压缩范围，可在上下文压力时清理：

```typescript
// src/services/compact/microCompact.ts:41-50
const COMPACTABLE_TOOLS = new Set<string>([
  // ...
  WEB_SEARCH_TOOL_NAME,
  // ...
]);
```
