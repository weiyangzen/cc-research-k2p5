# src/commands/bughunter/index.js 深度研究文档

> **研究目标**: `src/commands/bughunter/index.js`
> **研究范围**: 代码、脚本、配置、测试及必要实现上下文
> **执行器**: kimi (k2p5)
> **生成时间**: 2026-04-01

---

## 1. 场景与职责

### 1.1 文件定位

`src/commands/bughunter/index.js` 是 Claude Code CLI 中 **bughunter 命令的存根文件（Stub File）**。该文件本身**不实现任何实际功能**，仅作为一个占位符存在。

### 1.2 实际功能归属

bughunter 的真实功能分散在以下模块中：

| 模块路径 | 职责描述 |
|---------|---------|
| `src/commands/review.ts` | 定义 `/ultrareview` 命令入口，区分本地 review 和远程 bughunter 路径 |
| `src/commands/review/ultrareviewCommand.tsx` | 处理 ultrareview 命令的 JSX 渲染和计费确认对话框 |
| `src/commands/review/reviewRemote.ts` | 远程审查会话创建、环境变量配置、Teleport 调用 |
| `src/commands/review/ultrareviewEnabled.ts` | GrowthBook 特性开关控制 |
| `src/tasks/RemoteAgentTask/RemoteAgentTask.tsx` | 远程 Agent 任务轮询、结果提取、通知机制 |
| `src/utils/teleport.tsx` | 远程会话创建、Git Bundle 上传、API 通信 |

### 1.3 架构设计意图

bughunter 采用**存根模式**的设计原因：

1. **功能迁移**: 原始 bughunter 功能从该文件迁移到了 `commands/review/` 目录下，与 `/review` 和 `/ultrareview` 命令统一管理
2. **向后兼容**: 保持文件路径存在，避免破坏既有导入（`commands.ts` 第 54 行仍导入该文件）
3. **特性隐藏**: 通过 `isEnabled: () => false` 和 `isHidden: true` 确保该存根命令对用户不可见
4. **内部标识**: 作为 `INTERNAL_ONLY_COMMANDS` 的一部分，仅用于内部构建标识

---

## 2. 功能点目的

### 2.1 存根文件功能

```javascript
export default { isEnabled: () => false, isHidden: true, name: 'stub' };
```

| 属性 | 值 | 作用 |
|-----|-----|------|
| `isEnabled` | `() => false` | 始终禁用，命令不会出现在命令列表中 |
| `isHidden` | `true` | 隐藏命令，不显示在帮助或自动补全中 |
| `name` | `'stub'` | 占位名称，无实际功能意义 |

### 2.2 实际 bughunter 功能（通过 `/ultrareview` 命令）

bughunter 是 Claude Code CLI 的**云端深度代码审查系统**，核心功能包括：

1. **远程代码审查**: 通过 Teleport 到云端 CCR（Claude Code Remote）环境执行深度代码审查
2. **双模式支持**:
   - **PR 模式**: 审查指定 PR (`/ultrareview <PR#>`)
   - **分支模式**: 审查当前工作分支相对于 base 的变更 (`/ultrareview`)
3. **多 Agent 并行**: 通过配置 fleet_size 启动多个审查 Agent 并行工作
4. **实时进度跟踪**: 通过 hook_progress 心跳获取审查进度（发现/验证/合成阶段）
5. **计费管理**: 支持免费额度 + Extra Usage 超额计费模式

---

## 3. 具体技术实现

### 3.1 命令注册与路由

**文件**: `src/commands.ts` (第 54 行、第 228 行)

```typescript
// 导入存根
import bughunter from './commands/bughunter/index.js'

// 注册到内部命令列表（不会暴露给用户）
export const INTERNAL_ONLY_COMMANDS = [
  // ...
  bughunter,
  // ...
]
```

实际用户入口是 `/ultrareview` 命令：

```typescript
// src/commands/review.ts
const ultrareview: Command = {
  type: 'local-jsx',
  name: 'ultrareview',
  description: `~10–20 min · Finds and verifies bugs in your branch...`,
  isEnabled: () => isUltrareviewEnabled(),  // GrowthBook 控制
  load: () => import('./review/ultrareviewCommand.js'),
}
```

