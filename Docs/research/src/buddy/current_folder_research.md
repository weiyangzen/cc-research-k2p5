# src/buddy 深度研究文档

> 研究范围：代码、脚本、配置、测试及必要实现上下文  
> 生成时间：2026-03-31

---

## 一、场景与职责

`src/buddy` 是 Claude Code CLI 的**桌面伙伴（Companion）系统**，在终端 REPL 界面中为用户渲染一只 ASCII 艺术小动物。它承担以下职责：

1. **视觉陪伴**：在输入框右侧（宽终端）或底部（窄终端）显示一个基于用户 ID 确定性生成的 ASCII 精灵，带有 idle 动画、眨眼、帽子装饰等。
2. **情绪反馈**：通过气泡（Speech Bubble）展示对当前对话的简短评论（`companionReaction`），并在用户执行 `/buddy pet` 时播放心形粒子动画。
3. **提示注入**：将伙伴信息以 `companion_intro` attachment 的形式注入到系统提示中，让模型感知到伙伴的存在及其名称、物种，但明确告知模型“你不是这个伙伴”。
4. **交互入口**：在 PromptInput 的 footer 中注册一个可聚焦的 `companion` pill，用户可通过键盘导航选中并按 Enter 触发 `/buddy` 命令；输入框中输入 `/buddy` 时会显示彩虹高亮。
5. **特性开关控制**：整个模块被 `feature('BUDDY')` 编译时常量包裹，支持死代码消除（Dead Code Elimination）。

---

## 二、功能点目的

| 功能点 | 目的 |
|--------|------|
| **确定性生成** | 基于 `userId` 哈希 + 种子化 PRNG，确保同一用户始终看到同一只伙伴，但不可通过编辑配置文件来伪造稀有度或外观。 |
| **Bones vs Soul 分离** | 只持久化“灵魂”（`name`、`personality`、`hatchedAt`），外观骨骼（`bones`）每次从 `userId` 重新生成。这样物种重命名或数组调整不会破坏已存储的伙伴。 |
| **ASCII 精灵渲染** | 18 种物种，每种 3 帧动画，5 行高、12 字符宽，支持 6 种眼睛和 8 种帽子（含 `none`）。 |
| **气泡系统** | 模型/观察者生成的短句通过 `companionReaction` 状态驱动，显示约 10 秒后自动淡出并清除。 |
| **宠物动画** | 记录 `companionPetAt` 时间戳，CompanionSprite 在 2.5 秒内渲染上浮的心形 ASCII 粒子。 |
| **Teaser 窗口** | 2026-04-01 至 04-07 期间，若用户尚未孵化伙伴，启动时会在通知栏闪烁彩虹色的 `/buddy` 提示。 |
| **输入框宽度自适应** | `companionReservedColumns()` 根据终端宽度和气泡状态动态计算右侧预留列数，保证输入文本不会与精灵重叠。 |

---

## 三、具体技术实现

### 3.1 关键数据结构与类型

文件：`src/buddy/types.ts`

```ts
// 稀有度与权重
RARITIES = ['common', 'uncommon', 'rare', 'epic', 'legendary']
RARITY_WEIGHTS = { common: 60, uncommon: 25, rare: 10, epic: 4, legendary: 1 }

// 18 种物种（使用 String.fromCharCode 运行时构造，避免构建时字符串检测误报）
SPECIES = [duck, goose, blob, cat, dragon, octopus, owl, penguin, turtle, snail, ghost, axolotl, capybara, cactus, robot, rabbit, mushroom, chonk]

// 6 种眼睛符号
EYES = ['·', '✦', '×', '◉', '@', '°']

// 8 种帽子
HATS = ['none', 'crown', 'tophat', 'propeller', 'halo', 'wizard', 'beanie', 'tinyduck']

// 5 项属性
STAT_NAMES = ['DEBUGGING', 'PATIENCE', 'CHAOS', 'WISDOM', 'SNARK']

// 持久化结构（只存 soul）
StoredCompanion = { name: string, personality: string, hatchedAt: number }

// 运行时完整结构（soul + 重新生成的 bones）
Companion = CompanionBones & CompanionSoul & { hatchedAt: number }
```

