# Research: src/commands/pr_comments/index.ts

## 场景与职责

`pr_comments` 命令是 Claude Code 内置的 slash command，用于**获取并展示 GitHub Pull Request 的评论信息**。该命令属于 "moved to plugin" 模式的过渡实现——即核心逻辑已迁移到插件系统，但内置命令保留作为兼容层和回退机制。

### 核心场景

1. **PR 评论查看**：用户执行 `/pr-comments` 时，获取当前 PR 的所有评论（包括 PR 级别评论和代码审查评论）
2. **插件迁移过渡**：在官方插件市场正式发布前，通过 `createMovedToPluginCommand` 工厂函数提供临时实现
3. **内外用户区分**：
   - 内部用户（`USER_TYPE=ant`）：提示安装插件并使用插件版本
   - 外部用户：使用内置的 fallback prompt 实现，通过 AI 指导执行 `gh` CLI 命令获取评论

### 架构定位

```
┌─────────────────────────────────────────────────────────────────┐
│                    Claude Code Command System                   │
├─────────────────────────────────────────────────────────────────┤
│  commands.ts (registry)                                         │
│       │                                                         │
│       ▼                                                         │
│  pr_comments/index.ts ──► createMovedToPluginCommand.ts         │
│       │                              │                          │
│       │    ┌─────────────────────────┘                          │
│       │    │                                                    │
│       ▼    ▼                                                    │
│  PromptCommand (type: 'prompt', source: 'builtin')              │
│       │                                                         │
│       ▼                                                         │
│  getPromptForCommand()                                          │
│       │                                                         │
│       ├── USER_TYPE=ant ──► 插件安装提示                         │
│       └── 其他用户 ──► getPromptWhileMarketplaceIsPrivate()      │
│                             │                                   │
│                             ▼                                   │
│                      AI Prompt 指导获取 PR 评论                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 功能点目的

### 1. 评论获取功能

- **PR 级别评论**：通过 `gh api /repos/{owner}/{repo}/issues/{number}/comments` 获取
  - 对应 GitHub Issues API，获取 PR 页面上的普通评论
- **代码审查评论**：通过 `gh api /repos/{owner}/{repo}/pulls/{number}/comments` 获取
  - 对应 GitHub Pulls API，获取代码行级别的审查评论
  - 包含 `diff_hunk`, `path`, `line` 等字段定位代码位置
- **代码上下文**：如有需要，通过 `gh api /repos/{owner}/{repo}/contents/{path}?ref={branch}` 获取文件内容
  - 使用 `jq .content -r | base64 -d` 解码文件内容

### 2. 格式化输出

- 按线程组织评论，保留回复的嵌套结构
- 显示文件路径和行号上下文
- 使用 `jq` 解析 GitHub API 的 JSON 响应
- 输出格式规范：
  ```markdown
  ## Comments

  - @author file.ts#line:
    ```diff
    [diff_hunk from the API response]
    ```
    > quoted comment text

    [any replies indented]
  ```

### 3. 插件迁移适配

- 为内部用户提供迁移指引，引导使用 `claude plugin install pr-comments@claude-code-marketplace`
- 为外部用户提供兼容实现（市场发布前）
- 通过 `createMovedToPluginCommand` 统一处理迁移逻辑

---

## 具体技术实现

### 关键流程

```
用户执行 /pr-comments [args]
       │
       ▼
命令解析 (commands.ts:findCommand)
       │
       ▼
createMovedToPluginCommand 工厂函数
       │
       ├── 构建 Command 对象 (type: 'prompt')
       │
       └── getPromptForCommand(args, context)
               │
               ├── 检查 process.env.USER_TYPE === 'ant'
               │       │
               │       ├── 是 ──► 返回插件安装提示
               │       │         (claude plugin install pr-comments@claude-code-marketplace)
               │       │
               │       └── 否 ──► 执行 getPromptWhileMarketplaceIsPrivate(args, context)
               │                   │
               │                   ▼
               │            返回 AI Prompt
               │            (指导 AI 使用 gh CLI 获取评论)
               │
               ▼
        AI 执行 Prompt 中的指令
               │
               ├── gh pr view --json number,headRepository
               ├── gh api /repos/{owner}/{repo}/issues/{number}/comments
               ├── gh api /repos/{owner}/{repo}/pulls/{number}/comments
               └── gh api /repos/{owner}/{repo}/contents/{path}?ref={branch}
               │
               ▼
        格式化并返回评论内容
