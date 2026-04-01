# 研究文档：src/commands/copy

## 1. 场景与职责

`src/commands/copy` 实现了 Claude Code 的 `/copy` slash 命令，核心职责是：**将 Claude 最近一条（或第 N 条）assistant 回复的内容复制到用户系统剪贴板，并在包含代码块时提供交互式选择器，让用户决定复制完整回复还是单个代码块。**

该命令属于 `local-jsx` 类型命令，意味着它会在终端内渲染一个 Ink/React 交互式 UI（CopyPicker），而不是直接返回文本或 prompt。它被注册在全局命令表中，用户通过输入 `/copy` 或 `/copy N`（N 为 1,2,3…）触发。

**在整体产品中的定位：**
- 属于高频便利命令，与 `/clear`、`/cost`、`/help` 等并列。
- 被明确列入 `REMOTE_SAFE_COMMANDS`（`src/commands.ts:629`），允许在 `--remote` 远程控制模式下使用。
- 但由于是 `local-jsx` 类型，**不在** `BRIDGE_SAFE_COMMANDS` 中，因此通过 Remote Control bridge（手机/网页客户端）接收到的输入会被默认阻止，无法在手机端触发该 picker。

---

## 2. 功能点目的

### 2.1 主功能：复制最近回复
- `/copy`：复制最新一条有效 assistant 消息的全部文本到剪贴板。
- `/copy N`：复制从最新开始倒数第 N 条 assistant 消息（`age = N - 1`）。
- 只复制 assistant 消息，跳过 tool-use-only 的回合和 API 错误消息。
- 最多回溯 `MAX_LOOKBACK = 20` 条消息。

### 2.2 代码块选择器（CopyPicker）
当目标消息包含一个或多个 markdown 代码块（```）时，命令会渲染一个交互式选择器，提供以下选项：
1. **Full response** — 复制完整回复文本。
2. **各个代码块** — 每个代码块作为独立选项，标签显示代码第一行（截断至 60 字符宽度），描述显示语言和行数。
3. **Always copy full response** — 复制完整回复，并将全局配置 `copyFullResponse` 设为 `true`，以后跳过 picker。

### 2.3 双保险写入机制
由于剪贴板操作依赖终端对 OSC 52 的支持（并非所有终端都支持），命令在尝试写入剪贴板的同时，**总是将内容写入临时文件** `/tmp/claude/response.md`（代码块则写入 `copy.{lang}.txt`）作为可靠 fallback。用户界面上会同时提示 "Copied to clipboard" 和 "Also written to /tmp/claude/..."。

### 2.4 快捷写入文件（W 键）
在 CopyPicker 中，用户按 `w` 键可直接将当前聚焦项**写入文件而不覆盖剪贴板**，方便只想保存到文件的场景。

### 2.5 配置持久化
- `copyFullResponse`（`GlobalConfig` 布尔值，默认 `false`）控制是否永远跳过 picker 直接复制完整回复。
- 用户可通过 `/config` 界面或选择 "Always copy full response" 来修改该配置。

---

## 3. 具体技术实现

### 3.1 模块结构与入口

```
src/commands/copy/
├── index.ts    # 命令元数据与懒加载入口
└── copy.tsx    # 全部实现逻辑（~370 行，含 React Compiler 输出）
```

**`index.ts`** 仅导出命令描述符：
```ts
const copy = {
  type: 'local-jsx',
  name: 'copy',
  description: "Copy Claude's last response to clipboard (or /copy N for the Nth-latest)",
  load: () => import('./copy.js'),
} satisfies Command
```

### 3.2 核心数据类型

```ts
// copy.tsx:26
type CodeBlock = {
  code: string;
  lang: string | undefined;
};

// copy.tsx:111
type PickerProps = {
  fullText: string;
  codeBlocks: CodeBlock[];
  messageAge: number;
  onDone: (result?: string, options?: { display?: CommandResultDisplay }) => void;
};

