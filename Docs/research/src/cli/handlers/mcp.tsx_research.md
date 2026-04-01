# mcp.tsx 深度研究文档

## 文件信息
- **路径**: `src/cli/handlers/mcp.tsx`
- **大小**: 56,167 bytes
- **类型**: CLI 子命令处理器 (React/JSX)

---

## 场景与职责

`mcp.tsx` 是 Claude Code CLI 的 `claude mcp` 子命令处理器，提供完整的 **MCP (Model Context Protocol) 服务器管理功能**。MCP 是 Anthropic 推出的开放协议，用于标准化 AI 助手与外部工具、数据源的集成。

### 支持的子命令

| 子命令 | 功能 |
|--------|------|
| `mcp serve` | 在当前目录启动 MCP 服务器模式 |
| `mcp add` | 添加 MCP 服务器配置（支持交互式/JSON） |
| `mcp add-json` | 通过 JSON 添加 MCP 服务器 |
| `mcp add-from-claude-desktop` | 从 Claude Desktop 导入配置 |
| `mcp remove` | 移除 MCP 服务器配置 |
| `mcp list` | 列出所有配置的 MCP 服务器及其健康状态 |
| `mcp get` | 查看特定 MCP 服务器的详细信息 |
| `mcp reset-project-choices` | 重置项目级 MCP 服务器选择 |

---

## 功能点目的

### 1. MCP 服务器生命周期管理
- **添加**: 支持 stdio/SSE/HTTP/WebSocket 多种传输类型
- **移除**: 支持按 scope 精确删除，自动清理安全存储
- **健康检查**: 并发检查所有服务器连接状态

### 2. 配置作用域 (Scope) 管理
- **local**: 本地配置（项目私有，存储在 `.claude/settings.local.json`）
- **project**: 项目配置（共享，存储在 `.mcp.json`）
- **user**: 用户配置（全局，存储在 `~/.claude/settings.json`）

### 3. 安全与合规
- **企业策略**: 支持 `allowedMcpServers` / `deniedMcpServers` 策略
- **去重**: 自动检测并抑制重复的插件/claude.ai 服务器
- **保留名称**: 阻止添加 "claude-in-chrome" 等保留名称

### 4. OAuth 认证集成
- 支持 SSE/HTTP 服务器的 OAuth 2.0 认证流程
- 自动处理令牌刷新和吊销
- XAA (Cross-App Access) 支持

---

## 具体技术实现

### 核心数据结构

```typescript
// MCP 服务器配置 (来自 services/mcp/types.ts)
type McpServerConfig =
  | McpStdioServerConfig      # { type?: 'stdio', command, args?, env? }
  | McpSSEServerConfig        # { type: 'sse', url, headers?, oauth? }
  | McpHTTPServerConfig       # { type: 'http', url, headers?, oauth? }
  | McpWebSocketServerConfig  # { type: 'ws', url, headers? }
  | McpSdkServerConfig        # { type: 'sdk', name }
  | McpClaudeAIProxyServerConfig  # { type: 'claudeai-proxy', url, id }
  | McpSSEIDEServerConfig     # { type: 'sse-ide', url, ideName }
  | McpWebSocketIDEServerConfig   # { type: 'ws-ide', url, ideName }

type ScopedMcpServerConfig = McpServerConfig & {
  scope: ConfigScope  # 'local' | 'project' | 'user' | 'dynamic' | 'enterprise' | 'claudeai'
  pluginSource?: string
}

// 连接结果类型
 type MCPServerConnection =
  | ConnectedMCPServer    # { type: 'connected', client, capabilities, ... }
  | FailedMCPServer       # { type: 'failed', error? }
  | NeedsAuthMCPServer    # { type: 'needs-auth' }
  | PendingMCPServer      # { type: 'pending', reconnectAttempt? }
  | DisabledMCPServer     # { type: 'disabled' }
```

### 关键流程

#### 1. 添加 MCP 服务器 (mcpAddJsonHandler)

