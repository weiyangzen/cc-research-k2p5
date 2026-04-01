# src/cli/exit.ts 深度研究文档

## 场景与职责

`exit.ts` 是 Claude Code CLI 的集中式退出处理模块，旨在消除原本分散在 `claude mcp *` 和 `claude plugin *` 等子命令处理器中重复出现的 "打印 + lint-suppress + 退出" 代码块（约60处复制粘贴）。该模块提供类型安全的退出函数，使 TypeScript 能够在调用点正确收窄控制流，无需尾随 `return` 语句。

**核心职责：**
1. 统一 CLI 错误/成功退出逻辑
2. 提供类型安全的 `never` 返回类型，支持 TypeScript 控制流分析
3. 支持测试模拟（通过 spy 机制）
4. 区分错误输出（stderr）和成功输出（stdout）

## 功能点目的

### 1. `cliError(msg?: string): never`
- **目的**：向 stderr 写入错误消息（如果提供），并以退出码 1 终止进程
- **关键设计**：
  - 使用 `console.error` 输出错误信息，便于测试时 spy
  - 返回 `undefined as never` 类型，使 TypeScript 能正确推断后续代码不可达
  - 支持无消息调用（`cliError()`），仅退出并返回错误码

### 2. `cliOk(msg?: string): never`
- **目的**：向 stdout 写入消息（如果提供），并以退出码 0 终止进程
- **关键设计**：
  - 使用 `process.stdout.write` 而非 `console.log`，确保与 Bun 的测试 spy 机制兼容
  - 注释说明：Bun 的 `console.log` 不会路由到被 spy 的 `process.stdout.write`

## 具体技术实现

### 关键流程

```
调用方代码
    │
    ▼
┌─────────────┐
│ cliError()  │───▶ console.error(msg) ───▶ stderr
│  or cliOk() │───▶ process.exit(code) ───▶ 进程终止
└─────────────┘
```

### 数据结构

```typescript
// 函数签名设计
export function cliError(msg?: string): never
export function cliOk(msg?: string): never
```

- `never` 返回类型：表示函数永不正常返回，使 TypeScript 能收窄调用点的控制流
- `undefined as never`：实际执行 `process.exit()` 后代码不会执行，但 TypeScript 需要返回值满足类型签名

### ESLint 处理

```typescript
/* eslint-disable custom-rules/no-process-exit -- centralized CLI exit point */
```

- 文件顶部显式禁用 `no-process-exit` 规则
- 理由：这是集中式的 CLI 退出点，是唯一允许直接调用 `process.exit` 的地方

## 关键代码路径与文件引用

### 调用方文件

| 文件路径 | 使用场景 | 调用函数 |
|---------|---------|---------|
| `src/cli/handlers/mcp.tsx` | MCP 子命令处理（add/remove/list/get/serve） | `cliError`, `cliOk` |
| `src/cli/handlers/plugins.ts` | Plugin 子命令处理（validate/list/marketplace/install/uninstall/enable/disable/update） | `cliError`, `cliOk` |
| `src/commands/mcp/xaaIdpCommand.ts` | XAA IdP 配置命令（setup/login/show/clear） | `cliError`, `cliOk` |
| `src/commands/mcp/addCommand.ts` | MCP add 命令注册 | `cliError`, `cliOk` |

### 典型调用模式

```typescript
// src/cli/handlers/mcp.tsx - mcpRemoveHandler
if (scopes.length === 0) {
  cliError(`No MCP server found with name: "${name}"`);  // 错误退出
} else if (scopes.length === 1) {
  // ... 处理逻辑
  cliOk(`File modified: ${describeMcpConfigFilePath(scope)}`);  // 成功退出
}
```

```typescript
// src/commands/mcp/xaaIdpCommand.ts - setup action
if (options.clientSecret && !secret) {
  return cliError(  // 使用 return 确保 TypeScript 正确推断
    'Error: --client-secret requires MCP_XAA_IDP_CLIENT_SECRET env var',
  );
}
```

## 依赖与外部交互

### 外部依赖

| 依赖 | 类型 | 用途 |
|-----|------|------|
| `console` | Node.js 内置 | 错误输出（stderr） |
| `process` | Node.js 内置 | 进程退出、stdout 写入 |

### 测试兼容性

- **测试场景**：测试通过 spy 监控 `process.exit` 并允许其返回（不实际退出）
- **cliError 测试**：spy on `console.error`
- **cliOk 测试**：spy on `process.stdout.write`
- 设计注释明确说明：`return undefined as never`（而非抛出异常）是为了支持测试 mock

## 风险、边界与改进建议

### 已知风险

1. **进程立即终止**
   - `process.exit` 会立即终止进程，不等待事件循环清空
   - 风险：可能丢失未完成的异步操作（如日志写入、网络请求）
   - 缓解：调用方应在调用前完成所有关键清理工作

2. **Bun 兼容性**
   - `cliOk` 使用 `process.stdout.write` 而非 `console.log`，专门为了兼容 Bun 的测试 spy 机制
   - 风险：如果 Bun 行为变更，测试可能失效

3. **控制流依赖**
   - 调用方依赖 `never` 返回类型进行控制流收窄
   - 风险：如果函数实现变更（如改为抛出异常），可能导致 TypeScript 编译错误

### 边界情况

| 场景 | 行为 |
|-----|------|
| `cliError()` 无参数 | 仅退出，不输出任何消息到 stderr |
| `cliOk()` 无参数 | 仅退出，不输出任何消息到 stdout |
| 空字符串参数 | 输出空行后退出 |
| 测试环境（process.exit mocked） | 函数返回 `undefined`，测试继续执行 |

### 改进建议

1. **添加退出钩子支持**
   ```typescript
   // 建议：允许注册退出前回调
   const beforeExitCallbacks: Array<() => void | Promise<void>> = [];
   export function onBeforeExit(cb: () => void): void {
     beforeExitCallbacks.push(cb);
   }
   ```

2. **区分退出码**
   - 当前仅使用 0（成功）和 1（错误）
   - 建议：支持不同的错误码（如 2 表示参数错误，3 表示配置错误）

3. **日志集成**
   - 当前直接写入 console，建议与应用的日志系统集成
   - 确保退出前日志已完整写入

4. **文档完善**
   - 添加 JSDoc 示例说明 `return cliError(...)` 的使用模式
   - 解释为何需要 `return` 关键字

### 相关文件引用

- **实现文件**：`src/cli/exit.ts`（31 行）
- **主要调用方**：
  - `src/cli/handlers/mcp.tsx`（362 行）
  - `src/cli/handlers/plugins.ts`（878 行）
  - `src/commands/mcp/xaaIdpCommand.ts`（266 行）
  - `src/commands/mcp/addCommand.ts`（280 行）
