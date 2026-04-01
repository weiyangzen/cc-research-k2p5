# 研究文档：src/utils/bash/specs 目录

## 概述

`src/utils/bash/specs` 目录包含一组命令规范（Command Specifications），用于描述各种 shell 命令的元数据。这些规范定义了命令的参数结构、选项、子命令等信息，被用于命令前缀提取、权限控制和自动补全等功能。

---

## 1. 场景与职责

### 1.1 使用场景

该目录下的命令规范主要用于以下场景：

1. **命令前缀提取（Command Prefix Extraction）**：
   - 在权限对话框中生成"Yes, and don't ask again for: ___"的可编辑输入建议
   - 从复杂命令中提取有意义的命令前缀，用于权限规则匹配
   - 支持 Bash 和 PowerShell 两种 shell 环境

2. **包装命令识别（Wrapper Command Detection）**：
   - 识别如 `timeout`、`nohup`、`time`、`srun` 等包装命令
   - 这些命令的第一个参数是实际要执行的子命令
   - 系统需要递归解析子命令以生成正确的前缀

3. **命令参数解析支持**：
   - 为命令解析器提供参数元数据（是否可选、是否可变参数、是否危险等）
   - 支持子命令识别（如 `git status` 中的 `status`）

### 1.2 核心职责

- **定义命令结构**：描述命令的名称、描述、参数、选项和子命令
- **支持权限控制**：通过 `isDangerous`、`isCommand` 等标记影响权限决策
- **启用智能前缀提取**：帮助系统理解命令的层次结构，提取合适的前缀粒度

---

## 2. 功能点目的

### 2.1 命令规范（CommandSpec）数据结构

```typescript
type CommandSpec = {
  name: string                    // 命令名称
  description?: string            // 命令描述
  subcommands?: CommandSpec[]     // 子命令列表
  args?: Argument | Argument[]    // 参数定义
  options?: Option[]              // 选项定义
}

type Argument = {
  name?: string
  description?: string
  isDangerous?: boolean           // 危险参数标记
  isVariadic?: boolean            // 可变参数（如 echo 的参数）
  isOptional?: boolean            // 可选参数
  isCommand?: boolean             // 包装命令的子命令参数
  isModule?: string | boolean     // Python 模块等
  isScript?: boolean              // 脚本文件参数
}

type Option = {
  name: string | string[]         // 选项名称（支持短/长形式）
  description?: string
  args?: Argument | Argument[]    // 选项的参数
  isRequired?: boolean
}
```

### 2.2 各命令规范的目的

| 文件 | 命令 | 目的 |
|------|------|------|
| `alias.ts` | `alias` | 定义 shell 别名命令，支持可变参数定义别名 |
| `nohup.ts` | `nohup` | 定义免疫挂起信号的运行命令，标记子命令参数 |
| `sleep.ts` | `sleep` | 定义延迟命令，指定持续时间参数 |
| `srun.ts` | `srun` | 定义 SLURM 集群运行命令，支持多种选项和子命令 |
| `time.ts` | `time` | 定义计时命令，标记被计时的子命令 |
| `timeout.ts` | `timeout` | 定义超时运行命令，标记超时后执行的子命令 |
| `pyright.ts` | `pyright` | 定义 Python 类型检查器，包含大量选项配置 |

---

## 3. 具体技术实现

### 3.1 模块导出结构

**index.ts** - 规范聚合入口：
```typescript
import type { CommandSpec } from '../registry.js'
import alias from './alias.js'
import nohup from './nohup.js'
import pyright from './pyright.js'
import sleep from './sleep.js'
import srun from './srun.js'
import time from './time.js'
import timeout from './timeout.js'

export default [
  pyright,
  timeout,
  sleep,
  alias,
  nohup,
  time,
  srun,
] satisfies CommandSpec[]
```

### 3.2 注册与加载机制

**registry.ts** - 规范注册表：

```typescript
// 本地规范（来自 specs 目录）
import specs from './specs/index.js'

// 动态加载 Fig 规范（@withfig/autocomplete）
export async function loadFigSpec(command: string): Promise<CommandSpec | null> {
  // 安全检查：拒绝路径遍历
  if (!command || command.includes('/') || command.includes('\\')) return null
  if (command.includes('..')) return null
  if (command.startsWith('-') && command !== '-') return null

  try {
    const module = await import(`@withfig/autocomplete/build/${command}.js`)
    return module.default || module
  } catch {
    return null
  }
}

// LRU 缓存的规范获取函数
export const getCommandSpec = memoizeWithLRU(
  async (command: string): Promise<CommandSpec | null> => {
    const spec =
      specs.find(s => s.name === command) ||  // 优先本地规范
      (await loadFigSpec(command)) ||          // 回退 Fig 规范
      null
    return spec
  },
  (command: string) => command,
)
```

### 3.3 关键流程：命令前缀提取

**流程图**：

