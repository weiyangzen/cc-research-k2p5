# security-review.ts 深度研究文档

## 1. 场景与职责

### 1.1 定位
`security-review.ts` 是 Claude Code 的**安全审查命令实现**，专注于对当前分支的待提交变更进行安全漏洞检测。该命令通过 `createMovedToPluginCommand` 工厂函数创建，支持在 Marketplace 私有期间提供本地回退实现。

### 1.2 核心职责
1. **安全漏洞扫描**：识别 PR/分支中的高置信度安全漏洞
2. **多阶段分析**：通过子任务并行执行漏洞识别和误报过滤
3. **Git 集成**：自动获取分支状态、文件变更和 diff 内容
4. **插件迁移**：为内部用户提供插件安装指引
5. **权限控制**：通过 frontmatter 限制可用工具集

### 1.3 使用场景
- 开发者在提交前运行 `/security-review` 检查潜在安全问题
- 安全工程师审查 PR 时快速识别漏洞
- CI/CD 流程中自动执行安全扫描
- 内部用户（ant）获得插件迁移提示

---

## 2. 功能点目的

### 2.1 安全审查流程

```
用户执行 /security-review
  │
  ▼
解析 frontmatter 获取允许的工具
  │
  ▼
执行 prompt 中的 shell 命令
  │
  ├──► git status              # 获取当前分支状态
  ├──► git diff --name-only    # 获取变更文件列表
  ├──► git log                 # 获取提交历史
  └──► git diff                # 获取完整 diff
  │
  ▼
LLM 分析 diff 内容
  │
  ├──► Phase 1: 仓库上下文研究
  ├──► Phase 2: 对比分析
  └──► Phase 3: 漏洞评估
  │
  ▼
子任务并行过滤误报
  │
  ▼
输出 Markdown 格式的安全报告
```

### 2.2 安全审查维度

#### 输入验证漏洞
- SQL 注入
- 命令注入
- XXE 注入
- 模板注入
- NoSQL 注入
- 路径遍历

#### 认证与授权
- 认证绕过
- 权限提升
- 会话管理缺陷
- JWT 令牌漏洞
- 授权逻辑绕过

#### 加密与密钥管理
- 硬编码密钥/密码/令牌
- 弱加密算法
- 不当密钥存储
- 加密随机性问题
- 证书验证绕过

#### 注入与代码执行
- 反序列化导致的 RCE
- Python pickle 注入
- YAML 反序列化漏洞
- Eval 注入
- XSS（反射型、存储型、DOM-based）

#### 数据暴露
- 敏感数据日志/存储
- PII 处理违规
- API 端点数据泄露
- 调试信息暴露

### 2.3 误报过滤规则

**硬性排除（自动过滤）**：
1. DoS 漏洞或资源耗尽攻击
2. 已安全存储的磁盘密钥
3. 速率限制问题
4. 内存/CPU 耗尽问题
5. 非安全关键字段的输入验证缺失
6. GitHub Actions 工作流的输入清理问题
7. 缺乏加固措施（非具体漏洞）
8. 理论性竞态条件
9. 过时的第三方库漏洞
10. Rust 等内存安全语言的内存安全问题
11. 仅用于测试的文件
12. 日志伪造问题
13. 仅控制路径的 SSRF
14. AI 系统提示中的用户控制内容
15. 正则表达式注入
16. ReDoS 问题
17. 文档文件中的漏洞
18. 缺少审计日志

**信号质量评估标准**：
1. 是否有具体的可利用漏洞和清晰的攻击路径？
2. 是否代表真实的安全风险而非理论最佳实践？
3. 是否有具体的代码位置和复现步骤？
4. 对安全团队是否可操作？

---

## 3. 具体技术实现

### 3.1 Frontmatter 配置

```yaml
---
allowed-tools: Bash(git diff:*), Bash(git status:*), Bash(git log:*), 
               Bash(git show:*), Bash(git remote show:*), Read, Glob, 
               Grep, LS, Task
description: Complete a security review of the pending changes on the current branch
---
```

