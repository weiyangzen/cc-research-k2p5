# install-slack-app 命令研究文档

## 场景与职责

`install-slack-app` 是 Claude Code CLI 中的一个**本地命令（local command）**，用于引导用户安装 Claude Slack 应用。该命令的核心职责是：

1. **打开浏览器**：将用户引导至 Slack Marketplace 上的 Claude 应用页面
2. **追踪用户行为**：记录用户点击安装的次数，用于控制提示频率
3. **提供回退方案**：当浏览器无法打开时，向用户显示直接访问的 URL

该命令属于**轻量级工具命令**，与 `/install-github-app` 形成配套，分别对应 Slack 和 GitHub 两个主流协作平台的集成入口。

### 可用性限制

- **仅限 claude.ai 订阅者**：命令定义中设置了 `availability: ['claude-ai']`，意味着只有使用 claude.ai OAuth 登录的用户才能看到和使用此命令
- **不支持非交互模式**：`supportsNonInteractive: false`，该命令必须在交互式 TUI 环境中使用

---

## 功能点目的

### 1. 核心功能：引导安装

命令的唯一核心功能是打开系统默认浏览器，访问 Slack Marketplace 上的 Claude 应用页面：

```
https://slack.com/marketplace/A08SF47R6P4-claude
```

这是 Claude Slack 应用的官方发布页面，用户可以在该页面完成应用的授权和安装。

### 2. 追踪功能：安装计数

命令会维护一个全局配置项 `slackAppInstallCount`，用于记录用户触发该命令的次数。该计数器用于：

- **控制提示频率**：`tipRegistry.ts` 中的提示系统使用该计数器决定是否向用户展示安装建议
- **避免重复打扰**：一旦用户已点击过安装（计数器 > 0），提示系统将不再显示相关建议

### 3. 分析功能：事件上报

命令触发时会记录分析事件 `tengu_install_slack_app_clicked`，用于产品团队了解用户对 Slack 集成的兴趣程度。

---

## 具体技术实现

### 3.1 关键流程

```
用户输入 /install-slack-app
        ↓
调用 call() 函数 (install-slack-app.ts:8)
        ↓
记录分析事件 logEvent('tengu_install_slack_app_clicked')
        ↓
更新全局配置 saveGlobalConfig({ slackAppInstallCount++ })
        ↓
打开浏览器 openBrowser(SLACK_APP_URL)
        ↓
返回结果
    ├─ 成功: "Opening Slack app installation page in browser…"
    └─ 失败: "Couldn't open browser. Visit: {URL}"
```

### 3.2 数据结构

#### 命令定义 (index.ts)

```typescript
const installSlackApp = {
  type: 'local',                    // 本地命令类型
  name: 'install-slack-app',        // 命令名称
  description: 'Install the Claude Slack app',
  availability: ['claude-ai'],      // 仅对 claude.ai 订阅者可用
  supportsNonInteractive: false,    // 不支持非交互模式
  load: () => import('./install-slack-app.js'),  // 懒加载实现
} satisfies Command
```

#### 全局配置扩展 (config.ts)

```typescript
export type GlobalConfig = {
  // ... 其他配置项
  slackAppInstallCount?: number     // 用户点击安装次数
  // ... 其他配置项
}
```

#### 命令结果类型 (types/command.ts)

```typescript
export type LocalCommandResult =
  | { type: 'text'; value: string }
  | { type: 'compact'; compactionResult: CompactionResult; displayText?: string }
  | { type: 'skip' }
```

### 3.3 协议与接口

#### 浏览器打开协议 (browser.ts)

`openBrowser()` 函数实现了跨平台的浏览器打开逻辑：

- **URL 验证**：使用 `validateUrl()` 确保 URL 使用 http:// 或 https:// 协议
- **Windows**：使用 `rundll32 url,OpenURL` 或 `BROWSER` 环境变量指定的浏览器
- **macOS**：使用 `open` 命令
- **Linux**：使用 `xdg-open` 命令

```typescript
export async function openBrowser(url: string): Promise<boolean> {
  validateUrl(url)  // 安全验证
  
  const browserEnv = process.env.BROWSER
  const platform = process.platform
  
  if (platform === 'win32') {
    // Windows 实现
  } else {
    const command = browserEnv || (platform === 'darwin' ? 'open' : 'xdg-open')
    // 执行命令
  }
}
```

