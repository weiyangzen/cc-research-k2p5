# RemoteTriggerTool 研究文档

> **研究范围**: `src/tools/RemoteTriggerTool/`  
> **研究执行器**: kimi (k2p5)  
> **生成时间**: 2026-04-01

---

## 1. 场景与职责

### 1.1 核心定位

`RemoteTriggerTool` 是 Claude Code CLI 中用于**管理远程定时触发器（Remote Triggers）** 的专用工具。它允许用户通过 Claude.ai 的 CCR (Claude Code Remote) API 来创建、查询、更新和手动执行远程代理任务。

### 1.2 业务场景

| 场景 | 说明 |
|------|------|
| **定时任务调度** | 用户需要设置周期性执行的远程 Claude Code 会话（如每小时检查代码、每日生成报告） |
| **远程代理管理** | 在 Anthropic 云基础设施中运行的隔离代理环境，与本地机器完全分离 |
| **MCP 连接器集成** | 远程代理可以连接用户配置的 MCP 服务器（如 Datadog、Slack 等） |
| **自动化工作流** | 通过 cron 表达式触发预定义的自动化任务 |

### 1.3 与相关功能的关系

```
┌─────────────────────────────────────────────────────────────────┐
│                     用户交互层 (/schedule)                        │
│              src/skills/bundled/scheduleRemoteAgents.ts          │
├─────────────────────────────────────────────────────────────────┤
│                     RemoteTriggerTool                            │
│         src/tools/RemoteTriggerTool/RemoteTriggerTool.ts         │
├─────────────────────────────────────────────────────────────────┤
│                     CCR API (Anthropic Cloud)                    │
│              /v1/code/triggers (Remote Trigger API)              │
└─────────────────────────────────────────────────────────────────┘
```

- **`/schedule` Skill**: 用户友好的交互式封装，引导用户完成触发器配置
- **Cron Tools (本地)**: `ScheduleCronTool` 系列用于本地定时任务，而 `RemoteTriggerTool` 用于云端远程任务

---

## 2. 功能点目的

### 2.1 支持的 Actions

| Action | HTTP 方法 | API 端点 | 用途 |
|--------|-----------|----------|------|
| `list` | GET | `/v1/code/triggers` | 列出所有触发器 |
| `get` | GET | `/v1/code/triggers/{trigger_id}` | 获取单个触发器详情 |
| `create` | POST | `/v1/code/triggers` | 创建新触发器 |
| `update` | POST | `/v1/code/triggers/{trigger_id}` | 部分更新触发器 |
| `run` | POST | `/v1/code/triggers/{trigger_id}/run` | 立即执行触发器 |

### 2.2 关键特性

1. **OAuth 认证内化处理**: 工具内部自动处理 OAuth Token，不暴露给 Shell 或用户
2. **延迟加载 (Deferred Loading)**: 通过 `shouldDefer: true` 实现，需要 ToolSearch 先加载
3. **并发安全**: `isConcurrencySafe: true` 允许多个远程触发操作并行执行
4. **读写分离**: `isReadOnly` 根据 action 类型动态判断（list/get 为只读）
5. **策略控制**: 受 `allow_remote_sessions` 策略和 `tengu_surreal_dali` 功能开关双重控制

---

## 3. 具体技术实现

### 3.1 输入输出 Schema

```typescript
// 输入 Schema (Zod)
{
  action: z.enum(['list', 'get', 'create', 'update', 'run']),
  trigger_id: z.string().regex(/^[\w-]+$/).optional(),  // get/update/run 必需
  body: z.record(z.string(), z.unknown()).optional(),   // create/update 必需
}

// 输出 Schema (Zod)
{
  status: z.number(),   // HTTP 状态码
  json: z.string(),     // API 返回的 JSON 字符串
}
```

### 3.2 关键流程

#### 3.2.1 工具调用流程

```
┌─────────────────┐
│   call(input)   │
└────────┬────────┘
         ▼
┌─────────────────────────┐
│ checkAndRefreshOAuth    │  ← 确保 OAuth Token 有效
└────────┬────────────────┘
         ▼
┌─────────────────────────┐
│ getClaudeAIOAuthTokens  │  ← 获取访问令牌
└────────┬────────────────┘
         ▼
┌─────────────────────────┐
│ getOrganizationUUID     │  ← 获取组织 UUID
└────────┬────────────────┘
         ▼
┌─────────────────────────┐
│ 构建请求参数 (method/url) │  ← 根据 action 分支
└────────┬────────────────┘
         ▼
┌─────────────────────────┐
│ axios.request           │  ← 发送 HTTP 请求
└────────┬────────────────┘
         ▼
┌─────────────────────────┐
│ 返回 {status, json}     │
└─────────────────────────┘
```

