# src/commands/chrome 目录研究文档

## 1. 场景与职责

`src/commands/chrome` 目录实现了 **Claude in Chrome (Beta)** 功能的用户界面命令。该功能允许 Claude Code 通过 Chrome 浏览器扩展直接控制用户的浏览器，实现网页导航、表单填写、截图、录制 GIF、读取控制台日志和网络请求等自动化操作。

### 核心场景

1. **浏览器自动化控制** - 通过 MCP (Model Context Protocol) 与 Chrome 扩展通信，控制浏览器行为
2. **扩展管理** - 提供安装引导、重新连接、权限管理等交互界面
3. **功能开关** - 允许用户启用/禁用 Claude in Chrome 功能，设置默认启用状态
4. **状态展示** - 显示扩展连接状态、安装状态等信息

### 目标用户

- 需要自动化浏览器操作的 Claude Code 用户
- 需要通过 Claude 控制已登录网站（OAuth、企业内部系统等）的用户
- 需要录制浏览器操作流程 GIF 的用户

---

## 2. 功能点目的

### 2.1 命令入口 (`/chrome`)

| 功能 | 目的 |
|------|------|
| 安装扩展引导 | 引导用户安装 Chrome 扩展 |
| 重新连接 | 当扩展断开时重新建立连接 |
| 管理权限 | 打开权限管理页面 |
| 默认启用切换 | 设置是否默认启用 Claude in Chrome |

### 2.2 可用性控制

- **订阅限制**: 仅对 `claude.ai` 订阅者可用 (`availability: ['claude-ai']`)
- **交互模式限制**: 非交互式会话中禁用 (`isEnabled: () => !getIsNonInteractiveSession()`)
- **WSL 不支持**: 明确不支持 WSL 环境

### 2.3 核心 URL

```typescript
const CHROME_EXTENSION_URL = 'https://claude.ai/chrome'           // 扩展下载
const CHROME_PERMISSIONS_URL = 'https://clau.de/chrome/permissions' // 权限管理
const CHROME_RECONNECT_URL = 'https://clau.de/chrome/reconnect'     // 重新连接
```

---

## 3. 具体技术实现

### 3.1 文件结构

```
src/commands/chrome/
├── index.ts      # 命令定义与元数据
└── chrome.tsx    # React/Ink UI 实现
```

### 3.2 命令定义 (`index.ts`)

```typescript
const command: Command = {
  name: 'chrome',
  description: 'Claude in Chrome (Beta) settings',
  availability: ['claude-ai'],                    // 仅 claude.ai 订阅者可用
  isEnabled: () => !getIsNonInteractiveSession(), // 交互式会话启用
  type: 'local-jsx',                              // JSX 本地命令
  load: () => import('./chrome.js'),
}
```

### 3.3 UI 组件 (`chrome.tsx`)

#### Props 接口

```typescript
type Props = {
  onDone: (result?: string) => void;
  isExtensionInstalled: boolean;
  configEnabled: boolean | undefined;
  isClaudeAISubscriber: boolean;
  isWSL: boolean;
};
```

#### 状态管理

- `enabledByDefault`: 是否默认启用（来自全局配置）
- `isExtensionInstalled`: 扩展是否已安装
- `showInstallHint`: 是否显示安装提示
- `selectKey`: 用于强制刷新 Select 组件

#### 菜单动作类型

```typescript
type MenuAction = 
  | 'install-extension' 
  | 'reconnect' 
  | 'manage-permissions' 
  | 'toggle-default';
```

### 3.4 核心流程

#### 初始化流程

```
call() 入口
  ├── isChromeExtensionInstalled()     // 检测扩展安装状态
  ├── getGlobalConfig()                // 获取配置
  ├── isClaudeAISubscriber()           // 检查订阅状态
  ├── env.isWslEnvironment()           // 检查 WSL
  └── 渲染 ClaudeInChromeMenu 组件
```

#### 动作处理流程

```
handleAction(action)
  ├── 'install-extension'
  │     ├── 显示安装提示
  │     └── openUrl(CHROME_EXTENSION_URL)
  ├── 'reconnect'
  │     ├── 重新检测扩展安装状态
  │     └── openUrl(CHROME_RECONNECT_URL)
  ├── 'manage-permissions'
  │     └── openUrl(CHROME_PERMISSIONS_URL)
  └── 'toggle-default'
        ├── 切换 enabledByDefault 状态
        └── saveGlobalConfig() 保存配置
```

### 3.5 依赖工具函数

