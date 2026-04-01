# ctx_viz 命令深度研究文档

## 概述

`ctx_viz` 是 Claude Code 内部命令系统中的一个**占位符/存根命令（Stub Command）**，用于上下文可视化（Context Visualization）功能。该命令当前处于**完全禁用**状态，仅作为内部开发保留的接口存在，属于 `INTERNAL_ONLY_COMMANDS` 集合的一部分。

---

## 场景与职责

### 设计目标

`ctx_viz` 命令的设计目标是为 Claude Code 提供一个**独立的上下文可视化界面**，允许用户以图形化或增强方式查看当前会话的上下文使用情况。与现有的 `/context` 命令相比，`ctx_viz` 可能计划提供更丰富的可视化功能或不同的交互模式。

### 当前状态

| 属性 | 值 |
|------|-----|
| **启用状态** | 完全禁用 (`isEnabled: () => false`) |
| **可见性** | 隐藏 (`isHidden: true`) |
| **命令名称** | `stub`（占位符名称） |
| **实现类型** | 存根/占位符 |
| **用户访问** | 仅内部用户 (`USER_TYPE === 'ant'`) |

### 与 `/context` 命令的关系

| 特性 | `/context` | `/ctx_viz` |
|------|-----------|------------|
| 状态 | 活跃可用 | 完全禁用 |
| 类型 | `local-jsx` / `local` | 未定义（存根） |
| 功能 | 完整的上下文可视化 | 无实际功能 |
| 可见性 | 所有用户 | 仅内部用户 |
| 实现文件 | `context.tsx`, `context-noninteractive.ts` | `index.js` (单行存根) |

---

## 功能点目的

### 1. 占位符功能

`ctx_viz` 目前作为上下文可视化功能的**占位符**存在，可能用于：
- 未来扩展更高级的上下文可视化功能
- 实验性的可视化界面开发
- 替代或补充现有 `/context` 命令的新接口

### 2. 内部命令集合成员

`ctx_viz` 被明确归类为 **INTERNAL_ONLY_COMMANDS**，这意味着：
- 仅对 `USER_TYPE === 'ant'` 的内部用户可见
- 不会出现在外部构建版本中
- 不参与常规命令注册流程

---

## 具体技术实现

### 文件结构

```
src/commands/ctx_viz/
└── index.js          # 单一存根文件 (73 字节)
```

### 核心代码实现

```javascript
// src/commands/ctx_viz/index.js
export default { isEnabled: () => false, isHidden: true, name: 'stub' };
```

### 实现分析

| 属性 | 实现 | 说明 |
|------|------|------|
| `isEnabled` | `() => false` | 函数始终返回 `false`，命令完全禁用 |
| `isHidden` | `true` | 命令在帮助和自动补全中隐藏 |
| `name` | `'stub'` | 占位符名称，非实际命令名 |

**注意**：该存根对象**未完整实现** `Command` 类型接口：
- 缺少 `type` 属性（应为 `'local'`、`'local-jsx'` 或 `'prompt'`）
- 缺少 `description` 属性
- 缺少 `load()` 方法（对于 `local`/`local-jsx` 类型是必需的）
- 缺少 `getPromptForCommand()` 方法（对于 `prompt` 类型是必需的）

---

## 关键代码路径与文件引用

### 注册路径

```
src/commands.ts:20
    import ctx_viz from './commands/ctx_viz/index.js'
    ↓
src/commands.ts:225-254
    export const INTERNAL_ONLY_COMMANDS = [
      ...
      ctx_viz,    // 第231行加入内部命令集合
      ...
    ]
    ↓
src/commands.ts:343-345
    ...(process.env.USER_TYPE === 'ant' && !process.env.IS_DEMO
      ? INTERNAL_ONLY_COMMANDS
      : []),
```

### 文件引用表

| 文件路径 | 行号 | 引用类型 | 说明 |
|----------|------|----------|------|
| `src/commands.ts` | 20 | `import` | 导入存根命令 |
| `src/commands.ts` | 231 | 数组元素 | 加入内部命令列表 |
| `src/utils/claudemd.ts` | 1140 | 注释引用 | 提及 `/context viz` 作为上下文构建器的过滤目标 |

### 相关可视化实现（对比参考）

虽然 `ctx_viz` 本身无实现，但相关的上下文可视化功能由以下模块实现：

```
src/commands/context/           # 活跃的 /context 命令
├── index.ts                    # 命令定义与导出
├── context.tsx                 # 交互式 TUI 实现 (Ink/React)
└── context-noninteractive.ts   # 非交互式输出实现

src/utils/analyzeContext.ts     # 上下文分析工具函数
src/utils/claudemd.ts           # 内存文件处理（含 filterInjectedMemoryFiles）
```

---

## 依赖与外部交互

### 直接依赖

`ctx_viz/index.js` 无任何外部依赖：
- 无 `import` 语句
- 无运行时依赖
- 无类型定义

### 间接依赖（通过 commands.ts）

```
src/commands.ts
├── types/command.ts            # Command 类型定义
└── 内部命令注册系统
```

### 上下文可视化功能依赖（参考）

若未来激活 `ctx_viz`，可能需要依赖：

| 模块 | 路径 | 用途 |
|------|------|------|
| `analyzeContextUsage` | `src/utils/analyzeContext.ts` | 上下文使用分析 |
| `microcompactMessages` | `src/services/compact/microCompact.ts` | 消息微压缩 |
| `getMemoryFiles` | `src/utils/claudemd.ts` | 内存文件获取 |
| `filterInjectedMemoryFiles` | `src/utils/claudemd.ts` | 过滤注入的内存文件 |

