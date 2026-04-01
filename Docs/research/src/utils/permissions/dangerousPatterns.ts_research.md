# dangerousPatterns.ts 深度研究

## 场景与职责

`dangerousPatterns.ts` 是 Claude Code 权限系统的**安全模式定义模块**，专门用于定义在自动模式（Auto Mode）中被认为是危险的 Bash 和 PowerShell 权限规则前缀模式。这些模式用于识别可能绕过自动模式分类器安全评估的过于宽泛的权限规则。

### 核心职责
1. **危险模式定义**: 定义可能允许任意代码执行的模式列表
2. **跨平台代码执行入口**: 识别在 Unix 和 Windows 上都存在的代码执行点
3. **Ant-only 扩展**: 为 Ant 内部用户提供额外的安全敏感模式

### 设计背景
自动模式依赖 AI 分类器评估每个 Bash/PowerShell 命令的安全性。但如果用户配置了过于宽泛的权限规则（如 `Bash(python:*)`），这些规则会在分类器评估之前自动允许命令，从而绕过安全检查。本模块定义的模式用于识别和剥离这些危险的规则。

---

## 功能点目的

### 1. 跨平台代码执行入口 (`CROSS_PLATFORM_CODE_EXEC`)
定义在 Unix 和 Windows 上都存在的代码执行点：

| 类别 | 模式 | 说明 |
|------|------|------|
| 解释器 | `python`, `python3`, `python2`, `node`, `deno`, `tsx`, `ruby`, `perl`, `php`, `lua` | 脚本语言解释器 |
| 包运行器 | `npx`, `bunx`, `npm run`, `yarn run`, `pnpm run`, `bun run` | Node.js 包执行 |
| Shell | `bash`, `sh` | Unix shell（Git Bash/WSL 在 Windows 上可用） |
| 远程执行 | `ssh` | OpenSSH 远程命令 |

### 2. Bash 危险模式 (`DANGEROUS_BASH_PATTERNS`)
完整的 Bash 危险模式列表：

**基础模式（所有构建）**:
- 所有 `CROSS_PLATFORM_CODE_EXEC` 模式
- `zsh`, `fish` - 其他 shell
- `eval`, `exec` - 代码执行命令
- `env` - 环境变量执行
- `xargs` - 参数执行
- `sudo` - 特权提升

**Ant-only 扩展**（`process.env.USER_TYPE === 'ant'`）:
| 模式 | 风险 |
|------|------|
| `fa run` | Anthropic 内部代码启动器 |
| `coo` | 集群代码启动器 |
| `gh`, `gh api` | GitHub CLI（可能创建公开 gist、任意 HTTP 请求） |
| `curl`, `wget` | 网络工具（POST 请求、数据外泄） |
| `git` | Git 配置操作（core.sshCommand、hooks 可执行任意代码） |
| `kubectl` | Kubernetes 资源修改 |
| `aws`, `gcloud`, `gsutil` | 云服务资源修改 |

### 3. 模式匹配逻辑
模式匹配在 `permissionSetup.ts` 中实现，支持多种规则格式：

```
Bash(python:*)     → 匹配前缀语法
Bash(python*)      → 匹配通配符语法
Bash(python *)     → 匹配带空格前缀
Bash(python -*)    → 匹配带选项前缀
Bash(python)       → 精确匹配
```

---

## 具体技术实现

### 数据结构

```typescript
// 跨平台代码执行入口
export const CROSS_PLATFORM_CODE_EXEC = [
  'python', 'python3', 'python2', 'node', 'deno', 'tsx',
  'ruby', 'perl', 'php', 'lua',
  'npx', 'bunx', 'npm run', 'yarn run', 'pnpm run', 'bun run',
  'bash', 'sh', 'ssh',
] as const

// Bash 危险模式
export const DANGEROUS_BASH_PATTERNS: readonly string[] = [
  ...CROSS_PLATFORM_CODE_EXEC,
  'zsh', 'fish', 'eval', 'exec', 'env', 'xargs', 'sudo',
  ...(process.env.USER_TYPE === 'ant' ? [
    'fa run', 'coo', 'gh', 'gh api', 'curl', 'wget',
    'git', 'kubectl', 'aws', 'gcloud', 'gsutil',
  ] : []),
]
```

