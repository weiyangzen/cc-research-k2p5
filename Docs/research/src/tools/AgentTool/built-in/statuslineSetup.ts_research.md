# 研究报告：statuslineSetup.ts

## 1. 场景与职责

`statuslineSetup.ts` 定义了 **状态栏设置代理**（`statusline-setup`），是一个专门用于帮助用户配置 Claude Code 状态栏（status line）的内置子代理。它的核心职责是：

- 读取用户的 shell 配置文件（如 `~/.zshrc`、`~/.bashrc`）并提取 `PS1` 值
- 将 `PS1` 转义序列转换为等效的 shell 命令
- 创建或更新 `~/.claude/settings.json` 中的 `statusLine` 配置
- 支持将复杂命令保存为 `~/.claude/` 目录下的独立脚本文件

该代理是一个**配置型**代理，直接修改用户的本地设置文件，但只限于状态栏配置这一单一职责。

## 2. 功能点目的

### 2.1 PS1 导入与转换
代理能够自动从用户的 shell 配置中提取 `PS1` 提示符，并将其转换为 `statusLine` 命令可用的格式。支持的转换映射包括：

| PS1 转义 | 转换后的命令 |
|----------|-------------|
| `\u` | `$(whoami)` |
| `\h` | `$(hostname -s)` |
| `\H` | `$(hostname)` |
| `\w` | `$(pwd)` |
| `\W` | `$(basename "$(pwd)")` |
| `\$` | `$` |
| `\n` | `\n` |
| `\t` | `$(date +%H:%M:%S)` |
| `\d` | `$(date "+%a %b %d")` |
| `\@` | `$(date +%I:%M%p)` |
| `\#` | `#` |
| `\!` | `!` |

### 2.2 丰富的 JSON 输入上下文
Claude Code 在调用 `statusLine` 命令时会通过 stdin 注入一个 JSON 对象，包含会话信息、模型信息、工作区信息、token 使用情况、速率限制、vim 模式、代理信息、worktree 信息等。系统提示中详细说明了如何解析和使用这些字段。

### 2.3 设置文件更新
代理需要更新 `~/.claude/settings.json`，并遵循以下规则：
- 保留现有设置（不覆盖其他配置项）
- 如果 `settings.json` 是符号链接，则更新目标文件
- 支持将长命令保存为 `~/.claude/statusline-command.sh` 等脚本文件再引用

### 2.4 受限工具访问
与通用代理不同，statusline 代理只被赋予两个工具：
- `Read`：读取 shell 配置文件和现有设置
- `Edit`：修改 `settings.json` 或创建脚本文件

## 3. 具体技术实现

### 3.1 核心数据结构

```typescript
export const STATUSLINE_SETUP_AGENT: BuiltInAgentDefinition = {
  agentType: 'statusline-setup',
  whenToUse: "Use this agent to configure the user's Claude Code status line setting.",
  tools: ['Read', 'Edit'],
  source: 'built-in',
  baseDir: 'built-in',
  model: 'sonnet',
  color: 'orange',
  getSystemPrompt: () => STATUSLINE_SYSTEM_PROMPT,
}
```

- **`model: 'sonnet'`**：状态栏配置涉及正则提取、命令转换和 JSON 编辑，需要较强的理解和推理能力。
- **`color: 'orange'`**：为 UI 显示指定颜色，便于用户识别该代理的任务。
- **`tools: ['Read', 'Edit']`**：严格限制工具范围，防止代理执行超出职责的操作。

### 3.2 系统提示结构

`STATUSLINE_SYSTEM_PROMPT` 是一个大型静态字符串（约 7.4KB），包含以下章节：

1. **PS1 导入流程**：
   - 读取配置文件的优先级：`~/.zshrc` → `~/.bashrc` → `~/.bash_profile` → `~/.profile`
   - 提取正则：`/(?:^|\n)\s*(?:export\s+)?PS1\s*=\s*["']([^"']+)["']/m`
   - 转义序列转换表
   - ANSI 颜色处理要求（使用 `printf`，不删除颜色）
   - 去除尾部 `$` 或 `>` 字符的要求

2. **JSON 输入格式说明**：
   详细描述了 `statusLine` 命令通过 stdin 接收的 JSON 结构，包括：
   - `session_id`, `session_name`, `transcript_path`, `cwd`
   - `model`（`id`, `display_name`）
   - `workspace`（`current_dir`, `project_dir`, `added_dirs`）
   - `version`, `output_style`
   - `context_window`（token 使用统计）
   - `rate_limits`（5 小时和 7 天限制）
   - `vim` 模式
   - `agent` 信息
   - `worktree` 信息

3. **命令使用示例**：
   提供了多个 `jq` 解析示例，如：
   ```bash
   input=$(cat); remaining=$(echo "$input" | jq -r '.context_window.remaining_percentage // empty'); [ -n "$remaining" ] && echo "Context: $remaining% remaining"
   ```

4. **设置更新指南**：
   - 如何写入 `~/.claude/settings.json`
   - 如何处理符号链接
   - 如何保存独立脚本文件

5. **行为准则**：
   - 保留现有设置
   - 如果脚本包含 git 命令，应跳过可选锁
   - 在响应末尾告知用户：后续状态栏修改应继续使用 `statusline-setup` 代理

## 4. 关键代码路径与文件引用

