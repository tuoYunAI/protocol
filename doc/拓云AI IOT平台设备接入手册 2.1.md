# 拓云AI IOT平台设备接入手册 2.1

# 平台概览

## 概述

本文介绍拓云AI IOT平台的相关概念和设备接入开发流程。

拓云AI IOT平台为AI设备提供便利的大模型能力接入服务。平台提供设备管理、会话控制、自然语言设备控制的AI设备应用。

# 通讯协议

## HTTP/HTTPS通讯

### 开机OTA

#### 介绍

设备开机时需要向系统发起OTA确认，向系统登记信息，并根据注册响应信息中固件版本信息校验是否需要进行OTA升级。

设备采用HTTPS协议完成OTA确认、固件版本下载、图片上传等。设备是HTTP客户端，拓云平台是HTTP服务端。

| **项目** | **地址** | **备注** |
| --- | --- | --- |
| 开机注册 | [https://ota.lovaiot.com/ota/](https://ota.lovaiot.com/ota/)v2/{厂商ID} | 厂商ID由平台生成，配置在设备固件中 |
| 固件下载 | 动态 | 在注册响应中提供 |

#### 业务流程

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/NpQlK5jPK1z3LqDv/img/baca51c8-d82f-4b00-a74f-da4b9e055ec5.png) 

图 1 开机注册

#### 接口协议格式

##### OTA请求报文

```json
{
    "version": 2,
    "type": "xunyou-toy-a1",
    "language": "zh-CN",
    "unique_code": "1234567890abcdedfgh",
    "application": {
        "name": "xunyou-dev",
        "type": "xunyou-dev-01",
        "version": "1.7.0",
        "compile_time": "Jun 20 2025T09:53:18Z",
    },
    "board": {
        "type": "kevin-sp-v4-dev",
        "name": "kevin-sp-v4-dev",
        "mac": "fc:01:2c:d5:b2:84"
    }
}

```

其中，关键的字段信息如下：

*   type: 必须，玩具物料号, 由平台统一生成，用于识别玩具型号
    
*   language: 选填，默认为中文简体
    
*   mac：必须，玩具的网络mac地址, 一般与控制板的mac相同
    
*   application：设备固件的信息
    

*   name: 选填，固件的名称
    
*   type: 必须，固件的物料号
    
*   version：选填，固件的版本号
    

*   board: 设备主控板信息
    

*   name: 选填，主控板的名称
    
*   type：必须，主控板的物料号
    
*   mac：必须，主控板的网络mac地址
    

说明：

查找控制板的逻辑：通过boardType查找物料号，再根据物料号和mac查找

查找玩具的逻辑：通过供应UID和mac地址查找

需要根据设备的信息补充物料的识别信息，如批次，条码等

##### OTA响应报文

```json
{
    "mqtt": {
        "endpoint": "mqtt.lovaiot.com:1883",
        "username": "******",
        "password": "******",
        "client_id": "52487726016@@fc_01_2c_d5_b2_85",
        "publish_topic": "device-server/52487726016",
        "subscribe_topic": "devices/52487726016"
    },
    "firmware": {
        "version": "",
        "url": null
    },
    "activation": {
        "uid": "52487726016",
        "message": "激活码:726315",
        "code": "726315"
    },
    "server_time": {
        "timestamp": "1752426686770",
        "timezone_offset": 480
    }
}


```

其中，关键的字段信息如下：

*   mqtt: 设备接入mqtt的登录信息
    
*   firmware：设备的固件的最新版本和下载地址，用于OTA
    
*   activation：激活信息，如果注册响应中包含本字段，说明本设备还未绑定用户，需要提示消费者进行绑定
    

*   message: 绑定的提示内容
    
*   code: 激活码
    

*   server\_time: 时间信息，用于设置设备的时间
    

*   timestamp: unix时间戳，毫秒
    
*   timezone\_offset：时区，单位分钟
    

### 媒体上传

#### 介绍

拓云平台支持在AI对话中通过MCP协议控制摄像头获取图片。MCP Tool Call时，会携带URL和token等信息，设备通过HTTP协议上传图片信息后，将图片URL通过MCP响应返回拓云平台。

