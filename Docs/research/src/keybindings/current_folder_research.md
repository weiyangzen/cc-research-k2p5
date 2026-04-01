# src/keybindings 目录研究文档

## 1. 场景与职责

`src/keybindings` 是 Claude Code 的键盘快捷键系统核心模块，负责：

- **快捷键配置管理**：加载、解析、验证用户自定义快捷键配置（`~/.claude/keybindings.json`）
- **快捷键解析与匹配**：将用户按键输入解析为内部动作（action）
- **上下文感知路由**：根据当前 UI 上下文（Chat、Transcript、Settings 等）路由快捷键到对应处理器
- **和弦键支持**：支持多键序列（如 `ctrl+x ctrl+k`）的识别与处理
- **热重载**：配置文件变更时自动重新加载
- **平台适配**：处理不同操作系统（macOS/Windows/Linux）的快捷键差异

该模块是终端 UI 应用的核心交互层，所有用户键盘输入（除原生终端拦截的键外）都经过此系统处理。

---

## 2. 功能点目的

### 2.1 核心功能模块

| 功能模块 | 目的 | 关键文件 |
|---------|------|---------|
| **配置加载** | 从文件系统加载默认和用户自定义快捷键配置 | `loadUserBindings.ts` |
| **配置解析** | 将快捷键字符串（如 `"ctrl+shift+k"`）解析为结构化数据 | `parser.ts` |
| **按键匹配** | 将终端输入事件与配置的快捷键进行匹配 | `match.ts` |
| **动作解析** | 根据当前上下文和按键状态解析出应执行的动作 | `resolver.ts` |
| **快捷键验证** | 验证用户配置的有效性，检测冲突和保留键 | `validate.ts` |
| **React 集成** | 提供 React Hook 和 Context 供组件使用 | `useKeybinding.ts`, `KeybindingContext.tsx` |
| **Provider 设置** | 初始化快捷键系统，管理和弦状态 | `KeybindingProviderSetup.tsx` |
| **模板生成** | 生成用户配置模板文件 | `template.ts` |
| **保留键管理** | 定义系统保留键（如 `ctrl+c` 不可重新绑定） | `reservedShortcuts.ts` |
| **显示格式化** | 将快捷键格式化为平台特定的显示文本 | `shortcutFormat.ts`, `useShortcutDisplay.ts` |
| **Schema 定义** | Zod schema 用于配置验证和 JSON Schema 生成 | `schema.ts` |

### 2.2 默认快捷键配置

`defaultBindings.ts` 定义了 19 个上下文的默认快捷键：

- **Global**: 全局快捷键（`ctrl+t` 切换待办、`ctrl+o` 切换 transcript 等）
- **Chat**: 聊天输入快捷键（`enter` 提交、`ctrl+x ctrl+k` 终止 agent 等）
- **Autocomplete**: 自动完成菜单（`tab` 接受、`escape` 取消等）
- **Confirmation**: 确认对话框（`y/n`、方向键导航等）
- **Transcript**: Transcript 模式（`ctrl+e` 显示全部、`q` 退出等）
- **HistorySearch**: 历史搜索（`ctrl+r` 下一个等）
- **Task**: 任务管理（`ctrl+b` 后台运行）
- **ThemePicker**: 主题选择器（`ctrl+t` 切换语法高亮）
- **Settings**: 设置面板（`/` 搜索、`j/k` 导航等）
- **Tabs**: 标签页导航
- **Scroll**: 滚动操作（PageUp/PageDown、鼠标滚轮等）
- **Select**: 列表选择组件
- **ModelPicker**: 模型选择器
- **DiffDialog**: Diff 对话框
- **MessageSelector**: 消息选择器（rewind）
- **Attachments**: 附件导航
- **Footer**: 页脚指示器
- **Help**: 帮助菜单
- **Plugin**: 插件对话框

---

## 3. 具体技术实现

### 3.1 数据结构与类型

