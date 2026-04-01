# src/constants 目录深度研究报告

## 1. 场景与职责

`src/constants` 目录是 Claude Code CLI 的**核心常量定义中心**，负责集中管理整个应用的基础配置、业务规则常量、系统提示词模板、API 限制、认证配置等。该目录采用**无依赖设计原则**（dependency-free），旨在打破循环依赖，确保常量可以在项目任何地方安全引用。

### 1.1 核心职责

| 职责领域 | 说明 |
|---------|------|
| **API 限制管理** | 定义 Anthropic API 的图片、PDF、媒体文件大小限制 |
| **Beta 功能开关** | 管理所有 Beta 功能头（beta headers）的定义和分发策略 |
| **系统提示词** | 构建和组装 Claude 的系统提示词（system prompt） |
| **OAuth 认证** | 配置 OAuth 端点、scope、多环境（prod/staging/local）支持 |
| **工具权限控制** | 定义 Agent 可用/禁用工具集合 |
| **输出样式** | 管理 Claude 的输出风格（Explanatory/Learning 等） |
| **UI 图形符号** | 提供跨平台统一的终端图形字符 |
| **XML 标签** | 定义内部消息协议使用的 XML 标签名 |

### 1.2 设计原则

1. **无依赖原则**：常量文件尽量不依赖其他模块，防止循环依赖
2. **环境感知**：通过 `process.env.USER_TYPE` 区分内部（ant）和外部构建
3. **DCE 友好**：使用 `as const` 和条件导入支持死代码消除
4. **类型安全**：所有常量都有明确的 TypeScript 类型定义

---

## 2. 功能点目的

### 2.1 API 限制 (apiLimits.ts)

**目的**：定义与 Anthropic API 交互时的硬性限制，确保客户端在发送请求前进行预验证，提供清晰的错误信息。

| 常量 | 值 | 用途 |
|-----|-----|------|
| `API_IMAGE_MAX_BASE64_SIZE` | 5 MB | API 接受的最大 base64 图片大小 |
| `IMAGE_TARGET_RAW_SIZE` | 3.75 MB | 客户端原始图片大小目标（考虑 base64 膨胀） |
| `IMAGE_MAX_WIDTH/HEIGHT` | 2000px | 客户端图片尺寸限制 |
| `PDF_TARGET_RAW_SIZE` | 20 MB | PDF 文件大小限制 |
| `API_PDF_MAX_PAGES` | 100 | PDF 最大页数 |
| `PDF_EXTRACT_SIZE_THRESHOLD` | 3 MB | PDF 转图片提取的阈值 |
| `API_MAX_MEDIA_PER_REQUEST` | 100 | 单次请求最大媒体文件数 |

### 2.2 Beta 功能头 (betas.ts)

**目的**：管理 Claude API 的 Beta 功能启用头，支持不同 provider（1P/3P）的差异配置。

**关键常量**：
- `CLAUDE_CODE_20250219_BETA_HEADER`: 基础 Claude Code 功能
- `INTERLEAVED_THINKING_BETA_HEADER`: 交错思考模式
- `CONTEXT_1M_BETA_HEADER`: 1M 上下文窗口
- `STRUCTURED_OUTPUTS_BETA_HEADER`: 结构化输出
- `WEB_SEARCH_BETA_HEADER`: 网页搜索
- `TOOL_SEARCH_BETA_HEADER_1P/3P`: 工具搜索（1P/3P 不同头）

**特殊处理**：
- `BEDROCK_EXTRA_PARAMS_HEADERS`: Bedrock 只支持有限的 beta 头，需要通过 extraBodyParams 传递
- `VERTEX_COUNT_TOKENS_ALLOWED_BETAS`: Vertex countTokens API 允许的 beta 子集

### 2.3 网络安全指令 (cyberRiskInstruction.ts)

**目的**：定义 Claude 处理安全相关请求时的行为边界，区分防御性安全协助和潜在有害活动。

**重要说明**：
- 由 Safeguards 团队拥有和维护
- 修改需要安全团队审核（David Forsythe, Kyla Guru）
- 影响渗透测试、CTF、安全工具使用的边界判定

### 2.4 系统提示词 (prompts.ts)

**目的**：构建 Claude Code 的完整系统提示词，是应用最核心的提示工程文件。

