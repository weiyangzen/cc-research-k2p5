# filesystem.ts 深度研究

## 场景与职责

`filesystem.ts` 是 Claude Code 权限系统的**核心文件系统权限模块**，负责所有文件读写权限的检查和验证。该模块实现了复杂的多层权限检查逻辑，是 Claude Code 安全模型的关键组件。

### 核心职责
1. **读取权限检查**: `checkReadPermissionForTool` - 验证文件读取权限
2. **写入权限检查**: `checkWritePermissionForTool` - 验证文件写入/编辑权限
3. **路径安全验证**: 检查危险文件路径、Windows 可疑模式、UNC 路径等
4. **规则匹配**: 使用 gitignore 风格的模式匹配权限规则
5. **内部路径豁免**: 管理 Claude 内部路径（session-memory、plans、scratchpad 等）的自动允许
6. **权限建议生成**: 为用户生成权限规则建议

### 设计背景
文件系统权限是 Claude Code 安全的核心。该模块需要处理：
- 复杂的跨平台路径问题（Windows vs Unix）
- 符号链接解析和路径遍历攻击防护
- 与 gitignore 风格的权限规则模式匹配
- 多层权限源（规则、工作目录、内部路径）的优先级处理

---

## 功能点目的

### 1. 危险文件/目录定义 (`DANGEROUS_FILES`, `DANGEROUS_DIRECTORIES`)

**危险文件**（可能用于代码执行或数据外泄）：
- `.gitconfig`, `.gitmodules` - Git 配置
- `.bashrc`, `.bash_profile`, `.zshrc`, `.zprofile`, `.profile` - Shell 配置
- `.ripgreprc` - Ripgrep 配置
- `.mcp.json`, `.claude.json` - Claude/MCP 配置

**危险目录**：
- `.git` - Git 仓库数据
- `.vscode`, `.idea` - IDE 配置
- `.claude` - Claude 配置（除 worktrees 外）

### 2. 路径安全验证

#### `checkPathSafetyForAutoEdit`
综合路径安全检查：
- Windows 可疑路径模式（ADS、8.3 短名、长路径前缀等）
- Claude 配置文件
- 危险文件/目录

#### `hasSuspiciousWindowsPathPattern`
检测 Windows 特定的路径绕过技术：
- NTFS 备用数据流 (`file.txt::$DATA`)
- 8.3 短名 (`GIT~1`)
- 长路径前缀 (`\\?\C:\...`)
- 尾部点和空格 (`.git.`)
- DOS 设备名 (`.git.CON`)
- 连续三个点 (`.../file.txt`)
- UNC 路径 (`\\server\share`)

### 3. 内部路径豁免

#### 可编辑内部路径 (`checkEditableInternalPath`)
自动允许写入的路径：
- 当前会话的计划文件 (`{plansDir}/{planSlug}.md`)
- Scratchpad 目录
- 作业目录 (`CLAUDE_JOB_DIR`)
- Agent 内存目录
- 自动内存目录 (memdir)
- `.claude/launch.json` (桌面预览配置)

#### 可读内部路径 (`checkReadableInternalPath`)
自动允许读取的路径：
- 会话内存目录
- 项目目录 (`~/.claude/projects/...`)
- 计划文件
- 工具结果目录
- Scratchpad 目录
- 项目临时目录
- Agent 内存目录
- 自动内存目录
- Tasks 目录
- Teams 目录
- 捆绑技能根目录

### 4. 权限检查流程

#### 读取权限检查 (`checkReadPermissionForTool`)
12 步检查流程：
1. 防御性检查：UNC 路径拦截
2. Windows 可疑路径检查
3. 读取特定拒绝规则检查
4. 读取特定询问规则检查
5. 编辑权限隐含读取权限（如果允许编辑则允许读取）
6. 工作目录内允许
7. 内部可读路径豁免
8. 允许规则匹配
9. 默认询问

#### 写入权限检查 (`checkWritePermissionForTool`)
5 步检查流程：
1. 拒绝规则检查
2. 内部可编辑路径豁免
3. `.claude/**` 会话规则检查（在安全检查之前）
4. 综合安全检查（Windows 模式、Claude 配置、危险文件）
5. 询问规则检查
6. acceptEdits 模式 + 工作目录内允许
7. 允许规则匹配
8. 默认询问

### 5. 规则模式匹配 (`matchingRuleForInput`)

使用 `ignore` 库进行 gitignore 风格的模式匹配：
- 支持 `//` 前缀匹配绝对路径
- 支持 `~` 前缀匹配主目录
- 支持 `/**` 后缀匹配目录内容
- 跨平台路径转换（Windows → POSIX）

