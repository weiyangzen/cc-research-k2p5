# src/commands/usage 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
`src/commands/usage` 目录实现了 Claude Code CLI 的 `/usage` 斜杠命令，用于向用户展示其 Claude.ai 订阅计划的使用限额和当前使用情况。这是一个**仅对 Claude.ai 订阅用户可用**的命令，通过 `availability: ['claude-ai']` 进行访问控制。

### 1.2 使用场景
- **用户主动查询**：用户在 CLI 中输入 `/usage` 查看当前会话、本周（所有模型）、本周（仅 Sonnet）的使用情况
- **限额监控**：帮助用户了解何时接近或达到使用限额，以及限额重置时间
- **额外使用额度展示**：对 Pro/Max 订阅用户，展示额外使用额度（Extra Usage）的配置和消耗情况
- **超支信用额度推广**：向符合条件的用户展示可用的超支信用额度（Overage Credit）推广信息

### 1.3 命令生命周期
1. 用户在 REPL 输入 `/usage`
2. 命令系统通过 `commands.ts` 路由到 `usage` 命令
3. 懒加载 `usage.tsx` 模块，渲染 `Settings` 组件并默认选中 "Usage" Tab
4. `Usage` 组件调用 `fetchUtilization()` 获取使用数据
5. 展示限额进度条、重置时间、额外使用额度等信息

---

## 2. 功能点目的

### 2.1 核心功能

| 功能点 | 目的 | 目标用户 |
|--------|------|----------|
| 当前会话限额 | 展示 5 小时滑动窗口内的使用量 | 所有 Claude.ai 订阅用户 |
| 本周限额（所有模型） | 展示 7 天内所有模型的总使用量 | 所有 Claude.ai 订阅用户 |
| 本周限额（仅 Sonnet） | 展示 7 天内 Sonnet 模型的使用量 | Max/Team 计划用户（这些计划对 Sonnet 有独立限额） |
| 额外使用额度 | 展示 Pro/Max 用户的额外使用额度配置和消耗 | Pro/Max 订阅用户 |
| 超支信用推广 | 向符合条件的用户推广免费超支信用额度 | 符合后端资格规则的用户 |

### 2.2 访问控制
- **Availability**: `['claude-ai']` - 仅对 Claude.ai OAuth 订阅用户可见
- **非交互式会话**: 该命令需要 TUI 渲染，不支持非交互式模式
- **第三方服务用户**: Bedrock/Vertex/Foundry 用户看不到此命令

---

## 3. 具体技术实现

### 3.1 文件结构

```
src/commands/usage/
├── index.ts      # 命令定义和元数据
└── usage.tsx     # JSX 命令实现，渲染 Usage 界面
```

### 3.2 命令定义 (index.ts)

```typescript
export default {
  type: 'local-jsx',           // 本地 JSX 命令类型
  name: 'usage',               // 命令名称
  description: 'Show plan usage limits',  // 命令描述
  availability: ['claude-ai'], // 仅对 Claude.ai 订阅用户可用
  load: () => import('./usage.js'),  // 懒加载实现
} satisfies Command
```

### 3.3 核心组件流程 (usage.tsx)

```typescript
export const call: LocalJSXCommandCall = async (onDone, context) => {
  return <Settings onClose={onDone} context={context} defaultTab="Usage" />;
};
```

**执行流程：**
1. `call` 函数被命令系统调用，传入 `onDone` 回调和 `context`
2. 渲染 `Settings` 组件，默认选中 "Usage" Tab
3. `Settings` 组件内嵌 `Usage` 组件负责具体展示

### 3.4 Usage 组件实现细节

#### 3.4.1 数据获取

```typescript
const loadUtilization = React.useCallback(async () => {
  setIsLoading(true);
  setError(null);
  try {
    const data = await fetchUtilization();
    setUtilization(data);
  } catch (err) {
    // 错误处理，展示重试选项
    setError(responseBody ? `Failed to load usage data: ${responseBody}` : 'Failed to load usage data');
  } finally {
    setIsLoading(false);
  }
}, []);
```

#### 3.4.2 限额展示逻辑

