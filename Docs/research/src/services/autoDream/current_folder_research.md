# 研究文档：src/services/autoDream

> 研究范围：代码、配置、测试、脚本及必要实现上下文  
> 生成时间：2026-04-01  
> 执行器：kimi (k2p5)

---

## 一、场景与职责

`src/services/autoDream/` 是 **Claude Code 的自动记忆整理（Auto-Dream / Background Memory Consolidation）服务**。其核心职责是在后台周期性地触发一个"梦境"子代理，对项目相关的持久化记忆文件进行回顾、合并、更新与索引修剪，从而将分散在多日多会话中的临时信号沉淀为结构化的长期记忆。

### 1.1 业务定位
- **非阻塞后台任务**：在用户主会话的每个 turn 结束后通过 `stopHooks` 以 fire-and-forget 方式触发，不影响主交互流。
- **与 `extractMemories` 互补**：
  - `extractMemories` 在**每次 turn 结束**时提取当前会话的离散记忆片段（逐条写入）。
  - `autoDream` 在**跨会话积累到一定阈值**时进行宏观整理（合并重复、修正矛盾、更新索引）。
- **与 KAIROS 模式的区分**：当 `getKairosActive()` 为 true 时，autoDream 被禁用，因为 KAIROS 使用基于磁盘 skill 的 `/dream` 整理路径。

### 1.2 目录内文件职责

| 文件 | 职责 |
|------|------|
| `autoDream.ts` | 主控逻辑：阈值判断、锁获取、forked agent 调度、结果处理、异常回滚 |
| `config.ts` | 叶子配置模块：暴露 `isAutoDreamEnabled()`，供 UI 轻量读取 |
| `consolidationLock.ts` | 基于文件 mtime + PID 的分布式锁，控制整理频率并防止多进程并发 |
| `consolidationPrompt.ts` | 构建发送给 forked agent 的 `/dream` 系统提示词 |

---

## 二、功能点目的

### 2.1 自动触发门控（Gating）
为了避免无意义的资源消耗，autoDream 设置了多层由便宜到昂贵的门控：

1. **功能总开关**：`isAutoDreamEnabled()`（用户设置 `autoDreamEnabled` 或 GrowthBook `tengu_onyx_plover`）。
2. **前置依赖开关**：`isAutoMemoryEnabled()`（`CLAUDE_CODE_DISABLE_AUTO_MEMORY`、 `--bare` 模式、settings.json 等）。
3. **模式排除**：KAIROS 活跃态、Remote 模式、子代理（`agentId` 存在）均跳过。
4. **时间门**：距上次整理时间 `>= minHours`（默认 24h，GB 配置 `tengu_onyx_plover.minHours`）。
5. **扫描节流门（Scan Throttle）**：时间门通过后，若距上次扫描不足 10 分钟则跳过，防止每 turn 重复扫描文件系统。
6. **会话门**：自上次整理以来新增（且非当前会话）的会话数 `>= minSessions`（默认 5，GB 配置 `tengu_onyx_plover.minSessions`）。
7. **锁门**：通过 `.consolidate-lock` 文件确保无其他进程正在执行整理。

### 2.2 后台子代理执行整理
一旦所有门控通过，服务会：
- 注册一个 `DreamTask` 到全局任务系统（用户可在 Footer / Shift+Down 看到进度）。
- 使用 `runForkedAgent` 启动一个与主会话**共享 prompt cache** 的隔离子代理。
- 子代理收到专门的 4 阶段提示词（Orient → Gather → Consolidate → Prune and Index）。
- 子代理的**工具权限被严格沙箱化**：只允许读取类工具 + 在 auto-memory 目录内的文件编辑。

### 2.3 结果反馈与状态管理
- **成功**：更新 `DreamTask` 为 `completed`，并向主会话追加一条系统消息（如 "Improved N memories"）。
- **失败 / 用户 Kill**：回滚锁文件的 mtime，使时间门在下次重新通过（配合扫描节流作为退避）。
- **遥测**：通过 `logEvent` 发送 `tengu_auto_dream_fired`、`tengu_auto_dream_completed`、`tengu_auto_dream_failed` 等事件。

---

## 三、具体技术实现

### 3.1 关键流程：单次 autoDream 执行时序

