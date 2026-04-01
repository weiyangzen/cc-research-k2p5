# src/commands/stats 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
`src/commands/stats` 是 Claude Code CLI 的**用户数据统计与可视化命令模块**，为用户提供个人使用情况的全面统计报告。该命令属于 `local-jsx` 类型的交互式命令，通过终端 UI 展示用户的使用数据。

### 1.2 核心职责
- **数据聚合**：从所有项目目录的会话文件中提取和聚合使用统计数据
- **可视化展示**：通过热力图、图表、表格等形式展示用户活动数据
- **性能优化**：使用磁盘缓存机制避免重复处理历史数据
- **交互体验**：支持多标签页、日期范围切换、截图分享等功能

### 1.3 使用场景
- 用户执行 `/stats` 命令查看个人使用统计
- 查看活动时间热力图（GitHub 风格）
- 分析模型使用偏好和 Token 消耗
- 追踪连续使用天数（streak）
- 生成可分享的统计截图

---

## 2. 功能点目的

### 2.1 统计维度

| 维度 | 说明 |
|------|------|
| **时间范围** | 支持 7天、30天、全部时间三种范围 |
| **会话统计** | 总会话数、总消息数、活跃天数 |
| **使用时长** | 最长会话时长、总使用时长 |
| **连续记录** | 当前连续天数、最长连续天数 |
| **模型使用** | 各模型的 Token 消耗、偏好模型 |
| **活动热力图** | GitHub 风格的每日活动可视化 |
| **工具调用** | Tool use 次数统计 |

### 2.2 特色功能

#### 2.2.1 活动热力图
- 使用 `src/utils/heatmap.ts` 生成 GitHub 风格的贡献热力图
- 基于消息数量计算活跃度等级（0-4级）
- 使用 Claude 品牌橙色（#da7756）进行着色
- 显示最近 52 周（1年）的数据

#### 2.2.2 趣味对比
- 将 Token 使用量与经典文学作品对比（如《小王子》、《1984》等）
- 将会话时长与日常活动对比（如 TED 演讲、电影时长等）
- 随机展示趣味数据点

#### 2.2.3 模型使用图表
- 使用 `asciichart` 库生成 ASCII 折线图
- 展示每日 Token 使用趋势
- 支持多模型对比（最多显示前3个模型）

#### 2.2.4 截图分享
- 支持 `Ctrl+S` 将统计内容复制到剪贴板
- 生成纯文本格式的 ANSI 着色输出

---

## 3. 具体技术实现

### 3.1 模块结构

```
src/commands/stats/
├── index.ts          # 命令定义与元数据
└── stats.tsx         # 命令实现与 UI 组件

相关依赖模块：
src/components/Stats.tsx      # 主要 UI 组件
src/utils/stats.ts            # 数据统计核心逻辑
src/utils/statsCache.ts       # 缓存管理
src/utils/heatmap.ts          # 热力图生成
src/context/stats.tsx         # 运行时统计上下文（同名不同功能）
```

### 3.2 命令定义（index.ts）

```typescript
const stats = {
  type: 'local-jsx',
  name: 'stats',
  description: 'Show your Claude Code usage statistics and activity',
  load: () => import('./stats.js'),
} satisfies Command
```

- **类型**：`local-jsx` - 本地交互式 JSX 命令
- **加载方式**：懒加载（动态导入）
- **注册位置**：`src/commands.ts` 第 187 行导入，第 301 行加入命令列表

### 3.3 命令入口（stats.tsx）

```typescript
export const call: LocalJSXCommandCall = async onDone => {
  return <Stats onClose={onDone} />;
};
```

- 接收 `onDone` 回调用于关闭命令
- 渲染 `Stats` 组件（来自 `src/components/Stats.tsx`）

### 3.4 核心数据结构

