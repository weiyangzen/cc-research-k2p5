# remote-setup 模块研究文档

## 1. 场景与职责

### 1.1 功能定位
`remote-setup`（命令名 `/web-setup`）是 Claude Code CLI 中用于**将本地 GitHub 凭据同步到 Claude.ai Web 端**的桥接命令。它解决了以下核心场景：

1. **GitHub 凭据复用**：用户在本地已配置 GitHub CLI (`gh`) 认证，希望无需重新走 OAuth 流程即可在 claude.ai/code 使用 GitHub 功能
2. **远程会话初始化**：为 CCR (Claude Code Remote) 云端会话提供 GitHub 访问能力，支持代码克隆、推送等操作
3. **替代 GitHub App 安装**：对于无法安装 GitHub App 的场景（如权限限制），提供 token 同步作为替代方案

### 1.2 业务价值
- **降低摩擦**：避免用户重复认证，复用本地已有的 `gh auth` 状态
- **企业场景支持**：某些组织不允许安装 GitHub App，token 同步成为唯一可行方案
- **功能完整性**：使远程会话能够访问私有仓库，支持完整的代码工作流

### 1.3 与其他模块的关系
```
remote-setup
├── 依赖输入
│   ├── GitHub CLI 安装状态 (ghAuthStatus.ts)
│   ├── Claude.ai OAuth 登录状态 (auth.ts)
│   └── 本地 GitHub Token (gh auth token)
├── 核心输出
│   ├── 同步 GitHub Token 到后端 (api.ts::importGithubToken)
│   └── 创建默认云端环境 (api.ts::createDefaultEnvironment)
└── 被使用方
    ├── /schedule 命令 (scheduleRemoteAgents.ts)
    ├── Teleport 功能 (teleport.tsx)
    └── 背景远程会话 (remoteSession.ts)
```

---

## 2. 功能点目的

### 2.1 命令入口 (`index.ts`)

| 属性 | 值 | 说明 |
|------|-----|------|
| 命令名 | `web-setup` | 用户输入 `/web-setup` 触发 |
| 类型 | `local-jsx` | 本地 JSX 交互式命令 |
| 可用性 | `claude-ai` | 仅限 Claude.ai OAuth 用户 |
| 功能开关 | `tengu_cobalt_lantern` | GrowthBook Feature Flag 控制 |
| 策略限制 | `allow_remote_sessions` | 组织策略可能禁用 |

### 2.2 核心功能流程

```
┌─────────────────┐
│  用户执行 /web-setup  │
└────────┬────────┘
         ▼
┌─────────────────┐
│ 检查 Claude 登录状态  │◄── isSignedIn()
└────────┬────────┘
         │ 未登录
         ▼
    报错: "Run /login first"
         │ 已登录
         ▼
┌─────────────────┐
│ 检查 GitHub CLI 状态  │◄── getGhAuthStatus()
└────────┬────────┘
         │ 未安装/未认证
         ▼
    打开浏览器到替代认证页
         │ 已认证
         ▼
┌─────────────────┐
│  获取 GitHub Token   │◄── gh auth token
└────────┬────────┘
         ▼
┌─────────────────┐
│  用户确认对话框      │◄── React Ink UI
└────────┬────────┘
         │ 取消
         ▼
    结束
         │ 确认
         ▼
┌─────────────────┐
│  上传 Token 到后端   │◄── importGithubToken()
└────────┬────────┘
         ▼
┌─────────────────┐
│  创建默认环境       │◄── createDefaultEnvironment()
└────────┬────────┘
         ▼
┌─────────────────┐
│  打开 claude.ai/code │◄── openBrowser()
└─────────────────┘
```

### 2.3 安全设计

#### Token 脱敏 (`RedactedGithubToken` 类)
```typescript
// api.ts 第 16-33 行
class RedactedGithubToken {
  readonly #value: string  // 私有字段
  reveal(): string         // 仅在 HTTP 请求时暴露
  toString(): '[REDACTED:gh-token]'
  toJSON(): '[REDACTED:gh-token]'
  [Symbol.for('nodejs.util.inspect.custom')](): '[REDACTED:gh-token]'
}
```

#### 错误处理
- **网络错误**：不暴露 token 内容到日志
- **无效 token**：返回特定错误码，引导用户重新登录
- **服务器错误**：带状态码的通用错误，避免信息泄露

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### CheckResult 类型 (`remote-setup.tsx` 第 13-22 行)
```typescript
type CheckResult =
  | { status: 'not_signed_in' }
  | { status: 'has_gh_token'; token: RedactedGithubToken }
  | { status: 'gh_not_installed' }
  | { status: 'gh_not_authenticated' }
```

#### Step 状态机 (`remote-setup.tsx` 第 74-81 行)
```typescript
type Step =
  | { name: 'checking' }
  | { name: 'confirm'; token: RedactedGithubToken }
  | { name: 'uploading' }
```

#### ImportTokenError 类型 (`api.ts` 第 39-43 行)
```typescript
type ImportTokenError =
  | { kind: 'not_signed_in' }
  | { kind: 'invalid_token' }
  | { kind: 'server'; status: number }
  | { kind: 'network' }
```

