# src/commands/tag 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
`/tag` 命令是 Claude Code CLI 的会话管理功能，允许用户为当前会话添加可搜索的标签（tag）。标签功能主要用于：

1. **会话分类**：用户可以为会话添加主题标签（如 `bugfix`、`feature-auth`、`wip` 等）
2. **快速筛选**：在 `/resume` 界面中，标签以 Tab 形式展示，支持按标签筛选历史会话
3. **视觉标识**：标签会显示在会话列表中，格式为 `#tagname`，帮助用户快速识别会话用途

### 1.2 使用场景

```
/tag <tag-name>     # 添加标签
/tag <tag-name>     # 再次执行相同标签名 = 移除标签（toggle 行为）
/tag                # 显示帮助信息
/tag help           # 显示帮助信息
```

### 1.3 启用条件
该命令目前仅限内部使用（`ant` 用户）：
```typescript
isEnabled: () => process.env.USER_TYPE === 'ant'
```

---

## 2. 功能点目的

### 2.1 核心功能

| 功能 | 描述 |
|------|------|
| 添加标签 | 为当前会话设置一个字符串标签 |
| 移除标签 | 再次执行相同标签名会触发移除确认对话框 |
| 标签切换 | 直接设置新标签会覆盖旧标签（无需先移除） |
| 帮助显示 | 无参数或 `help` 参数时显示使用说明 |

### 2.2 用户体验设计

1. **Toggle 模式**：同一命令既可添加也可移除，降低认知负担
2. **确认对话框**：移除标签时需要用户确认，防止误操作
3. **即时反馈**：操作成功后立即显示彩色标签名（`chalk.cyan(#tagname)`）
4. **搜索集成**：标签参与 `/resume` 的搜索过滤

---

## 3. 具体技术实现

### 3.1 文件结构

```
src/commands/tag/
├── index.ts    # 命令定义与元数据
└── tag.tsx     # JSX 组件实现（React + Ink）
```

### 3.2 核心数据类型

#### 3.2.1 TagMessage（转录存储格式）
```typescript
// src/types/logs.ts:100-104
export type TagMessage = {
  type: 'tag'
  sessionId: UUID
  tag: string
}
```

#### 3.2.2 LogOption 中的标签字段
```typescript
// src/types/logs.ts:40
export type LogOption = {
  // ...
  tag?: string  // 可选标签字段
  // ...
}
```

### 3.3 关键流程

#### 3.3.1 添加/切换标签流程

```
/tag bugfix
    │
    ▼
tag.tsx:call()
    │
    ├─ 检查帮助参数（COMMON_HELP_ARGS / COMMON_INFO_ARGS）
    │
    ├─ 无参数 → ShowHelp 组件
    │
    └─ 有参数 → ToggleTagAndClose 组件
            │
            ├─ 获取当前 sessionId
            ├─ Unicode 清理 + trim → normalizedTag
            │
            ├─ getCurrentSessionTag(id) 读取当前标签
            │   └─ 从 Project.currentSessionTag 缓存读取
            │
            ├─ 如果 currentTag === normalizedTag
            │   ├─ logEvent("tengu_tag_command_remove_prompt")
            │   └─ 显示 ConfirmRemoveTag 确认对话框
            │
            └─ 否则（新标签或切换标签）
                ├─ logEvent("tengu_tag_command_add", { is_replacing })
                ├─ getTranscriptPath() 获取 JSONL 文件路径
                ├─ saveTag(sessionId, normalizedTag, fullPath)
                │   ├─ appendEntryToFile(resolvedPath, { type: 'tag', tag, sessionId })
                │   ├─ 更新 Project.currentSessionTag 缓存
                │   └─ logEvent("tengu_session_tagged")
                └─ onDone(`Tagged session with #${tag}`)
```

#### 3.3.2 移除标签流程

```
ConfirmRemoveTag 对话框
    │
    ├─ "Yes, remove tag" → onConfirm
    │   ├─ logEvent("tengu_tag_command_remove_confirmed")
    │   ├─ saveTag(sessionId, "", fullPath)  // 空字符串表示清除
    │   └─ onDone(`Removed tag #${tag}`)
    │
    └─ "No, keep tag" → onCancel
        ├─ logEvent("tengu_tag_command_remove_cancelled")
        └─ onDone(`Kept tag #${tag}`)