```

### 数据结构

#### 命令配置对象 (Options)
```typescript
{
  name: 'pr-comments',                       // 命令名称
  description: 'Get comments from a GitHub pull request',
  progressMessage: 'fetching PR comments',   // 进度提示，显示在 TUI 状态栏
  pluginName: 'pr-comments',                 // 对应插件名
  pluginCommand: 'pr-comments',              // 对应插件命令
  getPromptWhileMarketplaceIsPrivate: async (args, context) => ContentBlockParam[]
}
```

#### 返回的 Prompt 结构
```typescript
[
  {
    type: 'text',
    text: `You are an AI assistant integrated into a git-based version control system...

Follow these steps:
1. Use \`gh pr view --json number,headRepository\` to get the PR number and repository info
2. Use \`gh api /repos/{owner}/{repo}/issues/{number}/comments\` to get PR-level comments
3. Use \`gh api /repos/{owner}/{repo}/pulls/{number}/comments\` to get review comments...
4. Parse and format all comments in a readable way
5. Return ONLY the formatted comments, with no additional text

Format the comments as:
## Comments
...

${args ? 'Additional user input: ' + args : ''}
`
  }
]
```

### 协议与 API

#### GitHub CLI 命令序列

| 步骤 | 命令 | 用途 |
|------|------|------|
| 1 | `gh pr view --json number,headRepository` | 获取 PR 基本信息 |
| 2 | `gh api /repos/{owner}/{repo}/issues/{number}/comments` | PR 级别评论 |
| 3 | `gh api /repos/{owner}/{repo}/pulls/{number}/comments` | 代码审查评论 |
| 4 | `gh api /repos/{owner}/{repo}/contents/{path}?ref={branch} \| jq .content -r \| base64 -d` | 获取文件内容（可选） |

#### GitHub API 响应字段

**Issues Comments API** (`/repos/{owner}/{repo}/issues/{number}/comments`):
- `id`: 评论 ID
- `user.login`: 评论作者
- `body`: 评论内容
- `created_at`, `updated_at`: 时间戳

**Pulls Comments API** (`/repos/{owner}/{repo}/pulls/{number}/comments`):
- `id`: 评论 ID
- `user.login`: 评论作者
- `body`: 评论内容
- `path`: 文件路径
- `line`: 行号
- `diff_hunk`: 代码差异片段
- `commit_id`: 关联的 commit
- `in_reply_to_id`: 回复目标（用于线程）

#### 输出格式规范

```markdown
## Comments

[For each comment thread:]
- @author file.ts#line:
  ```diff
  [diff_hunk from the API response]
  ```
  > quoted comment text

  [any replies indented]
```

---

## 关键代码路径与文件引用

### 核心文件

| 文件路径 | 职责 | 关键行号 |
|---------|------|---------|
| `src/commands/pr_comments/index.ts` | 命令定义与 prompt 生成 | 1-50 |
| `src/commands/createMovedToPluginCommand.ts` | 工厂函数，处理插件迁移逻辑 | 1-65 |
| `src/commands.ts` | 命令注册与加载 | 36 (import), 294 (注册) |

### 依赖类型定义

| 文件路径 | 类型/接口 | 用途 |
|---------|----------|------|
| `src/types/command.ts` | `Command`, `PromptCommand` | 命令类型定义 |
| `src/Tool.ts` | `ToolUseContext` | 工具使用上下文类型 |
| `src/types/plugin.ts` | `PluginManifest`, `LoadedPlugin` | 插件系统类型 |

### 相关工具函数

| 文件路径 | 功能 | 关联 |
|---------|------|------|
| `src/utils/ghPrStatus.ts` | PR 状态查询工具 | 类似的 `gh pr view` 封装 |
| `src/commands/review.ts` | PR 审查命令 | 相关 PR 功能 |
| `src/utils/plugins/marketplaceHelpers.ts` | 插件市场辅助函数 | 插件安装流程 |

### 代码引用链

```
src/commands.ts:36
    import pr_comments from './commands/pr_comments/index.js'
    
