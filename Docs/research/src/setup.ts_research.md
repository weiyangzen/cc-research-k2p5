# setup.ts 研究文档

## 场景与职责

`setup.ts` 是 Claude Code 的初始化设置模块，负责在应用启动时执行所有必要的初始化工作。该模块在 CLI 入口（main.tsx）和打印模式（print.ts）中都被调用，确保无论交互模式还是非交互模式都能正确配置运行环境。

**核心职责：**
- Node.js 版本检查
- 会话管理（自定义会话 ID、工作区切换）
- UDS（Unix Domain Socket）消息服务器启动
- 终端备份恢复（iTerm2、Terminal.app）
- Git Worktree 创建和管理
- 后台任务初始化
- 插件和技能预加载
- 权限模式安全验证
- 分析事件发射

## 功能点目的

### 1. 启动流程架构

```
setup(cwd, permissionMode, ...)
├── 基础检查（Node 版本）
├── 会话设置（自定义 ID）
├── UDS 消息服务器启动
├── 终端备份恢复
├── CWD 设置
├── Hooks 配置捕获
├── Worktree 处理（如启用）
├── 后台任务初始化
├── 预加载优化
├── 权限安全验证
└── 退出事件记录
```

### 2. 主要功能模块

| 模块 | 功能 | 条件 |
|-----|------|------|
| Node 版本检查 | 确保 Node.js >= 18 | 始终 |
| UDS 消息服务器 | 启动 Unix Domain Socket 服务 | 非 bare 模式或显式路径 |
| 终端备份恢复 | 恢复 iTerm2/Terminal.app 设置 | 交互模式且 swarms 启用 |
| Worktree 创建 | 创建 Git worktree 会话 | `--worktree` 启用 |
| 后台任务 | 初始化会话内存、上下文折叠等 | 非 bare 模式 |
| 插件预加载 | 加载插件 hooks 和命令 | 非跳过条件 |
| 权限验证 | 检查 root/sudo 和沙箱环境 | bypass 模式 |

### 3. Worktree 模式

支持两种工作模式：
- **Git 模式**：在 Git 仓库中创建 worktree，支持 tmux 会话
- **Hook 模式**：通过 WorktreeCreate hook 支持非 Git VCS

### 4. Bare 模式优化

`--bare` / `SIMPLE` 模式跳过非必要初始化：
- 跳过 UDS 消息服务器（除非显式指定路径）
- 跳过队友快照
- 跳过终端备份恢复
- 跳过插件预加载
- 跳过归属 hooks 和团队内存同步

## 具体技术实现

### 函数签名

```typescript
export async function setup(
  cwd: string,                                    // 工作目录
  permissionMode: PermissionMode,                // 权限模式
  allowDangerouslySkipPermissions: boolean,      // 是否允许跳过权限
  worktreeEnabled: boolean,                      // 是否启用 worktree
  worktreeName: string | undefined,              // worktree 名称
  tmuxEnabled: boolean,                          // 是否启用 tmux
  customSessionId?: string | null,               // 自定义会话 ID
  worktreePRNumber?: number,                     // PR 编号（用于命名）
  messagingSocketPath?: string,                  // UDS 套接字路径
): Promise<void>
```

### 关键流程详解

#### 1. Node.js 版本检查
```typescript
const nodeVersion = process.version.match(/^v(\d+)\./)?.[1]
if (!nodeVersion || parseInt(nodeVersion) < 18) {
  console.error(chalk.bold.red('Error: Claude Code requires Node.js version 18 or higher.'))
  process.exit(1)
}
```
- 使用正则提取主版本号
- 不符合要求时直接退出进程

#### 2. 自定义会话 ID
```typescript
if (customSessionId) {
  switchSession(asSessionId(customSessionId))
}
```
- 支持通过参数指定会话 ID
- 用于会话恢复和识别

