# 研究文档：src/components/sandbox

> 研究范围：代码、脚本、配置、测试及必要实现上下文  
> 执行器：kimi（model=k2p5）  
> 生成时间：2026-03-31

---

## 一、场景与职责

`src/components/sandbox` 是 Claude Code CLI 中负责**沙盒功能用户界面**的 React 组件集合。该目录本身不包含沙盒的运行时实现，而是作为**呈现层（Presentation Layer）**，将底层 `@anthropic-ai/sandbox-runtime` 的能力通过 TUI（Terminal UI，基于 Ink）暴露给用户。

### 1.1 核心职责

| 职责 | 说明 |
|------|------|
| **沙盒设置交互** | 通过 `/sandbox` 命令打开交互式菜单，允许用户切换沙盒模式、查看配置、管理覆盖策略 |
| **依赖状态可视化** | 在设置面板和 `/doctor` 诊断页中展示沙盒依赖（ripgrep、bubblewrap、socat、seccomp）的可用性 |
| **配置只读展示** | 将当前生效的文件系统/网络/命令排除列表以结构化方式渲染到终端 |
| **策略锁定提示** | 当企业级 managed/policy 设置覆盖了本地沙盒配置时，向用户提示“设置已被高级别配置锁定” |

### 1.2 组件清单

| 文件 | 导出组件 | 主要职责 |
|------|----------|----------|
| `SandboxSettings.tsx` | `SandboxSettings` | **主容器组件**。包含 Tabs（Mode / Overrides / Config / Dependencies），根据依赖检查结果动态决定标签页可见性 |
| `SandboxConfigTab.tsx` | `SandboxConfigTab` | 只读展示当前生效的沙盒配置：排除命令、文件系统读写限制、网络限制、Unix Socket 白名单、Glob 模式警告 |
| `SandboxDependenciesTab.tsx` | `SandboxDependenciesTab` | 按平台展示依赖检查结果：macOS（seatbelt + ripgrep）、Linux/WSL（bwrap + socat + seccomp + ripgrep） |
| `SandboxOverridesTab.tsx` | `SandboxOverridesTab` | 提供 Select 交互，让用户在 `open`（允许非沙盒回退）与 `closed`（严格沙盒模式）之间切换 |
| `SandboxDoctorSection.tsx` | `SandboxDoctorSection` | 在 `/doctor` 页面中嵌入的精简沙盒健康状态卡片，仅在有错误或警告时显示 |

---

## 二、功能点目的

### 2.1 `/sandbox` 命令入口

- **调用路径**：`src/commands/sandbox-toggle/index.ts` 定义命令 → `sandbox-toggle.tsx` 的 `call()` 函数执行前置校验 → 渲染 `SandboxSettings`
- **前置校验逻辑**：
  1. 平台是否受支持（macOS / Linux / WSL2，WSL1 会被拒绝）
  2. 当前平台是否在 `enabledPlatforms` 白名单中（undocumented 企业设置）
  3. 沙盒设置是否被 policy/flag 等高级别配置锁定
- **子命令支持**：`exclude "command pattern"` 可将命令模式写入 `localSettings` 的 `excludedCommands` 列表

### 2.2 沙盒模式（Mode Tab）

`SandboxModeTab` 提供三种互斥模式：

| 模式 | 对应设置 | 行为 |
|------|----------|------|
| `auto-allow` | `enabled: true, autoAllowBashIfSandboxed: true` | Bash 命令优先尝试在沙盒中运行；若沙盒限制导致失败，自动回退到无沙盒权限运行 |
| `regular` | `enabled: true, autoAllowBashIfSandboxed: false` | 启用沙盒，但 bash 命令受常规权限系统控制，不会自动回退 |
| `disabled` | `enabled: false` | 完全关闭沙盒 |

### 2.3 覆盖策略（Overrides Tab）