#### 3.4.1 ClaudeCodeStats（统计数据）
```typescript
type ClaudeCodeStats = {
  // 活动概览
  totalSessions: number
  totalMessages: number
  totalDays: number
  activeDays: number

  // 连续记录
  streaks: StreakInfo

  // 每日活动（用于热力图）
  dailyActivity: DailyActivity[]

  // 每日模型 Token（用于图表）
  dailyModelTokens: DailyModelTokens[]

  // 会话信息
  longestSession: SessionStats | null

  // 模型使用汇总
  modelUsage: { [modelName: string]: ModelUsage }

  // 时间统计
  firstSessionDate: string | null
  lastSessionDate: string | null
  peakActivityDay: string | null
  peakActivityHour: number | null

  // 推测节省时间（ant-only）
  totalSpeculationTimeSavedMs: number

  // Shot 统计（ant-only）
  shotDistribution?: { [shotCount: number]: number }
  oneShotRate?: number
}
```

#### 3.4.2 PersistedStatsCache（持久化缓存）
```typescript
type PersistedStatsCache = {
  version: number                    // 缓存版本（当前为 3）
  lastComputedDate: string | null    // 最后计算日期
  dailyActivity: DailyActivity[]     // 每日活动数据
  dailyModelTokens: DailyModelTokens[]
  modelUsage: { [modelName: string]: ModelUsage }
  totalSessions: number
  totalMessages: number
  longestSession: SessionStats | null
  firstSessionDate: string | null
  hourCounts: { [hour: number]: number }
  totalSpeculationTimeSavedMs: number
  shotDistribution?: { [shotCount: number]: number }
}
```

### 3.5 关键流程

#### 3.5.1 数据加载流程

```
用户执行 /stats
  └── Stats 组件挂载
       └── createAllTimeStatsPromise()
            └── aggregateClaudeCodeStatsForRange('all')
                 ├── 尝试从缓存加载历史数据
                 │    └── loadStatsCache()
                 │         └── 读取 ~/.claude/projects/stats-cache.json
                 │
                 ├── 处理今日数据（始终实时计算）
                 │    └── processSessionFiles(allSessionFiles, {fromDate: today})
                 │         ├── 获取所有会话文件路径
                 │         │    └── getAllSessionFiles()
                 │         │         ├── 扫描 ~/.claude/projects/*/ 下的 .jsonl 文件
                 │         │         └── 包含子代理会话文件
                 │         │
                 │         ├── 批量处理会话文件（每批20个）
                 │         │    ├── 读取 JSONL 文件
                 │         │    ├── 解析消息记录
                 │         │    ├── 统计 Token 使用量
                 │         │    ├── 统计工具调用次数
                 │         │    └── 计算会话时长
                 │         │
                 │         └── 返回 ProcessedStats
                 │
                 └── 合并缓存与今日数据
                      └── cacheToStats(cache, todayStats)
                           └── 计算连续天数、峰值等派生数据
```

#### 3.5.2 缓存更新流程

```
aggregateClaudeCodeStats()
  └── withStatsCacheLock(async () => {
       ├── 加载现有缓存
       │    └── loadStatsCache()
       │
       ├── 判断需要处理的数据范围
       │    ├── 无缓存 → 处理所有历史数据（到今天之前）
       │    ├── 缓存过期 → 处理新增日期范围
       │    └── 缓存最新 → 跳过处理
       │
       ├── 处理新增数据（如有）
       │    └── processSessionFiles(files, {fromDate, toDate})
       │
       ├── 合并并保存缓存
       │    └── mergeCacheWithNewStats(existingCache, newStats, yesterday)
       │         └── saveStatsCache(updatedCache)
       │              └── 原子写入（temp + rename）
       │
       └── 返回更新后的缓存
  })
```

#### 3.5.3 日期范围切换流程

```
用户按 'r' 切换日期范围
  └── StatsContent 组件状态更新
       ├── 当前范围 'all' → 切换到 '7d'
       ├── 当前范围 '7d' → 切换到 '30d'
       └── 当前范围 '30d' → 切换到 'all'
       
       对于非 'all' 范围：
       ├── 检查缓存中是否已有该范围数据
       │    └── statsCache[dateRange]
       │
       ├── 无缓存 → 异步加载
       │    └── aggregateClaudeCodeStatsForRange(range)
       │         └── processSessionFiles(files, {fromDate})
       │              └── 根据范围计算起始日期
       │                   ├── '7d' → 7天前
       │                   └── '30d' → 30天前
       │
       └── 更新 statsCache 状态
```

### 3.6 关键算法

#### 3.6.1 连续天数计算（calculateStreaks）