```
用户输入命令
    ↓
parseCommand() - 使用 tree-sitter 解析 AST
    ↓
extractCommandArguments() - 提取命令名和参数
    ↓
getCommandSpec(cmd) - 获取命令规范
    ↓
判断是否为包装命令？
    ├── 是 → handleWrapper() - 递归处理子命令
    │         ↓
    │      查找 isCommand 标记的参数位置
    │         ↓
    │      递归调用 getCommandPrefixStatic()
    │
    └── 否 → buildPrefix() - 构建前缀
              ↓
           calculateDepth() - 计算前缀深度
              ↓
           根据规范规则提取前缀词
```

**buildPrefix 核心逻辑**（`src/utils/shell/specPrefix.ts`）：

```typescript
export async function buildPrefix(
  command: string,
  args: string[],
  spec: CommandSpec | null,
): Promise<string> {
  const maxDepth = await calculateDepth(command, args, spec)
  const parts = [command]
  // ... 遍历参数，根据规则决定是否加入前缀
}
```

**calculateDepth 深度计算规则**：

1. **DEPTH_RULES 覆盖**：针对特定命令的硬编码深度规则
   ```typescript
   export const DEPTH_RULES: Record<string, number> = {
     rg: 2,
     'pre-commit': 2,
     gcloud: 4,
     'gcloud compute': 6,
     aws: 4,
     az: 4,
     kubectl: 3,
     docker: 3,
     dotnet: 3,
     'git push': 2,
   }
   ```

2. **子命令参数检测**：如果参数标记 `isCommand`，深度为 3

3. **可变参数检测**：如果参数标记 `isVariadic`，深度为 2（或 1）

4. **危险参数检测**：如果参数标记 `isDangerous`，深度为 3

### 3.4 包装命令处理示例

以 `timeout` 命令为例：

```typescript
// timeout.ts
const timeout: CommandSpec = {
  name: 'timeout',
  description: 'Run a command with a time limit',
  args: [
    { name: 'duration', description: 'Duration to wait', isOptional: false },
    { name: 'command', description: 'Command to run', isCommand: true },  // ← 关键标记
  ],
}
```

处理流程：
```
输入: "timeout 10s git status"
    ↓
识别 timeout 为包装命令（args[1].isCommand === true）
    ↓
提取子命令: "git status"
    ↓
递归处理 git 命令
    ↓
最终前缀: "timeout 10s git status"
```

### 3.5 数据结构与协议

**LRU 缓存协议**：
- 使用 `memoizeWithLRU` 包装 `getCommandSpec`
- 默认最大缓存 100 个条目
- 缓存键：命令名称字符串
- 缓存值：CommandSpec | null

**Fig 规范加载协议**：
- 动态导入 `@withfig/autocomplete/build/${command}.js`
- 安全检查：拒绝包含路径分隔符、`.` 序列、或 `-` 开头的命令名
- 失败时返回 null，不抛出异常

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件依赖图

```
src/utils/bash/specs/
├── index.ts          ← 聚合所有规范
├── alias.ts          ← alias 命令规范
├── nohup.ts          ← nohup 命令规范
├── sleep.ts          ← sleep 命令规范
├── srun.ts           ← srun 命令规范
├── time.ts           ← time 命令规范
├── timeout.ts        ← timeout 命令规范
└── pyright.ts        ← pyright 命令规范

调用方：
src/utils/bash/
├── registry.ts       ← 规范注册表，getCommandSpec
├── prefix.ts         ← Bash 前缀提取
└── parser.ts         ← 命令解析

src/utils/shell/
└── specPrefix.ts     ← 共享前缀构建逻辑

src/utils/powershell/
└── staticPrefix.ts   ← PowerShell 前缀提取
```

### 4.2 关键代码路径

**路径 1：命令规范加载**
```
getCommandSpec(command) 
  → memoizeWithLRU cache lookup
    → specs.find(s => s.name === command)  [本地规范]
      → loadFigSpec(command)               [Fig 规范回退]
        → import(`@withfig/autocomplete/build/${command}.js`)
```

**路径 2：Bash 前缀提取**
```
getCommandPrefixStatic(command)
  → parseCommand(command)
    → extractCommandArguments(commandNode)
      → getCommandSpec(cmd)
        → isWrapper ? handleWrapper() : buildPrefix()
```

**路径 3：PowerShell 前缀提取**
```
getCommandPrefixStatic(command)
  → parsePowerShellCommand(command)
    → extractPrefixFromElement(cmd)
      → getCommandSpec(nameLower)
        → buildPrefix(name, cmd.args, spec)
```

### 4.3 关键文件引用

| 文件 | 引用 specs 的方式 | 用途 |
|------|------------------|------|
| `src/utils/bash/registry.ts` | `import specs from './specs/index.js'` | 规范注册表 |
| `src/utils/bash/prefix.ts` | `import { getCommandSpec } from './registry.js'` | Bash 前缀提取 |
| `src/utils/shell/specPrefix.ts` | `import type { CommandSpec } from '../bash/registry.js'` | 共享前缀构建 |
| `src/utils/powershell/staticPrefix.ts` | `import { getCommandSpec } from '../bash/registry.js'` | PowerShell 前缀提取 |