```

### 3.4 存储机制

#### 3.4.1 文件存储
- **位置**：`~/.claude/projects/{sanitizedProjectDir}/{sessionId}.jsonl`
- **格式**：JSON Lines，每行一个 JSON 对象
- **标签条目示例**：
  ```json
  {"type":"tag","tag":"bugfix","sessionId":"550e8400-e29b-41d4-a716-446655440000"}
  ```

#### 3.4.2 写入实现
```typescript
// src/utils/sessionStorage.ts:2690-2699
export async function saveTag(sessionId: UUID, tag: string, fullPath?: string) {
  const resolvedPath = fullPath ?? getTranscriptPathForSession(sessionId)
  appendEntryToFile(resolvedPath, { type: 'tag', tag, sessionId })
  // 更新内存缓存
  if (sessionId === getSessionId()) {
    getProject().currentSessionTag = tag
  }
  logEvent('tengu_session_tagged', {})
}
```

#### 3.4.3 同步写入函数
```typescript
// src/utils/sessionStorage.ts:2572-2586
function appendEntryToFile(
  fullPath: string,
  entry: Record<string, unknown>,
): void {
  const fs = getFsImplementation()
  const line = jsonStringify(entry) + '\n'
  try {
    fs.appendFileSync(fullPath, line, { mode: 0o600 })
  } catch {
    fs.mkdirSync(dirname(fullPath), { mode: 0o700 })
    fs.appendFileSync(fullPath, line, { mode: 0o600 })
  }
}
```

#### 3.4.4 内存缓存
```typescript
// src/utils/sessionStorage.ts:532-546 (Project 类)
class Project {
  currentSessionTag: string | undefined
  // ...
}
```

### 3.5 标签读取与恢复

#### 3.5.1 当前会话标签读取
```typescript
// src/utils/sessionStorage.ts:2731-2737
export function getCurrentSessionTag(sessionId: UUID): string | undefined {
  if (sessionId === getSessionId()) {
    return getProject().currentSessionTag
  }
  return undefined
}
```

#### 3.5.2 会话列表解析（Lite 读取）
```typescript
// src/utils/listSessionsImpl.ts:129-135
const tagLine = tail.split('\n').findLast(l => l.startsWith('{"type":"tag"}'))
const tag = tagLine
  ? extractLastJsonStringField(tagLine, 'tag') || undefined
  : undefined
```

#### 3.5.3 会话恢复时的元数据恢复
```typescript
// src/utils/sessionStorage.ts:2758-2779
export function restoreSessionMetadata(meta: {
  tag?: string
  // ...
}): void {
  const project = getProject()
  if (meta.tag !== undefined) project.currentSessionTag = meta.tag || undefined
  // ...
}
```

### 3.6 UI 展示

#### 3.6.1 Resume 界面的标签筛选
```typescript
// src/components/LogSelector.tsx
import { TagTabs } from './TagTabs.js'

// 获取唯一标签列表
function getUniqueTags(logs: LogOption[]): string[] {
  const tags = new Set<string>()
  for (const log of logs) {
    if (log.tag) {
      tags.add(log.tag)
    }
  }
  return Array.from(tags).sort((a, b) => a.localeCompare(b))
}

