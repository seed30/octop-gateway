---
kind: workflow
scope: WF-04
status: draft
origin: generated
source_paths: [src/octop_gateway/manager.py, src/octop_gateway/channel.py, src/octop_gateway/push_routing.py, src/octop_gateway/models.py]
symbols: [push_text, push_content, push_to_all, run_in_session, resolve_push_subject, strip_ephemeral_push_meta]
upstream: [business/index.md, contracts/api-reference.md]
downstream: [integrations/downstream/weixin.md, integrations/downstream/wecom.md, integrations/downstream/qq.md]
---

# `WF-04` · 主动推送与广播

主动推送由宿主发起（定时通知、Webhook、管理后台），无入站上下文。`ChannelSubject` 可能只有 `subject_id`，因此必须先经 `resolve_push_subject` 合并内存路由状态、平台回填并剥离回合级元数据，再走与普通回复相同的限流与 `_send_*` 路径。

## 1. 符号级执行调用树

```text
宿主 -> manager.push_text(channel_id, subject, text) -> src/octop_gateway/manager.py:317
  ├─ 渠道不存在 -> ValueError("Channel not found: ...") (:324-326)
  └─ channel.push_text(subject, text) -> src/octop_gateway/channel.py:440
       ├─ _acquire_rate_slot (:446)
       ├─ resolve_push_subject (:447)
       │    ├─ meta = dict(subject.metadata) (:403)
       │    ├─ 合并 _known_subjects[subject_id].metadata (:404-406)
       │    ├─ _enrich_push_metadata 平台回填 (:407)
       │    ├─ strip_ephemeral_push_meta 剥离回合键 (:408)
       │    └─ 组装新 ChannelSubject（chat_type/first_seen/last_seen） (:409-416)
       └─ _send_text(resolved, text) (:448)
manager.push_content -> channel.push_message -> _acquire_rate_slot -> resolve -> _send_content (:329-339, :422-438)
manager.push_to_all -> 逐 subject push_text；单目标失败记 warning 继续 (:828-838)
manager.run_in_session(channel_id, session_key, operation) -> _session_lock (:341-359)
```

## 2. 元数据剥离与回填规则表

| 规则 | 精确内容 | 源码锚点 |
|---|---|---|
| 回合级键（16 个） | `msg_id`、`msg_idx`、`ref_msg_idx`、`reply_to_bot`、`reply_quote_text`、`reply_to_sender_id`、`message_id`、`source_message_id`、`reply_to_message_id`、`reply_to_text`、`reply_to_is_own_bot`、`_frame`、`_ws_client`、`response_url`、`context_token`、`webhook_url` | `src/octop_gateway/push_routing.py:8-27`、`:49-53` |
| 路由回填 | `alias_subject_fields(meta, subject_id, *field_names)` 用 `setdefault` 补缺键 | `src/octop_gateway/push_routing.py:30-40` |
| iLink 持久 token | 回合键 `context_token` 剥离；cron 从会话行读 `weixin_context_token` | `src/octop_gateway/push_routing.py:43-46` |
| WeCom 回填 | `chat_id` 从 `subject_id` 补 | `src/octop_gateway/channels/wecom.py:153-156` |
| 飞书回填 | `_enrich_push_metadata` 平台特化 | `src/octop_gateway/channels/feishu.py:682-690` |
| QQ 回填 | `_enrich_push_metadata` 平台特化 | `src/octop_gateway/channels/qq/channel.py:444-455` |

## 3. 状态机与幂等边界

```mermaid
stateDiagram-v2
    [*] --> SparseSubject: 宿主只给 subject_id
    SparseSubject --> Resolved: 合并已知主题 + 回填 + 剥离
    Resolved --> SlotAcquired: _acquire_rate_slot
    SlotAcquired --> Sent: _send_text / _send_content
    SlotAcquired --> Throttled: 滑动窗口等待
    Throttled --> Sent
    Sent --> [*]
```

- **不可违反**：`push_*` 与 `reply_*` 共用同一个 `_rate_limiter`，主动突发不能绕过节流（`src/octop_gateway/channel.py:430-438`）。
- **不可违反**：子类内部仍只能调兄弟 `_send_*`，不得调 `reply_text`，否则一次推送获取两个槽（`src/octop_gateway/channel.py:458-467`）。
- `run_in_session` 用于宿主带外动作（如定时轮次）与入站共享会话锁，`session_key` 去空后不可为空（`src/octop_gateway/manager.py:341-359`）。

## 4. 故障与降级

| 场景 | 检测 | 行为 |
|---|---|---|
| 渠道 ID 不存在 | `self._channels.get(channel_id)` 为 `None` | `ValueError("Channel not found")` |
| 广播单目标失败 | `push_text` 抛异常 | `logging.warning` 继续其他目标，不中断广播 |
| 推送缺路由字段 | WeCom 无 `chat_id`/`subject_id` | `RuntimeError("WeComChannel: no chat_id ...")` |
| 回合元数据残留 | `resolve_push_subject` 未剥离 `_frame` 等 | 可能误走被动回复通道；由 `strip_ephemeral_push_meta` 兜底 |
| 队列/会话冲突 | 带外动作与入站并发 | 用 `run_in_session` 显式共享锁 |

## 5. 共变耦合与修改清单

1. 改剥离键集合：`src/octop_gateway/push_routing.py:8-53` → 同步 `resolve_push_subject`（`src/octop_gateway/channel.py:397-416`）→ 跑 `tests/test_push_routing.py`。
2. 改平台回填：逐个 `_enrich_push_metadata`（飞书 `:682-690`、QQ `:444-455`、WeCom `:153-156`）→ 跑 `tests/channels/test_send_local_media.py`。
3. 改 manager 推送签名：同步 `push_text`/`push_content`/`push_to_all`/`run_in_session`（`src/octop_gateway/manager.py:317-359`、`:828-838`）与 [API 参考](../contracts/api-reference.md)。
4. 改广播容错：同步 `tests/test_manager.py` 中的多目标场景。

平台侧推送实现见 [企业微信](../integrations/downstream/wecom.md) 与 [微信 iLink](../integrations/downstream/weixin.md)。

推送目标的路由字段定义于 `src/octop_gateway/models.py:313-334`（`ChannelSubject`），改字段须同步 `resolve_push_subject`。
