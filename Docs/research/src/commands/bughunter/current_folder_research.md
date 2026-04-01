# src/commands/bughunter 深度研究文档

## 1. 场景与职责

### 1.1 定位
`bughunter` 是 Claude Code CLI 中负责**远程代码审查（Remote Code Review）**的核心模块。它通过 `/ultrareview` 命令为用户提供云端 AI 驱动的深度代码审查服务，区别于本地执行的 `/review` 命令。

### 1.2 核心职责
- **远程会话编排**：创建和管理 Claude Code on the Web (CCR) 远程会话
- **Bug 发现与验证**：在云端运行多代理系统，执行代码审查任务
- **进度追踪与通知**：实时同步远程审查进度到本地 CLI
- **计费管理**：处理免费额度检查、超额确认和账单提示

### 1.3 使用场景
| 场景 | 说明 |
|------|------|
| PR 审查 | `/ultrareview <PR_NUMBER>` 审查特定 Pull Request |
| 分支审查 | `/ultrareview` 审查当前工作分支相对于默认分支的变更 |
| 远程任务执行 | 作为 RemoteAgentTask 框架的一部分执行长时间运行的审查任务 |

---

## 2. 功能点目的

### 2.1 主要功能模块

#### 2.1.1 命令入口与路由 (`/review` vs `/ultrareview`)
- **`/review`**：本地执行，使用 `gh pr` 命令获取 diff 并在本地分析
- **`/ultrareview`**：远程执行，通过 CCR 云端环境运行 bughunter 系统

#### 2.1.2 配额与计费管理
- **免费额度检查**：通过 `fetchUltrareviewQuota()` 获取用户剩余免费审查次数
- **超额确认对话框**：当免费额度耗尽时，展示 `UltrareviewOverageDialog` 获取用户确认
- **Team/Enterprise 绕过**：团队和企业用户直接通过，不显示额度限制

#### 2.1.3 远程会话生命周期
1. **前置条件检查**：验证用户登录状态、GitHub App 安装、远程环境可用性
2. **会话创建**：调用 `teleportToRemote()` 创建 CCR 会话
3. **任务注册**：通过 `registerRemoteAgentTask()` 注册到本地任务系统
4. **轮询监控**：`startRemoteSessionPolling()` 每秒轮询远程会话状态
5. **结果提取**：从 hook_progress 或 assistant 消息中提取 `<remote-review>` 标签内容
6. **任务完成**：通过 `enqueueRemoteReviewNotification()` 将结果注入本地对话

#### 2.1.4 进度可视化
- **阶段指示器**：Setup → Find → Verify → Dedupe 四阶段进度显示
- **实时计数**：bugsFound / bugsVerified / bugsRefuted 实时更新
- **彩虹动画效果**：使用 `ReviewRainbowLine` 组件展示动态进度

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 RemoteAgentTaskState
```typescript
// src/tasks/RemoteAgentTask/RemoteAgentTask.tsx
export type RemoteAgentTaskState = TaskStateBase & {
  type: 'remote_agent';
  remoteTaskType: RemoteTaskType;  // 'ultrareview' | 'ultraplan' | etc.
  sessionId: string;
  command: string;
  title: string;
  todoList: TodoList;
  log: SDKMessage[];
  isRemoteReview?: boolean;
  reviewProgress?: {
    stage?: 'finding' | 'verifying' | 'synthesizing';
    bugsFound: number;
    bugsVerified: number;
    bugsRefuted: number;
  };
  pollStartedAt: number;
  // ...
};
```

#### 3.1.2 OverageGate 类型
```typescript
// src/commands/review/reviewRemote.ts
export type OverageGate =
  | { kind: 'proceed'; billingNote: string }
  | { kind: 'not-enabled' }
  | { kind: 'low-balance'; available: number }
  | { kind: 'needs-confirm' };
```