type PickerSelection = number | 'full' | 'always';
```

### 3.3 关键流程

#### 步骤 A：命令分发与调用
1. 用户在 REPL 输入 `/copy [N]`。
2. `processSlashCommand`（`src/utils/processUserInput/processSlashCommand.tsx:309`）解析命令名和参数。
3. 匹配到 `copy` 命令后，进入 `local-jsx` 分支（`processSlashCommand.tsx:551`）。
4. 调用 `command.load()` 动态加载 `copy.tsx`，然后执行导出的 `call` 函数。

#### 步骤 B：`call` 函数逻辑（copy.tsx:334）
```ts
export const call: LocalJSXCommandCall = async (onDone, context, args) => {
  const texts = collectRecentAssistantTexts(context.messages);
  // ... 校验 texts 非空、解析 N ...
  const text = texts[age]!;
  const codeBlocks = extractCodeBlocks(text);
  const config = getGlobalConfig();
  if (codeBlocks.length === 0 || config.copyFullResponse) {
    // 直接复制完整回复
    const result = await copyOrWriteToFile(text, RESPONSE_FILENAME);
    onDone(result);
    return null;
  }
  // 返回 JSX 渲染 CopyPicker
  return <CopyPicker fullText={text} codeBlocks={codeBlocks} messageAge={age} onDone={onDone} />;
};
```

#### 步骤 C：收集最近 assistant 文本（copy.tsx:50）
`collectRecentAssistantTexts` 从 `messages` 数组末尾向前遍历：
- 跳过 `type !== 'assistant'` 的消息。
- 跳过 `isApiErrorMessage === true` 的消息。
- 对有效 assistant 消息，使用 `extractTextContent(content, '\n\n')` 提取所有 `type === 'text'` 的块并拼接。
- 最多收集 20 条。

#### 步骤 D：提取代码块（copy.tsx:30）
```ts
function extractCodeBlocks(markdown: string): CodeBlock[] {
  const tokens = marked.lexer(stripPromptXMLTags(markdown));
  // 遍历 tokens，收集 type === 'code' 的 Token
}
```
- 先调用 `stripPromptXMLTags` 移除内部 XML 标签（如 `<commit_analysis>`），避免它们干扰 markdown 解析。
- 使用 `marked.lexer` 进行词法分析，提取 `Tokens.Code`。

#### 步骤 E：剪贴板与文件写入（copy.tsx:81）
```ts
async function copyOrWriteToFile(text: string, filename: string): Promise<string> {
  const raw = await setClipboard(text);
  if (raw) process.stdout.write(raw);
  // 同时写入 /tmp/claude/{filename}
  const filePath = await writeToFile(text, filename);
  return `Copied to clipboard (${charCount} characters, ${lineCount} lines)\nAlso written to ${filePath}`;
}
```

`setClipboard`（`src/ink/termio/osc.ts:138`）实现了多层 fallback 策略：
1. **本地原生工具**（非 SSH 时）：macOS 用 `pbcopy`，Linux 探测 `wl-copy`/`xclip`/`xsel`，Windows 用 `clip.exe`。
2. **tmux 环境**：调用 `tmux load-buffer`，对 iTerm2 会去掉 `-w` 标志以避免 OSC 52 崩溃。
3. **OSC 52 序列**：向 stdout 写入 `ESC ] 52 ; c ; <base64> BEL`，由终端转发到系统剪贴板。

#### 步骤 F：CopyPicker 交互组件（copy.tsx:120）
CopyPicker 是一个 Ink 组件，渲染：
- 一个 `Select` 选择器（`src/components/CustomSelect/select.tsx`），选项包括 Full response、各代码块、Always copy full response。
- 底部 `Byline` 显示快捷键提示：`Enter to copy · w to write to file · Esc to cancel`。
- 监听键盘事件：
  - `Enter` → `handleSelect` → 复制选中项。
  - `w` → `handleWrite` → 仅写入文件。
  - `Esc` → `onDone('Copy cancelled', { display: 'system' })`。

当选择 "Always copy full response" 时：
```ts
if (!getGlobalConfig().copyFullResponse) {
  saveGlobalConfig(c => ({ ...c, copyFullResponse: true }));
}
```

### 3.4 文件扩展名安全处理（copy.tsx:62）
```ts
export function fileExtension(lang: string | undefined): string {
  const sanitized = lang.replace(/[^a-zA-Z0-9]/g, '');
  if (sanitized && sanitized !== 'plaintext') {
    return `.${sanitized}`;
  }
  return '.txt';
}
```
- 显式过滤掉非字母数字字符，防止通过语言标识符进行路径遍历（如 ```../../etc/passwd）。

---

## 4. 关键代码路径与文件引用