#### MCP工具参数设计

```json
{
  "jsonrpc": "2.0",
  "id": "req-10001",
  "method": "tools/call",
  "params": {
    "name": "camera.capture",
    "arguments": {
      "resolution": "320x240",
      "format": "jpeg",
      "upload": {
        "url": "https://device.upload.lovaiot.com/img-req-10001",
        "method": "POST",
        "headers": {
          "Authorization": "Bearer eyJhbGciOiJIUzI1..."
        },
        "expires_at": 1735624300,
        "max_size_kb": 3000
      }
    }
  }
}
```

#### MCP tools/result

```json
{
  "jsonrpc": "2.0",
  "id": "req-10001",
  "result": {
    "type": "image",
    "url": "https://res.lovaiot.com/images/img-req-10001.jpg",
    "width": 320,
    "height": 240,
    "format": "jpeg"
  }
}
```

#### HTTP上传请求

```http
POST https://device.upload.lovaiot.com/img-req-10001 HTTP/1.1
Host: agent.example.com
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
Content-Type: image/jpeg
Content-Length: 48231
X-Device-Id: cam-001
X-Request-Id: req-10001
```

#### HTTP上传响应

```http
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-store


{
  "code": "0",
  "message": "OK",
  "data": {
    "size": 48231,
    "width": 320,
    "height": 240,
    "format": "jpeg",
    "url": "https://agent.example.com/r/7f3c9e0a4b2d9f8c",
    "method": "GET",
    "expires_at": 1735625800
  }
}
```

##  MQTT通讯

### 介绍

设备通过OTA响应获取接入平台MQTT的地址和账号信息，登录MQTT Broker。设备使用期间，设备的定时注册、关机注销，服务端的事件通知以及对话管理等等所有信令都采用SIP协议来定义，SIP信令通过MQTT通道传输。SIP信令在MQTT中的传输格式如下

```json
{
  "protocol": "SIP",
  "payload": "REGISTER sip:server.lovaiot.com SIP/2.0\r\n..."
}

```

设备提供MCP服务，服务端向设备发起的MCP请求通过MQTT传输，格式如下：

```json
{
  "protocol": "MCP",
  "payload": {…}
}

```

### 定时注册

#### 介绍

设备在空闲且非待机状态时，需要定期向平台发起注册，注册周期最大不超过10分钟。

#### 注册请求

```http
REGISTER sip: server.lovaiot.com SIP/2.0
Via: SIP/2.0/MQTT {device-ip};branch=z9hG4bK-123456
Max-Forwards: 70
From: <sip: {uid}@server.lovaiot.com>;tag=abc123
To: <sip: {uid}@ server.lovaiot.com>
Call-ID: reg-1234567890@lovaiot.com
CSeq: 1 REGISTER
Contact: <sip:{uid}@{device-ip}>;expires=3600
Expires: 3600
User-Agent: AI-Toy/1.0
Content-Length: 0

{
  "version": "2.1",
  "timestamp": 1712141235000,
  "params": {
    "scenario": 1,
    "battery": 78,
    "network": {
      "type": "wifi | 4g | ethernet",
      "rssi": -55
    }
  }
}

```

SIP消息中的uid是OTA响应中的mqtt参数的username。

#### 注册响应

```http
SIP/2.0 200 OK
Via: SIP/2.0/MQTT {device-ip};branch=z9hG4bK-123456
From: <sip: {uid}@server.lovaiot.com>;tag=abc123
To: <sip: {uid}@server.lovaiot.com>
Call-ID: reg-1234567890@{device-ip}
CSeq: 1 REGISTER
Contact: <sip:{uid}@{device-ip}>;expires=3600
Content-Length: 0

```

### 注销

#### 介绍

设备在关机前，应尽可能地向服务器发送注销请求。

#### 注销请求

