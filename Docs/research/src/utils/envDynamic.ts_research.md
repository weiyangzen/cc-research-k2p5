# Research: src/utils/envDynamic.ts

## 场景与职责

`envDynamic.ts` 是 `env.ts` 的动态扩展层，专门封装那些需要异步执行子进程或文件系统操作才能完成的环境探测。由于这些检测无法像 `env.ts` 中的大多数函数那样同步完成，因此单独抽离出来，避免在 `env.ts` 中引入异步依赖（尤其是 `execFileNoThrow`）。模块最终通过 `envDynamic` 对象导出，包含 `env.ts` 的所有属性 plus 动态扩展。

## 功能点目的

1. **Docker 环境检测 (`getIsDocker`)**
   - 仅在 Linux 平台有效。
   - 通过 `execFileNoThrow('test', ['-f', '/.dockerenv'])` 判断是否存在 Docker 标记文件。
   - memoize 缓存结果。

2. **Bubblewrap Sandbox 检测 (`getIsBubblewrapSandbox`)**
   - 检查 `process.platform === 'linux'` 且 `CLAUDE_CODE_BUBBLEWRAP` 环境变量为 truthy。
   - 同步返回，无需子进程。

3. **MUSL libc 环境检测 (`isMuslEnvironment`)**
   - **原生 Linux 构建**：通过 Bun 的 `feature('IS_LIBC_MUSL')` / `feature('IS_LIBC_GLIBC')` 在编译期确定，零运行时开销。
   - **Node 未打包运行**：两个 feature flag 均为 false，回退到运行时异步检测。模块加载时即触发 `stat('/lib/libc.musl-{arch}.so.1')`，结果存入 `muslRuntimeCache`；若缓存尚未就绪，返回 `false`。

4. **JetBrains IDE 异步检测 (`detectJetBrainsIDEFromParentProcessAsync`)**
   - 在 Linux/Windows 上，当 `TERMINAL_EMULATOR === 'JetBrains-JediTerm'` 时，通过遍历父进程命令行来识别具体是哪一款 JetBrains IDE。
   - 使用 `getAncestorCommandsAsync(process.pid, 10)` 获取最多 10 层祖先进程命令。
   - 与 `env.ts` 中的 `JETBRAINS_IDES` 列表匹配，命中后缓存结果。
   - macOS 直接返回 `null`（macOS 通过 bundle ID 已在 `env.ts` 中处理）。

5. **带 JetBrains 检测的终端获取 (`getTerminalWithJetBrainsDetectionAsync` / `getTerminalWithJetBrainsDetection`)**
   - 异步版等待检测完成；同步版在缓存未就绪时回退到 `env.terminal` 或通用 `'pycharm'`。
   - 供需要精确终端信息的调用方使用。

6. **JetBrains 检测初始化 (`initJetBrainsDetection`)**
   - 在应用启动早期调用，预热缓存，使后续同步调用能返回准确结果。

7. **`envDynamic` 导出对象**
   - 展开 `env` 的所有属性。
   - 覆盖 `terminal` 为 `getTerminalWithJetBrainsDetection()` 的同步结果。
   - 额外暴露 `getIsDocker`、`getIsBubblewrapSandbox`、`isMuslEnvironment`、`getTerminalWithJetBrainsDetectionAsync`、`initJetBrainsDetection`。

## 具体技术实现

- **Bun feature flag**：`feature('IS_LIBC_MUSL')` 和 `feature('IS_LIBC_GLIBC')` 是 Bun 构建时定义，用于原生构建的静态分发。
- **musl 运行时缓存**：模块顶层即发起 `stat` Promise，采用 fire-and-forget 模式填充缓存；调用 `isMuslEnvironment()` 时若缓存未填充则保守返回 `false`。
- **进程祖先遍历**：`getAncestorCommandsAsync` 封装了跨平台的进程树读取逻辑（内部可能使用 `ps` 或 `/proc`），避免在循环中同步执行 bash。
- **缓存策略**：`jetBrainsIDECache` 使用模块级变量，`undefined` 表示未初始化，`null` 表示检测无结果，字符串表示检测到的 IDE。

## 关键代码路径与文件引用

- 当前文件：`src/utils/envDynamic.ts`
- 被调用方：
  - `src/setup.ts`
  - `src/services/analytics/metadata.ts`
  - `src/entrypoints/init.ts`
  - `src/utils/ide.ts`
  - `src/utils/nativeInstaller/installer.ts`
  - `src/components/IdeOnboardingDialog.tsx`
- 依赖：
  - `bun:bundle` → `feature`
  - `fs/promises` → `stat`
  - `lodash-es/memoize.js`
  - `src/utils/env.js` → `env`, `JETBRAINS_IDES`
  - `src/utils/envUtils.js` → `isEnvTruthy`
  - `src/utils/execFileNoThrow.js` → `execFileNoThrow`
  - `src/utils/genericProcessUtils.js` → `getAncestorCommandsAsync`

## 依赖与外部交互

| 依赖 | 说明 |
|------|------|
| `bun:bundle` | 编译期 libc 类型判断 |
| `fs/promises` | musl 运行时检测 |
| `execFileNoThrow` | Docker 检测 |
| `getAncestorCommandsAsync` | 进程树遍历 |

## 风险、边界与改进建议

- **风险**：`isMuslEnvironment` 的缓存是模块加载时异步填充的，在应用启动极早期调用可能得到 `false`（即使实际是 musl）。当前设计是保守降级，但可能导致原生安装器选择错误的二进制包。
- **边界**：`getIsDocker` 仅检测 `/.dockerenv`，某些现代 Docker 运行时已不创建此文件（如 rootless Docker 或某些 Kubernetes 环境），会导致漏检。
- **边界**：`detectJetBrainsIDEFromParentProcessAsync` 依赖进程名包含 IDE 名称，若 JetBrains 更改进程命名策略或用户通过 wrapper 脚本启动，检测会失效。
- **改进建议**：
  1. 为 Docker 检测增加 `cgroup` 检查（如 `/proc/self/cgroup` 中包含 `docker`）作为 `/.dockerenv` 的备用路径。
  2. 将 `muslRuntimeCache` 的填充过程暴露为显式 `await initMuslDetection()`，让安装器等关键路径能确保拿到准确结果。
  3. 为 JetBrains 检测增加对 `JETBRAINS_PRODUCT_INFO` 等环境变量的检查，减少对进程树遍历的依赖。
