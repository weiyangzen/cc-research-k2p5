# commit-push-pr.ts 研究文档

## 场景与职责

`/commit-push-pr` 是 Claude Code 的 **Git 工作流自动化命令**，用于一键完成代码提交、推送和创建 Pull Request 的完整流程。这是内部用户（`USER_TYPE === 'ant'`）专用的命令，用于简化常见的 Git 工作流程。

该命令主要服务于：
- 需要快速提交代码并创建 PR 的内部开发者
- 希望自动化 Git 工作流程的场景
- 需要统一 PR 格式和归属信息的团队

## 功能点目的

### 1. 自动化 Git 工作流
- 分析当前工作目录的变更
- 创建新分支（如果在默认分支上）
- 创建提交（使用 heredoc 语法支持多行消息）
- 推送分支到 origin
- 创建或更新 Pull Request

### 2. 智能 PR 管理
- 检测是否已有 PR 存在
- 更新现有 PR 的标题和描述
- 创建新 PR 时添加审阅者

### 3. Slack 集成（可选）
- 检查 CLAUDE.md 中是否配置了 Slack 频道
- 提供发送 PR 链接到 Slack 的选项

### 4. Undercover 模式支持
- 在 undercover 模式下移除归属信息和审阅者
- 避免在公共仓库中泄露内部信息

## 具体技术实现

### 关键流程

```
用户输入 /commit-push-pr [additional instructions]
    ↓
获取默认分支和 PR 归属信息
    ↓
构建提示内容（包含 Git 安全协议和工作流指令）
    ↓
执行提示中的 shell 命令（git status, git diff 等）
    ↓
返回完整的提示给模型执行
    ↓
模型执行：
  1. 分析变更
  2. 创建分支（如需要）
  3. 创建提交
  4. 推送分支
  5. 创建/更新 PR
  6. （可选）发送 Slack 消息
```

### 数据结构

**允许的工具列表**：
```typescript
const ALLOWED_TOOLS = [
  'Bash(git checkout --branch:*)',
  'Bash(git checkout -b:*)',
  'Bash(git add:*)',
  'Bash(git status:*)',
  'Bash(git push:*)',
  'Bash(git commit:*)',
  'Bash(gh pr create:*)',
  'Bash(gh pr edit:*)',
  'Bash(gh pr view:*)',
  'Bash(gh pr merge:*)',
  'ToolSearch',
  'mcp__slack__send_message',
  'mcp__claude_ai_Slack__slack_send_message',
]
```

**PromptCommand 类型**（来自 `types/command.ts`）：
```typescript
type PromptCommand = {
  type: 'prompt'
  progressMessage: string
  contentLength: number
  argNames?: string[]
  allowedTools?: string[]
  model?: string
  source: SettingSource | 'builtin' | 'mcp' | 'plugin' | 'bundled'
  // ...
  getPromptForCommand(
    args: string,
    context: ToolUseContext,
  ): Promise<ContentBlockParam[]>
}
```

### 提示内容结构

```typescript
function getPromptContent(defaultBranch: string, prAttribution?: string): string {
  return `${prefix}## Context