### 4.1 命令注册与调度
| 文件 | 作用 |
|------|------|
| `src/commands.ts:12` | `import copy from './commands/copy/index.js'` |
| `src/commands.ts:269` | 将 `copy` 加入 `COMMANDS` 数组 |
| `src/commands.ts:629` | `copy` 被列入 `REMOTE_SAFE_COMMANDS` |
| `src/utils/processUserInput/processSlashCommand.tsx:551` | `local-jsx` 命令的统一执行框架 |

### 4.2 copy 命令实现
| 文件 | 作用 |
|------|------|
| `src/commands/copy/index.ts` | 命令元数据与懒加载入口 |
| `src/commands/copy/copy.tsx:334` | `call` 函数，命令主入口 |
| `src/commands/copy/copy.tsx:50` | `collectRecentAssistantTexts` |
| `src/commands/copy/copy.tsx:30` | `extractCodeBlocks` |
| `src/commands/copy/copy.tsx:120` | `CopyPicker` 组件 |
| `src/commands/copy/copy.tsx:81` | `copyOrWriteToFile` |
| `src/commands/copy/copy.tsx:73` | `writeToFile` |
| `src/commands/copy/copy.tsx:62` | `fileExtension` |

### 4.3 依赖工具函数
| 文件 | 作用 |
|------|------|
| `src/utils/messages.ts:2893` | `extractTextContent` — 从 content blocks 提取文本 |
| `src/utils/messages.ts:2761` | `stripPromptXMLTags` — 移除内部 XML 标签 |
| `src/utils/stringUtils.ts:54` | `countCharInString` — 统计字符出现次数（用于计算行数） |
| `src/utils/config.ts:462` | `GlobalConfig.copyFullResponse` 定义 |
| `src/utils/config.ts:621` | `copyFullResponse` 默认值 `false` |
| `src/utils/config.ts:660` | `copyFullResponse` 被列入 `GLOBAL_CONFIG_KEYS` |
| `src/ink/termio/osc.ts:138` | `setClipboard` — 跨平台剪贴板写入 |
| `src/ink/stringWidth.ts` | `stringWidth` — 计算终端显示宽度（用于截断标签） |

### 4.4 UI 组件依赖
| 文件 | 作用 |
|------|------|
| `src/components/CustomSelect/select.tsx` | `Select` / `OptionWithDescription` — 选择器组件 |
| `src/components/design-system/KeyboardShortcutHint.tsx` | 底部快捷键提示 |
| `src/components/design-system/Byline.tsx` | 用 middot 连接多个提示 |
| `src/components/design-system/Pane.tsx` | 命令面板的容器边框 |

### 4.5 配置 UI
| 文件 | 作用 |
|------|------|
| `src/components/Settings/Config.tsx:594` | `copyFullResponse` 的设置项 UI |

---

## 5. 依赖与外部交互

### 5.1 运行时依赖
- **`marked`**：用于解析 assistant 消息中的 markdown，提取代码块。
- **`react/compiler-runtime`**：整个 `copy.tsx` 经过 React Compiler 编译，使用 `_c` 进行 memoization。
- **`fs/promises`**：`mkdir` / `writeFile` 用于写入临时文件。
- **`os.tmpdir()`**：临时目录路径，拼接为 `/tmp/claude`（或平台等价路径）。
- **`Buffer`**：在 `setClipboard` 中用于 base64 编码 OSC 52 载荷。

### 5.2 外部进程交互
`setClipboard` 可能触发以下子进程（均通过 `execFileNoThrow` 异步执行，失败静默）：
- `pbcopy`（macOS）
- `wl-copy`（Linux Wayland）
- `xclip -selection clipboard`（Linux X11）
- `xsel --clipboard --input`（Linux X11 fallback）
- `clip.exe`（Windows）
- `tmux load-buffer`（tmux 环境）

### 5.3 配置系统交互
- 读取：`getGlobalConfig()`（`src/utils/config.ts`）
- 写入：`saveGlobalConfig(updater)`（`src/utils/config.ts`）
- 配置持久化到 `~/.claude.json`（通过 `getGlobalClaudeFile`）。

### 5.4 分析/遥测交互
- `logEvent('tengu_copy', { ... })`：在以下场景触发：
  - 直接复制完整回复（`always: config.copyFullResponse`）
  - 选择 "Always copy full response"
  - 选择某个代码块（`selected_block`, `block_count`, `message_age`）
  - 按 `w` 键写入文件（额外标记 `write_shortcut: true`）

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### A. 剪贴板写入的可靠性问题
`setClipboard` 虽然实现了多层 fallback，但 OSC 52 在很多终端默认关闭（如 iTerm2、部分 VS Code 终端），且 tmux 需要 `allow-passthrough on`。虽然同时写入了临时文件，但**用户可能只注意到 "Copied to clipboard" 的提示，而实际剪贴板并未更新**，导致困惑。