**注意**：物种字符串使用 `String.fromCharCode` 在运行时拼接（如 `const duck = c(0x64,0x75,0x63,0x6b) as 'duck'`），注释说明这是为了避免与某条构建时的模型代号金丝雀检测字符串冲突。

### 3.2 生成算法

文件：`src/buddy/companion.ts`

1. **哈希**：优先使用 `Bun.hash(s)`，回退到 FNV-1a 32-bit。
2. **PRNG**：`mulberry32(seed)`，轻量级、确定性。
3. **稀有度抽取**：按 `RARITY_WEIGHTS` 加权随机。
4. **属性生成**：`rollStats()` 根据稀有度设定 floor 值，随机指定一个 peak stat（+50~80）和一个 dump stat（floor-10~+5），其余在 floor~floor+40 之间波动。
5. **外观抽取**：物种、眼睛、帽子（common 强制 `none`）、1% 概率 `shiny`。
6. **缓存**：`rollCache` 对同一 `userId+SALT` 的调用结果进行内存缓存，因为该函数在 500ms tick、每次按键、每轮 observer 中都会被调用。
7. **用户 ID 来源**：`config.oauthAccount?.accountUuid ?? config.userID ?? 'anon'`。

### 3.3 ASCII 精灵渲染

文件：`src/buddy/sprites.ts`

- `BODIES: Record<Species, string[][]>`：18 种物种 × 3 帧 × 5 行。
- 占位符 `{E}` 在渲染时被替换为实际眼睛符号。
- `renderSprite(bones, frame)`：
  - 若 `hat !== 'none'` 且第 0 行为空，则把帽子贴到第 0 行。
  - 若所有帧的第 0 行都是空白且当前无帽子，则删除第 0 行以节省垂直空间。
- `renderFace(bones)`：为窄终端模式生成一行简化的面部 ASCII（如 `(<E>oo<E>)`）。

### 3.4 React 组件与动画状态机

文件：`src/buddy/CompanionSprite.tsx`

**常量**：
- `TICK_MS = 500`：全局动画 tick。
- `BUBBLE_SHOW = 20`（ticks）≈ 10 秒：气泡存活时间。
- `FADE_WINDOW = 6`（ticks）≈ 3 秒：最后阶段变暗提示即将消失。
- `PET_BURST_MS = 2500`：心形动画持续时间。

**Idle 序列**：
```ts
IDLE_SEQUENCE = [0, 0, 0, 0, 1, 0, 0, 0, -1, 0, 0, 2, 0, 0, 0]
```
- `0`：静止帧
- `1, 2`：fidget 帧
- `-1`：眨眼（将眼睛替换为 `-`）

**状态驱动**：
- `companionReaction`（来自 AppState）：有值时进入“兴奋”模式，快速循环所有帧，并触发气泡显示/淡出定时器。
- `companionPetAt`（来自 AppState）：与本地 `petStartTick` 同步，计算 `petAge`，在 5 ticks 内于精灵上方渲染 `PET_HEARTS` 帧。
- `footerSelection === 'companion'`：聚焦时名字反色显示。

**布局适配**：
- **宽终端**（`columns >= MIN_COLS_FOR_FULL_SPRITE = 100`）：精灵与气泡并排显示在输入框右侧；全屏模式下气泡通过 `CompanionFloatingBubble` 绝对定位在 `FullscreenLayout` 的 `bottomFloat` 插槽，避免被 `overflowY:hidden` 裁剪。
- **窄终端**（`< 100` 列）：折叠为单行模式，只显示 `renderFace()` + 名字/台词，由 REPL.tsx 将其堆叠在输入框的上方或下方独立行。

### 3.5 提示注入协议

文件：`src/buddy/prompt.ts`

`getCompanionIntroAttachment(messages)` 返回一个 `Attachment` 数组：

```ts
{ type: 'companion_intro', name: companion.name, species: companion.species }
```

- 若 `feature('BUDDY')` 关闭、无 companion、或 `companionMuted` 为 true，则返回空数组。
- **去重逻辑**：遍历已有消息，若已存在同名同类型的 `companion_intro` attachment，则跳过，避免重复注入。

