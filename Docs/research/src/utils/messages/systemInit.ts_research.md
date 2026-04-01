# systemInit.ts 深度研究文档

## 1. 场景与职责

### 1.1 文件定位
`src/utils/messages/systemInit.ts` 是 Claude Code CLI 中负责构建 **SDK 初始化消息** 的核心模块。该模块主要服务于以下场景：

- **SDK/Headless 模式**：当 Claude Code 以程序化接口（SDK）方式被调用时，需要向调用方发送会话初始化元数据
- **Remote Control (Bridge) 模式**：当启用远程控制功能时，向连接的远程客户端（Web/iOS/Android）广播会话状态
- **REPL 模式**：在交互式 REPL 环境中，为桥接连接提供系统初始化信息

### 1.2 核心职责
1. **构建 `system/init` SDKMessage**：作为 SDK 流中的第一条消息，承载会话元数据
2. **工具名称兼容性处理**：维护 Agent 工具名称的向后兼容性（Task → Agent 迁移）
3. **会话上下文聚合**：收集并格式化当前会话的所有关键状态信息

---

## 2. 功能点目的

### 2.1 buildSystemInitMessage 函数

**目的**：构建完整的系统初始化消息，供 SDK 消费者使用。

**输入参数** (`SystemInitInputs`)：
| 字段 | 类型 | 说明 |
|------|------|------|
| `tools` | `ReadonlyArray<{name: string}>` | 可用工具列表 |
| `mcpClients` | `ReadonlyArray<{name: string; type: string}>` | MCP 服务器连接列表 |
| `model` | `string` | 当前使用的模型标识 |
| `permissionMode` | `PermissionMode` | 权限模式（default/acceptEdits/bypassPermissions/plan/dontAsk） |
| `commands` | `ReadonlyArray<CommandLike>` | 可用的斜杠命令列表 |
| `agents` | `ReadonlyArray<{agentType: string}>` | 可用的 Agent 类型列表 |
| `skills` | `ReadonlyArray<CommandLike>` | 可用的 Skill 列表 |
| `plugins` | `ReadonlyArray<{name, path, source}>` | 已加载的插件列表 |
| `fastMode` | `boolean \| undefined` | 快速模式状态 |

**输出** (`SDKMessage`)：
| 字段 | 来源 | 说明 |
|------|------|------|
| `type` | 硬编码 | `'system'` |
| `subtype` | 硬编码 | `'init'` |
| `cwd` | `getCwd()` | 当前工作目录 |
| `session_id` | `getSessionId()` | 会话唯一标识 |
| `tools` | 输入参数 + `sdkCompatToolName` | 工具名称列表（兼容处理后的） |
| `mcp_servers` | 输入参数 | MCP 服务器名称和状态 |
| `model` | 输入参数 | 模型标识 |
| `permissionMode` | 输入参数 | 权限模式 |
| `slash_commands` | 输入参数（过滤后） | 用户可调用的斜杠命令 |
| `apiKeySource` | `getAnthropicApiKeyWithSource()` | API Key 来源 |
| `betas` | `getSdkBetas()` | SDK 提供的 Beta 功能列表 |
| `claude_code_version` | `MACRO.VERSION` | Claude Code 版本号 |
| `output_style` | `getSettings_DEPRECATED()` | 输出样式配置 |
| `agents` | 输入参数 | Agent 类型列表 |
| `skills` | 输入参数（过滤后） | 用户可调用的 Skill |
| `plugins` | 输入参数 | 插件信息（名称、路径、来源） |
| `fast_mode_state` | `getFastModeState()` | 快速模式状态（off/on/cooldown） |
| `uuid` | `randomUUID()` | 消息唯一标识 |
| `messaging_socket_path` | `getUdsMessagingSocketPath()` | UDS 消息套接字路径（UDS_INBOX 功能开启时） |

### 2.2 sdkCompatToolName 函数

**目的**：处理 Agent 工具名称的向后兼容性。

**背景**：在 PR #19647 中，Agent 工具的 wire 名称从 `Task` 重命名为 `Agent`。为了避免在 patch 级别发布中破坏 SDK 消费者，该函数在 init/result 事件中继续发送 `'Task'` 名称，直到下一个 minor 版本。

**逻辑**：
```typescript
// AGENT_TOOL_NAME = 'Agent'
// LEGACY_AGENT_TOOL_NAME = 'Task'
return name === AGENT_TOOL_NAME ? LEGACY_AGENT_TOOL_NAME : name
```

---

## 3. 具体技术实现

### 3.1 关键流程

