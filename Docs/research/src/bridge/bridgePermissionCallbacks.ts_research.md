# bridgePermissionCallbacks.ts 研究文档

## 场景与职责

`bridgePermissionCallbacks.ts` 是 Remote Control 桥接层中**权限交互回调的类型契约文件**。它定义了桥接侧（Bridge）与 UI 侧（React 组件/Hook）之间关于工具使用权限请求与响应的通信接口。该模块不包含任何运行时业务逻辑，仅提供 TypeScript 类型定义和一个轻量的类型谓词函数，用于在桥接消息流中安全地识别权限响应 payload。其核心价值在于**解耦**：桥接传输层不需要了解权限 UI 的具体实现，只需要遵循这个接口契约；反之，权限 UI 也不需要了解桥接的底层协议细节。

## 功能点目的

1. **`BridgePermissionResponse` 类型**：定义权限响应的数据结构，包含行为决策（`allow`/`deny`）、可选的输入覆盖、权限更新列表以及可选的人类可读消息。
2. **`BridgePermissionCallbacks` 接口**：定义权限交互的三元组——发送请求（`sendRequest`）、发送响应（`sendResponse`）、取消请求（`cancelRequest`），以及订阅响应的回调注册机制（`onResponse`）。
3. **`isBridgePermissionResponse` 类型谓词**：在运行时验证一个未知对象是否符合 `BridgePermissionResponse` 的最小结构（必须包含 `behavior` 字段且值为 `'allow'` 或 `'deny'`），避免使用不安全的 `as` 类型断言。

## 具体技术实现

### 类型定义（L3-27）

```typescript
type BridgePermissionResponse = {
  behavior: 'allow' | 'deny'
  updatedInput?: Record<string, unknown>
  updatedPermissions?: PermissionUpdate[]
  message?: string
}

type BridgePermissionCallbacks = {
  sendRequest(
    requestId: string,
    toolName: string,
    input: Record<string, unknown>,
    toolUseId: string,
    description: string,
    permissionSuggestions?: PermissionUpdate[],
    blockedPath?: string,
  ): void
  sendResponse(requestId: string, response: BridgePermissionResponse): void
  cancelRequest(requestId: string): void
  onResponse(
    requestId: string,
    handler: (response: BridgePermissionResponse) => void,
  ): () => void // returns unsubscribe
}
```

- `sendRequest` 的参数设计覆盖了权限提示所需的全部上下文：请求 ID（用于关联响应）、工具名称、工具输入、工具使用 ID（`toolUseId`，用于与模型对话中的 tool_use 块关联）、描述文本、权限建议（用于展示"始终允许/拒绝"选项）以及被阻止的路径（用于文件系统相关权限的上下文展示）。
- `onResponse` 返回一个取消订阅函数，符合 React Hook 中常见的订阅-清理模式。

### 类型谓词实现（L32-40）

```typescript
function isBridgePermissionResponse(value: unknown): value is BridgePermissionResponse {
  if (!value || typeof value !== 'object') return false
  return (
    'behavior' in value &&
    (value.behavior === 'allow' || value.behavior === 'deny')
  )
}
```

- 这是一个**最小化验证**：仅检查对象存在性和 `behavior` 判别式。不验证 `updatedInput`、`updatedPermissions` 或 `message` 的类型，因为这些字段是可选的，且下游通常有自己的处理逻辑。
- 使用 `in` 操作符而非直接访问属性，避免在 `value` 为 `null` 时抛出异常（虽然前面已经做了 null 检查）。

## 关键代码路径与文件引用

- **本文件**：`src/bridge/bridgePermissionCallbacks.ts`（43 行）
- **导入方（类型依赖）**：
  - `src/state/AppStateStore.ts`：`import type { BridgePermissionCallbacks }`
  - `src/hooks/toolPermission/handlers/interactiveHandler.ts`：`import type { BridgePermissionCallbacks }`
  - `src/hooks/useReplBridge.tsx`：`import { type BridgePermissionCallbacks, type BridgePermissionResponse, isBridgePermissionResponse }`
- **上游类型依赖**：
  - `src/utils/permissions/PermissionUpdateSchema.js`（`PermissionUpdate`）
- **相关权限处理文件**：
  - `src/hooks/toolPermission/handlers/interactiveHandler.ts`：实现交互式权限处理器，消费 `BridgePermissionCallbacks`
  - `src/hooks/useReplBridge.tsx`：REPL 桥接 Hook，将桥接控制消息转换为 `BridgePermissionCallbacks` 调用
  - `src/state/AppStateStore.ts`：应用状态存储，持有 `BridgePermissionCallbacks` 实例

## 依赖与外部交互

- **无运行时外部依赖**：该模块不调用任何外部 API、不读写文件、不操作 DOM/终端。
- **类型契约边界**：作为桥接层与权限 UI 层之间的**稳定接口**。任何一方修改此文件都需要同步更新另一方。
- **PermissionUpdate 类型**：从 `PermissionUpdateSchema.js` 导入，该文件本身也是轻量级的（无复杂依赖），确保本模块可以被安全地引入到类型定义链中而不引发循环依赖。

## 风险、边界与改进建议

1. **类型契约的扩散风险**：`BridgePermissionCallbacks` 被 `AppStateStore.ts` 直接持有，这意味着全局应用状态与桥接权限机制存在耦合。如果未来需要支持多种权限后端（非桥接场景），可能需要将接口进一步抽象。
2. **`isBridgePermissionResponse` 的验证过于宽松**：该谓词不检查 `updatedPermissions` 数组中的元素是否真的是 `PermissionUpdate` 类型。恶意或损坏的 payload 可能通过 `behavior` 检查但携带非法的 `updatedPermissions`，下游若直接消费可能引发运行时错误。虽然这属于防御性编程的范畴，但当前谓词的"安全保证"是有限的。
3. **`blockedPath` 参数的设计意图**：`sendRequest` 签名中包含 `blockedPath?: string`，这是一个相对特殊的参数，专门用于文件系统权限场景。如果未来出现网络权限、数据库权限等新类别，签名可能需要持续膨胀，或需要更通用的 `context`/`metadata` 字段替代。
4. **取消请求的语义模糊性**：`cancelRequest(requestId)` 的注释说明其用途是"Cancel a pending control_request so the web app can dismiss its prompt"，但接口本身不保证请求一定被取消（例如响应已经在传输途中）。调用方需要处理竞态条件。
5. **改进建议**：
   - 考虑将 `BridgePermissionCallbacks` 拆分为两个接口：`BridgePermissionRequester`（发送端）和 `BridgePermissionResponder`（接收端），使调用方只需要依赖自己需要的部分。
   - 考虑增强 `isBridgePermissionResponse` 的验证深度，至少对 `updatedPermissions` 进行数组类型检查（如果 `PermissionUpdate` 有对应的运行时 schema）。
   - 将 `blockedPath` 泛化为 `context?: Record<string, unknown>`，提高接口的可扩展性。