### 功能对比架构

```
┌─────────────────────────────────────────────────────────────┐
│                    上下文可视化功能                          │
├─────────────────────────────────────────────────────────────┤
│  活跃功能              │  禁用/占位功能                      │
│  ─────────            │  ─────────────                      │
│  /context             │  /ctx_viz (存根)                    │
│  ├─ context.tsx       │  └─ index.js (stub)                 │
│  ├─ context-noninteractive.ts                               │
│  └─ index.ts                                               │
└─────────────────────────────────────────────────────────────┘
```

---

## 风险、边界与改进建议

### 当前风险

1. **代码债务**
   - 存根代码无实际功能，增加维护负担
   - 名称 `ctx_viz` 与 `/context` 功能重叠，可能造成混淆

2. **命名不一致**
   - 文件路径使用 `ctx_viz`（下划线）
   - 而注释中提及 `/context viz`（空格分隔）
   - 命令系统通常使用 `-` 或 `_` 分隔，但 `ctx_viz` 未遵循 `/` 前缀约定

3. **类型安全**
   - 存根对象未显式声明类型，依赖 TypeScript 推断
   - 缺少必需的 `Command` 接口属性

### 边界情况

| 场景 | 行为 |
|------|------|
| 非 ant 用户 | 命令不可见（被 `INTERNAL_ONLY_COMMANDS` 过滤） |
| ant 用户 | 命令可见但禁用（`isEnabled: () => false`） |
| 帮助系统 | 命令被隐藏（`isHidden: true`） |
| 自动补全 | 命令不会出现 |

### 改进建议

#### 短期（代码质量）

1. **添加类型声明**
   为存根添加显式类型以避免类型推断问题：
   ```typescript
   import type { Command } from '../../types/command.js';
   
   const ctx_viz: Command = {
     name: 'ctx_viz',
     isEnabled: () => false,
     isHidden: true,
     description: 'Context visualization (placeholder)',
     type: 'local',
     supportsNonInteractive: true,
     load: async () => ({ call: async () => ({ type: 'skip' }) }),
   };
   
   export default ctx_viz;
   ```

2. **添加注释说明**
   在文件中添加 JSDoc 注释，说明该命令的用途和状态：
   ```javascript
   /**
    * @deprecated Placeholder for future context visualization features.
    * Currently disabled. Use /context command instead.
    */
   ```

#### 中期（架构）

3. **功能合并或删除决策**
   - 若 `ctx_viz` 计划的功能已合并到 `/context`，应删除该存根
   - 若计划独立发展，应明确功能差异并实现基础框架

4. **命名规范化**
   - 考虑统一为 `/context-viz` 或 `/context:viz` 格式
   - 与现有 `/context` 命令保持命名一致性

#### 长期（功能）

5. **功能实现规划**
   若决定保留并激活该命令，建议功能包括：
   - 图形化上下文使用热力图
   - 交互式上下文项管理
   - 与 `/context` 命令的差异化功能（如时间线视图、依赖图等）

---

## 附录

### 命令类型定义参考

```typescript
// src/types/command.ts
export type Command = CommandBase &
  (PromptCommand | LocalCommand | LocalJSXCommand)

type LocalCommand = {
  type: 'local'
  supportsNonInteractive: boolean
  load: () => Promise<LocalCommandModule>
}

type LocalJSXCommand = {
  type: 'local-jsx'
  load: () => Promise<LocalJSXCommandModule>
}

type PromptCommand = {
  type: 'prompt'
  progressMessage: string
  contentLength: number
  getPromptForCommand(args: string, context: ToolUseContext): Promise<ContentBlockParam[]>
}
```

### 命令注册代码（commands.ts）

```typescript
// 导入
import ctx_viz from './commands/ctx_viz/index.js'

// 内部命令集合定义
export const INTERNAL_ONLY_COMMANDS = [
  backfillSessions,
  breakCache,
  bughunter,
  commit,
  commitPushPr,
  ctx_viz,           // ← 此处注册
  goodClaude,
  issue,
  initVerifiers,
  ...
]

// 条件注册（仅 ant 用户）
...(process.env.USER_TYPE === 'ant' && !process.env.IS_DEMO
  ? INTERNAL_ONLY_COMMANDS
  : []),
```

### 相关注释引用（claudemd.ts）

```typescript
/**
 * When tengu_moth_copse is on, the findRelevantMemories prefetch surfaces
 * memory files via attachments, so the MEMORY.md index is no longer injected
 * into the system prompt. Callsites that care about "what's actually in
 * context" (context builder, /context viz) should filter through this.
 */
export function filterInjectedMemoryFiles(
  files: MemoryFileInfo[],
): MemoryFileInfo[] {
  const skipMemoryIndex = getFeatureValue_CACHED_MAY_BE_STALE(
    'tengu_moth_copse',
    false,
  )
  if (!skipMemoryIndex) return files
  return files.filter(f => f.type !== 'AutoMem' && f.type !== 'TeamMem')
}
```

---

## 研究结论

`ctx_viz` 是一个**完全禁用的占位符命令**，当前无实际功能，仅作为内部开发保留的接口存在。其设计目标可能是提供独立的上下文可视化功能，但该功能已被整合到活跃的 `/context` 命令中。

**建议行动**：
1. 若短期内无激活计划，建议添加明确注释说明状态
2. 考虑删除该存根，减少代码债务
3. 若计划未来使用，应完善类型定义并添加最小功能框架
