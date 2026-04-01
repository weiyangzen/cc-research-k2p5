# Feedback.tsx 深度研究文档

## 1. 场景与职责

### 1.1 组件定位
`Feedback.tsx` 是 Claude Code CLI 的**用户反馈/bug报告提交组件**，通过 `/feedback` 或 `/bug` 命令触发。该组件负责：
- 收集用户对 Claude Code 的问题描述
- 收集会话上下文（transcript、环境信息、错误日志等）
- 将反馈数据安全地提交到 Anthropic 后端
- 生成 GitHub Issue URL 供用户进一步追踪

### 1.2 使用场景
| 场景 | 触发方式 | 说明 |
|------|----------|------|
| 主动反馈 | `/feedback [描述]` | 用户主动提交反馈 |
| Bug 报告 | `/bug [描述]` | `/feedback` 的别名 |
| 集成调用 | `renderFeedbackComponent()` | 其他组件（如 SkillImprovementSurvey）复用 |

### 1.3 功能开关控制
反馈命令的启用受以下环境变量控制（`src/commands/feedback/index.ts`）：
```typescript
isEnabled: () => !(
  isEnvTruthy(process.env.CLAUDE_CODE_USE_BEDROCK) ||
  isEnvTruthy(process.env.CLAUDE_CODE_USE_VERTEX) ||
  isEnvTruthy(process.env.CLAUDE_CODE_USE_FOUNDRY) ||
  isEnvTruthy(process.env.DISABLE_FEEDBACK_COMMAND) ||
  isEnvTruthy(process.env.DISABLE_BUG_COMMAND) ||
  isEssentialTrafficOnly() ||
  process.env.USER_TYPE === 'ant' ||
  !isPolicyAllowed('allow_product_feedback')
)
```

---

## 2. 功能点目的

### 2.1 多步骤提交流程
组件采用 4 步骤状态机 (`Step` 类型)：

```typescript
type Step = 'userInput' | 'consent' | 'submitting' | 'done';
```

| 步骤 | 目的 | 用户交互 |
|------|------|----------|
| `userInput` | 收集问题描述 | 多行文本输入 |
| `consent` | 展示将要发送的数据，获取用户确认 | Enter 确认 / Esc 取消 |
| `submitting` | 显示提交中状态 | 只读，显示 spinner |
| `done` | 显示提交结果 | Enter 打开 GitHub Issue / 任意键关闭 |

### 2.2 敏感信息脱敏
**核心安全功能**：`redactSensitiveInfo()` 函数用于在发送前清除敏感数据：

| 敏感数据类型 | 匹配模式 | 替换值 |
|--------------|----------|--------|
| Anthropic API Keys | `sk-ant...` | `[REDACTED_API_KEY]` |
| AWS Access Keys | `AKIA...` | `[REDACTED_AWS_KEY]` |
| GCP API Keys | `AIza...` | `[REDACTED_GCP_KEY]` |
| GCP Service Accounts | `...@...iam.gserviceaccount.com` | `[REDACTED_GCP_SERVICE_ACCOUNT]` |
| API Key Headers | `x-api-key: ...` | `[REDACTED_API_KEY]` |
| Authorization Headers | `authorization: bearer ...` | `[REDACTED_TOKEN]` |
| AWS/GCP 环境变量 | `AWS_*=...`, `GOOGLE_*=...` | `[REDACTED_*_VALUE]` |
| 通用密钥 | `API_KEY`, `TOKEN`, `SECRET`, `PASSWORD` | `[REDACTED]` |

### 2.3 反馈数据收集
提交的数据结构 (`FeedbackData`)：
```typescript
type FeedbackData = {
  latestAssistantMessageId: string | null;  // 用于关联分析
  message_count: number;                     // 会话消息数
  datetime: string;                          // ISO 时间戳
  description: string;                       // 用户描述
  platform: string;                          // 操作系统平台
  gitRepo: boolean;                          // 是否在 git 仓库中
  version: string | null;                    // CLI 版本
  transcript: Message[];                     // 会话记录（已脱敏）
  subagentTranscripts?: { [agentId: string]: Message[] };  // 子代理记录
  rawTranscriptJsonl?: string;               // 原始 JSONL（大小限制 50MB）
};
```

### 2.4 GitHub Issue 自动生成
提交成功后，组件可生成预填充的 GitHub Issue URL：
- **URL 长度限制**：7250 字符（实验确定）
- **自动截断**：如果内容超限，优先保留描述，截断错误日志
- **标题生成**：使用 Haiku 模型自动生成技术化的 Issue 标题

---

## 3. 具体技术实现

### 3.1 核心数据结构