- \`SAFEUSER\`: ${safeUser}
- \`whoami\`: ${username}
- \`git status\`: !\`git status\`
- \`git diff HEAD\`: !\`git diff HEAD\`
- ...

## Git Safety Protocol

- NEVER update the git config
- NEVER run destructive/irreversible git commands...

## Your task

Analyze all changes...`
}
```

### 关键依赖函数

| 函数 | 来源 | 用途 |
|------|------|------|
| `getAttributionTexts()` | `utils/attribution.ts` | 获取提交和 PR 的归属信息 |
| `getEnhancedPRAttribution()` | `utils/attribution.ts` | 获取增强的 PR 归属（包含统计） |
| `getDefaultBranch()` | `utils/git.ts` | 获取仓库默认分支 |
| `executeShellCommandsInPrompt()` | `utils/promptShellExecution.ts` | 执行提示中的 shell 命令 |
| `isUndercover()` | `utils/undercover.ts` | 检查是否处于 undercover 模式 |
| `getUndercoverInstructions()` | `utils/undercover.ts` | 获取 undercover 模式指令 |

## 关键代码路径与文件引用

### 核心文件
- `src/commands/commit-push-pr.ts` - 命令实现
- `src/utils/attribution.ts` - 归属信息生成
- `src/utils/git.ts` - Git 操作工具
- `src/utils/promptShellExecution.ts` - 提示 shell 执行
- `src/utils/undercover.ts` - Undercover 模式支持

### 命令注册
在 `src/commands.ts` 中归类为 INTERNAL_ONLY_COMMANDS：
```typescript
import commitPushPr from './commands/commit-push-pr.js'
// ...
export const INTERNAL_ONLY_COMMANDS = [
  // ...
  commitPushPr,
  // ...
]
```

### 归属信息生成

**提交归属**（`utils/attribution.ts`）：
```typescript
export function getAttributionTexts(): AttributionTexts {
  if (process.env.USER_TYPE === 'ant' && isUndercover()) {
    return { commit: '', pr: '' }
  }
  // ...
  const defaultCommit = `Co-Authored-By: ${modelName} <noreply@anthropic.com>`
  const defaultAttribution = `🤖 Generated with [Claude Code](${PRODUCT_URL})`
  // ...
}
```

**增强 PR 归属**：
```typescript
export async function getEnhancedPRAttribution(
  getAppState: () => AppState,
): Promise<string> {
  // 包含 Claude 贡献百分比、N-shot 计数、模型名称等
  const summary = `🤖 Generated with [Claude Code](${PRODUCT_URL}) (${claudePercent}% ${promptCount}-shotted by ${shortModelName}${memSuffix})`
}
```

### Shell 命令执行

```typescript
export async function executeShellCommandsInPrompt(
  text: string,
  context: ToolUseContext,
  slashCommandName: string,
  shell?: FrontmatterShell,
): Promise<string> {
  // 解析 ```! command ``` 和 !`command` 语法
  // 使用 BashTool 或 PowerShellTool 执行
  // 替换命令输出到提示中
}
```

## 依赖与外部交互

### 外部依赖

1. **Git CLI**
   - 依赖系统安装的 `git` 命令
   - 使用 `gh` CLI 进行 PR 操作

2. **归属系统**
   - 从 `getAttributionTexts()` 获取提交归属
   - 从 `getEnhancedPRAttribution()` 获取 PR 归属
   - 支持用户自定义归属配置

3. **Undercover 模式**
   - 在公共仓库中自动隐藏归属信息
   - 移除审阅者自动分配

4. **Slack MCP 工具**
   - 可选的 Slack 集成功能
   - 通过 MCP 服务器发送消息

### 权限上下文修改

```typescript
async getPromptForCommand(args, context) {
  // ...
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
              command: ALLOWED_TOOLS,  // 注入允许的工具列表
            },
          },
        }
      },
    },
    '/commit-push-pr',
  )
  // ...
}
```

### Undercover 模式处理

```typescript
if (process.env.USER_TYPE === 'ant' && isUndercover()) {
  prefix = getUndercoverInstructions() + '\n'
  reviewerArg = ''
  addReviewerArg = ''
  changelogSection = ''
  slackStep = ''
}
```

## 风险、边界与改进建议

### 已知风险

1. **Git 操作风险**
   - 命令执行 push 和 PR 创建，操作不可逆
   - 通过 Git Safety Protocol 缓解，但仍需谨慎

2. **权限提升**
   - 修改 `toolPermissionContext.alwaysAllowRules` 授予额外权限
   - 需要确保只允许安全的 Git 操作

3. **归属信息泄露**
   - Undercover 模式处理不当可能导致内部信息泄露
   - 已有多层检查但仍需小心

### 边界情况

| 场景 | 处理行为 |
|------|----------|
| 在默认分支上 | 自动创建新分支（使用 SAFEUSER 作为前缀） |
| 已有 PR | 使用 `gh pr edit` 更新而非创建 |
| Undercover 模式 | 移除归属、审阅者、Slack 步骤 |
| 无变更 | 模型被指示不创建空提交 |
| Shell 命令失败 | 在提示中显示错误信息 |

### 改进建议

1. **交互式确认**
   - 当前完全自动化，可考虑添加关键步骤的确认
   - 特别是 force push 等危险操作

2. **PR 模板支持**
   - 当前 PR 描述是硬编码的
   - 可支持从 `.github/pull_request_template.md` 读取

3. **多远程支持**
   - 当前假设 origin 是目标远程
   - 可支持指定其他远程

4. **草稿 PR**
   - 当前直接创建正式 PR
   - 可支持创建草稿 PR 的选项

5. **CI 状态检查**
   - 创建 PR 后可选择等待 CI 完成
   - 自动合并通过的 PR

6. **更好的错误恢复**
   - 某一步失败时提供更清晰的恢复指导
   - 支持从中间状态恢复

### 测试要点

- 各种 Git 状态的检测（干净、有变更、在默认分支等）
- Undercover 模式下的提示生成
- 归属信息的正确插入
- Shell 命令执行和替换
- 权限上下文的正确修改
- 与 `gh` CLI 的集成

### 相关功能

- **`/commit`** - 仅创建提交，不推送/创建 PR
- **`/issue`** - 创建 GitHub Issue
- **`/share`** - 分享会话
- **Undercover 系统** - 保护内部信息不泄露到公共仓库
