# `src/components/LspRecommendation` 研究

研究范围只包含代码、配置、测试与必要实现上下文；未把 README、`docs/`、`Docs/` 或其他 Markdown 文档当作研究对象。

当前目录本身只有一个文件：`src/components/LspRecommendation/LspRecommendationMenu.tsx`。这个目录负责的其实只是终端 UI 呈现，真正的推荐判定、状态门控、安装与持久化逻辑分散在 hook、REPL、插件市场与配置模块里。

## 场景与职责

`LspRecommendationMenu` 的使用场景不是“用户主动浏览插件”，而是“Claude Code 已经通过工具修改了某个文件后，系统发现这个文件扩展名对应某个 LSP 插件，而且本机已经安装了该 LSP server 二进制，但插件本身还没装，于是给出一个低优先级、非阻塞的安装建议”。

这个目录/对象承担的职责非常窄：

- 把一个已经解析好的 LSP 推荐状态渲染成 Ink/终端对话框。
- 向上游回传四种有限响应：`yes`、`no`、`never`、`disable`。
- 在 30 秒无响应时自动当作 `no` 处理。

它不负责：

- 自己扫描文件或判定扩展名。
- 自己判断插件是否已安装。
- 自己判断 LSP server 是否已安装。
- 自己修改设置、安装插件或写入配置。

这些行为分别由 `useLspPluginRecommendation`、`usePluginRecommendationBase`、`utils/plugins/lspRecommendation.ts`、`pluginInstallationHelpers.ts`、`config.ts`、`settings.ts` 与 `REPL.tsx` 协同完成。

## 功能点目的

这个功能点的目标是“降低用户发现和安装 LSP 插件的摩擦”，但它做了几层很明确的收敛，避免变成泛滥提示：

- 只针对本会话里被文件历史系统追踪到的“新编辑文件”触发，而不是扫描整个仓库。
- 只在插件尚未安装时提示。
- 只在本机已经存在对应 LSP server 命令时提示，避免推荐一个装上也无法工作的插件。
- 每个 session 最多展示一次，通过 session 级状态位防止连续打扰。
- 用户可以把单个插件加入“不再推荐”，也可以彻底关闭全部 LSP 推荐。
- 连续忽略超时达到 5 次后会自动停用推荐。

因此，这不是一个“插件发现系统”，而是一个“基于近期编辑痕迹、且已具备本地运行前提的 opportunistic recommendation”。

## 具体技术实现（关键流程/数据结构/协议/命令）

### 1. 触发源不是目录扫描，而是 `trackedFiles`

`useLspPluginRecommendation` 从应用状态里读取 `s.fileHistory.trackedFiles`，也就是文件历史系统追踪到的文件集合，而不是从磁盘扫描目录。对应状态定义与初始值见：

- `src/state/AppStateStore.ts:506-509`
- `src/utils/fileHistory.ts:45-52`

`trackedFiles` 的写入来自各类实际改写文件的工具在落盘前调用 `fileHistoryTrackEdit()`：

- `src/tools/BashTool/BashTool.tsx:391-394`
- `src/tools/FileEditTool/FileEditTool.ts:431-438`
- `src/tools/FileWriteTool/FileWriteTool.ts:255-262`
- `src/tools/NotebookEditTool/NotebookEditTool.ts:311-315`

`fileHistoryTrackEdit()` 会在最近一次 snapshot 上补登记该文件，并把路径加入 `trackedFiles` 集合：

- `src/utils/fileHistory.ts:86-168`

这意味着：

- 只有通过这些工具链路产生的编辑，才会进入 LSP 推荐检测面。
- 现有仓库文件、外部编辑器直接改的文件、或者还没被 `fileHistory` 捕获的文件，不会触发这里的推荐。
- 如果文件历史没有“最近一次 snapshot”，`fileHistoryTrackEdit()` 会直接失败返回，不会把文件加入 `trackedFiles`。

### 2. hook 负责候选解析与 session 门控

主逻辑在 `src/hooks/useLspPluginRecommendation.tsx:41-180`。

关键流程如下：