// 标签过滤逻辑
const tagFilter = selectedTab === "All" ? undefined : selectedTab
if (tagFilter !== undefined) {
  filtered = filtered.filter(log => log.tag === tagFilter)
}
```

#### 3.6.2 TagTabs 组件
```typescript
// src/components/TagTabs.tsx
// 显示格式："All" 或 "#tagname"
const displayText = tab_0 === ALL_TAB_LABEL ? tab_0 : `#${truncateTag(tab_0, maxSingleTabWidth - TAB_PADDING)}`
```

#### 3.6.3 元数据格式化显示
```typescript
// src/utils/format.ts:203-236
export function formatLogMetadata(log: {
  tag?: string
  // ...
}): string {
  const parts = [
    formatRelativeTimeAgo(log.modified, { style: 'short' }),
    ...(log.gitBranch ? [log.gitBranch] : []),
    sizeOrCount,
  ]
  if (log.tag) {
    parts.push(`#${log.tag}`)
  }
  // ...
  return parts.join(' · ')
}
```

### 3.7 分析事件

| 事件名 | 触发时机 | 附加数据 |
|--------|----------|----------|
| `tengu_tag_command_add` | 添加/切换标签时 | `{ is_replacing: boolean }` |
| `tengu_tag_command_remove_prompt` | 提示移除确认时 | `{}` |
| `tengu_tag_command_remove_confirmed` | 确认移除时 | `{}` |
| `tengu_tag_command_remove_cancelled` | 取消移除时 | `{}` |
| `tengu_session_tagged` | 标签保存成功时 | `{}` |
| `tengu_session_tag_filter_changed` | 在 resume 界面切换标签筛选时 | `{ tag_name, tag_count }` |

---

## 4. 关键代码路径与文件引用

### 4.1 命令实现

| 文件 | 职责 |
|------|------|
| `src/commands/tag/index.ts` | 命令注册、启用条件、懒加载配置 |
| `src/commands/tag/tag.tsx` | JSX 组件实现、用户交互逻辑 |

### 4.2 存储层

| 文件 | 职责 |
|------|------|
| `src/utils/sessionStorage.ts` | `saveTag()`, `getCurrentSessionTag()`, `restoreSessionMetadata()`, `appendEntryToFile()` |
| `src/utils/sessionStoragePortable.ts` | `extractLastJsonStringField()` - 用于轻量级标签提取 |
| `src/utils/listSessionsImpl.ts` | `parseSessionInfoFromLite()` - 会话列表标签解析 |

### 4.3 类型定义

| 文件 | 职责 |
|------|------|
| `src/types/logs.ts` | `TagMessage`, `LogOption.tag` 类型定义 |

### 4.4 UI 组件

| 文件 | 职责 |
|------|------|
| `src/components/LogSelector.tsx` | 标签筛选逻辑、`getUniqueTags()` |
| `src/components/TagTabs.tsx` | 标签 Tab 渲染组件 |

### 4.5 工具函数

| 文件 | 职责 |
|------|------|
| `src/utils/format.ts` | `formatLogMetadata()` - 标签显示格式化 |

### 4.6 命令注册

| 文件 | 职责 |
|------|------|
| `src/commands.ts` | 导入并注册 `tag` 命令到命令系统 |

---

## 5. 依赖与外部交互

### 5.1 内部依赖

```
tag/index.ts
  └─ import type { Command } from '../../commands.js'

tag/tag.tsx
  ├─ import { getSessionId } from '../../bootstrap/state.js'
  ├─ import type { CommandResultDisplay } from '../../commands.js'
  ├─ import { Select } from '../../components/CustomSelect/select.js'
  ├─ import { Dialog } from '../../components/design-system/Dialog.js'
  ├─ import { COMMON_HELP_ARGS, COMMON_INFO_ARGS } from '../../constants/xml.js'
  ├─ import { Box, Text } from '../../ink.js'
  ├─ import { logEvent } from '../../services/analytics/index.js'
  ├─ import type { LocalJSXCommandOnDone } from '../../types/command.js'
  ├─ import { recursivelySanitizeUnicode } from '../../utils/sanitization.js'
  └─ import { getCurrentSessionTag, getTranscriptPath, saveTag } from '../../utils/sessionStorage.js'
```

### 5.2 外部系统交互

| 系统 | 交互方式 | 目的 |
|------|----------|------|
| 文件系统 | `fs.appendFileSync` / `fs.mkdirSync` | 持久化标签到 JSONL |
| 分析系统 | `logEvent()` | 埋点上报 |
| React/Ink | JSX 组件 | 交互式 UI 渲染 |

### 5.3 数据流

```
用户输入 /tag bugfix
       │
       ▼
+-------------+
|  tag.tsx    |  React 组件处理用户交互
+-------------+
       │
       ▼
+-------------+
| sessionStorage.ts |  saveTag() 写入文件
+-------------+
       │
       ▼
+-------------+
|  JSONL 文件 |  {type: 'tag', tag: 'bugfix', sessionId: '...'}
+-------------+
       │
       ▼
+-------------+
| listSessionsImpl.ts |  读取并解析标签
+-------------+
       │
       ▼
