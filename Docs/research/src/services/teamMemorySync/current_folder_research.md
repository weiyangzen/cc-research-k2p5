# Team Memory Sync Service 研究文档

## 1. 场景与职责

### 1.1 业务场景

Team Memory Sync Service 是 Claude Code CLI 的**团队级记忆同步服务**，用于在多个团队成员之间共享项目级记忆文件。其核心场景包括：

1. **团队协作**：允许多个团队成员访问和编辑共享的项目记忆（如 `MEMORY.md`、`CLAUDE.md` 等）
2. **跨设备同步**：同一用户在不同设备上工作时保持记忆文件一致
3. **首次启动拉取**：新成员加入项目时自动获取团队已有的共享记忆
4. **实时同步**：本地编辑后自动推送到服务器，其他成员下次拉取时获取更新

### 1.2 服务职责

| 职责 | 说明 |
|------|------|
| **Pull（拉取）** | 从服务器获取团队记忆文件并写入本地目录 |
| **Push（推送）** | 将本地修改的文件增量上传到服务器 |
| **文件监听** | 监听本地团队记忆目录的变化，触发自动推送 |
| **冲突解决** | 处理多成员同时编辑导致的 412 Precondition Failed 冲突 |
| **安全扫描** | 上传前扫描敏感信息（API Keys、Tokens 等），防止泄露 |
| **准入控制** | 仅允许 OAuth 认证用户访问，按 GitHub Repo 隔离数据 |

### 1.3 使用限制

- **认证要求**：必须使用第一方 Anthropic OAuth（`user:inference` + `user:profile` scope）
- **GitHub 限定**：仅支持有 GitHub Remote 的仓库（通过 `getGithubRepo()` 识别）
- **功能开关**：受 `TEAMMEM` build flag 和 `tengu_herring_clock` feature flag 双重控制

---

## 2. 功能点目的

### 2.1 核心功能模块

