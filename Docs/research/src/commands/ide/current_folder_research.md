# 研究报告：src/commands/ide 目录

## 1. 场景与职责

### 1.1 功能定位

`src/commands/ide` 目录实现了 Claude Code CLI 的 **IDE 集成管理命令** (`/ide`)。该命令是用户与 IDE 扩展/插件（VS Code、JetBrains 系列）交互的主要入口，负责：

- **IDE 检测与发现**：自动扫描本地运行的 IDE 实例及其 Claude Code 扩展
- **连接管理**：建立/断开与 IDE 扩展的 MCP (Model Context Protocol) 连接
- **扩展安装**：为 VS Code 及其衍生版（Cursor、Windsurf）自动安装/更新 Claude Code 扩展
- **项目打开**：支持从 CLI 直接在选定的 IDE 中打开当前项目
- **自动连接配置**：管理 IDE 自动连接偏好设置

### 1.2 使用场景

| 场景 | 描述 |
|------|------|
| 首次使用 | 用户运行 `/ide`，系统检测可用 IDE 并提示连接 |
| 多 IDE 环境 | 多个 IDE 运行时，提供选择界面让用户指定连接目标 |
| 扩展安装 | 在未安装 Claude Code 扩展的 VS Code 中自动安装 |
| 项目打开 | 使用 `/ide open` 在选定的 IDE 中打开当前工作区 |
| 断开连接 | 用户选择 "None" 断开当前 IDE 连接 |

### 1.3 架构位置

