# ScheduleCronTool 研究文档

## 1. 场景与职责

ScheduleCronTool 是 Claude Code CLI 的定时任务调度工具集，负责提供基于 Cron 表达式的任务调度能力。该模块使用户能够：

- **创建定时任务**：按指定 Cron 表达式周期性地或一次性地执行提示词（prompt）
- **删除定时任务**：通过任务 ID 取消已创建的定时任务
- **列出定时任务**：查看当前会话或持久化存储中的所有定时任务

### 1.1 核心使用场景

1. **周期性检查任务**：如每 5 分钟检查 PR 状态、每小时运行测试等
2. **一次性提醒任务**：如在特定时间提醒用户检查部署状态
3. **团队协作场景**：支持 teammate 创建属于自己的定时任务，任务触发时自动路由到对应 teammate 的消息队列

### 1.2 功能开关与生命周期

- **构建时开关**：通过 `feature('AGENT_TRIGGERS')` 控制是否包含此工具集
- **运行时开关**：通过 `isKairosCronEnabled()` 控制是否启用，结合 GrowthBook 的 `tengu_kairos_cron` 配置实现动态开关
- **持久化开关**：通过 `isDurableCronEnabled()` 控制是否允许写入磁盘（`.claude/scheduled_tasks.json`）

---

## 2. 功能点目的

### 2.1 CronCreateTool（创建任务）

**目的**：创建新的定时任务，支持循环执行或一次性执行。

**核心参数**：
- `cron`：标准 5 字段 Cron 表达式（分 时 日 月 周）
- `prompt`：任务触发时执行的提示词
- `recurring`：是否循环执行（默认 true），false 表示一次性任务
- `durable`：是否持久化到磁盘（默认 false），true 时写入 `.claude/scheduled_tasks.json`

**关键约束**：
- 最大任务数限制：`MAX_JOBS = 50`
- Teammate 不支持 durable 任务（teammate 会话不持久化）
- Cron 表达式必须有效且在未来一年内有匹配时间

### 2.2 CronDeleteTool（删除任务）

**目的**：通过任务 ID 删除已创建的定时任务。

**权限控制**：
- Teammate 只能删除自己创建的任务（通过 `agentId` 验证）
- Team lead（无 teammate 上下文）可以删除所有任务

### 2.3 CronListTool（列出任务）

**目的**：列出所有活动的定时任务。

**权限控制**：
- Teammate 只能查看自己的任务
- Team lead 可以查看所有任务（包括 durable 和 session-only）

### 2.4 抖动（Jitter）机制

**目的**：防止所有客户端在同一时间点触发任务，造成服务端负载尖峰。

**实现方式**：
- **循环任务**：在下次执行时间上增加基于任务 ID 哈希的延迟（最多为间隔的 10%，上限 15 分钟）
- **一次性任务**：当任务落在 :00 或 :30 分钟时，提前最多 90 秒执行

---

## 3. 具体技术实现

### 3.1 关键数据结构与类型

#### CronTask（任务定义）
```typescript
type CronTask = {
  id: string              // 8 位十六进制 UUID 片段
  cron: string            // 5 字段 Cron 表达式
  prompt: string          // 触发时执行的提示词
  createdAt: number       // 创建时间戳（毫秒）
  lastFiredAt?: number    // 上次触发时间（仅循环任务）
  recurring?: boolean     // 是否循环
  permanent?: boolean     // 是否永久（系统任务，不自动过期）
  durable?: boolean       // 运行时标记：false 表示仅内存存储
  agentId?: string        // 运行时标记：创建者 teammate ID
}
```

#### CronJitterConfig（抖动配置）
```typescript
type CronJitterConfig = {
  recurringFrac: number      // 循环任务延迟比例（默认 0.1）
  recurringCapMs: number     // 循环任务延迟上限（默认 15 分钟）
  oneShotMaxMs: number       // 一次性任务最大提前量（默认 90 秒）
  oneShotFloorMs: number     // 一次性任务最小提前量（默认 0）
  oneShotMinuteMod: number   // 触发抖动的分钟模数（默认 30，即 :00/:30）
  recurringMaxAgeMs: number  // 循环任务最大存活时间（默认 7 天）
}
```

### 3.2 关键流程

#### 3.2.1 任务创建流程

1. **输入验证**（`validateInput`）：
   - 验证 Cron 表达式格式（5 字段）
   - 验证 Cron 表达式在未来一年内是否有匹配
   - 检查任务数量是否超过 `MAX_JOBS`
   - 检查 teammate 是否尝试创建 durable 任务

