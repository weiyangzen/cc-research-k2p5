# src/vim 目录深度研究文档

## 1. 场景与职责

### 1.1 定位
`src/vim` 目录实现了 Claude Code CLI 的 **Vim 模式输入系统**，为用户提供类 Vim 的文本编辑体验。该模块是终端交互层的关键组件，负责处理用户在提示符输入框中的键盘输入，支持 INSERT 和 NORMAL 两种模式切换。

### 1.2 核心职责

1. **模式管理**：实现 INSERT/NORMAL 双模式状态机，处理模式切换（Escape 进入 NORMAL，i/a/o 等进入 INSERT）
2. **命令解析**：实现完整的 Vim 命令状态机，支持计数前缀（如 `3dd`）、操作符（d/c/y）、动作（h/j/k/l/w/b 等）
3. **文本操作**：实现删除、修改、复制、粘贴、替换等核心编辑操作
4. **光标移动**：支持字符级、单词级、行级、文本对象级等多种粒度移动
5. **持久化状态**：维护寄存器（register）、最后一次查找（lastFind）、最后一次修改（lastChange）等 Vim 记忆
6. **点重复**：实现 `.` 命令，重复上一次修改

### 1.3 使用场景

- 用户在 Claude Code 提示符中启用 Vim 模式（通过 `/vim` 命令或配置）
- 熟悉 Vim 的用户希望使用标准 Vim 键绑定进行提示输入
- 需要高效文本编辑（如快速删除单词、复制行、跳转等）的场景

---

## 2. 功能点目的

### 2.1 文件职责矩阵

| 文件 | 职责 | 对外暴露 |
|------|------|----------|
| `types.ts` | 定义 Vim 状态机所有类型、常量、工厂函数 | `VimState`, `CommandState`, `PersistentState`, `RecordedChange`, 常量集合 |
| `motions.ts` | 实现光标移动解析（motion → cursor position） | `resolveMotion()`, `isInclusiveMotion()`, `isLinewiseMotion()` |
| `operators.ts` | 实现所有操作符执行逻辑（delete/change/yank 等） | `executeOperatorMotion()`, `executeX()`, `executeReplace()`, `OperatorContext` 等 |
| `textObjects.ts` | 实现文本对象查找（iw/aw/i"/a" 等） | `findTextObject()`, `TextObjectRange` |
| `transitions.ts` | 实现状态机转换表，处理所有输入状态流转 | `transition()`, `TransitionContext`, `TransitionResult` |

### 2.2 功能分类

#### 2.2.1 基础移动（Simple Motions）
- 字符级：`h`, `l`, `j`, `k`（含 `gj`/`gk` 屏幕行移动）
- 单词级：`w`, `b`, `e`, `W`, `B`, `E`（word vs WORD 区别）
- 行级：`0`, `^`, `$`, `G`, `gg`
- 查找级：`f`, `F`, `t`, `T`（字符查找），`;`, `,`（重复查找）

#### 2.2.2 操作符（Operators）
- `d` (delete)：删除文本，存入寄存器
- `c` (change)：删除文本并进入 INSERT 模式
- `y` (yank)：复制文本到寄存器

#### 2.2.3 组合命令
- `dd`/`cc`/`yy`：整行操作
- `D`/`C`：删除/修改到行尾
- `>>`/`<<`：缩进
- `x`：删除字符
- `r`：替换字符
- `~`：切换大小写
- `J`：合并行
- `p`/`P`：粘贴

#### 2.2.4 文本对象（Text Objects）
- 单词：`iw`, `aw`, `iW`, `aW`
- 引号：`i"`, `a"`, `i'`, `a'`, `` i` ``, `` a` ``
- 括号：`i(`, `a(`, `i)`, `a)`, `ib`, `ab`, `i[`, `a[`, `i]`, `a]`, `i{`, `a{`, `i}`, `a}`, `iB`, `aB`
- 尖括号：`i<`, `a<`, `i>`, `a>`

#### 2.2.5 模式切换
- `i`：在当前位置进入 INSERT
- `I`：在行首非空白处进入 INSERT
- `a`：在光标后进入 INSERT
- `A`：在行尾进入 INSERT
- `o`/`O`：在下/上方打开新行并进入 INSERT

---

## 3. 具体技术实现

### 3.1 状态机架构

#### 3.1.1 核心状态类型（types.ts）

