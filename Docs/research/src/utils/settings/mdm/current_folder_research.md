# 研究文档：src/utils/settings/mdm

> 研究范围：代码、脚本、配置、测试及必要实现上下文  
> 目标对象：`src/utils/settings/mdm/` 目录下的 MDM（Mobile Device Management）设置读取与解析模块  
> 研究时间：2026-04-01

---

## 1. 场景与职责

`src/utils/settings/mdm/` 是 Claude Code 中负责**从操作系统级 MDM 配置读取企业托管策略**的模块。其核心职责包括：

- **跨平台读取管理员下发的策略配置**：支持 macOS（plist 偏好域）、Windows（注册表 HKLM/HKCU）以及 Linux（通过文件级托管设置间接参与）。
- **启动性能优化**：在 `main.tsx` 模块评估阶段即**异步触发子进程**（`plutil` / `reg query`），让 MDM 读取与后续约 135ms 的模块导入并行执行，避免阻塞首屏渲染。
- **策略优先级仲裁**：实现 "first source wins" 策略，在远程托管设置、HKLM/macOS plist、本地 `managed-settings.json` 和 HKCU 之间按优先级返回唯一生效的配置源。
- **运行时变更感知**：配合 `changeDetector.ts` 以 30 分钟为周期轮询 MDM 配置变化，支持企业 IT 动态调整策略后无需重启即可生效。
- **与设置管道集成**：将解析后的 `SettingsJson` 注入到 `policySettings` 源中，供权限规则、MCP 允许列表、沙箱配置等企业策略使用。

该模块被设计为**零重量级导入**（minimal imports），确保在 `main.tsx` 最早期即可安全导入并触发子进程，而不会因依赖链过长而抵消并行收益。

---

## 2. 功能点目的

| 功能点 | 目的 |
|--------|------|
| `constants.ts` | 集中管理跨平台路径、注册表键名、`plutil` 参数、子进程超时等常量；提供按优先级排序的 macOS plist 路径构建器。 |
| `rawRead.ts` | 仅负责**子进程 I/O**，在启动时或按需触发 `plutil` / `reg query`，返回原始 stdout；自身不解析 JSON，保持最小依赖。 |
| `settings.ts` | 负责**解析、验证、缓存和优先级裁决**。将 `rawRead.ts` 的原始输出转换为结构化的 `SettingsJson`，维护 `mdmCache` / `hkcuCache`，并提供刷新接口供轮询使用。 |
| `startMdmRawRead()` | 在 `main.tsx` 模块评估时立即启动子进程，利用事件循环并行化减少启动阻塞。 |
| `ensureMdmSettingsLoaded()` | 在 `preAction` hook 中等待异步加载完成，确保首次设置读取前缓存已就绪。 |
| `refreshMdmSettings()` | 供 `changeDetector.ts` 每 30 分钟调用，重新执行子进程读取并返回最新结果，但不自动写缓存（由调用方决定是否应用）。 |
| `parseRegQueryStdout()` | 从 Windows `reg query` 的文本输出中提取 JSON 字符串值，适配 `REG_SZ` / `REG_EXPAND_SZ`。 |
| `hasManagedSettingsFile()` | 同步检查文件级托管设置（`managed-settings.json` 或 `managed-settings.d/*.json`）是否存在且非空，用于在 HKCU 之前进行优先级拦截。 |

---

## 3. 具体技术实现

### 3.1 模块拆分与导入约束

该目录采用**三层拆分**以严格控制导入成本：

1. **`constants.ts`**：仅导入 `os` 和 `path`（零重量级）。
2. **`rawRead.ts`**：仅导入 `child_process`、`fs`（`existsSync`）和 `constants.ts`（零重量级）。
3. **`settings.ts`**：导入较重的设置管道依赖（`SettingsSchema`、`fileRead`、`fsOperations`、`validation` 等），但它在 `main.tsx` 中**不是**在顶层同步导入的阻塞路径上；其执行被推迟到 `ensureMdmSettingsLoaded()` 的 await 之后。

`main.tsx` 的注释明确说明了这一点：

```tsx
// 1. profileCheckpoint marks entry before heavy module evaluation begins
// 2. startMdmRawRead fires MDM subprocesses (plutil/reg query) so they run in
//    parallel with the remaining ~135ms of imports below
```