```http
REGISTER sip: server.lovaiot.com SIP/2.0
Via: SIP/2.0/MQTT {device-ip};branch=z9hG4bK-123456
Max-Forwards: 70
From: <sip: {uid}@server.lovaiot.com>;tag=abc123
To: <sip: {uid}@ server.lovaiot.com>
Call-ID: reg-1234567890@lovaiot.com
CSeq: 3 REGISTER
Contact: <sip:{uid}@{device-ip}>;expires=0
Expires: 0
User-Agent: AI-Toy/1.0
Content-Length: 0

{
  "version": "2.1",
  "timestamp": 1712141235000,
  "params": {
    "online": false,
    "battery": 78,
    "network": {
      "type": "wifi | 4g | ethernet",
      "rssi": -55
    }
  }
}

```

#### 注销响应

```http
SIP/2.0 200 OK
Via: SIP/2.0/MQTT {device-ip};branch=z9hG4bK-123456
From: <sip: {uid}@server.lovaiot.com>;tag=abc123
To: <sip: {uid}@server.lovaiot.com>
Call-ID: reg-1234567890@{device-ip}
CSeq: 3 REGISTER
Contact: <sip:{uid}@{device-ip}>;expires=0
Content-Length: 0

```

### 会话控制

#### 介绍

设备采用SIP协议控制会话的建立，过程控制和结束。在一个会话中，从invite到bye，所有的sip消息的Branch & Call-ID 与 INVITE 会话保持一致，属于同一个 dialog。

#### 业务流程

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/NpQlK5jPK1z3LqDv/img/53edd786-bf8b-472a-8b7e-a9d03abd88f4.png)

#### 会话建立

##### 介绍

设备通过Invite发起会话。如果是激活词触发的会话，则需要携带激活词。如果是其他方式，则不携带激活词。

##### 设备请求

```http
INVITE sip:server.lovaiot.com SIP/2.0
Via: SIP/2.0/MQTT {device-ip};branch=z9hG4bK-invite123
From: <sip: {uid} @server.lovaiot.com>;tag=abc123
To: <sip:server@server.lovaiot.com>
Call-ID: call-987654321@{device-ip}
CSeq: 21 INVITE
Contact: <sip: {uid}@{device-ip}>
Content-Type: application/sdp
Content-Length: 235

v=0
o={uid} 123456 654321 IN IP4 0.0.0.0
s=AI-Session
c=IN IP4 0.0.0.0
t=0 0
m=audio 0 UDP/AI-AUDIO 
a=lovaiot-uplink:codec=opus,frame=60,sample_rate=16000,channels=1,mcp=1,wake_up_word=你好小智
a=lovaiot-downlink:cbr=1,frame_gap=30,aggregation=1,redundant=1
```

说明：

1.  **v=0**
    
    *   SDP 协议版本号，目前固定为 0。
        
    *   每个 SDP 都必须有这一行。
        
2.  **o=uid 123456 654321 IN IP4 192.168.1.100**
    
    *   **Origin**（会话发起者信息）：
        
        *   uid → 会话用户名（随便取的唯一标识）。
            
        *   123456 → 会话标识号（session ID）。
            
        *   654321 → 会话版本号（session version，用于更新）。
            
3.  **s=AI-Session**
    
    *   会话名称（session name），纯描述信息，可随意写。
        
4.  **c=IN IP4 0.0.0.0**
    
5.  **t=0 0**
    
    *   会话起止时间（time）：
        
        *   0 0 → 永久有效（没有时间限制）
            
6.   **m=audio 0 UDP/AI-AUDIO**
    
    *   语音通过UDP或WS(websocket)传输    
        
7.  a=lovaiot-uplink:codec=opus,frame=60,sample\_rate=16000,channels=1,mcp=1,wake\_up\_word=你好小智
    
    *   自定义上行媒体扩展属性
        
8.  **a=**lovaiot-downlink:cbr=1,frame\_gap=30,aggregation=1,redundant=1
    
    *   自定义下行媒体扩展属性
        

##### 服务端应答