```text
trackedFiles(Set)
  -> useLspPluginRecommendation()
  -> checkedFilesRef 过滤本 session 已检查文件
  -> usePluginRecommendationBase().tryResolve()
  -> getMatchingLspPlugins(filePath)
  -> 取 matches[0]
  -> setLspRecommendationShownThisSession(true)
  -> 返回 recommendation 给 REPL
  -> REPL 决定是否显示 LspRecommendationMenu
```

细节：

- `checkedFilesRef` 用 `Set` 避免同一路径重复检查：`src/hooks/useLspPluginRecommendation.tsx:48-54, 68-75`
- 真正的“只弹一次/不并发重复检查/远程模式不弹”通用门控，交给 `usePluginRecommendationBase()`：
  - 远程模式直接返回：`src/hooks/usePluginRecommendationBase.tsx:30-33`
  - 已有 recommendation 时不再重复解析：`src/hooks/usePluginRecommendationBase.tsx:34-36`
  - 正在检查时不再并发进入：`src/hooks/usePluginRecommendationBase.tsx:37-47`
- session 级别“本次会话已经展示过”的状态位放在 bootstrap 全局状态，不持久化到磁盘：
  - 定义：`src/bootstrap/state.ts:162-163`
  - 初始值：`src/bootstrap/state.ts:372-373`
  - getter/setter：`src/bootstrap/state.ts:1401-1407`

一个值得注意的实现细节是：hook 在拿到第一个匹配项时立刻调用 `setLspRecommendationShownThisSession(true)`，然后再把 `recommendation` 返回给 REPL：

- `src/hooks/useLspPluginRecommendation.tsx:78-89`

也就是说，“已展示过”的 session 语义更接近“已产生过推荐候选”，不一定等价于“用户真的看到了 UI 并完成交互”。

### 3. 推荐候选的生成规则

`src/utils/plugins/lspRecommendation.ts` 是判定引擎。

#### 3.1 插件元数据来源

它从已知市场配置 `known_marketplaces.json` 读取市场列表，再逐个读取市场缓存/源：

- 市场配置文件路径：`src/utils/plugins/marketplaceManager.ts:99-104`
- 加载配置：`src/utils/plugins/marketplaceManager.ts:264-298`
- 读取/刷新单个 marketplace：`src/utils/plugins/marketplaceManager.ts:2109-2177`

市场配置与缓存都落在 `~/.claude/plugins/` 目录体系下，`marketplaceManager.ts` 顶部注释已明确该结构，包括：

- `~/.claude/plugins/known_marketplaces.json`
- `~/.claude/plugins/marketplaces/...`

#### 3.2 `lspServers` 协议与可解析范围

插件市场 schema 里，`lspServers` 支持三种形态：

- 字符串：指向相对 `.lsp.json`
- 内联对象：`{ serverName: LspServerConfig }`
- 混合数组：字符串路径和内联对象都可以出现

相关 schema：

- 官方 marketplace 名集合：`src/utils/plugins/schemas.ts:19-28`
- `command` 与 `args` 约束：`src/utils/plugins/schemas.ts:716-731`
- `extensionToLanguage`、`transport`、`env`、`initializationOptions`、`settings` 等字段：`src/utils/plugins/schemas.ts:733-786`
- `lspServers` 联合类型：`src/utils/plugins/schemas.ts:790-812`
- 插件市场条目 schema：`src/utils/plugins/schemas.ts:1254-1285`

但推荐引擎只解析“市场条目里就能直接读到的内联信息”：

- 字符串形式 `.lsp.json` 会被直接跳过：`src/utils/plugins/lspRecommendation.ts:74-80`
- 数组形式只要遇到内联对象并成功提取就直接返回第一份：`src/utils/plugins/lspRecommendation.ts:82-95`
- 内联对象提取逻辑会合并 `extensionToLanguage` 的所有扩展名，但只取第一个有效 `command`：`src/utils/plugins/lspRecommendation.ts:112-141`

因此，推荐系统读取的只是“市场元数据的可见子集”，不是完整 LSP 运行配置。

#### 3.3 匹配与过滤链路

`getMatchingLspPlugins(filePath)` 的规则是：