```typescript
// 顶层状态：INSERT 或 NORMAL
type VimState =
  | { mode: 'INSERT'; insertedText: string }
  | { mode: 'NORMAL'; command: CommandState }

// NORMAL 模式下的命令状态机
type CommandState =
  | { type: 'idle' }
  | { type: 'count'; digits: string }
  | { type: 'operator'; op: Operator; count: number }
  | { type: 'operatorCount'; op: Operator; count: number; digits: string }
  | { type: 'operatorFind'; op: Operator; count: number; find: FindType }
  | { type: 'operatorTextObj'; op: Operator; count: number; scope: TextObjScope }
  | { type: 'find'; find: FindType; count: number }
  | { type: 'g'; count: number }
  | { type: 'operatorG'; op: Operator; count: number }
  | { type: 'replace'; count: number }
  | { type: 'indent'; dir: '>' | '<'; count: number }
```

#### 3.1.2 状态转换流程

状态转换遵循 **"当前状态 + 输入 → 下一状态/执行"** 的模型：

```
idle ──┬─[d/c/y]──► operator ──┬─[motion]──────► execute
       │                       ├─[0-9]────────► operatorCount
       │                       ├─[ia]─────────► operatorTextObj
       │                       └─[fFtT]───────► operatorFind
       │
       ├─[1-9]────► count ────┬─[motion]──────► execute
       │                      └─[0-9]─────────► count (accumulate)
       │
       ├─[fFtT]───► find ─────[char]──────────► execute
       ├─[g]──────► g ────────┬─[g/j/k]──────► execute
       ├─[r]──────► replace ──[char]──────────► execute
       └─[><]─────► indent ───[><]────────────► execute
```

#### 3.1.3 转换实现（transitions.ts）

`transition()` 函数是核心调度器，使用 switch-case 根据 `state.type` 分发到对应的处理函数：

```typescript
export function transition(
  state: CommandState,
  input: string,
  ctx: TransitionContext,
): TransitionResult {
  switch (state.type) {
    case 'idle': return fromIdle(input, ctx)
    case 'count': return fromCount(state, input, ctx)
    case 'operator': return fromOperator(state, input, ctx)
    // ... 其他状态
  }
}
```

每个 `fromXxx` 函数返回 `TransitionResult`：
- `next?: CommandState` - 转换后的新状态
- `execute?: () => void` - 立即执行的副作用

### 3.2 光标移动实现

#### 3.2.1 Motion 解析（motions.ts）

`resolveMotion()` 是纯函数，根据 motion key、当前光标、计数计算目标位置：

```typescript
export function resolveMotion(key: string, cursor: Cursor, count: number): Cursor {
  let result = cursor
  for (let i = 0; i < count; i++) {
    const next = applySingleMotion(key, result)
    if (next.equals(result)) break  // 无法继续移动时停止
    result = next
  }
  return result
}
```

#### 3.2.2 Cursor 类关键方法（utils/Cursor.ts）

Cursor 类提供丰富的导航方法，核心包括：

| 方法 | 功能 |
|------|------|
| `left()`/`right()` | 字符级左右移动，支持 grapheme 簇 |
| `up()`/`down()` | 屏幕行上下移动（考虑折行） |
| `upLogicalLine()`/`downLogicalLine()` | 逻辑行（以 `\n` 分隔）上下移动 |
| `nextVimWord()`/`prevVimWord()` | Vim 单词移动（字母数字下划线 vs 标点 vs 空白） |
| `nextWORD()`/`prevWORD()` | 大 WORD 移动（非空白字符序列） |
| `endOfVimWord()`/`endOfWORD()` | 移动到单词尾 |
| `startOfLogicalLine()`/`endOfLogicalLine()` | 逻辑行首尾 |
| `firstNonBlankInLogicalLine()` | 行首非空白字符 |
| `startOfFirstLine()`/`startOfLastLine()` | 文件首尾 |
| `goToLine(n)` | 跳转到第 n 行 |
| `findCharacter(char, type, count)` | f/F/t/T 查找实现 |

#### 3.2.3 Grapheme 安全处理

所有光标移动都基于 **grapheme 簇**（用户感知的单个字符）而非 code unit：

