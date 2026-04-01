# Research: src/utils/envUtils.ts

## 场景与职责

该模块提供一系列与环境变量、配置路径、运行模式、云平台区域相关的基础工具函数。它是整个 Claude Code 代码库中最常被引用的工具模块之一（150+ 调用方），几乎所有需要读取环境变量、判断运行模式、获取配置目录或解析 AWS/Vertex 区域的代码都依赖于此。

## 功能点目的

1. **Claude 配置主目录 (`getClaudeConfigHomeDir`)**
   - 默认返回 `~/.claude`；可通过 `CLAUDE_CONFIG_DIR` 覆盖。
   - 使用 `memoize` 缓存，缓存 key 为 `CLAUDE_CONFIG_DIR` 的值，方便测试在修改环境变量后自动获得新值。
   - 路径经过 `normalize('NFC')` 处理，避免 macOS 上的 Unicode 分解问题。

2. **Teams 目录 (`getTeamsDir`)**
   - 返回 `~/.claude/teams`。

3. **NODE_OPTIONS 检查 (`hasNodeOption`)**
   - 按空白字符分割 `NODE_OPTIONS`，检查是否包含指定 flag 的精确匹配，避免子串误匹配。

4. **环境变量真值判断 (`isEnvTruthy`)**
   - 将 `1`、`true`、`yes`、`on`（大小写不敏感）视为真。
   - 对布尔值直接透传。

5. **环境变量显式假值判断 (`isEnvDefinedFalsy`)**
   - 仅当变量已定义且值为 `0`、`false`、`no`、`off` 时返回 `true`。
   - 用于区分“未设置”和“显式关闭”。

6. **Bare/Simple 模式检测 (`isBareMode`)**
   - 检查 `CLAUDE_CODE_SIMPLE` 环境变量或命令行参数包含 `--bare`。
   - Bare 模式下会跳过 hooks、LSP、插件同步、skill 目录遍历、归因、后台预取、所有 keychain/凭证读取。
   - 注释说明约有 30 处 gate 散布在代码库中。
   - 直接检查 `process.argv` 是因为某些 gate 在 `main.tsx` 设置环境变量之前就会执行（如 `startKeychainPrefetch()`）。

7. **环境变量数组解析 (`parseEnvVars`)**
   - 将 `['KEY1=val1', 'KEY2=val2']` 格式的字符串数组解析为对象。
   - 支持 value 中包含 `=` 号（如 `KEY=a=b`）。
   - 格式错误时抛出带明确提示的 `Error`。

8. **AWS 区域获取 (`getAWSRegion`)**
   - 优先级：`AWS_REGION` → `AWS_DEFAULT_REGION` → `'us-east-1'`。
   - 与 Anthropic Bedrock SDK 的行为一致。

9. **默认 Vertex AI 区域 (`getDefaultVertexRegion`)**
   - 优先级：`CLOUD_ML_REGION` → `'us-east5'`。

10. **Bash 工作目录保持 (`shouldMaintainProjectWorkingDir`)**
    - 检查 `CLAUDE_BASH_MAINTAIN_PROJECT_WORKING_DIR` 是否为 truthy。
    - 为 true 时，每次 bash 命令执行后重置回原始工作目录。

11. **Homespace 检测 (`isRunningOnHomespace`)**
    - 仅对 `USER_TYPE === 'ant'` 且 `COO_RUNNING_ON_HOMESPACE` 为 truthy 时返回 true。

12. **受保护命名空间检测 (`isInProtectedNamespace`)**
    - 保守判断：在信号模糊时倾向于认为受保护（over-report）。
    - 仅对 `USER_TYPE === 'ant'` 有效；外部构建中该代码块会被 DCE（Dead Code Elimination）移除。
    - 通过动态 `require('./protectedNamespace.js')` 调用内部检查逻辑。

13. **模型级 Vertex 区域覆盖 (`getVertexRegionForModel`)**
    - 维护 `VERTEX_REGION_OVERRIDES` 前缀列表，按特异性排序（更具体的前缀在前）。
    - 覆盖模型包括：Haiku 4.5、3.5 Haiku、3.5 Sonnet、3.7 Sonnet、Opus 4.1、Opus 4、Sonnet 4.6、Sonnet 4.5、Sonnet 4。
    - 每个模型前缀对应一个环境变量（如 `VERTEX_REGION_CLAUDE_4_6_SONNET`）。
    - 未匹配时回退到 `getDefaultVertexRegion()`。

## 具体技术实现

- **memoize 策略**：`getClaudeConfigHomeDir` 的 resolver 使用 `process.env.CLAUDE_CONFIG_DIR`，确保测试修改环境变量后缓存失效。
- **动态 require**：`isInProtectedNamespace` 使用 `require()` 而非 `import`，以便外部构建时将该模块及其依赖完全 DCE。
- **模型前缀排序**：`VERTEX_REGION_OVERRIDES` 数组顺序至关重要，更具体的前缀必须排在前面（如 `claude-opus-4-1` 在 `claude-opus-4` 之前）。

## 关键代码路径与文件引用

- 当前文件：`src/utils/envUtils.ts`
- 被调用方（极广泛，仅列代表性）：
  - `src/utils/env.ts` / `src/utils/envDynamic.ts`
  - `src/utils/embeddedTools.ts`
  - `src/utils/doctorDiagnostic.ts`
  - `src/utils/config.ts`
  - `src/utils/effort.ts`
  - `src/utils/auth.ts`
  - `src/utils/betas.ts`
  - `src/utils/fastMode.ts`
  - `src/utils/model/bedrock.ts`
  - `src/utils/model/providers.ts`
  - 以及 100+ 其他模块
- 依赖：
  - `lodash-es/memoize.js`
  - `os.homedir`, `path.join`

## 依赖与外部交互

| 依赖 | 说明 |
|------|------|
| `process.env` | 大量环境变量读取 |
| `process.argv` | `--bare` 检测 |
| `require('./protectedNamespace.js')` | ant-only 受保护命名空间检查 |

## 风险、边界与改进建议

- **风险**：`getClaudeConfigHomeDir` 的 memoization 在进程生命周期内有效，若运行中修改 `CLAUDE_CONFIG_DIR`（极罕见），需手动清除缓存。
- **边界**：`parseEnvVars` 对格式错误直接抛异常，调用方需自行捕获；当前无统一的错误处理包装。
- **边界**：`VERTEX_REGION_OVERRIDES` 需要人工维护，模型发布时容易遗漏更新。
- **边界**：`isInProtectedNamespace` 的动态 `require` 在 TypeScript/Bun 的静态分析中可能产生警告，需配合 `eslint-disable` 使用。
- **改进建议**：
  1. 将 `VERTEX_REGION_OVERRIDES` 的维护与模型发布 checklist 绑定，并增加自动化测试验证顺序正确性。
  2. 为 `parseEnvVars` 增加一个返回 `{ success: boolean, result?: object, error?: string }` 的安全版本，供不希望抛异常的调用方使用。
  3. 考虑将 `isBareMode` 的 30 余处 gate 收敛到一个统一的 capability 对象中，减少散落式检查。