```http
SIP/2.0 200 OK
Via: SIP/2.0/UDP {device-ip};branch=z9hG4bK-invite789
From: <sip:{uid}@server.lovaiot.com>;tag=abc123
To: <sip:server@server.lovaiot.com>;tag=server{sessionId}
Call-ID: call-987654323@{device-ip}
CSeq: 21 INVITE
Contact: <sip:server@server.lovaiot.com>
Content-Type: application/sdp
Content-Length: 305

v=0
o=server 223344 334455 IN IP4 120.24.160.13
s=AI-Session
c=IN IP4 120.24.160.13
t=0 0
m=audio 8884 UDP/AI-AUDIO
a=lovaiot-downlink:codec=opus,frame=60,sample_rate=16000,channels=1,encryption=aes-128-ctr,key=df7bbfcf0927a9aad84d74aa6a5228ed,nonce=01000000a085e3e1553434eb00000000
```

说明

1.  **m=audio 8884 UDP/AI-AUDIO**
    
    *   8884 → 服务端接收 UDP 音频的端口
        
    *   UDP/AI-AUDIO → 自定义协议（不走 RTP）
        
2.  **音频参数**
    
    *   codec:opus → 编解码
        
    *   sample\_rate:16000 → 采样率 16 kHz
        
    *   channels:1 → 单声道
        
    *   frame\_duration:60 → 每帧 60 ms
        
3.  **加密信息**
    
    *   encryption:aes-128-ctr → 加密算法
        
    *   key:... → 对称密钥
        
    *   nonce:... → 初始化向量/随机数
        

##### 设备确认

```http
ACK sip:server@server.lovaiot.com SIP/2.0
Via: SIP/2.0/UDP {device-ip};branch=z9hG4bK-invite789
From: <sip:{uid}@server.lovaiot.com>;tag=abc123
To: <sip:server@server.lovaiot.com>;tag=server{sessionId}
Call-ID: call-987654323@{device-ip}
CSeq: 21 ACK
Contact: <sip:{uid}@192.168.1.100:1883>
Content-Length: 0

```

#### 会话释放

##### 服务端释放会话

###### 发起释放

```http
BYE sip:{uid}@server.lovaiot.com SIP/2.0
Via: SIP/2.0/UDP server.lovaiot.com;branch=z9hG4bK-bye123
From: <sip:server@server.lovaiot.com>;tag=server999
To: <sip:{uid}@server.lovaiot.com>;tag=abc123
Call-ID: call-987654323@{device-ip}
CSeq: 2 BYE
Contact: <sip:server@server.lovaiot.com>
Content-Length: 0

```

字段说明

1.  **Via**
    
    *   指明消息通过哪条网络路径发送，包含 branch ID 用于事务匹配
        
2.  **From/To**
    
    *   From: 服务端
        
    *   To: 设备
        
    *   tag 对应 INVITE/200 OK 建立的 dialog 中的 tag，确保正确匹配会话
        
3.  **Call-ID**
    
    *   与 INVITE/200 OK/ACK 保持一致，用于唯一标识会话
        
4.  **CSeq**
    
    *   方法为 BYE
        
    *   序号通常递增（本例用 2）
        
5.     **Contact**
    
    *   服务端自己的 SIP 地址/端口
        