```
┌─────────────────────────────────────────────────────────────┐
│                      User Interface                         │
│                    (Ink/React Components)                   │
└───────────────────────────┬─────────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────────┐
│              src/commands/ide/ide.tsx                       │
│         (Command Implementation & UI Flow)                  │
└───────────────────────────┬─────────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────────┐
│              src/utils/ide.ts                               │
│    (IDE Detection, Extension Management, Lockfile I/O)      │
└───────────────────────────┬─────────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────────┐
│              src/services/mcp/client.ts                     │
│              (MCP Connection & RPC Calls)                   │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 核心功能模块

#### 2.1.1 IDE 检测 (`detectIDEs`)

**目的**：发现并验证本地可用的 IDE 实例。

**实现机制**：
- 读取 `~/.claude/ide/*.lock` 锁文件（由 IDE 扩展创建）
- 解析锁文件获取端口、工作区目录、PID、IDE 名称等信息
- 验证当前工作目录是否在 IDE 工作区内
- 支持 WSL 环境下的路径转换和跨平台检测

**关键特性**：
- 支持 SSE 和 WebSocket 两种传输协议
- PID 祖先链检查（确保从 IDE 终端启动时能正确匹配父进程）
- 环境变量 `CLAUDE_CODE_SSE_PORT` 覆盖支持

#### 2.1.2 扩展安装 (`maybeInstallIDEExtension`)

**目的**：为 VS Code 及其衍生版自动安装 Claude Code 扩展。

**流程**：
1. 检查扩展是否已安装及版本
2. 如未安装或版本过旧，执行 `--install-extension anthropic.claude-code`
3. 内部版本通过 Artifactory 下载 `.vsix` 文件安装
4. 设置 `diffTool: 'auto'` 配置

#### 2.1.3 IDE 连接管理 (`IDECommandFlow`)

**目的**：建立与 IDE 扩展的 MCP 连接。

**连接流程**：
1. 用户选择 IDE → 更新 `dynamicMcpConfig`
2. 配置类型：`sse-ide` 或 `ws-ide`
3. 触发 MCP 客户端连接（35秒超时）
4. 连接成功后，IDE 工具（如 `executeCode`、`getDiagnostics`）可用

**断开流程**：
1. 用户选择 "None"
2. 调用 `clearServerCache('ide', config)` 清理连接缓存
3. 从 AppState 中移除 IDE 客户端和关联工具
4. 发送断开通知

#### 2.1.4 项目打开 (`/ide open`)

**目的**：在选定的 IDE 中打开当前项目或 worktree。

**实现**：
- VS Code 系列：执行 `code [path]` 命令
- JetBrains：提示用户手动打开（无统一 CLI）

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 IDE 检测流程

```typescript
// src/utils/ide.ts: detectIDEs()
async function detectIDEs(includeInvalid: boolean): Promise<DetectedIDEInfo[]> {
  // 1. 清理过期锁文件
  await cleanupStaleIdeLockfiles()
  
  // 2. 获取并排序锁文件（按修改时间，最新的在前）
  const lockfiles = await getSortedIdeLockfiles()
  
  // 3. 并行读取所有锁文件
  const lockfileInfos = await Promise.all(lockfiles.map(readIdeLockfile))
  
  // 4. 验证每个 IDE 实例
  for (const lockfileInfo of lockfileInfos) {
    // 4.1 检查工作区匹配（CWD 是否在 IDE 工作区内）
    const isValid = lockfileInfo.workspaceFolders.some(idePath => {
      // 处理 WSL 路径转换
      // 处理 NFC/NFD Unicode 规范化（macOS 兼容性）
    })
    
    // 4.2 PID 祖先检查（IDE 终端场景）
    if (needsAncestryCheck) {
      const ancestors = await getAncestors()
      if (!ancestors.has(lockfileInfo.pid)) continue
    }
    
    // 4.3 构建 IDE 信息对象
    detectedIDEs.push({
      url: lockfileInfo.useWebSocket ? `ws://${host}:${port}` : `http://${host}:${port}/sse`,
      name: lockfileInfo.ideName,
      workspaceFolders,
      port,
      isValid,
      authToken,
      ideRunningInWindows
    })
  }
}
```

#### 3.1.2 MCP 连接建立流程

```typescript
// src/services/mcp/client.ts: connectToServer()
async function connectToServer(name: string, serverRef: ScopedMcpServerConfig) {
  if (serverRef.type === 'sse-ide') {
    // SSE 传输（IDE 扩展使用）
    transport = new SSEClientTransport(
      new URL(serverRef.url),
      transportOptions
    )
  } else if (serverRef.type === 'ws-ide') {
    // WebSocket 传输（JetBrains 插件使用）
    const wsClient = new WebSocket(serverRef.url, {
      protocols: ['mcp'],
      headers: { 'X-Claude-Code-Ide-Authorization': serverRef.authToken }
    })
    transport = new WebSocketTransport(wsClient)
  }
  
  // 初始化 MCP 客户端
  const client = new Client({ name: 'claude-code', version: MACRO.VERSION })
  await client.connect(transport)
  
  // 获取服务器能力
  const capabilities = client.getServerCapabilities()
  
  return { type: 'connected', client, capabilities, config: serverRef }
}
```

#### 3.1.3 IDE RPC 调用

```typescript
// src/services/mcp/client.ts: callIdeRpc()
export async function callIdeRpc(
  toolName: string,
  args: Record<string, unknown>,
  client: ConnectedMCPServer
): Promise<string | ContentBlockParam[] | undefined> {
  const result = await callMCPTool({
    client,
    tool: toolName,
    args,
    signal: createAbortController().signal
  })
  return result.content
}

// 使用示例：关闭所有 Diff 标签页
await callIdeRpc('closeAllDiffTabs', {}, ideClient)

// 使用示例：打开 Diff 视图
await callIdeRpc('openDiff', { old_file_path, new_file_path, title }, ideClient)
```

### 3.2 数据结构

#### 3.2.1 检测到的 IDE 信息

```typescript
// src/utils/ide.ts
export type DetectedIDEInfo = {
  name: string           // IDE 显示名称（如 "VS Code"、"IntelliJ IDEA"）
  port: number           // IDE 扩展监听端口
  workspaceFolders: string[]  // IDE 打开的工作区目录
  url: string            // MCP 连接 URL（SSE 或 WebSocket）
  isValid: boolean       // 当前 CWD 是否在 IDE 工作区内
  authToken?: string     // WebSocket 认证令牌
  ideRunningInWindows?: boolean  // WSL 场景：IDE 是否在 Windows 中运行
}
```

#### 3.2.2 IDE 锁文件格式

```typescript
// ~/.claude/ide/{port}.lock
{
  "workspaceFolders": ["/path/to/project1", "/path/to/project2"],
  "pid": 12345,
  "ideName": "VS Code",
  "transport": "ws",  // 或 "sse"
  "runningInWindows": true,
  "authToken": "optional-auth-token"
}
```

#### 3.2.3 MCP 服务器配置

```typescript
// src/services/mcp/types.ts
export type McpSSEIDEServerConfig = {
  type: 'sse-ide'
  url: string
  ideName: string
  ideRunningInWindows?: boolean
}

export type McpWebSocketIDEServerConfig = {
  type: 'ws-ide'
  url: string
  ideName: string
  authToken?: string
  ideRunningInWindows?: boolean
}
```

### 3.3 支持的 IDE

```typescript
// src/utils/ide.ts: supportedIdeConfigs
const supportedIdeConfigs: Record<IdeType, IdeConfig> = {
  // VS Code 系列
  vscode:   { ideKind: 'vscode', displayName: 'VS Code', ... }
  cursor:   { ideKind: 'vscode', displayName: 'Cursor', ... }
  windsurf: { ideKind: 'vscode', displayName: 'Windsurf', ... }
  
  // JetBrains 系列
  intellij: { ideKind: 'jetbrains', displayName: 'IntelliJ IDEA', ... }
  pycharm:  { ideKind: 'jetbrains', displayName: 'PyCharm', ... }
  webstorm: { ideKind: 'jetbrains', displayName: 'WebStorm', ... }
  // ... 更多 IDE
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件

| 文件 | 职责 | 关键导出 |
|------|------|----------|
| `src/commands/ide/index.ts` | 命令注册入口 | `Command` 定义 |
| `src/commands/ide/ide.tsx` | 命令实现与 UI | `call()` 函数、React 组件 |
| `src/utils/ide.ts` | IDE 检测与管理 | `detectIDEs()`, `findAvailableIDE()`, `maybeInstallIDEExtension()` |
| `src/services/mcp/client.ts` | MCP 连接管理 | `connectToServer()`, `callIdeRpc()`, `clearServerCache()` |
| `src/services/mcp/types.ts` | MCP 类型定义 | `McpSSEIDEServerConfig`, `McpWebSocketIDEServerConfig`, `MCPServerConnection` |

### 4.2 依赖文件

| 文件 | 用途 |
|------|------|
| `src/utils/idePathConversion.ts` | WSL/Windows 路径转换 (`WindowsToWSLConverter`) |
| `src/utils/jetbrains.ts` | JetBrains 插件检测 (`isJetBrainsPluginInstalled`) |
| `src/components/IdeAutoConnectDialog.tsx` | 自动连接配置对话框 |
| `src/hooks/useIdeConnectionStatus.ts` | IDE 连接状态 Hook |
| `src/hooks/useIdeSelection.ts` | IDE 文本选择同步 |
| `src/hooks/useDiffInIDE.ts` | IDE Diff 功能集成 |

### 4.3 关键代码路径

```
用户执行 /ide
  └── src/commands/ide/ide.tsx:call()
      ├── 参数 "open" → IDEOpenSelection 流程
      │   ├── detectIDEs(true) → 获取可用 IDE
      │   └── 执行 code [path] 或提示手动打开
      │
      ├── 无扩展检测 → RunningIDESelector / InstallOnMount
      │   └── detectRunningIDEs() → 进程扫描
      │   └── context.onInstallIDEExtension() → 扩展安装
      │
      └── 默认流程 → IDECommandFlow
          ├── detectIDEs(true) → 检测 IDE
          ├── findCurrentIDE() → 查找当前连接
          └── IDEScreen → 用户选择界面
              ├── 选择 IDE → handleSelectIDE()
              │   ├── 构建 sse-ide/ws-ide 配置
              │   ├── onChangeDynamicMcpConfig() → 触发连接
              │   └── 监听 ideClient 状态变化
              │
              └── 选择 "None" → 断开连接
                  ├── clearServerCache('ide', config)
                  ├── 清理 AppState 中的工具/命令
                  └── onChangeDynamicMcpConfig()
```

---

## 5. 依赖与外部交互

### 5.1 外部系统交互

| 系统 | 交互方式 | 用途 |
|------|----------|------|
| IDE 扩展 | MCP (SSE/WebSocket) | 工具调用、Diff 展示、诊断获取 |
| 文件系统 | `~/.claude/ide/*.lock` | IDE 发现与状态共享 |
| VS Code CLI | `code --list-extensions` | 扩展检测与安装 |
| JetBrains 插件目录 | `~/Library/Application Support/JetBrains/*/plugins` | 插件检测 |
| 进程列表 | `ps aux` / `tasklist` | 运行中的 IDE 检测 |

### 5.2 内部模块依赖

```
src/commands/ide/ide.tsx
├── src/commands.js (Command, LocalJSXCommandContext)
├── src/components/CustomSelect/index.js (Select)
├── src/components/design-system/Dialog.js (Dialog)
├── src/components/IdeAutoConnectDialog.js (IdeAutoConnectDialog)
├── src/services/mcp/client.js (clearServerCache)
├── src/services/mcp/types.js (ScopedMcpServerConfig)
├── src/state/AppState.js (useAppState, useSetAppState)
├── src/utils/ide.js (detectIDEs, findAvailableIDE, toIDEDisplayName, ...)
└── src/utils/cwd.js (getCwd)

