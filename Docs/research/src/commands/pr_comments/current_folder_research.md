# pr_comments 命令深入研究文档

## 1. 场景与职责

### 1.1 功能定位
`pr_comments` 是 Claude Code CLI 的一个内置斜杠命令 (`/pr-comments`)，用于**获取并展示 GitHub Pull Request 的评论信息**。该命令属于 GitHub 生态集成的一部分，与 `/review`、`/commit-push-pr` 等命令共同构成完整的 PR 工作流支持。

### 1.2 使用场景
- **代码审查准备**：在审查 PR 前快速获取所有评论上下文
- **评论汇总**：将 PR-level 评论和代码行级评论整合展示
- **离线分析**：通过 GitHub CLI (`gh`) 获取数据，无需浏览器

### 1.3 架构角色
该命令采用 **"Moved to Plugin" 模式** —— 即核心逻辑已迁移至插件市场 (`claude-code-marketplace`)，但保留一个**兼容层**供外部用户使用（市场公开前）。

---

## 2. 功能点目的

### 2.1 核心功能
| 功能 | 说明 |
|------|------|
| PR 信息获取 | 使用 `gh pr view` 获取 PR 编号和仓库信息 |
| 评论分类获取 | 分别获取 PR-level 评论 (`/issues/{number}/comments`) 和 review 评论 (`/pulls/{number}/comments`) |
| 代码上下文 | 对于代码评论，获取关联的 `diff_hunk`、`path`、`line` 等信息 |
| 格式化输出 | 以 Markdown 格式展示评论，包含作者、文件位置、代码片段和评论内容 |

### 2.2 输出格式示例
```markdown
## Comments

- @author file.ts#line:
  ```diff
  [diff_hunk from the API response]
  ```
  > quoted comment text

  [any replies indented]
```

### 2.3 双模式运行
| 用户类型 | 行为 |
|---------|------|
| `USER_TYPE=ant` (内部员工) | 提示用户安装插件 `claude plugin install pr-comments@claude-code-marketplace` |
| 外部用户 | 执行内置的 `getPromptWhileMarketplaceIsPrivate` 逻辑，直接获取 PR 评论 |

---

## 3. 具体技术实现

### 3.1 文件结构
```
src/commands/pr_comments/
└── index.ts          # 命令定义与配置 (50 行)
```

### 3.2 关键代码实现

#### 3.2.1 命令创建模式
使用 `createMovedToPluginCommand` 工厂函数创建命令：

```typescript
// src/commands/pr_comments/index.ts
import { createMovedToPluginCommand } from '../createMovedToPluginCommand.js'

export default createMovedToPluginCommand({
  name: 'pr-comments',
  description: 'Get comments from a GitHub pull request',
  progressMessage: 'fetching PR comments',
  pluginName: 'pr-comments',
  pluginCommand: 'pr-comments',
  async getPromptWhileMarketplaceIsPrivate(args) {
    return [
      {
        type: 'text',
        text: `...prompt content...`,
      },
    ]
  },
})
```

#### 3.2.2 createMovedToPluginCommand 工厂
位于 `src/commands/createMovedToPluginCommand.ts` (65 行)：

```typescript
type Options = {
  name: string
  description: string
  progressMessage: string
  pluginName: string
  pluginCommand: string
  getPromptWhileMarketplaceIsPrivate: (
    args: string,
    context: ToolUseContext,
  ) => Promise<ContentBlockParam[]>
}

export function createMovedToPluginCommand({...}: Options): Command {
  return {
    type: 'prompt',
    name,
    description,
    progressMessage,
    contentLength: 0, // Dynamic content
    userFacingName() { return name },
    source: 'builtin',
    async getPromptForCommand(args, context): Promise<ContentBlockParam[]> {
      if (process.env.USER_TYPE === 'ant') {
        // 返回插件安装指引
        return [{
          type: 'text',
          text: `This command has been moved to a plugin. Tell the user:\n\n1. To install...`
        }]
      }
      return getPromptWhileMarketplaceIsPrivate(args, context)
    },
  }
}
```

#### 3.2.3 外部用户 Prompt 逻辑
Prompt 指示模型执行以下 GitHub CLI 操作：

1. **获取 PR 信息**
   ```bash
   gh pr view --json number,headRepository
   ```

2. **获取 PR-level 评论**
   ```bash
   gh api /repos/{owner}/{repo}/issues/{number}/comments
   ```

3. **获取 Review 评论（代码行级）**
   ```bash
   gh api /repos/{owner}/{repo}/pulls/{number}/comments
   ```
   关注字段：`body`, `diff_hunk`, `path`, `line`

4. **获取代码内容（如需要）**
   ```bash
   gh api /repos/{owner}/{repo}/contents/{path}?ref={branch} | jq .content -r | base64 -d
   ```

### 3.3 数据结构

#### 3.3.1 Command 类型定义
```typescript
// src/types/command.ts
export type PromptCommand = {
  type: 'prompt'
  progressMessage: string
  contentLength: number
  argNames?: string[]
  allowedTools?: string[]
  model?: string
  source: SettingSource | 'builtin' | 'mcp' | 'plugin' | 'bundled'
  // ... 其他字段
  getPromptForCommand(
    args: string,
    context: ToolUseContext,
  ): Promise<ContentBlockParam[]>
}
```

