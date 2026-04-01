# Research: src/utils/attribution.ts

## 场景与职责

`src/utils/attribution.ts` 是 Claude Code 的**提交归因（attribution）核心模块**，负责为 `git commit` 和 `git pull request` 生成带有 Claude 标识的文本。它连接了用户设置、模型信息、会话状态、远程模式以及内部/外部仓库的合规策略，最终输出可供 `commit.ts` 和 `commit-push-pr.ts` 直接嵌入到 Git 命令中的 attribution 字符串。

主要使用场景：
- 用户执行 `/commit` 时，在 commit message 尾部追加 `Co-Authored-By: <model>`。
- 用户执行 `/commit-push-pr` 时，在 PR body 中追加增强版 attribution（含 Claude 贡献百分比、prompt 轮次、memory 召回数）。
- BashTool 的默认 system prompt 也会读取 `getAttributionTexts()` 来告知模型如何使用 `/commit` 和 `/commit-push-pr`。

## 功能点目的

### 1. `getAttributionTexts(): AttributionTexts`
返回 `{ commit, pr }` 两个基础归因文本。
- **Remote 模式**：若存在 `CLAUDE_CODE_REMOTE_SESSION_ID`，返回远程会话 URL 作为 commit/pr 归因（本地开发环境除外）。
- **Undercover 模式**：Ant 内部用户在 undercover 模式下返回空字符串，防止泄露内部信息。
- **自定义设置**：优先读取 `settings.attribution.commit/pr`；若不存在，回退到 `includeCoAuthoredBy` 旧配置；再否则使用默认值。
- **模型名脱敏**：对外部仓库（非 `INTERNAL_MODEL_REPOS` 白名单），若模型不在公开模型列表中，硬回退为 `"Claude Opus 4.6"`，防止 codename 泄露。

### 2. `getEnhancedPRAttribution(getAppState): Promise<string>`
生成增强版 PR 归因，格式示例：
```
🤖 Generated with [Claude Code](https://claude.ai/code) (93% 3-shotted by claude-opus-4-5, 2 memories recalled)
```
数据来源：
- `claudePercent`：从 `appState.attribution` 调用 `calculateCommitAttribution()` 计算。
- `promptCount`：读取当前会话 transcript，统计 compact_boundary 之后的真实用户 prompt 数（`countUserPromptsFromEntries`）。
- `memoryAccessCount`：统计 compact_boundary 之后 assistant 对 memory file 的访问次数（`countMemoryFileAccessFromEntries`）。
- **Trailer 行**：仅对内部仓库且构建开启 `COMMIT_ATTRIBUTION` 时，动态加载 `attributionTrailer.js` 生成 git trailer，用于 squash-merge 后保留归因信息。

### 3. `countUserPromptsInMessages(messages)` / `countUserPromptsFromEntries(entries)`
精确统计“用户真实输入”的轮次：
- 排除 `type !== 'user'` 的消息。
- 排除 sidechain 消息（`isSidechain`）。
- 排除 terminal output（含 `<bash>`、`<input>` 等标签的内容）。
- 支持 string content 和 array content（text/image/document block）。
该计数直接决定增强归因中的 "N-shotted" 数值。

### 4. `getTranscriptStats(): Promise<{ promptCount, memoryAccessCount }>`
读取 transcript 文件，利用 `readTranscriptForLoad` 的 fused reader 跳过 attribution-snapshot 行，只解析 compact_boundary 之后的条目，兼顾性能与准确性。

## 具体技术实现

### 关键流程：增强版 PR 归因生成
```
getEnhancedPRAttribution
  ├─ 检查 undercover / remote 模式
  ├─ 检查用户自定义 attribution 或旧版 includeCoAuthoredBy
  ├─ 并行获取三份数据：
  │    ├─ getPRAttributionData(appState)  → 文件级归因数据
  │    ├─ getTranscriptStats()            → promptCount + memoryAccessCount
  │    └─ isInternalModelRepo()           → 是否内部仓库
  ├─ 若全部为零，返回 defaultAttribution
  ├─ 构建 summary 字符串（claudePercent + promptCount + shortModelName + memorySuffix）
  └─ 内部仓库 + feature('COMMIT_ATTRIBUTION') → 动态 import('./attributionTrailer.js') 追加 trailer
```

### 关键数据结构
- `AttributionTexts = { commit: string, pr: string }`
- `MEMORY_ACCESS_TOOL_NAMES`: 定义哪些 tool_use 算作 memory 访问（`FILE_READ_TOOL_NAME`, `GREP_TOOL_NAME`, `GLOB_TOOL_NAME`, `FILE_EDIT_TOOL_NAME`, `FILE_WRITE_TOOL_NAME`）。
- `Entry`（来自 `../types/logs.js`）：transcript 中的日志条目类型。

### 模型名安全策略
```ts
const modelName =
  isInternalModelRepoCached() || isKnownPublicModel
    ? getPublicModelName(model)
    : 'Claude Opus 4.6'
```
`isInternalModelRepoCached()` 是同步缓存，`isInternalModelRepo()` 是异步首次计算，基于 `INTERNAL_MODEL_REPOS` 白名单和当前仓库 remote URL 匹配。

