---
kind: panorama
scope: business-architecture
status: draft
origin: generated
source_paths: [src/octop_gateway/manager.py, src/octop_gateway/channel.py, src/octop_gateway/group_context.py, src/octop_gateway/push_routing.py, src/octop_gateway/channels/__init__.py]
symbols: [ChannelManager, GroupContextManager, MessageProcessor, register_channel_kind]
upstream: [INDEX.md]
downstream: [business/index.md, business/domain-models/index.md]
---

# 业务架构全景

本仓面向三类触发角色：终端用户通过 IM 平台发消息、宿主 Agent 通过 `MessageProcessor` 处理统一消息、运维/定时任务通过主动推送 API 发包。业务闭环是「平台原生事件 → 归一化 → 群准入与批处理 → Agent 处理 → 流式事件合并 → 平台投递」，全程不持久化会话线程，只保留短期群上下文与媒体字节。

## 1. 角色触发源与业务域拓扑

```mermaid
graph LR
    subgraph actors ["触发源 (Actors & Triggers)"]
        User["IM 用户 / 群成员"]
        Host["宿主 Agent (MessageProcessor)"]
        Timer["Cron / Webhook / 管理后台"]
    end
    subgraph domains ["业务能力域"]
        D1["DOM-01 入站归一化与调度"]
        D2["DOM-02 群策略与权限"]
        D3["DOM-03 出站投递与节流"]
        D4["DOM-04 媒体与凭据"]
    end
    subgraph comps ["支撑组件与下游"]
        Mgr["ChannelManager"]
        Ch["BaseChannel + 10 适配器"]
        MW["MediaBackend"]
    end

    User --> D1
    Host --> D3
    Timer --> D3
    D1 --> D2 --> Mgr
    Mgr --> Ch
    D3 --> Ch
    D4 --> MW
```

## 2. 业务域边界与能力矩阵

| 业务域标识 | 名称 | 核心职责 | 核心状态实体 | 归属代码模块 | 准入/配额约束 | 关联业务清单 |
|---|---|---|---|---|---|---|
| `DOM-01` | 入站归一化与调度 | 平台载荷解析、队列批处理、会话串行、去重与陈旧丢弃 | `InboundMessage`、`ChannelSubject` | `src/octop_gateway/manager.py:710-811`、`src/octop_gateway/channel.py:757-815` | 同会话串行；`max_drain=20`；队列 `maxsize=1000` | [业务总表](../business/index.md) |
| `DOM-02` | 群策略与权限 | 可见性/激活分离、owner 命令与工具限制、被动上下文缓冲 | `GroupContext`、`GroupContextPolicy` | `src/octop_gateway/group_context.py:224-441` | `history_limit=10`、`ttl=300s`；非 owner 命令静默丢弃 | [群会话策略](../business/group-conversation-policy.md) |
| `DOM-03` | 出站投递与节流 | 事件类型分发、DELTA 合并、占位超时、typing 保活、推送路由 | `MessageEvent`、`ChannelSubject` | `src/octop_gateway/channel.py:822-1128` | 每次用户可见消息恰好一个限流槽；`timeout*0.8` 触发占位 | [流式事件与投递](../business/streaming-and-event-delivery.md) |
| `DOM-04` | 媒体与凭据 | 入站媒体自动持久化、出站字节解析与平台上传、token 刷新与 QR 绑定 | `ContentPart`、`MediaBackend` | `src/octop_gateway/channel.py:506-680`、`src/octop_gateway/channels/qq/login_qr.py:60-171` | 三类字节源优先级；`local_path` 缺后端直接抛错 | [媒体生命周期](../business/media-lifecycle.md)、[凭据绑定](../business/credential-binding.md) |

## 3. 全量业务流程主索引（`WF-*`）

> 活跃度基于最近 500 条提交（本仓仅 2 条，最近为 `chore(wally-init)`，前一为 `release/1.0.4`），故以静态入度与高危程度为主标注。