### 3.2 核心 API 调用

#### 导入 GitHub Token (`api.ts` 第 51-99 行)
```typescript
POST /v1/code/github/import-token
Headers:
  - Authorization: Bearer {accessToken}
  - anthropic-beta: ccr-byoc-2025-07-29
  - x-organization-uuid: {orgUUID}
Body:
  { token: string }

Response:
  200: { github_username: string }
  400: invalid_token
  401: not_signed_in
```

#### 创建默认环境 (`api.ts` 第 119-167 行)
```typescript
POST /v1/environment_providers/cloud/create
Body:
  {
    name: 'Default',
    kind: 'anthropic_cloud',
    config: {
      environment_type: 'anthropic',
      cwd: '/home/user',
      languages: [
        { name: 'python', version: '3.11' },
        { name: 'node', version: '20' }
      ],
      network_config: {
        allowed_hosts: [],
        allow_default_hosts: true
      }
    }
  }
```

### 3.3 协议与通信

#### OAuth 配置 (`constants/oauth.ts`)
- **生产环境**: `https://api.anthropic.com`
- **Staging**: `https://api-staging.anthropic.com`
- **本地开发**: `http://localhost:8000`

#### 认证流程
1. 从 `getClaudeAIOAuthTokens()` 获取 OAuth access token
2. 从 `getOrganizationUUID()` 获取组织 UUID
3. 构造 `Authorization: Bearer` 头
4. 添加 `anthropic-beta` 和 `x-organization-uuid` 头

### 3.4 命令集成

#### 在 `commands.ts` 中的注册 (第 91-95 行)
```typescript
const webCmd = feature('CCR_REMOTE_SETUP')
  ? (
      require('./commands/remote-setup/index.js') as typeof import('./commands/remote-setup/index.js')
    ).default
  : null
```

#### 命令列表注入 (第 320 行)
```typescript
...(webCmd ? [webCmd] : []),
```

---

## 4. 关键代码路径与文件引用

### 4.1 模块文件结构
```
src/commands/remote-setup/
├── index.ts           # 命令定义、功能开关、策略检查
├── remote-setup.tsx   # React Ink UI 组件、状态管理
└── api.ts             # 后端 API 调用、Token 脱敏
```

### 4.2 核心调用链

#### 命令触发
```
src/commands.ts:320
  └── src/commands/remote-setup/index.ts (webCmd)
        └── load: () => import('./remote-setup.js')
              └── src/commands/remote-setup/remote-setup.tsx::call()
```

#### 登录状态检查
```
remote-setup.tsx::checkLoginState()
  ├── api.ts::isSignedIn()
  │     └── utils/teleport/api.ts::prepareApiRequest()
  │           ├── utils/auth.ts::getClaudeAIOAuthTokens()
  │           └── services/oauth/client.ts::getOrganizationUUID()
  └── utils/github/ghAuthStatus.ts::getGhAuthStatus()
        └── execa('gh', ['auth', 'token'])
```

#### Token 上传
```
remote-setup.tsx::handleConfirm()
  └── api.ts::importGithubToken(token)
        └── axios.post('/v1/code/github/import-token')
```

#### 环境创建
```
remote-setup.tsx::handleConfirm()
  └── api.ts::createDefaultEnvironment()
        ├── utils/teleport/environments.ts::hasExistingEnvironment()
        │     └── axios.get('/v1/environment_providers')
        └── axios.post('/v1/environment_providers/cloud/create')
```

### 4.3 关键依赖文件

| 文件 | 用途 |
|------|------|
| `src/utils/github/ghAuthStatus.ts` | 检测 GitHub CLI 安装和认证状态 |
| `src/utils/browser.ts` | 跨平台浏览器打开 |
| `src/utils/teleport/api.ts` | OAuth 请求准备、Header 构造 |
| `src/utils/teleport/environments.ts` | 环境列表查询和创建 |
| `src/constants/oauth.ts` | API URL 配置 |
| `src/services/analytics/growthbook.ts` | 功能开关 `tengu_cobalt_lantern` |
| `src/services/policyLimits/index.ts` | 组织策略检查 `allow_remote_sessions` |

---

## 5. 依赖与外部交互

### 5.1 外部工具依赖

#### GitHub CLI (`gh`)
- **检测**: `which('gh')` 检查安装
- **认证检查**: `gh auth token` (stdout: 'ignore'，安全考虑)
- **Token 获取**: `gh auth token` (stdout: 'pipe'，仅在需要时)

#### 浏览器
- **macOS**: `open` 命令
- **Linux**: `xdg-open` 命令
- **Windows**: `rundll32 url,OpenURL` 或 `explorer`
- **自定义**: 支持 `BROWSER` 环境变量

### 5.2 后端 API 依赖

| 端点 | 方法 | 用途 |
|------|------|------|
| `/v1/code/github/import-token` | POST | 导入 GitHub Token |
| `/v1/environment_providers` | GET | 查询现有环境 |
| `/v1/environment_providers/cloud/create` | POST | 创建默认环境 |
| `/api/oauth/organizations/{org}/sync/github/auth` | GET | 检查 token 同步状态 (preconditions.ts) |