**工具权限设计**：
- Git 命令：限制为只读操作（diff, status, log, show, remote show）
- 文件工具：Read, Glob, Grep, LS 用于代码分析
- Task：用于子任务并行执行

### 3.2 Shell 命令执行

```typescript
const SECURITY_REVIEW_MARKDOWN = `
GIT STATUS:
\`\`\`
!\`git status\`
\`\`\`

FILES MODIFIED:
\`\`\`
!\`git diff --name-only origin/HEAD...\`
\`\`\`

COMMITS:
\`\`\`
!\`git log --no-decorate origin/HEAD...\`
\`\`\`

DIFF CONTENT:
\`\`\`
!\`git diff origin/HEAD...\`
\`\`\`
`;
```

**语法说明**：
- `` !`command` `` - 内联 shell 命令执行
- 命令输出会被替换到提示词中
- 通过 `executeShellCommandsInPrompt` 处理

### 3.3 命令创建工厂

```typescript
export default createMovedToPluginCommand({
  name: 'security-review',
  description: 'Complete a security review of the pending changes on the current branch',
  progressMessage: 'analyzing code changes for security risks',
  pluginName: 'security-review',
  pluginCommand: 'security-review',
  
  // Marketplace 私有期间的回退实现
  async getPromptWhileMarketplaceIsPrivate(_args, context) {
    // 1. 解析 frontmatter
    const parsed = parseFrontmatter(SECURITY_REVIEW_MARKDOWN);
    
    // 2. 解析允许的工具
    const allowedTools = parseSlashCommandToolsFromFrontmatter(
      parsed.frontmatter['allowed-tools'],
    );
    
    // 3. 执行 prompt 中的 shell 命令
    const processedContent = await executeShellCommandsInPrompt(
      parsed.content,
      {
        ...context,
        getAppState() {
          const appState = context.getAppState();
          return {
            ...appState,
            toolPermissionContext: {
              ...appState.toolPermissionContext,
              alwaysAllowRules: {
                ...appState.toolPermissionContext.alwaysAllowRules,
                command: allowedTools,  // 注入允许的工具规则
              },
            },
          };
        },
      },
      'security-review',
    );
    
    return [{ type: 'text', text: processedContent }];
  },
});
```

### 3.4 输出格式规范

```markdown
# Vuln 1: XSS: `foo.py:42`

* Severity: High
* Description: User input from `username` parameter is directly interpolated 
  into HTML without escaping, allowing reflected XSS attacks
* Exploit Scenario: Attacker crafts URL like /bar?q=<script>alert(document.cookie)</script> 
  to execute JavaScript in victim's browser, enabling session hijacking or data theft
* Recommendation: Use Flask's escape() function or Jinja2 templates with 
  auto-escaping enabled for all user inputs rendered in HTML
```

**严重级别定义**：
- **HIGH**：可直接利用，导致 RCE、数据泄露或认证绕过
- **MEDIUM**：需要特定条件但有显著影响
- **LOW**：纵深防御问题或低影响漏洞

**置信度评分**：
- 0.9-1.0：已识别确定的利用路径，尽可能已测试
- 0.8-0.9：清晰的漏洞模式，已知利用方法
- 0.7-0.8：需要特定条件才能利用的可疑模式
- < 0.7：不报告（过于推测性）

---

## 4. 关键代码路径与文件引用

### 4.1 依赖模块详解

```
security-review.ts
  ├── parseFrontmatter                    # src/utils/frontmatterParser.ts
  │     ├── FRONTMATTER_REGEX             # 匹配 ---\n...\n---
  │     ├── parseYaml                     # 解析 YAML frontmatter
  │     └── quoteProblematicValues        # 处理特殊字符引用
  │
  ├── parseSlashCommandToolsFromFrontmatter  # src/utils/markdownConfigLoader.ts
  │     └── parseToolListString           # 解析工具列表字符串
  │
  ├── executeShellCommandsInPrompt        # src/utils/promptShellExecution.ts
  │     ├── BLOCK_PATTERN                 # ```! command ```
  │     ├── INLINE_PATTERN                # !`command`
  │     ├── hasPermissionsToUseTool       # 权限检查
  │     └── BashTool.call / PowerShellTool.call  # 实际执行
  │
  └── createMovedToPluginCommand          # src/commands/createMovedToPluginCommand.ts
        ├── 内部用户检测 (USER_TYPE === 'ant')
        └── 插件安装指引