#### 3.2.2 Action 路由逻辑

```typescript
switch (action) {
  case 'list':
    method = 'GET'
    url = base  // /v1/code/triggers
    break
  case 'get':
    if (!trigger_id) throw new Error('get requires trigger_id')
    method = 'GET'
    url = `${base}/${trigger_id}`
    break
  case 'create':
    if (!body) throw new Error('create requires body')
    method = 'POST'
    url = base
    data = body
    break
  case 'update':
    if (!trigger_id) throw new Error('update requires trigger_id')
    if (!body) throw new Error('update requires body')
    method = 'POST'
    url = `${base}/${trigger_id}`
    data = body
    break
  case 'run':
    if (!trigger_id) throw new Error('run requires trigger_id')
    method = 'POST'
    url = `${base}/${trigger_id}/run`
    data = {}
    break
}
```

### 3.3 HTTP 请求配置

```typescript
const base = `${getOauthConfig().BASE_API_URL}/v1/code/triggers`
const headers = {
  Authorization: `Bearer ${accessToken}`,
  'Content-Type': 'application/json',
  'anthropic-version': '2023-06-01',
  'anthropic-beta': 'ccr-triggers-2026-01-30',  // TRIGGERS_BETA
  'x-organization-uuid': orgUUID,
}

// 请求参数
{
  method,           // GET | POST
  url,
  headers,
  data,             // 请求体 (create/update/run)
  timeout: 20_000,  // 20 秒超时
  signal: context.abortController.signal,  // 支持取消
  validateStatus: () => true,  // 所有状态码都视为成功，由调用方处理
}
```

### 3.4 数据结构

#### 3.4.1 Create Trigger 请求体示例

```json
{
  "name": "AGENT_NAME",
  "cron_expression": "CRON_EXPR",
  "enabled": true,
  "job_config": {
    "ccr": {
      "environment_id": "ENVIRONMENT_ID",
      "session_context": {
        "model": "claude-sonnet-4-6",
        "sources": [
          {"git_repository": {"url": "https://github.com/ORG/REPO"}}
        ],
        "allowed_tools": ["Bash", "Read", "Write", "Edit", "Glob", "Grep"]
      },
      "events": [
        {
          "data": {
            "uuid": "<lowercase v4 uuid>",
            "session_id": "",
            "type": "user",
            "parent_tool_use_id": null,
            "message": {
              "content": "PROMPT_HERE",
              "role": "user"
            }
          }
        }
      ]
    }
  },
  "mcp_connections": [
    {"connector_uuid": "uuid", "name": "server-name", "url": "https://..."}
  ]
}
```

#### 3.4.2 关键字段说明

| 字段 | 类型 | 说明 |
|------|------|------|
| `cron_expression` | string | 5 字段 cron 表达式，**最小间隔 1 小时** |
| `environment_id` | string | 远程环境 ID，决定代理运行的位置 |
| `session_context.model` | string | 默认 `claude-sonnet-4-6` |
| `session_context.sources` | array | Git 仓库源配置 |
| `events[].data.uuid` | string | 用户需自行生成的小写 v4 UUID |
| `mcp_connections` | array | 可选的 MCP 连接器配置 |

### 3.5 协议与版本

- **API 版本**: `2023-06-01` (anthropic-version header)
- **Beta 版本**: `ccr-triggers-2026-01-30` (TRIGGERS_BETA)
- **认证方式**: OAuth 2.0 Bearer Token
- **组织标识**: 通过 `x-organization-uuid` header 传递

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件

| 文件 | 职责 |
|------|------|
| `src/tools/RemoteTriggerTool/RemoteTriggerTool.ts` | 工具主实现，包含调用逻辑 |
| `src/tools/RemoteTriggerTool/prompt.ts` | 工具描述和 Prompt 模板 |
| `src/tools/RemoteTriggerTool/UI.tsx` | 工具使用和结果的 UI 渲染 |

### 4.2 依赖文件