#### 3. UDS 消息服务器
```typescript
if (!isBareMode() || messagingSocketPath !== undefined) {
  if (feature('UDS_INBOX')) {
    const m = await import('./utils/udsMessaging.js')
    await m.startUdsMessaging(
      messagingSocketPath ?? m.getDefaultUdsSocketPath(),
      { isExplicit: messagingSocketPath !== undefined },
    )
  }
}
```
- 条件：非 bare 模式或显式指定路径
- 特性开关：`UDS_INBOX`
- 动态导入避免启动时加载

#### 4. 终端备份恢复
```typescript
if (!getIsNonInteractiveSession()) {
  if (isAgentSwarmsEnabled()) {
    const restoredIterm2Backup = await checkAndRestoreITerm2Backup()
    // 处理恢复结果...
  }
  const restoredTerminalBackup = await checkAndRestoreTerminalBackup()
  // 处理恢复结果...
}
```
- 仅交互模式执行
- iTerm2 恢复需要 swarms 功能启用
- 失败时输出手动恢复指令

#### 5. Hooks 配置捕获
```typescript
setCwd(cwd)
captureHooksConfigSnapshot()
initializeFileChangedWatcher(cwd)
```
- **顺序关键**：必须在 `setCwd` 之后
- 捕获 hooks 配置防止隐藏修改
- 初始化文件变更监视器

#### 6. Worktree 创建
```typescript
if (worktreeEnabled) {
  // 检查 Git 或 Hook 支持
  const hasHook = hasWorktreeCreateHook()
  const inGit = await getIsGit()
  if (!hasHook && !inGit) {
    process.stderr.write(chalk.red('Error: Can only use --worktree in a git repository...'))
    process.exit(1)
  }
  
  // 解析到主仓库根目录
  const mainRepoRoot = findCanonicalGitRoot(getCwd())
  if (mainRepoRoot !== (findGitRoot(getCwd()) ?? getCwd())) {
    process.chdir(mainRepoRoot)
    setCwd(mainRepoRoot)
  }
  
  // 创建 worktree
  const worktreeSession = await createWorktreeForSession(...)
  
  // 可选：创建 tmux 会话
  if (tmuxEnabled && tmuxSessionName) {
    await createTmuxSessionForWorktree(tmuxSessionName, worktreeSession.worktreePath)
  }
  
  // 切换到 worktree 目录
  process.chdir(worktreeSession.worktreePath)
  setCwd(worktreeSession.worktreePath)
  setOriginalCwd(getCwd())
  setProjectRoot(getCwd())
  saveWorktreeState(worktreeSession)
  clearMemoryFileCaches()
  updateHooksConfigSnapshot()
}
```

关键步骤：
1. 验证 Git 或 Hook 支持
2. 解析到主仓库根目录（处理从 worktree 内部调用的情况）
3. 生成会话名称（基于 PR 编号或计划 slug）
4. 创建 worktree 和可选的 tmux 会话
5. 更新所有 CWD 相关状态
6. 清除缓存并重新捕获 hooks

#### 7. 后台任务初始化
```typescript
if (!isBareMode()) {
  initSessionMemory()  // 同步初始化
  if (feature('CONTEXT_COLLAPSE')) {
    require('./services/contextCollapse/index.js').initContextCollapse()
  }
}
void lockCurrentVersion()  // 非阻塞
```
- 会话内存：同步注册 hook
- 上下文折叠：特性开关控制
- 版本锁定：防止其他进程删除当前版本

#### 8. 预加载优化
```typescript
const skipPluginPrefetch = (
  (getIsNonInteractiveSession() && isEnvTruthy(process.env.CLAUDE_CODE_SYNC_PLUGIN_INSTALL))
  || isBareMode()
)

if (!skipPluginPrefetch) {
  void getCommands(getProjectRoot())
}

void import('./utils/plugins/loadPluginHooks.js').then(m => {
  if (!skipPluginPrefetch) {
    void m.loadPluginHooks()
    m.setupPluginHookHotReload()
  }
})
```

跳过条件：
- 同步插件安装模式（避免竞争）
- Bare 模式（不需要插件）

其他预加载（非 bare 模式）：
- 仓库分类（内部/外部检测）
- 归属 hooks 注册
- 会话文件访问分析
- 团队内存同步监视器

