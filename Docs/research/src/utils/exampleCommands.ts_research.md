# exampleCommands.ts 研究文档

## 场景与职责

`exampleCommands.ts` 负责为 Claude Code 的启动界面/空状态生成示例命令提示（如 `"how does <file> work?"`、`"fix lint errors"` 等）。它通过分析当前 Git 仓库的提交历史，智能提取用户最近频繁修改的"核心文件"，从而生成与项目上下文高度相关的示例命令，提升用户首次交互的引导体验。

## 功能点目的

1. **核心文件过滤 (`isCoreFile` / `NON_CORE_PATTERNS`)**
   - 通过正则列表排除 lockfile、构建产物、配置文件、文档、数据文件等非核心文件。
   - 确保示例命令指向的是值得询问/编辑/测试的源代码文件。

2. **多样化核心文件挑选 (`pickDiverseCoreFiles`)**
   - 从按修改频率排序的路径中，贪婪地挑选最多 `want` 个文件。
   - 采用目录配额策略（`cap` 从 1 递增到 `want`），避免所有示例都来自同一个热点目录，保证跨目录多样性。
   - 去重 basename，防止同一文件的不同路径版本被重复推荐。

3. **频繁修改文件统计 (`getFrequentlyModifiedFiles`)**
   - 优先使用 `git log --author=<userEmail>` 获取用户自己的提交历史。
   - 若个人历史不足 10 条，回退到全作者历史。
   - 收集最近 1000 次 `--diff-filter=M` 的修改文件名，计数排序后交给 `pickDiverseCoreFiles`。
   - 在测试环境、Windows 或非 Git 仓库中直接返回空数组。

4. **示例命令缓存与刷新 (`getExampleCommandFromCache` / `refreshExampleCommands`)**
   - `getExampleCommandFromCache`: 使用 lodash `memoize` 缓存，从项目配置中读取 `exampleFiles`，随机采样生成一条示例命令。
   - `refreshExampleCommands`: 异步检查缓存是否超过 1 周（`ONE_WEEK_IN_MS`），若过期或为空则在后台触发 `getFrequentlyModifiedFiles`，并将结果写回项目配置（`saveCurrentProjectConfig`）。

## 具体技术实现

### 关键数据结构

```ts
const NON_CORE_PATTERNS: RegExp[] = [
  /(?:^|\/)(?:package-lock\.json|yarn\.lock|...)$/,
  /\.generated\./,
  /(?:^|\/)(?:dist|build|out|target|node_modules|\.next|__pycache__)\//,
  /\.(?:json|ya?ml|toml|xml|ini|cfg|conf|env|lock|txt|md|mdx|rst|csv|log|svg)$/i,
  // ... 更多模式
]
```

### `pickDiverseCoreFiles` 算法

```ts
for (let cap = 1; picked.length < want && cap <= want; cap++) {
  for (const p of sortedPaths) {
    if (picked.length >= want) break
    if (!isCoreFile(p)) continue
    const dir = lastSep >= 0 ? p.slice(0, lastSep) : '.'
    if ((dirTally.get(dir) ?? 0) >= cap) continue
    picked.push(base)
    seenBasenames.add(base)
    dirTally.set(dir, (dirTally.get(dir) ?? 0) + 1)
  }
}
```

- 外层 `cap` 递增控制每轮每个目录最多可取文件数，实现渐进放宽的目录配额。
- 若最终选出的文件数不足 `want`，返回空数组（调用方通常有兜底逻辑）。

### Git 命令执行

```ts
const logArgs = [
  'log', '-n', '1000', '--pretty=format:', '--name-only', '--diff-filter=M'
]
```

- 通过 `execFileNoThrowWithCwd` 执行，超时默认 10 分钟。
- `stdout` 按行拆分并 trim 后计数。

## 关键代码路径与文件引用

- **本文件**: `src/utils/exampleCommands.ts`
- **CWD 获取**: `src/utils/cwd.js` (`getCwd`)
- **项目配置读写**: `src/utils/config.js` (`getCurrentProjectConfig`, `saveCurrentProjectConfig`)
- **环境平台**: `src/utils/env.js` (`env.platform`)
- **子进程封装**: `src/utils/execFileNoThrow.js` (`execFileNoThrowWithCwd`)
- **Git 检测与路径**: `src/utils/git.js` (`getIsGit`, `gitExe`)
- **日志**: `src/utils/log.js` (`logError`)
- **用户邮箱**: `src/utils/user.js` (`getGitEmail`)
- **调用方**: 目前无其他模块直接导入 `exampleCommands.ts`（grep 未找到），推测由启动/渲染流程直接引用。

## 依赖与外部交互

- **第三方库**: `lodash-es/memoize.js`, `lodash-es/sample.js`
- **外部命令**: `git`（通过 `execFileNoThrowWithCwd` 调用）
- **内部模块**: 如上所列
- **环境变量**: `process.env.NODE_ENV`（测试环境跳过 Git 分析）

## 风险、边界与改进建议

1. **Windows 完全禁用**
   - `env.platform === 'win32'` 时直接返回 `[]`，Windows 用户无法获得基于提交历史的示例。建议：评估 `execFileNoThrow` 在 Windows 上的兼容性，若已支持则应移除该限制。

2. **Git 命令失败静默吞掉错误**
   - `getFrequentlyModifiedFiles` 的 catch 块仅 `logError(err)` 后返回 `[]`。若 Git 版本不支持某些参数或仓库异常，用户永远看不到示例，但错误信息仅进入 debug log。建议：在 ant 环境或 verbose 模式下向上游暴露失败原因。

3. **`pickDiverseCoreFiles` 的严格阈值**
   - 若核心文件总数不足 `want`（默认 5），直接返回空数组。这会导致频繁出现无项目特定示例的情况。建议：放宽为返回已选中的部分文件，而非全部丢弃。

4. **缓存刷新无取消/去重机制**
   - `refreshExampleCommands` 中 `void getFrequentlyModifiedFiles().then(...)` 在每次调用时都可能触发新的 Git 子进程。快速连续调用（如多次切换项目）可能导致并发 Git 查询。建议：增加简单的 in-flight promise 去重。

5. **`NON_CORE_PATTERNS` 维护成本**
   - 正则列表硬编码，新框架（如 `uv.lock`、`pnpm-workspace.yaml`）出现时需手动更新。建议：将模式抽取到配置文件或通过更通用的启发式（如检查文件是否在 `src/` 目录下、是否为二进制）辅助判断。

6. **隐私与性能**
   - `git log --author=<email>` 依赖 `git config user.email`，若用户未配置则退化为全作者历史，可能泄露协作者的工作重点。建议：增加隐私说明或允许用户关闭该功能。
