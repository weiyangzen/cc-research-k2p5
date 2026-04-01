# ToolSearchTool 深度研究文档

## 1. 场景与职责

### 1.1 核心定位
ToolSearchTool 是 Claude Code 的**动态工具加载系统**的核心组件，解决 MCP (Model Context Protocol) 工具数量过多导致的上下文窗口溢出问题。

### 1.2 解决的问题
- **工具数量爆炸**：MCP 服务器可提供数十甚至上百个工具，全部预声明会占满上下文窗口
- **上下文效率**：大多数工具在单次对话中不会被使用，预加载造成 token 浪费
- **动态发现**：允许模型按需发现并加载工具，而非一次性加载全部

### 1.3 使用场景
| 场景 | 说明 |
|------|------|
| MCP 工具发现 | 用户连接了 GitHub、Slack 等 MCP 服务器，工具通过 ToolSearch 按需加载 |
| 延迟加载内置工具 | 标记为 `shouldDefer: true` 的内置工具（如特定功能工具） |
| 子代理工具过滤 | 异步代理通过 ToolSearch 获取可用工具子集 |
| 工具搜索提示 | 模型通过关键词搜索找到需要的工具 |

### 1.4 启用条件
工具搜索功能通过环境变量 `ENABLE_TOOL_SEARCH` 控制：
- `true` / `auto:0`：始终启用
- `auto` / `auto:N`（1-99）：当延迟工具 token 数超过上下文窗口 N% 时启用
- `false` / `auto:100`：禁用（标准模式）
- 未设置：默认启用（`tst` 模式）

---

## 2. 功能点目的

### 2.1 核心功能

#### 2.1.1 工具选择查询 (`select:` 前缀)
- **目的**：直接通过工具名选择并加载工具
- **格式**：`select:ToolName` 或 `select:ToolA,ToolB,ToolC`（多选）
- **流程**：解析工具名 → 验证存在性 → 返回工具引用

#### 2.1.2 关键词搜索
- **目的**：通过自然语言关键词发现相关工具
- **匹配维度**：
  - 工具名（精确匹配、部分匹配）
  - 工具描述（词边界匹配）
  - `searchHint`（工具定义中的人工标注）
- **评分机制**：加权评分系统，MCP 工具名部分匹配权重更高（12分 vs 10分）

#### 2.1.3 必需词过滤 (`+` 前缀)
- **目的**：强制要求某些关键词必须出现在结果中
- **格式**：`+required optional1 optional2`
- **实现**：先过滤出包含所有必需词的工具，再按可选词评分排序

### 2.2 辅助功能

#### 2.2.1 缓存管理
- **描述缓存**：使用 `lodash.memoize` 缓存工具描述，避免重复计算
- **缓存失效**：当延迟工具集合变化时自动清除缓存
- **手动清除**：`clearToolSearchDescriptionCache()` 函数供 `/clear` 命令调用

#### 2.2.2 MCP 服务器状态提示
- 当搜索无结果但存在正在连接的 MCP 服务器时，返回 `pending_mcp_servers` 提示

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 输入/输出 Schema
```typescript
// 输入
{
  query: string;        // 查询字符串
  max_results: number;  // 最大返回结果数（默认 5）
}

// 输出
{
  matches: string[];           // 匹配的工具名列表
  query: string;               // 原始查询
  total_deferred_tools: number; // 延迟工具总数
  pending_mcp_servers?: string[]; // 正在连接的服务器
}
```

#### 3.1.2 工具名解析结果
```typescript
{
  parts: string[];    // 分割后的名称部分
  full: string;       // 完整名称（小写）
  isMcp: boolean;     // 是否为 MCP 工具（mcp__ 前缀）
}
```

### 3.2 关键流程