> 建议：在 UI 提示中根据 `getClipboardPath()` 的返回值区分可信度，例如对 `osc52` 路径提示 "Clipboard best-effort (also saved to file)"。

#### B. `marked.lexer` 的解析边界
`extractCodeBlocks` 依赖 `marked.lexer` 识别代码块。如果 assistant 消息中的代码块使用了非标准格式（如缩进代码块而非围栏代码块），`marked` 可能将其识别为 `code` 但 `lang` 为 `undefined`；如果代码块内部包含被错误转义的反引号，解析结果可能不准确。

> 建议：增加对缩进代码块的显式测试，或考虑使用更严格的 markdown parser。

#### C. 临时文件路径的并发与清理
所有 copy 操作都写入固定的 `/tmp/claude/response.md` 或 `copy.{lang}.txt`。多进程并发时可能互相覆盖；且该目录**没有自动清理机制**，长期运行会累积文件。

> 建议：
> 1. 使用带时间戳或随机后缀的文件名避免覆盖。
> 2. 在写入时记录文件列表，会话退出时清理旧文件。

#### D. `fileExtension` 的 sanitize 过于激进
`lang.replace(/[^a-zA-Z0-9]/g, '')` 会移除所有非字母数字字符，例如 `c++` 变成 `c`，`json5` 保持正常。这会导致某些合法语言标识符的文件扩展名丢失语义（如 `c++` → `.c`）。

> 建议：维护一个常见语言到扩展名的白名单映射（如 `c++` → `.cpp`，`objective-c` → `.m`），在 sanitize 之前优先查表。

#### E. React Compiler 编译后代码的可维护性
`copy.tsx` 已被 React Compiler 编译，源码中充斥着 `_c`、`$[n]` 等自动生成的 memoization 代码。虽然运行时有性能优势，但**人工阅读和调试难度显著增加**，且目前没有看到针对该模块的单元测试。

> 建议：
> 1. 为 `collectRecentAssistantTexts`、`extractCodeBlocks`、`fileExtension` 等纯函数补充单元测试（这些函数不依赖 Ink UI，易于测试）。
> 2. 在 CI 中确保编译后的输出与源 TSX 保持一致性校验。

### 6.2 边界行为

| 场景 | 行为 |
|------|------|
| 没有 assistant 消息 | `onDone('No assistant message to copy')` |
| `/copy 0` 或 `/copy abc` | 返回用法错误：`Usage: /copy [N] where N is 1 (latest), 2, 3, …` |
| `/copy 999` 但只有 3 条消息 | 返回 `Only 3 assistant messages available to copy` |
| 消息只有 tool_use 没有 text | `extractTextContent` 返回空字符串，该消息被跳过 |
| 代码块语言为空 | `fileExtension` 返回 `.txt` |
| 按 `w` 写入文件失败 | `onDone('Failed to write file: ${e.message}')` |
| `copyFullResponse = true` | 永远跳过 picker，直接复制完整回复 |

### 6.3 架构改进建议

1. **将纯逻辑从 UI 中剥离**：`collectRecentAssistantTexts`、`extractCodeBlocks`、`fileExtension` 目前与 `CopyPicker` 定义在同一个文件。建议拆分为 `copy.utils.ts`，方便测试和复用。
2. **增加测试覆盖**：当前未找到针对 copy 命令的单元测试。建议至少覆盖：
   - `collectRecentAssistantTexts` 的过滤与排序逻辑。
   - `extractCodeBlocks` 对各种 markdown 输入的解析。
   - `fileExtension` 的安全性与正确性。
   - `call` 函数在 `copyFullResponse` 为 true/false 时的分支行为。
3. **Bridge 安全扩展**：如果产品希望允许手机/网页端用户也能复制消息，需要评估将 `copy` 加入 `BRIDGE_SAFE_COMMANDS` 的可行性。但由于 `local-jsx` 命令会在本地渲染 Ink UI，远程客户端无法显示该 picker，因此需要为 bridge 场景提供一个纯文本 fallback 路径。