```
┌─────────────────────────────────────────────────────────────────┐
│                    Team Memory Sync Service                      │
├─────────────────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐  │
│  │   Pull 模块   │  │   Push 模块   │  │    Watcher 模块       │  │
│  │              │  │              │  │                      │  │
│  │ • fetchTeam  │  │ • readLocal  │  │ • fs.watch 监听       │  │
│  │   Memory()   │  │   TeamMemory │  │ • debounce 防抖       │  │
│  │ • writeRemote│  │ • batchDelta │  │ • 自动触发 push       │  │
│  │   Entries    │  │ • upload     │  │ • 优雅关闭 flush      │  │
│  │   ToLocal()  │  │ • 412 冲突解决│  │                      │  │
│  └──────────────┘  └──────────────┘  └──────────────────────┘  │
│  ┌──────────────┐  ┌──────────────┐                            │
│  │ SecretScanner│  │ TeamMemPaths │                            │
│  │              │  │              │                            │
│  │ • 28+ 规则    │  │ • 路径验证    │                            │
│  │ • gitleaks   │  │ • 防路径遍历  │                            │
│  │   规则集     │  │ • 符号链接检查│                            │
│  └──────────────┘  └──────────────┘                            │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 各功能点详细说明

#### 2.2.1 Pull 功能（`pullTeamMemory`）

**目的**：将服务器端的团队记忆同步到本地

**关键行为**：
- 使用 ETag（`lastKnownChecksum`）实现条件请求，避免重复下载未变更内容（304 Not Modified）
- 服务器返回 404 表示该仓库尚无团队记忆数据
- 拉取成功后更新本地 `serverChecksums` 映射，用于后续增量推送
- 写入文件前比较内容，避免不必要的磁盘写入和缓存失效

**幂等性**：多次调用不会产生副作用，ETag 机制确保效率

#### 2.2.2 Push 功能（`pushTeamMemory`）

**目的**：将本地修改同步到服务器

**关键行为**：
- **增量上传**：仅上传内容哈希（SHA-256）与服务器不一致的文件
- **批量分片**：单批次 PUT body 限制 200KB，超大增量自动分片
- **乐观锁**：使用 `If-Match` header 携带 ETag，检测并发冲突（412）
- **冲突解决**：收到 412 后，通过 `fetchTeamMemoryHashes` 获取最新校验和，重新计算增量并重试（最多 2 次）
- **本地优先**：冲突时本地版本覆盖服务器版本（避免用户编辑内容丢失）

#### 2.2.3 Watcher 功能（`startTeamMemoryWatcher`）

**目的**：自动检测文件变化并触发同步

**关键行为**：
- 使用 `fs.watch({ recursive: true })` 监听团队记忆目录
- **防抖机制**：2 秒 debounce，避免频繁写入触发多次推送
- **启动时拉取**：初始化时先执行一次 `pullTeamMemory`，确保本地与服务器一致
- **推送抑制**：遇到永久错误（如 `no_oauth`、4xx 客户端错误）时停止自动重试，防止无限循环
- **优雅关闭**：进程退出时 flush 待推送的变更

#### 2.2.4 Secret Scanner（`secretScanner.ts`）

**目的**：防止敏感凭证泄露到共享的团队记忆中

**实现细节**：
- 基于 [gitleaks](https://github.com/gitleaks/gitleaks) 的高置信度规则集
- 覆盖 28+ 种凭证类型：AWS、GCP、Azure、GitHub/GitLab Tokens、Slack Tokens、OpenAI/Anthropic API Keys 等
- **运行时组装敏感前缀**：Anthropic API Key 前缀通过 `['sk', 'ant', 'api'].join('-')` 动态构造，避免静态扫描误报
- **仅返回规则 ID**：匹配后不返回实际密钥值，仅返回规则标识（如 `github-pat`、`aws-access-token`）
- **支持脱敏**：`redactSecrets()` 函数可将匹配内容替换为 `[REDACTED]`

#### 2.2.5 路径安全（`teamMemPaths.ts`）

**目的**：防止路径遍历和符号链接逃逸攻击

**安全措施**：
| 检查项 | 实现 |
|--------|------|
| Null 字节 | 拒绝包含 `\0` 的路径 |
| URL 编码遍历 | 解码后检查 `..` 和 `/` |
| Unicode 规范化攻击 | NFKC 规范化后检查遍历模式 |
| 反斜杠 | 拒绝 Windows 风格路径分隔符 |
| 绝对路径 | 拒绝以 `/` 开头的路径 |
| 符号链接 | 使用 `realpath()` 解析最深层的现有祖先目录，验证最终路径在团队目录内 |
| 悬空符号链接 | 专门检测并拒绝（防止写入到链接目标外部） |

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 初始化流程（`startTeamMemoryWatcher`）

```
setup.ts 启动
    │
    ▼
检查 feature('TEAMMEM') ──No──► 跳过
    │ Yes
    ▼
检查 isTeamMemoryEnabled() ──No──► 跳过
    │ Yes
    ▼
检查 isTeamMemorySyncAvailable() ──No──► 跳过
    │ Yes (OAuth 认证)
    ▼
检查 getGithubRepo() ──No──► 跳过
    │ Yes
    ▼
创建 SyncState
    │
    ▼
执行初始 pullTeamMemory()
    │
    ▼
启动 fs.watch 文件监听
    │
    ▼
记录 tengu_team_mem_sync_started 事件
```

#### 3.1.2 Push 流程（含冲突解决）

```
文件变更触发
    │
    ▼
schedulePush() [2s debounce]
    │
    ▼
readLocalTeamMemory()
  • 遍历目录读取文件
  • 跳过 >250KB 文件
  • Secret Scanner 检查 ──发现敏感信息──► 跳过该文件
    │
    ▼
计算本地内容 SHA-256 哈希
    │
    ▼
与 serverChecksums 对比，生成 delta
    │
    ▼
batchDeltaByBytes() 分片（<200KB/批次）
    │
    ▼
