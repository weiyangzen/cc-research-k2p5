# useBuddyNotification.tsx 研究文档

## 场景与职责

`useBuddyNotification.tsx` 是 Buddy 系统的**通知钩子模块**，负责在特定时间窗口内向用户展示 `/buddy` 命令的引导通知，以及提供文本中高亮 `/buddy` 命令的功能。

**主要使用场景：**
1. **启动引导**：在用户启动应用且满足条件时显示彩虹色的 `/buddy` 命令提示
2. **时间窗口控制**：仅在 2026 年 4 月 1-7 日的 teaser 窗口期内显示引导
3. **命令高亮**：在输入文本中识别 `/buddy` 命令的位置（用于 UI 高亮）

## 功能点目的

### 1. Teaser 窗口通知
- **目标**：在功能正式发布前吸引用户尝试 `/buddy` 命令
- **触发条件**：
  - BUDDY 特性开启
  - 用户尚未创建伙伴（`!config.companion`）
  - 当前时间在 teaser 窗口期内（2026-04-01 至 2026-04-07）
- **展示形式**：彩虹色文字的即时通知，15 秒后自动消失

### 2. 功能上线检测
- **isBuddyTeaserWindow()**：检测是否在 teaser 窗口期
- **isBuddyLive()**：检测功能是否已正式上线（2026-04-01 之后）

### 3. 命令触发器检测
- **findBuddyTriggerPositions()**：在文本中查找所有 `/buddy` 命令的位置
- 返回起始和结束索引数组，用于输入框中的命令高亮

## 具体技术实现

### 时间窗口逻辑

```typescript
// Local date, not UTC — 24h rolling wave across timezones.
export function isBuddyTeaserWindow(): boolean {
  if ("external" === 'ant') return true;  // 内部构建始终开启
  const d = new Date();
  return d.getFullYear() === 2026 && 
         d.getMonth() === 3 && 
         d.getDate() <= 7;
}

export function isBuddyLive(): boolean {
  if ("external" === 'ant') return true;  // 内部构建始终开启
  const d = new Date();
  return d.getFullYear() > 2026 || 
         (d.getFullYear() === 2026 && d.getMonth() >= 3);
}
```

**设计要点：**
- 使用本地日期而非 UTC，实现时区滚动的发布效果
- 避免所有用户在同一时刻（UTC 午夜）涌入，分散服务器负载
- `"external" === 'ant'` 是编译时常量，用于内部测试构建

### 彩虹文本组件

```typescript
function RainbowText({ text }: { text: string }): React.ReactNode {
  return <>{[...text].map((ch, i) => 
    <Text key={i} color={getRainbowColor(i)}>{ch}</Text>
  )}</>;
}
```

- 将每个字符单独渲染，应用不同的彩虹色
- 颜色由 `getRainbowColor(i)` 根据字符索引计算

### 通知钩子

```typescript
export function useBuddyNotification() {
  const { addNotification, removeNotification } = useNotifications();
  
  useEffect(() => {
    if (!feature("BUDDY")) return;
    const config = getGlobalConfig();
    if (config.companion || !isBuddyTeaserWindow()) return;
    
    addNotification({
      key: "buddy-teaser",
      jsx: <RainbowText text="/buddy" />,
      priority: "immediate",
      timeoutMs: 15000
    });
    
    return () => removeNotification("buddy-teaser");
  }, [addNotification, removeNotification]);
}
```

**生命周期：**
1. 组件挂载时检查条件
2. 条件满足则添加通知
3. 组件卸载时移除通知（防止内存泄漏）
4. 15 秒后自动超时消失

### 命令位置检测

```typescript
export function findBuddyTriggerPositions(text: string): Array<{ start: number; end: number }> {
  if (!feature('BUDDY')) return [];
  const triggers: Array<{ start: number; end: number }> = [];
  const re = /\/buddy\b/g;
  let m: RegExpExecArray | null;
  while ((m = re.exec(text)) !== null) {
    triggers.push({
      start: m.index,
      end: m.index + m[0].length
    });
  }
  return triggers;
}
```