### 3.2 特性开关控制

**文件**: `src/commands/review/ultrareviewEnabled.ts`

```typescript
export function isUltrareviewEnabled(): boolean {
  const cfg = getFeatureValue_CACHED_MAY_BE_STALE<Record<string, unknown> | null>(
    'tengu_review_bughunter_config', 
    null
  )
  return cfg?.enabled === true
}
```

GrowthBook 配置项 `tengu_review_bughunter_config` 控制：
- `enabled`: 功能总开关
- `fleet_size`: Agent 集群大小
- `max_duration_minutes`: 单次审查最大持续时间
- `agent_timeout_seconds`: 单个 Agent 超时
- `total_wallclock_minutes`: 总墙钟时间限制

### 3.3 远程会话创建流程

**文件**: `src/commands/review/reviewRemote.ts`

```typescript
// 核心函数: launchRemoteReview
export async function launchRemoteReview(
  args: string,
  context: ToolUseContext,
  billingNote?: string,
): Promise<ContentBlockParam[] | null>
```

**执行流程**:

```
1. 检查远程 Agent 资格 (checkRemoteAgentEligibility)
   ├── 用户登录状态
   ├── 云端环境可用性
   ├── Git 仓库检测
   └── GitHub App 安装状态

2. 解析参数模式
   ├── PR 模式: /^\d+$/ 匹配数字
   └── 分支模式: 使用当前工作分支

3. 获取 GrowthBook 配置
   └── tengu_review_bughunter_config

4. 构建环境变量 (commonEnvVars)
   ├── BUGHUNTER_DRY_RUN: '1'
   ├── BUGHUNTER_FLEET_SIZE: 5-20
   ├── BUGHUNTER_MAX_DURATION: 10-25 分钟
   ├── BUGHUNTER_AGENT_TIMEOUT: 600-1800 秒
   └── BUGHUNTER_TOTAL_WALLCLOCK: 22-27 分钟

5. 创建远程会话 (teleportToRemote)
   ├── PR 模式: 使用 refs/pull/N/head
   │   └── 注入 BUGHUNTER_PR_NUMBER, BUGHUNTER_REPOSITORY
   └── 分支模式: 创建 Git Bundle 上传
       └── 注入 BUGHUNTER_BASE_BRANCH (merge-base SHA)

6. 注册远程 Agent 任务 (registerRemoteAgentTask)
   └── 启动轮询监控
```

### 3.4 环境变量详细说明

| 环境变量 | 来源 | 说明 |
|---------|------|------|
| `BUGHUNTER_DRY_RUN` | 硬编码 | 干运行模式，始终为 '1' |
| `BUGHUNTER_FLEET_SIZE` | GrowthBook | Agent 集群大小，默认 5，最大 20 |
| `BUGHUNTER_MAX_DURATION` | GrowthBook | 单次审查最大持续时间（分钟），默认 10，最大 25 |
| `BUGHUNTER_AGENT_TIMEOUT` | GrowthBook | 单个 Agent 超时（秒），默认 600，最大 1800 |
| `BUGHUNTER_TOTAL_WALLCLOCK` | GrowthBook | 总墙钟时间限制（分钟），默认 22，最大 27 |
| `BUGHUNTER_PR_NUMBER` | 用户输入 | PR 编号（仅 PR 模式） |
| `BUGHUNTER_REPOSITORY` | 自动检测 | 仓库全名 owner/name（仅 PR 模式） |
| `BUGHUNTER_BASE_BRANCH` | git merge-base | Base commit SHA（仅分支模式） |
| `BUGHUNTER_DEV_BUNDLE_B64` | 环境变量 | 开发调试用 bundle（可选） |

### 3.5 远程任务轮询与结果提取

**文件**: `src/tasks/RemoteAgentTask/RemoteAgentTask.tsx`

**轮询机制**:

```typescript
const POLL_INTERVAL_MS = 1000;
const REMOTE_REVIEW_TIMEOUT_MS = 30 * 60 * 1000;  // 30 分钟
const STABLE_IDLE_POLLS = 5;  // 连续 5 次 idle 才认为完成
```

