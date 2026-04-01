# commit.ts 研究文档

## 场景与职责

`/commit` 是 Claude Code 的 **Git 提交辅助命令**，用于帮助用户创建规范的 git commit。这是内部用户（`USER_TYPE === 'ant'`）专用的命令，提供比 `/commit-push-pr` 更轻量级的提交功能。

该命令主要服务于：
- 需要快速创建规范提交的内部开发者
- 不想创建 PR 的本地开发场景
- 需要遵循特定提交格式的项目

## 功能点目的

### 1. 智能提交信息生成
- 分析当前工作目录的变更（staged 和 unstaged）
- 查看最近的提交历史以了解项目风格
- 生成符合项目惯例的提交信息

### 2. Git 安全协议
- 强制执行安全的 Git 操作
- 防止破坏性操作（如 force push、hard reset）
- 禁止跳过 hooks（除非用户明确要求）

### 3. 归属信息管理
- 自动添加 Co-Authored-By 归属行
- 支持 undercover 模式（移除归属信息）

### 4. 变更分析
- 区分 staged 和 unstaged 变更
- 识别可能的敏感文件（.env, credentials.json 等）
- 避免空提交

## 具体技术实现

### 关键流程

```
用户输入 /commit
    ↓
构建提示内容（包含 Git 上下文和安全协议）
    ↓
执行提示中的 shell 命令（git status, git diff, git log）
    ↓
返回完整的提示给模型执行
    ↓
模型执行：
  1. 分析变更
  2. 起草提交信息（遵循项目风格）
  3. 暂存相关文件
  4. 使用 heredoc 语法创建提交
```

### 数据结构

**允许的工具列表**：
```typescript
const ALLOWED_TOOLS = [
  'Bash(git add:*)',
  'Bash(git status:*)',
  'Bash(git commit:*)',
]
```

**提示内容结构**：
```typescript
function getPromptContent(): string {
  return `${prefix}## Context

- Current git status: !\`git status\`
- Current git diff (staged and unstaged changes): !\`git diff HEAD\`
- Current branch: !\`git branch --show-current\`
- Recent commits: !\`git log --oneline -10\`

## Git Safety Protocol

- NEVER update the git config
- NEVER skip hooks (--no-verify, --no-gpg-sign, etc) unless explicitly requested
- CRITICAL: ALWAYS create NEW commits. NEVER use git commit --amend...
- Do not commit files that likely contain secrets...
- If there are no changes to commit, do not create an empty commit
- Never use git commands with the -i flag...

## Your task

Based on the above changes, create a single git commit:

1. Analyze all staged changes and draft a commit message...
2. Stage relevant files and create the commit using HEREDOC syntax...`
}
```

### 提交信息格式

```bash
git commit -m "$(cat <<'EOF'
Commit message here.

