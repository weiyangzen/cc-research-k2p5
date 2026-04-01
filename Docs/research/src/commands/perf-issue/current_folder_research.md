# perf-issue 命令研究文档

## 1. 场景与职责

### 1.1 命令定位

`perf-issue` 是 Claude Code CLI 中的一个**内部占位命令（Stub Command）**，属于 `INTERNAL_ONLY_COMMANDS` 命令集合。该命令目前处于**完全禁用状态**，仅作为代码占位符存在，用于未来可能的性能问题报告功能。

### 1.2 使用场景

| 场景 | 说明 |
|------|------|
| **内部开发** | 仅当 `USER_TYPE=ant`（Anthropic 内部员工）时可能加载 |
| **功能占位** | 保留命令名称空间，为未来性能问题调试功能预留接口 |
| **历史兼容** | 可能曾用于内部性能问题收集，现已停用 |

### 1.3 职责范围

- **当前状态**: 无实际功能，仅返回一个禁用状态的命令对象
- **预期职责**（如启用）: 可能用于收集和报告 Claude Code 的性能问题，包括响应时间、内存使用、API 延迟等指标

---

## 2. 功能点目的

### 2.1 设计意图

根据命令名称 `perf-issue` 和其所在的 `INTERNAL_ONLY_COMMANDS` 集合，可以推断该命令的设计意图：

1. **性能问题报告**: 为 Anthropic 内部员工提供一个快速报告性能问题的通道
2. **诊断数据收集**: 可能用于收集性能诊断数据，如：
   - API 请求延迟
   - 工具执行时间
   - 内存使用情况
   - 上下文窗口使用统计
   - 渲染性能指标

3. **内部调试支持**: 帮助开发团队识别和定位性能瓶颈

### 2.2 与其他内部命令的关系

`perf-issue` 与以下内部占位命令具有相同的实现模式：

| 命令 | 文件路径 | 状态 |
|------|----------|------|
| `ant-trace` | `src/commands/ant-trace/index.js` | 禁用占位 |
| `debug-tool-call` | `src/commands/debug-tool-call/index.js` | 禁用占位 |
| `good-claude` | `src/commands/good-claude/index.js` | 禁用占位 |
| `issue` | `src/commands/issue/index.js` | 禁用占位 |
| `teleport` | `src/commands/teleport/index.js` | 禁用占位 |
| `summary` | `src/commands/summary/index.js` | 禁用占位 |
| `env` | `src/commands/env/index.js` | 禁用占位 |

这些命令都遵循相同的模式：导出 `isEnabled: () => false` 的 stub 对象，保留在代码库中但完全禁用。

---

## 3. 具体技术实现

### 3.1 命令定义

**文件**: `src/commands/perf-issue/index.js`

```javascript
export default { isEnabled: () => false, isHidden: true, name: 'stub' };
```

### 3.2 数据结构分析

命令对象包含以下属性：

| 属性 | 值 | 说明 |
|------|-----|------|
| `isEnabled` | `() => false` | 恒返回 false，命令始终禁用 |
| `isHidden` | `true` | 在帮助和自动补全中隐藏 |
| `name` | `'stub'` | 占位名称，非实际命令名 |

### 3.3 命令类型推断

根据 `src/types/command.ts` 中的类型定义，该命令对象不完全符合任何标准命令类型：

- 不是完整的 `PromptCommand`（缺少 `type`, `progressMessage`, `contentLength`, `source`, `getPromptForCommand`）
- 不是完整的 `LocalCommand`（缺少 `type`, `supportsNonInteractive`, `load`）
- 不是完整的 `LocalJSXCommand`（缺少 `type`, `load`）

这是一个**最小化的命令占位对象**，仅用于满足模块导出的语法要求，实际不会被命令系统使用。

### 3.4 命令注册流程

