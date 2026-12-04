---
kind: downstream-contract
scope: xiaoyi
status: draft
origin: generated
source_paths: [src/octop_gateway/channels/xiaoyi/channel.py, src/octop_gateway/channels/xiaoyi/auth.py, src/octop_gateway/channels/xiaoyi/constants.py]
symbols: [XiaoyiChannel, XiaoyiConfig, _XiaoyiConnection, _handle_a2a_request, _build_artifact_msg, generate_auth_headers]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: []
---

# 下游出向接口契约：小艺（Xiaoyi / 华为 OpenClaw）

小艺渠道通过主备两条 WebSocket 连接与华为 OpenClaw 通信，协议为 JSON-RPC 2.0 风格的 A2A（Agent-to-Agent）消息：入站 `message/parts`，出站 `artifact-update` 分片与最终消息。签名头由 AK/SK 生成。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点 |
|---|---|---|
| 封装文件 | `src/octop_gateway/channels/xiaoyi/channel.py` | `src/octop_gateway/channels/xiaoyi/channel.py:60-82` |
| 必填凭据 | `ak`、`sk`、`agent_id` | `src/octop_gateway/channels/xiaoyi/channel.py:79` |
| 主地址 | `wss://hag.cloud.huawei.com/openclaw/v1/ws/link` | `src/octop_gateway/channels/xiaoyi/constants.py:5` |
| 备地址 | `wss://116.63.174.231/openclaw/v1/ws/link` | `src/octop_gateway/channels/xiaoyi/constants.py:6` |
| 心跳与重连 | 心跳 30 秒；退避 `[1,2,5,10,30,60]`；最多 50 次 | `src/octop_gateway/channels/xiaoyi/constants.py:8-11` |
| 文本分片 | `TEXT_CHUNK_LIMIT = 4000` | `src/octop_gateway/channels/xiaoyi/constants.py:12` |
| 鉴权头 | `generate_auth_headers(ak, sk, agent_id)` | `src/octop_gateway/channels/xiaoyi/auth.py:17-26` |
| 去重 | 1000 条 LRU | `src/octop_gateway/channels/xiaoyi/channel.py:413-421` |

## 2. 本仓上游调用方反查表

| 封装方法 | 上游调用方 | 所属业务流 | 调用点锚点 |
|---|---|---|---|
| `_handle_a2a_request` | `_handle_incoming_message` | [WF-01 入站主干](../../business/inbound-message-pipeline.md) | `src/octop_gateway/channels/xiaoyi/channel.py:337-369` |
| `_process_inbound` | `BaseChannel` 模板钩子 | [WF-03 流式投递](../../business/streaming-and-event-delivery.md) | `src/octop_gateway/channels/xiaoyi/channel.py:423-452` |
| `_deliver_a2a_event` | `_process_inbound` | [WF-03 流式投递](../../business/streaming-and-event-delivery.md) | `src/octop_gateway/channels/xiaoyi/channel.py:454-488` |
| `_send_to_session` | 所有 `_send_*_chunk` | 出站路由 | `src/octop_gateway/channels/xiaoyi/channel.py:496-508` |
| `_build_artifact_msg` | `_send_text_chunk`/`_send_reasoning_chunk`/`_send_media_artifact` | [WF-05 媒体生命周期](../../business/media-lifecycle.md) | `src/octop_gateway/channels/xiaoyi/channel.py:510-605` |

## 3. 封装方法总清单

| 序号 | 方法 | 下游目标 | 读写 | 幂等/重试 | 定义锚点 |
|---|---|---|---|---|---|
| 1 | `_XiaoyiConnection.connect` | 主/备 WS | 读 | 失败切备 | `src/octop_gateway/channels/xiaoyi/channel.py:109-130` |
| 2 | `_send_init_message` | WS 初始化 | 写 | 建连即发 | `src/octop_gateway/channels/xiaoyi/channel.py:152-161` |
| 3 | `_handle_a2a_request` | 入站 A2A task | 读 | msg_id 去重 | `src/octop_gateway/channels/xiaoyi/channel.py:370-411` |
| 4 | `_build_artifact_msg` | `artifact-update` 帧 | 写 | 追加分片 | `src/octop_gateway/channels/xiaoyi/channel.py:510-539` |
| 5 | `_send_final_message` | 终态消息 | 写 | `final=True` | `src/octop_gateway/channels/xiaoyi/channel.py:606-641` |

