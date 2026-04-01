# src/entrypoints 目录研究文档

## 1. 场景与职责

`src/entrypoints` 目录是 Claude Code CLI 的**入口点集合**，负责定义应用程序的多种启动模式和对外接口。该目录是 CLI 与外部环境（用户、IDE、MCP 服务器、SDK 消费者）交互的边界层。

### 1.1 核心场景

| 场景 | 描述 | 入口文件 |
|------|------|----------|
| **交互式 CLI** | 用户通过终端启动 REPL 界面 | `cli.tsx` → `main.tsx` |
| **非交互式模式** | 脚本化调用 (`-p`/`--print`) | `cli.tsx` → `main.tsx` → `print.ts` |
| **MCP 服务器模式** | 作为 Model Context Protocol 服务器运行 | `mcp.ts` |
| **远程控制模式** | `claude remote-control` 桥接模式 | `cli.tsx` → `bridge/` |
| **Daemon 模式** | 后台守护进程 (`claude daemon`) | `cli.tsx` → `daemon/` |
| **SDK 集成** | 供外部 SDK 调用的类型定义 | `agentSdkTypes.ts` + `sdk/` |

### 1.2 目录职责

- **启动流程编排**：根据命令行参数和环境变量选择执行路径
- **初始化管理**：配置系统、遥测、权限、网络代理的初始化
- **协议适配**：MCP 协议、SDK 控制协议、桥接协议的实现
- **类型契约**：为 SDK 消费者提供 TypeScript 类型定义

---

## 2. 功能点目的

### 2.1 cli.tsx - 主入口点

**目的**：最小化启动开销，实现快速路径分流。

**关键设计**：
- 零依赖快速路径：`--version` 检查不加载任何模块
- 动态导入策略：所有功能模块按需加载，减少冷启动时间
- 特性门控（Feature Gates）：使用 `feature()` 函数进行编译时死代码消除

**分流逻辑**：
```
--version/-v → 直接输出版本
--dump-system-prompt → 输出系统提示词
--claude-in-chrome-mcp → Chrome 扩展 MCP 模式
--chrome-native-host → Chrome Native Messaging
--computer-use-mcp → 计算机使用 MCP 模式
--daemon-worker → Daemon 工作进程
remote-control/rc/remote/sync/bridge → 远程控制模式
daemon → 守护进程模式
ps/logs/attach/kill/--bg → 后台会话管理
new/list/reply → 模板任务
environment-runner → BYOC 环境运行器
self-hosted-runner → 自托管运行器
--tmux + --worktree → Tmux 工作树模式
(default) → 完整 CLI 启动
```

### 2.2 init.ts - 初始化核心

**目的**：集中管理应用程序初始化生命周期。

**初始化阶段**：
1. **配置启用** (`enableConfigs`)：验证并激活配置系统
2. **安全环境变量** (`applySafeConfigEnvironmentVariables`)：在信任对话框前应用安全的环境变量
3. **CA 证书配置** (`applyExtraCACertsFromConfig`)：在首次 TLS 握手前配置额外证书
4. **优雅关闭** (`setupGracefulShutdown`)：注册进程退出清理
5. **遥测初始化** (`initialize1PEventLogging`)：延迟加载 OpenTelemetry 模块
6. **OAuth 账户信息** (`populateOAuthAccountInfoIfNeeded`)：填充 OAuth 账户缓存
7. **IDE 检测** (`initJetBrainsDetection`)：异步检测 JetBrains IDE
8. **仓库检测** (`detectCurrentRepository`)：异步检测 GitHub 仓库
9. **远程设置加载** (`initializeRemoteManagedSettingsLoadingPromise`)：企业设置
10. **策略限制加载** (`initializePolicyLimitsLoadingPromise`)：组织策略
11. **mTLS 配置** (`configureGlobalMTLS`)：双向 TLS
12. **代理配置** (`configureGlobalAgents`)：HTTP/HTTPS 代理
13. **API 预连接** (`preconnectAnthropicApi`)：TCP/TLS 握手预热
14. **上游代理** (`initUpstreamProxy`)：CCR 环境的 CONNECT 中继
15. **LSP 清理注册** (`registerCleanup`)：LSP 服务器管理器清理
16. **团队清理注册** (`cleanupSessionTeams`)：子代理团队清理
17. **草稿板目录** (`ensureScratchpadDir`)：草稿板功能

