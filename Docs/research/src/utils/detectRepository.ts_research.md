# Research: src/utils/detectRepository.ts

## 场景与职责

该模块负责从当前工作目录的 Git 仓库中解析出远程仓库信息（host、owner、name）。它是桥接（bridge）、teleport、代码审查、GitHub 路径映射等功能的底层依赖。设计目标是在不依赖外部 API 的情况下，本地、快速、准确地识别用户正在操作的仓库。

## 功能点目的

1. **检测当前仓库（GitHub.com 限定）(`detectCurrentRepository`)**
   - 返回 `owner/name` 字符串，但仅当 host 为 `github.com` 时有效。
   - 用于大量下游消费者（如 GitHub URL 构造、远程会话预检查）保证兼容性。

2. **检测当前仓库（含 Host）(`detectCurrentRepositoryWithHost`)**
   - 返回完整的 `{ host, owner, name }`，支持 GitHub Enterprise（GHE）。
   - 按 `cwd` 缓存结果，避免重复执行 `git remote`。

3. **同步获取缓存仓库 (`getCachedRepository`)**
   - 在缓存已预热的前提下，同步返回 `owner/name`。
   - 若缓存未命中或 host 不是 `github.com`，返回 `null`。

4. **解析 Git Remote URL (`parseGitRemote`)**
   - 支持多种格式：
     - SSH: `git@host:owner/repo.git`
     - HTTPS: `https://host/owner/repo.git`
     - SSH URL scheme: `ssh://git@host/owner/repo.git`
     - Git protocol: `git://host/owner/repo.git`
     - 无 `.git` 后缀的 HTTPS URL
   - 对 HTTPS 保留端口号（如 `host:8443`），对 SSH/git 协议则去掉端口（因为 SSH 端口不可用于构造 Web URL）。
   - 使用 `looksLikeRealHostname` 过滤 SSH config 别名（如 `github.com-work` 的 TLD 含连字符，会被排除）。

5. **解析 GitHub 仓库简写 (`parseGitHubRepository`)**
   - 接受完整 URL 或纯 `owner/repo` 字符串。
   - 仅返回 `github.com` 的结果，GHE 返回 `null`。

## 具体技术实现

- **缓存机制**：`repositoryWithHostCache` 是 `Map<string, ParsedRepository | null>`，key 为 `getCwd()` 返回值。
- **清空缓存**：`clearRepositoryCaches()` 暴露给 `src/commands/clear/caches.ts` 使用。
- **正则解析**：
  - SSH: `/^git@([^:]+):([^/]+)\/([^/]+?)(?:\.git)?$/`
  - URL: `/^(https?|ssh|git):\/\/(?:[^@]+@)?([^/:]+(?::\d+)?)\/([^/]+)\/([^/]+?)(?:\.git)?$/`
- **主机名校验**：`looksLikeRealHostname` 要求主机名包含 `.`，且最后一个 segment 必须纯字母（排除 `github.com-work` 这类 SSH 别名）。
- **错误处理**：`getRemoteUrl()` 失败或返回空时，缓存 `null` 并返回 `null`，避免后续重复报错。

## 关键代码路径与文件引用

- 当前文件：`src/utils/detectRepository.ts`
- 被调用方（部分）：
  - `src/bridge/createSession.ts` / `src/bridge/bridgeMain.ts`
  - `src/utils/teleport.tsx` / `src/utils/teleport/api.ts`
  - `src/commands/review/reviewRemote.ts`
  - `src/utils/githubRepoPathMapping.ts`
  - `src/utils/git.ts`
  - `src/utils/background/remote/preconditions.ts`
  - `src/skills/bundled/scheduleRemoteAgents.ts`
- 依赖：
  - `src/utils/cwd.js` → `getCwd`
  - `src/utils/debug.js` → `logForDebugging`
  - `src/utils/git.js` → `getRemoteUrl`

## 依赖与外部交互

| 依赖 | 说明 |
|------|------|
| `src/utils/git.js` | 执行 `git remote get-url origin` 或等效命令获取远程 URL |
| 无外部网络请求 | 纯本地 Git 解析，零网络依赖 |

## 风险、边界与改进建议

- **风险**：`getRemoteUrl` 依赖本地 Git 配置，若用户未设置 origin remote 或使用了非标准 remote 名称，则检测失败。
- **边界**：SSH 别名过滤 heuristic（`looksLikeRealHostname`）可能误杀某些内部域名（如纯数字 TLD 或含连字符的合法内部域名）。
- **边界**：缓存以 `cwd` 为 key，若用户在会话中 `cd` 到子目录，会触发重新检测；但子目录通常仍在同一仓库，重新检测是冗余的。
- **改进建议**：
  1. 考虑向上遍历目录树查找 `.git` 目录，以子目录也能命中同一仓库缓存。
  2. 增加对 `git remote` 多 remote 场景的支持（目前只取 `getRemoteUrl` 的默认结果，通常是 origin）。
  3. `looksLikeRealHostname` 可补充对已知内部 TLD 白名单的支持，减少误过滤。