```
[主会话 turn 结束]
    ↓
handleStopHooks (src/query/stopHooks.ts:154-156)
    ↓
executeAutoDream (src/services/autoDream/autoDream.ts:319-324)
    ↓
runner (closure-scoped, initAutoDream 中定义)
    ↓
1) isGateOpen() — 排除 KAIROS / Remote / autoMemory 关闭 / autoDream 关闭
2) readLastConsolidatedAt() — stat .consolidate-lock 得 mtime
3) 时间门检查 — hoursSince >= cfg.minHours
4) 扫描节流 — SESSION_SCAN_INTERVAL_MS (10min)
5) listSessionsTouchedSince(lastAt) — 扫描 transcript 目录得新增会话列表
6) 会话门检查 — 过滤当前会话后数量 >= cfg.minSessions
7) tryAcquireConsolidationLock() — PID 竞争锁
    ↓
registerDreamTask() — 向 AppState 注册 running 任务
    ↓
runForkedAgent({
    promptMessages: [buildConsolidationPrompt(...)],
    canUseTool: createAutoMemCanUseTool(memoryRoot),
    querySource: 'auto_dream',
    forkLabel: 'auto_dream',
    skipTranscript: true,
    onMessage: makeDreamProgressWatcher(...),
})
    ↓
子代理执行整理（多轮 tool_use）
    ↓
completeDreamTask() / failDreamTask()
    ↓
成功：appendSystemMessage(createMemorySavedMessage(..., verb: 'Improved'))
失败：rollbackConsolidationLock(priorMtime)
```

### 3.2 数据结构

#### 3.2.1 配置结构（closure 内）
```ts
type AutoDreamConfig = {
  minHours: number    // 默认 24
  minSessions: number // 默认 5
}
```
配置来源为 GrowthBook feature `tengu_onyx_plover`，带有防御性类型校验（防止缓存返回错误类型）。

#### 3.2.2 锁文件语义（`.consolidate-lock`）
- **位置**：`join(getAutoMemPath(), '.consolidate-lock')`，与记忆目录同根，确保按项目隔离。
- **mtime**：语义上等于 `lastConsolidatedAt`（上次成功整理的时间戳，毫秒级）。
- **内容**：当前持有进程的 PID（字符串形式）。
- **过期回收**：若锁文件 mtime 距现在超过 `HOLDER_STALE_MS`（1 小时），或 PID 已死亡，则允许新进程 reclaim。

#### 3.2.3 DreamTask 状态
```ts
export type DreamTaskState = TaskStateBase & {
  type: 'dream'
  phase: 'starting' | 'updating'
  sessionsReviewing: number
  filesTouched: string[]      // 从 Edit/Write tool_use 中观察到的路径（不完整）
  turns: DreamTurn[]          // { text, toolUseCount }
  abortController?: AbortController
  priorMtime: number          // 用于 kill/失败时回滚锁
}
```

### 3.3 协议与命令

#### 3.3.1 Forked Agent 参数协议
autoDream 使用 `runForkedAgent`（`src/utils/forkedAgent.ts`）启动子代理，关键参数：

| 参数 | 值 | 说明 |
|------|-----|------|
| `cacheSafeParams` | `createCacheSafeParams(context)` | 与主会话共享 system prompt、tools、model 等，保证 prompt cache hit |
| `canUseTool` | `createAutoMemCanUseTool(memoryRoot)` | 沙箱权限函数 |
| `querySource` | `'auto_dream'` | 用于追踪与计费分类 |
| `forkLabel` | `'auto_dream'` | 日志与遥测标签 |
| `skipTranscript` | `true` | 不写入 sidechain transcript，避免与主线程竞态 |
| `overrides.abortController` | 新建 `AbortController` | 支持用户从 UI kill 任务 |
| `onMessage` | `makeDreamProgressWatcher` | 实时收集 assistant turn 中的文本与 Edit/Write 路径 |

#### 3.3.2 工具权限沙箱（`createAutoMemCanUseTool`）
该函数定义于 `src/services/extractMemories/extractMemories.ts:171`，被 autoDream 复用：

- **Allow**：`REPLTool`（内部会再次路由到以下检查）、`FileReadTool`、`GrepTool`、`GlobTool`。
- **Allow（只读）**：`BashTool` 但仅当 `tool.isReadOnly(parsed.data)` 为 true（如 `ls`, `find`, `grep`, `cat`, `stat`, `wc`, `head`, `tail` 等）。
- **Allow（受限写）**：`FileEditTool` / `FileWriteTool` 仅当 `file_path` 位于 `getAutoMemPath()` 目录下。
- **Deny**：其他所有工具，返回明确拒绝消息。

#### 3.3.3 整理提示词结构（`buildConsolidationPrompt`）
提示词引导子代理完成 4 个阶段：