#### Props 定义
```typescript
type Props = {
  abortSignal: AbortSignal;                    // 用于取消提交
  messages: Message[];                         // 当前会话消息
  initialDescription?: string;                 // 初始描述（命令参数传入）
  onDone(result: string, options?: { display?: CommandResultDisplay }): void;
  backgroundTasks?: {                          // 后台任务（子代理）
    [taskId: string]: {
      type: string;
      identity?: { agentId: string };
      messages?: Message[];
    };
  };
};
```

#### 状态管理
```typescript
const [step, setStep] = useState<Step>('userInput');
const [cursorOffset, setCursorOffset] = useState(0);
const [description, setDescription] = useState(initialDescription ?? '');
const [feedbackId, setFeedbackId] = useState<string | null>(null);
const [error, setError] = useState<string | null>(null);
const [envInfo, setEnvInfo] = useState<{ isGit: boolean; gitState: GitRepoState | null }>(...);
const [title, setTitle] = useState<string | null>(null);
```

### 3.2 关键流程

#### 3.2.1 提交流程 (`submitReport`)
```
1. 设置 step = 'submitting', 清除错误
2. 获取脱敏的错误日志 (getSanitizedErrorLogs)
3. 提取最后一条助手消息 ID
4. 并行加载：
   - 磁盘上的子代理 transcript (loadAllSubagentTranscriptsFromDisk)
   - 原始 transcript JSONL (loadRawTranscriptJsonl, 50MB 限制)
   - 队友 transcript (extractTeammateTranscriptsFromTasks)
5. 构建 reportData 对象
6. 并行执行：
   - 提交反馈 (submitFeedback)
   - 生成标题 (generateTitle, 使用 Haiku)
7. 处理结果：
   - 成功：记录分析事件，设置 feedbackId，step = 'done'
   - 失败：显示错误，返回 userInput 允许重试
```

#### 3.2.2 敏感信息脱敏流程
```typescript
export function redactSensitiveInfo(text: string): string {
  let redacted = text;
  
  // 1. Anthropic API Keys（带引号和不带引号两种情况）
  redacted = redacted.replace(/"(sk-ant[^\s"']{24,})"/g, '"[REDACTED_API_KEY]"');
  redacted = redacted.replace(/(?<![A-Za-z0-9"'])(sk-ant-?[A-Za-z0-9_-]{10,})(?![A-Za-z0-9"'])/g, '[REDACTED_API_KEY]');
  
  // 2. AWS Keys
  redacted = redacted.replace(/AWS key: "(AWS[A-Z0-9]{20,})"/g, 'AWS key: "[REDACTED_AWS_KEY]"');
  redacted = redacted.replace(/(AKIA[A-Z0-9]{16})/g, '[REDACTED_AWS_KEY]');
  
  // 3. GCP Keys 和 Service Accounts
  // ... 类似模式
  
  // 4. Headers 和环境变量
  // ... 通用模式匹配
  
  return redacted;
}
```

#### 3.2.3 GitHub Issue URL 生成
```typescript
export function createGitHubIssueUrl(
  feedbackId: string,
  title: string,
  description: string,
  errors: Array<{ error?: string; timestamp?: string }>
): string {
  // 1. 脱敏所有内容
  // 2. 构建 body 前缀（描述、环境信息）
  // 3. 计算可用空间：GITHUB_URL_LIMIT - baseUrl - prefix - suffix - note
  // 4. 如果空间不足，截断错误日志（避免截断在 %XX 序列中间）
  // 5. 返回完整 URL
}
```

### 3.3 外部 API 调用

#### 3.3.1 反馈提交端点
```typescript
const response = await axios.post(
  'https://api.anthropic.com/api/claude_cli_feedback',
  { content: jsonStringify(data) },
  {
    headers: {
      'Content-Type': 'application/json',
      'User-Agent': getUserAgent(),
      ...authResult.headers,  // OAuth 或 API Key
    },
    timeout: 30000,  // 30 秒超时
    signal,          // AbortSignal 支持
  }
);
```

#### 3.3.2 标题生成（Haiku 模型）
```typescript
async function generateTitle(description: string, abortSignal: AbortSignal): Promise<string> {
  const response = await queryHaiku({
    systemPrompt: asSystemPrompt([
      'Generate a concise, technical issue title (max 80 chars)...',
      // 详细提示词要求：包含 [Bug]/[Feature Request] 前缀、技术术语、提取关键错误等
    ]),
    userPrompt: description,
    signal: abortSignal,
    options: {
      hasAppendSystemPrompt: false,
      toolChoice: undefined,
      isNonInteractiveSession: false,
      agents: [],
      querySource: 'feedback',
      mcpTools: [],
    },
  });
  
  // 如果标题包含 API 错误前缀，使用 fallback
  if (startsWithApiErrorPrefix(title)) {
    return createFallbackTitle(description);
  }
}
```

