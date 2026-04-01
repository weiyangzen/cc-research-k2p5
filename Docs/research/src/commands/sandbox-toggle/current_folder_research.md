# 研究文档：src/commands/sandbox-toggle

## 1. 场景与职责

`sandbox-toggle` 是 Claude Code CLI 中负责**沙箱配置管理**的核心命令模块。它提供了一个交互式的 TUI 界面，让用户能够：

- **启用/禁用沙箱功能**：控制 Bash 命令是否在隔离环境中执行
- **配置沙箱模式**：选择"自动允许模式"(auto-allow)或"常规模式"(regular)
- **管理排除命令**：配置哪些命令不需要沙箱隔离
- **查看依赖状态**：检查沙箱运行所需的系统依赖是否满足
- **配置覆盖规则**：设置是否允许命令在非沙箱环境中回退执行

### 业务场景

1. **安全执行 Bash 命令**：通过沙箱隔离防止恶意代码执行对主机系统的破坏
2. **企业级部署**：支持通过 managed settings 进行策略控制，锁定沙箱配置
3. **跨平台支持**：支持 macOS (Seatbelt)、Linux/WSL2 (bubblewrap + seccomp)

---

## 2. 功能点目的

### 2.1 核心功能

| 功能 | 目的 | 用户价值 |
|------|------|----------|
| 沙箱开关 | 控制沙箱功能的启用/禁用 | 用户可根据需要灵活控制安全级别 |
| 自动允许模式 | 沙箱内命令自动执行，无需每次确认 | 提升开发效率，减少重复确认 |
| 排除命令管理 | 指定特定命令不经过沙箱 | 处理沙箱不兼容的特殊命令 |
| 依赖检查 | 检查 bubblewrap、socat、ripgrep 等依赖 | 帮助用户诊断沙箱无法启动的原因 |
| 策略锁定检测 | 检测配置是否被企业策略覆盖 | 明确告知用户配置受限状态 |

### 2.2 子命令支持

- `/sandbox` - 打开交互式配置界面
- `/sandbox exclude "command pattern"` - 添加排除命令模式

---

## 3. 具体技术实现

### 3.1 模块结构

```
src/commands/sandbox-toggle/
├── index.ts           # 命令定义与元数据
└── sandbox-toggle.tsx # 命令实现与交互逻辑
```

### 3.2 关键流程

#### 3.2.1 命令入口流程 (index.ts)

```typescript
// 命令定义结构
const command = {
  name: 'sandbox',
  description: // 动态生成，包含当前状态
    // - 沙箱启用/禁用状态
    // - 自动允许模式状态
    // - 回退允许状态
    // - 策略锁定状态
    // - 依赖缺失警告
  isHidden: // 根据平台支持性和 enabledPlatforms 设置动态决定
  immediate: true,  // 立即执行，不等待停止点
  type: 'local-jsx', // JSX 交互式命令
  load: () => import('./sandbox-toggle.js'),
} satisfies Command
```

**动态描述生成逻辑**：
1. 检查 `SandboxManager.isSandboxingEnabled()` - 沙箱是否实际启用
2. 检查 `SandboxManager.isAutoAllowBashIfSandboxedEnabled()` - 自动允许模式
3. 检查 `SandboxManager.areUnsandboxedCommandsAllowed()` - 是否允许非沙箱回退
4. 检查 `SandboxManager.areSandboxSettingsLockedByPolicy()` - 是否被策略锁定
5. 检查 `SandboxManager.checkDependencies()` - 依赖状态

#### 3.2.2 交互式配置流程 (sandbox-toggle.tsx)

```typescript
export async function call(
  onDone: (result?: string) => void,
  _context: unknown,
  args?: string
): Promise<React.ReactNode | null>
```

**执行流程**：

1. **平台兼容性检查**
   ```typescript
   if (!SandboxManager.isSupportedPlatform()) {
     // WSL1 显示特定错误：需要 WSL2
     // 其他不支持平台显示通用错误
   }
   ```

2. **依赖检查**
   ```typescript
   const depCheck = SandboxManager.checkDependencies();
   // 返回 { errors: string[], warnings: string[] }
   ```

