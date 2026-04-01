# Voice 模块研究文档

## 1. 场景与职责

Voice 模块是 Claude Code CLI 的**语音输入功能**实现，提供**按住说话 (hold-to-talk)** 的语音转文字能力。该功能允许用户通过按住快捷键（默认空格键）进行语音输入，释放后自动将语音转换为文本并插入到输入框中。

### 核心使用场景

1. **快速语音输入**：用户按住配置好的快捷键（默认空格）开始录音，释放后自动转录为文字
2. **多语言支持**：支持 19 种语言的语音输入（通过 Deepgram Nova 3 STT 引擎）
3. **焦点模式 (Focus Mode)**：终端获得焦点时自动开始录音，失去焦点时停止
4. **实时反馈**：录音时显示音频波形，处理时显示 shimmer 动画

### 功能限制

- 仅支持 Anthropic OAuth 认证用户（需要 Claude.ai 账户）
- 需要本地麦克风访问权限
- 仅适用于本地运行环境（不支持远程/Homespace 环境）
- 通过 GrowthBook feature flag `VOICE_MODE` 控制功能开关
- 通过 GrowthBook kill-switch `tengu_amber_quartz_disabled` 紧急禁用

---

## 2. 功能点目的

### 2.1 核心功能

| 功能 | 目的 | 关键文件 |
|------|------|----------|
| 按住说话录音 | 提供自然的语音输入体验 | `src/hooks/useVoice.ts` |
| 语音转文字 (STT) | 将录音转换为可编辑文本 | `src/services/voiceStreamSTT.ts` |
| 音频录制 | 捕获麦克风输入 | `src/services/voice.ts` |
| 状态管理 | 管理录音/处理/空闲状态 | `src/context/voice.tsx` |
| 快捷键绑定 | 配置激活语音的按键 | `src/hooks/useVoiceIntegration.tsx` |
| 视觉反馈 | 显示录音和处理状态 | `src/components/PromptInput/VoiceIndicator.tsx` |

### 2.2 辅助功能

| 功能 | 目的 | 关键文件 |
|------|------|----------|
| 语言检测与规范化 | 将用户设置的语言映射到 STT 支持的语言代码 | `src/hooks/useVoice.ts` |
| Keyterms 优化 | 提供领域特定词汇提示以提高识别准确率 | `src/services/voiceKeyterms.ts` |
| 静默丢弃重试 | 当服务器未返回转录结果时自动重试 | `src/hooks/useVoice.ts` |
| 早期错误重试 | WebSocket 连接初期失败时自动重试 | `src/hooks/useVoice.ts` |
| 语音模式通知 | 在欢迎界面提示用户语音功能可用 | `src/components/LogoV2/VoiceModeNotice.tsx` |

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 语音输入激活流程

```
用户按住快捷键 (默认空格)
    ↓
useVoiceKeybindingHandler (useVoiceIntegration.tsx)
    ↓
检测按键模式 (裸字符需 HOLD_THRESHOLD=5 次快速按键)
    ↓
stripTrailing() 清理输入框中的占位字符
    ↓
voiceHandleKeyEvent() → useVoice.ts
    ↓
startRecordingSession()
    ├── 立即更新状态为 'recording'
    ├── 启动音频录制 (native → arecord → SoX 回退链)
    ├── 建立 WebSocket 连接 (voice_stream 端点)
    └── 音频缓冲直到 WebSocket 就绪
    ↓
用户释放按键
    ↓
finishRecording()
    ├── 发送 CloseStream 消息
    ├── 等待最终转录结果
    ├── 静默丢弃检测与重试 (如需要)
    └── 将转录文本注入输入框
```

#### 3.1.2 音频录制后端链

```
src/services/voice.ts

检查原生音频模块 (audio-capture-napi/cpal)
    ↓
macOS/Linux/Windows: 使用原生模块 (16kHz, 16-bit, mono)
    ↓ (原生不可用)
Linux: 尝试 arecord (ALSA)
    ↓ (arecord 不可用)
Linux/macOS: 使用 SoX rec 命令
    ↓ (SoX 不可用)
返回错误，提示用户安装依赖
```

#### 3.1.3 WebSocket STT 通信协议

