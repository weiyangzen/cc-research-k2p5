# WebFetchTool 深度研究文档

> 研究范围：`src/tools/WebFetchTool` 及其直接上下文依赖（调用方、被调用方、配置、测试、脚本）。
> 执行时间：2026-04-01
> 研究者：kimi (k2p5)

---

## 1. 场景与职责

### 1.1 产品定位
`WebFetchTool`（对外名称 `WebFetch`）是 Claude Code 内置的**只读网页抓取工具**，用于让模型在对话过程中获取指定 URL 的内容，并基于用户提供的 prompt 对内容进行摘要/分析/提取。它是 `WebSearchTool` 的互补能力：后者负责搜索发现 URL，前者负责实际拉取并处理页面内容。

### 1.2 使用场景
- 用户要求 Claude 阅读某篇文档、博客、API 参考页面并总结要点。
- Agent（异步子代理）在自主执行计划时需要获取外部网页信息。
- 与 `WebSearchTool` 配合：先搜索得到 URL，再逐个抓取分析。

### 1.3 核心职责边界
- **只读**：明确标记为 `isReadOnly() → true`，不修改任何远程资源。
- **不处理认证页面**：prompt 中明确警告 "WebFetch WILL FAIL for authenticated or private URLs"。
- **内容摘要器**：对于非预批准域名或超长内容，默认通过轻量级模型（Haiku）对原始内容进行提炼，而非直接返回全文。

---

## 2. 功能点目的

| 功能点 | 目的 |
|--------|------|
| URL 抓取与 HTML→Markdown 转换 | 将任意网页转为模型易读的 Markdown 格式 |
| 15 分钟 LRU 缓存 | 避免重复请求同一 URL，降低延迟与 egress 成本 |
| 域名黑名单预检 | 通过 Anthropic 域名信息服务拦截恶意/不安全域名 |
| 预批准域名列表 | 对知名技术文档站点（MDN、Python docs、React 等）免权限提示，提升体验 |
| 重定向安全控制 | 防止开放重定向被利用跳转到恶意域名 |
| 二进制内容落盘 | PDF、图片等二进制文件保存到本地 tool-results 目录，供后续 Read/Bash 工具使用 |
| Prompt→Haiku 二次处理 | 对抓取结果应用用户 prompt，由轻量模型生成精简回答，控制 token 消耗 |
| 权限规则集成 | 支持用户按 `domain:<hostname>` 粒度配置 allow/deny/ask 规则 |
| Sandbox 网络隔离联动 | 将 WebFetch 的 allow/deny 规则同步转换为 sandbox-runtime 的网络域限制 |

---

## 3. 具体技术实现

### 3.1 目录结构与文件职责

```
src/tools/WebFetchTool/
├── WebFetchTool.ts   # 工具定义（buildTool）、输入输出 Schema、权限检查、call 入口
├── UI.tsx            # React 组件：工具使用/进度/结果的消息渲染
├── prompt.ts         # 工具名称常量、描述文本、Haiku 二次 prompt 构建
├── preapproved.ts    # 130+ 预批准域名集合与匹配逻辑
└── utils.ts          # 核心实现：HTTP 请求、缓存、HTML 转 Markdown、Haiku 调用
```

### 3.2 输入输出 Schema

**输入**（`src/tools/WebFetchTool/WebFetchTool.ts:24-29`）：
```ts
z.strictObject({
  url: z.string().url(),   // 必须是合法 URL
  prompt: z.string(),      // 对抓取内容的处理指令
})
```

**输出**（`src/tools/WebFetchTool/WebFetchTool.ts:32-45`）：
```ts
z.object({
  bytes: z.number(),       // 原始内容字节数
  code: z.number(),        // HTTP 状态码
  codeText: z.string(),    // HTTP 状态文本
  result: z.string(),      // 经 prompt 处理后的最终文本
  durationMs: z.number(),  // 耗时
  url: z.string(),         // 原始请求 URL
})
```

### 3.3 关键执行流程（call 方法）

入口：`WebFetchTool.ts:208-299`

