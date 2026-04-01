# src/ink/termio 目录研究文档

## 1. 场景与职责

### 1.1 模块定位

`src/ink/termio` 是一个 **ANSI 转义序列解析与生成库**，为终端 UI 框架（Ink）提供底层终端通信能力。该模块负责：

- **输入解析**：将终端输入流中的 ANSI 转义序列解析为结构化语义动作（Actions）
- **输出生成**：生成符合 ANSI/ECMA-48 标准的控制序列，控制光标、样式、屏幕等
- **跨终端兼容**：处理不同终端（iTerm2、Kitty、Ghostty、tmux、VS Code 等）的特性和差异

### 1.2 使用场景

| 场景 | 说明 |
|------|------|
| 渲染管道 | Ink 组件渲染时生成 CSI/OSC 序列控制光标位置和文本样式 |
| 键盘输入 | 解析用户按键、鼠标事件、粘贴内容等终端输入 |
| 终端特性检测 | 查询终端支持的特性（同步更新、扩展键、鼠标追踪等） |
| 剪贴板集成 | 通过 OSC 52 序列或原生工具与系统剪贴板交互 |
| 超链接支持 | 生成 OSC 8 超链接序列，支持终端内可点击链接 |

### 1.3 架构位置

```
┌─────────────────────────────────────────────────────────────┐
│  应用层 (App.tsx, Commands, Components)                      │
├─────────────────────────────────────────────────────────────┤
│  Ink 框架层 (src/ink/)                                       │
│  ├── Ansi.tsx       - ANSI 文本渲染组件                      │
│  ├── parse-keypress.ts - 键盘输入解析器                      │
│  ├── terminal.ts    - 终端能力检测与输出写入                 │
│  ├── screen.ts      - 屏幕缓冲区管理                         │
│  └── termio/        ★ 本模块                                 │
│      ├── parser.ts  - 语义解析器                             │
│      ├── tokenize.ts- 词法分词器                             │
│      ├── csi.ts     - CSI 序列生成器                         │
│      ├── osc.ts     - OSC 序列生成器与剪贴板                 │
│      ├── sgr.ts     - SGR 样式解析器                         │
│      └── ...                                                   │
├─────────────────────────────────────────────────────────────┤
│  终端 (iTerm2, Kitty, tmux, VS Code, etc.)                   │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 核心功能模块

| 文件 | 功能 | 关键导出 |
|------|------|----------|
| `types.ts` | 定义语义类型系统 | `TextStyle`, `Action`, `Color`, `CursorAction` |
| `tokenize.ts` | 流式词法分词 | `createTokenizer()`, `Tokenizer` |
| `parser.ts` | 语义解析与 Grapheme 处理 | `Parser` 类 |
| `ansi.ts` | ANSI C0 控制字符常量 | `C0`, `ESC_TYPE`, `isC0()` |
| `csi.ts` | CSI 序列生成与解析 | `csi()`, `cursorMove()`, `eraseLines()` |
| `osc.ts` | OSC 序列生成与剪贴板 | `osc()`, `setClipboard()`, `link()` |
| `sgr.ts` | SGR 样式参数解析 | `applySGR()` |
| `esc.ts` | ESC 序列解析 | `parseEsc()` |
| `dec.ts` | DEC 私有模式常量 | `DEC`, `decset()`, `decreset()` |

### 2.2 功能详细说明

#### 2.2.1 词法分词 (tokenize.ts)

**目的**：将原始输入流分割为文本块和转义序列块，为后续解析提供边界。

**支持的序列类型**：
- CSI (Control Sequence Introducer): `ESC [` ... 最终字节
- OSC (Operating System Command): `ESC ]` ... BEL 或 `ESC \`
- ESC: `ESC` + 最终字节（如 `ESC 7` 保存光标）
- SS3: `ESC O` + 单个字节（应用模式光标键）
- DCS/APC: 设备控制字符串/应用私有命令

**特殊处理**：
- X10 鼠标事件：当 `x10Mouse: true` 时，识别 `CSI M` + 3 字节载荷
- 不完整序列缓冲：流式输入时保持状态，等待后续数据

#### 2.2.2 语义解析 (parser.ts)

**目的**：将分词后的转义序列转换为高层次的语义动作。

**解析流程**：
```
输入字符串 → Tokenizer.feed() → Token[] → Parser.processToken() → Action[]
```

**支持的 Action 类型**：
| Action | 说明 |
|--------|------|
| `text` | 带样式的 Grapheme 序列 |
| `cursor` | 光标移动、显示/隐藏、样式设置 |
| `erase` | 擦除显示/行/字符 |
| `scroll` | 滚动区域设置 |
| `mode` | 交替屏幕、括号粘贴、鼠标追踪、焦点事件 |
| `link` | 超链接开始/结束 (OSC 8) |
| `title` | 窗口标题设置 |
| `tabStatus` | Tab 状态指示器 (OSC 21337) |
| `sgr` | 样式更新（内部处理，不输出） |
| `bell` | 响铃字符 |
| `reset` | 完整终端重置 |

**Grapheme 处理**：
- 使用 `Intl.Segmenter` 进行 Unicode Grapheme 分割
- 计算显示宽度：Emoji 和东亚宽字符占 2 列，其他占 1 列

#### 2.2.3 样式系统 (sgr.ts + types.ts)

**TextStyle 结构**：
```typescript
type TextStyle = {
  bold: boolean
  dim: boolean
  italic: boolean
  underline: UnderlineStyle  // 'none' | 'single' | 'double' | 'curly' | 'dotted' | 'dashed'
  blink: boolean
  inverse: boolean
  hidden: boolean
  strikethrough: boolean
  overline: boolean
  fg: Color  // named | indexed | rgb | default
  bg: Color
  underlineColor: Color
}
```

**SGR 参数支持**：
- 基础样式：粗体(1)、暗淡(2)、斜体(3)、下划线(4)、闪烁(5/6)、反色(7)、隐藏(8)、删除线(9)、上划线(53)
- 256 色：前景(38;5;n)、背景(48;5;n)
- RGB 真彩色：前景(38;2;r;g;b)、背景(48;2;r;g;b)
- 下划线颜色：58;2;r;g;b 或 58;5;n
-  colon 分隔语法支持：`38:2::r:g:b`

#### 2.2.4 剪贴板集成 (osc.ts)

**多路径剪贴板写入策略**：

| 环境 | 策略 | 说明 |
|------|------|------|
| macOS 本地 | `pbcopy` + OSC 52 | 双保险，pbcopy 优先执行 |
| tmux | `tmux load-buffer -w` + DCS 透传 OSC 52 | 利用 tmux 缓冲区，-w 标志外传 |
| Linux | `wl-copy`/`xclip`/`xsel` + OSC 52 | 自动探测可用工具 |
| Windows | `clip.exe` + OSC 52 | |
| SSH 远程 | 仅 OSC 52 | 避免写入远程机器剪贴板 |

**iTerm2 特殊处理**：
- 避免使用 `-w` 标志（会导致 SSH 下崩溃）
- 使用显式 `c` 参数代替空参数

#### 2.2.5 终端能力检测 (csi.ts + dec.ts)

**同步更新 (DEC 2026)**：
- 支持终端：iTerm2、WezTerm、Warp、Ghostty、VS Code、Alacritty、Kitty、Windows Terminal
- 序列：`BSU` (ESC[?2026h) / `ESU` (ESC[?2026l)

**扩展键支持**：
- Kitty 键盘协议：`CSI >1u` / `CSI <u`
- xterm modifyOtherKeys：`CSI >4;2m` / `CSI >4m`

**鼠标追踪模式**：
- 1000: 基本按钮报告
- 1002: 按钮+拖动报告
- 1003: 所有移动报告
- 1006: SGR 格式（支持大于 223 的坐标）

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 Token 结构 (tokenize.ts)
```typescript
type Token =
  | { type: 'text'; value: string }
  | { type: 'sequence'; value: string }