```
src/commands/perf-issue/index.js
    ↓ 导出默认对象
src/commands.ts
    ↓ import perfIssue from './commands/perf-issue/index.js'
    ↓ INTERNAL_ONLY_COMMANDS = [..., perfIssue, ...]
    ↓ 条件展开: ...(process.env.USER_TYPE === 'ant' && !process.env.IS_DEMO ? INTERNAL_ONLY_COMMANDS : [])
    ↓ 即使展开，也会被 isCommandEnabled() 过滤（isEnabled() 返回 false）
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件清单

| 文件路径 | 类型 | 说明 |
|----------|------|------|
| `src/commands/perf-issue/index.js` | 命令实现 | 占位实现，导出禁用状态的对象 |
| `src/commands.ts` | 命令注册中心 | 导入 perf-issue 并加入 INTERNAL_ONLY_COMMANDS |
| `src/types/command.ts` | 类型定义 | 命令类型系统定义 |

### 4.2 代码引用链

#### 4.2.1 命令定义（`src/commands/perf-issue/index.js`）

```javascript
// 第 1 行
export default { isEnabled: () => false, isHidden: true, name: 'stub' };
```

#### 4.2.2 命令导入（`src/commands.ts`）

```typescript
// 第 148 行
import perfIssue from './commands/perf-issue/index.js'
```

#### 4.2.3 INTERNAL_ONLY_COMMANDS 数组（`src/commands.ts` 第 225-254 行）

```typescript
export const INTERNAL_ONLY_COMMANDS = [
  backfillSessions,
  breakCache,
  bughunter,
  commit,
  commitPushPr,
  ctx_viz,
  goodClaude,
  issue,
  initVerifiers,
  ...(forceSnip ? [forceSnip] : []),
  mockLimits,
  bridgeKick,
  version,
  ...(ultraplan ? [ultraplan] : []),
  ...(subscribePr ? [subscribePr] : []),
  resetLimits,
  resetLimitsNonInteractive,
  onboarding,
  share,
  summary,
  teleport,
  antTrace,
  perfIssue,  // ← 第 248 行
  env,
  oauthRefresh,
  debugToolCall,
  agentsPlatform,
  autofixPr,
].filter(Boolean)
```

#### 4.2.4 条件暴露（`src/commands.ts` 第 343-345 行）

```typescript
...(process.env.USER_TYPE === 'ant' && !process.env.IS_DEMO
  ? INTERNAL_ONLY_COMMANDS
  : []),
```

### 4.3 命令过滤机制

即使 `INTERNAL_ONLY_COMMANDS` 被展开，命令还会经过多层过滤：

```typescript
// src/commands.ts 第 483-485 行
const baseCommands = allCommands.filter(
  _ => meetsAvailabilityRequirement(_) && isCommandEnabled(_),
)

// src/types/command.ts 第 214-216 行
export function isCommandEnabled(cmd: CommandBase): boolean {
  return cmd.isEnabled?.() ?? true
}
```

由于 `perfIssue.isEnabled()` 恒返回 `false`，该命令永远不会被实际启用。

---

## 5. 依赖与外部交互

### 5.1 依赖分析

`perf-issue` 命令实现**零依赖**：

- 无外部模块导入
- 无运行时依赖
- 无类型依赖

### 5.2 被依赖分析

| 依赖方 | 文件 | 使用方式 |
|--------|------|----------|
| 命令系统 | `src/commands.ts` | 导入并加入 INTERNAL_ONLY_COMMANDS |
| 帮助系统 | `src/components/HelpV2/HelpV2.tsx` | 间接通过 INTERNAL_ONLY_COMMANDS 引用（未实际使用） |

### 5.3 环境变量依赖

| 环境变量 | 作用 |
|----------|------|
| `USER_TYPE` | 必须为 `'ant'` 才会暴露 INTERNAL_ONLY_COMMANDS |
| `IS_DEMO` | 如果设置，即使 `USER_TYPE='ant'` 也不会暴露 |

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 代码维护风险

- **死代码积累**: 多个 stub 命令（`ant-trace`, `debug-tool-call`, `good-claude`, `issue`, `perf-issue`, `teleport`, `summary`, `env`, `oauth-refresh`）保持相同的占位实现，增加维护负担
- **命名空间占用**: 保留的命令名称可能与新功能冲突
- **混淆风险**: 新开发者可能误以为这些命令有实际功能

#### 6.1.2 类型安全风险

stub 命令对象不完全符合 `Command` 类型定义，虽然 TypeScript 可能接受（因为对象可以有多余属性），但存在类型不匹配风险：

```typescript
// 实际导出的对象缺少 Command 类型要求的必需属性
{ isEnabled: () => false, isHidden: true, name: 'stub' }
// 缺少: type, description, 以及 type 对应的特定属性
```

### 6.2 边界情况

1. **USER_TYPE=ant 环境**: 即使内部员工构建，命令也不会启用（`isEnabled() => false`）
2. **IS_DEMO 环境**: 演示模式下命令被屏蔽
3. **命令查找**: 用户输入 `/perf-issue` 会返回"命令未找到"
4. **帮助系统**: 命令不会出现在帮助文档中（`isHidden: true`）

### 6.3 改进建议

#### 6.3.1 方案 A: 彻底移除（推荐）

如果该功能已废弃且无恢复计划：

```bash
# 删除目录
rm -rf src/commands/perf-issue/

