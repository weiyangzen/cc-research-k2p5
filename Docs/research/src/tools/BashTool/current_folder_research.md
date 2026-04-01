# BashTool 研究文档

## 1. 场景与职责

BashTool 是 Claude Code CLI 中最核心的工具之一，负责执行 shell 命令（bash/zsh）并与操作系统交互。其主要职责包括：

- **命令执行**：执行用户或模型生成的 bash 命令，捕获 stdout/stderr 和退出码
- **权限控制**：多层安全验证，防止恶意命令执行
- **后台任务支持**：支持长时间运行的后台任务，可手动或自动转为后台执行
- **沙箱隔离**：可选的沙箱模式限制文件系统和网络访问
- **进度反馈**：实时显示命令执行进度，支持超时控制
- **结果处理**：处理大输出（持久化到磁盘）、图像输出、结构化内容等

### 使用场景

1. **文件操作**：ls, cat, find, grep 等读取操作
2. **代码编辑**：通过 sed 进行文件修改（特殊处理为文件编辑）
3. **Git 操作**：git status, git commit, git push 等
4. **构建/测试**：npm, make, pytest, cargo 等
5. **系统查询**：ps, netstat, df 等只读系统命令

## 2. 功能点目的

### 2.1 核心功能模块

| 功能模块 | 目的 | 关键文件 |
|---------|------|---------|
| 命令执行 | 安全地执行 shell 命令并获取结果 | `BashTool.tsx` |
| 权限验证 | 多层安全检查防止未授权操作 | `bashPermissions.ts`, `bashSecurity.ts` |
| 路径验证 | 限制命令只能访问允许的工作目录 | `pathValidation.ts` |
| 只读验证 | 自动允许安全的只读命令 | `readOnlyValidation.ts` |
| 模式验证 | 根据当前模式（acceptEdits 等）调整权限 | `modeValidation.ts` |
| Sed 验证 | 特殊处理 sed 命令，支持文件编辑预览 | `sedValidation.ts`, `sedEditParser.ts` |
| 沙箱控制 | 决定是否使用沙箱隔离 | `shouldUseSandbox.ts` |
| UI 渲染 | 渲染命令执行界面和结果 | `UI.tsx`, `BashToolResultMessage.tsx` |

### 2.2 安全功能详解

#### 2.2.1 命令解析与安全检查 (`bashSecurity.ts`)

- **AST 解析**：使用 tree-sitter 解析命令结构，识别复杂/危险模式
- **命令注入检测**：检测 `$()`, ``, `${}`, `<()`, `>() 等危险模式
- **标志混淆检测**：检测 ANSI-C 引用 `$'...'`、空引号拼接等绕过手段
- **重定向验证**：阻止输入重定向 `<` 和未授权的输出重定向 `>`
- **换行符检查**：阻止可能的多命令注入
- **Zsh 危险命令**：阻止 zmodload, emulate, sysopen 等 Zsh 特有危险命令
- **Heredoc 验证**：安全处理 heredoc 替换模式

#### 2.2.2 权限规则系统 (`bashPermissions.ts`)

- **精确匹配**：`Bash(git status)` 完全匹配特定命令
- **前缀匹配**：`Bash(git:*)` 匹配以 "git " 开头的命令
- **通配符匹配**：`Bash(*test*)` 使用通配符匹配
- **环境变量剥离**：安全地剥离 `NODE_ENV=prod` 等前缀进行匹配
- **包装器剥离**：剥离 `timeout`, `nice`, `nohup` 等包装器命令

#### 2.2.3 路径验证 (`pathValidation.ts`)

- **支持命令**：cd, ls, find, mkdir, touch, rm, mv, cp, cat, grep, sed, git 等
- **路径提取**：为每种命令类型定制路径参数提取逻辑
- **危险路径检查**：阻止删除 `/`, `/home`, `.claude/` 等关键路径
- **cd + 写入阻止**：阻止包含 cd 的复合命令中的写入操作（防止路径解析绕过）
- **输出重定向验证**：验证 `>` 和 `>>` 重定向目标路径

#### 2.2.4 只读命令验证 (`readOnlyValidation.ts`)

- **白名单系统**：基于 COMMAND_ALLOWLIST 的配置化标志验证
- **Git 只读命令**：git status, git log, git diff 等安全子命令
- **xargs 安全目标**：限制 xargs 只能使用 echo, printf, wc, grep 等安全命令
- **变量扩展阻止**：拒绝包含 `$VAR` 的命令（运行时扩展不可预测）

## 3. 具体技术实现

### 3.1 关键数据结构

```typescript
// 输入结构 (BashTool.tsx)
interface BashToolInput {
  command: string;              // 要执行的命令
  timeout?: number;             // 超时毫秒数（默认30分钟）
  description?: string;         // 命令描述（用于UI显示）
  run_in_background?: boolean;  // 是否在后台运行
  dangerouslyDisableSandbox?: boolean; // 危险：禁用沙箱
  _simulatedSedEdit?: {         // 内部：sed 编辑预计算结果
    filePath: string;
    newContent: string;
  };
}