src/commands.ts:294
    pr_comments,  // 加入 COMMANDS 数组
    
src/commands/pr_comments/index.ts:1
    import { createMovedToPluginCommand } from '../createMovedToPluginCommand.js'
    
src/commands/createMovedToPluginCommand.ts:22
    export function createMovedToPluginCommand({...}): Command
```

### 命令注册流程

```typescript
// src/commands.ts
import pr_comments from './commands/pr_comments/index.js'  // 第36行

// ...

const COMMANDS = memoize((): Command[] => [
  // ...
  pr_comments,  // 第294行，加入命令数组
  // ...
])
```

---

## 依赖与外部交互

### 内部依赖

```typescript
// 类型依赖
import type { ContentBlockParam } from '@anthropic-ai/sdk/resources/messages.js'
import type { Command } from '../commands.js'
import type { ToolUseContext } from '../Tool.js'

// 工厂函数
import { createMovedToPluginCommand } from '../createMovedToPluginCommand.js'
```

### 外部系统交互

| 系统 | 交互方式 | 用途 |
|-----|---------|------|
| GitHub CLI (`gh`) | 命令行调用 | 获取 PR 信息、评论数据 |
| GitHub REST API | HTTP API (via `gh api`) | 获取 issues/comments, pulls/comments |
| `jq` | 命令行工具 | 解析 JSON 响应 |
| `base64` | 命令行工具 | 解码文件内容 |

### 环境变量依赖

| 变量 | 用途 | 取值 |
|-----|------|------|
| `USER_TYPE` | 区分内部/外部用户 | `'ant'` = 内部用户，其他 = 外部用户 |

### 与插件系统的关联

```
pr_comments 命令 ──► 插件 pr-comments@claude-code-marketplace
                            │
                            ├── 插件市场配置 (marketplaceHelpers.ts)
                            ├── 插件安装流程 (pluginOperations.ts)
                            └── 插件类型定义 (types/plugin.ts)
