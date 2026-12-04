---
kind: downstream-contract
scope: qq
status: draft
origin: generated
source_paths: [src/octop_gateway/channels/qq/channel.py, src/octop_gateway/channels/qq/login_qr.py, src/octop_gateway/channels/qq/stream.py, src/octop_gateway/format_tables.py]
symbols: [QQChannel, QQConfig, QQBotQRLogin, _send_message, _ensure_access_token, _resolve_send_endpoint, StreamSession]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: []
---

# 下游出向接口契约：QQ Bot

QQ 渠道通过 `websockets` 连接 QQ Gateway（ OP 指令 0/1/2/6/7/9/10/11），REST 走 `api.sgroup.qq.com`（沙箱 `sandbox.api.sgroup.qq.com`），OAuth 走 `bots.qq.com`。私聊/群聊支持两步媒体上传与流式分片，频道类仅接受公网媒体 URL。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点 |
|---|---|---|
| 封装文件 | `src/octop_gateway/channels/qq/channel.py` | `src/octop_gateway/channels/qq/channel.py:158-199` |
| REST 基址 | `https://api.sgroup.qq.com` / `https://sandbox.api.sgroup.qq.com` | `src/octop_gateway/channels/qq/channel.py:158-159` |
| 必填凭据 | `app_id`、`secret`；别名 `client_secret` | `src/octop_gateway/channels/qq/channel.py:257-258` |
| access token | `POST https://bots.qq.com/app/getAppAccessToken`，缓存 60 秒提前刷新 | `src/octop_gateway/channels/qq/channel.py:1646-1693` |
| 鉴权头 | `Authorization: QQBot {access_token}`，无 token 时回退 `Bot {app_id}.{token}` | `src/octop_gateway/channels/qq/channel.py:1592-1605` |
| 去重 | `_DEDUP_MAX_SIZE = 1000` LRU | `src/octop_gateway/channels/qq/channel.py:163`、`:1416-1431` |
| QR 绑定 | `https://q.qq.com/lite/create_bind_task` 与 `/lite/poll_bind_result`，状态 2=完成、3=过期 | `src/octop_gateway/channels/qq/login_qr.py:23-27` |

## 2. 本仓上游调用方反查表

| 封装方法 | 上游调用方 | 所属业务流 | 调用点锚点 |
|---|---|---|---|
| `_send_message` | `_send_text`、`_send_content`、`_send_media` | [WF-03 流式投递](../../business/streaming-and-event-delivery.md) | `src/octop_gateway/channels/qq/channel.py:457-628` |
| `_ensure_access_token` | `_qq_post`、`_fresh_auth_headers` | [WF-07 凭据绑定](../../business/credential-binding.md) | `src/octop_gateway/channels/qq/channel.py:1627-1693` |
| `_send_stream_frame` | `_process_inbound` | [WF-03 流式投递](../../business/streaming-and-event-delivery.md) | `src/octop_gateway/channels/qq/channel.py:635-879` |
| `_upload_media` | `_send_media` | [WF-05 媒体生命周期](../../business/media-lifecycle.md) | `src/octop_gateway/channels/qq/channel.py:542-628`、`:992-1069` |
| `QQBotQRLogin.wait_for_login` | 宿主配置流程 | [WF-07 凭据绑定](../../business/credential-binding.md) | `src/octop_gateway/channels/qq/login_qr.py:121-140` |

## 3. 封装方法总清单

| 序号 | 方法 | 下游目标 | 读写 | 幂等/重试 | 定义锚点 |
|---|---|---|---|---|---|
| 1 | `_fetch_gateway_url` | `GET /gateway/bot` | 读 | 无缓存 | `src/octop_gateway/channels/qq/channel.py:1433-1447` |
| 2 | `_send_identify` / `_send_resume` | Gateway OP 2 / OP 6 | 写 | 断线重连用 | `src/octop_gateway/channels/qq/channel.py:1312-1355` |
| 3 | `_send_text` | REST messages | 写 | markdown 失败码才回退纯文本 | `src/octop_gateway/channels/qq/channel.py:457-514` |
| 4 | `_send_message` | REST messages | 写 | 401 令牌错误重试一次 | `src/octop_gateway/channels/qq/channel.py:1485-1534` |
| 5 | `_upload_media` | `/v2/users/{openid}/files` 等 | 写 | URL 直传 → base64 → 下载再 base64 三级回退 | `src/octop_gateway/channels/qq/channel.py:992-1069` |
| 6 | `_send_stream_frame` | C2C 流式消息 | 写 | `StreamSession` 聚帧 | `src/octop_gateway/channels/qq/channel.py:881-914` |

