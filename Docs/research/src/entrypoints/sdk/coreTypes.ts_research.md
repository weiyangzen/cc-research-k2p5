# coreTypes.ts 深度研究文档

## 场景与职责

`coreTypes.ts` 是 Claude Code SDK 的类型导出入口文件，作为 SDK 消费者（使用 SDK 的开发者）的主要类型来源。该文件本身不定义新的 schema，而是负责：

1. **重新导出沙箱类型** - 从 `sandboxTypes.ts` 导入沙箱配置类型
2. **重新导出生成的类型** - 从 `coreTypes.generated.js` 导入由 `coreSchemas.ts` 生成的 TypeScript 类型
3. **重新导出工具类型** - 从 `sdkUtilityTypes.js` 导入无法表示为 Zod schema 的类型
4. **提供运行时常量** - 定义 `HOOK_EVENTS` 和 `EXIT_REASONS` 常量数组供运行时检查使用

### 文件定位

```
SDK 类型体系架构：

src/entrypoints/sdk/
├── coreSchemas.ts      # Zod schema 定义（单一可信源）
├── coreTypes.ts        # 类型导出入口（本文件）
└── coreTypes.generated.ts # 生成的 TypeScript 类型（由脚本生成）

src/entrypoints/
├── agentSdkTypes.ts    # 聚合导出 SDK 公共 API
└── sandboxTypes.ts     # 沙箱配置 schema
```

## 功能点目的

### 1. 沙箱类型重新导出

```typescript
export type {
  SandboxFilesystemConfig,
  SandboxIgnoreViolations,
  SandboxNetworkConfig,
  SandboxSettings,
} from '../sandboxTypes.js'
```

这些类型定义了沙箱环境的配置：
- `SandboxSettings` - 沙箱整体设置（启用状态、网络/文件系统配置等）
- `SandboxNetworkConfig` - 网络访问控制（允许域名、代理设置等）
- `SandboxFilesystemConfig` - 文件系统访问控制（读写路径限制）

### 2. 生成类型重新导出

```typescript
export * from './coreTypes.generated.js'
```

这是主要的类型来源，包含从 `coreSchemas.ts` 生成的所有 TypeScript 类型：
- 消息类型（`SDKMessage`, `SDKUserMessage`, `SDKAssistantMessage` 等）
- 配置类型（`McpServerConfig`, `PermissionMode`, `ThinkingConfig` 等）
- Hook 类型（`HookInput`, `HookEvent`, `HookJSONOutput` 等）
- 权限类型（`PermissionResult`, `PermissionUpdate` 等）
- 模型使用类型（`ModelUsage`, `ModelInfo` 等）

### 3. 工具类型重新导出

```typescript
export type { NonNullableUsage } from './sdkUtilityTypes.js'
```

`NonNullableUsage` 是一个映射类型，无法直接用 Zod 表达，因此单独定义。

### 4. 运行时常量数组

#### HOOK_EVENTS
```typescript
export const HOOK_EVENTS = [
  'PreToolUse',
  'PostToolUse',
  'PostToolUseFailure',
  'Notification',
  'UserPromptSubmit',
  'SessionStart',
  'SessionEnd',
  'Stop',
  'StopFailure',
  'SubagentStart',
  'SubagentStop',
  'PreCompact',
  'PostCompact',
  'PermissionRequest',
  'PermissionDenied',
  'Setup',
  'TeammateIdle',
  'TaskCreated',
  'TaskCompleted',
  'Elicitation',
  'ElicitationResult',
  'ConfigChange',
  'WorktreeCreate',
  'WorktreeRemove',
  'InstructionsLoaded',
  'CwdChanged',
  'FileChanged',
] as const
```

**用途**：
- 运行时验证 Hook 事件名称的有效性
- 为 TypeScript 提供字面量类型推断
- 供 `hookEvents.ts` 等模块使用

#### EXIT_REASONS
```typescript
export const EXIT_REASONS = [
  'clear',
  'resume',
  'logout',
  'prompt_input_exit',
  'other',
  'bypass_permissions_disabled',
] as const
```

**用途**：
- 定义会话结束的所有可能原因
- 用于 `SessionEndHookInput` 和会话状态管理

## 具体技术实现

### 类型生成工作流

```
编辑 coreSchemas.ts 中的 Zod schema
              ↓
    运行 bun scripts/generate-sdk-types.ts
              ↓
    生成/更新 coreTypes.generated.ts
              ↓
    coreTypes.ts 重新导出生成的类型
              ↓
    agentSdkTypes.ts 聚合导出公共 API
```

### 常量数组的设计

使用 `as const` 断言使 TypeScript 将数组元素推断为字面量类型：

```typescript
// 类型为 readonly ['PreToolUse', 'PostToolUse', ...]
export const HOOK_EVENTS = [...] as const

// 可以派生出联合类型
type HookEvent = typeof HOOK_EVENTS[number]
// 结果为: 'PreToolUse' | 'PostToolUse' | ...
```

