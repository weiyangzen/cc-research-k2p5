# src/cli/handlers 目录研究文档

## 1. 场景与职责

`src/cli/handlers` 目录是 Claude Code CLI 的子命令处理器集合，负责实现所有非交互式子命令的业务逻辑。这些处理器被设计为**懒加载（lazy-loaded）**模块，仅在对应子命令被调用时动态导入，以优化启动性能。

### 1.1 架构定位

```
src/main.tsx (CLI 入口)
    ↓ 动态导入
src/cli/handlers/*.ts (子命令处理器)
    ↓ 调用
src/services/* (服务层)
src/utils/* (工具层)
```

### 1.2 核心职责

| 文件 | 对应命令 | 职责描述 |
|------|----------|----------|
| `agents.ts` | `claude agents` | 列出所有配置的 Agent，包括内置、用户自定义、项目级、插件提供的 Agent |
| `auth.ts` | `claude auth login/status/logout` | 处理 OAuth 认证流程、查看认证状态、登出 |
| `autoMode.ts` | `claude auto-mode defaults/config/critique` | 自动模式分类器规则管理（查看默认规则、有效配置、AI 评审） |
| `mcp.tsx` | `claude mcp *` | MCP 服务器管理（添加、删除、列表、获取详情、从 Desktop 导入） |
| `plugins.ts` | `claude plugin *`, `claude plugin marketplace *` | 插件生命周期管理（安装、卸载、启用、禁用、更新）和市场源管理 |
| `util.tsx` | `claude setup-token/doctor/install` | 杂项命令（长期令牌设置、健康检查、安装脚本） |

---

## 2. 功能点目的

### 2.1 agents.ts - Agent 列表展示

**目的**：为用户提供清晰的 Agent 配置概览，支持多源 Agent 的优先级展示。

**关键功能**：
- 按来源分组展示（User/Project/Local/Managed/Plugin/Built-in）
- 显示 Agent 覆盖关系（高优先级源覆盖低优先级源）
- 展示 Agent 的模型配置和内存设置

### 2.2 auth.ts - 认证管理

**目的**：处理 Claude Code 与 Claude.ai/Console 的 OAuth 认证流程。

**关键功能**：
- **login**: 支持浏览器 OAuth 流程、环境变量刷新令牌快速登录、SSO 登录
- **status**: 多格式输出（JSON/Text），展示认证方法、API Provider、组织信息
- **logout**: 清理认证状态和相关缓存

### 2.3 autoMode.ts - 自动模式规则管理

**目的**：让用户能够查看和评审自动模式（Auto Mode）的分类器规则。

**关键功能**：
- **defaults**: 导出默认的分类器规则（allow/soft_deny/environment）
- **config**: 展示合并后的有效配置（用户设置 + 默认值）
- **critique**: 使用 AI 模型评审用户自定义规则的质量

### 2.4 mcp.tsx - MCP 服务器管理

**目的**：管理 Model Context Protocol (MCP) 服务器的配置和连接。

**关键功能**：
- **serve**: 启动 MCP 服务器模式
- **add-json**: 通过 JSON 配置添加服务器（stdio/SSE/HTTP）
- **add-from-claude-desktop**: 从 Claude Desktop 导入配置
- **remove**: 按作用域删除服务器配置
- **list**: 并发检查所有服务器健康状态
- **get**: 展示单个服务器的详细配置和状态
- **reset-project-choices**: 重置项目级服务器的用户选择

### 2.5 plugins.ts - 插件系统管理

**目的**：完整的插件生命周期管理和市场源配置。

**关键功能**：
- **validate**: 验证插件 manifest 和内容的合法性
- **list**: 列出已安装插件（支持 JSON 输出、显示可用插件）
- **install/uninstall**: 安装/卸载插件（支持多作用域）
- **enable/disable**: 启用/禁用插件（支持 --all 批量禁用）
- **update**: 更新插件到最新版本
- **marketplace add/list/remove/update**: 市场源的完整 CRUD

### 2.6 util.tsx - 杂项工具

**目的**：提供不属于其他分类的实用命令。

**关键功能**：
- **setup-token**: 交互式长期认证令牌设置（1年有效期）
- **doctor**: 运行健康检查（使用 React TUI 渲染）
- **install**: 执行安装脚本

