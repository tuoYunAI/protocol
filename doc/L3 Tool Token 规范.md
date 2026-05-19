# L3 Tool Token 规范 v1

> 适用范围：
> - 所有 **L3（外部性）Device MCP Tool**
> - Agent → Device 的一次性授权场景
> - 图片 / 音频 / 文件上传、HTTP 调用、云 API 访问

本规范定义 **Agent 下发给 Device 的 L3 Tool 授权 Token** 的格式、生命周期与安全约束，目标是：

- 防止 LLM 或设备越权访问外部系统
- 确保外部行为可控、可审计、可撤销
- 降低设备实现复杂度（尤其是 ESP32）

---

## 1. 设计原则（强制）

1. **一次性（One-Time Use）**
2. **短生命周期（Short-Lived）**
3. **强绑定上下文（Context-Bound）**
4. **Agent 全权签发与校验**
5. **Device 只校验，不生成、不缓存**

---

## 2. Token 类型选择

### 2.1 推荐类型

| 类型 | 推荐度 | 说明 |
|----|----|----|
| HMAC Token | ⭐⭐⭐⭐⭐ | 最适合 ESP32 / MCU |
| JWT (HS256) | ⭐⭐⭐⭐ | 易调试，字段清晰 |
| JWT (RS256) | ⭐⭐ | 不推荐（算力/证书复杂） |

> ⚠️ ESP32 场景 **不推荐 RSA / ECDSA**

---

## 3. Token 生命周期模型

```text
Agent 生成 Token
      ↓
下发给 Device（via MCP Tool）
      ↓
Device 执行一次 L3 行为
      ↓
Token 立即失效（或到期失效）
```

**生命周期建议：**

- 默认：30s – 120s
- 最长：5 min（强烈不建议）

---

## 4. Token 数据结构（标准）

### 4.1 逻辑字段模型

| 字段 | 必须 | 说明 |
|----|----|----|
| iss | ✅ | 签发方（Agent ID） |
| aud | ✅ | 接收方（Device ID） |
| tool | ✅ | MCP Tool 名称 |
| sid | ✅ | 会话 ID |
| exp | ✅ | 过期时间（UTC 秒） |
| iat | ✅ | 签发时间 |
| jti | ✅ | Token 唯一 ID |
| scope | ✅ | 权限范围 |
| nonce | ✅ | 防重放随机数 |

---

## 5. HMAC Token 标准格式（推荐）

### 5.1 明文 Payload（JSON）

```json
{
  "iss": "agent-core-01",
  "aud": "device-esp32-0001",
  "tool": "device.upload_image",
  "sid": "session-9f32",
  "scope": "upload:image",
  "iat": 1736900000,
  "exp": 1736900060,
  "jti": "uuid-1234",
  "nonce": "random-8-bytes"
}
```

### 5.2 签名方式

```text
base64(payload) + "." + HMAC-SHA256(payload, shared_secret)
```

### 5.3 完整 Token 示例

```text
eyJpc3MiOiJhZ2VudC1jb3JlLTAxIiwgLi4ufQ==.a8c4f9d9e7...
```

---

## 6. JWT (HS256) 参考格式（可选）

```json
{
  "iss": "agent-core-01",
  "aud": "device-esp32-0001",
  "tool": "device.upload_image",
  "sid": "session-9f32",
  "scope": "upload:image",
  "iat": 1736900000,
  "exp": 1736900060,
  "jti": "uuid-1234"
}
```

> ⚠️ Device 必须验证：`alg == HS256`

---

## 7. Token 校验规则（Device 侧，强制）

Device 在执行 L3 Tool 前，**必须全部校验通过**：

1. Token 签名合法
2. `exp` 未过期
3. `aud == device_id`
4. `tool` 与当前 Tool 完全匹配
5. `scope` 包含所需权限
6. `jti` / `nonce` 未被使用过

任一失败：

```json
{
  "error": "TOKEN_INVALID",
  "reason": "expired | scope_mismatch | replay"
}
```

---

## 8. Token 使用约束（强制）

- ❌ Device 不得缓存 Token
- ❌ Device 不得复用 Token
- ❌ Device 不得修改 Token 内容
- ❌ Device 不得将 Token 转发给第三方

---

## 9. Token 撤销机制（Agent 侧）

Agent 必须支持：

- 按 `jti` 撤销
- 按 `session_id` 批量撤销
- 按 `device_id` 全量撤销

撤销后：

- 即使 `exp` 未到期，也必须拒绝

---

## 10. 与 Pre-Signed URL 的组合使用（推荐）

### 10.1 标准模式

```json
{
  "upload_url": "https://agent/upload/abc",
  "upload_token": "<L3_TOKEN>",
  "expires_at": "2026-01-15T22:10:00Z"
}
```

规则：

- URL 与 Token 双重校验
- URL 本身不携带权限语义

---

## 11. 审计字段（强烈建议）

Agent 侧应记录：

- jti
- device_id
- tool
- sid
- iat / exp
- 执行结果（success / fail）
- 失败原因

---

## 12. 常见错误模式（禁止）

❌ 长期有效 Token
❌ Device 内置云 API Key
❌ Token 不绑定 tool
❌ Token 可跨设备复用
❌ LLM 直接生成 Token

---

## 13. 责任边界总结

| 角色 | 责任 |
|----|----|
| LLM | 请求外部行为 |
| Agent | 签发 / 校验 Token |
| Device | 严格校验并执行 |

---

## 14. 版本信息

- 版本：v1.0
- 状态：Draft / Recommended
- 适配设备：ESP32 / Linux / Robot
- 下一步：
  - Token Key 轮换规范
  - 多 Agent 信任模型
  - 离线 Token 方案

