# ResumeTask.tsx 深度研究文档

## 场景与职责

`ResumeTask.tsx` 是 Claude Code CLI 中用于**恢复远程会话**的核心 UI 组件。它允许用户浏览、搜索并选择之前创建的 Claude Code 远程会话来恢复工作。该组件与 Teleport 功能紧密集成，支持按当前仓库过滤会话，并处理各种错误状态（认证、网络等）。

### 核心职责
1. **会话列表加载**: 从 Sessions API 获取用户的 Claude Code 会话列表
2. **仓库感知过滤**: 自动检测当前 Git 仓库并过滤相关会话
3. **错误状态处理**: 处理网络、认证、API 等各种错误场景
4. **会话选择**: 提供交互式列表供用户选择要恢复的会话
5. **错误恢复流程**: 集成 TeleportError 组件处理前置条件错误

---

## 功能点目的

### 1. 会话发现与展示
- **目的**: 帮助用户快速找到之前的 Claude Code 会话
- **功能**:
  - 按更新时间排序（最新的在前）
  - 显示会话标题和相对时间
  - 支持滚动浏览大量会话

### 2. 仓库上下文感知
- **目的**: 优先展示与当前工作目录相关的会话
- **逻辑**:
  - 自动检测当前 Git 仓库
  - 过滤显示与当前仓库匹配的会话
  - 在标题中显示当前仓库名称

### 3. 错误处理与恢复
- **目的**: 优雅处理各种故障场景
- **错误类型**:
  - `network`: 网络连接问题
  - `auth`: 认证/授权问题
  - `api`: API 服务端错误
  - `other`: 其他未知错误

### 4. Teleport 前置条件检查
- **目的**: 确保满足 Teleport 功能的前提条件
- **检查项**:
  - 是否需要 Claude.ai 登录
  - Git 工作区是否干净（需要 stash）

---

## 具体技术实现

### 关键类型定义

```typescript
// Props 定义
interface Props {
  onSelect: (session: CodeSession) => void;  // 选择会话回调
  onCancel: () => void;                      // 取消回调
  isEmbedded?: boolean;                      // 是否嵌入模式（影响布局）
}

// 错误类型
type LoadErrorType = 'network' | 'auth' | 'api' | 'other';

// 会话类型（来自 api.ts）
interface CodeSession {
  id: string;
  title: string;
  description: string;
  status: 'idle' | 'working' | 'waiting' | 'completed' | 'archived' | 'cancelled' | 'rejected';
  repo: {
    name: string;
    owner: { login: string };
    default_branch?: string;
  } | null;
  turns: string[];
  created_at: string;
  updated_at: string;
}
```

### 核心实现逻辑

#### 1. 主组件状态管理
```typescript
export function ResumeTask({ onSelect, onCancel, isEmbedded = false }: Props) {
  const { rows } = useTerminalSize();
  
  // 核心状态
  const [sessions, setSessions] = useState<CodeSession[]>([]);
  const [currentRepo, setCurrentRepo] = useState<string | null>(null);
  const [loading, setLoading] = useState(true);
  const [loadErrorType, setLoadErrorType] = useState<LoadErrorType | null>(null);
  const [retrying, setRetrying] = useState(false);
  const [hasCompletedTeleportErrorFlow, setHasCompletedTeleportErrorFlow] = useState(false);
  const [focusedIndex, setFocusedIndex] = useState(1);

  // 加载会话数据
  const loadSessions = useCallback(async () => {
    try {
      setLoading(true);
      setLoadErrorType(null);

      // 1. 检测当前仓库
      const detectedRepo = await detectCurrentRepository();
      setCurrentRepo(detectedRepo);
      
      // 2. 获取所有会话
      const codeSessions = await fetchCodeSessionsFromSessionsAPI();

      // 3. 按当前仓库过滤
      let filteredSessions = codeSessions;
      if (detectedRepo) {
        filteredSessions = codeSessions.filter(session => {
          if (!session.repo) return false;
          const sessionRepo = `${session.repo.owner.login}/${session.repo.name}`;
          return sessionRepo === detectedRepo;
        });
      }

      // 4. 按更新时间排序（最新的在前）
      const sortedSessions = [...filteredSessions].sort((a, b) => {
        return new Date(b.updated_at).getTime() - new Date(a.updated_at).getTime();
      });
      
      setSessions(sortedSessions);
    } catch (err) {
      const errorMessage = err instanceof Error ? err.message : String(err);
      setLoadErrorType(determineErrorType(errorMessage));
    } finally {
      setLoading(false);
      setRetrying(false);
    }
  }, []);

  // 错误处理键盘快捷键
  useInput((input, key) => {
    if (key.ctrl && input === 'c') {
      onCancel();
      return;
    }
    if (key.ctrl && input === 'r' && loadErrorType) {
      handleRetry();
      return;
    }
    if (loadErrorType !== null && key.return) {
      onCancel(); // 错误状态下按 Enter 继续常规流程
      return;
    }
  });

  // 渲染逻辑...
}
```