| 文件 | 用途 |
|------|------|
| `src/Tool.ts` | `Tool` 类型定义和 `buildTool` 工厂函数 |
| `src/tools.ts` | 工具注册和组装，条件加载 RemoteTriggerTool |
| `src/constants/oauth.ts` | OAuth 配置，获取 `BASE_API_URL` |
| `src/services/oauth/client.ts` | `getOrganizationUUID()` 获取组织 UUID |
| `src/utils/auth.ts` | `checkAndRefreshOAuthTokenIfNeeded()`, `getClaudeAIOAuthTokens()` |
| `src/services/analytics/growthbook.ts` | `getFeatureValue_CACHED_MAY_BE_STALE()` 功能开关 |
| `src/services/policyLimits/index.ts` | `isPolicyAllowed('allow_remote_sessions')` 策略检查 |
| `src/utils/lazySchema.ts` | `lazySchema()` 延迟加载 Zod Schema |
| `src/utils/slowOperations.ts` | `jsonStringify()` 慢操作包装 |
| `src/utils/stringUtils.ts` | `countCharInString()` 字符计数 |
| `src/components/MessageResponse.tsx` | 消息响应 UI 组件 |

### 4.3 调用方文件

| 文件 | 用途 |
|------|------|
| `src/skills/bundled/scheduleRemoteAgents.ts` | `/schedule` Skill 实现，引导用户使用 RemoteTriggerTool |
| `src/skills/bundled/index.ts` | 注册 ScheduleRemoteAgentsSkill (条件: `AGENT_TRIGGERS_REMOTE`) |

### 4.4 代码关键路径

```
// 工具注册路径
src/tools.ts:36-38
  RemoteTriggerTool = feature('AGENT_TRIGGERS_REMOTE')
    ? require('./tools/RemoteTriggerTool/RemoteTriggerTool.js').RemoteTriggerTool
    : null

src/tools.ts:236
  ...(RemoteTriggerTool ? [RemoteTriggerTool] : [])

// Skill 注册路径
src/skills/bundled/index.ts:56-63
  if (feature('AGENT_TRIGGERS_REMOTE')) {
    const { registerScheduleRemoteAgentsSkill } = require('./scheduleRemoteAgents.js')
    registerScheduleRemoteAgentsSkill()
  }

// 工具使能检查
src/tools/RemoteTriggerTool/RemoteTriggerTool.ts:57-62
  isEnabled() {
    return (
      getFeatureValue_CACHED_MAY_BE_STALE('tengu_surreal_dali', false) &&
      isPolicyAllowed('allow_remote_sessions')
    )
  }
```

---

## 5. 依赖与外部交互

### 5.1 功能开关依赖

| 开关 | 位置 | 说明 |
|------|------|------|
| `AGENT_TRIGGERS_REMOTE` | `src/tools.ts`, `src/skills/bundled/index.ts` | 控制工具和功能是否加载 |
| `tengu_surreal_dali` | `src/services/analytics/growthbook.ts` | 控制功能是否启用 |

### 5.2 策略限制依赖

| 策略 | 位置 | 说明 |
|------|------|------|
| `allow_remote_sessions` | `src/services/policyLimits/index.ts` | 组织级策略，控制是否允许远程会话 |

### 5.3 外部 API 依赖

| API | 端点 | 说明 |
|-----|------|------|
| Claude.ai CCR API | `/v1/code/triggers` | 远程触发器管理 |
| Claude.ai CCR API | `/v1/code/triggers/{id}` | 单个触发器操作 |
| Claude.ai CCR API | `/v1/code/triggers/{id}/run` | 手动执行触发器 |

### 5.4 认证依赖

| 组件 | 函数/类型 | 说明 |
|------|-----------|------|
| OAuth Client | `getClaudeAIOAuthTokens()` | 获取访问令牌 |
| OAuth Client | `checkAndRefreshOAuthTokenIfNeeded()` | 刷新过期令牌 |
| OAuth Client | `getOrganizationUUID()` | 获取组织 UUID |

### 5.5 UI 依赖

| 组件 | 来源 | 用途 |
|------|------|------|
| `MessageResponse` | `src/components/MessageResponse.tsx` | 工具结果消息容器 |
| `Text` | `src/ink.js` | Ink 文本渲染 |
| `countCharInString` | `src/utils/stringUtils.ts` | 计算 JSON 行数 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 认证风险

| 风险 | 描述 | 缓解措施 |
|------|------|----------|
| Token 泄露 | OAuth Token 在内存中处理，但 Axios 请求可能在日志中暴露 | `validateStatus: () => true` 确保错误响应不会抛出异常 |
| 组织 UUID 缺失 | `getOrganizationUUID()` 可能返回 null | 工具调用前检查，抛出明确错误 |
| Token 过期 | 20 秒超时可能导致长时间操作失败 | 使用 `checkAndRefreshOAuthTokenIfNeeded()` 预刷新 |