### 2.3 mcp.ts - MCP 服务器入口

**目的**：将 Claude Code 作为 MCP 服务器运行，供其他 MCP 客户端调用。

**功能**：
- 使用 `@modelcontextprotocol/sdk` 创建标准 MCP 服务器
- 暴露所有内置工具（`getTools()`）
- 支持 `review` 命令
- 工具输入验证和权限检查
- 错误处理和结果格式化

**架构**：
```typescript
Server (claude/tengu)
  ↓
ListToolsRequestSchema → 返回工具列表（含 inputSchema/outputSchema）
  ↓
CallToolRequestSchema → 执行工具调用 → 返回 CallToolResult
```

### 2.4 agentSdkTypes.ts - SDK 类型定义

**目的**：为 Claude Code Agent SDK 提供公共 API 类型。

**导出内容**：
- **核心类型**：`SDKMessage`, `SDKSession`, `SDKUserMessage`, `SDKResultMessage`
- **控制协议类型**：`SDKControlRequest`, `SDKControlResponse`
- **工具类型**：`SdkMcpToolDefinition`, `CallToolResult`
- **设置类型**：`Settings`
- **Hooks 类型**：`HookEvent`, `HookInput`, `HookJSONOutput`
- **Cron 调度类型**：`CronTask`, `CronJitterConfig`, `ScheduledTasksHandle`
- **远程控制类型**：`InboundPrompt`, `ConnectRemoteControlOptions`, `RemoteControlHandle`

**API 函数（占位符）**：
- `query()`：主查询函数
- `tool()`：定义自定义工具
- `createSdkMcpServer()`：创建 SDK MCP 服务器
- `unstable_v2_createSession/resumeSession/prompt()`：V2 API（不稳定）
- `listSessions/getSessionInfo/renameSession/tagSession/forkSession`：会话管理
- `watchScheduledTasks()`：Cron 任务监控
- `connectRemoteControl()`：远程控制连接

### 2.5 sandboxTypes.ts - 沙箱配置类型

**目的**：定义沙箱配置的单一事实来源。

**配置模式**：
- `SandboxNetworkConfigSchema`：网络配置（允许域名、Unix Socket、代理端口）
- `SandboxFilesystemConfigSchema`：文件系统配置（读写允许/拒绝路径）
- `SandboxSettingsSchema`：完整沙箱设置（启用状态、平台限制、命令排除）

**安全特性**：
- `failIfUnavailable`：沙箱不可用时是否退出
- `enabledPlatforms`：限制沙箱仅在特定平台启用
- `autoAllowBashIfSandboxed`：沙箱启用时自动允许 Bash
- `allowUnsandboxedCommands`：允许非沙箱命令开关

### 2.6 sdk/ 子目录 - SDK 内部类型

#### coreSchemas.ts
- **用途**：Zod Schema 定义，作为 SDK 数据类型的单一事实来源
- **内容**：
  - `ModelUsageSchema`：模型使用统计
  - `ThinkingConfigSchema`：思考配置（adaptive/enabled/disabled）
  - `McpServerConfigSchema`：MCP 服务器配置（stdio/SSE/HTTP/SDK）
  - `PermissionSchema`：权限规则、决策、模式
  - `HookSchema`：27 种 Hook 事件的输入/输出定义
  - `SDKMessageSchema`：所有 SDK 消息类型的联合
  - `AgentDefinitionSchema`：子代理定义

#### controlSchemas.ts
- **用途**：SDK 控制协议的 Zod Schema
- **内容**：
  - `SDKControlRequestSchema`：控制请求（interrupt/permission/mcp_status 等）
  - `SDKControlResponseSchema`：控制响应
  - `StdoutMessageSchema`/`StdinMessageSchema`：标准输入输出消息格式

#### coreTypes.ts
- **用途**：重新导出生成的类型和沙箱类型
- **常量**：`HOOK_EVENTS` 数组、`EXIT_REASONS` 数组

---

## 3. 具体技术实现

### 3.1 快速路径优化（cli.tsx）

**版本检查零依赖**：
```typescript
// 第 37-42 行：不加载任何模块，直接输出版本
if (args.length === 1 && (args[0] === '--version' || args[0] === '-v')) {
  console.log(`${MACRO.VERSION} (Claude Code)`);
  return;
}
```

