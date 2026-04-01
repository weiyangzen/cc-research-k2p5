# inboundMessages.ts 研究文档

## 场景与职责

`inboundMessages.ts` 负责从桥接入站消息中提取用户消息的内容和 UUID，并进行必要的**内容规范化**。它是桥接消息流入 CLI 消息处理管道的第一个处理站。主要解决两个问题：
1. **客户端兼容性**：iOS/Web 客户端发送图片时可能使用 camelCase 的 `mediaType` 而非 SDK 要求的 snake_case `media_type`，不规范化会导致后续所有 API 调用失败（`"media_type: Field required"`）。
2. **消息字段提取**：将复杂的 `SDKMessage` 安全提取为 `{ content, uuid }` 结构，过滤非用户消息和空内容。

模块为纯函数，无外部依赖（除类型定义和图像工具函数外），便于测试和复用。

## 功能点目的

1. **`extractInboundMessageFields`**：从 `SDKMessage` 中提取用户消息的内容和 UUID。过滤非 `user` 类型、缺失内容、空数组内容的消息。
2. **`normalizeImageBlocks`**：规范化图片内容块，修复缺失或 camelCase 的 `media_type` 字段。
3. **`isMalformedBase64Image`**：内部类型谓词，识别需要规范化的 base64 图片块。

## 具体技术实现

### 消息字段提取（L21-40）

```typescript
export function extractInboundMessageFields(msg: SDKMessage):
  | { content: string | Array<ContentBlockParam>; uuid: UUID | undefined }
  | undefined {
  if (msg.type !== 'user') return undefined
  const content = msg.message?.content
  if (!content) return undefined
  if (Array.isArray(content) && content.length === 0) return undefined

  const uuid =
    'uuid' in msg && typeof msg.uuid === 'string'
      ? (msg.uuid as UUID)
      : undefined

  return {
    content: Array.isArray(content) ? normalizeImageBlocks(content) : content,
    uuid,
  }
}
```

- 仅处理 `type === 'user'` 的消息。`message?.content` 为 falsy 或空数组时返回 `undefined`。
- UUID 提取使用 `'uuid' in msg` 避免在宽类型时触发 TS 编译错误。
- 数组内容自动经过 `normalizeImageBlocks`；字符串内容直接透传。

### 图片块规范化（L52-73）

```typescript
export function normalizeImageBlocks(
  blocks: Array<ContentBlockParam>,
): Array<ContentBlockParam> {
  if (!blocks.some(isMalformedBase64Image)) return blocks

  return blocks.map(block => {
    if (!isMalformedBase64Image(block)) return block
    const src = block.source as unknown as Record<string, unknown>
    const mediaType =
      typeof src.mediaType === 'string' && src.mediaType
        ? src.mediaType
        : detectImageFormatFromBase64(block.source.data)
    return {
      ...block,
      source: {
        type: 'base64' as const,
        media_type: mediaType as Base64ImageSource['media_type'],
        data: block.source.data,
      },
    }
  })
}
```

- **Fast path**：`.some(isMalformedBase64Image)` 扫描数组。无需规范化时直接返回原数组引用（零分配）。
- **CamelCase 修复**：若 `source.mediaType` 存在且为字符串，映射为 `source.media_type`。
- **自动检测**：若 `media_type` 缺失，调用 `detectImageFormatFromBase64(block.source.data)` 从 base64 数据推断 MIME 类型（png/jpeg/webp/gif）。

### 畸形图片识别（L75-80）

```typescript
function isMalformedBase64Image(
  block: ContentBlockParam,
): block is ImageBlockParam & { source: Base64ImageSource } {
  if (block.type !== 'image' || block.source?.type !== 'base64') return false
  return !(block.source as unknown as Record<string, unknown>).media_type
}
```

确认块类型为 `image` 且 source 类型为 `base64` 后，检查 `media_type` 是否存在。`mediaType` 存在时 `media_type` 仍缺失，因此也会被视为 malformed。

## 关键代码路径与文件引用

- **本文件**：`src/bridge/inboundMessages.ts`（80 行）
- **调用方**：`src/cli/print.ts`（`extractInboundMessageFields`）、`src/hooks/useReplBridge.tsx`（`extractInboundMessageFields`）
- **依赖类型/工具**：`@anthropic-ai/sdk/resources/messages.mjs`（`Base64ImageSource`、`ContentBlockParam`、`ImageBlockParam`）、`crypto`（`UUID`）、`src/entrypoints/agentSdkTypes.js`（`SDKMessage`）、`src/utils/imageResizer.js`（`detectImageFormatFromBase64`）

## 依赖与外部交互

- **纯计算模块**：无网络/文件系统依赖。
- **客户端兼容性契约**：`normalizeImageBlocks` 为兼容 iOS（mobile-apps#5825）和 Web 客户端的非标准 payload 而存在。若未来客户端修复字段命名，fast path 直接返回原数组，规范化逻辑成为 no-op。
- **与 `detectImageFormatFromBase64` 的耦合**：若该函数的格式支持列表落后于 Anthropic API 的支持列表，可能导致推断出的类型不被 API 接受。

## 风险、边界与改进建议

1. **`extractInboundMessageFields` 过滤严格性**：过滤掉所有非 `user` 类型消息。若服务器错误地将 `assistant` 消息标记为需要本地处理，该函数会返回 `undefined`，调用方可能完全忽略该消息而不记录警告。
2. **`normalizeImageBlocks` 的 fast path 假设**：`blocks.some(...)` 扫描是 O(n) 的。对于包含大量图片块的消息（如一次性上传几十张），有一定开销。但通常图片块数量很少（1-5 个），实际影响可忽略。
3. **`detectImageFormatFromBase64` 的降级行为**：若 base64 数据无法被识别为已知格式，可能返回 `undefined` 或默认值。当前代码将 `mediaType` 直接断言为 `Base64ImageSource['media_type']`，若返回非法值，运行时类型断言会掩盖错误，导致下游 API 调用失败。
4. **UUID 的类型断言**：`(msg.uuid as UUID)` 是不安全的类型断言。虽然检查了 `typeof msg.uuid === 'string'`，但 `UUID` 若未来变为更严格的 branded type，该断言可能需要调整。
5. **空数组内容的处理**：`Array.isArray(content) && content.length === 0` 返回 `undefined`。显式发送了空内容数组的用户消息会被完全丢弃。虽然语义上合理，但若这是某种特殊信号（如心跳），可能被错误过滤。
6. **改进建议**：为被过滤的消息增加可选的 `onSkipped?` 回调或返回更明确的标记（如 `{ skipped: true, reason: 'non-user' }`），便于调试和协议扩展；为 `detectImageFormatFromBase64` 的返回值增加运行时校验（如正则匹配 MIME 类型）；若性能测试表明扫描成为瓶颈，可考虑基于消息哈希的规范化结果缓存。