#### 3.1.3 环境变量配置
```typescript
// src/commands/review/reviewRemote.ts
const commonEnvVars = {
  BUGHUNTER_DRY_RUN: '1',
  BUGHUNTER_FLEET_SIZE: String(posInt(raw?.fleet_size, 5, 20)),
  BUGHUNTER_MAX_DURATION: String(posInt(raw?.max_duration_minutes, 10, 25)),
  BUGHUNTER_AGENT_TIMEOUT: String(posInt(raw?.agent_timeout_seconds, 600, 1800)),
  BUGHUNTER_TOTAL_WALLCLOCK: String(posInt(raw?.total_wallclock_minutes, 22, 27)),
  // PR 模式额外变量
  BUGHUNTER_PR_NUMBER: prNumber,
  BUGHUNTER_REPOSITORY: `${repo.owner}/${repo.name}`,
  // 分支模式额外变量
  BUGHUNTER_BASE_BRANCH: mergeBaseSha,
};
```

### 3.2 关键流程

#### 3.2.1 /ultrareview 执行流程

```
用户输入 /ultrareview [PR_NUMBER]
    │
    ▼
┌─────────────────────────────────────────┐
│ 1. checkOverageGate()                   │
│    - 检查免费额度                        │
│    - Team/Enterprise 直接通过            │
│    - 超额时显示确认对话框                │
└─────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────┐
│ 2. launchRemoteReview()                 │
│    - 检查远程代理资格                    │
│    - 获取 GrowthBook 配置               │
│    - 准备环境变量                        │
└─────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────┐
│ 3. teleportToRemote()                   │
│    - 创建 CCR 会话                       │
│    - 使用 GitHub 或 Bundle 模式          │
│    - 注入 BUGHUNTER_* 环境变量           │
└─────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────┐
│ 4. registerRemoteAgentTask()            │
│    - 生成任务 ID                         │
│    - 注册到任务框架                      │
│    - 持久化到 sidecar                    │
│    - 启动轮询                            │
└─────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────┐
│ 5. startRemoteSessionPolling()          │
│    - 每秒轮询远程事件                    │
│    - 解析 <remote-review-progress>      │
│    - 提取 <remote-review> 结果          │
└─────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────┐
│ 6. 任务完成                              │
│    - enqueueRemoteReviewNotification()  │
│    - 将审查结果注入本地对话              │
└─────────────────────────────────────────┘
```

#### 3.2.2 轮询与结果提取流程

```typescript
// src/tasks/RemoteAgentTask/RemoteAgentTask.tsx
function startRemoteSessionPolling(taskId: string, context: TaskContext) {
  const POLL_INTERVAL_MS = 1000;
  const REMOTE_REVIEW_TIMEOUT_MS = 30 * 60 * 1000; // 30分钟超时
  const STABLE_IDLE_POLLS = 5; // 需要连续5次空闲才认为真正空闲
  
  // 轮询逻辑：
  // 1. 调用 pollRemoteSessionEvents() 获取新事件
  // 2. 解析 <remote-review-progress> 标签更新进度
  // 3. 检查 <remote-review> 标签获取最终结果
  // 4. 处理超时和错误情况
}
```

#### 3.2.3 结果提取双路径

```typescript
// 路径1: bughunter 模式 (SessionStart hook)
// run_hunt.sh 输出到 hook_progress stdout
for (let i = log.length - 1; i >= 0; i--) {
  const msg = log[i];
  if (msg?.type === 'system' && (msg.subtype === 'hook_progress' || msg.subtype === 'hook_response')) {
    const tagged = extractTag(msg.stdout, REMOTE_REVIEW_TAG);
    if (tagged?.trim()) return tagged.trim();
  }
}

// 路径2: prompt 模式 (Assistant 消息)
for (let i = log.length - 1; i >= 0; i--) {
  const msg = log[i];
  if (msg?.type !== 'assistant') continue;
  const fullText = extractTextContent(msg.message.content, '\n');
  const tagged = extractTag(fullText, REMOTE_REVIEW_TAG);
  if (tagged?.trim()) return tagged.trim();
}
```