**启动性能分析**：
```typescript
// 使用 startupProfiler 记录关键路径时间戳
const { profileCheckpoint } = await import('../utils/startupProfiler.js');
profileCheckpoint('cli_entry');
```

**特性门控死代码消除**：
```typescript
// feature() 在构建时内联，未使用的代码路径被消除
if (feature('DUMP_SYSTEM_PROMPT') && args[0] === '--dump-system-prompt') {
  // 仅内部构建包含此代码
}
```

### 3.2 初始化错误处理（init.ts）

**配置解析错误**：
```typescript
if (error instanceof ConfigParseError) {
  if (getIsNonInteractiveSession()) {
    // 非交互模式：直接输出错误到 stderr
    process.stderr.write(`Configuration error...`);
    gracefulShutdownSync(1);
  } else {
    // 交互模式：显示 Ink 对话框
    return import('../components/InvalidConfigDialog.js').then(m =>
      m.showInvalidConfigDialog({ error }),
    );
  }
}
```

**遥测延迟初始化**：
```typescript
// 等待远程管理设置加载后再初始化遥测
if (isEligibleForRemoteManagedSettings()) {
  void waitForRemoteManagedSettingsToLoad()
    .then(async () => {
      applyConfigEnvironmentVariables(); // 重新应用环境变量
      await doInitializeTelemetry();
    });
}
```

### 3.3 MCP 服务器实现（mcp.ts）

**工具列表处理**：
```typescript
server.setRequestHandler(ListToolsRequestSchema, async () => {
  const tools = getTools(toolPermissionContext);
  return {
    tools: await Promise.all(
      tools.map(async tool => ({
        ...tool,
        description: await tool.prompt({...}),
        inputSchema: zodToJsonSchema(tool.inputSchema),
        outputSchema: tool.outputSchema 
          ? zodToJsonSchema(tool.outputSchema) 
          : undefined,
      })),
    ),
  };
});
```

**工具调用处理**：
```typescript
server.setRequestHandler(CallToolRequestSchema, async ({ params }) => {
  // 1. 查找工具
  const tool = findToolByName(tools, name);
  
  // 2. 构建工具使用上下文
  const toolUseContext: ToolUseContext = {
    abortController: createAbortController(),
    options: { /* MCP 特定选项 */ },
    getAppState: () => getDefaultAppState(),
    // ...
  };
  
  // 3. 验证和调用
  const validationResult = await tool.validateInput?.(args, toolUseContext);
  const finalResult = await tool.call(args, toolUseContext, hasPermissionsToUseTool, ...);
  
  // 4. 格式化输出
  return { content: [{ type: 'text', text: result }] };
});
```

### 3.4 Schema 懒加载模式

**lazySchema 工具**：
```typescript
// 使用函数包装避免循环依赖和提前计算
export const ModelUsageSchema = lazySchema(() =>
  z.object({
    inputTokens: z.number(),
    // ...
  }),
);
```

**类型生成流程**：
```
coreSchemas.ts (Zod Schema) 
  ↓ scripts/generate-sdk-types.ts
coreTypes.generated.ts (TypeScript 类型)
  ↓ 重新导出
coreTypes.ts
```

### 3.5 控制协议消息格式

**请求消息结构**：
```typescript
{
  type: 'control_request',
  request_id: string,
  request: {
    subtype: 'can_use_tool' | 'interrupt' | 'mcp_status' | ...,
    // 子类型特定字段
  }
}
```

**响应消息结构**：
```typescript
{
  type: 'control_response',
  response: {
    subtype: 'success' | 'error',
    request_id: string,
    response?: Record<string, unknown>,
    error?: string,
  }
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 启动流程路径

```
cli.tsx (入口)
  ├─ --version → 直接返回
  ├─ --daemon-worker → ../daemon/workerRegistry.js
  ├─ remote-control → ../bridge/bridgeMain.js
  ├─ daemon → ../daemon/main.js
  ├─ ps/logs/attach/kill → ../cli/bg.js
  ├─ mcp serve → ../cli/handlers/mcp.tsx → mcp.ts
  ├─ environment-runner → ../environment-runner/main.js
  ├─ self-hosted-runner → ../self-hosted-runner/main.js
  └─ (default) → ../main.js
       ↓
  init.ts (初始化)
       ↓
  main.tsx (REPL 或 print 模式)