## 关键代码路径与文件引用

| 功能 | 关键代码位置 | 依赖文件 |
|------|-------------|----------|
| 基础归因 | `getAttributionTexts()` L52-98 | `src/utils/settings/settings.ts`, `src/utils/model/model.ts`, `src/utils/undercover.ts`, `src/constants/product.js` |
| 增强归因 | `getEnhancedPRAttribution()` L297-393 | `src/utils/commitAttribution.ts`, `src/utils/sessionStoragePortable.ts`, `src/utils/sessionStorage.ts`, `src/state/AppState.ts` |
| Prompt 计数 | `countUserPromptsInMessages()` L119-162 | `src/constants/xml.js` (TERMINAL_OUTPUT_TAGS) |
| Memory 计数 | `countMemoryFileAccessFromEntries()` L225-243 | `src/utils/sessionFileAccessHooks.ts` |
| Transcript 读取 | `getTranscriptStats()` L251-282 | `src/utils/sessionStorage.ts` (`getTranscriptPath`), `src/utils/sessionStoragePortable.ts` (`readTranscriptForLoad`), `src/utils/json.ts` (`parseJSONL`) |
| Trailer 生成 | L383-389 | 动态加载 `src/utils/attributionTrailer.js`（若存在） |

### 调用方
- `src/commands/commit.ts`：调用 `getAttributionTexts()` 获取 commit attribution。
- `src/commands/commit-push-pr.ts`：调用 `getAttributionTexts()` 和 `getEnhancedPRAttribution()`。
- `src/tools/BashTool/prompt.ts`：调用 `getAttributionTexts()` 向模型注入 commit/PR 指令。

## 依赖与外部交互

### 上游依赖（被调用）
- `commitAttribution.ts`：`calculateCommitAttribution()` 计算文件级 Claude 贡献比例。
- `sessionStoragePortable.ts`：`readTranscriptForLoad()` 高效读取 transcript（跳过 attr-snap）。
- `model.ts`：`getMainLoopModel()`, `getPublicModelName()`, `getCanonicalName()`, `getPublicModelDisplayName()`。
- `settings/settings.ts`：`getInitialSettings()` 读取用户归因配置。
- `bootstrap/state.ts`：`getClientType()` 判断 remote 模式。
- `constants/product.js`：`PRODUCT_URL`, `getRemoteSessionUrl()`, `isRemoteSessionLocal()`。

### 下游调用方
- `commit.ts` / `commit-push-pr.ts`：将归因文本拼接到 Git 命令中。
- `BashTool/prompt.ts`：在默认 system prompt 中引用归因格式，指导模型使用内置命令。

## 风险、边界与改进建议

### 风险与边界
1. **模型名硬编码回退**：`"Claude Opus 4.6"` 是硬编码的 fallback（L78）。每次发布新模型都需要手动更新该字符串，否则外部仓库的归因会显示旧模型名。代码注释已明确标注 `@[MODEL LAUNCH]: Update the hardcoded fallback model name`。
2. **Transcript 读取失败静默处理**：`getTranscriptStats()` 在 catch 任何异常时直接返回 `{0,0}`（L279-280），这意味着如果 transcript 文件损坏或不可读，增强归因会退化为默认文本，用户不会收到错误提示。
3. **Trailer 动态 import 的构建时依赖**：`attributionTrailer.js` 通过 `feature('COMMIT_ATTRIBUTION')` 和动态 import 引入，若构建配置或文件缺失会导致运行时失败（虽然被 feature flag 保护，但动态 import 错误可能未被捕获）。
4. **Remote 会话 URL 的本地开发排除**：`isRemoteSessionLocal()` 用于跳过本地开发环境，避免生成无法持久化的 URL。该判断逻辑依赖 `ingressUrl` 和 `remoteSessionId` 的匹配规则，若规则变化可能导致本地/生产环境行为不一致。
5. **Undercover 模式与 Ant 用户强耦合**：`process.env.USER_TYPE === 'ant'` 的判断在多处重复（本文件、commit.ts、BashTool/prompt.ts），若未来扩展 undercover 到更多用户类型，需要同步修改多处。

### 改进建议
- **自动化模型名 fallback**：将硬编码 fallback 改为从 `model.ts` 的公开模型列表中自动选取最新稳定版，减少发布时的人工维护。
- **增强 transcript 读取的可观测性**：在 `getTranscriptStats()` 的 catch 块中加入 `logForDebugging`，方便排查归因数据丢失问题。
- **统一 undercover 判断**：将 `process.env.USER_TYPE === 'ant' && isUndercover()` 提取为 `isUndercoverMode()` 单一入口，降低维护成本。
- **PR 归因的实时性**：`getEnhancedPRAttribution` 读取的是 transcript 的当前状态，若在 PR 创建后用户继续对话，归因数据不会自动更新。可考虑在 PR 创建瞬间快照数据，而非每次重新读取。