```
buildSystemInitMessage(inputs)
    │
    ├─> 获取设置: getSettings_DEPRECATED()
    │
    ├─> 获取 API Key 来源: getAnthropicApiKeyWithSource()
    │   └─> 返回 {key, source}，source 为 ApiKeySource 类型
    │
    ├─> 获取 SDK Betas: getSdkBetas()
    │   └─> 从 bootstrap/state.ts 的 STATE.sdkBetas 获取
    │
    ├─> 获取 CWD: getCwd()
    │   └─> 优先使用 AsyncLocalStorage 中的覆盖值，否则使用全局状态
    │
    ├─> 获取 Session ID: getSessionId()
    │   └─> 从 bootstrap/state.ts 的 STATE.sessionId 获取
    │
    ├─> 获取 Fast Mode 状态: getFastModeState(model, fastMode)
    │   └─> 计算 'off' | 'on' | 'cooldown'
    │
    ├─> [可选] 获取 UDS 消息套接字路径
    │   └─> 当 feature('UDS_INBOX') 为 true 时动态加载
    │
    └─> 构建并返回 SDKMessage 对象
```

### 3.2 数据结构

**SystemInitInputs**（输入）：
```typescript
type SystemInitInputs = {
  tools: ReadonlyArray<{ name: string }>
  mcpClients: ReadonlyArray<{ name: string; type: string }>
  model: string
  permissionMode: PermissionMode
  commands: ReadonlyArray<{ name: string; userInvocable?: boolean }>
  agents: ReadonlyArray<{ agentType: string }>
  skills: ReadonlyArray<{ name: string; userInvocable?: boolean }>
  plugins: ReadonlyArray<{ name: string; path: string; source: string }>
  fastMode: boolean | undefined
}
```

**SDKSystemMessageSchema**（输出 schema，来自 coreSchemas.ts）：
```typescript
{
  type: 'system'
  subtype: 'init'
  agents?: string[]
  apiKeySource: 'user' | 'project' | 'org' | 'temporary' | 'oauth'
  betas?: string[]
  claude_code_version: string
  cwd: string
  tools: string[]
  mcp_servers: Array<{ name: string; status: string }>
  model: string
  permissionMode: 'default' | 'acceptEdits' | 'bypassPermissions' | 'plan' | 'dontAsk'
  slash_commands: string[]
  output_style: string
  skills: string[]
  plugins: Array<{ name: string; path: string; source?: string }>
  fast_mode_state?: 'off' | 'on' | 'cooldown'
  uuid: string
  session_id: string
}
```

### 3.3 协议与命令

**调用路径 1：QueryEngine（SDK/Headless 模式）**
- 文件：`src/QueryEngine.ts`
- 调用位置：`submitMessage` 方法中，在处理用户输入后、进入查询循环前
- 代码片段：
```typescript
yield buildSystemInitMessage({
  tools,
  mcpClients,
  model: mainLoopModel,
  permissionMode: initialAppState.toolPermissionContext.mode as PermissionMode,
  commands,
  agents,
  skills,
  plugins: enabledPlugins,
  fastMode: initialAppState.fastMode,
})
```

**调用路径 2：useReplBridge（REPL Remote Control 模式）**
- 文件：`src/hooks/useReplBridge.tsx`
- 调用位置：桥接连接建立后（`connected` 状态）
- 特点：
  - 工具/MCP/插件信息被**脱敏**（空数组），防止敏感信息泄露到远程服务器
  - 只暴露桥接安全的命令（`isBridgeSafeCommand` 过滤）
- 代码片段：
```typescript
handleRef.current?.writeSdkMessages([buildSystemInitMessage({
  tools: [],  // 脱敏
  mcpClients: [],  // 脱敏
  model: mainLoopModelRef.current,
  permissionMode: state_0.toolPermissionContext.mode as PermissionMode,
  commands: commandsRef.current.filter(isBridgeSafeCommand),
  agents: state_0.agentDefinitions.activeAgents,
  skills,
  plugins: [],  // 脱敏
  fastMode: state_0.fastMode
})])
```

---

## 4. 关键代码路径与文件引用

### 4.1 直接依赖文件

| 文件路径 | 导入内容 | 用途 |
|---------|---------|------|
| `bun:bundle` | `feature` | 功能开关检查（UDS_INBOX） |
| `crypto` | `randomUUID` | 生成消息 UUID |
| `src/bootstrap/state.js` | `getSdkBetas`, `getSessionId` | 获取 SDK Betas 和会话 ID |
| `src/constants/outputStyles.js` | `DEFAULT_OUTPUT_STYLE_NAME` | 默认输出样式 |
| `src/entrypoints/agentSdkTypes.js` | `ApiKeySource`, `PermissionMode`, `SDKMessage` | 类型定义 |
| `src/tools/AgentTool/constants.js` | `AGENT_TOOL_NAME`, `LEGACY_AGENT_TOOL_NAME` | 工具名称常量 |
| `src/utils/auth.js` | `getAnthropicApiKeyWithSource` | 获取 API Key 来源 |
| `src/utils/cwd.js` | `getCwd` | 获取当前工作目录 |
| `src/utils/fastMode.js` | `getFastModeState` | 获取快速模式状态 |
| `src/utils/settings/settings.js` | `getSettings_DEPRECATED` | 获取用户设置 |

### 4.2 调用方文件

