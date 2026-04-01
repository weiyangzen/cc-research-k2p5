# Claude in Chrome 模块研究文档

**研究范围**: `src/utils/claudeInChrome/`  
**研究时间**: 2026-04-01  
**执行器**: kimi (k2p5)

---

## 1. 场景与职责

### 1.1 核心定位

`claudeInChrome` 模块是 Claude Code CLI 中负责 **Chrome 浏览器自动化集成** 的核心组件。它通过 MCP (Model Context Protocol) 协议与 Chrome 浏览器扩展通信，实现以下能力：

- **浏览器控制**: 导航页面、点击元素、填写表单、滚动页面
- **页面分析**: 读取页面内容、查找元素、执行 JavaScript
- **调试支持**: 读取控制台日志、网络请求监控
- **多媒体**: 截图、GIF 录制、图片上传
- **标签页管理**: 创建/切换标签页、获取标签页上下文

### 1.2 使用场景

| 场景 | 说明 |
|------|------|
| Web 自动化测试 | 自动填写表单、点击按钮、验证页面状态 |
| 数据抓取 | 从网页提取结构化数据 |
| 调试辅助 | 查看控制台错误、网络请求分析 |
| 演示录制 | 录制操作 GIF 用于文档或分享 |
| 集成验证 | 验证 Web 应用的功能和外观 |

### 1.3 架构位置

```
Claude Code CLI
├── src/utils/claudeInChrome/          # 本模块
│   ├── common.ts                      # 共享常量与工具
│   ├── setup.ts                       # 安装与配置逻辑
│   ├── setupPortable.ts               # 可移植的安装检测
│   ├── mcpServer.ts                   # MCP 服务器实现
│   ├── chromeNativeHost.ts            # Chrome Native Host
│   ├── prompt.ts                      # 系统提示词
│   └── toolRendering.tsx              # 工具渲染 UI
├── src/skills/bundled/claudeInChrome.ts # Skill 注册
├── src/services/mcp/client.ts         # MCP 客户端连接
└── Chrome Extension                   # 浏览器端 (外部)
```

---

## 2. 功能点目的

### 2.1 功能模块划分

| 模块 | 文件 | 功能目的 |
|------|------|----------|
| **配置与检测** | `common.ts`, `setup.ts`, `setupPortable.ts` | 检测浏览器安装、配置 Native Host、管理扩展状态 |
| **通信桥接** | `chromeNativeHost.ts` | 实现 Chrome Native Messaging 协议，作为浏览器扩展与 CLI 的桥梁 |
| **MCP 服务** | `mcpServer.ts` | 创建 MCP 服务器实例，提供浏览器自动化工具 |
| **UI 渲染** | `toolRendering.tsx` | 自定义工具调用和结果的终端渲染 |
| **提示词** | `prompt.ts` | 提供浏览器自动化的系统提示词 |
| **Skill 集成** | `src/skills/bundled/claudeInChrome.ts` | 将功能打包为可启用的 Skill |

### 2.2 支持的工具列表

基于 `@ant/claude-for-chrome-mcp` 包，提供以下工具：

| 工具名 | 功能 |
|--------|------|
| `javascript_tool` | 在页面执行 JavaScript |
| `read_page` | 读取页面内容 (CDP accessibility tree) |
| `find` | 查找页面元素 |
| `form_input` | 填写表单输入 |
| `computer` | 计算机使用 (点击、输入、滚动、拖拽) |
| `navigate` | 导航到 URL |
| `resize_window` | 调整窗口大小 |
| `gif_creator` | 录制/停止 GIF |
| `upload_image` | 上传图片到页面 |
| `get_page_text` | 获取页面纯文本 |
| `tabs_context_mcp` | 获取标签页上下文 |
| `tabs_create_mcp` | 创建新标签页 |
| `update_plan` | 更新执行计划 |
| `read_console_messages` | 读取控制台消息 |
| `read_network_requests` | 读取网络请求 |
| `shortcuts_list` | 列出快捷键 |
| `shortcuts_execute` | 执行快捷键 |

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 启动流程