## 4. 逐方法请求字典与响应解包

### 4.1 access token 请求

`POST https://bots.qq.com/app/getAppAccessToken`，字典键 `appId`（来自 `config.app_id`）、`clientSecret`（来自 `config.secret`）（`src/octop_gateway/channels/qq/channel.py:1661-1667`）。返回解包 `access_token`、`expires_in`（默认 7200），`ttl = max(1, expires_in)` 后扣除 60 秒刷新缓冲（`src/octop_gateway/channels/qq/channel.py:1671-1693`）。

### 4.2 `_send_message` → REST 消息端点

端点由 `_resolve_send_endpoint` 决定：`c2c → /v2/users/{openid}/messages`、`group → /v2/groups/{group_openid}/messages`、`direct → /dms/{guild_id}/messages`、`channel → /channels/{channel_id}/messages`（`src/octop_gateway/channels/qq/channel.py:1568-1590`）。

| 键 | 类型 | 条件 | 值来源 | 行号 |
|---|---|---|---|---|
| `msg_type` | `int` | c2c/group 缺省注入 | `0` 纯文本 | `src/octop_gateway/channels/qq/channel.py:1502-1506` |
| `msg_id` | `str` | 被动回复 | `meta["msg_id"]` | `src/octop_gateway/channels/qq/channel.py:1506-1509` |
| `msg_seq` | `int` | 有 `msg_id` 时 | `_get_next_msg_seq(msg_id)` | `src/octop_gateway/channels/qq/channel.py:1510` |
| `content` | `str` | 必填 | 经 `convert_tables_to_plain` 处理 | `src/octop_gateway/channels/qq/channel.py:464`、`:533` |
| `markdown.content` | `str` | markdown 尝试 | 原始文本 | `src/octop_gateway/channels/qq/channel.py:488-492` |

markdown 首次尝试 `msg_type=2`；仅当 HTTP 400 且响应 `code` 为 `304036` 或 `40034127` 时缓存目标不支持 markdown 并回退 `msg_type=0`，其他状态一律抛错避免模糊投递（`src/octop_gateway/channels/qq/channel.py:497-514`）。

### 4.3 返回解包与错误翻译

| 条件 | 行为 | 锚点 |
|---|---|---|
| HTTP 状态非 200/201/202/204 | 抛 `RuntimeError("QQChannel send failed: ...")`，日志含 `payload_keys` | `src/octop_gateway/channels/qq/channel.py:1519-1529` |
| 401 且含 `40011027`/`11244`/`accesstoken` | `_invalidate_access_token` 后刷新并重试一次 | `src/octop_gateway/channels/qq/channel.py:1612-1644` |
| 媒体仅内联字节且为 guild/DM | 发文本标记，不静默丢弃 | `src/octop_gateway/channels/qq/channel.py:542-628` |
| QR 轮询状态 2/3 | 完成返回凭据 / 过期终止 | `src/octop_gateway/channels/qq/login_qr.py:92-140` |

### 4.4 流式分片

`StreamSession.offer` 累积可见文本，`drain` 按 `STREAM_GENERATING=1` 发中间帧，`finish` 以 `STREAM_DONE=10` 收尾（`src/octop_gateway/channels/qq/stream.py:22-23`、`:145-217`）。切分使用 Markdown 块级正则避免拆坏代码块（`src/octop_gateway/channels/qq/stream_blocks.py:18-24`）。

## 5. 共变耦合与修改清单

- 改 REST 字典键：核对 `_send_text`/`_send_content`/`_send_media` 全部调用点（`src/octop_gateway/channels/qq/channel.py:457-628`）→ 更新 [字段映射表](../topology-and-mapping.md) → 跑 `tests/channels/test_qq.py`、`tests/channels/test_qq_stream.py`。
- 改 markdown 回退错误码：同步 `src/octop_gateway/channels/qq/channel.py:506` 与 `tests/channels/test_qq.py`。
- 改 QR 绑定端点：同步 `src/octop_gateway/channels/qq/login_qr.py:23-27` 与一次性密钥解密 `:164-171`，跑 `tests/channels/test_qq_reference.py`。

群命令与 owner 保护见 [群会话策略](../../business/group-conversation-policy.md)。

表格降级转换由 `src/octop_gateway/format_tables.py:80-129`（`convert_markdown_tables`）实现，改转换规则须同步对应单测。