```typescript
// 核心类型（从导入推断）
type KeybindingContextName = 
  | 'Global' | 'Chat' | 'Autocomplete' | 'Confirmation' 
  | 'Help' | 'Transcript' | 'HistorySearch' | 'Task' 
  | 'ThemePicker' | 'Settings' | 'Tabs' | 'Attachments' 
  | 'Footer' | 'MessageSelector' | 'DiffDialog' 
  | 'ModelPicker' | 'Select' | 'Plugin';

interface ParsedKeystroke {
  key: string;        // 主键（如 'k', 'enter', 'escape'）
  ctrl: boolean;      // Ctrl 修饰符
  alt: boolean;       // Alt/Option 修饰符
  shift: boolean;     // Shift 修饰符
  meta: boolean;      // Meta（在终端中通常与 Alt 相同）
  super: boolean;     // Super/Cmd（仅 Kitty 协议终端支持）
}

type Chord = ParsedKeystroke[];  // 和弦键序列

interface ParsedBinding {
  chord: Chord;                    // 按键序列
  action: string | null;           // 绑定的动作（null 表示解绑）
  context: KeybindingContextName;  // 所属上下文
}

interface KeybindingBlock {
  context: KeybindingContextName;
  bindings: Record<string, string | null>;  // 键 -> 动作映射
}
```

### 3.2 关键流程

#### 3.2.1 配置加载流程（`loadUserBindings.ts`）

```
loadKeybindingsSyncWithWarnings()
  ├── getDefaultParsedBindings()     # 解析默认配置
  ├── isKeybindingCustomizationEnabled()  # 检查功能开关（GrowthBook）
  ├── 读取 ~/.claude/keybindings.json
  ├── jsonParse() 解析 JSON
  ├── isKeybindingBlockArray() 验证结构
  ├── parseBindings() 解析用户配置
  ├── 合并默认 + 用户配置（用户配置在后，可覆盖默认）
  └── validateBindings() 验证并生成警告
```

**热重载机制**：
- 使用 `chokidar` 监视配置文件变更
- `FILE_STABILITY_THRESHOLD_MS = 500ms` 防抖
- 变更时通过 `createSignal` 通知订阅者
- 订阅者在 `KeybindingSetup` 中重新加载配置

#### 3.2.2 按键解析流程（`parser.ts`）

```typescript
// 解析单个按键字符串
parseKeystroke("ctrl+shift+k") => {
  key: 'k',
  ctrl: true,
  shift: true,
  alt: false,
  meta: false,
  super: false
}

// 解析和弦
parseChord("ctrl+x ctrl+k") => [ParsedKeystroke, ParsedKeystroke]

// 解析整个配置块
parseBindings([{context: 'Chat', bindings: {'ctrl+k': 'chat:killAgents'}}])
```

**支持的修饰符别名**：
- Ctrl: `ctrl`, `control`
- Alt: `alt`, `opt`, `option`
- Shift: `shift`
- Meta: `meta`
- Super/Cmd: `cmd`, `command`, `super`, `win`

**特殊键映射**：
- `esc` -> `escape`
- `return` -> `enter`
- `space` -> ` `
- 箭头符号 `↑↓←→` -> 方向键名称

#### 3.2.3 按键匹配流程（`match.ts`）

```typescript
// 从 Ink 的 Key 对象提取标准化键名
getKeyName(input, key) => 'escape' | 'enter' | 'tab' | ... | 单字符

// 修饰符匹配（处理 Alt/Meta 等价性）
modifiersMatch(inkMods, target) => boolean

// 完整按键匹配
matchesKeystroke(input, key, target) => boolean
```

**特殊处理**：
- Ink 在 Escape 键按下时设置 `key.meta=true`（终端遗留行为），匹配时需要忽略此修饰符
- Alt 和 Meta 在终端中无法区分，视为等价

#### 3.2.4 动作解析流程（`resolver.ts`）

```typescript
resolveKeyWithChordState(input, key, activeContexts, bindings, pending)
  ├── 检查 Escape 取消和弦
  ├── buildKeystroke() 构建当前按键
  ├── 构建测试和弦（pending + current）
  ├── 过滤当前上下文的绑定
  ├── 检查是否有更长的和弦前缀匹配
  │   └── 有 -> 返回 {type: 'chord_started', pending}
  ├── 检查精确匹配
  │   ├── 找到 -> 返回 {type: 'match', action}
  │   └── action === null -> 返回 {type: 'unbound'}
  └── 无匹配且不在和弦中 -> 返回 {type: 'none'}
```

**解析结果类型**：
```typescript
type ChordResolveResult =
  | { type: 'match'; action: string }
  | { type: 'none' }
  | { type: 'unbound' }           // 显式解绑
  | { type: 'chord_started'; pending: ParsedKeystroke[] }
  | { type: 'chord_cancelled' };
```

