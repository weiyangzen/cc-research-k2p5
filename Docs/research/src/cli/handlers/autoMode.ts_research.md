# autoMode.ts 深度研究文档

## 文件信息
- **路径**: `src/cli/handlers/autoMode.ts`
- **大小**: 5,742 bytes
- **类型**: CLI 子命令处理器

---

## 场景与职责

`autoMode.ts` 是 Claude Code CLI 的 `claude auto-mode` 子命令处理器，用于管理**自动模式（Auto Mode）的分类器规则**。自动模式允许 Claude 自动批准某些工具调用而无需用户确认，该模块提供：

1. **查看默认规则** (`auto-mode defaults`): 显示内置的自动模式分类规则
2. **查看有效配置** (`auto-mode config`): 显示用户自定义与默认规则合并后的配置
3. **规则评审** (`auto-mode critique`): 使用 AI 评审用户自定义规则的潜在问题

该模块采用**动态导入**设计，仅在执行 `claude auto-mode` 命令时加载。

---

## 功能点目的

### 1. 默认规则展示 (autoModeDefaultsHandler)
- **目的**: 让用户了解系统内置的自动模式分类规则
- **输出**: JSON 格式的规则对象，包含 `allow`、`soft_deny`、`environment` 三个部分

### 2. 有效配置展示 (autoModeConfigHandler)
- **目的**: 显示实际生效的规则配置
- **合并逻辑**: 用户配置非空则使用用户配置，否则回退到默认配置
- **语义**: 每个部分的 REPLACE 语义——非空用户配置完全替换对应部分的默认配置

### 3. 规则评审 (autoModeCritiqueHandler)
- **目的**: 帮助用户发现自定义规则的潜在问题
- **评审维度**:
  - **Clarity**: 规则是否清晰无歧义
  - **Completeness**: 是否有遗漏的边界情况
  - **Conflicts**: 规则之间是否存在冲突
  - **Actionability**: 规则是否足够具体以便分类器执行
- **实现**: 调用 `sideQuery` 使用 AI 模型进行评审

---

## 具体技术实现

### 核心数据结构

```typescript
// 自动模式规则结构 (来自 yoloClassifier.ts)
export type AutoModeRules = {
  allow: string[]        # 允许自动执行的操作
  soft_deny: string[]    # 需要用户确认的操作
  environment: string[]  # 环境上下文信息
}

// 分类器结果 (来自 types/permissions.ts)
export type YoloClassifierResult = {
  shouldBlock: boolean
  reason: string
  thinking?: string
  model: string
  usage: ClassifierUsage
  durationMs: number
  // ... 其他字段
}
```

### 关键流程

#### 1. 默认规则获取流程

```
autoModeDefaultsHandler()
  └── getDefaultExternalAutoModeRules()
      └── 从 EXTERNAL_PERMISSIONS_TEMPLATE 提取
          ├── <user_allow_rules_to_replace> 标签内容
          ├── <user_deny_rules_to_replace> 标签内容
          └── <user_environment_to_replace> 标签内容
```

#### 2. 有效配置合并流程

```
autoModeConfigHandler()
  ├── getAutoModeConfig()              # 获取用户配置
  ├── getDefaultExternalAutoModeRules() # 获取默认配置
  └── 合并逻辑:
      ├── allow: config.allow?.length ? config.allow : defaults.allow
      ├── soft_deny: config.soft_deny?.length ? config.soft_deny : defaults.soft_deny
      └── environment: config.environment?.length ? config.environment : defaults.environment
```

#### 3. 规则评审流程

```
autoModeCritiqueHandler(options)
  ├── getAutoModeConfig()              # 获取用户配置
  ├── 检查是否有自定义规则
  │   └── 无: 提示用户添加规则
  ├── 解析模型参数
  │   ├── options.model ? parseUserSpecifiedModel() : getMainLoopModel()
  ├── 构建评审 Prompt
  │   ├── buildDefaultExternalSystemPrompt()  # 分类器系统提示
  │   └── formatRulesForCritique()            # 格式化规则对比
  ├── sideQuery()                      # 调用 AI 进行评审
  └── 输出评审结果
```

### 关键代码路径

```typescript
// 默认规则提取 (来自 yoloClassifier.ts)
export function getDefaultExternalAutoModeRules(): AutoModeRules {
  return {
    allow: extractTaggedBullets('user_allow_rules_to_replace'),
    soft_deny: extractTaggedBullets('user_deny_rules_to_replace'),
    environment: extractTaggedBullets('user_environment_to_replace'),
  }
}

function extractTaggedBullets(tagName: string): string[] {
  const match = EXTERNAL_PERMISSIONS_TEMPLATE.match(
    new RegExp(`<${tagName}>([\\s\\S]*?)</${tagName}>`)
  )
  if (!match) return []
  return (match[1] ?? '')
    .split('\n')
    .map(line => line.trim())
    .filter(line => line.startsWith('- '))
    .map(line => line.slice(2))
}

// 规则评审 Prompt
const CRITIQUE_SYSTEM_PROMPT =
  'You are an expert reviewer of auto mode classifier rules for Claude Code.\n' +
  'Claude Code has an "auto mode" that uses an AI classifier to decide whether ' +
  'tool calls should be auto-approved or require user confirmation...'

// 规则格式化对比
function formatRulesForCritique(
  section: string,
  userRules: string[],
  defaultRules: string[]
): string {
  if (userRules.length === 0) return ''
  const customLines = userRules.map(r => '- ' + r).join('\n')
  const defaultLines = defaultRules.map(r => '- ' + r).join('\n')
  return (
    '## ' + section + ' (custom rules replacing defaults)\n' +
    'Custom:\n' + customLines + '\n\n' +
    'Defaults being replaced:\n' + defaultLines + '\n\n'
  )
}
```