Co-Authored-By: Claude Opus 4.6 <noreply@anthropic.com>
EOF
)"
```

### 关键依赖函数

| 函数 | 来源 | 用途 |
|------|------|------|
| `getAttributionTexts()` | `utils/attribution.ts` | 获取提交归属信息 |
| `executeShellCommandsInPrompt()` | `utils/promptShellExecution.ts` | 执行提示中的 shell 命令 |
| `isUndercover()` | `utils/undercover.ts` | 检查是否处于 undercover 模式 |
| `getUndercoverInstructions()` | `utils/undercover.ts` | 获取 undercover 模式指令 |

## 关键代码路径与文件引用

### 核心文件
- `src/commands/commit.ts` - 命令实现
- `src/utils/attribution.ts` - 归属信息生成
- `src/utils/promptShellExecution.ts` - 提示 shell 执行
- `src/utils/undercover.ts` - Undercover 模式支持

### 命令注册
在 `src/commands.ts` 中归类为 INTERNAL_ONLY_COMMANDS：
```typescript
import commit from './commands/commit.js'
// ...
export const INTERNAL_ONLY_COMMANDS = [
  // ...
  commit,
  // ...
]
```

### 与 commit-push-pr 的关系

`/commit` 是 `/commit-push-pr` 的简化版本：

| 特性 | `/commit` | `/commit-push-pr` |
|------|-----------|-------------------|
| 创建提交 | ✓ | ✓ |
| 推送分支 | ✗ | ✓ |
| 创建 PR | ✗ | ✓ |
| 允许的工具 | 3 个 | 11+ 个 |
| 归属信息 | 基础 | 增强（含统计） |
| Slack 集成 | ✗ | ✓ |

### Undercover 模式处理

```typescript
function getPromptContent(): string {
  const { commit: commitAttribution } = getAttributionTexts()

  let prefix = ''
  if (process.env.USER_TYPE === 'ant' && isUndercover()) {
    prefix = getUndercoverInstructions() + '\n'
  }
  // ...
}
```

## 依赖与外部交互

### 外部依赖

1. **Git CLI**
   - 依赖系统安装的 `git` 命令
   - 使用标准 Git 工作流命令

2. **归属系统**
   - 从 `getAttributionTexts()` 获取提交归属
   - 支持用户自定义归属配置

3. **Undercover 模式**
   - 在公共仓库中自动隐藏归属信息
   - 确保不泄露内部模型信息

### 权限上下文修改

```typescript
async getPromptForCommand(_args, context) {
  const promptContent = getPromptContent()
  const finalContent = await executeShellCommandsInPrompt(
    promptContent,
    {
      ...context,
      getAppState() {
        const appState = context.getAppState()
        return {
          ...appState,
          toolPermissionContext: {
            ...appState.toolPermissionContext,
            alwaysAllowRules: {
              ...appState.toolPermissionContext.alwaysAllowRules,
              command: ALLOWED_TOOLS,
            },
          },
        }
      },
    },
    '/commit',
  )
  // ...
}
```

### Shell 命令执行

支持两种语法：
- 代码块：`` ```! command ``` ``
- 内联：`!`command``

```typescript
// 代码块模式
const BLOCK_PATTERN = /```!\s*\n?([\s\S]*?)\n?```/g

// 内联模式（使用 lookbehind）
const INLINE_PATTERN = /(?<=^|\s)!`([^`]+)`/gm
```

## 风险、边界与改进建议

### 已知风险

1. **敏感文件提交**
   - 可能意外提交包含密钥的文件
   - 通过提示中的警告缓解，但无法完全阻止

2. **提交信息风格**
   - 自动生成的提交信息可能不符合项目要求
   - 依赖模型正确理解项目风格

3. **权限提升**
   - 修改 `toolPermissionContext.alwaysAllowRules` 授予额外权限
   - 只允许安全的 Git 操作

### 边界情况

| 场景 | 处理行为 |
|------|----------|
| 无变更 | 模型被指示不创建空提交 |
| 只有 unstaged 变更 | 模型需要先执行 git add |
| Undercover 模式 | 移除归属信息，添加特殊指令 |
| 敏感文件 | 提示警告，但最终由模型决定 |
| 提交失败 | 错误信息通过 shell 执行返回 |

### 改进建议

1. **提交信息模板**
   - 支持从项目配置读取提交信息模板
   - 例如：Conventional Commits 格式

2. **交互式暂存**
   - 当前模型决定暂存哪些文件
   - 可添加交互式文件选择

3. **提交前检查**
   - 运行 lint、类型检查等
   - 失败时阻止提交

4. **多提交支持**
   - 当前仅支持单提交
   - 可支持按逻辑分组创建多个提交

5. **提交信息编辑**
   - 允许用户在提交前编辑生成的信息
   - 提供预览和确认步骤

6. **与 Git hooks 集成**
   - 更好地处理 pre-commit hooks
   - 在提交前运行测试

### 测试要点

- 各种 Git 状态的检测（干净、staged、unstaged）
- Undercover 模式下的提示生成
- 归属信息的正确插入
- Shell 命令执行和替换
- 权限上下文的正确修改
- 提交信息格式（heredoc 语法）

### 相关功能

- **`/commit-push-pr`** - 完整的提交-推送-PR 工作流
- **`/issue`** - 创建 GitHub Issue
- **Undercover 系统** - 保护内部信息不泄露

### 代码复杂度

该命令相对简单，主要复杂性在于：
1. 提示模板构建（包含大量指令）
2. Undercover 模式的条件处理
3. 与 `executeShellCommandsInPrompt` 的集成

总代码量约 92 行，是一个典型的 "prompt-type" 命令实现。
