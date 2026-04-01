# Deep Link 模块研究文档

## 1. 场景与职责

### 1.1 功能定位
`src/utils/deepLink` 模块实现了 Claude Code CLI 的**深度链接（Deep Link）协议处理系统**，允许用户通过浏览器或其他外部应用点击 `claude-cli://` 链接直接启动 Claude Code 会话。这是 "Lodestone" 功能的核心实现。

### 1.2 核心使用场景
1. **浏览器集成**：用户在网页端（如 claude.ai）点击 "Open in Claude Code" 按钮，通过 `claude-cli://open?q=...&repo=...` 链接启动本地 CLI
2. **外部工具触发**：IDE 插件、GitHub Actions 或其他工具通过 deep link 触发 Claude Code
3. **会话恢复**：Claude Desktop 应用通过 `claude://resume` 协议恢复 CLI 会话（由 `desktopDeepLink.ts` 处理，非本模块）

### 1.3 安全场景
Deep link 处理涉及**外部不可信输入**，模块需要防范：
- **命令注入**：通过 `q` 参数注入恶意 shell 命令
- **路径遍历**：通过 `cwd` 参数访问敏感目录
- **同形异义字攻击**：使用 Unicode 同形字隐藏恶意指令
- **提示注入**：超长的预填充提示隐藏危险指令

---

## 2. 功能点目的

### 2.1 模块组成

| 文件 | 职责 |
|------|------|
| `parseDeepLink.ts` | URI 解析与安全校验 |
| `protocolHandler.ts` | 协议处理入口，协调解析、路径解析、终端启动 |
| `registerProtocol.ts` | OS 级协议注册（macOS/Linux/Windows）|
| `terminalLauncher.ts` | 检测并启动用户首选终端模拟器 |
| `terminalPreference.ts` | 捕获并存储用户终端偏好 |
| `banner.ts` | 构建 deep link 来源警告横幅 |

### 2.2 各功能点详细说明

#### 2.2.1 URI 解析 (`parseDeepLink.ts`)
- **协议格式**：`claude-cli://open?q=<query>&cwd=<path>&repo=<owner/repo>`
- **安全校验**：
  - URL decode + Unicode 净化（移除隐藏字符）
  - 拒绝 ASCII 控制字符（0x00-0x1F, 0x7F）
  - `cwd` 必须是绝对路径
  - `repo` 必须符合 `owner/repo` 格式（字母数字、点、横线、下划线）
  - `q` 参数长度限制 5000 字符（防止 Windows cmd.exe 8191 字符限制溢出）
  - `cwd` 长度限制 4096 字符（PATH_MAX）

#### 2.2.2 协议处理 (`protocolHandler.ts`)
- **入口函数**：`handleDeepLinkUri(uri: string): Promise<number>`
- **处理流程**：
  1. 解析 URI
  2. 解析工作目录（显式 cwd > repo 查找 > home 目录）
  3. 读取 repo 的 FETCH_HEAD 时间（用于 freshness 提示）
  4. 启动终端运行 Claude
- **macOS URL Scheme**：`handleUrlSchemeLaunch()` 处理 LaunchServices 启动（通过 Apple Event）

#### 2.2.3 协议注册 (`registerProtocol.ts`)
- **macOS**：创建 `~/Applications/Claude Code URL Handler.app`，通过 `CFBundleURLTypes` 注册协议，使用**符号链接**指向已签名的 claude 二进制（避免新可执行文件需要额外签名）
- **Linux**：创建 `~/.local/share/applications/claude-code-url-handler.desktop`，使用 `xdg-mime` 注册
- **Windows**：写入 `HKEY_CURRENT_USER\Software\Classes\claude-cli` 注册表项
- **自动注册**：`ensureDeepLinkProtocolRegistered()` 在交互式会话启动时自动检查并注册（受 `tengu_lodestone_enabled` feature flag 控制）
- **失败退避**：EACCES/ENOSPC 错误触发 24 小时退避，避免重复失败

#### 2.2.4 终端启动 (`terminalLauncher.ts`)
- **macOS 支持**：iTerm2、Ghostty、Kitty、Alacritty、WezTerm、Terminal.app
- **Linux 支持**：ghostty、kitty、alacritty、wezterm、gnome-terminal、konsole、xfce4-terminal、mate-terminal、tilix、xterm
- **Windows 支持**：Windows Terminal (wt.exe)、PowerShell、cmd.exe
- **启动方式**：
  - **纯 argv 路径**：Ghostty/Kitty/Alacritty/WezTerm/Windows Terminal 直接传递参数，无 shell 解释
  - **Shell 字符串路径**：iTerm2/Terminal.app 通过 AppleScript `write text`/`do script` 执行，需要 shell 转义