**结果提取双路径**:

1. **bughunter 模式**（生产环境）:
   - 通过 `run_hunt.sh` SessionStart hook 执行
   - 结果通过 `hook_progress` / `hook_response` 事件的 stdout 返回
   - 包裹在 `<remote-review>` XML 标签中

2. **prompt 模式**（开发/回退）:
   - 通过正常 Assistant 消息返回
   - 同样包裹在 `<remote-review>` XML 标签中

**进度跟踪**:

```typescript
// 解析 <remote-review-progress> 标签
interface ReviewProgress {
  stage?: 'finding' | 'verifying' | 'synthesizing';
  bugs_found?: number;
  bugs_verified?: number;
  bugs_refuted?: number;
}
```

### 3.6 计费与配额管理

**文件**: `src/commands/review/reviewRemote.ts` (第 52-113 行)

```typescript
export type OverageGate =
  | { kind: 'proceed'; billingNote: string }
  | { kind: 'not-enabled' }
  | { kind: 'low-balance'; available: number }
  | { kind: 'needs-confirm' }
```

**计费规则**:

1. **Team/Enterprise 用户**: 无限制，直接通过
2. **免费额度**: 每月前 N 次审查免费
3. **Extra Usage**: 免费额度用完后，需要用户确认并按使用量付费
4. **余额检查**: 低于 $10 时阻止使用

### 3.7 关键数据结构

**RemoteAgentTaskState** (`src/tasks/RemoteAgentTask/RemoteAgentTask.tsx`):

```typescript
export type RemoteAgentTaskState = TaskStateBase & {
  type: 'remote_agent';
  remoteTaskType: RemoteTaskType;  // 'ultrareview'
  sessionId: string;
  command: string;
  title: string;
  todoList: TodoList;
  log: SDKMessage[];
  isRemoteReview?: boolean;  // true for bughunter
  reviewProgress?: {
    stage?: 'finding' | 'verifying' | 'synthesizing';
    bugsFound: number;
    bugsVerified: number;
    bugsRefuted: number;
  };
  pollStartedAt: number;
};
```

---

## 4. 关键代码路径与文件引用

### 4.1 调用链完整路径

```
用户输入 /ultrareview [args]
    ↓
src/commands.ts: ultrareview command (type: 'local-jsx')
    ↓
src/commands/review/ultrareviewCommand.tsx: call()
    ↓
src/commands/review/reviewRemote.ts: checkOverageGate()
    ├── 通过 → launchRemoteReview()
    └── 需要确认 → UltrareviewOverageDialog → launchAndDone()
    ↓
src/commands/review/reviewRemote.ts: launchRemoteReview()
    ├── checkRemoteAgentEligibility()
    ├── detectCurrentRepositoryWithHost() / getDefaultBranch()
    └── teleportToRemote()
    ↓
src/utils/teleport.tsx: teleportToRemote()
    ├── createAndUploadGitBundle() [分支模式]
    └── axios.post() 创建 CCR Session
    ↓
src/commands/review/reviewRemote.ts: registerRemoteAgentTask()
    ↓
src/tasks/RemoteAgentTask/RemoteAgentTask.tsx
    ├── registerTask()
    └── startRemoteSessionPolling()
        ↓
        pollRemoteSessionEvents() [每 1 秒]
        ├── 解析 hook_progress / hook_response
        ├── 提取 <remote-review> 标签
        └── enqueueRemoteReviewNotification()
```

### 4.2 核心文件清单

