---
kind: downstream-contract
scope: feishu
status: draft
origin: generated
source_paths: [src/octop_gateway/channels/feishu.py, src/octop_gateway/channels/feishu_dedup.py, src/octop_gateway/channel.py]
symbols: [FeishuChannel, FeishuConfig, _send_message, _reply_message, _upload_image_to_feishu, _upload_file_to_feishu, FeishuDedupStore]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: []
---

# 下游出向接口契约：飞书（Feishu / Lark）

飞书渠道通过 `lark-oapi` WebSocket 长连接接收事件，通过 `aiohttp` 调 `open.feishu.cn/open-apis` REST 完成鉴权、消息发送与媒体上传；成功判定统一为响应 `code == 0`。本仓封装位于 `src/octop_gateway/channels/feishu.py`，去重另由 `src/octop_gateway/channels/feishu_dedup.py` 承担。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点 |
|---|---|---|
| 本仓封装文件 | `src/octop_gateway/channels/feishu.py` | `src/octop_gateway/channels/feishu.py:47-84` |
| REST 基址 | `https://open.feishu.cn/open-apis` | `src/octop_gateway/channels/feishu.py:47` |
| 凭据 | `app_id`、`app_secret`，别名 `client_id`/`client_secret`；必填两项 | `src/octop_gateway/channels/feishu.py:66-85` |
| token 刷新 | `POST /auth/v3/tenant_access_token/internal`，每 5400 秒刷新 | `src/octop_gateway/channels/feishu.py:53`、`:193-231` |
| 鉴权头 | `Authorization: Bearer {tenant_access_token}` | `src/octop_gateway/channels/feishu.py:232-243` |
| WS 健康监控 | 30 秒 watchdog；重连停滞 180 秒、活动停滞 3600 秒判定不健康 | `src/octop_gateway/channels/feishu.py:56-62`、`:367-445` |
| 去重 | 内存 LRU 2000 条 + 可选 SQLite（24h TTL） | `src/octop_gateway/channels/feishu.py:50`、`src/octop_gateway/channels/feishu_dedup.py:19-20` |

## 2. 本仓上游调用方反查表

| 本仓封装方法 | 上游调用方 | 所属业务流 | 调用点锚点 |
|---|---|---|---|
| `_send_message` | `FeishuChannel._deliver` | [WF-03 流式投递](../../business/streaming-and-event-delivery.md) | `src/octop_gateway/channels/feishu.py:782-811` |
| `_reply_message` | `FeishuChannel._deliver` | [WF-01 入站主干](../../business/inbound-message-pipeline.md) | `src/octop_gateway/channels/feishu.py:782-811` |
| `_upload_image_to_feishu` | `_send_media` | [WF-05 媒体生命周期](../../business/media-lifecycle.md) | `src/octop_gateway/channels/feishu.py:748-781` |
| `_upload_file_to_feishu` | `_send_media` | [WF-05 媒体生命周期](../../business/media-lifecycle.md) | `src/octop_gateway/channels/feishu.py:748-781` |
| `FeishuDedupStore.already_seen` | `_is_duplicate` | [WF-01 入站主干](../../business/inbound-message-pipeline.md) | `src/octop_gateway/channels/feishu.py:642-669` |

## 3. 封装方法总清单

| 序号 | 方法 | 下游目标 | 读写 | 幂等/重试 | 定义锚点 |
|---|---|---|---|---|---|
| 1 | `_refresh_token` | `POST /auth/v3/tenant_access_token/internal` | 读 | 5400s 缓存，`asyncio.Lock` 串行 | `src/octop_gateway/channels/feishu.py:193-231` |
| 2 | `_send_message` | `POST /im/v1/messages?receive_id_type=...` | 写 | 无自动重试 | `src/octop_gateway/channels/feishu.py:840-884` |
| 3 | `_reply_message` | `POST /im/v1/messages/{message_id}/reply` | 写 | 线程内回复 | `src/octop_gateway/channels/feishu.py:812-838` |
| 4 | `_upload_image_to_feishu` | `POST /im/v1/images` | 写 | multipart | `src/octop_gateway/channels/feishu.py:902-931` |
| 5 | `_upload_file_to_feishu` | `POST /im/v1/files` | 写 | multipart | `src/octop_gateway/channels/feishu.py:933-972` |
| 6 | `_add_reaction` | `POST /im/v1/messages/{id}/reactions` | 写 | 异步火忘 | `src/octop_gateway/channels/feishu.py:1009-1040` |