**主要函数**：
- `getSystemPrompt()`: 组装完整系统提示词
- `computeEnvInfo()`: 计算环境信息块
- `enhanceSystemPromptWithEnvDetails()`: 为子 Agent 增强提示词

**关键特性**：
- `SYSTEM_PROMPT_DYNAMIC_BOUNDARY`: 静态/动态内容分界标记，用于 prompt caching
- 支持多种输出样式（Explanatory/Learning）
- 支持 proactive 模式（KAIROS）
- 内置 Agent 工具使用指南

### 2.5 OAuth 配置 (oauth.ts)

**目的**：管理 Claude Code 的 OAuth 认证流程，支持多环境配置。

**支持环境**：
| 环境 | 触发条件 | 用途 |
|-----|---------|------|
| prod | 默认 | 生产环境 |
| staging | `USE_STAGING_OAUTH=true` | 内部测试 |
| local | `USE_LOCAL_OAUTH=true` | 本地开发 |
| custom | `CLAUDE_CODE_CUSTOM_OAUTH_URL` | FedStart/PubSec |

**关键 scope**：
- `CLAUDE_AI_INFERENCE_SCOPE`: 推理权限
- `CLAUDE_AI_PROFILE_SCOPE`: 用户资料权限
- `CONSOLE_SCOPE`: Console API 密钥创建

### 2.6 工具权限控制 (tools.ts)

**目的**：定义不同执行模式下 Agent 可用的工具集合。

| 集合 | 用途 |
|-----|------|
| `ALL_AGENT_DISALLOWED_TOOLS` | 所有 Agent 禁用的工具（防止递归） |
| `ASYNC_AGENT_ALLOWED_TOOLS` | 异步 Agent 允许的工具 |
| `IN_PROCESS_TEAMMATE_ALLOWED_TOOLS` | 进程内队友专用工具 |
| `COORDINATOR_MODE_ALLOWED_TOOLS` | 协调器模式允许的工具 |

**禁用工具示例**：
- `TaskOutputTool`: 防止递归
- `ExitPlanModeTool`: Plan 模式是主线程抽象
- `TaskStopTool`: 需要主线程任务状态
- `AgentTool`: 防止无限嵌套（3P 默认禁用）

### 2.7 输出样式 (outputStyles.ts)

**目的**：定义 Claude 的输出风格配置，影响响应的教育性和详细程度。

**内置样式**：
- `default`: 默认风格
- `Explanatory`: 解释性风格，提供教育性见解
- `Learning`: 学习风格，要求用户参与代码编写

**扩展机制**：
- 支持用户自定义样式（通过设置目录）
- 支持插件强制样式（`forceForPlugin`）
- 优先级：built-in < plugin < user < project < managed

### 2.8 终端图形符号 (figures.ts)

**目的**：提供跨平台一致的终端图形字符。

**关键符号**：
| 符号 | 字符 | 用途 |
|-----|------|------|
| `BLACK_CIRCLE` | ⏺/● | 工具调用标记 |
| `TEARDROP_ASTERISK` | ✻ | 加载动画 |
| `UP_ARROW/DOWN_ARROW` | ↑/↓ | 滚动提示 |
| `LIGHTNING_BOLT` | ↯ | Fast 模式指示器 |
| `DIAMOND_OPEN/FILLED` | ◇/◆ | Ultrareview 状态 |
| `PLAY_ICON/PAUSE_ICON` | ▶/⏸ | 播放/暂停 |

**平台适配**：`BLACK_CIRCLE` 在 macOS 使用 `⏺`，其他平台使用 `●`

### 2.9 XML 标签 (xml.ts)

**目的**：定义内部消息协议使用的 XML 标签名，用于结构化消息传递。

**标签分类**：
- **命令标签**: `command-name`, `command-message`, `command-args`
- **终端标签**: `bash-input`, `bash-stdout`, `bash-stderr`
- **任务通知**: `task-notification`, `task-id`, `tool-use-id`, `status`, `summary`
- **队友通信**: `teammate-message`, `channel-message`
- **特殊标记**: `tick` (proactive 模式), `ultraplan`, `remote-review`

---

## 3. 具体技术实现

### 3.1 系统提示词组装流程