1. 如果全局已禁用，直接返回空数组：`src/utils/plugins/lspRecommendation.ts:222-229`
2. 用 `extname(filePath).toLowerCase()` 取扩展名；没有扩展名则返回空：`src/utils/plugins/lspRecommendation.ts:231-238`
3. 读取全部 marketplace 中声明了 `lspServers` 的插件：`src/utils/plugins/lspRecommendation.ts:160-205`
4. 过滤扩展名不匹配项：`src/utils/plugins/lspRecommendation.ts:250-254`
5. 过滤用户 never list：`src/utils/plugins/lspRecommendation.ts:256-262`
6. 过滤“已安装且与当前项目相关”的插件：`src/utils/plugins/lspRecommendation.ts:264-270`
7. 对剩余项逐个执行本地二进制存在性检测：`src/utils/plugins/lspRecommendation.ts:275-290`
8. 官方 marketplace 优先排序：`src/utils/plugins/lspRecommendation.ts:292-297`
9. 返回结构化的 `LspPluginRecommendation[]`：`src/utils/plugins/lspRecommendation.ts:299-308`

这里的“已安装”不是简单看磁盘有没有记录，而是：

- `installed_plugins.json` 中必须有与当前项目相关的安装条目
- 且 `settings.enabledPlugins` 里也得存在该 pluginId

对应实现见：

- 已安装文件路径：`src/utils/plugins/installedPluginsManager.ts:76-87`
- `isPluginInstalled()`：`src/utils/plugins/installedPluginsManager.ts:818-830`
- `addInstalledPlugin()`：`src/utils/plugins/installedPluginsManager.ts:874-905`

#### 3.4 二进制存在性检查依赖系统命令

LSP 推荐不会真的启动 server，只做“命令是否存在”检测：

- `isBinaryInstalled()` 使用 session 级缓存避免重复检查：`src/utils/binaryCheck.ts:4-5, 24-45`
- 检测方式是 Unix/macOS/Linux/WSL 用 `which`，Windows 用 `where.exe`：`src/utils/binaryCheck.ts:8-14`

所以推荐链路依赖的是“命令名能被 shell 解析”，而不是“server 一定可用且参数正确”。

### 4. UI 呈现与交互协议

`LspRecommendationMenu` 是纯展示层：

- Props 只有 `pluginName`、`pluginDescription`、`fileExtension` 和 `onResponse`：`src/components/LspRecommendation/LspRecommendationMenu.tsx:5-10`
- 30 秒自动关闭，超时回传 `no`：`src/components/LspRecommendation/LspRecommendationMenu.tsx:11, 22-26`
- 四个选项：`yes`、`no`、`never`、`disable`：`src/components/LspRecommendation/LspRecommendationMenu.tsx:27-59`
- `Esc`/取消同样走 `onResponse('no')`：`src/components/LspRecommendation/LspRecommendationMenu.tsx:82-84`
- UI 外框基于通用 `PermissionDialog`：`src/components/LspRecommendation/LspRecommendationMenu.tsx:60-86` 与 `src/components/permissions/PermissionDialog.tsx:17-70`

这个目录不自己管理焦点。REPL 通过 `focusedInputDialog` 决定是否把它挂进界面：

- hook 注入 REPL：`src/screens/REPL.tsx:769-772`
- dialog 选择优先级：`src/screens/REPL.tsx:2017-2059`
- 实际渲染位置：`src/screens/REPL.tsx:4844-4846`

LSP 推荐在 REPL 里被注释为“lowest priority - non-blocking suggestion”，而且它排在 `remote-callout` 之后、`plugin-hint` 之前：

- `src/screens/REPL.tsx:2052-2059`

### 5. 用户响应后的状态与安装链路

`handleResponse` 定义在 `src/hooks/useLspPluginRecommendation.tsx:110-159`，四种响应分别对应不同落点。

#### `yes`

安装流程：

