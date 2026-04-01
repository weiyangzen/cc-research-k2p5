# src/utils/sandbox 深度研究文档

> **研究范围**: `src/utils/sandbox/*`  
> **执行器**: kimi (k2p5)  
> **生成时间**: 2026-04-01

---

## 1. 场景与职责

### 1.1 模块定位

`src/utils/sandbox` 是 Claude Code CLI 的沙箱适配层，作为 **@anthropic-ai/sandbox-runtime** 外部包与 Claude CLI 内部系统之间的桥梁。该模块负责：

1. **沙箱生命周期管理**: 初始化、配置更新、重置
2. **权限系统集成**: 将 Claude Code 的权限规则转换为沙箱运行时配置
3. **命令包装**: 为 Bash/PowerShell 命令包装沙箱隔离层
4. **网络代理管理**: 提供 HTTP/HTTPS 代理端口用于网络访问控制
5. **违规监控**: 跟踪和报告沙箱违规事件

### 1.2 使用场景

| 场景 | 描述 |
|------|------|
| **Bash 命令执行** | 通过 `Shell.ts` 包装用户命令，在隔离环境中执行 |
| **网络访问控制** | 限制沙箱内进程只能访问允许的域名 |
| **文件系统隔离** | 控制沙箱内进程的读写权限范围 |
| **HTTP Hook 执行** | 通过沙箱代理路由 HTTP 请求，强制执行域名白名单 |
| **权限自动允许** | 当沙箱启用时，自动允许符合策略的命令 |

---

## 2. 功能点目的

### 2.1 核心功能模块

#### 2.1.1 沙箱适配器 (`sandbox-adapter.ts`)

**目的**: 包装底层 sandbox-runtime，提供 Claude CLI 特定的集成

**关键功能**:
- **配置转换**: 将 `SettingsJson` 转换为 `SandboxRuntimeConfig`
- **路径解析**: 处理 Claude Code 特有的路径约定 (`//path`, `/path`)
- **平台检测**: 支持 macOS、Linux、WSL2（WSL1 不支持）
- **依赖检查**: 检查 bubblewrap、socat、seccomp 等依赖

#### 2.1.2 UI 工具 (`sandbox-ui-utils.ts`)

**目的**: 提供沙箱违规信息的 UI 显示工具

**功能**:
- `removeSandboxViolationTags()`: 从错误消息中移除沙箱违规标签，用于清理显示

### 2.2 配置体系

#### 2.2.1 SandboxSettings 配置项 (来自 `src/entrypoints/sandboxTypes.ts`)

```typescript
interface SandboxSettings {
  enabled?: boolean                          // 是否启用沙箱
  failIfUnavailable?: boolean               // 沙箱不可用时是否报错退出
  autoAllowBashIfSandboxed?: boolean        // 沙箱内 Bash 命令是否自动允许
  allowUnsandboxedCommands?: boolean        // 是否允许非沙箱命令
  excludedCommands?: string[]               // 排除命令列表
  enableWeakerNestedSandbox?: boolean       // 是否启用弱嵌套沙箱
  enableWeakerNetworkIsolation?: boolean    // macOS: 允许 trustd 访问
  network?: {
    allowedDomains?: string[]               // 允许访问的域名
    allowManagedDomainsOnly?: boolean       // 仅使用托管域名
    allowUnixSockets?: string[]             // 允许的 Unix socket 路径
    allowAllUnixSockets?: boolean           // 允许所有 Unix sockets
    allowLocalBinding?: boolean             // 允许本地绑定
    httpProxyPort?: number                  // HTTP 代理端口
    socksProxyPort?: number                 // SOCKS 代理端口
  }
  filesystem?: {
    allowWrite?: string[]                   // 允许写入路径
    denyWrite?: string[]                    // 拒绝写入路径
    denyRead?: string[]                     // 拒绝读取路径
    allowRead?: string[]                    // 允许读取路径（在 denyRead 区域内）
    allowManagedReadPathsOnly?: boolean     // 仅使用托管读取路径
  }
  ignoreViolations?: Record<string, string[]> // 忽略的违规配置
  ripgrep?: { command: string; args?: string[] } // ripgrep 配置
}
```

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 沙箱初始化流程

```
REPL.tsx / print.ts
    ↓
SandboxManager.initialize(sandboxAskCallback)
    ↓
1. 检测 git worktree 主仓库路径
2. 转换 settings → SandboxRuntimeConfig
3. 调用 BaseSandboxManager.initialize()
4. 订阅设置变更事件 (settingsChangeDetector)
```

**关键代码路径**: `src/utils/sandbox/sandbox-adapter.ts:730-792`

#### 3.1.2 命令包装流程