### 3.2 macOS 读取流程

**路径优先级**（`getMacOSPlistPaths()`，由高到低）：

1. `/Library/Managed Preferences/<username>/com.anthropic.claudecode.plist` — 每用户托管偏好设置
2. `/Library/Managed Preferences/com.anthropic.claudecode.plist` — 设备级托管偏好设置
3. `~/Library/Preferences/com.anthropic.claudecode.plist` — **仅当 `process.env.USER_TYPE === 'ant'` 时启用**，用于内部测试

**子进程命令**：

```bash
/usr/bin/plutil -convert json -o - -- <plist-path>
```

**快速跳过优化**：在 `fireRawRead()` 中，对每个 plist 路径先执行同步 `existsSync(path)`。若文件不存在，直接跳过子进程生成。注释指出："Spawning plutil takes ~5ms even for an immediate ENOENT, and non-MDM machines never have these files."

**并行与裁决**：使用 `Promise.all` 并行生成所有 plist 对应的 `plutil` 进程，然后按数组顺序 `find(r => r.ok)` 取**第一个成功**的输出。其余输出被丢弃，实现 "first source wins"。

### 3.3 Windows 读取流程

**注册表路径**：

- `HKLM\SOFTWARE\Policies\ClaudeCode` — 管理员级（需要管理员权限）
- `HKCU\SOFTWARE\Policies\ClaudeCode` — 用户可写（最低优先级）

**路径选择原因**：特意放在 `SOFTWARE\Policies` 下，因为该键位于 WOW64 **共享注册表键**列表中，32 位和 64 位进程读取的是同一位置，不会因重定向到 `WOW6432Node` 而读取到不同的值。

**子进程命令**：

```cmd
reg query HKLM\SOFTWARE\Policies\ClaudeCode /v Settings
reg query HKCU\SOFTWARE\Policies\ClaudeCode /v Settings
```

两个查询通过 `Promise.all` 并行执行，超时均为 5000ms。

### 3.4 Linux 行为

Linux 没有原生 MDM 等效机制，`fireRawRead()` 直接返回空结果：

```ts
return { plistStdouts: null, hklmStdout: null, hkcuStdout: null }
```

Linux 的托管策略完全由文件级机制（`managed-settings.json` / `managed-settings.d/`）覆盖，这部分逻辑在 `settings.ts` 的 `hasManagedSettingsFile()` 和 `loadManagedFileSettings()` 中处理，**不属于 `mdm/` 目录的直接职责**，但 `consumeRawReadResult()` 会在 MDM 无结果时检查文件级设置，从而将 HKCU 降级到文件之后。

### 3.5 解析与验证流程

`settings.ts` 中的 `consumeRawReadResult(raw)` 执行以下裁决：

```
if (raw.plistStdouts 有内容)      -> mdmCache = parsed, hkcuCache = empty
else if (raw.hklmStdout 有内容)   -> mdmCache = parsed, hkcuCache = empty
else if (hasManagedSettingsFile()) -> mdmCache = empty, hkcuCache = empty
else if (raw.hkcuStdout 有内容)   -> mdmCache = empty, hkcuCache = parsed
else                               -> 两者皆空
```

**解析函数**：

- `parseCommandOutputAsSettings(stdout, sourcePath)`：先 `safeParseJSON`，再 `filterInvalidPermissionRules`（防止一条坏规则导致整个文件被拒绝），最后用 `SettingsSchema().safeParse()` 验证。
- `parseRegQueryStdout(stdout)`：使用正则 `^\s+Settings\s+REG_(?:EXPAND_)?SZ\s+(.*)$` 逐行匹配，提取 JSON 字符串。

### 3.6 缓存与刷新机制

- **`mdmCache` / `hkcuCache`**：会话级缓存，存储 `MdmResult`（`{ settings, errors }`）。
- **`mdmLoadPromise`**：确保 `startMdmSettingsLoad()` 只执行一次。
- **`clearMdmSettingsCache()`**：用于测试或需要强制重载的场景。
- **`setMdmSettingsCache(mdm, hkcu)`**：供 `changeDetector.ts` 在轮询检测到变化后直接更新缓存。

### 3.7 轮询变更检测

`changeDetector.ts` 中：