```typescript
const subscriptionType = getSubscriptionType();
const showSonnetBar = subscriptionType === 'max' || subscriptionType === 'team' || subscriptionType === null;

const limits = [
  { title: 'Current session', limit: utilization.five_hour },
  { title: 'Current week (all models)', limit: utilization.seven_day },
  ...(showSonnetBar ? [{ title: 'Current week (Sonnet only)', limit: utilization.seven_day_sonnet }] : [])
];
```

**展示规则：**
- 仅 Max、Team 计划或未知计划类型显示 Sonnet 独立限额条
- 其他计划（Pro、Enterprise）Sonnet 限额与周限额一致，不显示重复信息

#### 3.4.3 LimitBar 子组件

负责渲染单个限额进度条：

```typescript
type LimitBarProps = {
  title: string;           // 限额名称
  limit: RateLimit;        // 限额数据
  maxWidth: number;        // 最大宽度
  showTimeInReset?: boolean;  // 是否显示重置时间
  extraSubtext?: string;   // 额外子文本
};

type RateLimit = {
  utilization: number | null;  // 使用百分比 (0-100)
  resets_at: string | null;    // ISO 8601 重置时间戳
};
```

**UI 适配：**
- 宽度 >= 62 字符：标题、进度条、使用率水平排列
- 宽度 < 62 字符：垂直堆叠布局

#### 3.4.4 额外使用额度展示 (ExtraUsageSection)

```typescript
type ExtraUsage = {
  is_enabled: boolean;      // 是否启用
  monthly_limit: number | null;  // 月度限额（美分）
  used_credits: number | null;   // 已使用额度（美分）
  utilization: number | null;    // 使用百分比
};
```

**展示逻辑：**
1. 仅对 Pro/Max 用户展示 (`isProOrMax`)
2. 未启用时：提示用户运行 `/extra-usage` 启用
3. 无限额时（`monthly_limit === null`）：显示 "Unlimited"
4. 有限额时：展示进度条和 `$used / $limit spent` 文本

#### 3.4.5 超支信用推广 (OverageCreditUpsell)

```typescript
{isEligibleForOverageCreditGrant() && <OverageCreditUpsell maxWidth={maxWidth} />}
```

- 调用 `isEligibleForOverageCreditGrant()` 检查后端资格
- 展示来自后端的免费超支信用额度信息

### 3.5 API 数据获取 (services/api/usage.ts)

```typescript
export async function fetchUtilization(): Promise<Utilization | null> {
  // 1. 检查用户是否为 Claude.ai 订阅者且有 profile scope
  if (!isClaudeAISubscriber() || !hasProfileScope()) {
    return {};
  }

  // 2. 检查 OAuth token 是否过期
  const tokens = getClaudeAIOAuthTokens();
  if (tokens && isOAuthTokenExpired(tokens.expiresAt)) {
    return null;
  }

  // 3. 调用后端 API
  const url = `${getOauthConfig().BASE_API_URL}/api/oauth/usage`;
  const response = await axios.get<Utilization>(url, {
    headers,
    timeout: 5000,  // 5 秒超时
  });

  return response.data;
}
```

**数据类型定义：**
```typescript
export type Utilization = {
  five_hour?: RateLimit | null;        // 5 小时限额
  seven_day?: RateLimit | null;        // 7 天限额（所有模型）
  seven_day_oauth_apps?: RateLimit | null;  // OAuth 应用 7 天限额
  seven_day_opus?: RateLimit | null;   // Opus 7 天限额
  seven_day_sonnet?: RateLimit | null; // Sonnet 7 天限额
  extra_usage?: ExtraUsage | null;     // 额外使用额度
};
```

### 3.6 快捷键支持

| 快捷键 | 动作 | 上下文 |
|--------|------|--------|
| `r` | 重试加载 | Settings (错误状态时激活) |
| `Esc` | 关闭/取消 | Settings |

```typescript
useKeybinding('settings:retry', () => {
  void loadUtilization();
}, {
  context: 'Settings',
  isActive: !!error && !isLoading
});
```

---

## 4. 关键代码路径与文件引用

### 4.1 调用链