+-------------+
| LogSelector.tsx |  展示标签筛选 UI
+-------------+
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 标签冲突与覆盖
**风险**：直接设置新标签会无警告地覆盖旧标签。

**当前行为**：
```typescript
const isReplacing = !!currentTag
logEvent("tengu_tag_command_add", { is_replacing: isReplacing })
// 直接写入，无用户确认
```

**建议**：考虑在覆盖时添加确认提示，或保留标签历史。

#### 6.1.2 空标签处理
**风险**：空字符串标签会被视为"清除标签"操作。

**代码**：
```typescript
await saveTag(sessionId, "", fullPath_0)  // 空字符串 = 移除标签
```

**边界**：用户无法将标签设置为空字符串（会被视为删除）。

#### 6.1.3 Unicode 与特殊字符
**处理**：输入经过 `recursivelySanitizeUnicode()` 清理和 `trim()` 处理。

**风险**：极端长的标签名可能导致 UI 截断问题（虽然 `TagTabs.tsx` 有截断逻辑）。

#### 6.1.4 并发写入
**风险**：`appendEntryToFile` 使用同步写入（`appendFileSync`），但在多进程/多实例场景下仍可能存在竞态条件。

### 6.2 功能边界

| 边界 | 说明 |
|------|------|
| 单标签限制 | 一个会话只能有一个活跃标签（新标签覆盖旧标签） |
| 仅当前会话 | `getCurrentSessionTag()` 只返回当前会话的标签 |
| ant-only | 命令仅对 `USER_TYPE === 'ant'` 用户启用 |
| 无标签验证 | 不限制标签内容（除 Unicode 清理外） |
| 无标签历史 | 旧标签值不被保留，直接覆盖 |

### 6.3 改进建议

#### 6.3.1 多标签支持
当前实现限制一个会话只有一个标签。可考虑支持多标签：
```typescript
// 潜在改进
type TagMessage = {
  type: 'tag'
  sessionId: UUID
  tags: string[]  // 改为数组
  operation: 'add' | 'remove' | 'set'
}
```

#### 6.3.2 标签建议
在输入时提供历史标签建议（基于用户过去使用的标签）。

#### 6.3.3 标签验证
- 长度限制（防止超长标签）
- 字符白名单（防止特殊字符问题）
- 保留标签名（如 `All` 可能与筛选 UI 冲突）

#### 6.3.4 标签搜索增强
当前仅支持精确匹配筛选，可考虑：
- 模糊搜索标签
- 标签前缀匹配
- 标签统计（显示每个标签的会话数量）

#### 6.3.5 开放给所有用户
当前 `isEnabled: () => process.env.USER_TYPE === 'ant'` 限制了功能可用性。建议评估是否向所有用户开放。

### 6.4 相关代码审查要点

1. **sessionStorage.ts:2693** - `appendEntryToFile` 的异常处理是否充分？
2. **tag.tsx:82** - Unicode 清理是否足够处理所有边缘情况？
3. **LogSelector.tsx:132** - 标签提取使用 `findLast`，确保获取最新标签值
4. **listSessionsImpl.ts:132** - 标签行匹配使用 `startsWith('{"type":"tag"}')`，避免与消息内容中的 `tag` 字段混淆

---

## 7. 附录

### 7.1 命令定义摘要

```typescript
// src/commands/tag/index.ts
const tag = {
  type: 'local-jsx',
  name: 'tag',
  description: 'Toggle a searchable tag on the current session',
  isEnabled: () => process.env.USER_TYPE === 'ant',
  argumentHint: '<tag-name>',
  load: () => import('./tag.js'),
} satisfies Command
```

### 7.2 存储格式示例

```jsonl
// ~/.claude/projects/my-project/{sessionId}.jsonl
{"type":"user","uuid":"...","message":{...}}
{"type":"assistant","uuid":"...","message":{...}}
{"type":"tag","tag":"bugfix","sessionId":"..."}
{"type":"custom-title","customTitle":"Fix login bug","sessionId":"..."}
```

### 7.3 相关文档链接

- 会话存储架构：`src/utils/sessionStorage.ts`
- 会话列表实现：`src/utils/listSessionsImpl.ts`
- Resume 界面：`src/commands/resume/resume.tsx`, `src/components/LogSelector.tsx`