```typescript
// src/constants/prompts.ts
export async function getSystemPrompt(
  tools: Tools,
  model: string,
  additionalWorkingDirectories?: string[],
  mcpClients?: MCPServerConnection[],
): Promise<string[]> {
  // 1. 检查 simple 模式
  if (isEnvTruthy(process.env.CLAUDE_CODE_SIMPLE)) {
    return [简化提示词];
  }

  // 2. 并行获取依赖数据
  const [skillToolCommands, outputStyleConfig, envInfo] = await Promise.all([
    getSkillToolCommands(cwd),
    getOutputStyleConfig(),
    computeSimpleEnvInfo(model, additionalWorkingDirectories),
  ]);

  // 3. 检查 proactive 模式
  if (feature('PROACTIVE') && proactiveModule?.isProactiveActive()) {
    return [自主 Agent 提示词];
  }

  // 4. 构建动态区块（支持缓存）
  const dynamicSections = [
    systemPromptSection('session_guidance', ...),
    systemPromptSection('memory', ...),
    // ...
  ];
  const resolvedDynamicSections = await resolveSystemPromptSections(dynamicSections);

  // 5. 组装最终提示词
  return [
    // 静态内容（可缓存）
    getSimpleIntroSection(outputStyleConfig),
    getSimpleSystemSection(),
    getSimpleDoingTasksSection(),
    getActionsSection(),
    getUsingYourToolsSection(enabledTools),
    getSimpleToneAndStyleSection(),
    getOutputEfficiencySection(),
    // 分界标记
    ...(shouldUseGlobalCacheScope() ? [SYSTEM_PROMPT_DYNAMIC_BOUNDARY] : []),
    // 动态内容
    ...resolvedDynamicSections,
  ].filter(s => s !== null);
}
```

### 3.2 系统提示词区块缓存机制

```typescript
// src/constants/systemPromptSections.ts
export function systemPromptSection(
  name: string,
  compute: ComputeFn,
): SystemPromptSection {
  return { name, compute, cacheBreak: false }; // 可缓存
}

export function DANGEROUS_uncachedSystemPromptSection(
  name: string,
  compute: ComputeFn,
  _reason: string,
): SystemPromptSection {
  return { name, compute, cacheBreak: true }; // 每轮重新计算
}

export async function resolveSystemPromptSections(
  sections: SystemPromptSection[],
): Promise<(string | null)[]> {
  const cache = getSystemPromptSectionCache();
  return Promise.all(
    sections.map(async s => {
      if (!s.cacheBreak && cache.has(s.name)) {
        return cache.get(s.name) ?? null;
      }
      const value = await s.compute();
      setSystemPromptSectionCacheEntry(s.name, value);
      return value;
    }),
  );
}
```

### 3.3 OAuth 多环境配置

```typescript
// src/constants/oauth.ts
function getOauthConfigType(): OauthConfigType {
  if (process.env.USER_TYPE === 'ant') {
    if (isEnvTruthy(process.env.USE_LOCAL_OAUTH)) return 'local';
    if (isEnvTruthy(process.env.USE_STAGING_OAUTH)) return 'staging';
  }
  return 'prod';
}

export function getOauthConfig(): OauthConfig {
  let config: OauthConfig = (() => {
    switch (getOauthConfigType()) {
      case 'local': return getLocalOauthConfig();
      case 'staging': return STAGING_OAUTH_CONFIG ?? PROD_OAUTH_CONFIG;
      case 'prod': return PROD_OAUTH_CONFIG;
    }
  })();

  // FedStart/PubSec 自定义 URL 支持
  const oauthBaseUrl = process.env.CLAUDE_CODE_CUSTOM_OAUTH_URL;
  if (oauthBaseUrl) {
    // 验证白名单后覆盖配置
  }

  return config;
}
```

### 3.4 输出样式优先级合并

```typescript
// src/constants/outputStyles.ts
export const getAllOutputStyles = memoize(async function getAllOutputStyles(
  cwd: string,
): Promise<{ [styleName: string]: OutputStyleConfig | null }> {
  const customStyles = await getOutputStyleDirStyles(cwd);
  const pluginStyles = await loadPluginOutputStyles();

  const allStyles = { ...OUTPUT_STYLE_CONFIG }; // 内置样式

  // 按优先级合并（低到高）
  const styleGroups = [pluginStyles, userStyles, projectStyles, managedStyles];
  for (const styles of styleGroups) {
    for (const style of styles) {
      allStyles[style.name] = { ...style };
    }
  }
  return allStyles;
});
```