uploadTeamMemory() 带 If-Match ETag
    │
    ├──► 200 OK ──► 更新 serverChecksums，记录成功
    │
    ├──► 412 Conflict ──► fetchTeamMemoryHashes() 刷新校验和
    │                      重新计算 delta，重试（最多 2 次）
    │
    └──► 413 Too Many Entries ──► 缓存 serverMaxEntries，下次截断
```

#### 3.1.3 Secret 扫描流程

```
文件内容
    │
    ▼
scanForSecrets(content)
    │
    ├──► 懒加载编译正则规则（28+ 条）
    │
    ├──► 逐条匹配
    │     • AWS: AKIA/ASIA...[A-Z2-7]{16}
    │     • GitHub: ghp_... / github_pat_...
    │     • OpenAI: sk-proj-... / sk-...T3BlbkFJ...
    │     • Anthropic: sk-ant-api03-... (运行时组装)
    │     • ...（共 28+ 规则）
    │
    └──► 返回 SecretMatch[]（仅 ruleId 和 label，不含匹配值）
```

### 3.2 数据结构

#### 3.2.1 SyncState（核心状态对象）

```typescript
export type SyncState = {
  /** 上次已知的服务器 ETag，用于 If-None-Match / If-Match */
  lastKnownChecksum: string | null
  
  /** 服务器各文件的 SHA-256 哈希映射（key → sha256:hex） */
  serverChecksums: Map<string, string>
  
  /** 从 413 错误中学习到的服务器条目上限 */
  serverMaxEntries: number | null
}
```

**设计原则**：
- 无模块级可变状态，每个 session/test 创建独立实例
- 通过 `createSyncState()` 工厂函数创建，确保测试隔离

#### 3.2.2 API 数据类型（Zod Schema）

```typescript
// GET /api/claude_code/team_memory 响应
TeamMemoryDataSchema = {
  organizationId: string
  repo: string
  version: number
  lastModified: string  // ISO 8601
  checksum: string      // sha256:hex
  content: {
    entries: Record<string, string>           // 文件名 → 内容
    entryChecksums?: Record<string, string>   // 文件名 → sha256:hex
  }
}

// 413 错误结构（条目过多）
TeamMemoryTooManyEntriesSchema = {
  error: {
    details: {
      error_code: 'team_memory_too_many_entries'
      max_entries: number
      received_entries: number
    }
  }
}
```

#### 3.2.3 Secret 规则结构

```typescript
type SecretRule = {
  id: string      // gitleaks 规则 ID，如 "github-pat"
  source: string  // 正则表达式源码
  flags?: string  // JS 正则标志（如 'i' 表示不区分大小写）
}

type SecretMatch = {
  ruleId: string  // 匹配的规则 ID
  label: string   // 人类可读标签，如 "GitHub PAT"
}
```

### 3.3 协议与 API

#### 3.3.1 REST API 端点

| 方法 | 端点 | 说明 |
|------|------|------|
| GET | `/api/claude_code/team_memory?repo={owner/repo}` | 获取完整团队记忆数据 |
| GET | `/api/claude_code/team_memory?repo={owner/repo}&view=hashes` | 仅获取元数据和校验和（无内容） |
| PUT | `/api/claude_code/team_memory?repo={owner/repo}` | 上传/更新条目（upsert 语义） |

#### 3.3.2 请求头

```
Authorization: Bearer {oauth_access_token}
anthropic-beta: oauth-2025-04-20
User-Agent: {claude_code_user_agent}

// Pull 条件请求
If-None-Match: "{etag}"