```
call({url, prompt}, context)
  │
  ├─→ getURLMarkdownContent(url, abortController)
  │     ├─ validateURL(url)          // 长度≤2000、无认证信息、公网域名
  │     ├─ URL_CACHE.get(url)        // 命中缓存则直接返回
  │     ├─ http→https 协议升级
  │     ├─ checkDomainBlocklist(hostname)  // 调用 api.anthropic.com 预检
  │     ├─ getWithPermittedRedirects()     // axios GET，arraybuffer，60s 超时
  │     ├─ 二进制内容 → persistBinaryContent() 落盘
  │     ├─ text/html → turndown() → Markdown
  │     └─ URL_CACHE.set(url, entry) // 15min TTL，50MB 上限
  │
  ├─ 若返回为跨主机重定向（type==='redirect'）
  │   └─ 向用户返回特殊格式消息，要求用 redirectUrl 重新调用
  │
  └─ 正常内容
      ├─ 预批准域名 + text/markdown + 长度<100K → 直接返回 content
      └─ 否则 → applyPromptToMarkdown(prompt, content, signal, ...)
            └─ queryHaiku() 生成精简回答
```

### 3.4 缓存机制

**URL 内容缓存**（`utils.ts:66-69`）：
- 库：`lru-cache`
- TTL：`15 * 60 * 1000`（15 分钟）
- 大小上限：`50 * 1024 * 1024`（50MB），按 `contentBytes` 计 size
- 清理入口：`src/commands/clear/caches.ts:129-131` 通过动态 import 调用 `clearWebFetchCache()`

**域名预检缓存**（`utils.ts:75-78`）：
- 目的：同一域名不同路径避免重复调用 `api.anthropic.com`
- TTL：5 分钟
- 容量：128 条
- 仅缓存 `allowed` 结果；blocked/failed 下次重试

### 3.5 重定向安全策略

实现位置：`utils.ts:212-243` (`isPermittedRedirect`)

允许的重定向：
1. 协议与端口不变
2. 目标 URL 不能包含用户名/密码
3. 主机名仅允许 `www.` 前缀的增删（`example.com` ↔ `www.example.com`）
4. 同主机下路径/查询参数变化始终允许

若重定向违反上述规则，`getWithPermittedRedirects` 返回 `RedirectInfo` 对象，由 `call` 方法向用户显式报告，**不自动跟随**。

### 3.6 预批准域名机制

实现位置：`preapproved.ts`

- 总数：130+ 个域名/路径前缀，覆盖主流编程语言、框架、云服务商、数据库、ML 平台等。
- 匹配逻辑（`isPreapprovedHost`）：
  - 纯主机名 → `O(1)` Set 查找
  - 带路径前缀（如 `github.com/anthropics`、`vercel.com/docs`）→ Map 查前缀列表，要求 `pathname === p || pathname.startsWith(p + '/')`
- 安全隔离声明：文件顶部明确注释这些域名**仅用于 WebFetch（GET 只读）**，sandbox 网络限制**不继承**此列表，防止通过 POST/上传造成数据外泄。

### 3.7 HTML→Markdown 转换

- 使用 `turndown` 库（`utils.ts:90-97`）
- 采用 **lazy singleton**：首次 HTML fetch 时才 `import('turndown')`，避免 ~1.4MB 堆内存的冷启动开销
- 非 HTML 内容（如纯 text/markdown、text/plain）直接透传

### 3.8 二进制内容处理

- 判定：`isBinaryContentType(contentType)`（`src/utils/mcpOutputStorage.ts:125-136`）
- 逻辑：非 `text/*`、非 `application/json`、非 `+json/+xml`、非 `application/javascript`、非 `x-www-form-urlencoded` 即视为二进制
- 持久化：`persistBinaryContent(rawBuffer, contentType, persistId)` 写入 `~/.claude/tool-results/webfetch-${ts}-${rand}.${ext}`
- 结果附加：最终 `result` 末尾追加 `[Binary content (type, size) also saved to ${path}]`

### 3.9 Haiku 二次处理（applyPromptToMarkdown）

实现位置：`utils.ts:484-530`

- 内容先截断至 `MAX_MARKDOWN_LENGTH = 100_000` 字符
- 构建 system+user prompt（`prompt.ts:23-45`）
- 调用 `queryHaiku()`（`src/services/api/claude.ts:3241`）
- 预批准域名与非预批准域名的 prompt 指南不同：
  - 预批准：可引用代码示例、文档摘录
  - 非预批准：严格限制引用长度≤125 字符、必须加引号、禁止复制歌词等版权内容

### 3.10 权限检查流程