#### 配置保存协议 (config.ts)

`saveGlobalConfig()` 实现了带锁的配置更新机制：

1. **文件锁保护**：使用 `lockfile.lockSync()` 防止并发写入冲突
2. **备份机制**：写入前创建时间戳备份，保留最近 5 个备份
3. **防数据丢失**：检测并防止将损坏的默认配置写入（避免覆盖有效配置）
4. **写穿透缓存**：更新内存缓存，确保后续读取立即生效

#### 分析事件协议 (analytics/index.ts)

`logEvent()` 实现了异步事件队列：

- 如果 sink 未初始化，事件会被排队
- sink 附加后，队列中的事件会异步发送
- 支持同步和异步两种日志模式

---

## 关键代码路径与文件引用

### 4.1 核心实现文件

| 文件路径 | 职责 | 关键代码行 |
|---------|------|-----------|
| `src/commands/install-slack-app/index.ts` | 命令定义与元数据 | 1-12 |
| `src/commands/install-slack-app/install-slack-app.ts` | 命令执行逻辑 | 1-30 |

### 4.2 依赖文件

| 文件路径 | 被依赖功能 | 关键代码行 |
|---------|-----------|-----------|
| `src/commands.ts` | 命令注册与导出 | 31, 286 |
| `src/types/command.ts` | 类型定义 (Command, LocalCommandResult) | 16-23, 74-78 |
| `src/utils/browser.ts` | 浏览器打开功能 | 39-67 |
| `src/utils/config.ts` | 全局配置读写 | 378, 797-866 |
| `src/services/analytics/index.ts` | 分析事件记录 | 133-144 |
| `src/services/tips/tipRegistry.ts` | 提示系统（使用计数器） | 333-337 |

### 4.3 代码引用详情

**命令注册** (`src/commands.ts:286`):
```typescript
installSlackApp,  // 在 COMMANDS 数组中注册
```

**提示系统集成** (`src/services/tips/tipRegistry.ts:333-337`):
```typescript
{
  id: 'install-slack-app',
  content: async () => 'Run /install-slack-app to use Claude in Slack',
  cooldownSessions: 10,
  isRelevant: async () => !getGlobalConfig().slackAppInstallCount,
}
```

---

## 依赖与外部交互

### 5.1 内部依赖

```
install-slack-app/
├── index.ts
│   └── 依赖: ../../commands.js (Command 类型)
│
└── install-slack-app.ts
    ├── 依赖: ../../commands.js (LocalCommandResult 类型)
    ├── 依赖: ../../services/analytics/index.js (logEvent)
    ├── 依赖: ../../utils/browser.js (openBrowser)
    └── 依赖: ../../utils/config.js (saveGlobalConfig)
```

### 5.2 外部交互

| 外部系统 | 交互方式 | 目的 |
|---------|---------|------|
| Slack Marketplace | HTTPS URL | 引导用户至应用安装页面 |
| 系统浏览器 | `open`/`xdg-open`/`rundll32` | 打开浏览器窗口 |
| 本地文件系统 | `~/.claude.json` | 读写安装计数器 |
| 分析后端 | 异步事件队列 | 上报用户行为 |

### 5.3 配置项

**全局配置键**: `slackAppInstallCount`

- **类型**: `number | undefined`
- **默认值**: `undefined` (视为 0)
- **更新时机**: 每次用户执行 `/install-slack-app` 命令时递增
- **使用方**: `tipRegistry.ts` 用于判断是否显示安装提示

---

## 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1：浏览器打开失败

**描述**: 在某些 Linux 环境或 SSH 会话中，`xdg-open` 可能无法正常工作。