1. `installPluginAndNotify()` 先用 `getPluginById(pluginId)` 解析 marketplace entry：`src/hooks/usePluginRecommendationBase.tsx:80-87`
2. 如果 `entry.source` 是字符串路径，则把它拼成 `marketplaceInstallLocation + entry.source`，作为本地源目录：`src/hooks/useLspPluginRecommendation.tsx:124-127`
3. `cacheAndRegisterPlugin()` 把插件缓存到 `~/.claude/plugins/cache/...` 的 versioned path，并登记到 `installed_plugins.json`：`src/utils/plugins/pluginInstallationHelpers.ts:128-220`
4. hook 再把 `userSettings.enabledPlugins[pluginId] = true` 写回设置，确保下次启动时加载：`src/hooks/useLspPluginRecommendation.tsx:128-134`
5. 成功/失败通知由 `installPluginAndNotify()` 统一发出，成功文案明确要求“restart to apply”：`src/hooks/usePluginRecommendationBase.tsx:87-103`

`getPluginById()` 自身采用“先读缓存，缓存 miss 再按 source 获取 marketplace”的双阶段策略：

- cache-only：`src/utils/plugins/marketplaceManager.ts:2188-2227`
- fallback 到 source：`src/utils/plugins/marketplaceManager.ts:2238-2265`

#### `no`

- 先计算 `Date.now() - shownAt`
- 如果大于等于 28 秒，则视为更可能是自动超时而不是显式拒绝，给 `lspRecommendationIgnoredCount` 加一

对应实现：

- 阈值：`src/hooks/useLspPluginRecommendation.tsx:27-29`
- 响应分支：`src/hooks/useLspPluginRecommendation.tsx:139-147`
- ignored count 持久化：`src/utils/plugins/lspRecommendation.ts:334-342`

#### `never`

- 把 `pluginId` 写进 `lspRecommendationNeverPlugins`
- 之后该插件即使命中扩展名也会被过滤掉

对应实现：

- 响应分支：`src/hooks/useLspPluginRecommendation.tsx:148-152`
- 持久化：`src/utils/plugins/lspRecommendation.ts:316-328`

#### `disable`

- 直接把 `lspRecommendationDisabled = true` 写入全局配置

对应实现：

- 响应分支：`src/hooks/useLspPluginRecommendation.tsx:153-156, 182-189`
- 全局配置字段：`src/utils/config.ts:505-508`
- 全局配置持久化：`src/utils/config.ts:797-845`

无论哪种分支，最后都会 `clearRecommendation()`，把当前 UI 状态清掉：

- `src/hooks/useLspPluginRecommendation.tsx:158`

## 关键代码路径与文件引用

以下文件构成了这个目录的完整行为链：

- `src/components/LspRecommendation/LspRecommendationMenu.tsx`
  - 本目录唯一实现文件；纯 UI、30 秒自动 dismiss、四选项回调。
- `src/hooks/useLspPluginRecommendation.tsx`
  - 真正的 LSP 推荐 hook；监听 `trackedFiles`、计算候选、处理用户响应。
- `src/hooks/usePluginRecommendationBase.tsx`
  - LSP 推荐和 `ClaudeCodeHint` 共用的状态机基座；统一做 remote-mode gate、in-flight guard、安装通知。
- `src/screens/REPL.tsx`
  - 把 hook 接进主界面，并把 LSP 推荐纳入 `focusedInputDialog` 的优先级调度。
- `src/utils/plugins/lspRecommendation.ts`
  - 推荐匹配引擎；解析 marketplace manifest 中的 LSP 声明，执行扩展名/已安装/never list/二进制存在性过滤。
- `src/utils/plugins/schemas.ts`
  - 定义 marketplace entry 里的 `lspServers` 协议、`command`/`args`/`extensionToLanguage` 等结构。
- `src/utils/plugins/marketplaceManager.ts`
  - 从 `~/.claude/plugins/known_marketplaces.json` 和 marketplace cache/source 读取插件信息。
- `src/utils/plugins/installedPluginsManager.ts`
  - 判断插件是否已安装、把安装结果写入 `installed_plugins.json`。
- `src/utils/plugins/pluginInstallationHelpers.ts`
  - 执行缓存、versioned path 移动、zip cache、注册 installed plugin 等安装落盘逻辑。
- `src/utils/config.ts`
  - 定义与持久化 `lspRecommendationDisabled`、`lspRecommendationNeverPlugins`、`lspRecommendationIgnoredCount`。