```typescript
// 使用 Intl.Segmenter 进行 grapheme 分割
private getGraphemeBoundaries(): number[] {
  if (!this.graphemeBoundaries) {
    this.graphemeBoundaries = []
    for (const { index } of getGraphemeSegmenter().segment(this.text)) {
      this.graphemeBoundaries.push(index)
    }
    this.graphemeBoundaries.push(this.text.length)
  }
  return this.graphemeBoundaries
}

// 查找下一个 grapheme 边界
nextOffset(offset: number): number {
  return this.withCache(`next:${offset}`, () => {
    const boundaries = this.getGraphemeBoundaries()
    return this.binarySearchBoundary(boundaries, offset, true)
  })
}
```

### 3.3 操作符执行

#### 3.3.1 OperatorContext 接口

操作符执行通过 context 对象与外部交互，实现依赖注入：

```typescript
export type OperatorContext = {
  cursor: Cursor           // 当前光标位置
  text: string            // 当前文本内容
  setText: (text: string) => void           // 设置新文本
  setOffset: (offset: number) => void       // 设置光标偏移
  enterInsert: (offset: number) => void     // 进入 INSERT 模式
  getRegister: () => string                 // 获取寄存器内容
  setRegister: (content: string, linewise: boolean) => void  // 设置寄存器
  getLastFind: () => { type: FindType; char: string } | null  // 获取上次查找
  setLastFind: (type: FindType, char: string) => void        // 设置上次查找
  recordChange: (change: RecordedChange) => void  // 记录修改（用于 . 重复）
}
```

#### 3.3.2 操作符执行流程

以 `executeOperatorMotion` 为例：

```typescript
export function executeOperatorMotion(
  op: Operator,
  motion: string,
  count: number,
  ctx: OperatorContext,
): void {
  // 1. 解析 motion 得到目标位置
  const target = resolveMotion(motion, ctx.cursor, count)
  if (target.equals(ctx.cursor)) return

  // 2. 计算操作范围（考虑 inclusive/exclusive/linewise）
  const range = getOperatorRange(ctx.cursor, target, motion, op, count)
  
  // 3. 应用操作符
  applyOperator(op, range.from, range.to, ctx, range.linewise)
  
  // 4. 记录修改用于 . 重复
  ctx.recordChange({ type: 'operator', op, motion, count })
}
```

#### 3.3.3 范围计算的特殊处理

`getOperatorRange` 处理 Vim 的复杂边界规则：

```typescript
function getOperatorRange(cursor, target, motion, op, count) {
  // 特殊 case: cw/cW 修改到单词尾，不包括下一个单词首
  if (op === 'change' && (motion === 'w' || motion === 'W')) {
    // 复杂计算：移动 count-1 个单词，然后找单词尾
  }
  
  // Linewise motion：扩展到整行
  if (isLinewiseMotion(motion)) {
    linewise = true
    // 扩展到包含换行符
  }
  
  // Inclusive motion：包含目标字符
  if (isInclusiveMotion(motion) && cursor.offset <= target.offset) {
    to = cursor.measuredText.nextOffset(to)
  }
  
  // Image reference 处理：确保不留下部分 placeholder
  from = cursor.snapOutOfImageRef(from, 'start')
  to = cursor.snapOutOfImageRef(to, 'end')
}
```

### 3.4 文本对象实现

#### 3.4.1 文本对象类型（textObjects.ts）