```
CLI 启动
  ↓
检查 --chrome / --no-chrome 标志
  ↓
shouldEnableClaudeInChrome() 判断是否启用
  ↓
setupClaudeInChrome() 生成 MCP 配置
  ↓
MCP 客户端连接 (in-process 模式)
  ↓
createClaudeForChromeMcpServer() 创建服务器
  ↓
通过 Unix Socket / Named Pipe 与 Chrome 扩展通信
```

#### 3.1.2 Native Host 启动流程

```
Chrome 扩展启动
  ↓
读取 Native Host manifest (com.anthropics.claude_code_browser_extension.json)
  ↓
启动 chrome-native-host 进程
  ↓
runChromeNativeHost() 执行
  ↓
ChromeNativeHost.start() 创建 Socket Server
  ↓
监听 Unix Socket / Windows Named Pipe
  ↓
MCP 服务器连接 Socket
  ↓
双向转发消息 (Chrome ↔ MCP)
```

#### 3.1.3 工具调用流程

```
模型请求工具调用 (mcp__claude-in-chrome__*)
  ↓
MCPTool.call() 执行
  ↓
MCP 客户端发送请求到 Socket
  ↓
ChromeNativeHost 转发到 Chrome 扩展
  ↓
扩展在浏览器执行操作
  ↓
结果返回给 Native Host
  ↓
转发给 MCP 服务器
  ↓
返回给 Claude Code
```

### 3.2 数据结构

#### 3.2.1 浏览器配置 (CHROMIUM_BROWSERS)

```typescript
// src/utils/claudeInChrome/common.ts
export const CHROMIUM_BROWSERS: Record<ChromiumBrowser, BrowserConfig> = {
  chrome: {
    name: 'Google Chrome',
    macos: {
      appName: 'Google Chrome',
      dataPath: ['Library', 'Application Support', 'Google', 'Chrome'],
      nativeMessagingPath: ['Library', 'Application Support', 'Google', 'Chrome', 'NativeMessagingHosts'],
    },
    linux: {
      binaries: ['google-chrome', 'google-chrome-stable'],
      dataPath: ['.config', 'google-chrome'],
      nativeMessagingPath: ['.config', 'google-chrome', 'NativeMessagingHosts'],
    },
    windows: {
      dataPath: ['Google', 'Chrome', 'User Data'],
      registryKey: 'HKCU\\Software\\Google\\Chrome\\NativeMessagingHosts',
    },
  },
  // ... brave, arc, edge, chromium, vivaldi, opera
}
```

#### 3.2.2 Native Host Manifest

```json
{
  "name": "com.anthropics.claude_code_browser_extension",
  "description": "Claude Code Browser Extension Native Host",
  "path": "/path/to/chrome-native-host-wrapper",
  "type": "stdio",
  "allowed_origins": [
    "chrome-extension://fcoeoabgfenejglbffodgkkbkcdhcgfn/"
  ]
}
```

#### 3.2.3 Chrome 上下文配置

```typescript
// src/utils/claudeInChrome/mcpServer.ts
export interface ClaudeForChromeContext {
  serverName: string
  logger: Logger
  socketPath: string
  getSocketPaths: () => string[]
  clientTypeId: string
  onAuthenticationError: () => void
  onToolCallDisconnected: () => string
  onExtensionPaired: (deviceId: string, name: string) => void
  getPersistedDeviceId: () => string | undefined
  bridgeConfig?: {
    url: string
    getUserId: () => Promise<string | undefined>
    getOAuthToken: () => Promise<string>
    devUserId?: string
  }
  initialPermissionMode?: PermissionMode
  callAnthropicMessages?: (req: AnthropicMessagesRequest) => Promise<AnthropicMessagesResponse>
  trackEvent?: (eventName: string, metadata?: Record<string, unknown>) => void
}
```