#### 6.1.2 API 风险

| 风险 | 描述 | 缓解措施 |
|------|------|----------|
| Beta API 变更 | `ccr-triggers-2026-01-30` 是 Beta 版本 | 硬编码版本号，需要代码更新来升级 |
| 超时处理 | 20 秒超时对于复杂操作可能不足 | 使用 `AbortController` 支持取消，避免僵尸请求 |
| 状态码处理 | `validateStatus: () => true` 接受所有状态码 | 调用方需要自行检查 `status` 字段 |

#### 6.1.3 输入验证风险

| 风险 | 描述 | 缓解措施 |
|------|------|----------|
| `trigger_id` 格式 | 正则 `/^[\w-]+$/` 可能过于宽松 | 当前仅允许字母数字下划线和连字符 |
| `body` 类型 | `z.record(z.string(), z.unknown())` 允许任意结构 | API 服务端进行二次验证 |

### 6.2 边界情况

#### 6.2.1 功能开关边界

```typescript
// 工具加载条件 (src/tools.ts)
feature('AGENT_TRIGGERS_REMOTE')  // 编译时条件

// 工具使能条件 (RemoteTriggerTool.ts)
getFeatureValue_CACHED_MAY_BE_STALE('tengu_surreal_dali', false) &&
isPolicyAllowed('allow_remote_sessions')  // 运行时条件
```

**边界**: 即使 `AGENT_TRIGGERS_REMOTE` 为 true，如果 `tengu_surreal_dali` 或 `allow_remote_sessions` 为 false，工具会被加载但不会启用。

#### 6.2.2 认证边界

- **API Key 用户**: 不支持，必须通过 `/login` 进行 OAuth 认证
- **Claude.ai 免费用户**: 可能受 `allow_remote_sessions` 策略限制
- **Claude.ai Team/Enterprise 用户**: 完整支持

#### 6.2.3 网络边界

- **超时**: 20 秒固定超时
- **取消**: 支持通过 `AbortController` 取消
- **重试**: 当前实现无自动重试逻辑

### 6.3 改进建议

#### 6.3.1 高优先级

1. **添加重试机制**
   ```typescript
   // 建议: 对 5xx 错误和网络错误添加指数退避重试
   retry: { attempts: 3, backoff: 'exponential' }
   ```

2. **增强错误处理**
   ```typescript
   // 建议: 解析 API 错误响应，提供更友好的错误信息
   if (res.status >= 400) {
     const error = parseApiError(res.data)
     throw new ToolError(error.message, error.code)
   }
   ```

3. **添加输入验证**
   ```typescript
   // 建议: 对 body 进行更严格的结构验证
   body: z.object({
     name: z.string().max(100),
     cron_expression: z.string().regex(/^([0-9*,/-]+\s){4}[0-9*,/-]+$/),
     // ...
   })
   ```

#### 6.3.2 中优先级

4. **支持批量操作**
   - 当前 `list` 返回所有触发器，对于大量触发器可能需要分页支持

5. **添加缓存机制**
   - `list` 和 `get` 操作可以添加短期缓存（如 30 秒）减少 API 调用

6. **增强 UI 反馈**
   - 当前 UI 仅显示 HTTP 状态码和行数
   - 建议: 解析 JSON 并显示关键信息（触发器名称、下次执行时间等）

#### 6.3.3 低优先级

7. **支持删除操作**
   - 当前 API 和工具都不支持删除触发器
   - 用户必须访问 Web UI (`https://claude.ai/code/scheduled`) 进行删除

8. **添加测试覆盖**
   - 当前没有发现针对 RemoteTriggerTool 的单元测试
   - 建议添加 Mock API 测试覆盖各种场景

---

## 7. 附录

### 7.1 相关文档链接

- **API 文档**: 内部 CCR API 文档 (未公开)
- **功能开关**: GrowthBook `tengu_surreal_dali`
- **策略配置**: Policy Limits Service (`allow_remote_sessions`)

### 7.2 调试信息

```bash
# 启用调试日志
export USER_TYPE=ant
export CLAUDE_CODE_SLOW_OPERATION_THRESHOLD_MS=100

# 查看 OAuth 状态
claude /login

# 检查功能开关
claude /config  # Gates 标签页
```

### 7.3 文件哈希 (用于验证)

```
RemoteTriggerTool.ts: 161 lines
prompt.ts: 15 lines
UI.tsx: 17 lines (plus source map)
```

---

*文档结束*