// 输出结构 (BashTool.tsx)
interface Out {
  stdout: string;
  stderr: string;
  interrupted: boolean;
  isImage?: boolean;
  backgroundTaskId?: string;
  backgroundedByUser?: boolean;
  assistantAutoBackgrounded?: boolean;
  dangerouslyDisableSandbox?: boolean;
  returnCodeInterpretation?: string;
  noOutputExpected?: boolean;
  persistedOutputPath?: string;  // 大输出文件路径
  persistedOutputSize?: number;
}

// 权限结果
interface PermissionResult {
  behavior: 'allow' | 'deny' | 'ask' | 'passthrough';
  message?: string;
  updatedInput?: BashToolInput;
  decisionReason?: PermissionDecisionReason;
  suggestions?: PermissionUpdate[];
}
```

### 3.2 关键流程

#### 3.2.1 命令执行流程

```
1. 模型调用 BashTool
   ↓
2. validateInput() - 基础验证（如检测 sleep 模式）
   ↓
3. checkPermissions() - 权限检查
   ├── bashToolHasPermission() - 主权限逻辑
   │   ├── AST 解析 (tree-sitter)
   │   ├── 安全检查 (bashSecurity.ts)
   │   ├── 路径验证 (pathValidation.ts)
   │   ├── 只读验证 (readOnlyValidation.ts)
   │   ├── 权限规则匹配
   │   └── 分类器检查（异步）
   └── 用户确认（如果需要）
   ↓
4. call() - 执行命令
   ├── runShellCommand() - 异步生成器
   │   ├── exec() - 创建子进程
   │   ├── 进度轮询
   │   └── 超时/后台处理
   └── 结果处理
   ↓
5. mapToolResultToToolResultBlockParam() - 格式化结果给模型
```

#### 3.2.2 权限检查详细流程

```
bashToolHasPermission()
├── 0. AST 解析
│   ├── parseCommandRaw() - tree-sitter 解析
│   ├── parseForSecurityFromAst() - 安全分析
│   └── 处理结果：
│       ├── 'simple' - 简单命令，继续验证
│       ├── 'too-complex' - 太复杂，需要用户确认
│       └── 'parse-unavailable' - 回退到 shell-quote
├── 1. 沙箱自动允许检查
│   └── checkSandboxAutoAllow() - 如果启用沙箱自动允许
├── 2. 精确匹配检查
│   └── bashToolCheckExactMatchPermission()
├── 3. 分类器检查（如果启用）
│   ├── classifyBashCommand('deny')
│   └── classifyBashCommand('ask')
├── 4. 操作符权限检查
│   └── checkCommandOperatorPermissions() - 处理管道、重定向
├── 5. 路径约束检查
│   └── checkPathConstraints()
├── 6. Sed 约束检查
│   └── checkSedConstraints()
├── 7. 模式检查
│   └── checkPermissionMode() - acceptEdits 等
├── 8. 只读检查
│   └── checkReadOnlyConstraints()
└── 9. 默认：需要用户确认
```

#### 3.2.3 后台任务流程

```
runShellCommand()
├── 显式后台：run_in_background=true
│   └── spawnBackgroundTask() - 立即后台化
├── 超时自动后台
│   ├── onTimeout() 回调
│   └── startBackgrounding()
└── 助手模式自动后台
    ├── ASSISTANT_BLOCKING_BUDGET_MS (15s)
    └── 超时后自动后台化

