# Device MCP Tool 设计规范 v1

> 适用对象：
> - 设备侧（如 ESP32 / IoT / Robot）MCP Server
> - Agent 平台开发者
> - LLM Tool 调度与安全设计

本规范用于**约束和指导设备侧 MCP Tool 的设计方式**，确保在引入 LLM 的情况下，系统具备：

- 明确的**行为主权归属**
- 可控的**安全边界**
- 可审计、可回溯的**外部行为**

---

## 1. 设计目标

### 1.1 核心目标

- 防止 LLM 直接控制设备产生不可控副作用
- 防止设备持有长期、不可撤销的外部访问权限
- 明确 Agent / Device / LLM 的职责边界

### 1.2 设计原则（必须遵守）

1. **外部性必须受控**
2. **行为主权在 Agent**
3. **Device 只负责执行，不负责决策**
4. **授权必须短期、一次性、可撤销**

---

## 2. 核心概念定义

### 2.1 MCP Tool

MCP Tool 是 Device 向 Agent / LLM 暴露的能力接口，其本质是：

> 一个可被远程触发的、具备副作用的函数

### 2.2 外部性（External Side Effect）

若一个 Tool 的执行结果会影响**设备边界之外的系统或资源**，则称该 Tool 具备外部性。

包括但不限于：

- HTTP / HTTPS 请求
- MQTT / WebSocket 推送
- 图片 / 音频 / 文件上传
- 调用云 API
- 触发付费、审计、合规相关行为

---

## 3. MCP Tool 分级模型（强制）

所有 Device MCP Tool **必须标注级别**，并遵循对应规则。

### 3.1 Tool 等级定义

| 级别 | 名称 | 描述 |
|----|----|----|
| L0 | 纯读 | 无副作用，仅获取状态 |
| L1 | 本地副作用 | 仅影响设备本身 |
| L2 | 资源消耗 | 明显消耗设备或系统资源 |
| 🔴 L3 | 外部性 | 影响设备外部世界 |

---

### 3.2 各级别规则

#### L0 – 纯读工具

示例：
- device.get_status
- device.read_sensor

规则：
- 可直接暴露给 LLM
- 不需要 Agent 介入

---

#### L1 – 本地副作用工具

示例：
- device.led_on
- device.play_sound

规则：
- 可直接暴露给 LLM
- 必须有幂等 / 限流设计

---

#### L2 – 资源消耗型工具

示例：
- device.capture_image
- device.start_recording

规则：
- Agent 可选介入
- 必须有超时与资源上限

---

#### 🔴 L3 – 外部性工具（重点）

示例：
- device.upload_image
- device.http_post
- device.mqtt_publish

**强制规则（不可违反）：**

1. ❌ 不得直接暴露给 LLM
2. ❌ 不得内置长期 Token / API Key
3. ❌ 不得自行决定访问目标
4. ✅ 必须由 Agent 注入安全参数
5. ✅ 必须可审计、可撤销

---

## 4. L3 Tool 的标准设计模式（强制）

### 4.1 禁止模式（反例）

```json
{
  "name": "upload_image",
  "parameters": {
    "type": "object",
    "properties": {
      "url": { "type": "string" }
    }
  }
}
```

问题：
- Device 决定外部目标
- Agent 丧失控制权

---

### 4.2 推荐模式（标准）

```json
{
  "name": "upload_image",
  "description": "Upload image using agent-issued authorization",
  "x-level": "L3",
  "parameters": {
    "type": "object",
    "required": ["upload_url", "upload_token", "expires_at"],
    "properties": {
      "upload_url": {
        "type": "string",
        "description": "Pre-signed URL issued by agent"
      },
      "upload_token": {
        "type": "string",
        "description": "One-time authorization token"
      },
      "expires_at": {
        "type": "string",
        "format": "date-time"
      }
    }
  }
}
```

设计含义：

- Device **不关心去哪**
- Device **只被允许这一次**
- 授权生命周期由 Agent 控制

---

## 5. Agent 的强制职责

对于所有 L3 Tool，Agent 必须：

1. 生成一次性授权（Token / URL）
2. 绑定：device_id / 会话 / tool_name
3. 设置明确过期时间（秒级 / 分钟级）
4. 记录审计日志
5. 可随时撤销授权

---

## 6. Device 的强制职责

Device 在执行 L3 Tool 时，必须：

1. 校验 token 有效性
2. 校验 expires_at
3. 拒绝复用 token
4. 不缓存任何外部凭证
5. 执行失败必须上报 Agent

---

## 7. 推荐的安全附加字段（可选）

```json
{
  "nonce": "random-string",
  "signature": "HMAC-SHA256",
  "session_id": "agent-session-id",
  "trace_id": "global-trace-id"
}
```

用途：
- 防重放
- 跨系统追踪
- 安全审计

---

## 8. 架构责任边界总结

| 组件 | 职责 |
|----|----|
| LLM | 决策建议 |
| MCP | 调用协议 |
| Device | 执行能力 |
| **Agent** | **行为主权与安全控制** |

---

## 9. 违规风险说明

违反本规范将导致：

- 外部接口被 LLM 滥用
- 设备 Token 泄露
- 不可审计的外部行为
- 合规与安全事故

---

## 10. 版本信息

- 版本：v1.0
- 状态：Draft / Recommended
- 下一步：
  - 增加 Token 格式规范
  - 增加 OTA / 摄像头专项规则
  - 增加多 Agent 场景