1. **Orient**：`ls` 记忆目录，阅读 `MEMORY.md` 索引，了解现有主题文件。
2. **Gather recent signal**：优先阅读 `logs/YYYY/MM/YYYY-MM-DD.md`（KAIROS 助理模式的每日日志），其次检查现有记忆是否与当前代码库矛盾，必要时用 `grep` 在 transcript JSONL 中搜索特定上下文。
3. **Consolidate**：将值得记忆的内容写入/更新到记忆目录顶层文件；合并重复、删除矛盾、将相对日期转为绝对日期。
4. **Prune and index**：更新 `MEMORY.md`，保持其不超过 200 行 / ~25KB；每行应为一行索引条目（`- [Title](file.md) — one-line hook`），不直接写入记忆内容。

提示词末尾会动态注入 `extra` 上下文，包含：
- 工具约束声明（Bash 只读）。
- 自上次整理以来的会话 ID 列表（用于提示子代理回顾范围）。

---

## 四、关键代码路径与文件引用

### 4.1 本目录核心文件

| 文件路径 | 关键导出 / 函数 | 行号参考 |
|----------|----------------|----------|
| `src/services/autoDream/autoDream.ts` | `initAutoDream()`, `executeAutoDream()` | L122, L319 |
| `src/services/autoDream/autoDream.ts` | `getConfig()` — GB 配置读取与防御性校验 | L73 |
| `src/services/autoDream/autoDream.ts` | `isGateOpen()` — 总开关与模式排除 | L95 |
| `src/services/autoDream/autoDream.ts` | `runner` closure — 完整门控与执行流程 | L125-272 |
| `src/services/autoDream/autoDream.ts` | `makeDreamProgressWatcher()` — 消息观察器 | L281-313 |
| `src/services/autoDream/config.ts` | `isAutoDreamEnabled()` | L13 |
| `src/services/autoDream/consolidationLock.ts` | `readLastConsolidatedAt()` | L29 |
| `src/services/autoDream/consolidationLock.ts` | `tryAcquireConsolidationLock()` | L46 |
| `src/services/autoDream/consolidationLock.ts` | `rollbackConsolidationLock()` | L91 |
| `src/services/autoDream/consolidationLock.ts` | `listSessionsTouchedSince()` | L118 |
| `src/services/autoDream/consolidationLock.ts` | `recordConsolidation()` — 手动 /dream 调用 | L130 |
| `src/services/autoDream/consolidationPrompt.ts` | `buildConsolidationPrompt()` | L10 |

### 4.2 直接调用方（上游）

| 文件路径 | 调用点 | 说明 |
|----------|--------|------|
| `src/utils/backgroundHousekeeping.ts:37` | `initAutoDream()` | 应用启动时初始化 closure |
| `src/query/stopHooks.ts:52` | `import { executeAutoDream }` | 引入入口 |
| `src/query/stopHooks.ts:154-156` | `void executeAutoDream(...)` | 每 turn 结束后 fire-and-forget 触发 |

### 4.3 直接依赖（下游 / 被调用方）

| 文件路径 | 使用点 | 说明 |
|----------|--------|------|
| `src/utils/forkedAgent.ts` | `runForkedAgent`, `createCacheSafeParams` | forked agent 基础设施 |
| `src/services/extractMemories/extractMemories.ts` | `createAutoMemCanUseTool` | 共享的沙箱权限函数 |
| `src/tasks/DreamTask/DreamTask.ts` | `registerDreamTask`, `completeDreamTask`, `failDreamTask`, `addDreamTurn` | 任务注册与状态更新 |
| `src/memdir/paths.ts` | `getAutoMemPath`, `isAutoMemoryEnabled` | 记忆目录路径与总开关 |
| `src/utils/sessionStorage.ts` | `getProjectDir` | 获取当前项目 transcript 目录 |
| `src/utils/listSessionsImpl.ts` | `listCandidates` | 扫描会话文件候选列表 |
| `src/utils/genericProcessUtils.ts` | `isProcessRunning` | 锁 PID 存活检测 |
| `src/services/analytics/growthbook.ts` | `getFeatureValue_CACHED_MAY_BE_STALE` | 读取 GB 配置 |
| `src/services/analytics/index.ts` | `logEvent` | 遥测事件上报 |
| `src/utils/messages.ts` | `createUserMessage`, `createMemorySavedMessage` | 消息构造 |
| `src/bootstrap/state.ts` | `getOriginalCwd`, `getKairosActive`, `getIsRemoteMode`, `getSessionId` | 运行时状态 |

