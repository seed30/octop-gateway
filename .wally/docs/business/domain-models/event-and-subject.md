---
kind: domain-model
scope: event-and-subject
status: draft
origin: generated
source_paths: [src/octop_gateway/models.py, src/octop_gateway/channel.py, src/octop_gateway/group_context.py, src/octop_gateway/push_routing.py]
symbols: [MessageEvent, MessageEventType, ChannelSubject, GroupContext, GroupContextMessage]
upstream: [business/domain-models/index.md, overview/glossary.md]
downstream: [business/streaming-and-event-delivery.md, business/proactive-push.md]
---

# 出站事件、路由句柄与群上下文模型

`MessageEvent` 是 processor 产出的事件载体；`ChannelSubject` 是出站统一路由句柄；`GroupContext` 是附加在触发消息上的短期群聊背景。三者共同决定「发什么、发给谁、带哪些上下文」。

## 1. `MessageEvent` 与十类事件

| 字段 | 类型 | 默认值 | 含义 | 锚点 |
|---|---|---|---|---|
| `type` | `MessageEventType` | `MESSAGE` | 事件类型 | `src/octop_gateway/models.py:207` |
| `content` | `list[ContentPart]` | `[]` | 内容块列表 | `src/octop_gateway/models.py:208` |
| `metadata` | `dict[str, Any]` | `{}` | 工具名等附加信息 | `src/octop_gateway/models.py:209` |
| `error` | `str \| None` | `None` | ERROR 事件的错误文本 | `src/octop_gateway/models.py:210` |

| 事件类型字面量 | 语义 | 工厂方法 | 锚点 |
|---|---|---|---|
| `message` | 完整消息，立即发送 | `MessageEvent.text` | `src/octop_gateway/models.py:130`、`:212-219` |
| `delta` | 流式文本分片，累积到 COMPLETED | `MessageEvent.delta` | `src/octop_gateway/models.py:131`、`:221-233` |
| `thinking` | 完整思考块 | `MessageEvent.thinking` | `src/octop_gateway/models.py:132`、`:255-266` |
| `thinking_delta` | 流式思考分片 | `MessageEvent.thinking_delta` | `src/octop_gateway/models.py:133`、`:268-279` |
| `flush` | 立即冲刷当前缓冲并开新消息 | `MessageEvent.flush` | `src/octop_gateway/models.py:134`、`:240-253` |
| `typing` | 输入中指示 | `MessageEvent.typing` | `src/octop_gateway/models.py:135`、`:235-238` |
| `tool_start` | 工具调用开始 | `MessageEvent.tool_start` | `src/octop_gateway/models.py:136`、`:281-287` |
| `tool_end` | 工具调用结束 | `MessageEvent.tool_end` | `src/octop_gateway/models.py:137`、`:289-295` |
| `error` | 失败终态 | `MessageEvent.error_event` | `src/octop_gateway/models.py:138`、`:302-305` |
| `completed` | 响应流结束 | `MessageEvent.completed` | `src/octop_gateway/models.py:139`、`:297-300` |

## 2. `ChannelSubject` 路由句柄

| 字段 | 类型 | 含义 | 锚点 |
|---|---|---|---|
| `subject_id` | `str` | 用户 openid / 群会话 ID / 设备 client_id，出站唯一定位键 | `src/octop_gateway/models.py:329` |
| `first_seen` / `last_seen` | `float \| None` | 首次/最近交互时间 | `src/octop_gateway/models.py:330-331` |
| `display_name` | `str` | 展示名 | `src/octop_gateway/models.py:332` |
| `chat_type` | `str` | `direct`/`group` 等 | `src/octop_gateway/models.py:333` |
| `metadata` | `dict[str, Any]` | 平台路由 extras（msg_id、webhook_url、chat_id 等） | `src/octop_gateway/models.py:334` |

`_track_subject` 在首次消息时注册、后续更新 `last_seen`/`metadata`（`src/octop_gateway/channel.py:718-751`）。`resolve_push_subject` 合并已知主题元数据、平台回填后剥离 16 个回合键，生成新 `ChannelSubject`（`src/octop_gateway/channel.py:397-416`、`src/octop_gateway/push_routing.py:8-53`）。`metadata` 每次入站都会被最新值覆盖，以保证出站总持最新路由上下文（`src/octop_gateway/models.py:320-326`）。

## 3. `GroupContext` 与短期缓冲

`GroupContextMessage` 字段：`message_id`、`sender_id`、`sender_name`、`text`、`content`、`timestamp`（`src/octop_gateway/models.py:147-155`）。`GroupContext` 字段：`conversation_id`、`visibility`、`activation`、`messages`、`capability_degraded`（`src/octop_gateway/models.py:158-165`）。

```mermaid
stateDiagram-v2
    [*] --> Passive: 群消息未触发
    Passive --> Buffered: history=recent 且非 mention_only
    Buffered --> Triggered: bot_mentioned 或 always
    Triggered --> Attached: 合并平台+本地上下文
    Attached --> Cleared: 回复成功且 clear_after_reply
    Buffered --> Expired: TTL 300s
    Expired --> [*]
```

`capability_degraded=True` 表示请求 `always` 激活但可见性不足，已安全降级为 `mention`（`src/octop_gateway/group_context.py:366-372`）。工具保护通过 `allowed_tools=[]` 表达，不改变 `GroupContext` 本身（`src/octop_gateway/group_context.py:310-315`）。

## 4. 不可混淆的边界

- `MessageEvent.content` 与 `InboundMessage.content` 使用同一 `ContentPart` 联合，但方向相反：前者是机器人产出，后者是平台输入（`src/octop_gateway/models.py:182`、`:208`）。
- `ERROR` 是终态：消费者立即停读并显式关闭生产者，清理 5 秒超时（`src/octop_gateway/utils.py:22-42`）；不能在 ERROR 之后依赖后续事件。
- `subject_id` 不是用户身份：群消息中作者只在 `metadata.sender_id`（`src/octop_gateway/models.py:168-175`）。
- `GroupContext` 不承载长期会话记忆，TTL 与回复后清理由 `GroupContextManager` 控制（`src/octop_gateway/group_context.py:379-390`）。

## 5. 共变耦合与修改清单

- 事件枚举/工厂变更：同步 `MessageEventType`（`src/octop_gateway/models.py:127-139`）、`_process_inbound` 分支（`src/octop_gateway/channel.py:869-937`）、[流式事件流程](../streaming-and-event-delivery.md) 与 `tests/test_models.py`。
- `ChannelSubject` 字段变更：同步 `_track_subject`、`resolve_push_subject`、各平台 `_enrich_push_metadata` 与 `tests/test_push_routing.py`。
- `GroupContext` 字段变更：同步 `prepare` 构造（`src/octop_gateway/group_context.py:340-346`）与 [群会话策略](../group-conversation-policy.md)。

字段映射见 [参数组装表](../../integrations/topology-and-mapping.md)。