```
mcpAddJsonHandler(name, json, options)
  ├── 名称验证: /^[a-zA-Z0-9_-]+$/
  ├── 保留名称检查: isClaudeInChromeMCPServer, isComputerUseMCPServer
  ├── 企业配置检查: doesEnterpriseMcpConfigExist()
  ├── JSON 解析: safeParseJSON()
  ├── 配置验证: McpServerConfigSchema.safeParse()
  ├── 策略检查:
  │   ├── isMcpServerDenied()      # 检查 denylist
  │   └── isMcpServerAllowedByPolicy()  # 检查 allowlist
  ├── 作用域检查: 确保目标 scope 中不存在同名服务器
  ├── 保存配置:
  │   ├── project scope: writeMcpjsonFile()  # 原子写入 .mcp.json
  │   ├── user scope: saveGlobalConfig()
  │   └── local scope: saveCurrentProjectConfig()
  └── 客户端密钥保存: saveMcpClientSecret() (如需要)
```

#### 2. 移除 MCP 服务器 (mcpRemoveHandler)

```
mcpRemoveHandler(name, options)
  ├── 查找现有配置: getMcpConfigByName(name)
  ├── 清理安全存储 (SSE/HTTP 类型):
  │   ├── clearServerTokensFromLocalStorage()
  │   └── clearMcpClientConfig()
  ├── 分支: 指定了 scope?
  │   ├── 是: 直接从指定 scope 移除
  │   └── 否: 检查所有 scopes
  │       ├── 仅存在于一个 scope: 直接移除
  │       └── 存在于多个 scopes: 提示用户指定 scope
  └── 输出结果: cliOk() / cliError()
```

#### 3. 列出服务器 (mcpListHandler)

```
mcpListHandler()
  ├── 获取所有配置: getAllMcpConfigs()
  ├── 并发健康检查: pMap(entries, checkMcpServerHealth, { concurrency })
  │   └── checkMcpServerHealth()
  │       ├── connectToServer()  # 尝试连接
  │       └── 返回状态: '✓ Connected' | '! Needs authentication' | '✗ Failed'
  └── 输出结果: 名称 + 配置 + 状态
```

#### 4. 获取服务器详情 (mcpGetHandler)

```
mcpGetHandler(name)
  ├── 查找配置: getMcpConfigByName(name)
  ├── 健康检查: checkMcpServerHealth()
  └── 输出详细信息:
      ├── 基础信息: Scope, Status
      ├── SSE/HTTP: Type, URL, Headers, OAuth 配置
      ├── stdio: Type, Command, Args, Environment
      └── 移除提示
```

#### 5. 从 Claude Desktop 导入 (mcpAddFromDesktopHandler)

```
mcpAddFromDesktopHandler(options)
  ├── 确定 scope: ensureConfigScope(options.scope)
  ├── 读取 Desktop 配置: readClaudeDesktopMcpServers()
  ├── 渲染交互式对话框:
  │   └── MCPServerDesktopImportDialog (React 组件)
  │       ├── 显示可导入的服务器列表
  │       ├── 用户选择要导入的服务器
  │       └── 处理导入逻辑
  └── 完成回调: unmount()
```

### 关键代码路径

```typescript
// 健康检查函数
async function checkMcpServerHealth(
  name: string,
  server: ScopedMcpServerConfig
): Promise<string> {
  try {
    const result = await connectToServer(name, server)
    if (result.type === 'connected') return '✓ Connected'
    if (result.type === 'needs-auth') return '! Needs authentication'
    return '✗ Failed to connect'
  } catch {
    return '✗ Connection error'
  }
}

// mcp serve - 启动 MCP 服务器模式
export async function mcpServeHandler({ debug, verbose }): Promise<void> {
  const providedCwd = cwd()
  await stat(providedCwd)  // 验证目录存在
  
  const { setup } = await import('../../setup.js')
  await setup(providedCwd, 'default', false, false, undefined, false)
  
  const { startMCPServer } = await import('../../entrypoints/mcp.js')
  await startMCPServer(providedCwd, debug ?? false, verbose ?? false)
}

// 重置项目选择
export async function mcpResetChoicesHandler(): Promise<void> {
  saveCurrentProjectConfig(current => ({
    ...current,
    enabledMcpjsonServers: [],
    disabledMcpjsonServers: [],
    enableAllProjectMcpServers: false
  }))
  cliOk('All project-scoped (.mcp.json) server approvals...')
}
```