后台任务管理
├── registerForeground() - 注册前台任务
├── backgroundAll() - Ctrl+B 后台化所有
├── unregisterForeground() - 清理
└── TaskOutput.startPolling() - 进度轮询
```

### 3.3 关键算法与协议

#### 3.3.1 命令分类（用于 UI 折叠）

```typescript
// 搜索命令 - 可折叠显示
const BASH_SEARCH_COMMANDS = new Set([
  'find', 'grep', 'rg', 'ag', 'ack', 'locate', 'which', 'whereis'
]);

// 读取命令 - 可折叠显示
const BASH_READ_COMMANDS = new Set([
  'cat', 'head', 'tail', 'less', 'more',
  'wc', 'stat', 'file', 'strings',
  'jq', 'awk', 'cut', 'sort', 'uniq', 'tr'
]);

// 列表命令 - 可折叠显示（显示"列出 N 个目录"）
const BASH_LIST_COMMANDS = new Set(['ls', 'tree', 'du']);
```

#### 3.3.2 安全环境变量白名单

```typescript
const SAFE_ENV_VARS = new Set([
  // Go
  'GOEXPERIMENT', 'GOOS', 'GOARCH', 'CGO_ENABLED', 'GO111MODULE',
  // Rust
  'RUST_BACKTRACE', 'RUST_LOG',
  // Node
  'NODE_ENV',
  // Python
  'PYTHONUNBUFFERED', 'PYTHONDONTWRITEBYTECODE',
  // API Keys
  'ANTHROPIC_API_KEY',
  // Locale
  'LANG', 'LANGUAGE', 'LC_ALL', 'LC_CTYPE', 'LC_TIME',
  // Terminal
  'TERM', 'COLORTERM', 'NO_COLOR', 'FORCE_COLOR', 'TZ',
  // Colors
  'LS_COLORS', 'LSCOLORS', 'GREP_COLOR', 'GREP_COLORS', 'GCC_COLORS',
  // Display
  'TIME_STYLE', 'BLOCK_SIZE', 'BLOCKSIZE',
]);
```

#### 3.3.3 包装器剥离正则

```typescript
const SAFE_WRAPPER_PATTERNS = [
  // timeout: GNU 长标志枚举
  /^timeout[ \t]+(?:(?:--(?:foreground|preserve-status|verbose)|--(?:kill-after|signal)=[A-Za-z0-9_.+-]+|--(?:kill-after|signal)[ \t]+[A-Za-z0-9_.+-]+|-v|-[ks][ \t]+[A-Za-z0-9_.+-]+|-[ks][A-Za-z0-9_.+-]+)[ \t]+)*(?:--[ \t]+)?\d+(?:\.\d+)?[smhd]?[ \t]+/,
  /^time[ \t]+(?:--[ \t]+)?/,
  /^nice(?:[ \t]+-n[ \t]+-?\d+|[ \t]+-\d+)?[ \t]+(?:--[ \t]+)?/,
  /^stdbuf(?:[ \t]+-[ioe][LN0-9]+)+[ \t]+(?:--[ \t]+)?/,
  /^nohup[ \t]+(?:--[ \t]+)?/,
] as const;
```

## 4. 关键代码路径与文件引用

### 4.1 核心文件

| 文件 | 行数 | 职责 |
|-----|------|------|
| `BashTool.tsx` | ~1144 | 主工具定义、命令执行、结果处理 |
| `bashPermissions.ts` | ~2000+ | 权限规则系统、规则匹配、分类器集成 |
| `bashSecurity.ts` | ~2000+ | 安全检查、AST 验证、命令注入检测 |
| `pathValidation.ts` | ~1300 | 路径提取、验证、危险路径检查 |
| `readOnlyValidation.ts` | ~1990 | 只读命令白名单、标志验证 |

### 4.2 辅助文件

| 文件 | 职责 |
|-----|------|
| `bashCommandHelpers.ts` | 管道命令权限检查、分段命令处理 |
| `modeValidation.ts` | acceptEdits 模式处理 |
| `sedValidation.ts` | sed 命令安全验证 |
| `sedEditParser.ts` | sed 编辑命令解析、预览 |
| `shouldUseSandbox.ts` | 沙箱启用决策 |
| `commandSemantics.ts` | 退出码语义解释（grep 返回 1 不是错误） |
| `commentLabel.ts` | 提取 bash 注释作为 UI 标签 |
| `destructiveCommandWarning.ts` | 破坏性命令警告 |
| `toolName.ts` | 工具名称常量 |
| `utils.ts` | 图像处理、输出格式化、CWD 重置 |
| `UI.tsx` | 工具使用消息渲染 |
| `BashToolResultMessage.tsx` | 结果消息渲染 |
| `prompt.ts` | 工具提示词生成 |

### 4.3 依赖的外部模块

| 模块 | 用途 |
|-----|------|
| `src/utils/Shell.ts` | shell 执行、子进程管理 |
| `src/utils/bash/ast.ts` | tree-sitter AST 解析、安全检查 |
| `src/utils/bash/commands.ts` | 命令分割、重定向提取 |
| `src/utils/permissions/bashClassifier.ts` | AI 分类器权限决策 |
| `src/utils/sandbox/sandbox-adapter.ts` | 沙箱包装和管理 |
| `src/tasks/LocalShellTask/LocalShellTask.ts` | 后台任务管理 |

## 5. 依赖与外部交互

### 5.1 输入依赖

```
BashTool 依赖：
├── 用户输入
│   ├── command: string - 要执行的命令
│   ├── timeout?: number - 超时设置
│   ├── description?: string - 描述
│   └── run_in_background?: boolean - 后台标志
├── 系统状态
│   ├── getAppState().toolPermissionContext - 权限上下文
│   ├── getCwd() - 当前工作目录
│   ├── SandboxManager - 沙箱配置
│   └── process.env - 环境变量
└── 配置
    ├── settings.json - 用户权限规则
    └── growthbook - 功能开关
