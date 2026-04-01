# ClaudeCodeHint 组件研究文档

## 1. 场景与职责

### 1.1 功能定位

`ClaudeCodeHint` 是 Claude Code CLI 的**插件推荐系统**的 UI 组件部分，负责向用户展示由 CLI/SDK 工具在 stderr 中发出的 `<claude-code-hint />` 标签触发的插件安装提示。

### 1.2 核心使用场景

1. **CLI/SDK 集成场景**: 当用户在 Claude Code 中运行外部 CLI 工具（如 `npm`, `docker`, `terraform` 等）时，这些工具可以通过向 stderr 输出特定格式的 XML 标签来推荐相关的 Claude Code 插件
2. **零令牌副作用通道**: hint 标签在传递给模型前会被剥离，实现一个不影响对话上下文的推荐机制
3. **一次性提示**: 每个插件在一个会话中最多提示一次，用户的选择会被持久化到配置中

### 1.3 业务价值

- **无缝集成**: 无需用户主动搜索，在使用相关工具时自动推荐配套插件
- **上下文感知**: 基于实际执行的命令推荐相关插件（如执行 AWS CLI 命令时推荐 AWS 插件）
- **非侵入式**: 不影响模型看到的输出内容，保持对话纯净

---

## 2. 功能点目的

### 2.1 PluginHintMenu 组件

**文件**: `src/components/ClaudeCodeHint/PluginHintMenu.tsx`

**目的**: 提供交互式菜单让用户选择是否安装推荐的插件

**功能选项**:
- `yes`: 安装推荐的插件
- `no`: 拒绝本次安装（仅本次会话有效）
- `disable`: 永久禁用所有插件安装提示

**自动超时**: 30 秒后自动选择 `no`（`AUTO_DISMISS_MS = 30_000`）

### 2.2 useClaudeCodeHintRecommendation Hook

**文件**: `src/hooks/useClaudeCodeHintRecommendation.tsx`

**目的**: 管理插件推荐的生命周期，包括:
- 监听待处理的 hint
- 解析 hint 为可渲染的推荐
- 处理用户响应（安装/拒绝/禁用）
- 发送分析事件

### 2.3 hintRecommendation 工具函数

**文件**: `src/utils/plugins/hintRecommendation.ts`

**目的**: 提供 hint 的预存储过滤和解析逻辑:
- 检查 feature flag (`tengu_lapis_finch`)
- 验证插件是否已安装
- 验证插件是否在官方市场
- 防止重复提示（每会话和全局）
- 管理已显示插件列表（上限 100 个）

### 2.4 claudeCodeHints 协议解析器

**文件**: `src/utils/claudeCodeHints.ts`

**目的**: 定义和解析 Claude Code hint 协议:
- 从 shell 输出中提取 hint 标签
- 解析 XML 属性（`v`, `type`, `value`）
- 剥离 hint 标签后的干净输出
- 单槽位存储 pending hint（非队列，每会话最多一个提示）

---

## 3. 具体技术实现

### 3.1 Hint 协议格式

**标签格式**:
```xml
<claude-code-hint v="1" type="plugin" value="plugin-name@marketplace" />
```

**属性说明**:
- `v`: 协议版本（当前仅支持 `1`）
- `type`: hint 类型（当前仅支持 `plugin`）
- `value`: 插件标识符，格式为 `name@marketplace`

**正则匹配**:
```typescript
// 整行匹配（多行模式），忽略首尾空白
const HINT_TAG_RE = /^[ \t]*<claude-code-hint\s+([^>]*?)\s*\/>[ \t]*$/gm

// 属性解析（支持 key="value" 和 key=value 形式）
const ATTR_RE = /(\w+)=(?:"([^"]*)"|([^\s/>]+))/g
```

### 3.2 数据流架构

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│  BashTool/      │     │  extractClaude   │     │  maybeRecord    │
│  PowerShellTool │────▶│  CodeHints()     │────▶│  PluginHint()   │
│  (执行命令)      │     │  (解析/剥离标签)  │     │  (预存储过滤)    │
└─────────────────┘     └──────────────────┘     └────────┬────────┘
                                                         │
                              ┌──────────────────────────┘
                              ▼
                    ┌─────────────────────┐
                    │  setPendingHint()   │  ← 单槽位存储
                    │  (claudeCodeHints.ts)│
                    └──────────┬──────────┘
                               │ useSyncExternalStore
                               ▼
                    ┌─────────────────────┐
                    │ useClaudeCodeHint    │
                    │ Recommendation()    │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │   PluginHintMenu    │  ← UI 渲染
                    │   (REPL.tsx 中条件渲染)│
                    └─────────────────────┘
