# src/dialogLaunchers.tsx 研究文档

## 场景与职责

`src/dialogLaunchers.tsx` 是 Claude Code CLI 的对话框启动器集合，负责：

1. **对话框组件惰性加载**：动态导入重型对话框组件，优化启动性能
2. **回调标准化**：统一处理对话框的 `done` 回调和取消逻辑
3. **组件渲染封装**：封装 `showSetupDialog` 和 `renderAndRun` 调用模式
4. **主流程解耦**：从 `main.tsx` 提取对话框启动逻辑，减少主文件复杂度

该文件是 `main.tsx` React/JSX 提取工作的一部分，旨在将交互式对话框逻辑从主入口分离。

## 功能点目的

### 1. SnapshotUpdateDialog 启动器

**目的**：处理 Agent 内存快照更新确认对话框。

**场景**：当 Agent 检测到内存快照冲突时，询问用户是合并、保留还是替换。

**实现**：
```typescript
export async function launchSnapshotUpdateDialog(
  root: Root,
  props: {
    agentType: string
    scope: AgentMemoryScope
    snapshotTimestamp: string
  }
): Promise<'merge' | 'keep' | 'replace'> {
  const { SnapshotUpdateDialog } = await import('./components/agents/SnapshotUpdateDialog.js')
  return showSetupDialog(root, done => 
    <SnapshotUpdateDialog 
      agentType={props.agentType}
      scope={props.scope}
      snapshotTimestamp={props.snapshotTimestamp}
      onComplete={done}
      onCancel={() => done('keep')}  // 取消默认保留
    />
  )
}
```

### 2. InvalidSettingsDialog 启动器

**目的**：显示设置验证错误对话框。

**场景**：当用户设置文件存在验证错误时，提示用户继续或退出。

**实现**：
```typescript
export async function launchInvalidSettingsDialog(
  root: Root,
  props: {
    settingsErrors: ValidationError[]
    onExit: () => void
  }
): Promise<void> {
  const { InvalidSettingsDialog } = await import('./components/InvalidSettingsDialog.js')
  return showSetupDialog(root, done =>
    <InvalidSettingsDialog
      settingsErrors={props.settingsErrors}
      onContinue={done}
      onExit={props.onExit}
    />
  )
}
```

### 3. AssistantSessionChooser 启动器

**目的**：选择要附加到的 Bridge 会话。

**场景**：`claude assistant` 命令发现多个可用会话时，让用户选择。

**实现**：
```typescript
export async function launchAssistantSessionChooser(
  root: Root,
  props: { sessions: AssistantSession[] }
): Promise<string | null> {
  const { AssistantSessionChooser } = await import('./assistant/AssistantSessionChooser.js')
  return showSetupDialog(root, done =>
    <AssistantSessionChooser
      sessions={props.sessions}
      onSelect={id => done(id)}
      onCancel={() => done(null)}
    />
  )
}
```

### 4. AssistantInstallWizard 启动器

**目的**：当 `claude assistant` 未发现会话时显示安装向导。

**场景**：首次使用 Assistant 功能，需要安装 daemon。

**实现特点**：
- 使用 `Promise.race` 处理安装错误和用户取消
- 错误时拒绝 Promise，让调用方区分错误类型

```typescript
export async function launchAssistantInstallWizard(root: Root): Promise<string | null> {
  const { NewInstallWizard, computeDefaultInstallDir } = await import('./commands/assistant/assistant.js')
  const defaultDir = await computeDefaultInstallDir()
  
  let rejectWithError: (reason: Error) => void
  const errorPromise = new Promise<never>((_, reject) => {
    rejectWithError = reject
  })
  
  const resultPromise = showSetupDialog<string | null>(root, done =>
    <NewInstallWizard
      defaultDir={defaultDir}
      onInstalled={dir => done(dir)}
      onCancel={() => done(null)}
      onError={message => rejectWithError(new Error(`Installation failed: ${message}`))}
    />
  )
  
  return Promise.race([resultPromise, errorPromise])
}
```