```

### 5.2 输出影响

```
BashTool 影响：
├── 文件系统
│   ├── 命令可能创建/修改/删除文件
│   ├── CWD 可能改变（cd 命令）
│   └── 输出可能持久化到工具结果目录
├── 系统状态
│   ├── 后台任务注册
│   ├── 分析事件日志
│   └── VSCode 文件更新通知
├── 模型上下文
│   ├── 工具结果返回给模型
│   └── 大输出通过文件引用
└── UI 状态
    ├── 进度消息
    ├── 后台任务指示器
    └── 权限请求对话框
```

### 5.3 关键外部调用

```typescript
// 子进程执行 (src/utils/Shell.ts)
exec(command, abortSignal, 'bash', {
  timeout,
  onProgress,
  preventCwdChanges,
  shouldUseSandbox,
  shouldAutoBackground
});

// 沙箱包装 (src/utils/sandbox/sandbox-adapter.ts)
SandboxManager.wrapWithSandbox(commandString, binShell, undefined, abortSignal);

// 后台任务 (src/tasks/LocalShellTask/LocalShellTask.ts)
spawnShellTask({ command, description, shellCommand, toolUseId, agentId }, context);

// 权限检查 (src/hooks/toolPermission/handlers/interactiveHandler.ts)
resolveHookPermissionDecision(...);