```
用户输入 /usage
    ↓
src/commands.ts:findCommand('usage')
    ↓
src/commands/usage/index.ts:Command.load()
    ↓
src/commands/usage/usage.tsx:call()
    ↓
src/components/Settings/Settings.tsx (defaultTab="Usage")
    ↓
src/components/Settings/Usage.tsx:Usage()
    ↓
src/services/api/usage.ts:fetchUtilization()
    ↓
GET /api/oauth/usage (Claude.ai API)
```

### 4.2 核心文件引用

| 文件路径 | 用途 |
|----------|------|
| `src/commands/usage/index.ts` | 命令定义、元数据、懒加载配置 |
| `src/commands/usage/usage.tsx` | JSX 命令实现，渲染 Settings 组件 |
| `src/components/Settings/Settings.tsx` | 设置面板容器，管理 Tabs 状态 |
| `src/components/Settings/Usage.tsx` | Usage Tab 具体实现，限额展示逻辑 |
| `src/services/api/usage.ts` | 后端 API 调用，数据类型定义 |
| `src/utils/auth.ts` | 订阅类型检测 (`getSubscriptionType`, `isClaudeAISubscriber`) |
| `src/utils/format.ts` | 时间格式化 (`formatResetText`) |
| `src/components/design-system/ProgressBar.tsx` | 进度条 UI 组件 |
| `src/components/LogoV2/OverageCreditUpsell.tsx` | 超支信用推广组件 |
| `src/keybindings/schema.ts` | 快捷键定义 (`settings:retry`) |

### 4.3 类型定义

**命令类型** (`src/types/command.ts`):
```typescript
type LocalJSXCommand = {
  type: 'local-jsx'
  load: () => Promise<LocalJSXCommandModule>
}

type LocalJSXCommandCall = (
  onDone: LocalJSXCommandOnDone,
  context: ToolUseContext & LocalJSXCommandContext,
  args: string,
) => Promise<React.ReactNode>
```

**订阅类型** (推断自代码):
```typescript
type SubscriptionType = 'max' | 'pro' | 'team' | 'enterprise' | null;
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖

| 依赖模块 | 用途 |
|----------|------|
| `src/commands.ts` | 命令注册、路由、可用性检查 |
| `src/components/Settings/Settings.tsx` | 设置面板容器 |
| `src/components/Settings/Usage.tsx` | Usage 展示逻辑 |
| `src/services/api/usage.ts` | API 数据获取 |
| `src/utils/auth.ts` | 订阅状态、认证检查 |
| `src/utils/format.ts` | 时间格式化 |
| `src/keybindings/useKeybinding.ts` | 快捷键绑定 |

### 5.2 外部 API 交互

**端点**: `GET /api/oauth/usage`

**认证要求**:
- OAuth Token (Claude.ai)
- `user:profile` scope

**请求头**:
```typescript
{
  'Content-Type': 'application/json',
  'User-Agent': getClaudeCodeUserAgent(),
  'Authorization': 'Bearer <oauth_token>'
}
```

**超时**: 5 秒

### 5.3 跨模块依赖图

```
src/commands/usage/
├── index.ts
│   └── imports: src/commands.js (Command type)
│   └── imports: src/types/command.js (type definitions)
│
└── usage.tsx
    └── imports: react
    └── imports: src/components/Settings/Settings.js
    └── imports: src/types/command.js (LocalJSXCommandCall)

src/components/Settings/Usage.tsx
├── imports: react
├── imports: src/commands/extra-usage/index.js (extraUsageCommand)
├── imports: src/cost-tracker.js (formatCost)
├── imports: src/utils/auth.js (getSubscriptionType)
├── imports: src/hooks/useTerminalSize.js
├── imports: src/ink.js (Box, Text)
├── imports: src/keybindings/useKeybinding.js
├── imports: src/services/api/usage.js (fetchUtilization, types)
├── imports: src/utils/format.js (formatResetText)
├── imports: src/utils/log.js (logError)
├── imports: src/utils/slowOperations.js (jsonStringify)
├── imports: src/components/ConfigurableShortcutHint.js
├── imports: src/components/design-system/Byline.js
├── imports: src/components/design-system/ProgressBar.js
└── imports: src/components/LogoV2/OverageCreditUpsell.js