该 attachment 在 `src/utils/messages.ts` 的 `attachmentToMessages()` 中被转换为系统提示：

```ts
case 'companion_intro':
  return wrapMessagesInSystemReminder([
    createUserMessage({
      content: companionIntroText(attachment.name, attachment.species),
      isMeta: true,
    }),
  ])
```

生成的提示文本（`companionIntroText`）明确告诉模型：
> "A small ${species} named ${name} sits beside the user's input box and occasionally comments in a speech bubble. You're not ${name} — it's a separate watcher."

### 3.6 通知与触发器

文件：`src/buddy/useBuddyNotification.tsx`

- `isBuddyTeaserWindow()`：本地日期 2026-04-01 至 04-07 返回 true（硬编码）。
- `isBuddyLive()`：2026-04-01 之后返回 true。
- `useBuddyNotification()`：在 teaser 窗口内且用户尚未孵化 companion 时，向通知系统推送一个 15 秒倒计时的彩虹 `/buddy` 通知。
- `findBuddyTriggerPositions(text)`：正则 `/\/buddy\b/g`，用于 PromptInput 中对 `/buddy` 文本进行彩虹高亮。

---

## 四、关键代码路径与文件引用

### 4.1 模块内文件

| 文件 | 职责 |
|------|------|
| `src/buddy/types.ts` | 类型定义、常量表（稀有度、物种、眼睛、帽子、属性、颜色映射）。 |
| `src/buddy/companion.ts` | 确定性生成算法、PRNG、哈希、缓存、`getCompanion()`。 |
| `src/buddy/sprites.ts` | ASCII 精灵帧数据、渲染函数、`renderFace()`。 |
| `src/buddy/CompanionSprite.tsx` | React 组件：精灵动画、气泡、宠物心形、布局适配。 |
| `src/buddy/prompt.ts` | `companionIntroText()`、`getCompanionIntroAttachment()`。 |
| `src/buddy/useBuddyNotification.tsx` | Teaser 窗口判断、通知钩子、`/buddy` 触发器高亮。 |

### 4.2 调用方（谁在使用 buddy）

| 调用方文件 | 使用方式 |
|------------|----------|
| `src/screens/REPL.tsx` | 导入 `CompanionSprite`、`CompanionFloatingBubble`、`MIN_COLS_FOR_FULL_SPRITE`；在滚动时清除 `companionReaction`；在 query_end 时调用 `fireCompanionObserver()`（**该符号未在仓库中定义**，见风险章节）；根据终端宽度决定精灵的堆叠/并排布局。 |
| `src/components/PromptInput/PromptInput.tsx` | 导入 `companionReservedColumns`、`findBuddyTriggerPositions`、`useBuddyNotification`；在 footer pills 中注册 `companion`；聚焦 companion pill 时按 Enter 触发 `onSubmit('/buddy')`；根据 `companionSpeaking` 动态缩减输入框可用宽度；对输入文本中的 `/buddy` 做彩虹高亮。 |
| `src/utils/attachments.ts` | 在附件收集流程中条件调用 `getCompanionIntroAttachment(messages)`，将 `companion_intro` 加入附件列表。 |
| `src/utils/messages.ts` | 导入 `companionIntroText`；在 `attachmentToMessages()` 中将 `companion_intro` 转换为系统提示消息。 |
| `src/components/messages/nullRenderingAttachments.ts` | 将 `'companion_intro'` 列入不渲染的 attachment 类型（仅用于提示注入，不在消息流中显示 UI）。 |
| `src/commands.ts` | 条件 `require('./commands/buddy/index.js')` 注册 `/buddy` 命令（**该目录不存在**，见风险章节）。 |

### 4.3 被调用方/依赖（buddy 依赖谁）

