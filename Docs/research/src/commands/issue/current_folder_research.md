# DIR Research: src/commands/issue

## 1. 场景与职责

`src/commands/issue` 目录下仅包含一个文件 `index.js`，它是 Claude Code CLI 中 `/issue` 命令的**占位符（stub）实现**。当前该命令被完全禁用，不再向用户暴露，但代码库中保留了大量与其相关的支撑逻辑和 UI 组件。

从历史代码痕迹来看，`/issue` 曾是一个 **ANT-ONLY 的内部调试/反馈命令**，用于让 Anthropic 内部员工（`USER_TYPE === 'ant'`）在发现模型行为异常时，快速提交包含会话上下文、API 请求记录和 Git 状态的详细问题报告。其职责可概括为：

- **模型问题收集**：当用户遇到幻觉、错误工具选择、拒绝回答等模型层问题时，提供结构化的反馈通道。
- **上下文自动附加**：自动抓取最近几次 API 请求（prompt dump）、当前会话 transcript、Git 仓库状态，减少用户手动描述的成本。
- **GitHub Issue 草稿生成**：将收集到的信息编码为 GitHub issue URL，一键在浏览器中打开草稿页。

当前该命令已被降级为 stub，其用户-facing 的反馈功能由 `/feedback` 命令和 `Feedback.tsx` 组件承接，但 `/issue` 特有的“自动抓取 API 请求 dump”能力在 `/feedback` 中并未完全继承。

---

## 2. 功能点目的

### 2.1 原始 `/issue` 命令的设计目的

根据代码库中的注释和关联模块，`/issue` 旨在解决以下痛点：

1. **模型行为难以复现**：用户口头描述“Claude 刚才选错了工具”往往缺乏足够的技术细节。`/issue` 通过自动附加 `dump-prompts` 中的最近 API 请求，让工程团队获得完整的 system prompt、tools 定义和模型响应流。
2. **反馈路径分散**：在 `/feedback` 出现之前，`/issue` 是专门针对“模型相关问题”的入口，与 `/share`（分享会话 transcript）形成互补。
3. **内部快速迭代**：该命令仅限 `ant` 用户可见，意味着它是 Anthropic 内部 dogfooding 的一部分，用于在正式发布前捕获模型回归。

### 2.2 当前状态：完全禁用的 Stub

`src/commands/issue/index.js` 的完整内容为：

```js
export default { isEnabled: () => false, isHidden: true, name: 'stub' };
```

这表示：
- `isEnabled: () => false`：无论环境变量或用户类型如何，命令永远不会被启用。
- `isHidden: true`：即使命令意外进入命令列表，也不会出现在 typeahead、help 或命令选择器中。
- `name: 'stub'`：该对象仅满足 `CommandBase` 的最小类型约束（`name` 为必填字段），但不具备任何可执行逻辑（无 `type`、`load`、`getPromptForCommand` 等）。

### 2.3 相关残留功能

虽然 `/issue` 命令本身已死，但以下功能仍明确引用或为其而设：

| 功能 | 文件 | 说明 |
|------|------|------|
| API 请求缓存 / Prompt Dump | `src/services/api/dumpPrompts.ts` | 为 `ant` 用户缓存最近 5 个 API 请求，注释写明了 “e.g., for /issue command”。 |
| 自动运行 `/issue` 通知 | `src/utils/autoRunIssue.tsx` | 当用户在反馈调查中选择 "bad" 时，可自动触发 `/issue`（当前所有分支返回 `false`）。 |
| Issue 标记横幅 | `src/components/PromptInput/IssueFlagBanner.tsx` | 在对话中检测到摩擦时提示用户使用 `/issue`（当前组件直接 `return null`）。 |
| 反馈调查集成 | `src/screens/REPL.tsx` | 处理反馈调查结果后，逻辑上可自动路由到 `/issue` 或 `/good-claude`。 |
| 系统提示推荐 | `src/constants/prompts.ts` | 系统提示明确教导 Claude：如果用户报告的是模型相关问题，推荐 `/issue`；如果是产品 bug/崩溃/性能问题，推荐 `/share`。 |
| Git 状态保留 | `src/utils/git.ts` | 专门有 “Preserved git state for issue submission” 的函数，用于收集分支、commit、remote、dirty 状态。 |

---

## 3. 具体技术实现

### 3.1 Stub 命令的数据结构

`src/commands/issue/index.js` 导出的对象属于 `CommandBase` 的最小子集（定义于 `src/types/command.ts`）：