#### 3.2.1 工具延迟判定流程 (`isDeferredTool`)
```
工具 → alwaysLoad? → 是 → 不延迟
     ↓ 否
     isMcp? → 是 → 延迟
     ↓ 否
     name === TOOL_SEARCH_TOOL_NAME? → 是 → 不延迟
     ↓ 否
     name === AGENT_TOOL_NAME && FORK_SUBAGENT? → 检查 forkSubagent
     ↓
     name === BRIEF_TOOL_NAME? → 是 → 不延迟
     ↓
     shouldDefer === true? → 是 → 延迟
     ↓ 否 → 不延迟
```

**判定规则优先级**（代码位置：`src/tools/ToolSearchTool/prompt.ts:62-108`）：
1. `alwaysLoad: true` → 不延迟（最高优先级，MCP 工具可通过 `_meta['anthropic/alwaysLoad']` 设置）
2. `isMcp: true` → 延迟（MCP 工具默认延迟）
3. `name === 'ToolSearch'` → 不延迟（工具搜索本身必须立即可用）
4. `name === 'Agent'` + `FORK_SUBAGENT` 特性 → 检查 forkSubagent 状态
5. `name === 'Brief'` → 不延迟（主要通信渠道）
6. `shouldDefer: true` → 延迟

#### 3.2.2 搜索执行流程
```
call(input) 
  ↓
获取延迟工具列表 → 检查缓存失效
  ↓
解析查询 → select: 前缀? → 执行直接选择
  ↓ 否
关键词搜索 → 精确匹配检查 → MCP 前缀匹配 → 评分排序
  ↓
构建结果 → 记录分析事件 → 返回
```

#### 3.2.3 关键词搜索评分算法
```typescript
// 评分权重（代码位置：ToolSearchTool.ts:266-291）
for (const term of allScoringTerms) {
  // 1. 名称部分精确匹配
  if (parsed.parts.includes(term)) {
    score += parsed.isMcp ? 12 : 10;
  }
  // 2. 名称部分包含匹配
  else if (parsed.parts.some(part => part.includes(term))) {
    score += parsed.isMcp ? 6 : 5;
  }
  // 3. 完整名称包含
  if (parsed.full.includes(term) && score === 0) {
    score += 3;
  }
  // 4. searchHint 匹配（人工标注的能力短语）
  if (hintNormalized && pattern.test(hintNormalized)) {
    score += 4;
  }
  // 5. 描述匹配（词边界检查）
  if (pattern.test(descNormalized)) {
    score += 2;
  }
}
```

### 3.3 协议与 API 交互

#### 3.3.1 Beta Header
工具搜索需要特定的 beta header 才能正常工作：
- **1P/Foundry**: `advanced-tool-use-2025-11-20`
- **Vertex/Bedrock**: `tool-search-tool-2025-10-19`

#### 3.3.2 defer_loading 标记
当工具被延迟时，API schema 会添加 `defer_loading: true`：
```typescript
// src/utils/api.ts:224-226
if (options.deferLoading) {
  schema.defer_loading = true;
}
```

#### 3.3.3 tool_reference 返回格式
ToolSearchTool 返回特殊的 `tool_reference` 内容块：
```typescript
// ToolSearchTool.ts:462-469
return {
  type: 'tool_result',
  tool_use_id: toolUseID,
  content: content.matches.map(name => ({
    type: 'tool_reference',
    tool_name: name,
  })),
};
```

### 3.4 关键工具函数

| 函数 | 位置 | 作用 |
|------|------|------|
| `isDeferredTool` | `prompt.ts` | 判定工具是否应延迟加载 |
| `isToolSearchEnabled` | `toolSearch.ts` | 完整检查工具搜索是否启用（含阈值计算） |
| `isToolSearchEnabledOptimistic` | `toolSearch.ts` | 乐观检查（用于工具列表构建） |
| `extractDiscoveredToolNames` | `toolSearch.ts` | 从消息历史提取已发现工具 |
| `getDeferredToolsDelta` | `toolSearch.ts` | 计算延迟工具集合的变化 |
| `searchToolsWithKeywords` | `ToolSearchTool.ts` | 关键词搜索核心实现 |
| `parseToolName` | `ToolSearchTool.ts` | 解析工具名为可搜索部分 |
| `compileTermPatterns` | `ToolSearchTool.ts` | 预编译搜索词的正则表达式 |

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件

