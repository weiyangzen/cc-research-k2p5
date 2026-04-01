# src/cli/ndjsonSafeStringify.ts 深度研究文档

## 场景与职责

`ndjsonSafeStringify.ts` 是 Claude Code CLI 的 NDJSON（Newline Delimited JSON）序列化安全模块，解决 JavaScript/ECMAScript 行终止符与 JSON 标准之间的语义冲突问题。

**核心问题：**
- JSON 标准（ECMA-404）允许 U+2028（LINE SEPARATOR）和 U+2029（PARAGRAPH SEPARATOR）原样出现在字符串中
- JavaScript 行终止符（ECMA-262 §11.3）包含 `\n`、`\r`、U+2028、U+2029
- 接收方如果使用 JavaScript 行终止符语义分割 NDJSON 流，会在字符串中间切断 JSON，导致消息丢失

**历史背景：**
- `ProcessTransport` 现在会静默跳过非 JSON 行而非崩溃（gh-28405），但截断的片段仍然丢失
- ES2019 的 "Subsume JSON" 提案和 Node.js 的 `util.inspect` 都采用相同的转义策略

**核心职责：**
1. 将 JSON 字符串中的 U+2028/U+2029 转义为 `\u2028`/`\u2029`
2. 确保输出仍是有效 JSON，且解析后与原始值相同
3. 为 NDJSON 流提供安全的序列化保障

## 功能点目的

### 1. `ndjsonSafeStringify(value: unknown): string`
- **目的**：将任意值序列化为 NDJSON 安全的 JSON 字符串
- **实现**：先调用 `jsonStringify`，再转义行终止符
- **保证**：输出仍是有效 JSON，且 `JSON.parse` 后得到原值

### 2. `escapeJsLineTerminators(json: string): string`
- **目的**：将字符串中的 U+2028/U+2029 替换为转义形式
- **实现**：使用单正则表达式 `\u2028|\u2029/g` 进行全局替换
- **优化**：单次遍历替代两次完整字符串扫描，性能更优

## 具体技术实现

### 关键流程

```
输入值 (unknown)
    │
    ▼
┌─────────────────┐
│ jsonStringify() │───▶ 标准 JSON 序列化
│ (slowOperations)│
└─────────────────┘
    │
    ▼ JSON 字符串
┌──────────────────────┐
│ escapeJsLineTerminators│───▶ 替换 U+2028 → \\u2028
│                      │     替换 U+2029 → \\u2029
└──────────────────────┘
    │
    ▼ NDJSON 安全字符串
```

### 数据结构

```typescript
// 正则表达式：匹配 JavaScript 行终止符
const JS_LINE_TERMINATORS = /\u2028|\u2029/g

// 转义函数
function escapeJsLineTerminators(json: string): string {
  return json.replace(JS_LINE_TERMINATORS, c =>
    c === '\u2028' ? '\\u2028' : '\\u2029',
  )
}
```

### 技术细节

1. **正则表达式设计**
   - 使用 `\u2028|\u2029` 匹配两个 Unicode 行终止符
   - 全局标志 `g` 确保替换所有出现
   - 单次正则匹配比两次独立替换更高效（回调分发成本低于两次完整扫描）

2. **转义策略**
   - U+2028（LINE SEPARATOR）→ `\u2028`
   - U+2029（PARAGRAPH SEPARATOR）→ `\u2029`
   - 使用 `\uXXXX` 形式而非 `\u{XXXX}`，确保最大兼容性

3. **等价性保证**
   - `\u2028` 和 `\u2029` 是合法的 JSON 转义序列
   - 解析后得到与原字符相同的 Unicode 码点
   - 符合 ES2019 "Subsume JSON" 提案

## 关键代码路径与文件引用

### 调用方文件

| 文件路径 | 使用场景 | 调用函数 |
|---------|---------|---------|
| `src/cli/structuredIO.ts` | SDK 消息写入 stdout | `ndjsonSafeStringify` |
| `src/cli/remoteIO.ts` | Bridge 模式消息回显 | `ndjsonSafeStringify` |
| `src/utils/streamJsonStdoutGuard.ts` | 文档引用（blessed JSON path） | 引用说明 |

### 关键调用链

```typescript
// src/cli/structuredIO.ts:466
async write(message: StdoutMessage): Promise<void> {
  writeToStdout(ndjsonSafeStringify(message) + '\n')
}
```

```typescript
// src/cli/remoteIO.ts:239
if (message.type === 'control_request' || this.isDebug) {
  writeToStdout(ndjsonSafeStringify(message) + '\n')
}
```

### 依赖关系

