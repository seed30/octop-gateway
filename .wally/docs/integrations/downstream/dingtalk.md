---
kind: downstream-contract
scope: dingtalk
status: draft
origin: generated
source_paths: [src/octop_gateway/channels/dingtalk.py, src/octop_gateway/channel.py]
symbols: [DingTalkChannel, DingTalkConfig, _refresh_token, _send_via_webhook, _send_via_openapi, _send_media_message, _upload_to_dingtalk]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: []
---

# 下游出向接口契约：钉钉（DingTalk）

钉钉渠道通过 `dingtalk-stream` SDK 接收 Stream 事件，出站分两条路径：会话 `sessionWebhook` 走 Markdown 机器人 webhook，私聊/媒体走 `api.dingtalk.com` OpenAPI。鉴权头为 `x-acs-dingtalk-access-token`，token 每 5400 秒刷新。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点 |
|---|---|---|
| 封装文件 | `src/octop_gateway/channels/dingtalk.py` | `src/octop_gateway/channels/dingtalk.py:34-64` |
| REST 基址 | `https://api.dingtalk.com`；旧 OAPI `https://oapi.dingtalk.com` | `src/octop_gateway/channels/dingtalk.py:34-35` |
| 必填凭据 | `app_key`、`app_secret`；别名 `client_id`、`client_secret` | `src/octop_gateway/channels/dingtalk.py:63-64` |
| `robot_code` | 为空时回退 `app_key` | `src/octop_gateway/channels/dingtalk.py:57-60` |
| token 端点 | `POST /v1.0/oauth2/accessToken`，缓存至 `min(expireIn-300, 5400)` 秒 | `src/octop_gateway/channels/dingtalk.py:126-165` |
| 成功判定 | webhook `errcode == 0`；OpenAPI 响应含 `processQueryKey` 或 `requestId` | `src/octop_gateway/channels/dingtalk.py:367-374`、`:402-407` |

## 2. 本仓上游调用方反查表

| 封装方法 | 上游调用方 | 所属业务流 | 调用点锚点 |
|---|---|---|---|
| `_send_via_webhook` | `_send_text` | [WF-03 流式投递](../../business/streaming-and-event-delivery.md) | `src/octop_gateway/channels/dingtalk.py:270-283` |
| `_send_via_openapi` | `_send_text` | [WF-04 主动推送](../../business/proactive-push.md) | `src/octop_gateway/channels/dingtalk.py:270-283` |
| `_send_media_message` | `_send_media` | [WF-05 媒体生命周期](../../business/media-lifecycle.md) | `src/octop_gateway/channels/dingtalk.py:308-343` |
| `fetch_remote_media` | `BaseChannel._persist_media` | [WF-05 媒体生命周期](../../business/media-lifecycle.md) | `src/octop_gateway/channels/dingtalk.py:478-504` |
| `_handle_stream_message` | `_DingTalkMessageHandler.process` | [WF-01 入站主干](../../business/inbound-message-pipeline.md) | `src/octop_gateway/channels/dingtalk.py:249-269`、`:736-817` |

## 3. 封装方法总清单

| 序号 | 方法 | 下游目标 | 读写 | 幂等/重试 | 定义锚点 |
|---|---|---|---|---|---|
| 1 | `_refresh_token` | `POST /v1.0/oauth2/accessToken` | 读 | 锁内缓存 | `src/octop_gateway/channels/dingtalk.py:126-165` |
| 2 | `_send_via_webhook` | `POST {sessionWebhook}` | 写 | 无自动重试 | `src/octop_gateway/channels/dingtalk.py:344-376` |
| 3 | `_send_via_openapi` | `POST /v1.0/robot/oToMessages/batchSend` | 写 | 无自动重试 | `src/octop_gateway/channels/dingtalk.py:378-407` |
| 4 | `_send_media_message` | 同上，媒体 msgKey | 写 | 群 webhook 直接拒绝 | `src/octop_gateway/channels/dingtalk.py:409-472` |
| 5 | `_upload_to_dingtalk` | OAPI 媒体上传 | 写 | 返回 `media_id` | `src/octop_gateway/channels/dingtalk.py:506-542` |

## 4. 逐方法请求字典与响应解包

### 4.1 `_send_via_webhook`