### 3.3 协议与通信

#### 3.3.1 XML 标签协议
```typescript
// src/constants/xml.ts
export const REMOTE_REVIEW_TAG = 'remote-review';
export const REMOTE_REVIEW_PROGRESS_TAG = 'remote-review-progress';
```

#### 3.3.2 进度报告格式
```xml
<remote-review-progress>
{
  "stage": "finding" | "verifying" | "synthesizing",
  "bugs_found": 5,
  "bugs_verified": 3,
  "bugs_refuted": 1
}
</remote-review-progress>
```

#### 3.3.3 结果报告格式
```xml
<remote-review>
{
  "findings": [
    {
      "file": "src/example.ts",
      "line": 42,
      "severity": "high",
      "description": "..."
    }
  ]
}
</remote-review>
```

### 3.4 命令定义

```typescript
// src/commands/review.ts
const ultrareview: Command = {
  type: 'local-jsx',
  name: 'ultrareview',
  description: `~10–20 min · Finds and verifies bugs in your branch. Runs in Claude Code on the web. See ${CCR_TERMS_URL}`,
  isEnabled: () => isUltrareviewEnabled(),
  load: () => import('./review/ultrareviewCommand.js'),
};
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件映射

| 文件 | 职责 |
|------|------|
| `src/commands/bughunter/index.js` | **存根文件**，始终返回 `isEnabled: () => false`，实际功能在 review.ts |
| `src/commands/review.ts` | 命令定义，导出 `/review` 和 `/ultrareview` 命令 |
| `src/commands/review/ultrareviewCommand.tsx` | JSX 命令实现，处理对话框和流程编排 |
| `src/commands/review/reviewRemote.ts` | 远程审查核心逻辑，包括配额检查、会话启动 |
| `src/commands/review/ultrareviewEnabled.ts` | GrowthBook 功能开关检查 |
| `src/commands/review/UltrareviewOverageDialog.tsx` | 超额确认对话框 UI |
| `src/tasks/RemoteAgentTask/RemoteAgentTask.tsx` | 远程代理任务框架，轮询和结果提取 |
| `src/utils/teleport.tsx` | 远程会话创建和管理 |
| `src/services/api/ultrareviewQuota.ts` | 配额 API 调用 |
| `src/constants/xml.ts` | XML 标签常量定义 |

### 4.2 调用链

```
commands.ts (bughunter import)
    │
    ▼ (实际通过 review.ts 导入)
review.ts
    │
    ├──► /review (本地命令)
    │
    └──► /ultrareview (local-jsx 命令)
            │
            ▼
    ultrareviewCommand.tsx::call()
            │
            ├──► checkOverageGate()
            │       └──► fetchUltrareviewQuota()
            │
            ├──► UltrareviewOverageDialog (如果需要确认)
            │
            └──► launchAndDone()
                    │
                    ▼
            reviewRemote.ts::launchRemoteReview()
                    │
                    ├──► checkRemoteAgentEligibility()
                    │
                    ├──► teleportToRemote()
                    │       └──► CCR API /v1/sessions
                    │
                    └──► registerRemoteAgentTask()
                            │
                            ▼
            RemoteAgentTask/RemoteAgentTask.tsx
                            │
                            ├──► startRemoteSessionPolling()
                            │       └──► pollRemoteSessionEvents()
                            │
                            └──► enqueueRemoteReviewNotification()
```

### 4.3 关键代码片段

#### 4.3.1 配额检查
```typescript
// src/commands/review/reviewRemote.ts
export async function checkOverageGate(): Promise<OverageGate> {
  // Team 和 Enterprise 用户直接通过
  if (isTeamSubscriber() || isEnterpriseSubscriber()) {
    return { kind: 'proceed', billingNote: '' };
  }

  const [quota, utilization] = await Promise.all([
    fetchUltrareviewQuota(),
    fetchUtilization().catch(() => null),
  ]);

  if (quota.reviews_remaining > 0) {
    return {
      kind: 'proceed',
      billingNote: ` This is free ultrareview ${quota.reviews_used + 1} of ${quota.reviews_limit}.`,
    };
  }

  // 检查 Extra Usage 设置...
}
```

#### 4.3.2 会话创建
```typescript
// src/commands/review/reviewRemote.ts
const CODE_REVIEW_ENV_ID = 'env_011111111111111111111113'; // 合成环境 ID