### 6. Claude Skill 范围 (`getClaudeSkillScope`)
识别文件是否位于 `.claude/skills/{name}/` 目录下：
- 返回技能名称和限定范围的权限模式
- 用于提供"仅允许编辑此技能"的选项

---

## 具体技术实现

### 关键数据结构

```typescript
// 危险文件列表
export const DANGEROUS_FILES = [
  '.gitconfig', '.gitmodules', '.bashrc', '.bash_profile',
  '.zshrc', '.zprofile', '.profile', '.ripgreprc',
  '.mcp.json', '.claude.json',
] as const

// 危险目录列表
export const DANGEROUS_DIRECTORIES = ['.git', '.vscode', '.idea', '.claude'] as const

// 跨平台代码执行入口
export const CROSS_PLATFORM_CODE_EXEC = [
  'python', 'python3', 'node', 'deno', 'npx', 'bash', 'sh', 'ssh',
  // ...
] as const
```

### 路径规范化

```typescript
// 大小写不敏感比较（用于 macOS/Windows）
export function normalizeCaseForComparison(path: string): string {
  return path.toLowerCase()
}

// 转换为 POSIX 路径
export function toPosixPath(path: string): string {
  if (getPlatform() === 'windows') {
    return windowsPathToPosixPath(path)
  }
  return path
}

// 跨平台相对路径
export function relativePath(from: string, to: string): string {
  if (getPlatform() === 'windows') {
    const posixFrom = windowsPathToPosixPath(from)
    const posixTo = windowsPathToPosixPath(to)
    return posix.relative(posixFrom, posixTo)
  }
  return posix.relative(from, to)
}
```

### 规则模式处理

```typescript
function patternWithRoot(
  pattern: string,
  source: PermissionRuleSource,
): { relativePattern: string; root: string | null } {
  if (pattern.startsWith(`${DIR_SEP}${DIR_SEP}`)) {
    // // 前缀：相对于根目录
    return { relativePattern: pattern.slice(1), root: DIR_SEP }
  } else if (pattern.startsWith(`~${DIR_SEP}`)) {
    // ~ 前缀：相对于主目录
    return { relativePattern: pattern.slice(1), root: homedir() }
  } else if (pattern.startsWith(DIR_SEP)) {
    // / 前缀：相对于设置根目录
    return { relativePattern: pattern, root: rootPathForSource(source) }
  }
  // 无前缀：匹配任意位置
  return { relativePattern: pattern, root: null }
}
```

### 模式匹配算法

```typescript
export function matchingRuleForInput(
  path: string,
  toolPermissionContext: ToolPermissionContext,
  toolType: 'edit' | 'read',
  behavior: 'allow' | 'deny' | 'ask',
): PermissionRule | null {
  // 1. 获取所有规则并按根目录分组
  const patternsByRoot = getPatternsByRoot(toolPermissionContext, toolType, behavior)
  
  // 2. 对每个根目录检查匹配
  for (const [root, patternMap] of patternsByRoot.entries()) {
    // 3. 调整模式（移除 /** 后缀）
    const patterns = Array.from(patternMap.keys()).map(p => 
      p.endsWith('/**') ? p.slice(0, -3) : p
    )
    
    // 4. 使用 ignore 库测试
    const ig = ignore().add(patterns)
    const relativePathStr = relativePath(root ?? getCwd(), fileAbsolutePath)
    
    if (ig.test(relativePathStr).ignored) {
      // 5. 找到匹配，返回原始规则
      return patternMap.get(igResult.rule.pattern) ?? null
    }
  }
  
  return null
}
```

### Windows 可疑路径检测

```typescript
function hasSuspiciousWindowsPathPattern(path: string): boolean {
  // NTFS 备用数据流
  if ((getPlatform() === 'windows' || getPlatform() === 'wsl') && path.indexOf(':', 2) !== -1) {
    return true
  }
  
  // 8.3 短名
  if (/~\d/.test(path)) return true
  
  // 长路径前缀
  if (path.startsWith('\\\\?\\') || path.startsWith('\\\\.\\')) return true
  
  // 尾部点和空格
  if (/[.\s]+$/.test(path)) return true
  
  // DOS 设备名
  if (/\.(CON|PRN|AUX|NUL|COM[1-9]|LPT[1-9])$/i.test(path)) return true
  
  // 三个或更多连续点
  if (/(^|\/|\\)\.{3,}(\/|\\|$)/.test(path)) return true
  
  // UNC 路径
  if (containsVulnerableUncPath(path)) return true
  
  return false
}
```

### Claude Skill 范围检测