```
src/services/voiceStreamSTT.ts

连接: wss://api.anthropic.com/api/ws/speech_to_text/voice_stream
查询参数:
  - encoding=linear16
  - sample_rate=16000
  - channels=1
  - endpointing_ms=300
  - utterance_end_ms=1000
  - language={en|es|fr|...}
  - use_conversation_engine=true (Nova 3)
  - stt_provider=deepgram-nova3
  - keyterms[] (可选的领域词汇)

消息类型:
  客户端 → 服务器:
    - KeepAlive (每 8 秒)
    - CloseStream (结束录音)
    - 二进制音频帧 (PCM 16-bit LE)
  
  服务器 → 客户端:
    - TranscriptText { type, data: string } (中间/最终结果)
    - TranscriptEndpoint { type } (话语结束标记)
    - TranscriptError { type, error_code, description }
```

### 3.2 关键数据结构

#### 3.2.1 VoiceState (Context)

```typescript
// src/context/voice.tsx
type VoiceState = {
  voiceState: 'idle' | 'recording' | 'processing'
  voiceError: string | null
  voiceInterimTranscript: string  // 实时预览文本
  voiceAudioLevels: number[]      // 音频波形数据 (16 个条)
  voiceWarmingUp: boolean         // 预热状态 (按键检测中)
}
```

#### 3.2.2 语言映射

```typescript
// src/hooks/useVoice.ts
const LANGUAGE_NAME_TO_CODE: Record<string, string> = {
  english: 'en', spanish: 'es', español: 'es',
  french: 'fr', français: 'fr', 日本語: 'ja',
  // ... 共 19 种语言
}

const SUPPORTED_LANGUAGE_CODES = new Set([
  'en', 'es', 'fr', 'ja', 'de', 'pt', 'it', 'ko', 'hi',
  'id', 'ru', 'pl', 'tr', 'nl', 'uk', 'el', 'cs', 'da', 'sv', 'no'
])
```

#### 3.2.3 Keyterms 结构

```typescript
// src/services/voiceKeyterms.ts
const GLOBAL_KEYTERMS: readonly string[] = [
  'MCP', 'symlink', 'grep', 'regex', 'localhost',
  'codebase', 'TypeScript', 'JSON', 'OAuth', 'webhook',
  'gRPC', 'dotfiles', 'subagent', 'worktree'
]

// 动态生成: 项目根目录名 + Git 分支词 + 最近文件名
```

### 3.3 核心常量

```typescript
// src/hooks/useVoice.ts
const RELEASE_TIMEOUT_MS = 200        // 按键释放检测超时
const REPEAT_FALLBACK_MS = 600        // 首次按键回退超时
const FIRST_PRESS_FALLBACK_MS = 2000  // 修饰符组合首次按键超时
const FOCUS_SILENCE_TIMEOUT_MS = 5000 // 焦点模式静默超时
const AUDIO_LEVEL_BARS = 16           // 波形条数量

// src/services/voiceStreamSTT.ts
const KEEPALIVE_INTERVAL_MS = 8000
const FINALIZE_TIMEOUTS_MS = {
  safety: 5000,   // 安全超时
  noData: 1500    // 无数据超时 (静默丢弃检测)
}

// src/services/voice.ts
const RECORDING_SAMPLE_RATE = 16000
const RECORDING_CHANNELS = 1
const SILENCE_DURATION_SECS = '2.0'
const SILENCE_THRESHOLD = '3%'
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件

| 文件 | 职责 | 关键导出 |
|------|------|----------|
| `src/voice/voiceModeEnabled.ts` | 功能开关检查 | `isVoiceModeEnabled()`, `hasVoiceAuth()`, `isVoiceGrowthBookEnabled()` |
| `src/commands/voice/voice.ts` | `/voice` 命令实现 | `call` - 切换语音模式 |
| `src/commands/voice/index.ts` | 命令定义 | Command 配置对象 |
| `src/hooks/useVoice.ts` | 核心语音逻辑 | `useVoice()`, `normalizeLanguageForSTT()`, `computeLevel()` |
| `src/hooks/useVoiceEnabled.ts` | 语音启用状态 | `useVoiceEnabled()` |
| `src/hooks/useVoiceIntegration.tsx` | 快捷键集成 | `useVoiceIntegration()`, `useVoiceKeybindingHandler()` |
| `src/services/voice.ts` | 音频录制服务 | `startRecording()`, `stopRecording()`, `checkRecordingAvailability()` |
| `src/services/voiceStreamSTT.ts` | STT WebSocket 客户端 | `connectVoiceStream()`, `isVoiceStreamAvailable()` |
| `src/services/voiceKeyterms.ts` | 领域词汇优化 | `getVoiceKeyterms()`, `splitIdentifier()` |
| `src/context/voice.tsx` | 状态管理 Context | `VoiceProvider`, `useVoiceState()`, `useSetVoiceState()` |

### 4.2 UI 组件

| 文件 | 职责 |
|------|------|
| `src/components/PromptInput/VoiceIndicator.tsx` | 录音/处理状态指示器 |
| `src/components/LogoV2/VoiceModeNotice.tsx` | 语音功能可用提示 |
| `src/components/PromptInput/PromptInput.tsx` | 集成语音输入的主输入框 |

### 4.3 配置与绑定

| 文件 | 职责 |
|------|------|
| `src/keybindings/defaultBindings.ts` | 默认快捷键绑定 (`space: voice:pushToTalk`) |
| `src/keybindings/schema.ts` | 快捷键 schema 定义 (`voice:pushToTalk` action) |
| `src/utils/settings/types.ts` | `voiceEnabled` 设置项 schema |
| `src/tools/ConfigTool/supportedSettings.ts` | `/config` 支持的设置项 |

### 4.4 调用关系图

```
src/commands/voice/voice.ts
    ├── src/voice/voiceModeEnabled.ts
    ├── src/services/voice.ts (checkRecordingAvailability)
    └── src/services/voiceStreamSTT.ts (isVoiceStreamAvailable)