```ts
export type CommandBase = {
  availability?: CommandAvailability[]
  description: string        // 缺失，但 stub 不进入实际使用路径
  isEnabled?: () => boolean  // () => false
  isHidden?: boolean         // true
  name: string               // 'stub'
  // ... 其他可选字段均未提供
}
```

由于 `isEnabled` 返回 `false`，在 `src/commands.ts` 的 `getCommands()` 中会被 `isCommandEnabled(_)` 过滤掉：

```ts
export function isCommandEnabled(cmd: CommandBase): boolean {
  return cmd.isEnabled?.() ?? true
}
```

因此该 stub 永远不会被加入 `REPL` 的命令列表，也不会被模型通过 `SkillTool` 调用。

### 3.2 命令注册与分发流程

在 `src/commands.ts` 中：

1. **导入**（第 7 行）：
   ```ts
   import issue from './commands/issue/index.js'
   ```

2. **内部命令列表**（第 225-254 行）：
   `issue` 被加入 `INTERNAL_ONLY_COMMANDS` 数组。该数组中的命令仅在以下条件满足时才会被暴露：
   ```ts
   process.env.USER_TYPE === 'ant' && !process.env.IS_DEMO
   ```

3. **主命令列表合并**（第 258-346 行）：
   `COMMANDS` memoized 函数返回所有内置命令，`issue` 不在其中（它只在 `INTERNAL_ONLY_COMMANDS` 中）。

4. **动态技能插入**（第 476-517 行）：
   `getCommands(cwd)` 先加载所有命令，再过滤掉 `!isCommandEnabled(_)` 的项。由于 `issue.isEnabled()` 恒为 `false`，即使 `INTERNAL_ONLY_COMMANDS` 被展开，它也会被移除。

### 3.3 原本 `/issue` 的执行路径（基于残留代码推断）

虽然原始实现文件已不可考（仓库历史被 squash 为单提交），但从周边代码可还原出大致流程：

#### A. 触发方式
- 用户手动输入 `/issue [问题描述]`
- 反馈调查自动触发（`REPL.tsx` 中 `setAutoRunIssueReason`）
- 系统提示引导用户执行 `/issue`

#### B. 数据收集
1. **Prompt Dump**：`src/services/api/dumpPrompts.ts` 通过 `createDumpPromptsFetch` 包装全局 `fetch`，在每次 API POST 请求时异步将请求体（system prompt、tools、messages）追加写入 `~/.claude/dump-prompts/<sessionId>.jsonl`。同时维护一个内存缓存 `cachedApiRequests`（最多 5 条），供 `/issue` 快速读取。
2. **Git 状态**：`src/utils/git.ts` 中的 `getGitStateForIssueSubmission()` 收集分支名、commit hash、remote URL、是否同步、是否有本地修改等。
3. **会话 Transcript**：通过当前会话的 `messages` 数组获取。
4. **环境信息**：平台、终端类型、版本号。

#### C. 报告生成与提交
- `src/components/Feedback.tsx` 中的 `createGitHubIssueUrl()` 函数展示了如何将反馈信息编码为 GitHub issue URL（带 `labels=user-reported,bug`）。
- 该函数处理 URL 长度限制（`GITHUB_URL_LIMIT`），对错误日志进行截断和敏感信息脱敏（`redactSensitiveInfo`）。
- 虽然 `Feedback.tsx` 当前服务于 `/feedback` 命令，但其代码结构和注释表明它继承了大量 `/issue` 时代的逻辑。

### 3.4 关联的 Stub 命令模式

`src/commands/issue/index.js` 并非孤例。代码库中存在大量结构完全相同的 stub 命令，它们共同构成了一套“功能开关占位符”：

```bash
$ grep -r "isEnabled: () => false, isHidden: true, name: 'stub'" src/commands/
src/commands/ant-trace/index.js
src/commands/autofix-pr/index.js
src/commands/backfill-sessions/index.js
src/commands/break-cache/index.js
src/commands/bughunter/index.js
src/commands/debug-tool-call/index.js
src/commands/env/index.js
src/commands/good-claude/index.js
src/commands/mock-limits/index.js
src/commands/oauth-refresh/index.js
src/commands/onboarding/index.js
src/commands/perf-issue/index.js
src/commands/reset-limits/index.js
src/commands/share/index.js
src/commands/summary/index.js
src/commands/teleport/index.js
src/commands/ctx_viz/index.js
```