```typescript
export function getClaudeSkillScope(
  filePath: string,
): { skillName: string; pattern: string } | null {
  const absolutePath = expandPath(filePath)
  const absolutePathLower = normalizeCaseForComparison(absolutePath)
  
  // 检查项目级和全局级 skills 目录
  const bases = [
    { dir: expandPath(join(getOriginalCwd(), '.claude', 'skills')), prefix: '/.claude/skills/' },
    { dir: expandPath(join(homedir(), '.claude', 'skills')), prefix: '~/.claude/skills/' },
  ]
  
  for (const { dir, prefix } of bases) {
    if (absolutePathLower.startsWith(normalizeCaseForComparison(dir))) {
      const rest = absolutePath.slice(dir.length + 1)
      const slashIndex = rest.indexOf('/')
      const skillName = rest.slice(0, slashIndex === -1 ? undefined : slashIndex)
      
      // 验证技能名称（排除路径遍历和 glob 字符）
      if (!skillName || skillName.includes('..') || /[*?[\]]/.test(skillName)) {
        return null
      }
      
      return { skillName, pattern: prefix + skillName + '/**' }
    }
  }
  
  return null
}
```

---

## 关键代码路径与文件引用

### 内部依赖

| 依赖 | 路径 | 用途 |
|------|------|------|
| `ignore` | `ignore` npm 包 | gitignore 风格模式匹配 |
| `memoize` | `lodash-es/memoize.js` | 路径解析缓存 |
| `posix`, `join`, `normalize`, `sep` | `path` | 路径操作 |
| `homedir`, `tmpdir` | `os` | 系统目录 |
| `feature` | `bun:bundle` | 功能标志 |
| `randomBytes` | `crypto` | 捆绑技能随机数 |
| `Tool`, `ToolPermissionContext`, `AnyObject` | `src/Tool.js` | 核心类型 |
| `getOriginalCwd`, `getSessionId` | `src/bootstrap/state.js` | 启动状态 |
| `checkStatsigFeatureGate_CACHED_MAY_BE_STALE` | `src/services/analytics/growthbook.js` | 功能开关 |
| `FILE_EDIT_TOOL_NAME`, `CLAUDE_FOLDER_PERMISSION_PATTERN` | `src/tools/FileEditTool/constants.js` | 工具常量 |
| `FILE_READ_TOOL_NAME` | `src/tools/FileReadTool/prompt.js` | 工具常量 |
| `getCwd` | `src/utils/cwd.js` | 当前工作目录 |
| `getClaudeConfigHomeDir` | `src/utils/envUtils.js` | Claude 配置目录 |
| `getFsImplementation`, `getPathsForPermissionCheck` | `src/utils/fsOperations.js` | 文件系统操作 |
| `expandPath`, `getDirectoryForPath` | `src/utils/path.js` | 路径工具 |
| `getPlanSlug`, `getPlansDirectory` | `src/utils/plans.js` | 计划文件路径 |
| `getPlatform` | `src/utils/platform.js` | 平台检测 |
| `getProjectDir` | `src/utils/sessionStorage.js` | 项目目录 |
| `SETTING_SOURCES`, `getSettingsFilePathForSource`, `getSettingsRootPathForSource` | `src/utils/settings/*` | 设置管理 |
| `containsVulnerableUncPath` | `src/utils/shell/readOnlyCommandValidation.js` | UNC 路径检测 |
| `getToolResultsDir` | `src/utils/toolResultStorage.js` | 工具结果目录 |
| `windowsPathToPosixPath` | `src/utils/windowsPaths.js` | Windows 路径转换 |
| `PermissionDecision`, `PermissionResult` | `src/utils/permissions/PermissionResult.js` | 权限类型 |
| `PermissionRule`, `PermissionRuleSource` | `src/utils/permissions/PermissionRule.js` | 规则类型 |
| `createReadRuleSuggestion` | `src/utils/permissions/PermissionUpdate.js` | 规则建议 |
| `PermissionUpdate` | `src/utils/permissions/PermissionUpdateSchema.js` | 更新类型 |
| `getRuleByContentsForToolName` | `src/utils/permissions/permissions.js` | 规则查询 |
| `hasAutoMemPathOverride`, `isAutoMemPath` | `src/memdir/paths.js` | 内存目录路径 |
| `isAgentMemoryPath` | `src/tools/AgentTool/agentMemory.js` | Agent 内存路径 |

### 调用方