src/components/PromptInput/PromptInput.tsx
    ├── src/hooks/useVoiceIntegration.tsx
    │   ├── src/hooks/useVoice.ts
    │   │   ├── src/services/voice.ts (startRecording/stopRecording)
    │   │   ├── src/services/voiceStreamSTT.ts (connectVoiceStream)
    │   │   └── src/services/voiceKeyterms.ts (getVoiceKeyterms)
    │   └── src/context/voice.tsx
    └── src/components/PromptInput/VoiceIndicator.tsx

src/components/LogoV2/VoiceModeNotice.tsx
    └── src/voice/voiceModeEnabled.ts
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖

| 模块 | 用途 |
|------|------|
| `src/utils/auth.ts` | OAuth 令牌获取与验证 (`getClaudeAIOAuthTokens`, `isAnthropicAuthEnabled`) |
| `src/services/analytics/growthbook.ts` | Feature flag 检查 (`getFeatureValue_CACHED_MAY_BE_STALE`) |
| `src/utils/settings/settings.ts` | 用户设置读写 (`getInitialSettings`, `updateSettingsForSource`) |
| `src/utils/config.ts` | 全局配置 (`getGlobalConfig`, `saveGlobalConfig`) |
| `src/utils/git.ts` | 获取当前 Git 分支 (用于 keyterms) |
| `src/bootstrap/state.ts` | 获取项目根目录 (用于 keyterms) |
| `src/ink/hooks/use-terminal-focus.ts` | 终端焦点检测 |

### 5.2 外部依赖

| 包名 | 用途 |
|------|------|
| `audio-capture-napi` | 原生音频捕获 (cpal 封装) |
| `ws` | WebSocket 客户端 |
| `bun:bundle` (feature) | 编译时 feature flag |

### 5.3 外部服务

| 服务 | 用途 | 端点 |
|------|------|------|
| Anthropic voice_stream | 语音转文字 WebSocket | `wss://api.anthropic.com/api/ws/speech_to_text/voice_stream` |
| Deepgram Nova 3 | STT 引擎 (通过 conversation_engine) | 内部路由 |

### 5.4 系统依赖

| 平台 | 依赖 |
|------|------|
| macOS | CoreAudio.framework, AudioUnit.framework (原生模块) |
| Linux | ALSA (原生/cpal), arecord (回退), SoX (回退) |
| Windows | Windows Audio API (原生模块) |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 性能风险