session = await teleportToRemote({
  initialMessage: null,
  description: `ultrareview: ${repo.owner}/${repo.name}#${prNumber}`,
  signal: context.abortController.signal,
  branchName: `refs/pull/${prNumber}/head`,
  environmentId: CODE_REVIEW_ENV_ID,
  environmentVariables: {
    BUGHUNTER_PR_NUMBER: prNumber,
    BUGHUNTER_REPOSITORY: `${repo.owner}/${repo.name}`,
    ...commonEnvVars,
  },
});
```

#### 4.3.3 结果提取
```typescript
// src/tasks/RemoteAgentTask/RemoteAgentTask.tsx
function extractReviewFromLog(log: SDKMessage[]): string | null {
  // bughunter 模式: hook_progress stdout
  for (let i = log.length - 1; i >= 0; i--) {
    const msg = log[i];
    if (msg?.type === 'system' && (msg.subtype === 'hook_progress' || msg.subtype === 'hook_response')) {
      const tagged = extractTag(msg.stdout, REMOTE_REVIEW_TAG);
      if (tagged?.trim()) return tagged.trim();
    }
  }
  // prompt 模式: assistant 消息
  // ...
}
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖

```
commands/bughunter/
    │
    ├──► commands.ts (命令注册)
    ├──► commands/review.ts (命令定义)
    ├──► commands/review/reviewRemote.ts (核心逻辑)
    ├──► commands/review/ultrareviewCommand.tsx (UI)
    ├──► commands/review/ultrareviewEnabled.ts (功能开关)
    │
    ├──► tasks/RemoteAgentTask/RemoteAgentTask.tsx (任务框架)
    ├──► utils/teleport.tsx (远程会话)
    ├──► services/api/ultrareviewQuota.ts (配额 API)
    ├──► constants/xml.ts (协议标签)
    │
    └──► components/tasks/RemoteSessionDetailDialog.tsx (详情对话框)
        └──► components/tasks/RemoteSessionProgress.tsx (进度显示)
```

### 5.2 外部 API 依赖

| API | 用途 |
|-----|------|
| `GET /v1/ultrareview/quota` | 获取用户免费审查额度 |
| `POST /v1/sessions` | 创建 CCR 远程会话 |
| `GET /v1/sessions/{id}/events` | 轮询会话事件 |
| `POST /v1/sessions/{id}/archive` | 归档会话 |
| GrowthBook `tengu_review_bughunter_config` | 功能开关和配置 |

### 5.3 环境变量

| 变量 | 说明 |
|------|------|
| `BUGHUNTER_DRY_RUN` | 干运行模式 (始终设置为 '1') |
| `BUGHUNTER_FLEET_SIZE` | 代理舰队大小 (默认 5, 最大 20) |
| `BUGHUNTER_MAX_DURATION` | 单次审查最大持续时间 (分钟) |
| `BUGHUNTER_AGENT_TIMEOUT` | 单个代理超时 (秒) |
| `BUGHUNTER_TOTAL_WALLCLOCK` | 总墙钟时间限制 (分钟) |
| `BUGHUNTER_PR_NUMBER` | PR 编号 (PR 模式) |
| `BUGHUNTER_REPOSITORY` | 仓库全名 (PR 模式) |
| `BUGHUNTER_BASE_BRANCH` | 基础分支 SHA (分支模式) |
| `BUGHUNTER_DEV_BUNDLE_B64` | 开发模式 bundle (可选) |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 存根文件陷阱
- **风险**：`src/commands/bughunter/index.js` 是一个**存根文件**，始终返回 `isEnabled: () => false`，实际功能分散在 `commands/review/` 目录下
- **影响**：新开发者可能被误导，认为 bughunter 功能未实现或已废弃
- **建议**：添加明确的注释说明，或考虑合并/重命名文件结构