```

### 3.3 关键数据结构

**ClaudeCodeHint** (`src/utils/claudeCodeHints.ts`):
```typescript
type ClaudeCodeHint = {
  v: number              // 协议版本
  type: 'plugin'         // hint 类型
  value: string          // pluginId (name@marketplace)
  sourceCommand: string  // 触发 hint 的命令首词
}
```

**PluginHintRecommendation** (`src/utils/plugins/hintRecommendation.ts`):
```typescript
type PluginHintRecommendation = {
  pluginId: string
  pluginName: string
  marketplaceName: string
  pluginDescription?: string
  sourceCommand: string
}
```

### 3.4 状态管理

**单槽位存储模式** (`claudeCodeHints.ts`):
```typescript
let pendingHint: ClaudeCodeHint | null = null
let shownThisSession = false
const pendingHintChanged = createSignal()

// 写时替换（非队列）
export function setPendingHint(hint: ClaudeCodeHint): void {
  if (shownThisSession) return
  pendingHint = hint
  notify()
}
```

**配置持久化** (`hintRecommendation.ts`):
```typescript
// GlobalConfig.claudeCodeHints 结构
{
  claudeCodeHints: {
    disabled: boolean      // 用户是否禁用所有提示
    plugin: string[]       // 已显示过的插件 ID 列表（上限 100）
  }
}
```

### 3.5 过滤逻辑（maybeRecordPluginHint）

过滤条件（按顺序）:
1. Feature flag `tengu_lapis_finch` 是否开启
2. 本会话是否已显示过提示 (`hasShownHintThisSession`)
3. 用户是否禁用了提示 (`state?.disabled`)
4. 已显示插件列表是否达到上限 (`MAX_SHOWN_PLUGINS = 100`)
5. 插件 ID 格式是否正确 (`parsePluginIdentifier`)
6. 市场是否为官方市场 (`isOfficialMarketplaceName`)
7. 插件是否已显示过 (`shown.includes(pluginId)`)
8. 插件是否已安装 (`isPluginInstalled`)
9. 插件是否被策略阻止 (`isPluginBlockedByPolicy`)
10. 本会话是否已尝试过该插件 (`triedThisSession`)

### 3.6 用户响应处理

**响应类型**:
- `yes`: 
  - 调用 `installPluginAndNotify()` 安装插件
  - 发送 `tengu_plugin_hint_response` 分析事件
  - 插件安装后需要重启生效
- `no`: 
  - 仅清除当前推荐
  - 记录到已显示列表（show-once 语义）
- `disable`: 
  - 调用 `disableHintRecommendations()` 永久禁用
  - 更新 GlobalConfig

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件

| 文件路径 | 职责 |
|---------|------|
| `src/components/ClaudeCodeHint/PluginHintMenu.tsx` | UI 组件：渲染插件推荐菜单 |
| `src/hooks/useClaudeCodeHintRecommendation.tsx` | Hook：管理推荐生命周期 |
| `src/hooks/usePluginRecommendationBase.tsx` | 基础 Hook：共享的推荐状态机 |
| `src/utils/claudeCodeHints.ts` | 协议解析器和单槽位存储 |
| `src/utils/plugins/hintRecommendation.ts` | hint 过滤和解析逻辑 |

### 4.2 集成点

| 文件路径 | 集成方式 |
|---------|---------|
| `src/tools/BashTool/BashTool.tsx` | 执行后提取 hint (L780-784) |
| `src/tools/PowerShellTool/PowerShellTool.tsx` | 执行后提取 hint (L532-534, L570-574) |
| `src/screens/REPL.tsx` | 条件渲染 PluginHintMenu (L4844) |

### 4.3 关键代码片段

**BashTool 中的 hint 提取**:
```typescript
// src/tools/BashTool/BashTool.tsx:780-784
const extracted = extractClaudeCodeHints(strippedStdout, input.command)
strippedStdout = extracted.stripped
if (isMainThread && extracted.hints.length > 0) {
  for (const hint of extracted.hints) maybeRecordPluginHint(hint)
}
```

**REPL 中的条件渲染**:
```typescript
// src/screens/REPL.tsx:4844
{focusedInputDialog === 'plugin-hint' && hintRecommendation && 
  <PluginHintMenu 
    pluginName={hintRecommendation.pluginName}
    pluginDescription={hintRecommendation.pluginDescription}
    marketplaceName={hintRecommendation.marketplaceName}
    sourceCommand={hintRecommendation.sourceCommand}
    onResponse={handleHintResponse}
  />
}
```

**对话框优先级** (REPL.tsx:2054-2063):
```typescript
// Plugin hint 优先级与 LSP 推荐相同（最低优先级非阻塞建议）
if (allowDialogsWithAnimation && lspRecommendation) return 'lsp-recommendation'
if (allowDialogsWithAnimation && hintRecommendation) return 'plugin-hint'
```

---

## 5. 依赖与外部交互

### 5.1 依赖模块

**UI 依赖**:
- `src/components/permissions/PermissionDialog.tsx` - 权限对话框容器
- `src/components/CustomSelect/select.tsx` - 选择器组件
- `src/ink.js` - Ink 渲染库 (Box, Text)

**逻辑依赖**:
- `src/utils/plugins/marketplaceManager.ts` - 市场插件查询
- `src/utils/plugins/installedPluginsManager.ts` - 已安装插件检查
- `src/utils/plugins/pluginIdentifier.ts` - 插件 ID 解析
- `src/utils/plugins/pluginPolicy.ts` - 策略检查
- `src/utils/plugins/pluginInstallationHelpers.ts` - 插件安装
- `src/utils/config.ts` - 全局配置读写
- `src/services/analytics/index.js` - 分析事件发送

**状态依赖**:
- `src/utils/signal.ts` - 信号机制用于外部存储

### 5.2 外部交互

**Analytics 事件**:
- `tengu_plugin_hint_detected`: hint 被检测到（通过/未在缓存中）
- `tengu_plugin_hint_response`: 用户响应（yes/no/disable）
- `tengu_plugin_installed`: 插件安装成功

**配置存储**:
- 读写 `GlobalConfig.claudeCodeHints`:
  - `disabled`: 布尔值，是否禁用所有提示
  - `plugin`: 字符串数组，已显示过的插件 ID

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

1. **单槽位存储限制**:
   - 同时只能有一个 pending hint
   - 如果多个命令快速执行，只有最后一个 hint 会被处理
   - 设计意图：每会话最多一个提示，避免骚扰用户

2. **会话级别限制**:
   - `shownThisSession` 标志阻止本会话多次提示
   - 重启 Claude Code 后会重置（但已显示列表会阻止重复提示同一插件）

3. **市场缓存依赖**:
   - `resolvePluginHint` 需要市场缓存中有插件信息
   - 如果缓存未命中，hint 会被静默丢弃

4. **Feature Flag 依赖**:
   - 依赖 `tengu_lapis_finch` flag
   - flag 关闭时所有 hint 被静默丢弃

5. **子代理隔离**:
   - hint 只在主线程 (`isMainThread`) 处理
   - 子代理执行的命令不会触发提示

### 6.2 边界条件

| 边界条件 | 行为 |
|---------|------|
| 无效版本 | 丢弃 hint，记录调试日志 |
| 无效类型 | 丢弃 hint，记录调试日志 |
| 空 value | 丢弃 hint，记录调试日志 |
| 非官方市场 | 丢弃 hint（v1 硬编码限制）|
| 已安装插件 | 丢弃 hint |
| 策略阻止 | 丢弃 hint |
| 配置已满 (100) | 停止添加新提示 |
| 30 秒超时 | 自动选择 `no` |

### 6.3 改进建议

1. **队列支持**:
   - 当前单槽位设计简单但可能丢失 hint
   - 考虑短队列（如最多 3 个）来处理快速连续命令

2. **更智能的去重**:
   - 当前仅基于插件 ID 去重
   - 可考虑基于命令模式去重（同一命令多次执行）

3. **提示优先级**:
   - 当前与 LSP 推荐同优先级
   - 可考虑基于用户使用频率或插件流行度排序

4. **更好的错误反馈**:
   - 当前失败的 hint 被静默丢弃
   - 可考虑在调试模式下显示失败原因

5. **配置上限管理**:
   - `MAX_SHOWN_PLUGINS = 100` 是硬上限
   - 可考虑 LRU 淘汰策略而非完全阻止新提示

6. **远程模式支持**:
   - 当前远程模式完全禁用 (`getIsRemoteMode()`)
   - 可考虑在远程模式下将 hint 转发给客户端

### 6.4 测试要点

- hint 标签解析（各种格式变体）
- 剥离后的输出干净性
- 过滤逻辑（所有条件分支）
- 超时自动关闭
- 用户三种响应的处理
- 配置持久化
- 多会话行为一致性