### 4.4 UI / 配置相关引用

| 文件路径 | 引用内容 | 说明 |
|----------|----------|------|
| `src/components/memory/MemoryFileSelector.tsx:14` | `isAutoDreamEnabled` | 读取初始开关状态 |
| `src/components/memory/MemoryFileSelector.tsx:15` | `readLastConsolidatedAt` | 显示上次整理时间 |
| `src/components/memory/MemoryFileSelector.tsx:222-238` | `handleToggleAutoDream` | UI 中切换设置并上报 `tengu_auto_dream_toggled` |
| `src/tools/ConfigTool/supportedSettings.ts:64-68` | `autoDreamEnabled` | 声明为受支持的 settings.json 键 |
| `src/utils/settings/types.ts:950-955` | `autoDreamEnabled: z.boolean()` | Zod 类型定义 |

### 4.5 测试情况
- **当前仓库中未找到针对 `autoDream` 的 `*.test.ts` 文件**。该模块的测试覆盖可能依赖集成测试或上游 `stopHooks`/`forkedAgent` 的测试间接覆盖。
- `initAutoDream()` 的设计（closure-scoped state 而非 module-level）明确支持在 `beforeEach` 中重新初始化以获得干净状态，说明测试友好性是被考虑过的。

---

## 五、依赖与外部交互

### 5.1 运行时依赖图（简化）

```
autoDream/
├── autoDream.ts
│   ├── ← init: backgroundHousekeeping.ts
│   ├── ← trigger: stopHooks.ts (per-turn)
│   ├── → forkedAgent.ts (runForkedAgent)
│   ├── → extractMemories.ts (createAutoMemCanUseTool)
│   ├── → DreamTask.ts (task lifecycle)
│   ├── → consolidationLock.ts (local)
│   ├── → consolidationPrompt.ts (local)
│   ├── → config.ts (local)
│   └── → memdir/paths.ts, sessionStorage.ts, listSessionsImpl.ts, analytics, messages, bootstrap/state
├── config.ts
│   └── → settings/settings.ts, analytics/growthbook.ts
├── consolidationLock.ts
│   └── → memdir/paths.ts, sessionStorage.ts, listSessionsImpl.ts, genericProcessUtils.ts
└── consolidationPrompt.ts
    └── → memdir/memdir.ts (ENTRYPOINT_NAME, MAX_ENTRYPOINT_LINES, DIR_EXISTS_GUIDANCE)
```

### 5.2 外部系统交互

| 外部系统 | 交互方式 | 说明 |
|----------|----------|------|
| **文件系统** | `fs/promises` (stat, readdir, readFile, writeFile, utimes, unlink, mkdir) | 锁文件操作、会话扫描 |
| **GrowthBook** | `getFeatureValue_CACHED_MAY_BE_STALE('tengu_onyx_plover', ...)` | 动态阈值与默认开关 |
| **Analytics** | `logEvent('tengu_auto_dream_*', ...)` | 触发、完成、失败、开关切换事件 |
| **Anthropic API** | 通过 `runForkedAgent` → `query()` | 子代理调用，共享 prompt cache |
| **任务系统（AppState）** | `registerTask`, `updateTaskState` | UI 进度展示与用户 Kill 能力 |
| **Settings.json** | `getInitialSettings().autoDreamEnabled` | 用户级持久化开关 |

---

## 六、风险、边界与改进建议

### 6.1 已知风险与边界

#### 6.1.1 锁竞争与 PID 复用
- `consolidationLock.ts` 使用 `process.kill(pid, 0)` 检测 PID 是否存活，但注释已指出：**EPERM 会被视为进程不存在**（保守策略，不会误抢活锁）。
- 然而，若旧进程在 1 小时内崩溃而 PID 被复用给另一个无关进程，`isProcessRunning` 会返回 true，导致锁被误判为仍被持有，延迟下一次整理。
- **缓解**：`HOLDER_STALE_MS = 60 * 60 * 1000`（1小时）作为硬上限，超过后无论 PID 是否存活都允许 reclaim。

#### 6.1.2 `filesTouched` 的不完整性
- `DreamTaskState.filesTouched` 仅通过正则匹配 `FileEditTool` 和 `FileWriteTool` 的 `file_path` 参数收集。
- **遗漏场景**：子代理通过 Bash 调用 `echo ... > file.md` 或 `sed -i` 等间接写操作不会被记录。
- 代码注释已明确说明这一点（"INCOMPLETE reflection"），UI 展示时应避免给用户"这就是全部改动"的错觉。