## 4. 逐方法请求字典与响应解包

### 4.1 入站 A2A 解包

`_handle_a2a_request` 取 `params.sessionId`（或 `sessionId`）、`params.id`（或 `id`）、`params.message.parts`（`src/octop_gateway/channels/xiaoyi/channel.py:371-383`）。part 的 `kind == "text"` 取 `text`；`kind == "file"` 取 `file.uri`、`file.name`、`file.mimeType`，按 MIME 前缀构造 `ImageContent` 或 `FileContent`（`:384-397`）。自组 native dict 键为 `session_id`、`task_id`、`message_id`、`content`，再 `enqueue`（`:405-411`）。

### 4.2 出站 artifact 帧字典

| 键 | 类型 | 值来源 | 行号 |
|---|---|---|---|
| `jsonrpc` | `str` | 固定 `"2.0"` | `src/octop_gateway/channels/xiaoyi/channel.py:521` |
| `id` | `str` | `message_id` | `src/octop_gateway/channels/xiaoyi/channel.py:522` |
| `result.taskId` | `str` | `task_id` | `src/octop_gateway/channels/xiaoyi/channel.py:524` |
| `result.kind` | `str` | 固定 `"artifact-update"` | `src/octop_gateway/channels/xiaoyi/channel.py:525` |
| `result.append` / `lastChunk` / `final` | `bool` | 分片语义 | `src/octop_gateway/channels/xiaoyi/channel.py:526-528` |
| `result.artifact.artifactId` | `str` | `artifact_<uuid4 hex[:16]>` | `src/octop_gateway/channels/xiaoyi/channel.py:519`、`:529` |
| `result.artifact.parts` | `list[dict]` | 文本或媒体部分 | `src/octop_gateway/channels/xiaoyi/channel.py:530` |

`_send_to_session` 按 `session_server_map` 选择主/备连接并互相回退（`src/octop_gateway/channels/xiaoyi/channel.py:496-508`）。

### 4.3 事件到 A2A 片段映射

`THINKING`/`THINKING_DELTA` 在 `show_thinking` 时走 `_send_reasoning_chunk`；`MESSAGE`/`DELTA`/`FLUSH` 走 `_send_text_chunk`；`TOOL_START`/`TOOL_END` 在 `show_tool_hints` 时插入提示文本；`ERROR` 发错误文本；`COMPLETED` 逐 part 发媒体 artifact 或文本并置终态（`src/octop_gateway/channels/xiaoyi/channel.py:454-488`）。异常路径固定回退 `An error occurred.`（`:442-445`）。

### 4.4 错误与降级翻译

| 条件 | 行为 | 锚点 |
|---|---|---|
| 连接失败 | 按 `RECONNECT_DELAYS` 退避，最多 50 次 | `src/octop_gateway/channels/xiaoyi/constants.py:9-11` |
| 无 session/part | `_handle_a2a_request` 直接返回，不投递 | `src/octop_gateway/channels/xiaoyi/channel.py:373-374`、`:402-403` |
| 无可用连接 | 记 warning，丢弃该帧 | `src/octop_gateway/channels/xiaoyi/channel.py:508` |
| processor 异常 | 发错误分片 + `final` 失败态 | `src/octop_gateway/channels/xiaoyi/channel.py:442-451` |

## 5. 共变耦合与修改清单

- 改 artifact 帧：同步 `_build_artifact_msg`（`src/octop_gateway/channels/xiaoyi/channel.py:510-539`）与 `tests/channels/test_xiaoyi.py`。
- 改主备地址：同步 `src/octop_gateway/channels/xiaoyi/constants.py:5-6` 与 `_IP_RE` 校验（`:47`）；不得硬编码内网地址到业务逻辑。
- 改签名头：同步 `src/octop_gateway/channels/xiaoyi/auth.py:11-26` 与 `tests/channels/test_xiaoyi.py`。

分片策略与限流见 [运行时基础设施](../../architecture/runtime-infrastructure.md)。
