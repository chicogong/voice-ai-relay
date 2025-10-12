# Voice AI Relay - 语音AI中继系统

实时语音对话系统：录音 → 识别 → AI回复 → 语音播放

## 快速开始

### 1. 运行服务

```bash
docker run -p 8080:8080 voice-ai-relay
```

### 2. 连接使用

```javascript
const ws = new WebSocket('ws://localhost:8080/relay');

ws.onopen = () => ws.send(JSON.stringify({type: 'init'}));

ws.onmessage = (e) => {
  const msg = JSON.parse(e.data);
  console.log(msg.type, msg.data);
};

// 发送音频
ws.send(JSON.stringify({
  type: 'audio',
  data: 'base64_pcm_audio'
}));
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

## 技术架构

```
┌──────────┐     WebSocket      ┌─────────────┐
│  Client  │◄──────────────────►│   Server    │
└──────────┘                     └──────┬──────┘
                                        │
                    ┌───────────────────┼───────────────────┐
                    ▼                   ▼                   ▼
              ┌─────────┐        ┌─────────┐        ┌─────────┐
              │VAD+ASR  │        │   LLM   │        │   TTS   │
              └─────────┘        └─────────┘        └─────────┘
```

### 核心模块

- **VAD**: WebRTC VAD - 语音活动检测
- **ASR**: Whisper - 语音识别
- **LLM**: GPT/Claude - 对话生成
- **TTS**: Edge TTS - 语音合成

### 技术选型

| 组件 | 推荐 | 备选 | 免费方案 |
|------|------|------|----------|
| 后端 | Go | Python/Node | - |
| ASR | Whisper | Azure/讯飞 | Whisper本地 |
| LLM | GPT-4 | Claude/通义 | Llama本地 |
| TTS | Azure | 讯飞/阿里 | Edge TTS |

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

| 方案 | 月成本 | 配置 |
|------|--------|------|
| 免费版 | $0 | Whisper本地+Ollama+Edge |
| 基础版 | <$100 | Whisper+GPT3.5+Edge |
| 标准版 | <$500 | Whisper+GPT4+Azure |
| 企业版 | 定制 | 混合部署+高可用 |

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

## License

MIT

