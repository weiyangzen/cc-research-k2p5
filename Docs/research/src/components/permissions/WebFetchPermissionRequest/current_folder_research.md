# WebFetchPermissionRequest 深度研究文档

## 1. 场景与职责

### 1.1 组件定位

`WebFetchPermissionRequest` 是 Claude Code CLI 中负责处理 **WebFetch 工具权限请求** 的专用 UI 组件。当 Claude 需要通过网络获取外部 URL 内容时，该组件负责向用户展示权限请求对话框，获取用户授权决策。

### 1.2 核心职责

- **权限请求展示**: 向用户展示 WebFetch 工具的调用详情（目标 URL、描述信息）
- **用户决策收集**: 提供"允许"/"拒绝"/"始终允许此域名"三种交互选项
- **域名级权限规则**: 支持基于域名的持久化权限规则创建（`domain:hostname` 格式）
- **分析日志记录**: 记录权限请求和响应事件用于遥测分析
- **规则解释展示**: 展示触发权限请求的规则来源（如已有规则、安全策略等）

### 1.3 触发场景

WebFetch 工具在以下场景会触发权限请求：

1. **首次访问域名**: 用户未对该域名设置过权限规则
2. **显式 ask 规则**: 用户配置了针对特定域名的 `ask` 规则
3. **非预批准域名**: 目标域名不在 `preapproved.ts` 的白名单中
4. **安全检查失败**: 域名被 Anthropic API 的域名检查服务阻止

---

## 2. 功能点目的

### 2.1 权限请求对话框

| 功能 | 目的 |
|------|------|
| URL 展示 | 让用户清楚了解将要访问的目标地址 |
| 域名提取 | 从 URL 解析 hostname，用于域名级权限规则 |
| 描述信息 | 展示工具描述（`toolUseConfirm.description`） |
| 规则解释 | 通过 `PermissionRuleExplanation` 展示触发原因 |

### 2.2 用户选项设计

```typescript
// 三种核心选项
const options = [
  { label: "Yes", value: "yes" },                                           // 单次允许
  { label: "Yes, and don't ask again for {hostname}", value: "yes-dont-ask-again-domain" }, // 域名级始终允许
  { label: "No, and tell Claude what to do differently (esc)", value: "no" }  // 拒绝
]
```

**设计考量**:
- **域名级粒度**: 不同于 FallbackPermissionRequest 的工具级规则，WebFetch 使用域名级规则（`domain:hostname`），更细粒度控制
- **安全优先**: 不提供全局"始终允许 WebFetch"选项，必须针对具体域名授权
- **ESC 取消**: 支持键盘 ESC 键快速拒绝

### 2.3 权限规则生成

```typescript
// inputToPermissionRuleContent 函数逻辑
function inputToPermissionRuleContent(input: { [k: string]: unknown }): string {
  const parsedInput = WebFetchTool.inputSchema.safeParse(input)
  if (!parsedInput.success) {
    return `input:${input.toString()}`
  }
  const { url } = parsedInput.data
  const hostname = new URL(url).hostname
  return `domain:${hostname}`  // 生成 domain:example.com 格式规则
}
```

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 权限检查流程（WebFetchTool.checkPermissions）

```
用户输入 URL
    │
    ▼
┌─────────────────────────────────────┐
│ 1. 检查预批准域名列表 (preapproved)  │
│    - 匹配 PREAPPROVED_HOSTS 集合     │
│    - 命中则直接 allow               │
└─────────────────────────────────────┘
    │ 未命中
    ▼
┌─────────────────────────────────────┐
│ 2. 检查 deny 规则                   │
│    - 匹配 domain:hostname 格式      │
│    - 命中则 deny                    │
└─────────────────────────────────────┘
    │ 未命中
    ▼
┌─────────────────────────────────────┐
│ 3. 检查 ask 规则                    │
│    - 命中则 ask + 建议规则          │
└─────────────────────────────────────┘
    │ 未命中
    ▼
┌─────────────────────────────────────┐
│ 4. 检查 allow 规则                  │
│    - 命中则 allow                   │
└─────────────────────────────────────┘
    │ 未命中
    ▼
┌─────────────────────────────────────┐
│ 5. 默认 ask + 建议创建 allow 规则    │
└─────────────────────────────────────┘
```

#### 3.1.2 用户交互流程（WebFetchPermissionRequest）

