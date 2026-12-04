---
kind: component
scope: core-engine
status: draft
origin: generated
source_paths: [src/octop_gateway/channel.py, src/octop_gateway/manager.py, src/octop_gateway/models.py, src/octop_gateway/utils.py]
symbols: [BaseChannel, ChannelManager, handle_inbound, _prepare_inbound, _process_inbound, _deliver_event, _worker_loop]
upstream: [architecture/index.md, overview/system-architecture.md]
downstream: [runtime-infrastructure.md, channel-adapters.md, integrations/topology-and-mapping.md]
---

# 核心引擎：`BaseChannel` 与 `ChannelManager`

核心引擎承担两件事：`ChannelManager` 负责多渠道路由、队列、worker 与会话串行；`BaseChannel` 提供不可被适配器覆盖的入站模板与出站节流层。平台差异只允许出现在 `parse_inbound`、`_preprocess_inbound`、`_process_inbound` 与 `_send_*` 四个钩子中。

## 1. 组件定位与生命周期契约

| 契约项 | 精确值 / 规则 | 源码锚点 |
|---|---|---|
| 管理器入口 | `ChannelManager(channels=None, workers_per_channel=4, queue_maxsize=1000, media_backend=None, processor=None)` | `src/octop_gateway/manager.py:89-122` |
| 启动顺序 | 默认 `FileSystemMediaBackend("/")` → 下发后端 → 建队列与回调 → 逐渠道 `start()` → 拉 worker | `src/octop_gateway/manager.py:132-184` |
| 停机顺序 | 取消 worker 与 interrupt task → 逐渠道 `stop()` → 清 `_queues`/`_session_locks` | `src/octop_gateway/manager.py:186-217` |
| 渠道基类 | `BaseChannel.__init__` 生成 `uuid4().hex` 作为 `channel_id`，初始化 `_known_subjects`、`_rate_limiter`、`_group_context` | `src/octop_gateway/channel.py:220-261` |
| 抽象契约 | `start`、`stop`、`_send_text`、`_send_content`、`_send_media`、`parse_inbound` | `src/octop_gateway/channel.py:329-335`、`:452-500` |
| 渠道注册 | `add_channel` 校验类型/凭据 → `_build_config` → `_instantiate_channel` → `_register_channel` | `src/octop_gateway/manager.py:369-522`、`:633-680` |
| 动态移除 | `remove_channel` 仅取消该渠道 worker 前缀 `gateway-worker-<id>-` 的任务 | `src/octop_gateway/manager.py:682-699` |

## 2. 入站模板与出站分层

```text
[入站不可覆盖] handle_inbound (src/octop_gateway/channel.py:757)
  ├─ _prepare_inbound (:782) = parse_inbound → _preprocess_inbound → 群准入 → 主题追踪 → 媒体持久化 → group_context.prepare
  ├─ _process_inbound (:822) 默认缓冲策略，可覆盖（QQ 流、Xiaoyi A2A、Weixin 回合、WeCom 流式）
  └─ _finalize_inbound (:817) 成功时 mark_replied

[出站三层] (src/octop_gateway/channel.py:349-483)
  reply_text/reply_content/reply_media  → _acquire_rate_slot → _send_text/_send_content/_send_media
  push_text/push_message                → _acquire_rate_slot → resolve_push_subject → _send_*
  子类内部                               → 只能调兄弟 _send_*，禁止调 reply_*/push_*
```

`resolve_push_subject` 合并内存主题元数据、执行平台回填并剥离回合级字段（`src/octop_gateway/channel.py:397-416`）；`strip_ephemeral_push_meta` 移除 `msg_id`、`response_url`、`webhook_url` 等 15 个键（`src/octop_gateway/push_routing.py:8-27`、`:49-53`）。

## 3. 事件分发精确规则表