3. **平台启用列表检查**
   ```typescript
   if (!SandboxManager.isPlatformInEnabledList()) {
     // 当前平台不在 enabledPlatforms 列表中
   }
   ```

4. **策略锁定检查**
   ```typescript
   if (SandboxManager.areSandboxSettingsLockedByPolicy()) {
     // 配置被 flagSettings 或 policySettings 锁定
   }
   ```

5. **参数解析与路由**
   - 无参数 → 渲染 `SandboxSettings` 交互式组件
   - `exclude "pattern"` → 添加排除命令模式

#### 3.2.3 交互式配置界面 (SandboxSettings.tsx)

使用 Tab 布局组织配置选项：

| Tab | 组件 | 功能 |
|-----|------|------|
| Mode | `SandboxModeTab` | 选择沙箱模式：auto-allow / regular / disabled |
| Overrides | `SandboxOverridesTab` | 配置是否允许非沙箱回退 |
| Dependencies | `SandboxDependenciesTab` | 显示依赖检查详情 |
| Config | `SandboxConfigTab` | 显示当前沙箱配置详情 |

**模式选择逻辑**：
```typescript
type SandboxMode = 'auto-allow' | 'regular' | 'disabled';

// 选择 auto-allow
await SandboxManager.setSandboxSettings({
  enabled: true,
  autoAllowBashIfSandboxed: true
});

// 选择 regular
await SandboxManager.setSandboxSettings({
  enabled: true,
  autoAllowBashIfSandboxed: false
});

// 选择 disabled
await SandboxManager.setSandboxSettings({
  enabled: false,
  autoAllowBashIfSandboxed: false
});
```

### 3.3 数据结构

#### 3.3.1 沙箱设置 Schema (src/entrypoints/sandboxTypes.ts)

```typescript
// 网络配置
SandboxNetworkConfigSchema = {
  allowedDomains?: string[],           // 允许的域名
  allowManagedDomainsOnly?: boolean,   // 仅使用托管域名
  allowUnixSockets?: string[],         // 允许的 Unix socket 路径 (macOS)
  allowAllUnixSockets?: boolean,       // 允许所有 Unix sockets
  allowLocalBinding?: boolean,         // 允许本地绑定
  httpProxyPort?: number,              // HTTP 代理端口
  socksProxyPort?: number,             // SOCKS 代理端口
}

// 文件系统配置
SandboxFilesystemConfigSchema = {
  allowWrite?: string[],    // 额外允许写入的路径
  denyWrite?: string[],     // 禁止写入的路径
  denyRead?: string[],      // 禁止读取的路径
  allowRead?: string[],     // 重新允许读取的路径（在 denyRead 区域内）
  allowManagedReadPathsOnly?: boolean, // 仅使用托管读取路径
}

// 沙箱设置
SandboxSettingsSchema = {
  enabled?: boolean,                    // 是否启用沙箱
  failIfUnavailable?: boolean,          // 沙箱不可用时是否报错
  enabledPlatforms?: Platform[],        // 启用沙箱的平台列表
  autoAllowBashIfSandboxed?: boolean,   // 沙箱内自动允许 Bash
  allowUnsandboxedCommands?: boolean,   // 允许非沙箱命令回退
  network?: SandboxNetworkConfig,
  filesystem?: SandboxFilesystemConfig,
  ignoreViolations?: Record<string, string[]>, // 忽略的违规
  enableWeakerNestedSandbox?: boolean,
  enableWeakerNetworkIsolation?: boolean,
  excludedCommands?: string[],          // 排除的命令模式
  ripgrep?: { command: string, args?: string[] },
}
```

#### 3.3.2 依赖检查结果

```typescript
interface SandboxDependencyCheck {
  errors: string[];   // 阻止沙箱运行的错误
  warnings: string[]; // 不影响运行但需注意的警告
}
```

**平台特定依赖**：
- **macOS**: ripgrep (rg) - 使用内置 Seatbelt
- **Linux/WSL**: ripgrep + bubblewrap (bwrap) + socat + seccomp filter

### 3.4 关键协议与接口

#### 3.4.1 SandboxManager 接口 (ISandboxManager)