- 初始化时记录当前 MDM + HKCU 设置的 JSON 序列化快照 `lastMdmSnapshot`
- 每 30 分钟（`MDM_POLL_INTERVAL_MS = 30 * 60 * 1000`）调用 `refreshMdmSettings()`
- 若快照变化，调用 `setMdmSettingsCache()` 更新缓存，然后通过 `fanOut('policySettings')` 通知所有订阅者重置设置缓存并重新读取

---

## 4. 关键代码路径与文件引用

### 4.1 目标目录文件

| 文件 | 行数 | 核心导出 |
|------|------|----------|
| `src/utils/settings/mdm/constants.ts` | ~81 | `MACOS_PREFERENCE_DOMAIN`, `WINDOWS_REGISTRY_KEY_PATH_HKLM/HKCU`, `PLUTIL_ARGS_PREFIX`, `getMacOSPlistPaths()` |
| `src/utils/settings/mdm/rawRead.ts` | ~130 | `fireRawRead()`, `startMdmRawRead()`, `getMdmRawReadPromise()`, `RawReadResult` |
| `src/utils/settings/mdm/settings.ts` | ~316 | `startMdmSettingsLoad()`, `ensureMdmSettingsLoaded()`, `getMdmSettings()`, `getHkcuSettings()`, `refreshMdmSettings()`, `parseCommandOutputAsSettings()`, `parseRegQueryStdout()` |

### 4.2 直接调用方

| 调用方文件 | 调用内容 | 作用 |
|------------|----------|------|
| `src/main.tsx:13-16` | `import { startMdmRawRead }` + `startMdmRawRead()` | 模块评估时触发子进程预读取 |
| `src/main.tsx:130` | `import { ensureMdmSettingsLoaded }` | 在 preAction 中等待加载完成 |
| `src/main.tsx:914` | `await Promise.all([ensureMdmSettingsLoaded(), ...])` | 确保 init() 前策略已加载 |
| `src/utils/settings/settings.ts:36` | `import { getHkcuSettings, getMdmSettings } from './mdm/settings.js'` | 在 `loadSettingsFromDisk()` 和 `getSettingsForSourceUncached()` 中读取缓存 |
| `src/utils/settings/changeDetector.ts:19-23` | `import { getMdmSettings, getHkcuSettings, refreshMdmSettings, setMdmSettingsCache }` | 轮询检测与缓存更新 |

### 4.3 关键依赖链

```
mdm/constants.ts  -> os, path
mdm/rawRead.ts    -> child_process, fs, mdm/constants.ts
mdm/settings.ts   -> path
                    -> ../../utils/debug.js
                    -> ../../utils/diagLogs.js
                    -> ../../utils/fileRead.js
                    -> ../../utils/fsOperations.js
                    -> ../../utils/json.js
                    -> ../../utils/startupProfiler.js
                    -> ../managedPath.js
                    -> ../types.js (SettingsJson, SettingsSchema)
                    -> ../validation.js
                    -> ./constants.js
                    -> ./rawRead.js
```

### 4.4 策略优先级在 `settings.ts` 中的完整体现

`src/utils/settings/settings.ts:319-344`（`getSettingsForSourceUncached`）和 `src/utils/settings/settings.ts:645-738`（`loadSettingsFromDisk`）均实现了相同的优先级：

1. `getRemoteManagedSettingsSyncFromCache()` — 远程 API 托管设置（最高）
2. `getMdmSettings()` — macOS plist / Windows HKLM
3. `loadManagedFileSettings()` — `managed-settings.json` + `managed-settings.d/`
4. `getHkcuSettings()` — Windows HKCU（最低）

`src/utils/settings/settings.ts:375-407` 的 `getPolicySettingsOrigin()` 也同步实现了该优先级，用于 `/status` 等场景展示当前生效的策略来源。

---

## 5. 依赖与外部交互

### 5.1 操作系统级外部命令

| 平台 | 命令 | 参数 | 超时 |
|------|------|------|------|
| macOS | `/usr/bin/plutil` | `-convert json -o - -- <plist-path>` | 5000ms |
| Windows | `reg` | `query <key> /v Settings` | 5000ms |
| Linux | 无 | — | — |

### 5.2 操作系统级配置位置