```
ndjsonSafeStringify.ts
    │
    ├───▶ jsonStringify (from '../utils/slowOperations.js')
    │         │
    │         └───▶ JSON.stringify (带慢操作日志)
    │
    └───▶ escapeJsLineTerminators (本地实现)
              │
              └───▶ String.prototype.replace (正则替换)
```

## 依赖与外部交互

### 外部依赖

| 依赖 | 来源 | 用途 |
|-----|------|------|
| `jsonStringify` | `../utils/slowOperations.js` | 带性能监控的 JSON 序列化 |

### slowOperations.js 提供的功能

```typescript
// src/utils/slowOperations.ts
export function jsonStringify(
  value: unknown,
  replacer?: /* ... */,
  space?: string | number,
): string {
  using _ = slowLogging`JSON.stringify(${value})`
  return JSON.stringify(value, replacer as /* ... */, space)
}
```

- 包装 `JSON.stringify` 并添加慢操作日志
- 使用 `using` 声明和 `Symbol.dispose` 模式进行性能监控
- 仅在内部构建（USER_TYPE=ant）或开发环境启用日志

## 风险、边界与改进建议

### 已知风险

1. **性能开销**
   - 正则替换增加了额外的字符串扫描
   - 对于大 JSON 或大流量场景可能有影响
   - 缓解：`slowOperations.js` 的日志机制有阈值控制（默认 300ms）

2. **Unicode 兼容性**
   - 仅处理 U+2028 和 U+2029
   - 其他行终止符（`\n`、`\r`）已由 JSON 标准正确处理
   - 风险：如果未来 ECMAScript 新增行终止符，需要更新

3. **依赖耦合**
   - 依赖 `slowOperations.js` 的 `jsonStringify`
   - 如果该模块变更（如添加额外转换），可能影响输出

### 边界情况

| 场景 | 行为 |
|-----|------|
| 输入不含 U+2028/U+2029 | 正常 JSON 序列化，无额外开销（除正则扫描） |
| 输入包含多个特殊字符 | 全部替换，输出仍有效 |
| 输入为 `undefined` | `jsonStringify` 返回 `undefined`，转义函数原样返回 |
| 大对象序列化 | 慢操作日志可能触发（如果超过阈值） |

### 测试考虑

- 当前未发现针对此模块的单元测试
- 建议测试用例：
  1. 包含 U+2028 的字符串序列化/反序列化一致性
  2. 包含 U+2029 的字符串序列化/反序列化一致性
  3. 同时包含两者的复杂对象
  4. 大对象性能测试

### 改进建议

1. **添加单元测试**
   ```typescript
   // 建议测试
   describe('ndjsonSafeStringify', () => {
     it('escapes U+2028', () => {
       const input = { text: 'line\u2028separator' }
       const json = ndjsonSafeStringify(input)
       expect(json).toContain('\\u2028')
       expect(JSON.parse(json)).toEqual(input)
     })
     
     it('escapes U+2029', () => {
       const input = { text: 'para\u2029separator' }
       const json = ndjsonSafeStringify(input)
       expect(json).toContain('\\u2029')
       expect(JSON.parse(json)).toEqual(input)
     })
   })
   ```

2. **性能优化（可选）**
   - 对于已知不含特殊字符的字符串，可跳过替换
   - 使用 `indexOf` 预检查：
     ```typescript
     if (json.indexOf('\u2028') === -1 && json.indexOf('\u2029') === -1) {
       return json
     }
     ```

3. **扩展文档**
   - 添加 JSDoc 示例展示转义效果
   - 链接到相关 ECMAScript 规范章节

4. **考虑其他行终止符**
   - 当前仅处理 U+2028/U+2029
   - 评估是否需要处理其他潜在问题字符（如 VT U+000B，FF U+000C）
   - 注意：这些不是 JSON/ECMAScript 标准行终止符

### 相关文件引用

- **实现文件**：`src/cli/ndjsonSafeStringify.ts`（32 行）
- **依赖文件**：`src/utils/slowOperations.ts`（286 行）
- **调用方**：
  - `src/cli/structuredIO.ts`（859 行）
  - `src/cli/remoteIO.ts`（255 行）
- **相关文档**：`src/utils/streamJsonStdoutGuard.ts`（123 行，引用说明 blessed JSON path）

### 规范参考

- **ECMA-404**：JSON 数据交换格式（允许 U+2028/U+2029 原样出现）
- **ECMA-262 §11.3**：Line Terminators（定义 `\n`、`\r`、U+2028、U+2029）
- **ES2019 "Subsume JSON"**：使 JSON 成为 ECMAScript 的子集