| 文件路径 | 调用函数 | 场景 |
|---------|---------|------|
| `src/QueryEngine.ts` | `buildSystemInitMessage` | SDK/Headless 模式初始化 |
| `src/hooks/useReplBridge.tsx` | `buildSystemInitMessage` | REPL 桥接连接建立 |
| `src/QueryEngine.ts` | `sdkCompatToolName` | 工具名称兼容性处理 |

### 4.3 相关类型定义文件

| 文件路径 | 内容 |
|---------|------|
| `src/entrypoints/sdk/coreSchemas.ts` | SDK 消息的 Zod Schema 定义（SDKSystemMessageSchema 等） |
| `src/entrypoints/sdk/coreTypes.ts` | 核心类型导出 |
| `src/entrypoints/agentSdkTypes.ts` | SDK 类型和函数定义 |

---

## 5. 依赖与外部交互

### 5.1 状态依赖

**Bootstrap State** (`src/bootstrap/state.ts`)：
- `getSessionId()`: 获取当前会话 ID
- `getSdkBetas()`: 获取 SDK 提供的 Beta 功能列表
- `STATE` 对象包含：sessionId, sdkBetas, cwd 等

**App State** (通过调用方传入)：
- `toolPermissionContext.mode`: 权限模式
- `fastMode`: 快速模式开关
- `agentDefinitions.activeAgents`: 活跃的 Agent 定义

### 5.2 设置依赖

**Settings** (`src/utils/settings/settings.ts`)：
- `getSettings_DEPRECATED()`: 获取合并后的设置对象
- 用于获取 `outputStyle` 配置

### 5.3 认证依赖

**Auth** (`src/utils/auth.ts`)：
- `getAnthropicApiKeyWithSource()`: 返回 `{key, source}`
- `ApiKeySource` 类型：`'ANTHROPIC_API_KEY' | 'apiKeyHelper' | '/login managed key' | 'none'`

### 5.4 快速模式依赖

**Fast Mode** (`src/utils/fastMode.ts`)：
- `getFastModeState(model, fastMode)`: 计算快速模式状态
- 返回：`'off' | 'on' | 'cooldown'`
- 考虑因素：功能开关、模型支持、组织策略、运行时状态

### 5.5 可选依赖（UDS_INBOX）

当 `feature('UDS_INBOX')` 为 true 时，动态加载 `src/utils/udsMessaging.js`：
```typescript
if (feature('UDS_INBOX')) {
  (initMessage as Record<string, unknown>).messaging_socket_path =
    require('../udsMessaging.js').getUdsMessagingSocketPath()
}
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

1. **TODO 遗留**：`sdkCompatToolName` 函数标记为 `TODO(next-minor)`，需要在下一个 minor 版本中移除兼容性处理
   - 位置：第 19-25 行
   - 风险：延迟移除可能导致技术债务累积

2. **类型断言**：QueryEngine 和 useReplBridge 中都使用了 `as PermissionMode` 类型断言
   - 位置：QueryEngine.ts:545, useReplBridge.tsx:309
   - 风险：类型安全依赖外部状态的一致性

3. **动态加载 UDS**：UDS 模块通过 `require` 动态加载，缺少类型检查
   - 位置：第 89-92 行
   - 风险：运行时错误难以在编译期发现

4. **设置 API 过时**：使用 `getSettings_DEPRECATED` 函数
   - 风险：未来设置系统重构时需要更新

### 6.2 边界情况

1. **空数组处理**：所有数组字段（tools, commands, agents 等）都正确处理空数组情况

2. **fastMode undefined**：`getFastModeState` 函数内部处理 `undefined` 情况

3. **权限模式转换**：`PermissionMode` 在内部状态和应用状态之间需要转换

4. **桥接模式脱敏**：useReplBridge 调用时故意隐藏敏感信息（tools/mcpClients/plugins）

### 6.3 改进建议

1. **移除兼容性代码**：
   - 在下一个 minor 版本中移除 `sdkCompatToolName` 函数
   - 直接发送 `AGENT_TOOL_NAME` 而不转换

2. **类型安全改进**：
   - 移除 `as PermissionMode` 类型断言
   - 在状态层统一 PermissionMode 类型定义

3. **UDS 模块类型化**：
   - 为 `udsMessaging.js` 添加 TypeScript 类型定义
   - 或使用类型化的动态导入

4. **设置 API 迁移**：
   - 从 `getSettings_DEPRECATED` 迁移到新的设置 API

5. **测试覆盖**：
   - 添加单元测试验证 SDKMessage 结构符合 schema
   - 测试 `sdkCompatToolName` 的兼容性逻辑
   - 测试 UDS_INBOX 功能开关的开启/关闭行为

6. **文档完善**：
   - 在代码中添加更多 JSDoc 说明字段含义
   - 特别是 `messaging_socket_path` 的用途和生命周期

### 6.4 相关 Issue/PR 参考

- PR #19647：Agent 工具名称从 Task 重命名为 Agent
- UDS_INBOX 功能：内部消息传递套接字（ant-only）