| 函数 | 来源 | 用途 |
|------|------|------|
| `useAppState` | `../../state/AppState.js` | 获取应用状态，包括 MCP 客户端 |
| `isClaudeAISubscriber` | `../../utils/auth.js` | 检查用户订阅状态 |
| `openBrowser` | `../../utils/browser.js` | 在 Homespace 环境下打开浏览器 |
| `openInChrome` | `../../utils/claudeInChrome/common.js` | 在 Chrome 中打开 URL |
| `isChromeExtensionInstalled` | `../../utils/claudeInChrome/setup.js` | 检测扩展安装 |
| `getGlobalConfig` / `saveGlobalConfig` | `../../utils/config.js` | 配置读写 |
| `isRunningOnHomespace` | `../../utils/envUtils.js` | 检测 Homespace 环境 |

---

## 4. 关键代码路径与文件引用

### 4.1 直接依赖文件

```
src/commands/chrome/
├── index.ts
│   └── imports:
│       ├── ../../bootstrap/state.js (getIsNonInteractiveSession)
│       └── ../../commands.js (Command type)
│
└── chrome.tsx
    └── imports:
        ├── ../../components/CustomSelect/select.js (Select)
        ├── ../../components/design-system/Dialog.js (Dialog)
        ├── ../../ink.js (Box, Text)
        ├── ../../state/AppState.js (useAppState)
        ├── ../../utils/auth.js (isClaudeAISubscriber)
        ├── ../../utils/browser.js (openBrowser)
        ├── ../../utils/claudeInChrome/common.js (CLAUDE_IN_CHROME_MCP_SERVER_NAME, openInChrome)
        ├── ../../utils/claudeInChrome/setup.js (isChromeExtensionInstalled)
        ├── ../../utils/config.js (getGlobalConfig, saveGlobalConfig)
        ├── ../../utils/env.js (env)
        └── ../../utils/envUtils.js (isRunningOnHomespace)
```

### 4.2 相关工具模块

```
src/utils/claudeInChrome/
├── common.ts          # 浏览器配置、路径管理、Socket 通信
├── setup.ts           # 扩展检测、MCP 配置、原生主机安装
├── setupPortable.ts   # 可移植扩展检测
├── chromeNativeHost.ts # Chrome 原生消息主机实现
├── mcpServer.ts       # MCP 服务器实现
├── prompt.ts          # 系统提示词
└── toolRendering.tsx  # 工具渲染覆盖
```

### 4.3 集成点

```
src/commands.ts
  └── chrome 命令注册 (line 150)

src/main.tsx
  ├── setupClaudeInChrome() 调用
  ├── shouldEnableClaudeInChrome() 检查
  └── CLAUDE_IN_CHROME_SKILL_HINT 注入

src/entrypoints/cli.tsx
  └── --claude-in-chrome-mcp / --chrome-native-host 快速路径

src/services/mcp/config.ts
  └── isClaudeInChromeMCPServer() 保留名称检查
```

---

## 5. 依赖与外部交互

### 5.1 外部包依赖

| 包名 | 用途 |
|------|------|
| `@ant/claude-for-chrome-mcp` | Chrome MCP 服务器实现、BROWSER_TOOLS |
| `@modelcontextprotocol/sdk` | MCP 协议客户端/服务器 |
| `react` | UI 渲染 |
| `zod` | 消息验证 schema |

### 5.2 Chrome 扩展通信协议

#### Native Messaging 协议

```typescript
// 消息格式 (chromeNativeHost.ts)
const MAX_MESSAGE_SIZE = 1024 * 1024; // 1MB

// 发送消息到 Chrome
function sendChromeMessage(message: string): void {
  const jsonBytes = Buffer.from(message, 'utf-8');
  const lengthBuffer = Buffer.alloc(4);
  lengthBuffer.writeUInt32LE(jsonBytes.length, 0);
  process.stdout.write(lengthBuffer);
  process.stdout.write(jsonBytes);
}
```

#### Socket 通信 (Unix/Windows)

```typescript
// Unix Socket
/tmp/claude-mcp-browser-bridge-${username}/${pid}.sock

// Windows Named Pipe
\\\\.\\pipe\\claude-mcp-browser-bridge-${username}
```

### 5.3 MCP 服务器配置

```typescript
// setupClaudeInChrome() 生成的配置
{
  [CLAUDE_IN_CHROME_MCP_SERVER_NAME]: {
    type: 'stdio',
    command: process.execPath,
    args: ['--claude-in-chrome-mcp'],
    scope: 'dynamic',
    env: { CLAUDE_CHROME_PERMISSION_MODE?: 'skip_all_permission_checks' }
  }
}
```

