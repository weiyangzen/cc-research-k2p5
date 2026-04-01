# src/services/teamMemorySync/types.ts 研究文档

## 场景与职责

`types.ts` 是 Team Memory Sync 服务的**类型契约层**，负责定义客户端与服务器之间数据交换的全部 Zod Schema 和对应的 TypeScript 类型。其核心职责包括：

1. **API 响应结构标准化**：将后端 API 返回的 JSON 数据约束为严格的结构，防止运行时因字段缺失或类型错误导致同步逻辑异常。
2. **前向兼容**：通过 `lazySchema` 延迟加载和 `.optional()` 标记，兼容旧版服务器部署（如尚未支持 `entryChecksums` 的节点）。
3. **错误结构建模**：专门对 `413 Request Too Large` 的结构化错误体进行建模，使客户端能够从拒绝响应中解析出服务器配置的上限值。
4. **为上层模块提供类型安全**：`index.ts`、`watcher.ts`、`secretScanner.ts` 均从此文件导入类型，确保跨模块调用的类型一致性。

该文件本身**不包含任何运行时逻辑**，是纯粹的声明与校验契约文件。所有 Schema 均基于 `zod/v4` 构建，并通过 `lazySchema` 包装以支持循环引用或延迟初始化场景。

---

## 功能点目的

### 2.1 TeamMemoryContentSchema — 内容载荷契约

**目的**：定义团队记忆的核心存储结构。

```typescript
export const TeamMemoryContentSchema = lazySchema(() =>
  z.object({
    entries: z.record(z.string(), z.string()),
    entryChecksums: z.record(z.string(), z.string()).optional(),
  }),
)
```

- `entries`：扁平的 `Record<相对路径, 文件内容>`。键为相对于团队记忆目录的路径（如 `"MEMORY.md"`、`"patterns/backend.md"`），值为 UTF-8 字符串（通常为 Markdown）。
- `entryChecksums`（可选）：每条目对应的 SHA-256 校验和，格式为 `sha256:<hex>`。该字段由 `anthropic/anthropic#283027` 引入，用于支持增量同步（delta upload）。对旧版服务器保持可选，确保前向兼容。

### 2.2 TeamMemoryDataSchema — 完整 GET 响应契约

**目的**：定义 `GET /api/claude_code/team_memory` 的完整响应体。

```typescript
export const TeamMemoryDataSchema = lazySchema(() =>
  z.object({
    organizationId: z.string(),
    repo: z.string(),
    version: z.number(),
    lastModified: z.string(), // ISO 8601
    checksum: z.string(),     // 全局 ETag，sha256: 前缀
    content: TeamMemoryContentSchema(),
  }),
)
```

- `organizationId` / `repo`：标识数据归属的组织与仓库。
- `version`：服务器端版本号，用于乐观锁。
- `lastModified`：ISO 8601 时间戳，供 UI 展示最后同步时间。
- `checksum`：全局响应校验和，作为 ETag 用于 `If-None-Match`（Pull）和 `If-Match`（Push）。
- `content`：嵌套的内容载荷。

### 2.3 TeamMemoryTooManyEntriesSchema — 结构化 413 错误契约

**目的**：从 `413 Payload Too Large` 响应中安全地提取服务器配置的上限信息。

```typescript
export const TeamMemoryTooManyEntriesSchema = lazySchema(() =>
  z.object({
    error: z.object({
      details: z.object({
        error_code: z.literal('team_memory_too_many_entries'),
        max_entries: z.number().int().positive(),
        received_entries: z.number().int().positive(),
      }),
    }),
  }),
)
```

该 Schema 对应后端 `anthropic/anthropic#293258` 的实现。当推送的条目数超过组织级可调上限（`claude_code_team_memory_limits`）时，服务器返回此结构化错误。客户端解析后可将 `max_entries` 缓存到 `SyncState.serverMaxEntries`，在后续推送中主动截断本地文件列表，避免反复触发 413。

### 2.4 SkippedSecretFile — 被跳过文件元数据

**目的**：记录因包含敏感信息而被排除上传的文件，同时**绝不包含敏感值本身**。

```typescript
export type SkippedSecretFile = {
  path: string
  ruleId: string
  label: string
}
```

- `path`：相对于团队记忆目录的文件路径。
- `ruleId`：gitleaks 规则标识（如 `"github-pat"`），用于聚合分析。
- `label`：人类可读标签（如 `"GitHub PAT"`），用于向用户展示警告信息。

