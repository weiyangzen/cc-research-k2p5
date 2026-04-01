# src/utils/bash 目录深度研究文档

## 1. 场景与职责

`src/utils/bash` 是 Claude Code CLI 的 **Bash 命令解析与安全验证核心模块**，负责：

1. **命令解析**：将用户输入的 bash 命令字符串解析为结构化 AST（抽象语法树）
2. **安全验证**：分析命令中的危险模式（命令注入、代码执行、路径遍历等）
3. **权限控制**：为 BashTool 提供命令前缀提取和权限规则匹配
4. **Shell 集成**：生成 shell 环境快照，支持命令补全

### 1.1 核心使用场景

| 场景 | 描述 | 主要文件 |
|------|------|----------|
| 命令安全校验 | 在用户执行 bash 命令前进行安全扫描 | `ast.ts`, `commands.ts` |
| 权限规则匹配 | 提取命令前缀匹配用户设置的权限规则 | `prefix.ts`, `registry.ts` |
| Shell 环境捕获 | 捕获用户 shell 配置（alias、function、env） | `ShellSnapshot.ts` |
| 命令补全 | 提供 bash/zsh 命令补全建议 | `shellCompletion.ts` |
| Heredoc 处理 | 安全提取和恢复 heredoc 语法 | `heredoc.ts` |

### 1.2 调用方（Callers）

主要调用方位于 `src/tools/BashTool/`：

- `bashPermissions.ts` - 权限检查主入口，调用 `parseForSecurity` 进行安全分析
- `bashSecurity.ts` - 安全验证，使用 `ParsedCommand` 和 heredoc 提取
- `pathValidation.ts` - 路径验证，使用 `extractOutputRedirections`
- `BashTool.tsx` - Bash 工具实现

其他调用方：
- `src/utils/shell/specPrefix.ts` - 命令前缀提取
- `src/hooks/useTypeahead.tsx` - 命令补全
- `src/commands/clear/caches.ts` - 清除命令前缀缓存

---

## 2. 功能点目的

### 2.1 双路径解析架构

模块采用 **双路径架构** 平衡安全性与兼容性：

```
┌─────────────────────────────────────────────────────────────┐
│                    命令输入                                  │
└───────────────────────┬─────────────────────────────────────┘
                        ▼
┌─────────────────────────────────────────────────────────────┐
│  主路径：Tree-sitter 解析 (推荐)                              │
│  ├── bashParser.ts  (纯 TypeScript 实现)                     │
│  ├── parser.ts      (封装层，feature gate)                   │
│  └── ast.ts         (安全分析，Fail-closed 设计)              │
└───────────────────────┬─────────────────────────────────────┘
                        │ (fallback)
                        ▼
┌─────────────────────────────────────────────────────────────┐
│  降级路径：shell-quote + 正则 (legacy)                        │
│  ├── commands.ts    (splitCommand_DEPRECATED)                │
│  ├── shellQuote.ts  (shell-quote 库封装)                     │
│  └── ParsedCommand.ts (RegexParsedCommand_DEPRECATED)        │
└─────────────────────────────────────────────────────────────┘
```

### 2.2 核心功能模块

| 模块 | 目的 | 关键设计 |
|------|------|----------|
| **bashParser.ts** | 纯 TS 实现的 bash 解析器，生成 tree-sitter 兼容 AST | 50ms 超时、50K 节点限制、UTF-8 字节偏移 |
| **ast.ts** | 基于 AST 的安全分析，提取 argv/重定向/变量 | Fail-closed：未知节点类型 → too-complex |
| **heredoc.ts** | 提取 heredoc 避免 shell-quote 误解析 | 随机盐值占位符、引号状态追踪、嵌套过滤 |
| **commands.ts** | 基于 shell-quote 的命令分割与重定向提取 | 行继续符处理、Zsh 语法支持、危险扩展检测 |
| **ShellSnapshot.ts** | 捕获用户 shell 环境 | 函数/别名/选项提取、嵌入式工具集成 |
| **treeSitterAnalysis.ts** | AST 分析工具集 | 引号上下文提取、复合结构分析、危险模式检测 |

---

## 3. 具体技术实现

### 3.1 纯 TypeScript Bash 解析器 (bashParser.ts)

#### 3.1.1 架构设计