#### 2. 错误类型判断逻辑
```typescript
function determineErrorType(errorMessage: string): LoadErrorType {
  const message = errorMessage.toLowerCase();
  
  // 网络错误
  if (message.includes('fetch') || message.includes('network') || message.includes('timeout')) {
    return 'network';
  }
  
  // 认证错误
  if (message.includes('auth') || message.includes('token') || 
      message.includes('permission') || message.includes('oauth') ||
      message.includes('not authenticated') || message.includes('/login') ||
      message.includes('console account') || message.includes('403')) {
    return 'auth';
  }
  
  // API 错误
  if (message.includes('api') || message.includes('rate limit') ||
      message.includes('500') || message.includes('529')) {
    return 'api';
  }
  
  return 'other';
}
```

#### 3. 错误场景特定引导
```typescript
function renderErrorSpecificGuidance(errorType: LoadErrorType): React.ReactNode {
  switch (errorType) {
    case 'network':
      return (
        <Box marginY={1} flexDirection="column">
          <Text dimColor>Check your internet connection</Text>
        </Box>
      );
    case 'auth':
      return (
        <Box marginY={1} flexDirection="column">
          <Text dimColor>Teleport requires a Claude account</Text>
          <Text dimColor>
            Run <Text bold>/login</Text> and select "Claude account with subscription"
          </Text>
        </Box>
      );
    case 'api':
      return (
        <Box marginY={1} flexDirection="column">
          <Text dimColor>Sorry, Claude encountered an error</Text>
        </Box>
      );
    case 'other':
      return (
        <Box marginY={1} flexDirection="row">
          <Text dimColor>Sorry, Claude Code encountered an error</Text>
        </Box>
      );
  }
}
```

### 数据结构

#### 会话元数据处理
```typescript
// 添加格式化后的时间字符串
const sessionMetadata = sessions.map(session => ({
  ...session,
  timeString: formatRelativeTime(new Date(session.updated_at))
}));

// 计算时间列宽度
const maxTimeStringLength = Math.max(
  UPDATED_STRING.length, 
  ...sessionMetadata.map(meta => meta.timeString.length)
);

// 构造选项列表
const options = sessionMetadata.map(({ timeString, title, id }) => {
  const paddedTime = timeString.padEnd(maxTimeStringLength, ' ');
  return {
    label: `${paddedTime}  ${title}`,
    value: id
  };
});
```

#### 布局计算
```typescript
// 布局开销计算
const layoutOverhead = 7; // padding(2) + title(1) + marginY(2) + header(1) + footer(1)

// 根据终端高度和模式计算可见选项数
const maxVisibleOptions = Math.max(
  1, 
  isEmbedded 
    ? Math.min(sessions.length, 5, rows - 6 - layoutOverhead)
    : Math.min(sessions.length, rows - 1 - layoutOverhead)
);

const maxHeight = maxVisibleOptions + layoutOverhead;
```

---

## 关键代码路径与文件引用

### 直接依赖

| 文件路径 | 用途 |
|---------|------|
| `src/hooks/useTerminalSize.ts` | `useTerminalSize()` - 获取终端尺寸 |
| `src/utils/teleport/api.ts` | `CodeSession`, `fetchCodeSessionsFromSessionsAPI()` - 会话类型和 API |
| `src/utils/detectRepository.ts` | `detectCurrentRepository()` - 检测当前 Git 仓库 |
| `src/utils/format.ts` | `formatRelativeTime()` - 格式化相对时间 |
| `src/utils/debug.ts` | `logForDebugging()` - 调试日志 |
| `src/ink.js` | `Box`, `Text`, `useInput` - Ink UI 组件 |
| `src/keybindings/useKeybinding.ts` | `useKeybinding()` - 键盘快捷键绑定 |
| `src/keybindings/useShortcutDisplay.ts` | `useShortcutDisplay()` - 快捷键显示 |
| `src/components/CustomSelect/index.ts` | `Select` - 选择组件 |
| `src/components/Spinner.ts` | `Spinner` - 加载动画 |
| `src/components/TeleportError.tsx` | `TeleportError` - Teleport 错误处理 |

### 调用关系

```
ResumeTask.tsx
├── imports
│   ├── useTerminalSize.ts → useTerminalSize()
│   ├── api.ts → CodeSession, fetchCodeSessionsFromSessionsAPI()
│   ├── detectRepository.ts → detectCurrentRepository()
│   ├── format.ts → formatRelativeTime()
│   ├── useKeybinding.ts → useKeybinding()
│   ├── CustomSelect → Select
│   ├── Spinner.tsx → Spinner
│   └── TeleportError.tsx → TeleportError
│
├── internal functions
│   ├── loadSessions()        // 加载会话数据
│   ├── determineErrorType()  // 错误类型判断
│   └── renderErrorSpecificGuidance() // 错误引导渲染
│
└── API calls
    └── GET /v1/sessions (via fetchCodeSessionsFromSessionsAPI)
```

### 网络请求

| 端点 | 方法 | 用途 |
|-----|------|------|
| `/v1/sessions` | GET | 获取用户会话列表 |

