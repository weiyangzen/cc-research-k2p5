# Voice 命令模块研究文档

## 目录
- [场景与职责](#场景与职责)
- [功能点目的](#功能点目的)
- [具体技术实现](#具体技术实现)
- [关键代码路径与文件引用](#关键代码路径与文件引用)
- [依赖与外部交互](#依赖与外部交互)
- [风险、边界与改进建议](#风险边界与改进建议)

---

## 场景与职责

### 1.1 模块定位

`src/commands/voice` 是 Claude Code CLI 的语音输入功能入口，提供 `/voice` 斜杠命令用于启用/禁用语音模式（hold-to-talk 语音输入）。该模块属于**本地命令（Local Command）**类型，直接操作用户设置和系统状态，不涉及模型交互。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| **功能开关** | 提供 `/voice` 命令用于启用或禁用语音输入模式 |
| **前置检查** | 在启用语音前执行完整的可用性检查链 |
| **权限引导** | 当麦克风权限被拒绝时提供平台特定的引导信息 |
| **配置持久化** | 通过 `settings.json` 持久化用户的语音启用偏好 |
| **多语言支持** | 支持 17 种语言的语音识别（STT）配置 |

### 1.3 使用场景

1. **首次启用**：用户运行 `/voice` → 执行预检 → 启用语音 → 显示快捷键提示
2. **禁用语音**：已启用状态下运行 `/voice` → 立即禁用 → 清理相关状态
3. **配置集成**：通过 `/config` 工具或 `settings.json` 直接修改 `voiceEnabled`

---

## 功能点目的

### 2.1 命令注册与发现

```typescript
// src/commands/voice/index.ts
const voice = {
  type: 'local',
  name: 'voice',
  description: 'Toggle voice mode',
  availability: ['claude-ai'],  // 仅 Claude.ai 订阅者可用
  isEnabled: () => isVoiceGrowthBookEnabled(),  // GrowthBook 功能开关
  get isHidden() {
    return !isVoiceModeEnabled()  // 不满足条件时隐藏命令
  },
  supportsNonInteractive: false,
  load: () => import('./voice.js'),  // 懒加载实现
} satisfies Command
```

**设计要点**：
- `availability: ['claude-ai']` 限制仅 OAuth 认证用户可用（API Key/Bedrock/Vertex 用户不可用）
- `isHidden` 动态控制命令可见性，避免向无权限用户展示无效功能
- 懒加载模式避免在命令未使用时加载 heavy 依赖

### 2.2 启用/禁用状态机

```typescript
// src/commands/voice/voice.ts
export const call: LocalCommandCall = async () => {
  const currentSettings = getInitialSettings()
  const isCurrentlyEnabled = currentSettings.voiceEnabled === true

  // Toggle OFF — 无需检查
  if (isCurrentlyEnabled) {
    updateSettingsForSource('userSettings', { voiceEnabled: false })
    logEvent('tengu_voice_toggled', { enabled: false })
    return { type: 'text', value: 'Voice mode disabled.' }
  }

  // Toggle ON — 执行完整预检链
  // 1. 录音可用性检查
  // 2. API 密钥检查
  // 3. 音频依赖检查（SoX/arecord/native）
  // 4. 麦克风权限申请
  // ...
}
```

### 2.3 预检检查链

启用语音前执行 4 层检查（按顺序）：

| 检查层级 | 检查内容 | 失败处理 |
|---------|---------|---------|
| **Kill Switch** | `isVoiceModeEnabled()` 全局开关 | 返回 "Voice mode is not available." |
| **录音可用性** | `checkRecordingAvailability()` | 返回环境特定错误（WSL/远程环境等） |
| **API 认证** | `isVoiceStreamAvailable()` | 提示运行 `/login` |
| **音频依赖** | `checkVoiceDependencies()` | 提示安装 SoX 或 ALSA |
| **麦克风权限** | `requestMicrophonePermission()` | 平台特定引导（macOS/Windows/Linux） |

### 2.4 快捷键绑定

```typescript
// src/keybindings/defaultBindings.ts
...(feature('VOICE_MODE') ? { space: 'voice:pushToTalk' } : {})
```

- **默认绑定**：空格键（Space）作为 `voice:pushToTalk` 动作
- **可配置**：用户可通过 `keybindings.json` 自定义绑定
- **验证规则**：`src/keybindings/validate.ts` 警告纯字母绑定（如 `v`）可能导致输入泄漏

---

## 具体技术实现

### 3.1 关键流程

#### 3.1.1 命令执行流程

```
用户输入 /voice
    ↓
src/commands/voice/index.ts (命令定义)
    ↓
懒加载 src/commands/voice/voice.ts
    ↓
call() 函数执行
    ├── 检查 isVoiceModeEnabled() (Kill Switch)
    ├── 检查当前状态 (voiceEnabled)
    ├── 如果是禁用 → 直接更新设置
    └── 如果是启用 → 执行预检链
         ├── checkRecordingAvailability()
         ├── isVoiceStreamAvailable()
         ├── checkVoiceDependencies()
         └── requestMicrophonePermission()
    ↓
更新 settings.voiceEnabled
    ↓
触发 settingsChangeDetector.notifyChange()
    ↓
返回结果文本
```

#### 3.1.2 语音输入激活流程（运行时）

```
用户按住空格键
    ↓
useVoiceKeybindingHandler (src/hooks/useVoiceIntegration.tsx)
    ├── 检测按键模式（裸字符 vs 修饰符组合）
    ├── 裸字符：需要 HOLD_THRESHOLD (5) 次快速按键
    └── 修饰符组合：首次按下即激活
    ↓
useVoice (src/hooks/useVoice.ts)
    ├── 状态转换：idle → recording
    ├── 启动本地音频录制 (native/SoX/arecord)
    └── 建立 WebSocket 连接 (voice_stream)
    ↓
音频数据流
    ├── 本地录制 → PCM 16kHz/16bit/mono
    └── WebSocket → Anthropic voice_stream API
    ↓
用户释放按键
    ↓
finalize() → 等待最终转录
    ↓
onTranscript 回调 → 插入输入框
```

### 3.2 数据结构

#### 3.2.1 VoiceState（React Context）

```typescript
// src/context/voice.tsx
export type VoiceState = {
  voiceState: 'idle' | 'recording' | 'processing'
  voiceError: string | null
  voiceInterimTranscript: string  // 实时中间转录
  voiceAudioLevels: number[]      // 音频波形数据（16 bars）
  voiceWarmingUp: boolean         // 预热状态（裸字符绑定）
}
```

#### 3.2.2 命令配置项

```typescript
// src/tools/ConfigTool/supportedSettings.ts
voiceEnabled: {
  source: 'settings',  // 存储在 ~/.claude/settings.json
  type: 'boolean',
  description: 'Enable voice dictation (hold-to-talk)',
}
```

#### 3.2.3 语言映射表

```typescript
// src/hooks/useVoice.ts
const LANGUAGE_NAME_TO_CODE: Record<string, string> = {
  english: 'en',
  spanish: 'es',
  español: 'es',
  // ... 17 种语言支持
}

const SUPPORTED_LANGUAGE_CODES = new Set([
  'en', 'es', 'fr', 'ja', 'de', 'pt', 'it', 'ko', 
  'hi', 'id', 'ru', 'pl', 'tr', 'nl', 'uk', 'el', 
  'cs', 'da', 'sv', 'no'
])
```

### 3.3 协议与 API

#### 3.3.1 voice_stream WebSocket 协议

```typescript
// src/services/voiceStreamSTT.ts
const VOICE_STREAM_PATH = '/api/ws/speech_to_text/voice_stream'

// 查询参数
{
  encoding: 'linear16',
  sample_rate: '16000',
  channels: '1',
  endpointing_ms: '300',
  utterance_end_ms: '1000',
  language: 'en',  // 用户设置的语言
  keyterms: [...], // 领域特定术语增强
}
```

**消息类型**：
- **Client → Server**: `KeepAlive`, `CloseStream`, binary audio chunks
- **Server → Client**: `TranscriptText` (中间/最终结果), `TranscriptEndpoint`, `TranscriptError`

#### 3.3.2 音频格式

```typescript
// src/services/voice.ts
const RECORDING_SAMPLE_RATE = 16000  // 16 kHz
const RECORDING_CHANNELS = 1         // Mono
const RECORDING_FORMAT = 'S16_LE'    // 16-bit signed little-endian PCM
```

### 3.4 核心算法

#### 3.4.1 音频电平计算（RMS）

```typescript
// src/hooks/useVoice.ts
export function computeLevel(chunk: Buffer): number {
  const samples = chunk.length >> 1  // 16-bit = 2 bytes per sample
  if (samples === 0) return 0
  let sumSq = 0
  for (let i = 0; i < chunk.length - 1; i += 2) {
    const sample = ((chunk[i]! | (chunk[i + 1]! << 8)) << 16) >> 16
    sumSq += sample * sample
  }
  const rms = Math.sqrt(sumSq / samples)
  const normalized = Math.min(rms / 2000, 1)
  return Math.sqrt(normalized)  // sqrt curve for better visual range
}
```

#### 3.4.2 按键保持检测

```typescript
// 关键常量
const RELEASE_TIMEOUT_MS = 200      // 释放检测超时
const REPEAT_FALLBACK_MS = 600      // 首次按键后备超时
const FIRST_PRESS_FALLBACK_MS = 2000 // 修饰符组合后备超时
const HOLD_THRESHOLD = 5            // 裸字符激活阈值
const WARMUP_THRESHOLD = 2          // 预热阈值
```

---

## 关键代码路径与文件引用

### 4.1 核心文件

| 文件路径 | 职责 | 行数 |
|---------|------|------|
| `src/commands/voice/index.ts` | 命令定义与元数据 | 20 |
| `src/commands/voice/voice.ts` | 命令实现（启用/禁用逻辑） | 150 |
| `src/voice/voiceModeEnabled.ts` | 功能开关检查（Auth + GrowthBook） | 54 |

### 4.2 服务层

| 文件路径 | 职责 |
|---------|------|
| `src/services/voice.ts` | 音频录制抽象（native/SoX/arecord） |
| `src/services/voiceStreamSTT.ts` | WebSocket STT 连接管理 |
| `src/services/voiceKeyterms.ts` | 领域术语提取（项目名、Git 分支等） |

### 4.3 Hook 层

| 文件路径 | 职责 |
|---------|------|
| `src/hooks/useVoice.ts` | 核心语音逻辑（录制、WebSocket、状态管理） |
| `src/hooks/useVoiceEnabled.ts` | 语音启用状态组合（用户意图 + Auth + GB） |
| `src/hooks/useVoiceIntegration.tsx` | 与输入框集成（按键处理、文本插入） |

### 4.4 UI 层

| 文件路径 | 职责 |
|---------|------|
| `src/context/voice.tsx` | VoiceState React Context |
| `src/components/TextInput.tsx` | 录音波形光标渲染 |
| `src/components/PromptInput/Notifications.tsx` | 录音状态指示器 |
| `src/components/PromptInput/PromptInputFooterLeftSide.tsx` | 语音快捷键提示 |
| `src/components/LogoV2/VoiceModeNotice.tsx` | 语音功能可用通知 |

### 4.5 配置与工具

| 文件路径 | 职责 |
|---------|------|
| `src/tools/ConfigTool/ConfigTool.ts` | `/config` 工具中 voiceEnabled 设置支持 |
| `src/tools/ConfigTool/supportedSettings.ts` | voiceEnabled 配置定义 |
| `src/utils/settings/types.ts` | SettingsSchema 中的 voiceEnabled 字段 |
| `src/utils/settings/changeDetector.ts` | 设置变更通知机制 |
| `src/keybindings/defaultBindings.ts` | 默认空格键绑定 |
| `src/keybindings/schema.ts` | voice:pushToTalk 动作定义 |
| `src/keybindings/validate.ts` | 按键绑定验证规则 |

### 4.6 命令注册

| 文件路径 | 职责 |
|---------|------|
| `src/commands.ts` | 全局命令注册，VOICE_MODE feature flag 控制 |

---

## 依赖与外部交互

### 5.1 外部依赖

| 依赖 | 用途 | 类型 |
|------|------|------|
| `audio-capture-napi` | 原生音频录制（macOS/Linux/Windows） | Native Module |
| `sox` / `arecord` | 备用音频录制方案 | 系统命令 |
| `ws` | WebSocket 客户端 | npm |
| `chokidar` | 设置文件监听 | npm |

### 5.2 内部依赖

```
src/commands/voice/
    ├── index.ts
    │   ├── imports: voiceModeEnabled.js, commands.js types
    │   └── exports: Command definition
    └── voice.ts
        ├── imports: 
        │   ├── useVoice.ts (normalizeLanguageForSTT)
        │   ├── keybindings/shortcutFormat.js (getShortcutDisplay)
        │   ├── services/analytics (logEvent)
        │   ├── utils/auth.js (isAnthropicAuthEnabled)
        │   ├── utils/config.js (getGlobalConfig, saveGlobalConfig)
        │   ├── utils/settings/changeDetector.js
        │   ├── utils/settings/settings.js (getInitialSettings, updateSettingsForSource)
        │   └── voice/voiceModeEnabled.js (isVoiceModeEnabled)
        └── calls: 
            ├── services/voiceStreamSTT.js (isVoiceStreamAvailable)
            ├── services/voice.js (checkRecordingAvailability, checkVoiceDependencies, requestMicrophonePermission)
            └── services/analytics (logEvent)
```

### 5.3 服务交互

```
┌─────────────────────────────────────────────────────────────┐
│                      Anthropic API                          │
│              /api/ws/speech_to_text/voice_stream            │
└──────────────────────────▲──────────────────────────────────┘
                           │ WebSocket
┌──────────────────────────▼──────────────────────────────────┐
│              src/services/voiceStreamSTT.ts                 │
│              (WebSocket 连接管理，STT 协议)                  │
└──────────────────────────▲──────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────┐
│                  src/hooks/useVoice.ts                      │
│              (录制控制，状态机，错误处理)                     │
└──────────────────────────▲──────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────┐
│              src/hooks/useVoiceIntegration.tsx              │
│           (按键处理，与输入框集成，文本插入)                  │
└──────────────────────────▲──────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────┐
│               src/commands/voice/voice.ts                   │
│                 (/voice 命令实现)                           │
└─────────────────────────────────────────────────────────────┘
```

### 5.4 认证依赖

```typescript
// src/voice/voiceModeEnabled.ts
export function isVoiceModeEnabled(): boolean {
  return hasVoiceAuth() && isVoiceGrowthBookEnabled()
}

export function hasVoiceAuth(): boolean {
  if (!isAnthropicAuthEnabled()) return false
  const tokens = getClaudeAIOAuthTokens()
  return Boolean(tokens?.accessToken)
}
```

**认证链**：
1. `isAnthropicAuthEnabled()` - 检查非 3P 环境（非 Bedrock/Vertex/Foundry）
2. `getClaudeAIOAuthTokens()` - 从安全存储获取 OAuth Token
3. `isVoiceGrowthBookEnabled()` - GrowthBook 功能开关 (`tengu_amber_quartz_disabled`)

---

## 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 平台兼容性风险

| 风险 | 影响 | 缓解措施 |
|------|------|---------|
| WSL1/Win10-WSL2 无音频 | 录音不可用 | `probeArecord()` 探测，提供明确错误信息 |
| Windows 无原生模块 | 必须依赖 native audio module | 无 fallback，直接报错 |
| Linux ALSA 无 soundcard | cpal 写入 stderr 污染 | `linuxHasAlsaCards()` 预检查 |

#### 6.1.2 权限与隐私风险

| 风险 | 影响 | 缓解措施 |
|------|------|---------|
| 麦克风权限被拒绝 | 功能无法使用 | 平台特定引导（macOS/Windows/Linux） |
| 远程环境录音 | 无意义且可能泄露 | `isRunningOnHomespace()` 检查 |
| 静默丢弃（Silent Drop） | ~1% 会话音频丢失 | 重放机制（`silentDropRetriedRef`） |

#### 6.1.3 稳定性风险

| 风险 | 影响 | 缓解措施 |
|------|------|---------|
| WebSocket 早期错误 | 连接失败 | 250ms 后退重试（`retryUsedRef`） |
| 会话 sticky 问题 | 特定 CE pod 持续失败 | 重放机制 + 新连接 |
| 按键泄漏 | 裸字符绑定导致输入污染 | `stripTrailing()` 清理 + 验证警告 |

### 6.2 边界条件

#### 6.2.1 输入边界

```typescript
// 最大 keyterms 数量（防止 URL 过长）
const MAX_KEYTERMS = 50

// 音频缓冲区大小（防止内存泄漏）
// ~32KB/s × 60s ≈ 2MB max

// 语言代码验证
const SUPPORTED_LANGUAGE_CODES = new Set([...]) // 20 codes
```

#### 6.2.2 时间边界

```typescript
const FINALIZE_TIMEOUTS_MS = {
  safety: 5_000,    // 绝对上限
  noData: 1_500,    // 无数据超时（静默丢弃检测）
}

const RELEASE_TIMEOUT_MS = 200      // 释放检测
const FOCUS_SILENCE_TIMEOUT_MS = 5_000  // Focus 模式静默超时
```

#### 6.2.3 状态边界

- **idle** → **recording**：按键保持检测通过
- **recording** → **processing**：释放按键或静默超时
- **processing** → **idle**：finalize 完成或错误

### 6.3 改进建议

#### 6.3.1 架构改进

| 建议 | 优先级 | 说明 |
|------|--------|------|
| 提取 Voice 模块为独立包 | 中 | 当前与 CLI 深度耦合，难以单独测试 |
| 统一音频后端抽象 | 中 | native/SoX/arecord 逻辑分散，可提取策略模式 |
| 添加录制持久化选项 | 低 | 允许保存录音文件用于调试 |

#### 6.3.2 可观测性改进

| 建议 | 优先级 | 说明 |
|------|--------|------|
| 添加详细诊断日志 | 中 | 当前仅有基础事件，缺少音频级别/延迟指标 |
| 暴露 WebSocket 指标 | 低 | 连接时间、重试次数、错误码分布 |
| 添加语言回退告警 | 低 | 当 `fellBackFrom` 触发时通知用户 |

#### 6.3.3 用户体验改进

| 建议 | 优先级 | 说明 |
|------|--------|------|
| 可视化录音波形 | 中 | 当前仅有单条光标，可扩展为多 bar 波形 |
| 实时转录预览 | 中 | 当前仅显示最终结果，中间结果已获取但未展示 |
| 语音命令提示 | 低 | 识别 "stop"、"cancel" 等命令词 |

#### 6.3.4 安全改进

| 建议 | 优先级 | 说明 |
|------|--------|------|
| 录音数据内存加密 | 低 | 敏感音频数据在内存中明文存储 |
| 权限最小化 | 低 | 仅在录音时请求麦克风访问 |

### 6.4 测试缺口

当前代码库中**未发现**针对 `src/commands/voice` 的单元测试或集成测试。建议补充：

1. **命令逻辑测试**：`voice.ts` 中的状态切换、错误处理
2. **音频服务测试**：`voice.ts` 服务层的录制启动/停止逻辑
3. **Hook 测试**：`useVoice.ts` 的状态机转换
4. **集成测试**：完整的按键 → 录制 → 转录 → 插入流程

---

## 附录：关键常量参考

```typescript
// 音频参数
RECORDING_SAMPLE_RATE = 16000
RECORDING_CHANNELS = 1
SILENCE_DURATION_SECS = '2.0'
SILENCE_THRESHOLD = '3%'

// 按键检测
RELEASE_TIMEOUT_MS = 200
REPEAT_FALLBACK_MS = 600
FIRST_PRESS_FALLBACK_MS = 2000
HOLD_THRESHOLD = 5
WARMUP_THRESHOLD = 2
RAPID_KEY_GAP_MS = 120

// 网络/WebSocket
KEEPALIVE_INTERVAL_MS = 8_000
FINALIZE_TIMEOUTS_MS = { safety: 5_000, noData: 1_500 }

// UI
AUDIO_LEVEL_BARS = 16
LANG_HINT_MAX_SHOWS = 2
MAX_VOICE_HINT_SHOWS = 3  // footer hint

// 功能限制
MAX_KEYTERMS = 50
```

---

*文档生成时间：2026-03-31*
*研究范围：src/commands/voice 及其直接依赖*