| 流程 ID | 流程名称 | 活跃度 | 触发入口 | 串联组件与下游 | 关键状态迁移 | 流程专页 |
|---|---|---|---|---|---|---|
| `WF-01` | 入站消息主干 | 🏛️ 稳定基石 | 平台 SDK 回调 → `enqueue` (`src/octop_gateway/channel.py:1173`) | SDK → Queue → worker → `handle_inbound` → processor → `_send_*` | `raw → InboundMessage → MessageEvent` | [专页](../business/inbound-message-pipeline.md) |
| `WF-02` | 群会话策略 | ⚠️ 高危热点 | 入站群消息 (`src/octop_gateway/channel.py:789`) | `accepts → prepare → mark_replied` | `passive → triggered → replied` | [专页](../business/group-conversation-policy.md) |
| `WF-03` | 流式事件与投递 | ⚠️ 高危热点 | processor yield (`src/octop_gateway/channel.py:869`) | `DELTA/THINKING 缓冲 → FLUSH/COMPLETED → rate_limited_send` | `buffering → flushed → delivered` | [专页](../business/streaming-and-event-delivery.md) |
| `WF-04` | 主动推送与广播 | 🏛️ 稳定基石 | `manager.push_text` (`src/octop_gateway/manager.py:317`) | manager → `resolve_push_subject` → `_send_*` | `sparse subject → enriched → sent` | [专页](../business/proactive-push.md) |
| `WF-05` | 媒体生命周期 | 🏛️ 稳定基石 | 入站带 URL 内容 (`src/octop_gateway/channel.py:799`) | `fetch_remote_media → backend.save → load_media_bytes → 平台上传` | `url → local_path → platform_id` | [专页](../business/media-lifecycle.md) |
| `WF-06` | 渠道生命周期与插件注册 | 🏛️ 稳定基石 | `add_channel` (`src/octop_gateway/manager.py:369`)、`register_channel_kind` (`src/octop_gateway/channels/__init__.py:137`) | config → instantiate → register → start → workers | `unregistered → running → stopped` | [专页](../business/channel-lifecycle.md) |
| `WF-07` | 凭据绑定与令牌刷新 | ⚠️ 高危热点 | QQ QR (`src/octop_gateway/channels/qq/login_qr.py:76`)、Weixin QR (`src/octop_gateway/channels/weixin/login_qr.py:117`) | QR → poll → credentials → config；token refresh | `pending → connected / expired` | [专页](../business/credential-binding.md) |

## 4. 全局业务不变量（不可破坏的业务红线）

1. **一消息一限流槽**：`reply_*`/`push_*` 各获取一次，子类内部只能调 `_send_*`；重复获取会双重节流甚至自锁 —— 守卫：`src/octop_gateway/channel.py:364-393`、`:422-448`。
2. **群作者与回复目标分离**：`channel_subject.subject_id` 是群会话 ID，作者只在 `metadata.sender_id`；误用会把群聊拆成多个线程 —— 守卫：`src/octop_gateway/models.py:168-175`、`src/octop_gateway/channel.py:718-751`。
3. **非 owner 命令前置拦截**：在宿主回调、媒体下载、processor 调用之前执行，且 `group_context.enabled=false` 时仍生效 —— 守卫：`src/octop_gateway/group_context.py:244-252`、`src/octop_gateway/channel.py:789-791`。
4. **字节源解析单一入口**：出站一律经 `load_media_bytes`，`data → local_path → url`；`local_path` 无后端直接抛 `RuntimeError`，不静默回退 —— 守卫：`src/octop_gateway/channel.py:521-579`。
5. **ERROR 为终态且必须显式关闭生产者**：消费端遇 `ERROR` 立即 `break`，`finally` 调 `close_event_stream`，5 秒超时保护 —— 守卫：`src/octop_gateway/channel.py:929-934`、`:955-963`、`src/octop_gateway/utils.py:25-42`。
6. **凭据不明文落库/回显**：`ChannelCredentialsError` 只携带结构化 `kind`/`missing`；QQ 解密密钥仅存内存 —— 守卫：`src/octop_gateway/channel.py:159-169`、`src/octop_gateway/channels/qq/login_qr.py:121-140`。

完整字段与状态字典见 [核心领域与数据模型](../business/domain-models/index.md) 与 [领域术语映射](../overview/glossary.md)。

主动推送的元数据剥离由 `src/octop_gateway/push_routing.py:8-53` 实现，改推送语义须同步该模块与 [主动推送](../business/proactive-push.md)。
