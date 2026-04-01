# review.ts 深度研究文档

## 1. 场景与职责

### 1.1 定位
`review.ts` 是 Claude Code 的**代码审查命令模块**，提供两种不同层级的代码审查功能：
1. **`/review`** - 本地轻量级 PR 审查（prompt 类型命令）
2. **`/ultrareview`** - 远程深度 Bug 审查（local-jsx 类型命令，需插件支持）

### 1.2 核心职责
1. **本地代码审查**：通过 GitHub CLI 获取 PR 信息并生成本地审查提示
2. **远程深度审查**：集成 Claude Code on the Web 进行 ~10-20 分钟的深度 Bug 检测
3. **功能开关控制**：通过 GrowthBook 特性标志控制 ultrareview 的可用性
4. **法律合规**：确保用户在使用远程服务前看到服务条款链接

### 1.3 使用场景
- 开发者运行 `/review 123` 审查特定 PR
- 开发者运行 `/review` 查看开放的 PR 列表
- 开发者运行 `/ultrareview` 进行深度 Bug 检测（需要启用和余额充足）
- 内部用户（ant）获得插件迁移提示

---

## 2. 功能点目的

### 2.1 /review 命令（本地审查）

**类型**: `prompt` - 纯文本提示命令

**工作流程**：
```
用户输入: /review [PR编号]
  │
  ▼
生成审查提示词 (LOCAL_REVIEW_PROMPT)
  │
  ├──► 无 PR 号 ──► 提示运行 `gh pr list`
  │
  ├──► 有 PR 号 ──► 提示运行 `gh pr view <number>`
  │                    └──► `gh pr diff <number>`
  │
  ▼
返回给 LLM 执行审查流程
```

**审查维度**：
- PR 概述（做了什么）
- 代码质量和风格分析
- 具体改进建议
- 潜在问题和风险
- 代码正确性
- 项目规范遵循
- 性能影响
- 测试覆盖
- 安全考虑

### 2.2 /ultrareview 命令（远程深度审查）

**类型**: `local-jsx` - 本地 JSX 组件命令

**工作流程**：
```
用户输入: /ultrareview
  │
  ▼
检查功能启用状态 (isUltrareviewEnabled)
  │
  ├──► 未启用 ──► 命令不显示在列表中
  │
  ▼
动态加载 ultrareviewCommand 模块
  │
  ▼
检查使用额度/余额
  │
  ├──► 免费额度用完 ──► 提示启用 Extra Usage
  │
  ├──► 余额不足 ──► 提示充值
  │
  └──► 需要确认 ──► 显示 UltrareviewOverageDialog
  │
  ▼
启动远程审查会话
```

**计费模型**：
- 免费额度用完后需要用户确认
- 属于 "Extra Usage" 计费类别
- 每次审查约 $10 起步

### 2.3 功能开关体系

```typescript
// ultrareviewEnabled.ts
export function isUltrareviewEnabled(): boolean {
  const cfg = getFeatureValue_CACHED_MAY_BE_STALE<Record<string, unknown> | null>(
    'tengu_review_bughunter_config', 
    null
  );
  return cfg?.enabled === true;
}
```

通过 GrowthBook 的 `tengu_review_bughunter_config` 特性标志控制：
- `enabled: true` - 命令可见且可用
- `enabled: false` - 命令从列表中隐藏

---

## 3. 具体技术实现

### 3.1 本地审查提示词模板

