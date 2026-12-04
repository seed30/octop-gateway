---
kind: panorama
scope: callchain-panorama
status: draft
origin: generated
source_paths: [src/octop_gateway/manager.py, src/octop_gateway/channel.py, src/octop_gateway/group_context.py, src/octop_gateway/channels/feishu.py, src/octop_gateway/channels/qq/channel.py, src/octop_gateway/push_routing.py]
symbols: [enqueue, _worker_loop, handle_inbound, _prepare_inbound, _process_inbound, _deliver_event, resolve_push_subject]
upstream: [INDEX.md]
downstream: [integrations/topology-and-mapping.md, contracts/error-codes.md]
---

# 主干调用链全景

本仓的主干链路有四条：入站事件链、出站事件链、主动推送链、凭据刷新链。静态 Grep 在 SDK 回调线程与队列投递处会断链，故在末尾显式给出桥接表。

## 1. 主干链路索引

| 链路 ID | 链路名称 | 模式 | 起点符号（`路径:行号`） | 终点落点 | 对应业务页 |
|---|---|---|---|---|---|
| `CC-01` | 入站事件归一化与处理 | 异步队列 + worker | `BaseChannel.enqueue` (`src/octop_gateway/channel.py:1173`) | 平台 `_send_*` / 下游 API | [WF-01](../business/inbound-message-pipeline.md) |
| `CC-02` | 出站事件投递 | 异步生成器消费 | `BaseChannel._process_inbound` (`src/octop_gateway/channel.py:822`) | `reply_text` / `reply_media` | [WF-03](../business/streaming-and-event-delivery.md) |
| `CC-03` | 主动推送与广播 | 同步 API | `ChannelManager.push_text` (`src/octop_gateway/manager.py:317`) | 平台 `_send_text` | [WF-04](../business/proactive-push.md) |
| `CC-04` | 凭据刷新与 QQ 401 重试 | 同步带锁 | `QQChannel._ensure_access_token` (`src/octop_gateway/channels/qq/channel.py:1646`) | `QQBot {access_token}` 请求头 | [WF-07](../business/credential-binding.md) |

## 2. 符号级条件调用树

### `CC-01`：入站事件归一化与处理

```text
[SDK 回调线程] channel.enqueue(raw) -> src/octop_gateway/channel.py:1173
  └─ manager.enqueue(channel_id, payload) -> src/octop_gateway/manager.py:249
       ├─ [无 loop] queue.put_nowait；QueueFull -> 记日志丢弃 (:266-269)
       └─ [有 loop] call_soon_threadsafe(_put_to_queue) (:263)
            ├─ [interrupt_message_predicate 命中] _run_interrupt (:283-290) -> handle_inbound(message)
            └─ [默认] queue.put_nowait (:294)
                 └─ worker: _worker_loop (:710)
                      ├─ parse_inbound + group_context_manager.accepts (:727-730)
                      ├─ [control 且可批] _drain_same_session 最多 20 条 (:733-737, :771-811)
                      ├─ merge_inbound -> merged (:740)
                      ├─ [可选] on_pre_lock 钩子 (:744-749)
                      └─ async with _session_lock (:755) -> handle_inbound(merged) (:758)
                           ├─ _prepare_inbound (:782)
                           │    ├─ parse_inbound (:787)
                           │    ├─ _preprocess_inbound 平台解密 (:788)
                           │    ├─ [群策略拒绝] return None (:789-790)
                           │    ├─ _track_subject (:795)
                           │    ├─ [需持久化] _persist_media (:799-800)
                           │    └─ group_context.prepare -> None 表示被动消息 (:802-805)
                           ├─ _process_inbound (:822)
                           └─ _finalize_inbound -> mark_replied (:817-820)
```

### `CC-02`：出站事件投递

```text
processor(message) -> AsyncIterator[MessageEvent] -> src/octop_gateway/channel.py:868
  ├─ DELTA -> delta_buffer 累积 (:870-874)
  ├─ THINKING -> _on_thinking -> show_thinking 时格式化发送 (:875-877, :1096-1106)
  ├─ THINKING_DELTA -> thinking_buffer（仅 show_thinking） (:878-883)
  ├─ FLUSH -> 分别清空 thinking/delta 缓冲并发送 (:884-894)
  ├─ COMPLETED -> cancel timeout -> flush thinking -> flush delta -> succeeded=True -> break (:895-911)
  ├─ MESSAGE -> cancel timeout -> flush 缓冲 -> _deliver_event (:912-928)
  ├─ ERROR -> flush delta -> _deliver_event -> break (:929-934)
  └─ TYPING/TOOL_START/TOOL_END -> _deliver_event (:935-937)
       └─ _deliver_event (:1043)
            ├─ ERROR -> _rate_limited_send(error_text) (:1066-1069)
            ├─ TOOL_START/END -> _on_tool_start/_on_tool_end (:1075-1081)
            └─ MESSAGE -> extract_text -> _rate_limited_send；extract_media -> reply_media (:1087-1094)
                 └─ _rate_limited_send -> _clean_output -> reply_text (:965-976)
```