### 3.4 错误处理

| 错误类型 | 处理方式 | 用户提示 |
|----------|----------|----------|
| 网络取消 (axios.isCancel) | 静默失败 | 无 |
| 403 权限错误 + ZDR 组织 | 显示特定错误 | "Feedback collection is not available for organizations with custom data retention policies." |
| 其他提交失败 | 显示通用错误 | "Could not submit feedback. Please try again later." |
| 标题生成失败 | 使用 fallback | 基于描述第一行生成 |

---

## 4. 关键代码路径与文件引用

### 4.1 文件依赖图

```
src/components/Feedback.tsx
├── 输入/状态管理
│   ├── src/ink.ts (Box, Text, useInput) - Ink 渲染组件
│   ├── src/hooks/useTerminalSize.ts - 终端尺寸
│   └── src/keybindings/useKeybinding.ts - 键盘绑定
│
├── 数据收集
│   ├── src/utils/sessionStorage.ts
│   │   ├── getTranscriptPath() - 获取 transcript 路径
│   │   ├── loadAllSubagentTranscriptsFromDisk() - 加载子代理记录
│   │   ├── extractTeammateTranscriptsFromTasks() - 提取队友记录
│   │   └── MAX_TRANSCRIPT_READ_BYTES (50MB) - 读取限制
│   │
│   ├── src/utils/messages.ts
│   │   ├── getLastAssistantMessage() - 获取最后助手消息
│   │   └── normalizeMessagesForAPI() - 标准化消息格式
│   │
│   ├── src/utils/git.ts
│   │   ├── getIsGit() - 检查是否在 git 仓库
│   │   └── getGitState() - 获取 git 状态（分支、commit、remote）
│   │
│   └── src/utils/log.ts
│       └── getInMemoryErrors() - 获取内存中的错误日志
│
├── 安全/脱敏
│   └── (本文件内) redactSensitiveInfo() - 敏感信息脱敏
│
├── API 调用
│   ├── src/services/api/claude.ts
│   │   └── queryHaiku() - 生成 Issue 标题
│   │
│   ├── src/utils/auth.ts
│   │   └── checkAndRefreshOAuthTokenIfNeeded() - OAuth 令牌刷新
│   │
│   ├── src/utils/http.ts
│   │   ├── getAuthHeaders() - 获取认证头
│   │   └── getUserAgent() - 获取 User-Agent
│   │
│   └── axios - HTTP 客户端
│
├── 分析/日志
│   ├── src/services/analytics/index.ts
│   │   └── logEvent() - 记录分析事件
│   │
│   └── src/services/analytics/firstPartyEventLogger.ts
│       └── logEventTo1P() - 1P 事件日志
│
├── 工具函数
│   ├── src/utils/env.ts - env.platform, env.terminal
│   ├── src/utils/browser.ts - openBrowser() - 打开浏览器
│   ├── src/utils/debug.ts - logForDebugging()
│   └── src/utils/slowOperations.ts - jsonStringify()
│
└── UI 组件
    ├── src/components/TextInput.tsx - 文本输入组件
    ├── src/components/ConfigurableShortcutHint.tsx - 快捷键提示
    └── src/components/design-system/Dialog.tsx - 对话框容器
```

### 4.2 关键常量
```typescript
const GITHUB_URL_LIMIT = 7250;  // URL 长度限制
const MAX_TRANSCRIPT_READ_BYTES = 50 * 1024 * 1024;  // 50MB 来自 sessionStorage.ts
const GITHUB_ISSUES_REPO_URL = process.env.USER_TYPE === 'ant' 
  ? 'https://github.com/anthropics/claude-cli-internal/issues'
  : 'https://github.com/anthropics/claude-code/issues';
```

### 4.3 导出函数
| 函数 | 用途 | 调用方 |
|------|------|--------|
| `Feedback()` | 主组件 | `src/commands/feedback/feedback.tsx` |
| `redactSensitiveInfo()` | 敏感信息脱敏 | `src/components/FeedbackSurvey/submitTranscriptShare.ts` |
| `createGitHubIssueUrl()` | 生成 GitHub Issue URL | 本文件内使用 |

---

## 5. 依赖与外部交互

### 5.1 运行时依赖

| 依赖 | 用途 | 版本/来源 |
|------|------|-----------|
| `axios` | HTTP 请求 | package.json |
| `react` | UI 框架 | package.json |
| `fs/promises` | 文件读取（transcript） | Node.js 内置 |

### 5.2 内部服务依赖