### 与 coreSchemas.ts 的常量同步

注意：`coreSchemas.ts` 中也定义了相同的常量数组：

```typescript
// coreSchemas.ts
export const HOOK_EVENTS = [...] as const
export const EXIT_REASONS = [...] as const
export const CONFIG_CHANGE_SOURCES = [...] as const
export const INSTRUCTIONS_LOAD_REASONS = [...] as const
export const INSTRUCTIONS_MEMORY_TYPES = [...] as const
```

**设计决策**：
- `coreTypes.ts` 只导出最常用的 `HOOK_EVENTS` 和 `EXIT_REASONS`
- 其他常量（如 `CONFIG_CHANGE_SOURCES`）仅在 `coreSchemas.ts` 中定义
- 这是有意的设计，保持 `coreTypes.ts` 的简洁性

## 关键代码路径与文件引用

### 导入依赖
```typescript
// 沙箱类型
from '../sandboxTypes.js'

// 生成的类型
from './coreTypes.generated.js'

// 工具类型
from './sdkUtilityTypes.js'
```

### 被引用路径

| 文件 | 用途 |
|------|------|
| `src/entrypoints/agentSdkTypes.ts` | 聚合导出 SDK 公共 API |
| `src/utils/hooks/hookEvents.ts` | 导入 `HOOK_EVENTS` 进行事件过滤 |
| `src/bridge/bridgeMessaging.ts` | 使用 SDK 消息类型 |
| `src/assistant/sessionHistory.ts` | 使用会话相关类型 |

### 引用示例

**hookEvents.ts**：
```typescript
import { HOOK_EVENTS } from 'src/entrypoints/sdk/coreTypes.js'

function shouldEmit(hookEvent: string): boolean {
  return (HOOK_EVENTS as readonly string[]).includes(hookEvent)
}
```

**agentSdkTypes.ts**：
```typescript
// 重新导出核心类型
export * from './sdk/coreTypes.js'

// 同时导入具体类型用于函数签名
import type { SDKMessage, SDKResultMessage, SDKSessionInfo, SDKUserMessage } from './sdk/coreTypes.js'
```

## 依赖与外部交互

### 内部依赖
- `src/entrypoints/sandboxTypes.ts` - 沙箱配置 schema
- `src/entrypoints/sdk/coreTypes.generated.ts` - 生成的类型（构建时）
- `src/entrypoints/sdk/sdkUtilityTypes.ts` - 工具类型

### 外部依赖
无直接外部依赖（纯类型文件）

### 消费者
- **SDK 用户** - 通过 `@anthropic-ai/claude-agent-sdk` 包使用这些类型
- **内部模块** - CLI 内部使用类型进行开发时类型检查
- **IDE/编辑器** - 提供 IntelliSense 支持

## 风险、边界与改进建议

### 潜在风险

1. **生成文件缺失**
   - 如果 `coreTypes.generated.ts` 未生成或删除，编译将失败
   - 建议：在构建流程中确保生成步骤先执行

2. **常量不同步**
   - `coreTypes.ts` 和 `coreSchemas.ts` 中的 `HOOK_EVENTS` 需要手动保持同步
   - 风险：修改一处而忘记修改另一处
   - 建议：添加 CI 检查确保两个文件中的常量一致

3. **循环依赖**
   - 虽然当前设计避免了循环依赖，但未来扩展时需注意
   - `sandboxTypes.ts` 也使用 `lazySchema`，依赖关系需清晰

### 边界情况

1. **类型生成失败**
   - 如果 `coreSchemas.ts` 包含 Zod 无法正确转换为 TypeScript 类型的构造
   - 生成脚本可能失败或产生不正确的类型

2. **运行时 vs 编译时**
   - `HOOK_EVENTS` 和 `EXIT_REASONS` 在运行时可用
   - 但其他类型（如 `SDKMessage`）仅在编译时存在
   - 需要明确区分哪些导出是值，哪些是类型

### 改进建议

1. **单一常量源**
   - 考虑将 `HOOK_EVENTS` 等常量只定义在一个文件中
   - 或者使用代码生成确保同步

2. **生成文件检查**
   - 在 CI 中添加步骤，验证 `coreTypes.generated.ts` 与 `coreSchemas.ts` 同步
   - 可以比较文件哈希或运行生成并检查 git diff

3. **文档生成**
   - 从生成的类型自动生成 API 文档
   - 利用 TypeScript 的 JSDoc 支持

4. **类型测试**
   - 添加类型级别的测试（使用 `tsd` 或类似工具）
   - 验证类型的预期行为（如 assignability、inference）

5. **命名空间组织**
   - 考虑使用命名空间组织类型，避免全局命名冲突
   - 例如：`ClaudeCode.SDK.Message` 等

6. **版本兼容性**
   - 为类型添加版本标记
   - 便于 SDK 消费者处理不同 CLI 版本的兼容性
