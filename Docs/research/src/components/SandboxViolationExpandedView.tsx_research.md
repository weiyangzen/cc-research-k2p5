# SandboxViolationExpandedView.tsx 深度研究文档

## 场景与职责

`SandboxViolationExpandedView.tsx` 是 Claude Code CLI 中用于**展示沙箱违规详情**的 UI 组件。当沙箱安全机制阻止了某些操作时（如文件系统访问、网络请求等），该组件会显示被阻止操作的详细信息，帮助用户了解沙箱的限制行为并调试相关问题。

### 核心职责
1. **违规信息展示**: 实时显示沙箱阻止的操作列表
2. **事件订阅**: 通过 SandboxManager 订阅违规事件
3. **历史记录**: 展示最近 10 条违规记录
4. **平台适配**: 在 Linux 平台不显示（Linux 使用 bubblewrap，机制不同）

---

## 功能点目的

### 1. 沙箱违规可视化
- **目的**: 让用户实时了解哪些操作被沙箱阻止
- **展示内容**:
  - 违规总数统计
  - 最近 10 条违规详情（时间、命令、操作）
  - 滚动更新的违规列表

### 2. 开发调试辅助
- **目的**: 帮助开发者调试沙箱配置问题
- **功能**:
  - 显示具体被阻止的命令
  - 显示违规发生的时间戳
  - 提供违规操作的上下文

### 3. 安全透明度
- **目的**: 增强用户对安全机制的信任
- **行为**: 明确告知用户沙箱正在工作并阻止潜在风险操作

---

## 具体技术实现

### 关键类型定义

```typescript
// 沙箱违规事件（来自 sandbox-adapter.ts）
interface SandboxViolationEvent {
  timestamp: Date;    // 违规发生时间
  command: string;    // 被阻止的命令
  line: string;       // 违规详情描述
}

// 违规存储接口
interface SandboxViolationStore {
  subscribe(callback: (violations: SandboxViolationEvent[]) => void): () => void;
  getTotalCount(): number;
  getViolations(): SandboxViolationEvent[];
}
```

### 核心实现逻辑

#### 1. 组件实现
```typescript
export function SandboxViolationExpandedView() {
  const [violations, setViolations] = useState<SandboxViolationEvent[]>([]);
  const [totalCount, setTotalCount] = useState(0);

  // 订阅违规事件
  useEffect(() => {
    const store = SandboxManager.getSandboxViolationStore();
    
    const unsubscribe = store.subscribe(allViolations => {
      // 只保留最近 10 条
      setViolations(allViolations.slice(-10));
      setTotalCount(store.getTotalCount());
    });
    
    return unsubscribe;
  }, []);

  // 平台检查：Linux 不显示
  if (!SandboxManager.isSandboxingEnabled() || getPlatform() === 'linux') {
    return null;
  }

  // 无违规时不显示
  if (totalCount === 0) {
    return null;
  }

  // 渲染违规列表...
}
```

#### 2. 时间格式化
```typescript
/**
 * Format a timestamp as "h:mm:ssa" (e.g., "1:30:45pm").
 * Replaces date-fns format() to avoid pulling in a 39MB dependency for one call.
 */
function formatTime(date: Date): string {
  const h = date.getHours() % 12 || 12;           // 12 小时制
  const m = String(date.getMinutes()).padStart(2, '0');
  const s = String(date.getSeconds()).padStart(2, '0');
  const ampm = date.getHours() < 12 ? 'am' : 'pm';
  return `${h}:${m}:${s}${ampm}`;
}
```

#### 3. 渲染输出
```typescript
return (
  <Box flexDirection="column" marginTop={1}>
    {/* 总数统计 */}
    <Box marginLeft={0}>
      <Text color="permission">
        ⧈ Sandbox blocked {totalCount} total {totalCount === 1 ? "operation" : "operations"}
      </Text>
    </Box>
    
    {/* 违规列表（最近 10 条） */}
    {violations.map((v, i) => (
      <Box key={`${v.timestamp.getTime()}-${i}`} paddingLeft={2}>
        <Text dimColor={true}>
          {formatTime(v.timestamp)}
          {v.command ? ` ${v.command}:` : ""}
          {" "}{v.line}
        </Text>
      </Box>
    ))}
    
    {/* 显示提示（如果有更多） */}
    {totalCount > 10 && (
      <Box paddingLeft={2}>
        <Text dimColor={true}>
          … showing last {Math.min(10, violations.length)} of {totalCount}
        </Text>
      </Box>
    )}
  </Box>
);
```