`SandboxOverridesTab` 控制 `allowUnsandboxedCommands`：
- **open**：允许模型在单个命令中通过 `dangerouslyDisableSandbox` 参数显式绕过沙盒
- **closed**：完全忽略 `dangerouslyDisableSandbox`，所有命令必须进入沙盒（除非在 `excludedCommands` 中）

### 2.4 依赖检查可视化（Dependencies Tab）

`SandboxDependenciesTab` 接收 `depCheck`（`SandboxDependencyCheck`）并区分平台渲染：
- **macOS**：ripgrep 为唯一运行时依赖；seatbelt 为系统内置
- **Linux/WSL**：ripgrep、bwrap、socat 为必需；seccomp filter 为可选（缺失时仅警告，因为会丧失 Unix domain socket 拦截能力）

### 2.5 Doctor 集成

`SandboxDoctorSection` 在 `/doctor` 页面中：
- 若平台不受支持或沙盒未在设置中启用，直接返回 `null`
- 仅当 `depCheck.errors.length > 0` 或 `depCheck.warnings.length > 0` 时渲染，提示用户运行 `/sandbox` 查看安装指引

---

## 三、具体技术实现

### 3.1 关键数据结构与类型

#### 3.1.1 沙盒设置 Schema（`src/entrypoints/sandboxTypes.ts`）

```typescript
// 核心 Schema（基于 zod/v4 + lazySchema）
SandboxSettingsSchema = z.object({
  enabled: z.boolean().optional(),
  failIfUnavailable: z.boolean().optional(), // 沙盒不可用时是否强制退出
  autoAllowBashIfSandboxed: z.boolean().optional(),
  allowUnsandboxedCommands: z.boolean().optional(),
  enabledPlatforms: z.array(z.string()).optional(), // undocumented
  network: SandboxNetworkConfigSchema(),
  filesystem: SandboxFilesystemConfigSchema(),
  ignoreViolations: z.record(z.string(), z.array(z.string())).optional(),
  enableWeakerNestedSandbox: z.boolean().optional(),
  enableWeakerNetworkIsolation: z.boolean().optional(), // macOS only (trustd)
  excludedCommands: z.array(z.string()).optional(),
  ripgrep: z.object({ command: z.string(), args: z.array(z.string()).optional() }).optional(),
}).passthrough()
```

#### 3.1.2 运行时配置（`SandboxRuntimeConfig`）

由 `sandbox-adapter.ts` 中的 `convertToSandboxRuntimeConfig(settings)` 将 Claude Code 的设置转换为 `@anthropic-ai/sandbox-runtime` 可消费的格式：

```typescript
interface SandboxRuntimeConfig {
  network: {
    allowedDomains: string[]
    deniedDomains: string[]
    allowUnixSockets?: string[]      // macOS only
    allowAllUnixSockets?: boolean
    allowLocalBinding?: boolean
    httpProxyPort?: number
    socksProxyPort?: number
  }
  filesystem: {
    denyRead: string[]
    allowRead: string[]
    allowWrite: string[]
    denyWrite: string[]
  }
  ignoreViolations?: Record<string, string[]>
  enableWeakerNestedSandbox?: boolean
  enableWeakerNetworkIsolation?: boolean
  ripgrep: { command: string; args?: string[]; argv0?: string }
}
```

#### 3.1.3 依赖检查结果

```typescript
interface SandboxDependencyCheck {
  errors: string[]   // 缺失的必需依赖
  warnings: string[] // 可选依赖缺失（如 seccomp）
}
```

### 3.2 关键流程

#### 3.2.1 设置变更 → 沙盒配置热更新

`src/utils/settings/changeDetector.ts` 使用 `chokidar` 监听所有设置文件（`userSettings`、`projectSettings`、`localSettings`、`policySettings` 等）以及 `managed-settings.d/` drop-in 目录。当文件变更时：