### 2.5 结果类型族 — 统一异步操作返回值

文件定义了 4 个结果类型，覆盖拉取、推送、上传、哈希探测四种操作：

| 类型 | 使用场景 | 关键字段 |
|------|----------|----------|
| `TeamMemorySyncFetchResult` | `fetchTeamMemory` 返回 | `data`, `isEmpty`, `notModified`, `checksum`, `errorType` |
| `TeamMemoryHashesResult` | `fetchTeamMemoryHashes` 返回 | `entryChecksums`, `version`, `checksum` |
| `TeamMemorySyncPushResult` | `pushTeamMemory` 返回 | `filesUploaded`, `conflict`, `skippedSecrets`, `errorType` |
| `TeamMemorySyncUploadResult` | `uploadTeamMemory` 返回 | `conflict`, `serverErrorCode`, `serverMaxEntries`, `serverReceivedEntries` |

所有结果类型均遵循统一的模式：
- `success: boolean` 作为首要判别字段。
- `errorType` 使用字符串字面量联合，便于调用方进行穷尽分支处理。
- 可选的 `httpStatus` 用于日志和遥测。

---

## 具体技术实现

### 3.1 lazySchema 的使用

所有 Schema 均通过 `lazySchema` 包装：

```typescript
import { lazySchema } from '../../utils/lazySchema.js'
```

`lazySchema` 是一个工厂函数包装器，它将 Schema 的构造延迟到首次调用时。这在以下场景中至关重要：
- 避免模块顶层初始化时因 `zod` 树构建导致的循环依赖问题。
- 减少冷启动时的静态开销（虽然对简单对象影响微小，但项目统一遵循此模式）。

调用方式为 `TeamMemoryDataSchema()`（带括号），返回实际的 `z.ZodObject` 实例，随后可链式调用 `.safeParse()`、`.parse()` 等方法。

### 3.2 类型推断

`TeamMemoryData` 类型通过 `z.infer` 从延迟工厂返回的类型中提取：

```typescript
export type TeamMemoryData = z.infer<ReturnType<typeof TeamMemoryDataSchema>>
```

注意这里使用了 `ReturnType<typeof TeamMemoryDataSchema>` 而非直接传入 Schema 常量，这是因为 `TeamMemoryDataSchema` 本身是一个返回 Schema 的函数。

### 3.3 前向兼容设计

`entryChecksums` 标记为 `.optional()`，使得旧版服务器（未部署 `#283027`）的响应仍可通过校验。`index.ts` 中的消费逻辑会显式检查该字段是否存在：

```typescript
if (responseChecksums) {
  for (const [key, hash] of Object.entries(responseChecksums)) {
    state.serverChecksums.set(key, hash)
  }
} else {
  // 降级为全量推送
}
```

### 3.4 错误码联合类型

`serverErrorCode` 当前仅包含一个字面量：

```typescript
serverErrorCode?: 'team_memory_too_many_entries'
```

注释中明确说明，如果后端未来增加更多错误码（如 `entry_too_large`、`total_bytes_exceeded`），应扩展此联合类型。这种设计保持了类型的可维护性和向后兼容性。

---

## 关键代码路径与文件引用

### 4.1 本文件在模块中的位置

```
src/services/teamMemorySync/
├── index.ts         ← 导入 TeamMemoryDataSchema、TeamMemorySyncFetchResult 等
├── watcher.ts       ← 导入 TeamMemorySyncPushResult
├── secretScanner.ts ← 独立，不依赖本文件
├── teamMemSecretGuard.ts ← 独立，不依赖本文件
└── types.ts         ← 当前文件
```

### 4.2 消费路径

#### 4.2.1 `index.ts` 中的解析点

**Pull 响应解析**（`src/services/teamMemorySync/index.ts:234`）：
```typescript
const parsed = TeamMemoryDataSchema().safeParse(response.data)
if (!parsed.success) {
  return {
    success: false,
    error: 'Invalid team memory response format',
    skipRetry: true,
    errorType: 'parse',
  }
}
```

**413 错误解析**（`src/services/teamMemorySync/index.ts:534`）：
```typescript
const parsed = TeamMemoryTooManyEntriesSchema().safeParse(
  error.response?.data,
)
if (parsed.success) {
  serverMaxEntries = parsed.data.error.details.max_entries
}
```

#### 4.2.2 类型传播路径

