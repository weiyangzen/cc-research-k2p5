# inboundAttachments.ts 研究文档

## 场景与职责

`inboundAttachments.ts` 处理从桥接（Web / claude.ai）入站的**文件附件（file_uuid attachments）**。当用户通过 Web Composer 上传文件时，服务器会在发送给 CLI 的消息中附带 `file_uuid` 和 `file_name`。该模块负责：提取附件元数据、通过 OAuth 认证下载文件、写入本地磁盘 `~/.claude/uploads/{sessionId}/`、并将路径转换为 `@"path"` 引用 prepend 到用户消息内容中，让 Claude 的 `Read` 工具自动读取。整个过程是 **best-effort**：任何失败（无 token、网络错误、非 2xx、磁盘写入失败）都被记录为 debug 日志并跳过，消息本身仍然传递。

## 功能点目的

1. **`extractInboundAttachments`**：从松散类型的入站消息对象中提取 `file_attachments` 数组，使用 Zod schema 运行时校验。
2. **`resolveInboundAttachments`**：并发下载所有附件，返回 `@"path"` 前缀字符串。
3. **`prependPathRefs`**：将 `@"path"` 前缀正确插入到消息内容中（支持字符串和 `ContentBlockParam[]`）。
4. **`resolveAndPrepend`**：组合以上三步的便捷函数，无附件时提供 fast path。

## 具体技术实现

### 附件 Schema 与提取（L31-48）

```typescript
const attachmentSchema = lazySchema(() =>
  z.object({ file_uuid: z.string(), file_name: z.string() })
)
```

- `lazySchema` 延迟编译 Zod schema。
- 对 `msg` 防御性检查：非对象、null、缺少 `file_attachments` 时快速返回空数组。
- `safeParse` 确保 schema 不匹配时降级为空数组，不抛出异常。

### 文件名安全化（L55-58）

```typescript
function sanitizeFileName(name: string): string {
  const base = basename(name).replace(/[^a-zA-Z0-9._-]/g, '_')
  return base || 'attachment'
}
```

- `basename` 剥离路径组件，防止目录遍历攻击。
- 非安全字符替换为下划线，空结果回退到 `'attachment'`。

### 下载与存储（L68-117）

- **认证**：`getBridgeAccessToken()` 获取 OAuth token，无 token 时跳过。
- **URL**：`${getBridgeBaseUrl()}/api/oauth/files/${encodeURIComponent(att.file_uuid)}/content`
  - `getBridgeBaseUrl()` 可能因非白名单的 `CLAUDE_CODE_CUSTOM_OAUTH_URL` 抛出异常。整个逻辑包裹在 `try/catch` 中，降级为"无 @path"而非崩溃调用方读取循环。
- **axios 配置**：
  - `responseType: 'arraybuffer'`：确保二进制文件正确下载。
  - `validateStatus: () => true`：所有状态码返回为正常响应，代码手动检查 `status === 200`。
  - `timeout: 30_000`：30 秒下载超时。
- **存储路径**：`~/.claude/uploads/{sessionId}/{uuid_prefix}-{safeName}`
  - `uuid_prefix = att.file_uuid.slice(0, 8)`（经过清理），确保同名文件不冲突。
  - `mkdir(..., { recursive: true })` 创建目录后 `writeFile` 写入。

### 前缀拼接（L142-161）

- **字符串内容**：直接将前缀 prepend 到字符串开头。
- **数组内容（ContentBlockParam[]）**：
  - 找到**最后一个** `text` 块（`findLastIndex`），将前缀加到该块文本中。这是为了兼容 `processUserInputBase` 的读取逻辑——该函数从最后一个块读取 `inputString`。若前缀放在 `block[0]` 而最后块是图片，前缀会被静默忽略。
  - 无 `text` 块时，在末尾追加新 `text` 块。
- **引号形式**：`@"path"` 使用双引号包裹，因为 `extractAtMentionedFiles` 会在第一个空格处截断未引用的 `@refs`，而用户主目录路径可能包含空格（如 `/Users/John Smith/`）。

### 便捷组合函数（L167-175）

`resolveAndPrepend` 无附件时直接返回原 `content` 引用（fast path，无网络调用）。

## 关键代码路径与文件引用

- **本文件**：`src/bridge/inboundAttachments.ts`（175 行）
- **调用方**：`src/cli/print.ts`（`resolveAndPrepend`）、`src/hooks/useReplBridge.tsx`（动态导入 `resolveAndPrepend`）
- **依赖工具**：`@anthropic-ai/sdk/resources/messages.mjs`（`ContentBlockParam`）、`axios`、`crypto`（`randomUUID`）、`fs/promises`（`mkdir`、`writeFile`）、`path`（`basename`、`join`）、`zod/v4`、`src/bootstrap/state.js`（`getSessionId`）、`src/utils/debug.js`（`logForDebugging`）、`src/utils/envUtils.js`（`getClaudeConfigHomeDir`）、`src/utils/lazySchema.js`（`lazySchema`）、`src/bridge/bridgeConfig.js`（`getBridgeAccessToken`、`getBridgeBaseUrl`）

## 依赖与外部交互

- **OAuth 文件下载 API**：`GET /api/oauth/files/{file_uuid}/content`，Bearer token 认证。
- **本地文件系统**：写入 `~/.claude/uploads/{sessionId}/`。
- **桥接配置**：通过 `bridgeConfig.js` 获取 token 和 base URL，支持 ant-only dev override。

## 风险、边界与改进建议

1. **附件目录清理问题**：下载的文件写入 `~/.claude/uploads/{sessionId}/`，但代码中没有清理逻辑。随着会话增加，该目录会无限增长，附件文件可能较大，增长更快。
2. **`getBridgeBaseUrl()` 异常降级**：`getBridgeBaseUrl()` 可能因非白名单 URL 抛出异常。若异常发生在 `getBridgeAccessToken()` 之后（token 已获取但 base URL 异常），用户可能困惑为什么有 token 却无法下载。当前 debug 日志可能不足以诊断。
3. **并发下载可靠性**：`resolveInboundAttachments` 使用 `Promise.all` 并发下载。若某个附件极慢（接近 30s 超时），会阻塞其他附件完成。在弱网环境下用户体验会下降。
4. **`sanitizeFileName` 过度清理**：所有非 ASCII 字符都被替换为下划线，非英语文件名（如中文、日文）完全失去可读性。不影响功能，但调试时难以识别。
5. **`prependPathRefs` 的假设耦合**：`findLastIndex` 选择最后一个 `text` 块是基于 `processUserInputBase` 的实现细节。若该函数实现变化，行为可能出错。这种跨模块隐式契约缺乏文档化和类型约束。
6. **改进建议**：增加定期清理机制（如会话归档时删除对应目录）；为 `resolveOne` 增加更细粒度的 debug 日志，区分不同失败原因；使用 `Promise.allSettled` 替代 `Promise.all`（语义更清晰）；在 `sanitizeFileName` 中保留 Unicode 字母和数字（`\p{L}\p{N}`），提高非英语文件名可读性。