**正则表达式：**
- `\/buddy`：匹配 `/buddy` 字面量
- `\b`：单词边界，确保匹配完整命令而非前缀（如 `/buddy123` 不匹配）
- `g` 标志：全局匹配，查找所有出现位置

## 关键代码路径与文件引用

### 导入依赖

```typescript
import { feature } from 'bun:bundle';
import React, { useEffect } from 'react';
import { useNotifications } from '../context/notifications.js';
import { Text } from '../ink.js';
import { getGlobalConfig } from '../utils/config.js';
import { getRainbowColor } from '../utils/thinking.js';
```

### 被调用方

| 文件 | 使用方式 |
|------|----------|
| `src/components/PromptInput/PromptInput.tsx` | `useBuddyNotification()` 在组件中调用；`findBuddyTriggerPositions()` 用于命令高亮 |

### 调用链

```
PromptInput.tsx
  ├── useBuddyNotification()           // 启动时显示引导通知
  └── findBuddyTriggerPositions(text)  // 高亮输入中的 /buddy 命令
```

## 依赖与外部交互

### 通知系统

```typescript
// 来自 ../context/notifications.js
interface NotificationContext {
  addNotification: (notification: Notification) => void;
  removeNotification: (key: string) => void;
}

interface Notification {
  key: string;
  jsx?: React.ReactNode;
  priority?: 'immediate' | 'high' | 'normal';
  timeoutMs?: number;
}
```

### 配置读取

```typescript
// 来自 ../utils/config.js
interface GlobalConfig {
  companion?: StoredCompanion;  // 如果已存在则跳过通知
}
```

### 颜色系统

```typescript
// 来自 ../utils/thinking.js
function getRainbowColor(index: number): string;
```
根据索引返回彩虹色序列中的颜色，用于彩虹文本效果。

## 风险、边界与改进建议

### 已知风险

1. **硬编码时间窗口**
   - 时间窗口硬编码为 2026-04-01 至 2026-04-07
   - 如果需要延长或修改窗口，需要重新部署

2. **React Compiler 产物**
   - 文件经过 React Compiler 编译，包含 `_c` 缓存调用
   - 与 `CompanionSprite.tsx` 类似，手动修改困难

3. **时区处理**
   - 使用本地日期可能导致不同时区用户看到不同的上线时间
   - 虽然这是设计意图，但需要确保产品团队理解此行为

### 边界情况

1. **通知竞争**
   - 如果用户快速重启应用，可能重复看到通知
   - 通知系统可能有去重机制，但需要验证

2. **时间边界**
   - 4 月 7 日 23:59:59 之后通知立即停止
   - 用户可能在会话期间看到通知消失

3. **特性开关**
   - 即使时间窗口内，也需要 `feature('BUDDY')` 开启
   - 构建时如果 BUDDY 特性关闭，整个模块逻辑被消除

4. **空文本处理**
   - `findBuddyTriggerPositions('')` 返回空数组
   - `findBuddyTriggerPositions('/buddybuddy')` 不匹配（需要单词边界）

### 改进建议

1. **动态时间配置**
   - 从远程配置（如 GrowthBook）读取时间窗口
   - 支持动态调整 teaser 窗口而无需重新部署

```typescript
// 建议
const teaserEndDate = getFeatureValue('buddy_teaser_end', '2026-04-07');
```

2. **通知频率控制**
   - 添加本地存储记录上次显示时间
   - 限制通知频率（如每天最多一次）

3. **命令高亮扩展**
   - 支持更多 `/buddy` 子命令（如 `/buddy pet`、`/buddy rename`）
   - 支持参数高亮（如 `/buddy name=Foo`）

4. **彩虹效果优化**
   - 当前彩虹色基于字符索引，可能导致长文本颜色重复
   - 可以考虑基于时间动画实现流动彩虹效果

5. **可访问性**
   - 彩虹文本可能对色盲用户不友好
   - 考虑添加额外的视觉提示（如下划线、背景色）

6. **测试覆盖**
   - 添加单元测试验证时间窗口逻辑
   - 测试各种时区下的行为
   - 测试正则表达式边界情况

7. **代码结构**
   - 将时间窗口逻辑提取到独立模块，便于其他功能复用
   - 考虑添加 `useFeatureWindow()` 通用钩子