```typescript
const LOCAL_REVIEW_PROMPT = (args: string) => `
  You are an expert code reviewer. Follow these steps:

  1. If no PR number is provided in the args, run \`gh pr list\` to show open PRs
  2. If a PR number is provided, run \`gh pr view <number>\` to get PR details
  3. Run \`gh pr diff <number>\` to get the diff
  4. Analyze the changes and provide a thorough code review...
`
```

**设计特点**：
- 使用 GitHub CLI (`gh`) 获取 PR 数据
- 不直接调用 GitHub API，而是通过本地工具
- 提示词中包含明确的步骤指导 LLM

### 3.2 命令配置结构

#### review 命令（本地）
```typescript
const review: Command = {
  type: 'prompt',
  name: 'review',
  description: 'Review a pull request',
  progressMessage: 'reviewing pull request',
  contentLength: 0,      // 动态内容
  source: 'builtin',
  async getPromptForCommand(args): Promise<ContentBlockParam[]> {
    return [{ type: 'text', text: LOCAL_REVIEW_PROMPT(args) }];
  },
};
```

#### ultrareview 命令（远程）
```typescript
const ultrareview: Command = {
  type: 'local-jsx',
  name: 'ultrareview',
  description: `~10–20 min · Finds and verifies bugs in your branch. 
                Runs in Claude Code on the web. See ${CCR_TERMS_URL}`,
  isEnabled: () => isUltrareviewEnabled(),  // 动态启用检查
  load: () => import('./review/ultrareviewCommand.js'),  // 懒加载
};
```

### 3.3 远程审查模块加载

```typescript
// ultrareviewCommand.tsx - 动态加载的模块
export const call: LocalJSXCommandCall = async (onDone, context, args) => {
  const gate = await checkOverageGate();
  
  if (gate.kind === 'not-enabled') {
    onDone('Free ultrareviews used. Enable Extra Usage...', { display: 'system' });
    return null;
  }
  
  if (gate.kind === 'low-balance') {
    onDone(`Balance too low...`, { display: 'system' });
    return null;
  }
  
  if (gate.kind === 'needs-confirm') {
    return <UltrareviewOverageDialog 
      onProceed={async signal => {
        await launchAndDone(args, context, onDone, ' This review bills as Extra Usage.', signal);
        if (!signal.aborted) confirmOverage();
      }}
      onCancel={() => onDone('Ultrareview cancelled.', { display: 'system' })}
    />;
  }
  
  // gate.kind === 'proceed'
  await launchAndDone(args, context, onDone, gate.billingNote);
  return null;
};
```

### 3.4 服务条款合规

```typescript
const CCR_TERMS_URL = 'https://code.claude.com/docs/en/claude-code-on-the-web';
```

法律要求：
- 描述中必须包含服务名称 "Claude Code on the web"
- 必须在用户触发前显示文档链接
- 描述作为用户可见的第一接触点

---

## 4. 关键代码路径与文件引用

### 4.1 文件依赖图

```
review.ts
  ├── types
  │     └── @anthropic-ai/sdk/resources/messages.js  # ContentBlockParam
  │     └── ../commands.js                           # Command 类型
  │
  ├── review/ultrareviewEnabled.ts                   # 功能开关
  │     └── ../../services/analytics/growthbook.js   # GrowthBook
  │
  └── review/ultrareviewCommand.tsx                  # 远程审查实现
        ├── @anthropic-ai/sdk/resources/messages.js
        ├── react
        ├── ../../types/command.js                   # LocalJSXCommandCall
        ├── ./reviewRemote.js                        # 远程调用
        │     ├── checkOverageGate()                 # 额度检查
        │     ├── confirmOverage()                   # 确认计费
        │     └── launchRemoteReview()               # 启动远程会话
        │
        └── ./UltrareviewOverageDialog.tsx           # 确认对话框
```

### 4.2 关键函数引用

| 函数/组件 | 位置 | 用途 |
|----------|------|------|
| `isUltrareviewEnabled()` | `review/ultrareviewEnabled.ts` | 检查功能是否启用 |
| `checkOverageGate()` | `review/reviewRemote.ts` | 检查使用额度 |
| `launchRemoteReview()` | `review/reviewRemote.ts` | 启动远程审查 |
| `UltrareviewOverageDialog` | `review/UltrareviewOverageDialog.tsx` | 计费确认 UI |

### 4.3 额度检查返回类型

```typescript
// reviewRemote.ts 中的类型
type OverageGate =
  | { kind: 'not-enabled' }                           // 功能未启用
  | { kind: 'low-balance'; available: number }        // 余额不足
  | { kind: 'needs-confirm' }                         // 需要用户确认
  | { kind: 'proceed'; billingNote: string };         // 可以直接进行
