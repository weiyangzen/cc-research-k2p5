# Research Document: install-github-app Command

## 1. 场景与职责

### 1.1 功能定位
`install-github-app` 是 Claude Code CLI 的一个本地 JSX 命令，用于**自动化设置 Claude GitHub Actions**，使用户能够在 GitHub Issues 和 Pull Requests 中通过 `@claude` 提及来触发 Claude Code 执行代码任务。

### 1.2 使用场景
- **仓库初始化**: 为 GitHub 仓库配置 Claude Code GitHub Actions 工作流
- **代码审查自动化**: 启用自动化的代码审查工作流 (`claude-review`)
- **Issue/PR 辅助**: 允许用户在 Issue 或 PR 评论中 `@claude` 来请求帮助
- **OAuth 集成**: 支持通过 Claude.ai 账号创建长期有效的访问令牌

### 1.3 目标用户
- 需要在 GitHub 仓库中使用 Claude Code 的开发者
- 希望自动化代码审查流程的团队
- 希望通过 GitHub Issues/PR 与 Claude 交互的用户

---

## 2. 功能点目的

### 2.1 核心功能模块

| 功能模块 | 目的 | 对应文件 |
|---------|------|---------|
| GitHub CLI 检查 | 验证 `gh` 命令行工具安装和认证状态 | `install-github-app.tsx` |
| 仓库选择 | 支持选择当前仓库或输入其他仓库 | `ChooseRepoStep.tsx` |
| GitHub App 安装 | 引导用户安装 Claude GitHub App | `InstallAppStep.tsx` |
| 工作流选择 | 选择要安装的工作流类型 | `WorkflowMultiselectDialog.tsx` |
| API 密钥配置 | 支持现有密钥、新密钥或 OAuth 令牌 | `ApiKeyStep.tsx`, `OAuthFlowStep.tsx` |
| 密钥管理 | 处理已存在的仓库密钥 | `CheckExistingSecretStep.tsx` |
| 工作流创建 | 在仓库中创建 GitHub Actions 工作流文件 | `setupGitHubActions.ts` |
| 进度展示 | 显示安装进度和状态 | `CreatingStep.tsx` |

### 2.2 支持的工作流类型

1. **`claude`** - @Claude Code: 在 Issues 和 PR 评论中通过 `@claude` 触发
2. **`claude-review`** - Claude Code Review: 在新建 PR 时自动进行代码审查

---

## 3. 具体技术实现

### 3.1 关键流程

```
check-gh → warnings → choose-repo → install-app → select-workflows 
    → api-key → oauth-flow (可选) → check-existing-secret → creating → success/error
```

**状态机流程详解:**

1. **`check-gh`**: 检查 GitHub CLI 安装和认证状态
   - 验证 `gh --version`
   - 验证 `gh auth status -a`
   - 检查必要权限: `repo`, `workflow`
   - 获取当前 Git 仓库 (`getGithubRepo()`)

2. **`warnings`**: 显示警告信息（如有）

3. **`choose-repo`**: 选择目标仓库
   - 支持使用当前仓库
   - 支持输入 `owner/repo` 格式或完整 GitHub URL
   - 验证仓库访问权限和管理员权限

4. **`install-app`**: 引导安装 Claude GitHub App
   - 打开浏览器访问 `https://github.com/apps/claude`

5. **`select-workflows`**: 选择要安装的工作流
   - 通过 `WorkflowMultiselectDialog` 组件
   - 默认选择 `['claude', 'claude-review']`

6. **`api-key`**: 配置 API 密钥
   - 使用现有本地密钥
   - 输入新密钥
   - 通过 OAuth 创建令牌（如果启用）

7. **`oauth-flow`** (可选): OAuth 认证流程
   - 使用 `OAuthService` 启动 OAuth 2.0 + PKCE 流程
   - 创建长期有效令牌（默认 1 年）
   - 令牌保存为 `CLAUDE_CODE_OAUTH_TOKEN`

8. **`check-existing-secret`**: 处理已存在的密钥
   - 检测 `ANTHROPIC_API_KEY` 是否已存在
   - 提供使用现有密钥或创建新密钥的选项

9. **`creating`**: 执行设置
   - 创建分支
   - 创建工作流文件
   - 设置仓库密钥
   - 打开 PR 创建页面

10. **`success`/`error`**: 完成或错误处理

### 3.2 关键数据结构