| 依赖文件/模块 | 用途 |
|---------------|------|
| `bun:bundle` (`feature`) | 编译时特性开关 `feature('BUDDY')`。 |
| `../utils/config.js` (`getGlobalConfig`) | 读取 `config.companion`、`config.companionMuted`、用户 ID。 |
| `../state/AppState.js` (`useAppState`, `useSetAppState`) | 读取/写入 `companionReaction`、`companionPetAt`、`footerSelection`。 |
| `../ink.js` (`Box`, `Text`) | Ink 终端 UI 组件。 |
| `../utils/theme.js` (`Theme`) | `RARITY_COLORS` 映射到主题键名。 |
| `../utils/thinking.js` (`getRainbowColor`) | `/buddy` 高亮与 teaser 通知的彩虹色。 |
| `../context/notifications.js` (`useNotifications`) | teaser 通知的添加/移除。 |
| `figures` | 心形符号 `figures.heart`。 |
| `../hooks/useTerminalSize.js` | 获取终端尺寸以做响应式布局。 |
| `../utils/fullscreen.js` (`isFullscreenActive`) | 判断当前是否处于全屏模式，决定气泡渲染策略。 |
| `../utils/attachments.js` (`Attachment` 类型) | `getCompanionIntroAttachment` 的返回类型。 |

### 4.4 状态与配置字段

**AppState**（`src/state/AppStateStore.ts`）：
```ts
companionReaction?: string   // 当前气泡文本
companionPetAt?: number      // 上次 /buddy pet 的时间戳
footerSelection: FooterItem | null  // FooterItem 包含 'companion'
```

**GlobalConfig**（`src/utils/config.ts`）：
```ts
companion?: import('../buddy/types.js').StoredCompanion
companionMuted?: boolean
```

---

## 五、依赖与外部交互

### 5.1 与模型/提示系统的交互

buddy 系统通过 `companion_intro` attachment 间接与模型交互：

1. 每次构建消息上下文时，`src/utils/attachments.ts` 调用 `getCompanionIntroAttachment()`。
2. 若条件满足，返回 `companion_intro` attachment。
3. `src/utils/messages.ts` 将其包装为一条 `isMeta: true` 的 `user` 类型消息，并放入 `system` reminder 中。
4. 模型因此知道伙伴的名称和物种，但被告知“你不是它”，从而避免模型代替伙伴发言。

### 5.2 与 REPL 渲染管线的交互

- **布局预留**：`companionReservedColumns()` 在 PromptInput 计算输入框宽度时被调用，确保文本不会与精灵/气泡重叠。
- **全屏模式特殊处理**：`CompanionFloatingBubble` 不直接由 `CompanionSprite` 渲染，而是通过 `FullscreenLayout` 的 `bottomFloat` 插槽绝对定位，解决 `overflowY:hidden` 的裁剪问题。
- **滚动消泡**：用户在 transcript 中滚动时，REPL.tsx 主动将 `companionReaction` 设为 `undefined`，防止气泡遮挡历史内容。

### 5.3 与命令系统的交互

- PromptInput footer 中的 `companion` pill 被选中时，模拟用户输入 `/buddy` 并提交。
- `commands.ts` 尝试动态加载 `src/commands/buddy/index.js`，但该目录目前**不存在**。

---

## 六、风险、边界与改进建议

### 6.1 已识别的风险与缺失

1. **`fireCompanionObserver` 符号未定义**
   - `src/screens/REPL.tsx:2805` 直接调用 `fireCompanionObserver(messagesRef.current, reaction => ...)`，但整个仓库中**没有该函数的导入、定义或声明**。
   - `AppStateStore.ts` 的注释提到 `"Latest companion reaction from the friend observer (src/buddy/observer.ts)"`，但 `src/buddy/observer.ts`**不存在**。
   - **影响**：若 `feature('BUDDY')` 为 true，该代码路径会在运行时抛出 `ReferenceError`，导致每轮 query 结束后崩溃或行为异常。

2. **`/buddy` 命令实现缺失**
   - `src/commands.ts` 通过 `require('./commands/buddy/index.js')` 尝试加载 `/buddy` 命令，但 `src/commands/buddy/` 目录不存在。
   - **影响**：用户通过 footer pill 或手动输入 `/buddy` 时会触发命令解析，但执行阶段会因模块找不到而报错。