#### 2.2.5 终端偏好捕获 (`terminalPreference.ts`)
- **问题**：Deep link 处理器在 headless 环境运行（LaunchServices/xdg），无 `TERM_PROGRAM` 环境变量
- **解决**：交互式会话启动时捕获 `TERM_PROGRAM`，映射为终端名称存储到全局配置
- **映射表**：`iterm.app` → `iTerm`, `Apple_Terminal` → `Terminal`, 等

#### 2.2.6 警告横幅 (`banner.ts`)
- **目的**：提醒用户会话来自外部 deep link，防止恶意提示伪装成用户输入
- **显示内容**：
  - 工作目录路径（让用户知道加载了哪个 CLAUDE.md）
  - Repo 解析信息（如果是通过 `?repo=` 启动）
  - 最后 fetch 时间（提示 CLAUDE.md 可能过时）
  - 预填充提示长度警告（超过 1000 字符提示滚动查看）

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 Deep Link 处理流程
```
用户点击 claude-cli://open?q=hello&repo=owner/repo
    ↓
OS 启动 claude --handle-uri "claude-cli://open?q=hello&repo=owner/repo"
    ↓
main.tsx:648 检测到 --handle-uri 参数
    ↓
protocolHandler.ts:handleDeepLinkUri()
    ├── parseDeepLink() 解析并校验 URI
    ├── resolveCwd() 解析工作目录
    │   └── githubRepoPathMapping.ts:getKnownPathsForRepo() 查找本地克隆
    ├── readLastFetchTime() 读取 FETCH_HEAD mtime
    └── launchInTerminal() 启动终端
        ├── detectTerminal() 检测首选终端
        └── launchMacosTerminal()/launchLinuxTerminal()/launchWindowsTerminal()
            └── spawnDetached() 分离启动终端进程
    ↓
终端启动 claude --deep-link-origin --deep-link-repo owner/repo --prefill "hello"
    ↓
main.tsx:3782 检测到 --deep-link-origin
    ↓
buildDeepLinkBanner() 生成警告横幅
    ↓
REPL 显示横幅 + 预填充提示
```

#### 3.1.2 协议注册流程
```
交互式会话启动
    ↓
backgroundHousekeeping.ts:startBackgroundHousekeeping()
    ↓
ensureDeepLinkProtocolRegistered() (受 tengu_lodestone_enabled flag 控制)
    ↓
isProtocolHandlerCurrent() 检查现有注册是否指向当前二进制
    ↓（如未注册或过期）
registerProtocolHandler()
    ├── macOS: registerMacos() 创建 .app bundle + lsregister
    ├── Linux: registerLinux() 创建 .desktop + xdg-mime
    └── Windows: registerWindows() 写入注册表
```

### 3.2 数据结构

#### 3.2.1 DeepLinkAction
```typescript
type DeepLinkAction = {
  query?: string    // 预填充提示内容
  cwd?: string      // 工作目录绝对路径
  repo?: string     // GitHub repo slug (owner/repo)
}
```

#### 3.2.2 DeepLinkBannerInfo
```typescript
type DeepLinkBannerInfo = {
  cwd: string           // 解析后的工作目录
  prefillLength?: number // 预填充提示长度
  repo?: string         // 解析的 repo slug
  lastFetch?: Date      // FETCH_HEAD 修改时间
}
```

#### 3.2.3 TerminalInfo
```typescript
type TerminalInfo = {
  name: string    // 显示名称
  command: string // 可执行路径
}
```

### 3.3 协议规范

#### 3.3.1 claude-cli:// 协议格式
```
claude-cli://open[?q=<query>][&cwd=<path>][&repo=<owner/repo>]

参数：
- q: URL-encoded 查询字符串，预填充到输入框（不自动提交）
- cwd: 绝对路径，设置工作目录
- repo: GitHub repo slug，用于查找本地克隆

约束：
- 至少提供一个参数
- cwd 和 repo 互斥（cwd 优先）
- q 最大 5000 字符
```

### 3.4 安全机制

#### 3.4.1 输入净化流程
```
原始 URI
    ↓
new URL() 解析
    ↓
url.searchParams.get() 提取参数
    ↓
partiallySanitizeUnicode() 净化 Unicode（NFKC 规范化 + 移除隐藏字符）
    ↓
containsControlChars() 检查 ASCII 控制字符
    ↓
长度检查 (cwd ≤ 4096, query ≤ 5000)
    ↓
正则校验 (repo 格式, cwd 绝对路径)
```