// Push 乐观锁
If-Match: "{etag}"
```

#### 3.3.3 状态码处理

| 状态码 | 含义 | 处理 |
|--------|------|------|
| 200 | 成功 | 更新本地状态 |
| 304 | 未修改 | 跳过写入，返回 notModified |
| 404 | 无数据 | 清空 serverChecksums |
| 412 | 前置条件失败 | 冲突检测，刷新校验和重试 |
| 413 | 请求体过大 | 解析结构化错误，学习 max_entries |

### 3.4 常量与限制

```typescript
const TEAM_MEMORY_SYNC_TIMEOUT_MS = 30_000     // 请求超时
const MAX_FILE_SIZE_BYTES = 250_000            // 单文件大小上限
const MAX_PUT_BODY_BYTES = 200_000             // PUT 请求体大小上限
const MAX_RETRIES = 3                          // 网络错误重试次数
const MAX_CONFLICT_RETRIES = 2                 // 412 冲突重试次数
const DEBOUNCE_MS = 2000                       // 文件变更防抖时间
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件结构

```
src/services/teamMemorySync/
├── index.ts              # 核心同步逻辑（Pull/Push/SyncState）
├── watcher.ts            # 文件监听和自动推送
├── types.ts              # Zod Schema 和 TypeScript 类型
├── secretScanner.ts      # 敏感信息扫描（28+ 规则）
└── teamMemSecretGuard.ts # 文件写入前的 Secret 检查入口
```

### 4.2 关键代码路径

#### 4.2.1 初始化入口

```
src/setup.ts:365-369
    │
    ▼
if (feature('TEAMMEM')) {
  void import('./services/teamMemorySync/watcher.js').then(m =>
    m.startTeamMemoryWatcher()
  )
}
```

#### 4.2.2 Pull 流程

```
src/services/teamMemorySync/index.ts:770-867
    │
    ├──► isUsingOAuth() 检查
    ├──► getGithubRepo() 获取仓库标识
    ├──► fetchTeamMemory() [line 387-410]
    │       └──► fetchTeamMemoryOnce() [line 188-306]
    │               ├──► axios.get() 带 If-None-Match
    │               ├──► TeamMemoryDataSchema.safeParse()
    │               └──► 更新 state.lastKnownChecksum
    └──► writeRemoteEntriesToLocal() [line 689-755]
            ├──► validateTeamMemKey() [src/memdir/teamMemPaths.ts:265-284]
            ├──► 内容比对（避免不必要的写入）
            └──► mkdir + writeFile
```

#### 4.2.3 Push 流程

```
src/services/teamMemorySync/index.ts:889-1146
    │
    ├──► readLocalTeamMemory() [line 567-673]
    │       ├──► 遍历目录（支持子目录）
    │       ├──► scanForSecrets() [src/services/teamMemorySync/secretScanner.ts:277-295]
    │       └──► 按字母序截断（如果超过 serverMaxEntries）
    │
    ├──► 计算本地哈希（SHA-256）
    ├──► 与 serverChecksums 对比生成 delta
    ├──► batchDeltaByBytes() 分片 [line 426-460]
    │
    └──► uploadTeamMemory() [line 462-553]
            ├──► axios.put() 带 If-Match
            ├──► 412 处理：fetchTeamMemoryHashes() 刷新
            └──► 413 处理：解析 serverMaxEntries
```

#### 4.2.4 文件写入拦截（Secret 检查）

```
src/tools/FileWriteTool/FileWriteTool.ts:153-160
    │
    ├──► checkTeamMemSecrets(fullFilePath, content)
    │       └──► src/services/teamMemorySync/teamMemSecretGuard.ts:15-44
    │               ├──► isTeamMemPath() 检查
    │               └──► scanForSecrets() 扫描
    │
    └──► 发现敏感信息 ──► 返回错误，阻止写入

src/tools/FileEditTool/FileEditTool.ts:143-147（相同逻辑）
```

#### 4.2.5 文件变更通知

```
src/utils/sessionFileAccessHooks.ts:188-206
    │
    ├──► FileEditTool / FileWriteTool 完成写入
    ├──► handleSessionFileAccess() PostToolUse hook
    ├──► isTeamMemFile() 检查
    └──► teamMemWatcher.notifyTeamMemoryWrite()
            └──► src/services/teamMemorySync/watcher.ts:314-319
                    └──► schedulePush() 触发推送
```