| 事件类型 | 缓冲/发送行为 | 超时守卫 | 源码锚点 |
|---|---|---|---|
| `DELTA` | 追加到 `delta_buffer`，不立即发送 | 不取消 | `src/octop_gateway/channel.py:870-874` |
| `THINKING` | 仅在 `show_thinking=True` 时经 `_on_thinking` 格式化发送 | 不取消 | `src/octop_gateway/channel.py:875-877`、`:1096-1106` |
| `THINKING_DELTA` | `show_thinking=True` 时追加到独立 `thinking_buffer` | 不取消 | `src/octop_gateway/channel.py:878-883` |
| `FLUSH` | 先清 `thinking_buffer` 再清 `delta_buffer`，各自独立发送 | 不取消 | `src/octop_gateway/channel.py:884-894` |
| `COMPLETED` | 清两个缓冲；置 `processing_succeeded=True` 并 `break` | `cancel()` | `src/octop_gateway/channel.py:895-911` |
| `MESSAGE` | 先清缓冲，再 `_deliver_event` 立即投递 | `cancel()` | `src/octop_gateway/channel.py:912-928` |
| `ERROR` | 先冲刷 `delta_buffer`，投递错误文本并 `break` | `cancel()` | `src/octop_gateway/channel.py:929-934` |
| `TYPING`/`TOOL_*` | 交 `_deliver_event` 分发；TOOL_* 受 `show_tool_hints` 约束 | 不取消 | `src/octop_gateway/channel.py:935-937`、`:1075-1081` |

`_clean_output` 处理旧版 `<think>` 纯文本：`show_thinking=True` 时套用 `thinking_template`，否则剥离完整与未闭合标签（`src/octop_gateway/channel.py:978-1034`）。`close_event_stream` 用 `asyncio.timeout(5.0)` 保护生产者清理（`src/octop_gateway/utils.py:22-42`）。

## 4. 并发、互斥与故障隔离

| 边界 | 机制 | 行为 |
|---|---|---|
| SDK 回调线程 | `set_enqueue_callback` + `call_soon_threadsafe` | 线程安全入队；队列满丢弃并记日志（`src/octop_gateway/manager.py:249-269`） |
| 同会话串行 | `_session_lock(channel_id, session_key)`，键前缀防跨账号碰撞 | 同一 `subject_id` 的消息不交错（`src/octop_gateway/manager.py:751-758`、`:766-769`） |
| 批处理 | `_drain_same_session` 最多 20 条；控制消息与不同会话重回队列 | 受 `should_batch_inbound` 约束（`src/octop_gateway/manager.py:771-811`、`src/octop_gateway/channel.py:1145-1155`） |
| 紧急控制 | `_interrupt_message_predicate` 命中后走 `_run_interrupt`，不等待会话锁 | 单条失败不终止中断 worker（`src/octop_gateway/manager.py:271-311`） |
| worker 异常 | `_worker_loop` 最外层 `except Exception` 记日志继续 | 畸形载荷不会停掉 worker（`src/octop_gateway/manager.py:762-764`） |
| processor 异常 | `_process_inbound` 冲刷残余 delta + 通用错误提示，`finally` 关闭事件流 | 不向终端泄露堆栈（`src/octop_gateway/channel.py:938-963`） |

## 5. 共变耦合与修改清单

- **改入站模板**：只改 `handle_inbound`/`_prepare_inbound`/`_finalize_inbound`（`src/octop_gateway/channel.py:757-820`），平台差异改 `_preprocess_inbound`；随后跑 `tests/test_channel.py`、`tests/channels/test_send_local_media.py`。
- **改事件分发**：同步 `MessageEventType` 枚举 (`src/octop_gateway/models.py:127-139`)、[流式事件流程](../business/streaming-and-event-delivery.md)、`tests/test_models.py`；QQ/Xiaoyi/Telegram 的覆盖实现需一并核对。
- **改会话锁或批处理**：同步 `get_debounce_key` (`src/octop_gateway/channel.py:1134-1143`)、`should_batch_inbound` (`:1145-1155`)、`tests/test_manager.py` 与 [群会话策略](../business/group-conversation-policy.md)。

字段级入出站映射见 [参数组装与字段映射](../integrations/topology-and-mapping.md)。