```typescript
// 核心类型定义
type TsNode = {
  type: string           // 节点类型：'command', 'pipeline', etc.
  text: string           // 源代码文本
  startIndex: number     // UTF-8 字节起始偏移
  endIndex: number       // UTF-8 字节结束偏移
  children: TsNode[]     // 子节点
}

// 解析状态
type ParseState = {
  L: Lexer               // 词法分析器状态
  src: string            // 源代码
  srcBytes: number       // UTF-8 字节长度
  isAscii: boolean       // 是否纯 ASCII（优化路径）
  nodeCount: number      // 节点计数（预算控制）
  deadline: number       // 超时截止时间
  aborted: boolean       // 是否已中止
  inBacktick: number     // 反引号嵌套深度
  stopToken: string | null  // 停止令牌（用于回溯）
}
```

#### 3.1.2 词法分析器 (Lexer)

```typescript
type Lexer = {
  src: string            // 源代码
  len: number            // 字符长度
  i: number              // JS 字符串索引
  b: number              // UTF-8 字节偏移
  heredocs: HeredocPending[]  // 待处理的 heredoc
  byteTable: Uint32Array | null  // 字符索引→字节偏移映射表
}
```

**关键特性**：
- **UTF-8 字节偏移追踪**：tree-sitter 使用字节偏移，JS 使用 UTF-16 码元，需精确转换
- **延迟字节表构建**：仅在遇到非 ASCII 字符时构建映射表
- **Heredoc 延迟处理**：`<<EOF` 在换行符处触发 body 扫描

#### 3.1.3 解析预算控制

```typescript
const PARSE_TIMEOUT_MS = 50    // 50ms 超时
const MAX_NODES = 50_000       // 最大节点数

function checkBudget(P: ParseState): void {
  P.nodeCount++
  if (P.nodeCount > MAX_NODES) {
    P.aborted = true
    throw new Error('budget')
  }
  // 每 128 个节点检查一次超时
  if ((P.nodeCount & 0x7f) === 0 && performance.now() > P.deadline) {
    P.aborted = true
    throw new Error('timeout')
  }
}
```

### 3.2 AST 安全分析 (ast.ts)

#### 3.2.1 Fail-Closed 设计原则

```typescript
// 结构类型：可递归遍历
const STRUCTURAL_TYPES = new Set([
  'program', 'list', 'pipeline', 'redirected_statement'
])

// 分隔符类型：叶子节点
const SEPARATOR_TYPES = new Set(['&&', '||', '|', ';', '&', '|&', '\n'])

// 危险类型：触发 too-complex
const DANGEROUS_TYPES = new Set([
  'command_substitution',   // $()
  'process_substitution',   // <() >()
  'expansion',              // ${}
  'simple_expansion',       // $VAR（在特定上下文）
  'brace_expression',       // {a,b}
  'subshell',               // ()
  // ... 控制流语句
])
```

**核心规则**：任何不在允许列表中的节点类型 → `too-complex`，命令需用户确认。

#### 3.2.2 变量作用域追踪

```typescript
// 变量作用域映射：varName → value
const varScope = new Map<string, string>()

// 占位符常量
const CMDSUB_PLACEHOLDER = '__CMDSUB_OUTPUT__'  // $() 输出
const VAR_PLACEHOLDER = '__TRACKED_VAR__'       // 未知值变量

// 安全环境变量（bash 自动设置）
const SAFE_ENV_VARS = new Set([
  'HOME', 'PWD', 'OLDPWD', 'USER', 'LOGNAME', 
  'SHELL', 'PATH', 'HOSTNAME', 'UID', 'EUID',
  // ...
])
```

**作用域隔离**：
- `&&` 和 `;`：顺序执行，变量作用域线性传递
- `||`、`|`|`|&`、`|`：并行/条件执行，变量作用域隔离

#### 3.2.3 关键安全检查

| 检查项 | 实现 | 目的 |
|--------|------|------|
| 控制字符 | `CONTROL_CHAR_RE = /[\x00-\x08\x0B-\x1F\x7F]/` | 防止解析差异攻击 |
| Unicode 空白 | `UNICODE_WHITESPACE_RE` | 阻止隐形字符攻击 |
| 反斜杠空白 | `BACKSLASH_WHITESPACE_RE = /\\[ \t]|[^ \t\\]\\\n/` | 防止词法差异 |
| Zsh 动态目录 | `ZSH_TILDE_BRACKET_RE = /~\[/` | 阻止代码执行 |
| Zsh 等于扩展 | `ZSH_EQUALS_EXPANSION_RE` | 阻止命令注入 |
| 花括号引号 | `BRACE_WITH_QUOTE_RE` | 阻止扩展混淆 |

### 3.3 Heredoc 安全提取 (heredoc.ts)

#### 3.3.1 提取流程