```typescript
interface ISandboxManager {
  // 初始化
  initialize(sandboxAskCallback?: SandboxAskCallback): Promise<void>
  
  // 状态查询
  isSupportedPlatform(): boolean
  isPlatformInEnabledList(): boolean
  isSandboxingEnabled(): boolean
  isSandboxEnabledInSettings(): boolean
  getSandboxUnavailableReason(): string | undefined
  
  // 配置查询
  isAutoAllowBashIfSandboxedEnabled(): boolean
  areUnsandboxedCommandsAllowed(): boolean
  isSandboxRequired(): boolean
  areSandboxSettingsLockedByPolicy(): boolean
  
  // 依赖检查
  checkDependencies(): SandboxDependencyCheck
  
  // 配置管理
  setSandboxSettings(options: {...}): Promise<void>
  getExcludedCommands(): string[]
  
  // 沙箱包装
  wrapWithSandbox(command: string, ...): Promise<string>
  
  // 配置获取
  getFsReadConfig(): FsReadRestrictionConfig
  getFsWriteConfig(): FsWriteRestrictionConfig
  getNetworkRestrictionConfig(): NetworkRestrictionConfig
  
  // 清理
  cleanupAfterCommand(): void
  reset(): Promise<void>
}
```

#### 3.4.2 与 BashTool 的集成

沙箱配置直接影响 `BashTool` 的权限检查流程：

```typescript
// src/tools/BashTool/bashPermissions.ts
if (
  SandboxManager.isSandboxingEnabled() &&
  SandboxManager.isAutoAllowBashIfSandboxedEnabled() &&
  shouldUseSandbox(input)
) {
  const sandboxAutoAllowResult = checkSandboxAutoAllow(input, context);
  // 如果没有显式 deny/ask 规则，自动允许
}
```

`shouldUseSandbox()` 判断逻辑 (src/tools/BashTool/shouldUseSandbox.ts)：
1. 沙箱是否启用
2. 是否显式禁用沙箱 (`dangerouslyDisableSandbox`)
3. 是否允许非沙箱命令 (`allowUnsandboxedCommands`)
4. 命令是否在排除列表中 (`excludedCommands`)

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件

| 文件 | 职责 |
|------|------|
| `src/commands/sandbox-toggle/index.ts` | 命令定义、动态描述生成、可见性控制 |
| `src/commands/sandbox-toggle/sandbox-toggle.tsx` | 命令实现、参数路由、错误处理 |
| `src/utils/sandbox/sandbox-adapter.ts` | SandboxManager 实现、配置转换、运行时适配 |
| `src/entrypoints/sandboxTypes.ts` | 沙箱配置 Schema 定义 |

### 4.2 UI 组件文件

| 文件 | 职责 |
|------|------|
| `src/components/sandbox/SandboxSettings.tsx` | 主配置界面、Tab 容器、模式选择 |
| `src/components/sandbox/SandboxConfigTab.tsx` | 配置详情展示 |
| `src/components/sandbox/SandboxDependenciesTab.tsx` | 依赖状态展示 |
| `src/components/sandbox/SandboxOverridesTab.tsx` | 覆盖规则配置 |
| `src/components/sandbox/SandboxDoctorSection.tsx` | Doctor 命令中的沙箱状态 |

### 4.3 集成文件

| 文件 | 集成点 |
|------|--------|
| `src/commands.ts` | 命令注册：L149 导入，L336 添加到命令列表 |
| `src/tools/BashTool/bashPermissions.ts` | 权限检查中的沙箱自动允许逻辑 |
| `src/tools/BashTool/shouldUseSandbox.ts` | 判断是否使用沙箱执行命令 |
| `src/utils/settings/types.ts` | SettingsJson 中的 sandbox 字段定义 |

### 4.4 代码路径示例

**用户执行 `/sandbox` 命令的完整路径**：