6.     **Content-Length: 0**
    
    *   BYE 一般没有消息体
        
        ###### 设备应答
        
        ```http
        SIP/2.0 200 OK
        Via: SIP/2.0/UDP server.lovaiot.com;branch=z9hG4bK-bye123
        From: <sip:server@server.lovaiot.com>;tag=server999
        To: <sip:{uid}@server.lovaiot.com>;tag=abc123
        Call-ID: call-987654323@{device-ip}
        CSeq: 2 BYE
        Content-Length: 0
        
        ```
        
        ##### 设备端释放会话
        
        ###### 发起释放
        
        ```http
        BYE sip:server@server.lovaiot.com SIP/2.0
        Via: SIP/2.0/UDP {device-ip};branch=z9hG4bK-bye456
        From: <sip:{uid}@server.lovaiot.com>;tag=abc123
        To: <sip:server@server.lovaiot.com>;tag=server999
        Call-ID: call-987654323@{device-ip}
        CSeq: 3 BYE
        Contact: <sip:{uid}@{device-ip}:1883>
        Content-Length: 0
        
        ```
        
        ###### 服务端应答
        
        ```http
        SIP/2.0 200 OK
        Via: SIP/2.0/UDP {device-ip};branch=z9hG4bK-bye456
        From: <sip:{uid}@server.lovaiot.com>;tag=abc123
        To: <sip:server@server.lovaiot.com>;tag=server999
        Call-ID: call-987654323@{device-ip}
        CSeq: 3 BYE
        Content-Length: 0
         
        ```
        
        ### 设备控制协议
        
        系统使用INFO消息或MESSAGE消息传输设备控制指令，设备控制指令采用JSON格式。当设备在会话中时，使用INFO消息传输，否则通过MESSAGE消息传输。
        
        放在INFO或MESSAGE的BODY中。
        
        ```json
        {
          "version": "1.0",
          "type": "control | event | data | ack | error",
          "name": "string",
          "id": "string",
          "session_id": "string",
          "timestamp": 1712141231000,
          "params": {}
        }
        ```
        
        #### 设备控制指令字段定义
        
        | 字段 | 必填 | 说明 |
        | --- | --- | --- |
        | version | ✅ | 协议版本 |
        | type | ✅ | 消息类型 |
        | name | ✅ | 语义标识（唯一） |
        | id | ✅ | 请求ID（幂等核心） |
        | session\_id | ❌ | SIP Call-ID |
        | timestamp | ✅ | 毫秒时间戳 |
        | params | ✅ | 业务参数 |
        
        #### 消息类型定义
        
        ##### control（控制指令，服务端→ 设备）
        
        ```json
        {
          "version": 2.1,
          "type": "control",
          "name": "device.mode.set",
          "id": "ctrl-1001",
          "params": {
            "mode": "interaction"
          }
        }
        ```
        
        ##### event（状态/通知，双向）
        
        ```json
        {
          "version": 2.1,
          "type": "event",
          "name": "device.state.changed",
          "id": "evt-2001",
          "params": {
            "state": "listening"
          }
        }
        ```
        
        ##### data（数据流，高频 / 流式）
        
        ```json
        {
          "version": 2.1,
          "type": "data",
          "name": "asr.result",
          "id": "data-3001",
          "params": {
            "text": "你好"
          }
        }
        ```
        
        ##### ack（确认，保留）
        
        ```json
        {
          "version": 2.1,
          "type": "ack",
          "id": "req-1001",
          "status": "ok"
        }
        ```
        
        ##### error（错误，保留）
        
        ```json
        {
          "version": 2.1,
          "type": "error",
          "id": "req-1001",
          "code": 1002,
          "message": "invalid parameter"
        }
        ```
        
        #### name命名规范
        
        ```json
        <domain>.<object>.<action>
        ```
        
        📌 示例（统一风格）
        
        | 功能 | 推荐命名 |
        | --- | --- |
        | 麦克风状态 | `audio.input.state` |
        | TTS开始 | `audio.output.start` |
        | TTS文本 | `audio.output.text` |
        | 打断 | `session.barge_in` |
        | 设置模式 | `device.mode.set` |
        | 动作控制 | `device.motion.execute` |
        
        #### 核心业务协议设计
        
        ##### 设备麦克风收音状态指示
        
        ###### 介绍
        
        设备打开mic，通知服务端接收处理音频。
        
        ###### 开始收音（设备 → 服务端）
        
        ```http
        INFO sip:server@server.lovaiot.com SIP/2.0
        Via: SIP/2.0/UDP {device-ip};branch=z9hG4bK-info001
        From: <sip:{uid}@server.lovaiot.com>;tag=abc123
        To: <sip:server@server.lovaiot.com>;tag=server999
        Call-ID: call-987654323@{device-ip}
        CSeq: 5 INFO
        Content-Type: application/json
        Content-Length: 45
        
        {
          "version": "2.1",
          "type": "event",
          "name": "audio.input.state",
          "id": "evt-1001",
          "timestamp": 1712141231000,
          "params": {
            "state": "on",
            "mode": "auto"
          }
        }
         
        ;{
        ;  "event": "listen",
        ;  "command": "start",
        ;  "mode": "auto"
        ;}
         
        ```
        
        ###### 停止收音（设备 → 服务端）
        
        ```http
        INFO sip:server@server.lovaiot.com SIP/2.0
        Via: SIP/2.0/UDP {device-ip};branch=z9hG4bK-info001
        From: <sip:{uid}@server.lovaiot.com>;tag=abc123
        To: <sip:server@server.lovaiot.com>;tag=server999
        Call-ID: call-987654323@{device-ip}
        CSeq: 6 INFO
        Content-Type: application/json
        Content-Length: 45
        
        {
          "version": "2.1",
          "type": "event",
          "name": "audio.input.state",
          "id": "evt-1002",
          "timestamp": 1712141232000,
          "params": {
            "state": "off",
            "reason": "user release"
          }
        }
         
        ;{
        ;  "event": "listen",
        ;  "command": "stop"
        ;}
         
         
        ```
        
        ###### 服务端响应
        
        ```http
        SIP/2.0 200 OK
        Via: SIP/2.0/UDP {device-ip};branch=z9hG4bK-info001
        From: <sip: {uid}@server.lovaiot.com>;tag=server999
        To: <sip: server@server.lovaiot.com>;tag=abc123
        Call-ID: call-987654323@{device-ip}
        CSeq: 6 INFO
        Content-Length: 0
         
         
        ```
        
        ##### 设备语音ASR下发
        
        ###### 介绍
        
        设备听到的语音经过ASR识别后，通过这个指令将识别的文本下发给设备。
        
        ###### 服务端指令
        
        ```http
        INFO sip:{uid}@server.lovaiot.com SIP/2.0
        Via: SIP/2.0/UDP server.lovaiot.com;branch=z9hG4bK-info123
        From: <sip:server@server.lovaiot.com>;tag=server999
        To: <sip:{uid}@server.lovaiot.com>;tag=abc123
        Call-ID: call-987654323@{device-ip}
        CSeq: 4 INFO
        Content-Type: application/json
        Content-Length: 65
        
        {
          "version": "2.1",
          "type": "data",
          "name": "audio.input.text",
          "id": "asr-1",
          "params": {
            "text": "今天天气怎么样",
          }
        }
        
        ;{
        ;  "event": "stt",
        ;  "text": "你好，我已经收到你的语音指令"
        ;}
        
        ```
        
        ###### 设备响应
        
        ```http
        SIP/2.0 200 OK
        Via: SIP/2.0/UDP server.lovaiot.com;branch=z9hG4bK-info123
        From: <sip:server@server.lovaiot.com>;tag=server999
        To: <sip:{uid}@server.lovaiot.com>;tag=abc123
        Call-ID: call-987654323@{device-ip}
        CSeq: 4 INFO
        Content-Length: 0
        
        ```
        
        ##### TTS语音播放与文本展示
        
        ###### 介绍
        
        设备收到start指令时，需要处理收到音频，处理后通过扬声器播放。设备收到end指令后，将收到的音频播放完成后需要切换到mic收音模式。
        
        ###### 开始播放
        
        ```http
        INFO sip:{uid}@server.lovaiot.com SIP/2.0
        Via: SIP/2.0/UDP server.lovaiot.com;branch=z9hG4bK-info101
        From: <sip:server@server.lovaiot.com>;tag=server999
        To: <sip:{uid}@server.lovaiot.com>;tag=abc123
        Call-ID: call-987654323@{device-ip}
        CSeq: 10 INFO
        Content-Type: application/json
        Content-Length: 46
        
        {
          "version": "2.1",
          "type": "control",
          "name": "audio.output.start",
          "id": "tts-1"
        }
         
        ;{
        ;  "event": "speaker",
        ;  "command": "start"
        ;}
        
        ```
        
        ###### 发送文本
        
        ```http
        INFO sip:{uid}@server.lovaiot.com SIP/2.0
        Via: SIP/2.0/UDP server.lovaiot.com;branch=z9hG4bK-info101
        From: <sip:server@server.lovaiot.com>;tag=server999
        To: <sip:{uid}@server.lovaiot.com>;tag=abc123
        Call-ID: call-987654323@{device-ip}
        CSeq: 10 INFO
        Content-Type: application/json
        Content-Length: 85
        
        {
          "version": 2.1,
          "type": "data",
          "name": "audio.output.text",
          "id": "tts-1",
          "params": {
            "text": "你好",
            "emotion": "happy"
          }
        }
        
         
        ;{
        ;  "event": "speaker",
        ;  "command": "text",
        ;  "emotion": "happy", 
        ;  "text": "你好，请开始播放语音提示"
        ;}
        
        ```
        
        ###### 结束播放
        
        ```http
        INFO sip:{uid}@server.lovaiot.com SIP/2.0
        Via: SIP/2.0/UDP server.lovaiot.com;branch=z9hG4bK-info101
        From: <sip:server@server.lovaiot.com>;tag=server999
        To: <sip:{uid}@server.lovaiot.com>;tag=abc123
        Call-ID: call-987654323@{device-ip}
        CSeq: 10 INFO
        Content-Type: application/json
        Content-Length: 46
        
        {
          "version": "2.1",
          "type": "control",
          "name": "audio.output.stop",
          "id": "tts-1"
        }
         
        ;{
        ;  "event": "speaker",
        ;  "command": "stop"
        ;}
        
        ```
        
        ###### 设备响应
        
        ```http
        SIP/2.0 200 OK
        Via: SIP/2.0/UDP server.lovaiot.com;branch=z9hG4bK-info101
        From: <sip:server@server.lovaiot.com>;tag=server999
        To: <sip:{uid}@server.lovaiot.com>;tag=abc123
        Call-ID: call-987654323@{device-ip}
        CSeq: 10 INFO
        Content-Length: 0
         
         
        ```
        
        ##### 会话打断
        
        ###### 介绍
        
        设备通过打断指令发起打断。
        
        ###### 设备通知打断
        
        ```http
        INFO sip:server@server.lovaiot.com SIP/2.0
        Via: SIP/2.0/UDP {device-ip};branch=z9hG4bK-info001
        From: <sip:{uid}@server.lovaiot.com>;tag=abc123
        To: <sip:server@server.lovaiot.com>;tag=server999
        Call-ID: call-987654323@{device-ip}
        CSeq: 6 INFO
        Content-Type: application/json
        Content-Length: ...
        
        {
          "version": "2.1",
          "type": "event",
          "name": "session.barge_in",
          "id": "evt-4001",
          "session_id": "call-987654321",
          "timestamp": 1712141234000,
          "params": {
            "reason": "user_speech",
            "text": "小杰",
          }
        }
         
        ;{
        ;  "event": "listen",
        ;  "command": "interrupt",
        ;  "text": "小杰"
        ;}
         
         
        ```
        
        ###### 服务端响应
        
        ```http
        SIP/2.0 200 OK
        Via: SIP/2.0/UDP {device-ip};branch=z9hG4bK-info001
        From: <sip: {uid}@server.lovaiot.com>;tag=server999
        To: <sip: server@server.lovaiot.com>;tag=abc123
        Call-ID: call-987654323@{device-ip}
        CSeq: 6 INFO
        Content-Length: 0
         
         
        ```
        
        ##### 事件通知
        
        ###### 介绍
        
        平台通过Message消息向设备发送事件通知。
        
        ###### 服务器发送事件
        
        ```http
        MESSAGE sip:{uid}@server.lovaiot.com SIP/2.0
        Via: SIP/2.0/MQTT server.lovaiot.com;branch=z9hG4bK-msg123
        From: <sip:server@server.lovaiot.com>;tag=server111
        To: <sip:{uid}@server.lovaiot.com>
        Call-ID: msg-987654321@server.lovaiot.com
        CSeq: 9 MESSAGE
        Content-Type: application/json; charset=utf-8
        Content-Length: {length}
        
        {
          "version": "2.1",
          "type": "event",
          "name": "system.notification",
          "id": "evt-1",
          "params": {
            "level": "info",
            "emotion": "smile",
            "message": "会员已过期"
          }
        }
        
        ;{
        ;  "event": "alert",
        ;  "status": ""
        ;  "message": ""
        ;  "emotion": ""
        ;}
        
        
        
        ```
        
        ###### 设备响应
        
        ```http
        SIP/2.0 200 OK
        Via: SIP/2.0/MQTT server.lovaiot.com;branch=z9hG4bK-msg123
        From: <sip:server@server.lovaiot.com>;tag=server111
        To: <sip:{uid}@server.lovaiot.com>;tag=dev222
        Call-ID: msg-987654321@server.lovaiot.com
        CSeq: 9 MESSAGE
        Content-Length: 0
        
        ```
        
        ##### 设备业务状态
        
        ###### 介绍
        
        平台通过Message消息向设备发送设备业务状态通知。
        
        ###### 服务器发送事件
        
        ```http
        MESSAGE sip:{uid}@server.lovaiot.com SIP/2.0
        Via: SIP/2.0/MQTT server.lovaiot.com;branch=z9hG4bK-msg123
        From: <sip:server@server.lovaiot.com>;tag=server111
        To: <sip:{uid}@server.lovaiot.com>
        Call-ID: msg-987654321@server.lovaiot.com
        CSeq: 9 MESSAGE
        Content-Type: application/json; charset=utf-8
        Content-Length: {length}
        
        {
        
          "version": "2.1",
          "type": "event",
          "name": "device.lifecycle",
          "params": {
            "activated": true,
            "capabilities": {
              "chat": true,
              "vision": false
            },
            "subscription": {
              "status": "expired"
            }
          }
        }
        
        
        ```
        
        subscription.status 枚举
        
        ```json
        active     正常
        expired    已过期
        trial      试用期
        blocked    被禁用
        ```
        
        ###### 设备响应
        
        ```http
        SIP/2.0 200 OK
        Via: SIP/2.0/MQTT server.lovaiot.com;branch=z9hG4bK-msg123
        From: <sip:server@server.lovaiot.com>;tag=server111
        To: <sip:{uid}@server.lovaiot.com>;tag=dev222
        Call-ID: msg-987654321@server.lovaiot.com
        CSeq: 9 MESSAGE
        Content-Length: 0
        
        ```
        
        ##### 设备工作模式切换
        
        ###### 介绍
        
        设备支持远程控制动作。设备在会话中，动作指令通过INFO消息发送给设备，如果设备没有在会话中，动作指令通过MESSAGE消息发送给设备。动作控制指令在SIP消息的Body中传输。
        
        ```http
        {
          "version": "2.1",
          "type": "control",
          "name": "device.mode.set",
          "id": "req-1",
          "params": {
            "mode": "interaction"
          }
        }
        
        ```
        
        ###### 枚举定义
        
        | mode | 含义 |
        | --- | --- |
        | explanation | 讲解 |
        | interaction | 互动 |
        | duo | 双人 |
        | human\_agent | 真人 |
        
        ##### 动作控制
        
        ###### 介绍
        
        设备支持远程控制动作。设备在会话中，动作指令通过INFO消息发送给设备，如果设备没有在会话中，动作指令通过MESSAGE消息发送给设备。动作控制指令在SIP消息的Body中传输。
        
        ```http
        {
          "version": "2.1",
          "type": "control",
          "name": "device.motion.execute",
          "id": "req-8001",
          "session_id": "call-987654321",
          "timestamp": 1712141238000,
          "params": {
            "action": "nod",
            "repeat": 2,
            "speed": 1.0,
            "priority": "normal"
          }
        }
        
        ```
        
        action（动作类型）：
        
        ```json
        nod             点头
        shake_head      摇头
        dance           跳舞
        wave            挥手
        idle            待机动作
        emotion         表情（联动屏幕/灯）
        custom          自定义动作
        ```
        
        repeat（重复次数）：
        
        *   默认：1
            
        *   `0` 或 `-1`：无限循环（⚠️ 必须配合 stop）
            

priority（优先级）：

```json
low        可被打断
normal     默认
high       不轻易打断
interrupt  立即打断当前动作
```

###### 停止当前动作

当设备支持多种

```json
{
  "version": "2.1",
  "type": "control",
  "name": "device.motion.stop",
  "id": "req-8002",
  "params": {
    "scope": "all"
  }
}
```

scope 枚举：

```json
all        所有动作
current    当前动作
type       指定类型动作
```