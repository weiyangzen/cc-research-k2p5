# src/commands/share 目录研究报告

## 概述

`src/commands/share` 是一个**存根命令目录**，当前仅包含一个禁用状态的占位实现。该命令的核心功能（会话转录分享）实际上是通过 `src/components/FeedbackSurvey/` 目录下的组件系统实现的，主要用于在满意度调查后向用户询问是否分享会话转录以帮助改进产品。

---

## 1. 场景与职责

### 1.1 命令定位

| 属性 | 说明 |
|------|------|
| 命令名称 | `/share` (stub) |
| 实际功能承载 | `src/components/FeedbackSurvey/` 组件系统 |
| 当前状态 | **已禁用** (`isEnabled: () => false`, `isHidden: true`) |
| 功能目的 | 允许用户分享会话转录给 Anthropic 用于产品改进 |

### 1.2 实际使用场景

转录分享功能并非通过 `/share` 命令直接调用，而是在以下场景**被动触发**：

1. **Session Feedback Survey** (`useFeedbackSurvey.tsx`)
   - 用户在会话中收到满意度调查（"How is Claude doing this session?"）
   - 用户选择 "bad" 或 "good" 后， probabilistically 触发转录分享询问

2. **Memory Survey** (`useMemorySurvey.tsx`)
   - 当助手提到 "memory" 且实际读取了记忆文件时触发
   - 20% 概率显示调查，之后询问是否分享转录

3. **Frustration Detection** (`useFrustrationDetection` - ant-only)
   - 检测到用户表达沮丧情绪时直接触发转录分享询问

4. **Post-Compact Survey** (`usePostCompactSurvey.tsx`)
   - 会话压缩后触发（此调查类型**不**包含转录分享功能）

---

## 2. 功能点目的

### 2.1 转录分享的数据内容

分享的数据包括（`submitTranscriptShare.ts`）：

```typescript
{
  trigger: 'bad_feedback_survey' | 'good_feedback_survey' | 'frustration' | 'memory_survey',
  version: MACRO.VERSION,
  platform: process.platform,
  transcript: Message[],           // 标准化后的消息记录
  subagentTranscripts: { [agentId: string]: Message[] },  // 子代理转录
  rawTranscriptJsonl?: string      // 原始 JSONL 文件内容（≤50MB）
}
```

### 2.2 用户交互流程

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│  Survey 显示    │────▶│  用户评分        │────▶│ 转录分享询问    │
│ (bad/good)      │     │ (bad/good)       │     │ 概率触发        │
└─────────────────┘     └──────────────────┘     └────────┬────────┘
                                                          │
                              ┌───────────────────────────┼───────────┐
                              ▼                           ▼           ▼
                        ┌─────────┐                 ┌──────────┐  ┌──────────┐
                        │ 1: Yes  │                 │ 2: No    │  │ 3: Don't │
                        │ 分享    │                 │ 不分享   │  │ ask again│
                        └────┬────┘                 └────┬─────┘  └────┬─────┘
                             │                           │            │
                             ▼                           ▼            ▼
                    ┌─────────────────┐          ┌──────────┐   ┌─────────────────┐
                    │ 显示 submitting │          │ 关闭     │   │ 设置全局配置    │
                    │ 调用 API 上传   │          │          │   │ transcriptShare-│
                    └────────┬────────┘          └──────────┘   │ Dismissed: true │
                             │                                  └─────────────────┘
                             ▼
                    ┌─────────────────┐
                    │ 显示 submitted  │
                    │ ✓ Thanks for    │
                    │   sharing!      │
                    └─────────────────┘
```

---

## 3. 具体技术实现

### 3.1 核心文件结构

```
src/commands/share/
└── index.js                    # 存根实现，始终禁用