```

### 4.2 权限上下文修改

```typescript
// 在 getPromptWhileMarketplaceIsPrivate 中修改 toolPermissionContext
toolPermissionContext: {
  ...appState.toolPermissionContext,
  alwaysAllowRules: {
    ...appState.toolPermissionContext.alwaysAllowRules,
    command: allowedTools,  // 注入解析后的允许工具
  },
}
```

这允许安全审查命令在执行期间自动获得特定工具的权限，无需用户逐次确认。

### 4.3 文件引用索引

| 文件路径 | 用途 |
|---------|------|
| `src/utils/frontmatterParser.ts` | Frontmatter 解析 |
| `src/utils/markdownConfigLoader.ts` | Markdown 配置加载 |
| `src/utils/promptShellExecution.ts` | Prompt 中的 shell 命令执行 |
| `src/commands/createMovedToPluginCommand.ts` | 插件迁移命令工厂 |
| `src/tools/BashTool/BashTool.ts` | Bash 工具实现 |
| `src/tools/PowerShellTool/PowerShellTool.ts` | PowerShell 工具实现 |

---

## 5. 依赖与外部交互

### 5.1 外部系统交互

| 外部系统 | 交互方式 | 目的 |
|---------|---------|------|
| Git | `git status/diff/log/show/remote` | 获取分支变更信息 |
| 文件系统 | Read/Glob/Grep/LS | 代码分析和仓库探索 |
| 子任务系统 | Task 工具 | 并行漏洞分析和误报过滤 |

### 5.2 命令权限模型

```
默认权限
  │
  ├──► 用户确认 ──► 拒绝/允许单次
  │
  └──► alwaysAllowRules ──► 自动允许匹配规则
        │
        └──► security-review 注入的规则:
              - Bash(git diff:*)
              - Bash(git status:*)
              - Bash(git log:*)
              - Bash(git show:*)
              - Bash(git remote show:*)
              - Read
              - Glob
              - Grep
              - LS
              - Task
```

### 5.3 插件迁移策略

```typescript
// createMovedToPluginCommand.ts
async getPromptForCommand(args, context) {
  if (process.env.USER_TYPE === 'ant') {
    return [{
      type: 'text',
      text: `This command has been moved to a plugin. Tell the user:

1. To install the plugin, run:
   claude plugin install ${pluginName}@claude-code-marketplace

2. After installation, use /${pluginName}:${pluginCommand} to run this command

3. For more information, see: https://github.com/anthropics/claude-code-marketplace/blob/main/${pluginName}/README.md

Do not attempt to run the command. Simply inform the user about the plugin installation.`
    }];
  }
  
  return getPromptWhileMarketplaceIsPrivate(args, context);
}
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 1. Shell 命令注入风险
- **风险**：`executeShellCommandsInPrompt` 执行用户可见的 shell 命令
- **现状**：命令来自硬编码的 frontmatter，非用户输入
- **缓解**：Git 命令限制为只读操作，无写权限
- **建议**：添加命令白名单验证，拒绝非预期的命令模式

#### 2. 误报率控制
- **风险**：过多的误报会降低用户信任和使用意愿
- **现状**：通过硬性排除规则和置信度评分过滤
- **挑战**：安全领域专业知识要求高，难以完全自动化
- **建议**：
  - 收集用户反馈改进过滤规则
  - 按项目类型定制检测规则
  - 添加 "标记为误报" 功能

#### 3. 大 Diff 处理
- **风险**：大型 PR 的 diff 可能超出 token 限制
- **现状**：直接嵌入完整 diff，无截断或分片
- **建议**：
  - 添加 diff 大小检查
  - 大 diff 时分片处理或只分析变更文件列表
  - 提供 `--files` 参数指定只检查特定文件