### 3.3 通信协议

#### 3.3.1 Chrome Native Messaging 协议

```
消息格式:
[4 bytes: message length (little-endian)] + [JSON payload]

示例消息流:
1. Chrome 发送: { type: "ping" }
2. Host 响应: { type: "pong", timestamp: 1234567890 }
3. MCP 发送: { type: "tool_request", method: "navigate", params: { url: "..." } }
4. Chrome 响应: { type: "tool_response", result: {...} }
```

#### 3.3.2 Socket 通信 (MCP ↔ Native Host)

```
Unix: /tmp/claude-mcp-browser-bridge-{username}/{pid}.sock
Windows: \\.\pipe\claude-mcp-browser-bridge-{username}

消息格式与 Native Messaging 相同 (length-prefixed JSON)
```

### 3.4 关键命令/接口

#### 3.4.1 CLI 入口命令

| 命令 | 处理函数 | 说明 |
|------|----------|------|
| `--claude-in-chrome-mcp` | `runClaudeInChromeMcpServer()` | 启动 MCP 服务器进程 |
| `--chrome-native-host` | `runChromeNativeHost()` | 启动 Native Host 进程 |

#### 3.4.2 核心 API

```typescript
// common.ts
export function detectAvailableBrowser(): Promise<ChromiumBrowser | null>
export function openInChrome(url: string): Promise<boolean>
export function getSecureSocketPath(): string
export function getAllSocketPaths(): string[]
export function isClaudeInChromeMCPServer(name: string): boolean

// setup.ts
export function shouldEnableClaudeInChrome(chromeFlag?: boolean): boolean
export function shouldAutoEnableClaudeInChrome(): boolean
export function setupClaudeInChrome(): { mcpConfig, allowedTools, systemPrompt }
export function isChromeExtensionInstalled(): Promise<boolean>

// mcpServer.ts
export function createChromeContext(env?: Record<string, string>): ClaudeForChromeContext
export function runClaudeInChromeMcpServer(): Promise<void>

// chromeNativeHost.ts
export function runChromeNativeHost(): Promise<void>
export function sendChromeMessage(message: string): void
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件清单

| 文件 | 行数 | 职责 |
|------|------|------|
| `common.ts` | 540 | 浏览器配置、路径管理、Socket 管理、浏览器检测 |
| `setup.ts` | 400 | 启用逻辑、Native Host 安装、Manifest 管理 |
| `setupPortable.ts` | 233 | 可移植的扩展检测逻辑 |
| `mcpServer.ts` | 293 | MCP 服务器创建、上下文配置、Bridge 配置 |
| `chromeNativeHost.ts` | 527 | Native Host 实现、消息转发、Socket Server |
| `prompt.ts` | 83 | 系统提示词、Skill 提示 |
| `toolRendering.tsx` | 262 | 工具调用/结果的自定义渲染 |

### 4.2 关键代码路径

#### 4.2.1 启动检测路径

```
src/entrypoints/cli.tsx:72-78
  → --claude-in-chrome-mcp 处理

src/main.tsx (间接)
  → src/services/mcp/config.ts:636-639 (阻止添加同名服务器)
  → src/services/mcp/client.ts:905-924 (in-process 服务器创建)
```

#### 4.2.2 Native Host 安装路径

```
src/utils/claudeInChrome/setup.ts:91-171 (setupClaudeInChrome)
  → createWrapperScript() (创建包装脚本)
  → installChromeNativeHostManifest() (安装 manifest)
    → getNativeMessagingHostsDirs() (获取安装目录)
    → registerWindowsNativeHosts() (Windows 注册表)
```

#### 4.2.3 工具渲染路径

```
src/services/mcp/client.ts:1977-1982
  → isClaudeInChromeMCPServer() 检测
  → claudeInChromeToolRendering().getClaudeInChromeMCPToolOverrides()
    → src/utils/claudeInChrome/toolRendering.tsx:221-258