### 使用模式

```typescript
// permissionSetup.ts
import { DANGEROUS_BASH_PATTERNS } from './dangerousPatterns.js'

export function isDangerousBashPermission(
  toolName: string,
  ruleContent: string | undefined,
): boolean {
  if (toolName !== BASH_TOOL_NAME) return false
  
  // 检查各种模式匹配
  for (const pattern of DANGEROUS_BASH_PATTERNS) {
    const lowerPattern = pattern.toLowerCase()
    const content = ruleContent?.trim().toLowerCase()
    
    if (content === lowerPattern) return true
    if (content === `${lowerPattern}:*`) return true
    if (content === `${lowerPattern}*`) return true
    if (content === `${lowerPattern} *`) return true
    if (content?.startsWith(`${lowerPattern} -`) && content?.endsWith('*')) return true
  }
  
  return false
}
```

### 模式匹配变体

| 规则格式 | 匹配逻辑 | 示例 |
|----------|----------|------|
| 精确匹配 | `content === pattern` | `Bash(python)` |
| 前缀语法 | `content === "${pattern}:"` | `Bash(python:*)` |
| 通配符后缀 | `content === "${pattern}*"` | `Bash(python*)` |
| 空格后缀 | `content === "${pattern} *"` | `Bash(python *)` |
| 选项通配符 | `content.startsWith("${pattern} -") && content.endsWith('*')` | `Bash(python -*)` |

---

## 关键代码路径与文件引用

### 内部依赖

该模块无运行时依赖，纯数据定义。

### 调用方

| 调用方 | 路径 | 用途 |
|--------|------|------|
| `permissionSetup.ts` | `src/utils/permissions/permissionSetup.ts` | `isDangerousBashPermission()`, `isDangerousPowerShellPermission()` |

### 相关模块

| 模块 | 路径 | 关系 |
|------|------|------|
| `permissionSetup.ts` | `src/utils/permissions/permissionSetup.ts` | 使用本模块定义的模式进行权限检查 |
| `permissions.ts` | `src/utils/permissions/permissions.ts` | 间接使用，通过 permissionSetup |

---

## 依赖与外部交互

### 模块依赖图

```
dangerousPatterns.ts
    ← 无依赖（纯数据模块）
    ↓
permissionSetup.ts
    ↓
permissions.ts, 其他权限检查逻辑
```

### 与 permissionSetup.ts 的交互

```typescript
// permissionSetup.ts
import { CROSS_PLATFORM_CODE_EXEC, DANGEROUS_BASH_PATTERNS } from './dangerousPatterns.js'

export function isDangerousBashPermission(toolName: string, ruleContent: string | undefined): boolean {
  // 使用 DANGEROUS_BASH_PATTERNS 进行检查
}

export function isDangerousPowerShellPermission(toolName: string, ruleContent: string | undefined): boolean {
  // 使用 CROSS_PLATFORM_CODE_EXEC + PS 特定模式
}
```

---

## 风险、边界与改进建议

### 安全风险

1. **模式列表不完整**:
   - 新出现的代码执行工具可能未包含在列表中
   - 例如：新的 JavaScript 运行时（如 `tsx` 是相对较新的添加）

2. **大小写敏感**:
   - 当前检查使用 `toLowerCase()` 转换
   - 但某些文件系统（如 macOS 默认）是大小写不敏感的
   - `Bash(PYTHON:*)` 可能绕过检查但在某些系统上等同于 `Bash(python:*)`

3. **路径绕过**:
   - 模式只检查命令名，不检查路径
   - `/usr/bin/python` 不会匹配 `python` 模式
   - `./python` 也不会匹配

4. **Ant-only 模式泄漏风险**:
   - Ant-only 模式（如 `coo`, `fa run`）在外部构建中不存在
   - 如果外部构建错误地设置了 `USER_TYPE=ant`，这些模式会被激活

### 边界情况

1. **别名和函数**:
   ```bash
   # 用户可能在 shell 配置中定义别名
   alias py=python
   # Bash(py:*) 不会匹配，但执行的是 python
   ```

2. **复合命令**:
   ```bash
   # 模式检查可能无法覆盖所有复合命令形式
   bash -c "python script.py"
   # 匹配 bash 模式，但执行的是 python
   ```