```typescript
export function extractHeredocs(command: string): HeredocExtractionResult {
  // 1. 快速检查：无 << 直接返回
  if (!command.includes('<<')) return { processedCommand: command, heredocs }
  
  // 2. 安全检查：拒绝 $'...' 和 $"..."（ANSI-C/本地化引号）
  if (/\$['"]/.test(command)) return { processedCommand: command, heredocs }
  
  // 3. 安全检查：首个 << 前有反引号（复杂嵌套）
  if (firstHeredocPos > 0 && command.slice(0, firstHeredocPos).includes('`')) 
    return { processedCommand: command, heredocs }
  
  // 4. 安全检查：算术上下文中的 <<（位移操作符）
  const openArith = (beforeHeredoc.match(/\(\(/g) || []).length
  const closeArith = (beforeHeredoc.match(/\)\)/g) || []).length
  if (openArith > closeArith) return { processedCommand: command, heredocs }
  
  // 5. 增量式引号/注释扫描提取 heredoc
  // ...
}
```

#### 3.3.2 安全特性

- **随机盐值占位符**：`__HEREDOC_0_a1b2c3d4__` 防止占位符碰撞攻击
- **引号状态追踪**：确保 `<<` 不在引号或注释内
- **嵌套过滤**：拒绝嵌套在 skipped heredoc 内的提取
- **行继续符检查**：防止 `\<newline>` 绕过

### 3.4 命令前缀提取 (prefix.ts + registry.ts)

#### 3.4.1 包装命令处理

```typescript
const WRAPPER_COMMANDS = new Set(['nice'])

// 递归提取被包装命令
async function handleWrapper(
  command: string,
  args: string[],
  recursionDepth: number,
  wrapperCount: number
): Promise<string | null> {
  if (wrapperCount > 2 || recursionDepth > 10) return null
  
  // 查找命令参数位置
  const commandArgIndex = specArgs.findIndex(arg => arg?.isCommand)
  
  // 递归提取
  const result = await getCommandPrefixStatic(
    args.slice(i).join(' '),
    recursionDepth + 1,
    wrapperCount + 1
  )
}
```

#### 3.4.2 命令规范注册表

```typescript
// 内置规范
import specs from './specs/index.js'
// timeout, sleep, nohup, time, srun, alias, pyright

// Fig 自动补全规范（动态加载）
export async function loadFigSpec(command: string): Promise<CommandSpec | null> {
  const module = await import(`@withfig/autocomplete/build/${command}.js`)
  return module.default || module
}
```

### 3.5 Shell 快照 (ShellSnapshot.ts)

#### 3.5.1 快照生成流程

```typescript
export const createAndSaveSnapshot = async (binShell: string): Promise<string | undefined> => {
  // 1. 确定配置文件 (.zshrc / .bashrc / .profile)
  const configFile = getConfigFile(binShell)
  
  // 2. 生成快照脚本
  const snapshotScript = await getSnapshotScript(binShell, shellSnapshotPath, configFileExists)
  
  // 3. 执行 shell 捕获环境
  execFile(binShell, ['-c', '-l', snapshotScript], {
    timeout: SNAPSHOT_CREATION_TIMEOUT,  // 10s
    maxBuffer: 1024 * 1024,              // 1MB
  })
  
  // 4. 注册清理回调
  registerCleanup(async () => {
    await fs.unlink(shellSnapshotPath)
  })
}
```

#### 3.5.2 嵌入式工具集成

```typescript
// 创建 ripgrep 集成（函数或别名）
export function createRipgrepShellIntegration(): {
  type: 'alias' | 'function'
  snippet: string
} {
  // ant-native 构建使用 ARGV0 技巧
  if (rgCommand.argv0) {
    return {
      type: 'function',
      snippet: createArgv0ShellFunction('rg', rgCommand.argv0, rgCommand.rgPath)
    }
  }
  // 普通构建使用别名
  return { type: 'alias', snippet: quotedPath }
}