### 5.4 配置存储

```typescript
// GlobalConfig 相关字段
interface GlobalConfig {
  claudeInChromeDefaultEnabled?: boolean;  // 默认启用状态
  cachedChromeExtensionInstalled?: boolean; // 缓存的扩展安装状态
  chromeExtension?: {
    pairedDeviceId: string;
    pairedDeviceName: string;
  };
}
```

---

## 6. 风险、边界与改进建议

### 6.1 已知限制

| 限制 | 说明 |
|------|------|
| WSL 不支持 | 明确检测并阻止 WSL 环境使用 |
| 订阅限制 | 仅 claude.ai 付费订阅者可使用 |
| 浏览器限制 | 仅支持 Chromium 系列浏览器 (Chrome, Brave, Edge, Arc 等) |
| 扩展依赖 | 必须安装 Chrome 扩展才能工作 |
| 权限模式 | 需要用户在扩展中配置站点级权限 |

### 6.2 潜在风险

1. **安全风险**
   - Native Host 脚本生成在 `~/.claude/chrome/` 目录
   - Windows 注册表修改需要适当权限
   - 建议: 定期审计生成的脚本和注册表项

2. **稳定性风险**
   - Socket 文件残留可能导致连接问题
   - 多进程并发访问 Socket 目录
   - 建议: 增强 stale socket 清理逻辑

3. **兼容性风险**
   - 不同 Chromium 浏览器版本可能有不同行为
   - 扩展 ID 在 dev/prod 环境不同
   - 建议: 增加更多浏览器版本检测

### 6.3 改进建议

#### 短期改进

1. **错误处理增强**
   ```typescript
   // 当前: 简单的日志记录
   // 建议: 增加用户友好的错误提示和恢复建议
   ```

2. **状态同步优化**
   - 当前 UI 状态依赖手动刷新
   - 建议: 增加实时状态推送机制

3. **配置验证**
   - 增加配置变更的验证和回滚机制

#### 中期改进

1. **多浏览器支持**
   - 当前支持 7 种 Chromium 浏览器
   - 可考虑支持 Firefox (通过 WebExtensions API)

2. **连接可靠性**
   - 实现自动重连机制
   - 增加连接健康检查

3. **权限管理**
   - 在 TUI 中直接管理站点权限
   - 提供更细粒度的权限控制

#### 长期改进

1. **架构优化**
   - 考虑将 Chrome 功能拆分为独立服务
   - 支持远程浏览器控制

2. **性能优化**
   - 减少启动时的扩展检测开销
   - 优化 MCP 工具调用延迟

### 6.4 测试建议

1. **单元测试**
   - 测试配置读写逻辑
   - 测试浏览器检测逻辑
   - 测试 MCP 服务器配置生成

2. **集成测试**
   - 测试与 Chrome 扩展的完整通信流程
   - 测试不同浏览器的行为一致性

3. **E2E 测试**
   - 测试实际浏览器自动化场景
   - 测试权限申请流程

---

## 7. 附录

### 7.1 支持的 Chromium 浏览器

```typescript
type ChromiumBrowser = 
  | 'chrome' 
  | 'brave' 
  | 'arc' 
  | 'chromium' 
  | 'edge' 
  | 'vivaldi' 
  | 'opera';
```

### 7.2 MCP 工具列表

```typescript
type ChromeToolName = 
  | 'javascript_tool'
  | 'read_page'
  | 'find'
  | 'form_input'
  | 'computer'
  | 'navigate'
  | 'resize_window'
  | 'gif_creator'
  | 'upload_image'
  | 'get_page_text'
  | 'tabs_context_mcp'
  | 'tabs_create_mcp'
  | 'update_plan'
  | 'read_console_messages'
  | 'read_network_requests'
  | 'shortcuts_list'
  | 'shortcuts_execute';
```

### 7.3 环境变量

| 变量 | 说明 |
|------|------|
| `CLAUDE_CODE_ENABLE_CFC` | 强制启用 Claude in Chrome |
| `CLAUDE_CHROME_PERMISSION_MODE` | 权限模式 (`ask` / `skip_all_permission_checks` / `follow_a_plan`) |
| `USER_TYPE=ant` | 内部开发模式，启用额外功能 |

---

*文档生成时间: 2026-03-31*
*研究范围: src/commands/chrome/ 及其直接依赖*