src/utils/ide.ts
├── src/services/mcp/client.js (callIdeRpc)
├── src/services/mcp/types.js (ConnectedMCPServer, MCPServerConnection)
├── src/utils/idePathConversion.js (WindowsToWSLConverter, checkWSLDistroMatch)
├── src/utils/jetbrains.js (isJetBrainsPluginInstalledCached)
└── src/utils/config.js (getGlobalConfig, saveGlobalConfig)
```

### 5.3 配置项

| 配置键 | 类型 | 说明 |
|--------|------|------|
| `autoConnectIde` | `boolean` | 是否自动连接到 IDE |
| `hasIdeAutoConnectDialogBeenShown` | `boolean` | 自动连接对话框是否已显示 |
| `diffTool` | `'auto' \| 'internal'` | Diff 工具偏好 |

### 5.4 环境变量

| 变量 | 用途 |
|------|------|
| `CLAUDE_CODE_SSE_PORT` | 强制指定 IDE 扩展端口 |
| `CLAUDE_CODE_IDE_SKIP_VALID_CHECK` | 跳过工作区验证 |
| `CLAUDE_CODE_IDE_SKIP_AUTO_INSTALL` | 跳过自动扩展安装 |
| `CLAUDE_CODE_IDE_HOST_OVERRIDE` | 覆盖 IDE 主机地址 |
| `FORCE_CODE_TERMINAL` | 强制视为支持的终端 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 并发与竞态条件

**风险**：`findAvailableIDE()` 使用全局 `currentIDESearch` AbortController，快速连续调用可能导致竞态。

**代码位置**：`src/utils/ide.ts:624-657`

```typescript
let currentIDESearch: AbortController | null = null