#### 3.2.5 React Hook 使用流程（`useKeybinding.ts`）

```typescript
// 单动作绑定
useKeybinding('app:toggleTodos', handler, { context: 'Global' })

// 多动作绑定
useKeybindings({
  'chat:submit': handleSubmit,
  'chat:cancel': handleCancel,
}, { context: 'Chat' })
```

**内部工作流程**：
1. 通过 `useOptionalKeybindingContext()` 获取快捷键上下文
2. 使用 `useEffect` 注册处理器到 `handlerRegistryRef`
3. 使用 `useInput` 监听键盘输入
4. 调用 `keybindingContext.resolve()` 解析按键
5. 根据解析结果执行相应操作：
   - `match`: 调用处理器，清除和弦状态
   - `chord_started`: 更新和弦状态，阻止事件传播
   - `chord_cancelled`: 清除和弦状态
   - `unbound`: 清除和弦状态，阻止事件传播
   - `none`: 不处理，允许事件继续传播

### 3.3 和弦键（Chord）实现

**状态管理**：
- `pendingChordRef`: Ref 用于同步访问当前和弦状态
- `pendingChord`: State 用于触发 UI 重新渲染
- `chordTimeoutRef`: 和弦超时定时器（`CHORD_TIMEOUT_MS = 1000ms`）

**ChordInterceptor 组件**（`KeybindingProviderSetup.tsx`）：
- 在 Provider 内部最先注册 `useInput`，确保在其他处理器之前拦截按键
- 处理和弦逻辑，防止和弦按键被输入框等组件捕获
- 完成和弦时直接调用处理器，绕过正常的 Hook 流程

### 3.4 上下文优先级系统

上下文按以下优先级顺序检查（前面的优先）：
1. 通过 `useRegisterKeybindingContext` 注册的活跃上下文
2. 当前 Hook 指定的上下文
3. `'Global'` 全局上下文

```typescript
const contextsToCheck = [
  ...keybindingContext.activeContexts,  // 如 ThemePicker
  context,                               // 如 Chat
  'Global',
];
```

### 3.5 验证系统（`validate.ts`）

**验证类型**：
- `parse_error`: JSON 解析错误或结构错误
- `duplicate`: 同一上下文中重复的键绑定
- `reserved`: 使用系统保留键（如 `ctrl+c`、`ctrl+d`）
- `invalid_context`: 未知的上下文名称
- `invalid_action`: 无效的动作名称

**保留键分类**（`reservedShortcuts.ts`）：
- `NON_REBINDABLE`: 不可重新绑定的键（`ctrl+c`, `ctrl+d`, `ctrl+m`）
- `TERMINAL_RESERVED`: 终端保留键（`ctrl+z`, `ctrl+\`）
- `MACOS_RESERVED`: macOS 系统快捷键（`cmd+c`, `cmd+v` 等）

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件清单

| 文件 | 行数 | 职责 |
|-----|------|------|
| `KeybindingContext.tsx` | 243 | React Context 定义，提供快捷键状态和方法 |
| `KeybindingProviderSetup.tsx` | 308 | Provider 实现，和弦拦截器，警告通知 |
| `defaultBindings.ts` | 340 | 默认快捷键配置（19 个上下文） |
| `loadUserBindings.ts` | 472 | 配置加载、热重载、缓存管理 |
| `parser.ts` | 203 | 快捷键字符串解析、格式化 |
| `match.ts` | 120 | 按键匹配逻辑 |
| `resolver.ts` | 244 | 动作解析、和弦状态处理 |
| `validate.ts` | 498 | 配置验证、警告生成 |
| `schema.ts` | 236 | Zod Schema、上下文和动作枚举 |
| `useKeybinding.ts` | 196 | React Hook 实现 |
| `reservedShortcuts.ts` | 127 | 保留键定义和平台检测 |
| `shortcutFormat.ts` | 63 | 非 React 环境下的快捷键显示 |
| `useShortcutDisplay.ts` | 59 | React Hook 用于显示快捷键 |
| `template.ts` | 52 | 配置模板生成 |

### 4.2 关键调用路径

**应用启动路径**：
```
main.tsx
  └── REPL.tsx
       └── KeybindingSetup (KeybindingProviderSetup.tsx)
            ├── loadKeybindingsSyncWithWarnings() [同步加载]
            ├── initializeKeybindingWatcher() [初始化文件监视]
            ├── KeybindingProvider [提供 Context]
            └── ChordInterceptor [拦截器和弦]