| 文件路径 | 行数 | 核心职责 |
|---------|------|---------|
| `src/commands/bughunter/index.js` | 1 | **存根文件**，无实际功能 |
| `src/commands.ts` | ~1000 | 命令注册、特性开关集成 |
| `src/commands/review.ts` | 57 | `/review` 和 `/ultrareview` 命令定义 |
| `src/commands/review/ultrareviewCommand.tsx` | 58 | JSX 命令渲染、计费确认对话框 |
| `src/commands/review/reviewRemote.ts` | 316 | 远程会话创建、环境变量配置、配额检查 |
| `src/commands/review/ultrareviewEnabled.ts` | 14 | GrowthBook 特性开关 |
| `src/commands/review/UltrareviewOverageDialog.tsx` | 96 | 超额计费确认对话框 UI |
| `src/tasks/RemoteAgentTask/RemoteAgentTask.tsx` | ~800 | 远程任务轮询、结果提取、通知 |
| `src/utils/teleport.tsx` | ~1000 | 远程会话创建、Git Bundle 上传 |
| `src/services/api/ultrareviewQuota.ts` | 38 | 配额查询 API |
| `src/constants/xml.ts` | 86 | XML 标签定义（remote-review, remote-review-progress） |
| `src/types/command.ts` | 216 | Command 类型定义 |

---

## 5. 依赖与外部交互

### 5.1 内部依赖

```
src/commands/bughunter/index.js
    └── (无依赖，纯存根)

实际功能依赖（通过 /ultrareview）：
├── React (JSX 渲染)
├── axios (API 调用)
├── GrowthBook (特性开关)
├── Git 命令 (merge-base, diff)
├── GitHub CLI (gh pr view/diff - 本地 review)
└── Claude.ai Sessions API (远程会话创建)
```

### 5.2 外部服务交互

| 服务 | API 端点 | 用途 |
|-----|---------|------|
| Claude.ai API | `POST /v1/sessions` | 创建远程审查会话 |
| Claude.ai API | `GET /v1/sessions/{id}` | 获取会话状态 |
| Claude.ai API | `GET /v1/sessions/{id}/events` | 轮询会话事件 |
| Claude.ai API | `GET /v1/ultrareview/quota` | 查询审查配额 |
| Files API | `POST /v1/files` | 上传 Git Bundle |
| GrowthBook | Feature flag 评估 | 功能开关控制 |

### 5.3 环境依赖

- **Git**: 用于分支检测、merge-base 计算、Bundle 创建
- **GitHub**: PR 模式需要 GitHub 仓库和 Claude GitHub App
- **OAuth Token**: 需要有效的 Claude.ai 登录凭证

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 存根文件误导性

**风险**: `src/commands/bughunter/index.js` 作为存根文件，始终返回 `isEnabled: () => false`，但实际 bughunter 功能已经迁移到 `commands/review/` 目录下。

**影响**:
- 新开发者可能被误导，认为 bughunter 功能未实现或已废弃
- 代码搜索时可能错误地认为该文件是功能入口
- 维护时需要额外理解存根模式的设计意图

#### 6.1.2 双路径结果提取复杂性

**风险**: bughunter 模式（hook_progress）和 prompt 模式（assistant 消息）的结果提取逻辑不同。

**影响**:
- 代码维护复杂度高
- 测试覆盖需要同时验证两种路径
- 边缘情况（如 hook 事件分割）可能导致结果丢失

#### 6.1.3 超时与墙钟时间限制

**风险**: 多个时间限制参数（30分钟轮询超时、27分钟墙钟限制、Agent 超时）可能产生冲突。

**当前配置**:
```typescript
REMOTE_REVIEW_TIMEOUT_MS = 30 * 60 * 1000;  // 30 分钟（本地轮询）
BUGHUNTER_TOTAL_WALLCLOCK = 27 分钟（云端限制）
```

**影响**: 云端先超时后，本地轮询可能继续空转 3 分钟。

#### 6.1.4 Git Bundle 大小限制

**风险**: 分支模式通过 Git Bundle 上传本地状态，大仓库可能失败。

