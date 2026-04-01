# init-verifiers.ts 研究文档

## 场景与职责

`/init-verifiers` 是 Claude Code 的 **验证器技能初始化命令**，用于帮助用户创建自动化的代码变更验证技能（verifier skills）。这些技能可以被 Verify agent 调用来自动验证代码变更。

该命令主要服务于：
- 需要自动化验证代码变更的项目
- 希望建立持续验证流程的团队
- 需要针对不同项目类型（Web UI、CLI、API）设置验证的场景

## 功能点目的

### 1. 项目类型自动检测
- 扫描顶层目录识别不同项目区域
- 检测项目类型和栈（语言、框架、包管理器）
- 识别应用类型（Web、CLI、API）
- 发现现有的验证工具（测试框架、E2E 工具）

### 2. 验证工具设置
- 根据检测到的项目类型推荐验证工具
- 支持 Playwright（Web）、Tmux（CLI）、HTTP 工具（API）
- 协助安装和配置验证工具
- 配置 MCP 服务器（如适用）

### 3. 交互式配置
- 通过 AskUserQuestion 收集项目信息
- 确认验证器名称和类型
- 收集项目特定的配置（dev server、认证等）

### 4. 验证器技能生成
- 在 `.claude/skills/` 目录生成 SKILL.md
- 根据项目类型生成对应的 allowed-tools
- 包含项目上下文、设置说明、认证信息、报告格式

## 具体技术实现

### 关键流程

```
用户输入 /init-verifiers
    ↓
返回详细的多阶段提示
    ↓
模型执行：
  Phase 1: 自动检测
    - 扫描目录结构
    - 识别项目类型和栈
    - 检测现有验证工具
    
  Phase 2: 验证工具设置
    - 检查浏览器自动化工具
    - 安装/配置 Playwright（如需要）
    - 配置 MCP 服务器
    
  Phase 3: 交互式问答
    - 确认验证器名称
    - 收集项目特定配置
    - 询问认证需求
    
  Phase 4: 生成验证器技能
    - 写入 .claude/skills/<verifier-name>/SKILL.md
    - 配置 allowed-tools
    
  Phase 5: 确认创建
    - 告知用户创建位置
    - 说明 Verify agent 如何发现
```

### 数据结构

**验证器类型模板**：

**verifier-playwright**:
```yaml
allowed-tools:
  - Bash(npm:*)
  - Bash(yarn:*)
  - Bash(pnpm:*)
  - Bash(bun:*)
  - mcp__playwright__*
  - Read
  - Glob
  - Grep
```

**verifier-cli**:
```yaml
allowed-tools:
  - Tmux
  - Bash(asciinema:*)
  - Read
  - Glob
  - Grep
```

**verifier-api**:
```yaml
allowed-tools:
  - Bash(curl:*)
  - Bash(http:*)
  - Bash(npm:*)
  - Bash(yarn:*)
  - Read
  - Glob
  - Grep
```

**技能模板结构**：
```markdown
---
name: <verifier-name>
description: <description based on type>
allowed-tools:
  # Tools appropriate for the verifier type
---

# <Verifier Title>

You are a verification executor...

## Project Context
<Project-specific details>

## Setup Instructions
<How to start any required services>

## Authentication
<If auth is required>

## Reporting
Report PASS or FAIL for each step...

## Cleanup
After verification:
1. Stop any dev servers started
2. Close any browser sessions
3. Report final summary

## Self-Update
If verification fails because this skill's instructions are outdated...
```

### 命名约定

- 单项目区域：`verifier-playwright`, `verifier-cli`, `verifier-api`
- 多项目区域：`verifier-<project>-<type>`
  - 例如：`verifier-frontend-playwright`, `verifier-backend-api`

### 关键依赖

| 依赖 | 来源 | 用途 |
|------|------|------|
| `TodoWrite` | 工具 | 跟踪多步骤任务进度 |
| `AskUserQuestion` | 工具 | 收集用户输入 |
| `Read` | 工具 | 读取项目文件 |
| `Glob` | 工具 | 查找项目文件 |
| `Grep` | 工具 | 搜索项目内容 |

## 关键代码路径与文件引用

### 核心文件
- `src/commands/init-verifiers.ts` - 命令实现

