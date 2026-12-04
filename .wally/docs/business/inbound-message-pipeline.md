---
kind: workflow
scope: WF-01
status: draft
origin: generated
source_paths: [src/octop_gateway/channel.py, src/octop_gateway/manager.py, src/octop_gateway/models.py, src/octop_gateway/group_context.py]
symbols: [handle_inbound, _prepare_inbound, _worker_loop, _track_subject, enqueue]
upstream: [business/index.md, contracts/api-reference.md]
downstream: [integrations/downstream/feishu.md, integrations/downstream/qq.md, business/group-conversation-policy.md]
---

# `WF-01` · 入站消息主干流程

平台 SDK 回调产生原生载荷，经线程安全队列进入每渠道 worker，完成解析、群准入、主题追踪、媒体持久化与上下文准备后交给宿主 processor。执行形态为异步队列消费，产物是processor 消费的 `InboundMessage` 与最终平台投递。

## 1. 符号级端到端执行调用树

```text
[SDK 回调线程] channel.enqueue(raw) -> src/octop_gateway/channel.py:1173
  └─ manager.enqueue(channel_id, payload) -> src/octop_gateway/manager.py:249
       ├─ loop 未运行 -> queue.put_nowait；QueueFull 记日志丢弃 (:266-269)
       └─ call_soon_threadsafe(_put_to_queue) (:263)
            ├─ [interrupt 谓词命中] _run_interrupt -> handle_inbound (:283-290)
            └─ queue.put_nowait (:294)
                 └─ _worker_loop (:710)
                      ├─ payload 转 InboundMessage 并 group_manager.accepts (:727-730)
                      ├─ [非控制且可批] _drain_same_session 最多 20 条 (:733-737)
                      ├─ merge_inbound -> merged (:740)
                      ├─ [宿主钩子] on_pre_lock (:744-749)
                      └─ _session_lock(channel_id, session_key) -> handle_inbound (:755-758)
                           ├─ _prepare_inbound (:782)
                           │    ├─ parse_inbound (:787)
                           │    ├─ _preprocess_inbound (:788)
                           │    ├─ [群拒绝] return None (:789-790)
                           │    ├─ _track_subject (:795)
                           │    ├─ [有媒体且策略允许] _persist_media (:799-800)
                           │    └─ group_context.prepare → None 表示仅被动记录 (:802-805)
                           ├─ _process_inbound → processor (:822-869)
                           └─ _finalize_inbound → mark_replied (:817-820)
```

## 2. 分阶段精确规则表

| 阶段 | 负责函数 | 精确条件/阈值 | 命中行为 | 副作用 |
|---|---|---|---|---|
| 入队 | `ChannelManager.enqueue` (`src/octop_gateway/manager.py:249-269`) | `loop.is_running()` | 真则 `call_soon_threadsafe`，否则 `put_nowait` | 队列满丢消息并记 error |
| 中断分流 | `_put_to_queue` (`src/octop_gateway/manager.py:271-296`) | `interrupt_message_predicate(message)` | 真则建 `_run_interrupt` task 并 `return`，不进普通队列 | 绕过会话锁 |
| 会话键 | `BaseChannel.get_debounce_key` (`src/octop_gateway/channel.py:1134-1143`) | `channel_subject` 存在 | 取 `subject_id`，否则空串 | 决定串行与批处理粒度 |
| 批处理 | `_drain_same_session` (`src/octop_gateway/manager.py:771-811`) | `max_drain=20` 且同 session 且 `should_batch_inbound` | 合并；控制消息与异会话 `put_nowait` 回队 | 队列满时回队消息被丢弃并告警 |
| 主题追踪 | `_track_subject` (`src/octop_gateway/channel.py:718-751`) | `subject_id` 非空且非 `"unknown"` | 新建或更新 `_known_subjects`，触发 `_on_new_subject` | 内存注册表变更 |
| 媒体持久化 | `_prepare_inbound` (`src/octop_gateway/channel.py:799-800`) | `_media_backend` 存在且 `should_persist_media` | 下载并 `save`，回填 `local_path` | 后端字节写入 |
| 成功提交 | `_finalize_inbound` (`src/octop_gateway/channel.py:817-820`) | `processing_succeeded=True` | `mark_replied` 清空一次性被动上下文 | 群缓冲销毁 |

## 3. 状态机与关键不变量

```mermaid
stateDiagram-v2
    [*] --> Queued: enqueue
    Queued --> Parsed: worker.parse_inbound
    Parsed --> Dropped: accepts=false 或 stale/duplicate
    Parsed --> Prepared: prepare 返回 InboundMessage
    Parsed --> PassiveBuffered: prepare 返回 None
    PassiveBuffered --> Parsed: 后续触发消息合并上下文
    Prepared --> Processing: processor 消费
    Processing --> Replied: COMPLETED/MESSAGE 成功
    Processing --> Failed: ERROR 或异常
    Replied --> [*]: mark_replied
    Failed --> [*]: 无 mark_replied
```

- **不可违反**：`handle_inbound` 是共享模板，适配器不得整体覆盖；平台差异只能进 `_preprocess_inbound`/`_process_inbound`（`src/octop_gateway/channel.py:757-771`）。
- **不可违反**：同一 `session_key` 的消息必须串行，锁键带 `channel_id` 前缀（`src/octop_gateway/manager.py:766-769`）。

## 4. 幂等、并发与异常补偿

| 边界 | 检测条件 | 保护动作 |
|---|---|---|
| 重复消息 | 各渠道 `_is_duplicate`（如 `src/octop_gateway/channels/qq/channel.py:1416`） | LRU 命中直接丢弃 |
| 陈旧消息 | 飞书 `_drop_if_stale` (`src/octop_gateway/channels/feishu.py:623`) | 早于阈值直接丢弃 |
| 并发同会话 | `_session_locks` (`src/octop_gateway/manager.py:751-758`) | 串化处理 |
| processor 异常 | `_process_inbound` `except Exception` (`src/octop_gateway/channel.py:938-954`) | 冲刷 delta + 通用错误提示，关闭事件流 |
| worker 异常 | `_worker_loop` 最外层捕获 (`src/octop_gateway/manager.py:762-764`) | 记日志继续下一条 |
| 停机 | `stop()` 取消全部 worker (`src/octop_gateway/manager.py:186-204`) | 在途消息被取消，需宿主层持久化补偿 |

## 5. 共变耦合与修改清单

1. 入队与线程桥接：`src/octop_gateway/channel.py:1173-1178`、`src/octop_gateway/manager.py:249-296`。
2. worker 与会话锁：`src/octop_gateway/manager.py:710-811`，跑 `tests/test_manager.py`。
3. 模板与主题追踪：`src/octop_gateway/channel.py:757-820`、`:718-751`，跑 `tests/test_channel.py`、`tests/test_group_context.py`。
4. 平台解析：对应 `src/octop_gateway/channels/*` 的 `parse_inbound`，跑 `tests/channels/` 同名测试。
5. 字段字典同步：[字段映射](../integrations/topology-and-mapping.md) 与 [消息模型](domain-models/message-model.md)。

出站后续见 [流式事件与投递](streaming-and-event-delivery.md)。

消息类型的权威定义位于 `src/octop_gateway/models.py:168-201`（`InboundMessage`），改字段需同步全部解析入口。