2. **任务生成**：
   - 生成 8 位十六进制 ID（`randomUUID().slice(0, 8)`）
   - 根据 `durable` 参数决定存储位置

3. **存储分流**：
   - `durable: false` → 调用 `addSessionCronTask()` 存入内存（`STATE.sessionCronTasks`）
   - `durable: true` → 调用 `readCronTasks()` 读取现有任务，追加后写入 `.claude/scheduled_tasks.json`

4. **启用调度器**：
   - 调用 `setScheduledTasksEnabled(true)` 启动调度循环

#### 3.2.2 任务触发流程

1. **调度器初始化**（`createCronScheduler`）：
   - 尝试获取调度器锁（`.claude/scheduled_tasks.lock`）
   - 使用 chokidar 监听 `scheduled_tasks.json` 文件变化
   - 启动 1 秒间隔的 `check()` 轮询

2. **任务检查**（`check()`）：
   - 检查 `isKilled()` 开关状态
   - 检查 `isLoading()` 状态（REPL 空闲时才触发）
   - 合并文件任务和内存任务进行处理

3. **下次触发时间计算**：
   - 首次见到任务：从 `lastFiredAt ?? createdAt` 计算
   - 循环任务：使用 `jitteredNextCronRunMs()` 计算带抖动的下次时间
   - 一次性任务：使用 `oneShotJitteredNextCronRunMs()` 计算带提前量的时间

4. **任务触发**：
   - 调用 `onFireTask(task)` 或 `onFire(prompt)` 回调
   - 循环任务：重新计算下次时间，更新 `lastFiredAt`
   - 一次性任务：从存储中删除
   - 过期循环任务（超过 7 天）：触发一次后删除

#### 3.2.3 任务删除流程

1. **权限验证**：
   - 检查任务是否存在
   - 检查 teammate 是否有权限删除（只能删自己的）

2. **删除执行**：
   - 先尝试从内存中删除（`removeSessionCronTasks`）
   - 如果未找到，从文件中删除（`readCronTasks` → 过滤 → `writeCronTasks`）

### 3.3 Cron 表达式解析

**解析器位置**：`src/utils/cron.ts`

**支持的语法**：
- 通配符：`*`（任意值）
- 步长：`*/N`（每 N 个单位）
- 范围：`N-M`（从 N 到 M）
- 列表：`N,M,O`（多个值）
- 范围+步长：`N-M/S`（从 N 到 M，每 S 步）

**字段范围**：
- 分钟：0-59
- 小时：0-23
- 日期：1-31
- 月份：1-12
- 星期：0-6（0=周日，7 作为 0 的别名）

**语义规则**：
- 当日期和星期都非通配时，满足任一即匹配（OR 语义）
- 所有时间基于本地时区
- DST（夏令时）处理：跳过不存在的时段，重复时段只触发一次

### 3.4 调度器锁机制

**锁文件位置**：`.claude/scheduled_tasks.lock`

**锁结构**：
```json
{
  "sessionId": "<session-uuid>",
  "pid": <process-id>,
  "acquiredAt": <timestamp>
}
```

**获取流程**（`tryAcquireSchedulerLock`）：
1. 使用 `O_EXCL` 标志尝试独占创建锁文件
2. 如果文件已存在，读取并检查：
   - 如果是自己的 session ID → 更新 PID，返回成功
   - 如果 PID 仍在运行 → 返回失败
   - 如果 PID 已死 → 删除锁文件，重试创建

**非所有者行为**：
- 每 5 秒尝试获取锁一次
- 不执行文件任务处理，只处理内存任务

### 3.5  missed tasks 处理

**场景**：Claude 未运行时错过的一次性任务。

**检测**（`findMissedTasks`）：
- 从 `createdAt` 计算的下次执行时间 < 当前时间

**处理**（初始加载时）：
1. 检测 missed tasks
2. 向用户发送通知（通过 `onFire` 回调）
3. 自动从文件中删除
4. 不自动执行，等待用户确认

---

## 4. 关键代码路径与文件引用

### 4.1 工具实现文件

| 文件 | 职责 |
|------|------|
| `src/tools/ScheduleCronTool/CronCreateTool.ts` | 创建定时任务工具 |
| `src/tools/ScheduleCronTool/CronDeleteTool.ts` | 删除定时任务工具 |
| `src/tools/ScheduleCronTool/CronListTool.ts` | 列出定时任务工具 |
| `src/tools/ScheduleCronTool/prompt.ts` | 工具描述、提示词、功能开关 |
| `src/tools/ScheduleCronTool/UI.tsx` | 工具结果渲染组件 |