### 数据结构

#### 违规事件流
```typescript
// 来自 @anthropic-ai/sandbox-runtime
interface SandboxViolationEvent {
  timestamp: Date;
  command: string;   // 如 "Bash", "WebFetch"
  line: string;      // 如 "read /etc/passwd blocked"
}
```

#### 违规存储实现
```typescript
// src/utils/sandbox/sandbox-adapter.ts
class SandboxViolationStore {
  private violations: SandboxViolationEvent[] = [];
  private subscribers: Set<(violations: SandboxViolationEvent[]) => void> = new Set();

  addViolation(event: SandboxViolationEvent) {
    this.violations.push(event);
    this.notifySubscribers();
  }

  subscribe(callback: (violations: SandboxViolationEvent[]) => void): () => void {
    this.subscribers.add(callback);
    // 立即推送当前状态
    callback(this.violations);
    
    return () => {
      this.subscribers.delete(callback);
    };
  }

  private notifySubscribers() {
    this.subscribers.forEach(cb => cb(this.violations));
  }

  getTotalCount(): number {
    return this.violations.length;
  }
}
```

---

## 关键代码路径与文件引用

### 直接依赖

| 文件路径 | 用途 |
|---------|------|
| `src/utils/sandbox/sandbox-adapter.ts` | `SandboxManager`, `SandboxViolationEvent` - 沙箱管理器和类型 |
| `src/utils/platform.ts` | `getPlatform()` - 获取当前平台 |
| `src/ink.js` | `Box`, `Text` - Ink UI 组件 |

### 调用关系

```
SandboxViolationExpandedView.tsx
├── imports
│   ├── sandbox-adapter.ts → SandboxManager, SandboxViolationEvent
│   ├── platform.ts → getPlatform()
│   └── ink.js → Box, Text
│
├── internal functions
│   └── formatTime()  // 时间格式化
│
└── 被调用方
    └── 由上层组件（如 Shell 或主界面）条件渲染
```

### 沙箱适配器接口

```typescript
// src/utils/sandbox/sandbox-adapter.ts
export interface ISandboxManager {
  // ... 其他方法
  getSandboxViolationStore(): SandboxViolationStore;
  isSandboxingEnabled(): boolean;
}

export const SandboxManager: ISandboxManager = {
  // ... 实现
  getSandboxViolationStore: BaseSandboxManager.getSandboxViolationStore,
  isSandboxingEnabled,  // 本地实现
};
```

---

## 依赖与外部交互

### 1. 沙箱运行时集成
```typescript
// 来自 @anthropic-ai/sandbox-runtime
import {
  SandboxManager as BaseSandboxManager,
  SandboxViolationStore,
} from '@anthropic-ai/sandbox-runtime';
```

### 2. 平台检测
```typescript
// src/utils/platform.ts
export type Platform = 'macos' | 'linux' | 'wsl' | 'windows';

export function getPlatform(): Platform {
  // 检测当前运行平台
}
```

### 3. 沙箱启用检查
```typescript
function isSandboxingEnabled(): boolean {
  if (!isSupportedPlatform()) {
    return false;
  }
  if (checkDependencies().errors.length > 0) {
    return false;
  }
  if (!isPlatformInEnabledList()) {
    return false;
  }
  return getSandboxEnabledSetting();
}
```

### 4. 支持的平台
- **macOS**: 支持，使用 Seatbelt
- **Linux**: 不支持显示（使用 bubblewrap，机制不同）
- **WSL**: 支持（如果满足条件）
- **Windows**: 不支持沙箱

---

## 风险、边界与改进建议

### 已知风险

#### 1. 内存泄漏风险
- **风险**: 违规列表无限增长可能导致内存问题
- **当前处理**: 组件只显示最近 10 条，但存储保留所有
- **建议**: 在存储层限制最大保留数量