### `CC-03`：主动推送与广播

```text
manager.push_text(channel_id, subject, text) -> src/octop_gateway/manager.py:317
  └─ channel.push_text(subject, text) -> src/octop_gateway/channel.py:440
       ├─ _acquire_rate_slot (:446)
       ├─ resolve_push_subject (:447)
       │    ├─ 合并 _known_subjects 的 metadata (:403-406)
       │    ├─ _enrich_push_metadata 平台回填 (:407)
       │    └─ strip_ephemeral_push_meta 剥离回合键 (:408)
       └─ _send_text(resolved, text) (:448)
manager.push_to_all -> 逐 subject push_text，单目标失败继续 (:828-838)
```

### `CC-04`：QQ 凭据刷新与 401 重试

```text
_qq_post(url, payload) -> src/octop_gateway/channels/qq/channel.py:1627
  ├─ _fresh_auth_headers -> _ensure_access_token (:1602-1605)
  │    └─ [token 陈旧] POST https://bots.qq.com/app/getAppAccessToken (:1661-1677)
  ├─ 第一次 POST (:1637)
  └─ [401 且错误体含 40011027/11244/accesstoken] -> _invalidate_access_token -> 重新取 token -> 重试 (:1638-1643)
```

## 3. 跨线程 / 队列 / 子进程 / 协议桥接表

| 投递方符号（`路径:行号`） | 桥接机制 | 实际接收执行入口（`路径:行号`） | 载荷结构 |
|---|---|---|---|
| `BaseChannel.enqueue` (`src/octop_gateway/channel.py:1173`) | `call_soon_threadsafe` | `ChannelManager._put_to_queue` (`src/octop_gateway/manager.py:271`) | 平台原生 payload |
| `ChannelManager.enqueue` (`src/octop_gateway/manager.py:249`) | `asyncio.Queue` | `_worker_loop` (`src/octop_gateway/manager.py:710`) | 原生 payload 或 `InboundMessage` |
| `FeishuChannel._on_message_event` (`src/octop_gateway/channels/feishu.py:502`) | lark-oapi 线程 → `enqueue` | 同上 | Lark 事件 dict |
| `WeComChannel._on_message` (`src/octop_gateway/channels/wecom.py:684`) | SDK WS 线程 → `enqueue` | 同上 | 帧 dict |
| `DiscordChannel.on_message` (`src/octop_gateway/channels/discord.py:226`) | discord.py 事件循环 → `enqueue` | 同上 | `discord.Message` |
| `MQTTChannel._on_message` (`src/octop_gateway/channels/mqtt.py:198`) | paho 网络线程 → `enqueue` | 同上 | 自组 native dict |
| `XiaoyiChannel._handle_a2a_request` (`src/octop_gateway/channels/xiaoyi/channel.py:370`) | WS 接收循环 → `enqueue` | 同上 | A2A JSON-RPC dict |
| `QQChannel._handle_dispatch` (`src/octop_gateway/channels/qq/channel.py:1377`) | Gateway WS → `enqueue` | 同上 | OP_DISPATCH 事件 |

## 4. 共变耦合与修改清单

1. 改线程桥接点：同步 `BaseChannel.enqueue`（`src/octop_gateway/channel.py:1173-1178`）与 `ChannelManager._put_to_queue`（`src/octop_gateway/manager.py:271-296`），跑 `tests/test_manager.py`。
2. 改 worker 或批处理：同步 `_worker_loop`/`_drain_same_session`（`src/octop_gateway/manager.py:710-811`）、`get_debounce_key`/`should_batch_inbound`（`src/octop_gateway/channel.py:1134-1155`）与 [群会话策略](../business/group-conversation-policy.md)。
3. 改出站事件分发：同步 `_deliver_event`（`src/octop_gateway/channel.py:1043-1094`）与 [流式事件与投递](../business/streaming-and-event-delivery.md)。
4. 改 401 重试条件：同步 `_is_access_token_error`（`src/octop_gateway/channels/qq/channel.py:1612-1617`）与 [QQ 下游契约](../integrations/downstream/qq.md)。

字段级映射见 [参数组装与字段映射](../integrations/topology-and-mapping.md)，异常翻译见 [错误码字典](../contracts/error-codes.md)。

群策略与推送元数据的权威实现分别位于 `src/octop_gateway/group_context.py:224`（`GroupContextManager`）与 `src/octop_gateway/push_routing.py:49`（`strip_ephemeral_push_meta`），改桥接判定须同步 [群会话策略](../business/group-conversation-policy.md) 与 [主动推送](../business/proactive-push.md)。