## 4. 逐方法请求字典与响应解包

### 4.1 `_send_message` → `POST /im/v1/messages`

发往下游的字典（`src/octop_gateway/channels/feishu.py:861-865`）：

| 键 | 类型 | 必填 | 值来源与转换 | 行号 |
|---|---|---|---|---|
| `receive_id` | `str` | 是 | `subject.subject_id`（open_id / chat_id） | `src/octop_gateway/channels/feishu.py:862` |
| `msg_type` | `str` | 是 | `text` / `post` / `image` / `file`，由 `_deliver` 决定 | `src/octop_gateway/channels/feishu.py:863` |
| `content` | `str` | 是 | `json.dumps` 后的飞书消息体 | `src/octop_gateway/channels/feishu.py:864` |
| URL query `receive_id_type` | `str` | 是 | `_resolve_receive_id_type(to_handle, meta)` 推导 | `src/octop_gateway/channels/feishu.py:860`、`:1359-1395` |

返回解包：`data.get("code", -1) != 0` 记录错误并返回原 dict；`code == 0` 时 `note_outbound()`；网络异常返回 `{"code": -1, "msg": "http_error"}`（`src/octop_gateway/channels/feishu.py:867-884`）。

### 4.2 `_reply_message` → `POST /im/v1/messages/{message_id}/reply`

| 键 | 类型 | 固定值 / 来源 | 行号 |
|---|---|---|---|
| `msg_type` | `str` | 由调用方传入 | `src/octop_gateway/channels/feishu.py:818` |
| `content` | `str` | JSON 编码消息体 | `src/octop_gateway/channels/feishu.py:819` |
| `reply_in_thread` | `bool` | 固定 `True` | `src/octop_gateway/channels/feishu.py:820` |

返回解包：`data.get("code") == 0` 为成功，否则记 `msg`；异常兜底同上（`src/octop_gateway/channels/feishu.py:823-838`）。

### 4.3 媒体上传

图片表单字段 `image_type="message"`、文件字段 `image`，返回 `data.image_key`（`src/octop_gateway/channels/feishu.py:914-927`）；文件表单字段 `file_type`、`file_name`，文件字段 `file`，返回 `data.file_key`（`src/octop_gateway/channels/feishu.py:955-968`）。`file_type` 由 `_guess_feishu_file_type` 按扩展名/MIME 映射（`src/octop_gateway/channels/feishu.py:975-995`）。`fetch_remote_media` 仅对含 `open.feishu.cn` 或 `open-apis` 的 URL 附 Bearer 头（`src/octop_gateway/channels/feishu.py:890-900`）。

### 4.4 错误与降级翻译

| 条件 | 本仓行为 | 锚点 |
|---|---|---|
| `code != 0` | 记录 `code`/`msg`，返回原 dict，不抛异常 | `src/octop_gateway/channels/feishu.py:870-877` |
| `aiohttp.ClientError` / `TimeoutError` / JSON 解码失败 | 返回 `{"code": -1, "msg": "http_error"}` | `src/octop_gateway/channels/feishu.py:882-884` |
| 上传失败 | 抛 `RuntimeError("Feishu image upload failed: ...")` | `src/octop_gateway/channels/feishu.py:925-931` |
| 重复消息 / 陈旧消息 | `_drop_if_stale` 与 `_is_duplicate` 丢弃，不进 processor | `src/octop_gateway/channels/feishu.py:623-669` |

## 5. 共变耦合与修改清单

- 改 `_send_message` 字典：核对 `_deliver` 全部调用点（`src/octop_gateway/channels/feishu.py:782-811`）→ 更新 [字段映射表](../topology-and-mapping.md) → 跑 `tests/channels/test_feishu.py`。
- 改 token 刷新周期：同步 `_TOKEN_REFRESH_INTERVAL`（`src/octop_gateway/channels/feishu.py:53`）与 `tests/channels/test_feishu.py`。
- 改去重 TTL：同步 `src/octop_gateway/channels/feishu_dedup.py:19-44`（`OCTOP_FEISHU_DEDUP_DB`、`OCTOP_FEISHU_MAX_MSG_AGE_SECONDS`）与 [配置手册](../../contracts/configuration.md)。

限流与一次一槽规则见 [运行时基础设施](../../architecture/runtime-infrastructure.md)。

公共节流与字节解析入口位于 `src/octop_gateway/channel.py:364-393`、`:521-579`，飞书私有上传只在其之上扩展。