```
src/tools/ToolSearchTool/
├── ToolSearchTool.ts    # 主工具实现（471行）
├── prompt.ts            # 延迟判定逻辑 + Prompt 生成（121行）
└── constants.ts         # 工具名常量（1行）
```

### 4.2 调用方文件

```
src/
├── tools.ts                    # 注册 ToolSearchTool 到基础工具列表
├── constants/tools.ts          # ASYNC_AGENT_ALLOWED_TOOLS 包含 ToolSearch
├── services/api/claude.ts      # API 调用时过滤延迟工具（1120-1177行）
├── services/tools/toolExecution.ts  # 工具执行时检查 schema 是否已发送（578-597行）
├── utils/toolSearch.ts         # 工具搜索工具函数（756行）
├── utils/attachments.ts        # deferred_tools_delta 附件生成（1455-1475行）
├── utils/analyzeContext.ts     # 上下文分析时的延迟工具统计
└── commands/clear/caches.ts    # /clear 时清除描述缓存
```

### 4.3 关键代码路径详解

#### 路径 1：工具注册
```
src/tools.ts:249
  ↓ isToolSearchEnabledOptimistic() 为 true
  ↓ ToolSearchTool 加入 getAllBaseTools()
```

#### 路径 2：API 请求时的工具过滤
```
src/services/api/claude.ts:1120-1177
  ↓ isToolSearchEnabled() 检查模型支持、阈值等
  ↓ 构建 deferredToolNames Set
  ↓ extractDiscoveredToolNames() 从历史提取已发现工具
  ↓ 过滤：非延迟工具保留 + 已发现延迟工具保留 + ToolSearchTool 保留
  ↓ toolToAPISchema() 添加 defer_loading 标记
```

#### 路径 3：工具执行时的 schema 检查
```
src/services/tools/toolExecution.ts:578-597
  ↓ buildSchemaNotSentHint()
  ↓ 检查工具是否为延迟工具且未被发现
  ↓ 返回提示："Load the tool first: call ToolSearch with query 'select:ToolName'"
```