#### 2. 高频更新性能
- **风险**: 大量违规事件快速产生时可能触发频繁重渲染
- **当前处理**: React 默认处理，无防抖
- **建议**: 添加防抖或节流机制

```typescript
// 建议实现
useEffect(() => {
  const store = SandboxManager.getSandboxViolationStore();
  let timeoutId: NodeJS.Timeout;
  
  const unsubscribe = store.subscribe(allViolations => {
    clearTimeout(timeoutId);
    timeoutId = setTimeout(() => {
      setViolations(allViolations.slice(-10));
      setTotalCount(store.getTotalCount());
    }, 100); // 100ms 防抖
  });
  
  return () => {
    clearTimeout(timeoutId);
    unsubscribe();
  };
}, []);
```

#### 3. 时间格式化准确性
- **风险**: 自定义 `formatTime` 可能与时区处理不一致
- **当前**: 使用本地时间，无显式时区处理

### 边界情况

| 场景 | 行为 |
|-----|------|
| 沙箱未启用 | 返回 `null`，不渲染任何内容 |
| Linux 平台 | 返回 `null`，不渲染任何内容 |
| 无违规记录 | 返回 `null`，不渲染任何内容 |
| 违规数 ≤ 10 | 显示全部 |
| 违规数 > 10 | 显示最近 10 条 + "showing last X of Y" 提示 |
| 组件卸载 | 取消订阅，清理资源 |

### 改进建议

#### 1. 添加违规详情展开
```typescript
// 建议: 支持展开查看完整违规信息
const [expandedViolation, setExpandedViolation] = useState<string | null>(null);

// 点击违规项展开详情
<Box paddingLeft={2} onClick={() => setExpandedViolation(v.id)}>
  <Text dimColor>{formatTime(v.timestamp)} {v.command}:</Text>
  {expandedViolation === v.id && (
    <Text dimColor>{v.fullDetails}</Text>
  )}
</Box>
```

#### 2. 违规分类统计
- **建议**: 按命令类型统计违规数量
- **实现**: 添加分类计数显示

```typescript
const violationStats = violations.reduce((acc, v) => {
  acc[v.command] = (acc[v.command] || 0) + 1;
  return acc;
}, {} as Record<string, number>);
```

#### 3. 一键复制违规信息
- **建议**: 添加复制按钮，方便用户报告问题
- **实现**: 集成剪贴板 API

#### 4. 违规导出
- **建议**: 支持导出违规日志到文件
- **场景**: 用于安全审计或问题排查

#### 5. 配置违规阈值提醒
- **建议**: 当违规数超过阈值时给出警告
- **实现**: 添加配置项和警告 UI

```typescript
const VIOLATION_WARNING_THRESHOLD = 100;

{totalCount > VIOLATION_WARNING_THRESHOLD && (
  <Text color="warning">
    High number of sandbox violations detected. 
    Consider reviewing your sandbox configuration.
  </Text>
)}
```

#### 6. 实时图表展示
- **建议**: 添加违规频率的时间线图表
- **实现**: 使用 ASCII 图表或简化可视化

#### 7. Linux 平台支持
- **建议**: 调查是否可以为 Linux bubblewrap 添加类似功能
- **障碍**: bubblewrap 的违规报告机制与 macOS Seatbelt 不同

#### 8. 国际化时间格式
- **建议**: 支持 24 小时制或根据用户偏好设置
- **当前**: 固定 12 小时制（如 "1:30:45pm"）

---

## 测试要点

1. **单元测试**:
   - `formatTime()` 函数的各种时间输入
   - 平台检测逻辑
   - 违规列表切片逻辑

2. **集成测试**:
   - 与 SandboxManager 的订阅/取消订阅
   - 违规事件流处理

3. **边界测试**:
   - 空违规列表
   - 大量违规事件
   - 组件快速挂载/卸载

4. **平台测试**:
   - macOS 正常显示
   - Linux 正确隐藏
   - WSL 行为验证

5. **E2E 测试**:
   - 触发真实沙箱违规并验证显示
   - 验证违规计数准确性