#### 6.1.3 扫描节流与失败回滚的交互
- 当 fork 失败时，会调用 `rollbackConsolidationLock(priorMtime)` 回退 mtime，使时间门重新通过。
- 但由于存在 `SESSION_SCAN_INTERVAL_MS`（10分钟）的扫描节流，下次真正重试至少要等 10 分钟，起到了自然的退避效果。
- **边界**：如果锁回滚本身也失败（如磁盘只读），日志会记录错误，但下一次触发将被延迟到 `minHours` 后（因为 mtime 未被回退）。

#### 6.1.4 会话扫描范围
- `listSessionsTouchedSince` 扫描的是 `getProjectDir(getOriginalCwd())`，即当前工作目录对应的 transcript 目录。
- 对于 git worktree，注释说明"undercounting worktree sessions is safe"，即只统计当前目录会话，不跨所有 worktree。
- 这意味着如果用户在多个 worktree 中交替工作，每个 worktree 的会话计数可能单独达不到 `minSessions`。

#### 6.1.5 配置来源的缓存陈旧性
- `getFeatureValue_CACHED_MAY_BE_STALE` 明确标注可能返回陈旧值，代码中对 `minHours` / `minSessions` 做了类型和范围的防御性校验。
- 但 `enabled` 开关在 `config.ts` 中仅做 `gb?.enabled === true` 判断，若缓存返回了错误的 `false`，用户可能在一段时间内无法触发 autoDream（直到缓存刷新）。

### 6.2 改进建议

#### 6.2.1 增加测试覆盖
- **现状**：无专门单元测试。
- **建议**：
  - 对 `consolidationLock.ts` 的锁获取/回滚/ reclaim 逻辑编写基于临时目录的单元测试。
  - 对 `autoDream.ts` 的 `runner` closure 进行 mock 测试：mock `listSessionsTouchedSince` 和 `runForkedAgent`，验证各门控组合行为。
  - 测试 `makeDreamProgressWatcher` 对复杂 message content 的解析正确性。

#### 6.2.2 提升 `filesTouched` 的完整性（可选）
- 若业务需要更准确的改动清单，可考虑：
  - 在 `createAutoMemCanUseTool` 中对 Bash 命令进行更细粒度的输出文件提取（难度高，易漏）。
  - 或在子代理完成后，对 `getAutoMemPath()` 目录做一次 `mtime` 扫描，对比整理前后的文件列表差异，作为真正的 `filesTouched`。

#### 6.2.3 遥测增强
- 当前 `tengu_auto_dream_failed` 事件无额外 payload，建议补充：
  - 失败阶段（`lock` / `fork` / `rollback`）。
  - 失败时的 `hours_since` 和 `sessions_since`，便于分析是否在高负载场景下更容易失败。

#### 6.2.4 配置热更新
- 当前 `getConfig()` 每次 turn 都读取 GB 缓存，但 `getFeatureValue_CACHED_MAY_BE_STALE` 的刷新周期由外部控制。
- 若用户通过 UI 修改了 `autoDreamEnabled`，`config.ts` 的 `isAutoDreamEnabled()` 会立即读取 `getInitialSettings()` 反映最新值，这一点已做得较好。

#### 6.2.5 文档化锁文件语义
- `.consolidate-lock` 的语义（mtime = lastConsolidatedAt，body = PID）对运维和调试很重要，但仅存在于代码注释中。
- 建议在生产运维文档中明确记录，以便排查"为什么很久没触发 autoDream"的问题。

---

## 七、附录：快速参考

### 7.1 相关环境变量
- `CLAUDE_CODE_DISABLE_AUTO_MEMORY`：设为 `1`/`true` 会关闭整个 auto-memory 体系（包括 autoDream）。
- `CLAUDE_CODE_SIMPLE`（`--bare` 模式）：同样会关闭 auto-memory。
- `CLAUDE_CODE_REMOTE` + 缺少 `CLAUDE_CODE_REMOTE_MEMORY_DIR`：在远程无持久存储时关闭。

### 7.2 GrowthBook Feature Keys
- `tengu_onyx_plover`：autoDream 的默认开关与阈值配置（`enabled`, `minHours`, `minSessions`）。

### 7.3 锁文件路径
```
<getAutoMemPath()>/.consolidate-lock
```
其中 `getAutoMemPath()` 默认解析为 `~/.claude/projects/<sanitized-git-root>/memory/`。
