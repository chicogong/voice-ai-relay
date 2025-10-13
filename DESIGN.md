# Voice AI Relay 技术设计文档

## 目录

- [1. 系统概述](#1-系统概述)
- [2. 架构设计](#2-架构设计)
- [3. 协议设计](#3-协议设计)
- [4. 核心模块](#4-核心模块)
- [5. 回调机制](#5-回调机制)
- [6. 数据流设计](#6-数据流设计)
- [7. 性能优化](#7-性能优化)
- [8. 部署方案](#8-部署方案)
- [附录A：前端实现指南](#附录a前端实现指南)
- [附录B：VAD详细实现](#附录bvad详细实现)

---

## 1. 系统概述

### 1.1 产品定位

Voice AI Relay 是一个**实时语音AI中继系统**，提供语音输入到AI回复的完整链路：

```
录音 → 语音检测(VAD) → 语音识别(ASR) → AI对话(LLM) → 语音合成(TTS) → 播放
```

### 1.2 核心特性

| 特性 | 说明 |
|------|------|
| **实时处理** | 端到端延迟 < 2秒 |
| **极简协议** | 6种消息类型，易于集成 |
| **通用设计** | 支持任何 ASR/LLM/TTS 服务 |
| **回调机制** | 支持自定义处理逻辑 |
| **流式传输** | 音频/文本流式处理 |

### 1.3 技术栈

```yaml
# 推荐技术栈
后端: Python + WebSocket
VAD: WebRTC VAD
ASR: Whisper (本地) / Azure Speech (云端)
LLM: OpenAI GPT / Ollama (本地)
TTS: Edge TTS (免费) / Azure TTS (生产)
部署: Docker + Kubernetes
```

---

## 2. 架构设计

### 2.1 总体架构

```
┌─────────────────────────────────────────────────────────┐
│                      客户端层                             │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐  │
│  │ 浏览器  │  │  移动端 │  │  桌面端 │  │  IoT    │  │
│  └────┬────┘  └────┬────┘  └────┬────┘  └────┬────┘  │
└───────┼───────────┼───────────┼───────────┼──────────┘
        │           │           │           │
        └───────────┴───────────┴───────────┘
                    │ WebSocket
        ┌───────────▼───────────┐
        │      中继服务层        │
        │  ┌─────────────────┐  │
        │  │  WebSocket 网关  │  │
        │  └────────┬────────┘  │
        │           │            │
        │  ┌────────▼────────┐  │
        │  │   会话管理器     │  │
        │  └────────┬────────┘  │
        └───────────┼───────────┘
                    │
        ┌───────────▼───────────┐
        │      处理管道层        │
        │  ┌─────┐  ┌─────┐    │
        │  │ VAD │→ │ ASR │    │
        │  └─────┘  └─────┘    │
        │      ↓       ↓        │
        │  ┌─────┐  ┌─────┐    │
        │  │ LLM │→ │ TTS │    │
        │  └─────┘  └─────┘    │
        └───────────┼───────────┘
                    │
        ┌───────────▼───────────┐
        │     回调插件层         │
        │  ┌─────────────────┐  │
        │  │  业务回调处理器   │  │
        │  └─────────────────┘  │
        └───────────────────────┘
```

### 2.2 核心组件

#### 2.2.1 会话管理器

```python
class SessionManager:
    """会话管理器"""

    def __init__(self):
        self.sessions = {}
        self.callbacks = {}

    def create_session(self, websocket) -> Session:
        """创建会话"""
        pass

    def get_session(self, session_id) -> Session:
        """获取会话"""
        pass

    def register_callback(self, event, callback):
        """注册回调"""
        pass
```

#### 2.2.2 处理管道

```python
class ProcessingPipeline:
    """处理管道"""

    def __init__(self):
        self.vad = VADProcessor()
        self.asr = ASRProcessor()
        self.llm = LLMProcessor()
        self.tts = TTSProcessor()

    async def process_audio(self, audio_data):
        """处理音频数据"""
        # VAD → ASR → LLM → TTS
        pass
```

### 2.3 目录结构

```
voice-ai-relay/
├── server/                 # 服务端
│   ├── core/              # 核心模块
│   │   ├── session.py     # 会话管理
│   │   ├── pipeline.py    # 处理管道
│   │   └── callback.py    # 回调管理
│   ├── processors/        # 处理器
│   │   ├── vad.py
│   │   ├── asr.py
│   │   ├── llm.py
│   │   └── tts.py
│   ├── plugins/           # 插件
│   │   ├── logger.py      # 日志插件
│   │   ├── storage.py     # 存储插件
│   │   └── analytics.py   # 分析插件
│   └── main.py            # 入口
├── client/                # 客户端
│   ├── web/              # 网页端
│   └── sdk/              # SDK
├── config/               # 配置
│   └── config.yaml
└── docs/                 # 文档
```

---

## 3. 协议设计

### 3.1 消息格式

```json
{
  "type": "消息类型",
  "data": "消息内容"
}
```

### 3.2 消息类型

| 类型 | 方向 | 说明 | 示例 |
|------|------|------|------|
| `init` | C→S | 初始化连接 | `{"type":"init"}` |
| `ready` | S→C | 连接就绪 | `{"type":"ready","data":{"session":"id"}}` |
| `audio` | C→S | 音频数据 | `{"type":"audio","data":"base64"}` |
| `text` | S→C | 识别结果 | `{"type":"text","data":"你好"}` |
| `reply` | S→C | AI回复 | `{"type":"reply","data":"你好!"}` |
| `voice` | S→C | 语音回复 | `{"type":"voice","data":"base64"}` |

### 3.3 完整交互流程

```
客户端                    服务器                    回调插件
  │                         │                         │
  ├──→ init ───────────────→│                         │
  │                         ├──→ on_connect ─────────→│
  ←─── ready ←──────────────┤                         │
  │                         │                         │
  ├──→ audio ──────────────→│                         │
  │                         ├──→ on_audio_received ──→│
  │                         │                         │
  │                         │ VAD检测                 │
  │                         ├──→ on_speech_start ────→│
  │                         │                         │
  │                         │ ASR识别                 │
  ←─── text ←───────────────┤                         │
  │                         ├──→ on_text_received ───→│
  │                         │                         │
  │                         │ LLM处理                 │
  ←─── reply ←──────────────┤                         │
  │                         ├──→ on_llm_response ────→│
  │                         │                         │
  │                         │ TTS合成                 │
  ←─── voice ←──────────────┤                         │
  │                         ├──→ on_tts_generated ───→│
  │                         │                         │
```

### 3.4 二进制协议（音频数据）

```
音频帧格式:
┌──────┬──────────┬───────────┐
│ 类型 │   长度   │   数据    │
│ 1B   │   4B     │   NB      │
└──────┴──────────┴───────────┘

类型:
0x01 - PCM音频数据
0x02 - Opus音频数据

长度: 小端序32位整数
数据: 音频原始数据
```

---

## 4. 核心模块

### 4.1 VAD模块（语音活动检测）

#### 4.1.1 VAD概述

**VAD (Voice Activity Detection)** 用于区分音频中的语音和非语音（静音、噪音），是实时对话系统的关键组件。

**作用**：
- 🎯 节省带宽：只传输有语音的音频
- 💰 降低成本：减少ASR/LLM调用次数
- ⚡ 降低延迟：及时触发ASR处理
- 🎭 提升体验：准确判断用户说话的开始和结束

#### 4.1.2 VAD方案选择

| 方案 | 准确率 | 延迟 | CPU | 适用场景 |
|------|--------|------|-----|----------|
| **WebRTC VAD** | ⭐⭐⭐ | <50ms | 极低 | 实时对话（推荐） |
| **Silero VAD** | ⭐⭐⭐⭐⭐ | <100ms | 中等 | 高精度需求 |
| **能量检测** | ⭐⭐ | <10ms | 极低 | 快速原型 |
| **PyAnnote** | ⭐⭐⭐⭐⭐ | <200ms | 高 | 会议场景 |
| **Azure/云端** | ⭐⭐⭐⭐⭐ | <100ms | 无 | 云服务 |

**推荐配置**：
- **客户端（可选）**: 能量检测（预判）
- **服务端（主要）**: WebRTC VAD（实时性）
- **服务端（备用）**: Silero VAD（高精度）

#### 4.1.3 接口设计

```python
class VADProcessor:
    """语音活动检测"""

    def __init__(self, config: dict):
        self.engine = config.get('engine', 'webrtc')  # webrtc / silero / energy
        self.mode = config.get('mode', 2)  # 0(宽松) - 3(严格)

        # 状态追踪
        self.is_speaking = False
        self.speech_frames = 0
        self.silence_frames = 0

        # 阈值配置
        self.speech_threshold = config.get('speech_threshold', 5)  # 连续N帧确认
        self.silence_threshold = config.get('silence_threshold', 20)  # 连续N帧结束

        # 初始化VAD引擎
        self._init_engine()

    def _init_engine(self):
        """初始化VAD引擎"""
        if self.engine == 'webrtc':
            import webrtcvad
            self.vad = webrtcvad.Vad(self.mode)
        elif self.engine == 'silero':
            import torch
            self.vad, utils = torch.hub.load(
                repo_or_dir='snakers4/silero-vad',
                model='silero_vad'
            )
        elif self.engine == 'energy':
            self.vad = None  # 使用自定义能量检测

    def process(self, audio_chunk: bytes) -> dict:
        """
        处理音频块

        Args:
            audio_chunk: PCM16格式音频（20-60ms）

        Returns:
            {
                'is_speech': bool,      # 当前帧是否是语音
                'speech_start': bool,   # 是否是语音开始
                'speech_end': bool,     # 是否是语音结束
                'confidence': float,    # 置信度(0-1)
                'speaking': bool        # 当前是否在说话状态
            }
        """
        if self.engine == 'webrtc':
            return self._process_webrtc(audio_chunk)
        elif self.engine == 'silero':
            return self._process_silero(audio_chunk)
        elif self.engine == 'energy':
            return self._process_energy(audio_chunk)

    def _process_webrtc(self, audio_chunk: bytes) -> dict:
        """WebRTC VAD处理"""
        # 检测当前帧
        is_speech = self.vad.is_speech(audio_chunk, 16000)

        speech_start = False
        speech_end = False

        if is_speech:
            self.speech_frames += 1
            self.silence_frames = 0

            # 检测语音开始
            if not self.is_speaking and self.speech_frames >= self.speech_threshold:
                self.is_speaking = True
                speech_start = True
        else:
            self.silence_frames += 1
            self.speech_frames = 0

            # 检测语音结束
            if self.is_speaking and self.silence_frames >= self.silence_threshold:
                self.is_speaking = False
                speech_end = True

        return {
            'is_speech': is_speech,
            'speech_start': speech_start,
            'speech_end': speech_end,
            'confidence': 0.9 if is_speech else 0.1,
            'speaking': self.is_speaking
        }

    def _process_silero(self, audio_chunk: bytes) -> dict:
        """Silero VAD处理（高精度）"""
        import numpy as np
        import torch

        # PCM16 → float32
        audio = np.frombuffer(audio_chunk, dtype=np.int16).astype(np.float32) / 32768.0
        audio_tensor = torch.from_numpy(audio)

        # 推理
        with torch.no_grad():
            speech_prob = self.vad(audio_tensor, 16000).item()

        is_speech = speech_prob > 0.5

        # 状态追踪（同WebRTC逻辑）
        speech_start = False
        speech_end = False

        if is_speech:
            self.speech_frames += 1
            self.silence_frames = 0
            if not self.is_speaking and self.speech_frames >= self.speech_threshold:
                self.is_speaking = True
                speech_start = True
        else:
            self.silence_frames += 1
            self.speech_frames = 0
            if self.is_speaking and self.silence_frames >= self.silence_threshold:
                self.is_speaking = False
                speech_end = True

        return {
            'is_speech': is_speech,
            'speech_start': speech_start,
            'speech_end': speech_end,
            'confidence': speech_prob,
            'speaking': self.is_speaking
        }

    def _process_energy(self, audio_chunk: bytes) -> dict:
        """能量检测VAD（简单快速）"""
        import numpy as np

        # 计算RMS能量
        audio = np.frombuffer(audio_chunk, dtype=np.int16).astype(np.float32) / 32768.0
        energy = np.sqrt(np.mean(audio**2))

        # 简单阈值判断
        threshold = 0.01
        is_speech = energy > threshold

        # 状态追踪
        speech_start = False
        speech_end = False

        if is_speech:
            self.speech_frames += 1
            self.silence_frames = 0
            if not self.is_speaking and self.speech_frames >= self.speech_threshold:
                self.is_speaking = True
                speech_start = True
        else:
            self.silence_frames += 1
            self.speech_frames = 0
            if self.is_speaking and self.silence_frames >= self.silence_threshold:
                self.is_speaking = False
                speech_end = True

        return {
            'is_speech': is_speech,
            'speech_start': speech_start,
            'speech_end': speech_end,
            'confidence': min(energy / threshold, 1.0),
            'speaking': self.is_speaking
        }

    def reset(self):
        """重置状态"""
        self.is_speaking = False
        self.speech_frames = 0
        self.silence_frames = 0
        if hasattr(self.vad, 'reset_states'):
            self.vad.reset_states()
```

#### 4.1.4 音频分块参数（重要）

**WebRTC VAD 的帧长度要求**

WebRTC VAD 只支持 3 种固定帧长度：

| 帧长度 | 样本数 | 字节数 | 每秒块数 | CPU 消耗 | VAD 准确率 | 推荐场景 |
|-------|--------|--------|----------|---------|-----------|----------|
| **10ms** | 160 | 320 | 100 | ❌ 高 (3倍) | ⚠️ 中 | VoIP 通话 |
| **20ms** | 320 | 640 | 50 | ⚠️ 中高 | ✅ 高 | 低延迟对话 |
| **30ms** ✅ | 480 | 960 | 33.3 | ✅ 标准 | ✅ 高 | **语音AI（推荐）** |

```python
# WebRTC VAD 要求精确的样本数
import webrtcvad

vad = webrtcvad.Vad(2)

# 必须是精确的字节数，否则会报错
frame_10ms = pcm_bytes[:320]   # 160 samples × 2 bytes
frame_20ms = pcm_bytes[:640]   # 320 samples × 2 bytes
frame_30ms = pcm_bytes[:960]   # 480 samples × 2 bytes ✅

# 错误示例
frame_25ms = pcm_bytes[:800]   # ❌ 不支持！会抛出异常
```

**为什么推荐 30ms？**

1. **性能优势**
```
10ms vs 30ms 性能对比：
┌─────────────┬──────────┬──────────┬─────────┐
│   指标      │  10ms    │  30ms    │  差异   │
├─────────────┼──────────┼──────────┼─────────┤
│ CPU消耗     │  100%    │   33%    │  3倍    │
│ 网络包数    │  100个/s │   33个/s │  3倍    │
│ 内存占用    │  230%    │  100%    │  2.3倍  │
│ VAD准确率   │   85%    │   92%    │  +7%    │
│ 并发能力    │   300    │  1000    │  3.3倍  │
└─────────────┴──────────┴──────────┴─────────┘
```

2. **延迟分析**
```
语音 AI 完整链路延迟：
┌────────────┬──────────┬─────────┐
│   环节     │  耗时    │  占比   │
├────────────┼──────────┼─────────┤
│ 音频分块   │  30ms    │  1.5%   │ ← 优化无意义
│ VAD检测    │  750ms   │  37.5%  │
│ ASR识别    │  500ms   │  25.0%  │
│ LLM生成    │  800ms   │  40.0%  │
│ TTS合成    │  200ms   │  10.0%  │
│ 网络传输   │  50ms    │  2.5%   │
├────────────┼──────────┼─────────┤
│ 总计       │ 2330ms   │ 100%    │
└────────────┴──────────┴─────────┘

10ms 只能节省 20ms，占总延迟不到 1%
但 CPU 消耗增加 200%！
```

3. **VAD 准确率对比**
```python
# 10ms: 160 samples - 数据量少，噪音影响大
短时能量: E = sum(x²) for x in samples[:160]  # 容易误判
频谱特征: 不足以提取稳定特征
过零率: 统计不准确

# 30ms: 480 samples - 数据量足够，判断准确
短时能量: E = sum(x²) for x in samples[:480]  # 更稳定
频谱特征: 足够提取完整特征
过零率: 统计可靠

实测误报率:
  10ms: 8-10%  (噪音、咳嗽等误判)
  30ms: 3-5%   (准确识别语音)
```

4. **网络开销对比**
```
10ms 方案每秒传输：
  数据: 320 bytes × 100 = 32000 bytes
  头部: ~64 bytes × 100 = 6400 bytes (JSON 包装 + WebSocket frame)
  Base64开销: 32000 × 0.33 = 10560 bytes
  总计: 48960 bytes/s ≈ 48 KB/s

30ms 方案每秒传输：
  数据: 960 bytes × 33 = 31680 bytes
  头部: ~64 bytes × 33 = 2112 bytes
  Base64开销: 31680 × 0.33 = 10454 bytes
  总计: 44246 bytes/s ≈ 43 KB/s

10ms 多传输 10.7% 的数据
```

5. **人耳感知阈值**
```
人耳对延迟的感知：
  < 20ms:  完全无感
  20-50ms: 几乎无感
  50-100ms: 轻微可感
  100-200ms: 明显延迟

30ms 完全在无感知范围内！
```

**特殊场景配置**

```yaml
# 场景1: 极低延迟 VoIP（不推荐用于语音AI）
vad:
  frame_duration: 10
  speech_threshold: 3
  silence_threshold: 10
  # 代价: CPU 3倍、并发能力降低 60%

# 场景2: 平衡场景（推荐：语音AI）
vad:
  frame_duration: 30       # ✅ 推荐
  speech_threshold: 5      # 150ms 确认开始
  silence_threshold: 20    # 600ms 确认结束

# 场景3: 带宽受限（移动网络）
# 注意: WebRTC VAD 不支持 60ms！
# 方案: 使用 30ms + Opus 压缩
vad:
  frame_duration: 30
  compression: opus
  bitrate: 16000           # 16 kbps
```

#### 4.1.5 完整配置参数

```yaml
audio:
  sample_rate: 16000       # 采样率 (Hz)
  channels: 1              # 单声道
  format: "pcm16"          # 格式

vad:
  # VAD引擎选择
  engine: webrtc           # webrtc / silero / energy / azure

  # WebRTC VAD配置
  mode: 2                  # 0(宽松) - 3(严格)
  frame_duration: 30       # ✅ 推荐 30ms (10/20/30)

  # 状态追踪参数（基于帧数）
  speech_threshold: 5      # 连续5帧(150ms)确认开始
  silence_threshold: 20    # 连续20帧(600ms)确认结束

  # Silero VAD配置（高精度场景）
  silero:
    threshold: 0.5         # 语音概率阈值
    min_speech_duration: 250  # 最小语音时长(ms)
    min_silence_duration: 500 # 最小静音时长(ms)

  # 能量检测配置（简单场景）
  energy:
    threshold: 0.01        # 能量阈值
    adaptive: true         # 自适应阈值
```

#### 4.1.6 使用示例

```python
# 初始化VAD（推荐 30ms）
vad_config = {
    'engine': 'webrtc',
    'mode': 2,
    'frame_duration': 30,        # ✅ 30ms（推荐）
    'speech_threshold': 5,       # 连续5帧(150ms)确认开始
    'silence_threshold': 20      # 连续20帧(600ms)确认结束
}
vad = VADProcessor(vad_config)

# 音频处理循环
audio_buffer = []

while True:
    # 读取音频帧 (30ms @ 16kHz = 480 samples = 960 bytes)
    pcm_frame = read_audio_frame()  # 必须是精确的 960 bytes

    # 验证帧大小
    if len(pcm_frame) != 960:
        print(f"警告: 帧大小错误 {len(pcm_frame)}, 需要 960 bytes")
        continue

    # VAD处理
    result = vad.process(pcm_frame)

    if result['speech_start']:
        print("🎤 用户开始说话")
        audio_buffer = []

    if result['speaking']:
        # 累积音频
        audio_buffer.append(pcm_frame)

    if result['speech_end']:
        print(f"🔇 用户停止说话（时长: {len(audio_buffer) * 30}ms）")
        # 发送到ASR
        complete_audio = b''.join(audio_buffer)
        text = await asr.recognize(complete_audio)
        print(f"识别结果: {text}")
        audio_buffer = []
```

#### 4.1.7 混合VAD策略（生产环境推荐）

```python
class HybridVAD:
    """混合VAD - 结合多种方法"""

    def __init__(self):
        # 第一级：能量检测（快速预判）
        self.energy_vad = VADProcessor({'engine': 'energy'})

        # 第二级：WebRTC VAD（主要判断）
        self.webrtc_vad = VADProcessor({'engine': 'webrtc', 'mode': 2})

        # 第三级：Silero VAD（高噪音环境按需启用）
        self.silero_vad = None

        # 环境检测
        self.noise_level = 0

    def process(self, audio_chunk: bytes) -> dict:
        """多级处理"""
        results = []

        # Level 1: 能量检测（始终执行，最快）
        energy_result = self.energy_vad.process(audio_chunk)

        # Level 2: WebRTC VAD（能量通过后执行）
        if energy_result['energy'] > 0.002:
            webrtc_result = self.webrtc_vad.process(audio_chunk)
            return webrtc_result

        return energy_result
```

#### 4.1.7 性能指标

| 引擎 | 延迟 | CPU占用 | 内存占用 | 准确率 | 推荐场景 |
|------|------|---------|----------|--------|----------|
| WebRTC | <10ms | <1% | <10MB | 85-90% | ✅ 实时对话 |
| Silero | <50ms | 5-10% | ~100MB | 95%+ | 高精度/高噪音 |
| 能量检测 | <5ms | <0.5% | <1MB | 70-80% | 简单场景 |
| 混合策略 | <15ms | 1-2% | <20MB | 90%+ | ✅ 生产环境 |

#### 4.1.8 VAD完整实现

详细实现请参考：[VAD_IMPLEMENTATION.md](./VAD_IMPLEMENTATION.md)

包含以下内容：
- ✅ WebRTC VAD完整实现（Python + JavaScript）
- ✅ Silero VAD实现（流式和批处理）
- ✅ 10种VAD方案对比（PyAnnote、NeMo、SpeechBrain等）
- ✅ 频谱分析VAD、自定义LSTM VAD
- ✅ 唤醒词+VAD组合方案
- ✅ 完整的WebSocket集成代码
- ✅ 性能优化和参数调优指南

### 4.2 ASR模块

#### 4.2.1 接口设计

```python
class ASRProcessor:
    """语音识别"""

    def __init__(self, config: dict):
        self.engine = config.get('engine', 'whisper')
        self.model = config.get('model', 'base')

    async def recognize(self, audio_data: bytes) -> str:
        """
        识别音频
        返回: 识别文本
        """
        pass

    async def stream_recognize(self, audio_stream) -> AsyncGenerator[str]:
        """流式识别"""
        pass
```

#### 4.2.2 端点检测（Endpoint Detection）

**核心问题**：VAD检测到语音结束后，如何判断用户是否真的说完了？

```
错误示例1：
  用户: "今天天气..." [停顿思考] "怎么样"
  系统: 在停顿时就发送"今天天气" → ASR → LLM
  问题: 句子不完整，LLM回复不准确

错误示例2：
  用户: "帮我查一下，嗯..." [说话卡顿]
  系统: 在"嗯"后就发送
  问题: 用户还没说完

正确示例：
  用户: "今天天气怎么样" [明确停顿]
  系统: 确认完整句子，发送到LLM
```

---

#### 4.2.3 端点检测策略

**策略1：VAD + 静音时长（基础）**

```python
class BasicEndpointDetector:
    """基于VAD和静音时长的端点检测"""

    def __init__(self, config: dict):
        # VAD静音阈值（已在VAD模块配置）
        self.silence_threshold = config.get('silence_threshold', 20)  # 20帧=600ms

        # 额外的端点检测时长（更保守）
        self.endpoint_silence_ms = config.get('endpoint_silence_ms', 800)  # 800ms

        # 最小语音时长（太短认为是误触）
        self.min_speech_duration_ms = config.get('min_speech_duration_ms', 500)

        # 最大语音时长（超时强制结束）
        self.max_speech_duration_ms = config.get('max_speech_duration_ms', 30000)

    def is_endpoint(self, vad_result: dict, speech_duration_ms: int) -> tuple[bool, str]:
        """
        判断是否到达端点

        Args:
            vad_result: VAD结果 {'speech_end': bool, 'silence_duration_ms': int, ...}
            speech_duration_ms: 当前语音持续时长

        Returns:
            (is_endpoint: bool, reason: str)
        """
        # 1. 检查最小时长
        if speech_duration_ms < self.min_speech_duration_ms:
            return False, "too_short"

        # 2. VAD检测到语音结束
        if vad_result.get('speech_end'):
            silence_ms = vad_result.get('silence_duration_ms', 0)

            # 额外等待一段时间，确保真的说完了
            if silence_ms >= self.endpoint_silence_ms:
                return True, "silence_confirmed"
            else:
                return False, "waiting_confirmation"

        # 3. 超时强制结束
        if speech_duration_ms >= self.max_speech_duration_ms:
            return True, "timeout"

        return False, "speaking"
```

**配置参数**：
```yaml
endpoint_detection:
  # 端点检测静音时长（比VAD的silence_threshold更长）
  endpoint_silence_ms: 800       # VAD确认后再等800ms

  # 最小语音时长（太短认为误触）
  min_speech_duration_ms: 500    # 500ms以下忽略

  # 最大语音时长（超时强制）
  max_speech_duration_ms: 30000  # 30秒
```

---

**策略2：能量衰减检测（进阶）**

```python
class EnergyDecayDetector:
    """基于能量衰减的端点检测"""

    def __init__(self, config: dict):
        self.silence_threshold = config.get('silence_threshold', 20)
        self.energy_decay_window = config.get('energy_decay_window', 10)  # 检测最近10帧
        self.decay_threshold = config.get('decay_threshold', 0.3)  # 能量衰减30%

    def is_endpoint(self, vad_result: dict, recent_energies: list[float]) -> tuple[bool, str]:
        """
        通过能量衰减判断端点

        原理：
        - 用户说完后，音量会逐渐降低（拖音、气音）
        - 检测最近N帧的能量是否呈衰减趋势
        """
        if not vad_result.get('speech_end'):
            return False, "speaking"

        if len(recent_energies) < self.energy_decay_window:
            return False, "insufficient_data"

        # 计算能量衰减率
        window = recent_energies[-self.energy_decay_window:]
        first_half_avg = sum(window[:5]) / 5
        second_half_avg = sum(window[5:]) / 5

        if first_half_avg == 0:
            return False, "no_energy"

        decay_rate = (first_half_avg - second_half_avg) / first_half_avg

        # 能量明显衰减 → 用户说完了
        if decay_rate >= self.decay_threshold:
            return True, "energy_decay"

        return False, "waiting"
```

---

**策略3：ASR中间结果判断（最准确）**

```python
class ASRPartialResultDetector:
    """基于ASR中间结果的端点检测"""

    def __init__(self, config: dict):
        # 句子完整性判断
        self.sentence_end_marks = {'。', '！', '？', '...'}
        self.comma_threshold = 2  # 连续2个逗号认为是停顿

        # 最小完整句子长度
        self.min_sentence_length = config.get('min_sentence_length', 5)

    def is_endpoint(self, partial_text: str, vad_result: dict) -> tuple[bool, str]:
        """
        使用ASR的中间识别结果判断端点

        原理：
        - 流式ASR会实时返回部分识别结果
        - 判断识别文本是否构成完整句子
        """
        if not vad_result.get('speech_end'):
            return False, "speaking"

        # 1. 检查句子结束标点
        if any(partial_text.endswith(mark) for mark in self.sentence_end_marks):
            if len(partial_text) >= self.min_sentence_length:
                return True, "sentence_complete"

        # 2. 检查是否有多个逗号停顿
        comma_count = partial_text.count('，')
        if comma_count >= self.comma_threshold:
            # 最后一个逗号后面有内容，认为是完整表达
            last_comma_index = partial_text.rfind('，')
            remaining = partial_text[last_comma_index+1:].strip()
            if len(remaining) >= 3:  # 至少3个字
                return True, "multi_clause"

        # 3. 检查语气词（通常在句尾）
        ending_particles = ['吧', '呢', '啊', '呀', '吗', '嘛']
        if any(partial_text.endswith(particle) for particle in ending_particles):
            return True, "particle_ending"

        # 4. 检查疑问词（通常构成完整疑问句）
        question_words = ['什么', '哪里', '怎么', '为什么', '多少', '几']
        if any(word in partial_text for word in question_words):
            # 疑问句通常较短就完整
            if len(partial_text) >= 4:
                return True, "question_complete"

        return False, "incomplete"
```

**使用示例**：
```python
# 流式ASR + 端点检测
async def stream_asr_with_endpoint(audio_stream):
    """
    流式识别 + 端点检测

    工作流程：
    1. VAD检测到语音开始 → 开始积累音频
    2. 同时启动流式ASR，获取中间结果
    3. VAD检测到静音 + ASR中间结果判断 → 确认端点
    4. 发送完整文本到LLM
    """
    detector = ASRPartialResultDetector(config)

    speech_buffer = []
    partial_text = ""

    async for audio_chunk, vad_result in audio_stream:
        # 收集音频
        if vad_result['speaking']:
            speech_buffer.append(audio_chunk)

            # 流式识别（每N帧识别一次）
            if len(speech_buffer) % 10 == 0:
                audio_data = b''.join(speech_buffer)
                partial_text = await asr.recognize_partial(audio_data)
                print(f"📝 中间结果: {partial_text}")

        # 端点检测
        is_end, reason = detector.is_endpoint(partial_text, vad_result)

        if is_end:
            print(f"✅ 端点确认: {reason}")

            # 最终识别
            final_audio = b''.join(speech_buffer)
            final_text = await asr.recognize(final_audio)

            print(f"📄 最终文本: {final_text}")

            # 发送到LLM
            await send_to_llm(final_text)

            # 重置
            speech_buffer = []
            partial_text = ""
```

---

**策略4：混合策略（推荐）**

```python
class HybridEndpointDetector:
    """混合策略端点检测（推荐用于生产）"""

    def __init__(self, config: dict):
        self.basic_detector = BasicEndpointDetector(config)
        self.energy_detector = EnergyDecayDetector(config)
        self.asr_detector = ASRPartialResultDetector(config)

        # 策略权重
        self.weights = {
            'vad_silence': 0.4,      # VAD静音检测
            'energy_decay': 0.3,     # 能量衰减
            'asr_completeness': 0.3  # ASR完整性
        }

    def is_endpoint(
        self,
        vad_result: dict,
        recent_energies: list[float],
        partial_text: str,
        speech_duration_ms: int
    ) -> tuple[bool, str, float]:
        """
        混合判断

        Returns:
            (is_endpoint: bool, reason: str, confidence: float)
        """
        scores = {}

        # 1. VAD静音检测
        is_end_1, reason_1 = self.basic_detector.is_endpoint(vad_result, speech_duration_ms)
        scores['vad_silence'] = 1.0 if is_end_1 else 0.0

        # 2. 能量衰减检测
        is_end_2, reason_2 = self.energy_detector.is_endpoint(vad_result, recent_energies)
        scores['energy_decay'] = 1.0 if is_end_2 else 0.0

        # 3. ASR完整性检测
        is_end_3, reason_3 = self.asr_detector.is_endpoint(partial_text, vad_result)
        scores['asr_completeness'] = 1.0 if is_end_3 else 0.0

        # 加权求和
        confidence = sum(scores[k] * self.weights[k] for k in scores)

        # 阈值判断
        is_endpoint = confidence >= 0.6  # 60%置信度

        reasons = [
            f"vad={reason_1}",
            f"energy={reason_2}",
            f"asr={reason_3}"
        ]

        return is_endpoint, " | ".join(reasons), confidence
```

---

#### 4.2.4 实际应用场景

**场景1：正常对话**
```
用户: "今天天气怎么样" [停顿800ms]

VAD: speech_end=True, silence=800ms
能量: 最近10帧能量衰减35%
ASR: "今天天气怎么样" (有疑问词，长度=7)

→ 判断: 端点确认 ✅
→ 置信度: 0.4(VAD) + 0.3(能量) + 0.3(ASR) = 1.0
```

**场景2：思考停顿**
```
用户: "今天天气" [停顿500ms思考] "怎么样"

VAD: speech_end=True, silence=500ms (未达到800ms)
能量: 衰减不明显（用户只是停顿）
ASR: "今天天气" (无结束标点，长度=4，偏短)

→ 判断: 继续等待 ⏳
→ 置信度: 0.0(VAD) + 0.0(能量) + 0.0(ASR) = 0.0

[用户继续说话]
用户: "怎么样"
ASR: "今天天气怎么样"

→ 判断: 端点确认 ✅
```

**场景3：说话卡顿**
```
用户: "帮我查一下，嗯" [停顿]

VAD: speech_end=True, silence=800ms
能量: 衰减明显（说完"嗯"后没声音）
ASR: "帮我查一下，嗯" (有逗号但不完整)

→ 判断: 继续等待 ⏳ (ASR检测不完整)
→ 置信度: 0.4(VAD) + 0.3(能量) + 0.0(ASR) = 0.7

[等待1秒后]
→ 判断: 超时确认 ✅ (用户可能说完了)
```

**场景4：长句子**
```
用户: "今天北京的天气怎么样，还有明天会不会下雨，我要不要带伞"

VAD: speaking...
ASR中间结果: "今天北京的天气怎么样，" (有逗号)

→ 判断: 继续等待 ⏳ (句子未完)

[用户继续]
ASR: "今天北京的天气怎么样，还有明天会不会下雨，我要不要带伞"

VAD: speech_end=True
ASR: 句子完整（有疑问词"要不要"）

→ 判断: 端点确认 ✅
```

---

#### 4.2.5 配置推荐

**开发测试环境（快速响应）**：
```yaml
endpoint_detection:
  strategy: basic                  # 基础策略
  endpoint_silence_ms: 600         # 600ms静音确认（较短）
  min_speech_duration_ms: 300
  max_speech_duration_ms: 20000
```

**生产环境（准确优先）**：
```yaml
endpoint_detection:
  strategy: hybrid                 # 混合策略
  endpoint_silence_ms: 800         # 800ms静音确认
  min_speech_duration_ms: 500
  max_speech_duration_ms: 30000

  # 混合策略权重
  weights:
    vad_silence: 0.4
    energy_decay: 0.3
    asr_completeness: 0.3

  # 端点置信度阈值
  confidence_threshold: 0.6        # 60%置信度确认
```

**客服场景（更保守）**：
```yaml
endpoint_detection:
  strategy: hybrid
  endpoint_silence_ms: 1000        # 1秒确认（更保守）
  min_speech_duration_ms: 800

  # 提高ASR完整性权重
  weights:
    vad_silence: 0.3
    energy_decay: 0.2
    asr_completeness: 0.5          # ASR完整性更重要

  confidence_threshold: 0.7        # 70%置信度
```

---

#### 4.2.6 性能对比

| 策略 | 准确率 | 延迟 | 复杂度 | 推荐场景 |
|------|--------|------|--------|----------|
| **VAD静音** | 75% | 600-800ms | 低 | 开发测试 |
| **能量衰减** | 80% | 600-800ms | 中 | 安静环境 |
| **ASR中间结果** | 90% | 800-1000ms | 高 | 生产环境 |
| **混合策略** | 95%+ | 800-1000ms | 高 | 生产推荐 ⭐ |

**错误类型统计**：
```
基础VAD策略：
  过早结束: 15%（用户停顿被误判）
  延迟结束: 10%（等待过长）

混合策略：
  过早结束: 3%
  延迟结束: 2%
```

---

#### 4.2.7 配置参数

```yaml
asr:
  engine: whisper          # whisper / azure / google
  model: base              # tiny/base/small/medium/large
  language: zh-CN
  enable_streaming: true   # 启用流式识别
  chunk_size: 500          # 流式块大小(ms)

  # 端点检测配置
  endpoint_detection:
    enabled: true
    strategy: hybrid       # basic / energy / asr / hybrid

    # 基础参数
    endpoint_silence_ms: 800
    min_speech_duration_ms: 500
    max_speech_duration_ms: 30000

    # 混合策略权重（仅hybrid时有效）
    weights:
      vad_silence: 0.4
      energy_decay: 0.3
      asr_completeness: 0.3

    confidence_threshold: 0.6
```

---

### 4.3 LLM模块

#### 4.3.1 接口设计

```python
class LLMProcessor:
    """大语言模型"""

    def __init__(self, config: dict):
        self.provider = config.get('provider', 'openai')
        self.model = config.get('model', 'gpt-3.5-turbo')

    async def generate(self, text: str, context: list) -> str:
        """
        生成回复
        参数:
            text: 输入文本
            context: 对话历史
        返回: 回复文本
        """
        pass

    async def stream_generate(self, text: str) -> AsyncGenerator[str]:
        """流式生成"""
        pass
```

#### 4.3.2 配置参数

```yaml
llm:
  provider: openai         # openai / anthropic / local
  model: gpt-3.5-turbo
  temperature: 0.7
  max_tokens: 200
  enable_streaming: true   # 启用流式输出
  system_prompt: "你是一个有帮助的助手"
```

### 4.4 TTS模块

#### 4.4.1 接口设计

```python
class TTSProcessor:
    """语音合成"""

    def __init__(self, config: dict):
        self.engine = config.get('engine', 'edge-tts')
        self.voice = config.get('voice', 'zh-CN-XiaoxiaoNeural')

    async def synthesize(self, text: str) -> bytes:
        """
        合成语音
        返回: MP3音频数据
        """
        pass

    async def stream_synthesize(self, text: str) -> AsyncGenerator[bytes]:
        """流式合成"""
        pass
```

#### 4.4.2 配置参数

```yaml
tts:
  engine: edge-tts         # edge-tts / azure / google
  voice: zh-CN-XiaoxiaoNeural
  speed: 1.0
  pitch: 0
  enable_streaming: true   # 启用流式合成
```

---

### 4.6 语义分句模块（Semantic Sentence Segmentation）

#### 4.6.1 模块概述

**作用**：将LLM流式输出的文本智能切分为语义完整的句子，用于：
1. **句子级TTS**：逐句合成，降低延迟
2. **断点控制**：在合适的位置暂停/打断
3. **显示优化**：按句子渐进显示，体验更好

**核心问题**：
- 中文标点不规范（如缺少句号）
- 口语化表达（如"嗯"、"呃"等填充词）
- 长句子需要智能切分

---

#### 4.6.2 分句策略

**策略1：标点符号分句（基础）**

```python
class PunctuationSegmenter:
    """基于标点符号的分句器"""

    # 句子结束标点
    SENTENCE_END = {'。', '！', '？', '...', '；'}

    # 可选结束标点（需要上下文判断）
    OPTIONAL_END = {'，', '\n', '、'}

    def segment(self, text: str) -> list[str]:
        """
        分句

        输入: "今天天气不错。适合出门。"
        输出: ["今天天气不错。", "适合出门。"]
        """
        sentences = []
        buffer = ""

        for char in text:
            buffer += char
            if char in self.SENTENCE_END:
                sentences.append(buffer.strip())
                buffer = ""

        # 剩余内容
        if buffer.strip():
            sentences.append(buffer.strip())

        return sentences
```

**策略2：语义分句（进阶）**

```python
class SemanticSegmenter:
    """基于语义的智能分句器"""

    def __init__(self):
        # 连接词（不应该断句）
        self.conjunctions = {'但是', '然而', '因此', '所以', '而且', '并且'}

        # 最小句子长度（字数）
        self.min_length = 5

        # 最大句子长度（字数）
        self.max_length = 50

    def segment(self, text: str) -> list[str]:
        """
        智能分句

        处理规则：
        1. 遇到句号/问号/感叹号 → 强制断句
        2. 逗号 + 句子长度>20字 → 断句
        3. 换行符 → 断句
        4. 连接词前后不断句
        5. 句子<5字 → 与下一句合并
        6. 句子>50字 → 在逗号处强制断句
        """
        sentences = []
        buffer = ""

        for i, char in enumerate(text):
            buffer += char

            # 1. 强制断句标点
            if char in {'。', '！', '？'}:
                if len(buffer) >= self.min_length:
                    sentences.append(buffer.strip())
                    buffer = ""

            # 2. 逗号断句（需满足条件）
            elif char == '，':
                # 检查后续是否有连接词
                next_word = text[i+1:i+3] if i+2 < len(text) else ""
                if next_word not in self.conjunctions:
                    # 句子足够长，断句
                    if len(buffer) >= 20:
                        sentences.append(buffer.strip())
                        buffer = ""

            # 3. 换行断句
            elif char == '\n':
                if len(buffer.strip()) >= self.min_length:
                    sentences.append(buffer.strip())
                    buffer = ""

            # 4. 超长强制断句
            elif len(buffer) >= self.max_length:
                # 在最近的逗号处断句
                last_comma = buffer.rfind('，')
                if last_comma > 0:
                    sentences.append(buffer[:last_comma+1].strip())
                    buffer = buffer[last_comma+1:]

        # 处理剩余
        if buffer.strip() and len(buffer) >= self.min_length:
            sentences.append(buffer.strip())

        return sentences
```

**策略3：流式分句（实时）**

```python
class StreamSegmenter:
    """流式分句器，适配LLM流式输出"""

    def __init__(self):
        self.buffer = ""
        self.segmenter = SemanticSegmenter()

    async def add_chunk(self, chunk: str) -> list[str]:
        """
        添加文本块，返回完整句子

        示例：
            add_chunk("今天")      → []
            add_chunk("天气")      → []
            add_chunk("不错。")    → ["今天天气不错。"]
            add_chunk("适合")      → []
            add_chunk("出门。")    → ["适合出门。"]
        """
        self.buffer += chunk

        # 检查是否有完整句子
        sentences = []

        # 查找最后一个句子结束标点
        last_end = max(
            self.buffer.rfind('。'),
            self.buffer.rfind('！'),
            self.buffer.rfind('？')
        )

        if last_end >= 0:
            # 提取完整句子
            complete_text = self.buffer[:last_end+1]
            self.buffer = self.buffer[last_end+1:]

            # 分句
            sentences = self.segmenter.segment(complete_text)

        return sentences

    def flush(self) -> list[str]:
        """
        冲刷缓冲区，返回所有剩余句子
        （在LLM输出完成时调用）
        """
        if self.buffer.strip():
            sentences = self.segmenter.segment(self.buffer)
            self.buffer = ""
            return sentences
        return []
```

---

#### 4.6.3 使用示例

```python
# 示例：与LLM + TTS集成
async def stream_llm_with_sentence_tts(prompt: str):
    """LLM流式输出 + 语义分句 + 句子级TTS"""

    segmenter = StreamSegmenter()

    # LLM流式输出
    async for chunk in llm.stream_generate(prompt):
        # 添加到分句器
        sentences = await segmenter.add_chunk(chunk)

        # 对每个完整句子进行TTS
        for sentence in sentences:
            print(f"📝 完整句子: {sentence}")

            # TTS合成
            audio = await tts.synthesize(sentence)

            # 发送给客户端
            await websocket.send_json({
                "type": "voice",
                "data": base64.b64encode(audio).decode(),
                "text": sentence
            })

    # 处理最后剩余的内容
    remaining = segmenter.flush()
    for sentence in remaining:
        audio = await tts.synthesize(sentence)
        await websocket.send_json({
            "type": "voice",
            "data": base64.b64encode(audio).decode(),
            "text": sentence
        })
```

---

#### 4.6.4 配置参数

```yaml
semantic_segmentation:
  enabled: true
  strategy: semantic        # punctuation / semantic / ml

  # 语义分句参数
  min_sentence_length: 5    # 最小句子长度（字）
  max_sentence_length: 50   # 最大句子长度（字）
  auto_break_at: 20         # 逗号处自动断句的长度阈值

  # 连接词（不断句）
  conjunctions:
    - 但是
    - 然而
    - 因此
    - 所以
    - 而且
```

---

### 4.7 意图识别模块（Intent Recognition）

#### 4.7.1 模块概述

**作用**：识别用户语音输入的意图，用于：
1. **路由分发**：将不同意图分发到不同处理器
2. **快速响应**：高频意图直接返回，无需调用LLM
3. **业务扩展**：触发特定业务逻辑（查询、订单、控制等）
4. **上下文理解**：理解多轮对话意图

**识别维度**：
- **意图类型**：问答/指令/闲聊/查询/控制
- **领域分类**：天气/时间/音乐/导航/购物...
- **情感倾向**：正面/负面/中性
- **紧急程度**：普通/重要/紧急

---

#### 4.7.2 意图分类体系

```python
from enum import Enum

class IntentType(Enum):
    """意图类型"""
    QUESTION = "question"        # 问答：今天天气怎么样
    COMMAND = "command"          # 指令：打开音乐
    CHITCHAT = "chitchat"        # 闲聊：你好/谢谢
    QUERY = "query"              # 查询：我的订单
    CONTROL = "control"          # 控制：音量调大
    UNKNOWN = "unknown"          # 未知

class IntentDomain(Enum):
    """意图领域"""
    WEATHER = "weather"          # 天气
    TIME = "time"                # 时间日期
    MUSIC = "music"              # 音乐
    NAVIGATION = "navigation"    # 导航
    SHOPPING = "shopping"        # 购物
    SMART_HOME = "smart_home"    # 智能家居
    GENERAL = "general"          # 通用

class Intent:
    """意图对象"""
    def __init__(self):
        self.type: IntentType = None         # 意图类型
        self.domain: IntentDomain = None     # 意图领域
        self.confidence: float = 0.0         # 置信度(0-1)
        self.entities: dict = {}             # 实体（时间、地点等）
        self.emotion: str = "neutral"        # 情感
```

---

#### 4.7.3 识别策略

**策略1：规则匹配（快速）**

```python
class RuleBasedIntentRecognizer:
    """基于规则的意图识别器"""

    def __init__(self):
        # 意图规则库
        self.rules = {
            # 天气查询
            IntentDomain.WEATHER: {
                'keywords': ['天气', '气温', '下雨', '晴天', '温度'],
                'patterns': [
                    r'.*天气.*',
                    r'.*会.*下雨.*',
                    r'.*温度.*多少.*'
                ]
            },

            # 时间查询
            IntentDomain.TIME: {
                'keywords': ['几点', '时间', '现在', '今天', '日期'],
                'patterns': [
                    r'现在几点.*',
                    r'今天.*号.*',
                    r'.*星期几.*'
                ]
            },

            # 音乐控制
            IntentDomain.MUSIC: {
                'keywords': ['音乐', '歌曲', '播放', '暂停', '下一首'],
                'patterns': [
                    r'播放.*',
                    r'.*音乐.*',
                    r'暂停.*'
                ]
            },

            # 闲聊
            IntentType.CHITCHAT: {
                'keywords': ['你好', '谢谢', '再见', '名字'],
                'patterns': [
                    r'你好.*',
                    r'.*名字.*',
                    r'谢谢.*'
                ]
            }
        }

    def recognize(self, text: str) -> Intent:
        """
        识别意图

        输入: "今天天气怎么样"
        输出: Intent(domain=WEATHER, type=QUESTION, confidence=0.95)
        """
        import re

        intent = Intent()
        max_score = 0

        for domain, rule in self.rules.items():
            score = 0

            # 关键词匹配
            for keyword in rule.get('keywords', []):
                if keyword in text:
                    score += 0.3

            # 正则匹配
            for pattern in rule.get('patterns', []):
                if re.match(pattern, text):
                    score += 0.5

            # 取最高分
            if score > max_score:
                max_score = score
                intent.domain = domain
                intent.confidence = min(score, 1.0)

        # 判断意图类型
        if '吗' in text or '怎么' in text:
            intent.type = IntentType.QUESTION
        elif any(word in text for word in ['播放', '打开', '关闭']):
            intent.type = IntentType.COMMAND
        else:
            intent.type = IntentType.UNKNOWN

        return intent
```

**策略2：语义相似度（准确）**

```python
class SemanticIntentRecognizer:
    """基于语义相似度的意图识别"""

    def __init__(self):
        # 意图模板库（真实场景从数据库加载）
        self.templates = {
            IntentDomain.WEATHER: [
                "今天天气怎么样",
                "明天会下雨吗",
                "气温多少度",
                "需要带伞吗"
            ],
            IntentDomain.TIME: [
                "现在几点了",
                "今天星期几",
                "今天几号",
                "现在是什么时间"
            ],
            IntentDomain.MUSIC: [
                "播放音乐",
                "放一首歌",
                "下一首",
                "暂停播放"
            ]
        }

        # 使用embedding模型（如sentence-transformers）
        from sentence_transformers import SentenceTransformer
        self.model = SentenceTransformer('paraphrase-multilingual-MiniLM-L12-v2')

        # 预计算模板embeddings
        self.template_embeddings = {}
        for domain, templates in self.templates.items():
            self.template_embeddings[domain] = self.model.encode(templates)

    def recognize(self, text: str) -> Intent:
        """
        基于语义相似度识别

        原理：计算用户输入与意图模板的相似度
        """
        from sklearn.metrics.pairwise import cosine_similarity
        import numpy as np

        # 编码用户输入
        user_embedding = self.model.encode([text])

        # 计算与所有模板的相似度
        intent = Intent()
        max_similarity = 0

        for domain, embeddings in self.template_embeddings.items():
            similarities = cosine_similarity(user_embedding, embeddings)
            max_sim = np.max(similarities)

            if max_sim > max_similarity:
                max_similarity = max_sim
                intent.domain = domain
                intent.confidence = max_sim

        return intent
```

**策略3：LLM分类（最准确）**

```python
class LLMIntentRecognizer:
    """基于LLM的意图识别"""

    def __init__(self, llm_client):
        self.llm = llm_client

    async def recognize(self, text: str) -> Intent:
        """
        使用LLM进行意图分类

        优点：准确率最高、可处理复杂意图
        缺点：延迟高、成本高
        """
        prompt = f"""
分析用户输入的意图，返回JSON格式。

用户输入: "{text}"

请识别以下维度：
1. type: question/command/chitchat/query/control
2. domain: weather/time/music/navigation/shopping/general
3. confidence: 0-1
4. entities: 提取的实体（时间、地点等）

仅返回JSON，不要其他内容。
"""

        response = await self.llm.generate(prompt, max_tokens=150)

        # 解析JSON
        import json
        try:
            result = json.loads(response)
            intent = Intent()
            intent.type = IntentType(result.get('type', 'unknown'))
            intent.domain = IntentDomain(result.get('domain', 'general'))
            intent.confidence = result.get('confidence', 0.5)
            intent.entities = result.get('entities', {})
            return intent
        except:
            return Intent()  # 解析失败返回空意图
```

---

#### 4.7.4 意图路由

```python
class IntentRouter:
    """意图路由器"""

    def __init__(self):
        self.recognizer = RuleBasedIntentRecognizer()

        # 快速响应库（高频意图缓存）
        self.quick_responses = {
            '你好': '你好！我是智能助手，有什么可以帮你的吗？',
            '谢谢': '不客气！很高兴能帮到你。',
            '再见': '再见！期待下次为你服务。',
            '你叫什么名字': '我叫小智，是你的语音助手。',
        }

    async def route(self, text: str) -> dict:
        """
        路由请求

        返回：
        {
            'action': 'quick_reply' / 'llm' / 'api_call',
            'response': '...',
            'intent': Intent对象
        }
        """
        # 1. 精确匹配（快速响应）
        if text in self.quick_responses:
            return {
                'action': 'quick_reply',
                'response': self.quick_responses[text],
                'intent': Intent(type=IntentType.CHITCHAT)
            }

        # 2. 意图识别
        intent = self.recognizer.recognize(text)

        # 3. 根据意图路由
        if intent.domain == IntentDomain.TIME:
            # 时间查询 - 直接返回
            from datetime import datetime
            now = datetime.now()
            response = f"现在是{now.strftime('%H:%M')}，{now.strftime('%Y年%m月%d日')}，星期{['一','二','三','四','五','六','日'][now.weekday()]}。"
            return {
                'action': 'quick_reply',
                'response': response,
                'intent': intent
            }

        elif intent.domain == IntentDomain.WEATHER:
            # 天气查询 - 调用天气API
            return {
                'action': 'api_call',
                'api': 'weather',
                'intent': intent
            }

        elif intent.domain == IntentDomain.MUSIC:
            # 音乐控制 - 触发控制命令
            return {
                'action': 'control',
                'command': 'music_play',
                'intent': intent
            }

        else:
            # 其他意图 - 调用LLM
            return {
                'action': 'llm',
                'intent': intent
            }
```

---

#### 4.7.5 使用示例

```python
# 示例：集成意图识别到处理流程
async def handle_user_input(text: str):
    """处理用户输入"""

    router = IntentRouter()

    # 意图路由
    result = await router.route(text)

    print(f"📍 意图: {result['intent'].domain}, "
          f"类型: {result['intent'].type}, "
          f"置信度: {result['intent'].confidence}")

    # 根据路由结果处理
    if result['action'] == 'quick_reply':
        # 快速响应
        response = result['response']
        print(f"⚡ 快速回复: {response}")

    elif result['action'] == 'api_call':
        # API调用
        if result['api'] == 'weather':
            response = await call_weather_api()
            print(f"🌤️ 天气查询: {response}")

    elif result['action'] == 'control':
        # 设备控制
        await execute_control_command(result['command'])
        response = "好的，已为你执行。"

    else:
        # LLM处理
        response = await llm.generate(text)
        print(f"🤖 LLM回复: {response}")

    return response
```

---

#### 4.7.6 配置参数

```yaml
intent_recognition:
  enabled: true
  strategy: rule          # rule / semantic / llm / hybrid

  # 快速响应
  quick_reply:
    enabled: true
    cache_size: 100       # 缓存高频问答数量

  # 意图置信度阈值
  confidence_threshold:
    high: 0.8             # 高置信度，直接处理
    medium: 0.5           # 中等置信度，需要确认
    low: 0.3              # 低置信度，转LLM

  # 语义模型（如果使用semantic策略）
  semantic_model: paraphrase-multilingual-MiniLM-L12-v2

  # 领域白名单
  enabled_domains:
    - weather
    - time
    - music
    - general
```

---

#### 4.7.7 性能对比

| 策略 | 延迟 | 准确率 | 成本 | 适用场景 |
|------|------|--------|------|----------|
| **规则匹配** | <10ms | 70-80% | 免费 | 高频意图、闲聊 |
| **语义相似度** | 50ms | 85-90% | 免费 | 中等复杂度 |
| **LLM分类** | 500ms | 95%+ | ¥0.001/次 | 复杂意图、未知场景 |

**推荐策略**：混合模式
```python
# 1. 先用规则匹配（<10ms）
# 2. 置信度低时用语义相似度（50ms）
# 3. 仍然不确定时用LLM（500ms）
```

---

## 4.5 实施指南（Implementation Guide）

技术选型 → 系统架构 → Docker部署 → 性能优化 → 实施路线

---

### 4.5.1 技术选型速查表

#### VAD（语音活动检测）

| 方案 | 延迟 | 准确率 | 推荐 |
|------|------|--------|------|
| **WebRTC VAD** | 10ms | 90% | ⭐⭐⭐⭐⭐ 首选 |
| Silero VAD | 50ms | 95% | ⭐⭐⭐⭐ 高精度 |
| 能量检测 | 5ms | 80% | ⭐⭐ 原型测试 |

**推荐配置**：
```yaml
vad:
  engine: webrtc
  mode: 2                 # 0宽松 1低码率 2激进(推荐) 3非常激进
  frame_duration: 30      # 30ms最优
  speech_threshold: 5     # 5帧(150ms)确认语音开始
  silence_threshold: 20   # 20帧(600ms)确认语音结束
```

---

#### ASR（语音识别）

| 方案 | 延迟 | 准确率 | 成本/月 | 推荐 |
|------|------|--------|---------|------|
| **Whisper base** | 500ms | 90% | ¥0 | ⭐⭐⭐⭐⭐ 开源首选 |
| Faster-Whisper | 100ms | 90% | ¥0 (+GPU) | ⭐⭐⭐⭐⭐ 生产推荐 |
| Whisper tiny | 300ms | 85% | ¥0 | ⭐⭐⭐ 开发测试 |
| Azure Speech | 200ms | 95% | ¥1/小时 | ⭐⭐⭐⭐ 云服务 |

**推荐配置**：
```yaml
asr:
  engine: whisper         # 或 faster-whisper
  model: base             # tiny(39MB) base(142MB) small(461MB)
  device: cpu             # 或 cuda
  compute_type: int8      # CPU用int8，GPU用float16
  language: zh
```

**模型选择**：
- `tiny`: 开发测试、资源受限
- `base`: **生产推荐、性价比最高** ✅
- `small`: 高质量需求
- `medium/large`: 需GPU，专业应用

---

#### LLM（大语言模型）

| 方案 | 首字延迟 | 质量 | 成本/月 | 推荐 |
|------|---------|------|---------|------|
| **GPT-3.5-turbo** | 500ms | ⭐⭐⭐⭐ | ¥60 | ⭐⭐⭐⭐⭐ 商用首选 |
| 通义千问 | 600ms | ⭐⭐⭐⭐ | ¥48 | ⭐⭐⭐⭐ 国内 |
| Ollama本地 | 3000ms | ⭐⭐⭐ | ¥0 | ⭐⭐⭐ 离线/隐私 |
| GPT-4 | 2000ms | ⭐⭐⭐⭐⭐ | ¥900 | ⭐⭐⭐ 高端 |

**成本对比**（1000次/天，200 token/次）：
```
GPT-3.5:  ¥60/月  ← 推荐
通义千问:  ¥48/月  (国内)
Ollama:   ¥0 API (需GPU服务器)
```

**推荐配置**：
```yaml
llm:
  provider: openai       # 或 qwen / ollama
  model: gpt-3.5-turbo
  api_key: sk-xxx
  max_tokens: 150        # 控制成本
  temperature: 0.7
  stream: true           # 流式输出降低感知延迟
```

---

#### TTS（语音合成）

| 方案 | 延迟 | 音质 | 成本/月 | 推荐 |
|------|------|------|---------|------|
| **Edge TTS** | 200ms | ⭐⭐⭐⭐ | **¥0** | ⭐⭐⭐⭐⭐ 开源首选 |
| Azure TTS | 150ms | ⭐⭐⭐⭐⭐ | ¥27 | ⭐⭐⭐⭐ 商业 |
| OpenAI TTS | 300ms | ⭐⭐⭐⭐ | ¥14 | ⭐⭐⭐⭐ 性价比 |

**推荐配置**：
```yaml
tts:
  engine: edge-tts
  voice: zh-CN-XiaoxiaoNeural  # 女声，温柔自然(最受欢迎)
  # 其他: zh-CN-YunxiNeural(男声) zh-CN-XiaoyiNeural(活泼)
  rate: +0%
```

---

### 4.5.2 系统架构

```
客户端 (Web/移动/IoT)
    ↓ WebSocket (wss://)
Nginx (负载均衡 + SSL)
    ↓
FastAPI (会话管理)
    ↓
处理管道: VAD → ASR → LLM → TTS
    ↓
Redis (Session + 队列)
```

**技术栈**：
- 前端: HTML5 + JavaScript (原生API)
- 后端: Python 3.10 + FastAPI
- WebSocket: Uvicorn + Gunicorn
- 缓存/队列: Redis 7.0+
- VAD: webrtcvad
- ASR: Whisper / faster-whisper
- LLM: OpenAI API / Ollama
- TTS: edge-tts
- 部署: **Docker + Docker Compose**

---

### 4.5.3 完整对话流程

```
T=0ms      用户开始说话
T=30ms     发送音频块 (30ms, 960字节)
T=150ms    VAD: 语音开始 ✅
T=2000ms   用户说完并停顿
T=2600ms   VAD: 语音结束 ✅ (600ms确认)
T=3100ms   ASR: 识别完成 (500ms)
           → "今天天气怎么样"
T=3600ms   LLM: 首字输出 (500ms)
           → 开始显示 "今"
T=4800ms   LLM: 完整输出 (1700ms)
           → "今天北京晴，温度15-25度"
T=5000ms   TTS: 合成完成 (200ms)
           → 播放语音
T=8000ms   播放结束

━━━━━━━━━━━━━━━━━━━━━━━━━
总延迟: 2000ms(说话) → 5000ms(听到) = 3000ms
感知延迟: 600+500+500 = 1600ms ✅ (流式)
```

---

### 4.5.4 Docker部署（一键启动）

#### 部署文件结构

```
voice-ai-relay/
├── docker-compose.yml       # 编排文件
├── Dockerfile               # 应用镜像
├── .env                     # 环境变量
├── requirements.txt         # Python依赖
├── server/                  # 后端代码
│   ├── main.py
│   ├── processors/
│   └── ...
├── client/web/              # 前端代码
│   ├── index.html
│   ├── app.js
│   └── styles.css
└── config/
    └── config.yaml
```

#### docker-compose.yml

```yaml
version: '3.8'

services:
  # Redis
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    restart: always

  # Voice AI Relay 应用
  app:
    build: .
    ports:
      - "8080:8080"
    environment:
      - OPENAI_API_KEY=${OPENAI_API_KEY}
      - REDIS_URL=redis://redis:6379
    volumes:
      - ./config:/app/config
      - ./client/web:/app/client/web
    depends_on:
      - redis
    restart: always

volumes:
  redis_data:
```

#### Dockerfile

```dockerfile
FROM python:3.10-slim

WORKDIR /app

# 安装系统依赖
RUN apt-get update && apt-get install -y \
    ffmpeg \
    && rm -rf /var/lib/apt/lists/*

# 安装Python依赖
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# 下载Whisper模型
RUN python -c "import whisper; whisper.load_model('base')"

# 复制代码
COPY . .

# 暴露端口
EXPOSE 8080

# 启动命令
CMD ["gunicorn", "server.main:app", \
     "--workers", "4", \
     "--worker-class", "uvicorn.workers.UvicornWorker", \
     "--bind", "0.0.0.0:8080"]
```

#### .env

```bash
# LLM配置
OPENAI_API_KEY=sk-xxx     # 你的OpenAI API密钥

# 或使用本地Ollama
# LLM_PROVIDER=ollama
# LLM_BASE_URL=http://localhost:11434

# Redis
REDIS_URL=redis://redis:6379

# 日志
LOG_LEVEL=INFO
```

#### requirements.txt

```txt
fastapi==0.104.0
uvicorn[standard]==0.24.0
gunicorn==21.2.0
websockets==12.0
python-multipart==0.0.6

# AI相关
openai-whisper==20231117
# faster-whisper==0.10.0  # 可选，更快
openai==1.3.0
edge-tts==6.1.0
webrtcvad==2.0.10

# 工具
redis==5.0.0
python-dotenv==1.0.0
pydantic==2.5.0
numpy==1.24.3
```

#### 一键启动

```bash
# 1. 克隆项目
git clone https://github.com/your/voice-ai-relay.git
cd voice-ai-relay

# 2. 配置API密钥
cp .env.example .env
vi .env  # 填写 OPENAI_API_KEY=sk-xxx

# 3. 启动（首次会构建镜像，需5-10分钟）
docker-compose up -d

# 4. 查看日志
docker-compose logs -f app

# 5. 访问
open http://localhost:8080

# 停止
docker-compose down
```

#### 生产部署（可选）

```bash
# 1. 使用Nginx反向代理 + SSL
docker-compose -f docker-compose.prod.yml up -d

# 2. 配置域名和SSL
# docker-compose.prod.yml 中添加:
services:
  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf
      - ./ssl:/etc/nginx/ssl
    depends_on:
      - app
```

---

### 4.5.5 性能优化策略

#### 优化目标

```
当前: 3000ms延迟, 50并发
目标: 1500ms延迟, 200并发
```

#### 优化1: VAD动态阈值（600ms → 300ms）

```python
def adaptive_threshold(speech_duration_ms):
    """根据语音长度动态调整"""
    if speech_duration_ms < 1000:
        return 8   # 短句: 240ms
    elif speech_duration_ms < 3000:
        return 12  # 中等: 360ms
    else:
        return 15  # 长句: 450ms
```

#### 优化2: 使用Faster-Whisper（500ms → 100ms）

```yaml
# 安装faster-whisper
pip install faster-whisper

# 配置
asr:
  engine: faster-whisper  # 速度快5倍
  device: cuda            # 如有GPU
  compute_type: float16
```

#### 优化3: LLM流式输出 + 句子级TTS

```python
async def stream_with_sentence_tts(prompt):
    """边生成边合成，降低感知延迟"""
    buffer = ""
    async for chunk in llm.stream(prompt):
        buffer += chunk
        # 检测句子结束
        if buffer.endswith(('。', '！', '？')):
            # 立即合成并发送
            audio = await tts.synthesize(buffer)
            await websocket.send_json({
                "type": "voice",
                "data": base64.b64encode(audio).decode()
            })
            buffer = ""

# 效果: 用户在500ms就听到首句回复
```

#### 优化4: 高频问答缓存

```python
FAQ_CACHE = {
    "今天天气怎么样": "今天北京晴，温度15-25度",
    "现在几点了": lambda: f"现在是{datetime.now():%H:%M}",
    "你叫什么名字": "我是智能语音助手小智",
}

async def smart_reply(text):
    # 精确匹配
    if text in FAQ_CACHE:
        return FAQ_CACHE[text]() if callable(FAQ_CACHE[text]) else FAQ_CACHE[text]
    # 调用LLM
    return await llm.generate(text)

# 命中率30-50%，节省1700ms
```

#### 优化5: 并发优化

```python
# 进程池处理CPU密集任务
from concurrent.futures import ProcessPoolExecutor
process_pool = ProcessPoolExecutor(4)

# 异步执行
async def async_transcribe(audio):
    loop = asyncio.get_event_loop()
    return await loop.run_in_executor(
        process_pool,
        whisper_model.transcribe,
        audio
    )

# 效果: 50 → 200并发
```

#### 最终效果

```
优化前: 3000ms, 50并发
优化后: 1000ms, 200并发

优化点:
  VAD: 600ms → 300ms
  ASR: 500ms → 100ms
  LLM: 1700ms → 500ms(感知)
  TTS: 200ms → 100ms(句子级)
```

---

### 4.5.6 实施路线（8周）

#### Week 1-2: MVP开发

```
✓ FastAPI + WebSocket基础框架
✓ 前端录音+播放页面
✓ VAD模块 (WebRTC)
✓ ASR模块 (Whisper tiny/base)
✓ LLM模块 (GPT-3.5 或 Ollama)
✓ TTS模块 (Edge TTS)
✓ 端到端测试

交付: 能完成对话, 延迟<3秒
```

#### Week 3-4: Docker化 + 优化

```
✓ Dockerfile + docker-compose.yml
✓ 一键部署脚本
✓ VAD动态阈值优化
✓ LLM流式输出
✓ 句子级TTS
✓ 高频缓存

交付: Docker部署, 延迟<2秒
```

#### Week 5-6: 性能提升

```
✓ 升级faster-whisper
✓ 进程池+对象池
✓ Redis队列
✓ 并发测试100+
✓ 监控(Prometheus)

交付: 延迟<1.5秒, 并发200+
```

#### Week 7-8: 生产准备

```
✓ JWT认证
✓ 限流防护
✓ 错误处理完善
✓ 日志系统
✓ 文档完善
✓ 开源发布

交付: 生产可用, 文档齐全, 开源
```

#### 里程碑

- ✅ **M1 (Week 2)**: MVP完成, 能对话
- ✅ **M2 (Week 4)**: Docker部署, 延迟<2秒
- ✅ **M3 (Week 6)**: 延迟<1.5秒, 并发200+
- ✅ **M4 (Week 8)**: 开源发布, 生产可用

---

### 4.5.7 核心配置

#### config/config.yaml

```yaml
server:
  host: 0.0.0.0
  port: 8080
  workers: 4

vad:
  engine: webrtc
  mode: 2
  frame_duration: 30
  silence_threshold: 20

asr:
  engine: whisper         # 或 faster-whisper
  model: base
  device: cpu             # 或 cuda
  language: zh

llm:
  provider: openai        # 或 ollama / qwen
  model: gpt-3.5-turbo
  api_key: ${OPENAI_API_KEY}
  max_tokens: 150
  stream: true

tts:
  engine: edge-tts
  voice: zh-CN-XiaoxiaoNeural

redis:
  url: ${REDIS_URL}
```

---

## 总结

✅ **技术选型**: WebRTC VAD + Whisper + GPT-3.5 + Edge TTS
✅ **部署**: Docker Compose 一键启动
✅ **性能**: 延迟<1.5秒, 并发200+
✅ **成本**: ¥60/月 (仅LLM API费用)
✅ **开源**: MIT许可, 社区驱动

**立即开始** 🚀

```bash
git clone https://github.com/your/voice-ai-relay.git
cd voice-ai-relay
cp .env.example .env
# 填写 OPENAI_API_KEY
docker-compose up -d
open http://localhost:8080
```


asr:
  engine: whisper
  model: base
  language: zh
  device: cpu

llm:
  provider: openai
  model: gpt-3.5-turbo
  api_key: ${OPENAI_API_KEY}
  max_tokens: 150
  stream: true

tts:
  engine: edge-tts
  voice: zh-CN-XiaoxiaoNeural
  rate: +0%

redis:
  host: localhost
  port: 6379
  db: 0
```

---

## 总结

本实施方案提供了：

1. **技术选型对比分析**：VAD/ASR/LLM/TTS 4个核心模块，每个模块3-6种方案详细对比
2. **系统架构设计**：4层架构（客户端/网关/会话/处理/回调），完整技术栈
3. **数据流详解**：时序图 + 延迟分析，精确到毫秒级
4. **部署方案**：单机 + 集群两套方案，包含完整部署步骤
5. **性能优化**：5大优化策略，延迟从3000ms优化到1000ms
6. **实施路线图**：12周详细计划，3个里程碑，可追踪进度

**关键指标**：
- 端到端延迟: < 1.5秒
- 单机并发: > 300
- 集群并发: > 1000
- 可用性: 99.9%
- 成本: ¥60-300/月 (根据规模)

现在你可以按照这个方案，**一步步实施**你的Voice AI Relay系统了！🚀

    ON_DISCONNECT = "on_disconnect"

    # 音频事件
    ON_AUDIO_RECEIVED = "on_audio_received"
    ON_SPEECH_START = "on_speech_start"
    ON_SPEECH_END = "on_speech_end"

    # 处理事件
    ON_TEXT_RECEIVED = "on_text_received"
    ON_LLM_RESPONSE = "on_llm_response"
    ON_TTS_GENERATED = "on_tts_generated"

    # 错误事件
    ON_ERROR = "on_error"
```

### 5.2 回调管理器

```python
class CallbackManager:
    """回调管理器"""

    def __init__(self):
        self.handlers = {}

    def register(self, event: str, handler: Callable):
        """
        注册回调

        示例:
            manager.register('on_text_received', my_handler)
        """
        if event not in self.handlers:
            self.handlers[event] = []
        self.handlers[event].append(handler)

    async def trigger(self, event: str, data: dict):
        """
        触发回调

        参数:
            event: 事件名称
            data: 事件数据
        """
        if event in self.handlers:
            for handler in self.handlers[event]:
                try:
                    if asyncio.iscoroutinefunction(handler):
                        await handler(data)
                    else:
                        handler(data)
                except Exception as e:
                    logger.error(f"回调执行错误: {e}")
```

### 5.3 使用示例

#### 5.3.1 注册回调

```python
from server.core.callback import CallbackManager, CallbackEvents

callback_manager = CallbackManager()

# 监听音频接收
@callback_manager.register(CallbackEvents.ON_AUDIO_RECEIVED)
async def on_audio(data):
    """保存音频到文件"""
    session_id = data['session_id']
    audio = data['audio']

    # 保存到本地
    with open(f'audio/{session_id}.pcm', 'ab') as f:
        f.write(audio)

# 监听文本识别
@callback_manager.register(CallbackEvents.ON_TEXT_RECEIVED)
async def on_text(data):
    """发送到其他系统"""
    text = data['text']

    # 发送到消息队列
    await redis.publish('asr_results', json.dumps({
        'session_id': data['session_id'],
        'text': text,
        'timestamp': time.time()
    }))

# 监听LLM响应
@callback_manager.register(CallbackEvents.ON_LLM_RESPONSE)
async def on_llm_response(data):
    """记录对话"""
    await db.conversations.insert({
        'session_id': data['session_id'],
        'user_text': data['user_text'],
        'assistant_text': data['response'],
        'timestamp': time.time()
    })
```

#### 5.3.2 HTTP回调

```python
class HTTPCallbackHandler:
    """HTTP回调处理器"""

    def __init__(self, url: str):
        self.url = url
        self.session = aiohttp.ClientSession()

    async def __call__(self, data: dict):
        """发送HTTP回调"""
        try:
            async with self.session.post(self.url, json=data) as resp:
                if resp.status == 200:
                    logger.info(f"回调成功: {self.url}")
                else:
                    logger.error(f"回调失败: {resp.status}")
        except Exception as e:
            logger.error(f"回调错误: {e}")

# 注册HTTP回调
http_handler = HTTPCallbackHandler('https://your-api.com/webhook')
callback_manager.register(CallbackEvents.ON_TEXT_RECEIVED, http_handler)
```

#### 5.3.3 WebSocket转发

```python
class WebSocketForwarder:
    """WebSocket转发器"""

    def __init__(self, forward_url: str):
        self.forward_url = forward_url
        self.ws = None

    async def connect(self):
        """连接到转发目标"""
        self.ws = await websockets.connect(self.forward_url)

    async def __call__(self, data: dict):
        """转发数据"""
        if self.ws:
            await self.ws.send(json.dumps(data))

# 使用
forwarder = WebSocketForwarder('ws://analytics-server.com/data')
await forwarder.connect()
callback_manager.register(CallbackEvents.ON_AUDIO_RECEIVED, forwarder)
```

### 5.4 配置回调

```yaml
# config.yaml
callbacks:
  # 音频回调
  audio:
    enabled: true
    type: file                    # file / http / websocket
    config:
      path: /data/audio

  # 文本回调
  text:
    enabled: true
    type: http
    config:
      url: https://api.example.com/asr
      method: POST
      headers:
        Authorization: Bearer token

  # LLM回调
  llm:
    enabled: true
    type: websocket
    config:
      url: ws://analytics.example.com/stream

  # TTS回调
  tts:
    enabled: false
```

---

## 6. 数据流设计

### 6.1 音频数据流

```
客户端               服务器              回调系统
  │                    │                    │
  ├─ 采集音频(20ms)────→                    │
  │                    ├─ 接收              │
  │                    ├─ on_audio_received──→ 保存/转发
  │                    │                    │
  │                    ├─ VAD检测           │
  │                    ├─ on_speech_start───→ 通知
  │                    │                    │
  │                    ├─ 缓冲音频          │
  │                    │                    │
  ├─ 继续发送─────────→                    │
  │                    ├─ 继续缓冲          │
  │                    │                    │
  │                    ├─ VAD检测到结束    │
  │                    ├─ on_speech_end────→ 通知
  │                    │                    │
  │                    ├─ ASR识别           │
  ←── text ←───────────┤                    │
  │                    ├─ on_text_received─→ 保存/分析
  │                    │                    │
```

### 6.2 处理数据流

```python
# 数据流转换
class DataPipeline:
    """数据处理管道"""

    async def process(self, audio_data: bytes):
        """
        音频 → VAD → ASR → LLM → TTS

        在每个环节触发回调
        """

        # 1. 接收音频
        await self.trigger_callback('on_audio_received', {
            'audio': audio_data,
            'format': 'pcm16',
            'sample_rate': 16000
        })

        # 2. VAD检测
        if self.vad.process(audio_data):
            if not self.is_speaking:
                await self.trigger_callback('on_speech_start', {
                    'timestamp': time.time()
                })
                self.is_speaking = True

        # 3. ASR识别（语音结束后）
        if self.vad.is_speech_end():
            text = await self.asr.recognize(self.audio_buffer)

            await self.trigger_callback('on_text_received', {
                'text': text,
                'confidence': 0.95,
                'language': 'zh-CN'
            })

        # 4. LLM处理
        response = await self.llm.generate(text)

        await self.trigger_callback('on_llm_response', {
            'input': text,
            'output': response,
            'model': 'gpt-3.5-turbo'
        })

        # 5. TTS合成
        audio = await self.tts.synthesize(response)

        await self.trigger_callback('on_tts_generated', {
            'text': response,
            'audio': audio,
            'voice': 'zh-CN-XiaoxiaoNeural'
        })
```

### 6.3 数据格式

#### 6.3.1 音频数据

```python
{
    "type": "audio",
    "session_id": "session-123",
    "timestamp": 1234567890,
    "data": {
        "format": "pcm16",
        "sample_rate": 16000,
        "channels": 1,
        "duration_ms": 20,
        "size_bytes": 640,
        "audio": b'binary_data'
    }
}
```

#### 6.3.2 文本数据

```python
{
    "type": "text",
    "session_id": "session-123",
    "timestamp": 1234567890,
    "data": {
        "text": "你好",
        "language": "zh-CN",
        "confidence": 0.95,
        "engine": "whisper",
        "model": "base"
    }
}
```

#### 6.3.3 对话数据

```python
{
    "type": "conversation",
    "session_id": "session-123",
    "timestamp": 1234567890,
    "data": {
        "user_input": "今天天气怎么样",
        "assistant_reply": "今天天气不错，适合外出。",
        "context": [
            {"role": "user", "content": "你好"},
            {"role": "assistant", "content": "你好！"}
        ]
    }
}
```

---

## 7. 性能优化

### 7.1 延迟优化

| 环节 | 优化前 | 优化后 | 方法 |
|------|--------|--------|------|
| 音频采集 | 40ms | 10ms | AudioWorklet |
| 网络传输 | 100ms | 20ms | 二进制+TCP_NODELAY |
| VAD检测 | 50ms | 5ms | 能量检测 |
| ASR识别 | 500ms | 200ms | Whisper-tiny+流式 |
| LLM响应 | 1500ms | 400ms | 流式+缓存 |
| TTS合成 | 300ms | 80ms | Edge-TTS+流式 |
| **总计** | **2490ms** | **715ms** | |

### 7.2 并发优化

```python
# 并发处理管道
class ConcurrentPipeline:
    async def process(self, audio):
        # 同时进行多个任务
        tasks = [
            self.vad.process(audio),
            self.save_audio(audio),      # 回调保存
            self.analytics.analyze(audio) # 回调分析
        ]
        await asyncio.gather(*tasks)
```

### 7.3 缓存优化

```python
# 多级缓存
class CacheManager:
    def __init__(self):
        self.memory_cache = {}  # 内存缓存
        self.redis_cache = None  # Redis缓存

    async def get_llm_response(self, text):
        # L1: 内存缓存
        if text in self.memory_cache:
            return self.memory_cache[text]

        # L2: Redis缓存
        cached = await self.redis_cache.get(f'llm:{text}')
        if cached:
            return cached

        # L3: 实际调用
        response = await self.llm.generate(text)

        # 写入缓存
        self.memory_cache[text] = response
        await self.redis_cache.set(f'llm:{text}', response, ex=3600)

        return response
```

---

## 8. 部署方案

### 8.1 单机部署

```bash
# 使用Docker
docker run -p 8080:8080 \
  -e OPENAI_API_KEY=sk-xxx \
  -v ./config:/app/config \
  -v ./data:/app/data \
  voice-ai-relay
```

### 8.2 集群部署

```yaml
# kubernetes.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: voice-relay
spec:
  replicas: 3
  selector:
    matchLabels:
      app: voice-relay
  template:
    metadata:
      labels:
        app: voice-relay
    spec:
      containers:
      - name: voice-relay
        image: voice-ai-relay:latest
        ports:
        - containerPort: 8080
        env:
        - name: CALLBACK_URL
          value: "http://analytics-service/webhook"
        resources:
          requests:
            memory: "1Gi"
            cpu: "500m"
          limits:
            memory: "2Gi"
            cpu: "1000m"
```

### 8.3 回调服务部署

```python
# callback_service.py - 独立的回调处理服务

from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

class CallbackData(BaseModel):
    type: str
    session_id: str
    data: dict

@app.post("/webhook")
async def handle_callback(data: CallbackData):
    """接收回调数据"""

    if data.type == "text":
        # 处理文本数据
        await process_text(data.data)

    elif data.type == "audio":
        # 处理音频数据
        await process_audio(data.data)

    return {"status": "ok"}

async def process_text(text_data):
    """处理文本数据"""
    # 保存到数据库
    # 发送到消息队列
    # 触发业务逻辑
    pass
```

---

## 附录

### A. 完整配置示例

```yaml
# config.yaml - 完整配置
server:
  host: "0.0.0.0"
  port: 8080
  max_connections: 100

audio:
  format: "pcm16"
  sample_rate: 16000
  channels: 1
  chunk_duration: 20

vad:
  engine: "webrtc"
  mode: 3
  min_speech_duration: 200
  min_silence_duration: 500

asr:
  engine: "whisper"
  model: "base"
  language: "zh-CN"
  enable_streaming: true

llm:
  provider: "openai"
  model: "gpt-3.5-turbo"
  temperature: 0.7
  max_tokens: 200
  enable_streaming: true

tts:
  engine: "edge-tts"
  voice: "zh-CN-XiaoxiaoNeural"
  speed: 1.0
  enable_streaming: true

callbacks:
  audio:
    enabled: true
    type: "http"
    config:
      url: "http://callback-service/audio"

  text:
    enabled: true
    type: "http"
    config:
      url: "http://callback-service/text"

  llm:
    enabled: true
    type: "http"
    config:
      url: "http://callback-service/llm"

performance:
  enable_cache: true
  cache_ttl: 3600
  max_concurrent_sessions: 100
  timeout: 30000
```

### B. 相关文档

- **[PROTOCOL.md](./PROTOCOL.md)** - 完整协议规范（1697行）
  - 10种消息类型详细定义
  - JSON和二进制协议格式
  - 完整的客户端实现示例（JavaScript + Python）
  - 错误处理和重试策略
  - 状态机定义
  - 性能要求和安全规范

- **[VAD_IMPLEMENTATION.md](./VAD_IMPLEMENTATION.md)** - VAD实现指南（1960行）
  - WebRTC VAD 完整实现（Python + JavaScript）
  - Silero VAD 实现（流式和批处理）
  - 10种VAD方案对比（PyAnnote、NeMo、SpeechBrain、Kaldi等）
  - 频谱分析VAD、自定义LSTM VAD
  - 唤醒词+VAD组合方案
  - 完整的WebSocket集成代码
  - 性能优化和参数调优

- **[README.md](./README.md)** - 快速开始指南
  - 系统概述和技术栈
  - 快速部署方式
  - 客户端使用示例
  - 成本估算

---

## 总结

本设计文档提供了 Voice AI Relay 的完整技术方案：

1. **架构清晰**: 分层设计，职责明确
2. **协议简单**: 6种消息，易于理解
3. **扩展性强**: 回调机制支持自定义处理
4. **性能优化**: 延迟 < 1秒的优化方案
5. **易于部署**: Docker/K8s 一键部署

**核心创新点**:
- ✅ 灵活的回调机制，支持音频/文本/对话数据转发
- ✅ 流式处理设计，降低端到端延迟
- ✅ 模块化架构，易于扩展和维护

---

## 附录A：前端实现指南

### A.1 前端概述

#### A.1.1 产品定位

Voice AI Relay 前端是一个**实时语音对话界面**，提供简洁、流畅的语音交互体验。

#### A.1.2 核心功能

| 功能 | 说明 | 优先级 |
|------|------|--------|
| 🎤 **录音控制** | 一键开始/停止录音 | P0 |
| 📊 **实时反馈** | 音频波形、状态显示 | P0 |
| 💬 **对话显示** | 用户输入和AI回复 | P0 |
| 🔊 **语音播放** | 自动播放TTS语音 | P0 |
| ⚙️ **设置面板** | 配置语言、音色等 | P1 |
| 📝 **历史记录** | 查看对话历史 | P1 |
| 🌙 **主题切换** | 深色/浅色模式 | P2 |

#### A.1.3 页面结构

```
┌─────────────────────────────────────────┐
│              Header (顶部导航)           │
│  Logo  |  Title  |  Settings  |  Theme  │
├─────────────────────────────────────────┤
│                                         │
│          Conversation Area              │
│         (对话显示区域)                   │
│                                         │
│  ┌───────────────────────────────────┐ │
│  │ 🤖 AI: 你好！有什么可以帮助你的吗？ │ │
│  └───────────────────────────────────┘ │
│                                         │
│  ┌───────────────────────────────────┐ │
│  │ 👤 User: 今天天气怎么样？          │ │
│  └───────────────────────────────────┘ │
│                                         │
│  ┌───────────────────────────────────┐ │
│  │ 🤖 AI: 今天天气晴朗...             │ │
│  │    [▶️ 播放语音]                   │ │
│  └───────────────────────────────────┘ │
│                                         │
├─────────────────────────────────────────┤
│          Control Panel (控制面板)        │
│                                         │
│    ┌────────────────────────┐          │
│    │    Audio Waveform      │          │
│    │    ▁▂▃▅▇▅▃▂▁          │          │
│    └────────────────────────┘          │
│                                         │
│         ┌───────────┐                  │
│         │  🎤 录音   │  ← 主按钮        │
│         └───────────┘                  │
│                                         │
│    [状态: 等待中 / 录音中 / 处理中]     │
│                                         │
└─────────────────────────────────────────┘
```

### A.2 技术方案

#### A.2.1 技术栈选择

**方案A: 原生 HTML + JavaScript（推荐：简单场景）**

**优点**：
- 零依赖，加载快速
- 易于部署和集成
- 适合简单的语音对话场景

**缺点**：
- 代码组织性较差
- 状态管理复杂

**适用场景**：
- 快速原型
- 嵌入式集成
- 简单的demo

**方案B: Vue 3 + TypeScript（推荐：生产环境）**

**优点**：
- 响应式数据绑定
- 组件化开发
- TypeScript 类型安全
- 完善的生态系统

**缺点**：
- 需要构建工具
- 学习成本

**适用场景**：
- 功能复杂的应用
- 团队协作
- 长期维护

**方案C: React + TypeScript（备选）**

**优点**：
- 生态丰富
- 社区活跃
- 灵活性高

**缺点**：
- 包体积较大
- 概念较多

#### A.2.2 推荐方案对比

| 特性 | 原生 JS | Vue 3 | React |
|------|---------|-------|-------|
| 开发速度 | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ |
| 维护性 | ⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ |
| 性能 | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ |
| 包体积 | 0KB | ~50KB | ~100KB |
| 学习成本 | ⭐ | ⭐⭐ | ⭐⭐⭐ |

### A.3 UI设计

#### A.3.1 设计风格

**设计原则**：
- 🎨 简洁现代：扁平化设计，去除冗余元素
- 🎯 功能突出：核心功能（录音按钮）视觉突出
- 🌈 视觉反馈：清晰的状态指示和动画效果
- 📱 响应式：适配各种屏幕尺寸

#### A.3.2 配色方案

**浅色主题**
```css
:root {
  /* 主色调 */
  --primary-color: #4F46E5;      /* 靛蓝色 - 主按钮 */
  --primary-hover: #4338CA;      /* 悬停状态 */

  /* 背景色 */
  --bg-primary: #FFFFFF;         /* 主背景 */
  --bg-secondary: #F9FAFB;       /* 次级背景 */
  --bg-chat: #F3F4F6;            /* 对话气泡背景 */

  /* 文本色 */
  --text-primary: #111827;       /* 主文本 */
  --text-secondary: #6B7280;     /* 次要文本 */
  --text-muted: #9CA3AF;         /* 提示文本 */

  /* 边框色 */
  --border-color: #E5E7EB;

  /* 状态色 */
  --success: #10B981;            /* 成功/活跃 */
  --warning: #F59E0B;            /* 警告/处理中 */
  --error: #EF4444;              /* 错误 */
  --info: #3B82F6;               /* 信息 */
}
```

**深色主题**
```css
:root[data-theme="dark"] {
  --primary-color: #6366F1;
  --primary-hover: #4F46E5;

  --bg-primary: #111827;
  --bg-secondary: #1F2937;
  --bg-chat: #374151;

  --text-primary: #F9FAFB;
  --text-secondary: #D1D5DB;
  --text-muted: #9CA3AF;

  --border-color: #374151;
}
```

#### A.3.3 组件设计规范

**按钮**
```css
/* 主要按钮 - 录音按钮 */
.btn-primary {
  width: 80px;
  height: 80px;
  border-radius: 50%;
  background: var(--primary-color);
  color: white;
  font-size: 32px;
  box-shadow: 0 4px 14px rgba(79, 70, 229, 0.4);
  transition: all 0.3s ease;
}

.btn-primary:hover {
  background: var(--primary-hover);
  transform: scale(1.05);
  box-shadow: 0 6px 20px rgba(79, 70, 229, 0.5);
}

.btn-primary:active {
  transform: scale(0.95);
}

/* 录音中状态 */
.btn-primary.recording {
  background: var(--error);
  animation: pulse 1.5s infinite;
}

@keyframes pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.7; }
}
```

**对话气泡**
```css
/* 用户消息 */
.message-user {
  background: var(--primary-color);
  color: white;
  padding: 12px 16px;
  border-radius: 18px 18px 4px 18px;
  max-width: 70%;
  margin-left: auto;
}

/* AI消息 */
.message-ai {
  background: var(--bg-chat);
  color: var(--text-primary);
  padding: 12px 16px;
  border-radius: 18px 18px 18px 4px;
  max-width: 70%;
}
```

### A.4 完整实现

详细的HTML、CSS、JavaScript完整实现代码（超过1500行）已包含在原FRONTEND.md文档中，包括：

- ✅ 完整的index.html结构
- ✅ 完整的styles.css样式（870行）
- ✅ 完整的app.js实现（700行），包含：
  - Config配置管理类
  - VoiceAIClient WebSocket客户端类
  - AudioRecorder音频录制类
  - WaveformVisualizer波形可视化类
  - VoiceAIApp主应用类
- ✅ Vue 3组件化实现示例
- ✅ AudioWorklet高级音频处理
- ✅ 响应式设计
- ✅ Docker部署方案
- ✅ 浏览器兼容性说明

### A.5 组件设计

#### A.5.1 核心组件拆分

```
VoiceAIApp (主应用)
├── Header (头部)
│   ├── Logo
│   ├── SettingsButton
│   └── ThemeButton
│
├── ConversationArea (对话区)
│   ├── WelcomeMessage
│   └── MessageList
│       ├── Message (user)
│       └── Message (ai)
│           └── PlayButton
│
├── ControlPanel (控制面板)
│   ├── WaveformVisualizer
│   ├── RecordButton
│   ├── StatusIndicator
│   └── HintText
│
└── SettingsModal (设置模态框)
    ├── ServerConfig
    ├── LanguageSelect
    ├── VoiceSelect
    └── AutoPlayToggle
```

### A.6 状态管理

```javascript
// 连接状态
const ConnectionState = {
  DISCONNECTED: 'disconnected',  // 未连接
  CONNECTING: 'connecting',      // 连接中
  CONNECTED: 'connected',        // 已连接
  READY: 'ready',                // 就绪
  ERROR: 'error'                 // 错误
};

// 录音状态
const RecordingState = {
  IDLE: 'idle',                  // 空闲
  RECORDING: 'recording',        // 录音中
  PROCESSING: 'processing',      // 处理中
  PLAYING: 'playing'             // 播放中
};
```

### A.7 音频处理

#### A.7.1 AudioWorklet实现（现代浏览器）

```javascript
// audio-processor.js
class AudioProcessor extends AudioWorkletProcessor {
  constructor() {
    super();
    this.bufferSize = 4096;
    this.buffer = new Float32Array(this.bufferSize);
    this.bufferIndex = 0;
  }

  process(inputs, outputs, parameters) {
    const input = inputs[0];
    if (!input || !input[0]) return true;

    const samples = input[0];

    for (let i = 0; i < samples.length; i++) {
      this.buffer[this.bufferIndex++] = samples[i];

      if (this.bufferIndex >= this.bufferSize) {
        // 转换为 PCM16
        const pcm16 = new Int16Array(this.bufferSize);
        for (let j = 0; j < this.bufferSize; j++) {
          const s = Math.max(-1, Math.min(1, this.buffer[j]));
          pcm16[j] = s < 0 ? s * 0x8000 : s * 0x7FFF;
        }

        // 发送到主线程
        this.port.postMessage(pcm16.buffer, [pcm16.buffer]);

        this.bufferIndex = 0;
      }
    }

    return true;
  }
}

registerProcessor('audio-processor', AudioProcessor);
```

### A.8 部署方案

#### A.8.1 静态文件部署

```bash
# 目录结构
dist/
├── index.html
├── styles.css
├── app.js
└── audio-processor.js

# Nginx 配置
server {
    listen 80;
    server_name voice-ai.example.com;

    root /var/www/voice-ai;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }

    # 启用 gzip
    gzip on;
    gzip_types text/css application/javascript;

    # 缓存静态资源
    location ~* \.(css|js)$ {
        expires 1d;
        add_header Cache-Control "public, immutable";
    }
}
```

#### A.8.2 Docker 部署

```dockerfile
# Dockerfile
FROM nginx:alpine

COPY dist/ /usr/share/nginx/html/

COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

```bash
# 构建和运行
docker build -t voice-ai-frontend .
docker run -d -p 80:80 voice-ai-frontend
```

### A.9 浏览器兼容性

| 功能 | Chrome | Firefox | Safari | Edge |
|------|--------|---------|--------|------|
| WebSocket | ✅ 16+ | ✅ 11+ | ✅ 6+ | ✅ 12+ |
| MediaStream | ✅ 53+ | ✅ 36+ | ✅ 11+ | ✅ 12+ |
| AudioWorklet | ✅ 66+ | ✅ 76+ | ✅ 14.1+ | ✅ 79+ |
| Web Audio API | ✅ 14+ | ✅ 25+ | ✅ 6+ | ✅ 12+ |

### A.10 性能优化建议

1. **减少重绘**：使用 CSS transform 代替 position
2. **懒加载**：延迟加载非关键资源
3. **防抖节流**：对频繁触发的事件进行优化
4. **虚拟滚动**：长列表使用虚拟滚动
5. **代码分割**：按需加载组件

---

## 附录B：VAD详细实现

### B.1 VAD概述

#### B.1.1 什么是VAD

**VAD (Voice Activity Detection)** - 语音活动检测，用于区分音频中的语音和非语音（静音、噪音）。

#### B.1.2 核心指标

| 指标 | 说明 | 目标值 |
|------|------|--------|
| 准确率 | 正确识别语音/静音的比例 | >95% |
| 延迟 | 检测延迟 | <50ms |
| 误报率 | 将静音识别为语音 | <5% |
| 漏报率 | 将语音识别为静音 | <2% |

#### B.1.3 应用场景

```
┌─────────────┐
│ 实时录音流  │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  VAD检测    │  ←─ 识别语音开始/结束
└──────┬──────┘
       │
       ├─→ 语音段 ─→ 发送给ASR
       │
       └─→ 静音段 ─→ 丢弃或缓冲
```

**作用**：
1. **节省带宽**：只传输有语音的音频
2. **降低成本**：减少ASR/LLM调用次数
3. **提升体验**：准确判断用户说话的开始和结束
4. **降低延迟**：及时触发ASR处理

### B.2 技术方案

#### B.2.1 方案对比

| 方案 | 优点 | 缺点 | 适用场景 |
|------|------|------|----------|
| **WebRTC VAD** | 轻量、快速、低延迟 | 准确率一般、噪音敏感 | 实时场景、资源受限 |
| **Silero VAD** | 准确率高、抗噪音强 | 需要GPU、延迟较高 | 准确性要求高 |
| **能量检测** | 极简单、无依赖 | 准确率低、噪音敏感 | 简单场景、原型验证 |
| **混合策略** | 平衡准确率和性能 | 实现复杂 | 生产环境推荐 |

#### B.2.2 推荐方案

```
客户端（浏览器/移动端）
    └─→ WebRTC VAD（快速预判）
             │
             ▼
服务端
    ├─→ Silero VAD（精确判断）
    └─→ 能量检测（辅助判断）
```

### B.3 WebRTC VAD实现

#### B.3.1 原理

WebRTC VAD 基于GMM（高斯混合模型）和能量检测，分析音频的：
- 频谱特征
- 能量分布
- 过零率

#### B.3.2 Python实现

**安装依赖**
```bash
pip install webrtcvad numpy
```

**基础实现**

```python
import webrtcvad
import numpy as np
from collections import deque

class WebRTCVAD:
    """WebRTC VAD 实现"""

    def __init__(self,
                 aggressiveness=2,      # 激进度 0-3，越高越严格
                 sample_rate=16000,     # 采样率
                 frame_duration=30):    # 帧长度（ms）：10, 20, 30
        """
        初始化VAD

        Args:
            aggressiveness: 0(最宽松) - 3(最严格)
            sample_rate: 8000, 16000, 32000, 48000
            frame_duration: 10, 20, 30 (毫秒)
        """
        self.vad = webrtcvad.Vad(aggressiveness)
        self.sample_rate = sample_rate
        self.frame_duration = frame_duration
        self.frame_size = int(sample_rate * frame_duration / 1000)

        # 状态追踪
        self.is_speaking = False
        self.speech_frames = 0
        self.silence_frames = 0

        # 配置参数
        self.speech_threshold = 5      # 连续N帧有声音才判定为说话
        self.silence_threshold = 20    # 连续N帧静音才判定为结束

        # 缓冲区
        self.buffer = deque(maxlen=50)  # 保留最近的帧

    def process_frame(self, pcm_data: bytes) -> dict:
        """
        处理单帧音频

        Args:
            pcm_data: PCM16 格式的音频数据

        Returns:
            {
                'is_speech': bool,      # 当前帧是否是语音
                'speech_start': bool,   # 是否是语音开始
                'speech_end': bool,     # 是否是语音结束
                'confidence': float     # 置信度(近似)
            }
        """
        # 检查帧长度
        if len(pcm_data) != self.frame_size * 2:  # PCM16 = 2 bytes per sample
            raise ValueError(f"Invalid frame size: {len(pcm_data)}")

        # VAD判断
        is_speech = self.vad.is_speech(pcm_data, self.sample_rate)

        # 添加到缓冲区
        self.buffer.append((pcm_data, is_speech))

        # 状态转换逻辑
        speech_start = False
        speech_end = False

        if is_speech:
            self.speech_frames += 1
            self.silence_frames = 0

            # 检测语音开始
            if not self.is_speaking and self.speech_frames >= self.speech_threshold:
                self.is_speaking = True
                speech_start = True

        else:
            self.silence_frames += 1
            self.speech_frames = 0

            # 检测语音结束
            if self.is_speaking and self.silence_frames >= self.silence_threshold:
                self.is_speaking = False
                speech_end = True

        # 计算置信度（基于最近帧的统计）
        recent_speech_ratio = sum(1 for _, s in self.buffer if s) / len(self.buffer) if self.buffer else 0

        return {
            'is_speech': is_speech,
            'speech_start': speech_start,
            'speech_end': speech_end,
            'confidence': recent_speech_ratio if is_speech else (1 - recent_speech_ratio),
            'speaking': self.is_speaking
        }

    def get_speech_buffer(self) -> bytes:
        """获取语音缓冲区"""
        return b''.join(data for data, is_speech in self.buffer if is_speech)

    def reset(self):
        """重置状态"""
        self.is_speaking = False
        self.speech_frames = 0
        self.silence_frames = 0
        self.buffer.clear()
```

**使用示例**
```python
# 初始化VAD
vad = WebRTCVAD(aggressiveness=2, sample_rate=16000, frame_duration=30)

# 模拟实时音频流
audio_buffer = []

while True:
    # 读取音频帧 (30ms @ 16kHz = 960 samples = 1920 bytes)
    pcm_frame = read_audio_frame()  # 你的音频采集函数

    # VAD处理
    result = vad.process_frame(pcm_frame)

    if result['speech_start']:
        print("🎤 用户开始说话")
        audio_buffer = []

    if result['speaking']:
        # 正在说话，累积音频
        audio_buffer.append(pcm_frame)

    if result['speech_end']:
        print("🔇 用户停止说话")
        # 发送到ASR
        complete_audio = b''.join(audio_buffer)
        send_to_asr(complete_audio)
        audio_buffer = []
```

#### B.3.3 JavaScript实现（浏览器端）

```javascript
// 需要使用 wasm 版本的 WebRTC VAD
// npm install @ricky0123/vad-web

class BrowserVAD {
  constructor(options = {}) {
    this.aggressiveness = options.aggressiveness || 2;
    this.sampleRate = options.sampleRate || 16000;
    this.frameDuration = options.frameDuration || 30;
    this.frameSize = (this.sampleRate * this.frameDuration) / 1000;

    this.isSpeaking = false;
    this.speechFrames = 0;
    this.silenceFrames = 0;
    this.speechThreshold = 5;
    this.silenceThreshold = 20;
    this.buffer = [];
    this.maxBufferLength = 50;
  }

  async init() {
    // 加载 VAD 模型
    const { MicVAD } = await import('@ricky0123/vad-web');

    this.vad = await MicVAD.new({
      onSpeechStart: () => {
        this.onSpeechStart && this.onSpeechStart();
      },
      onSpeechEnd: (audio) => {
        this.onSpeechEnd && this.onSpeechEnd(audio);
      },
      onVADMisfire: () => {
        console.log('VAD misfire');
      },
    });
  }

  start() {
    this.vad.start();
  }

  stop() {
    this.vad.pause();
  }

  // 手动处理单帧（如果不使用 MicVAD）
  processFrame(pcmData) {
    // 简化的能量检测实现
    const energy = this.calculateEnergy(pcmData);
    const threshold = 0.01;
    const isSpeech = energy > threshold;

    let speechStart = false;
    let speechEnd = false;

    if (isSpeech) {
      this.speechFrames++;
      this.silenceFrames = 0;

      if (!this.isSpeaking && this.speechFrames >= this.speechThreshold) {
        this.isSpeaking = true;
        speechStart = true;
      }
    } else {
      this.silenceFrames++;
      this.speechFrames = 0;

      if (this.isSpeaking && this.silenceFrames >= this.silenceThreshold) {
        this.isSpeaking = false;
        speechEnd = true;
      }
    }

    // 添加到缓冲区
    this.buffer.push({ data: pcmData, isSpeech });
    if (this.buffer.length > this.maxBufferLength) {
      this.buffer.shift();
    }

    return {
      isSpeech,
      speechStart,
      speechEnd,
      speaking: this.isSpeaking,
      energy,
    };
  }

  calculateEnergy(pcmData) {
    let sum = 0;
    for (let i = 0; i < pcmData.length; i++) {
      sum += pcmData[i] * pcmData[i];
    }
    return Math.sqrt(sum / pcmData.length);
  }

  getSpeechBuffer() {
    return this.buffer
      .filter(frame => frame.isSpeech)
      .map(frame => frame.data);
  }

  reset() {
    this.isSpeaking = false;
    this.speechFrames = 0;
    this.silenceFrames = 0;
    this.buffer = [];
  }
}

// 使用示例
async function startVAD() {
  const vad = new BrowserVAD({ aggressiveness: 2 });

  vad.onSpeechStart = () => {
    console.log('🎤 Speech started');
    audioBuffer = [];
  };

  vad.onSpeechEnd = (audio) => {
    console.log('🔇 Speech ended');
    sendToServer(audio);
  };

  await vad.init();
  vad.start();
}
```

### B.4 Silero VAD实现

#### B.4.1 原理

Silero VAD 是基于深度学习的VAD模型，使用ONNX Runtime运行，准确率更高。

#### B.4.2 Python实现

**安装依赖**
```bash
pip install torch torchaudio onnxruntime
```

**实现代码**

```python
import torch
import torchaudio
import numpy as np
from typing import Tuple

class SileroVAD:
    """Silero VAD - 高精度语音检测"""

    def __init__(self,
                 threshold=0.5,         # 检测阈值
                 sample_rate=16000,
                 min_speech_duration=0.25,   # 最小语音时长(秒)
                 min_silence_duration=0.5):  # 最小静音时长(秒)
        """初始化 Silero VAD"""

        # 加载模型
        self.model, utils = torch.hub.load(
            repo_or_dir='snakers4/silero-vad',
            model='silero_vad',
            force_reload=False
        )

        self.get_speech_timestamps = utils[0]
        self.sample_rate = sample_rate
        self.threshold = threshold
        self.min_speech_duration = min_speech_duration
        self.min_silence_duration = min_silence_duration

        # 状态
        self.reset()

    def reset(self):
        """重置模型状态"""
        self.model.reset_states()
        self.is_speaking = False
        self.speech_start_frame = None

    def process_chunk(self, audio: np.ndarray) -> Tuple[bool, float]:
        """
        处理音频块

        Args:
            audio: numpy数组，shape=(samples,)，float32格式，范围[-1, 1]

        Returns:
            (is_speech, confidence)
        """
        # 转换为tensor
        if isinstance(audio, np.ndarray):
            audio = torch.from_numpy(audio).float()

        # 确保是1D tensor
        if len(audio.shape) > 1:
            audio = audio.squeeze()

        # VAD推理
        with torch.no_grad():
            speech_prob = self.model(audio, self.sample_rate).item()

        is_speech = speech_prob > self.threshold

        return is_speech, speech_prob

    def detect_speech_segments(self, audio: np.ndarray) -> list:
        """
        检测完整音频中的语音段

        Args:
            audio: 完整音频数据

        Returns:
            [{'start': 秒, 'end': 秒, 'confidence': 置信度}, ...]
        """
        if isinstance(audio, np.ndarray):
            audio = torch.from_numpy(audio).float()

        # 获取语音时间戳
        speech_timestamps = self.get_speech_timestamps(
            audio,
            self.model,
            sampling_rate=self.sample_rate,
            threshold=self.threshold,
            min_speech_duration_ms=int(self.min_speech_duration * 1000),
            min_silence_duration_ms=int(self.min_silence_duration * 1000)
        )

        # 转换为秒
        segments = []
        for ts in speech_timestamps:
            segments.append({
                'start': ts['start'] / self.sample_rate,
                'end': ts['end'] / self.sample_rate,
                'confidence': 0.95  # Silero不直接提供置信度
            })

        return segments


class StreamingSileroVAD:
    """流式Silero VAD处理器"""

    def __init__(self,
                 threshold=0.5,
                 sample_rate=16000,
                 window_size=512):    # 处理窗口大小（样本数）

        self.vad = SileroVAD(threshold=threshold, sample_rate=sample_rate)
        self.sample_rate = sample_rate
        self.window_size = window_size

        # 状态追踪
        self.is_speaking = False
        self.speech_buffer = []
        self.silence_counter = 0
        self.silence_threshold = 30  # 连续30个窗口静音判定结束

    def process_frame(self, pcm_data: bytes) -> dict:
        """
        处理PCM音频帧

        Args:
            pcm_data: PCM16格式音频

        Returns:
            VAD结果字典
        """
        # PCM16 -> numpy array
        audio = np.frombuffer(pcm_data, dtype=np.int16).astype(np.float32) / 32768.0

        # 处理
        is_speech, confidence = self.vad.process_chunk(audio)

        speech_start = False
        speech_end = False

        if is_speech:
            self.silence_counter = 0

            if not self.is_speaking:
                self.is_speaking = True
                speech_start = True
                self.speech_buffer = []

            self.speech_buffer.append(pcm_data)

        else:
            self.silence_counter += 1

            if self.is_speaking:
                # 仍在语音段内，但当前是静音
                self.speech_buffer.append(pcm_data)

                # 检查是否结束
                if self.silence_counter >= self.silence_threshold:
                    self.is_speaking = False
                    speech_end = True

        return {
            'is_speech': is_speech,
            'speech_start': speech_start,
            'speech_end': speech_end,
            'confidence': confidence,
            'speaking': self.is_speaking,
            'speech_duration': len(self.speech_buffer) * len(pcm_data) / (self.sample_rate * 2)
        }

    def get_speech_audio(self) -> bytes:
        """获取累积的语音数据"""
        return b''.join(self.speech_buffer)

    def reset(self):
        """重置"""
        self.vad.reset()
        self.is_speaking = False
        self.speech_buffer = []
        self.silence_counter = 0


# 使用示例
def example_silero():
    vad = StreamingSileroVAD(threshold=0.5)

    while True:
        # 读取音频帧
        pcm_frame = read_audio_frame()  # 你的音频源

        result = vad.process_frame(pcm_frame)

        if result['speech_start']:
            print(f"🎤 Speech started (confidence: {result['confidence']:.2f})")

        if result['speech_end']:
            print(f"🔇 Speech ended (duration: {result['speech_duration']:.2f}s)")
            audio = vad.get_speech_audio()
            send_to_asr(audio)
            vad.reset()
```

### B.5 能量检测VAD

#### B.5.1 原理

最简单的VAD实现，基于音频能量（音量）判断。

#### B.5.2 实现

```python
import numpy as np
from collections import deque

class EnergyVAD:
    """基于能量的简单VAD"""

    def __init__(self,
                 energy_threshold=0.01,      # 能量阈值
                 sample_rate=16000,
                 frame_duration=30,
                 speech_frames_threshold=5,
                 silence_frames_threshold=20):

        self.energy_threshold = energy_threshold
        self.sample_rate = sample_rate
        self.frame_duration = frame_duration
        self.speech_frames_threshold = speech_frames_threshold
        self.silence_frames_threshold = silence_frames_threshold

        # 自适应阈值
        self.energy_history = deque(maxlen=100)
        self.adaptive_threshold = energy_threshold

        # 状态
        self.is_speaking = False
        self.speech_frames = 0
        self.silence_frames = 0

    def calculate_energy(self, pcm_data: bytes) -> float:
        """计算音频能量"""
        # PCM16 -> float32
        audio = np.frombuffer(pcm_data, dtype=np.int16).astype(np.float32) / 32768.0

        # RMS能量
        energy = np.sqrt(np.mean(audio ** 2))

        return energy

    def update_adaptive_threshold(self, energy: float):
        """更新自适应阈值"""
        self.energy_history.append(energy)

        if len(self.energy_history) >= 50:
            # 使用历史数据的中位数 + 标准差
            median = np.median(self.energy_history)
            std = np.std(self.energy_history)
            self.adaptive_threshold = median + 1.5 * std

    def process_frame(self, pcm_data: bytes) -> dict:
        """处理音频帧"""
        energy = self.calculate_energy(pcm_data)
        self.update_adaptive_threshold(energy)

        # 使用自适应阈值
        is_speech = energy > self.adaptive_threshold

        speech_start = False
        speech_end = False

        if is_speech:
            self.speech_frames += 1
            self.silence_frames = 0

            if not self.is_speaking and self.speech_frames >= self.speech_frames_threshold:
                self.is_speaking = True
                speech_start = True
        else:
            self.silence_frames += 1
            self.speech_frames = 0

            if self.is_speaking and self.silence_frames >= self.silence_frames_threshold:
                self.is_speaking = False
                speech_end = True

        return {
            'is_speech': is_speech,
            'speech_start': speech_start,
            'speech_end': speech_end,
            'energy': energy,
            'threshold': self.adaptive_threshold,
            'speaking': self.is_speaking
        }
```

### B.6 混合策略

#### B.6.1 多级VAD系统

```python
class HybridVAD:
    """混合VAD策略 - 结合多种方法"""

    def __init__(self):
        # 第一级：快速能量检测（粗筛）
        self.energy_vad = EnergyVAD(energy_threshold=0.005)

        # 第二级：WebRTC VAD（平衡）
        self.webrtc_vad = WebRTCVAD(aggressiveness=2)

        # 第三级：Silero VAD（精确，可选）
        self.silero_vad = None  # 按需加载
        self.use_silero = False

        # 投票机制
        self.vote_window = deque(maxlen=5)

    def process_frame(self, pcm_data: bytes) -> dict:
        """多级处理"""
        results = []

        # Level 1: 能量检测（始终执行，最快）
        energy_result = self.energy_vad.process_frame(pcm_data)
        results.append({
            'method': 'energy',
            'is_speech': energy_result['is_speech'],
            'weight': 0.3,
            'confidence': energy_result['energy'] / energy_result['threshold']
        })

        # Level 2: WebRTC VAD（如果能量检测通过）
        if energy_result['energy'] > 0.002:  # 低阈值
            webrtc_result = self.webrtc_vad.process_frame(pcm_data)
            results.append({
                'method': 'webrtc',
                'is_speech': webrtc_result['is_speech'],
                'weight': 0.5,
                'confidence': webrtc_result['confidence']
            })

        # Level 3: Silero VAD（关键时刻或高置信度要求时）
        if self.use_silero and energy_result['is_speech']:
            if self.silero_vad is None:
                self.silero_vad = StreamingSileroVAD()

            silero_result = self.silero_vad.process_frame(pcm_data)
            results.append({
                'method': 'silero',
                'is_speech': silero_result['is_speech'],
                'weight': 0.7,
                'confidence': silero_result['confidence']
            })

        # 加权投票
        total_weight = sum(r['weight'] for r in results)
        speech_score = sum(
            r['weight'] * (1 if r['is_speech'] else 0)
            for r in results
        ) / total_weight

        final_is_speech = speech_score > 0.5

        # 添加到投票窗口
        self.vote_window.append(final_is_speech)

        # 平滑决策（多数投票）
        smoothed_is_speech = sum(self.vote_window) > len(self.vote_window) / 2

        return {
            'is_speech': smoothed_is_speech,
            'confidence': speech_score,
            'details': results,
            'speech_start': energy_result.get('speech_start', False),
            'speech_end': energy_result.get('speech_end', False)
        }
```

### B.7 性能优化

#### B.7.1 帧大小优化

```python
# 不同场景的推荐配置
CONFIGS = {
    'low_latency': {
        'frame_duration': 10,  # 10ms
        'speech_threshold': 3,
        'silence_threshold': 10
    },
    'balanced': {
        'frame_duration': 30,  # 30ms
        'speech_threshold': 5,
        'silence_threshold': 20
    },
    'high_accuracy': {
        'frame_duration': 30,
        'speech_threshold': 8,
        'silence_threshold': 30
    }
}
```

#### B.7.2 多线程处理

```python
import threading
import queue

class AsyncVAD:
    """异步VAD处理器"""

    def __init__(self):
        self.vad = WebRTCVAD()
        self.input_queue = queue.Queue(maxsize=100)
        self.output_queue = queue.Queue()
        self.running = False
        self.thread = None

    def start(self):
        """启动处理线程"""
        self.running = True
        self.thread = threading.Thread(target=self._process_loop)
        self.thread.start()

    def stop(self):
        """停止处理"""
        self.running = False
        self.input_queue.put(None)
        if self.thread:
            self.thread.join()

    def add_audio(self, pcm_data: bytes):
        """添加音频到队列"""
        try:
            self.input_queue.put(pcm_data, block=False)
        except queue.Full:
            # 队列满，丢弃旧数据
            try:
                self.input_queue.get_nowait()
                self.input_queue.put(pcm_data)
            except:
                pass

    def get_result(self, timeout=0.1):
        """获取处理结果"""
        try:
            return self.output_queue.get(timeout=timeout)
        except queue.Empty:
            return None

    def _process_loop(self):
        """处理循环"""
        while self.running:
            try:
                pcm_data = self.input_queue.get(timeout=0.1)
                if pcm_data is None:
                    break

                result = self.vad.process_frame(pcm_data)
                self.output_queue.put(result)

            except queue.Empty:
                continue
```

### B.8 实际应用

#### B.8.1 集成到WebSocket服务

```python
import asyncio
import websockets
import json

class VADWebSocketServer:
    """带VAD的WebSocket服务"""

    def __init__(self):
        self.vad = WebRTCVAD(aggressiveness=2)
        self.clients = {}

    async def handle_client(self, websocket, path):
        """处理客户端连接"""
        client_id = id(websocket)
        self.clients[client_id] = {
            'ws': websocket,
            'vad': WebRTCVAD(aggressiveness=2),
            'audio_buffer': []
        }

        try:
            async for message in websocket:
                await self.handle_message(client_id, message)
        finally:
            del self.clients[client_id]

    async def handle_message(self, client_id, message):
        """处理消息"""
        client = self.clients[client_id]

        if isinstance(message, bytes):
            # 二进制音频数据
            await self.handle_audio(client, message)
        else:
            # JSON消息
            data = json.loads(message)
            if data['type'] == 'init':
                await client['ws'].send(json.dumps({
                    'type': 'ready',
                    'data': {'vad_enabled': True}
                }))

    async def handle_audio(self, client, pcm_data):
        """处理音频"""
        vad = client['vad']
        result = vad.process_frame(pcm_data)

        if result['speech_start']:
            # 通知开始
            await client['ws'].send(json.dumps({
                'type': 'speech_start',
                'timestamp': time.time()
            }))
            client['audio_buffer'] = []

        if result['speaking']:
            # 累积音频
            client['audio_buffer'].append(pcm_data)

        if result['speech_end']:
            # 发送完整音频到ASR
            complete_audio = b''.join(client['audio_buffer'])

            # 调用ASR
            text = await asr_service.transcribe(complete_audio)

            # 返回结果
            await client['ws'].send(json.dumps({
                'type': 'text',
                'data': text
            }))

            client['audio_buffer'] = []

    def run(self, host='0.0.0.0', port=8080):
        """运行服务器"""
        start_server = websockets.serve(self.handle_client, host, port)
        asyncio.get_event_loop().run_until_complete(start_server)
        asyncio.get_event_loop().run_forever()


# 启动服务
if __name__ == '__main__':
    server = VADWebSocketServer()
    server.run()
```

### B.9 其他VAD方案

原VAD_IMPLEMENTATION.md文档还包含以下13种VAD实现方案的详细代码和说明（共约9个完整方案，超过900行代码）：

1. **PyAnnote Audio VAD** - 基于深度学习，专注于说话人识别
2. **Nvidia NeMo VAD** - 企业级VAD，支持GPU加速
3. **SpeechBrain VAD** - 开源语音工具包
4. **Kaldi VAD** - 传统语音识别框架
5. **Azure Speech SDK VAD** - 微软云服务
6. **ONNX Runtime VAD** - 跨平台高性能
7. **Porcupine Wake Word + VAD** - 唤醒词检测组合
8. **频谱分析VAD** - 基于频谱特征
9. **OpenVINO VAD** - Intel优化
10. **自定义LSTM VAD** - 轻量级神经网络

### B.10 VAD方案全面对比

#### B.10.1 性能对比表

| VAD方案 | 准确率 | 延迟 | CPU占用 | 内存占用 | 部署难度 | 成本 |
|---------|--------|------|---------|----------|----------|------|
| **WebRTC VAD** | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | 免费 |
| **Silero VAD** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐ | 免费 |
| **PyAnnote** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐ | ⭐⭐ | ⭐⭐⭐ | 免费 |
| **NeMo VAD** | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ | 免费 |
| **能量检测** | ⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | 免费 |
| **Azure VAD** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | N/A | N/A | ⭐⭐⭐⭐⭐ | 付费 |
| **频谱分析** | ⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | 免费 |
| **自定义LSTM** | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐ | 免费 |

#### B.10.2 场景推荐

```python
# 根据场景选择VAD
VAD_RECOMMENDATIONS = {
    # 实时对话场景
    'realtime_conversation': {
        'primary': 'WebRTC VAD',
        'fallback': 'Energy Detection',
        'reason': '低延迟、轻量级'
    },

    # 语音转文字（高精度）
    'transcription': {
        'primary': 'Silero VAD',
        'fallback': 'PyAnnote',
        'reason': '高准确率、抗噪音'
    },

    # 移动端应用
    'mobile': {
        'primary': 'WebRTC VAD',
        'fallback': 'ONNX Runtime VAD',
        'reason': '省电、轻量'
    },

    # 浏览器应用
    'web': {
        'primary': '@ricky0123/vad-web',
        'fallback': 'Energy Detection',
        'reason': 'WASM支持、无服务端依赖'
    },

    # 云服务
    'cloud': {
        'primary': 'Azure/AWS VAD',
        'fallback': 'Silero VAD',
        'reason': '高可用、免维护'
    },

    # 智能音箱
    'smart_speaker': {
        'primary': 'Wake Word + WebRTC VAD',
        'fallback': 'Silero VAD',
        'reason': '唤醒词 + 连续检测'
    },

    # 会议录音
    'meeting': {
        'primary': 'PyAnnote',
        'fallback': 'Silero VAD',
        'reason': '说话人分离、高准确率'
    },

    # 嵌入式设备
    'embedded': {
        'primary': 'WebRTC VAD',
        'fallback': 'Energy Detection',
        'reason': '资源受限、实时性强'
    }
}
```

### B.11 总结

**推荐配置**

| 场景 | 推荐方案 | 配置 |
|------|----------|------|
| **浏览器客户端** | 能量检测 + WebRTC VAD (WASM) | aggressiveness=2 |
| **移动端客户端** | WebRTC VAD | aggressiveness=2 |
| **服务端（实时）** | WebRTC VAD | aggressiveness=1-2 |
| **服务端（高精度）** | Silero VAD | threshold=0.5 |
| **生产环境** | 混合策略 | 多级VAD |

**关键参数调优**

```python
# 低延迟场景
vad = WebRTCVAD(
    aggressiveness=1,        # 宽松，减少误判
    speech_threshold=3,      # 快速响应
    silence_threshold=15     # 快速结束
)

# 高准确率场景
vad = SileroVAD(
    threshold=0.6,           # 严格阈值
    min_speech_duration=0.3, # 过滤短音
    min_silence_duration=0.5 # 确保完整
)
```