**当前处理**: 命令会返回失败消息，包含直接访问 URL：
```typescript
return {
  type: 'text',
  value: `Couldn't open browser. Visit: ${SLACK_APP_URL}`,
}
```

**评估**: 风险已妥善处理，用户仍可手动访问。

#### 风险 2：配置写入冲突

**描述**: 多进程并发写入 `~/.claude.json` 可能导致数据丢失。

**当前处理**: `saveGlobalConfig` 实现了文件锁机制 (`lockfile.lockSync`)，但命令本身不处理写入失败的情况。

**评估**: 底层已提供保护，命令层无需额外处理。

#### 风险 3：可用性限制过于严格

**描述**: 仅对 `claude-ai` 订阅者可用，Console API 用户无法看到此命令。

**对比**: `/install-github-app` 对 `['claude-ai', 'console']` 都可用。

**评估**: 可能是产品设计决策，但值得确认是否是有意为之。

### 6.2 边界情况

| 边界情况 | 行为 |
|---------|------|
| 浏览器环境变量 `BROWSER` 设置 | 优先使用环境变量指定的浏览器 |
| Windows 平台 | 使用 `rundll32 url,OpenURL` |
| URL 协议无效 | `validateUrl` 会抛出错误，但命令会捕获并返回 `false` |
| 配置读取失败 | `saveGlobalConfig` 内部处理，命令无感知 |
| 非交互模式调用 | 命令定义中 `supportsNonInteractive: false` 会阻止调用 |

### 6.3 改进建议

#### 建议 1：统一可用性策略

**问题**: `/install-slack-app` 和 `/install-github-app` 的可用性设置不一致。

```typescript
// install-slack-app
availability: ['claude-ai']

// install-github-app  
availability: ['claude-ai', 'console']
```

**建议**: 如果 Slack 应用对 Console API 用户也有价值，考虑统一为 `['claude-ai', 'console']`。

#### 建议 2：添加安装完成检测

**问题**: 当前仅追踪"点击安装"行为，无法确认用户是否完成实际安装。

**建议**: 考虑与 Slack OAuth 回调集成，或提供 `/slack-status` 命令检查连接状态。

#### 建议 3：URL 可配置化

**问题**: Slack 应用 URL 硬编码在代码中。

```typescript
const SLACK_APP_URL = 'https://slack.com/marketplace/A08SF47R6P4-claude'
```

**建议**: 考虑从配置或 API 获取，以便在 URL 变更时无需重新发布 CLI。

#### 建议 4：添加测试覆盖

**问题**: 当前目录下无测试文件。

**建议**: 添加单元测试覆盖：
- 浏览器打开成功/失败场景
- 配置更新逻辑
- 事件上报触发

### 6.4 与 install-github-app 的对比

| 特性 | install-slack-app | install-github-app |
|-----|-------------------|-------------------|
| 命令类型 | `local` | `local-jsx` |
| 交互复杂度 | 简单（一键打开） | 复杂（多步骤向导） |
| 可用性 | `['claude-ai']` | `['claude-ai', 'console']` |
| 功能开关 | 无 | `DISABLE_INSTALL_GITHUB_APP_COMMAND` |
| 实现文件数 | 2 个 | 10+ 个 |
| 配置追踪 | `slackAppInstallCount` | `githubActionSetupCount` |

**观察**: `install-slack-app` 是一个极简实现，而 `install-github-app` 提供了完整的交互式设置向导。这种差异反映了两个平台集成复杂度的不同：GitHub Actions 需要仓库选择、Secret 配置、Workflow 设置等，而 Slack 应用安装完全在 Slack 平台侧完成。

---

## 附录：完整代码清单

### A.1 index.ts

```typescript
import type { Command } from '../../commands.js'

const installSlackApp = {
  type: 'local',
  name: 'install-slack-app',
  description: 'Install the Claude Slack app',
  availability: ['claude-ai'],
  supportsNonInteractive: false,
  load: () => import('./install-slack-app.js'),
} satisfies Command

export default installSlackApp
```

### A.2 install-slack-app.ts

```typescript
import type { LocalCommandResult } from '../../commands.js'
import { logEvent } from '../../services/analytics/index.js'
import { openBrowser } from '../../utils/browser.js'
import { saveGlobalConfig } from '../../utils/config.js'

const SLACK_APP_URL = 'https://slack.com/marketplace/A08SF47R6P4-claude'

export async function call(): Promise<LocalCommandResult> {
  logEvent('tengu_install_slack_app_clicked', {})

  // Track that user has clicked to install
  saveGlobalConfig(current => ({
    ...current,
    slackAppInstallCount: (current.slackAppInstallCount ?? 0) + 1,
  }))

  const success = await openBrowser(SLACK_APP_URL)

  if (success) {
    return {
      type: 'text',
      value: 'Opening Slack app installation page in browser…',
    }
  } else {
    return {
      type: 'text',
      value: `Couldn't open browser. Visit: ${SLACK_APP_URL}`,
    }
  }
}
```

---

*文档生成时间: 2026-03-31*
*研究范围: src/commands/install-slack-app/ 及其直接依赖*