| 平台 | 配置位置 | 权限要求 |
|------|----------|----------|
| macOS | `/Library/Managed Preferences/.../com.anthropic.claudecode.plist` | 需要 root / MDM 下发 |
| macOS (ant-only) | `~/Library/Preferences/com.anthropic.claudecode.plist` | 用户可写（仅内部测试） |
| Windows | `HKLM\SOFTWARE\Policies\ClaudeCode` | 需要管理员权限 |
| Windows | `HKCU\SOFTWARE\Policies\ClaudeCode` | 用户可写 |
| Linux | `/etc/claude-code/managed-settings.json` | 管理员/IT 控制（文件级） |

### 5.3 内部模块依赖

- **`src/utils/settings/types.ts`**：提供 `SettingsJson` 类型和 `SettingsSchema()` Zod 验证模式。
- **`src/utils/settings/validation.ts`**：提供 `filterInvalidPermissionRules`（前置过滤）和 `formatZodError`（错误格式化）。
- **`src/utils/settings/managedPath.ts`**：提供 `getManagedFilePath()` 和 `getManagedSettingsDropInDir()`，用于 Linux/文件级托管设置路径解析。
- **`src/utils/settings/settingsCache.ts`**：提供设置管道的会话级缓存读写。
- **`src/utils/json.ts`**：`safeParseJSON` 用于解析子进程输出的 JSON 字符串。
- **`src/utils/fileRead.ts`**：`readFileSync` 用于读取 `managed-settings.json`。
- **`src/utils/fsOperations.ts`**：`getFsImplementation()` 提供文件系统抽象（默认 Node.js fs）。

### 5.4 远程托管设置交互

`mdm/settings.ts` 本身不直接调用远程 API，但通过 `settings.ts` 的 `getSettingsForSourceUncached()` 可以看到：

- 最高优先级是 `getRemoteManagedSettingsSyncFromCache()`（来自 `src/services/remoteManagedSettings/syncCacheState.ts`）
- 远程设置通过 `src/services/remoteManagedSettings/index.ts` 在 `main.tsx` 的 `preAction` hook 中异步加载（`loadRemoteManagedSettings()`）
- 当远程设置到达时，通过 `changeDetector.ts` 的 `notifyChange('policySettings')` 触发热重载

---

## 6. 风险、边界与改进建议

### 6.1 已识别的风险与边界

#### A. 子进程解析脆弱性
`parseRegQueryStdout()` 使用正则表达式解析 `reg query` 的文本输出：

```ts
const re = new RegExp(`^\s+${escaped}\s+REG_(?:EXPAND_)?SZ\s+(.*)$`, 'i')
```

**风险**：如果 Windows 区域设置或 `reg` 命令未来改变输出格式（如增加额外列、改变空格数量），解析可能失败，导致 HKLM/HKCU 策略静默丢失。当前实现没有针对 `reg` 输出格式变化的 fallback 或告警机制。

#### B. `existsSync` 同步调用在事件循环中的位置
`rawRead.ts:68` 在 `fireRawRead()` 的 async IIFE 中同步调用 `existsSync`。注释解释这是为了 "preserve the spawn-during-imports invariant: execFilePromise must be the first await so plutil spawns before the event loop polls"。

**边界**：虽然这是有意的设计，但在极端情况下（如 plist 目录挂载在慢速网络存储上），`existsSync` 仍可能阻塞事件循环数毫秒。

#### C. 无单元测试覆盖
在项目仓库中未找到任何直接测试 `mdm/` 目录的单元测试文件（搜索 `*.test.ts`、`*_test.ts`、`.spec.ts` 均无结果）。该模块的可靠性完全依赖集成测试和手动验证。

#### D. ant-only 测试路径可能泄漏到外部构建
`constants.ts:68` 中的 `process.env.USER_TYPE === 'ant'` 条件在构建时不会被消除（代码中未使用 dead-code elimination 宏包裹该检查），虽然外部用户不会设置 `USER_TYPE=ant`，但该路径逻辑仍存在于运行时中。

#### E. HKCU 与文件级设置的优先级竞争
`consumeRawReadResult()` 的逻辑是：若 HKLM/plist 无结果，先检查 `hasManagedSettingsFile()`；若文件存在，则**完全忽略 HKCU**，即使 HKCU 子进程已经并行读取完成。

