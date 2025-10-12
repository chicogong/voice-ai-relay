# Voice AI Relay - 语音AI中继系统

实时语音对话系统：录音 → 识别 → AI回复 → 语音播放

**🎯 开源实现方案**：Python 后端 + Web 前端

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![WebSocket](https://img.shields.io/badge/websocket-RFC%206455-green.svg)](https://tools.ietf.org/html/rfc6455)

## 快速开始

### 开源版本技术栈

**后端（Python）**
- 🐍 Python 3.8+ （AI生态丰富、开发效率高）
- 🌐 FastAPI + WebSocket（异步高性能）
- 🎤 WebRTC VAD（语音检测）
- 🔊 Whisper（本地语音识别）
- 🤖 OpenAI API / Ollama（对话生成）
- 🎵 Edge TTS（免费语音合成）

**前端（Web）**
- 📱 原生 HTML + CSS + JavaScript（零依赖、易部署）
- 🎙️ Web Audio API（音频采集）
- 🔌 WebSocket（实时通信）
- 🎨 现代 UI 设计（响应式布局）

### 1. 克隆仓库

```bash
git clone https://github.com/chicogong/voice-ai-relay.git
cd voice-ai-relay
```

### 2. 后端设置

```bash
# 安装依赖
cd server
pip install -r requirements.txt

# 配置环境变量
cp .env.example .env
# 编辑 .env 文件，添加 API 密钥

# 运行服务器
python main.py
```

### 3. 前端访问

```bash
# 打开浏览器访问
http://localhost:8080
```

或者使用静态服务器：
```bash
cd client/web
python -m http.server 3000
# 访问 http://localhost:3000
```

### 4. Docker 部署（推荐）

```bash
# 构建镜像
docker build -t voice-ai-relay .

# 运行容器
docker run -d \
  -p 8080:8080 \
  -e OPENAI_API_KEY=sk-xxx \
  voice-ai-relay

# 访问 http://localhost:8080
```

## 协议说明

### 消息格式
```json
{
  "type": "消息类型",
  "data": "消息内容"
}
```

### 消息类型（共6种）

| 类型 | 方向 | 说明 |
|------|------|------|
| init | C→S | 初始化 |
| ready | S→C | 就绪 |
| audio | C→S | 音频数据 |
| text | S→C | 识别结果 |
| reply | S→C | AI回复 |
| voice | S→C | 语音回复 |

### 完整流程

```
客户端                服务器
  │                     │
  ├──→ init ────────────→
  ←─── ready ←───────────┤
  │                     │
  ├──→ audio ───────────→ → VAD → ASR
  ←─── text ←────────────┤
  │                     │ → LLM
  ←─── reply ←───────────┤
  │                     │ → TTS
  ←─── voice ←───────────┤
  │                     │
```

## 项目结构

```
voice-ai-relay/
├── server/                      # Python 后端
│   ├── main.py                 # FastAPI 入口
│   ├── core/                   # 核心模块
│   │   ├── session.py         # 会话管理
│   │   ├── pipeline.py        # 处理管道
│   │   └── websocket.py       # WebSocket 处理
│   ├── processors/            # AI 处理器
│   │   ├── vad.py            # VAD 语音检测
│   │   ├── asr.py            # Whisper 语音识别
│   │   ├── llm.py            # OpenAI/Ollama 对话
│   │   └── tts.py            # Edge TTS 语音合成
│   ├── config.py              # 配置管理
│   ├── requirements.txt       # Python 依赖
│   └── .env.example           # 环境变量模板
│
├── client/                     # Web 前端
│   └── web/
│       ├── index.html         # 主页面
│       ├── styles.css         # 样式文件
│       ├── app.js             # 主应用逻辑
│       └── audio-processor.js # AudioWorklet 处理器
│
├── config/                     # 配置文件
│   └── config.yaml            # 服务配置
│
├── docs/                       # 文档
│   ├── README.md              # 本文档
│   ├── PROTOCOL.md            # 协议规范
│   ├── DESIGN.md              # 设计文档
│   └── CLAUDE.md              # AI 开发指南
│
├── .gitignore                 # Git 忽略文件
├── Dockerfile                 # Docker 构建文件
├── docker-compose.yml         # Docker Compose 配置
├── LICENSE                    # MIT 许可证
└── README.md                  # 项目说明
```

## 技术架构

```
┌──────────────────────────────────────────────────────────┐
│                      浏览器客户端                          │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐        │
│  │ 音频采集    │→ │ WebSocket  │→ │ 音频播放    │        │
│  │ (Web Audio)│  │ 实时通信    │  │ (Audio API)│        │
│  └────────────┘  └────────────┘  └────────────┘        │
└────────────────────────┬─────────────────────────────────┘
                         │ JSON + Binary
                         │ WebSocket
┌────────────────────────▼─────────────────────────────────┐
│                    Python 后端服务                         │
│  ┌─────────────────────────────────────────────────────┐ │
│  │              FastAPI WebSocket 网关                  │ │
│  └─────────────────────┬───────────────────────────────┘ │
│                        │                                  │
│  ┌─────────────────────▼───────────────────────────────┐ │
│  │                  会话管理器                           │ │
│  │  • 连接管理  • 状态追踪  • 音频缓冲                   │ │
│  └─────────────────────┬───────────────────────────────┘ │
│                        │                                  │
│  ┌─────────────────────▼───────────────────────────────┐ │
│  │                 处理管道（异步）                       │ │
│  │                                                       │ │
│  │  ┌──────┐   ┌──────┐   ┌──────┐   ┌──────┐        │ │
│  │  │ VAD  │──→│ ASR  │──→│ LLM  │──→│ TTS  │        │ │
│  │  │WebRTC│   │Whisper│  │OpenAI│   │Edge  │        │ │
│  │  └──────┘   └──────┘   └──────┘   └──────┘        │ │
│  │     ↓          ↓          ↓          ↓              │ │
│  │   <5ms      <500ms     <1000ms    <200ms           │ │
│  └───────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────┘
```

### 核心模块

| 模块 | 技术选型 | 作用 | 性能指标 |
|------|----------|------|----------|
| **VAD** | WebRTC VAD | 语音活动检测，识别用户何时说话 | <10ms |
| **ASR** | Whisper (tiny/base) | 语音转文字，支持多语言 | <500ms |
| **LLM** | OpenAI API / Ollama | AI 对话生成，流式输出 | <1s 首字 |
| **TTS** | Edge TTS | 文字转语音，自然流畅 | <200ms |

## 开发路线图

### v0.1 - MVP 版本 🎯 当前目标

**后端核心功能**
- [x] FastAPI + WebSocket 基础框架
- [ ] WebRTC VAD 语音检测
- [ ] Whisper 本地语音识别（tiny模型）
- [ ] OpenAI API 对话生成（流式）
- [ ] Edge TTS 语音合成
- [ ] 会话管理和状态追踪
- [ ] 基本错误处理

**前端核心功能**
- [ ] 音频录制（Web Audio API）
- [ ] WebSocket 双向通信
- [ ] 实时对话显示
- [ ] 语音播放
- [ ] 简洁 UI 界面

**部署**
- [ ] Docker 镜像
- [ ] docker-compose 一键部署
- [ ] 配置文件管理

### v0.2 - 功能增强

**后端优化**
- [ ] Silero VAD 高精度检测
- [ ] Whisper base/small 模型支持
- [ ] Ollama 本地 LLM 支持
- [ ] 流式 TTS（边合成边发送）
- [ ] 音频压缩（Opus）
- [ ] 性能监控和日志

**前端增强**
- [ ] AudioWorklet 低延迟录音
- [ ] 波形可视化
- [ ] 历史对话记录
- [ ] 设置面板（模型选择、音色等）
- [ ] 深色模式

### v0.3 - 生产就绪

**性能优化**
- [ ] 异步并发处理
- [ ] 连接池管理
- [ ] 缓存策略
- [ ] 负载均衡支持

**功能完善**
- [ ] 多语言支持（中英日韩）
- [ ] 自定义 system prompt
- [ ] 对话历史导出
- [ ] API 认证和鉴权
- [ ] 速率限制

**监控和运维**
- [ ] Prometheus 指标
- [ ] 健康检查接口
- [ ] 日志聚合
- [ ] 性能分析工具

### 技术选型（开源版）

**为什么选择 Python 后端？**
- ✅ **AI 生态丰富**：Whisper、transformers、torch 等原生支持
- ✅ **开发效率高**：代码简洁，快速迭代
- ✅ **社区活跃**：丰富的第三方库和文档
- ✅ **易于部署**：Docker 镜像小，跨平台支持好
- ⚠️ **性能权衡**：异步框架（FastAPI）性能足够，GIL 对 I/O 密集型影响小

**为什么选择原生 Web 前端？**
- ✅ **零依赖**：无需构建工具，直接运行
- ✅ **体积小**：总大小 < 50KB
- ✅ **易于理解**：代码直观，便于学习和修改
- ✅ **快速部署**：CDN 或静态服务器即可
- ⚠️ **未来可扩展**：需要时可引入 Vue/React

**AI 服务选择（开源版）**

| 组件 | 选型 | 理由 | 备选方案 |
|------|------|------|----------|
| **VAD** | WebRTC VAD | 轻量、快速、无依赖 | Silero VAD（高精度） |
| **ASR** | Whisper tiny/base | 本地部署、免费、准确 | Azure/讯飞（云服务） |
| **LLM** | OpenAI API | 质量高、流式输出 | Ollama（本地、免费） |
| **TTS** | Edge TTS | 免费、音质好、多语言 | Azure TTS（生产级） |

详见 **[DESIGN.md](./DESIGN.md)** - 完整技术设计和其他技术栈对比

## 音频编解码

### 音频格式规范

#### 输入音频（客户端 → 服务器）

**推荐格式：PCM16**
```yaml
格式: PCM (脉冲编码调制)
位深: 16-bit signed integer
采样率: 16000 Hz (16kHz)
声道: 1 (单声道/Mono)
帧长: 20-30ms
字节率: 32 KB/s (16000 × 2 bytes)
```

**为什么选择 PCM16 @ 16kHz？**
- ✅ **无损质量**：适合语音识别
- ✅ **广泛支持**：所有 ASR 引擎原生支持
- ✅ **处理简单**：无需解码，直接处理
- ✅ **低延迟**：无编解码开销
- ✅ **带宽适中**：32KB/s，可接受

**数据块大小（音频分块）**

| 分块时长 | 样本数 | 字节数 | 每秒块数 | 推荐场景 |
|---------|--------|--------|----------|----------|
| **10ms** | 160 | 320 | 100 | VoIP 通话、极低延迟 |
| **20ms** | 320 | 640 | 50 | 实时对话、低延迟优先 |
| **30ms** ✅ | 480 | 960 | 33.3 | **语音AI（推荐）** |
| **60ms** | 960 | 1920 | 16.7 | 带宽受限、非实时 |

```
计算公式：
样本数 = 采样率 × 时长 = 16000 × 0.03 = 480 samples
字节数 = 样本数 × 2 (16bit) = 480 × 2 = 960 bytes
```

**为什么选择 30ms？**

✅ **最佳平衡点**
- 延迟：30ms（用户无感知，< 50ms 阈值）
- 带宽：32 KB/s（4G 网络轻松支持）
- CPU：每秒处理 33 次（vs 10ms 的 100 次）

✅ **技术优势**
- WebRTC VAD 原生支持（10ms/20ms/30ms）
- 足够的采样点保证 VAD 准确率（480 samples）
- 网络包大小适中（960 bytes，避免频繁小包）

✅ **性能对比** (10ms vs 30ms)
```
10ms 方案：
  CPU 消耗: 3 倍（100 次/秒 vs 33 次/秒）
  网络包数: 3 倍（更多开销）
  VAD 准确率: 较低（样本少，噪音影响大）
  延迟节省: 20ms（占总延迟 < 1%）

30ms 方案：
  CPU 消耗: 标准
  网络包数: 适中
  VAD 准确率: 高（样本充足）
  延迟: 完全可接受
```

✅ **实际应用**
```
语音 AI 总延迟: ~2000ms
  VAD 检测: 750ms
  ASR 识别: 500ms
  LLM 生成: 800ms
  TTS 合成: 200ms
  其他: 50ms

音频块延迟占比: 30ms / 2000ms = 1.5%
→ 优化意义不大，反而增加系统负担
```

⚠️ **10ms 仅适用于**：
- VoIP 实时通话（总延迟 < 150ms）
- 音乐游戏（同步要求 < 50ms）
- 专业音频处理（零延迟监听）

**备选格式：Opus（带宽受限场景）**
```yaml
格式: Opus
比特率: 16-24 kbps
采样率: 16000 Hz
帧长: 20ms
压缩比: 约 10:1
用途: 移动网络、卫星通信
```

#### 输出音频（服务器 → 客户端）

**推荐格式：MP3**
```yaml
格式: MP3
比特率: 64-128 kbps
采样率: 24000 Hz (Edge TTS) / 16000 Hz
声道: 1 (单声道)
优势: 广泛兼容、压缩率高、质量好
```

**备选格式**
| 格式 | 比特率 | 压缩比 | 质量 | 兼容性 | 推荐场景 |
|------|--------|--------|------|--------|----------|
| **MP3** | 64-128k | 10:1 | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ✅ Web、通用 |
| **Opus** | 16-32k | 20:1 | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | 低带宽、WebRTC |
| **AAC** | 48-96k | 12:1 | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | iOS、高质量 |
| **WAV** | 无压缩 | 1:1 | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | 本地、无损 |

### 编解码库推荐

**音频采集和编码（客户端）**
```javascript
// Web: MediaStream API + AudioContext
navigator.mediaDevices.getUserMedia({ audio: true })
  .then(stream => {
    const audioContext = new AudioContext({ sampleRate: 16000 });
    const source = audioContext.createMediaStreamSource(stream);
    // 处理音频...
  });

// 转换为 PCM16
const pcm16 = new Int16Array(buffer.length);
for (let i = 0; i < buffer.length; i++) {
  const s = Math.max(-1, Math.min(1, buffer[i]));
  pcm16[i] = s < 0 ? s * 0x8000 : s * 0x7FFF;
}
```

**Python 音频处理**
```python
# 库推荐
import numpy as np          # 音频数据处理
import pyaudio              # 音频采集
import soundfile as sf      # 音频读写
import librosa              # 音频分析
import wave                 # WAV 文件

# PCM16 → Float32
audio = np.frombuffer(pcm_data, dtype=np.int16).astype(np.float32) / 32768.0

# Float32 → PCM16
pcm_data = (audio * 32767).astype(np.int16).tobytes()
```

**Go 音频处理**
```go
// 库推荐
import (
    "github.com/gordonklaus/portaudio"  // 音频采集
    "github.com/go-audio/wav"           // WAV 编解码
    "github.com/tosone/minimp3"         // MP3 解码
)
```

### 音频传输方式

**方式1：JSON + Base64（推荐：开发阶段）**
```json
{
  "type": "audio",
  "data": "AQIDBAU..."  // Base64 编码的 PCM16
}
```
- ✅ **优势**：简单易调试、跨语言通用
- ❌ **劣势**：额外 33% 体积开销、编解码 CPU 消耗

**方式2：WebSocket Binary Frame（推荐：生产环境）**
```
Binary Frame: [Magic 0x56 0x41][Type 0x01][Length][Metadata][PCM Data]
```
- ✅ **优势**：零开销、性能最优、延迟最低
- ❌ **劣势**：实现复杂、调试困难

**方式3：混合模式（推荐：最佳实践）**
- 控制消息：JSON（init, ready, text, reply, error）
- 音频数据：Binary（audio, voice）

### 带宽计算

**输入音频带宽**
```
PCM16 @ 16kHz: 16000 samples/s × 2 bytes = 32 KB/s = 256 kbps
每分钟: 32 KB/s × 60s = 1.92 MB

使用 Opus 压缩:
比特率 24 kbps = 3 KB/s
每分钟: 3 KB/s × 60s = 180 KB (压缩比 10.7:1)
```

**输出音频带宽**
```
MP3 @ 64 kbps: 8 KB/s
TTS 每分钟输出: 8 KB/s × 60s = 480 KB

MP3 @ 128 kbps: 16 KB/s
TTS 每分钟输出: 16 KB/s × 60s = 960 KB
```

**总带宽估算（单会话）**
- 上行：32 KB/s (PCM16) 或 3 KB/s (Opus)
- 下行：8-16 KB/s (MP3 TTS)
- **总计**：约 40-48 KB/s（≈ 384 kbps）

## 实时性传输

### WebSocket 优化

**TCP 层优化**
```python
# Python: 启用 TCP_NODELAY（禁用 Nagle 算法）
import socket
sock.setsockopt(socket.IPPROTO_TCP, socket.TCP_NODELAY, 1)

# 设置发送/接收缓冲区
sock.setsockopt(socket.SOL_SOCKET, socket.SO_SNDBUF, 65536)
sock.setsockopt(socket.SOL_SOCKET, socket.SO_RCVBUF, 65536)
```

**WebSocket 配置**
```yaml
# 推荐配置
max_message_size: 1048576      # 1MB
ping_interval: 30              # 30秒心跳
ping_timeout: 10               # 10秒超时
close_timeout: 5               # 5秒关闭超时
compression: false             # 关闭压缩（减少延迟）
```

### 音频流式传输策略

**策略1：固定帧长（推荐）**
```javascript
// 每 30ms 发送一次
setInterval(() => {
  const chunk = audioBuffer.slice(0, 960); // 30ms @ 16kHz
  ws.send(chunk);
}, 30);
```
- ✅ **优势**：延迟可预测、实现简单
- ❌ **劣势**：可能浪费带宽（静音时）

**策略2：VAD 触发（推荐：生产）**
```javascript
// 只在检测到语音时发送
if (vadResult.isSpeech) {
  ws.send(audioChunk);
}
```
- ✅ **优势**：节省带宽、降低成本
- ❌ **劣势**：VAD 延迟、实现复杂

**策略3：自适应缓冲**
```javascript
// 根据网络状况动态调整
const bufferSize = networkQuality.good ? 20 : 50; // ms
```

### 延迟优化技术

**1. 客户端优化**
```javascript
// 使用 AudioWorklet（Web Audio API）
// 延迟：~10ms（vs ScriptProcessorNode ~100ms）
await audioContext.audioWorklet.addModule('processor.js');
const workletNode = new AudioWorkletNode(audioContext, 'processor');
```

**2. 服务端优化**
- **异步处理**：VAD、ASR、LLM、TTS 并发执行
- **流式响应**：LLM 逐字输出、TTS 边合成边发送
- **预热模型**：启动时加载模型到内存/GPU

**3. 网络优化**
- **CDN 加速**：静态资源就近分发
- **专线连接**：关键路径使用专线
- **多路复用**：HTTP/2、HTTP/3
- **智能路由**：根据延迟动态选择节点

### 流式处理架构

```
┌─────────────┐
│   Client    │
└──────┬──────┘
       │ 30ms/chunk
       ▼
┌─────────────┐
│   VAD 流    │ ← 实时检测（<5ms）
└──────┬──────┘
       │ 语音段
       ▼
┌─────────────┐
│   ASR 流    │ ← 流式识别（边收边识别）
└──────┬──────┘
       │ 文本片段
       ▼
┌─────────────┐
│   LLM 流    │ ← 流式生成（逐字输出）
└──────┬──────┘
       │ Token 流
       ▼
┌─────────────┐
│   TTS 流    │ ← 流式合成（边合成边发送）
└──────┬──────┘
       │ 音频块
       ▼
┌─────────────┐
│   Client    │ ← 边接收边播放
└─────────────┘
```

**端到端延迟分解**
```
用户停止说话
  ↓ 50ms   - VAD 检测静音
  ↓ 500ms  - ASR 识别完整句子
  ↓ 800ms  - LLM 生成首字（流式）
  ↓ 200ms  - TTS 合成首音节（流式）
  ↓ 50ms   - 网络传输 + 播放
━━━━━━━━━━━━━━━━━━━━━
总计: ~1.6s（首字延迟）

完整回复: 3-5s（边说边播放）
```

### 网络抖动处理

**Jitter Buffer（抖动缓冲）**
```python
class JitterBuffer:
    def __init__(self, target_delay=50):  # 50ms
        self.buffer = []
        self.target_delay = target_delay

    def add_packet(self, packet):
        self.buffer.append((time.time(), packet))

    def get_packet(self):
        if len(self.buffer) < self.target_delay / 20:  # 20ms/packet
            return None  # 缓冲不足
        return self.buffer.pop(0)[1]
```

**丢包恢复（FEC - Forward Error Correction）**
```
发送: [P1][P2][P3] + [P1⊕P2⊕P3]  ← 冗余包
接收: [P1][丢失][P3] + [P1⊕P2⊕P3]
恢复: P2 = P1 ⊕ P3 ⊕ (P1⊕P2⊕P3)
```

## 配置

### 最小配置
```yaml
server:
  port: 8080

services:
  asr: whisper
  llm: gpt-3.5-turbo
  tts: edge-tts
```

### 环境变量
```bash
ASR_ENGINE=whisper
LLM_API_KEY=sk-xxx
TTS_VOICE=zh-CN-XiaoxiaoNeural
```

## 客户端示例

### JavaScript
```javascript
class VoiceAI {
  constructor(url) {
    this.ws = new WebSocket(url);
    this.ws.onopen = () => this.send({type: 'init'});
    this.ws.onmessage = (e) => this.onMessage(JSON.parse(e.data));
  }

  send(msg) {
    this.ws.send(JSON.stringify(msg));
  }

  sendAudio(pcmBase64) {
    this.send({type: 'audio', data: pcmBase64});
  }

  onMessage(msg) {
    // 处理: text, reply, voice
    console.log(msg);
  }
}
```

### Python
```python
import websocket
import json

ws = websocket.WebSocket()
ws.connect('ws://localhost:8080/relay')

# 初始化
ws.send(json.dumps({'type': 'init'}))

# 发送音频
ws.send(json.dumps({
  'type': 'audio',
  'data': base64_audio
}))

# 接收消息
msg = json.loads(ws.recv())
print(msg['type'], msg['data'])
```

## 性能指标

| 指标 | 目标值 | 说明 |
|------|--------|------|
| VAD延迟 | <50ms | 语音检测 |
| ASR延迟 | <500ms | 语音识别 |
| LLM延迟 | <1s | 首字延迟 |
| TTS延迟 | <200ms | 语音合成 |
| 总延迟 | <2s | 端到端 |
| 并发数 | 1000+ | 单机 |

## 部署

### Docker
```bash
docker build -t voice-ai-relay .
docker run -p 8080:8080 voice-ai-relay
```

### Kubernetes
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: voice-ai-relay
spec:
  replicas: 3
  template:
    spec:
      containers:
      - name: app
        image: voice-ai-relay
        ports:
        - containerPort: 8080
```

### 源码运行
```bash
# Go
go run main.go

# Python
pip install -r requirements.txt
python server.py

# Node.js
npm install
npm start
```

## 成本估算

### 开源版本（推荐）

| 方案 | 月成本 | 配置 | 适用场景 |
|------|--------|------|----------|
| **完全免费** | $0 | Whisper 本地 + Ollama + Edge TTS | 个人学习、本地开发 |
| **混合版** | <$50 | Whisper 本地 + GPT-3.5 + Edge TTS | 个人项目、小型应用 |
| **云端版** | <$200 | Whisper 本地 + GPT-4 + Edge TTS | 专业应用、高质量对话 |

### 详细成本分析

**按每日 100 次对话，每次 30 秒音频计算：**

| 组件 | 免费方案 | 付费方案 | 月成本估算 |
|------|----------|----------|------------|
| **ASR** | Whisper 本地 | Azure Speech | 免费 / $30 |
| **LLM** | Ollama 本地 | GPT-3.5 Turbo | 免费 / $6 |
| **LLM** | Ollama 本地 | GPT-4 | 免费 / $90 |
| **TTS** | Edge TTS | Azure TTS | 免费 / $5 |
| **服务器** | 自建 | 云服务器（2核4G） | 免费 / $10 |
| **总计** | **$0** | **$51 - $135** | - |

**GPU 成本（本地部署 Whisper）**
- RTX 3060 (12GB)：约 $300 一次性成本
- 电费：约 $5/月（24小时运行）
- 适合：个人开发、长期使用

## 贡献指南

欢迎参与 Voice AI Relay 开源项目！

### 如何贡献

1. **Fork 本仓库**
2. **创建特性分支** (`git checkout -b feature/AmazingFeature`)
3. **提交更改** (`git commit -m 'Add some AmazingFeature'`)
4. **推送到分支** (`git push origin feature/AmazingFeature`)
5. **创建 Pull Request**

### 贡献领域

**代码贡献**
- 🐛 修复 Bug
- ✨ 新增功能
- ⚡ 性能优化
- 🎨 UI/UX 改进
- 📝 代码注释和文档

**文档贡献**
- 📖 完善文档
- 🌍 多语言翻译
- 🎓 教程和示例
- 📹 视频演示

**社区贡献**
- 💬 回答问题
- 🐛 提交 Issue
- 📣 推广项目
- 🎉 分享使用经验

### 开发规范

**代码风格**
- Python: PEP 8
- JavaScript: ESLint + Prettier
- 提交信息: [Conventional Commits](https://www.conventionalcommits.org/)

**测试要求**
- 新功能需要附带单元测试
- 确保所有测试通过: `pytest`
- 代码覆盖率 > 80%

## 常见问题

### Q: 为什么选择 Python 而不是 Go？
A: Python 在 AI 领域生态更成熟，开发效率更高。对于语音 AI 项目，I/O 等待时间远大于 CPU 计算时间，Python 的异步性能足够。未来可以考虑 Go 重写高并发部分。

### Q: 可以本地部署吗？
A: 完全可以！使用 Whisper 本地 + Ollama 本地可实现完全离线运行，无需任何 API 密钥。

### Q: 支持哪些语言？
A: 目前支持中文和英文，Whisper 支持 99 种语言。后续版本将增加更多语言的 UI 和提示词。

### Q: 延迟有多低？
A:
- 本地 Whisper tiny: ~300ms
- OpenAI API: ~800ms (首字)
- Edge TTS: ~150ms
- **总计**: 约 1.5-2s（端到端）

使用云端 API 和优化后可降至 1s 以内。

### Q: 需要什么硬件配置？
A:
- **最低配置**: 4核 CPU + 8GB RAM（仅使用 API）
- **推荐配置**: 8核 CPU + 16GB RAM + RTX 3060（本地 Whisper）
- **高性能**: 16核 CPU + 32GB RAM + RTX 4090（本地全套）

### Q: 如何保护隐私？
A:
- 使用本地 Whisper + Ollama 可实现完全本地处理
- 音频数据不会被存储（可配置）
- 支持自签名证书的 HTTPS 加密
- 对话历史可选择性导出和删除

### Q: 商业使用需要授权吗？
A: 本项目采用 MIT 许可证，可自由用于商业项目。但请注意：
- OpenAI API 有使用条款
- 某些 TTS 服务可能有商业限制
- 建议查看各 AI 服务的许可协议

## 文档导航

本项目包含3个核心文档，涵盖所有技术细节：

### 核心文档

- **[README.md](./README.md)** - 快速开始（本文档）
  - 系统概述和快速部署
  - 客户端使用示例
  - 成本估算和技术选型

- **[PROTOCOL.md](./PROTOCOL.md)** - 完整协议规范（2823行）
  - 10种消息类型详细定义
  - JSON和二进制协议格式
  - 完整的客户端实现示例（JavaScript + Python）
  - 第11章：协议交互图（10种详细时序图和状态机）

- **[DESIGN.md](./DESIGN.md)** - 完整技术设计文档（2744行）
  - 系统架构和核心模块设计
  - 回调机制和数据流设计
  - 性能优化和部署方案
  - **附录A：前端实现指南**（完整的HTML/CSS/JS实现）
  - **附录B：VAD详细实现**（13种VAD方案对比和实现代码）

## 联系方式

- 💬 **问题反馈**: [GitHub Issues](https://github.com/chicogong/voice-ai-relay/issues)
- 📧 **邮件联系**: [your-email@example.com](mailto:your-email@example.com)
- 🌐 **项目主页**: [https://github.com/chicogong/voice-ai-relay](https://github.com/chicogong/voice-ai-relay)

## Star History

如果觉得这个项目有帮助，请给个 ⭐️ Star 支持一下！

[![Star History Chart](https://api.star-history.com/svg?repos=chicogong/voice-ai-relay&type=Date)](https://star-history.com/#chicogong/voice-ai-relay&Date)

## 致谢

感谢以下开源项目和服务：

- [OpenAI Whisper](https://github.com/openai/whisper) - 强大的语音识别模型
- [FastAPI](https://fastapi.tiangolo.com/) - 现代化的 Python Web 框架
- [Edge TTS](https://github.com/rany2/edge-tts) - 免费的微软 TTS 服务
- [WebRTC VAD](https://github.com/wiseman/py-webrtcvad) - 轻量级语音检测
- [Ollama](https://ollama.ai/) - 本地 LLM 运行工具

特别感谢所有贡献者的付出！

## License

MIT License

Copyright (c) 2024 Voice AI Relay Contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