```typescript
const PAIRS: Record<string, [string, string]> = {
  '(': ['(', ')'], ')': ['(', ')'], b: ['(', ')'],
  '[': ['[', ']'], ']': ['[', ']'],
  '{': ['{', '}'], '}': ['{', '}'], B: ['{', '}'],
  '<': ['<', '>'], '>': ['<', '>'],
  '"': ['"', '"'], "'": ["'", "'"], '`': ['`', '`'],
}
```

#### 3.4.2 查找算法

- **单词对象** (`iw`/`aw`)：基于字符分类（word char / whitespace / punctuation）扫描
- **引号对象** (`i"`/`a"`)：在当前行内配对引号，按位置 0-1, 2-3 配对
- **括号对象** (`i(`/`a(`)：从光标位置向前找开括号，向后找闭括号，支持嵌套计数

### 3.5 点重复实现

#### 3.5.1 修改记录类型

```typescript
export type RecordedChange =
  | { type: 'insert'; text: string }
  | { type: 'operator'; op: Operator; motion: string; count: number }
  | { type: 'operatorTextObj'; op: Operator; objType: string; scope: TextObjScope; count: number }
  | { type: 'operatorFind'; op: Operator; find: FindType; char: string; count: number }
  | { type: 'replace'; char: string; count: number }
  | { type: 'x'; count: number }
  | { type: 'toggleCase'; count: number }
  | { type: 'indent'; dir: '>' | '<'; count: number }
  | { type: 'openLine'; direction: 'above' | 'below' }
  | { type: 'join'; count: number }
```

#### 3.5.2 重放逻辑（useVimInput.ts）

```typescript
function replayLastChange(): void {
  const change = persistentRef.current.lastChange
  if (!change) return

  const cursor = Cursor.fromText(props.value, props.columns, textInput.offset)
  const ctx = createOperatorContext(cursor, true)  // true = isReplay，不记录修改

  switch (change.type) {
    case 'insert': /* 直接插入文本 */
    case 'x': /* 执行 delete */
    case 'operator': /* 执行操作符 motion */
    // ... 其他 case
  }
}
```

### 3.6 与 React 集成

#### 3.6.1 useVimInput Hook

`useVimInput` 是 Vim 模式与 React 组件的桥梁：

```typescript
export function useVimInput(props: UseVimInputProps): VimInputState {
  // 使用 ref 存储状态（避免不必要的重渲染）
  const vimStateRef = React.useRef<VimState>(createInitialVimState())
  const persistentRef = React.useRef<PersistentState>(createInitialPersistentState())
  const [mode, setMode] = useState<VimMode>('INSERT')

  // 委托给 useTextInput 处理基础输入
  const textInput = useTextInput({ ...props, inputFilter: undefined })

  // 处理 Vim 输入
  function handleVimInput(rawInput: string, key: Key): void {
    // Escape 处理、模式切换、状态机转换等
  }

  return { ...textInput, onInput: handleVimInput, mode, setMode }
}
```

#### 3.6.2 输入处理流程

1. 键盘事件 → `useVimInput.handleVimInput()`
2. Escape 检测 → 模式切换
3. INSERT 模式 → 委托给 `useTextInput.onInput()`
4. NORMAL 模式 → 状态机转换 (`transition()`)
5. 执行操作 → 更新文本/光标/模式

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件结构

```
src/vim/
├── types.ts        # 类型定义与常量
├── motions.ts      # 光标移动解析
├── operators.ts    # 操作符执行
├── textObjects.ts  # 文本对象查找
└── transitions.ts  # 状态机转换

src/hooks/
├── useVimInput.ts   # Vim 模式 React Hook
└── useTextInput.ts  # 基础文本输入 Hook

src/components/
├── VimTextInput.tsx # Vim 模式输入组件
└── PromptInput/     # 提示输入组件（使用 VimTextInput）

src/utils/
├── Cursor.ts        # 光标与文本测量
└── intl.ts          # Unicode 处理工具
```

### 4.2 关键调用链

#### 4.2.1 用户按 `dw` 删除单词

```
VimTextInput.tsx
  → useVimInput.handleVimInput('d', key)
    → transition({type: 'idle'}, 'd', ctx)
      → fromIdle() 识别为 operator
      → 返回 { next: { type: 'operator', op: 'delete', count: 1 } }
    → vimStateRef.current = { mode: 'NORMAL', command: { type: 'operator', ... } }

  → useVimInput.handleVimInput('w', key)
    → transition({type: 'operator', op: 'delete', count: 1}, 'w', ctx)
      → fromOperator() 识别为 motion
      → handleOperatorInput() 返回 { execute: () => executeOperatorMotion(...) }
    → result.execute()
      → executeOperatorMotion('delete', 'w', 1, ctx)
        → resolveMotion('w', cursor, 1) → target cursor
        → getOperatorRange() → { from, to, linewise }
        → applyOperator('delete', from, to, ctx)
          → ctx.setRegister(content, linewise)
          → ctx.setText(newText)
          → ctx.setOffset(newOffset)
        → ctx.recordChange({ type: 'operator', op: 'delete', motion: 'w', count: 1 })
    → vimStateRef.current = { mode: 'NORMAL', command: { type: 'idle' } }
```

#### 4.2.2 用户按 `.` 重复修改

```
useVimInput.handleVimInput('.', key)
  → transition({type: 'idle'}, '.', ctx)
    → fromIdle() 识别为 dot repeat
    → 返回 { execute: () => ctx.onDotRepeat?.() }
  → ctx.onDotRepeat() = replayLastChange()
    → persistentRef.current.lastChange
    → switch(change.type) case 'operator': executeOperatorMotion(...)
```

#### 4.2.3 用户按 Escape 进入 NORMAL 模式

```
useVimInput.handleVimInput('\x1b', key)
  → key.escape && state.mode === 'INSERT'
  → switchToNormalMode()
    → 保存 insertedText 到 lastChange
    → 光标左移一位（Vim 行为）
    → vimStateRef.current = { mode: 'NORMAL', command: { type: 'idle' } }
    → setMode('NORMAL')
```

### 4.3 关键类型引用

| 类型 | 定义位置 | 用途 |
|------|----------|------|
| `VimState` | `types.ts:49` | 顶层状态联合类型 |
| `CommandState` | `types.ts:59` | NORMAL 模式状态机 |
| `PersistentState` | `types.ts:81` | 跨命令持久状态 |
| `RecordedChange` | `types.ts:92` | 点重复记录 |
| `OperatorContext` | `operators.ts:26` | 操作符执行上下文 |
| `TransitionContext` | `transitions.ts:43` | 状态转换上下文 |
| `VimMode` | `textInputTypes.ts:222` | 'INSERT' \| 'NORMAL' |
| `VimInputState` | `textInputTypes.ts:257` | Hook 返回类型 |

---

## 5. 依赖与外部交互

### 5.1 内部依赖

```
src/vim/*.ts
├── src/utils/Cursor.ts       # Cursor, MeasuredText 类
├── src/utils/intl.ts         # getGraphemeSegmenter, getWordSegmenter
├── src/utils/stringUtils.ts  # countCharInString
└── src/types/textInputTypes.ts  # VimMode, VimInputState 类型

src/hooks/useVimInput.ts
├── src/vim/types.ts
├── src/vim/operators.ts
├── src/vim/transitions.ts
├── src/hooks/useTextInput.ts
├── src/utils/Cursor.ts
└── src/utils/intl.ts
```

### 5.2 外部调用方

```
src/components/VimTextInput.tsx     # 使用 useVimInput
src/components/PromptInput/PromptInput.tsx  # 条件渲染 VimTextInput
src/screens/REPL.tsx                # 管理 vimMode 状态
src/commands/vim/vim.ts             # /vim 命令切换模式
```

### 5.3 配置与持久化

```
src/utils/config.ts
├── getGlobalConfig().editorMode    # 'vim' | 'normal'
└── saveGlobalConfig({ editorMode })  # 持久化用户选择
```

### 5.4 依赖注入模式

Vim 模块采用纯函数 + context 的依赖注入设计：

- **纯函数**：`resolveMotion`, `findTextObject`, `transition` 等不依赖外部状态
- **Context 接口**：`OperatorContext`, `TransitionContext` 定义与外部交互的契约
- **Hook 封装**：`useVimInput` 将纯函数与 React 状态管理连接

这种设计使得：
- 单元测试容易（可以 mock context）
- 逻辑与 UI 分离（Vim 逻辑可以在非 React 环境使用）
- 状态管理灵活（使用 ref 避免不必要重渲染）

---

## 6. 风险、边界与改进建议

### 6.1 已知边界与限制

#### 6.1.1 功能不完整

| 缺失功能 | 影响 | 备注 |
|----------|------|------|
| Visual 模式 | 无法可视化选择 | 仅支持 operator + motion 组合 |
| 宏录制 (`q`) | 无法录制复杂操作序列 | 仅支持点重复 |
| 多寄存器 (`"a`/`"b`) | 仅支持匿名寄存器 | 剪切板集成受限 |
| 撤销树 | 仅支持线性撤销 | 无分支撤销能力 |
| 搜索 (`/`) | 不支持 | 使用 transcript 的 `/` 搜索 |
| 标记 (`m`/`'`) | 不支持 | 无位置标记功能 |
| 折叠 | 不支持 | 不适用终端环境 |
| 窗口分割 | 不支持 | 由 Claude Code UI 处理 |

#### 6.1.2 特殊行为差异

- **计数上限**：`MAX_VIM_COUNT = 10000`，防止整数溢出
- **Image Reference 处理**：`[Image #N]` 作为原子单元处理，防止部分删除
- **cw 特殊规则**：`cw` 等同于 `ce`，修改到单词尾而非下一个单词首
- **换行符处理**：linewise 操作确保内容以 `\n` 结尾，用于粘贴检测

#### 6.1.3 Unicode 边界情况

- 依赖 `Intl.Segmenter` 进行 grapheme 分割
- 在 ICU 不完整的环境可能行为异常
- CJK 字符通过 `Intl.Segmenter` 的 `isWordLike` 正确处理

### 6.2 潜在风险

#### 6.2.1 状态不一致风险

```typescript
// 风险：execute() 中切换模式后，transition 继续更新 command 状态
if (result.execute) {
  result.execute()  // 可能切换 mode 到 INSERT
}
if (vimStateRef.current.mode === 'NORMAL') {  // 检查但可能已变
  if (result.next) {
    vimStateRef.current = { mode: 'NORMAL', command: result.next }  // 可能错误覆盖
  }
}
```

当前代码通过检查 `vimStateRef.current.mode === 'NORMAL'` 来避免覆盖，但依赖执行顺序。

#### 6.2.2 计数溢出

```typescript
const effectiveCount = state.count * motionCount  // 可能溢出
```

虽然单个计数被限制在 10000，乘积可能超过安全整数范围。

#### 6.2.3 递归查找性能

`findTextObject` 中的括号查找使用线性扫描，极端嵌套情况下可能性能下降。

### 6.3 改进建议

#### 6.3.1 功能扩展

1. **Visual 模式**：添加 `visual` 状态类型，支持字符/行/块选择
2. **多寄存器**：扩展 `PersistentState.register` 为 `Map<string, Register>`
3. **宏录制**：添加 `RecordingState` 和对应的状态转换
4. **更完整的 motion**：`%`（括号匹配）、`{`/`}`（段落）、`(`/`)`（句子）

#### 6.3.2 代码质量

1. **状态机验证**：添加状态转换表的单测，确保所有组合被覆盖
2. **性能优化**：对 `getWordBoundaries()` 等频繁调用添加缓存
3. **错误处理**：当前输入无效时静默返回 `idle`，可考虑提示音
4. **类型安全**：使用更严格的模板字面量类型限制 motion keys

#### 6.3.3 可维护性

1. **文档**：添加更多 inline 注释解释 Vim 行为来源（如 `help motion` 引用）
2. **测试覆盖**：添加与真实 Vim 的行为对比测试套件
3. **配置化**：支持用户自定义 `timeoutlen`、缩进宽度等

#### 6.3.4 架构优化

```typescript
// 建议：将状态机与执行分离，支持中间件
interface VimMiddleware {
  onBeforeTransition?: (state, input) => void
  onAfterTransition?: (state, input, result) => void
  onExecute?: (change) => void
}

// 建议：支持插件扩展 motion/operator
interface VimPlugin {
  motions?: Record<string, MotionFunction>
  operators?: Record<string, OperatorFunction>
  textObjects?: Record<string, TextObjectFunction>
}
```

---

## 7. 附录

### 7.1 常量定义

```typescript
// types.ts
const OPERATORS = { d: 'delete', c: 'change', y: 'yank' }
const SIMPLE_MOTIONS = new Set(['h', 'l', 'j', 'k', 'w', 'b', 'e', 'W', 'B', 'E', '0', '^', '$'])
const FIND_KEYS = new Set(['f', 'F', 't', 'T'])
const TEXT_OBJ_SCOPES = { i: 'inner', a: 'around' }
const TEXT_OBJ_TYPES = new Set(['w', 'W', '"', "'", '`', '(', ')', 'b', '[', ']', '{', '}', 'B', '<', '>'])
const MAX_VIM_COUNT = 10000
```

### 7.2 文件引用索引

| 功能 | 主要文件 | 依赖文件 |
|------|----------|----------|
| 类型定义 | `types.ts` | - |
| 光标移动 | `motions.ts` | `Cursor.ts` |
| 操作执行 | `operators.ts` | `motions.ts`, `textObjects.ts`, `Cursor.ts` |
| 文本对象 | `textObjects.ts` | `Cursor.ts` (字符分类) |
| 状态转换 | `transitions.ts` | `operators.ts`, `types.ts` |
| React 集成 | `useVimInput.ts` | `transitions.ts`, `operators.ts`, `types.ts`, `useTextInput.ts` |
| 组件渲染 | `VimTextInput.tsx` | `useVimInput.ts` |
| 配置 | `vim.ts` (command) | `config.ts` |

### 7.3 相关命令

- `/vim` - 切换 Vim/Normal 编辑模式（`src/commands/vim/vim.ts`）
- 配置项：`editorMode: 'vim' | 'normal'`（`src/utils/config.ts`）