#### 9. 分析系统初始化
```typescript
initSinks()  // 附加错误日志和分析接收器
logEvent('tengu_started', {})  // 发射启动事件
```
- `tengu_started` 是最早的可靠启动信号
- 用于发布健康监控

#### 10. 权限安全验证
```typescript
if (permissionMode === 'bypassPermissions' || allowDangerouslySkipPermissions) {
  // 检查 root/sudo
  if (process.platform !== 'win32' && process.getuid() === 0 && 
      process.env.IS_SANDBOX !== '1' && !isEnvTruthy(process.env.CLAUDE_CODE_BUBBLEWRAP)) {
    console.error('--dangerously-skip-permissions cannot be used with root/sudo')
    process.exit(1)
  }
  
  // 内部用户沙箱检查
  if (process.env.USER_TYPE === 'ant' && 
      process.env.CLAUDE_CODE_ENTRYPOINT !== 'local-agent' &&
      process.env.CLAUDE_CODE_ENTRYPOINT !== 'claude-desktop') {
    const [isDocker, hasInternet] = await Promise.all([
      envDynamic.getIsDocker(),
      env.hasInternetAccess(),
    ])
    // 必须位于无网络访问的沙箱中
    if (!isSandboxed || hasInternet) {
      console.error('--dangerously-skip-permissions can only be used in Docker/sandbox...')
      process.exit(1)
    }
  }
}
```

安全检查：
1. Root/sudo 检查（允许沙箱环境）
2. 内部用户额外限制：必须无网络访问的沙箱

#### 11. 上次会话退出事件
```typescript
const projectConfig = getCurrentProjectConfig()
if (projectConfig.lastCost !== undefined && projectConfig.lastDuration !== undefined) {
  logEvent('tengu_exit', {
    last_session_cost: projectConfig.lastCost,
    last_session_duration: projectConfig.lastDuration,
    // ... 其他指标
  })
}
```
- 记录上次会话的统计信息
- 用于成本恢复和会话恢复

## 关键代码路径与文件引用

### 导出内容
| 名称 | 类型 | 用途 |
|-----|------|------|
| `setup` | 函数 | 主设置入口 |

### 核心依赖

**状态管理：**
- `src/bootstrap/state.ts`: `getSessionId`, `setCwd`, `setOriginalCwd`, `setProjectRoot`, `switchSession`
- `src/types/ids.ts`: `asSessionId`

**配置：**
- `src/utils/config.ts`: `getCurrentProjectConfig`, `getGlobalConfig`
- `src/utils/envUtils.ts`: `isEnvTruthy`, `isBareMode`

**Git 和 Worktree：**
- `src/utils/git.ts`: `getIsGit`, `findCanonicalGitRoot`, `findGitRoot`
- `src/utils/worktree.ts`: `createWorktreeForSession`, `createTmuxSessionForWorktree`, `generateTmuxSessionName`, `worktreeBranchName`
- `src/utils/sessionStorage.ts`: `saveWorktreeState`

**终端和备份：**
- `src/utils/iTermBackup.ts`: `checkAndRestoreITerm2Backup`
- `src/utils/appleTerminalBackup.ts`: `checkAndRestoreTerminalBackup`

**Hooks：**
- `src/utils/hooks/hooksConfigSnapshot.ts`: `captureHooksConfigSnapshot`, `updateHooksConfigSnapshot`
- `src/utils/hooks/fileChangedWatcher.ts`: `initializeFileChangedWatcher`
- `src/utils/hooks.ts`: `hasWorktreeCreateHook`

**会话内存：**
- `src/services/SessionMemory/sessionMemory.ts`: `initSessionMemory`

**分析：**
- `src/services/analytics/index.ts`: `logEvent`
- `src/utils/sinks.ts`: `initSinks`

**权限：**
- `src/utils/permissions/PermissionMode.ts`: `PermissionMode`
- `src/utils/envDynamic.ts`: `envDynamic`
- `src/utils/env.ts`: `env`

