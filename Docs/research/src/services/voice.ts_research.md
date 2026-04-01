# voice.ts 研究文档

## 场景与职责

`voice.ts` 是 Claude Code 的语音输入服务模块，负责音频录制和设备管理。该模块实现了跨平台的麦克风访问能力，支持 push-to-talk（按住说话）语音输入模式。核心职责：

1. **音频录制**：从麦克风捕获原始 PCM 音频数据
2. **多平台支持**：macOS、Linux、Windows 的音频设备访问
3. **降级策略**：原生模块不可用时使用外部工具（SoX、arecord）
4. **设备检测**：检测音频设备可用性和权限状态
5. **依赖管理**：检查并提示安装必要的音频工具

该模块被 `useVoice.ts` React Hook 调用，为语音输入功能提供底层音频能力。

## 功能点目的

### 1. 原生音频模块支持 (`audio-capture-napi`)
优先使用原生音频捕获模块（基于 cpal）：
- 延迟加载：首次语音按键时才加载（避免启动时阻塞）
- 支持 macOS CoreAudio、Linux ALSA、Windows WASAPI
- 自动静音检测（silence detection）
- 非阻塞异步回调

### 2. 外部工具降级
当原生模块不可用时，按优先级使用外部工具：

**Linux arecord（ALSA）**：
- 优先于 SoX，因为 arecord 是 ALSA 原生工具
- 需要设备探测（probeArecord）验证实际可用性
- 不支持静音检测（适合 push-to-talk）

**SoX rec**：
- 跨平台音频处理工具
- 支持静音检测（自动停止录制）
- 需要 `brew install sox` 或 `apt-get install sox`

### 3. 设备可用性检测
多层检测确保音频设备真实可用：

```
checkRecordingAvailability
├── 远程环境检查（homespace/CLAUDE_CODE_REMOTE）
├── 原生模块检查
├── Windows 无降级路径
├── Linux arecord 探测（probeArecord）
└── SoX 检查
```

### 4. 权限管理
- macOS TCC 权限：通过实际录制触发权限对话框
- 不依赖 TCC API（不可靠），而是信任探测结果
- WSL 特殊处理：区分 WSL1/Win10-WSL2（无音频）和 WSL2+WSLg（有音频）

### 5. 依赖安装提示
检测包管理器并提供安装命令：
- macOS: `brew install sox`
- Ubuntu/Debian: `sudo apt-get install sox`
- Fedora: `sudo dnf install sox`
- Arch: `sudo pacman -S sox`

## 具体技术实现

### 关键常量

```typescript
// 音频格式配置
const RECORDING_SAMPLE_RATE = 16000  // 16kHz，适合语音识别
const RECORDING_CHANNELS = 1          // 单声道

// SoX 静音检测配置
const SILENCE_DURATION_SECS = '2.0'  // 静音 2 秒后停止
const SILENCE_THRESHOLD = '3%'       // 静音阈值（相对于最大音量）
```

### 关键流程

#### 音频模块加载流程
```
loadAudioNapi()
├── 检查 audioNapiPromise 是否已存在（单例）
├── 动态 import('audio-capture-napi')
├── 调用 isNativeAudioAvailable() 触发实际加载
├── 记录加载耗时
└── 缓存模块引用
```

#### arecord 设备探测流程
```
probeArecord()
├── 启动 arecord 进程（输出到 /dev/null）
├── 150ms 超时检测：
│   ├── 进程仍在运行 → 设备可用（ok: true）
│   └── 进程已退出 → 设备不可用（stderr 包含错误原因）
└── 结果缓存（memoized）
```

#### 录制启动流程
```
startRecording(onData, onEnd, options)
├── 尝试原生模块：
│   ├── 检查 isNativeAudioAvailable()
│   ├── Linux 额外检查 /proc/asound/cards
│   ├── 停止任何进行中的录制
│   ├── 启动原生录制（带静音回调）
│   └── 成功 → 返回 true
├── Windows 无降级 → 返回 false
├── Linux 尝试 arecord：
│   ├── 检查 hasCommand('arecord')
│   ├── 检查 probeArecord().ok
│   └── 成功 → 启动 arecord 录制
└── 最后尝试 SoX rec
```