### 4.3 依赖的文件工具函数

```
src/memdir/teamMemPaths.ts
├── getTeamMemPath()              # 获取团队记忆目录路径
├── isTeamMemPath(filePath)       # 检查路径是否在团队目录内
├── isTeamMemFile(filePath)       # 检查是否为团队记忆文件（含启用检查）
├── validateTeamMemKey(key)       # 验证相对路径 key 安全
└── validateTeamMemWritePath()    # 验证绝对写入路径安全
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖

| 模块 | 用途 |
|------|------|
| `src/memdir/teamMemPaths.js` | 团队记忆路径管理和安全验证 |
| `src/utils/auth.js` | OAuth Token 获取和刷新 |
| `src/utils/git.js` | 获取 GitHub Repo 标识（`getGithubRepo()`） |
| `src/utils/errors.js` | Axios 错误分类（`classifyAxiosError`） |
| `src/services/analytics/index.js` | 埋点事件上报 |
| `src/utils/sessionFileAccessHooks.js` | 文件操作 Hook 注册 |
| `src/constants/oauth.js` | OAuth scope 和配置 |

### 5.2 外部依赖

| 依赖 | 用途 |
|------|------|
| `axios` | HTTP 请求（GET/PUT） |
| `zod/v4` | Schema 验证（TeamMemoryDataSchema） |
| `fs/promises` | 文件系统操作（readFile, writeFile, readdir） |
| `crypto` | SHA-256 哈希计算 |
| `fs.watch` | 文件系统事件监听 |

### 5.3 外部 API

```
Anthropic API (api.anthropic.com 或 staging/local)
    │
    └──► /api/claude_code/team_memory?repo={owner/repo}
            ├──► GET  - 获取团队记忆
            ├──► GET  - view=hashes（仅校验和）
            └──► PUT  - 更新团队记忆