```

#### 4.2.4 Skill 注册路径

```
src/skills/bundled/claudeInChrome.ts
  → registerBundledSkill({
       name: 'claude-in-chrome',
       allowedTools: CLAUDE_IN_CHROME_MCP_TOOLS,
       isEnabled: () => shouldAutoEnableClaudeInChrome(),
       getPromptForCommand: ...
     })
```

### 4.3 外部依赖包

| 包名 | 用途 |
|------|------|
| `@ant/claude-for-chrome-mcp` | MCP 服务器实现、工具定义、BROWSER_TOOLS |
| `@modelcontextprotocol/sdk` | MCP 协议实现 (Client/Server/Transport) |

---

## 5. 依赖与外部交互

### 5.1 内部依赖

#### 5.1.1 被调用方 (本模块调用)

| 被调用模块 | 用途 |
|------------|------|
| `src/utils/config.ts` | 全局配置读写 (enableConfigs, getGlobalConfig, saveGlobalConfig) |
| `src/utils/debug.ts` | 调试日志 (logForDebugging) |
| `src/utils/envUtils.ts` | 环境变量检查 (isEnvTruthy, isEnvDefinedFalsy, getClaudeConfigHomeDir) |
| `src/utils/platform.ts` | 平台检测 (getPlatform) |
| `src/utils/execFileNoThrow.ts` | 执行外部命令 |
| `src/utils/auth.ts` | OAuth 令牌获取 (getClaudeAIOAuthTokens) |
| `src/utils/sideQuery.ts` | Anthropic API 调用 (用于 lightning mode) |
| `src/services/analytics/index.ts` | 事件上报 (logEvent) |
| `src/services/analytics/growthbook.ts` | Feature Flag (getFeatureValue_CACHED_MAY_BE_STALE) |
| `src/services/mcp/normalization.ts` | MCP 名称规范化 |

#### 5.1.2 调用方 (调用本模块)

| 调用模块 | 用途 |
|----------|------|
| `src/entrypoints/cli.tsx` | 处理 `--claude-in-chrome-mcp` 和 `--chrome-native-host` 命令 |
| `src/services/mcp/client.ts` | 创建 in-process MCP 服务器、工具渲染 |
| `src/services/mcp/config.ts` | 阻止用户添加保留的服务器名 |
| `src/skills/bundled/claudeInChrome.ts` | 注册 Skill |
| `src/skills/bundled/index.ts` | 批量注册 bundled skills |
| `src/commands/chrome/chrome.tsx` | Chrome 命令菜单 |
| `src/components/ClaudeInChromeOnboarding.tsx` | 新用户引导 |
| `src/hooks/useChromeExtensionNotification.tsx` | 启动通知 |
| `src/hooks/usePromptsFromClaudeInChrome.tsx` | 接收扩展提示 |
| `src/utils/attachments.ts` | 系统提示词注入 |
| `src/utils/mcpInstructionsDelta.ts` | MCP 指令增量 |
| `src/services/api/claude.ts` | 工具搜索指令注入 |

### 5.2 外部交互

#### 5.2.1 Chrome 扩展

| 交互点 | 说明 |
|--------|------|
| Native Messaging | 通过 stdin/stdout 与扩展通信 |
| Extension ID | `fcoeoabgfenejglbffodgkkbkcdhcgfn` (生产) |
| Dev Extension IDs | `dihbgbndebgnbjfmelmegjepbnkhlgni`, `dngcpimnedloihjnnfngkgjoidhnaolf` (内部) |

#### 5.2.2 浏览器进程

| 交互点 | 说明 |
|--------|------|
| Socket 文件 | Unix domain socket 或 Windows named pipe |
| 浏览器检测 | 检查应用目录 (macOS)、which 命令 (Linux)、AppData (Windows) |

#### 5.2.3 文件系统

| 路径 | 用途 |
|------|------|
| `~/.claude/chrome/` | Native Host 包装脚本 |
| `~/Library/Application Support/Google/Chrome/NativeMessagingHosts/` (macOS) | Manifest 安装位置 |
| `~/.config/google-chrome/NativeMessagingHosts/` (Linux) | Manifest 安装位置 |
| `/tmp/claude-mcp-browser-bridge-{username}/` | Unix Socket 目录 |

### 5.3 环境变量

| 变量 | 用途 |
|------|------|
| `CLAUDE_CODE_ENABLE_CFC` | 强制启用 Claude in Chrome |
| `CLAUDE_CHROME_PERMISSION_MODE` | 设置权限模式 (ask/skip_all_permission_checks/follow_a_plan) |
| `USE_LOCAL_OAUTH` / `LOCAL_BRIDGE` | 使用本地 Bridge (ws://localhost:8765) |
| `USE_STAGING_OAUTH` | 使用 Staging Bridge |
| `USER_TYPE=ant` | 内部用户标记，启用额外功能 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 安全风险

| 风险 | 说明 | 缓解措施 |
|------|------|----------|
| Socket 权限 | Unix socket 创建在 `/tmp` 目录，需要确保权限正确 (0o700 目录, 0o600 socket) | `chromeNativeHost.ts:131-190` 设置权限 |
| Native Host 注入 | Manifest 指向的可执行文件可能被篡改 | 包装脚本在 `~/.claude/chrome/` 受用户主目录保护 |
| 权限绕过 | `CLAUDE_CHROME_PERMISSION_MODE=skip_all_permission_checks` 可跳过权限检查 | 仅通过 `getSessionBypassPermissionsMode()` 在特定会话启用 |
| 数据泄露 | 浏览器数据可能被恶意扩展读取 | 仅与特定 Extension ID 通信 |

#### 6.1.2 稳定性风险

| 风险 | 说明 | 缓解措施 |
|------|------|----------|
| Chrome 未启动 | 扩展可能未安装或未启用 | `isChromeExtensionInstalled()` 检测，友好的错误提示 |
| Socket 冲突 | 多个 CLI 实例可能冲突 | PID-based socket 文件名，清理 stale sockets |
| 进程残留 | Native Host 进程可能残留 | `process.stdin.on('end')` 触发清理 |
| WSL 不支持 | WSL 环境 Native Host 有问题 | 明确禁用 WSL 支持 |

#### 6.1.3 兼容性风险

| 风险 | 说明 |
|------|------|
| 浏览器版本 | 不同 Chrome 版本行为差异 |
| 扩展版本 | MCP 包与扩展版本不匹配 |
| 平台差异 | macOS/Linux/Windows 路径和注册表差异 |

### 6.2 边界条件

#### 6.2.1 启用边界

```typescript
// 以下情况不会启用:
1. 非交互式会话 (除非显式 --chrome)
2. chromeFlag === false 或 CLAUDE_CODE_ENABLE_CFC=falsy
3. WSL 环境
4. 非 claude.ai 订阅用户 (外部构建)
5. 扩展未安装且未设置默认启用
```

#### 6.2.2 连接边界

```typescript
// MCP 服务器连接超时: 30 秒 (getConnectionTimeoutMs)
// 工具调用超时: ~27.8 小时 (DEFAULT_MCP_TOOL_TIMEOUT_MS)
// Socket 消息大小限制: 1MB (MAX_MESSAGE_SIZE)
// 最大跟踪标签页: 200 (MAX_TRACKED_TABS)
```

### 6.3 改进建议

#### 6.3.1 架构改进

1. **Bridge 模式优化**
   - 当前 Bridge URL 配置分散在 `getChromeBridgeUrl()` 和 Feature Flag
   - 建议统一配置中心，支持动态切换

2. **错误处理增强**
   - 扩展断开连接时的重连机制
   - 更详细的错误分类和用户提示

3. **性能优化**
   - Socket 连接池复用
   - 减少不必要的浏览器检测 IO

#### 6.3.2 代码质量

1. **类型安全**
   - `toolRendering.tsx` 中有部分 `as ChromeToolName` 类型断言
   - 建议从 `@ant/claude-for-chrome-mcp` 导出完整类型

2. **测试覆盖**
   - 当前无单元测试
   - 建议添加:
     - `detectAvailableBrowser()` 的 mock 测试
     - `ChromeNativeHost` 的消息协议测试
     - `setup.ts` 的 manifest 生成测试

3. **日志改进**
   - 统一日志格式，增加结构化日志
   - 区分用户日志和调试日志级别

#### 6.3.3 功能扩展

1. **多浏览器支持**
   - 当前支持 7 种 Chromium 浏览器
   - 可考虑支持 Firefox (通过 WebExtensions API)

2. **会话恢复**
   - 支持跨 CLI 会话保持浏览器状态
   - 标签页状态持久化

3. **权限管理**
   - 更细粒度的站点权限控制
   - 临时权限授予机制

### 6.4 监控指标

建议添加的监控事件：

```typescript
// 已有事件
tengu_mcp_server_connection_succeeded
tengu_mcp_server_connection_failed
tengu_claude_in_chrome_onboarding_shown