---

## 3. 具体技术实现

### 3.1 懒加载模式

所有 handlers 通过动态导入在 `src/main.tsx` 中注册：

```typescript
// src/main.tsx 中的注册示例
program.command('agents')
  .description('List configured agents')
  .action(async () => {
    const { agentsHandler } = await import('./cli/handlers/agents.js')
    await agentsHandler()
    process.exit(0)
  })
```

**优势**：
- 启动时不加载未使用的命令代码
- 减少内存占用和启动时间
- 允许 handlers 依赖较重的模块（如 React、MCP SDK）

### 3.2 统一退出处理

`src/cli/exit.ts` 提供标准化的 CLI 退出辅助函数：

```typescript
export function cliError(msg?: string): never {
  if (msg) console.error(msg)
  process.exit(1)
  return undefined as never  // TypeScript 类型收窄
}

export function cliOk(msg?: string): never {
  if (msg) process.stdout.write(msg + '\n')
  process.exit(0)
  return undefined as never
}
```

### 3.3 关键数据结构

#### Agent 定义 (`src/tools/AgentTool/loadAgentsDir.ts`)

```typescript
type AgentDefinition = 
  | BuiltInAgentDefinition    // 内置 Agent
  | CustomAgentDefinition     // 用户/项目/策略配置
  | PluginAgentDefinition     // 插件提供

interface BaseAgentDefinition {
  agentType: string
  whenToUse: string
  tools?: string[]
  disallowedTools?: string[]
  mcpServers?: AgentMcpServerSpec[]
  hooks?: HooksSettings
  model?: string
  effort?: EffortValue
  permissionMode?: PermissionMode
  maxTurns?: number
  memory?: AgentMemoryScope
  // ... 更多字段
}
```

#### MCP 服务器配置 (`src/services/mcp/types.ts`)

```typescript
type McpServerConfig =
  | McpStdioServerConfig      // 本地子进程
  | McpSSEServerConfig        // Server-Sent Events
  | McpHTTPServerConfig       // HTTP 流
  | McpWebSocketServerConfig  // WebSocket
  | McpSdkServerConfig        // SDK 内部

type ScopedMcpServerConfig = McpServerConfig & { scope: ConfigScope }
```

#### AutoMode 规则 (`src/utils/permissions/yoloClassifier.ts`)

```typescript
type AutoModeRules = {
  allow: string[]        // 自动批准的操作描述
  soft_deny: string[]    // 需要确认的操作描述
  environment: string[]  // 环境上下文信息
}
```

### 3.4 核心流程

#### OAuth 登录流程 (`auth.ts`)

```
authLogin()
├── 参数验证 (--console 和 --claudeai 互斥)
├── 环境变量刷新令牌快速路径 (CLAUDE_CODE_OAUTH_REFRESH_TOKEN)
│   ├── 调用 refreshOAuthToken()
│   └── 调用 installOAuthTokens()
└── 浏览器 OAuth 流程
    ├── 创建 OAuthService
    ├── startOAuthFlow() - 打开浏览器
    ├── installOAuthTokens()
    │   ├── performLogout() - 清理旧状态
    │   ├── getOauthProfileFromOauthToken() - 获取用户信息
    │   ├── storeOAuthAccountInfo() - 存储账户信息
    │   ├── saveOAuthTokensIfNeeded() - 存储令牌
    │   ├── fetchAndStoreUserRoles() - 获取角色
    │   └── createAndStoreApiKey() - 创建 API 密钥 (Console 用户)
    └── validateForceLoginOrg() - 验证强制登录组织
```

#### MCP 服务器健康检查流程 (`mcp.tsx`)

```
mcpListHandler()
├── getAllMcpConfigs() - 获取所有配置
├── pMap() 并发检查（并发度由 getMcpServerConnectionBatchSize() 控制）
│   └── checkMcpServerHealth()
│       ├── connectToServer() - 尝试连接
│       └── 返回状态: "✓ Connected" / "! Needs authentication" / "✗ Failed"
└── gracefulShutdown() - 清理连接
```

#### 插件安装流程 (`plugins.ts`)