### 重试机制
```typescript
// api.ts 中的重试配置
const TELEPORT_RETRY_DELAYS = [2000, 4000, 8000, 16000]; // 4 次重试，指数退避
const MAX_TELEPORT_RETRIES = TELEPORT_RETRY_DELAYS.length;
```

---

## 依赖与外部交互

### 1. Sessions API 认证
```typescript
// 请求构造
const { accessToken, orgUUID } = await prepareApiRequest();

const headers = {
  Authorization: `Bearer ${accessToken}`,
  'Content-Type': 'application/json',
  'anthropic-version': '2023-06-01',
  'anthropic-beta': 'ccr-byoc-2025-07-29',
  'x-organization-uuid': orgUUID,
};
```

### 2. 仓库检测
```typescript
// src/utils/detectRepository.ts
export async function detectCurrentRepository(): Promise<string | null> {
  const result = await detectCurrentRepositoryWithHost();
  if (!result) return null;
  // 仅返回 github.com 仓库
  if (result.host !== 'github.com') return null;
  return `${result.owner}/${result.name}`;
}
```

### 3. Teleport 前置条件检查
```typescript
// src/components/TeleportError.tsx
export async function getTeleportErrors(): Promise<Set<TeleportLocalErrorType>> {
  const errors = new Set<TeleportLocalErrorType>();
  const [needsLogin, isGitClean] = await Promise.all([
    checkNeedsClaudeAiLogin(),
    checkIsGitClean()
  ]);
  
  if (needsLogin) errors.add('needsLogin');
  if (!isGitClean) errors.add('needsGitStash');
  
  return errors;
}
```

### 4. 键盘快捷键
```typescript
// 取消快捷键
useKeybinding('confirm:no', onCancel, { context: 'Confirmation' });

// 原始输入处理（用于 Ctrl+R 重试）
useInput((input, key) => {
  if (key.ctrl && input === 'r' && loadErrorType) {
    handleRetry();
  }
});
```

---

## 风险、边界与改进建议

### 已知风险

#### 1. 会话列表加载性能
- **风险**: 用户拥有大量会话时，排序和过滤可能阻塞 UI
- **当前处理**: 数据量通常不大，同步处理可接受
- **建议**: 虚拟滚动处理大量会话

#### 2. 仓库检测失败
- **风险**: 非 Git 仓库或 Git 命令失败时无法过滤
- **当前行为**: 显示所有会话
- **建议**: 添加手动仓库选择功能

#### 3. 时间格式化国际化
- **风险**: `formatRelativeTime` 使用固定英文格式
- **影响**: 非英语用户体验不佳

#### 4. 会话状态同步延迟
- **风险**: API 返回的会话状态可能有延迟
- **影响**: 用户可能尝试恢复已归档的会话

### 边界情况

| 场景 | 行为 |
|-----|------|
| 无会话 | 显示 "No Claude Code sessions found" |
| 当前仓库无会话 | 显示 "No sessions found for {repo}" |
| 网络错误 | 显示网络错误提示，支持 Ctrl+R 重试 |
| 认证错误 | 提示运行 /login |
| 终端高度不足 | 动态调整可见选项数 |
| 会话标题为空 | API 返回 "Untitled" |

### 改进建议

#### 1. 添加会话搜索/过滤
```typescript
// 建议: 添加搜索状态
const [searchQuery, setSearchQuery] = useState('');

const filteredSessions = sessions.filter(session => 
  session.title.toLowerCase().includes(searchQuery.toLowerCase())
);
```

#### 2. 会话预览
- **建议**: 选中会话时显示预览（最后几条消息）
- **实现**: 添加预览面板或悬浮提示

#### 3. 批量操作
- **建议**: 支持多选删除或归档会话
- **实现**: 添加多选模式和操作菜单

#### 4. 刷新机制
- **建议**: 添加定时刷新或下拉刷新
- **当前**: 仅在组件挂载时加载一次

```typescript
// 建议: 定时刷新
useEffect(() => {
  const interval = setInterval(loadSessions, 60000); // 每分钟刷新
  return () => clearInterval(interval);
}, [loadSessions]);
```

#### 5. 离线支持
- **建议**: 缓存会话列表，离线时可查看
- **实现**: 使用本地存储缓存

#### 6. 会话固定
- **建议**: 允许用户固定常用会话到顶部
- **实现**: 添加 pinned 字段到会话元数据

#### 7. 分支信息显示
```typescript
// TODO: 当前代码中有注释
// TODO: include branch name when API returns it
```

---

## 测试要点

1. **单元测试**:
   - `determineErrorType()` 的各种错误消息匹配
   - 会话排序逻辑
   - 仓库过滤逻辑

2. **集成测试**:
   - API 成功/失败场景
   - TeleportError 流程集成

3. **边界测试**:
   - 空会话列表
   - 大量会话性能
   - 各种终端尺寸

4. **E2E 测试**:
   - 完整会话选择流程
   - 错误恢复流程
   - 键盘快捷键操作