---

## 5. 依赖与外部交互

### 5.1 内部依赖

| 依赖模块 | 用途 |
|---------|------|
| `../registry.js` | 提供 `CommandSpec` 类型定义和规范注册功能 |
| `../memoize.js` | 提供 `memoizeWithLRU` 缓存功能 |
| `../shell/specPrefix.js` | 提供共享的 `buildPrefix` 和 `DEPTH_RULES` |

### 5.2 外部依赖

| 依赖包 | 用途 |
|--------|------|
| `@withfig/autocomplete` | 提供第三方命令的 Fig 规范（动态导入） |
| `lru-cache` | LRU 缓存实现（通过 memoize.js 间接使用） |

### 5.3 被调用方

| 调用方 | 调用方式 | 用途 |
|--------|---------|------|
| `src/utils/bash/prefix.ts` | `getCommandSpec(cmd)` | 获取命令规范以判断包装命令 |
| `src/utils/shell/specPrefix.ts` | `type { CommandSpec }` | 类型定义引用 |
| `src/utils/powershell/staticPrefix.ts` | `getCommandSpec(nameLower)` | PowerShell 前缀提取 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

1. **路径遍历风险**（已缓解）：
   - `loadFigSpec` 函数动态导入模块，已添加安全检查拒绝包含 `/`、 `\`、 `..` 的命令名
   - 代码：`if (command.includes('/') || command.includes('\\')) return null`

2. **缓存污染风险**（已缓解）：
   - 使用 LRU 缓存 `getCommandSpec`，限制最大 100 个条目
   - 防止内存无限增长

3. **包装命令递归深度风险**（已缓解）：
   - `getCommandPrefixStatic` 限制 `wrapperCount > 2` 或 `recursionDepth > 10`
   - 防止恶意构造的深层嵌套命令导致栈溢出

4. **Fig 规范加载失败**（已处理）：
   - 动态导入使用 try-catch，失败时返回 null
   - 系统回退到默认深度规则

### 6.2 边界情况

1. **命令名大小写敏感**：
   - Fig 规范文件路径大小写敏感（Linux）
   - PowerShell 调用时转换为小写：`name.toLowerCase()`

2. **子命令歧义**：
   - 某些命令既是包装命令又有子命令（如 `git` 的 alias 参数）
   - 通过 `isKnownSubcommand()` 函数区分

3. **空规范回退**：
   - 当命令无本地规范且 Fig 规范加载失败时，`buildPrefix` 使用默认深度 2

### 6.3 改进建议

1. **规范完整性扩展**：
   - 当前仅 7 个本地规范，可考虑添加更多常用包装命令（如 `sudo`、`nice` 等）
   - `nice` 已在 `WRAPPER_COMMANDS` 中硬编码，但无对应规范

2. **类型安全增强**：
   - 考虑使用 `satisfies CommandSpec` 确保所有规范符合类型
   - 添加运行时验证，确保规范结构正确

3. **性能优化**：
   - 考虑预加载常用 Fig 规范，减少运行时动态导入开销
   - 对于已知无 Fig 规范的命令，可添加负缓存避免重复尝试

4. **文档完善**：
   - 为每个规范的字段添加更详细的注释
   - 说明 `isCommand`、`isModule` 等标记的具体语义和使用场景

5. **测试覆盖**：
   - 当前未发现针对 specs 的单元测试
   - 建议添加测试验证各规范的结构正确性
   - 测试 `calculateDepth` 对各种命令的返回是否符合预期

---

## 7. 附录：规范示例详解

### 7.1 pyright.ts（最复杂的规范）

```typescript
export default {
  name: 'pyright',
  description: 'Type checker for Python',
  options: [
    { name: ['--help', '-h'], description: 'Show help message' },
    { name: '--version', description: 'Print pyright version' },
    { name: ['--watch', '-w'], description: 'Continue to run and watch' },
    { name: ['--project', '-p'], description: 'Config file location', args: { name: 'FILE OR DIRECTORY' } },
    // ... 更多选项
    { name: '--threads', description: 'Use up to N threads', args: { name: 'N', isOptional: true } },
  ],
  args: {
    name: 'files',
    description: 'Files or directories to analyze',
    isVariadic: true,    // 可变参数
    isOptional: true,    // 可选
  },
} satisfies CommandSpec
```

### 7.2 srun.ts（带选项的包装命令）

```typescript
const srun: CommandSpec = {
  name: 'srun',
  description: 'Run a command on SLURM cluster nodes',
  options: [
    { name: ['-n', '--ntasks'], description: 'Number of tasks', args: { name: 'count' } },
    { name: ['-N', '--nodes'], description: 'Number of nodes', args: { name: 'count' } },
  ],
  args: {
    name: 'command',
    description: 'Command to run on the cluster',
    isCommand: true,     // 标记为子命令参数
  },
}
```

---

*文档生成时间：2026-04-01*
*研究范围：src/utils/bash/specs 目录及其直接依赖*