### 5. TeleportResumeWrapper 启动器

**目的**：交互式 Teleport 会话选择器。

**场景**：用户通过 `--teleport` 标志恢复远程会话时，选择目标会话。

**实现**：
```typescript
export async function launchTeleportResumeWrapper(
  root: Root
): Promise<TeleportRemoteResponse | null> {
  const { TeleportResumeWrapper } = await import('./components/TeleportResumeWrapper.js')
  return showSetupDialog(root, done =>
    <TeleportResumeWrapper
      onComplete={done}
      onCancel={() => done(null)}
      source="cliArg"
    />
  )
}
```

### 6. TeleportRepoMismatchDialog 启动器

**目的**：当 Teleport 目标仓库与本地不匹配时，选择本地检出路径。

**场景**：Teleport 到不同仓库的会话时，选择本地对应的仓库路径。

**实现**：
```typescript
export async function launchTeleportRepoMismatchDialog(
  root: Root,
  props: {
    targetRepo: string
    initialPaths: string[]
  }
): Promise<string | null> {
  const { TeleportRepoMismatchDialog } = await import('./components/TeleportRepoMismatchDialog.js')
  return showSetupDialog(root, done =>
    <TeleportRepoMismatchDialog
      targetRepo={props.targetRepo}
      initialPaths={props.initialPaths}
      onSelectPath={done}
      onCancel={() => done(null)}
    />
  )
}
```

### 7. ResumeConversation 启动器

**目的**：交互式会话选择器（恢复历史会话）。

**场景**：用户执行 `/resume` 命令或 `--resume` 标志时，显示会话列表。

**实现特点**：
- 使用 `renderAndRun` 而非 `showSetupDialog`
- 包装在 `<App>` 和 `<KeybindingSetup>` 中
- 并行获取 worktree 路径和导入组件

```typescript
export async function launchResumeChooser(
  root: Root,
  appProps: {
    getFpsMetrics: () => FpsMetrics | undefined
    stats: StatsStore
    initialState: AppState
  },
  worktreePathsPromise: Promise<string[]>,
  resumeProps: Omit<ResumeConversationProps, 'worktreePaths'>
): Promise<void> {
  const [worktreePaths, { ResumeConversation }, { App }] = await Promise.all([
    worktreePathsPromise,
    import('./screens/ResumeConversation.js'),
    import('./components/App.js'),
  ])
  
  await renderAndRun(
    root,
    <App {...appProps}>
      <KeybindingSetup>
        <ResumeConversation {...resumeProps} worktreePaths={worktreePaths} />
      </KeybindingSetup>
    </App>
  )
}
```

## 具体技术实现

### 动态导入模式

所有启动器使用动态导入实现代码分割：

```typescript
const { ComponentName } = await import('./path/to/Component.js')
```

**优势**：
- 启动时不加载重型对话框组件
- 仅在需要时导入，减少初始包大小
- 保持主线程响应

### 回调标准化

**成功回调**：`done(result)` - 将结果传递给调用方
**取消回调**：`done(null)` 或 `done(defaultValue)` - 处理用户取消

**模式示例**：
```typescript
// 有默认取消值
onCancel={() => done('keep')}

// 无结果取消
onCancel={() => done(null)}

// 直接传递
onSelect={id => done(id)}
onComplete={done}
```

### 类型安全

使用 TypeScript 泛型确保返回类型正确：

```typescript
showSetupDialog<'merge' | 'keep' | 'replace'>(root, renderer)
showSetupDialog<string | null>(root, renderer)
showSetupDialog(root, renderer)  // 默认 void
```

## 关键代码路径与文件引用

### 核心依赖

| 文件 | 用途 |
|------|------|
| `react` | React 类型和 JSX |
| `src/ink.ts` | `Root` 类型 |
| `src/interactiveHelpers.tsx` | `renderAndRun`, `showSetupDialog` |
| `src/keybindings/KeybindingProviderSetup.js` | `KeybindingSetup` 组件 |