| 导出符号 | 消费者 | 用途 |
|----------|--------|------|
| `TeamMemoryDataSchema` | `index.ts` | 校验 GET 响应 |
| `TeamMemoryTooManyEntriesSchema` | `index.ts` | 校验 413 错误体 |
| `TeamMemorySyncFetchResult` | `index.ts`, `watcher.ts` | `pullTeamMemory` 返回类型 |
| `TeamMemorySyncPushResult` | `index.ts`, `watcher.ts` | `pushTeamMemory` / `executePush` 返回类型 |
| `TeamMemorySyncUploadResult` | `index.ts` | `uploadTeamMemory` 返回类型 |
| `TeamMemoryHashesResult` | `index.ts` | `fetchTeamMemoryHashes` 返回类型 |
| `SkippedSecretFile` | `index.ts`, `secretScanner.ts` | 跳过文件元数据 |

---

## 依赖与外部交互

### 5.1 内部依赖

| 模块 | 符号 | 说明 |
|------|------|------|
| `zod/v4` | `z` | Schema 构建基础库 |
| `../../utils/lazySchema.js` | `lazySchema` | 延迟初始化包装器 |

### 5.2 外部依赖

无直接外部依赖。`zod/v4` 是项目级依赖。

### 5.3 交互关系图

```
┌─────────────────┐
│   zod/v4 (z)    │
└────────┬────────┘
         │
┌────────▼────────┐     ┌─────────────────────┐
│  lazySchema.ts  │────►│   types.ts (本文件)  │
└─────────────────┘     └──────────┬──────────┘
                                   │
              ┌────────────────────┼────────────────────┐
              ▼                    ▼                    ▼
        ┌──────────┐         ┌──────────┐         ┌────────────┐
        │ index.ts │         │watcher.ts│         │secretScanner.ts│
        └──────────┘         └──────────┘         └────────────┘
```

---

## 风险、边界与改进建议

### 6.1 风险

| 风险 | 说明 | 缓解措施 |
|------|------|----------|
| Schema 与后端不同步 | 若后端修改字段名或类型，而客户端 Schema 未更新，会导致 `safeParse` 失败，触发 `skipRetry` 的解析错误 | 代码注释中引用了内部 PR 编号（`#250711`、`#283027`、`#293258`），便于追溯变更 |
| `lastModified` 类型宽松 | 当前仅声明为 `z.string()`，未校验是否为合法 ISO 8601 | 实际消费中仅作透传/日志，未进行日期运算，风险可控 |
| `checksum` 格式未约束 | 未使用正则或模板字面量强制 `sha256:` 前缀 | 依赖上层 `hashContent` 函数的输出格式保持一致 |

### 6.2 边界情况

1. **可选字段缺失**：旧版服务器不返回 `entryChecksums` 时，Schema 校验通过，上层逻辑需正确处理 `undefined`。
2. **空内容**：`entries: {}` 和 `entryChecksums: {}` 均为合法值，对应新建仓库的空团队记忆状态。
3. **413 非结构化响应**：网关层（API Gateway）可能返回 HTML 格式的 413，此时 `safeParse` 失败，不会误解析。
4. **负数/零值**：`max_entries` 和 `received_entries` 使用 `.positive()` 约束，若服务器异常返回 0 或负数，客户端会拒绝解析。

### 6.3 改进建议

1. **增强 `checksum` 字段约束**
   - 建议将 `checksum` 从 `z.string()` 收紧为 `z.string().regex(/^sha256:[a-f0-9]{64}$/)`，在编译期捕获格式错误。

2. **引入 `lastModified` 的 ISO 8601 校验**
   - 可使用 `z.string().datetime()`（zod v4 支持）替代普通字符串，提前发现后端异常数据。

3. **扩展 `serverErrorCode` 联合类型**
   - 随着后端可能增加 `entry_too_large` 等错误码，应及时补充到联合类型中，并同步更新 `index.ts` 的处理分支。

4. **统一错误类型命名空间**
   - 当前 `errorType` 在 `FetchResult`、`PushResult`、`UploadResult` 中略有差异（如 `UploadResult` 没有 `'no_oauth'` / `'no_repo'`）。可考虑提取公共基类型，减少重复定义。

5. **文档化版本兼容性矩阵**
   - 建议维护一个注释表格，标明哪些 Schema 字段对应哪个后端部署版本，方便未来移除前向兼容代码。
