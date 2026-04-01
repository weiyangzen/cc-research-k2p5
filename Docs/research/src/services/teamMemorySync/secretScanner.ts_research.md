# src/services/teamMemorySync/secretScanner.ts 研究文档

## 场景与职责

`secretScanner.ts` 是 Claude Code CLI 中负责**团队记忆内容安全扫描**的专用模块。它的核心使命是：在用户生成的团队记忆文件离开本地机器之前（无论是写入磁盘还是上传服务器），检测其中是否包含高置信度的敏感凭证，从而防止 API Keys、Access Tokens、Private Keys 等机密信息被意外共享给所有仓库协作者。

该模块的设计遵循以下原则：
1. **客户端侧扫描**：所有扫描在本地完成，敏感内容绝不外泄。
2. **高置信度优先**：仅采用具有明显前缀/后缀特征、误报率极低的规则，舍弃依赖上下文的泛化规则。
3. **零值泄露**：匹配结果只返回规则类型标签，绝不返回匹配到的 Secret 文本本身。
4. **运行时组装敏感前缀**：Anthropic 自有 API Key 的前缀通过运行时 `join()` 构造，避免在构建产物中留下完整的字面量触发静态扫描误报。

### 职责边界

| 职责 | 说明 |
|------|------|
| 规则维护 | 维护 28+ 条来自 gitleaks 的精选规则 |
| 懒加载编译 | 首次扫描时才将正则字符串编译为 `RegExp` 对象 |
| 内容扫描 | `scanForSecrets()` 对输入字符串进行多规则匹配 |
| 标签生成 | `ruleIdToLabel()` 将 kebab-case 规则 ID 转为人类可读标签 |
| 内容脱敏 | `redactSecrets()` 将匹配到的 Secret 替换为 `[REDACTED]` |

---

## 功能点目的

### 2.1 `scanForSecrets` — 核心扫描入口

```typescript
export function scanForSecrets(content: string): SecretMatch[]
```

**目的**：对任意字符串执行全量 Secret 规则扫描，返回所有触发的规则信息（去重）。

**关键行为**：
- 使用懒加载的 `getCompiledRules()` 获取已编译正则。
- 逐条规则调用 `RegExp.test(content)`。
- 同一规则多次命中只记录一次（通过 `Set<string>` 去重）。
- **不返回匹配文本**，仅返回 `ruleId` 和 `label`。

### 2.2 `redactSecrets` — 内容脱敏

```typescript
export function redactSecrets(content: string): string
```

**目的**：将检测到的 Secret 值就地替换为 `[REDACTED]`，使其余文本仍可安全落盘。

**与 `scanForSecrets` 的区别**：
| 函数 | 返回值 | 用途 |
|------|--------|------|
| `scanForSecrets` | `SecretMatch[]` | 判断是否存在 Secret，用于决策（阻止写入/跳过上传） |
| `redactSecrets` | `string`（修改后的内容） | 清洗内容，保留非敏感部分 |

**实现细节**：
- 使用带全局标志 `g` 的正则进行 `String.replace`。
- 优先替换捕获组（`g1`），若整个匹配无捕获组则替换整个匹配。这样可保留模式中的边界字符（如引号、空格、分号），避免破坏 surrounding text 的格式。

### 2.3 `ruleIdToLabel` / `getSecretLabel` — 标签本地化

```typescript
function ruleIdToLabel(ruleId: string): string
export function getSecretLabel(ruleId: string): string
```

**目的**：将机器友好的 kebab-case 规则 ID（如 `github-pat`、`aws-access-token`）转换为人类可读的标题（如 `"GitHub PAT"`、`"AWS Access Token"`）。

**实现策略**：
- 按 `-` 分割规则 ID。
- 使用 `specialCase` 字典处理特殊缩写（`aws` → `AWS`, `api` → `API`, `github` → `GitHub` 等）。
- 其余部分使用 `capitalize()` 首字母大写。
- 最后拼接成完整标签。

### 2.4 规则集 — 28+ 条高置信度模式

规则按业务领域分组，覆盖主流云厂商、AI API、版本控制、通信工具、DevOps、可观测性、电商支付及加密私钥：

#### 云厂商
- `aws-access-token` — AWS Access Key ID（AKIA/ASIA/ABIA/ACCA 前缀）
- `gcp-api-key` — Google API Key（AIza... 前缀）
- `azure-ad-client-secret` — Azure AD Client Secret
- `digitalocean-pat` / `digitalocean-access-token` — DigitalOcean 个人访问令牌

#### AI APIs
- `anthropic-api-key` — `sk-ant-api03-...`（运行时组装前缀）
- `anthropic-admin-api-key` — `sk-ant-admin01-...`
- `openai-api-key` — `sk-proj-...`、`sk-...T3BlbkFJ...`
- `huggingface-access-token` — `hf_...`

#### 版本控制
- `github-pat` / `github-fine-grained-pat` / `github-app-token` / `github-oauth` / `github-refresh-token`
- `gitlab-pat` / `gitlab-deploy-token`