| 调用方 | 路径 | 场景 |
|--------|------|------|
| `FileReadTool.ts` | `src/tools/FileReadTool/FileReadTool.ts` | 文件读取权限检查 |
| `FileWriteTool.ts` | `src/tools/FileWriteTool/FileWriteTool.ts` | 文件写入权限检查 |
| `FileEditTool.ts` | `src/tools/FileEditTool/FileEditTool.ts` | 文件编辑权限检查 |
| `NotebookEditTool.ts` | `src/tools/NotebookEditTool/NotebookEditTool.ts` | 笔记本编辑权限检查 |
| `GrepTool.ts` | `src/tools/GrepTool/GrepTool.ts` | 搜索权限检查 |
| `GlobTool.ts` | `src/tools/GlobTool/GlobTool.ts` | 文件匹配权限检查 |
| `LSPTool.ts` | `src/tools/LSPTool/LSPTool.ts` | LSP 权限检查 |
| `PowerShellTool/pathValidation.ts` | `src/tools/PowerShellTool/pathValidation.ts` | PowerShell 路径验证 |
| `pathValidation.ts` | `src/utils/permissions/pathValidation.ts` | 通用路径验证 |

---

## 依赖与外部交互

### 模块依赖图

```
filesystem.ts
    ↓
核心依赖: ignore, lodash-es/memoize, path, os, crypto
    ↓
Claude 核心: src/Tool.js, src/bootstrap/state.js
    ↓
工具模块: src/tools/*
    ↓
工具函数: src/utils/*
    ↓
权限模块: src/utils/permissions/*
```

### 与权限规则的交互

```typescript
// 读取权限检查流程
const denyRule = matchingRuleForInput(pathToCheck, toolPermissionContext, 'read', 'deny')
if (denyRule) {
  return { behavior: 'deny', message: `Permission to read ${path} has been denied.` }
}

const askRule = matchingRuleForInput(pathToCheck, toolPermissionContext, 'read', 'ask')
if (askRule) {
  return { behavior: 'ask', message: `Claude requested permissions to read from ${path}...` }
}

const allowRule = matchingRuleForInput(path, toolPermissionContext, 'read', 'allow')
if (allowRule) {
  return { behavior: 'allow', updatedInput: input }
}
```

### 与文件系统操作的交互

```typescript
// 获取路径的所有形式（原始 + 符号链接解析）
const pathsToCheck = getPathsForPermissionCheck(path)

// 检查每个解析后的路径
for (const pathToCheck of pathsToCheck) {
  if (hasSuspiciousWindowsPathPattern(pathToCheck)) {
    return { behavior: 'ask', message: '...' }
  }
}
```

### 与应用状态的交互

```typescript
// 检查工作目录
const isInWorkingDir = pathInAllowedWorkingPath(
  path,
  toolPermissionContext,
  pathsToCheck,
)

// 检查内部路径
const internalReadResult = checkReadableInternalPath(absolutePath, input)
```

---

## 风险、边界与改进建议

### 安全风险

1. **符号链接攻击**:
   - `getPathsForPermissionCheck` 解析符号链接
   - 但 TOCTOU（Time-Of-Check-Time-Of-Use）攻击仍可能存在
   - 检查通过后、操作前符号链接目标可能改变

2. **路径规范化不一致**:
   - 不同函数使用不同的规范化策略
   - 可能导致绕过（如大小写不敏感文件系统上的 `.GITCONFIG`）

3. **Windows 路径绕过**:
   - `hasSuspiciousWindowsPathPattern` 检测已知技术
   - 但新的绕过技术可能未覆盖
   - 例如：Unicode 规范化差异、其他 NTFS 特性

4. **规则模式复杂性**:
   - gitignore 风格模式有复杂语义
   - 用户可能无意创建过于宽泛的规则
   - 模式优先级和组合可能产生意外结果

5. **内部路径豁免**:
   - 内部路径列表需要维护
   - 新内部功能可能忘记添加豁免

### 边界情况

1. **空路径**:
   ```typescript
   checkReadPermissionForTool(tool, { path: '' }, context)
   // 行为取决于 tool.getPath 实现
   ```

2. **相对路径遍历**:
   ```typescript
   // ../../../etc/passwd
   // 由 containsPathTraversal 检测，但需确保所有入口都检查
   ```

3. **超长路径**:
   ```typescript
   // Windows 最大路径 260 字符（或 32767 带长路径前缀）
   // 超长路径可能导致不同 API 行为不一致
   ```

4. **并发修改**:
   ```typescript
   // 权限检查和实际操作之间，文件系统可能改变
   // 例如：目录被替换为符号链接
   ```

5. **大小写敏感差异**:
   ```typescript
   // macOS 默认大小写不敏感（APFS 可选敏感）
   // Windows 大小写不敏感
   // Linux 大小写敏感
   // normalizeCaseForComparison 统一转小写，但可能有边界情况
   ```