**State 类型定义** (从 `./types.js` 导入):
```typescript
type State = {
  step: 'check-gh' | 'warnings' | 'choose-repo' | 'install-app' | 
        'select-workflows' | 'api-key' | 'oauth-flow' | 'check-existing-secret' |
        'check-existing-workflow' | 'creating' | 'success' | 'error';
  selectedRepoName: string;
  currentRepo: string;
  useCurrentRepo: boolean;
  apiKeyOrOAuthToken: string;
  useExistingKey: boolean;
  currentWorkflowInstallStep: number;
  warnings: Warning[];
  secretExists: boolean;
  secretName: string;
  useExistingSecret: boolean;
  workflowExists: boolean;
  selectedWorkflows: Workflow[];
  selectedApiKeyOption: 'existing' | 'new' | 'oauth';
  authType: 'api_key' | 'oauth_token';
  workflowAction?: 'update' | 'skip' | 'exit';
  error?: string;
  errorReason?: string;
  errorInstructions?: string[];
}

type Warning = {
  title: string;
  message: string;
  instructions: string[];
}

type Workflow = 'claude' | 'claude-review';
```

### 3.3 核心协议与命令

**GitHub CLI 命令使用:**

| 目的 | 命令 |
|-----|------|
| 检查仓库权限 | `gh api repos/{repoName} --jq '.permissions.admin'` |
| 检查工作流文件 | `gh api repos/{repoName}/contents/.github/workflows/claude.yml --jq '.sha'` |
| 列出密钥 | `gh secret list --app actions --repo {repoName}` |
| 设置密钥 | `gh secret set {secretName} --body {value} --repo {repoName}` |
| 获取默认分支 | `gh api repos/{repoName} --jq '.default_branch'` |
| 获取分支 SHA | `gh api repos/{repoName}/git/ref/heads/{branch} --jq '.object.sha'` |
| 创建分支 | `gh api --method POST repos/{repoName}/git/refs -f ref=refs/heads/{branch} -f sha={sha}` |
| 创建/更新文件 | `gh api --method PUT repos/{repoName}/contents/{path} -f message={msg} -f content={base64} -f branch={branch} -f sha={sha}` |

**工作流文件模板:**
- 主工作流: `.github/workflows/claude.yml`
- 代码审查工作流: `.github/workflows/claude-code-review.yml`
- 模板内容来自 `src/constants/github-app.ts`

### 3.4 密钥处理逻辑

**支持的密钥名称:**
- `ANTHROPIC_API_KEY` (默认)
- `CLAUDE_CODE_OAUTH_TOKEN` (OAuth 模式)
- 自定义名称 (符合 `/^[a-zA-Z0-9_]+$/`)

**密钥替换逻辑:**
```typescript
if (secretName === 'CLAUDE_CODE_OAUTH_TOKEN') {
  // OAuth 令牌使用 claude_code_oauth_token 参数
  content = workflowContent.replace(
    /anthropic_api_key: \$\{\{ secrets\.ANTHROPIC_API_KEY \}\}/g,
    `claude_code_oauth_token: \${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}`,
  );
} else if (secretName !== 'ANTHROPIC_API_KEY') {
  // 自定义密钥名称
  content = workflowContent.replace(
    /anthropic_api_key: \$\{\{ secrets\.ANTHROPIC_API_KEY \}\}/g,
    `anthropic_api_key: \${{ secrets.${secretName} }}`,
  );
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 目录结构
```
src/commands/install-github-app/
├── index.ts                      # 命令定义和导出
├── install-github-app.tsx        # 主组件和状态机 (587 行)
├── setupGitHubActions.ts         # GitHub Actions 设置逻辑 (325 行)
├── types.ts                      # 类型定义 (缺失文件，但存在导入)
├── ApiKeyStep.tsx                # API 密钥选择步骤 UI
├── CheckExistingSecretStep.tsx   # 已存在密钥处理 UI
├── CheckGitHubStep.tsx           # GitHub CLI 检查 UI
├── ChooseRepoStep.tsx            # 仓库选择 UI
├── CreatingStep.tsx              # 进度展示 UI
├── ErrorStep.tsx                 # 错误展示 UI
├── ExistingWorkflowStep.tsx      # 已存在工作流处理 UI
├── InstallAppStep.tsx            # GitHub App 安装引导 UI
├── OAuthFlowStep.tsx             # OAuth 流程 UI
├── SuccessStep.tsx               # 成功状态 UI
└── WarningsStep.tsx              # 警告展示 UI
```

### 4.2 关键依赖文件

| 文件路径 | 用途 |
|---------|------|
| `src/commands.ts` | 命令注册 (`installGitHubApp`) |
| `src/constants/github-app.ts` | 工作流模板、PR 标题/内容、文档 URL |
| `src/components/WorkflowMultiselectDialog.tsx` | 工作流多选对话框 |
| `src/utils/auth.ts` | `getAnthropicApiKey()`, `isAnthropicAuthEnabled()`, `saveOAuthTokensIfNeeded()` |
| `src/utils/browser.ts` | `openBrowser()` |
| `src/utils/execFileNoThrow.ts` | `execFileNoThrow()` - 执行 GitHub CLI |
| `src/utils/git.ts` | `getGithubRepo()` - 获取当前 Git 仓库 |
| `src/utils/stringUtils.ts` | `plural()` - 复数形式处理 |
| `src/services/oauth/index.ts` | `OAuthService` - OAuth 2.0 流程 |
| `src/services/analytics/index.ts` | `logEvent()` - 分析事件上报 |
| `src/hooks/useExitOnCtrlCDWithKeybindings.ts` | Ctrl+C 退出处理 |
| `src/keybindings/useKeybinding.ts` | 键盘快捷键绑定 |
| `src/ink.js` | Ink 渲染组件 (Box, Text, Link 等) |

### 4.3 分析事件

```typescript
// 启动事件
'tengu_install_github_app_started'