src/services/api/usage.ts
├── imports: axios
├── imports: src/constants/oauth.js (getOauthConfig)
├── imports: src/utils/auth.js (getClaudeAIOAuthTokens, hasProfileScope, isClaudeAISubscriber)
├── imports: src/utils/http.js (getAuthHeaders)
├── imports: src/utils/userAgent.js (getClaudeCodeUserAgent)
└── imports: src/services/oauth/client.js (isOAuthTokenExpired)
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 认证状态依赖
- **风险**: `fetchUtilization()` 依赖 OAuth token 有效性，token 过期时返回 `null`，UI 展示 "Loading usage data..."  indefinitely
- **缓解**: 有 5 秒超时，但缺乏明确的 token 过期提示

#### 6.1.2 API 失败处理
- **风险**: API 调用失败时展示原始错误响应体，可能暴露敏感信息
- **代码位置**: `Usage.tsx:196-197`
- **现状**: 已做部分处理，但错误信息可能过于技术化

#### 6.1.3 订阅类型检测延迟
- **风险**: `getSubscriptionType()` 依赖 OAuth token 中的缓存数据，可能与后端实际状态不同步
- **影响**: Sonnet 限额条可能错误地显示/隐藏

### 6.2 边界情况

| 场景 | 行为 |
|------|------|
| 非 Claude.ai 用户 | 命令不可见（`availability` 过滤） |
| OAuth token 过期 | 返回 `null`，展示加载状态 |
| API 超时（5s） | 捕获错误，展示重试选项 |
| 无 profile scope | 返回 `{}`，展示 "/usage is only available for subscription plans" |
| 窄终端（<62 字符） | 切换为垂直堆叠布局 |
| Pro/Max 用户未启用 extra usage | 展示启用提示 |
| 无限额 extra usage | 展示 "Unlimited" |

### 6.3 改进建议

#### 6.3.1 错误处理增强
```typescript
// 建议：区分 token 过期和 API 错误
if (isOAuthTokenExpired(tokens.expiresAt)) {
  setError('Your session has expired. Please run /login to refresh.');
  return;
}
```

#### 6.3.2 缓存机制
- 当前每次打开都重新请求，建议添加短期缓存（如 30 秒）避免重复请求

#### 6.3.3 加载状态优化
- 当前加载状态仅显示文本，建议添加骨架屏或进度指示器

#### 6.3.4 自动刷新
- 限额重置时间到达时，可自动刷新数据而非等待用户手动重试

#### 6.3.5 订阅类型实时同步
- 考虑在打开 Usage 面板时异步刷新用户 profile，确保订阅类型准确

### 6.4 测试建议

| 测试场景 | 验证点 |
|----------|--------|
| Max 订阅用户 | 显示 3 个限额条（会话、周、Sonnet） |
| Pro 订阅用户 | 显示 2 个限额条，Extra Usage 区域可见 |
| Team 订阅用户 | 显示 3 个限额条 |
| Enterprise 订阅用户 | 显示 2 个限额条 |
| API 错误 | 展示友好错误信息和重试按钮 |
| 窄终端 | 布局正确切换为垂直模式 |
| Token 过期 | 优雅处理，引导重新登录 |

---

## 7. 相关命令

| 命令 | 关系 | 说明 |
|------|------|------|
| `/extra-usage` | 互补 | 配置额外使用额度 |
| `/cost` | 相关 | 展示当前会话成本 |
| `/rate-limit-options` | 相关 | 限额相关选项配置 |
| `/login` | 依赖 | 获取/刷新 OAuth token |

---

## 8. 总结

`src/commands/usage` 是一个专注于 Claude.ai 订阅用户限额展示的轻量级命令模块。其核心设计特点：

1. **懒加载**: 通过 `load: () => import('./usage.js')` 实现按需加载
2. **类型安全**: 完整的 TypeScript 类型定义
3. **响应式 UI**: 根据终端宽度自适应布局
4. **权限控制**: 通过 `availability` 精确控制命令可见性
5. **模块化**: 与 Settings 组件深度集成，复用现有基础设施

该模块虽然代码量不大，但涉及认证、API 调用、UI 适配等多个方面，是 Claude Code CLI 中用户-facing 功能的一个典型代表。