#### 3.4.2 Shell 转义策略
| 平台/终端 | 转义方法 | 说明 |
|-----------|----------|------|
| macOS (argv 路径) | 无需转义 | 直接传递 argv |
| macOS (iTerm/Terminal) | `shellQuote()` + `appleScriptQuote()` | 单引号转义 + AppleScript 字符串转义 |
| Linux (全部) | 无需转义 | 直接传递 argv |
| Windows (wt.exe) | 无需转义 | 直接传递 argv |
| Windows (PowerShell) | `psQuote()` | 单引号转义（`'` → `''`）|
| Windows (cmd.exe) | `cmdQuote()` | 移除 `"`，`%` → `%%`，尾部 `\` 加倍 |

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件路径

| 文件 | 行数 | 关键函数/类 |
|------|------|-------------|
| `src/utils/deepLink/parseDeepLink.ts` | 170 | `parseDeepLink()`, `buildDeepLink()`, `DEEP_LINK_PROTOCOL` |
| `src/utils/deepLink/protocolHandler.ts` | 136 | `handleDeepLinkUri()`, `handleUrlSchemeLaunch()`, `resolveCwd()` |
| `src/utils/deepLink/registerProtocol.ts` | 348 | `registerProtocolHandler()`, `ensureDeepLinkProtocolRegistered()`, `isProtocolHandlerCurrent()` |
| `src/utils/deepLink/terminalLauncher.ts` | 557 | `launchInTerminal()`, `detectTerminal()`, `spawnDetached()` |
| `src/utils/deepLink/terminalPreference.ts` | 54 | `updateDeepLinkTerminalPreference()` |
| `src/utils/deepLink/banner.ts` | 123 | `buildDeepLinkBanner()`, `readLastFetchTime()` |

### 4.2 调用方文件

| 文件 | 引用内容 | 用途 |
|------|----------|------|
| `src/main.tsx:108` | `import { buildDeepLinkBanner }` | 生成 deep link 警告横幅 |
| `src/main.tsx:657` | `import('./utils/deepLink/protocolHandler.js')` | 处理 `--handle-uri` 参数 |
| `src/main.tsx:673` | `import('./utils/deepLink/protocolHandler.js')` | 处理 macOS URL Scheme 启动 |
| `src/interactiveHelpers.tsx:23` | `import { updateDeepLinkTerminalPreference }` | 捕获终端偏好 |
| `src/utils/backgroundHousekeeping.ts:11` | `require('./deepLink/registerProtocol.js')` | 自动注册协议处理程序 |

### 4.3 关键代码片段

#### 4.3.1 URI 解析入口
```typescript
// src/main.tsx:648-659
const handleUriIdx = process.argv.indexOf('--handle-uri');
if (handleUriIdx !== -1 && process.argv[handleUriIdx + 1]) {
  const { enableConfigs } = await import('./utils/config.js');
  enableConfigs();
  const uri = process.argv[handleUriIdx + 1]!;
  const { handleDeepLinkUri } = await import('./utils/deepLink/protocolHandler.js');
  const exitCode = await handleDeepLinkUri(uri);
  process.exit(exitCode);
}
```

#### 4.3.2 横幅生成
```typescript
// src/main.tsx:3787-3792
deepLinkBanner = createSystemMessage(buildDeepLinkBanner({
  cwd: getCwd(),
  prefillLength: options.prefill?.length,
  repo: options.deepLinkRepo,
  lastFetch: options.deepLinkLastFetch !== undefined ? new Date(options.deepLinkLastFetch) : undefined
}), 'warning');
```

#### 4.3.3 终端启动参数构建
```typescript
// src/utils/deepLink/terminalLauncher.ts:232-241
const claudeArgs = ['--deep-link-origin'];
if (action.repo) {
  claudeArgs.push('--deep-link-repo', action.repo);
  if (action.lastFetchMs !== undefined) {
    claudeArgs.push('--deep-link-last-fetch', String(action.lastFetchMs));
  }
}
if (action.query) {
  claudeArgs.push('--prefill', action.query);
}
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖

| 依赖模块 | 用途 |
|----------|------|
| `src/utils/config.ts` | 读写全局配置（`deepLinkTerminal`, `githubRepoPaths`）|
| `src/utils/githubRepoPathMapping.ts` | repo 到本地路径的映射管理 |
| `src/utils/git/gitFilesystem.ts` | 读取 FETCH_HEAD 时间 |
| `src/utils/git.ts` | `getGitDir()`, `findGitRoot()` |
| `src/utils/sanitization.ts` | Unicode 净化 `partiallySanitizeUnicode()` |
| `src/utils/format.ts` | `formatNumber()`, `formatRelativeTimeAgo()` |
| `src/utils/debug.ts` | `logForDebugging()` |
| `src/utils/execFileNoThrow.ts` | 安全执行外部命令 |
| `src/utils/which.ts` | 查找可执行文件路径 |
| `src/utils/xdg.ts` | XDG 目录规范支持 |
| `src/utils/envUtils.ts` | `getClaudeConfigHomeDir()` |
| `src/services/analytics/growthbook.ts` | `getFeatureValue_CACHED_MAY_BE_STALE()` |
| `src/services/analytics/index.ts` | `logEvent()` |