3. **环境变量**:
   ```bash
   # 通过环境变量间接执行
   PYTHON=python; $PYTHON script.py
   ```

4. **空规则内容**:
   ```typescript
   // Bash() 或 Bash 会匹配 toolName 检查，不在此模块处理
   isDangerousBashPermission('Bash', undefined) // 返回 false（由其他逻辑处理）
   ```

### 改进建议

1. **定期审计和更新**:
   ```typescript
   /**
    * SECURITY AUDIT LOG:
    * - Last reviewed: 2024-01-01
    * - Next review due: 2024-04-01
    * - Reviewer: @security-team
    * 
    * Changes since last review:
    * - Added: 'tsx' (new TypeScript runner)
    * - Removed: none
    * - Modified: none
    */
   ```

2. **路径感知检查**:
   ```typescript
   // 在 permissionSetup.ts 中增强
   function normalizeCommandForCheck(command: string): string {
     // 移除路径前缀
     const withoutPath = command.replace(/.*[/\\]/, '')
     // 处理常见变体
     const variants = [
       withoutPath,
       withoutPath.replace(/\.exe$/i, ''),  // Windows .exe
       withoutPath.replace(/\d+$/, ''),     // python3 → python
     ]
     return variants
   }
   ```

3. **模糊匹配**:
   ```typescript
   // 使用模糊匹配捕获常见变体
   const DANGEROUS_PATTERNS_FUZZY = [
     { pattern: /python\d*/, description: 'Python interpreter variants' },
     { pattern: /node\.?js?/, description: 'Node.js variants' },
   ]
   ```

4. **动态模式加载**:
   ```typescript
   // 允许从配置加载额外模式（用于紧急安全更新）
   export function getDangerousPatterns(): readonly string[] {
     const extraPatterns = process.env.CLAUDE_EXTRA_DANGEROUS_PATTERNS?.split(',') ?? []
     return [...DANGEROUS_BASH_PATTERNS, ...extraPatterns]
   }
   ```

5. **测试覆盖**:
   ```typescript
   describe('dangerousPatterns', () => {
     it('includes all expected patterns', () => {
       expect(DANGEROUS_BASH_PATTERNS).toContain('python')
       expect(DANGEROUS_BASH_PATTERNS).toContain('node')
       expect(DANGEROUS_BASH_PATTERNS).toContain('eval')
     })
     
     it('has no duplicates', () => {
       const unique = new Set(DANGEROUS_BASH_PATTERNS)
       expect(unique.size).toBe(DANGEROUS_BASH_PATTERNS.length)
     })
     
     it('all patterns are lowercase', () => {
       for (const pattern of DANGEROUS_BASH_PATTERNS) {
         expect(pattern).toBe(pattern.toLowerCase())
       }
     })
   })
   ```

6. **文档化每个模式**:
   ```typescript
   export const DANGEROUS_BASH_PATTERNS: readonly string[] = [
     // === Interpreters ===
     'python',    // Python interpreter - can execute arbitrary code via -c
     'python3',   // Python 3 variant
     'node',      // Node.js - can execute arbitrary JavaScript
     // ...
     
     // === Shells ===
     'bash',      // Bash shell - full command execution
     'eval',      // Bash eval - executes argument as code
     // ...
     
     // === Privilege escalation ===
     'sudo',      // Execute with elevated privileges
   ]
   ```

7. **分层模式**:
   ```typescript
   // 按风险等级分层
   export const CRITICAL_DANGEROUS_PATTERNS = [
     'bash', 'sh', 'eval', 'exec', 'sudo'
   ] as const
   
   export const HIGH_DANGEROUS_PATTERNS = [
     'python', 'python3', 'node', 'ssh'
   ] as const
   
   export const MEDIUM_DANGEROUS_PATTERNS = [
     'npx', 'npm run', 'yarn run'
   ] as const
   ```

### 架构建议

1. **集中式模式管理**: 考虑将所有安全敏感模式（包括 PowerShell、文件路径等）集中到一个模块
2. **机器学习辅助**: 使用 ML 模型识别新的潜在危险模式
3. **社区贡献**: 建立流程让安全研究人员贡献新的模式
4. **自动化测试**: 使用模糊测试验证模式匹配逻辑