src/components/FeedbackSurvey/  # 实际功能实现
├── submitTranscriptShare.ts    # 转录分享 API 调用
├── useSurveyState.tsx          # 调查状态管理 Hook
├── useFeedbackSurvey.tsx       # 会话满意度调查逻辑
├── useMemorySurvey.tsx         # 记忆功能调查逻辑
├── usePostCompactSurvey.tsx    # 压缩后调查逻辑
├── FeedbackSurvey.tsx          # 调查 UI 组件
├── FeedbackSurveyView.tsx      # 评分视图
├── TranscriptSharePrompt.tsx   # 转录分享询问视图
├── useDebouncedDigitInput.ts   # 数字输入防抖
└── utils.ts (编译后)           # 类型定义
```

### 3.2 关键流程

#### 3.2.1 转录提交流程 (`submitTranscriptShare.ts`)

```typescript
export async function submitTranscriptShare(
  messages: Message[],
  trigger: TranscriptShareTrigger,
  appearanceId: string,
): Promise<TranscriptShareResult> {
  // 1. 标准化消息
  const transcript = normalizeMessagesForAPI(messages)
  
  // 2. 提取子代理 ID 并加载子代理转录
  const agentIds = extractAgentIdsFromMessages(messages)
  const subagentTranscripts = await loadSubagentTranscripts(agentIds)
  
  // 3. 读取原始 JSONL（带 50MB 大小限制）
  const rawTranscriptJsonl = await readRawTranscript()
  
  // 4. 数据脱敏
  const content = redactSensitiveInfo(jsonStringify(data))
  
  // 5. OAuth 认证检查
  await checkAndRefreshOAuthTokenIfNeeded()
  
  // 6. 调用 API
  const response = await axios.post(
    'https://api.anthropic.com/api/claude_code_shared_session_transcripts',
    { content, appearance_id: appearanceId },
    { headers, timeout: 30000 }
  )
}
```

#### 3.2.2 调查状态机 (`useSurveyState.tsx`)

```
State: 'closed' → 'open' → 'thanks'|'transcript_prompt' → 'submitting' → 'submitted' → 'closed'
                              ↓
                         'dont_ask_again' → 持久化到全局配置
```

#### 3.2.3 触发条件检查 (`useFeedbackSurvey.tsx`)

```typescript
const shouldShowTranscriptPrompt = useCallback((selected: FeedbackSurveyResponse) => {
  // 仅 bad/good 评分触发
  if (selected !== 'bad' && selected !== 'good') return false
  
  // 用户已选择 "Don't ask again"
  if (getGlobalConfig().transcriptShareDismissed) return false
  
  // 组织策略限制（ZDR）
  if (!isPolicyAllowed('allow_product_feedback')) return false
  
  // 概率门控（GrowthBook 配置）
  const probability = selected === 'bad' 
    ? badTranscriptAskConfig.probability 
    : goodTranscriptAskConfig.probability
  return Math.random() <= probability
}, [])
```

### 3.3 数据结构

#### 3.3.1 配置类型 (`src/utils/config.ts`)

```typescript
export type GlobalConfig = {
  // ...
  feedbackSurveyState?: {
    lastShownTime?: number  // 跨会话 pacing
  }
  transcriptShareDismissed?: boolean  // "Don't ask again" 标记
  // ...
}
```

#### 3.3.2 Survey 配置默认值

```typescript
const DEFAULT_FEEDBACK_SURVEY_CONFIG: FeedbackSurveyConfig = {
  minTimeBeforeFeedbackMs: 600000,        // 首次出现前最小会话时间
  minTimeBetweenFeedbackMs: 3600000,      // 同会话内最小间隔
  minTimeBetweenGlobalFeedbackMs: 100000000, // 跨会话最小间隔
  minUserTurnsBeforeFeedback: 5,          // 首次出现前最小用户轮数
  minUserTurnsBetweenFeedback: 10,        // 后续出现最小用户轮数间隔
  hideThanksAfterMs: 3000,                // "Thanks" 显示时长
  onForModels: ['*'],                     // 适用的模型
  probability: 0.005                      // 基础触发概率 (0.5%)
}
```

### 3.4 关键常量

| 常量 | 值 | 说明 |
|------|-----|------|
| `MAX_TRANSCRIPT_READ_BYTES` | 50MB | 原始 JSONL 读取大小上限，防止 OOM |
| `SURVEY_PROBABILITY` (memory) | 0.2 | 记忆调查触发概率 |
| `SURVEY_PROBABILITY` (post-compact) | 0.2 | 压缩后调查触发概率 |
| `DEFAULT_DEBOUNCE_MS` | 400ms | 数字输入防抖延迟 |

---

## 4. 关键代码路径与文件引用

### 4.1 调用链

```
REPL.tsx
├── useFeedbackSurvey() ──▶ useSurveyState()
├── useMemorySurvey() ────▶ useSurveyState()
├── usePostCompactSurvey() ──▶ useSurveyState()
└── FeedbackSurvey 组件渲染
    ├── FeedbackSurveyView (评分)
    └── TranscriptSharePrompt (转录分享询问)
        └── 用户选择 "yes" ──▶ submitTranscriptShare()
