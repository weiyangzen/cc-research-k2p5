# Research: src/utils/embeddedTools.ts

## 场景与职责

该模块控制 Claude Code 的“嵌入式搜索工具”功能开关。在特定的 ant-native 构建中，bun 二进制文件内部嵌入了 `bfs`（文件查找）和 `ugrep`（文本搜索）工具。当该功能开启时：
- Bash shell 中的 `find` 和 `grep` 会被 shell 函数 shadow，转而调用 bun 二进制本身（通过修改 `argv0` 实现）。
- 独立的 `GlobTool` 和 `GrepTool` 会从工具注册表中移除（因为 Bash 已覆盖）。
- 系统 prompt 中关于“避免使用 find/grep”的引导会被省略。

## 功能点目的

1. **判断是否启用了嵌入式搜索工具 (`hasEmbeddedSearchTools`)**
   - 首先检查环境变量 `EMBEDDED_SEARCH_TOOLS` 是否为 truthy。
   - 然后排除特定 entrypoint：`sdk-ts`、`sdk-py`、`sdk-cli`、`local-agent`。这些场景不需要或不支持嵌入式工具。
   - 返回布尔值。

2. **获取嵌入式搜索工具二进制路径 (`embeddedSearchToolsBinaryPath`)**
   - 直接返回 `process.execPath`（即当前运行的 bun 二进制文件路径）。
   - 仅在 `hasEmbeddedSearchTools()` 为 true 时才有意义。

## 具体技术实现

- **构建时定义**：`EMBEDDED_SEARCH_TOOLS` 环境变量由 `scripts/build-with-plugins.ts` 在 ant-native 构建流程中注入。
- **Entrypoint 过滤**：通过 `process.env.CLAUDE_CODE_ENTRYPOINT` 判断当前运行模式，避免在 SDK 或 local-agent 模式下错误启用。
- **极简设计**：模块仅暴露两个纯函数，无状态、无副作用，便于在工具注册、prompt 生成、Bash 初始化等多处安全调用。

## 关键代码路径与文件引用

- 当前文件：`src/utils/embeddedTools.ts`
- 被调用方：
  - `src/tools.ts`（工具注册表：决定是否移除 GlobTool/GrepTool）
  - `src/constants/prompts.ts`（系统 prompt：决定是否省略 find/grep 引导）
  - `src/tools/BashTool/prompt.ts`（Bash 工具 prompt）
  - `src/utils/bash/ShellSnapshot.ts`（Bash 环境初始化）
  - `src/utils/messages.ts`
  - `src/memdir/memdir.ts`
  - `src/tools/AgentTool/built-in/claudeCodeGuideAgent.ts`
  - `src/tools/AgentTool/built-in/exploreAgent.ts`
  - `src/tools/AgentTool/built-in/planAgent.ts`
  - `src/tools/AgentTool/prompt.ts`
- 依赖：
  - `src/utils/envUtils.js` → `isEnvTruthy`

## 依赖与外部交互

| 依赖 | 说明 |
|------|------|
| `process.env.EMBEDDED_SEARCH_TOOLS` | 构建时注入的开关 |
| `process.env.CLAUDE_CODE_ENTRYPOINT` | 当前运行入口 |
| `process.execPath` | bun 二进制路径 |

## 风险、边界与改进建议

- **风险**：`hasEmbeddedSearchTools` 依赖构建脚本正确设置环境变量，若外部构建误设此变量，会导致工具注册表异常（缺少 Glob/Grep 工具）。
- **边界**：当前排除的 entrypoint 列表是硬编码的，若新增 SDK 模式或类似场景，需同步更新此文件。
- **边界**：`embeddedSearchToolsBinaryPath` 不做任何存在性校验，直接信任 `process.execPath`；在异常环境中可能指向非 bun 可执行文件。
- **改进建议**：
  1. 将 entrypoint 排除列表提取为常量数组，并增加运行时断言：若 `process.execPath` 不包含预期的 `bun` 字样则发出警告。
  2. 考虑将 `hasEmbeddedSearchTools` 的结果在应用启动时缓存到全局状态，减少高频调用（如 prompt 生成）时的重复计算。
  3. 补充文档说明嵌入式工具的工作原理（argv0 shadow 机制），便于新开发者理解 `process.execPath` 为何能同时充当搜索工具入口。