```
渲染权限对话框
    │
    ├── 展示 URL 和描述
    ├── 展示规则解释（如触发原因）
    └── 展示选项选择器
    │
    ▼
用户选择:
    │
    ├── "yes" ───────────────────────────┐
    │                                    ▼
    │                           调用 toolUseConfirm.onAllow()
    │                           记录 analytics 事件
    │                           调用 onDone() 关闭对话框
    │
    ├── "yes-dont-ask-again-domain" ─────┐
    │                                    ▼
    │                           生成 domain:hostname 规则
    │                           调用 onAllow(input, [PermissionUpdate])
    │                           规则持久化到 localSettings
    │                           记录 analytics 事件
    │                           调用 onDone()
    │
    └── "no" ────────────────────────────┐
                                         ▼
                                调用 toolUseConfirm.onReject()
                                记录 analytics 事件
                                调用 onReject() 和 onDone()
```

### 3.2 数据结构

#### 3.2.1 输入 Schema（WebFetchTool）

```typescript
const inputSchema = z.strictObject({
  url: z.string().url().describe('The URL to fetch content from'),
  prompt: z.string().describe('The prompt to run on the fetched content'),
})
```

#### 3.2.2 权限规则格式

```typescript
// PermissionRuleValue 类型
type PermissionRuleValue = {
  toolName: string      // "WebFetch"
  ruleContent?: string  // "domain:example.com"
}

// 生成的规则示例
{
  toolName: "WebFetch",
  ruleContent: "domain:docs.python.org"
}
```

#### 3.2.3 权限更新对象

```typescript
// PermissionUpdate（addRules 类型）
{
  type: "addRules",
  rules: [{ toolName: "WebFetch", ruleContent: "domain:example.com" }],
  behavior: "allow",
  destination: "localSettings"  // 存储到 .claude/settings.local.json
}
```

### 3.3 核心协议

#### 3.3.1 ToolUseConfirm 接口

```typescript
type ToolUseConfirm<Input extends AnyObject = AnyObject> = {
  assistantMessage: AssistantMessage
  tool: Tool<Input>
  description: string
  input: z.infer<Input>
  toolUseContext: ToolUseContext
  toolUseID: string
  permissionResult: PermissionDecision
  permissionPromptStartTimeMs: number
  
  // 回调函数
  onUserInteraction(): void
  onAbort(): void
  onDismissCheckmark?(): void
  onAllow(updatedInput: z.infer<Input>, permissionUpdates: PermissionUpdate[], feedback?: string, contentBlocks?: ContentBlockParam[]): void
  onReject(feedback?: string, contentBlocks?: ContentBlockParam[]): void
  recheckPermission(): Promise<void>
}
```

#### 3.3.2 PermissionRequestProps 接口

```typescript
type PermissionRequestProps<Input extends AnyObject = AnyObject> = {
  toolUseConfirm: ToolUseConfirm<Input>
  toolUseContext: ToolUseContext
  onDone(): void           // 关闭对话框
  onReject(): void         // 拒绝回调
  verbose: boolean          // 详细模式
  workerBadge: WorkerBadgeProps | undefined  // 子代理标识
  setStickyFooter?: (jsx: React.ReactNode | null) => void
}
```

### 3.4 关键代码路径

#### 3.4.1 文件引用

| 文件路径 | 职责 |
|---------|------|
| `src/components/permissions/WebFetchPermissionRequest/WebFetchPermissionRequest.tsx` | 主组件实现 |
| `src/components/permissions/PermissionRequest.tsx` | 权限请求分发器，映射 tool → component |
| `src/components/permissions/PermissionDialog.tsx` | 通用权限对话框容器 |
| `src/components/permissions/PermissionRuleExplanation.tsx` | 规则解释展示 |
| `src/components/permissions/hooks.ts` | `usePermissionRequestLogging` hook |
| `src/components/permissions/utils.ts` | `logUnaryPermissionEvent` 工具函数 |
| `src/tools/WebFetchTool/WebFetchTool.ts` | WebFetch 工具定义和权限检查逻辑 |
| `src/tools/WebFetchTool/preapproved.ts` | 预批准域名列表 |
| `src/tools/WebFetchTool/utils.ts` | URL 获取和内容处理工具 |
| `src/utils/permissions/permissions.ts` | 通用权限检查函数 |
| `src/utils/permissions/permissionsLoader.ts` | 权限规则加载/保存 |
| `src/types/permissions.ts` | 权限类型定义 |