---

## 依赖与外部交互

### 直接依赖

| 模块 | 路径 | 用途 |
|------|------|------|
| MCPServerDesktopImportDialog | `src/components/MCPServerDesktopImportDialog.js` | Desktop 导入对话框 |
| render | `src/ink.js` | React 渲染 |
| KeybindingSetup | `src/keybindings/KeybindingProviderSetup.js` | 快捷键设置 |
| mcp/auth | `src/services/mcp/auth.js` | MCP OAuth 认证 |
| mcp/client | `src/services/mcp/client.js` | MCP 客户端连接 |
| mcp/config | `src/services/mcp/config.js` | MCP 配置管理 |
| mcp/types | `src/services/mcp/types.js` | 类型定义 |
| mcp/utils | `src/services/mcp/utils.js` | MCP 工具函数 |
| AppStateProvider | `src/state/AppState.js` | 应用状态 |
| config | `src/utils/config.js` | 配置读写 |
| gracefulShutdown | `src/utils/gracefulShutdown.js` | 优雅关闭 |
| cliError/cliOk | `src/cli/exit.js` | CLI 退出辅助 |

### 依赖模块详解

#### 1. services/mcp/config.ts
- **`addMcpConfig()`**: 添加 MCP 服务器配置
- **`removeMcpConfig()`**: 移除配置
- **`getAllMcpConfigs()`**: 获取所有配置（合并所有 scopes）
- **`getMcpConfigByName()`**: 按名称查找配置
- **`getMcpConfigsByScope()`**: 按 scope 获取配置
- **`dedupPluginMcpServers()`**: 去重插件服务器
- **`dedupClaudeAiMcpServers()`**: 去重 claude.ai 连接器
- **`filterMcpServersByPolicy()`**: 按企业策略过滤

#### 2. services/mcp/client.ts
- **`connectToServer()`**: 连接到 MCP 服务器
  - 支持 stdio/SSE/HTTP/WebSocket 传输
  - 处理 OAuth 认证
  - 返回连接结果（connected/failed/needs-auth）
- **`getMcpServerConnectionBatchSize()`**: 获取并发连接批次大小

#### 3. services/mcp/auth.ts
- **`clearMcpClientConfig()`**: 清除客户端配置
- **`clearServerTokensFromLocalStorage()`**: 清除存储的令牌
- **`getMcpClientConfig()`**: 获取客户端配置
- **`readClientSecret()`**: 读取客户端密钥（交互式）
- **`saveMcpClientSecret()`**: 保存客户端密钥

#### 4. services/mcp/utils.ts
- **`describeMcpConfigFilePath()`**: 描述配置文件路径
- **`ensureConfigScope()`**: 验证并规范化 scope
- **`getScopeLabel()`**: 获取 scope 的可读标签

### 配置存储位置

| Scope | 存储位置 |
|-------|----------|
| user | `~/.claude/settings.json` (mcpServers 字段) |
| project | `./.mcp.json` |
| local | `~/.claude/settings.json` (project-specific) |
| enterprise | `/etc/claude/managed-mcp.json` (macOS: `/Library/Application Support/...`) |

---

## 风险、边界与改进建议

### 风险点

1. **企业策略绕过风险**
   - 缓解: `addMcpConfig` 检查 `isMcpServerDenied` 和 `isMcpServerAllowedByPolicy`
   - 注意: SDK 类型服务器被策略检查排除（`c.type === 'sdk'`）

2. **敏感信息泄露**
   - 风险: `mcp get` 可能显示敏感 headers
   - 缓解: OAuth 相关字段（client_secret）从安全存储读取，不直接显示

3. **并发连接风险**
   - 配置: `MCP_SERVER_CONNECTION_BATCH_SIZE` 控制并发数（默认 3）
   - 风险: 大量服务器同时连接可能导致资源耗尽