1. `changeDetector` 调用 `resetSettingsCache()` 并 `emit(source)`
2. `sandbox-adapter.ts` 在 `initialize()` 阶段已订阅该信号：
   ```typescript
   settingsSubscriptionCleanup = settingsChangeDetector.subscribe(() => {
     const newConfig = convertToSandboxRuntimeConfig(getSettings_DEPRECATED())
     BaseSandboxManager.updateConfig(newConfig)
   })
   ```
3. 新配置立即同步到底层 runtime，无需重启进程

#### 3.2.2 命令执行前的沙盒决策链

以 `BashTool` 为例：

1. `BashTool.tsx` 调用 `shouldUseSandbox({ command, dangerouslyDisableSandbox })`
2. `shouldUseSandbox.ts` 判断逻辑：
   - `SandboxManager.isSandboxingEnabled()` 为 false → 不沙盒
   - `dangerouslyDisableSandbox === true` 且 `areUnsandboxedCommandsAllowed()` → 不沙盒
   - `containsExcludedCommand(command)` → 不沙盒（支持前缀、精确、通配符匹配，并会剥离环境变量前缀和安全包装器）
3. `Shell.ts` 的 `exec()` 在 `shouldUseSandbox` 为 true 时：
   - 对于 PowerShell，强制使用 `/bin/sh` 作为 `binShell` 传入 `wrapWithSandbox`（避免 profile 加载问题）
   - 调用 `SandboxManager.wrapWithSandbox(commandString, sandboxBinShell, undefined, abortSignal)`
4. `wrapWithSandbox` 内部确保 `initializationPromise` 已完成，然后委托给 `BaseSandboxManager.wrapWithSandbox()`

#### 3.2.3 路径解析规则（Claude Code 特有约定）

`sandbox-adapter.ts` 实现了两套路径解析：

**A. `resolvePathPatternForSandbox(pattern, source)` — 用于 Permission Rules**
- `//path` → 绝对路径（去掉一个 `/`）
- `/path` → 相对于该 `source` 对应的 settings.json 所在目录
- `~/path` / `./path` / `path` → 透传给 runtime 处理

**B. `resolveSandboxFilesystemPath(pattern, source)` — 用于 `sandbox.filesystem.*` 设置**
- `/path` → **绝对路径**（与 permission rules 的语义不同，这是为了修复 #30067）
- `~/path` → 通过 `expandPath()` 展开为 home 目录
- `./path` / `path` → 相对于 settings 文件目录
- `//path` → 兼容旧写法，同样转为绝对路径

### 3.3 安全加固细节

#### 3.3.1 自动阻止写入 settings 文件

`convertToSandboxRuntimeConfig` 无条件将以下路径加入 `denyWrite`：
- 所有 `SETTING_SOURCES` 对应的 `settings.json` 文件路径
- `managed-settings.d/` drop-in 目录
- 当前工作目录下的 `.claude/settings.json` 和 `.claude/settings.local.json`（若 cwd 与 originalCwd 不同）
- `originalCwd` 和 `cwd` 下的 `.claude/skills` 目录

#### 3.3.2 Git Bare Repo 攻击防护（#29316）

为防止攻击者在 cwd 中放置 `HEAD`、`objects/`、`refs/`、`hooks/`、`config` 来欺骗 git 将其识别为 bare repo，从而在非沙盒 git 调用时逃逸：

- 初始化时检查这些文件是否存在：
  - 若存在 → 加入 `denyWrite`（runtime 会以 ro-bind 挂载，不会创建 stub）
  - 若不存在 → 路径加入 `bareGitRepoScrubPaths` 列表
- 每次沙盒命令结束后，`cleanupAfterCommand()` 调用 `scrubBareGitRepoFiles()`，删除这些路径（如果它们在沙盒执行期间被创建）

#### 3.3.3 Git Worktree 支持

`detectWorktreeMainRepoPath(cwd)` 读取 `.git` 文件中的 `gitdir: ...` 行，解析出主仓库路径。若检测到 worktree，主仓库路径会被加入 `allowWrite`，以便沙盒内的 git 操作能写入主仓库的 `.git` 目录（如 `index.lock`）。