- `src/bootstrap/state.ts`
  - session 级“本次是否已经弹过 LSP 推荐”状态。
- `src/state/AppStateStore.ts`
  - `fileHistory.trackedFiles` 的 store 初始结构。
- `src/utils/fileHistory.ts`
  - `trackedFiles` 的真正来源。
- `src/tools/BashTool/BashTool.tsx`
- `src/tools/FileEditTool/FileEditTool.ts`
- `src/tools/FileWriteTool/FileWriteTool.ts`
- `src/tools/NotebookEditTool/NotebookEditTool.ts`
  - 这些工具在真实写文件前调用 `fileHistoryTrackEdit()`，间接成为 LSP 推荐的上游触发器。

## 依赖与外部交互

### 代码内依赖

- Ink UI：`Box`、`Text`
- 交互控件：`Select`
- 通用弹框壳：`PermissionDialog`
- React state/effect/ref
- 全局状态：bootstrap session state + AppState store
- 通知系统：`useNotifications().addNotification()`

### 文件系统与本地配置

- 全局配置里有三项持久化字段：
  - `lspRecommendationDisabled`
  - `lspRecommendationNeverPlugins`
  - `lspRecommendationIgnoredCount`
  - 定义见 `src/utils/config.ts:505-508`
  - 被纳入全局配置 key 白名单：`src/utils/config.ts:657-659`
- `saveGlobalConfig()` 使用带锁写入，并维护 write-through cache：`src/utils/config.ts:797-845`
- `getGlobalConfig()` 优先读内存缓存，启动时才走慢路径同步读：`src/utils/config.ts:1044-1072`
- marketplace 配置读取 `~/.claude/plugins/known_marketplaces.json`：`src/utils/plugins/marketplaceManager.ts:99-104, 264-298`
- 插件安装状态写入 `installed_plugins.json`：`src/utils/plugins/installedPluginsManager.ts:76-87, 874-905`
- 插件缓存/版本化路径写入 `~/.claude/plugins/cache/...`：`src/utils/plugins/pluginInstallationHelpers.ts:165-220`
- 用户启用态写入 `userSettings.enabledPlugins`：`src/hooks/useLspPluginRecommendation.tsx:128-134`

### 系统命令与潜在网络交互

- 二进制检测依赖 `which` 或 `where.exe`：`src/utils/binaryCheck.ts:8-45`
- marketplace 优先尝试读本地 cache；cache 损坏/缺失时可能回源拉取 marketplace source：
  - `src/utils/plugins/marketplaceManager.ts:2149-2174`

因此，这条功能链虽然 UI 很轻，但会碰到：

- 本地配置文件
- 本地插件缓存目录
- 系统 PATH/命令解析
- marketplace source 的潜在网络/git 获取

### 测试、脚本、配置现状

在当前仓库快照中，使用文件搜索未发现与此功能直接相关的：

- `package.json`
- `tsconfig*.json`
- `vitest.config.*`
- `jest.config.*`
- `*.test.*`
- `*.spec.*`
- 顶层 `scripts/` 目录

因此，这个研究对象在当前快照里没有可直接引用的单元测试/集成测试，也没有独立脚本入口；文档中的行为结论全部来自源码静态追踪，而不是测试用例验证。

## 风险、边界与改进建议

### 1. 只支持“市场可见的内联 `lspServers`”，外置 `.lsp.json` 在推荐阶段不可见

`extractLspInfoFromManifest()` 明确跳过字符串路径与数组中的字符串项：

- `src/utils/plugins/lspRecommendation.ts:74-95`

影响：

- 某些插件即使安装后可以正常提供 LSP，只要它的 LSP 声明写在独立 `.lsp.json` 文件里，推荐阶段就完全看不到。

改进建议：

- 在 marketplace cache 可访问源码目录时尝试解析 `.lsp.json`。
- 或者要求 marketplace 额外提供可索引的 LSP 摘要字段，避免依赖安装后文件。

### 2. 多 server 配置会被压扁成“所有扩展名 + 第一个 command”

`extractFromServerConfigRecord()` 会聚合所有 `extensionToLanguage`，但只保留首个 `command`：