```
BashTool.tsx / PowerShellTool.tsx
    ↓
exec() in Shell.ts
    ↓
SandboxManager.wrapWithSandbox(command, binShell, customConfig, abortSignal)
    ↓
BaseSandboxManager.wrapWithSandbox() (来自 @anthropic-ai/sandbox-runtime)
```

**关键代码路径**: `src/utils/Shell.ts:259-266`

#### 3.1.3 配置转换流程

```
convertToSandboxRuntimeConfig(settings)
    ↓
1. 提取网络域名 (从 WebFetch 权限规则)
2. 提取文件系统路径 (从 Edit/Read 权限规则)
3. 处理 sandbox.filesystem.* 设置
4. 配置 ripgrep
    ↓
返回 SandboxRuntimeConfig
```

**关键代码路径**: `src/utils/sandbox/sandbox-adapter.ts:172-381`

### 3.2 数据结构

#### 3.2.1 SandboxRuntimeConfig (来自 @anthropic-ai/sandbox-runtime)

```typescript
interface SandboxRuntimeConfig {
  network: {
    allowedDomains: string[]
    deniedDomains: string[]
    allowUnixSockets?: string[]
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
  ignoreViolations?: IgnoreViolationsConfig
  enableWeakerNestedSandbox?: boolean
  enableWeakerNetworkIsolation?: boolean
  ripgrep?: {
    command: string
    args?: string[]
    argv0?: string
  }
}
```

#### 3.2.2 ISandboxManager 接口

```typescript
interface ISandboxManager {
  initialize(sandboxAskCallback?: SandboxAskCallback): Promise<void>
  isSupportedPlatform(): boolean
  isPlatformInEnabledList(): boolean
  getSandboxUnavailableReason(): string | undefined
  isSandboxingEnabled(): boolean
  isSandboxEnabledInSettings(): boolean
  checkDependencies(): SandboxDependencyCheck
  isAutoAllowBashIfSandboxedEnabled(): boolean
  areUnsandboxedCommandsAllowed(): boolean
  isSandboxRequired(): boolean
  areSandboxSettingsLockedByPolicy(): boolean
  setSandboxSettings(options: {...}): Promise<void>
  getFsReadConfig(): FsReadRestrictionConfig
  getFsWriteConfig(): FsWriteRestrictionConfig
  getNetworkRestrictionConfig(): NetworkRestrictionConfig
  getExcludedCommands(): string[]
  wrapWithSandbox(command: string, binShell?, customConfig?, abortSignal?): Promise<string>
  refreshConfig(): void
  reset(): Promise<void>
  // ... 更多方法
}
```

### 3.3 路径解析协议

Claude Code 使用特殊的路径前缀约定：

| 前缀 | 含义 | 示例 |
|------|------|------|
| `//path` | 绝对路径（从文件系统根） | `//.aws/**` → `/.aws/**` |
| `/path` | 相对于设置文件目录 | `/foo/**` → `${settingsDir}/foo/**` |
| `~/path` | 用户主目录 | 由 sandbox-runtime 处理 |
| `./path` 或 `path` | 相对路径 | 由 sandbox-runtime 处理 |

**实现**: `resolvePathPatternForSandbox()` @ `src/utils/sandbox/sandbox-adapter.ts:99-119`

### 3.4 安全机制

#### 3.4.1 Git 裸仓库防护

防止攻击者通过植入 Git 仓库文件（HEAD、objects、refs、hooks、config）逃逸沙箱：

```typescript
// 检测并拒绝写入这些路径
const bareGitRepoFiles = ['HEAD', 'objects', 'refs', 'hooks', 'config']
for (const gitFile of bareGitRepoFiles) {
  const p = resolve(dir, gitFile)
  try {
    statSync(p)
    denyWrite.push(p)  // 文件存在则拒绝写入
  } catch {
    bareGitRepoScrubPaths.push(p)  // 文件不存在则加入清理列表
  }
}
```

**清理**: `scrubBareGitRepoFiles()` 在命令执行后删除可能植入的文件

#### 3.4.2 Settings 文件保护

自动拒绝写入所有 settings.json 文件，防止沙箱逃逸：

```typescript
const settingsPaths = SETTING_SOURCES.map(source =>
  getSettingsFilePathForSource(source)
).filter((p): p is string => p !== undefined)
denyWrite.push(...settingsPaths)
denyWrite.push(getManagedSettingsDropInDir())
```

#### 3.4.3 Worktree 支持

检测 git worktree 并允许写入主仓库的 .git 目录：