```
1. REPL 接收命令
   ↓
2. src/commands.ts:findCommand() 找到 sandboxToggle 命令
   ↓
3. 命令类型为 'local-jsx'，调用 load() 加载
   src/commands/sandbox-toggle/index.ts:47
   ↓
4. 执行 sandbox-toggle.tsx:call()
   - 检查平台支持性
   - 检查依赖
   - 检查策略锁定
   ↓
5. 渲染 SandboxSettings 组件
   ↓
6. 用户在 Mode Tab 选择模式
   ↓
7. 调用 SandboxManager.setSandboxSettings()
   src/utils/sandbox/sandbox-adapter.ts:669
   ↓
8. 更新 localSettings
   src/utils/settings/settings.ts:updateSettingsForSource()
```

**Bash 命令执行时的沙箱检查路径**：

```
1. BashTool 执行
   ↓
2. bashToolHasPermission()
   src/tools/BashTool/bashPermissions.ts:1663
   ↓
3. 检查沙箱自动允许条件
   L1831-1843
   ↓
4. shouldUseSandbox()
   src/tools/BashTool/shouldUseSandbox.ts:130
   ↓
5. containsExcludedCommand() - 检查排除列表
   ↓
6. 如果通过检查，调用 checkSandboxAutoAllow()
   ↓
7. 如果允许，命令通过 wrapWithSandbox() 包装执行
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖包

| 包名 | 用途 |
|------|------|
| `@anthropic-ai/sandbox-runtime` | 核心沙箱运行时 (SandboxManager, 配置类型) |
| `figures` | 终端图标 (✓, ○, ⚠) |

### 5.2 系统依赖

| 依赖 | 平台 | 用途 |
|------|------|------|
| ripgrep (rg) | 所有平台 | 扫描危险目录 |
| bubblewrap (bwrap) | Linux/WSL | 沙箱容器 |
| socat | Linux/WSL | 网络代理 |
| seccomp filter | Linux/WSL | 系统调用过滤 |
| Seatbelt | macOS | 内置沙箱框架 |

### 5.3 内部模块依赖

```
sandbox-toggle/index.ts
├── ../../commands.js (Command 类型)
├── ../../utils/sandbox/sandbox-adapter.js (SandboxManager)
└── figures (图标)

sandbox-toggle/sandbox-toggle.tsx
├── ../../bootstrap/state.js (getCwdState)
├── ../../components/sandbox/SandboxSettings.js (UI)
├── ../../ink.js (color, theme)
├── ../../utils/platform.js (getPlatform)
├── ../../utils/sandbox/sandbox-adapter.js (SandboxManager, addToExcludedCommands)
└── ../../utils/settings/settings.js (getSettings_DEPRECATED, getSettingsFilePathForSource)

sandbox-adapter.ts
├── @anthropic-ai/sandbox-runtime (核心沙箱)
├── ../../bootstrap/state.js (CWD 状态)
├── ../../utils/settings/*.js (设置管理)
├── ../../utils/platform.js (平台检测)
├── ../../utils/ripgrep.js (rg 配置)
└── ../../tools/*/prompt.js (工具名常量)
```

### 5.4 设置系统集成

沙箱配置存储在多层设置系统中：

```
设置优先级（高到低）：
1. flagSettings (CLI 标志)
2. policySettings (managed-settings.json / MDM)
3. projectSettings (.claude/settings.json)
4. localSettings (.claude/settings.local.json)
5. userSettings (~/.claude/settings.json)
6. defaultSettings

策略锁定检测：检查 flagSettings 和 policySettings 是否设置了 sandbox 相关字段
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 安全风险

1. **沙箱逃逸风险**
   - **风险**: bubblewrap 沙箱可能存在逃逸漏洞
   - **缓解**: 使用最小权限原则，限制沙箱内可访问的文件和网络
   - **代码**: `sandbox-adapter.ts:231-280` 阻止写入设置文件和 .claude/skills

2. **Git 裸仓库攻击**
   - **风险**: 攻击者可在 cwd 放置 HEAD/objects/refs 文件，欺骗 git 将其视为裸仓库
   - **缓解**: `scrubBareGitRepoFiles()` 在命令执行后清理这些文件
   - **代码**: `sandbox-adapter.ts:267-280, 404-414`

3. **策略锁定绕过**
   - **风险**: 用户可能通过修改低优先级设置绕过企业策略
   - **缓解**: `areSandboxSettingsLockedByPolicy()` 检测高优先级设置覆盖
   - **代码**: `sandbox-adapter.ts:647-664`