### 改进建议

1. **原子性检查**:
   ```typescript
   // 使用文件描述符进行原子性检查和操作
   export async function checkAndOpenFile(
     path: string,
     flags: string,
     context: ToolPermissionContext,
   ): Promise<{ fd: number; decision: PermissionDecision }> {
     // 打开文件后再次验证权限
     const fd = await open(path, flags)
     const realPath = await fs.realpath(`/proc/self/fd/${fd}`)
     const decision = checkReadPermissionForTool(..., realPath, ...)
     return { fd, decision }
   }
   ```

2. **路径规范化统一**:
   ```typescript
   // 创建统一的路径规范化函数
   export function normalizePathForSecurity(path: string): {
     normalized: string
     warnings: string[]
   } {
     const warnings: string[] = []
     let normalized = path
     
     // 统一处理各种规范化步骤
     normalized = expandPath(normalized)
     normalized = toPosixPath(normalized)
     normalized = normalize(normalized)
     
     // 检测潜在问题
     if (normalized !== normalizeCaseForComparison(normalized)) {
       warnings.push('Path contains uppercase characters')
     }
     
     return { normalized, warnings }
   }
   ```

3. **规则验证**:
   ```typescript
   // 在添加规则时验证其安全性
   export function validatePermissionRule(
     rule: PermissionRuleValue,
   ): { valid: boolean; warnings: string[] } {
     const warnings: string[] = []
     
     if (rule.ruleContent?.includes('**')) {
       warnings.push('Broad wildcard pattern may grant excessive permissions')
     }
     
     if (rule.ruleContent?.startsWith('/')) {
       warnings.push('Absolute path pattern applies system-wide')
     }
     
     return { valid: warnings.length === 0, warnings }
   }
   ```

4. **审计日志**:
   ```typescript
   export function logPermissionDecision(
     decision: PermissionDecision,
     context: { toolName: string; path: string; userId: string },
   ): void {
     logEvent('tengu_filesystem_permission_decision', {
       toolName: context.toolName,
       path: hashPathForPrivacy(context.path),
       decision: decision.behavior,
       reason: decision.decisionReason?.type,
       timestamp: Date.now(),
     })
   }
   ```

5. **模糊测试**:
   ```typescript
   // 对路径处理进行模糊测试
   describe('filesystem path handling', () => {
     it('handles fuzzed paths', () => {
       const fuzzedPaths = generateFuzzedPaths(1000)
       for (const path of fuzzedPaths) {
         expect(() => checkReadPermissionForTool(..., path, ...)).not.toThrow()
       }
     })
   })
   ```

6. **性能优化**:
   ```typescript
   // 缓存规则编译结果
   const compiledRulesCache = new Map<string, Ignore>()
   
   function getCompiledRules(patterns: string[]): Ignore {
     const key = patterns.join('\0')
     if (!compiledRulesCache.has(key)) {
       compiledRulesCache.set(key, ignore().add(patterns))
     }
     return compiledRulesCache.get(key)!
   }
   ```

7. **用户教育**:
   ```typescript
   // 在权限提示中提供规则解释
   export function explainPermissionRule(rule: PermissionRule): string {
     const explanations: Record<string, string> = {
       '**': 'matches any number of directory levels',
       '*': 'matches any characters except /',
       '?': 'matches a single character',
     }
     
     let explanation = `Rule "${rule.ruleValue}" will "${rule.ruleBehavior}"`
     for (const [pattern, meaning] of Object.entries(explanations)) {
       if (rule.ruleValue.ruleContent?.includes(pattern)) {
         explanation += `\n- "${pattern}" ${meaning}`
       }
     }
     return explanation
   }
   ```

### 架构建议

1. **分层权限模型**: 考虑实现更明确的分层权限模型（用户/项目/会话/工具）
2. **权限策略引擎**: 将权限规则评估抽象为可插拔的策略引擎
3. **实时监控**: 添加权限决策的实时监控和异常检测
4. **用户审计**: 提供用户查看和审计权限历史的界面
5. **机器学习辅助**: 使用 ML 检测异常的权限模式或请求

### 测试建议

1. **单元测试**:
   - 每种路径类型的权限检查
   - 规则模式匹配的各种情况
   - Windows 可疑路径检测
   - 内部路径豁免

2. **集成测试**:
   - 与真实文件系统的交互
   - 符号链接处理
   - 跨平台行为一致性

3. **安全测试**:
   - 路径遍历攻击尝试
   - 符号链接攻击
   - 竞态条件测试
   - 模糊测试

4. **性能测试**:
   - 大规则列表的处理性能
   - 大量并发权限检查
   - 内存使用分析