// 步骤完成事件
'tengu_install_github_app_step_completed', { step: 'check-gh' | 'warnings' | 'choose-repo' | 'install-app' | 'select-workflows' | 'api-key' | 'oauth-flow' | 'check-existing-secret' | 'creating' }

// 错误事件
'tengu_install_github_app_error', { reason: 'missing_gh' | 'missing_scopes' | 'workflow_file_exists' | 'api_key_missing' | 'setup_github_actions_failed' }

// 设置事件
'tengu_setup_github_actions_started', { skip_workflow, has_api_key, using_default_secret_name, selected_claude_workflow, selected_claude_review_workflow, ...context }
'tengu_setup_github_actions_completed', { skip_workflow, has_api_key, auth_type, using_default_secret_name, ...context }
'tengu_setup_github_actions_failed', { reason, exit_code, ...context }

// OAuth 事件
'tengu_oauth_manual_entry'
'tengu_oauth_error', { error }
```

---

## 5. 依赖与外部交互

### 5.1 外部系统依赖

| 系统 | 交互方式 | 用途 |
|-----|---------|------|
| GitHub CLI (`gh`) | 命令行调用 | 仓库操作、密钥管理、文件创建 |
| GitHub API | 通过 `gh api` | 仓库信息获取、文件操作 |
| GitHub App | 浏览器打开 | `https://github.com/apps/claude` |
| OAuth 服务 | HTTP + 本地回调 | 令牌创建 (`OAuthService`) |
| 浏览器 | `openBrowser()` | 引导用户安装 App、创建 PR |

### 5.2 配置依赖

**环境变量:**
- `DISABLE_INSTALL_GITHUB_APP_COMMAND` - 禁用此命令
- `BROWSER` - 自定义浏览器路径
- `ANTHROPIC_API_KEY` - API 密钥来源

**全局配置:**
- `githubActionSetupCount` - 记录设置次数（用于提示系统）

### 5.3 服务依赖