**边界**：这在 Windows 上意味着，如果管理员同时部署了文件级 `managed-settings.json`（例如通过组策略文件同步）和 HKCU 注册表策略，HKCU 将永远被遮蔽。这是设计意图（文件优先级高于 HKCU），但可能在混合管理环境中造成困惑。

#### F. 30 分钟轮询的延迟
MDM 配置变更依赖 `changeDetector.ts` 的 30 分钟轮询。对于需要即时生效的安全策略（如紧急禁用某 MCP 服务器），30 分钟的窗口可能过长。远程托管设置通道（`loadRemoteManagedSettings`）可以更快推送，但本地 MDM 没有推送机制。

### 6.2 改进建议

#### 1. 增强 `parseRegQueryStdout` 的健壮性
- 增加对 `reg query` 输出多种格式的单元测试（包括 `REG_EXPAND_SZ`、多语言环境、长路径值）。
- 考虑使用 `reg query /f` 或 PowerShell `Get-ItemProperty` 作为 fallback，虽然会增加依赖，但可提高解析可靠性。
- 至少应在解析失败时输出 `logForDebugging` 级别的诊断信息，便于排查。

#### 2. 为 `mdm/` 引入隔离单元测试
- 使用 `mock-fs` 或自定义 `FsOperations` 注入，测试 `hasManagedSettingsFile()` 的各种边界（空文件、仅含 `{}` 的文件、损坏的 JSON、drop-in 目录不存在等）。
- 对 `parseRegQueryStdout()` 和 `parseCommandOutputAsSettings()` 进行纯函数单元测试，覆盖正常输出、格式异常、JSON 语法错误、Zod 验证失败等场景。
- 对 `consumeRawReadResult()` 的优先级矩阵进行表格化测试，确保所有 2^4 种输入组合（plist/hklm/file/hkcu 的有无）都产生正确的缓存分配。

#### 3. 考虑缩短 MDM 轮询间隔或增加事件驱动刷新
- 对于 Windows，理论上可以监听注册表变更事件（如 WMI `RegistryValueChangeEvent`），但实现复杂且权限要求高。
- 更实际的改进：将轮询间隔从 30 分钟缩短到 5-10 分钟，或暴露一个内部命令（如 `/reload-policy`）允许用户/脚本手动触发刷新。

#### 4. 明确记录 ant-only 路径的构建时消除
- 如果 `USER_TYPE === 'ant'` 的代码不应出现在外部构建中，应使用构建系统的 dead-code elimination 机制（如 `feature()` 宏或 `define` 替换）在发布构建中完全剔除，而非依赖运行时环境变量。

#### 5. 统一错误处理与遥测
- 当前 `rawRead.ts` 中子进程错误仅通过 `code: err ? 1 : 0` 简化处理，未区分超时（`err.killed`）、ENOENT（命令不存在）、权限拒绝等错误类型。
- 建议将错误分类后通过 `logForDiagnosticsNoPII` 上报（不含 PII），以便监控企业环境中 MDM 读取失败的比例和原因分布。

#### 6. 文档化企业部署指南
- 虽然研究范围不包含 README/docs，但从代码研究中可以发现：Windows 注册表路径选择（`SOFTWARE\Policies` vs `SOFTWARE\ClaudeCode`）、macOS plist 路径优先级、Linux 文件路径等细节对企业 IT 部署至关重要。
- 建议将这些技术细节同步到内部部署文档中，减少支持工单。

---

## 附录：代码引用速查

- **macOS plist 路径构建**：`src/utils/settings/mdm/constants.ts:45-81`
- **子进程启动与快速跳过**：`src/utils/settings/mdm/rawRead.ts:55-88`
- **Windows 注册表查询**：`src/utils/settings/mdm/rawRead.ts:90-109`
- **启动预读取触发**：`src/main.tsx:13-16`
- **等待加载完成**：`src/main.tsx:914`
- **解析与优先级裁决**：`src/utils/settings/mdm/settings.ts:228-273`
- **reg query 输出解析**：`src/utils/settings/mdm/settings.ts:208-222`
- **文件级托管设置检查**：`src/utils/settings/mdm/settings.ts:280-316`
- **策略源优先级（settings.ts）**：`src/utils/settings/settings.ts:319-344` 和 `src/utils/settings/settings.ts:645-738`
- **MDM 轮询检测**：`src/utils/settings/changeDetector.ts:381-418`