```typescript
function calculateStreaks(dailyActivity: DailyActivity[]): StreakInfo {
  // 当前连续天数：从今天往前数，直到遇到没有活动的日期
  let currentStreak = 0
  const checkDate = new Date(today)
  while (activeDates.has(toDateString(checkDate))) {
    currentStreak++
    checkDate.setDate(checkDate.getDate() - 1)
  }

  // 最长连续天数：遍历所有活动日期，找出最长连续区间
  let longestStreak = 0
  let tempStreak = 1
  for (let i = 1; i < sortedDates.length; i++) {
    const dayDiff = (currDate - prevDate) / (1000 * 60 * 60 * 24)
    if (dayDiff === 1) {
      tempStreak++
    } else {
      longestStreak = Math.max(longestStreak, tempStreak)
      tempStreak = 1
    }
  }
}
```

#### 3.6.2 热力图强度计算

```typescript
function calculatePercentiles(dailyActivity: DailyActivity[]): Percentiles {
  const counts = dailyActivity
    .map(a => a.messageCount)
    .filter(c => c > 0)
    .sort((a, b) => a - b)

  return {
    p25: counts[Math.floor(counts.length * 0.25)],
    p50: counts[Math.floor(counts.length * 0.50)],
    p75: counts[Math.floor(counts.length * 0.75)],
  }
}

function getIntensity(messageCount: number, percentiles: Percentiles): number {
  if (messageCount === 0) return 0
  if (messageCount >= percentiles.p75) return 4
  if (messageCount >= percentiles.p50) return 3
  if (messageCount >= percentiles.p25) return 2
  return 1
}
```

#### 3.6.3 Token 图表生成

```typescript
function generateTokenChart(
  dailyTokens: DailyModelTokens[],
  models: string[],
  terminalWidth: number
): ChartOutput {
  // 计算可用宽度（Y轴标签占7字符）
  const yAxisWidth = 7
  const chartWidth = Math.min(52, Math.max(20, terminalWidth - yAxisWidth))

  // 数据重采样：如果数据点多于宽度，取最近的数据
  // 如果数据点少于宽度，重复数据点以填充
  
  // 为每个模型准备数据序列
  const series: number[][] = []
  for (const model of models.slice(0, 3)) {  // 最多3个模型
    const data = recentData.map(day => day.tokensByModel[model] || 0)
    if (data.some(v => v > 0)) {
      series.push(data)
    }
  }

  // 使用 asciichart 生成图表
  return asciichart(series, {
    height: 8,
    colors: [theme.suggestion, theme.success, theme.warning],
  })
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件清单

| 文件路径 | 职责 | 关键导出 |
|---------|------|---------|
| `src/commands/stats/index.ts` | 命令定义 | `stats` 命令配置 |
| `src/commands/stats/stats.tsx` | 命令入口 | `call` 函数 |
| `src/components/Stats.tsx` | UI 组件 | `Stats` 组件（1228行） |
| `src/utils/stats.ts` | 统计逻辑 | `aggregateClaudeCodeStats`, `aggregateClaudeCodeStatsForRange` |
| `src/utils/statsCache.ts` | 缓存管理 | `loadStatsCache`, `saveStatsCache`, `mergeCacheWithNewStats` |
| `src/utils/heatmap.ts` | 热力图生成 | `generateHeatmap` |
| `src/utils/sessionStorage.ts` | 会话文件读取 | `getAllSessionFiles`, `getProjectsDir` |

### 4.2 关键代码路径

#### 4.2.1 命令执行路径
```
src/commands/stats/index.ts (命令定义)
  ↓ 懒加载
src/commands/stats/stats.tsx (call 函数)
  ↓ 渲染
src/components/Stats.tsx (Stats 组件)
  ↓ 数据获取
src/utils/stats.ts (aggregateClaudeCodeStatsForRange)
  ↓ 文件扫描