#### 6.1.2 功能风险

1. **依赖缺失导致沙箱静默失效**
   - **风险**: 用户启用沙箱但依赖缺失时，命令会以非沙箱方式执行
   - **缓解**: `getSandboxUnavailableReason()` 在启动时检测并警告
   - **代码**: `sandbox-adapter.ts:562-592`

2. **WSL1 不支持**
   - **风险**: WSL1 用户无法使用沙箱，但可能不清楚原因
   - **缓解**: 显示特定错误消息说明需要 WSL2
   - **代码**: `sandbox-toggle.tsx:14-19`

3. **Glob 模式在 Linux 上不完全支持**
   - **风险**: bubblewrap 不支持 glob 模式，权限规则可能不按预期工作
   - **缓解**: `getLinuxGlobPatternWarnings()` 显示警告
   - **代码**: `sandbox-adapter.ts:597-642`

### 6.2 边界条件

| 边界条件 | 行为 |
|----------|------|
| 平台不支持 (Windows, WSL1) | 命令隐藏或显示错误消息 |
| enabledPlatforms 不包含当前平台 | 沙箱禁用，显示平台限制错误 |
| 依赖缺失 | 沙箱禁用，显示依赖安装指引 |
| 策略锁定 | 显示锁定状态，阻止本地修改 |
| 同时启用 sandbox 和 autoAllow | 命令在沙箱内自动执行 |
| 禁用 sandbox | 命令按常规权限流程执行 |
| excludedCommands 匹配 | 命令跳过沙箱，按常规权限执行 |

### 6.3 改进建议

#### 6.3.1 功能增强

1. **更细粒度的排除规则**
   - 当前: 仅支持命令前缀/通配符匹配
   - 建议: 支持基于路径、参数、环境变量的排除条件

2. **沙箱性能监控**
   - 当前: 无沙箱执行性能数据
   - 建议: 添加沙箱启动时间、内存占用等指标收集

3. **可视化沙箱违规日志**
   - 当前: 违规信息存储在 SandboxViolationStore
   - 建议: 在 SandboxConfigTab 中添加违规历史查看

4. **一键修复依赖**
   - 当前: 仅显示安装命令
   - 建议: 提供自动安装脚本执行（需用户确认）

#### 6.3.2 代码质量

1. **类型安全增强**
   - 当前: `sandbox-toggle.tsx:call()` 中 `_context: unknown`
   - 建议: 使用具体的上下文类型

2. **错误处理统一**
   - 当前: 错误消息分散在各处
   - 建议: 集中定义错误码和消息模板

3. **测试覆盖**
   - 建议: 添加 sandbox-toggle 命令的集成测试
   - 建议: 模拟不同平台/依赖状态的单元测试

#### 6.3.3 用户体验

1. **配置导入/导出**
   - 建议: 支持沙箱配置的快速导入导出

2. **配置验证**
   - 建议: 在保存前验证路径是否存在、域名格式是否正确

3. **帮助提示增强**
   - 建议: 在 UI 中添加更多工具提示 explaining 各选项的安全影响

---

## 7. 附录

### 7.1 相关文档链接

- 沙箱文档: https://code.claude.com/docs/en/sandboxing
- 配置文档: https://code.claude.com/docs/en/sandboxing#configure-sandboxing

### 7.2 关键常量

```typescript
// 平台支持
SUPPORTED_PLATFORMS = ['macos', 'linux', 'wsl']

// 设置键
SANDBOX_SETTINGS_KEYS = [
  'sandbox.enabled',
  'sandbox.autoAllowBashIfSandboxed',
  'sandbox.allowUnsandboxedCommands',
  'sandbox.network.allowedDomains',
  'sandbox.filesystem.allowWrite',
  'sandbox.excludedCommands',
]
```

### 7.3 调试技巧

```bash
# 查看沙箱调试日志
CLAUDE_CODE_DEBUG=1 claude

# 禁用命令注入检查（测试用）
CLAUDE_CODE_DISABLE_COMMAND_INJECTION_CHECK=1 claude

# 查看沙箱配置
/sandbox → Config Tab
```