实现位置：`WebFetchTool.ts:104-180`

优先级从高到低：
1. **预批准域名** → `behavior: 'allow'`（无需用户确认）
2. **deny 规则**（`domain:<hostname>`）→ `behavior: 'deny'`
3. **ask 规则** → `behavior: 'ask'`
4. **allow 规则** → `behavior: 'allow'`
5. 默认 → `behavior: 'ask'`（弹出 `WebFetchPermissionRequest` UI）

规则内容格式：`domain:${hostname}`，由 `webFetchToolInputToPermissionRuleContent` 提取。

### 3.11 Sandbox 联动

实现位置：`src/utils/sandbox/sandbox-adapter.ts:177-220`

`convertToSandboxRuntimeConfig` 从 settings 中提取：
- `sandbox.network.allowedDomains`
- WebFetch `permissions.allow` 中 `domain:` 前缀的规则

合并为 `allowedDomains` 传给 `@anthropic-ai/sandbox-runtime`。
当 `allowManagedSandboxDomainsOnly` 启用时，仅使用 policySettings 中的域名。

---

## 4. 关键代码路径与文件引用

### 4.1 工具注册与发现

| 文件 | 作用 |
|------|------|
| `src/tools.ts:11` | `import { WebFetchTool }` |
| `src/tools.ts:207` | 加入 `getAllBaseTools()` 列表 |
| `src/constants/tools.ts:13` | 导入 `WEB_FETCH_TOOL_NAME` |
| `src/constants/tools.ts:60` | 加入 `ASYNC_AGENT_ALLOWED_TOOLS` |

### 4.2 权限与 UI

| 文件 | 作用 |
|------|------|
| `src/components/permissions/WebFetchPermissionRequest/WebFetchPermissionRequest.tsx` | 专属权限弹窗组件，提供 "Yes / Yes, don't ask again for {hostname} / No" 选项 |
| `src/utils/permissions/permissions.ts` | 通用权限系统，`getRuleByContentsForTool` 被 WebFetchTool 调用 |

### 4.3 缓存与清理

| 文件 | 作用 |
|------|------|
| `src/commands/clear/caches.ts:129-131` | 动态 import `clearWebFetchCache` 清理缓存 |

### 4.4 上下文压缩（Microcompact / API Context Management）

| 文件 | 作用 |
|------|------|
| `src/services/compact/microCompact.ts:47` | 加入 `COMPACTABLE_TOOLS`，支持客户端微压缩 |
| `src/services/compact/apiMicrocompact.ts:24` | 加入 `TOOLS_CLEARABLE_RESULTS`，支持服务端上下文管理策略 |

### 4.5 Agent 内建使用

| 文件 | 作用 |
|------|------|
| `src/tools/AgentTool/built-in/claudeCodeGuideAgent.ts` | Agent 可能调用 WebFetch |
| `src/tools/AgentTool/built-in/verificationAgent.ts` | Agent 可能调用 WebFetch |

### 4.6 核心依赖链

```
WebFetchTool.ts
  ├─ buildTool ← src/Tool.ts:783
  ├─ getRuleByContentsForTool ← src/utils/permissions/permissions.ts
  ├─ getURLMarkdownContent ← ./utils.ts
  │     ├─ axios (HTTP)
  │     ├─ turndown (HTML→Markdown)
  │     ├─ lru-cache (URL_CACHE, DOMAIN_CHECK_CACHE)
  │     ├─ queryHaiku ← src/services/api/claude.ts:3241
  │     ├─ getWebFetchUserAgent ← src/utils/http.ts:56
  │     ├─ persistBinaryContent ← src/utils/mcpOutputStorage.ts:148
  │     └─ getSettings_DEPRECATED ← src/utils/settings/settings.ts
  └─ UI 渲染 ← ./UI.tsx (React/ink)
```

---

## 5. 依赖与外部交互

### 5.1 第三方库

| 库 | 用途 |
|----|------|
| `axios` | HTTP 请求（fetch + 重定向拦截） |
| `turndown` | HTML 到 Markdown 转换 |
| `lru-cache` | 双级缓存实现 |
| `zod/v4` | 输入输出 Schema 校验 |

### 5.2 内部服务/API