### 类型定义
- `src/types/command.ts` - `PromptCommand` 类型
- `src/Tool.ts` - `ToolUseContext` 类型

### 命令注册
在 `src/commands.ts` 中归类为 INTERNAL_ONLY_COMMANDS：
```typescript
import initVerifiers from './commands/init-verifiers.js'
// ...
export const INTERNAL_ONLY_COMMANDS = [
  // ...
  initVerifiers,
  // ...
]
```

### 技能目录结构
```
.claude/skills/
├── verifier-playwright/
│   └── SKILL.md
├── verifier-cli/
│   └── SKILL.md
└── verifier-api/
    └── SKILL.md
```

## 依赖与外部交互

### 外部依赖

1. **项目文件系统**
   - 读取 package.json、Cargo.toml、pyproject.toml 等
   - 扫描目录结构

2. **验证工具**
   - Playwright（Web 验证）
   - Tmux（CLI 验证）
   - curl/httpie（API 验证）
   - asciinema（可选，用于 CLI 录制）

3. **MCP 服务器**
   - Playwright MCP
   - Chrome DevTools MCP
   - Claude Chrome Extension MCP

4. **Verify Agent**
   - 通过技能名称中的 "verifier" 关键字自动发现
   - 调用技能执行验证计划

### 检测逻辑

**项目类型检测**：
- 查找 manifest 文件（package.json、Cargo.toml 等）
- 识别语言和框架
- 确定应用类型

**验证工具检测**：
- 检查 package.json 依赖
- 检查 .mcp.json 配置
- 检查系统工具可用性

### 认证处理

支持多种认证方式：
- 表单登录（用户名/密码）
- API Token/Key
- OAuth/SSO

收集信息：
- 登录方法
- 测试凭证（建议使用环境变量）
- 登录后验证指标

## 风险、边界与改进建议

### 已知风险

1. **项目检测准确性**
   - 自动检测可能不准确
   - 复杂项目结构可能难以正确识别

2. **工具版本兼容性**
   - 不同版本的验证工具可能有不同行为
   - 生成的技能可能需要定期更新

3. **认证信息安全**
   - 建议用户使用环境变量存储凭证
   - 但无法强制执行

4. **验证器维护**
   - 项目配置变化可能导致验证器失效
   - 依赖 Self-Update 机制

### 边界情况

| 场景 | 处理行为 |
|------|----------|
| 无明确项目类型 | 询问用户确认 |
| 已存在验证器 | 提示用户，避免覆盖 |
| 无验证工具 | 提供安装选项 |
| 多项目区域 | 建议命名格式 `verifier-<project>-<type>` |
| 认证复杂 | 提供详细配置指导 |

### 改进建议

1. **模板扩展**
   - 添加更多项目类型的模板
   - 支持自定义模板

2. **验证器测试**
   - 生成后提供测试运行选项
   - 验证配置是否正确

3. **CI/CD 集成**
   - 生成 GitHub Actions 工作流
   - 支持其他 CI 平台

4. **验证报告**
   - 标准化验证报告格式
   - 支持多种输出格式（JSON、HTML）

5. **验证器市场**
   - 提供常见项目的预构建验证器
   - 社区共享验证器模板

6. **增量更新**
   - 检测项目变化并建议更新验证器
   - 自动同步 dev server 配置变化

### 测试要点

- 各种项目类型的正确检测
- 验证器技能文件的正确生成
- 命名约定的遵循
- 认证配置的正确处理
- Self-Update 机制的有效性

### 相关功能

- **Verify Agent** - 执行验证器技能
- **Skills 系统** - 验证器技能的运行环境
- **MCP 系统** - 浏览器自动化工具集成
- **`/init`** - 项目初始化命令（类似模式）

### 代码特点

- **纯提示实现**：整个命令是一个大的提示字符串
- **多阶段流程**：清晰的 5 阶段执行计划
- **交互式设计**：大量使用 AskUserQuestion
- **自更新支持**：生成的技能包含 Self-Update 章节

### 文档价值

该命令的提示内容本身就是一份详细的验证器创建指南，包含：
- 项目分析最佳实践
- 验证工具选择指导
- 技能编写规范
- 认证处理建议