#### 3.3.2 命令注册
在 `src/commands.ts` 中注册：
```typescript
import pr_comments from './commands/pr_comments/index.js'

const COMMANDS = memoize((): Command[] => [
  // ... 其他命令
  pr_comments,
  // ...
])
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件
| 文件路径 | 职责 | 代码行数 |
|---------|------|---------|
| `src/commands/pr_comments/index.ts` | 命令定义与 Prompt 模板 | 50 |
| `src/commands/createMovedToPluginCommand.ts` | 工厂函数，实现双模式逻辑 | 65 |
| `src/commands.ts` | 命令注册与导出 | 754 |
| `src/types/command.ts` | Command 类型定义 | 216 |

### 4.2 依赖文件
| 文件路径 | 用途 |
|---------|------|
| `src/utils/ghPrStatus.ts` | PR 状态获取工具（相关但非直接依赖） |
| `src/utils/promptShellExecution.ts` | Prompt 中 shell 命令执行（同类命令使用） |
| `src/utils/plugins/loadPluginCommands.ts` | 插件命令加载（插件模式使用） |
| `src/utils/plugins/officialMarketplace.ts` | 官方市场配置 |

### 4.3 相关命令
| 命令 | 文件 | 关联性 |
|------|------|--------|
| `/review` | `src/commands/review.ts` | 同类 PR 审查命令 |
| `/commit-push-pr` | `src/commands/commit-push-pr.ts` | 使用类似的 `gh pr view` 命令 |
| `/security-review` | `src/commands/security-review.ts` | 同样使用 `createMovedToPluginCommand` |

---

## 5. 依赖与外部交互

### 5.1 运行时依赖
```
pr_comments/index.ts
└── createMovedToPluginCommand (本地工具函数)
    └── @anthropic-ai/sdk (ContentBlockParam 类型)
```

### 5.2 外部工具依赖
| 工具 | 用途 | 必需性 |
|------|------|--------|
| `gh` (GitHub CLI) | 获取 PR 信息和评论 | 必需 |
| `jq` | JSON 解析 | 推荐 |
| `base64` | 解码文件内容 | 条件必需 |

### 5.3 环境变量
| 变量 | 影响 |
|------|------|
| `USER_TYPE=ant` | 切换到插件安装指引模式 |
| `IS_DEMO` | 影响内部命令是否显示 |

### 5.4 插件生态交互
- **目标插件**: `pr-comments@claude-code-marketplace`
- **市场地址**: `anthropics/claude-code-marketplace`
- **插件命令**: `/pr-comments:pr-comments`

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 功能降级风险
- **问题**: 命令核心逻辑已迁移至插件，内置版本仅为兼容层
- **影响**: 外部用户获得的功能可能滞后于插件版本
- **缓解**: 市场公开后引导用户迁移到插件

#### 6.1.2 GitHub CLI 依赖
- **问题**: 完全依赖 `gh` 命令，无 `gh` 时命令会失败
- **影响**: 未安装 GitHub CLI 的用户无法使用
- **代码体现**: Prompt 中直接嵌入 `gh` 命令，无前置检查

#### 6.1.3 权限与认证
- **问题**: 依赖 `gh` 的认证状态，无显式权限检查
- **影响**: 未登录或无权访问仓库时命令失败

### 6.2 边界情况

| 场景 | 行为 |
|------|------|
| 非 Git 仓库 | `gh pr view` 会失败，模型需处理错误 |
| 无 PR 关联当前分支 | `gh pr view` 返回空 |
| PR 无评论 | 按 Prompt 指示返回 "No comments found." |
| 大量评论 | 所有评论数据一次性加载，可能触发 token 限制 |
| 私有仓库 | 依赖 `gh` 的认证权限 |

### 6.3 改进建议

#### 6.3.1 短期改进
1. **添加 `gh` 前置检查**
   ```typescript
   // 在 getPromptWhileMarketplaceIsPrivate 中添加
   const checkGh = `!\`which gh || echo "GitHub CLI not installed"\``
   ```

2. **Token 预算保护**
   - 对大型 PR 的评论添加分页或截断逻辑
   - 在 Prompt 中添加评论数量限制指示

3. **错误处理增强**
   - 为常见的 `gh` 错误（401/404）添加特定处理提示

#### 6.3.2 长期改进
1. **迁移至官方插件**
   - 市场公开后移除此兼容层
   - 或保留为仅内部员工使用

2. **缓存机制**
   - 添加 PR 评论缓存，避免重复 API 调用
   - 类似 `src/utils/ghPrStatus.ts` 中的超时机制

3. **交互增强**
   - 支持评论筛选（按作者、时间、文件）
   - 支持评论回复/解决状态显示

### 6.4 代码质量观察

#### 6.4.1 优点
- **模式复用**: 使用 `createMovedToPluginCommand` 统一处理"迁移到插件"的场景
- **简洁实现**: 50 行代码完成核心功能定义
- **清晰分离**: 内部/外部用户逻辑完全分离

#### 6.4.2 技术债务
- **硬编码 URL**: GitHub API 路径硬编码在 Prompt 字符串中
- **无类型安全**: GitHub API 响应无 TypeScript 类型定义
- **测试缺失**: 无单元测试覆盖（未发现测试文件）

---

## 7. 附录

### 7.1 相关代码片段

#### GitHub API 调用模式（来自 Prompt）
```
gh api /repos/{owner}/{repo}/issues/{number}/comments  # PR-level comments
gh api /repos/{owner}/{repo}/pulls/{number}/comments   # Review comments
```

#### 类似命令对比
| 命令 | 获取数据 | 输出形式 |
|------|---------|---------|
| `/pr-comments` | PR 评论 | 格式化 Markdown |
| `/review` | PR diff | 代码审查报告 |
| `/commit-push-pr` | 本地变更 | 创建 PR |

### 7.2 文件引用速查
```
src/commands/pr_comments/index.ts              # 本命令定义
src/commands/createMovedToPluginCommand.ts     # 工厂函数
src/commands.ts                                 # 命令注册 (line 36, 294)
src/types/command.ts                            # 类型定义
src/utils/ghPrStatus.ts                         # PR 状态工具（相关）
```