---

## 依赖与外部交互

### 直接依赖

| 模块 | 路径 | 用途 |
|------|------|------|
| errors | `src/utils/errors.js` | 错误消息处理 |
| model/model | `src/utils/model/model.js` | 模型解析与获取 |
| yoloClassifier | `src/utils/permissions/yoloClassifier.js` | 分类器规则核心逻辑 |
| settings/settings | `src/utils/settings/settings.js` | 获取自动模式配置 |
| sideQuery | `src/utils/sideQuery.js` | AI 查询接口 |
| slowOperations | `src/utils/slowOperations.js` | JSON 序列化 |

### 依赖模块详解

#### 1. yoloClassifier.ts
- **`getDefaultExternalAutoModeRules()`**: 提取外部（用户可见）默认规则
- **`buildDefaultExternalSystemPrompt()`**: 构建分类器系统提示（用于评审时展示）
- **模板来源**:
  - `EXTERNAL_PERMISSIONS_TEMPLATE`: 外部版本（permissions_external.txt）
  - `ANTHROPIC_PERMISSIONS_TEMPLATE`: Anthropic 内部版本

#### 2. settings/settings.ts
- **`getAutoModeConfig()`**: 从用户设置中获取自动模式配置
  - 合并来源: userSettings, localSettings, flagSettings, policySettings
  - **注意**: 排除 projectSettings（防止恶意项目注入规则）

#### 3. sideQuery.ts
- **`sideQuery()`**: 轻量级 AI 查询接口
  - 参数: model, system, messages, max_tokens, etc.
  - 用途: 调用 AI 评审用户规则

#### 4. model/model.ts
- **`getMainLoopModel()`**: 获取主循环使用的模型
- **`parseUserSpecifiedModel()`**: 解析用户指定的模型字符串

### 自动模式配置来源

```
getAutoModeConfig()
  ├── userSettings     # ~/.claude/settings.json
  ├── localSettings    # .claude/settings.local.json
  ├── flagSettings     # CLI 参数
  └── policySettings   # 企业策略
  
  # 注意: projectSettings 被排除（安全风险）
```

---

## 风险、边界与改进建议

### 风险点

1. **项目级配置排除**
   - 设计: `getAutoModeConfig()` 故意排除 `projectSettings`
   - 原因: 防止恶意项目通过 `.claude/settings.json` 注入允许危险操作的规则
   - 影响: 用户无法在项目级别配置自动模式规则

2. **规则评审的模型依赖**
   - 问题: `autoModeCritiqueHandler` 依赖 `sideQuery` 和外部模型
   - 风险: 网络问题或 API 故障会导致评审失败
   - 缓解: 已有错误处理，但用户体验受影响

3. **规则合并语义可能混淆**
   - 当前: 非空用户配置**完全替换**默认配置（不是追加）
   - 风险: 用户可能误以为自己的规则是追加到默认规则
   - 建议: 在文档和输出中明确提示这一点

### 边界情况

| 场景 | 行为 |
|------|------|
| 无自定义规则 | `autoModeCritiqueHandler` 提示用户添加规则 |
| 用户规则为空数组 | 视为空配置，使用默认值 |
| 模型参数无效 | `parseUserSpecifiedModel` 可能抛出错误 |
| sideQuery 失败 | 输出错误信息，设置 exitCode = 1 |
| 评审结果无文本块 | 输出 "No critique was generated" |

### 改进建议

1. **用户体验**
   - 添加 `--diff` 选项显示用户规则与默认规则的差异
   - 在 `autoModeConfigHandler` 输出中标注哪些部分来自用户配置
   - 添加规则验证功能（不依赖 AI 的语法检查）

2. **功能扩展**
   - 支持规则导入/导出
   - 添加 `auto-mode reset` 子命令恢复默认配置
   - 支持规则模板（如 "strict", "permissive" 预设）

3. **安全增强**
   - 添加规则影响分析（哪些工具调用会受影响）
   - 支持规则测试（模拟某操作是否会被阻止）

4. **文档改进**
   - 更详细地说明 REPLACE 语义
   - 提供规则编写最佳实践指南
   - 添加常见规则示例

---

## 相关文件引用

```
src/cli/handlers/autoMode.ts
├── src/utils/errors.js
│   └── errorMessage
├── src/utils/model/model.js
│   ├── getMainLoopModel
│   └── parseUserSpecifiedModel
├── src/utils/permissions/yoloClassifier.js
│   ├── AutoModeRules (type)
│   ├── buildDefaultExternalSystemPrompt
│   └── getDefaultExternalAutoModeRules
├── src/utils/settings/settings.js
│   └── getAutoModeConfig
├── src/utils/sideQuery.js
│   └── sideQuery
└── src/utils/slowOperations.js
    └── jsonStringify
```

---

## 附录：规则模板结构

```
# permissions_external.txt 结构
<user_allow_rules_to_replace>
- Built-in read-only file operations
- Built-in Git operations
- ...
</user_allow_rules_to_replace>

<user_deny_rules_to_replace>
- Operations outside the current working directory
- Operations that could compromise sensitive files
- ...
</user_deny_rules_to_replace>

<user_environment_to_replace>
- You are running in a CLI environment
- ...
</user_environment_to_replace>
```