export async function findAvailableIDE(): Promise<DetectedIDEInfo | null> {
  if (currentIDESearch) {
    currentIDESearch.abort()  // 可能中断正在进行的有效搜索
  }
  currentIDESearch = createAbortController()
  // ...
}
```

#### 6.1.2 WSL 路径转换失败

**风险**：`wslpath` 命令失败时回退到手动转换，可能产生不正确的路径。

**代码位置**：`src/utils/idePathConversion.ts:42-55`

#### 6.1.3 IDE 扩展版本兼容性

**风险**：`getClaudeCodeVersion()` 返回 CLI 版本，与扩展版本对比可能不准确。

**代码位置**：`src/utils/ide.ts:887-904`

#### 6.1.4 锁文件残留

**风险**：IDE 崩溃时锁文件可能残留，导致检测到过期的 IDE 实例。

**缓解措施**：`cleanupStaleIdeLockfiles()` 定期检查 PID 和端口响应。

### 6.2 边界情况

| 场景 | 行为 |
|------|------|
| 多个 VS Code 实例 | 显示警告："Only one Claude Code instance can be connected to VS Code at a time" |
| IDE 工作区不匹配 | IDE 列入 `unavailableIDEs`，提示目录不匹配 |
| WSL + Windows IDE | 自动检测并使用网关 IP 连接 |
| 无可用 IDE | 提示安装扩展或检查 IDE 运行状态 |
| 连接超时（35s） | 显示超时消息，保持当前状态 |

### 6.3 改进建议

#### 6.3.1 性能优化

**建议**：`detectRunningIDEs()` 每次执行 shell 命令扫描进程，可考虑缓存结果。

```typescript
// 当前实现（每次执行）
const result = await execa(
  'ps aux | grep -E "..." | grep -v grep',
  { shell: true, reject: false }
)