### 调用方
- `src/main.tsx`: 主 CLI 入口
- `src/cli/print.ts`: 打印模式入口

## 依赖与外部交互

### 特性开关
- `UDS_INBOX`: UDS 消息服务器
- `CONTEXT_COLLAPSE`: 上下文折叠初始化
- `COMMIT_ATTRIBUTION`: 归属 hooks
- `TEAMMEM`: 团队内存同步

### 环境变量使用
| 变量 | 用途 |
|-----|------|
| `IS_DEMO` | Demo 模式检测 |
| `USER_TYPE` | 用户类型（ant/external） |
| `CLAUDE_CODE_ENTRYPOINT` | 入口点识别 |
| `IS_SANDBOX` | 沙箱环境标记 |
| `CLAUDE_CODE_BUBBLEWRAP` | Bubblewrap 沙箱 |
| `CLAUDE_CODE_SYNC_PLUGIN_INSTALL` | 同步插件安装模式 |
| `NODE_ENV` | 测试模式检测 |

### 外部系统交互
- **文件系统**：CWD 切换、worktree 创建
- **Git**：仓库检测、worktree 操作
- **tmux**：会话创建
- **终端**：iTerm2/Terminal.app 设置
- **网络**：沙箱检测、互联网访问检查

## 风险、边界与改进建议

### 潜在风险

1. **进程退出风险**
   - 多处使用 `process.exit(1)` 直接退出
   - 可能导致资源泄漏（未关闭的文件句柄等）
   - **建议**：使用异常抛出，让上层统一处理

2. **顺序依赖风险**
   - `setCwd` 必须在 `captureHooksConfigSnapshot` 之前
   - 注释说明但无运行时检查
   - **建议**：添加断言或合并为原子操作

3. **异步错误处理**
   - 多个 `void` 调用的 Promise 未处理错误
   - 如 `lockCurrentVersion()`, `getCommands()`
   - **建议**：添加 `.catch(logError)`

4. **竞态条件**
   - 插件预加载与同步安装模式的竞争
   - 通过 `CLAUDE_CODE_SYNC_PLUGIN_INSTALL` 规避但不完全

### 边界情况

1. **非 Git 目录 + 无 Hook**
   - Worktree 模式会报错退出
   - 错误信息指导用户配置 Hook

2. **从 worktree 内部调用**
   - 自动解析到主仓库根目录
   - 切换进程 CWD

3. **权限验证失败**
   - Root 用户非沙箱环境
   - 内部用户有网络访问
   - 直接退出，无恢复选项

4. **终端备份恢复失败**
   - 输出手动恢复指令
   - 不阻止启动继续

### 改进建议

1. **结构化错误处理**
   ```typescript
   class SetupError extends Error {
     constructor(message: string, public code: string) {
       super(message)
     }
   }
   
   // 替代 process.exit
   throw new SetupError('Node version too old', 'E_NODE_VERSION')
   ```

2. **初始化阶段追踪**
   ```typescript
   const phases = [
     'version_check',
     'session_setup',
     'uds_server',
     // ...
   ] as const
   
   for (const phase of phases) {
     logForDiagnosticsNoPII('info', `setup_phase_${phase}`)
     await runPhase(phase)
   }
   ```

3. **资源清理**
   ```typescript
   // 使用 AbortController 统一取消
   const abortController = new AbortController()
   registerCleanup(() => abortController.abort())
   ```

4. **配置验证**
   ```typescript
   // 验证参数组合有效性
   if (worktreeEnabled && customSessionId) {
     throw new SetupError('Worktree and custom session ID are incompatible')
   }
   ```

5. **性能优化**
   - 并行化独立初始化任务
   - 添加初始化时间指标
   - 识别和优化慢路径

### 测试建议

1. **单元测试难点**
   - 大量全局状态修改
   - 进程退出调用
   - 文件系统副作用

2. **测试策略**
   - 提取纯逻辑函数
   - 使用依赖注入替代全局状态
   - 集成测试覆盖完整流程