```

### 5.4 调用方分析

| 调用方 | 调用点 | 说明 |
|--------|--------|------|
| `src/setup.ts` | `startTeamMemoryWatcher()` | 初始化启动 |
| `src/utils/sessionFileAccessHooks.ts` | `notifyTeamMemoryWrite()` | 文件写入后通知 |
| `src/tools/FileWriteTool/FileWriteTool.ts` | `checkTeamMemSecrets()` | 写入前安全校验 |
| `src/tools/FileEditTool/FileEditTool.ts` | `checkTeamMemSecrets()` | 编辑前安全校验 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 安全风险

| 风险 | 等级 | 说明 | 现有防护 |
|------|------|------|----------|
| 路径遍历攻击 | 低 | 恶意服务器返回 `../../../etc/passwd` 路径 | `validateTeamMemKey` 多重检查 |
| 符号链接逃逸 | 低 | 目录内符号链接指向外部敏感文件 | `realpathDeepestExisting` 解析验证 |
| 敏感信息泄露 | 中 | 用户无意将 API Key 写入团队记忆 | Secret Scanner 28+ 规则拦截 |
| OAuth Token 泄露 | 低 | Token 被记录到日志 | 日志中不打印 Token 内容 |

#### 6.1.2 功能风险

| 风险 | 说明 | 缓解措施 |
|------|------|----------|
| 冲突丢失数据 | 多人编辑同一文件，后推送者覆盖前者 | 本地优先策略，用户可重新整合 |
| 文件删除不回传 | 本地删除不会同步到服务器 | 文档说明，下次 Pull 会恢复 |
| 条目上限截断 | 超过 max_entries 后按字母序截断 | 日志警告，用户需手动合并 |
| 无限重试风暴 | 认证失效时持续推送 | `pushSuppressedReason` 抑制机制 |

### 6.2 边界情况

#### 6.2.1 已处理的边界

1. **空目录**：`pullTeamMemory` 返回 `isEmpty: true`，`serverChecksums` 被清空
2. **超大文件**：>250KB 文件被跳过，记录日志
3. **超大增量**：batchDeltaByBytes 自动分片，每片 <200KB
4. **网络中断**：MAX_RETRIES=3 次指数退避重试
5. **并发冲突**：412 检测 + 2 次冲突重试 + 校验和刷新
6. **符号链接**：多层解析和悬空链接检测
7. **Unicode 攻击**：NFKC 规范化后检查

#### 6.2.2 潜在边界问题

1. **长时间离线**：重新上线后可能有大量冲突，冲突重试可能不足以解决
2. **二进制文件**：当前按 UTF-8 文本处理，二进制文件可能损坏
3. **文件名大小写**：依赖文件系统的大小写敏感性行为
4. **特殊字符文件名**：部分特殊字符可能在不同操作系统表现不一致

### 6.3 改进建议

#### 6.3.1 高优先级

1. **增加合并策略**
   - 当前：本地优先，直接覆盖
   - 建议：对结构化内容（如 JSON/YAML）尝试自动合并

2. **优化大仓库性能**
   - 当前：全量哈希对比
   - 建议：增加 mtime 快速路径，仅当 mtime 变化时计算哈希

3. **增强冲突提示**
   - 当前：静默重试，用户无感知
   - 建议：检测到冲突时向用户展示提示，避免意外覆盖

#### 6.3.2 中优先级

4. **支持文件删除同步**
   - 当前：删除不回传
   - 建议：增加 tombstone 机制或显式删除 API

5. **增量拉取优化**
   - 当前：仅支持 ETag 级别的缓存
   - 建议：支持单文件级别的增量拉取（如果服务器支持）

6. **更丰富的 Secret 规则**
   - 当前：28+ 条规则
   - 建议：定期同步 gitleaks 最新规则，或支持配置扩展

#### 6.3.3 低优先级

7. **支持非 GitHub 仓库**
   - 当前：仅支持 GitHub
   - 建议：扩展支持 GitLab、Bitbucket 等

8. **可视化同步状态**
   - 当前：仅日志输出
   - 建议：CLI 状态栏显示同步状态（类似 Git 分支）

9. **选择性同步**
   - 当前：全量同步
   - 建议：支持 `.team_memory_ignore` 文件排除特定文件

### 6.4 测试建议

当前未发现针对 teamMemorySync 的单元测试文件。建议补充：

1. **单元测试**
   - `secretScanner.ts`：各规则匹配/不匹配用例
   - `teamMemPaths.ts`：路径遍历攻击用例
   - `index.ts`：SyncState 状态机转换

2. **集成测试**
   - Mock 服务器 API，测试完整 Pull-Push 流程
   - 412 冲突场景模拟
   - 网络错误重试验证

3. **E2E 测试**
   - 多客户端并发编辑场景
   - 大文件（>250KB）处理
   - Secret 拦截验证

---

## 7. 附录

### 7.1 埋点事件

| 事件名 | 触发时机 |
|--------|----------|
| `tengu_team_mem_sync_started` | Watcher 启动时 |
| `tengu_team_mem_sync_pull` | Pull 完成（成功/失败） |
| `tengu_team_mem_sync_push` | Push 完成（成功/失败/冲突） |
| `tengu_team_mem_push_suppressed` | 推送被永久抑制 |
| `tengu_team_mem_secret_skipped` | 文件因含敏感信息被跳过 |
| `tengu_team_mem_entries_capped` | 条目被截断到 max_entries |
| `tengu_team_mem_accessed` | 访问团队记忆文件 |
| `tengu_team_mem_file_read/edit/write` | 具体文件操作 |

### 7.2 相关 PR/Issue 引用

代码注释中引用的内部 PR：
- `anthropic/anthropic#250711` - 团队记忆 API 初始设计
- `anthropic/anthropic#283027` - entryChecksums 支持
- `anthropic/anthropic#293258` - 结构化 413 错误（max_entries）
- `PSR M22174` - Secret Scanner 安全需求
- `PSR M22186` - 符号链接逃逸防护
- `PSR M22187` - Unicode 规范化攻击防护