### 4.2 核心工具函数

| 文件 | 职责 |
|------|------|
| `src/utils/cron.ts` | Cron 表达式解析、下次执行时间计算、人类可读格式化 |
| `src/utils/cronTasks.ts` | 任务 CRUD、文件读写、抖动计算、missed tasks 检测 |
| `src/utils/cronScheduler.ts` | 调度器核心：锁管理、文件监听、触发循环 |
| `src/utils/cronTasksLock.ts` | 调度器锁的获取与释放 |
| `src/utils/cronJitterConfig.ts` | GrowthBook 集成的抖动配置获取 |

### 4.3 状态管理

| 文件 | 职责 |
|------|------|
| `src/bootstrap/state.ts` | 全局状态：sessionCronTasks、scheduledTasksEnabled |

### 4.4 React Hook 集成

| 文件 | 职责 |
|------|------|
| `src/hooks/useScheduledTasks.ts` | REPL 模式下的调度器生命周期管理 |

### 4.5 工具注册

| 文件 | 职责 |
|------|------|
| `src/tools.ts` | 条件导入 Cron 工具（`feature('AGENT_TRIGGERS')`） |
| `src/constants/tools.ts` | 工具名称常量、teammate 允许使用的工具列表 |

### 4.6 非交互式模式集成

| 文件 | 职责 |
|------|------|
| `src/cli/print.ts` | SDK/-p 模式下的调度器初始化和事件处理 |

### 4.7 Skill 集成

| 文件 | 职责 |
|------|------|
| `src/skills/bundled/loop.ts` | `/loop` 命令实现，封装 CronCreateTool |

---

## 5. 依赖与外部交互

### 5.1 内部依赖

```
ScheduleCronTool/
  ├── prompt.ts
  │   ├── services/analytics/growthbook.js (isKairosCronEnabled, isDurableCronEnabled)
  │   └── utils/cronTasks.js (DEFAULT_CRON_JITTER_CONFIG)
  ├── CronCreateTool.ts
  │   ├── bootstrap/state.js (setScheduledTasksEnabled)
  │   ├── Tool.js (buildTool, ValidationResult)
  │   ├── utils/cron.js (cronToHuman, parseCronExpression)
  │   ├── utils/cronTasks.js (addCronTask, getCronFilePath, listAllCronTasks, nextCronRunMs)
  │   ├── utils/lazySchema.js
  │   ├── utils/semanticBoolean.js
  │   ├── utils/teammateContext.js (getTeammateContext)
  │   └── UI.tsx, prompt.ts
  ├── CronDeleteTool.ts
  │   ├── utils/cronTasks.js (getCronFilePath, listAllCronTasks, removeCronTasks)
  │   └── utils/teammateContext.js
  └── CronListTool.ts
      ├── utils/cron.js (cronToHuman)
      ├── utils/cronTasks.js (listAllCronTasks)
      ├── utils/format.js (truncate)
      └── utils/teammateContext.js
```

### 5.2 外部依赖

- **chokidar**：文件系统监听（`scheduled_tasks.json` 变化）
- **zod/v4**：输入/输出 schema 验证
- **GrowthBook**：功能开关和配置（`tengu_kairos_cron`, `tengu_kairos_cron_durable`, `tengu_kairos_cron_config`）

### 5.3 文件系统交互

| 文件路径 | 用途 |
|----------|------|
| `.claude/scheduled_tasks.json` | 持久化 durable 任务 |
| `.claude/scheduled_tasks.lock` | 调度器锁文件 |

### 5.4 数据流