# 从 src/commands.ts 移除:
# - 第 148 行: import perfIssue from './commands/perf-issue/index.js'
# - 第 248 行: perfIssue,（INTERNAL_ONLY_COMMANDS 数组中）
```

#### 6.3.2 方案 B: 实现实际功能

如果性能问题报告功能有需求：

1. 设计完整的命令实现，包括：
   - 收集性能指标（API 延迟、内存使用、工具执行时间）
   - 生成性能报告
   - 提供提交到内部系统的接口

2. 参考其他实际命令的实现模式（如 `src/commands/feedback/`）

3. 添加适当的类型定义和测试

#### 6.3.3 方案 C: 添加文档说明

在 stub 文件中添加注释说明：

```javascript
/**
 * perf-issue 命令 - 当前为占位实现
 * 
 * 历史用途: 用于内部性能问题报告（已停用）
 * 当前状态: 完全禁用，保留用于未来功能扩展
 * 
 * 如需启用，需要:
 * 1. 实现完整的命令逻辑
 * 2. 更新 isEnabled 条件
 * 3. 添加类型定义
 * 4. 添加测试
 */
export default { isEnabled: () => false, isHidden: true, name: 'stub' };
```

#### 6.3.4 方案 D: 统一占位命令管理

考虑将所有 stub 命令统一管理：

```typescript
// src/commands/stubs.ts
export const createStubCommand = (name: string): Command => ({
  type: 'prompt',
  name,
  description: `[Internal] ${name} command (disabled)`,
  isEnabled: () => false,
  isHidden: true,
  source: 'builtin',
  progressMessage: '',
  contentLength: 0,
  async getPromptForCommand() {
    throw new Error(`${name} is not implemented`)
  },
})

export const perfIssue = createStubCommand('perf-issue')
export const antTrace = createStubCommand('ant-trace')
// ... 其他 stub 命令
```

### 6.4 相关代码清理建议

`src/components/HelpV2/HelpV2.tsx` 中导入的 `INTERNAL_ONLY_COMMANDS` 未被实际使用（代码中 `antOnlyCommands` 被硬编码为空数组），建议清理：

```typescript
// 当前（第 5 行）
import { builtInCommandNames, type Command, type CommandResultDisplay, INTERNAL_ONLY_COMMANDS } from '../../commands.js';

// 建议移除: INTERNAL_ONLY_COMMANDS
import { builtInCommandNames, type Command, type CommandResultDisplay } from '../../commands.js';
```

---

## 7. 总结

`perf-issue` 命令是一个**完全禁用的内部占位命令**，当前实现仅为满足模块导出要求的最小化对象。该命令：

1. **无实际功能**: 仅导出 `{ isEnabled: () => false, isHidden: true, name: 'stub' }`
2. **对普通用户不可见**: 需要 `USER_TYPE=ant` 才可能暴露，且即使暴露也因 `isEnabled()` 返回 false 而被过滤
3. **类型不完整**: 不完全符合 `Command` 类型定义
4. **维护负担**: 作为死代码存在于代码库中

建议根据产品规划选择彻底移除或实现实际功能。