| 服务 | 交互方式 | 用途 |
|------|----------|------|
| `api.anthropic.com/api/web/domain_info?domain=...` | `axios.get` | 域名安全预检 |
| `queryHaiku` | 内部 SDK 调用 | 对抓取内容做 prompt 驱动的二次摘要 |
| Analytics (`logEvent`) | 内部埋点 | `tengu_web_fetch_host`、`tengu_binary_content_persisted`、`tengu_init` 等 |

### 5.3 配置项

| 配置键 | 类型 | 说明 |
|--------|------|------|
| `skipWebFetchPreflight` | `boolean` | 跳过域名黑名单检查，供企业受限网络环境使用 |
| `permissions.allow/deny/ask` | `PermissionRule[]` | 用户/项目/策略级权限规则 |
| `sandbox.network.allowedDomains` | `string[]` | sandbox 额外允许的域名 |
| `sandbox.enabled` | `boolean` | 是否启用 OS 级 sandbox |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

1. **无专用单元测试**
   - 搜索整个 `src` 未发现任何 `*.test.ts` 文件引用 WebFetch 相关逻辑。
   - 风险：重构 `utils.ts` 中的重定向逻辑、缓存策略、Haiku prompt 构建时缺乏回归保护。

2. **域名预检单点故障**
   - `checkDomainBlocklist` 依赖 `api.anthropic.com` 可达性；若企业网络阻断该域名，则所有 WebFetch 调用失败（除非开启 `skipWebFetchPreflight`）。
   - 当前错误提示为 "Unable to verify if domain ... is safe to fetch"，但用户可能不清楚需要改设置。

3. **跨主机重定向体验中断**
   - 当遇到不允许的跨主机重定向时，工具返回特殊格式文本要求用户再次调用。这在非交互式会话（`isNonInteractiveSession=true`）中会导致任务卡住或失败。

4. **缓存 key 使用原始 URL**
   - 缓存以用户输入的原始 URL 为 key，若同一页面存在不同 query/hash 的等价 URL，会造成缓存未命中。

5. **二进制内容落盘无清理策略**
   - PDF 等文件写入 `tool-results` 目录后，没有自动过期清理机制，长期运行可能累积磁盘占用。

6. **Turndown 内存峰值**
   - 注释提到 DOM 树可能是 HTML 大小的 3-5 倍；虽然已释放 axios ArrayBuffer，但大页面仍可能触发短时内存峰值。

### 6.2 边界行为

- **URL 长度上限**：2000 字符（`MAX_URL_LENGTH`），JWT 签名 URL 可正常通过。
- **HTTP 内容上限**：10MB（`MAX_HTTP_CONTENT_LENGTH`），超出会被 axios 拦截。
- **Fetch 超时**：60 秒。
- **最大重定向**：10 次（同主机内递归跟随）。
- **Markdown 截断**：100K 字符后截断并追加 `[Content truncated due to length...]`。
- **工具结果持久化阈值**：100K 字符（`maxResultSizeChars`），由 `buildTool` 定义。

### 6.3 改进建议

1. **补充单元测试**
   - 在 `src/tools/testing` 或新建 `src/tools/WebFetchTool/__tests__` 中覆盖：
     - `validateURL` 的各种边界（带 auth、超长、无 TLD）
     - `isPermittedRedirect` 的正例/反例
     - `isPreapprovedHost` 的路径前缀匹配
     - `checkDomainBlocklist` 的缓存命中逻辑
     - `applyPromptToMarkdown` 的截断与 prompt 构建

2. **优化跨主机重定向的非交互式体验**
   - 在 `isNonInteractiveSession` 为 true 时，可考虑自动跟随一次到同源/知名 CDN 的重定向（在风险可控前提下），或至少返回结构化错误码供调用方处理。

3. **缓存 key 规范化**
   - 对 URL 做最小规范化（如去除 `#fragment`、排序 query 参数）后再作为缓存 key，提升命中率。

4. **域名预检失败降级提示**
   - 当 `check_failed` 时，若检测到企业网络环境，可在错误消息中直接提示用户设置 `skipWebFetchPreflight: true`。

5. **二进制文件自动清理**
   - 在 `clearWebFetchCache` 或会话退出时，扫描并删除过期的 `webfetch-*` 落盘文件。

6. **监控与告警**
   - 对 `EgressBlockedError`、`DomainBlockedError` 增加结构化日志或埋点，便于运营分析企业客户的网络策略冲突。

---

*文档结束*