这些 stub 的共性：
- 都曾是 ANT-ONLY 或实验性功能。
- 都被统一降级为 `{ isEnabled: () => false, isHidden: true, name: 'stub' }`。
- 都保留在 `INTERNAL_ONLY_COMMANDS` 或条件导入中，说明未来可能通过替换 stub 文件重新启用。

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件

| 文件 | 角色 |
|------|------|
| `src/commands/issue/index.js` | `/issue` 命令的当前 stub 实现。 |
| `src/commands.ts` | 命令注册中心，导入 `issue` 并将其加入 `INTERNAL_ONLY_COMMANDS`。 |
| `src/types/command.ts` | `CommandBase`、`isCommandEnabled`、`getCommandName` 等类型和工具函数定义。 |

### 4.2 支撑与残留文件

| 文件 | 角色 |
|------|------|
| `src/services/api/dumpPrompts.ts` | 为 `ant` 用户缓存 API 请求和响应流，明确为 `/issue` 提供调试数据。 |
| `src/utils/git.ts` | 提供 `getGitStateForIssueSubmission()` 等函数，保留 Git 状态用于 issue 提交。 |
| `src/utils/autoRunIssue.tsx` | 自动运行 `/issue` 的通知组件和状态判断逻辑。 |
| `src/components/PromptInput/IssueFlagBanner.tsx` | 对话中的 `/issue` 提示横幅（当前返回 `null`）。 |
| `src/components/Feedback.tsx` | 反馈/bug 报告 UI，包含生成 GitHub issue URL 的完整逻辑。 |
| `src/screens/REPL.tsx` | 集成反馈调查、auto-run `/issue`、横幅显示的主屏幕。 |
| `src/constants/prompts.ts` | 系统提示中推荐用户使用 `/issue` 或 `/share`。 |
| `src/hooks/useIssueFlagBanner.ts` | 判断何时显示 issue flag banner 的 hook（检测 `gh pr/issue` 等关键词）。 |

### 4.3 代码引用链