// 建议：添加短期缓存（如 5 秒）
```

#### 6.3.2 错误处理增强

**建议**：`installIDEExtension()` 中的错误信息可以更具体，帮助用户诊断安装失败原因。

#### 6.3.3 多 IDE 支持改进

**建议**：当前 VS Code 限制为单连接，可考虑支持多工作区连接或提供更清晰的连接切换流程。

#### 6.3.4 测试覆盖

**建议**：以下关键路径缺乏单元测试：
- `findAvailableIDE()` 的轮询逻辑
- WSL 路径转换边界情况
- 扩展安装失败回退

#### 6.3.5 代码组织

**建议**：`src/utils/ide.ts` 接近 1500 行，可考虑拆分为：
- `ide/detection.ts` - IDE 检测逻辑
- `ide/installation.ts` - 扩展安装逻辑
- `ide/lockfile.ts` - 锁文件管理
- `ide/rpc.ts` - IDE RPC 调用封装

### 6.4 安全考虑

| 项目 | 状态 | 说明 |
|------|------|------|
| 锁文件权限 | ⚠️ | 锁文件包含端口和可能的 authToken，应确保 `~/.claude/ide` 目录权限为 700 |
| WebSocket 认证 | ✅ | 使用 `X-Claude-Code-Ide-Authorization` 头验证 |
| 扩展下载 | ✅ | 内部版本使用 Artifactory + Bearer Token |
| 路径遍历 | ✅ | `readIdeLockfile()` 仅从文件名提取端口，不执行路径拼接 |

---

## 附录：文件引用索引

### 主要文件
- `src/commands/ide/index.ts` (11 lines)
- `src/commands/ide/ide.tsx` (646 lines)
- `src/utils/ide.ts` (1494 lines)
- `src/services/mcp/client.ts` (3200+ lines)
- `src/services/mcp/types.ts` (258 lines)

### 相关组件
- `src/components/IdeAutoConnectDialog.tsx` (154 lines)
- `src/components/design-system/Dialog.js`
- `src/components/CustomSelect/index.js`

### 相关 Hooks
- `src/hooks/useIdeConnectionStatus.ts` (33 lines)
- `src/hooks/useIdeSelection.ts` (150 lines)
- `src/hooks/useDiffInIDE.ts` (350+ lines)

### 工具文件
- `src/utils/idePathConversion.ts` (90 lines)
- `src/utils/jetbrains.ts` (150+ lines)

---

*文档生成时间：2026-03-31*
*研究范围：src/commands/ide 及其直接依赖*