```
用户输入 → CronCreateTool
    ↓
validateInput (检查 cron 有效性、任务数量限制)
    ↓
addCronTask
    ├── durable: false → STATE.sessionCronTasks (内存)
    └── durable: true → writeCronTasks → .claude/scheduled_tasks.json
    ↓
setScheduledTasksEnabled(true)
    ↓
useScheduledTasks (REPL) / print.ts (SDK)
    ↓
createCronScheduler
    ├── tryAcquireSchedulerLock → .claude/scheduled_tasks.lock
    ├── chokidar.watch → scheduled_tasks.json
    └── setInterval(check, 1000ms)
        ↓
        check() → onFireTask() → enqueuePendingNotification() / injectUserMessageToTeammate()
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 多会话竞争
- **风险**：同一项目目录下多个 Claude 会话可能同时触发同一任务
- **缓解**：调度器锁机制（`scheduled_tasks.lock`），但锁依赖 PID 检测，在容器环境可能不可靠

#### 6.1.2 任务丢失
- **风险**：进程崩溃时，session-only 任务（`durable: false`）会丢失
- **缓解**：这是设计行为，文档已说明；关键任务应使用 `durable: true`

#### 6.1.3 时间漂移
- **风险**：长时间运行的会话中，循环任务可能因抖动累积而偏离原定时间
- **缓解**：每次从 `lastFiredAt` 重新计算，而不是累加间隔

#### 6.1.4 夏令时问题
- **风险**：DST 切换时，固定时间的任务可能跳过或重复
- **缓解**：使用本地时间计算，已处理跳过和重复情况

#### 6.1.5 任务过期
- **风险**：循环任务默认 7 天后自动过期，用户可能不知情
- **缓解**：创建时已告知用户，工具提示中包含过期信息

### 6.2 边界情况

| 场景 | 行为 |
|------|------|
| Cron 表达式在未来一年无匹配 | 创建时验证失败，返回错误码 2 |
| 任务数量达到 MAX_JOBS (50) | 创建时验证失败，返回错误码 3 |
| Teammate 尝试创建 durable 任务 | 创建时验证失败，返回错误码 4 |
| Teammate 尝试删除他人任务 | 删除时验证失败，返回错误码 2 |
| 任务触发时 teammate 已退出 | 自动删除孤儿任务，记录调试日志 |
| 文件损坏或格式错误 | 静默跳过无效条目，记录调试日志 |
| 锁文件残留（PID 已死） | 自动清理并重新获取 |

### 6.3 改进建议

#### 6.3.1 可观测性
- **建议**：增加任务执行历史记录，便于调试和审计
- **实现**：在 `scheduled_tasks.json` 中增加 `fireHistory` 字段，或写入单独的日志文件

#### 6.3.2 任务编辑
- **建议**：支持修改现有任务的 cron 表达式或 prompt，而无需删除重建
- **实现**：新增 `CronUpdateTool`，或扩展 `CronCreateTool` 支持 `upsert` 模式

#### 6.3.3 任务暂停/恢复
- **建议**：支持暂停任务而不删除，后续可恢复
- **实现**：增加 `paused?: boolean` 字段，在 `check()` 中跳过暂停任务

#### 6.3.4 更细粒度的权限
- **建议**：支持任务级别的权限控制（如只读任务、可编辑任务）
- **实现**：增加 `owner` 字段和权限检查逻辑

#### 6.3.5 任务执行结果反馈
- **建议**：支持任务执行后的结果反馈（成功/失败）
- **实现**：增加回调机制，任务执行后更新任务状态

#### 6.3.6 跨平台锁机制
- **建议**：改进调度器锁，在容器/云环境中更可靠
- **实现**：使用文件锁（`flock`）替代 PID 检测，或增加心跳机制

#### 6.3.7 任务依赖
- **建议**：支持任务之间的依赖关系（A 执行成功后执行 B）
- **实现**：增加 `dependsOn` 字段和依赖解析逻辑

#### 6.3.8 测试覆盖
- **建议**：增加单元测试和集成测试
- **现状**：目前未发现针对 ScheduleCronTool 的测试文件
- **重点**：Cron 表达式解析、调度器锁竞争、任务触发时机、抖动计算

---

## 7. 附录

### 7.1 工具名称常量

```typescript
CRON_CREATE_TOOL_NAME = 'CronCreate'
CRON_DELETE_TOOL_NAME = 'CronDelete'
CRON_LIST_TOOL_NAME = 'CronList'
```

### 7.2 环境变量

| 变量名 | 作用 |
|--------|------|
| `CLAUDE_CODE_DISABLE_CRON` | 禁用整个 Cron 调度系统（覆盖 GrowthBook） |

### 7.3 GrowthBook 配置

| 配置键 | 类型 | 默认值 | 说明 |
|--------|------|--------|------|
| `tengu_kairos_cron` | boolean | true | 主开关 |
| `tengu_kairos_cron_durable` | boolean | true | 持久化任务开关 |
| `tengu_kairos_cron_config` | CronJitterConfig | 见代码 | 抖动配置 |

### 7.4 相关 Skill

- `/loop`：封装 CronCreateTool，提供简化的间隔语法（如 `5m`, `1h`）