// bfs/ugrep 嵌入式工具（ant-native only）
export function createFindGrepShellIntegration(): string | null {
  if (!hasEmbeddedSearchTools()) return null
  // 注入：find → bfs, grep → ugrep
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 安全分析主路径

```
BashTool.tsx
  └── bashToolHasPermission (bashPermissions.ts)
        ├── parseForSecurity (ast.ts) [主路径]
        │     ├── parseCommandRaw (parser.ts)
        │     │     └── bashParser.ts (纯 TS 解析)
        │     └── parseForSecurityFromAst (ast.ts)
        │           ├── walkProgram
        │           ├── collectCommands
        │           ├── walkCommand
        │           └── walkArgument
        └── splitCommand_DEPRECATED (commands.ts) [降级路径]
              ├── extractHeredocs (heredoc.ts)
              └── tryParseShellCommand (shellQuote.ts)
```

### 4.2 关键文件引用矩阵

| 文件 | 被引用位置 | 用途 |
|------|-----------|------|
| `ast.ts` | `bashPermissions.ts:19` | `parseForSecurity`, `checkSemantics` |
| `parser.ts` | `bashPermissions.ts:26` | `parseCommandRaw` |
| `commands.ts` | `bashPermissions.ts:22` | `splitCommand_DEPRECATED`, `extractOutputRedirections` |
| `heredoc.ts` | `bashSecurity.ts:2` | `extractHeredocs` |
| `ParsedCommand.ts` | `bashSecurity.ts:3` | `ParsedCommand.parse` |
| `shellQuote.ts` | `bashSecurity.ts:5` | `tryParseShellCommand` |
| `prefix.ts` | `specPrefix.ts:2` | `getCommandPrefixStatic` |
| `registry.ts` | `prefix.ts:4` | `getCommandSpec` |
| `ShellSnapshot.ts` | `Shell.ts` | `createAndSaveSnapshot` |
| `treeSitterAnalysis.ts` | `bashSecurity.ts:9` | AST 分析数据类型 |

### 4.3 核心数据结构

```typescript
// ast.ts - 安全分析结果
export type ParseForSecurityResult =
  | { kind: 'simple'; commands: SimpleCommand[] }
  | { kind: 'too-complex'; reason: string; nodeType?: string }
  | { kind: 'parse-unavailable' }

export type SimpleCommand = {
  argv: string[]                    // 命令参数
  envVars: { name: string; value: string }[]  // 环境变量
  redirects: Redirect[]             // 重定向
  text: string                      // 原始文本
}

// commands.ts - 重定向信息
export type OutputRedirection = {
  target: string
  operator: '>' | '>>'
}

// registry.ts - 命令规范
export type CommandSpec = {
  name: string
  description?: string
  subcommands?: CommandSpec[]
  args?: Argument | Argument[]
  options?: Option[]
}
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖 | 用途 | 文件 |
|------|------|------|
| `shell-quote` | 降级路径的命令解析 | `shellQuote.ts`, `commands.ts` |
| `@withfig/autocomplete` | 动态加载命令补全规范 | `registry.ts` |
| `bun:bundle` | Feature flag 检查 | `parser.ts` |
| `execa` | Shell 执行 | `ShellSnapshot.ts` |
| `lodash-es/memoize.js` | 缓存 | `ParsedCommand.ts` |

### 5.2 内部依赖

```
src/utils/bash/
├── parser.ts
│   └── depends on: bashParser.ts
├── ast.ts
│   └── depends on: parser.ts (parseCommandRaw, PARSE_ABORTED)
├── commands.ts
│   └── depends on: heredoc.ts, shellQuote.ts, shell/prefix.ts
├── ParsedCommand.ts
│   └── depends on: parser.ts, treeSitterAnalysis.ts, commands.ts
├── prefix.ts
│   └── depends on: parser.ts, treeSitterAnalysis.ts, registry.ts
├── ShellSnapshot.ts
│   └── depends on: shellQuote.ts, embeddedTools.ts, cleanupRegistry.js
└── shellCompletion.ts
    └── depends on: shellQuote.ts, Shell.js
```

### 5.3 调用方模块

```
src/tools/BashTool/
├── bashPermissions.ts    (主要调用方)
├── bashSecurity.ts       (安全验证)
├── bashCommandHelpers.ts
├── pathValidation.ts
└── BashTool.tsx

src/utils/shell/
└── specPrefix.ts         (前缀提取)

src/hooks/
└── useTypeahead.tsx      (命令补全)

src/commands/clear/
└── caches.ts             (缓存清理)
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险类别 | 描述 | 缓解措施 |
|----------|------|----------|
| **解析器差异** | 纯 TS 解析器与 tree-sitter WASM 可能存在行为差异 | 3449 输入金标语料库验证 |
| **超时绕过** | 恶意输入可能触发解析超时 | `PARSE_ABORTED` 符号区分，fail-closed |
| **Heredoc 嵌套** | 复杂 heredoc 嵌套可能解析错误 | 多层安全检查，跳过可疑模式 |
| **Zsh 扩展** | Zsh 特有语法（`=cmd`, `~[name]`）可能绕过检查 | 明确拒绝 Zsh 扩展模式 |
| **变量作用域** | 复杂条件/管道中的变量作用域追踪困难 | 保守的作用域隔离策略 |

### 6.2 边界条件

```typescript
// 1. 命令长度限制
const MAX_COMMAND_LENGTH = 10000

// 2. 子命令数量限制
export const MAX_SUBCOMMANDS_FOR_SECURITY_CHECK = 50

// 3. 解析预算
const PARSE_TIMEOUT_MS = 50
const MAX_NODES = 50_000

// 4. 包装命令递归深度
const MAX_RECURSION_DEPTH = 10
const MAX_WRAPPER_COUNT = 2

// 5. 快照超时
const SNAPSHOT_CREATION_TIMEOUT = 10000  // 10s
```

### 6.3 改进建议

#### 6.3.1 架构层面

1. **统一解析路径**
   - 当前：双路径（tree-sitter + shell-quote）增加维护成本
   - 建议：逐步淘汰 shell-quote 路径，完善纯 TS 解析器覆盖

2. **增量解析支持**
   - 当前：每次输入都完整解析
   - 建议：为大型脚本提供增量解析能力

3. **WebAssembly 集成**
   - 当前：纯 TS 解析器为 fallback
   - 建议：评估使用原生 tree-sitter WASM 的性能收益

#### 6.3.2 安全层面

1. **更严格的算术扩展检查**
   ```typescript
   // 当前：ARITH_LEAF_RE 允许部分运算符
   // 建议：进一步限制允许的算术表达式模式
   ```

2. **PS4/IFS 赋值的持续强化**
   - 当前：基于字符集的允许列表
   - 建议：考虑完全禁止或更严格的语义分析

3. **命令补全的安全边界**
   ```typescript
   // shellCompletion.ts 使用 shell 执行 compgen
   // 建议：增加输入过滤和输出验证
   ```

#### 6.3.3 性能层面

1. **缓存优化**
   ```typescript
   // ParsedCommand.ts 使用单条目缓存
   // 建议：评估 LRU 缓存对频繁重复命令的收益
   ```

2. **并行解析**
   ```typescript
   // 复合命令的各段可以并行解析
   // 建议：对 &&/|| 链使用 Promise.all
   ```

3. **字节表优化**
   ```typescript
   // bashParser.ts 为每个非 ASCII 命令构建 byteTable
   // 建议：使用全局缓存或更高效的编码检测
   ```

#### 6.3.4 可维护性

1. **测试覆盖**
   - 当前：未发现专用测试文件
   - 建议：为关键安全路径添加单元测试

2. **文档完善**
   - 建议：为复杂的安全检查添加更多注释和示例

3. **类型安全**
   - 建议：使用更严格的 branded types 区分不同上下文中的字符串

---

## 7. 附录

### 7.1 文件清单

| 文件 | 行数 | 职责 |
|------|------|------|
| `bashParser.ts` | ~3000 | 纯 TS bash 解析器 |
| `ast.ts` | ~2000 | AST 安全分析 |
| `commands.ts` | ~1340 | shell-quote 路径命令处理 |
| `heredoc.ts` | ~733 | Heredoc 提取与恢复 |
| `treeSitterAnalysis.ts` | ~506 | AST 分析工具 |
| `ShellSnapshot.ts` | ~582 | Shell 环境快照 |
| `shellQuote.ts` | ~304 | shell-quote 库封装 |
| `bashPipeCommand.ts` | ~294 | 管道命令处理 |
| `ParsedCommand.ts` | ~318 | 解析命令封装 |
| `shellCompletion.ts` | ~259 | Shell 补全 |
| `shellQuoting.ts` | ~128 | Shell 引号处理 |
| `prefix.ts` | ~204 | 命令前缀提取 |
| `parser.ts` | ~230 | 解析器入口 |
| `registry.ts` | ~53 | 命令规范注册表 |
| `shellPrefix.ts` | ~28 | Shell 前缀格式化 |
| `specs/*.ts` | ~14-20 | 内置命令规范 |

### 7.2 关键常量参考

```typescript
// 解析预算
PARSE_TIMEOUT_MS = 50
MAX_NODES = 50_000
MAX_COMMAND_LENGTH = 10000

// 安全限制
MAX_SUBCOMMANDS_FOR_SECURITY_CHECK = 50
MAX_SUGGESTED_RULES_FOR_COMPOUND = 5
MAX_RECURSION_DEPTH = 10
MAX_WRAPPER_COUNT = 2

// 超时
SNAPSHOT_CREATION_TIMEOUT = 10000
SHELL_COMPLETION_TIMEOUT_MS = 1000

// 补全限制
MAX_SHELL_COMPLETIONS = 15
```

---

*文档生成时间：2026-04-01*
*研究范围：src/utils/bash/ 目录及其调用方*
*执行器：kimi (k2p5)*
