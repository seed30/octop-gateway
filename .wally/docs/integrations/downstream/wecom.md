---
kind: downstream-contract
scope: wecom
status: draft
origin: generated
source_paths: [src/octop_gateway/channels/wecom.py, src/octop_gateway/channel.py, src/octop_gateway/push_routing.py]
symbols: [WeComChannel, WeComConfig, _send_text, _send_media, handle_inbound, _enrich_push_metadata]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: []
---

# 下游出向接口契约：企业微信（WeCom）

企业微信渠道用 `wecom-aibot-sdk` WebSocket 接收帧，出站按优先级依次尝试 `reply_stream`（同帧流式回复）、`response_url`（HTTP webhook）、`send_message`（主动推送）。它是唯一覆盖 `handle_inbound` 以实现首字超时占位的渠道。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点 |
|---|---|---|
| 封装文件 | `src/octop_gateway/channels/wecom.py` | `src/octop_gateway/channels/wecom.py:47-101` |
| 必填凭据 | `bot_id`、`secret`；可选 `ws_url` | `src/octop_gateway/channels/wecom.py:47-66` |
| 流式超时 | `_STREAM_REPLY_TIMEOUT = 10` 秒 | `src/octop_gateway/channels/wecom.py:43` |
| 默认约束 | `reply_timeout=10`、`send_rate_limit=(2,5)`、`timeout_strategy="placeholder"` | `src/octop_gateway/channels/wecom.py:101-110` |
| 推送回填 | `alias_subject_fields(meta, subject.subject_id, "chat_id")` | `src/octop_gateway/channels/wecom.py:153-156` |
| 成功判定 | `reply_stream` 无异常；`response_url` 返回 HTTP 200；`send_message` 无异常 | `src/octop_gateway/channels/wecom.py:169-229` |

## 2. 本仓上游调用方反查表

| 封装方法 | 上游调用方 | 所属业务流 | 调用点锚点 |
|---|---|---|---|
| `_send_text` | `_send_content`、`_deliver_event`、manager 推送 | [WF-03 流式投递](../../business/streaming-and-event-delivery.md)、[WF-04 主动推送](../../business/proactive-push.md) | `src/octop_gateway/channels/wecom.py:231-240` |
| `_send_media` | `_send_content` | [WF-05 媒体生命周期](../../business/media-lifecycle.md) | `src/octop_gateway/channels/wecom.py:241-299` |
| `handle_inbound` | `ChannelManager._worker_loop` | [WF-01 入站主干](../../business/inbound-message-pipeline.md) | `src/octop_gateway/manager.py:755-758` |
| `parse_inbound` | `_prepare_inbound` | [WF-01 入站主干](../../business/inbound-message-pipeline.md) | `src/octop_gateway/channel.py:787` |
| `_on_message` | SDK WS 回调线程 | [WF-01 入站主干](../../business/inbound-message-pipeline.md) | `src/octop_gateway/channels/wecom.py:684-711` |

## 3. 封装方法总清单

| 序号 | 方法 | 下游目标 | 读写 | 幂等/重试 | 定义锚点 |
|---|---|---|---|---|---|
| 1 | `reply_stream(ws_client, frame, stream_id, content, finish)` | SDK WS | 写 | 失败降级 `response_url` | `src/octop_gateway/channels/wecom.py:169-186` |
| 2 | `response_url POST` | HTTP webhook | 写 | 10 秒超时 | `src/octop_gateway/channels/wecom.py:187-205` |
| 3 | `send_message(chat_id, msg)` | SDK WS 主动发送 | 写 | 无 | `src/octop_gateway/channels/wecom.py:207-229` |
| 4 | `ws_client.upload_media(data, type, filename)` | SDK WS | 写 | 返回 `media_id` | `src/octop_gateway/channels/wecom.py:248-258` |
| 5 | `handle_inbound` | 流式首字超时占位 | 写 | `asyncio.wait` 而非 `wait_for` | `src/octop_gateway/channels/wecom.py:350-553` |

## 4. 逐方法请求字典与响应解包

### 4.1 `response_url` 文本字典

`payload = {"msgtype": "text", "text": {"content": text}}`，超时 `aiohttp.ClientTimeout(total=10)`；HTTP 200 记 debug，否则抛 `RuntimeError("WeCom response_url failed: HTTP {status}")`（`src/octop_gateway/channels/wecom.py:188-205`）。

### 4.2 主动 `send_message` 字典

`chat_id = meta.get("chat_id") or subject.subject_id`，缺失则抛 `RuntimeError`（`src/octop_gateway/channels/wecom.py:214-218`）；消息体固定 `{"msgtype": "markdown", "markdown": {"content": text}}`（`src/octop_gateway/channels/wecom.py:220-224`）。

### 4.3 媒体上传与投递

`_wecom_media_type_and_filename` 从 `ContentPart` 推导 `(media_type, filename)`（`src/octop_gateway/channels/wecom.py:276-299`）；`load_media_bytes` 取字节后调 `ws_client.upload_media(data, type=..., filename=...)`，返回 `media_id` 缺失即抛错（`src/octop_gateway/channels/wecom.py:248-258`）。`_persist_media` 覆盖实现处理平台媒体持久化（`src/octop_gateway/channels/wecom.py:300-349`）。

### 4.4 流式首字超时状态机

| 阶段 | 条件 | 行为 | 锚点 |
|---|---|---|---|
| 启动 | `handle_inbound` 覆盖实现 | 获取一个限流槽，进入 stream 循环 | `src/octop_gateway/channels/wecom.py:350-420` |
| 首字等待 | `timeout_strategy == "placeholder"` 且 `reply_timeout > 0` | 对首个 processor 事件做有界等待 | `src/octop_gateway/channels/wecom.py:421-470` |
| 超时 | 首字未到 | 用 `constraints.placeholder_text` 经 `reply_stream(finish=False)` 发占位，继续等待真实事件；不取消 processor | `src/octop_gateway/channels/wecom.py:471-510` |
| 收尾 | 真实事件到达 | 以 `finish=True` 发最终帧 | `src/octop_gateway/channels/wecom.py:511-553` |

`_frame` 与 `_ws_client` 是回合级元数据，主动推送时被 `strip_ephemeral_push_meta` 剥离（`src/octop_gateway/push_routing.py:8-27`）。

## 5. 共变耦合与修改清单

- 改出站优先级：核对 `_send_text` 三段降级链（`src/octop_gateway/channels/wecom.py:158-229`）→ 跑 `tests/channels/test_wecom.py`、`tests/channels/test_typing_indicator.py`。
- 改流式超时：同步 `_STREAM_REPLY_TIMEOUT`（`src/octop_gateway/channels/wecom.py:43`）与 `_default_constraints`（`:101-110`），同步 [流式事件流程](../../business/streaming-and-event-delivery.md)。
- 改推送键回填：同步 `_enrich_push_metadata`（`src/octop_gateway/channels/wecom.py:153-156`）与 [主动推送](../../business/proactive-push.md)。

其他渠道的限流默认值见 [运行时基础设施](../../architecture/runtime-infrastructure.md)。