```

#### 3.1.2 Action 联合类型 (types.ts)
```typescript
type Action =
  | { type: 'text'; graphemes: Grapheme[]; style: TextStyle }
  | { type: 'cursor'; action: CursorAction }
  | { type: 'erase'; action: EraseAction }
  | { type: 'scroll'; action: ScrollAction }
  | { type: 'mode'; action: ModeAction }
  | { type: 'link'; action: LinkAction }
  | { type: 'title'; action: TitleAction }
  | { type: 'tabStatus'; action: TabStatusAction }
  | { type: 'sgr'; params: string }
  | { type: 'bell' }
  | { type: 'reset' }
  | { type: 'unknown'; sequence: string }
```

#### 3.1.3 Color 类型 (types.ts)
```typescript
type Color =
  | { type: 'named'; name: NamedColor }
  | { type: 'indexed'; index: number }  // 0-255
  | { type: 'rgb'; r: number; g: number; b: number }
  | { type: 'default' }
```

### 3.2 关键流程

#### 3.2.1 流式解析流程

```typescript
// 创建解析器实例
const parser = new Parser()

// 增量输入处理
const actions1 = parser.feed('\x1b[31mred')     // 返回部分 actions
const actions2 = parser.feed(' text\x1b[0m')    // 继续处理，保持样式状态