#### SoX 录制启动
```
startSoxRecording(onData, onEnd, options)
├── 构造 rec 命令参数：
│   ├── -q（安静模式）
│   ├── --buffer 1024（小缓冲区，低延迟）
│   ├── -t raw（原始 PCM 格式）
│   ├── -r 16000（采样率）
│   ├── -e signed -b 16（16 位有符号）
│   ├── -c 1（单声道）
│   ├── -（输出到 stdout）
│   └── silence 1 0.1 3% 1 2.0 3%（静音检测）
├── spawn('rec', args)
├── 监听 stdout 数据 → onData(chunk)
├── 监听 close → onEnd()
└── 返回 true
```

#### arecord 录制启动
```
startArecordRecording(onData, onEnd)
├── 构造 arecord 命令参数：
│   ├── -f S16_LE（16 位小端有符号）
│   ├── -r 16000（采样率）
│   ├── -c 1（单声道）
│   ├── -t raw（原始 PCM）
│   ├── -q（安静模式）
│   └── -（stdout）
├── spawn('arecord', args)
├── 监听 stdout 数据 → onData(chunk)
├── 监听 close → onEnd()
└── 返回 true
```

### 平台特殊处理

#### Linux ALSA 检测
```typescript
function linuxHasAlsaCards(): Promise<boolean> {
  return readFile('/proc/asound/cards', 'utf8').then(
    cards => {
      const c = cards.trim()
      return c !== '' && !c.includes('no soundcards')
    },
    () => false,
  )
}
```

#### Windows 路径处理
- 脱水阶段处理多种路径格式（正向斜杠、JSON 转义）
- 水合阶段恢复为运行时路径

#### WSL 音频检测
```typescript
const wslNoAudioReason =
  'Voice mode could not access an audio device in WSL.\n\n' +
  'WSL2 with WSLg (Windows 11) provides audio via PulseAudio — ' +
  'if you are on Windows 10 or WSL1, run Claude Code in native Windows instead.'
```

## 关键代码路径与文件引用

### 核心导出函数

| 函数 | 路径 | 用途 |
|------|------|------|
| `loadAudioNapi` | line 24-36 | 延迟加载原生音频模块 |
| `checkVoiceDependencies` | line 190-227 | 检查语音依赖是否满足 |
| `checkRecordingAvailability` | line 259-328 | 检查录制是否可用 |
| `requestMicrophonePermission` | line 241-257 | 请求麦克风权限（macOS） |
| `startRecording` | line 335-396 | 启动音频录制 |
| `stopRecording` | line 515-525 | 停止音频录制 |

### 内部辅助函数

| 函数 | 路径 | 用途 |
|------|------|------|
| `hasCommand` | line 49-61 | 检查命令是否存在 |
| `probeArecord` | line 75-118 | 探测 arecord 设备可用性 |
| `linuxHasAlsaCards` | line 130-139 | 检查 ALSA 声卡 |
| `detectPackageManager` | line 151-188 | 检测系统包管理器 |
| `startSoxRecording` | line 398-466 | 启动 SoX 录制 |
| `startArecordRecording` | line 468-513 | 启动 arecord 录制 |

### 测试辅助函数

| 函数 | 路径 | 用途 |
|------|------|------|
| `_resetArecordProbeForTesting` | line 120-122 | 重置 arecord 探测缓存 |
| `_resetAlsaCardsForTesting` | line 141-143 | 重置 ALSA 声卡缓存 |

### 依赖文件

| 文件 | 用途 |
|------|------|
| `src/utils/debug.ts` | logForDebugging |
| `src/utils/envUtils.ts` | isEnvTruthy、isRunningOnHomespace |
| `src/utils/log.ts` | logError |
| `src/utils/platform.ts` | getPlatform（检测 WSL） |

### 调用方

| 文件 | 用途 |
|------|------|
| `src/hooks/useVoice.ts` | 主要调用方，实现语音输入 React Hook |
| `src/commands/voice/voice.ts` | 语音命令实现 |

## 依赖与外部交互

### 外部依赖

1. **audio-capture-napi**（可选）
   - 原生 Node.js 模块
   - 基于 cpal 库（Rust）
   - 提供 `isNativeAudioAvailable()`、`startNativeRecording()`、`stopNativeRecording()`