### 3.5 Beta 头动态选择

```typescript
// src/utils/betas.ts（调用方示例）
function getToolSearchBetaHeader(provider: APIProvider): string {
  if (provider === 'vertex-ai' || provider === 'bedrock') {
    return TOOL_SEARCH_BETA_HEADER_3P;
  }
  return TOOL_SEARCH_BETA_HEADER_1P;
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 导入关系图

```
src/constants/
├── apiLimits.ts
│   ├── 被导入: src/services/api/claude.ts (媒体验证)
│   ├── 被导入: src/services/api/errors.ts (错误消息)
│   ├── 被导入: src/utils/imageResizer.ts (图片调整)
│   ├── 被导入: src/utils/imagePaste.ts (剪贴板)
│   ├── 被导入: src/utils/pdf.ts (PDF 处理)
│   └── 被导入: src/tools/FileReadTool/FileReadTool.ts (PDF 读取)
├── betas.ts
│   ├── 被导入: src/utils/betas.ts (Beta 管理)
│   ├── 被导入: src/services/api/claude.ts (API 请求)
│   ├── 被导入: src/services/api/errors.ts (错误处理)
│   ├── 被导入: src/utils/sideQuery.ts (并行查询)
│   └── 被导入: src/utils/context.ts (上下文管理)
├── prompts.ts
│   ├── 被导入: src/QueryEngine.ts (主查询)
│   ├── 被导入: src/entrypoints/cli.tsx (CLI 入口)
│   ├── 被导入: src/commands/btw/btw.tsx (/btw 命令)
│   ├── 被导入: src/commands/compact/compact.ts (/compact)
│   ├── 被导入: src/utils/swarm/inProcessRunner.ts (队友)
│   ├── 被导入: src/services/SessionMemory/sessionMemory.ts
│   └── 被导入: src/screens/REPL.tsx (REPL 模式)
├── oauth.ts
│   ├── 被导入: src/services/oauth/*.ts (OAuth 流程)
│   ├── 被导入: src/services/api/*.ts (API 客户端)
│   ├── 被导入: src/services/mcp/*.ts (MCP 服务)
│   ├── 被导入: src/bridge/*.ts (桥接功能)
│   ├── 被导入: src/remote/*.ts (远程会话)
│   └── 被导入: src/services/settingsSync/*.ts (设置同步)
├── tools.ts
│   ├── 被导入: src/tools.ts (工具注册)
│   ├── 被导入: src/utils/toolPool.ts (工具池)
│   ├── 被导入: src/coordinator/coordinatorMode.ts (协调器)
│   └── 被导入: src/tools/AgentTool/agentToolUtils.ts (Agent 工具)
├── outputStyles.ts
│   ├── 被导入: src/components/OutputStylePicker.tsx (UI)
│   ├── 被导入: src/components/Settings/Config.tsx (设置)
│   ├── 被导入: src/cli/print.ts (打印)
│   └── 被导入: src/utils/plugins/cacheUtils.ts (缓存)
├── figures.ts
│   ├── 被导入: src/components/*.tsx (UI 组件)
│   ├── 被导入: src/tools/*/UI.tsx (工具 UI)
│   ├── 被导入: src/commands/btw/btw.tsx (命令)
│   └── 被导入: src/tasks/pillLabel.ts (任务标签)
└── xml.ts
    ├── 被导入: src/QueryEngine.ts (查询引擎)
    ├── 被导入: src/tasks/*Task.tsx (任务处理)
    ├── 被导入: src/components/messages/*.tsx (消息渲染)
    ├── 被导入: src/cli/print.ts (CLI 打印)
    └── 被导入: src/utils/*.ts (工具函数)
```

### 4.2 核心调用链

**系统提示词生成链**：
```
entrypoints/cli.tsx:getSystemPrompt()
  └── prompts.ts:getSystemPrompt()
      ├── prompts.ts:computeSimpleEnvInfo()
      │   ├── utils/cwd.ts:getCwd()
      │   ├── utils/git.ts:getIsGit()
      │   └── constants/common.ts:getSessionStartDate()
      ├── outputStyles.ts:getOutputStyleConfig()
      │   └── outputStyles.ts:getAllOutputStyles()
      └── systemPromptSections.ts:resolveSystemPromptSections()
```

**OAuth 认证链**：
```
services/oauth/auth-code-listener.ts
  └── constants/oauth.ts:getOauthConfig()
      ├── 环境检测: getOauthConfigType()
      └── 配置选择: PROD_OAUTH_CONFIG / STAGING_OAUTH_CONFIG / getLocalOauthConfig()
```

**Agent 工具过滤链**：
```
tools/AgentTool/agentToolUtils.ts:filterToolsForAgent()
  ├── constants/tools.ts:ALL_AGENT_DISALLOWED_TOOLS
  ├── constants/tools.ts:ASYNC_AGENT_ALLOWED_TOOLS
  └── constants/tools.ts:IN_PROCESS_TEAMMATE_ALLOWED_TOOLS
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖

| 依赖方向 | 模块 | 说明 |
|---------|------|------|
| constants → utils | `env.ts`, `envUtils.ts` | 环境检测 |
| constants → utils | `cwd.ts` | 当前工作目录 |
| constants → utils | `git.ts` | Git 状态检测 |
| constants → utils | `settings/settings.ts` | 用户设置 |
| constants → utils | `model/model.ts` | 模型信息 |
| constants → utils | `plugins/loadPluginOutputStyles.ts` | 插件样式 |
| constants → services | `analytics/growthbook.ts` | 功能开关 |
| constants → services | `mcp/types.ts` | MCP 类型 |
| constants → tools | `*/constants.ts`, `*/prompt.ts` | 工具常量 |

### 5.2 外部依赖

| 依赖 | 用途 |
|-----|------|
| `bun:bundle` | 功能开关检测 (`feature()`) |
| `lodash-es/memoize.js` | 缓存函数结果 |
| `figures` | 终端图形符号（输出样式） |
| `os` | 操作系统信息 |

### 5.3 被依赖方

| 被依赖模块 | 使用方式 |
|-----------|---------|
| `src/QueryEngine.ts` | 系统提示词、XML 标签 |
| `src/Tool.ts` | 工具名称常量 |
| `src/tools.ts` | 工具权限集合 |
| `src/context.ts` | 日期函数 |
| `src/services/api/*.ts` | API 限制、OAuth、Beta 头 |
| `src/components/*.tsx` | 图形符号、输出样式 |
| `src/utils/*.ts` | 各类常量 |
| `src/commands/*.ts` | 系统提示词、XML 标签 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 安全风险

| 风险点 | 说明 | 缓解措施 |
|-------|------|---------|
| `CYBER_RISK_INSTRUCTION` 修改 | 不当修改可能导致安全边界失效 | 强制要求 Safeguards 团队审核 |
| OAuth URL 覆盖 | `CLAUDE_CODE_CUSTOM_OAUTH_URL` 可能导致凭证泄露 | 白名单验证 (`ALLOWED_OAUTH_BASE_URLS`) |
| Client ID 覆盖 | `CLAUDE_CODE_OAUTH_CLIENT_ID` 环境变量 | 仅用于 Xcode 集成等特定场景 |

#### 6.1.2 性能风险

| 风险点 | 说明 | 缓解措施 |
|-------|------|---------|
| 系统提示词缓存失效 | 动态内容放置不当导致缓存频繁失效 | `SYSTEM_PROMPT_DYNAMIC_BOUNDARY` 分界机制 |
| 输出样式缓存 | `getAllOutputStyles` 使用 memoize，配置变更可能不生效 | `clearAllOutputStylesCache()` 手动清除 |
| Beta 头累积 | 过多 beta 头可能超出限制 | 条件编译 (`feature()`) 控制 |

#### 6.1.3 兼容性风险

| 风险点 | 说明 | 缓解措施 |
|-------|------|---------|
| Bedrock Beta 头限制 | Bedrock 只支持特定 beta 头 | `BEDROCK_EXTRA_PARAMS_HEADERS` 特殊处理 |
| Vertex countTokens | 某些 beta 头会导致 400 错误 | `VERTEX_COUNT_TOKENS_ALLOWED_BETAS` 白名单 |
| 平台图形符号差异 | Windows/Linux 不支持某些 Unicode | 平台检测回退 (`env.platform === 'darwin'`) |

### 6.2 边界情况

#### 6.2.1 API 限制边界

```typescript
// apiLimits.ts 边界条件
- 图片: base64 后 5MB 是硬性限制，原始图片 3.75MB 是建议值
- PDF: 20MB 是建议值，100 页是硬性限制
- 媒体总数: 100 个是硬性限制，需客户端预验证
```

#### 6.2.2 OAuth 环境边界

```typescript
// oauth.ts 环境切换边界
- ant-only: staging 和 local 配置仅在 ant 构建中包含
- 外部构建: 通过 DCE 消除 staging/local 代码
- FedStart: 必须匹配 ALLOWED_OAUTH_BASE_URLS 白名单
```

#### 6.2.3 工具权限边界

```typescript
// tools.ts 权限边界
- ant 构建: AgentTool 对 Agent 可用（嵌套 Agent）
- 外部构建: AgentTool 对 Agent 禁用（防止递归）
- 协调器模式: 仅允许 4 个核心工具
- 进程内队友: 额外允许任务管理工具
```

### 6.3 改进建议

#### 6.3.1 架构改进

1. **常量分层**
   - 建议将 `src/constants` 按功能拆分为子目录：
     ```
     src/constants/
     ├── api/          # API 相关限制
     ├── auth/         # OAuth、认证
     ├── prompts/      # 系统提示词
     ├── ui/           # 图形符号、样式
     └── protocol/     # XML 标签、消息协议
     ```

2. **配置外部化**
   - 将 `apiLimits.ts` 中的硬编码限制改为从服务器动态获取
   - 已有注释提及："Future: See issue #13240 for dynamic limits fetching"

3. **类型安全增强**
   - 为 `ALL_AGENT_DISALLOWED_TOOLS` 等集合添加运行时验证
   - 确保工具名称与实际注册的工具一致

#### 6.3.2 代码质量改进

1. **减少魔法数字**
   ```typescript
   // 当前
   export const API_IMAGE_MAX_BASE64_SIZE = 5 * 1024 * 1024 // 5 MB
   
   // 建议
   const MB = 1024 * 1024;
   export const API_IMAGE_MAX_BASE64_SIZE = 5 * MB;
   ```

2. **统一错误处理**
   - `apiLimits.ts` 中的限制在多处重复验证，建议统一错误消息格式

3. **文档完善**
   - 为每个常量添加 JSDoc 说明使用场景
   - 添加版本信息（何时引入、何时可能变更）

#### 6.3.3 测试建议

1. **边界测试**
   - API 限制边界值测试（5MB、100 页等）
   - OAuth 多环境切换测试
   - 系统提示词缓存失效测试

2. **集成测试**
   - Beta 头正确传递到 API 请求
   - 输出样式优先级正确应用
   - 工具权限过滤正确生效

### 6.4 关键注意事项

1. **修改 `cyberRiskInstruction.ts` 前必须联系 Safeguards 团队**
2. **修改 `betas.ts` 中的 beta 头需要同步更新**：
   - `BEDROCK_EXTRA_PARAMS_HEADERS`
   - `VERTEX_COUNT_TOKENS_ALLOWED_BETAS`
3. **修改 `prompts.ts` 中的系统提示词需要评估**：
   - Prompt caching 影响
   - 不同模型的兼容性
   - 多语言支持
4. **添加新常量前考虑**：
   - 是否需要环境区分（ant vs external）
   - 是否需要支持动态配置
   - 是否影响 bundle 大小（DCE）

---

## 7. 总结

`src/constants` 是 Claude Code 的**核心配置中枢**，其设计遵循以下原则：

1. **无依赖设计**：打破循环依赖，确保常量可安全引用
2. **环境感知**：通过构建时条件支持 ant/external 差异
3. **类型安全**：完整的 TypeScript 类型定义
4. **性能优化**：支持 prompt caching 和 DCE

关键文件重要性排序：
1. `prompts.ts` - 系统提示词，直接影响 Claude 行为
2. `oauth.ts` - 认证配置，影响用户登录和 API 访问
3. `betas.ts` - 功能开关，控制新功能启用
4. `tools.ts` - 工具权限，影响 Agent 能力边界
5. `apiLimits.ts` - API 限制，影响用户体验和错误处理