#### 4. 子任务可靠性
- **风险**：子任务可能失败或超时
- **现状**：依赖 LLM 自行处理子任务结果
- **建议**：
  - 添加子任务重试机制
  - 主任务失败时提供降级方案
  - 记录子任务失败率用于优化

#### 5. 插件迁移过渡
- **风险**：Marketplace 公开后，本地回退实现可能被遗忘
- **现状**：代码中有 TODO 注释标记清理点
- **建议**：
  - 创建 Marketplace 公开后的清理任务
  - 添加废弃警告日志
  - 设定明确的移除时间表

### 6.2 边界情况

| 场景 | 当前行为 |
|------|---------|
| 无变更文件 | 显示空的文件列表，继续分析 |
| 非 Git 仓库 | git 命令失败，错误信息进入 prompt |
| 超大 diff | 可能超出 token 限制，依赖 LLM 处理 |
| 子任务全部失败 | 返回空漏洞列表 |
| 无网络连接 | 不影响本地分析，但可能影响子任务 |
| 用户取消权限 | 权限检查失败，抛出 MalformedCommandError |

### 6.3 改进建议

#### 1. 增量审查支持
```typescript
// 建议添加
const SECURITY_REVIEW_MARKDOWN = `
---
allowed-tools: ...
description: ...
incremental: true  # 支持增量模式
---

# 只显示自上次审查以来的新变更
!\`git diff $(cat .claude/.last-security-review)..HEAD\`
`;
```

#### 2. 自定义规则集
```typescript
// 建议支持项目级配置
// .claude/security-review.yaml
rules:
  include:
    - sql_injection
    - xss
  exclude:
    - prototype_pollution  # 项目使用框架已防护
  severity_threshold: MEDIUM  # 只报告 MEDIUM 及以上
```

#### 3. 与 CI/CD 集成
```typescript
// 建议添加 CI 模式
if (process.env.CI === 'true') {
  // 输出 SARIF 格式
  // 设置退出码
  // 生成 JUnit XML 报告
}
```

#### 4. 漏洞知识库
```typescript
// 建议集成外部知识库
const vulnerabilityDB = await fetch('https://api.claude.code/security-db');
// 匹配已知漏洞模式
// 提供 CVE 链接和修复建议
```

#### 5. 性能优化
```typescript
// 建议添加缓存
const cacheKey = `security-review:${await gitRevParse('HEAD')}`;
const cached = await cache.get(cacheKey);
if (cached && !force) {
  return cached;
}
```

#### 6. 交互式审查
```typescript
// 建议支持交互模式
/security-review --interactive
// 逐个漏洞确认
// 实时调整过滤规则
// 生成修复补丁
```

### 6.4 代码质量建议

1. **常量提取**：`SECURITY_REVIEW_MARKDOWN` 较长，建议拆分到单独文件
2. **类型定义**：`allowed-tools` 的解析结果类型可以更精确
3. **错误处理**：`executeShellCommandsInPrompt` 的错误可以分类处理
4. **测试覆盖**：建议添加：
   - Frontmatter 解析测试
   - 工具权限注入测试
   - 各种 Git 状态的 prompt 生成测试

---

## 7. 相关文件索引

```
src/commands/
├── security-review.ts                          # 本文件
├── createMovedToPluginCommand.ts               # 插件迁移工厂
│
src/utils/
├── frontmatterParser.ts                        # Frontmatter 解析
│   ├── parseFrontmatter()
│   ├── quoteProblematicValues()
│   └── FRONTMATTER_REGEX
│
├── markdownConfigLoader.ts                     # Markdown 配置
│   └── parseSlashCommandToolsFromFrontmatter()
│
└── promptShellExecution.ts                     # Shell 命令执行
    ├── executeShellCommandsInPrompt()
    ├── BLOCK_PATTERN
    └── INLINE_PATTERN

src/tools/
├── BashTool/BashTool.ts                        # Bash 工具
└── PowerShellTool/PowerShellTool.ts            # PowerShell 工具
```

---

*文档生成时间：2026-04-01*
*基于代码版本：研究时最新*