| 路径 | 作用 |
|------|------|
| `src/tools/AgentTool/built-in/statuslineSetup.ts` | 本文件，定义状态栏设置代理 |
| `src/tools/AgentTool/builtInAgents.ts` | `getBuiltInAgents()` 始终注册该代理 |
| `src/tools/AgentTool/loadAgentsDir.ts` | `BuiltInAgentDefinition` 类型定义，`color` 字段支持 |
| `src/tools/AgentTool/AgentTool.tsx` | 主代理工具，根据 `subagent_type: 'statusline-setup'` 路由到本代理 |
| `src/tools/AgentTool/runAgent.ts` | 执行代理，使用 `sonnet` 模型，限制工具池为 `Read` 和 `Edit` |
| `src/tools/AgentTool/agentColorManager.ts` | `setAgentColor()` 在 UI 中使用代理的 `color` 字段 |
| `src/tools/AgentTool/agentToolUtils.ts` | `resolveAgentTools()` 解析 `tools: ['Read', 'Edit']` |

## 5. 依赖与外部交互

### 5.1 导入依赖

```typescript
import type { BuiltInAgentDefinition } from '../loadAgentsDir.js'
```

这是导入最简单的文件之一，仅依赖类型定义。

### 5.2 运行时交互

1. **用户请求** → 主代理判断需要配置状态栏 → 调用 `Agent({ subagent_type: 'statusline-setup', prompt: '...' })`。
2. **AgentTool.tsx** → 查找 `STATUSLINE_SETUP_AGENT` → 由于 `color: 'orange'`，调用 `setAgentColor('statusline-setup', 'orange')`。
3. **runAgent.ts** → 解析 `tools: ['Read', 'Edit']` → 工具池仅包含这两个工具 → 启动 `query()` 循环。
4. **子代理** → 读取 shell 配置 → 转换 PS1 → 编辑 `settings.json` → 返回配置摘要。
5. **finalizeAgentTool** → 返回结果给主代理。

### 5.3 配置与开关

- 该代理**不受** `areExplorePlanAgentsEnabled()` 等功能开关影响，始终可用（除非全局禁用内置代理）。
- 没有 feature flag 控制该代理的加载。

## 6. 风险、边界与改进建议

### 6.1 风险 1：PS1 正则的局限性
**问题**：用于提取 PS1 的正则是：
```typescript
/(?:^|\n)\s*(?:export\s+)?PS1\s*=\s*["']([^"']+)["']/m
```
**影响**：
- 无法匹配使用反引号 `` ` `` 包裹的 PS1 值。
- 无法匹配跨行定义的 PS1（如使用 `\` 换行）。
- 无法匹配通过变量拼接或命令替换动态构建的 PS1（如 `PS1="$(some_command)"` 可以匹配，但 `PS1=$PROMPT_VAR` 不能）。
- 如果配置文件中有多个 PS1 定义，只会匹配第一个。
**建议**：
- 扩展正则以支持反引号和多行定义。
- 在匹配后增加上下文分析，优先选择被条件分支（如 `if [ "$TERM" = "xterm" ]`）包裹的活跃定义。

### 6.2 风险 2：settings.json 损坏
**问题**：代理使用 `Edit` 工具修改 `~/.claude/settings.json`。如果代理操作不当或 JSON 结构复杂，可能导致文件损坏。
**影响**：用户的 Claude Code 配置可能丢失或无法解析。
**建议**：
- 在 `Edit` 工具之上增加 JSON 验证层，要求编辑后的内容必须是合法 JSON。
- 或要求代理先 `Read` 现有内容，再使用 `FileWrite` 写入完整更新后的 JSON（当前工具列表只有 `Edit`，没有 `Write`）。

### 6.3 风险 3：工具限制过严导致无法创建脚本
**问题**：`tools: ['Read', 'Edit']` 中不包含 `Write`。
**影响**：虽然 `Edit` 工具通常可以创建新文件（如果文件不存在），但某些实现可能要求 `Write` 才能创建文件。如果 `Edit` 不支持创建不存在的文件，代理将无法保存 `~/.claude/statusline-command.sh`。
**建议**：验证 `Edit` 工具是否支持创建新文件。如果不支持，应将 `Write` 加入允许的工具列表。

### 6.4 边界：仅支持 POSIX shell 配置
系统提示中列出的配置文件顺序（`.zshrc`、`.bashrc`、`.bash_profile`、`.profile`）主要面向 POSIX shell 用户。对于使用 fish、PowerShell 或其他非 POSIX shell 的用户，该代理可能无法正确提取提示符。

### 6.5 改进建议
1. **支持更多 shell**：增加对 fish (`~/.config/fish/config.fish`)、PowerShell (`$PROFILE`) 等的支持。
2. **PS1 提取增强**：使用更 robust 的解析策略，如要求代理运行一个专门的 shell 命令来输出当前 PS1 值（`echo "$PS1"`），而不是仅依赖配置文件静态提取。
3. **增加 Write 工具**：明确允许 `Write` 工具，确保代理可以创建新的脚本文件。
4. **配置备份**：在修改 `settings.json` 前自动创建备份（如 `settings.json.bak`），以便在损坏时恢复。
5. **预览模式**：要求代理在最终应用前展示将要写入的 `statusLine` 命令，让用户确认。