### 3.4 平台与依赖矩阵

| 平台 | 沙盒机制 | 必需依赖 | 可选依赖 |
|------|----------|----------|----------|
| macOS | seatbelt | `ripgrep` | — |
| Linux | bubblewrap (bwrap) | `ripgrep`, `bwrap`, `socat` | `seccomp` |
| WSL2 | bubblewrap | 同上 | 同上 |
| WSL1 | — | **不支持** | — |

> `checkDependencies()` 使用 `lodash-es/memoize` 缓存结果，避免重复执行外部命令探测。

---

## 四、关键代码路径与文件引用

### 4.1 本目录（Presentation Layer）

```
src/components/sandbox/
├── SandboxSettings.tsx          # 主容器，Tabs 组合
├── SandboxConfigTab.tsx         # 配置只读展示
├── SandboxDependenciesTab.tsx   # 依赖检查可视化
├── SandboxOverridesTab.tsx      # 覆盖策略选择器
└── SandboxDoctorSection.tsx     # Doctor 页面嵌入组件
```

### 4.2 调用方（Callers）

```
src/commands/sandbox-toggle/
├── index.ts                     # 命令定义，决定命令是否隐藏、描述文本
└── sandbox-toggle.tsx           # 命令处理器，渲染 SandboxSettings

src/screens/Doctor.tsx           # 渲染 SandboxDoctorSection
```

### 4.3 被调用方 / 核心适配层（Callee / Adapter）

```
src/utils/sandbox/
├── sandbox-adapter.ts           # 核心适配器：设置转换、初始化、wrapWithSandbox
└── sandbox-ui-utils.ts          # UI 辅助：removeSandboxViolationTags

src/entrypoints/sandboxTypes.ts  # Zod Schema 与类型定义（SSOT）
```

### 4.4 运行时集成点（Runtime Integration）

```
src/utils/Shell.ts               # exec() 中调用 wrapWithSandbox 包裹命令
src/tools/BashTool/
├── BashTool.tsx                 # 工具实现，调用 shouldUseSandbox
├── shouldUseSandbox.ts          # 沙盒启用决策 + excludedCommands 匹配
└── bashPermissions.ts           # 权限检查，引用 SandboxManager

src/screens/REPL.tsx             # 启动时初始化 SandboxManager，处理网络权限回调
src/cli/print.ts                 # 非交互/headless 模式下初始化沙盒
src/main.tsx                     # 启动遥测上报沙盒状态
```

### 4.5 设置系统（Settings System）

```
src/utils/settings/
├── changeDetector.ts            # 文件监听 + MDM 轮询，触发配置热更新
├── constants.ts                 # SETTING_SOURCES 定义
├── types.ts                     # SettingsJson 类型，引入 SandboxSettingsSchema
└── settings.ts                  # getSettings_DEPRECATED, updateSettingsForSource 等
```

### 4.6 相关 UI 组件

```
src/components/
├── SandboxViolationExpandedView.tsx   # 底部状态栏展示最近 10 条沙盒拦截记录
├── permissions/
│   └── SandboxPermissionRequest.tsx   # 网络请求超出沙盒时的权限弹窗
└── PromptInput/SandboxPromptFooterHint.tsx  # 输入框底部沙盒提示
```

---

## 五、依赖与外部交互

### 5.1 外部 NPM 依赖

| 包名 | 用途 |
|------|------|
| `@anthropic-ai/sandbox-runtime` | 底层沙盒运行时（BaseSandboxManager、SandboxViolationStore、配置类型等） |
| `ink`（通过 `src/ink.js` 代理） | 终端 React UI 渲染（Box, Text, Link, useTheme） |
| `lodash-es` | `memoize` 用于缓存依赖检查和平台支持结果 |
| `chokidar` | 设置文件变更监听（`changeDetector.ts`） |