```
src/commands/issue/index.js
    ↑ 被导入
src/commands.ts:7
    ↑ 加入 INTERNAL_ONLY_COMMANDS
src/commands.ts:225-254
    ↑ 条件展开到 COMMANDS()
src/commands.ts:343-345
    ↑ 被 getCommands() 过滤
src/commands.ts:476-517 (isCommandEnabled)
    ↑ 用于 REPL 渲染和 SkillTool
src/screens/REPL.tsx
    ↑ 用户输入 /issue（已不可见）

[并行残留路径]
src/services/api/dumpPrompts.ts
    → 持续为 ant 用户记录 API 请求（注释说明用于 /issue）
src/utils/autoRunIssue.tsx
    → 反馈调查后可自动触发 /issue（当前全部关闭）
src/components/PromptInput/IssueFlagBanner.tsx
    → 原用于在对话中提示 /issue（当前直接 return null）
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖

- **`src/commands.ts`**：命令注册表，是 `issue` stub 的唯一直接调用方。
- **`src/types/command.ts`**：类型系统，stub 必须至少满足 `CommandBase` 的 `name` 字段约束。
- **`src/services/api/dumpPrompts.ts`**：原本 `/issue` 会依赖此模块读取 `getLastApiRequests()` 获取最近 API 请求。
- **`src/utils/git.ts`**：原本 `/issue` 会调用 `getGitStateForIssueSubmission()` 获取 Git 元数据。
- **`src/components/Feedback.tsx`**：与 `/issue` 共享 GitHub issue URL 生成逻辑。

### 5.2 外部交互

- **文件系统**：`dumpPrompts.ts` 将 prompt dump 写入 `~/.claude/dump-prompts/<sessionId>.jsonl`。
- **GitHub**：`Feedback.tsx` 中的 `createGitHubIssueUrl()` 构造指向 `GITHUB_ISSUES_REPO_URL` 的 URL，通过 `openBrowser()` 调用系统默认浏览器打开。
- **Anthropic API**：`dumpPrompts.ts` 通过包装 `fetch` 拦截所有 API 请求和响应。

### 5.3 环境变量约束

| 变量 | 影响 |
|------|------|
| `USER_TYPE === 'ant'` | `INTERNAL_ONLY_COMMANDS` 仅在此时暴露；`dumpPrompts.ts` 也仅在此时记录数据。 |
| `IS_DEMO` | 如果设置，即使 `USER_TYPE === 'ant'`，`INTERNAL_ONLY_COMMANDS` 也不会被加入。 |

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

1. **僵尸代码与维护负担**：
   `dumpPrompts.ts`、`autoRunIssue.tsx`、`IssueFlagBanner.tsx`、`useIssueFlagBanner.ts` 等模块持续存在，但服务的命令已死。这些代码增加了编译体积和认知负担，且 `dumpPrompts.ts` 仍在为所有 `ant` 用户执行文件 I/O（虽然是异步的）。

2. **系统提示误导**：
   `src/constants/prompts.ts` 中的系统提示仍然教导 Claude 向用户推荐 `/issue`。由于该命令已被禁用，如果用户尝试输入 `/issue`，CLI 会返回“命令未找到”，导致糟糕的用户体验。

3. **类型安全缺口**：
   `issue` stub 缺少 `description` 字段，而 `CommandBase` 中 `description` 是必填的。虽然 `isEnabled: () => false` 确保它不会进入任何实际使用路径，但 TypeScript 编译器目前似乎未对此报错（可能是因为 `.js` 文件绕过了类型检查，或项目配置允许）。这是一个潜在的类型不一致。

4. **历史丢失**：
   仓库 Git 历史已被 squash 为单提交（`4b9d30f asdf`），原始 `/issue` 的实现、测试和 PR 讨论均已不可追溯。如果未来需要恢复该功能，无法参考历史代码。

### 6.2 边界情况

- **命令查找**：如果用户手动输入 `/issue`，`findCommand()` 在 `src/commands.ts` 中搜索时，由于 `issue` 已被 `getCommands()` 过滤，最终会得到 `Command issue not found` 错误。
- **动态技能冲突**：如果某个插件或 bundled skill 注册了名为 `issue` 的命令，由于内置 `issue` 已被过滤，不会发生冲突；但如果 stub 被意外启用（例如某人修改了 `isEnabled` 却忘了改 `name`），则可能出现命名冲突。
- **Prompt Dump 磁盘占用**：`dumpPrompts.ts` 为每个 session 写入一个 `.jsonl` 文件，但没有清理逻辑。长期运行的 `ant` 用户可能会在 `~/.claude/dump-prompts/` 中积累大量历史文件。

### 6.3 改进建议

#### 短期（清理债务）
1. **更新系统提示**：从 `src/constants/prompts.ts` 中移除或修改推荐 `/issue` 的段落，统一引导用户使用 `/feedback` 或 `/share`。
2. **删除或注释残留 UI 组件**：
   - `src/components/PromptInput/IssueFlagBanner.tsx` 当前已是 `return null`，可考虑彻底删除。
   - `src/utils/autoRunIssue.tsx` 中所有 `shouldAutoRunIssue` 分支恒为 `false`，可考虑简化或移除。
3. **评估 `dumpPrompts.ts` 的必要性**：如果 `/issue` 已死且没有替代命令消费 prompt dump，应停止为 `ant` 用户持续写入磁盘，或至少增加自动清理策略。

#### 中期（架构整理）
4. **统一 Stub 管理**：当前 17 个 stub 命令分散在 `src/commands/*/` 中，每个都是一行相同的代码。可考虑引入一个统一的 `createStubCommand(name)` 工厂函数，或将它们合并到一个 `src/commands/stubs.ts` 中，减少目录噪音。
5. **补齐类型安全**：如果 stub 文件需要保留，应确保它们满足 `Command` 类型的最小约束（至少提供 `description` 和 `type`），或调整类型定义以允许这种占位符。

#### 长期（功能决策）
6. **决定 `/issue` 的命运**：
   - **选项 A - 彻底移除**：删除 `src/commands/issue/` 目录，从 `src/commands.ts` 和 `INTERNAL_ONLY_COMMANDS` 中移除引用，清理所有残留模块。
   - **选项 B - 恢复功能**：将 `/issue` 重新实现为一个真正的 `local-jsx` 或 `prompt` 命令，复用 `Feedback.tsx` 的 UI 和 `dumpPrompts.ts` 的数据收集能力，但明确区分 `/issue`（模型问题，带 prompt dump）和 `/feedback`（产品反馈，不带 dump）的用例。
   - **选项 C - 合并到 `/feedback`**：将 `/issue` 的能力（特别是 prompt dump 自动附加）整合进 `/feedback` 命令，然后彻底删除 `/issue` 的独立入口。

当前最务实的路径是 **选项 A 或 C**：既然 `/issue` 已被系统性地禁用，且 `/feedback` 已能覆盖大部分用户反馈场景，继续维护一个独立的僵尸命令入口没有明显价值。