#### 6.1.2 超时风险
- **30分钟轮询超时**：`REMOTE_REVIEW_TIMEOUT_MS = 30 * 60 * 1000`
- **风险**：大型仓库或复杂 PR 可能超时，导致用户需要重新启动审查
- **缓解**：GrowthBook 配置 `total_wallclock_minutes` 默认 22 分钟，留有余量

#### 6.1.3 结果提取失败
- **双路径复杂性**：bughunter 模式和 prompt 模式的结果提取逻辑不同
- **风险**：标签分割（split tag）可能导致结果丢失
- **缓解**：实现了 hook stdout 拼接回退机制

#### 6.1.4 配额 API 失败
- **风险**：`fetchUltrareviewQuota()` 失败时返回 `null`，允许继续执行
- **影响**：可能导致非订阅用户产生意外费用
- **缓解**：服务器端有额外的配额检查

### 6.2 边界条件

| 边界条件 | 处理逻辑 |
|----------|----------|
| 非 GitHub 仓库 | `launchRemoteReview` 返回 `null`，回退到本地审查 |
| 空 diff | 提前检测，返回错误消息，不创建远程会话 |
| merge-base 不存在 | 返回错误提示用户检查分支 |
| Bundle 过大 | `teleportToRemote` 返回 `null`，提示使用 PR 模式 |
| 用户取消 | 通过 `AbortSignal` 传播取消信号 |
| 恢复会话 | `restoreRemoteAgentTasks` 从 sidecar 恢复并重新轮询 |

### 6.3 改进建议

#### 6.3.1 代码组织
```
建议重构：
src/commands/bughunter/
    ├── index.ts          # 统一导出
    ├── commands.ts       # /ultrareview 命令定义
    ├── quota.ts          # 配额管理
    ├── session.ts        # 会话创建逻辑
    └── types.ts          # 类型定义

当前分散在：
- commands/bughunter/index.js (存根)
- commands/review.ts
- commands/review/*.ts
```

#### 6.3.2 可观测性增强
- **建议**：添加更多细粒度的 analytics 事件
- **当前**：已有 `tengu_review_remote_launched`, `tengu_review_overage_dialog_shown` 等
- **可补充**：
  - 各阶段耗时统计
  - 结果提取成功率
  - 用户取消率

#### 6.3.3 错误处理
- **建议**：统一错误码和错误消息
- **当前**：错误消息分散在多个文件中
- **改进**：创建 `BughunterError` 类型和错误码枚举

#### 6.3.4 测试覆盖
- **建议**：添加单元测试和集成测试
- **关键测试点**：
  - 配额检查各分支
  - 结果提取双路径
  - 轮询超时处理
  - 会话恢复逻辑

#### 6.3.5 文档完善
- **建议**：添加架构图和时序图
- **当前**：代码注释较完善，但缺乏高层架构文档
- **改进**：在 `Docs/` 目录添加 bughunter 架构文档

---

## 7. 附录

### 7.1 相关文档链接
- `src/commands/review.ts` - 命令定义
- `src/commands/review/reviewRemote.ts` - 远程审查逻辑
- `src/tasks/RemoteAgentTask/RemoteAgentTask.tsx` - 任务框架
- `src/utils/teleport.tsx` - 远程会话管理
- `src/constants/xml.ts` - XML 标签常量

### 7.2 术语表
| 术语 | 说明 |
|------|------|
| CCR | Claude Code on the Web / Claude Code Remote |
| bughunter | 云端代码审查系统代号 |
| ultrareview | 用户-facing 命令名 |
| SessionStart hook | CCR 会话启动时执行的脚本 |
| GrowthBook | 功能开关和配置管理系统 |
| Bundle 模式 | 通过 git bundle 上传本地代码 |