### 5.2 外部依赖

| 依赖 | 用途 |
|------|------|
| `url-handler-napi` (NAPI 模块) | macOS Apple Event 处理（`waitForUrlEvent()`）|
| `fs/promises` | 文件系统操作 |
| `os` | `homedir()`, `platform` 检测 |
| `path` | 路径处理 |
| `child_process` | `spawn()` 启动终端 |

### 5.3 OS 级交互

| 平台 | 交互方式 | 具体命令/文件 |
|------|----------|---------------|
| macOS | LaunchServices | `lsregister -R` 注册应用 |
| macOS | Spotlight | `mdfind kMDItemCFBundleIdentifier` 查找应用 |
| macOS | AppleScript | `osascript -e 'tell application ...'` 控制终端 |
| Linux | xdg-utils | `xdg-mime default` 注册协议处理程序 |
| Windows | Registry | `reg add/query` 读写注册表 |
| All | 终端启动 | `open`, `spawn`, `cmd /c start` |

---

## 6. 风险、边界与改进建议

### 6.1 安全风险

#### 6.1.1 已缓解的风险
| 风险 | 缓解措施 |
|------|----------|
| 命令注入 | 纯 argv 路径终端无需 shell 转义；shell 路径使用专用转义函数 |
| 路径遍历 | `cwd` 必须是绝对路径且通过正则校验 |
| Unicode 隐藏字符 | `partiallySanitizeUnicode()` NFKC 规范化 + 移除隐藏字符 |
| 提示注入（超长）| 5000 字符限制 + 横幅警告 |
| 控制字符注入 | 拒绝 0x00-0x1F 和 0x7F 字符 |

#### 6.1.2 残留风险
| 风险 | 说明 | 建议 |
|------|------|------|
| repo slug 验证 | 仅验证格式，不验证所有权 | 可考虑验证远程 URL 匹配 |
| FETCH_HEAD 时间 | 仅作为提示，不阻止执行 | 考虑添加强制刷新选项 |
| 终端检测失败 | 无可用终端时静默失败 | 改进错误提示，引导用户安装终端 |

### 6.2 边界情况

#### 6.2.1 已知边界
| 场景 | 行为 |
|------|------|
| Windows cmd.exe 路径长度 | 8191 字符限制，query 限制 5000 字符留有余量 |
| 无本地克隆的 repo | 回退到 home 目录，不报错 |
| 多个终端安装 | 按优先级列表选择第一个 |
| 终端启动失败 | macOS 回退到 Terminal.app，其他平台返回 false |
| 协议注册失败（EACCES）| 24 小时退避，避免重复尝试 |
| 协议注册失败（ENOSPC）| 同上 |

#### 6.2.2 未处理边界
| 场景 | 潜在问题 |
|------|----------|
| 工作目录不存在 | 未显式检查，可能导致终端启动失败 |
| repo 路径存在但内容不匹配 | 未验证远程 URL，可能打开错误仓库 |
| 终端偏好存储失败 | 静默失败，下次使用默认优先级 |

### 6.3 改进建议

#### 6.3.1 高优先级
1. **添加工作目录存在性检查**
   - 在 `resolveCwd()` 中添加 `pathExists` 检查
   - 不存在时回退到 home 目录并记录警告

2. **验证 repo 路径内容**
   - 在 `filterExistingPaths` 后添加远程 URL 验证
   - 使用 `validateRepoAtPath()` 确保路径内容与预期 repo 匹配

3. **改进终端启动失败处理**
   - 添加更详细的错误日志
   - 向用户显示可操作的错误信息（如 "请安装终端模拟器"）

#### 6.3.2 中优先级
4. **支持更多终端**
   - Windows: 添加 Fluent Terminal、Tabby 支持
   - Linux: 添加 foot、rio 支持
   - macOS: 添加 Rio 支持

5. **协议注册状态 UI**
   - 在 `/config` 或 `/doctor` 中显示协议注册状态
   - 允许用户手动触发重新注册

6. **Deep Link 历史记录**
   - 记录最近使用的 deep link 参数
   - 支持从 `/resume` 恢复 deep link 启动的会话

#### 6.3.3 低优先级
7. **单元测试覆盖**
   - 当前模块无单元测试
   - 建议添加 `parseDeepLink` 和 shell 转义函数的测试

8. **性能优化**
   - `detectMacosTerminal` 的 `mdfind` 调用可并行化
   - `readLastFetchTime` 可缓存结果

### 6.4 监控与可观测性

当前已实现：
- `tengu_deep_link_registered` 事件（成功/失败）
- `tengu_deep_link_opened` 事件（有/无 prefill/repo）
- `logForDebugging` 调试日志

建议添加：
- 终端检测耗时指标
- 协议注册耗时指标
- 终端启动成功率指标