```
pluginInstallHandler(plugin, options)
├── 作用域验证 (user/project/local)
├── setUseCoworkPlugins(true) - 启用协作模式（如需要）
├── logEvent() - 记录遥测
└── installPlugin(plugin, scope)
    ├── parsePluginIdentifier() - 解析插件标识
    ├── installPluginOp() - 核心安装逻辑
    │   ├── 下载/验证插件
    │   ├── 解压到作用域目录
    │   └── 更新配置
    └── process.exit(0) 或 handlePluginCommandError()
```

---

## 4. 关键代码路径与文件引用

### 4.1 Handler 入口文件

| Handler 文件 | 行数 | 导出函数 | 注册位置 (main.tsx) |
|-------------|------|----------|---------------------|
| `agents.ts` | 70 | `agentsHandler` | ~4278 |
| `auth.ts` | 330 | `authLogin`, `authStatus`, `authLogout`, `installOAuthTokens` | ~4110-4135 |
| `autoMode.ts` | 170 | `autoModeDefaultsHandler`, `autoModeConfigHandler`, `autoModeCritiqueHandler` | ~4289-4309 |
| `mcp.tsx` | 362 | `mcpServeHandler`, `mcpRemoveHandler`, `mcpListHandler`, `mcpGetHandler`, `mcpAddJsonHandler`, `mcpAddFromDesktopHandler`, `mcpResetChoicesHandler` | ~3900-3958 |
| `plugins.ts` | 878 | `pluginValidateHandler`, `pluginListHandler`, `marketplaceAddHandler`, `marketplaceListHandler`, `marketplaceRemoveHandler`, `marketplaceUpdateHandler`, `pluginInstallHandler`, `pluginUninstallHandler`, `pluginEnableHandler`, `pluginDisableHandler`, `pluginUpdateHandler`, `VALID_INSTALLABLE_SCOPES`, `VALID_UPDATE_SCOPES` | ~4147-4263 |
| `util.tsx` | 110 | `setupTokenHandler`, `doctorHandler`, `installHandler` | ~4267-4401 |

### 4.2 关键依赖路径

#### agents.ts 依赖链
```
src/cli/handlers/agents.ts
├── src/tools/AgentTool/agentDisplay.ts
│   └── src/utils/settings/constants.ts
├── src/tools/AgentTool/loadAgentsDir.ts
│   ├── src/tools/AgentTool/builtInAgents.ts
│   ├── src/utils/plugins/loadPluginAgents.ts
│   └── src/utils/markdownConfigLoader.ts
└── src/utils/cwd.ts
```

#### auth.ts 依赖链
```
src/cli/handlers/auth.ts
├── src/commands/logout/logout.ts
├── src/services/analytics/index.ts
├── src/services/oauth/client.ts
│   ├── src/constants/oauth.ts
│   └── src/utils/auth.ts
├── src/services/oauth/getOauthProfile.ts
├── src/utils/auth.ts
├── src/utils/config.ts
├── src/utils/model/providers.ts
└── src/utils/status.ts
```

#### mcp.tsx 依赖链
```
src/cli/handlers/mcp.tsx
├── src/services/mcp/auth.ts
├── src/services/mcp/client.ts
│   ├── @modelcontextprotocol/sdk/client/*.js
│   └── src/services/mcp/SdkControlTransport.ts
├── src/services/mcp/config.ts
├── src/services/mcp/types.ts
├── src/services/mcp/utils.ts
├── src/components/MCPServerDesktopImportDialog.tsx
├── src/state/AppState.tsx
└── src/utils/gracefulShutdown.ts
```

#### plugins.ts 依赖链
```
src/cli/handlers/plugins.ts
├── src/services/plugins/pluginCliCommands.ts
│   └── src/services/plugins/pluginOperations.ts
├── src/utils/plugins/marketplaceManager.ts
├── src/utils/plugins/pluginLoader.ts
├── src/utils/plugins/validatePlugin.ts
└── src/utils/plugins/schemas.ts
```

### 4.3 配置作用域系统

所有 handlers 遵循统一的配置作用域层级：