src/utils/sessionStorage.ts (getAllSessionFiles)
```

#### 4.2.2 数据流路径
```
会话文件 (~/.claude/projects/*/*.jsonl)
  ↓ 读取解析
src/utils/stats.ts (processSessionFiles)
  ↓ 聚合统计
src/utils/stats.ts (aggregateClaudeCodeStats)
  ↓ 缓存更新
src/utils/statsCache.ts (saveStatsCache)
  ↓ UI 展示
src/components/Stats.tsx (StatsContent 组件)
```

### 4.3 重要代码片段

#### 4.3.1 会话文件扫描（stats.ts:374-435）
```typescript
async function getAllSessionFiles(): Promise<string[]> {
  const projectsDir = getProjectsDir()
  const fs = getFsImplementation()

  // 获取所有项目目录
  const allEntries = await fs.readdir(projectsDir)
  const projectDirs = allEntries
    .filter(dirent => dirent.isDirectory())
    .map(dirent => join(projectsDir, dirent.name))

  // 并行收集所有会话文件
  const projectResults = await Promise.all(
    projectDirs.map(async projectDir => {
      // 主会话文件
      const mainFiles = entries
        .filter(dirent => dirent.isFile() && dirent.name.endsWith('.jsonl'))
        .map(dirent => join(projectDir, dirent.name))

      // 子代理会话文件
      const subagentResults = await Promise.all(
        sessionDirs.map(async sessionDir => {
          const subagentsDir = join(projectDir, sessionDir.name, 'subagents')
          // ...
        })
      )

      return [...mainFiles, ...subagentResults.flat()]
    })
  )

  return projectResults.flat()
}
```

#### 4.3.2 缓存文件路径（statsCache.ts:77-79）
```typescript
export function getStatsCachePath(): string {
  return join(getClaudeConfigHomeDir(), 'stats-cache.json')
}
// 实际路径：~/.claude/stats-cache.json
```

#### 4.3.3 原子写入（statsCache.ts:214-253）
```typescript
export async function saveStatsCache(cache: PersistedStatsCache): Promise<void> {
  const tempPath = `${cachePath}.${randomBytes(8).toString('hex')}.tmp`

  try {
    // 写入临时文件并同步
    const handle = await open(tempPath, 'w', 0o600)
    try {
      await handle.writeFile(content, { encoding: 'utf-8' })
      await handle.sync()
    } finally {
      await handle.close()
    }

    // 原子重命名
    await fs.rename(tempPath, cachePath)
  } catch (error) {
    // 清理临时文件
    try {
      await fs.unlink(tempPath)
    } catch {
      // 忽略清理错误
    }
  }
}
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖

#### 5.1.1 直接依赖模块

| 模块 | 用途 |
|------|------|
| `src/utils/stats.ts` | 核心统计逻辑 |
| `src/utils/statsCache.ts` | 缓存管理 |
| `src/utils/heatmap.ts` | 热力图生成 |
| `src/utils/sessionStorage.ts` | 会话文件读取 |
| `src/utils/format.ts` | 数字/时长格式化 |
| `src/utils/model/model.ts` | 模型名称渲染 |
| `src/utils/screenshotClipboard.ts` | 截图复制 |
| `src/utils/theme.ts` | 主题颜色 |
| `src/components/design-system/Tabs.tsx` | 标签页组件 |
| `src/components/design-system/Pane.tsx` | 面板容器 |
| `src/components/Spinner.tsx` | 加载动画 |
| `src/ink.ts` | Ink UI 组件 |

#### 5.1.2 依赖关系图

```
src/commands/stats/
  ├── index.ts
  │     └── 依赖：src/commands.js (Command 类型)
  │
  └── stats.tsx
        └── 依赖：src/components/Stats.js
              ├── 依赖：src/utils/stats.js
              │     ├── 依赖：src/utils/statsCache.js
              │     ├── 依赖：src/utils/sessionStorage.js
              │     ├── 依赖：src/utils/heatmap.js
              │     └── 依赖：src/utils/format.js
              │
              ├── 依赖：src/utils/heatmap.js
              ├── 依赖：src/utils/format.js
              ├── 依赖：src/utils/model/model.js
              ├── 依赖：src/utils/screenshotClipboard.js
              ├── 依赖：src/utils/theme.js
              ├── 依赖：src/components/design-system/Tabs.js
              ├── 依赖：src/components/design-system/Pane.js
              ├── 依赖：src/components/Spinner.js
              └── 依赖：src/ink.js
```

### 5.2 外部依赖

#### 5.2.1 NPM 包

| 包名 | 用途 |
|------|------|
| `asciichart` | 生成 ASCII 折线图 |
| `chalk` | 终端颜色输出 |
| `figures` | 终端特殊字符 |
| `strip-ansi` | 去除 ANSI 转义序列 |
| `react` | UI 框架 |

#### 5.2.2 运行时依赖

| 依赖 | 说明 |
|------|------|
| `~/.claude/projects/` | 会话文件存储目录 |
| `~/.claude/stats-cache.json` | 统计缓存文件 |
| `bun:bundle` | 特性标志检测（feature flags） |

### 5.3 与其他系统的交互

#### 5.3.1 与会话存储系统的交互
- **读取**：扫描 `~/.claude/projects/` 下的所有 `.jsonl` 会话文件
- **包含**：主会话文件 + 子代理会话文件（`subagents/agent-*.jsonl`）
- **解析**：读取 JSONL 格式，提取消息类型、时间戳、Token 使用量等

#### 5.3.2 与配置系统的交互
- **读取**：`getGlobalConfig()` 获取主题设置
- **写入**：`saveCurrentProjectConfig()` 保存会话指标（`src/context/stats.tsx`）

#### 5.3.3 与主题系统的交互
- 使用 `getTheme()` 和 `resolveThemeSetting()` 获取当前主题
- 使用 `themeColorToAnsi()` 转换主题为 ANSI 颜色码
- 热力图使用固定的 Claude 橙色（#da7756）

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 性能风险

| 风险 | 描述 | 缓解措施 |
|------|------|---------|
| **大文件处理** | 会话文件可能达到 GB 级别 | 使用 4KB 预读检查日期，大文件跳过处理 |
| **大量文件** | 长期使用可能积累大量会话文件 | 批量处理（每批20个），使用缓存避免重复处理 |
| **缓存竞争** | 并发操作可能导致缓存损坏 | 使用 `withStatsCacheLock` 互斥锁 |
| **内存占用** | 处理大量数据时可能 OOM | 限制单文件读取大小（50MB），流式处理 |

#### 6.1.2 数据准确性风险

| 风险 | 描述 | 缓解措施 |
|------|------|---------|
| **时间戳异常** | 某些会话文件可能缺少时间戳 | 跳过无效时间戳的会话 |
| **子代理重复计数** | 子代理消息可能重复统计 | 标记子代理文件，单独处理逻辑 |
| **缓存过期** | 缓存可能落后于实际数据 | 今日数据始终实时计算，历史数据使用缓存 |
| **时区问题** | 日期边界可能因时区产生偏差 | 使用 ISO 日期字符串（YYYY-MM-DD） |

#### 6.1.3 兼容性风险

| 风险 | 描述 | 缓解措施 |
|------|------|---------|
| **缓存版本变更** | 缓存结构变更可能导致不兼容 | 版本号检查（STATS_CACHE_VERSION = 3），支持迁移 |
| **特性标志** | SHOT_STATS 等功能可能不存在 | 使用 `feature()` 检查，优雅降级 |

### 6.2 边界情况

#### 6.2.1 数据边界

```typescript
// 空数据情况
if (allSessionFiles.length === 0) {
  return getEmptyStats()  // 返回全零统计
}

// 无活动记录
if (allTimeResult.type === 'empty') {
  return <Text>No stats available yet. Start using Claude Code!</Text>
}

// 单一会话
if (dailyActivity.length === 1) {
  // 连续天数计算返回 1
}
```

#### 6.2.2 文件系统边界

```typescript
// 目录不存在
if (isENOENT(e)) return []

// 文件读取失败
try {
  const entries = await readJSONLFile<Entry>(sessionFile)
} catch (error) {
  logForDebugging(`Failed to read session file: ${error}`)
  continue  // 跳过损坏文件
}
```

#### 6.2.3 并发边界

```typescript
// 缓存更新锁
let statsCacheLockPromise: Promise<void> | null = null

export async function withStatsCacheLock<T>(fn: () => Promise<T>): Promise<T> {
  while (statsCacheLockPromise) {
    await statsCacheLockPromise  // 等待现有锁释放
  }
  // 创建新锁并执行
}
```

### 6.3 改进建议

#### 6.3.1 性能优化

1. **增量更新优化**
   - 当前：每天首次访问时处理前一天数据
   - 建议：后台定期更新缓存，减少用户等待时间

2. **并行处理优化**
   - 当前：批量处理（每批20个文件）
   - 建议：使用 Worker 线程处理大文件，避免阻塞主线程

3. **缓存压缩**
   - 当前：JSON 格式存储，可能较大
   - 建议：考虑使用二进制格式或压缩

#### 6.3.2 功能增强

1. **更多统计维度**
   - 添加工具使用频率统计（按工具类型）
   - 添加文件编辑统计
   - 添加代码语言统计

2. **导出功能**
   - 支持导出为 JSON/CSV 格式
   - 支持生成 HTML 报告

3. **对比功能**
   - 支持不同时间段对比
   - 支持周/月趋势分析

#### 6.3.3 代码质量

1. **测试覆盖**
   - 当前：未发现专门的单元测试
   - 建议：添加 `stats.test.ts` 测试核心统计逻辑

2. **类型安全**
   - 当前：部分类型定义较为宽松
   - 建议：加强类型约束，使用更严格的类型检查

3. **错误处理**
   - 当前：部分错误仅记录日志
   - 建议：添加用户友好的错误提示

#### 6.3.4 架构优化

1. **缓存策略**
   - 当前：简单的时间戳判断
   - 建议：使用文件系统监听（fs.watch）实时检测变更

2. **数据分层**
   - 当前：所有数据统一处理
   - 建议：区分热数据（最近7天）和冷数据（历史）

3. **插件化**
   - 当前：统计逻辑硬编码
   - 建议：支持插件扩展统计维度

---

## 7. 附录

### 7.1 文件引用索引

| 引用路径 | 被引用位置 | 用途 |
|---------|-----------|------|
| `src/commands/stats/index.ts` | `src/commands.ts:187` | 命令注册 |
| `src/commands/stats/stats.tsx` | `src/commands/stats/index.ts:7` | 懒加载 |
| `src/components/Stats.tsx` | `src/commands/stats/stats.tsx:2` | UI 组件 |
| `src/utils/stats.ts` | `src/components/Stats.tsx:21` | 统计逻辑 |
| `src/utils/statsCache.ts` | `src/utils/stats.ts:24` | 缓存管理 |
| `src/utils/heatmap.ts` | `src/components/Stats.tsx:18` | 热力图 |

### 7.2 快捷键说明

| 快捷键 | 功能 |
|--------|------|
| `Esc` | 关闭统计面板 |
| `r` | 循环切换日期范围（all → 7d → 30d → all） |
| `Ctrl+S` | 复制统计内容到剪贴板 |
| `Tab` | 切换标签页（Overview / Models） |
| `↑/↓` | 在 Models 标签页中滚动模型列表 |

### 7.3 缓存文件格式

```json
{
  "version": 3,
  "lastComputedDate": "2026-03-30",
  "dailyActivity": [
    {"date": "2026-03-30", "messageCount": 150, "sessionCount": 3, "toolCallCount": 25}
  ],
  "dailyModelTokens": [
    {"date": "2026-03-30", "tokensByModel": {"claude-3-opus": 50000}}
  ],
  "modelUsage": {
    "claude-3-opus": {
      "inputTokens": 20000,
      "outputTokens": 30000,
      "cacheReadInputTokens": 5000,
      "cacheCreationInputTokens": 0,
      "webSearchRequests": 0,
      "costUSD": 0.5,
      "contextWindow": 200000,
      "maxOutputTokens": 4096
    }
  },
  "totalSessions": 100,
  "totalMessages": 5000,
  "longestSession": {
    "sessionId": "uuid",
    "duration": 3600000,
    "messageCount": 50,
    "timestamp": "2026-03-30T10:00:00Z"
  },
  "firstSessionDate": "2026-01-01",
  "hourCounts": {"10": 5, "14": 10},
  "totalSpeculationTimeSavedMs": 60000,
  "shotDistribution": {"1": 50, "2": 30, "3": 20}
}
```

---

*文档生成时间：2026-03-31*
*研究范围：src/commands/stats 及其直接依赖*