```

### 4.2 MCP 服务器路径

```
cli.tsx
  ↓ 检测到 "mcp" 参数
main.tsx → mcpServeHandler (cli/handlers/mcp.tsx)
  ↓
mcp.ts → startMCPServer()
  ↓
@modelcontextprotocol/sdk Server
  ↓
工具调用 → ../Tool.js findToolByName/call
```

### 4.3 SDK 集成路径

```
外部 SDK
  ↓ 导入类型
entrypoints/agentSdkTypes.js
  ├─ coreTypes.js ← 消息类型
  ├─ runtimeTypes.js ← 接口/回调
  └─ controlTypes.js ← 控制协议

外部 SDK 运行时
  ↓ spawn CLI
cli.tsx --sdk-url ...
  ↓
main.tsx (非交互模式)
  ↓
StructuredIO (cli/structuredIO.ts)
  ↓ 控制协议通信
SDKControlRequest/Response
```

### 4.4 关键文件引用关系

| 文件 | 被引用位置 | 用途 |
|------|-----------|------|
| `cli.tsx` | `package.json` (bin), `build.ts` | 主入口点 |
| `init.ts` | `main.tsx`, `print.ts`, `replBridge.ts` | 初始化核心 |
| `mcp.ts` | `cli/handlers/mcp.tsx` | MCP 服务器 |
| `agentSdkTypes.ts` | `cli/structuredIO.ts`, `bridge/*.ts`, `utils/hooks.ts` | SDK 类型 |
| `sandboxTypes.ts` | `utils/sandbox/*.ts`, `entrypoints/sdk/coreTypes.ts` | 沙箱配置 |
| `sdk/coreSchemas.ts` | `schemas/hooks.ts`, `utils/settings/types.ts` | Schema 定义 |
| `sdk/controlSchemas.ts` | `cli/structuredIO.ts`, `bridge/remoteBridgeCore.ts` | 控制协议 |

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖 | 用途 | 文件 |
|------|------|------|
| `@modelcontextprotocol/sdk` | MCP 协议实现 | `mcp.ts` |
| `zod/v4` | Schema 验证和类型推导 | `sdk/*.ts` |
| `bun:bundle` | 特性门控和构建时宏 | `cli.tsx` |
| `@anthropic-ai/sdk` | API 消息类型占位 | `sdk/coreSchemas.ts` |

### 5.2 内部依赖

**被 entrypoints 依赖的核心模块**：
- `../utils/startupProfiler.js` - 性能分析
- `../utils/config.js` - 配置系统
- `../utils/model/model.js` - 模型管理
- `../constants/prompts.js` - 系统提示词
- `../bootstrap/state.js` - 应用状态
- `../Tool.js` - 工具系统
- `../tools.js` - 工具注册表
- `../services/policyLimits/index.js` - 策略限制
- `../utils/gracefulShutdown.js` - 优雅关闭

**依赖 entrypoints 的模块**：
- `cli/structuredIO.ts` - SDK 消息协议
- `cli/print.ts` - 非交互式输出
- `bridge/replBridge.ts` - 远程控制桥接
- `bridge/createSession.ts` - 桥接会话创建
- `utils/hooks.ts` - Hooks 系统
- `utils/settings/types.ts` - 设置类型
- `schemas/hooks.ts` - Hooks Schema

### 5.3 环境变量交互

| 变量 | 设置位置 | 用途 |
|------|---------|------|
| `COREPACK_ENABLE_AUTO_PIN` | `cli.tsx` (顶部) | 禁用 corepack 自动固定 |
| `CLAUDE_CODE_REMOTE` | `cli.tsx` | CCR 环境检测，设置 Node 堆大小 |
| `CLAUDE_CODE_ABLATION_BASELINE` | `cli.tsx` | L0 消融基线实验 |
| `CLAUDE_CODE_SIMPLE` | `cli.tsx` | 简化模式（--bare） |
| `CLAUDE_CODE_ENTRYPOINT` | `main.tsx` | 入口点标识 |
| `CLAUDE_CODE_DISABLE_*` | `cli.tsx` | 各类功能禁用标志 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 启动时序风险

**问题**：`cli.tsx` 中的特性门控检查依赖于 `feature()` 函数，该函数在构建时内联。如果特性配置在运行时变化，可能导致行为不一致。

**代码位置**：`cli.tsx` 第 21-26 行
```typescript
if (feature('ABLATION_BASELINE') && process.env.CLAUDE_CODE_ABLATION_BASELINE) {
  // 环境变量在运行时检查，但 feature() 在构建时决定
}
```

**缓解**：特性门控仅用于代码消除，运行时行为应通过环境变量完全控制。

#### 6.1.2 MCP 服务器权限上下文

**问题**：`mcp.ts` 使用 `getEmptyToolPermissionContext()` 创建空权限上下文，可能导致权限检查不完整。

**代码位置**：`mcp.ts` 第 62-64 行
```typescript
const toolPermissionContext = getEmptyToolPermissionContext();
const tools = getTools(toolPermissionContext);
```

**影响**：MCP 服务器模式下的工具调用可能绕过某些权限检查。

#### 6.1.3 Schema 循环依赖

**问题**：`coreSchemas.ts` 中大量使用 `z.lazy()` 和 `lazySchema()` 处理循环依赖，复杂的 Schema 关系可能导致运行时错误难以调试。

**示例**：`HookInputSchema` 联合了 27 种不同的 Hook 输入类型。

### 6.2 边界条件

#### 6.2.1 初始化超时

- **远程设置加载**：`initializeRemoteManagedSettingsLoadingPromise()` 包含超时机制，防止死锁
- **策略限制加载**：`initializePolicyLimitsLoadingPromise()` 同样有超时保护
- **OAuth 账户填充**：异步进行，不阻塞主流程

#### 6.2.2 MCP 服务器限制

- **输出 Schema 限制**：MCP SDK 要求根级别 `type: "object"`，`anyOf`/`oneOf` 被跳过（第 72-81 行）
- **缓存大小**：`READ_FILE_STATE_CACHE_SIZE = 100` 文件，`25MB` 限制
- **仅支持 `review` 命令**：`MCP_COMMANDS` 数组硬编码

#### 6.2.3 沙箱平台限制

- `enabledPlatforms`：可限制沙箱仅在特定平台启用（如仅 macOS）
- `allowUnixSockets`：macOS 特有配置，Linux 上被忽略（seccomp 限制）
- `enableWeakerNetworkIsolation`：macOS 特有，降低安全性以支持 Go 工具 TLS

### 6.3 改进建议

#### 6.3.1 架构改进

1. **统一入口点注册**
   - 当前入口点类型分散在 `main.tsx` 和 `cli.tsx` 中
   - 建议创建统一的 `EntrypointType` 枚举和注册表

2. **MCP 服务器权限增强**
   - 实现完整的权限上下文传递
   - 支持用户级别的权限配置

3. **Schema 验证优化**
   - 考虑使用 `zod` 的预编译功能提升性能
   - 添加 Schema 版本控制以支持向后兼容

#### 6.3.2 可观测性改进

1. **启动流程追踪**
   - 当前使用 `profileCheckpoint` 记录时间点
   - 建议添加结构化日志输出启动各阶段耗时

2. **错误上下文**
   - MCP 服务器错误处理可以包含更多上下文信息
   - 添加工具调用链追踪

#### 6.3.3 安全加固

1. **环境变量验证**
   - 对 `CLAUDE_CODE_*` 环境变量添加验证
   - 防止恶意环境变量注入

2. **MCP 输入验证**
   - 当前 `// TODO: validate input types with zod`
   - 建议实现完整的输入验证

#### 6.3.4 性能优化

1. **动态导入优化**
   - 分析并减少动态导入的瀑布效应
   - 考虑预加载关键路径模块

2. **Schema 懒加载**
   - 评估 `lazySchema` 的实际收益
   - 考虑静态导入以利用 bundler 优化

---

## 附录：文件清单

```
src/entrypoints/
├── cli.tsx                 # 主 CLI 入口点
├── init.ts                 # 初始化核心
├── mcp.ts                  # MCP 服务器入口
├── agentSdkTypes.ts        # SDK 公共 API 类型
├── sandboxTypes.ts         # 沙箱配置类型
└── sdk/
    ├── coreSchemas.ts      # SDK 核心 Zod Schema
    ├── coreTypes.ts        # SDK 核心类型导出
    └── controlSchemas.ts   # 控制协议 Schema
```

---

*研究执行者：kimi (k2p5)*
*研究时间：2026-03-31*
*研究范围：src/entrypoints 及其直接依赖上下文*