2. **SoX**（可选降级）
   - 跨平台音频处理工具
   - 命令：`rec`（录制）
   - 安装：`brew install sox`、`apt-get install sox` 等

3. **arecord**（Linux 可选降级）
   - ALSA 工具包的一部分
   - 通常随 `alsa-utils` 安装
   - 包名：`alsa-utils`（Ubuntu/Debian）

### 子进程交互

```typescript
// SoX 录制
spawn('rec', [
  '-q', '--buffer', '1024',
  '-t', 'raw', '-r', '16000',
  '-e', 'signed', '-b', '16', '-c', '1', '-',
  'silence', '1', '0.1', '3%', '1', '2.0', '3%'
])

// arecord 录制
spawn('arecord', [
  '-f', 'S16_LE', '-r', '16000', '-c', '1',
  '-t', 'raw', '-q', '-'
])
```

### 环境变量

| 变量 | 用途 |
|------|------|
| `CLAUDE_CODE_REMOTE` | 远程环境标志（禁用语音） |
| `CLAUDE_CODE_TEST_FIXTURES_ROOT` | 测试夹具根目录 |

## 风险、边界与改进建议

### 已知风险

1. **原生模块加载延迟**
   - 首次加载可能阻塞 1-8 秒（冷启动 coreaudiod）
   - 通过延迟加载缓解，但仍影响首次语音体验
   - macOS 上 dlopen 是同步操作，无法完全避免

2. **WSL 音频复杂性**
   - WSL1 和 Win10-WSL2 无音频设备
   - WSL2+WSLg（Win11）通过 PulseAudio RDP 管道提供音频
   - arecord 探测是区分的关键，但逻辑复杂易出错

3. **arecord 探测竞态**
   - 150ms 超时检测可能不准确
   - 系统负载高时可能误判设备不可用
   - 探测结果缓存后不会重新检测

4. **SoX 缓冲区问题**
   - 注释说明：不使用 `--buffer 1024` 时，SoX 可能缓冲数秒数据
   - 已修复，但不同 SoX 版本行为可能有差异

5. **进程清理风险**
   - `stopRecording` 使用 `SIGTERM` 终止子进程
   - 极端情况下可能产生僵尸进程
   - 原生模块录制需要单独处理（nativeRecordingActive 标志）

### 边界条件

1. **并发录制**
   - 代码确保任何先前录制被停止后再启动新录制
   - `nativeRecordingActive` 和 `activeRecorder` 标志管理

2. **权限被拒绝**
   - macOS TCC 拒绝后，`startNativeRecording` 返回 false
   - 降级到外部工具（如果可用）

3. **无音频信号**
   - 静音检测仅用于自动停止
   - push-to-talk 模式禁用静音检测（`silenceDetection: false`）

4. **缓冲区大小**
   - 音频数据通过 stdout 管道传输
   - 大缓冲区可能导致延迟，小缓冲区可能导致 CPU 占用高
   - SoX 使用 1024 样本缓冲区作为平衡

### 改进建议

1. **原生模块预加载**
   - 在后台线程预加载原生模块
   - 减少首次语音按键的延迟
   - 当前：首次按键时才加载

2. **更可靠的设备检测**
   - 使用 PortAudio 或类似库统一设备检测
   - 替代当前的 arecord 探测方案
   - 支持热插拔检测

3. **音频质量配置**
   - 当前固定 16kHz/16-bit/单声道
   - 可配置为更高质量（如 48kHz）用于非语音场景
   - 根据网络条件动态调整

4. **错误恢复**
   - 录制过程中设备断开时自动重试
   - 当前：仅通过 onEnd 回调通知，无自动恢复

5. **权限引导**
   - macOS 权限被拒绝时提供更详细的引导
   - 链接到系统设置或文档

6. **Windows 原生支持增强**
   - 当前 Windows 完全依赖原生模块
   - 考虑添加 Windows 特定的降级方案（如 PowerShell 录制）

7. **音频预处理**
   - 添加噪声抑制、自动增益控制（AGC）
   - 提高语音识别准确率
   - 当前：原始 PCM 直接传输

8. **录制时长限制**
   - 防止意外长时间录制导致内存问题
   - 添加最大录制时长限制（如 5 分钟）