```

**按键处理路径**：
```
用户按键
  └── Ink useInput
       └── ChordInterceptor.handleInput
            └── resolveKeyWithChordState()
                 ├── 和弦状态检查
                 └── 匹配绑定
                      ├── chord_started -> setPendingChord
                      ├── match -> invokeAction -> handlerRegistry -> 组件 handler
                      └── none -> 允许事件传播
```

**组件注册路径**：
```
组件挂载
  └── useKeybinding(action, handler, options)
       ├── useEffect -> registerHandler() [注册到 registry]
       └── useInput -> resolve() [按键解析]
```

### 4.3 主要调用方

| 调用方 | 用途 |
|-------|------|
| `screens/REPL.tsx` | 包裹 KeybindingSetup，使用快捷键显示 |
| `hooks/useGlobalKeybindings.tsx` | 注册全局快捷键处理器（切换待办、transcript 等） |
| `hooks/useCommandKeybindings.tsx` | 注册命令快捷键（`command:*` 动作） |
| `components/PromptInput/PromptInput.tsx` | 聊天输入快捷键（提交、取消、历史等） |
| `components/ThemePicker.tsx` | 主题选择器快捷键，注册 ThemePicker 上下文 |
| `components/ScrollKeybindingHandler.tsx` | 滚动操作快捷键（PageUp/PageDown/滚轮） |
| `commands/keybindings/keybindings.ts` | `/keybindings` 命令，打开配置文件 |
| `screens/Doctor.tsx` | 显示快捷键配置警告 |

---

## 5. 依赖与外部交互

### 5.1 内部依赖

| 依赖模块 | 用途 |
|---------|------|
| `../ink.js` | Ink 终端 UI 库的 `useInput`, `Key` 类型 |
| `../context/notifications.js` | 显示配置警告通知 |
| `../services/analytics/index.js` | 记录快捷键使用事件 |
| `../services/analytics/growthbook.js` | 功能开关（`isKeybindingCustomizationEnabled`） |
| `../utils/envUtils.js` | 获取配置目录路径 |
| `../utils/debug.js` | 调试日志 |
| `../utils/signal.js` | 配置变更信号 |
| `../utils/slowOperations.js` | JSON 解析/序列化 |

### 5.2 外部依赖

| 依赖 | 用途 |
|-----|------|
| `chokidar` | 文件系统监视（热重载） |
| `zod/v4` | Schema 验证 |
| `react` | React Hook 和 Context |

### 5.3 配置文件

- **路径**: `~/.claude/keybindings.json`
- **格式**: `{ "$schema": "...", "$docs": "...", "bindings": [...] }`
- **热重载**: 文件变更后 500ms 防抖重新加载

### 5.4 功能开关

```typescript
// GrowthBook flag: tengu_keybinding_customization_release
isKeybindingCustomizationEnabled() => boolean
```
- 当前仅对 Anthropic 内部员工启用
- 外部用户始终使用默认快捷键

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 终端兼容性风险

**问题**: 不同终端对快捷键的支持差异很大
- **Kitty 协议**: 支持 `super`（Cmd）修饰符，大多数终端不支持
- **Windows Terminal**: VT 模式支持影响 `shift+tab` 等组合键
- **tmux**: 需要按两次 `ctrl+b` 才能触发任务后台运行

**缓解措施**:
- `SUPPORTS_TERMINAL_VT_MODE` 检测，在 Windows 无 VT 模式时使用 `meta+m` 替代 `shift+tab`
- 为同一功能绑定多个键（如 `ctrl+shift+f` 和 `cmd+shift+f`）

#### 6.1.2 和弦键超时风险

**问题**: `CHORD_TIMEOUT_MS = 1000ms` 可能太短，用户可能来不及完成和弦

**代码位置**: `KeybindingProviderSetup.tsx:30`

#### 6.1.3 配置验证绕过风险

**问题**: `ctrl+c` 和 `ctrl+d` 虽然在 `NON_REBINDABLE` 中定义，但只是验证时警告，技术上仍可被用户配置覆盖

#### 6.1.4 缓存一致性问题

**问题**: `cachedBindings` 和 `cachedWarnings` 是模块级状态，在测试和生产环境共享

**缓解措施**: `resetKeybindingLoaderForTesting()` 函数用于测试清理

### 6.2 边界情况

#### 6.2.1 Alt/Meta 等价性

终端无法区分 Alt 和 Meta（Option），两者都映射到 `key.meta`。代码中通过 `(a.alt || a.meta) === (b.alt || b.meta)` 处理。

#### 6.2.2 空格键特殊处理

单独的空格字符 `' '` 被视为空格键，不是分隔符。代码：`if (input === ' ') return [parseKeystroke('space')]`

#### 6.2.3 JSON 重复键

`JSON.parse` 会静默丢弃重复键，只保留最后一个。`checkDuplicateKeysInJson()` 通过正则检查原始 JSON 字符串来检测此问题。

#### 6.2.4 空绑定（Unbinding）

用户可以将键绑定设置为 `null` 来解绑默认快捷键。代码通过 `action === null` 检测并返回 `{type: 'unbound'}`。

### 6.3 改进建议

#### 6.3.1 配置验证增强

**建议**: 添加运行时配置验证，在加载时检查所有动作是否有效

```typescript
// 当前只检查动作格式，不检查动作是否存在
// 建议添加：
const VALID_ACTIONS = new Set(KEYBINDING_ACTIONS);
if (!VALID_ACTIONS.has(action) && !action.startsWith('command:')) {
  warnings.push({ type: 'unknown_action', ... });
}
```

#### 6.3.2 和弦可视化

**建议**: 当用户开始输入和弦时，在 UI 中显示当前和弦进度和剩余超时时间

#### 6.3.3 配置冲突自动解决

**建议**: 当用户配置与默认配置冲突时，提供自动解决选项（如重命名冲突键）

#### 6.3.4 终端能力检测

**建议**: 在启动时检测终端能力（Kitty 协议支持、VT 模式等），动态调整可用快捷键

#### 6.3.5 测试覆盖

**当前状态**: 未发现专门的单元测试文件

**建议**: 为以下关键路径添加测试：
- `parseKeystroke` 的各种输入格式
- `resolveKeyWithChordState` 的和弦状态机
- `modifiersMatch` 的修饰符等价性
- `validateBindings` 的各种警告类型

#### 6.3.6 性能优化

**建议**: `resolveKey` 每次按键都遍历所有绑定，可以优化为：
```typescript
// 按上下文预索引
const bindingsByContext = new Map<Context, ParsedBinding[]>();
// 按键时只遍历相关上下文的绑定
```

#### 6.3.7 类型安全

**问题**: `types.js` 文件不存在，类型定义分散在 schema.ts 和各个文件中

**建议**: 创建统一的 `types.ts` 文件，导出所有类型定义

---

## 附录：快捷键动作清单

### 全局动作（Global）
- `app:interrupt` - 中断当前操作
- `app:exit` - 退出应用
- `app:toggleTodos` - 切换待办列表
- `app:toggleTranscript` - 切换 transcript 模式
- `app:toggleBrief` - 切换简洁模式
- `app:toggleTeammatePreview` - 切换队友预览
- `app:toggleTerminal` - 切换终端面板
- `app:redraw` - 强制重绘屏幕
- `app:globalSearch` - 全局搜索
- `app:quickOpen` - 快速打开

### 聊天动作（Chat）
- `chat:cancel` - 取消当前请求
- `chat:killAgents` - 终止所有 agent
- `chat:cycleMode` - 循环权限模式
- `chat:modelPicker` - 打开模型选择器
- `chat:fastMode` - 切换快速模式
- `chat:thinkingToggle` - 切换思考模式
- `chat:submit` - 提交输入
- `chat:undo` - 撤销
- `chat:externalEditor` - 在外部编辑器中编辑
- `chat:stash` - 暂存当前输入
- `chat:imagePaste` - 粘贴图片
- `chat:messageActions` - 消息操作

### 命令绑定
- `command:<name>` - 执行斜杠命令（如 `command:help` 执行 `/help`）

---

*文档生成时间: 2026-03-31*
*研究范围: src/keybindings 目录及其直接依赖*