- `src/utils/plugins/lspRecommendation.ts:112-141`

影响：

- 如果一个插件的不同扩展名由不同 LSP server 命令支持，推荐引擎可能拿错命令做二进制检测，导致误判。

改进建议：

- 用“扩展名 -> command”映射建模。
- 或者把一个 marketplace entry 拆成多个候选 recommendation，而不是粗暴合并。

### 3. `matches[0]` 的最终选择并不充分确定

hook 只取 `getMatchingLspPlugins()` 返回数组的第一个元素：

- `src/hooks/useLspPluginRecommendation.tsx:78-89`

而排序只区分“是否官方 marketplace”：

- `src/utils/plugins/lspRecommendation.ts:292-297`

同级候选的相对顺序取决于：

- `Object.keys(config)` 的 marketplace 顺序
- 各 marketplace 中 `plugins` 的原始顺序

改进建议：

- 增加确定性的二级排序键，例如 marketplace 优先级、插件名、扩展名精确度或显式推荐分数。

### 4. 28 秒阈值是启发式，不是精确超时信号

UI 自动 dismiss 是 30 秒：

- `src/components/LspRecommendation/LspRecommendationMenu.tsx:11, 22-26`

ignored 判定阈值是 28 秒：

- `src/hooks/useLspPluginRecommendation.tsx:27-29, 139-145`

影响：

- 用户如果在 28-30 秒之间手动选了 `No`，也会被记为 ignored timeout。
- `onCancel()` 直接映射到 `no`，不会区分显式取消和自动 dismiss。

改进建议：

- 让组件显式回传 `timeout` / `cancel` / `no` 三态，而不是靠时间差猜测。

### 5. 推荐触发面只覆盖“被文件历史追踪的工具写入”

LSP 推荐不监听文件打开事件、项目扫描或编辑器侧状态，只依赖 `trackedFiles`：

- `src/hooks/useLspPluginRecommendation.tsx:43, 62-99`
- `src/utils/fileHistory.ts:86-168`

影响：

- 用户打开一个 `.ts` 文件并不会触发推荐。
- 外部编辑器改动、初始化仓库时已有的文件、绕过工具的直接写文件，都不会进入候选。
- 如果 `fileHistory` 还没有最近 snapshot，`fileHistoryTrackEdit()` 会直接失败返回：`src/utils/fileHistory.ts:108-113`

改进建议：

- 在 IDE/文件打开事件、LSP 初始化事件或会话初期 repo 分析中增加独立触发源。
- 至少在 `fileHistory` 缺 snapshot 时记录更明确的降级路径。

### 6. session “show once” 语义偏早

session 标志在“找到匹配项”那一刻就设置，而不是在“UI 真正显示/用户完成交互”之后设置：

- `src/hooks/useLspPluginRecommendation.tsx:80-89`

影响：

- 如果 recommendation 生成后因为更高优先级 dialog 长时间压住、用户中途退出 session、或后续安装失败，本 session 也不会再出现第二次推荐。

改进建议：

- 把 session 标记时机推迟到 REPL 真正渲染该 dialog，或在安装失败/未展示完成时允许重试。

### 7. 自动停用后，本目录内没有“恢复推荐”的 UI 入口

ignored 次数达到 5 次会被视为 disabled：

- `src/utils/plugins/lspRecommendation.ts:40-41, 334-357`

虽然底层提供了 `resetIgnoredCount()`：

- `src/utils/plugins/lspRecommendation.ts:362-373`

但当前目录及其直接调用链里没有发现相应的恢复 UI。

改进建议：

- 在设置页或推荐弹窗的 `disable` 分支旁边提供恢复入口。
- 至少在用户被自动停用后给出明确通知。

### 8. 远程模式下整个推荐链路被基座短路

`usePluginRecommendationBase()` 发现 remote mode 时直接 return：

- `src/hooks/usePluginRecommendationBase.tsx:30-33`

这意味着在远程会话里，即使扩展名、二进制、插件状态都满足条件，LSP 推荐也根本不会出现。

这未必是 bug，但属于明确边界，文档和产品行为都应把它视为“设计上的不支持范围”。