```
local (项目内 .claude/settings.json)
    ↓ 可被覆盖
project (项目 .claude/ 目录)
    ↓ 可被覆盖  
user (全局 ~/.claude/)
    ↓ 可被覆盖
policy (企业策略管理)
```

MCP 服务器额外支持：
- `.mcp.json` - 项目级 MCP 配置
- `dynamic` - 命令行 `--mcp-config` 动态配置

---

## 5. 依赖与外部交互

### 5.1 外部 SDK 依赖

| SDK/库 | 用途 | 涉及 Handler |
|--------|------|-------------|
| `@modelcontextprotocol/sdk` | MCP 客户端连接 | mcp.tsx |
| `@anthropic-ai/sdk` | AI 模型调用（autoMode critique） | autoMode.ts |
| `@commander-js/extra-typings` | CLI 参数解析 | 所有 handlers 通过 main.tsx |
| `ink` (React) | TUI 渲染 | mcp.tsx, util.tsx |
| `p-map` | 并发控制 | mcp.tsx |
| `figures` | CLI 图标 | plugins.ts |

### 5.2 系统/环境交互

| 交互类型 | 具体行为 | 涉及 Handler |
|----------|----------|-------------|
| 文件系统 | 读写 `~/.claude/`, `.claude/`, `.mcp.json` | mcp.tsx, plugins.ts |
| 浏览器 | 打开 OAuth 登录页面 | auth.ts |
| 子进程 | 启动 MCP stdio 服务器 | mcp.tsx |
| 网络 | OAuth token 交换、API 调用 | auth.ts, autoMode.ts |
| Keychain | 存储/读取 OAuth 令牌 | auth.ts |

### 5.3 遥测事件

Handlers 记录的关键遥测事件：