#### 通信与协作
- `slack-bot-token` / `slack-user-token` / `slack-app-token`
- `twilio-api-key`
- `sendgrid-api-token`

#### DevOps / IaC
- `npm-access-token`
- `pypi-upload-token`
- `databricks-api-token`
- `hashicorp-tf-api-token`
- `pulumi-api-token`
- `postman-api-token`

#### 可观测性
- `grafana-api-key` / `grafana-cloud-api-token` / `grafana-service-account-token`
- `sentry-user-token` / `sentry-org-token`

#### 支付 / 电商
- `stripe-access-token`
- `shopify-access-token` / `shopify-shared-secret`

#### 加密私钥
- `private-key` — PEM 格式私钥块（`-----BEGIN ... PRIVATE KEY-----`）

---

## 具体技术实现

### 3.1 规则定义结构

```typescript
type SecretRule = {
  id: string      // 规则标识，如 "github-pat"
  source: string  // 正则表达式源码字符串
  flags?: string  // JS RegExp 标志，如 "i"
}
```

所有规则存储在常量数组 `SECRET_RULES` 中。规则字符串直接翻译自 gitleaks 的 TOML 配置，但针对 JavaScript 正则引擎做了以下适配：

1. **移除 `(?i)` 内联忽略大小写标志**：JS 不支持，改为显式字符类（如 `[a-zA-Z0-9]`）或在 `flags` 字段中指定 `'i'`。
2. **保留 `(?:[\x60'"\s;]|\\[nr]|$)` 边界模式**：JS 的 `$` 在默认模式下匹配字符串结尾，与 Go 行为一致，可直接使用。
3. **显式大小写范围**：将 gitleaks 中的 `(?i:[a-z0-9])` 改写为 `[a-zA-Z0-9]`。

### 3.2 运行时前缀组装

Anthropic API Key 的前缀通过数组 `join` 在运行时构造：

```typescript
const ANT_KEY_PFX = ['sk', 'ant', 'api'].join('-')
```

对应的规则字符串使用模板字面量嵌入：

