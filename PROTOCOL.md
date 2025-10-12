# Voice AI Relay 协议规范 v1.0

## 目录
- [1. 协议概述](#1-协议概述)
- [2. 连接规范](#2-连接规范)
- [3. 消息格式](#3-消息格式)
- [4. 消息类型定义](#4-消息类型定义)
- [5. 数据格式规范](#5-数据格式规范)
- [6. 错误处理](#6-错误处理)
- [7. 状态机定义](#7-状态机定义)
- [8. 性能要求](#8-性能要求)
- [9. 安全规范](#9-安全规范)
- [10. 实现参考](#10-实现参考)
- [11. 协议交互图](#11-协议交互图)

---

## 1. 协议概述

### 1.1 基本信息
- **协议名称**: Voice AI Relay Protocol (VARP)
- **协议版本**: 1.0
- **传输层**: WebSocket (RFC 6455)
- **消息编码**: JSON (RFC 8259) + Binary
- **字符编码**: UTF-8

### 1.2 核心消息类型
| 类型 | 方向 | 格式 | 说明 |
|------|------|------|------|
| init | C→S | JSON | 初始化连接 |
| ready | S→C | JSON | 服务就绪 |
| audio | C→S | JSON/Binary | 音频数据流 |
| text | S→C | JSON | 识别文本 |
| reply | S→C | JSON | AI回复 |
| voice | S→C | JSON/Binary | 语音回复 |
| interrupt | C→S | JSON | 中断当前处理 |
| error | S→C | JSON | 错误消息 |
| heartbeat | C↔S | JSON | 心跳保活 |
| close | C↔S | JSON | 关闭连接 |

---

## 2. 连接规范

### 2.1 连接URL格式
```
ws[s]://host:port/relay[?query_params]
```

**查询参数**:
- `token`: 认证令牌（必需）
- `version`: 协议版本（可选，默认1.0）
- `client_id`: 客户端标识（可选）

**示例**:
```
wss://api.example.com/relay?token=abc123&version=1.0
```

### 2.2 连接建立流程
```
1. TCP三次握手
2. WebSocket握手（HTTP Upgrade）
3. 客户端发送 init 消息
4. 服务端验证并返回 ready 消息
5. 进入正常通信状态
```

### 2.3 子协议协商（可选）
```
Sec-WebSocket-Protocol: varp-v1, varp-binary-v1
```

---

## 3. 消息格式

### 3.1 JSON消息格式（文本帧）

#### 3.1.1 标准格式
```json
{
  "type": "string",        // 必需：消息类型
  "data": any,             // 必需：消息数据（类型取决于消息类型）
  "id": "string",          // 可选：消息ID（用于追踪）
  "timestamp": 1234567890  // 可选：Unix时间戳（毫秒）
}
```

#### 3.1.2 字段说明
- **type**: 消息类型，必须是定义的类型之一
- **data**: 消息负载，根据type不同而不同
- **id**: 消息唯一标识符（UUID v4），用于请求响应追踪
- **timestamp**: 消息创建时间戳

#### 3.1.3 消息大小限制
- 单个JSON消息: ≤ 1MB
- 建议保持在 64KB 以内以获得最佳性能

### 3.2 二进制消息格式（二进制帧）

#### 3.2.1 帧结构
```
┌────────┬────────────┬──────────┬────────────┬─────────┐
│ Magic  │    Type    │  Length  │  Metadata  │  Data   │
│ 2 Bytes│   1 Byte   │ 4 Bytes  │  N Bytes   │ M Bytes │
└────────┴────────────┴──────────┴────────────┴─────────┘
```

#### 3.2.2 字段定义

**Magic Number** (2 bytes):
```
0x56 0x41  // "VA" (Voice AI)
```

**Type** (1 byte):
```
0x01 - PCM音频数据
0x02 - Opus音频数据
0x03 - 音频元数据
0x10 - 语音合成音频（MP3）
0x11 - 语音合成音频（WAV）
0x12 - 语音合成音频（Opus）
```

**Length** (4 bytes, Big Endian):
```
数据部分的字节长度（不包含头部）
最大值: 4MB (0x00400000)
```

**Metadata** (可变长度):
```json
{
  "seq": 12345,           // 序列号
  "timestamp": 1234567890, // 时间戳
  "sample_rate": 16000,   // 采样率（仅音频）
  "channels": 1           // 声道数（仅音频）
}
```
Metadata 长度由第一个字节指定（0-255 bytes）

**Data** (可变长度):
实际的二进制数据

#### 3.2.3 二进制消息示例
```
十六进制表示:
56 41 01 00 00 02 80 [metadata] [audio_data]
│  │  │  └────┬────┘
│  │  │       └─ Length: 640 bytes
│  │  └─ Type: PCM audio
│  └─ Magic: "VA"
```

### 3.3 消息分片

对于大型消息（如长音频），支持分片传输：

```json
{
  "type": "audio_chunk",
  "data": {
    "chunk_id": 1,
    "total_chunks": 10,
    "chunk_data": "base64_data",
    "session_id": "uuid"
  }
}
```

---

## 4. 消息类型定义

### 4.1 init - 初始化连接

**方向**: 客户端 → 服务器
**格式**: JSON
**说明**: WebSocket连接建立后，客户端必须首先发送此消息进行初始化

#### 请求格式
```json
{
  "type": "init",
  "id": "uuid-v4",
  "timestamp": 1234567890,
  "data": {
    "version": "1.0",                    // 协议版本
    "client": {
      "type": "web|ios|android|sdk",    // 客户端类型
      "version": "1.0.0",               // 客户端版本
      "device": "iPhone 14 Pro",        // 设备信息（可选）
      "os": "iOS 16.0"                  // 操作系统（可选）
    },
    "capabilities": {
      "audio_format": ["pcm", "opus"],  // 支持的音频格式
      "binary_mode": true,              // 是否支持二进制模式
      "streaming": true                 // 是否支持流式传输
    },
    "config": {
      "language": "zh-CN",              // 语言偏好
      "vad": {
        "enabled": true,                // 是否启用VAD
        "aggressiveness": 2             // VAD激进度 (0-3)
      },
      "asr": {
        "model": "whisper-1",           // ASR模型
        "interim_results": false        // 是否返回中间结果
      },
      "llm": {
        "model": "gpt-4",               // LLM模型
        "temperature": 0.7,             // 温度参数
        "max_tokens": 1000,             // 最大token数
        "stream": true                  // 是否流式返回
      },
      "tts": {
        "voice": "zh-CN-XiaoxiaoNeural", // 语音
        "speed": 1.0,                   // 语速 (0.5-2.0)
        "format": "mp3"                 // 音频格式
      }
    },
    "context": {                        // 上下文信息（可选）
      "user_id": "user123",
      "session_id": "prev-session-id",  // 恢复会话
      "metadata": {}                    // 自定义元数据
    }
  }
}
```

#### 响应 - 成功
服务端返回 `ready` 消息（见 4.2）

#### 响应 - 失败
服务端返回 `error` 消息（见 4.10）

#### 错误场景
- `INVALID_VERSION`: 协议版本不支持
- `INVALID_CONFIG`: 配置参数无效
- `AUTH_FAILED`: 认证失败（token无效）
- `SERVICE_UNAVAILABLE`: 服务不可用

---

### 4.2 ready - 连接就绪

**方向**: 服务器 → 客户端
**格式**: JSON
**说明**: 服务端完成初始化后返回此消息，客户端收到后方可发送音频

#### 响应格式
```json
{
  "type": "ready",
  "id": "uuid-v4",
  "timestamp": 1234567890,
  "data": {
    "session_id": "session-uuid-v4",    // 会话唯一标识
    "server": {
      "version": "1.0.0",               // 服务器版本
      "region": "us-west-1"             // 服务区域（可选）
    },
    "services": {
      "vad": {
        "enabled": true,
        "provider": "webrtc",
        "version": "1.0"
      },
      "asr": {
        "enabled": true,
        "provider": "whisper",
        "model": "whisper-1",
        "languages": ["zh-CN", "en-US"]
      },
      "llm": {
        "enabled": true,
        "provider": "openai",
        "model": "gpt-4",
        "context_length": 8192
      },
      "tts": {
        "enabled": true,
        "provider": "azure",
        "voices": ["zh-CN-XiaoxiaoNeural", "zh-CN-YunxiNeural"]
      }
    },
    "limits": {
      "max_audio_duration": 60,         // 最大音频时长（秒）
      "max_message_size": 1048576,      // 最大消息大小（字节）
      "rate_limit": 100                 // 速率限制（请求/分钟）
    },
    "config": {                         // 服务端实际使用的配置
      "language": "zh-CN",
      "audio_format": "pcm",
      "sample_rate": 16000
    }
  }
}
```

---

### 4.3 audio - 音频数据

**方向**: 客户端 → 服务器
**格式**: JSON 或 Binary
**说明**: 发送实时录音数据，建议使用二进制格式以提高效率

#### JSON格式（兼容模式）
```json
{
  "type": "audio",
  "id": "uuid-v4",
  "timestamp": 1234567890,
  "data": {
    "format": "pcm",                    // 音频格式: pcm, opus
    "sample_rate": 16000,               // 采样率（Hz）
    "channels": 1,                      // 声道数
    "bits_per_sample": 16,              // 位深度
    "encoding": "base64",               // 编码方式
    "audio": "base64_encoded_pcm",      // 音频数据
    "sequence": 123,                    // 序列号（用于排序）
    "duration_ms": 20,                  // 音频时长（毫秒）
    "vad_probability": 0.85             // VAD概率（可选，客户端VAD）
  }
}
```

#### 二进制格式（推荐）
使用 3.2 节定义的二进制帧格式：
```
Magic: 0x56 0x41
Type: 0x01 (PCM) 或 0x02 (Opus)
Length: 音频数据长度
Metadata: {"seq": 123, "timestamp": 1234567890, "sample_rate": 16000, "channels": 1}
Data: 原始音频字节
```

#### 音频规范
**PCM格式要求**:
- **编码**: PCM 16-bit signed little-endian
- **采样率**: 16000 Hz（推荐）、8000 Hz、24000 Hz、48000 Hz
- **声道数**: 1（单声道）
- **分片大小**: 20ms 或 40ms 或 60ms
  - 20ms @ 16kHz = 640 bytes
  - 40ms @ 16kHz = 1280 bytes
  - 60ms @ 16kHz = 1920 bytes

**Opus格式要求**:
- **比特率**: 16-24 kbps
- **帧大小**: 20ms、40ms、60ms
- **采样率**: 16000 Hz 或 48000 Hz

#### 发送时序要求
- 客户端应按固定间隔发送音频（如每20ms一个包）
- 必须包含递增的序列号以便服务端检测丢包
- 建议在静音期间继续发送音频（由VAD判断）

#### 服务端处理流程
```
1. 接收音频数据
2. VAD检测（如果启用）
3. 累积音频到缓冲区
4. 检测到语音结束时触发ASR
5. 返回text消息
```

---

### 4.4 text - 识别结果

**方向**: 服务器 → 客户端
**格式**: JSON
**说明**: ASR语音识别完成后返回文本结果

#### 简洁格式
```json
{
  "type": "text",
  "id": "uuid-v4",
  "timestamp": 1234567890,
  "data": "你好，请问有什么可以帮助你的吗？"
}
```

#### 完整格式
```json
{
  "type": "text",
  "id": "uuid-v4",
  "timestamp": 1234567890,
  "data": {
    "text": "你好，请问有什么可以帮助你的吗？",
    "confidence": 0.95,                 // 识别置信度 (0-1)
    "final": true,                      // 是否最终结果
    "interim": false,                   // 是否中间结果
    "language": "zh-CN",                // 识别的语言
    "language_probability": 0.98,       // 语言识别概率
    "alternatives": [                   // 备选结果（可选）
      {
        "text": "你好请问有什么可以帮助您",
        "confidence": 0.87
      }
    ],
    "timing": {
      "start_time": 0,                  // 开始时间（相对，毫秒）
      "end_time": 2500,                 // 结束时间（相对，毫秒）
      "audio_duration": 2500            // 音频时长（毫秒）
    },
    "metadata": {
      "audio_segments": 125,            // 音频分片数
      "processing_time": 450            // 处理耗时（毫秒）
    }
  }
}
```

#### 中间结果（启用interim_results时）
```json
{
  "type": "text",
  "data": {
    "text": "你好请问",
    "final": false,
    "interim": true,
    "confidence": 0.72
  }
}
```

---

### 4.5 reply - AI回复

**方向**: 服务器 → 客户端
**格式**: JSON
**说明**: LLM生成的文本回复

#### 简洁格式（非流式）
```json
{
  "type": "reply",
  "id": "uuid-v4",
  "timestamp": 1234567890,
  "data": "你好！我是AI助手，很高兴为你服务。请问有什么可以帮助你的吗？"
}
```

#### 完整格式（非流式）
```json
{
  "type": "reply",
  "id": "uuid-v4",
  "timestamp": 1234567890,
  "data": {
    "text": "你好！我是AI助手...",
    "model": "gpt-4",
    "finish_reason": "stop",            // stop, length, content_filter
    "usage": {
      "prompt_tokens": 50,
      "completion_tokens": 30,
      "total_tokens": 80
    },
    "metadata": {
      "processing_time": 1200,          // 处理耗时（毫秒）
      "cached": false                   // 是否使用缓存
    }
  }
}
```

#### 流式格式
```json
{
  "type": "reply",
  "id": "uuid-v4",
  "timestamp": 1234567890,
  "data": {
    "text": "你好",                     // 当前分片文本
    "delta": "你好",                    // 增量文本（相对上一个）
    "done": false,                      // 是否完成
    "index": 0,                         // 分片索引
    "total_text": "你好"                // 累积文本（可选）
  }
}
```

最后一个流式消息：
```json
{
  "type": "reply",
  "data": {
    "text": "",
    "delta": "",
    "done": true,
    "finish_reason": "stop",
    "usage": {
      "total_tokens": 80
    }
  }
}
```

---

### 4.6 voice - 语音回复

**方向**: 服务器 → 客户端
**格式**: JSON 或 Binary
**说明**: TTS合成的语音数据

#### JSON格式（Base64编码）
```json
{
  "type": "voice",
  "id": "uuid-v4",
  "timestamp": 1234567890,
  "data": {
    "format": "mp3",                    // 音频格式: mp3, wav, opus, pcm
    "sample_rate": 24000,               // 采样率（Hz）
    "channels": 1,                      // 声道数
    "bit_rate": 128000,                 // 比特率（仅压缩格式）
    "encoding": "base64",               // 编码方式
    "audio": "base64_encoded_audio",    // 音频数据
    "duration": 2500,                   // 时长（毫秒）
    "text": "对应的文本",                // 对应的文本
    "voice": "zh-CN-XiaoxiaoNeural",    // 使用的语音
    "metadata": {
      "processing_time": 180,           // TTS耗时（毫秒）
      "cached": false                   // 是否使用缓存
    }
  }
}
```

#### 简洁格式
```json
{
  "type": "voice",
  "id": "uuid-v4",
  "data": "base64_encoded_mp3"
}
```

#### 二进制格式（推荐，大文件）
使用 3.2 节定义的二进制帧格式：
```
Magic: 0x56 0x41
Type: 0x10 (MP3) 或 0x11 (WAV) 或 0x12 (Opus)
Length: 音频数据长度
Metadata: {"duration": 2500, "format": "mp3"}
Data: 音频文件字节
```

#### 流式语音（可选，用于长文本）
```json
{
  "type": "voice",
  "data": {
    "chunk_index": 0,
    "total_chunks": 5,
    "audio": "base64_chunk",
    "done": false
  }
}
```

---

### 4.7 interrupt - 中断请求

**方向**: 客户端 → 服务器
**格式**: JSON
**说明**: 中断当前正在进行的处理（如ASR、LLM、TTS）

#### 请求格式
```json
{
  "type": "interrupt",
  "id": "uuid-v4",
  "timestamp": 1234567890,
  "data": {
    "reason": "user_interrupt",         // 中断原因
    "target": "all"                     // 中断目标: all, asr, llm, tts
  }
}
```

#### 服务端响应
```json
{
  "type": "interrupted",
  "id": "uuid-v4",
  "data": {
    "success": true,
    "interrupted_tasks": ["llm", "tts"]
  }
}
```

#### 应用场景
- 用户说话打断AI语音播放
- 用户取消当前请求
- 超时或错误情况

---

### 4.8 heartbeat - 心跳保活

**方向**: 双向
**格式**: JSON
**说明**: 保持连接活跃，检测连接状态

#### 客户端请求
```json
{
  "type": "heartbeat",
  "id": "uuid-v4",
  "timestamp": 1234567890,
  "data": {
    "client_time": 1234567890
  }
}
```

#### 服务端响应
```json
{
  "type": "heartbeat",
  "id": "same-uuid",
  "timestamp": 1234567900,
  "data": {
    "server_time": 1234567900,
    "latency": 10,                      // 往返延迟（毫秒）
    "status": "ok"
  }
}
```

#### 心跳策略
- 客户端每30秒发送一次心跳
- 服务端必须在5秒内响应
- 连续3次心跳失败则认为连接断开

---

### 4.9 close - 关闭连接

**方向**: 双向
**格式**: JSON
**说明**: 优雅关闭连接

#### 客户端请求
```json
{
  "type": "close",
  "id": "uuid-v4",
  "timestamp": 1234567890,
  "data": {
    "reason": "user_logout",            // 关闭原因
    "save_session": true                // 是否保存会话
  }
}
```

#### 服务端确认
```json
{
  "type": "close",
  "id": "same-uuid",
  "data": {
    "success": true,
    "session_saved": true,
    "message": "再见！"
  }
}
```

之后双方关闭WebSocket连接（发送Close帧）

---

### 4.10 error - 错误消息

**方向**: 服务器 → 客户端
**格式**: JSON
**说明**: 通知客户端发生错误

#### 标准格式
```json
{
  "type": "error",
  "id": "uuid-v4",
  "timestamp": 1234567890,
  "data": {
    "code": "ERROR_CODE",               // 错误代码
    "message": "人类可读的错误描述",     // 错误消息
    "details": {                        // 详细信息（可选）
      "field": "audio.format",
      "expected": "pcm",
      "received": "unknown"
    },
    "retry_after": 5000,                // 重试延迟（毫秒，可选）
    "fatal": false,                     // 是否致命错误
    "request_id": "original-request-id" // 关联的请求ID
  }
}
```

---

## 5. 数据格式规范

### 5.1 音频格式

#### PCM格式
```
- 编码: Linear PCM
- 位深度: 16-bit signed integer
- 字节序: Little-endian
- 采样率: 16000 Hz (推荐), 8000 Hz, 24000 Hz, 48000 Hz
- 声道: 单声道 (Mono)
- 容器: Raw (无容器)
```

#### Opus格式
```
- 编码: Opus (RFC 6716)
- 比特率: 16-24 kbps
- 采样率: 16000 Hz 或 48000 Hz
- 帧大小: 20ms, 40ms, 60ms
- 复杂度: 5-10
- 容器: Ogg 或 Raw
```

### 5.2 文本编码
- **字符集**: UTF-8
- **换行符**: `\n` (LF)
- **最大长度**: 10000 字符
- **特殊字符**: 需要正确转义

### 5.3 时间戳
- **格式**: Unix时间戳（毫秒）
- **类型**: int64
- **示例**: 1234567890123

### 5.4 UUID格式
- **版本**: UUID v4
- **格式**: 8-4-4-4-12 十六进制
- **示例**: `550e8400-e29b-41d4-a716-446655440000`

---

## 6. 错误处理

### 6.1 错误码定义

#### 客户端错误 (4xx)

| 错误码 | HTTP等价 | 说明 | 处理建议 |
|--------|----------|------|----------|
| INVALID_MESSAGE | 400 | 消息格式错误 | 检查JSON格式 |
| INVALID_AUDIO | 400 | 音频格式错误 | 检查音频规范 |
| MISSING_FIELD | 400 | 缺少必需字段 | 补充缺失字段 |
| AUTH_FAILED | 401 | 认证失败 | 检查token |
| AUTH_EXPIRED | 401 | 认证过期 | 刷新token |
| FORBIDDEN | 403 | 无权限 | 联系管理员 |
| NOT_READY | 403 | 连接未就绪 | 等待ready消息 |
| NOT_FOUND | 404 | 资源不存在 | 检查请求参数 |
| QUOTA_EXCEEDED | 429 | 配额超限 | 等待或升级 |
| RATE_LIMITED | 429 | 频率限制 | 降低请求频率 |

#### 服务端错误 (5xx)

| 错误码 | HTTP等价 | 说明 | 处理建议 |
|--------|----------|------|----------|
| INTERNAL_ERROR | 500 | 内部错误 | 稍后重试 |
| VAD_ERROR | 500 | VAD服务错误 | 重试或禁用VAD |
| ASR_ERROR | 500 | ASR服务错误 | 稍后重试 |
| LLM_ERROR | 500 | LLM服务错误 | 稍后重试 |
| TTS_ERROR | 500 | TTS服务错误 | 稍后重试 |
| SERVICE_UNAVAILABLE | 503 | 服务不可用 | 稍后重试 |
| TIMEOUT | 504 | 处理超时 | 重新发送 |
| OVERLOADED | 503 | 服务过载 | 稍后重试 |

#### 连接错误 (1xxx)

| 错误码 | 说明 | 处理建议 |
|--------|------|----------|
| CONNECTION_FAILED | 连接失败 | 检查网络 |
| CONNECTION_LOST | 连接丢失 | 重新连接 |
| PROTOCOL_ERROR | 协议错误 | 检查协议版本 |
| UNSUPPORTED_VERSION | 版本不支持 | 升级客户端 |

### 6.2 错误处理流程

```
┌─────────────┐
│  发生错误    │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│ 判断错误类型 │
└──────┬──────┘
       │
       ├─→ 客户端错误 (4xx) ─→ 修正后重试
       │
       ├─→ 服务端错误 (5xx) ─→ 指数退避重试
       │
       └─→ 致命错误 ─────────→ 断开连接，通知用户
```

### 6.3 重试策略

#### 指数退避算法
```python
def calculate_retry_delay(attempt: int, base_delay: int = 1000) -> int:
    """
    attempt: 重试次数 (0, 1, 2, ...)
    base_delay: 基础延迟（毫秒）
    return: 延迟时间（毫秒）
    """
    max_delay = 60000  # 最大60秒
    delay = min(base_delay * (2 ** attempt), max_delay)
    jitter = random.uniform(0, delay * 0.1)  # 10%抖动
    return int(delay + jitter)
```

#### 重试次数限制
- **临时错误**: 最多重试 3 次
- **速率限制**: 遵循 `retry_after` 指定的延迟
- **致命错误**: 不重试，直接失败

### 6.4 错误示例

#### 示例1: 音频格式错误
```json
{
  "type": "error",
  "data": {
    "code": "INVALID_AUDIO",
    "message": "音频格式不支持",
    "details": {
      "expected_formats": ["pcm", "opus"],
      "received_format": "mp3"
    },
    "fatal": false
  }
}
```

#### 示例2: 配额超限
```json
{
  "type": "error",
  "data": {
    "code": "QUOTA_EXCEEDED",
    "message": "本月配额已用完",
    "details": {
      "quota_limit": 1000,
      "quota_used": 1000,
      "reset_time": 1672531200000
    },
    "retry_after": 3600000,
    "fatal": true
  }
}
```

#### 示例3: 服务超时
```json
{
  "type": "error",
  "data": {
    "code": "TIMEOUT",
    "message": "ASR处理超时",
    "details": {
      "service": "asr",
      "timeout": 30000,
      "elapsed": 30500
    },
    "fatal": false
  }
}
```

---

## 7. 状态机定义

### 7.1 连接状态

```
DISCONNECTED    // 未连接
    ↓ connect()
CONNECTING      // 连接中
    ↓ onopen
CONNECTED       // WebSocket已连接
    ↓ send(init)
INITIALIZING    // 初始化中
    ↓ recv(ready)
READY           // 就绪，可以发送音频
    ↓ send(audio)
PROCESSING      // 处理中（VAD/ASR/LLM/TTS）
    ↓ recv(text/reply/voice)
READY           // 回到就绪状态
    ↓ send(close) or onerror
CLOSING         // 关闭中
    ↓ onclose
DISCONNECTED    // 已断开
```

### 7.2 状态转换表

| 当前状态 | 事件 | 下一状态 | 动作 |
|---------|------|---------|------|
| DISCONNECTED | connect() | CONNECTING | 建立WebSocket连接 |
| CONNECTING | onopen | CONNECTED | - |
| CONNECTING | onerror | DISCONNECTED | 报告连接失败 |
| CONNECTED | send(init) | INITIALIZING | 发送初始化消息 |
| INITIALIZING | recv(ready) | READY | 保存会话信息 |
| INITIALIZING | recv(error) | CONNECTED | 报告初始化失败 |
| READY | send(audio) | PROCESSING | 开始发送音频 |
| PROCESSING | send(audio) | PROCESSING | 继续发送音频 |
| PROCESSING | recv(text) | PROCESSING | 接收识别结果 |
| PROCESSING | recv(reply) | PROCESSING | 接收AI回复 |
| PROCESSING | recv(voice) | READY | 接收语音，完成一轮 |
| PROCESSING | send(interrupt) | READY | 中断处理 |
| ANY | send(close) | CLOSING | 发送关闭消息 |
| ANY | onerror | CLOSING | 发生错误 |
| CLOSING | onclose | DISCONNECTED | 清理资源 |

### 7.3 会话状态

每个会话包含以下状态：

```json
{
  "session_id": "uuid",
  "state": "READY",
  "created_at": 1234567890,
  "last_activity": 1234567890,
  "audio_buffer": [],
  "conversation_history": [
    {"role": "user", "content": "..."},
    {"role": "assistant", "content": "..."}
  ],
  "statistics": {
    "audio_packets_sent": 100,
    "audio_packets_received": 100,
    "messages_sent": 10,
    "messages_received": 10,
    "errors": 0
  }
}
```

---

## 8. 性能要求

### 8.1 延迟指标

| 指标 | 目标值 | 最大值 | 说明 |
|------|--------|--------|------|
| 连接建立 | <500ms | 2s | TCP + WebSocket握手 |
| 初始化 | <200ms | 1s | init → ready |
| VAD延迟 | <50ms | 100ms | 检测语音活动 |
| ASR延迟 | <500ms | 2s | 语音识别 |
| LLM首字 | <1s | 3s | 第一个token |
| TTS延迟 | <200ms | 1s | 语音合成 |
| 端到端 | <2s | 5s | 用户说完→听到回复 |

### 8.2 吞吐量

| 指标 | 目标值 | 说明 |
|------|--------|------|
| 并发连接 | 1000+ | 单实例 |
| 音频处理 | 20x实时 | ASR处理速度 |
| 消息吞吐 | 10000/s | 每秒消息数 |
| 带宽（上行） | 20KB/s | PCM@16kHz |
| 带宽（下行） | 4KB/s | MP3@32kbps |

### 8.3 可靠性

| 指标 | 目标值 | 说明 |
|------|--------|------|
| 可用性 | 99.9% | 月度 |
| 错误率 | <0.1% | 请求失败率 |
| 丢包容忍 | 5% | 音频丢包 |
| 断线重连 | <3s | 自动重连时间 |

### 8.4 音频质量

| 指标 | 要求 |
|------|------|
| 采样率 | ≥16kHz |
| 位深度 | 16-bit |
| 信噪比 | >20dB |
| 丢包率 | <1% |
| 抖动 | <50ms |

---

## 9. 安全规范

### 9.1 传输安全

**强制要求**:
- 生产环境必须使用 `wss://` (WebSocket over TLS)
- TLS 版本 ≥ 1.2
- 禁用不安全的加密套件

**推荐配置**:
```
TLS 1.3
Cipher Suites: TLS_AES_128_GCM_SHA256, TLS_AES_256_GCM_SHA384
```

### 9.2 认证与授权

#### Token认证（推荐）
```
wss://api.example.com/relay?token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

Token要求:
- 使用JWT (JSON Web Token)
- 包含过期时间 (`exp`)
- 签名算法: HS256 或 RS256

#### 请求头认证（备选）
```
Authorization: Bearer <token>
```

### 9.3 数据安全

**敏感数据处理**:
- 音频数据加密传输
- 不在日志中记录完整音频
- 对话历史加密存储
- 定期清理过期数据

**数据保留策略**:
- 音频数据: 处理后立即删除或最多保留24小时
- 文本数据: 根据用户协议保留
- 会话数据: 会话结束后保留7天

### 9.4 速率限制

| 限制类型 | 默认值 | 说明 |
|---------|--------|------|
| 连接频率 | 10/分钟 | 每IP |
| 消息频率 | 100/分钟 | 每会话 |
| 音频时长 | 60秒/次 | 单次音频 |
| 日配额 | 1000次 | 每用户 |

### 9.5 输入验证

**音频数据验证**:
- 检查Magic Number (二进制模式)
- 验证音频格式和参数
- 限制音频大小 (≤4MB)
- 检测异常数据模式

**消息验证**:
- JSON格式校验
- 字段类型检查
- 长度限制
- 特殊字符过滤

---

## 10. 实现参考

### 10.1 完整交互流程

```
客户端                           服务器
  │                                 │
  ├──→ WebSocket连接 ──────────────→│
  │                                 │
  ├──→ init {"version":"1.0"} ─────→│
  │                                 │ (验证token)
  │                                 │ (初始化服务)
  ←─── ready {"session_id":"xx"} ←──┤
  │                                 │
  │                                 │
  │ (用户开始说话)                  │
  ├──→ audio (二进制 PCM) ─────────→│
  ├──→ audio (二进制 PCM) ─────────→│ → VAD检测
  ├──→ audio (二进制 PCM) ─────────→│ → 累积缓冲
  │...                              │
  │                                 │ (检测到语音结束)
  │                                 │ → ASR识别
  ←─── text "你好" ←─────────────────┤
  │                                 │
  │                                 │ → LLM处理
  ←─── reply "你好！..." (流式) ←───┤
  ←─── reply "有什么..." (流式) ←───┤
  ←─── reply done=true ←────────────┤
  │                                 │
  │                                 │ → TTS合成
  ←─── voice (MP3二进制) ←─────────┤
  │ (播放音频)                      │
  │                                 │
  │                                 │
  │ (用户又说话)                    │
  ├──→ audio ──────────────────────→│
  │...                              │
  │                                 │
  │ (用户打断)                      │
  ├──→ interrupt ──────────────────→│ (停止TTS)
  ←─── interrupted ←────────────────┤
  │                                 │
  │                                 │
  │ (会话结束)                      │
  ├──→ close ──────────────────────→│
  ←─── close ←──────────────────────┤
  │                                 │
  ├──→ WebSocket Close ────────────→│
  │                                 │
```

### 10.2 客户端实现示例

#### JavaScript/TypeScript 客户端

```javascript
class VoiceAIClient {
  constructor(url, token) {
    this.url = url;
    this.token = token;
    this.ws = null;
    this.sessionId = null;
    this.state = 'DISCONNECTED';
    this.audioSequence = 0;
  }

  // 连接
  async connect() {
    return new Promise((resolve, reject) => {
      this.ws = new WebSocket(`${this.url}?token=${this.token}`);
      this.state = 'CONNECTING';

      this.ws.onopen = () => {
        this.state = 'CONNECTED';
        this.initialize();
      };

      this.ws.onmessage = (event) => {
        this.handleMessage(event.data);
      };

      this.ws.onerror = (error) => {
        this.state = 'DISCONNECTED';
        reject(error);
      };

      this.ws.onclose = () => {
        this.state = 'DISCONNECTED';
      };
    });
  }

  // 初始化
  initialize() {
    const initMsg = {
      type: 'init',
      id: this.generateUUID(),
      timestamp: Date.now(),
      data: {
        version: '1.0',
        client: {
          type: 'web',
          version: '1.0.0'
        },
        capabilities: {
          audio_format: ['pcm'],
          binary_mode: true,
          streaming: true
        },
        config: {
          language: 'zh-CN',
          vad: { enabled: true, aggressiveness: 2 },
          asr: { model: 'whisper-1' },
          llm: { model: 'gpt-4', stream: true },
          tts: { voice: 'zh-CN-XiaoxiaoNeural', format: 'mp3' }
        }
      }
    };
    this.send(initMsg);
    this.state = 'INITIALIZING';
  }

  // 处理消息
  handleMessage(data) {
    if (data instanceof ArrayBuffer) {
      this.handleBinaryMessage(data);
      return;
    }

    const msg = JSON.parse(data);

    switch (msg.type) {
      case 'ready':
        this.sessionId = msg.data.session_id;
        this.state = 'READY';
        this.onReady && this.onReady(msg.data);
        break;

      case 'text':
        this.onText && this.onText(msg.data);
        break;

      case 'reply':
        this.onReply && this.onReply(msg.data);
        break;

      case 'voice':
        this.onVoice && this.onVoice(msg.data);
        this.state = 'READY';
        break;

      case 'error':
        this.onError && this.onError(msg.data);
        break;

      case 'heartbeat':
        // 自动响应心跳
        break;
    }
  }

  // 发送音频（JSON格式）
  sendAudioJSON(pcmData) {
    const audioMsg = {
      type: 'audio',
      id: this.generateUUID(),
      timestamp: Date.now(),
      data: {
        format: 'pcm',
        sample_rate: 16000,
        channels: 1,
        bits_per_sample: 16,
        encoding: 'base64',
        audio: this.arrayBufferToBase64(pcmData),
        sequence: this.audioSequence++,
        duration_ms: (pcmData.byteLength / 2 / 16000) * 1000
      }
    };
    this.send(audioMsg);
    this.state = 'PROCESSING';
  }

  // 发送音频（二进制格式 - 推荐）
  sendAudioBinary(pcmData) {
    const metadata = {
      seq: this.audioSequence++,
      timestamp: Date.now(),
      sample_rate: 16000,
      channels: 1
    };
    const metadataStr = JSON.stringify(metadata);
    const metadataBytes = new TextEncoder().encode(metadataStr);

    // 构造二进制帧
    const frame = new ArrayBuffer(7 + metadataBytes.length + pcmData.byteLength);
    const view = new DataView(frame);

    // Magic Number
    view.setUint8(0, 0x56);  // 'V'
    view.setUint8(1, 0x41);  // 'A'

    // Type: 0x01 (PCM)
    view.setUint8(2, 0x01);

    // Length (Big Endian)
    view.setUint32(3, metadataBytes.length + pcmData.byteLength, false);

    // Metadata length
    view.setUint8(7, metadataBytes.length);

    // Metadata
    new Uint8Array(frame, 8, metadataBytes.length).set(metadataBytes);

    // Audio data
    new Uint8Array(frame, 8 + metadataBytes.length).set(new Uint8Array(pcmData));

    this.ws.send(frame);
    this.state = 'PROCESSING';
  }

  // 中断
  interrupt() {
    const msg = {
      type: 'interrupt',
      id: this.generateUUID(),
      timestamp: Date.now(),
      data: {
        reason: 'user_interrupt',
        target: 'all'
      }
    };
    this.send(msg);
  }

  // 关闭连接
  close() {
    const msg = {
      type: 'close',
      id: this.generateUUID(),
      timestamp: Date.now(),
      data: {
        reason: 'user_logout',
        save_session: true
      }
    };
    this.send(msg);
    this.state = 'CLOSING';
  }

  // 发送消息
  send(msg) {
    if (this.ws && this.ws.readyState === WebSocket.OPEN) {
      this.ws.send(JSON.stringify(msg));
    }
  }

  // 工具函数
  generateUUID() {
    return 'xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx'.replace(/[xy]/g, (c) => {
      const r = Math.random() * 16 | 0;
      const v = c === 'x' ? r : (r & 0x3 | 0x8);
      return v.toString(16);
    });
  }

  arrayBufferToBase64(buffer) {
    const bytes = new Uint8Array(buffer);
    let binary = '';
    for (let i = 0; i < bytes.length; i++) {
      binary += String.fromCharCode(bytes[i]);
    }
    return btoa(binary);
  }

  handleBinaryMessage(data) {
    const view = new DataView(data);

    // 检查Magic Number
    if (view.getUint8(0) !== 0x56 || view.getUint8(1) !== 0x41) {
      console.error('Invalid binary message');
      return;
    }

    const type = view.getUint8(2);
    const length = view.getUint32(3, false);

    // 解析语音数据
    if (type === 0x10) {  // MP3
      const audioData = data.slice(7);
      this.onVoice && this.onVoice({ audio: audioData, format: 'mp3' });
    }
  }
}

// 使用示例
const client = new VoiceAIClient('wss://api.example.com/relay', 'your-token');

client.onReady = (data) => {
  console.log('Connected:', data.session_id);
  startRecording();
};

client.onText = (text) => {
  console.log('Recognized:', text);
};

client.onReply = (reply) => {
  if (reply.done) {
    console.log('Reply completed');
  } else {
    console.log('Reply chunk:', reply.text);
  }
};

client.onVoice = (voice) => {
  playAudio(voice.audio);
};

client.onError = (error) => {
  console.error('Error:', error);
};

client.connect();
```

#### Python 客户端

```python
import asyncio
import websockets
import json
import base64
import struct
from typing import Callable, Optional

class VoiceAIClient:
    def __init__(self, url: str, token: str):
        self.url = f"{url}?token={token}"
        self.ws = None
        self.session_id = None
        self.state = 'DISCONNECTED'
        self.audio_sequence = 0

        # 回调函数
        self.on_ready: Optional[Callable] = None
        self.on_text: Optional[Callable] = None
        self.on_reply: Optional[Callable] = None
        self.on_voice: Optional[Callable] = None
        self.on_error: Optional[Callable] = None

    async def connect(self):
        """连接到服务器"""
        self.ws = await websockets.connect(self.url)
        self.state = 'CONNECTED'
        await self.initialize()

        # 启动消息处理循环
        asyncio.create_task(self.message_loop())

    async def initialize(self):
        """初始化连接"""
        init_msg = {
            'type': 'init',
            'id': self.generate_uuid(),
            'timestamp': int(time.time() * 1000),
            'data': {
                'version': '1.0',
                'client': {
                    'type': 'python',
                    'version': '1.0.0'
                },
                'capabilities': {
                    'audio_format': ['pcm'],
                    'binary_mode': True,
                    'streaming': True
                },
                'config': {
                    'language': 'zh-CN',
                    'vad': {'enabled': True, 'aggressiveness': 2},
                    'asr': {'model': 'whisper-1'},
                    'llm': {'model': 'gpt-4', 'stream': True},
                    'tts': {'voice': 'zh-CN-XiaoxiaoNeural', 'format': 'mp3'}
                }
            }
        }
        await self.send(init_msg)
        self.state = 'INITIALIZING'

    async def message_loop(self):
        """消息接收循环"""
        try:
            async for message in self.ws:
                if isinstance(message, bytes):
                    await self.handle_binary_message(message)
                else:
                    await self.handle_message(message)
        except websockets.exceptions.ConnectionClosed:
            self.state = 'DISCONNECTED'

    async def handle_message(self, data: str):
        """处理JSON消息"""
        msg = json.loads(data)

        if msg['type'] == 'ready':
            self.session_id = msg['data']['session_id']
            self.state = 'READY'
            if self.on_ready:
                await self.on_ready(msg['data'])

        elif msg['type'] == 'text':
            if self.on_text:
                await self.on_text(msg['data'])

        elif msg['type'] == 'reply':
            if self.on_reply:
                await self.on_reply(msg['data'])

        elif msg['type'] == 'voice':
            if self.on_voice:
                await self.on_voice(msg['data'])
            self.state = 'READY'

        elif msg['type'] == 'error':
            if self.on_error:
                await self.on_error(msg['data'])

    async def send_audio_binary(self, pcm_data: bytes):
        """发送音频（二进制格式）"""
        metadata = {
            'seq': self.audio_sequence,
            'timestamp': int(time.time() * 1000),
            'sample_rate': 16000,
            'channels': 1
        }
        self.audio_sequence += 1

        metadata_bytes = json.dumps(metadata).encode('utf-8')
        metadata_len = len(metadata_bytes)

        # 构造二进制帧
        frame = struct.pack(
            f'>2sBIB{metadata_len}s',
            b'VA',  # Magic
            0x01,   # Type: PCM
            metadata_len + len(pcm_data),  # Length
            metadata_len,
            metadata_bytes
        ) + pcm_data

        await self.ws.send(frame)
        self.state = 'PROCESSING'

    async def interrupt(self):
        """中断当前处理"""
        msg = {
            'type': 'interrupt',
            'id': self.generate_uuid(),
            'timestamp': int(time.time() * 1000),
            'data': {
                'reason': 'user_interrupt',
                'target': 'all'
            }
        }
        await self.send(msg)

    async def close(self):
        """关闭连接"""
        msg = {
            'type': 'close',
            'id': self.generate_uuid(),
            'timestamp': int(time.time() * 1000),
            'data': {
                'reason': 'user_logout',
                'save_session': True
            }
        }
        await self.send(msg)
        await self.ws.close()
        self.state = 'DISCONNECTED'

    async def send(self, msg: dict):
        """发送JSON消息"""
        await self.ws.send(json.dumps(msg))

    @staticmethod
    def generate_uuid() -> str:
        import uuid
        return str(uuid.uuid4())

    async def handle_binary_message(self, data: bytes):
        """处理二进制消息"""
        # 解析二进制帧
        magic = data[0:2]
        if magic != b'VA':
            return

        type_byte = data[2]

        # 0x10 = MP3 语音
        if type_byte == 0x10:
            audio_data = data[7:]
            if self.on_voice:
                await self.on_voice({'audio': audio_data, 'format': 'mp3'})


# 使用示例
async def main():
    client = VoiceAIClient('wss://api.example.com/relay', 'your-token')

    client.on_ready = lambda data: print(f"Connected: {data['session_id']}")
    client.on_text = lambda text: print(f"Recognized: {text}")
    client.on_reply = lambda reply: print(f"Reply: {reply}")
    client.on_voice = lambda voice: print(f"Received voice: {len(voice['audio'])} bytes")
    client.on_error = lambda error: print(f"Error: {error}")

    await client.connect()

    # 发送音频示例
    pcm_data = b'\x00' * 640  # 20ms @ 16kHz
    await client.send_audio_binary(pcm_data)

    # 等待一段时间
    await asyncio.sleep(10)

    await client.close()

asyncio.run(main())
```

### 10.3 测试工具

#### WebSocket测试（wscat）
```bash
# 安装
npm install -g wscat

# 连接
wscat -c "wss://api.example.com/relay?token=your-token"

# 发送消息
> {"type":"init","data":{"version":"1.0"}}
< {"type":"ready","data":{"session_id":"..."}}
```

#### 性能测试脚本
```python
import asyncio
import websockets
import time

async def test_latency(url: str, token: str, iterations: int = 100):
    """测试端到端延迟"""
    latencies = []

    for i in range(iterations):
        start = time.time()

        async with websockets.connect(f"{url}?token={token}") as ws:
            # Init
            await ws.send(json.dumps({'type': 'init', 'data': {'version': '1.0'}}))
            await ws.recv()  # ready

            # Send audio
            audio_start = time.time()
            await ws.send(json.dumps({'type': 'audio', 'data': 'base64_audio'}))

            # Wait for response
            async for msg in ws:
                data = json.loads(msg)
                if data['type'] == 'voice':
                    latency = time.time() - audio_start
                    latencies.append(latency)
                    break

        # 避免过快
        await asyncio.sleep(0.1)

    print(f"Average latency: {sum(latencies)/len(latencies)*1000:.2f}ms")
    print(f"P50: {sorted(latencies)[len(latencies)//2]*1000:.2f}ms")
    print(f"P95: {sorted(latencies)[int(len(latencies)*0.95)]*1000:.2f}ms")
    print(f"P99: {sorted(latencies)[int(len(latencies)*0.99)]*1000:.2f}ms")

asyncio.run(test_latency('wss://api.example.com/relay', 'your-token'))
```

---

## 附录

### A. 协议版本历史

| 版本 | 日期 | 变更说明 |
|------|------|----------|
| 1.0 | 2025-01 | 初始版本 |

### B. 参考文档

- [RFC 6455 - WebSocket Protocol](https://tools.ietf.org/html/rfc6455)
- [RFC 8259 - JSON Specification](https://tools.ietf.org/html/rfc8259)
- [RFC 6716 - Opus Audio Codec](https://tools.ietf.org/html/rfc6716)
- [WebRTC VAD](https://webrtc.org/)

### C. 常见问题

**Q: 为什么推荐使用二进制格式传输音频？**
A: 二进制格式比Base64编码减少33%的数据量，降低带宽消耗和CPU开销。

**Q: 如何处理网络断线？**
A: 实现自动重连机制，使用指数退避算法，保存会话状态以便恢复。

**Q: 心跳间隔建议多久？**
A: 推荐30秒，可根据网络环境调整（15-60秒）。

**Q: 如何优化首字延迟？**
A: 使用流式LLM响应，TTS与LLM并行处理，采用边生成边合成策略。

---

---

## 11. 协议交互图

> 本章提供详细的协议交互时序图、状态图和流程图，帮助理解系统的通信机制。

### 11.1 连接建立流程

#### 11.1.1 完整握手时序

```
客户端                            网络层                           服务器
  │                                │                                │
  │ ════════ TCP 三次握手 ═════════│                                │
  ├─────── SYN ─────────────────────────────────────────────────→ │
  │                                │                                │
  │ ←────── SYN+ACK ──────────────────────────────────────────────┤
  │                                │                                │
  ├─────── ACK ─────────────────────────────────────────────────→ │
  │                                │                                │
  │ ═════ WebSocket 握手 ══════════│                                │
  ├── GET /relay?token=xxx ────────────────────────────────────→  │
  │   Upgrade: websocket           │                                │
  │   Connection: Upgrade          │                                │
  │   Sec-WebSocket-Key: xxx       │                                │
  │   Sec-WebSocket-Version: 13    │                                │
  │                                │                                │
  │                                │                       验证token │
  │                                │                       初始化资源 │
  │                                │                                │
  │ ←── HTTP/1.1 101 Switching ─────────────────────────────────── │
  │     Upgrade: websocket         │                                │
  │     Connection: Upgrade        │                                │
  │     Sec-WebSocket-Accept: xxx  │                                │
  │                                │                                │
  │ ══════ 应用层握手 ═════════════│                                │
  ├── init ────────────────────────────────────────────────────→  │
  │   {                            │                                │
  │     "type": "init",            │                                │
  │     "data": {                  │                                │
  │       "version": "1.0",        │                       验证协议版本 │
  │       "config": {...}          │                       创建会话   │
  │     }                          │                       初始化VAD  │
  │   }                            │                       初始化ASR  │
  │                                │                       初始化LLM  │
  │                                │                       初始化TTS  │
  │                                │                                │
  │ ←── ready ──────────────────────────────────────────────────── │
  │   {                            │                                │
  │     "type": "ready",           │                                │
  │     "data": {                  │                                │
  │       "session_id": "uuid",    │                                │
  │       "services": {...}        │                                │
  │     }                          │                                │
  │   }                            │                                │
  │                                │                                │
  │ ✓ 连接就绪                      │                                │
  │                                │                                │
```

#### 11.1.2 连接建立延迟分解

```
┌──────────────────────────────────────────────────────────────┐
│                    连接建立总延迟                              │
└──────────────────────────────────────────────────────────────┘
        ↓
┌──────────────┬──────────────┬──────────────┬──────────────┐
│  TCP握手     │  TLS握手     │  WS握手      │  应用握手     │
│   ~50ms      │   ~100ms     │   ~50ms      │   ~200ms     │
│              │   (wss://)   │              │              │
└──────────────┴──────────────┴──────────────┴──────────────┘
                        总计：约 400ms
```

### 11.2 完整对话流程

#### 11.2.1 标准对话时序图

```
客户端                  服务器VAD           服务器ASR           服务器LLM           服务器TTS
  │                        │                   │                   │                   │
  │ [用户开始说话]          │                   │                   │                   │
  │                        │                   │                   │                   │
  ├─→ audio (seq=1) ──────→│                   │                   │                   │
  │   [PCM 640B]           │ 检测静音           │                   │                   │
  │                        │                   │                   │                   │
  ├─→ audio (seq=2) ──────→│                   │                   │                   │
  │   [PCM 640B]           │ 检测到语音开始      │                   │                   │
  │                        │ 开始累积缓冲       │                   │                   │
  │                        │                   │                   │                   │
  ├─→ audio (seq=3) ──────→│                   │                   │                   │
  ├─→ audio (seq=4) ──────→│ 继续累积           │                   │                   │
  ├─→ audio (seq=5) ──────→│ 继续累积           │                   │                   │
  │   ...                  │                   │                   │                   │
  ├─→ audio (seq=50) ─────→│                   │                   │                   │
  │                        │                   │                   │                   │
  │ [用户停止说话]          │                   │                   │                   │
  │                        │                   │                   │                   │
  ├─→ audio (seq=51) ─────→│ 检测到静音         │                   │                   │
  ├─→ audio (seq=52) ─────→│ 静音持续           │                   │                   │
  ├─→ audio (seq=53) ─────→│ 静音持续           │                   │                   │
  │                        │                   │                   │                   │
  │                        │ 检测到语音结束      │                   │                   │
  │                        ├─→ 提交完整音频 ────→│                   │                   │
  │                        │   [32KB PCM]      │                   │                   │
  │                        │                   │ 语音识别中...       │                   │
  │                        │                   │ (Whisper处理)     │                   │
  │                        │                   │                   │                   │
  │ ←────────────────────────── text ──────────┤                   │                   │
  │   {                    │                   │                   │                   │
  │     "type": "text",    │                   │                   │                   │
  │     "data": "你好，今天天气怎么样？"            │                   │                   │
  │   }                    │                   │                   │                   │
  │                        │                   │                   │                   │
  │ [显示识别结果]          │                   │                   │                   │
  │                        │                   │                   │                   │
  │                        │                   ├─→ LLM推理 ────────→│                   │
  │                        │                   │   Prompt + 上下文  │                   │
  │                        │                   │                   │ 流式生成...        │
  │                        │                   │                   │                   │
  │ ←──────────────────────────────────────────────── reply (chunk 1) ─────────────────┤
  │   {                    │                   │                   │                   │
  │     "type": "reply",   │                   │                   │                   │
  │     "data": {          │                   │                   │                   │
  │       "text": "今天",  │                   │                   │                   │
  │       "done": false    │                   │                   │                   │
  │     }                  │                   │                   │                   │
  │   }                    │                   │                   │                   │
  │                        │                   │                   │                   │
  │ ←──────────────────────────────────────────────── reply (chunk 2) ─────────────────┤
  │   "天气很好，阳光明媚..."    │                   │                   │                   │
  │                        │                   │                   │                   │
  │ ←──────────────────────────────────────────────── reply (chunk 3) ─────────────────┤
  │   "适合出门游玩。"        │                   │                   │                   │
  │                        │                   │                   │                   │
  │ ←──────────────────────────────────────────────── reply (done) ────────────────────┤
  │   {                    │                   │                   │                   │
  │     "data": {          │                   │                   │                   │
  │       "done": true     │                   │                   │                   │
  │     }                  │                   │                   │                   │
  │   }                    │                   │                   │                   │
  │                        │                   │                   │                   │
  │ [显示完整回复]          │                   │                   │                   │
  │                        │                   │                   │                   │
  │                        │                   │                   ├─→ 合成语音 ────────→│
  │                        │                   │                   │   完整文本         │
  │                        │                   │                   │                   │ TTS处理
  │                        │                   │                   │                   │ (Azure TTS)
  │                        │                   │                   │                   │
  │ ←──────────────────────────────────────────────────────────────────── voice ───────┤
  │   [二进制 MP3音频]      │                   │                   │                   │
  │   Magic: 0x56 0x41     │                   │                   │                   │
  │   Type: 0x10 (MP3)     │                   │                   │                   │
  │   Data: [64KB]         │                   │                   │                   │
  │                        │                   │                   │                   │
  │ [播放语音]              │                   │                   │                   │
  │  🔊 "今天天气很好..."    │                   │                   │                   │
  │                        │                   │                   │                   │
  │ ✓ 对话完成              │                   │                   │                   │
  │                        │                   │                   │                   │
```

#### 11.2.2 端到端延迟分析

```
用户说话完毕 (T0)
    │
    ├─→ [VAD检测] ────────────────→ T0 + 50ms
    │   检测到静音，触发ASR
    │
    ├─→ [ASR识别] ────────────────→ T0 + 550ms
    │   Whisper识别完成
    │
    ├─→ [text消息] ───────────────→ T0 + 560ms
    │   客户端收到识别结果
    │
    ├─→ [LLM处理] ────────────────→ T0 + 1560ms
    │   首个token生成（TTFT）
    │
    ├─→ [reply首块] ──────────────→ T0 + 1570ms
    │   客户端收到首个回复
    │
    ├─→ [reply完成] ──────────────→ T0 + 3000ms
    │   所有文本生成完毕
    │
    ├─→ [TTS合成] ────────────────→ T0 + 3200ms
    │   Azure TTS完成
    │
    └─→ [voice播放] ──────────────→ T0 + 3220ms
        用户听到AI回复

总延迟：约 3.2 秒
```

### 11.3 音频流传输

#### 11.3.1 音频采集与发送

```
麦克风硬件              AudioContext           客户端应用            WebSocket
    │                      │                      │                      │
    │ 持续采集音频           │                      │                      │
    │ (48kHz原始流)         │                      │                      │
    │                      │                      │                      │
    ├──→ 音频流 ───────────→│                      │                      │
    │                      │ 重采样到16kHz         │                      │
    │                      │ Float32 → Int16      │                      │
    │                      │                      │                      │
    │                      ├──→ 320 samples ──────→│                      │
    │                      │    (20ms @16kHz)     │ 构造二进制帧          │
    │                      │    640 bytes PCM     │                      │
    │                      │                      │                      │
    │                      │                      ├──→ 发送 ─────────────→│
    │                      │                      │    seq=1             │
    │                      │                      │                      │
    │    +20ms             │                      │                      │
    │                      │                      │                      │
    │                      ├──→ 320 samples ──────→│                      │
    │                      │                      │                      │
    │                      │                      ├──→ 发送 ─────────────→│
    │                      │                      │    seq=2             │
    │                      │                      │                      │
    │    +20ms             │                      │                      │
    │                      │                      │                      │
    │                      ├──→ 320 samples ──────→│                      │
    │                      │                      │                      │
    │                      │                      ├──→ 发送 ─────────────→│
    │                      │                      │    seq=3             │
    │                      │                      │                      │
    │      ...              ...                    ...                    ...
```

#### 11.3.2 二进制帧结构详解

```
完整的音频帧（640字节PCM数据示例）：

┌─────────────────────────────────────────────────────────────────────┐
│                           二进制帧布局                                │
└─────────────────────────────────────────────────────────────────────┘

字节偏移    字段            值 (十六进制)         说明
─────────────────────────────────────────────────────────────────────
0x0000      Magic[0]        0x56                'V' - 协议标识
0x0001      Magic[1]        0x41                'A' - 协议标识
0x0002      Type            0x01                PCM音频类型
0x0003      Length[0]       0x00                \
0x0004      Length[1]       0x00                 | 数据长度
0x0005      Length[2]       0x02                 | = 672 bytes
0x0006      Length[3]       0xA0                /  (0x000002A0)
0x0007      MetaLen         0x20                元数据长度 = 32字节

0x0008      Metadata        {                   JSON元数据开始
            ~0x0027           "seq": 123,       └─ 32字节
                              "timestamp": ...,
                              "sample_rate": 16000,
                              "channels": 1
                            }

0x0028      AudioData       [PCM数据]           640字节音频
            ~0x02A7                              - 16-bit signed
                                                 - Little-endian
                                                 - 320个采样点
                                                 - 20ms @16kHz
─────────────────────────────────────────────────────────────────────

总大小：8 (头部) + 32 (元数据) + 640 (音频) = 680 字节
```

#### 11.3.3 服务器端音频缓冲

```
服务器端                  音频缓冲区                    VAD引擎
    │                        │                            │
    ├─→ 收到 audio (seq=1)   │                            │
    │                        ├─→ 追加到缓冲 [640B]        │
    │                        │                            │
    │                        ├─→ VAD分析 ────────────────→│
    │                        │                            │ 检测：静音
    │                        │                            │
    ├─→ 收到 audio (seq=2)   │                            │
    │                        ├─→ 追加到缓冲 [1280B]       │
    │                        │                            │
    │                        ├─→ VAD分析 ────────────────→│
    │                        │                            │ 检测：语音开始！
    │                        │                            │
    │                        │ ✓ 标记语音开始              │
    │                        │   timestamp: T1            │
    │                        │                            │
    ├─→ 收到 audio (seq=3-50) │                           │
    │                        ├─→ 持续追加 [32000B]        │
    │                        │                            │
    │                        │   检测：持续语音            │
    │                        │                            │
    ├─→ 收到 audio (seq=51)  │                            │
    │                        ├─→ 追加 [32640B]           │
    │                        │                            │
    │                        ├─→ VAD分析 ────────────────→│
    │                        │                            │ 检测：静音
    │                        │                            │
    ├─→ 收到 audio (seq=52-53)│                           │
    │                        │                            │
    │                        ├─→ VAD分析 ────────────────→│
    │                        │                            │ 检测：持续静音
    │                        │                            │
    │                        │ ✓ 触发语音结束              │
    │                        │   timestamp: T2            │
    │                        │   duration: T2-T1          │
    │                        │                            │
    │                        ├─→ 提取有效语音段            │
    │                        │   [T1 ~ T2]                │
    │                        │                            │
    │                        └─→ 发送到ASR                │
    │                            [完整音频 32KB]           │
    │                                                     │
```

### 11.4 流式响应

#### 11.4.1 LLM流式生成

```
服务器LLM模块                  Token生成器                 客户端
     │                            │                          │
     ├─→ 开始推理                  │                          │
     │   Prompt: "你好，天气..."   │                          │
     │                            │                          │
     │                            ├─→ 生成 token[0]          │
     │                            │   "今"                    │
     │                            │                          │
     ├────────── reply ──────────────────────────────────────→│
     │   {                        │                          │
     │     "data": {              │                          │ 立即显示："今"
     │       "text": "今",        │                          │
     │       "delta": "今",       │                          │
     │       "done": false,       │                          │
     │       "index": 0           │                          │
     │     }                      │                          │
     │   }                        │                          │
     │                            │                          │
     │   +80ms                    │                          │
     │                            │                          │
     │                            ├─→ 生成 token[1]          │
     │                            │   "天"                    │
     │                            │                          │
     ├────────── reply ──────────────────────────────────────→│
     │   {                        │                          │
     │     "data": {              │                          │ 追加显示："天"
     │       "text": "天",        │                          │
     │       "delta": "天",       │                          │
     │       "done": false,       │                          │
     │       "index": 1           │                          │
     │     }                      │                          │
     │   }                        │                          │
     │                            │                          │
     │   +75ms                    │                          │
     │                            │                          │
     │                            ├─→ 生成 token[2]          │
     │                            │   "天气"                  │
     │                            │                          │
     ├────────── reply ──────────────────────────────────────→│
     │   "天气"                    │                          │ 追加："天气"
     │                            │                          │
     │      ... 持续生成 ...       │                          │
     │                            │                          │
     │                            ├─→ 生成完毕               │
     │                            │                          │
     ├────────── reply (final) ──────────────────────────────→│
     │   {                        │                          │
     │     "data": {              │                          │
     │       "text": "",          │                          │ ✓ 生成完成
     │       "done": true,        │                          │
     │       "finish_reason": "stop"                         │
     │     }                      │                          │
     │   }                        │                          │
     │                            │                          │
```

#### 11.4.2 流式 vs 非流式对比

```
┌────────────────────────────────────────────────────────────────┐
│                         非流式响应                              │
└────────────────────────────────────────────────────────────────┘

T0 ────────────────────── [LLM处理中...] ──────────────────→ T3
                                                              │
                                                              ↓
                                                        reply完整文本

用户体验：等待3秒后一次性看到完整回复


┌────────────────────────────────────────────────────────────────┐
│                         流式响应                                │
└────────────────────────────────────────────────────────────────┘

T0 ──→ T0.8 ──→ T1.6 ──→ T2.4 ──→ T3.0
      │        │        │        │
      ↓        ↓        ↓        ↓
     "今"    "天天气"  "很好"   "完成"

用户体验：T0.8秒后开始看到回复，逐字呈现，感知延迟更低


性能对比：
─────────────────────────────────────────────────────
指标           │  非流式      │  流式        │ 改善
─────────────────────────────────────────────────────
首字延迟       │  3000ms      │  800ms       │ -73%
感知延迟       │  3000ms      │  800ms       │ -73%
总处理时间     │  3000ms      │  3000ms      │ 持平
用户体验       │  ★★         │  ★★★★★     │
─────────────────────────────────────────────────────
```

### 11.5 中断处理

#### 11.5.1 用户打断对话

```
客户端                    服务器LLM                 服务器TTS
  │                          │                        │
  │ [AI正在说话...]          │                        │
  │  🔊 "今天天气很好..."     │                        │
  │                          │                        │
  │ [用户开始说话]            │                        │
  │  🎤 检测到新的语音         │                        │
  │                          │                        │
  ├────── interrupt ────────→│                        │
  │  {                       │                        │
  │    "type": "interrupt",  │                        │
  │    "data": {             │ ✓ 停止LLM生成           │
  │      "target": "all"     │                        │
  │    }                     │                        │
  │  }                       ├──→ 停止TTS ────────────→│
  │                          │                        │ ✓ 中止语音合成
  │                          │                        │   释放资源
  │                          │                        │
  │ ←──── interrupted ───────┤                        │
  │  {                       │                        │
  │    "type": "interrupted",│                        │
  │    "data": {             │                        │
  │      "success": true,    │                        │
  │      "interrupted_tasks":│                        │
  │        ["llm", "tts"]    │                        │
  │    }                     │                        │
  │  }                       │                        │
  │                          │                        │
  │ ✓ 停止播放音频            │                        │
  │ ✓ 清空播放队列            │                        │
  │                          │                        │
  ├────── audio (新对话) ────→│                        │
  │  [开始新一轮对话]         │                        │
  │                          │                        │
```

#### 11.5.2 中断时序分析

```
时间轴（毫秒）

T0        用户说话，触发中断
          │
T0+10     客户端发送 interrupt 消息
          │
T0+20     服务器收到 interrupt
          │
          ├─→ 停止 LLM token 生成
          ├─→ 取消 TTS 任务
          └─→ 清理临时数据
          │
T0+30     服务器返回 interrupted 确认
          │
T0+40     客户端收到确认
          │
          ├─→ 停止音频播放
          ├─→ 清空播放队列
          └─→ 重置状态为 READY
          │
T0+50     系统恢复就绪，可接收新音频
          │
          ✓ 中断完成，总耗时 50ms
```

### 11.6 错误处理

#### 11.6.1 错误处理流程图

```
                        ┌─────────────┐
                        │  发生错误    │
                        └──────┬──────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │   判断错误类型        │
                    └──────┬───────────────┘
                           │
           ┌───────────────┼───────────────┐
           │               │               │
           ▼               ▼               ▼
    ┌─────────────┐ ┌─────────────┐ ┌─────────────┐
    │ 客户端错误   │ │ 服务端错误   │ │ 连接错误     │
    │ (4xx)       │ │ (5xx)       │ │ (1xxx)      │
    └──────┬──────┘ └──────┬──────┘ └──────┬──────┘
           │               │               │
           ▼               ▼               ▼
    ┌─────────────┐ ┌─────────────┐ ┌─────────────┐
    │ 检查是否可   │ │ 检查重试次数 │ │ 尝试重新连接 │
    │ 自动修正     │ │ < 3次？     │ │             │
    └──────┬──────┘ └──────┬──────┘ └──────┬──────┘
           │               │               │
       ┌───┴───┐       ┌───┴───┐       ┌───┴───┐
       ▼       ▼       ▼       ▼       ▼       ▼
    ┌────┐ ┌────┐  ┌────┐ ┌────┐  ┌────┐ ┌────┐
    │修正│ │报错│  │重试│ │放弃│  │重连│ │失败│
    └────┘ └────┘  └────┘ └────┘  └────┘ └────┘
       │               │               │
       └───────────────┴───────────────┘
                       │
                       ▼
                ┌─────────────┐
                │ 记录日志     │
                │ 通知用户     │
                └─────────────┘
```

#### 11.6.2 错误处理时序图

```
客户端                        服务器                      重试逻辑
  │                            │                            │
  ├────── audio ──────────────→│                            │
  │                            │                            │
  │                            │ ✗ ASR服务异常               │
  │                            │                            │
  │ ←────── error ─────────────┤                            │
  │  {                         │                            │
  │    "type": "error",        │                            │
  │    "data": {               │                            │
  │      "code": "ASR_ERROR",  │                            │
  │      "message": "ASR服务暂时不可用",                     │
  │      "fatal": false        │                            │
  │    }                       │                            │
  │  }                         │                            │
  │                            │                            │
  │ [显示错误提示]              │                            │
  │                            │                            │
  │ ─────────────────────────────────────→ 启动重试         │
  │                            │            attempt = 0     │
  │                            │            delay = 1000ms  │
  │                            │                            │
  │ ... 等待 1000ms ...        │                            │
  │                            │                            │
  ├────── audio (重试1) ───────→│                            │
  │                            │                            │
  │                            │ ✗ 仍然失败                  │
  │                            │                            │
  │ ←────── error ─────────────┤                            │
  │                            │                            │
  │ ─────────────────────────────────────→ 重试计数         │
  │                            │            attempt = 1     │
  │                            │            delay = 2000ms  │
  │                            │                            │
  │ ... 等待 2000ms ...        │                            │
  │                            │                            │
  ├────── audio (重试2) ───────→│                            │
  │                            │                            │
  │                            │ ✓ 成功                      │
  │                            │                            │
  │ ←────── text ──────────────┤                            │
  │                            │                            │
  │ ✓ 恢复正常                  │                            │
  │                            │                            │
```

#### 11.6.3 指数退避算法可视化

```
重试次数         延迟时间              总等待时间
───────────────────────────────────────────────────
  0              0ms                  0ms
                 │
  1              1000ms               1000ms
                 ├──────┐
  2              2000ms               3000ms
                 ├──────────────┐
  3              4000ms               7000ms
                 ├──────────────────────────┐
  4              8000ms              15000ms
                 ├──────────────────────────────────────────┐
  5              16000ms             31000ms
                 ├──────────────────────────────────────────────────────────────────┐
  6              32000ms             63000ms
                 ├─────────────────────────[达到最大延迟60s]──────────────────────┐
  7              60000ms            123000ms

公式: delay = min(base_delay * (2 ^ attempt), max_delay) + jitter
其中: base_delay = 1000ms, max_delay = 60000ms, jitter = ±10%
```

### 11.7 状态机图

#### 11.7.1 连接状态机

```
                    ┌─────────────────┐
                    │  DISCONNECTED   │ ◄───┐
                    │   (未连接)       │     │
                    └────────┬────────┘     │
                             │              │
                    connect()│              │ onerror
                             │              │ onclose
                             ▼              │
                    ┌─────────────────┐     │
                ┌───┤   CONNECTING    │     │
                │   │   (连接中)       │     │
                │   └────────┬────────┘     │
       onerror  │            │              │
                │   onopen   │              │
                │            ▼              │
                │   ┌─────────────────┐     │
                └───┤   CONNECTED     │     │
                    │  (已连接)        │     │
                    └────────┬────────┘     │
                             │              │
                   send(init)│              │
                             │              │
                             ▼              │
                    ┌─────────────────┐     │
                    │  INITIALIZING   │─────┤
                    │  (初始化中)      │     │
                    └────────┬────────┘     │
                             │              │
                recv(ready)  │              │
                             │              │
                             ▼              │
                    ┌─────────────────┐     │
              ┌────►│     READY       │     │
              │     │    (就绪)        │     │
              │     └────────┬────────┘     │
              │              │              │
              │  send(audio) │              │
              │              │              │
              │              ▼              │
              │     ┌─────────────────┐     │
              │     │   PROCESSING    │     │
              │     │   (处理中)       │─────┤
              │     └────────┬────────┘     │
              │              │              │
              │ recv(voice)  │              │
              │ interrupt()  │              │
              │              │              │
              └──────────────┘              │
                             │              │
                   send(close)│             │
                             │              │
                             ▼              │
                    ┌─────────────────┐     │
                    │    CLOSING      │     │
                    │   (关闭中)       │     │
                    └────────┬────────┘     │
                             │              │
                   onclose   │              │
                             │              │
                             └──────────────┘
```

#### 11.7.2 音频处理状态机

```
                    ┌─────────────────┐
                    │      IDLE       │
                    │     (空闲)       │
                    └────────┬────────┘
                             │
            检测到语音开始     │
                             │
                             ▼
                    ┌─────────────────┐
                    │   COLLECTING    │◄────┐
                    │   (收集音频)     │     │
                    └────────┬────────┘     │
                             │              │
                  持续接收音频 │              │ 继续接收
                             │              │
                             ├──────────────┘
                             │
            检测到语音结束     │
                             │
                             ▼
                    ┌─────────────────┐
                    │  RECOGNIZING    │
                    │   (识别中)       │
                    └────────┬────────┘
                             │
                  ASR完成     │
                             │
                             ▼
                    ┌─────────────────┐
                    │   REASONING     │
                    │  (LLM推理中)     │
                    └────────┬────────┘
                             │
                  LLM完成     │
                             │
                             ▼
                    ┌─────────────────┐
                    │  SYNTHESIZING   │
                    │   (合成中)       │
                    └────────┬────────┘
                             │
                  TTS完成     │
                             │
                             ▼
                    ┌─────────────────┐
                    │    PLAYING      │
                    │   (播放中)       │
                    └────────┬────────┘
                             │
                  播放完成     │
                             │
                             ▼
                    ┌─────────────────┐
                    │      IDLE       │
                    └─────────────────┘
```

### 11.8 并发处理

#### 11.8.1 串行 vs 并行处理对比

```
┌─────────────────────────────────────────────────────────────────┐
│                      串行处理（不推荐）                           │
└─────────────────────────────────────────────────────────────────┘

用户说话
   │
   ├──→ [VAD] ─────────→ 50ms
   │
   └──→ [ASR] ─────────────────────────→ 500ms
        │
        └──→ [LLM] ─────────────────────────────────────→ 1000ms
             │
             └──→ [TTS] ──────────→ 200ms
                  │
                  └──→ 播放

总延迟：50 + 500 + 1000 + 200 = 1750ms


┌─────────────────────────────────────────────────────────────────┐
│                      并行处理（推荐）                             │
└─────────────────────────────────────────────────────────────────┘

用户说话
   │
   ├──→ [VAD] ─────────→ 50ms
   │
   └──→ [ASR] ─────────────────────────→ 500ms
        │
        ├──→ [LLM 第1句] ──────────→ 800ms
        │    │
        │    ├──→ [TTS 第1句] ──→ 150ms ──→ 播放
        │    │
        │    └──→ [LLM 第2句] ──────────→
        │         │
        │         └──→ [TTS 第2句] ──→ 播放
        │
        └──→ [继续流式处理...]

总延迟（首次播放）：50 + 500 + 800 + 150 = 1500ms
改善：250ms (14%)
```

#### 11.8.2 流式并行处理详细时序

```
T(ms)    VAD         ASR           LLM           TTS          播放
─────────────────────────────────────────────────────────────────
0        收到音频
50       语音开始
         │
100      收集中
         │
500      语音结束
         └──────→ 开始识别
                  │
1000              识别完成
                  └──────────→ 开始推理
                               │
1800                           生成句子1
                               "今天天气"
                               ├──────────→ 合成1
                               │            │
1950                           │            完成1
                               │            └──────→ 播放1 🔊
                               │
2200                           生成句子2
                               "阳光明媚"
                               ├──────────→ 合成2
                               │            │
2350                           │            完成2
                               │            └──────→ 播放2 🔊
                               │                     (与播放1重叠)
                               │
2800                           生成句子3
                               "适合出游"
                               └──────────→ 合成3
                                            │
2950                                        完成3
                                            └──────→ 播放3 🔊

用户听到第一句：T=1950ms (相比串行提前)
```

### 11.9 心跳保活

#### 11.9.1 心跳时序图

```
客户端                          服务器                       定时器
  │                              │                            │
  │                              │                            ├─→ 启动30s定时器
  │                              │                            │
  │ ... 正常通信 ...              │                            │
  │                              │                            │
  │                              │                            ├─→ 30s到期
  │                              │                            │
  ├───────── heartbeat ──────────→│                            │
  │  {                           │                            │
  │    "type": "heartbeat",      │                            │
  │    "id": "uuid",             │                            │
  │    "data": {                 │  记录收到时间               │
  │      "client_time": T1       │                            │
  │    }                         │                            │
  │  }                           │                            │
  │                              │                            │
  │ ←──────── heartbeat ─────────┤                            │
  │  {                           │                            │
  │    "type": "heartbeat",      │                            │
  │    "id": "same-uuid",        │                            │
  │    "data": {                 │                            │
  │      "server_time": T2,      │                            │
  │      "latency": T2-T1,       │                            │
  │      "status": "ok"          │                            │
  │    }                         │                            │
  │  }                           │                            │
  │                              │                            │
  │ ✓ 记录往返延迟：RTT          │                            │
  │ ✓ 更新最后活动时间            │                            │
  │                              │                            │
  │                              │                            ├─→ 重置30s定时器
  │                              │                            │
  │ ... 继续正常通信 ...          │                            │
  │                              │                            │
```

#### 11.9.2 心跳超时处理

```
客户端                          服务器
  │                              │
  ├───────── heartbeat (1) ─────→│
  │                              │
  │ ←──────── 响应 ──────────────┤
  │ ✓ 正常                        │
  │                              │
  │ ... 30秒后 ...                │
  │                              │
  ├───────── heartbeat (2) ─────→│
  │                              │
  │ ✗ 5秒内无响应                 │
  │                              │
  │ ⚠️  超时计数 = 1               │
  │                              │
  │ ... 30秒后 ...                │
  │                              │
  ├───────── heartbeat (3) ─────→│
  │                              │
  │ ✗ 5秒内无响应                 │
  │                              │
  │ ⚠️  超时计数 = 2               │
  │                              │
  │ ... 30秒后 ...                │
  │                              │
  ├───────── heartbeat (4) ─────→│
  │                              │
  │ ✗ 5秒内无响应                 │
  │                              │
  │ ⚠️  超时计数 = 3               │
  │ ✗ 判定连接已断开               │
  │                              │
  │ 触发重连机制                  │
  └──────────┐                   │
             │                   │
             ▼                   │
      [重连流程]                  │
```

### 11.10 重连机制

#### 11.10.1 自动重连流程

```
                      ┌────────────────┐
                      │   连接断开      │
                      │  (检测到异常)   │
                      └───────┬────────┘
                              │
                              ▼
                      ┌────────────────┐
                      │  保存会话状态   │
                      │  - session_id  │
                      │  - 对话历史     │
                      │  - 音频缓冲     │
                      └───────┬────────┘
                              │
                              ▼
                      ┌────────────────┐
                      │ attempt = 0    │
                      └───────┬────────┘
                              │
                              ▼
                ┌─────────────────────────┐
                │  计算重连延迟            │
                │  delay = 2^attempt * 1s │
                └───────┬─────────────────┘
                        │
                        ▼
                ┌───────────────┐
                │  等待 delay   │
                └───────┬───────┘
                        │
                        ▼
                ┌───────────────┐
                │  尝试重新连接  │
                └───────┬───────┘
                        │
            ┌───────────┴───────────┐
            │                       │
            ▼                       ▼
      ┌─────────┐            ┌─────────┐
      │  成功    │            │  失败    │
      └────┬────┘            └────┬────┘
           │                      │
           ▼                      ▼
    ┌────────────┐        ┌────────────────┐
    │ 发送init   │        │ attempt++      │
    │ (带session_id)      │                │
    └────┬───────┘        └────┬───────────┘
         │                     │
         ▼                     │
    ┌────────────┐             │
    │ 恢复会话   │             ▼
    │            │      ┌──────────────┐
    └────┬───────┘      │ attempt < 5? │
         │              └──────┬───────┘
         │                     │
         ▼                 ┌───┴────┐
    ┌────────────┐         │        │
    │ ✓ 重连成功  │        是       否
    └────────────┘         │        │
                           │        ▼
                           │   ┌─────────┐
                           │   │ 放弃重连 │
                           │   │ 通知用户 │
                           │   └─────────┘
                           │
                           └──────→ (循环到"计算重连延迟")
```

#### 11.10.2 重连时序详解

```
T0        连接断开
          │
          ├─→ 保存状态
          │   - session_id: "abc-123"
          │   - 对话历史: [...]
          │
T0+100    开始重连 (attempt 0)
          │
          ├─→ 延迟: 1000ms
          │
T1100     发起连接
          │
T1200     ✗ 连接失败 (超时)
          │
          ├─→ attempt = 1
          ├─→ 延迟: 2000ms
          │
T3200     发起连接
          │
T3300     ✗ 连接失败 (网络错误)
          │
          ├─→ attempt = 2
          ├─→ 延迟: 4000ms
          │
T7300     发起连接
          │
T7400     ✓ WebSocket连接成功
          │
T7450     发送 init (恢复会话)
          │   {
          │     "type": "init",
          │     "data": {
          │       "version": "1.0",
          │       "context": {
          │         "session_id": "abc-123"  ← 恢复原会话
          │       }
          │     }
          │   }
          │
T7500     收到 ready
          │   {
          │     "type": "ready",
          │     "data": {
          │       "session_id": "abc-123",
          │       "restored": true  ← 会话已恢复
          │     }
          │   }
          │
          ✓ 重连成功，恢复对话

总耗时：7.5秒
重连尝试：3次
```

#### 11.10.3 会话恢复机制

```
原始会话                         断线                        恢复会话
─────────────────────────────────────────────────────────────────────

┌──────────────────┐                              ┌──────────────────┐
│  Session ID:     │                              │  Session ID:     │
│  "abc-123"       │                              │  "abc-123"       │
├──────────────────┤                              ├──────────────────┤
│  对话历史:        │         ═══════              │  对话历史:        │
│  [1] 用户: 你好   │         中  断              │  [1] 用户: 你好   │
│  [2] AI: 你好！   │         ═══════              │  [2] AI: 你好！   │
│  [3] 用户: 天气?  │            │                 │  [3] 用户: 天气?  │
│  [4] AI: 播放中.. │            │                 │  [4] AI: (已完成) │
└──────────────────┘            │                 └──────────────────┘
                                │                          ↑
                                ↓                          │
                         ┌─────────────┐                   │
                         │  保存状态    │                   │
                         │  到客户端    │───────────────────┘
                         └─────────────┘
                                │
                                ↓
                         ┌─────────────┐
                         │  重连后      │
                         │  恢复上下文   │
                         └─────────────┘
```

### 11.11 Mermaid 格式图表

#### 11.11.1 连接状态机 (Mermaid)

```mermaid
stateDiagram-v2
    [*] --> DISCONNECTED
    DISCONNECTED --> CONNECTING: connect()
    CONNECTING --> CONNECTED: onopen
    CONNECTING --> DISCONNECTED: onerror
    CONNECTED --> INITIALIZING: send(init)
    INITIALIZING --> READY: recv(ready)
    INITIALIZING --> DISCONNECTED: recv(error)
    READY --> PROCESSING: send(audio)
    PROCESSING --> READY: recv(voice)
    PROCESSING --> READY: interrupt()
    PROCESSING --> DISCONNECTED: onerror
    READY --> CLOSING: send(close)
    PROCESSING --> CLOSING: send(close)
    CLOSING --> DISCONNECTED: onclose
    DISCONNECTED --> [*]
```

#### 11.11.2 完整对话流程 (Mermaid)

```mermaid
sequenceDiagram
    participant C as 客户端
    participant V as VAD
    participant A as ASR
    participant L as LLM
    participant T as TTS

    Note over C: 用户开始说话

    C->>V: audio (seq=1-50)
    V->>V: 检测语音活动
    Note over V: 检测到语音开始

    Note over C: 用户停止说话

    C->>V: audio (seq=51-53)
    Note over V: 检测到语音结束

    V->>A: 提交完整音频
    A->>A: 语音识别 (Whisper)
    A->>C: text "你好，天气怎么样？"

    A->>L: 发送文本
    L->>L: 开始推理

    L->>C: reply (chunk 1) "今天"
    L->>C: reply (chunk 2) "天气很好"
    L->>C: reply (done)

    L->>T: 完整文本
    T->>T: 语音合成
    T->>C: voice (MP3)

    Note over C: 播放音频
```

---

**协议规范版本**: v1.0
**最后更新**: 2025-01
**维护者**: Voice AI Relay Team