```typescript
if (worktreeMainRepoPath && worktreeMainRepoPath !== cwd) {
  allowWrite.push(worktreeMainRepoPath)
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件

| 文件 | 行数 | 职责 |
|------|------|------|
| `src/utils/sandbox/sandbox-adapter.ts` | 985 | 沙箱适配器主实现 |
| `src/utils/sandbox/sandbox-ui-utils.ts` | 12 | UI 工具函数 |
| `src/entrypoints/sandboxTypes.ts` | 156 | 沙箱类型定义 (SDK 入口) |

### 4.2 调用方（上游依赖）

| 文件 | 用途 |
|------|------|
| `src/utils/Shell.ts:260` | `SandboxManager.wrapWithSandbox()` - 包装命令 |
| `src/utils/Shell.ts:392` | `SandboxManager.cleanupAfterCommand()` - 清理 |
| `src/screens/REPL.tsx:2339` | `SandboxManager.initialize()` - 初始化沙箱 |
| `src/screens/REPL.tsx:4638,4709` | `SandboxManager.refreshConfig()` - 刷新配置 |
| `src/cli/print.ts:615,620` | 初始化沙箱（非交互式模式） |
| `src/main.tsx:314-316` | 上报沙箱状态到分析系统 |
| `src/tools/BashTool/BashTool.tsx:710` | `annotateStderrWithSandboxFailures()` |
| `src/tools/BashTool/shouldUseSandbox.ts:131` | 判断是否使用沙箱 |
| `src/tools/BashTool/bashPermissions.ts:1832` | 沙箱自动允许检查 |
| `src/tools/PowerShellTool/PowerShellTool.tsx:221,741` | PowerShell 沙箱支持 |
| `src/utils/permissions/pathValidation.ts:102` | 检查沙箱写入白名单 |
| `src/utils/permissions/permissions.ts:1096` | 权限决策中的沙箱检查 |
| `src/utils/hooks/execHttpHook.ts:24-35` | HTTP Hook 代理配置 |
| `src/commands/add-dir/add-dir.tsx:94` | 添加目录后刷新沙箱配置 |
| `src/commands/sandbox-toggle/*.tsx` | `/sandbox` 命令实现 |

### 4.3 被调用方（下游依赖）

| 包/模块 | 用途 |
|---------|------|
| `@anthropic-ai/sandbox-runtime` | 底层沙箱运行时 |
| `src/utils/settings/settings.ts` | 读取设置 |
| `src/utils/settings/changeDetector.ts` | 设置变更检测 |
| `src/bootstrap/state.ts` | 获取 CWD 状态 |
| `src/utils/permissions/filesystem.ts` | 获取 Claude temp 目录 |
| `src/utils/ripgrep.ts` | ripgrep 命令配置 |

### 4.4 UI 组件

| 文件 | 用途 |
|------|------|
| `src/components/sandbox/SandboxSettings.tsx` | 沙箱设置主界面 |
| `src/components/sandbox/SandboxConfigTab.tsx` | 配置展示标签页 |
| `src/components/sandbox/SandboxOverridesTab.tsx` | 覆盖设置标签页 |
| `src/components/sandbox/SandboxDependenciesTab.tsx` | 依赖检查标签页 |
| `src/components/sandbox/SandboxDoctorSection.tsx` | Doctor 命令集成 |
| `src/components/SandboxViolationExpandedView.tsx` | 违规详情展示 |
| `src/components/PromptInput/SandboxPromptFooterHint.tsx` | 提示栏沙箱状态 |
| `src/components/permissions/SandboxPermissionRequest.tsx` | 网络权限请求 |

---

## 5. 依赖与外部交互

### 5.1 外部包依赖

```
@anthropic-ai/sandbox-runtime
├── SandboxManager (BaseSandboxManager)
├── SandboxRuntimeConfigSchema
├── SandboxViolationStore
└── 类型定义 (FsReadRestrictionConfig, etc.)
```

### 5.2 系统依赖（Linux/WSL）

| 依赖 | 用途 | 检查方法 |
|------|------|----------|
| bubblewrap (bwrap) | 沙箱隔离 | `which bwrap` |
| socat | 网络代理 | `which socat` |
| seccomp BPF | Unix socket 阻断 | 加载 BPF 过滤器 |

### 5.3 与权限系统的集成

```
sandbox-adapter.ts
    ↓ 提供
isPathInSandboxWriteAllowlist() → pathValidation.ts
    ↓ 用于
权限决策 (allow/deny/ask)
```

### 5.4 与 HTTP Hook 的集成

```
execHttpHook.ts
    ↓ 动态导入
SandboxManager.isSandboxingEnabled()
SandboxManager.waitForNetworkInitialization()
SandboxManager.getProxyPort()
    ↓ 路由 HTTP 请求
通过沙箱代理强制执行域名白名单
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 平台限制

| 平台 | 支持状态 | 限制 |
|------|----------|------|
| macOS | ✅ 支持 | 完整功能，支持 log monitor |
| Linux | ✅ 支持 | bubblewrap 不支持 glob 模式 |
| WSL2 | ✅ 支持 | 同 Linux 限制 |
| WSL1 | ❌ 不支持 | 内核不支持必要的命名空间 |
| Windows (原生) | ❌ 不支持 | 无 bubblewrap 支持 |

#### 6.1.2 安全风险

1. **Git 裸仓库逃逸** (已缓解)
   - 攻击者植入 HEAD/objects/refs 文件可使 git 识别为裸仓库
   - 缓解: 拒绝写入这些路径，命令后清理

2. **Settings 文件修改** (已缓解)
   - 自动拒绝写入所有 settings.json 文件

3. **Unix Socket 泄露** (Linux)
   - seccomp 过滤器缺失时无法按路径过滤 Unix socket
   - 缓解: 显示警告，依赖 bubblewrap 的网络命名空间

4. **嵌套沙箱弱化**
   - `enableWeakerNestedSandbox` 选项降低安全性以支持嵌套

#### 6.1.3 功能边界

1. **Glob 模式限制**
   - Linux/WSL 上 bubblewrap 不支持 glob 模式
   - 只有 `/**` 后缀被正确处理

2. **PowerShell 沙箱**
   - 仅支持通过 `/bin/sh` 包装执行
   - 使用 `-EncodedCommand` 传递命令

3. **网络代理延迟**
   - 初始化是 fire-and-forget，首次 HTTP hook 可能需要等待

### 6.2 改进建议

#### 6.2.1 架构改进

1. **配置缓存优化**
   - 当前: 每次 `convertToSandboxRuntimeConfig()` 重新计算所有路径
   - 建议: 使用更细粒度的缓存，仅在实际变更时重新计算

2. **错误处理增强**
   - 当前: `getSandboxUnavailableReason()` 仅在启动时检查一次
   - 建议: 添加运行时健康检查，检测依赖项中途丢失

3. **平台抽象**
   - 当前: 平台检查分散在多个函数中
   - 建议: 统一平台能力检测接口

#### 6.2.2 安全增强

1. **Seccomp 自动安装**
   - 当前: 需要手动安装 seccomp BPF 过滤器
   - 建议: 提供自动安装脚本或内置回退机制

2. **违规事件持久化**
   - 当前: `SandboxViolationStore` 仅内存存储
   - 建议: 可选的审计日志持久化

3. **命令签名验证**
   - 建议: 对 `excludedCommands` 中的命令进行签名验证

#### 6.2.3 可观测性

1. **沙箱指标**
   - 建议: 添加沙箱命中率、违规频率等指标

2. **调试工具**
   - 建议: 提供 `/sandbox debug` 命令显示实时配置

### 6.3 测试建议

由于未发现专门的沙箱测试文件，建议添加：

1. **单元测试**
   - `resolvePathPatternForSandbox()` 的路径解析
   - `convertToSandboxRuntimeConfig()` 的配置转换
   - 平台检测逻辑

2. **集成测试**
   - 沙箱初始化/重置流程
   - 命令包装和解包
   - 设置变更传播

3. **安全测试**
   - Git 裸仓库逃逸尝试
   - Settings 文件写入阻止
   - 路径遍历攻击

---

## 7. 附录

### 7.1 配置示例

```json
{
  "sandbox": {
    "enabled": true,
    "autoAllowBashIfSandboxed": true,
    "allowUnsandboxedCommands": false,
    "failIfUnavailable": true,
    "network": {
      "allowedDomains": ["api.github.com", "registry.npmjs.org"],
      "allowManagedDomainsOnly": false,
      "allowUnixSockets": ["/var/run/docker.sock"]
    },
    "filesystem": {
      "allowWrite": ["/tmp/claude", "~/.cache"],
      "denyWrite": ["~/.ssh", "~/.aws"],
      "denyRead": ["~/.password-store"]
    },
    "excludedCommands": ["docker exec *", "kubectl exec *"]
  }
}
```

### 7.2 关键常量

| 常量 | 值 | 位置 |
|------|-----|------|
| DEFAULT_TIMEOUT | 30 分钟 | `src/utils/Shell.ts:44` |
| 沙箱临时目录 | `/tmp/${getClaudeTempDirName()}` | `src/utils/Shell.ts:204-207` |

### 7.3 相关文档

- 代码内文档: `src/utils/sandbox/sandbox-adapter.ts` 头部注释
- 用户文档: https://code.claude.com/docs/en/sandboxing
