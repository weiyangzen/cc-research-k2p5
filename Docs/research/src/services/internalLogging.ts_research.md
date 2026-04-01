# internalLogging.ts 深度研究文档

## 场景与职责

`internalLogging.ts` 是 Claude Code CLI 的**内部日志记录服务**，专门为 Anthropic 内部员工（`USER_TYPE === 'ant'`）提供增强的日志记录能力。该模块主要用于收集容器和 Kubernetes 环境的运行时信息，用于内部调试和运维分析。

### 核心场景

1. **容器环境识别**：获取当前运行的容器 ID 和 Kubernetes 命名空间
2. **权限上下文记录**：在特定时刻记录工具权限上下文
3. **内部调试支持**：为内部员工提供额外的诊断信息

### 职责边界

- **仅限内部使用**：所有功能都受 `USER_TYPE !== 'ant'` 检查保护
- 不处理用户级日志记录（由 `log.ts` 处理）
- 不处理分析事件（由 `analytics/index.ts` 处理）
- 仅用于诊断和调试，不包含业务逻辑

---

## 功能点目的

### 1. Kubernetes 命名空间检测 (`getKubernetesNamespace`)

**目的**：识别当前运行环境是否为 Kubernetes 集群，以及所在的命名空间。

**检测方法**：
- 读取 `/var/run/secrets/kubernetes.io/serviceaccount/namespace` 文件
- 该文件由 Kubernetes 自动挂载到 Pod 中

**返回值**：
- `null`：非内部员工（本地开发）
- `"default"`：默认命名空间的 devbox
- `"ts"`：ts 命名空间的 devbox
- `"namespace not found"`：文件读取失败

### 2. 容器 ID 检测 (`getContainerId`)

**目的**：获取当前容器的唯一标识符，用于日志关联和调试。

**检测方法**：
- 读取 `/proc/self/mountinfo` 文件
- 使用正则匹配 Docker 或 containerd/CRI-O 的容器 ID

**支持的容器运行时**：
- Docker：`/docker/containers/[64-char-hex]`
- Containerd/CRI-O：`/sandboxes/[64-char-hex]`

**返回值**：
- `null`：非内部员工
- 64 字符十六进制容器 ID
- `"container ID not found"`：文件读取失败
- `"container ID not found in mountinfo"`：未在 mountinfo 中找到

### 3. 权限上下文日志 (`logPermissionContextForAnts`)

**目的**：在会话关键节点记录工具权限上下文，用于内部审计和调试。

**记录时机** (`moment` 参数)：
- `'summary'`：会话摘要阶段
- `'initialization'`：初始化阶段

**记录内容**：
- 当前时刻（summary/initialization）
- Kubernetes 命名空间
- 工具权限上下文（序列化 JSON）
- 容器 ID

---

## 具体技术实现

### 关键流程

#### Kubernetes 命名空间检测

```
getKubernetesNamespace()
    ├── 检查 USER_TYPE === 'ant'
    ├── 尝试读取 /var/run/secrets/kubernetes.io/serviceaccount/namespace
    ├── 成功：返回 trimmed 内容
    └── 失败：返回 'namespace not found'
```

#### 容器 ID 检测

```
getContainerId()
    ├── 检查 USER_TYPE === 'ant'
    ├── 读取 /proc/self/mountinfo
    ├── 按行分割
    ├── 遍历每行匹配正则：/(?:\/docker\/containers\/|\/sandboxes\/)([0-9a-f]{64})/
    ├── 匹配成功：返回 64 字符容器 ID
    └── 匹配失败：返回错误信息
```

#### 权限上下文日志记录

```
logPermissionContextForAnts(toolPermissionContext, moment)
    ├── 检查 USER_TYPE === 'ant'
    ├── 异步获取 Kubernetes 命名空间
    ├── 异步获取容器 ID
    ├── 序列化 toolPermissionContext
    └── 发送分析事件：tengu_internal_record_permission_context
```

### 数据结构

```typescript
// Kubernetes 命名空间（memoized）
const getKubernetesNamespace = memoize(
  async (): Promise<string | null> => {...}
)

// 容器 ID（memoized，导出）
export const getContainerId = memoize(
  async (): Promise<string | null> => {...}
)

// 权限上下文日志函数
export async function logPermissionContextForAnts(
  toolPermissionContext: ToolPermissionContext | null,
  moment: 'summary' | 'initialization',
): Promise<void>
```