### 5.2 系统级依赖

| 依赖 | 平台 | 功能 |
|------|------|------|
| `ripgrep (rg)` | 全平台 | 扫描危险目录、文件计数、Glob 搜索 |
| `bubblewrap (bwrap)` | Linux/WSL | 构建最小化 Linux 命名空间沙盒 |
| `socat` | Linux/WSL | 为沙盒内进程代理网络连接 |
| `seccomp-bpf` | Linux/WSL | 细粒度系统调用过滤（特别是 Unix domain socket 拦截） |
| `seatbelt` | macOS | 系统内置的 macOS 沙盒框架 |

### 5.3 与权限系统的交互

`sandbox-adapter.ts` 在 `convertToSandboxRuntimeConfig` 中读取 `permissions.allow` / `permissions.deny`：
- `WebFetch(domain:...)` 规则 → 转换为 `allowedDomains` / `deniedDomains`
- `Edit(path)` 规则 → 转换为 `allowWrite` / `denyWrite`
- `Read(path)` 规则 → 转换为 `denyRead`

这意味着**沙盒的文件系统/网络边界与 Claude Code 的权限规则系统是联动的**：用户在权限对话中允许的目录，会自动成为沙盒的 `allowWrite`。

### 5.4 与企业策略（Managed Settings）的交互

- `shouldAllowManagedSandboxDomainsOnly()`：当 `policySettings.sandbox.network.allowManagedDomainsOnly === true` 时，仅使用 `policySettings` 中的 `allowedDomains` 和 `WebFetch(domain:...)` allow 规则，忽略用户/项目/本地设置中的域名白名单
- `shouldAllowManagedReadPathsOnly()`：类似地限制 `allowRead` 路径来源
- `areSandboxSettingsLockedByPolicy()`：若 `flagSettings` 或 `policySettings` 中定义了 `sandbox.enabled` / `autoAllowBashIfSandboxed` / `allowUnsandboxedCommands`，则本地设置无法修改，UI 会显示锁定提示

---

## 六、风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 `getSettings_DEPRECATED()` 的广泛使用

`sandbox-adapter.ts` 及 UI 组件大量调用 `getSettings_DEPRECATED()`。该函数名暗示其处于弃用状态，若未来设置系统重构，沙盒层可能需要同步迁移。

#### 6.1.2 编译后代码的可读性

`src/components/sandbox/*.tsx` 当前存储的是**已编译产物**（包含 React Compiler 的 `_c` memoization 代码和 base64 source map），而非原始 TypeScript 源码。这导致：
- 调试和代码审查困难
- 直接修改这些文件极易引入渲染 bug
- source map 虽然存在，但无法保证与原始源码一一对应

#### 6.1.3 Linux Glob 模式限制

`SandboxConfigTab` 会展示 `getLinuxGlobPatternWarnings()` 的警告：在 Linux/WSL 上，bubblewrap 不支持除尾部 `/**` 以外的 glob 字符（`* ? [ ]`）。这意味着用户在 permission rules 中写的 `Edit(/foo/*.txt)` 在 macOS 上可能正常工作，但在 Linux 上会被忽略或行为不一致。

#### 6.1.4 `excludedCommands` 不是安全边界

`shouldUseSandbox.ts` 中明确注释：
> "excludedCommands is a user-facing convenience feature, not a security boundary. It is not a security bug to be able to bypass excludedCommands"

真正的安全控制是权限提示系统。UI 中应确保用户不会误以为 `excludedCommands` 是不可绕过的硬边界。

#### 6.1.5 沙盒初始化竞态条件

`wrapWithSandbox` 中：
```typescript
if (initializationPromise) {
  await initializationPromise
} else {
  throw new Error('Sandbox failed to initialize.')
}
```
若 `isSandboxingEnabled()` 在调用时为 true，但 `initializationPromise` 为 undefined（例如初始化失败后被清空），会直接抛出错误而非优雅降级。