### 5.3 功能开关依赖

| Flag | 模块 | 说明 |
|------|------|------|
| `CCR_REMOTE_SETUP` | `commands.ts` | 命令是否编译包含 |
| `tengu_cobalt_lantern` | `index.ts` | 功能是否启用 |
| `allow_remote_sessions` | `policyLimits` | 组织策略是否允许 |

### 5.4 被依赖方

| 模块 | 用途 |
|------|------|
| `scheduleRemoteAgents.ts` | 检查 GitHub token 是否已同步 |
| `preconditions.ts::checkRepoForRemoteAccess()` | 分层检查仓库访问权限 |
| `remoteSession.ts` | 背景远程会话前置条件检查 |

---

## 6. 风险、边界与改进建议

### 6.1 安全风险

#### Token 泄露风险
- **现状**: `RedactedGithubToken` 类提供多层脱敏
- **风险点**: `execa('gh', ['auth', 'token'])` 返回的 token 在内存中短暂存在
- **缓解**: 使用私有字段 `#value`，限制 `reveal()` 调用点

#### 中间人攻击
- **现状**: 使用 `https://api.anthropic.com`，验证服务器证书
- **风险点**: 本地开发环境使用 `http://localhost`
- **缓解**: 生产环境强制 HTTPS

### 6.2 功能边界

#### 组织策略限制
```typescript
// 策略服务可能禁用远程会话
isPolicyAllowed('allow_remote_sessions') // 可能返回 false
```
- **表现**: 命令隐藏 (`isHidden: true`)
- **场景**: HIPAA 合规组织、高安全环境

#### 认证依赖
- **Claude.ai OAuth 必需**: API Key 用户无法使用
- **GitHub CLI 必需**: 无 `gh` 时引导到替代认证页

#### 环境创建最佳 effort
```typescript
// api.ts 第 141-144 行注释
// Token import succeeded. Environment creation is best-effort — if it
// fails, the web state machine routes to env-setup on landing
```

### 6.3 已知问题

#### 竞态条件
- **问题**: `checkLoginState()` 中先检查 `isSignedIn()`，再获取 token，期间状态可能变化
- **影响**: 极小，用户可重试

#### 错误信息不够具体
- **问题**: 网络错误统一返回 "Couldn't reach the server"
- **影响**: 用户难以区分 DNS/代理/防火墙问题

### 6.4 改进建议

#### 高优先级

1. **Token 刷新机制**
   - **现状**: 一次性导入，无自动刷新
   - **建议**: GitHub Token 过期时自动重新导入，或提示用户重新运行 `/web-setup`

2. **多账户支持**
   - **现状**: 仅支持单个 GitHub 账户
   - **建议**: 支持选择 `gh auth` 配置的多个账户

3. **状态查询命令**
   - **现状**: 无独立查询 token 同步状态的命令
   - **建议**: 添加 `/web-setup --status` 或集成到 `/status`

#### 中优先级

4. **更细粒度的权限提示**
   - **现状**: 用户只看到 "Connect GitHub to Claude?"
   - **建议**: 显示将授予的具体权限范围（读取仓库、推送代码等）

5. **失败重试机制**
   - **现状**: 网络错误直接失败
   - **建议**: 添加指数退避重试（参考 `axiosGetWithRetry`）

6. **企业 GitHub 支持**
   - **现状**: 仅支持 github.com
   - **建议**: 支持 GitHub Enterprise Server

#### 低优先级

7. **命令别名**
   - **现状**: 仅 `/web-setup`
   - **建议**: 添加 `/github-sync` 等更易记的别名

8. **批量环境创建**
   - **现状**: 仅创建默认环境
   - **建议**: 支持自定义环境配置（语言版本、网络规则等）

### 6.5 测试建议

| 测试场景 | 验证点 |
|----------|--------|
| 未登录 Claude | 正确提示 `/login` |
| 未安装 `gh` | 打开浏览器到替代认证页 |
| `gh` 未认证 | 打开浏览器到替代认证页 |
| Token 无效 | 提示重新运行 `gh auth login` |
| 服务器 500 | 友好错误提示，不暴露 token |
| 网络超时 | 15秒超时，优雅降级 |
| 策略禁用 | 命令隐藏，不可见 |
| 功能开关关闭 | 命令未注册 |

---

## 7. 附录

### 7.1 相关文档链接
- [Claude Code Remote 架构文档](https://claude.ai/code)
- [GitHub CLI 认证文档](https://cli.github.com/manual/gh_auth)
- [Anthropic OAuth API 文档](https://docs.anthropic.com/)

### 7.2 变更历史
| 日期 | 变更 | 作者 |
|------|------|------|
| 2025-03-31 | 初始研究文档 | Research Agent |

### 7.3 术语表
| 术语 | 说明 |
|------|------|
| CCR | Claude Code Remote，云端代码执行环境 |
| BYOC | Bring Your Own Cloud，用户自有云环境 |
| GrowthBook | 功能开关和实验平台 |
| `gh` | GitHub 官方命令行工具 |
| Token Sync | 将本地 GitHub Token 同步到 Claude.ai |
