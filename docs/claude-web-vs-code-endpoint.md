# Claude.ai vs Claude Code 端点调用路径分析

本文档分析 ClewdR 中 **Claude.ai** (`/v1/messages`) 与 **Claude Code** (`/code/v1/messages`) 两条端点在请求处理链路和外部 API 调用上的区别。

---

## 1. 端点与路由注册

| 服务 | 本地端点 | 路由注册函数 | Handler |
|------|---------|-------------|---------|
| Claude.ai | `POST /v1/messages` | `route_claude_web_endpoints()` | `api_claude_web` |
| Claude.ai (OAI) | `POST /v1/chat/completions` | `route_claude_web_oai_endpoints()` | `api_claude_web` |
| Claude Code | `POST /code/v1/messages` | `route_claude_code_endpoints()` | `api_claude_code` |
| Claude Code (OAI) | `POST /code/v1/chat/completions` | `route_claude_code_oai_endpoints()` | `api_claude_code` |
| Claude Code 计数 | `POST /code/v1/messages/count_tokens` | `route_claude_code_endpoints()` | `api_claude_code_count_tokens` |

> 源码: `src/router.rs`

---

## 2. 中间件层差异

### Claude.ai (`/v1/messages`)
```
RequireFlexibleAuth → Compression → add_usage_info → apply_stop_sequences → check_overloaded
```
- 额外的**响应后处理层**: `add_usage_info`（补充 usage）、`apply_stop_sequences`（截断停止序列）、`check_overloaded`（检查过载状态）。

### Claude Code (`/code/v1/messages`)
```
RequireFlexibleAuth → Compression
```
- **没有**响应后处理中间件。响应直接透传/转发，usage 统计在 state 内部完成。

---

## 3. 请求预处理（Extractor）

两者共享 `NormalizeRequest` 提取器来统一 Claude/OpenAI 格式，但各自的预处理逻辑不同：

### ClaudeWebPreprocess（Claude.ai）

| 步骤 | 说明 |
|------|------|
| 格式统一 | `NormalizeRequest` 识别 Claude/OpenAI 格式 |
| 测试消息检测 | 检测 `"Hi"` 测试消息，返回 `TestMessage` |
| 构建上下文 | `ClaudeWebContext`：记录 `stream`、`api_format`、**`stop_sequences`** |

- 上下文中**包含 `stop_sequences`**，用于后续中间件截断。

### ClaudeCodePreprocess（Claude Code）

| 步骤 | 说明 |
|------|------|
| 格式统一 | `NormalizeRequest` 识别 Claude/OpenAI 格式 |
| 提取 `anthropic-beta` 头 | 从请求头转发客户端的 `anthropic-beta` |
| 参数修正 | 若设置了 `temperature` 则清除 `top_p`（Opus-4.x 兼容） |
| 测试消息检测 | 同上 |
| **注入 billing header** | 在 system prompt 前插入 `x-anthropic-billing-header` 伪系统消息 |
| **注入 custom_system** | 可选地追加自定义系统提示 |
| **剥离 ephemeral scope** | 从 system 的 `cache_control` 中移除 `scope` 字段 |
| **计算 system_prompt_hash** | 对含 `cache_control` 的系统块做哈希，用于 cookie 路由 |
| 构建上下文 | `ClaudeCodeContext`：记录 `stream`、`api_format`、**`system_prompt_hash`**、**`anthropic_beta`** |

- 上下文中**不含** `stop_sequences`，但多了 `system_prompt_hash` 和 `anthropic_beta`。

---

## 4. Provider 与 State

| | Claude.ai | Claude Code |
|---|-----------|-------------|
| Provider | `ClaudeWebProvider` | `ClaudeCodeProvider` |
| State | `ClaudeWebState` | `ClaudeCodeState` |
| 支持的操作 | 仅 `Messages` | `Messages` + `CountTokens` |

---

## 5. 认证方式

这是两条路径**最核心**的区别。

### Claude.ai — Session Cookie 认证

```
request_cookie() → 直接使用 cookie 作为 HTTP Cookie 头
```

- 使用从 cookie 管理器获取的 **session cookie**（`sessionKey=sk-ant-...`）。
- 请求头携带 `Cookie`、`Origin`、`Referer`。
- **无 OAuth 流程**，不需要 access token。

### Claude Code — OAuth2 Token 认证

```
request_cookie() → check_token() → [get_organization() → exchange_code() → exchange_token()] → bearer_auth(access_token)
```

1. **检查 token 状态**（`check_token()`）：
   - `None` → 执行完整 OAuth2 授权流程
   - `Expired` → 刷新 token（`refresh_token()`）
   - `Valid` → 直接使用