#### 路径 4：延迟工具变化通知
```
src/utils/attachments.ts:836-849
  ↓ getDeferredToolsDeltaAttachment()
  ↓ isDeferredToolsDeltaEnabled() 检查（ant 用户或 tengu_glacier_2xr 特性）
  ↓ getDeferredToolsDelta() 计算变化
  ↓ 生成 deferred_tools_delta 附件
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖

| 模块 | 用途 |
|------|------|
| `src/Tool.ts` | Tool 类型定义、buildTool 工厂函数、findToolByName |
| `src/utils/toolSearch.ts` | 工具搜索状态检查、工具发现提取、延迟工具变化检测 |
| `src/utils/api.ts` | toolToAPISchema 转换 |
| `src/services/analytics/index.ts` | 事件日志记录 |
| `src/utils/lazySchema.ts` | 延迟加载 Zod Schema |
| `src/utils/stringUtils.ts` | escapeRegExp 工具 |

### 5.2 外部依赖

| 包 | 用途 |
|---|------|
| `@anthropic-ai/sdk` | ToolResultBlockParam 类型 |
| `zod/v4` | Schema 验证 |
| `lodash-es/memoize` | 描述缓存 |

### 5.3 特性开关依赖

| 特性 | 用途 |
|------|------|
| `FORK_SUBAGENT` | AgentTool 延迟判定 |
| `KAIROS` / `KAIROS_BRIEF` | BriefTool 延迟判定 |
| `tengu_glacier_2xr` | deferred_tools_delta 附件启用 |
| `tengu_tool_search_unsupported_models` | 不支持 tool_reference 的模型列表 |

### 5.4 环境变量交互

| 变量 | 作用 |
|------|------|
| `ENABLE_TOOL_SEARCH` | 主开关：true/auto/auto:N/false |
| `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS` | 禁用所有 beta 功能（包括工具搜索） |
| `ANTHROPIC_BASE_URL` | 影响乐观检查（非官方代理默认禁用） |
| `USER_TYPE=ant` | 启用某些 ant-only 功能 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 代理网关兼容性
**风险**：第三方代理网关（LiteLLM、Cloudflare AI Gateway 等）可能不支持 `tool_reference` 内容块。
**代码处理**：`isToolSearchEnabledOptimistic()` 检查 `ANTHROPIC_BASE_URL`，非官方主机默认禁用，但用户可通过设置 `ENABLE_TOOL_SEARCH` 显式启用。
**位置**：`src/utils/toolSearch.ts:299-311`

#### 6.1.2 模型兼容性
**风险**：Haiku 等旧模型不支持 `tool_reference`。
**代码处理**：`modelSupportsToolReference()` 检查模型名是否匹配不支持的模式列表。
**位置**：`src/utils/toolSearch.ts:239-252`

#### 6.1.3 缓存失效延迟
**风险**：MCP 服务器动态连接/断开时，描述缓存可能短暂不一致。
**代码处理**：`maybeInvalidateCache()` 比较延迟工具名称集合的缓存键，变化时清除缓存。
**位置**：`src/tools/ToolSearchTool/ToolSearchTool.ts:91-100`

### 6.2 边界情况

#### 6.2.1 工具名大小写敏感
- 直接选择（`select:`）不区分大小写
- 关键词搜索全部转为小写处理

#### 6.2.2 MCP 工具名解析
- MCP 工具名格式：`mcp__server__action`
- 解析逻辑：去除 `mcp__` 前缀，按 `__` 和 `_` 分割

#### 6.2.3 空延迟工具集合
- 当没有延迟工具且没有待连接 MCP 服务器时，自动禁用工具搜索
- 避免不必要的 ToolSearchTool 开销

### 6.3 改进建议

#### 6.3.1 搜索算法优化
**现状**：简单加权评分，无语义理解
**建议**：
- 引入工具描述的向量嵌入，支持语义相似度搜索
- 添加工具使用频率权重（常用工具优先）
- 支持标签/分类过滤

#### 6.3.2 缓存策略优化
**现状**：全量清除缓存当工具集合变化
**建议**：
- 实现细粒度缓存（按工具名缓存描述）
- 使用 LRU 策略限制缓存大小
- 添加缓存命中率监控

#### 6.3.3 错误处理增强
**现状**：搜索失败仅返回空结果
**建议**：
- 区分"无匹配"和"搜索错误"
- 添加重试机制（针对 MCP 服务器连接中场景）
- 提供更详细的搜索诊断信息

#### 6.3.4 测试覆盖
**现状**：无直接测试文件
**建议**：
- 添加单元测试覆盖搜索评分算法
- 测试各种边界情况（空查询、特殊字符、大小写）
- 集成测试验证完整工具发现流程

#### 6.3.5 可观测性
**现状**：基础的分析事件记录
**建议**：
- 添加搜索延迟指标
- 记录搜索成功率（匹配数/搜索次数）
- 监控缓存命中率和失效频率

### 6.4 相关 Issue/PR 参考

根据代码注释，以下问题与工具搜索相关：
- `github.com/anthropics/claude-code/issues/20031` - 代理网关 beta 功能禁用
- `github.com/anthropics/claude-code/issues/30912` - ANTHROPIC_BASE_URL 代理问题
- `github.com/anthropics/claude-code/issues/31936` / `CC-457` - v2.1.70 defer_loading 回归
- `CC-330` - 代理网关 tool_reference 支持问题
- `inc-4747` - 延迟工具池变化检测扫描问题