// Parser 内部状态
class Parser {
  private tokenizer: Tokenizer     // 词法分词器状态
  style: TextStyle                 // 当前文本样式
  inLink: boolean                  // 是否在超链接内
  linkUrl: string | undefined      // 当前链接 URL
}
```

#### 3.2.2 CSI 序列生成流程

```typescript
// csi 函数构建序列
export function csi(...args: (string | number)[]): string {
  if (args.length === 0) return CSI_PREFIX        // "\x1b["
  if (args.length === 1) return `${CSI_PREFIX}${args[0]}`
  const params = args.slice(0, -1)
  const final = args[args.length - 1]
  return `${CSI_PREFIX}${params.join(SEP)}${final}`  // SEP = ';'
}

// 示例
 cursorUp(3)      // "\x1b[3A"
 cursorPosition(10, 20)  // "\x1b[10;20H"
 eraseLines(2)    // "\x1b[2K\x1b[1A\x1b[2K\x1b[G"
```

#### 3.2.3 剪贴板写入流程

```typescript
async function setClipboard(text: string): Promise<string> {
  const b64 = Buffer.from(text, 'utf8').toString('base64')
  const raw = osc(OSC.CLIPBOARD, 'c', b64)  // ESC ] 52 ; c ; <base64> BEL

  // 1. 本地安全网：优先执行原生复制工具（非 SSH 时）
  if (!process.env['SSH_CONNECTION']) copyNative(text)

  // 2. tmux 环境：加载到 tmux 缓冲区
  const tmuxBufferLoaded = await tmuxLoadBuffer(text)
  if (tmuxBufferLoaded) {
    // 返回 DCS 透传的 OSC 52
    return tmuxPassthrough(`${ESC}]52;c;${b64}${BEL}`)
  }

  // 3. 回退到原始 OSC 52
  return raw
}
```

### 3.3 协议实现细节

#### 3.3.1 X10 鼠标事件处理 (tokenize.ts)

```typescript
// X10 鼠标：CSI M + 3 字节 (Cb+32, Cx+32, Cy+32)
// 仅在 stdin 输入时启用（x10Mouse: true）
if (
  x10Mouse &&
  code === 0x4d /* M */ &&
  i - seqStart === 2 &&
  data.charCodeAt(i + 1) >= 0x20 &&
  data.charCodeAt(i + 2) >= 0x20 &&
  data.charCodeAt(i + 3) >= 0x20
) {
  i += 4
  emitSequence(data.slice(seqStart, i))
}
```

**已知限制**：X10 坐标上限为 223（UTF-8 编码问题），现代终端使用 SGR 格式(1006)解决。

#### 3.3.2 SGR 鼠标事件处理 (parse-keypress.ts)

```typescript
// SGR 格式：CSI < btn ; col ; row M/m
// M = 按下, m = 释放
const SGR_MOUSE_RE = /^\x1b\[<(\d+);(\d+);(\d+)([Mm])$/

function parseMouseEvent(s: string): ParsedMouse | null {
  const match = SGR_MOUSE_RE.exec(s)
  if (!match) return null
  const button = parseInt(match[1]!, 10)
  if ((button & 0x40) !== 0) return null  // 滚轮事件作为 ParsedKey
  return {
    kind: 'mouse',
    button,
    action: match[4] === 'M' ? 'press' : 'release',
    col: parseInt(match[2]!, 10),
    row: parseInt(match[3]!, 10),
    sequence: s,
  }
}
```

#### 3.3.3 括号粘贴模式

```typescript
// 粘贴开始：CSI 200 ~
// 粘贴结束：CSI 201 ~
export const PASTE_START = csi('200~')
export const PASTE_END = csi('201~')

// parse-keypress.ts 中的处理
if (token.value === PASTE_START) {
  inPaste = true
  pasteBuffer = ''
} else if (token.value === PASTE_END) {
  keys.push(createPasteKey(pasteBuffer))
  inPaste = false
}
```

#### 3.3.4 OSC 8 超链接

```typescript
// 开始链接：OSC 8 ; params ; url ST
// 结束链接：OSC 8 ; ; ST
export function link(url: string, params?: Record<string, string>): string {
  if (!url) return LINK_END
  const p = { id: osc8Id(url), ...params }  // 自动生成 id 用于行包装
  const paramStr = Object.entries(p)
    .map(([k, v]) => `${k}=${v}`)
    .join(':')
  return osc(OSC.HYPERLINK, paramStr, url)
}

// FNV-1a 哈希生成链接 ID
function osc8Id(url: string): string {
  let h = 0
  for (let i = 0; i < url.length; i++)
    h = ((h << 5) - h + url.charCodeAt(i)) | 0
  return (h >>> 0).toString(36)
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件引用图

```
termio.ts (入口)
├── parser.ts
│   ├── tokenize.ts
│   ├── ansi.ts
│   ├── csi.ts
│   ├── sgr.ts
│   ├── osc.ts
│   ├── esc.ts
│   └── dec.ts
└── types.ts
```

### 4.2 调用方引用

#### 4.2.1 主要调用方

| 调用方 | 引用内容 | 用途 |
|--------|----------|------|
| `src/ink/Ansi.tsx` | `Parser`, `TextStyle`, `Color` | 解析 ANSI 字符串并渲染为 Ink 组件 |
| `src/ink/parse-keypress.ts` | `createTokenizer`, `PASTE_START/END` | 键盘输入解析，支持粘贴模式 |
| `src/ink/terminal.ts` | `cursorMove`, `eraseLines`, `BSU/ESU`, `link` | 终端输出写入 |
| `src/ink/tabstops.ts` | `createTokenizer` | Tab 字符展开 |
| `src/ink/screen.ts` | `BEL`, `ESC`, `SEP` | 屏幕缓冲区管理 |
| `src/ink/ink.tsx` | CSI/DEC/OSC 生成函数 | 主渲染循环 |
| `src/ink/components/App.tsx` | 键盘/鼠标/焦点模式常量 | 终端模式设置 |

#### 4.2.2 剪贴板调用方

| 调用方 | 用途 |
|--------|------|
| `src/commands/copy/copy.tsx` | 复制命令 |
| `src/components/Passes/Passes.tsx` | Pass 复制 |
| `src/components/ExportDialog.tsx` | 导出内容复制 |
| `src/screens/REPL.tsx` | REPL 复制 |
| `src/screens/ResumeConversation.tsx` | 会话恢复复制 |

### 4.3 关键代码路径示例

#### 路径 1：ANSI 文本渲染
```
Ansi.tsx:parseToSpans()
  → Parser.feed() [parser.ts:287]
    → Tokenizer.feed() [tokenize.ts:63]
    → processToken() [parser.ts:299]
      → processText() / processSequence()
        → parseCSI() / parseOSC() / parseEsc()
          → applySGR() [sgr.ts:127]
```

#### 路径 2：键盘输入处理
```
App.tsx (stdin 事件)
  → parseMultipleKeypresses() [parse-keypress.ts:213]
    → Tokenizer.feed() [tokenize.ts:63] (x10Mouse: true)
    → parseKeypress() / parseMouseEvent() / parseTerminalResponse()
```

#### 路径 3：终端输出写入
```
ink.tsx:renderToScreen()
  → writeDiffToTerminal() [terminal.ts:190]
    → 拼接 CSI/DEC/OSC 序列
    → terminal.stdout.write()
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖

| 依赖模块 | 用途 |
|----------|------|
| `src/utils/intl.ts` | `getGraphemeSegmenter()` - Unicode Grapheme 分割 |
| `src/utils/env.ts` | `env.terminal` - 终端类型检测 |
| `src/utils/execFileNoThrow.ts` | 剪贴板工具执行 (pbcopy, wl-copy, etc.) |

### 5.2 外部依赖

| 依赖 | 用途 |
|------|------|
| `node:buffer` | `Buffer` - Base64 编码用于 OSC 52 |

### 5.3 环境变量依赖

| 变量 | 用途 |
|------|------|
| `TERM_PROGRAM` | 终端类型检测 (iTerm.app, vscode, etc.) |
| `TERM` | 终端类型回退检测 |
| `TMUX` | tmux 环境检测，影响 DCS 透传 |
| `STY` | GNU screen 检测 |
| `SSH_CONNECTION` | SSH 会话检测，禁用原生剪贴板 |
| `WT_SESSION` | Windows Terminal 检测 |
| `KITTY_WINDOW_ID` | Kitty 终端检测 |
| `VTE_VERSION` | VTE 终端版本检测 |
| `USER_TYPE` | Tab 状态功能开关 (ant-only) |

### 5.4 终端交互协议

| 协议 | 支持状态 | 说明 |
|------|----------|------|
| ECMA-48 / ANSI X3.64 | 完整 | 基础控制序列 |
| OSC 8 (超链接) | 完整 | 终端内超链接 |
| OSC 52 (剪贴板) | 完整 | 读写系统剪贴板 |
| OSC 21337 (Tab 状态) | 部分 | Ant 内部扩展 |
| Kitty 键盘协议 | 完整 | CSI u 扩展键 |
| xterm modifyOtherKeys | 完整 | CSI >4;2m |
| SGR 鼠标 (1006) | 完整 | 高精度鼠标坐标 |
| X10 鼠标 (1000/1002) | 部分 | 仅滚轮事件 |
| DEC 2026 (同步更新) | 完整 | 防闪烁更新 |
| 括号粘贴 (2004) | 完整 | 粘贴内容识别 |
| 焦点事件 (1004) | 完整 | 窗口焦点变化 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 X10 鼠标坐标限制
- **问题**：X10 格式使用 UTF-8 编码坐标，在列 162-191、行 96-159 时两字节坐标会合并为一个字符，导致长度检查失败
- **代码位置**：`tokenize.ts:221-227`
- **缓解**：现代终端使用 SGR 格式(1006)避免此问题

#### 6.1.2 tmux OSC 52 崩溃问题
- **问题**：iTerm2 + tmux + SSH 环境下，tmux 的 OSC 52 发射会导致崩溃
- **代码位置**：`osc.ts:92-95`
- **缓解**：检测到 `LC_TERMINAL === 'iTerm2'` 时省略 `-w` 标志

#### 6.1.3 剪贴板竞争条件
- **问题**：快速切换窗口后粘贴可能获取旧内容
- **代码位置**：`osc.ts:147-150`
- **缓解**：pbcopy 在 tmux 等待前执行，减少延迟

#### 6.1.4 终端检测不可靠
- **问题**：`TERM_PROGRAM` 不通过 SSH 转发，远程会话检测失败
- **缓解**：使用 XTVERSION 查询 (CSI > 0 q) 通过 pty 获取真实终端信息

### 6.2 边界情况

#### 6.2.1 不完整序列处理
```typescript
// tokenize.ts:306-316
if (result.state === 'ground') {
  flushText()
} else if (flush) {
  // 强制输出不完整序列
  const remaining = data.slice(seqStart)
  if (remaining) tokens.push({ type: 'sequence', value: remaining })
} else {
  // 缓冲等待下次输入
  result.buffer = data.slice(seqStart)
}
```

#### 6.2.2 样式状态重置
- `\x1b[0m` (SGR 0) 完全重置所有样式
- `\x1b[c` (RIS) 完整终端重置

#### 6.2.3 空粘贴处理
```typescript
// parse-keypress.ts:237-240
// 即使粘贴内容为空也发射粘贴键，允许下游处理空粘贴
keys.push(createPasteKey(pasteBuffer))
```

### 6.3 改进建议

#### 6.3.1 性能优化

1. **Tokenizer 预分配**：当前使用字符串拼接累积缓冲区，可考虑使用数组 join
2. **SGR 解析缓存**：常见 SGR 序列（如 `\x1b[31m`）可缓存解析结果
3. **Grapheme 宽度缓存**：重复字符的宽度计算可缓存

#### 6.3.2 功能扩展

1. **更多 OSC 序列支持**：
   - OSC 7 (当前工作目录报告)
   - OSC 133 (语义提示标记)
   - OSC 777 (Ghostty 通知)

2. **图像协议支持**：
   - Kitty 图像协议
   - iTerm2 图像协议
   - Sixel 图形

3. **更完善的鼠标支持**：
   - 完整 X10 鼠标点击/拖动解析
   - 鼠标悬停事件

#### 6.3.3 代码质量

1. **测试覆盖**：当前无单元测试，建议添加：
   - Tokenizer 状态机测试
   - SGR 解析边界情况
   - 剪贴板路径模拟

2. **类型安全**：
   - `parseCSIParams` 返回 `number[]`，可考虑使用更严格的类型
   - CSI 最终字节使用 magic number，可改为枚举

3. **文档完善**：
   - 添加更多序列格式示例
   - 终端兼容性矩阵

### 6.4 维护注意事项

1. **终端兼容性**：新增序列前需验证主流终端支持情况
2. **SSH 场景**：功能测试需覆盖本地和 SSH 两种环境
3. **tmux 兼容性**：任何 OSC 序列变更都需测试 tmux 透传
4. **多路复用器**：screen/tmux/Zellij 的行为差异需记录

---

## 附录：文件清单

| 文件 | 行数 | 说明 |
|------|------|------|
| `types.ts` | 236 | 类型定义 |
| `tokenize.ts` | 319 | 词法分词器 |
| `parser.ts` | 394 | 语义解析器 |
| `ansi.ts` | 75 | ANSI 常量 |
| `csi.ts` | 319 | CSI 序列 |
| `sgr.ts` | 308 | SGR 解析 |
| `osc.ts` | 493 | OSC 序列与剪贴板 |
| `esc.ts` | 67 | ESC 解析 |
| `dec.ts` | 60 | DEC 模式 |
| **总计** | **2271** | |