3. **硬编码的 teaser 日期窗口**
   - `isBuddyTeaserWindow()` 和 `isBuddyLive()` 中硬编码了 2026 年 4 月的时间窗口，并包含 `"external" === 'ant'` 的永远为 false 的调试分支。
   - **影响**：2026-04-07 之后 teaser 通知将永久消失，且代码中遗留了不可达分支。

4. **物种名称的构建时规避技巧**
   - 使用 `String.fromCharCode` 运行时拼接物种名称，虽然解决了构建检测冲突，但显著降低了代码可读性，且 `as 'duck'` 等类型断言在重构时无法获得 TS 保护。

5. **无测试覆盖**
   - 搜索整个仓库，没有找到任何针对 `src/buddy` 的单元测试、集成测试或快照测试。

### 6.2 边界情况

| 边界 | 当前行为 |
|------|----------|
| `terminalColumns < 100` | 精灵折叠为单行 `renderFace()` + 名字，气泡被截断为 24 字符的 quip。 |
| `companionMuted = true` | 所有渲染、附件注入、宽度预留、footer pill 均静默关闭。 |
| 同一轮对话中多次构建附件 | `getCompanionIntroAttachment()` 遍历历史消息去重，避免重复注入。 |
| 快速连续 pet | `petAt` 时间戳更新，本地 `forPetAt` 状态同步，动画重新从第 0 帧开始。 |
| 滚动时气泡正在显示 | REPL.tsx 立即清除 `companionReaction`，气泡消失。 |
| 全屏模式下显示气泡 | 通过 `CompanionFloatingBubble` 在 `bottomFloat` 插槽中渲染，不占用输入框宽度。 |

### 6.3 改进建议

1. **补全缺失的 observer 模块**
   - 创建 `src/buddy/observer.ts`，导出 `fireCompanionObserver(messages, onReaction)` 函数。该函数应基于最近的消息内容异步生成（或从缓存读取）一条简短的伙伴评论，并通过回调设置 `companionReaction`。
   - 在 `REPL.tsx` 顶部添加正确的 import 语句。

2. **补全 `/buddy` 命令**
   - 创建 `src/commands/buddy/index.ts`（或 `.js`），实现至少以下子命令：
     - `/buddy` — 显示当前伙伴信息。
     - `/buddy pet` — 触发心形动画（写入 `companionPetAt`）。
     - `/buddy hatch` — 若尚无 companion，生成并持久化 soul。
     - `/buddy mute` / `/buddy unmute` — 切换 `companionMuted`。

3. **将 teaser 日期配置化**
   - 将硬编码日期提取到配置或环境变量中，便于测试和后续活动复用。
   - 清理 `"external" === 'ant'` 等调试死代码。

4. **增加测试覆盖**
   - 为 `companion.ts` 中的 `roll()`、`rollStats()`、`hashString()` 添加单元测试，验证确定性生成和缓存行为。
   - 为 `sprites.ts` 的 `renderSprite()` 添加快照测试，确保 ASCII 艺术不会因重构而意外改变。
   - 为 `prompt.ts` 的附件去重逻辑添加测试。

5. **代码可读性优化**
   - 若构建检测冲突已解决，考虑将物种名称恢复为普通字符串字面量，或至少添加更详细的注释说明历史原因。

6. **错误边界**
   - `fireCompanionObserver` 当前以 `void` 调用且未 catch，若 observer 内部抛出异常可能导致未捕获的 Promise rejection。建议添加 `.catch()` 或 `try/catch` 包裹。

---

## 附录：文件引用速查

```
src/buddy/
├── types.ts                    # 类型与常量
├── companion.ts                # 生成算法与 getCompanion()
├── sprites.ts                  # ASCII 精灵帧与渲染
├── CompanionSprite.tsx         # React 组件（精灵、气泡、宠物动画）
├── prompt.ts                   # 提示注入与 companion_intro attachment
└── useBuddyNotification.tsx    # Teaser 通知与 /buddy 触发器

调用方：
src/screens/REPL.tsx
src/components/PromptInput/PromptInput.tsx
src/utils/attachments.ts
src/utils/messages.ts
src/components/messages/nullRenderingAttachments.ts
src/commands.ts
src/state/AppStateStore.ts
src/utils/config.ts
```