4. **保留名称冲突**
   - 当前: 阻止 "claude-in-chrome" 和 "computer-use" 相关名称
   - 风险: 新保留名称需要代码更新

### 边界情况

| 场景 | 行为 |
|------|------|
| 名称包含非法字符 | 抛出错误，提示有效字符 |
| 企业配置已存在 | 阻止添加，提示企业配置有独占控制 |
| 服务器被策略拒绝 | 抛出错误，提示被 denylist 阻止 |
| 同名服务器多 scopes | 提示用户指定 scope |
| 移除时清理安全存储 | 自动清除 tokens 和 client config |
| .mcp.json 不存在 | 健康检查跳过，不报错 |

### 改进建议

1. **用户体验**
   - 添加 `mcp edit` 子命令编辑现有配置
   - 支持配置导入/导出（完整备份）
   - 添加 `mcp test <name>` 测试单个服务器连接

2. **安全增强**
   - 敏感字段（headers 中的 Authorization）在输出时脱敏
   - 添加配置变更审计日志
   - 支持配置签名验证

3. **功能扩展**
   - 支持 MCP 服务器分组/标签
   - 添加服务器依赖管理（启动顺序）
   - 支持动态配置热重载

4. **性能优化**
   - 健康检查支持超时配置
   - 添加缓存避免重复连接测试
   - 支持并行连接限制动态调整

5. **测试覆盖**
   - 添加各 scope 配置的单元测试
   - 测试策略过滤逻辑
   - 测试并发连接边界

---

## 相关文件引用

```
src/cli/handlers/mcp.tsx
├── src/components/MCPServerDesktopImportDialog.js
│   └── MCPServerDesktopImportDialog
├── src/ink.js
│   └── render
├── src/keybindings/KeybindingProviderSetup.js
│   └── KeybindingSetup
├── src/services/mcp/auth.js
│   ├── clearMcpClientConfig
│   ├── clearServerTokensFromLocalStorage
│   ├── getMcpClientConfig
│   ├── readClientSecret
│   └── saveMcpClientSecret
├── src/services/mcp/client.js
│   ├── connectToServer
│   └── getMcpServerConnectionBatchSize
├── src/services/mcp/config.js
│   ├── addMcpConfig
│   ├── dedupClaudeAiMcpServers
│   ├── dedupPluginMcpServers
│   ├── filterMcpServersByPolicy
│   ├── getAllMcpConfigs
│   ├── getMcpConfigByName
│   ├── getMcpConfigsByScope
│   └── removeMcpConfig
├── src/services/mcp/types.js
│   └── ConfigScope, McpServerConfig, etc.
├── src/services/mcp/utils.js
│   ├── describeMcpConfigFilePath
│   ├── ensureConfigScope
│   └── getScopeLabel
├── src/state/AppState.js
│   └── AppStateProvider
├── src/utils/config.js
│   ├── getCurrentProjectConfig
│   ├── getGlobalConfig
│   └── saveCurrentProjectConfig
├── src/utils/gracefulShutdown.js
│   └── gracefulShutdown
├── src/utils/platform.js
│   └── getPlatform
├── src/utils/claudeDesktop.js
│   └── readClaudeDesktopMcpServers
└── src/cli/exit.js
    ├── cliError
    └── cliOk
```

---

## 附录：MCP 服务器配置示例

### stdio 类型
```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/path/to/dir"],
      "env": { "NODE_ENV": "production" }
    }
  }
}
```

### SSE 类型（带 OAuth）
```json
{
  "mcpServers": {
    "slack": {
      "type": "sse",
      "url": "https://mcp.slack.com/sse",
      "oauth": {
        "clientId": "xxx",
        "callbackPort": 8080
      }
    }
  }
}
```

### HTTP 类型
```json
{
  "mcpServers": {
    "api": {
      "type": "http",
      "url": "https://api.example.com/mcp",
      "headers": { "Authorization": "Bearer token" }
    }
  }
}
```