### 对话框组件

| 组件 | 路径 |
|------|------|
| `SnapshotUpdateDialog` | `src/components/agents/SnapshotUpdateDialog.js` |
| `InvalidSettingsDialog` | `src/components/InvalidSettingsDialog.js` |
| `AssistantSessionChooser` | `src/assistant/AssistantSessionChooser.js` |
| `NewInstallWizard` | `src/commands/assistant/assistant.js` |
| `TeleportResumeWrapper` | `src/components/TeleportResumeWrapper.js` |
| `TeleportRepoMismatchDialog` | `src/components/TeleportRepoMismatchDialog.js` |
| `ResumeConversation` | `src/screens/ResumeConversation.js` |
| `App` | `src/components/App.js` |

### 类型定义

| 类型 | 来源 |
|------|------|
| `AssistantSession` | `src/assistant/sessionDiscovery.js` |
| `StatsStore` | `src/context/stats.js` |
| `AppState` | `src/state/AppStateStore.js` |
| `AgentMemoryScope` | `src/tools/AgentTool/agentMemory.js` |
| `TeleportRemoteResponse` | `src/utils/conversationRecovery.js` |
| `FpsMetrics` | `src/utils/fpsTracker.js` |
| `ValidationError` | `src/utils/settings/validation.js` |

## 依赖与外部交互

### 渲染基础设施

```typescript
// 来自 interactiveHelpers.tsx
showSetupDialog<T>(root: Root, renderer: (done: (result: T) => void) => React.ReactNode): Promise<T>
renderAndRun(root: Root, element: React.ReactNode): Promise<void>
```

### 状态管理

```typescript
// AppStateProvider 和 KeybindingSetup 包装
<AppStateProvider onChangeAppState={options?.onChangeAppState}>
  <KeybindingSetup>{renderer(done)}</KeybindingSetup>
</AppStateProvider>

// 完整 App 包装（ResumeConversation 使用）
<App getFpsMetrics={...} stats={...} initialState={...}>
  <KeybindingSetup>
    <ResumeConversation {...props} />
  </KeybindingSetup>
</App>
```

## 风险、边界与改进建议

### 风险点

1. **动态导入失败**
   - 网络或磁盘问题可能导致动态导入失败
   - 当前无显式错误处理，依赖上层 try/catch

2. **类型漂移**
   - `ResumeConversationProps` 通过 `React.ComponentProps` 推断
   - 组件 props 变化时类型可能不同步

3. **竞态条件**
   - `launchAssistantInstallWizard` 使用 `Promise.race`
   - 如果错误 Promise 先 resolve，结果 Promise 的渲染可能仍在进行

4. **内存泄漏**
   - 动态导入的模块缓存可能累积
   - 频繁切换对话框时内存使用增长

### 边界情况

1. **快速取消**：用户快速取消时，组件可能未完成加载
2. **多次调用**：同一启动器被多次调用时，可能创建多个对话框实例
3. **Root 状态**：`root.render()` 会替换当前渲染内容，需确保无冲突
4. **导入缓存**：动态导入受模块缓存影响，更新代码后需重启

### 改进建议

1. **错误处理**
   - 为动态导入添加显式错误处理
   - 提供降级 UI 或错误提示

2. **加载状态**
   - 添加加载指示器，避免用户感知延迟
   - 考虑使用 `React.Suspense`

3. **取消支持**
   - 支持 AbortController 取消正在加载的对话框
   - 避免已取消对话框的渲染

4. **代码组织**
   - 按功能领域拆分为多个文件（如 `assistantLaunchers.tsx`, `teleportLaunchers.tsx`）
   - 添加启动器工厂函数减少重复代码

5. **测试覆盖**
   - 添加单元测试验证各启动器行为
   - 模拟动态导入失败场景
   - 测试取消和错误处理路径