// 建议添加
tengu_claude_in_chrome_extension_detected
tengu_claude_in_chrome_native_host_started
tengu_claude_in_chrome_tool_call_latency  // 工具调用延迟
tengu_claude_in_chrome_bridge_connected   // Bridge 连接成功
tengu_claude_in_chrome_bridge_failed      // Bridge 连接失败
```

---

## 附录: 关键代码片段

### A.1 Native Host 消息处理

```typescript
// chromeNativeHost.ts:245-352
async handleMessage(messageJson: string): Promise<void> {
  const message = parseMessage(messageJson)
  switch (message.type) {
    case 'ping':
      sendChromeMessage(JSON.stringify({ type: 'pong', timestamp: Date.now() }))
      break
    case 'tool_response':
      // 转发到所有 MCP 客户端
      for (const [, client] of this.mcpClients) {
        client.socket.write(formatMessage(message))
      }
      break
    // ...
  }
}
```

### A.2 In-Process 服务器创建

```typescript
// client.ts:905-924
if (isClaudeInChromeMCPServer(name)) {
  // Run the Chrome MCP server in-process to avoid spawning a ~325 MB subprocess
  const { createChromeContext } = await import('../../utils/claudeInChrome/mcpServer.js')
  const { createClaudeForChromeMcpServer } = await import('@ant/claude-for-chrome-mcp')
  const { createLinkedTransportPair } = await import('./InProcessTransport.js')
  const context = createChromeContext(serverRef.env)
  inProcessServer = createClaudeForChromeMcpServer(context)
  const [clientTransport, serverTransport] = createLinkedTransportPair()
  await inProcessServer.connect(serverTransport)
  transport = clientTransport
}
```

### A.3 扩展检测逻辑

```typescript
// setupPortable.ts:147-213
export async function detectExtensionInstallationPortable(
  browserPaths: BrowserPath[],
  log?: Logger,
): Promise<{ isInstalled: boolean; browser: ChromiumBrowser | null }> {
  for (const { browser, path: browserBasePath } of browserPaths) {
    const profileDirs = await readdir(browserBasePath)
      .filter(e => e.isDirectory())
      .filter(e => e.name === 'Default' || e.name.startsWith('Profile '))
    
    for (const profile of profileDirs) {
      for (const extensionId of extensionIds) {
        const extensionPath = join(browserBasePath, profile, 'Extensions', extensionId)
        try {
          await readdir(extensionPath)
          return { isInstalled: true, browser }
        } catch { /* continue */ }
      }
    }
  }
  return { isInstalled: false, browser: null }
}
```

---

**文档结束**