```

---

## 5. 依赖与外部交互

### 5.1 外部系统交互

| 外部系统 | 交互方式 | 目的 |
|---------|---------|------|
| GitHub CLI | `gh pr list/view/diff` | 获取 PR 信息 |
| GrowthBook | `getFeatureValue_CACHED_MAY_BE_STALE` | 功能开关 |
| Claude Code on the Web | HTTP API | 远程审查服务 |
| 计费系统 | API | 检查额度/余额 |

### 5.2 命令类型对比

| 特性 | /review | /ultrareview |
|------|---------|--------------|
| 命令类型 | `prompt` | `local-jsx` |
| 执行位置 | 本地 | 远程（Web） |
| 执行时间 | 秒级 | 10-20 分钟 |
| 深度 | 浅层代码审查 | 深度 Bug 检测 |
| 计费 | 免费 | Extra Usage |
| 功能开关 | 无 | GrowthBook |
| 懒加载 | 否 | 是 |

### 5.3 懒加载机制

```typescript
load: () => import('./review/ultrareviewCommand.js')
```

优势：
- 减少启动时的内存占用
- 避免加载未启用功能的代码
- 支持代码分割和按需加载

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 1. GitHub CLI 依赖
- **风险**：`gh` 命令未安装或不在 PATH 中
- **影响**：本地审查无法获取 PR 信息
- **现状**：依赖 LLM 处理错误并提示用户
- **建议**：添加前置检查，友好提示安装 gh

#### 2. 远程服务可用性
- **风险**：Claude Code on the Web 服务不可用
- **影响**：ultrareview 启动失败
- **现状**：`launchRemoteReview` 返回 null 时显示通用错误
- **建议**：细化错误类型，区分网络/认证/服务问题

#### 3. 额度检查竞态条件
- **风险**：检查额度后、确认前额度变化
- **影响**：可能超用或误判
- **现状**：短时间窗口内风险较低
- **建议**：添加乐观锁或二次确认

#### 4. 功能开关缓存
- **风险**：`getFeatureValue_CACHED_MAY_BE_STALE` 可能返回过期值
- **影响**：功能状态切换有延迟
- **现状**：函数名已标明可能过期
- **建议**：关键操作前强制刷新

### 6.2 边界情况

| 场景 | 当前行为 |
|------|---------|
| 用户无 gh CLI | 提示执行 gh 命令失败 |
| 非 GitHub 仓库 | ultrareview 返回 "Check that this is a GitHub repo" |
| 用户按 Escape | 对话框显示 "cancelled"，跳过 onDone |
| 远程启动中断 | 不持久化确认标志，下次仍需确认 |
| 余额刚好够 | 先扣除后执行，可能执行中欠费 |

### 6.3 改进建议

#### 1. 本地审查增强
```typescript
// 建议添加
const review: Command = {
  // ...
  allowedTools: ['Bash(gh *)', 'Read', 'Glob'],  // 显式声明允许的工具
  async getPromptForCommand(args, context) {
    // 检查 gh 是否安装
    const hasGh = await checkGitHubCLI();
    if (!hasGh) {
      return [{ type: 'text', text: INSTALL_GH_PROMPT }];
    }
    return [{ type: 'text', text: LOCAL_REVIEW_PROMPT(args) }];
  }
};
```

#### 2. 远程审查错误处理细化
```typescript
// 当前
if (!result) {
  onDone('Ultrareview failed to launch...', { display: 'system' });
}

// 建议
if (result.error === 'AUTH_REQUIRED') {
  onDone('Please authenticate with Claude Code on the Web first...');
} else if (result.error === 'REPO_NOT_SUPPORTED') {
  onDone('This repository type is not supported for ultrareview...');
} else if (result.error === 'SERVICE_UNAVAILABLE') {
  onDone('The review service is temporarily unavailable...');
}
```

#### 3. 审查历史记录
```typescript
// 建议添加
logEvent('tengu_review_executed', {
  type: 'local' | 'ultrareview',
  pr_number: args,
  duration_ms: elapsed,
  findings_count: findings.length,
});
```

#### 4. 批量审查支持
```typescript
// 建议支持
/review 123 124 125  # 批量审查多个 PR
/ultrareview --since=1week  # 审查最近一周的 PR
```

#### 5. 审查模板自定义
```typescript
// 建议支持用户自定义审查维度
// ~/.claude/review-template.md
---
review-dimensions:
  - security
  - performance
  - accessibility
---
```

### 6.4 代码组织建议

1. **拆分文件**：当前 `review.ts` 包含两个命令，建议拆分为：
   - `review/local.ts` - 本地审查
   - `review/ultrareview.ts` - 远程审查入口
   - `review/index.ts` - 统一导出

2. **类型共享**：`ContentBlockParam` 类型在多处重复导入，建议统一类型定义

3. **常量提取**：`CCR_TERMS_URL` 等常量建议集中到配置文件中

---

## 7. 相关文件索引

```
src/commands/
├── review.ts                          # 本文件 - 审查命令入口
├── review/
│   ├── ultrareviewEnabled.ts          # 功能开关检查
│   ├── ultrareviewCommand.tsx         # 远程审查实现
│   ├── reviewRemote.ts                # 远程服务调用
│   ├── UltrareviewOverageDialog.tsx   # 计费确认对话框
│   └── ...                            # 其他相关组件
│
src/services/analytics/
└── growthbook.ts                      # GrowthBook 集成
```

---

*文档生成时间：2026-04-01*
*基于代码版本：研究时最新*