#### 3.4.2 调用链

```
StreamingToolExecutor
    │
    ▼
hasPermissionsToUseTool (src/utils/permissions/permissions.ts)
    │
    ▼
WebFetchTool.checkPermissions (src/tools/WebFetchTool/WebFetchTool.ts)
    │ - 检查预批准域名
    │ - 检查 deny/ask/allow 规则
    │
    └── 返回 behavior: "ask"
    │
    ▼
PermissionRequest 组件 (src/components/permissions/PermissionRequest.tsx)
    │ - permissionComponentForTool() 映射
    │
    ▼
WebFetchPermissionRequest 组件
    │ - 渲染对话框
    │ - 处理用户选择
    │
    ├── onAllow() → 执行工具调用
    └── onReject() → 拒绝工具调用
```

---

## 4. 依赖与外部交互

### 4.1 直接依赖

```typescript
// React 生态
import React, { useMemo } from 'react'
import { Box, Text, useTheme } from '../../../ink.js'  // Ink 渲染库

// 工具定义
import { WebFetchTool } from '../../../tools/WebFetchTool/WebFetchTool.js'

// 权限系统
import { shouldShowAlwaysAllowOptions } from '../../../utils/permissions/permissionsLoader.js'
import { type OptionWithDescription, Select } from '../../CustomSelect/select.js'
import { type UnaryEvent, usePermissionRequestLogging } from '../hooks.js'
import { PermissionDialog } from '../PermissionDialog.js'
import type { PermissionRequestProps } from '../PermissionRequest.js'
import { PermissionRuleExplanation } from '../PermissionRuleExplanation.js'
import { logUnaryPermissionEvent } from '../utils.js'
```

### 4.2 外部服务交互

#### 4.2.1 域名检查服务

```typescript
// src/tools/WebFetchTool/utils.ts
async function checkDomainBlocklist(domain: string): Promise<DomainCheckResult> {
  const response = await axios.get(
    `https://api.anthropic.com/api/web/domain_info?domain=${encodeURIComponent(domain)}`,
    { timeout: DOMAIN_CHECK_TIMEOUT_MS },
  )
  // 返回: allowed | blocked | check_failed
}
```

#### 4.2.2 内容获取服务

```typescript
// 使用 axios 获取 URL 内容
const response = await axios.get(url, {
  signal,
  timeout: FETCH_TIMEOUT_MS,
  maxRedirects: 0,  // 手动处理重定向
  responseType: 'arraybuffer',
  maxContentLength: MAX_HTTP_CONTENT_LENGTH,  // 10MB
  headers: {
    Accept: 'text/markdown, text/html, */*',
    'User-Agent': getWebFetchUserAgent(),
  },
})
```

#### 4.2.3 内容处理服务

```typescript
// 使用 Turndown 将 HTML 转为 Markdown
const turndownService = await getTurndownService()
const markdownContent = turndownService.turndown(htmlContent)