### 缓存机制

使用 `lodash-es/memoize` 对两个环境检测函数进行缓存：
- **目的**：避免重复读取文件系统
- **行为**：首次调用后返回缓存结果
- **限制**：进程生命周期内有效（重启后重新检测）

---

## 关键代码路径与文件引用

### 核心文件

| 文件路径 | 职责 |
|----------|------|
| `src/services/internalLogging.ts` | 内部日志服务实现 |

### 调用方文件

| 文件路径 | 用途 |
|----------|------|
| `src/services/compact/compact.ts` | 会话压缩时记录权限上下文 |
| `src/main.tsx` | 初始化时记录权限上下文 |

### 依赖文件

| 文件路径 | 用途 |
|----------|------|
| `src/Tool.ts` | `ToolPermissionContext` 类型 |
| `src/services/analytics/index.ts` | `logEvent` 分析事件 |
| `src/utils/slowOperations.ts` | `jsonStringify` 序列化 |

### 调用链

```
main.tsx / compact.ts
    ↓
logPermissionContextForAnts(context, 'initialization' | 'summary')
    ├── getKubernetesNamespace() [memoized]
    │     └── 读取 /var/run/secrets/.../namespace
    ├── getContainerId() [memoized]
    │     └── 读取 /proc/self/mountinfo
    └── logEvent('tengu_internal_record_permission_context', {...})
```

---

## 依赖与外部交互

### 外部依赖

| 依赖 | 类型 | 说明 |
|------|------|------|
| `lodash-es/memoize.js` | npm | 函数结果缓存 |
| `fs/promises` | Node.js 内置 | 文件读取 |

### 文件系统交互

| 文件路径 | 用途 | 权限要求 |
|----------|------|----------|
| `/var/run/secrets/kubernetes.io/serviceaccount/namespace` | K8s 命名空间检测 | Pod 服务账户读取权限 |
| `/proc/self/mountinfo` | 容器 ID 检测 | 进程信息读取权限 |

### 分析事件

```typescript
logEvent('tengu_internal_record_permission_context', {
  moment: 'summary' | 'initialization',
  namespace: string | null,
  toolPermissionContext: string,  // JSON 序列化
  containerId: string | null,
})
```

---

## 风险、边界与改进建议

### 已知风险

1. **环境检测失败**
   - 容器 ID 检测依赖 `/proc/self/mountinfo` 格式
   - 不同容器运行时或内核版本可能格式不同
   - 当前正则可能无法覆盖所有情况

2. **文件权限问题**
   - 在某些受限环境中可能无法读取所需文件
   -  silently 失败可能导致调试信息缺失

3. **缓存失效**
   - memoize 在进程生命周期内缓存
   - 容器热迁移或命名空间变更后不会重新检测

### 边界情况

| 场景 | 行为 |
|------|------|
| 非内部员工 | 所有函数立即返回 `null` 或不执行 |
| K8s 命名空间文件不存在 | 返回 `'namespace not found'` |
| mountinfo 文件不存在 | 返回 `'container ID not found'` |
| mountinfo 中无容器 ID | 返回 `'container ID not found in mountinfo'` |
| 权限上下文为 null | 序列化为 `"null"` 记录 |

### 改进建议

1. **支持更多容器运行时**
   - 添加对 Podman、containerd 其他配置的支持
   - 考虑使用 `/proc/self/cgroup` 作为备选检测方式

2. **增强错误处理**
   - 区分权限错误和文件不存在错误
   - 添加更详细的错误日志

3. **动态缓存刷新**
   - 添加手动刷新缓存的机制
   - 支持长时间运行进程的定期重新检测

4. **扩展记录内容**
   - 添加节点名称、Pod 名称等更多 K8s 信息
   - 记录资源限制（CPU/内存配额）

5. **通用化**
   - 考虑将部分功能开放给外部用户（可选）
   - 作为诊断信息帮助所有用户排查问题

### 安全考虑

- 所有功能严格限制为内部员工使用
- 不记录敏感信息（如权限上下文已脱敏）
- 文件路径读取限制在标准容器信息路径
- 建议定期审计记录的数据内容

### 测试要点

- 不同容器运行时的容器 ID 检测
- K8s 环境 vs 本地环境的正确识别
- 文件权限受限场景的错误处理
- memoize 缓存行为验证
- 分析事件正确发送