// 分类器 (src/utils/permissions/bashClassifier.ts)
classifyBashCommand(command, cwd, descriptions, 'allow', signal, isNonInteractive);
```

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 安全风险

1. **解析器差异攻击**
   - 风险：shell-quote 和 bash 对特殊字符解析不一致
   - 缓解：tree-sitter AST 解析、多重安全检查
   - 文件：`bashSecurity.ts` 中的 `validateCarriageReturn`, `validateMidWordHash`

2. **权限规则绕过**
   - 风险：通过环境变量、包装器、引号混淆绕过规则匹配
   - 缓解：`stripSafeWrappers`, `stripAllLeadingEnvVars`, 标志混淆检测
   - 文件：`bashPermissions.ts`

3. **路径遍历**
   - 风险：`cd .. && rm -rf /` 或 `--target-directory=/` 等绕过
   - 缓解：路径验证、cd + 写入阻止、危险路径检查
   - 文件：`pathValidation.ts`

4. **Git 沙箱逃逸**
   - 风险：在恶意目录执行 git 触发 hooks
   - 缓解：bare repo 检测、cd + git 阻止、git 内部路径写入检测
   - 文件：`readOnlyValidation.ts`

5. **Sed 命令执行**
   - 风险：`sed -e '.../e'` 执行任意代码
   - 缓解：sed 白名单验证、只允许安全的 s/p 命令
   - 文件：`sedValidation.ts`

#### 6.1.2 稳定性风险

1. **长时间运行命令**
   - 风险：命令运行时间过长阻塞对话
   - 缓解：15秒助手模式自动后台化、超时机制
   - 配置：`ASSISTANT_BLOCKING_BUDGET_MS = 15000`

2. **大输出处理**
   - 风险：命令输出过大导致内存问题
   - 缓解：输出截断、持久化到磁盘、图像尺寸限制
   - 配置：`MAX_PERSISTED_SIZE = 64MB`, `MAX_IMAGE_FILE_SIZE = 20MB`

3. **子进程管理**
   - 风险：子进程僵尸、信号处理不当
   - 缓解：AbortController、tree-kill、cleanup 回调

### 6.2 边界情况

1. **复合命令处理**
   - `cmd1 && cmd2 || cmd3` - 正确处理运算符优先级
   - `cmd1 | cmd2` - 管道命令分段验证
   - `(cmd1; cmd2)` - 子shell检测（too-complex）

2. **特殊字符处理**
   - Unicode 空白字符：防御性拒绝
   - 反斜杠转义：复杂的状态机处理
   - 引号嵌套：`'"'"'` 等混淆模式

3. **平台差异**
   - Windows：PowerShell 支持、UNC 路径处理
   - macOS：sed -i 需要备份后缀
   - Linux：沙箱使用 bwrap

### 6.3 改进建议

#### 6.3.1 架构改进

1. **统一命令解析**
   - 现状：shell-quote 和 tree-sitter 并存，存在不一致
   - 建议：全面迁移到 tree-sitter AST，移除 shell-quote 依赖
   - 影响：减少解析器差异攻击面

2. **权限系统重构**
   - 现状：权限检查分散在多个文件，逻辑复杂
   - 建议：统一的权限决策引擎，策略模式
   - 影响：提高可维护性，减少遗漏

3. **后台任务架构**
   - 现状：前台/后台转换逻辑复杂
   - 建议：统一任务模型，所有命令都是潜在后台任务
   - 影响：简化代码，提高可靠性

#### 6.3.2 安全增强

1. **更严格的沙箱**
   - 现状：沙箱可选，可被 `--dangerouslyDisableSandbox` 绕过
   - 建议：默认启用，更细粒度的权限控制
   - 影响：提高默认安全性

2. **命令审计日志**
   - 现状：仅记录分析事件
   - 建议：完整的命令审计日志，支持回放
   - 影响：更好的安全审计能力

3. **AI 辅助安全分析**
   - 现状：分类器仅用于允许决策
   - 建议：扩展分类器检测更多攻击模式
   - 影响：减少误报，提高检测率

#### 6.3.3 性能优化

1. **权限检查缓存**
   - 现状：相同命令重复检查
   - 建议：权限检查结果缓存（考虑命令上下文）
   - 影响：减少延迟

2. **并行分类器**
   - 现状：分类器顺序执行
   - 建议：更积极的投机性分类器启动
   - 影响：减少用户等待时间

3. **大输出流式处理**
   - 现状：大输出先写入文件再读取
   - 建议：真正的流式处理，边执行边传输
   - 影响：减少内存使用，更快响应

#### 6.3.4 可观测性

1. **执行追踪**
   - 现状：基础的分析事件
   - 建议：OpenTelemetry 完整追踪
   - 影响：更好的调试和性能分析

2. **权限决策解释**
   - 现状：简单的决策原因
   - 建议：详细的决策路径记录
   - 影响：用户理解为什么被拒绝/允许

---

*文档生成时间：2026-04-01*
*研究范围：src/tools/BashTool/*
*排除范围：测试文件、文档文件、配置文件*