2. **OAuth2 完整流程**（首次或 token 失效时）：
   - `get_organization()` → 用 cookie 调用 `{endpoint}/api/bootstrap` 获取组织 UUID
   - `exchange_code()` → POST `{endpoint}/v1/oauth/{org_uuid}/authorize`，使用 PKCE challenge
   - `exchange_token()` → POST `https://api.anthropic.com/v1/oauth/token`，用 authorization code 换取 access/refresh token

3. **Token 刷新**（过期时）：
   - POST `https://api.anthropic.com/v1/oauth/token`，使用 refresh token
   - 若 refresh token 也失效（`invalid_grant`），回退到完整 OAuth2 流程

---

## 6. 外部 API 调用路径（核心差异）

### Claude.ai — 调用 claude.ai 内部 Web API

默认 endpoint: `https://api.anthropic.com/`（可通过 `rproxy` 配置覆盖）

```
┌─────────────────────────────────────────────────────────┐
│  1. Bootstrap                                           │
│     GET {endpoint}/api/bootstrap                        │
│     → 获取账号信息、capabilities、组织列表              │
│                                                         │
│  2. 获取组织                                            │
│     GET {endpoint}/api/organizations                    │
│     → 选择最优组织，获取 org_uuid                       │
│                                                         │
│  3. 创建会话                                            │
│     POST {endpoint}/api/organizations/{org}/             │
│          chat_conversations                             │
│     → 创建新会话，获取 conv_uuid                        │
│                                                         │
│  4. 配置会话（thinking 模式等）                          │
│     PUT  {endpoint}/api/organizations/{org}/             │
│          chat_conversations/{conv}                      │
│                                                         │
│  5. 上传图片（如有）                                     │
│     POST {endpoint}/api/{org}/upload                    │
│                                                         │
│  6. 发送消息                                             │
│     POST {endpoint}/api/organizations/{org}/             │
│          chat_conversations/{conv}/completion           │
│     Accept: text/event-stream                           │
│     → 获取 SSE 流式响应                                 │
│                                                         │
│  7. 清理会话                                             │
│     DELETE {endpoint}/api/organizations/{org}/           │
│            chat_conversations/{conv}                    │
│     （除非 preserve_chats=true）                        │
└─────────────────────────────────────────────────────────┘
```

**请求特征**：
- 认证: `Cookie: sessionKey=sk-ant-...`
- Header: `Origin`, `Referer` (指向 claude.ai 页面)
- Body: **自定义 Web 格式** — 消息被合并为单个文本 paste + prompt，非标准 Anthropic API 格式
- 会话管理: 需要创建/删除会话，有完整的会话生命周期

### Claude Code — 调用标准 Anthropic Messages API

默认 endpoint: `https://api.anthropic.com/`（可通过 `rproxy` 配置覆盖）

```
┌─────────────────────────────────────────────────────────┐
│  1. Bootstrap（仅首次获取 org_uuid）                     │
│     GET {endpoint}/api/bootstrap                        │
│     → 获取 org_uuid 用于 OAuth                          │
│                                                         │
│  2. OAuth2 授权（仅首次/token 失效时）                   │
│     POST {endpoint}/v1/oauth/{org}/authorize            │
│     POST https://api.anthropic.com/v1/oauth/token       │
│     → 获取 access_token + refresh_token                 │
│                                                         │
│  3. 发送消息                                             │
│     POST {endpoint}/v1/messages                         │
│     Authorization: Bearer {access_token}                │
│     anthropic-beta: oauth-2025-04-20[,context-1m-...]   │
│     anthropic-version: 2023-06-01                       │
│     User-Agent: claude-code/2.1.76                      │
│     → 标准 Anthropic Messages API 响应                   │
│                                                         │
│  4. 用量查询（定期，用于 reset boundary 检测）           │
│     GET https://api.anthropic.com/api/oauth/usage       │
│     → 获取 session/weekly 用量重置时间                   │
│                                                         │
│  5. Token 刷新（过期时）                                 │
│     POST https://api.anthropic.com/v1/oauth/token       │
│     → 使用 refresh_token 换取新 access_token            │
│                                                         │
│  6. Token 计数（可选）                                   │
│     POST {endpoint}/v1/messages/count_tokens            │
│     → 返回 input_tokens 计数                            │
└─────────────────────────────────────────────────────────┘
```

**请求特征**：
- 认证: `Authorization: Bearer {access_token}`（OAuth2 token）
- Header: `anthropic-beta`, `anthropic-version`, `User-Agent: claude-code/2.1.76`
- Body: **标准 Anthropic Messages API 格式** — 原样透传 `CreateMessageParams`（含 system、messages 等）
- 无会话管理: 无需创建/删除会话，API 本身是无状态的