```

---

## 风险、边界与改进建议

### 已知风险

1. **市场发布依赖**
   - 当前实现依赖 `getPromptWhileMarketplaceIsPrivate` 回调
   - 一旦市场公开发布，此 fallback 逻辑应被移除
   - 代码注释明确标记：`"Once the marketplace is public, this parameter and the fallback logic can be removed"`
   - **技术债务**：过渡代码可能长期存在，需要主动清理

2. **GitHub CLI 依赖**
   - 命令依赖 `gh` CLI 工具已安装且用户已认证
   - 无 `gh` 或认证失败时，AI 会收到错误但无优雅降级
   - 私有仓库需要 `repo` scope 的 token

3. **权限边界**
   - 通过 `gh api` 访问仓库需要适当的 GitHub token 权限
   - 私有仓库评论需要 `repo` scope
   - 无权限时 API 返回 404，可能被误认为无评论

4. **输出格式限制**
   - 评论格式化完全依赖 AI 遵循 prompt 指令
   - 无结构化验证，格式可能不一致
   - AI 可能不严格遵循输出格式要求

5. **上下文窗口限制**
   - PR 评论可能很多，超出 AI 上下文窗口
   - 大量评论时可能截断，导致信息丢失

### 边界条件

| 场景 | 行为 | 风险等级 |
|-----|------|---------|
| 无 PR 关联 | `gh pr view` 会失败，AI 需处理错误 | 中 |
| 无评论 | 按 prompt 要求返回 `"No comments found."` | 低 |
| 大量评论 | 受限于 AI 上下文窗口，可能截断 | 高 |
| 二进制文件评论 | `base64 -d` 可能产生乱码 | 低 |
| 已删除文件的评论 | API 可能返回 404 | 中 |
| 非 Git 仓库 | `gh` 命令会失败 | 中 |
| `gh` 未安装 | 命令执行失败 | 高 |
| `gh` 未认证 | API 返回 401/403 | 高 |
| 私有仓库无权限 | API 返回 404 | 中 |

### 改进建议

1. **移除过渡代码**
   - 市场发布后，删除 `getPromptWhileMarketplaceIsPrivate` 及相关逻辑
   - 或直接将命令完全委托给插件系统
   - 添加 TODO 和清理追踪 issue

2. **错误处理增强**
   - 在 prompt 中添加更详细的错误处理指导
   - 考虑添加预检查（如验证 `gh` 是否安装、是否认证）
   - 提供更友好的错误提示，而非原始 API 错误

3. **结构化输出**
   - 考虑使用工具调用（Tool Use）代替纯文本 prompt
   - 定义明确的输出 schema 供下游消费
   - 添加输出格式验证

4. **缓存机制**
   - 评论数据可添加短期缓存，避免重复 API 调用
   - 特别是 PR 元数据（number, headRepository）

5. **权限预检**
   - 在执行前验证 GitHub token 权限
   - 对私有仓库提前警告权限不足
   - 提示用户如何认证 `gh`

6. **与 review 命令整合**
   - `review.ts` 和 `pr_comments/index.ts` 都操作 PR
   - 考虑共享 PR 数据获取逻辑，减少重复 `gh` 调用
   - 统一 PR 相关的工具函数

7. **分页处理**
   - GitHub API 有分页限制，大量评论时需要处理分页
   - 当前实现未明确处理分页场景

8. **测试覆盖**
   - 当前无直接测试文件
   - 建议添加单元测试覆盖 `getPromptWhileMarketplaceIsPrivate` 逻辑
   - 测试各种边界条件（无 PR、无评论、API 错误等）

---

## 附录：相关代码片段

### createMovedToPluginCommand 工厂函数关键逻辑

```typescript
// src/commands/createMovedToPluginCommand.ts:40-63
async getPromptForCommand(
  args: string,
  context: ToolUseContext,
): Promise<ContentBlockParam[]> {
  if (process.env.USER_TYPE === 'ant') {
    return [
      {
        type: 'text',
        text: `This command has been moved to a plugin. Tell the user:

1. To install the plugin, run:
   claude plugin install ${pluginName}@claude-code-marketplace

2. After installation, use /${pluginName}:${pluginCommand} to run this command

3. For more information, see: https://github.com/anthropics/claude-code-marketplace/blob/main/${pluginName}/README.md

Do not attempt to run the command. Simply inform the user about the plugin installation.`,
      },
    ]
  }

  return getPromptWhileMarketplaceIsPrivate(args, context)
}
```

### 类似实现参考（security-review.ts）

`security-review.ts` 使用相同的工厂函数模式，但增加了 frontmatter 解析和 shell 命令执行能力，可作为功能增强的参考模板：

```typescript
// src/commands/security-review.ts
import { parseFrontmatter } from '../utils/frontmatterParser.js'
import { executeShellCommandsInPrompt } from '../utils/promptShellExecution.js'

export default createMovedToPluginCommand({
  name: 'security-review',
  // ...
  async getPromptWhileMarketplaceIsPrivate(_args, context) {
    const parsed = parseFrontmatter(SECURITY_REVIEW_MARKDOWN)
    const allowedTools = parseSlashCommandToolsFromFrontmatter(
      parsed.frontmatter['allowed-tools'],
    )
    const processedContent = await executeShellCommandsInPrompt(
      parsed.content,
      { ...context, /* ... */ },
      'security-review',
    )
    return [{ type: 'text', text: processedContent }]
  },
})
```

### 与 ghPrStatus.ts 的关联

```typescript
// src/utils/ghPrStatus.ts:46-106
export async function fetchPrStatus(): Promise<PrStatus | null> {
  // 类似的 gh pr view 调用模式
  const { stdout, code } = await execFileNoThrow(
    'gh',
    ['pr', 'view', '--json', 'number,url,reviewDecision,isDraft,headRefName,state'],
    { timeout: GH_TIMEOUT_MS, preserveOutputOnError: false },
  )
  // ...
}
```

---

## 总结

`pr_comments/index.ts` 是一个典型的 "moved to plugin" 过渡命令，其特点：

1. **简单代理模式**：本身不实现业务逻辑，通过 prompt 指导 AI 执行操作
2. **双路径执行**：根据 `USER_TYPE` 环境变量区分内部/外部用户体验
3. **外部依赖重**：依赖 `gh` CLI 和 GitHub API，无本地状态
4. **临时性质**：预期在插件市场公开后简化或移除

该命令展示了 Claude Code 中命令迁移到插件系统的标准模式，通过 `createMovedToPluginCommand` 工厂函数实现平滑过渡。
