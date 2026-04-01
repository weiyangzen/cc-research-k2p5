# LSP (Language Server Protocol) Service 深度研究文档

## 目录
1. [场景与职责](#场景与职责)
2. [功能点目的](#功能点目的)
3. [具体技术实现](#具体技术实现)
4. [关键代码路径与文件引用](#关键代码路径与文件引用)
5. [依赖与外部交互](#依赖与外部交互)
6. [风险、边界与改进建议](#风险边界与改进建议)

---

## 场景与职责

### 1.1 整体定位

LSP Service 是 Claude Code 中负责与 Language Server Protocol (LSP) 服务器通信的核心模块。它使 Claude Code 能够提供代码智能功能，包括：

- **代码导航**: 跳转到定义 (Go to Definition)、查找引用 (Find References)
- **代码理解**: 悬停提示 (Hover)、文档符号 (Document Symbol)、工作区符号 (Workspace Symbol)
- **类型系统**: 跳转到实现 (Go to Implementation)
- **调用分析**: 调用层次结构 (Call Hierarchy) - 包括入站调用和出站调用
- **诊断信息**: 接收并处理 LSP 服务器推送的代码诊断（错误、警告等）

### 1.2 架构层级

```
┌─────────────────────────────────────────────────────────────┐
│                     UI 层 (React/Ink)                        │
│  ┌─────────────────┐  ┌──────────────────────────────────┐  │
│  │ LspRecommendation│  │ useLspInitializationNotification │  │
│  │    Menu.tsx      │  │         .tsx                      │  │
│  └─────────────────┘  └──────────────────────────────────┘  │
├─────────────────────────────────────────────────────────────┤
│                     工具层 (Tools)                           │
│              ┌─────────────────────────┐                    │
│              │      LSPTool.ts         │                    │
│              │  - 9种LSP操作封装        │                    │
│              │  - 结果格式化            │                    │
│              └─────────────────────────┘                    │
├─────────────────────────────────────────────────────────────┤
│                    服务管理层 (Manager)                       │
│  ┌─────────────────┐  ┌──────────────────────────────────┐  │
│  │   manager.ts    │  │      LSPServerManager.ts         │  │
│  │  - 单例管理      │  │  - 多服务器生命周期管理           │  │
│  │  - 初始化状态    │  │  - 文件扩展名路由                 │  │
│  │  - 重初始化支持  │  │  - 文件同步 (didOpen/didChange)  │  │
│  └─────────────────┘  └──────────────────────────────────┘  │
├─────────────────────────────────────────────────────────────┤
│                    服务器实例层 (Instance)                    │
│              ┌─────────────────────────┐                    │
│              │   LSPServerInstance.ts  │                    │
│              │  - 单个LSP服务器状态机   │                    │
│              │  - 请求重试逻辑          │                    │
│              │  - 健康检查              │                    │
│              └─────────────────────────┘                    │
├─────────────────────────────────────────────────────────────┤
│                    客户端层 (Client)                         │
│              ┌─────────────────────────┐                    │
│              │      LSPClient.ts       │                    │
│              │  - JSON-RPC通信         │                    │
│              │  - 进程管理             │                    │
│              │  - 协议追踪             │                    │
│              └─────────────────────────┘                    │
├─────────────────────────────────────────────────────────────┤
│                    诊断处理层 (Diagnostics)                   │
│  ┌─────────────────────────┐  ┌──────────────────────────┐  │
│  │  LSPDiagnosticRegistry  │  │     passiveFeedback.ts   │  │
│  │  - 诊断去重             │  │  - publishDiagnostics    │  │
│  │  - 容量限制             │  │    处理器注册            │  │
│  │  - 跨轮次追踪           │  │  - 诊断格式化            │  │
│  └─────────────────────────┘  └──────────────────────────┘  │
├─────────────────────────────────────────────────────────────┤
│                    配置层 (Config)                           │
│  ┌─────────────────────────┐  ┌──────────────────────────┐  │
│  │       config.ts         │  │  lspPluginIntegration.ts │  │
│  │  - 从插件加载配置        │  │  - 插件LSP配置解析        │  │
│  └─────────────────────────┘  └──────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

### 1.3 核心职责

| 层级 | 核心职责 |
|------|----------|
| **LSPClient** | 管理子进程生命周期，处理 JSON-RPC 通信，协议级错误处理 |
| **LSPServerInstance** | 服务器状态管理（stopped/starting/running/stopping/error），请求重试，健康检查 |
| **LSPServerManager** | 多服务器协调，文件扩展名路由，文件同步（textDocument/didOpen/didChange/didSave/didClose） |
| **LSPDiagnosticRegistry** | 诊断收集、去重、容量限制、跨轮次追踪 |
| **passiveFeedback** | 注册诊断处理器，格式转换（LSP格式→Claude格式） |
| **manager.ts** | 全局单例管理，异步初始化，重初始化支持（插件刷新后） |
| **LSPTool** | 工具接口封装，9种LSP操作，结果过滤（gitignore），格式化输出 |

---

## 功能点目的

### 2.1 LSP 操作支持

| 操作 | LSP 方法 | 用途 |
|------|----------|------|
| goToDefinition | textDocument/definition | 查找符号定义位置 |
| findReferences | textDocument/references | 查找所有引用 |
| hover | textDocument/hover | 获取类型信息和文档 |
| documentSymbol | textDocument/documentSymbol | 获取文件内所有符号 |
| workspaceSymbol | workspace/symbol | 工作区范围符号搜索 |
| goToImplementation | textDocument/implementation | 查找接口/抽象方法实现 |
| prepareCallHierarchy | textDocument/prepareCallHierarchy | 准备调用层次结构 |
| incomingCalls | callHierarchy/incomingCalls | 查找调用者 |
| outgoingCalls | callHierarchy/outgoingCalls | 查找被调用者 |

### 2.2 文件同步机制

LSP 要求客户端在操作文件前发送 `textDocument/didOpen` 通知，保持文件状态同步：

```
用户打开/编辑文件 → LSPServerManager.openFile/changeFile → 
发送 didOpen/didChange → LSP 服务器更新内部状态 → 
后续请求基于最新状态
```

### 2.3 诊断被动接收

LSP 服务器通过 `textDocument/publishDiagnostics` 主动推送诊断：

```
LSP Server ──publishDiagnostics──→ passiveFeedback.ts ──→ 
LSPDiagnosticRegistry ──→ 附件系统 ──→ Claude 对话
```

### 2.4 插件推荐系统

检测用户编辑的文件类型，推荐已安装对应 LSP 二进制但未安装插件的情况：

```
文件编辑 → useLspPluginRecommendation → 
getMatchingLspPlugins → 检查二进制存在 → 推荐插件
```

---

## 具体技术实现

### 3.1 LSPClient - JSON-RPC 通信核心

**文件**: `src/services/lsp/LSPClient.ts` (447行)

#### 3.1.1 核心接口

```typescript
export type LSPClient = {
  readonly capabilities: ServerCapabilities | undefined
  readonly isInitialized: boolean
  start(command: string, args: string[], options?): Promise<void>
  initialize(params: InitializeParams): Promise<InitializeResult>
  sendRequest<TResult>(method: string, params: unknown): Promise<TResult>
  sendNotification(method: string, params: unknown): Promise<void>
  onNotification(method: string, handler): void
  onRequest<TParams, TResult>(method: string, handler): void
  stop(): Promise<void>
}
```

#### 3.1.2 关键实现细节

**进程启动与错误处理**:
```typescript
// 关键：等待 spawn 成功后再使用流
await new Promise<void>((resolve, reject) => {
  const onSpawn = (): void => { cleanup(); resolve() }
  const onError = (error: Error): void => { cleanup(); reject(error) }
  spawnedProcess.once('spawn', onSpawn)
  spawnedProcess.once('error', onError)
})
```

**优雅关闭**:
```typescript
async stop(): Promise<void> {
  isStopping = true  // 标记避免误报错误
  try {
    await connection.sendRequest('shutdown', {})
    await connection.sendNotification('exit', {})
  } finally {
    connection.dispose()
    process.kill()
    // 清理状态
  }
}
```

**延迟处理器注册**:
```typescript
// 支持在连接就绪前注册处理器，自动排队
onNotification(method, handler) {
  if (!connection) {
    pendingHandlers.push({ method, handler })
    return
  }
  connection.onNotification(method, handler)
}
```

### 3.2 LSPServerInstance - 状态机管理

**文件**: `src/services/lsp/LSPServerInstance.ts` (511行)

#### 3.2.1 状态机

```
                    ┌─────────────┐
         ┌─────────→│   stopped   │←────────┐
         │          └─────────────┘         │
         │ start()         ↑                │ stop()
         ↓                 │ error          │
    ┌─────────┐      ┌────┴────┐           │
    │ starting│─────→│  error  │───────────┘
    └─────────┘      └─────────┘
         │                ↑
         ↓ init success   │ crash
    ┌─────────┐           │
    │ running │───────────┘
    └─────────┘
         │
         ↓ stop()
    ┌─────────┐
    │stopping │
    └─────────┘
```

#### 3.2.2 瞬态错误重试

```typescript
const LSP_ERROR_CONTENT_MODIFIED = -32801  // rust-analyzer 索引中
const MAX_RETRIES_FOR_TRANSIENT_ERRORS = 3
const RETRY_BASE_DELAY_MS = 500  // 500ms, 1000ms, 2000ms

async function sendRequest<T>(method: string, params: unknown): Promise<T> {
  for (let attempt = 0; attempt <= MAX_RETRIES_FOR_TRANSIENT_ERRORS; attempt++) {
    try {
      return await client.sendRequest(method, params)
    } catch (error) {
      if (error.code === LSP_ERROR_CONTENT_MODIFIED && attempt < max) {
        await sleep(RETRY_BASE_DELAY_MS * Math.pow(2, attempt))
        continue
      }
      throw error
    }
  }
}
```

#### 3.2.3 初始化参数

```typescript
const initParams: InitializeParams = {
  processId: process.pid,
  initializationOptions: config.initializationOptions ?? {},
  workspaceFolders: [{ uri: workspaceUri, name: path.basename(workspaceFolder) }],
  rootPath: workspaceFolder,      // 已废弃但某些服务器需要
  rootUri: workspaceUri,          // 已废弃但 typescript-language-server 需要
  capabilities: {
    workspace: {
      configuration: false,       // 不声称支持 workspace/configuration
      workspaceFolders: false,    // 不处理 workspace/didChangeWorkspaceFolders
    },
    textDocument: {
      synchronization: { didSave: true },
      publishDiagnostics: { relatedInformation: true, tagSupport: { valueSet: [1, 2] } },
      hover: { contentFormat: ['markdown', 'plaintext'] },
      definition: { linkSupport: true },
      documentSymbol: { hierarchicalDocumentSymbolSupport: true },
    },
    general: { positionEncodings: ['utf-16'] },
  },
}
```

### 3.3 LSPServerManager - 多服务器协调

**文件**: `src/services/lsp/LSPServerManager.ts` (420行)

#### 3.3.1 扩展名路由

```typescript
// extensionMap: Map<ext, serverNames[]>
for (const ext of fileExtensions) {
  const normalized = ext.toLowerCase()
  if (!extensionMap.has(normalized)) {
    extensionMap.set(normalized, [])
  }
  extensionMap.get(normalized)!.push(serverName)
}

// 获取服务器时
function getServerForFile(filePath: string): LSPServerInstance | undefined {
  const ext = path.extname(filePath).toLowerCase()
  const serverNames = extensionMap.get(ext)
  return servers.get(serverNames?.[0])  // 使用第一个匹配的服务器
}
```

#### 3.3.2 文件同步

```typescript
async function openFile(filePath: string, content: string): Promise<void> {
  const server = await ensureServerStarted(filePath)
  const fileUri = pathToFileURL(path.resolve(filePath)).href
  
  // 避免重复打开
  if (openedFiles.get(fileUri) === server.name) return
  
  await server.sendNotification('textDocument/didOpen', {
    textDocument: {
      uri: fileUri,
      languageId: server.config.extensionToLanguage[ext] || 'plaintext',
      version: 1,
      text: content,
    },
  })
  openedFiles.set(fileUri, server.name)
}
```

### 3.4 LSPDiagnosticRegistry - 诊断管理

**文件**: `src/services/lsp/LSPDiagnosticRegistry.ts` (386行)

#### 3.4.1 容量限制

```typescript
const MAX_DIAGNOSTICS_PER_FILE = 10
const MAX_TOTAL_DIAGNOSTICS = 30
const MAX_DELIVERED_FILES = 500  // LRU缓存防止内存无限增长
```

#### 3.4.2 去重策略

```typescript
// 1. 批次内去重（同一轮次）
const seenDiagnostics = new Set<string>()

// 2. 跨轮次去重（已交付的）
const deliveredDiagnostics = new LRUCache<string, Set<string>>({ max: MAX_DELIVERED_FILES })

// 诊断键：message + severity + range + source + code
function createDiagnosticKey(diag): string {
  return jsonStringify({
    message: diag.message,
    severity: diag.severity,
    range: diag.range,
    source: diag.source || null,
    code: diag.code || null,
  })
}
```

#### 3.4.3 优先级排序

```typescript
// Error=1 < Warning=2 < Info=3 < Hint=4
file.diagnostics.sort((a, b) => severityToNumber(a.severity) - severityToNumber(b.severity))
```

### 3.5 passiveFeedback - 诊断处理器

**文件**: `src/services/lsp/passiveFeedback.ts` (328行)

#### 3.5.1 处理器注册

```typescript
export function registerLSPNotificationHandlers(manager: LSPServerManager): HandlerRegistrationResult {
  for (const [serverName, serverInstance] of manager.getAllServers()) {
    serverInstance.onNotification('textDocument/publishDiagnostics', (params) => {
      // 验证参数结构
      if (!params?.uri || !params?.diagnostics) return
      
      // 转换格式并注册
      const diagnosticFiles = formatDiagnosticsForAttachment(params)
      registerPendingLSPDiagnostic({ serverName, files: diagnosticFiles })
    })
  }
}
```

#### 3.5.2 诊断格式转换

```typescript
function mapLSPSeverity(lspSeverity: number | undefined): 'Error' | 'Warning' | 'Info' | 'Hint' {
  switch (lspSeverity) {
    case 1: return 'Error'
    case 2: return 'Warning'
    case 3: return 'Info'
    case 4: return 'Hint'
    default: return 'Error'
  }
}
```

### 3.6 manager.ts - 全局单例

**文件**: `src/services/lsp/manager.ts` (289行)

#### 3.6.1 初始化状态机

```typescript
type InitializationState = 'not-started' | 'pending' | 'success' | 'failed'

let lspManagerInstance: LSPServerManager | undefined
let initializationState: InitializationState = 'not-started'
let initializationGeneration = 0  // 防止过期初始化结果
```

#### 3.6.2 重初始化支持

```typescript
export function reinitializeLspServerManager(): void {
  // 关闭旧实例（fire-and-forget）
  if (lspManagerInstance) {
    void lspManagerInstance.shutdown().catch(() => {})
  }
  
  // 重置状态并重新初始化
  lspManagerInstance = undefined
  initializationState = 'not-started'
  initializeLspServerManager()
}
```

### 3.7 LSPTool - 工具接口

**文件**: `src/tools/LSPTool/LSPTool.ts` (860行)

#### 3.7.1 调用流程

```typescript
async call(input: Input, _context) {
  // 1. 等待初始化完成
  await waitForInitialization()
  
  // 2. 获取管理器
  const manager = getLspServerManager()
  if (!manager) return { data: { error: 'not initialized' } }
  
  // 3. 确保文件已打开
  if (!manager.isFileOpen(absolutePath)) {
    const content = await readFile(absolutePath)
    await manager.openFile(absolutePath, content)
  }
  
  // 4. 发送请求
  const result = await manager.sendRequest(absolutePath, method, params)
  
  // 5. 过滤 gitignored 文件
  if (operation involves locations) {
    result = await filterGitIgnoredLocations(result, cwd)
  }
  
  // 6. 格式化输出
  return formatResult(operation, result, cwd)
}
```

#### 3.7.2 Git 忽略过滤

```typescript
async function filterGitIgnoredLocations<T extends Location>(locations: T[], cwd: string): Promise<T[]> {
  const uniquePaths = [...new Set(locations.map(l => uriToFilePath(l.uri)))]
  const ignoredPaths = new Set<string>()
  
  // 批量检查（每批50个）
  for (const batch of chunks(uniquePaths, 50)) {
    const result = await execFileNoThrowWithCwd('git', ['check-ignore', ...batch], { cwd })
    if (result.code === 0) {
      result.stdout.split('\n').forEach(p => ignoredPaths.add(p.trim()))
    }
  }
  
  return locations.filter(loc => !ignoredPaths.has(uriToFilePath(loc.uri)))
}
```

---

## 关键代码路径与文件引用

### 4.1 核心文件清单

| 文件路径 | 行数 | 职责 |
|----------|------|------|
| `src/services/lsp/LSPClient.ts` | 447 | JSON-RPC通信、进程管理 |
| `src/services/lsp/LSPServerInstance.ts` | 511 | 单服务器生命周期、状态机 |
| `src/services/lsp/LSPServerManager.ts` | 420 | 多服务器协调、文件路由 |
| `src/services/lsp/manager.ts` | 289 | 全局单例、初始化管理 |
| `src/services/lsp/config.ts` | 79 | 配置加载 |
| `src/services/lsp/LSPDiagnosticRegistry.ts` | 386 | 诊断收集与去重 |
| `src/services/lsp/passiveFeedback.ts` | 328 | 诊断处理器注册 |
| `src/tools/LSPTool/LSPTool.ts` | 860 | 工具接口实现 |
| `src/tools/LSPTool/formatters.ts` | 592 | 结果格式化 |
| `src/tools/LSPTool/schemas.ts` | 215 | 输入校验模式 |
| `src/tools/LSPTool/UI.tsx` | 228 | UI渲染组件 |
| `src/utils/plugins/lspPluginIntegration.ts` | 387 | 插件LSP配置解析 |
| `src/utils/plugins/lspRecommendation.ts` | 374 | 插件推荐逻辑 |
| `src/utils/plugins/schemas.ts` | 1000+ | LspServerConfigSchema |
| `src/hooks/useLspPluginRecommendation.tsx` | 194 | 推荐Hook |
| `src/hooks/notifs/useLspInitializationNotification.tsx` | 143 | 错误通知 |

### 4.2 关键调用链

#### 4.2.1 初始化流程

```
entrypoints/init.ts
  └── initializeLspServerManager() [manager.ts:145]
        └── createLSPServerManager() [LSPServerManager.ts:59]
              ├── getAllLspServers() [config.ts:15]
              │     └── loadAllPluginsCacheOnly() 
              │     └── getPluginLspServers() [lspPluginIntegration.ts:322]
              └── createLSPServerInstance() [LSPServerInstance.ts:90]
                    └── createLSPClient() [LSPClient.ts:51]
        └── registerLSPNotificationHandlers() [passiveFeedback.ts:125]
```

#### 4.2.2 工具调用流程

```
LSPTool.call() [LSPTool.ts:224]
  ├── waitForInitialization() [manager.ts:121]
  ├── getLspServerManager() [manager.ts:63]
  ├── manager.openFile() [LSPServerManager.ts:270]
  │     └── server.sendNotification('textDocument/didOpen')
  ├── manager.sendRequest() [LSPServerManager.ts:244]
  │     └── server.sendRequest() [LSPServerInstance.ts:355]
  │           └── client.sendRequest() [LSPClient.ts:289]
  ├── filterGitIgnoredLocations() [LSPTool.ts:556]
  └── formatResult() [LSPTool.ts:636]
        └── formatXXXResult() [formatters.ts]
```

#### 4.2.3 诊断接收流程

```
LSP Server
  └── publishDiagnostics notification
        └── handler [passiveFeedback.ts:161]
              ├── formatDiagnosticsForAttachment() [passiveFeedback.ts:43]
              └── registerPendingLSPDiagnostic() [LSPDiagnosticRegistry.ts:65]
                    └── pendingDiagnostics.set(id, diagnostic)

// 稍后，在对话中
getAttachments()
  └── checkForLSPDiagnostics() [LSPDiagnosticRegistry.ts:193]
        └── deduplicateDiagnosticFiles()
```

### 4.3 类型定义

类型定义分散在以下位置：

| 类型 | 定义位置 | 说明 |
|------|----------|------|
| `LspServerConfig` | `src/services/lsp/types.js` (编译后) | 基础服务器配置 |
| `ScopedLspServerConfig` | `src/services/lsp/types.js` | 带作用域的配置 |
| `LspServerState` | `src/services/lsp/types.js` | 'stopped' \| 'starting' \| 'running' \| 'stopping' \| 'error' |
| `LSPClient` | `src/services/lsp/LSPClient.ts:21` | 客户端接口 |
| `LSPServerInstance` | `src/services/lsp/LSPServerInstance.ts:33` | 实例接口 |
| `LSPServerManager` | `src/services/lsp/LSPServerManager.ts:16` | 管理器接口 |
| `PendingLSPDiagnostic` | `src/services/lsp/LSPDiagnosticRegistry.ts:12` | 待处理诊断 |
| `DiagnosticFile` | `src/services/diagnosticTracking.ts:25` | 诊断文件格式 |

---

## 依赖与外部交互

### 5.1 外部依赖

| 包名 | 用途 |
|------|------|
| `vscode-jsonrpc` | JSON-RPC 协议实现 |
| `vscode-languageserver-protocol` | LSP 协议类型定义 |
| `vscode-languageserver-types` | LSP 数据类型（Location, Hover等） |
| `lru-cache` | 诊断去重缓存 |
| `zod/v4` | 配置校验 |

### 5.2 内部依赖

| 模块 | 用途 |
|------|------|
| `src/utils/plugins/*` | 插件加载、LSP配置解析 |
| `src/services/diagnosticTracking.ts` | DiagnosticFile 类型定义 |
| `src/services/mcp/client.ts` | IDE RPC 调用（诊断追踪） |
| `src/utils/debug.ts` | `logForDebugging()` |
| `src/utils/log.ts` | `logError()` |
| `src/utils/subprocessEnv.ts` | 子进程环境变量 |

### 5.3 与插件系统集成

```
Plugin Manifest (plugin.json)
  └── lspServers?: string | Record<string, LspServerConfig> | Array<...>
        
加载流程:
  loadAllPluginsCacheOnly()
    └── getPluginLspServers() [lspPluginIntegration.ts:322]
          ├── loadPluginLspServers() - 读取 .lsp.json 或 manifest
          ├── resolvePluginLspEnvironment() - 解析 ${CLAUDE_PLUGIN_ROOT} 等变量
          └── addPluginScopeToLspServers() - 添加 plugin:pluginName: 前缀
```

### 5.4 配置来源

| 来源 | 优先级 | 说明 |
|------|--------|------|
| `.lsp.json` | 高 | 插件目录下的独立配置文件 |
| `manifest.lspServers` | 中 | 内联配置或引用外部文件 |
| 用户配置 | 低 | `${user_config.KEY}` 变量替换 |

---

## 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 进程管理风险

| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| 僵尸进程 | 服务器崩溃后残留进程 | `isStopping` 标记 + `process.kill()` |
| 无限重启 | 持续崩溃导致进程爆炸 | `maxRestarts` 限制（默认3次） |
| 启动超时 | 服务器初始化卡住 | `startupTimeout` 配置 |
| 内存泄漏 | 长期运行积累 | LRU缓存限制诊断数量 |

#### 6.1.2 并发与竞态条件

```typescript
// 风险：多文件同时打开可能导致重复启动
if (server.state === 'stopped' || server.state === 'error') {
  await server.start()  // 无锁，可能并发执行
}

// 当前缓解：状态检查 + 启动中的 Promise 复用
```

#### 6.1.3 诊断风暴

```typescript
// 风险：频繁编辑导致大量诊断通知
// 缓解：容量限制 + 去重 + LRU缓存
const MAX_DIAGNOSTICS_PER_FILE = 10
const MAX_TOTAL_DIAGNOSTICS = 30
```

### 6.2 边界情况

#### 6.2.1 文件路径处理

```typescript
// Windows 路径问题
file:///C:/path → /C:/path → C:/path (需要特殊处理)

// UNC 路径安全风险
if (absolutePath.startsWith('\\\\') || absolutePath.startsWith('//')) {
  return { result: true }  // 跳过文件系统操作防止NTLM凭证泄漏
}
```

#### 6.2.2 LSP 协议兼容性

| 问题 | 处理 |
|------|------|
| 服务器请求 `workspace/configuration` | 返回 `null` 数组（我们声明不支持） |
| ContentModified 错误 (-32801) | 指数退避重试（500ms, 1000ms, 2000ms） |
| LocationLink vs Location | 统一转换为 Location 处理 |
| DocumentSymbol vs SymbolInformation | 运行时检测格式并分别处理 |

#### 6.2.3 大文件处理

```typescript
const MAX_LSP_FILE_SIZE_BYTES = 10_000_000  // 10MB
if (stats.size > MAX_LSP_FILE_SIZE_BYTES) {
  return { result: `File too large (${Math.ceil(stats.size / 1_000_000)}MB exceeds 10MB limit)` }
}
```

### 6.3 改进建议

#### 6.3.1 高优先级

1. **并发控制**: 为 `ensureServerStarted` 添加锁机制，防止并发启动同一服务器
   ```typescript
   // 建议：添加 per-server Promise 锁
   const startingPromises = new Map<string, Promise<void>>()
   ```

2. **健康检查增强**: 当前仅检查状态，建议添加心跳检测
   ```typescript
   // 建议：定期发送 ping 或利用 LSP 的 $/cancelRequest
   ```

3. **诊断持久化**: 当前诊断在重启后丢失，建议考虑会话级持久化

#### 6.3.2 中优先级

4. **多服务器冲突**: 同一扩展名有多个服务器时，当前只使用第一个，建议支持优先级或合并结果

5. **配置热更新**: 当前需要 `/reload-plugins` 才能识别新配置，建议监听文件变化

6. **性能监控**: 添加 LSP 请求耗时、服务器启动时间等指标

#### 6.3.3 低优先级

7. **LSP 3.17+ 支持**: 当前使用基础功能，可考虑支持 Inlay Hints、Inline Values 等新特性

8. **Workspace Folders 动态变更**: 当前声明不支持，可考虑实现

9. **诊断代码操作**: 接收 `textDocument/codeAction` 并展示给用户

### 6.4 测试建议

| 场景 | 测试要点 |
|------|----------|
| 服务器启动失败 | 命令不存在、权限不足、配置错误 |
| 服务器运行时崩溃 | 模拟进程退出、验证重启逻辑 |
| 并发请求 | 多文件同时操作同一服务器 |
| 大文件处理 | 超过10MB限制的行为 |
| 诊断去重 | 相同诊断不重复显示 |
| 跨平台路径 | Windows/Linux/macOS 路径格式 |
| Git 忽略过滤 | 各种 git 配置下的行为 |

---

## 附录：配置示例

### 插件 LSP 配置 (plugin.json)

```json
{
  "name": "typescript-plugin",
  "lspServers": {
    "typescript": {
      "command": "typescript-language-server",
      "args": ["--stdio"],
      "extensionToLanguage": {
        ".ts": "typescript",
        ".tsx": "typescriptreact",
        ".js": "javascript",
        ".jsx": "javascriptreact"
      },
      "initializationOptions": {
        "preferences": {
          "includePackageJsonAutoImports": "auto"
        }
      },
      "maxRestarts": 3,
      "startupTimeout": 30000
    }
  }
}
```

### 独立配置文件 (.lsp.json)

```json
{
  "rust-analyzer": {
    "command": "rust-analyzer",
    "extensionToLanguage": {
      ".rs": "rust"
    },
    "env": {
      "RA_LOG": "info"
    }
  }
}
```

---

*文档生成时间: 2026-04-01*
*研究范围: src/services/lsp/ 及其直接依赖*