1. **原生模块加载阻塞**
   - `audio-capture-napi` 的 `dlopen` 在冷启动时可能阻塞事件循环 1-8 秒
   - 缓解：延迟加载，仅在首次语音激活时加载

2. **WebSocket 连接延迟**
   - OAuth 刷新 + WebSocket 握手可能耗时 1-2 秒
   - 缓解：音频先缓冲，WebSocket 就绪后批量发送

3. **内存使用**
   - 焦点模式下音频缓冲可能累积到 ~20MB (10 分钟会话)
   - 缓解：焦点模式禁用重放缓冲

#### 6.1.2 可靠性风险

1. **静默丢弃 (Silent Drop)**
   - ~1% 的会话会遇到服务器接受音频但返回零转录的问题
   - 缓解：检测 `no_data_timeout` + `hadAudioSignal` + `wsConnected`，自动重试一次

2. **早期连接错误**
   - CE 拒绝快速重连或 Deepgram 上游故障
   - 缓解：首次错误后 250ms 回退重试

3. **按键泄漏**
   - 终端自动重复可能将按住键的字符泄漏到输入框
   - 缓解：`stripTrailing()` 在激活时清理，录制期间防御性清理

#### 6.1.3 平台限制

1. **WSL 音频**
   - WSL1 和 Win10-WSL2 无音频设备
   - WSL2+WSLg (Win11) 通过 PulseAudio 工作
   - 检测逻辑复杂，可能误报

2. **Windows 原生模块**
   - Windows 无 SoX 回退，原生模块失败则功能不可用

### 6.2 边界情况

| 场景 | 行为 |
|------|------|
| 用户快速点击快捷键 | 裸字符需 5 次快速按键才激活，防止误触发 |
| 用户按住修饰符组合 (如 Ctrl+X) | 首次按键即激活，修饰符表明明确意图 |
| 焦点模式下用户切换窗口 | 失去焦点自动停止录音 |
| 焦点模式 5 秒无语音 | 静默超时自动停止 |
| 用户切换语言设置 | 语言变化时重置提示计数器 |
| 无麦克风权限 | 首次使用时触发 OS 权限对话框 |
| 远程环境 | 检测并阻止，提示用户在本地运行 |

### 6.3 改进建议

#### 6.3.1 短期改进

1. **错误处理优化**
   - 当前 WebSocket 错误信息较技术化，可提供更友好的用户指导
   - 区分网络错误、权限错误、服务不可用

2. **语言支持扩展**
   - 当前 19 种语言，可根据用户反馈添加更多
   - 考虑方言支持（如美式/英式英语）

3. **可视化改进**
   - 音频波形可显示更多细节（如静音检测）
   - 处理状态可显示进度估计

#### 6.3.2 中期改进

1. **焦点模式优化**
   - 当前焦点模式在 `useVoiceIntegration.tsx` 中硬编码为 `focusMode: false`
   - 可考虑添加用户设置启用焦点模式

2. **Keyterms 智能生成**
   - 当前基于文件名和分支名，可扩展至：
     - 代码符号（函数名、类名）
     - 最近对话上下文
     - 项目依赖中的技术栈

3. **录音质量优化**
   - 添加噪声抑制选项
   - 支持自定义采样率（当前固定 16kHz）

#### 6.3.3 长期改进

1. **离线支持**
   - 当前完全依赖云端 STT，可考虑本地模型回退
   - 需要评估模型大小与质量权衡

2. **多模态扩展**
   - 结合语音与图像输入
   - 语音命令识别（如"/clear"口述执行）

3. **可访问性增强**
   - 屏幕阅读器集成
   - 语音反馈确认

### 6.4 监控指标

当前已实现的关键指标（通过 `logEvent`）：

| 事件 | 用途 |
|------|------|
| `tengu_voice_toggled` | 功能启用/禁用频率 |
| `tengu_voice_recording_started` | 录音开始次数、语言分布 |
| `tengu_voice_recording_completed` | 完成率、转录字符数、静默丢弃率 |
| `tengu_voice_stream_early_retry` | 早期错误重试频率 |
| `tengu_voice_silent_drop_replay` | 静默丢弃重放频率 |

建议添加：
- 音频质量指标（RMS 水平分布）
- 端到端延迟（按键到转录完成）
- 平台/环境分布