**代码** (`src/commands/review/reviewRemote.ts:282-288`):
```typescript
if (!session) {
  return [
    {
      type: 'text',
      text: 'Repo is too large. Push a PR and use `/ultrareview <PR#>` instead.',
    },
  ]
}
```

### 6.2 边界情况

| 边界情况 | 处理逻辑 |
|---------|---------|
| 非 Git 仓库 | `checkRemoteAgentEligibility` 返回 `not_in_git_repo` 错误 |
| 无 GitHub 远程 | 返回 `no_git_remote` 错误 |
| 未安装 GitHub App | 返回 `github_app_not_installed` 错误 |
| 空 diff | 提前返回，提示用户先提交更改 |
| merge-base 失败 | 返回错误，提示检查 base 分支 |
| 配额耗尽 + 未开启 Extra Usage | 显示 `not-enabled` 错误 |
| 余额不足 ($10) | 显示 `low-balance` 错误 |
| 用户取消计费确认 | 返回取消消息 |
| 远程会话 404 | 清理本地任务状态 |
| 30 分钟超时 | 标记任务失败，通知用户 |

### 6.3 改进建议

#### 6.3.1 存根文件注释

为 `src/commands/bughunter/index.js` 添加详细注释，说明其存根性质和实际功能位置：

```javascript
/**
 * BU GHUNTER COMMAND - STUB FILE
 * 
 * This is a stub file. The actual bughunter functionality has been migrated to:
 * - src/commands/review.ts (command definition)
 * - src/commands/review/ultrareviewCommand.tsx (JSX rendering)
 * - src/commands/review/reviewRemote.ts (remote session logic)
 * 
 * User-facing entry point: /ultrareview command
 * 
 * This stub is kept for:
 * 1. Backward compatibility (commands.ts import)
 * 2. Internal build identification (INTERNAL_ONLY_COMMANDS)
 */
export default { isEnabled: () => false, isHidden: true, name: 'stub' };
```

#### 6.3.2 统一结果提取逻辑

考虑将 bughunter 模式和 prompt 模式的结果提取统一为单一接口，减少维护复杂度。

#### 6.3.3 时间限制对齐

将 `REMOTE_REVIEW_TIMEOUT_MS` 与 `BUGHUNTER_TOTAL_WALLCLOCK` 对齐，避免不必要的空轮询：

```typescript
// 建议：从 GrowthBook 读取墙钟时间，本地超时设置为墙钟时间 + 缓冲
const WALLCLOCK_MINUTES = posInt(raw?.total_wallclock_minutes, 22, 27);
const REMOTE_REVIEW_TIMEOUT_MS = (WALLCLOCK_MINUTES + 3) * 60 * 1000;
```

#### 6.3.4 Bundle 大小优化

对于大仓库，考虑：
1. 增加 Bundle 压缩
2. 支持浅克隆（shallow clone）模式
3. 提供更清晰的大小限制提示

#### 6.3.5 监控与告警

增加以下指标监控：
- 远程会话创建成功率
- 平均审查耗时
- 结果提取成功率（区分 bughunter/prompt 模式）
- 配额消耗速率

---

## 7. 附录

### 7.1 相关研究文档

- `Docs/research/src/commands/bughunter/current_folder_research.md` - bughunter 目录整体研究
- `Docs/research/src/commands/review/current_folder_research.md` - review 命令研究（包含 ultrareview）
- `Docs/research/src/tasks/RemoteAgentTask/current_folder_research.md` - 远程 Agent 任务研究

### 7.2 术语表

| 术语 | 说明 |
|-----|------|
| bughunter | 云端深度代码审查系统代号 |
| ultrareview | 用户-facing 命令名 (`/ultrareview`) |
| CCR | Claude Code Remote，云端执行环境 |
| Teleport | 本地到远程会话的迁移机制 |
| SessionStart hook | 远程会话启动时执行的脚本（运行 run_hunt.sh） |
| GrowthBook | 特性开关和实验平台 |
| Extra Usage | 按量付费计费模式 |

### 7.3 变更历史

| 日期 | 变更 | 相关文件 |
|-----|------|---------|
| 2024-Q4 | bughunter 功能从 `commands/bughunter/` 迁移到 `commands/review/` | `src/commands/bughunter/index.js` 变为存根 |
| 2025-Q1 | 增加分支模式（Git Bundle 上传） | `src/commands/review/reviewRemote.ts` |
| 2025-Q2 | 增加配额和计费管理 | `src/commands/review/reviewRemote.ts`, `UltrareviewOverageDialog.tsx` |

---

*文档结束*