```

### 4.2 关键文件引用

| 文件 | 被引用位置 | 用途 |
|------|-----------|------|
| `submitTranscriptShare.ts` | `useFeedbackSurvey.tsx`, `useMemorySurvey.tsx` | 实际 API 调用 |
| `useSurveyState.tsx` | `useFeedbackSurvey.tsx`, `useMemorySurvey.tsx`, `usePostCompactSurvey.tsx` | 状态管理复用 |
| `FeedbackSurvey.tsx` | `REPL.tsx` | UI 渲染 |
| `sessionStorage.ts` | `submitTranscriptShare.ts` | 加载子代理转录 |
| `config.ts` | `useFeedbackSurvey.tsx`, `useMemorySurvey.tsx` | 读取/写入 `transcriptShareDismissed` |

### 4.3 API 端点

```
POST https://api.anthropic.com/api/claude_code_shared_session_transcripts
Content-Type: application/json
Authorization: Bearer {oauth_token}

Body: {
  content: string,        // JSON 序列化并脱敏后的数据
  appearance_id: string   // 调查展示唯一标识
}
```

---

## 5. 依赖与外部交互

### 5.1 依赖模块

```
submitTranscriptShare.ts
├── axios                        # HTTP 请求
├── fs/promises                  # 文件读取
├── ../../types/message.js       # Message 类型
├── ../../utils/auth.js          # OAuth 令牌刷新
├── ../../utils/debug.js         # 调试日志
├── ../../utils/errors.js        # 错误处理
├── ../../utils/http.js          # Auth headers, User-Agent
├── ../../utils/messages.js      # normalizeMessagesForAPI
├── ../../utils/sessionStorage.js # 子代理转录加载
├── ../../utils/slowOperations.js # jsonStringify
└── ../Feedback.js               # redactSensitiveInfo
```

### 5.2 外部服务

| 服务 | 用途 | 失败处理 |
|------|------|---------|
| Anthropic API (`claude_code_shared_session_transcripts`) | 上传转录数据 | 静默失败，返回 `{ success: false }` |
| GrowthBook | 功能开关配置 (`tengu_feedback_survey_config`, `tengu_bad_survey_transcript_ask_config` 等) | 使用默认值 |
| OAuth 服务 | 令牌刷新 | 返回 `{ success: false }` |

### 5.3 配置依赖

- **GrowthBook Flags**:
  - `tengu_feedback_survey_config`: 主调查配置
  - `tengu_bad_survey_transcript_ask_config`: 差评后转录询问概率
  - `tengu_good_survey_transcript_ask_config`: 好评后转录询问概率
  - `tengu_dunwich_bell`: 记忆调查功能开关
  - `tengu_post_compact_survey`: 压缩后调查功能开关

- **环境变量**:
  - `CLAUDE_CODE_DISABLE_FEEDBACK_SURVEY`: 完全禁用调查
  - `CLAUDE_FORCE_DISPLAY_SURVEY`: 强制显示调查（测试用）

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 影响 | 当前缓解措施 |
|------|------|-------------|
| 转录文件过大导致 OOM | 应用崩溃 | 50MB 读取上限，超大文件跳过 |
| 敏感信息泄露 | 用户 API key、token 泄露 | `redactSensitiveInfo` 脱敏处理 |
| 频繁打扰用户 | 用户体验下降 | 多层 pacing（时间、轮数、概率）、"Don't ask again" 选项 |
| ZDR 组织合规 | 数据政策违规 | `isPolicyAllowed('allow_product_feedback')` 检查 |
| API 调用失败 | 转录未成功分享 | 静默失败，不阻断用户流程 |
| 子代理转录加载失败 | 数据不完整 | try-catch 包裹，单个子代理失败不影响整体 |

### 6.2 边界情况

1. **空会话**: 无消息时不触发任何调查
2. **远程会话**: `useMemorySurvey` 和 `usePostCompactSurvey` 被禁用 (`enabled: !isRemoteSession`)
3. **活动提示冲突**: `hasActivePrompt` 为 true 时不显示调查（避免与权限提示等冲突）
4. **并发调查**: 优先级为 `postCompactSurvey > memorySurvey > feedbackSurvey`，通过条件渲染确保只显示一个
5. **/clear 命令**: 重置 `memoryReadSeen` 和 `seenAssistantUuids`，避免历史会话数据污染新会话

### 6.3 改进建议

1. **命令功能补全**
   - 当前 `/share` 命令为存根，可考虑实现主动分享功能，让用户在任意时刻主动触发转录分享

2. **配置持久化优化**
   - `transcriptShareDismissed` 为全局设置，可考虑按项目或会话类型细分

3. **脱敏规则增强**
   - 当前 `redactSensitiveInfo` 主要覆盖常见 API key 格式，建议增加更多敏感数据模式（如信用卡号、PII 等）

4. **调试能力**
   - 增加 `CLAUDE_DEBUG_TRANSCRIPT_SHARE` 环境变量，输出分享数据摘要到日志（不泄露敏感内容）

5. **测试覆盖**
   - `submitTranscriptShare.ts` 涉及网络和文件 IO，建议增加 mock 测试
   - 概率触发逻辑难以测试，建议增加确定性测试模式

6. **用户体验**
   - 转录分享成功后，可考虑显示更详细的确认信息（如转录 ID）以便用户后续引用
   - 在设置中增加显式的 "允许/禁止转录分享" 选项，而非仅依赖 "Don't ask again"

---

## 附录：文件清单

### 命令目录
| 文件 | 行数 | 说明 |
|------|------|------|
| `src/commands/share/index.js` | 1 | 存根实现，始终禁用 |

### 实际功能实现
| 文件 | 行数 | 说明 |
|------|------|------|
| `src/components/FeedbackSurvey/submitTranscriptShare.ts` | 112 | 转录分享核心 API 调用 |
| `src/components/FeedbackSurvey/useSurveyState.tsx` | 100 | 调查状态机管理 |
| `src/components/FeedbackSurvey/useFeedbackSurvey.tsx` | 296 | 会话满意度调查逻辑 |
| `src/components/FeedbackSurvey/useMemorySurvey.tsx` | 213 | 记忆功能调查逻辑 |
| `src/components/FeedbackSurvey/usePostCompactSurvey.tsx` | 206 | 压缩后调查逻辑 |
| `src/components/FeedbackSurvey/FeedbackSurvey.tsx` | 174 | 调查 UI 主组件 |
| `src/components/FeedbackSurvey/FeedbackSurveyView.tsx` | 108 | 评分视图组件 |
| `src/components/FeedbackSurvey/TranscriptSharePrompt.tsx` | 88 | 转录分享询问视图 |
| `src/components/FeedbackSurvey/useDebouncedDigitInput.ts` | 82 | 数字输入防抖 Hook |

### 依赖文件
| 文件 | 相关功能 |
|------|---------|
| `src/utils/sessionStorage.ts` | `extractAgentIdsFromMessages`, `loadSubagentTranscripts`, `MAX_TRANSCRIPT_READ_BYTES` |
| `src/utils/config.ts` | `transcriptShareDismissed` 配置定义 |
| `src/components/Feedback.tsx` | `redactSensitiveInfo` 脱敏函数 |
| `src/screens/REPL.tsx` | 调查组件调用和渲染 |