---

## 7. 请求/响应格式转换

| | Claude.ai | Claude Code |
|---|-----------|-------------|
| **请求转换** | `transform_request()` — 将标准 messages 合并为 **Web 格式**（paste 文本 + prompt + 图片附件） | **无转换** — 原样 JSON 序列化 `CreateMessageParams` |
| **响应转换** | `transform_response()` — 将 Web SSE 事件解析为标准 Claude/OAI 格式 | **直接透传** — 上游返回的就是标准 API 响应 |
| **图片处理** | 提取 base64 图片 → `upload_images()` 上传至 `api/{org}/upload` → 获取 file_uuid | 保留在请求 body 中，由上游 API 处理 |

---

## 8. 额外功能差异

| 功能 | Claude.ai | Claude Code |
|------|-----------|-------------|
| **1M 上下文探测** | ✗ | ✓ — 自动探测 Sonnet 4.x / Opus 4.6 的 `context-1m` 支持 |
| **count_tokens** | ✗ | ✓ — 支持 `/code/v1/messages/count_tokens` |
| **billing header 注入** | ✗ | ✓ — 注入 `x-anthropic-billing-header` 到 system prompt |
| **usage 用量追踪** | 通过中间件 `add_usage_info` | 内部从响应中提取 usage 并按 model family 持久化 |
| **会话生命周期** | 创建 → 使用 → 删除 | 无会话概念 |
| **thinking 模式** | 通过 `paprika_mode: "extended"` 设置 | 参数原样传递 |
| **web_search 工具** | ✓ — 可注入 `web_search` tool | ✗ |

---

## 9. 调用流程对比图

```
                      Claude.ai (/v1/messages)
                      ========================
Client → ClewdR → ClaudeWebPreprocess
                   │
                   ├→ ClaudeWebProvider.invoke()
                   │   └→ ClaudeWebState.try_chat()
                   │       ├→ request_cookie()        [获取 session cookie]
                   │       ├→ bootstrap()              [GET /api/bootstrap]
                   │       │                           [GET /api/organizations]
                   │       ├→ send_chat()
                   │       │   ├→ POST /api/org/{org}/chat_conversations     [创建会话]
                   │       │   ├→ PUT  /api/org/{org}/chat_conversations/{c} [配置会话]
                   │       │   ├→ transform_request()  [消息→Web格式]
                   │       │   ├→ upload_images()      [POST /api/{org}/upload]
                   │       │   └→ POST /api/org/{org}/chat_conversations/{c}/completion
                   │       ├→ transform_response()     [Web SSE→标准格式]
                   │       └→ clean_chat()             [DELETE 会话]
                   │
                   └→ 中间件: add_usage_info → apply_stop_sequences → check_overloaded


                      Claude Code (/code/v1/messages)
                      ===============================
Client → ClewdR → ClaudeCodePreprocess
                   │  (注入 billing header, system_prompt_hash, anthropic_beta)
                   │
                   ├→ ClaudeCodeProvider.invoke()
                   │   └→ ClaudeCodeState.try_chat()
                   │       ├→ request_cookie()        [获取 session cookie]
                   │       ├→ check_token()
                   │       │   ├→ None:    get_organization() → exchange_code() → exchange_token()
                   │       │   ├→ Expired: refresh_token()
                   │       │   └→ Valid:   继续
                   │       └→ send_chat(access_token)
                   │           ├→ 1M 上下文探测 (auto_1m_probe)
                   │           └→ POST {endpoint}/v1/messages
                   │               [Bearer auth, anthropic-beta, anthropic-version]
                   │               → 直接透传响应（stream/non-stream）
                   │
                   └→ 无额外中间件
```

---

## 10. 总结

| 维度 | Claude.ai | Claude Code |
|------|-----------|-------------|
| **本质** | 模拟 claude.ai 网页端交互 | 模拟 Claude Code CLI 使用标准 API |
| **认证** | Session Cookie | OAuth2 Bearer Token |
| **外部 API 风格** | 私有 Web API (`/api/organizations/.../completion`) | 标准 Messages API (`/v1/messages`) |
| **请求格式** | 自定义 Web 格式（合并文本） | 标准 Anthropic API 格式（原样透传） |
| **响应格式** | 需要转换 | 直接透传 |
| **会话管理** | 有（创建/删除） | 无 |
| **复杂度** | 较高（格式转换 + 会话管理） | 中等（OAuth 流程 + 1M 探测） |