// 使用 Haiku 模型处理内容
const assistantMessage = await queryHaiku({
  systemPrompt: asSystemPrompt([]),
  userPrompt: makeSecondaryModelPrompt(truncatedContent, prompt, isPreapprovedDomain),
  signal,
  options: { querySource: 'web_fetch_apply', ... },
})
```

### 4.3 预批准域名列表

```typescript
// src/tools/WebFetchTool/preapproved.ts
export const PREAPPROVED_HOSTS = new Set([
  // Anthropic
  'platform.claude.com',
  'code.claude.com',
  'modelcontextprotocol.io',
  
  // 编程语言文档
  'docs.python.org',
  'developer.mozilla.org',
  'go.dev',
  'doc.rust-lang.org',
  // ... 130+ 个域名
])
```

**安全说明**: 
- 仅用于 WebFetch GET 请求
- 沙箱系统不继承此列表（防止数据外泄）
- 路径级匹配支持（如 `github.com/anthropics`）

---

## 5. 风险、边界与改进建议

### 5.1 安全风险

#### 5.1.1 重定向风险

**现状**: 
- 自动跟随同主机重定向（www. 增减、路径变化）
- 跨主机重定向（301/302/307/308）被阻止并提示用户

**潜在风险**:
- 开放重定向漏洞可能被利用
- 重定向链过长可能导致延迟

**缓解措施**:
```typescript
// isPermittedRedirect 函数限制
function isPermittedRedirect(originalUrl: string, redirectUrl: string): boolean {
  // 1. 协议必须相同
  // 2. 端口必须相同
  // 3. 不允许用户名/密码
  // 4. 主机名必须相同（忽略 www. 前缀）
}
```

#### 5.1.2 域名检查失败

**场景**: 企业网络阻止对 `api.anthropic.com` 的访问

**处理**:
```typescript
// 用户可通过设置跳过预检
if (!settings.skipWebFetchPreflight) {
  const checkResult = await checkDomainBlocklist(hostname)
  // ...
}
```

#### 5.1.3 内容安全风险

- **二进制内容**: PDF 等文件保存到磁盘供检查
- **内容长度限制**: 100KB 截断，防止 token 溢出
- **引用长度限制**: 非预批准域名限制 125 字符引用

### 5.2 边界情况

#### 5.2.1 URL 解析失败

```typescript
// inputToPermissionRuleContent 中的容错处理
try {
  const { url } = parsedInput.data
  const hostname = new URL(url).hostname
  return `domain:${hostname}`
} catch {
  return `input:${input.toString()}`  // 降级处理
}
```

#### 5.2.2 缓存机制

```typescript
// 15 分钟 TTL，50MB 大小限制的 LRU 缓存
const URL_CACHE = new LRUCache<string, CacheEntry>({
  maxSize: MAX_CACHE_SIZE_BYTES,  // 50MB
  ttl: CACHE_TTL_MS,              // 15 分钟
})
```

#### 5.2.3 托管设置限制

```typescript
// 当 allowManagedPermissionRulesOnly 启用时，隐藏"始终允许"选项
const showAlwaysAllowOptions = shouldShowAlwaysAllowOptions()
// 企业环境可能禁止用户创建自定义规则
```

### 5.3 改进建议

#### 5.3.1 功能增强

| 建议 | 优先级 | 说明 |
|------|--------|------|
| 通配符域名支持 | 中 | 支持 `domain:*.example.com` 匹配子域名 |
| 路径级权限 | 低 | 支持 `domain:example.com/path` 细粒度控制 |
| 批量规则管理 | 低 | 支持导入/导出域名权限规则 |
| 权限规则搜索 | 低 | 在 /permissions 命令中支持按域名搜索 |

#### 5.3.2 性能优化

| 建议 | 优先级 | 说明 |
|------|--------|------|
| 域名检查批量处理 | 低 | 对多个 URL 预检时批量查询域名状态 |
| 缓存预热 | 低 | 对常用域名预加载缓存 |
| 并行获取 | 中 | 支持同时获取多个 URL（需权限聚合） |

#### 5.3.3 可观测性

| 建议 | 优先级 | 说明 |
|------|--------|------|
| 域名访问统计 | 低 | 展示各域名访问次数和频率 |
| 权限规则使用分析 | 低 | 分析哪些规则被频繁触发 |
| 缓存命中率监控 | 低 | 监控 URL_CACHE 和 DOMAIN_CHECK_CACHE 效率 |

#### 5.3.4 用户体验

| 建议 | 优先级 | 说明 |
|------|--------|------|
| URL 预览 | 中 | 在权限对话框展示 URL 的页面标题或摘要 |
| 风险评级 | 低 | 根据域名信誉显示风险等级 |
| 历史记录 | 低 | 展示该域名的历史访问记录 |

### 5.4 代码质量建议

1. **类型安全**: 
   - 当前使用 `toolUseConfirm.input as { url: string }` 类型断言，建议通过泛型约束改进
   
2. **错误处理**:
   - 域名检查失败时目前静默处理，建议增加更明确的用户提示
   
3. **测试覆盖**:
   - 建议增加对 `inputToPermissionRuleContent` 函数的单元测试
   - 建议增加对选项渲染逻辑的测试

4. **国际化**:
   - 当前所有文本硬编码为英文，如需多语言支持需重构

---

## 6. 总结

`WebFetchPermissionRequest` 是一个职责清晰、设计合理的权限请求组件。它通过域名级权限规则实现了细粒度的访问控制，同时通过预批准域名列表优化了常见开发文档的访问体验。安全设计方面考虑了重定向、域名检查、内容过滤等多个维度，是企业级 CLI 工具中网络访问权限管理的典型实现。

组件的核心价值在于：**在保障安全的前提下，最小化用户授权操作的频率**，通过"一次授权，后续免检"的域名级规则，平衡了安全性与使用便利性。