| 服务 | 用途 | 关键函数 |
|------|------|----------|
| Session Storage | Transcript 读取 | `loadAllSubagentTranscriptsFromDisk()`, `loadRawTranscriptJsonl()` |
| Git 工具 | 仓库状态 | `getGitState()`, `getIsGit()` |
| Auth | OAuth/API Key | `checkAndRefreshOAuthTokenIfNeeded()`, `getAuthHeaders()` |
| Analytics | 事件追踪 | `logEvent()`, `logEventTo1P()` |
| API Client | 标题生成 | `queryHaiku()` |

### 5.3 外部 API

| 端点 | 方法 | 用途 | 认证 |
|------|------|------|------|
| `https://api.anthropic.com/api/claude_cli_feedback` | POST | 提交反馈 | OAuth Bearer 或 x-api-key |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 安全风险
| 风险 | 严重程度 | 说明 | 缓解措施 |
|------|----------|------|----------|
| 敏感信息泄露 | 高 | 用户可能在描述中粘贴 API Key | `redactSensitiveInfo()` 多层正则匹配 |
| Transcript 过大 | 中 | 大文件读取导致 OOM | `MAX_TRANSCRIPT_READ_BYTES` (50MB) 限制 |
| URL 长度溢出 | 低 | GitHub URL 超过浏览器限制 | `GITHUB_URL_LIMIT` (7250) 截断 |

#### 6.1.2 可靠性风险
| 风险 | 严重程度 | 说明 | 缓解措施 |
|------|----------|------|----------|
| 提交超时 | 中 | 网络慢或后端故障 | 30 秒超时 + AbortSignal 支持 |
| OAuth 令牌过期 | 中 | 提交时令牌失效 | `checkAndRefreshOAuthTokenIfNeeded()` 预刷新 |
| 标题生成失败 | 低 | Haiku 调用失败 | `createFallbackTitle()` 兜底 |

### 6.2 边界情况

#### 6.2.1 已处理的边界
```typescript
// 1. 空描述处理
if (!description.trim()) {
  // 允许提交，但可能生成通用标题
}

// 2. 超大 transcript 处理（sessionStorage.ts）
if (size > MAX_TRANSCRIPT_READ_BYTES) {
  logForDebugging(`Skipping raw transcript read: file too large (${size} bytes)`, { level: 'warn' });
  return null;
}

// 3. URL 截断避免切断 %XX 序列
const lastPercent = truncatedEncodedErrors.lastIndexOf('%');
if (lastPercent >= truncatedEncodedErrors.length - 2) {
  truncatedEncodedErrors = truncatedEncodedErrors.slice(0, lastPercent);
}

// 4. 隐私模式禁用
if (isEssentialTrafficOnly()) {
  return { success: false };  // 静默禁用
}

// 5. ZDR 组织禁用
if (errorData?.error?.type === 'permission_error' && 
    errorData?.error?.message?.includes('Custom data retention settings')) {
  return { success: false, isZdrOrg: true };
}
```

#### 6.2.2 潜在未处理边界
- **极端长描述**：无明确长度限制，可能导致内存问题
- **特殊字符编码**：URL 编码后的非 ASCII 字符处理
- **并发提交**：快速连续触发可能导致重复提交

### 6.3 改进建议

#### 6.3.1 功能增强
| 建议 | 优先级 | 说明 |
|------|--------|------|
| 添加描述长度限制 | 中 | 限制描述在 10KB 以内，防止滥用 |
| 支持附件上传 | 低 | 允许用户上传截图等文件 |
| 反馈历史查看 | 低 | 允许用户查看之前提交的反馈 |
| 自动分类标签 | 低 | 使用模型自动分类反馈类型 |

#### 6.3.2 代码优化
| 建议 | 优先级 | 说明 |
|------|--------|------|
| 提取 URL 生成为独立模块 | 低 | `createGitHubIssueUrl` 可被其他功能复用 |
| 统一脱敏逻辑 | 中 | `redactSensitiveInfo` 与 `submitTranscriptShare.ts` 有重复 |
| 添加单元测试 | 高 | 关键函数（脱敏、URL 生成）缺乏测试覆盖 |
| 使用配置对象 | 低 | 常量（7250, 50MB）应提取到配置文件 |

#### 6.3.3 安全加固
| 建议 | 优先级 | 说明 |
|------|--------|------|
| 脱敏正则审计 | 中 | 定期审计正则是否覆盖新的密钥格式 |
| 内容扫描增强 | 低 | 集成更全面的 PII 检测库 |
| 提交频率限制 | 低 | 防止恶意批量提交 |

### 6.4 监控与可观测性

当前已实现：
- `tengu_bug_report_submitted` - 提交成功事件
- `tengu_bug_report_description` - 1P 专用描述记录
- 错误日志记录（`sanitizeAndLogError`）

建议添加：
- 提交耗时指标
- 脱敏命中率统计
- URL 截断频率监控