```typescript
{
  id: 'anthropic-api-key',
  source: `\\b(${ANT_KEY_PFX}03-[a-zA-Z0-9_\\-]{93}AA)(?:[\\x60'"\\s;]|\\\\[nr]|$)`,
}
```

**安全意义**：
- 避免在构建产物中留下完整的 `sk-ant-api03-...` 字面量。
- 静态字符串扫描工具（如仓库自身的 excluded-strings 检查或外部安全审计）不会因源码中存在该前缀而误报。
- `join()` 在 JS 引擎中通常不会被常量折叠（minifier 不会将其优化回字面量），因此运行时组装是可靠的。

### 3.3 懒加载编译机制

```typescript
let compiledRules: Array<{ id: string; re: RegExp }> | null = null

function getCompiledRules(): Array<{ id: string; re: RegExp }> {
  if (compiledRules === null) {
    compiledRules = SECRET_RULES.map(r => ({
      id: r.id,
      re: new RegExp(r.source, r.flags),
    }))
  }
  return compiledRules
}
```

**设计理由**：
- 28+ 条正则的编译开销被推迟到首次实际扫描时。
- 对于不启用 `TEAMMEM` 功能的会话，此开销完全避免。
- 编译结果缓存到模块级变量 `compiledRules`，后续调用零额外成本。

### 3.4 脱敏替换的精细控制

```typescript
content = content.replace(re, (match, g1) =>
  typeof g1 === 'string' ? match.replace(g1, '[REDACTED]') : '[REDACTED]',
)
```

**为什么优先替换捕获组？**

许多规则在 Secret 值周围包含了边界字符（如引号、空格、反引号、分号）以确保高置信度。例如：

```
"ghp_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
```

如果替换整个匹配，边界引号也会被删除，导致 JSON/代码格式被破坏。通过仅替换第一个捕获组 `g1`，可以保留边界字符：

```
"[REDACTED]"
```

对于无捕获组的规则（如 `private-key`），则回退到替换整个匹配。

---

## 关键代码路径与文件引用

### 4.1 模块内部结构

```
src/services/teamMemorySync/secretScanner.ts
├── 类型定义 (SecretRule, SecretMatch)
├── SECRET_RULES 常量数组 (28+ 条规则)
├── getCompiledRules() 懒加载编译器
├── ruleIdToLabel() 标签生成器
├── scanForSecrets() 核心扫描入口
├── getSecretLabel() 外部标签查询入口
└── redactSecrets() 内容脱敏入口
```

### 4.2 消费者路径

#### 4.2.1 工具层写入拦截

**文件**：`src/services/teamMemorySync/teamMemSecretGuard.ts`  
**调用点**：`checkTeamMemSecrets()` 内部

```typescript
const { scanForSecrets } = require('./secretScanner.js')
const matches = scanForSecrets(content)
```

在 `FileWriteTool` / `FileEditTool` 的 `validateInput` 阶段被调用，用于阻止 Secrets 写入团队记忆文件。

#### 4.2.2 同步层上传拦截

**文件**：`src/services/teamMemorySync/index.ts`  
**调用点**：`readLocalTeamMemory()`，第 599 行附近

```typescript
const secretMatches = scanForSecrets(content)
if (secretMatches.length > 0) {
  skippedSecrets.push({ path: relPath, ruleId: firstMatch.ruleId, label: firstMatch.label })
  return // 跳过该文件，不加入上传 payload
}
```

在推送前遍历本地团队记忆目录时，对每个文件内容进行扫描。若命中，则将该文件排除在 PUT body 之外，并记录到 `skippedSecrets` 数组中用于后续遥测和用户提示。

### 4.3 规则引用示例

以下展示部分规则在源码中的精确位置（行号基于当前版本）：

| 规则 ID | 行号 | 说明 |
|---------|------|------|
| `aws-access-token` | 51-53 | `\b((?:A3T[A-Z0-9]\|AKIA\|ASIA\|ABIA\|ACCA)[A-Z2-7]{16})\b` |
| `anthropic-api-key` | 74-76 | 使用 `ANT_KEY_PFX` 运行时组装 |
| `openai-api-key` | 83-85 | 支持 proj/svcacct/admin 及旧版 sk- 格式 |
| `github-pat` | 95-97 | `ghp_[0-9a-zA-Z]{36}` |
| `private-key` | 219-223 | PEM 私钥块，带 `i` 标志 |

---

## 依赖与外部交互

### 5.1 内部依赖

| 模块 | 符号 | 用途 |
|------|------|------|
| `../../utils/stringUtils.js` | `capitalize` | 将规则 ID 分段首字母大写 |

### 5.2 外部依赖

无直接 npm 依赖。正则引擎完全依赖 JavaScript 原生 `RegExp`。

### 5.3 与 gitleaks 的关系

规则源码直接改编自 gitleaks 官方 TOML 配置（MIT 许可证）：
- 参考配置：https://github.com/gitleaks/gitleaks/blob/master/config/gitleaks.toml
- 本模块仅提取了其中**具有高置信度前缀/后缀**的规则，未包含泛化关键词上下文规则（如 `password = "..."` 这类高误报模式）。

---

## 风险、边界与改进建议

### 6.1 风险

| 风险 | 说明 | 缓解措施 |
|------|------|----------|
| 规则库滞后 | gitleaks 社区持续更新规则，本模块的 28+ 条规则可能遗漏新型凭证格式 | 当前规则覆盖主流厂商，且 Anthropic 自有密钥规则已内置 |
| JS 与 Go 正则差异 | 部分复杂边界模式在 JS 中行为可能略有差异 | 所有规则均经过显式适配（移除 `(?i)`、使用字符类等） |
| 性能瓶颈 | 对超大文件（如 >1MB）进行 28+ 条正则扫描可能较慢 | 同步层在扫描前已有 250KB 文件大小截断；工具层扫描的是单条工具输入内容 |
| 误报导致用户困扰 | 高置信度规则仍可能有少量误报（如随机字符串恰好匹配 AWS Key ID 格式） | 错误信息明确提示用户检查并手动确认 |
| `redactSecrets` 可能破坏格式 | 对于无捕获组的规则，替换整个匹配会删除边界字符 | `private-key` 等规则替换整个 PEM 块是预期行为 |

### 6.2 边界情况

1. **空字符串**：`scanForSecrets('')` 返回空数组，正常通过。
2. **同一规则多次命中**：仅记录一次，避免 `SkippedSecretFile` 数组膨胀。
3. **多个不同规则命中**：返回所有触发的规则标签（去重后）。
4. **大小写敏感规则**：大部分规则默认大小写敏感（如 `AKIA` 必须大写），少数使用 `flags: 'i'`（如 `slack-app-token`、`private-key`）。
5. **Unicode 内容**：JS `RegExp.test` 对 Unicode 字符按 UTF-16 码元处理，不影响 ASCII 前缀模式的匹配正确性。

### 6.3 改进建议

1. **定期同步 gitleaks 规则**
   - 建议建立自动化流程（如季度检查），对比 gitleaks 最新配置，补充新兴服务（如新的 LLM 提供商、云厂商）的 Token 规则。

2. **引入规则置信度分级**
   - 当前所有规则一视同仁。可考虑引入 `confidence: 'high' | 'medium'` 分级，对 medium 规则仅警告不阻止，减少误报影响。

3. **优化大文件扫描性能**
   - 对于超过一定阈值的内容，可采用分段扫描或采样扫描策略，避免对超大团队记忆文件进行全量正则匹配。

4. **增强 `redactSecrets` 的可观测性**
   - 当前 `redactSecrets` 无返回值指示发生了多少次替换。可考虑返回 `{ redactedContent: string, replacedCount: number }`，方便调用方记录脱敏操作。

5. **支持规则热更新**
   - 将 `SECRET_RULES` 提取为外部 JSON/TOML 配置文件，允许企业用户或安全团队自定义规则，而无需修改源码。

6. **补充单元测试**
   - 当前未发现针对 `secretScanner.ts` 的独立测试文件。建议为每条规则补充至少一个正向匹配和一个负向不匹配用例，确保未来修改规则时不会引入回归。