### 6.2 边界情况

| 边界 | 行为 |
|------|------|
| WSL1 | `isSupportedPlatform()` 返回 false，沙盒完全禁用 |
| `enabledPlatforms` 不包含当前平台 | 沙盒禁用，且 `getSandboxUnavailableReason()` 会给出明确提示 |
| `failIfUnavailable: true` 且依赖缺失 | REPL/print 启动时直接 `gracefulShutdownSync(1)` 退出进程 |
| seccomp 缺失 | 仅 warning，不阻止沙盒启用，但 Unix domain socket 拦截失效 |
| PowerShell + 沙盒 | `Shell.ts` 强制使用 `/bin/sh` 作为 `binShell`，PowerShell 命令被 base64 编码后传入，避免 profile 加载问题 |
| 沙盒命令被 AbortSignal 取消 | `wrapWithSandbox` 接收 `abortSignal` 并透传给 runtime |

### 6.3 改进建议

#### 6.3.1 源码与编译产物分离

建议将 `src/components/sandbox/*.tsx` 恢复为可读的原始 TypeScript 源码，而非 React Compiler 编译后的产物。当前状态严重阻碍维护。

#### 6.3.2 增强 `wrapWithSandbox` 的容错性

当 `initializationPromise` 为 undefined 时，可考虑返回未包裹的命令并记录警告，而不是直接抛出错误导致命令执行崩溃。或者确保 `initialize()` 的调用方在启动流程中更严格地串行化。

#### 6.3.3 统一 Glob 行为文档与校验

Linux 不支持非尾部 glob 是一个显著的跨平台差异。建议：
- 在设置保存时（`settings.ts` 或 schema 校验层）对 Linux 平台主动校验并提示
- 在 `SandboxConfigTab` 的警告之外，增加设置编辑时的实时反馈

#### 6.3.4 测试覆盖

当前仓库中**未发现任何针对 sandbox 组件或 adapter 的单元测试/集成测试**。建议补充：
- `convertToSandboxRuntimeConfig` 的单元测试（路径解析、策略合并、worktree 处理）
- `shouldUseSandbox` 的决策矩阵测试
- `containsExcludedCommand` 的边界测试（环境变量剥离、复合命令、通配符）
- UI 组件的 snapshot/行为测试（若项目测试基础设施允许）

#### 6.3.5 减少 `getSettings_DEPRECATED` 的调用点

`sandbox-adapter.ts` 在热路径（如 `isSandboxingEnabled`、`wrapWithSandbox`）中频繁调用 `getSettings_DEPRECATED`。若设置系统未来引入异步加载或缓存失效机制，这些同步调用可能成为瓶颈或一致性问题源。建议评估是否可将部分设置快照化到 adapter 内部状态，通过 `changeDetector` 订阅更新。

---

## 附录：快速引用

### 启动时沙盒初始化时序

```
main.tsx / REPL.tsx / print.ts
    → SandboxManager.initialize(sandboxAskCallback)
        → detectWorktreeMainRepoPath()
        → convertToSandboxRuntimeConfig(settings)
        → BaseSandboxManager.initialize(runtimeConfig, wrappedCallback)
        → settingsChangeDetector.subscribe(refreshConfig)
```

### 命令执行沙盒包裹时序

```
BashTool.tsx / PowerShellTool.tsx
    → shouldUseSandbox(input)
        → isSandboxingEnabled()
        → areUnsandboxedCommandsAllowed()
        → containsExcludedCommand()
    → Shell.ts exec()
        → SandboxManager.wrapWithSandbox(command, binShell, customConfig, abortSignal)
            → await initializationPromise
            → BaseSandboxManager.wrapWithSandbox(...)
    → 命令执行完毕
        → SandboxManager.cleanupAfterCommand()
            → BaseSandboxManager.cleanupAfterCommand()
            → scrubBareGitRepoFiles()
```