`text` 长度 > 3500 时切 `text` 类型，否则 `markdown` 类型（`src/octop_gateway/channels/dingtalk.py:351-363`）：

| 键 | 类型 | 条件 | 值来源 | 行号 |
|---|---|---|---|---|
| `msgtype` | `str` | 必填 | `"text"` 或 `"markdown"` | `src/octop_gateway/channels/dingtalk.py:353`、`:358` |
| `text.content` | `str` | `len(text) > 3500` | 原始文本 | `src/octop_gateway/channels/dingtalk.py:354` |
| `markdown.title` | `str` | 短文本 | 固定 `"Octop"` | `src/octop_gateway/channels/dingtalk.py:360` |
| `markdown.text` | `str` | 短文本 | 原始文本 | `src/octop_gateway/channels/dingtalk.py:361` |

返回解包：`data.get("errcode", 0) != 0` 记 `errmsg`；网络异常仅记日志（`src/octop_gateway/channels/dingtalk.py:365-376`）。

### 4.2 `_send_via_openapi` → `/v1.0/robot/oToMessages/batchSend`

| 键 | 类型 | 值来源 | 行号 |
|---|---|---|---|
| `robotCode` | `str` | `config.effective_robot_code`（`robot_code or app_key`） | `src/octop_gateway/channels/dingtalk.py:395` |
| `userIds` | `list[str]` | `[subject_id]` | `src/octop_gateway/channels/dingtalk.py:396` |
| `msgKey` | `str` | 长文本 `sampleText`，否则 `sampleMarkdown` | `src/octop_gateway/channels/dingtalk.py:388-392` |
| `msgParam` | `str` | `json.dumps({"content": text})` 或 `{"title": "Octop", "text": text}` | `src/octop_gateway/channels/dingtalk.py:389-398` |

返回解包：无 `processQueryKey` 且无 `requestId` 即记失败（`src/octop_gateway/channels/dingtalk.py:402-407`）。

### 4.3 媒体与下载

媒体 `msgKey` 映射 `image→sampleImageMsg`、`file→sampleFile`、`voice→sampleAudio`；`msgParam` 分别为 `photoURL`、`mediaId+fileName+fileType`、`mediaId`（`src/octop_gateway/channels/dingtalk.py:427-447`）。`conversation_type != "1"` 时群会话 webhook 不支持媒体，抛 `RuntimeError`（`src/octop_gateway/channels/dingtalk.py:449-453`）。`fetch_remote_media` 对非 HTTP URL 视为 `downloadCode`，先 `POST /v1.0/robot/messageFiles/download` 带 `downloadCode`、`robotCode`，取 `downloadUrl` 后再 GET（`src/octop_gateway/channels/dingtalk.py:485-504`）。

### 4.4 错误与降级翻译

| 条件 | 行为 | 锚点 |
|---|---|---|
| token 缺 `accessToken` | 抛 `RuntimeError("DingTalk token refresh failed: ...")`，消息取 `message` 或 `errmsg` | `src/octop_gateway/channels/dingtalk.py:147-155` |
| 上传失败 | 媒体 `_send_media` 捕获后回退文本标记 | `src/octop_gateway/channels/dingtalk.py:308-343` |
| `downloadUrl` 缺失或非 HTTP | 抛 `RuntimeError` | `src/octop_gateway/channels/dingtalk.py:497-499` |

## 5. 共变耦合与修改清单

- 改 webhook 字典：核对 `_send_text` 路由分支（`src/octop_gateway/channels/dingtalk.py:270-283`）→ 同步 [字段映射表](../topology-and-mapping.md) → 跑 `tests/channels/test_dingtalk.py`。
- 改 `robot_code` 回退策略：同步 `effective_robot_code`（`src/octop_gateway/channels/dingtalk.py:57-60`）与所有 payload 组装点。
- 改 token 缓存：同步 `_TOKEN_REFRESH_INTERVAL`（`src/octop_gateway/channels/dingtalk.py:38`）与 `tests/channels/test_dingtalk.py`。

出站节流一次一槽规则见 [运行时基础设施](../../architecture/runtime-infrastructure.md)。

公共节流与字节解析入口位于 `src/octop_gateway/channel.py:364-393`、`:521-579`，修改下游发送前须确认不破坏一次一槽约束。