```typescript
// auth.ts
tengu_oauth_flow_start
tengu_oauth_success
tengu_oauth_storage_warning
tengu_login_from_refresh_token

// mcp.tsx
tengu_mcp_start
tengu_mcp_delete
tengu_mcp_list
tengu_mcp_get
tengu_mcp_add

// plugins.ts
tengu_plugin_list_command
tengu_marketplace_added
tengu_marketplace_removed
tengu_marketplace_updated
tengu_plugin_install_command
tengu_plugin_uninstall_command
tengu_plugin_enable_command
tengu_plugin_disable_command
tengu_plugin_update_command

// util.tsx
tengu_setup_token_command
tengu_doctor_command
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 进程退出处理风险

**问题**：handlers 中广泛使用 `process.exit()`，可能导致：
- 异步操作未完成就被强制退出
- 资源泄漏（MCP 子进程、文件句柄）

**缓解措施**：
- `mcpListHandler` 和 `mcpGetHandler` 使用 `gracefulShutdown(0)` 替代直接 exit
- `cliError`/`cliOk` 提供统一的退出点

**建议**：将所有 handlers 迁移到 `gracefulShutdown` 模式。

#### 6.1.2 MCP 服务器安全风险

**问题**：`mcp list` 和 `mcp get` 命令会实际启动 stdio MCP 服务器进行健康检查，可能执行恶意代码。

**缓解措施**：
- 命令描述中明确警告："Only use this command in directories you trust"
- 跳过信任对话框（隐式信任）

**建议**：考虑添加 `--skip-health-check` 选项让用户控制此行为。

#### 6.1.3 OAuth 令牌泄露风险

**问题**：`CLAUDE_CODE_OAUTH_REFRESH_TOKEN` 环境变量支持可能被意外提交到 shell 历史或日志。

**缓解措施**：
- 令牌通过 keychain/安全存储保存，不在内存中长期保留
- 刷新时进行 scope 验证

### 6.2 边界情况

#### 6.2.1 配置优先级边界

| 场景 | 预期行为 | 实际风险 |
|------|----------|----------|
| 同名 Agent 多源定义 | 高优先级源覆盖低优先级 | 用户可能 unaware 覆盖关系 |
| MCP 服务器同名冲突 | 后加载的配置覆盖前者 | 可能导致意外的服务器行为 |
| 插件作用域冲突 | 同一插件多作用域安装 | `plugin list` 会显示多个条目 |

#### 6.2.2 并发边界

- **MCP 健康检查**：使用 `p-map` 限制并发数（`getMcpServerConnectionBatchSize()`），避免同时启动过多子进程
- **插件操作**：当前为串行执行，大量插件时可能较慢

### 6.3 改进建议

#### 6.3.1 架构改进

1. **统一错误处理**：
   ```typescript
   // 建议：引入 Result 类型替代抛出异常
   type Result<T, E = Error> = { success: true; data: T } | { success: false; error: E }
   ```

2. **提取公共逻辑**：
   - 所有 handlers 都包含类似的遥测、错误处理、退出逻辑
   - 建议创建 `BaseHandler` 抽象类或高阶函数包装

3. **配置验证集中化**：
   - 当前作用域验证散落在各 handler 中
   - 建议在 commander 层使用自定义 argParser 统一验证

#### 6.3.2 功能改进

1. **Agent Handler**：
   - 添加 `--json` 输出格式支持（当前仅文本）
   - 支持按 source 过滤（`--source user,project`）

2. **Auth Handler**：
   - 添加 `auth whoami` 子命令显示当前用户详细信息
   - 支持令牌过期时间提醒

3. **MCP Handler**：
   - `mcp list` 添加 `--format table/json/yaml` 选项
   - 支持 MCP 服务器分组/标签管理
   - 添加 `mcp test <name>` 命令测试单个服务器

4. **Plugin Handler**：
   - 添加 `plugin search <keyword>` 搜索市场
   - 支持插件版本锁定（`plugin install name@version`）
   - 添加 `plugin outdated` 列出可更新插件

#### 6.3.3 测试建议

当前 handlers 缺乏单元测试。建议：

1. **引入集成测试框架**：
   - 使用内存文件系统 mock 文件操作
   - mock OAuth 服务进行 auth 测试
   - mock MCP 服务器进行 mcp 测试

2. **测试覆盖重点**：
   - 配置作用域合并逻辑
   - 错误处理和退出码
   - 遥测事件正确性

3. **示例测试结构**：
   ```typescript
   describe('agentsHandler', () => {
     it('should list agents grouped by source', async () => {
       // 准备：创建临时 agent 配置
       // 执行：调用 agentsHandler
       // 断言：验证输出包含预期分组
     })
     
     it('should indicate overridden agents', async () => {
       // 测试同名 Agent 覆盖显示
     })
   })
   ```

#### 6.3.4 文档改进

1. 为每个 handler 添加 JSDoc 示例：
   ```typescript
   /**
    * MCP 服务器列表处理器
    * @example
    * // 列出所有服务器及其健康状态
    * await mcpListHandler()
    * // 输出:
    * // Checking MCP server health...
    * // server1: npx -y @modelcontextprotocol/server-filesystem /tmp - ✓ Connected
    */
   ```

2. 添加架构决策记录（ADR）说明懒加载设计选择。

---

## 7. 附录

### 7.1 文件统计

```
src/cli/handlers/
├── agents.ts      (70 行)   - 简单列表展示
├── auth.ts        (330 行)  - 复杂 OAuth 流程
├── autoMode.ts    (170 行)  - AI 辅助规则评审
├── mcp.tsx        (362 行)  - MCP 管理（含 React TUI）
├── plugins.ts     (878 行)  - 最复杂，完整插件生命周期
├── util.tsx       (110 行)  - 杂项工具
```

### 7.2 变更历史（通过 Git 分析）

- `mcp.tsx` 和 `plugins.ts` 是变更最频繁的文件，与 MCP/Plugin 功能快速迭代相关
- `auth.ts` 相对稳定，仅在 OAuth 流程调整时有变更
- `util.tsx` 作为杂项收集器，持续有新命令加入

### 7.3 相关配置键

```json
{
  "mcpServers": {},           // MCP 服务器配置
  "installedPlugins": {},     // 已安装插件记录
  "marketplaces": {},         // 市场源配置
  "autoMode": {               // 自动模式规则
    "allow": [],
    "soft_deny": [],
    "environment": []
  },
  "oauthAccount": {}          // OAuth 账户信息
}
```

---

*文档生成时间：2026-03-31*
*研究范围：src/cli/handlers/*
*排除范围：README、docs、Docs 目录（按用户要求）*