```typescript
// 认证服务
getAnthropicApiKey(): string | null
isAnthropicAuthEnabled(): boolean
saveOAuthTokensIfNeeded(tokens: OAuthTokens): void

// OAuth 服务
OAuthService.startOAuthFlow(authURLHandler, options): Promise<OAuthTokens>
OAuthService.handleManualAuthCodeInput({ authorizationCode, state }): void
OAuthService.cleanup(): void

// 浏览器服务
openBrowser(url: string): Promise<boolean>

// Git 工具
getGithubRepo(): Promise<string | null>

// 执行工具
execFileNoThrow(file, args, options): Promise<{ stdout, stderr, code, error? }>
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

1. **缺失类型定义文件**
   - `types.ts` 文件被导入但不存在于目录中
   - 可能导致 TypeScript 编译错误或类型推断失败
   - **建议**: 创建缺失的 `types.ts` 文件

2. **GitHub CLI 依赖**
   - 强依赖 `gh` 命令行工具
   - 权限检查可能因 GitHub CLI 版本差异而失败
   - **缓解**: 有完善的错误提示和手动设置指南

3. **OAuth 令牌安全**
   - OAuth 令牌以明文形式传递给 GitHub Actions 密钥
   - 令牌有效期为 1 年（`365 * 24 * 60 * 60` 秒）
   - **建议**: 考虑更短的令牌有效期或支持令牌轮换

4. **并发问题**
   - `setupGitHubActions` 使用基于时间戳的分支名 (`add-claude-github-actions-${Date.now()}`)
   - 快速连续执行可能导致分支名冲突

### 6.2 边界情况

| 场景 | 处理方式 |
|-----|---------|
| 已存在工作流文件 | 提供 `update`/`skip`/`exit` 选项 |
| 已存在 API 密钥 | 提供使用现有或创建新密钥选项 |
| 无本地 API 密钥 | 强制进入 OAuth 或手动输入流程 |
| 仓库无管理员权限 | 显示警告但允许继续 |
| 网络中断 | 错误捕获和重试提示 |
| OAuth 流程取消 | 返回 API 密钥选择步骤 |

### 6.3 改进建议

1. **类型安全**
   ```typescript
   // 创建 src/commands/install-github-app/types.ts
   export type Workflow = 'claude' | 'claude-review';
   
   export interface Warning {
     title: string;
     message: string;
     instructions: string[];
   }
   
   export interface State {
     step: 'check-gh' | 'warnings' | 'choose-repo' | 'install-app' | 
           'select-workflows' | 'api-key' | 'oauth-flow' | 'check-existing-secret' |
           'check-existing-workflow' | 'creating' | 'success' | 'error';
     selectedRepoName: string;
     currentRepo: string;
     useCurrentRepo: boolean;
     apiKeyOrOAuthToken: string;
     useExistingKey: boolean;
     currentWorkflowInstallStep: number;
     warnings: Warning[];
     secretExists: boolean;
     secretName: string;
     useExistingSecret: boolean;
     workflowExists: boolean;
     selectedWorkflows: Workflow[];
     selectedApiKeyOption: 'existing' | 'new' | 'oauth';
     authType: 'api_key' | 'oauth_token';
     workflowAction?: 'update' | 'skip' | 'exit';
     error?: string;
     errorReason?: string;
     errorInstructions?: string[];
   }
   ```

2. **错误处理增强**
   - 添加网络超时重试机制
   - 提供更详细的错误诊断信息
   - 支持导出错误日志

3. **用户体验改进**
   - 支持从多个本地仓库中选择
   - 提供工作流预览功能
   - 支持自定义工作流文件名

4. **安全性增强**
   - 支持 OIDC 令牌交换而非长期令牌
   - 添加密钥轮换提醒
   - 支持细粒度权限配置

5. **测试覆盖**
   - 当前未发现测试文件
   - 建议添加单元测试和集成测试
   - 模拟 GitHub CLI 响应进行测试

### 6.4 监控与指标

当前已实现的分析事件覆盖了主要流程节点，建议增加:
- 步骤耗时统计
- 错误率监控
- 用户选择偏好（OAuth vs API Key）
- 工作流类型选择分布

---

## 7. 附录

### 7.1 命令注册信息

```typescript
// src/commands/install-github-app/index.ts
const installGitHubApp = {
  type: 'local-jsx',
  name: 'install-github-app',
  description: 'Set up Claude GitHub Actions for a repository',
  availability: ['claude-ai', 'console'],
  isEnabled: () => !isEnvTruthy(process.env.DISABLE_INSTALL_GITHUB_APP_COMMAND),
  load: () => import('./install-github-app.js'),
} satisfies Command
```

### 7.2 提示系统集成

```typescript
// src/services/tips/tipRegistry.ts
{
  id: 'install-github-app',
  content: async () =>
    'Run /install-github-app to tag @claude right from your Github issues and PRs',
  cooldownSessions: 10,
  isRelevant: async () => !getGlobalConfig().githubActionSetupCount,
}
```

### 7.3 工作流模板常量

详见 `src/constants/github-app.ts`:
- `WORKFLOW_CONTENT` - 主工作流模板
- `CODE_REVIEW_PLUGIN_WORKFLOW_CONTENT` - 代码审查工作流模板
- `PR_TITLE` - PR 标题
- `PR_BODY` - PR 内容说明
- `GITHUB_ACTION_SETUP_DOCS_URL` - 手动设置文档链接
