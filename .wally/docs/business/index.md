---
kind: panorama
scope: business-index
status: draft
origin: generated
source_paths: [src/octop_gateway/channel.py, src/octop_gateway/manager.py, src/octop_gateway/group_context.py, src/octop_gateway/models.py]
symbols: [handle_inbound, _process_inbound, _worker_loop, push_text, GroupContextManager]
upstream: [INDEX.md, overview/business-architecture.md]
downstream: [business/inbound-message-pipeline.md, business/group-conversation-policy.md, business/domain-models/index.md, contracts/api-reference.md]
---

# 业务流程总表（`WF-*`）与交叉索引

本仓七条业务流程覆盖从平台事件到 Agent 处理、再到平台投递与凭据绑定的全部闭环。各流程共享 `InboundMessage`/`MessageEvent` 数据模型与 `BaseChannel` 入站模板，差异集中在适配器钩子。

## 1. 全量流程主索引

| 流程 ID | 名称 | 触发入口（`路径:行号`） | 核心编排符号 | 关键状态迁移 | 专页 |
|---|---|---|---|---|---|
| `WF-01` | 入站消息主干 | SDK 回调 → `BaseChannel.enqueue` (`src/octop_gateway/channel.py:1173`) | `_worker_loop` → `handle_inbound` → `_prepare_inbound` | raw payload → `InboundMessage` → processor 消费 | [专页](inbound-message-pipeline.md) |
| `WF-02` | 群会话策略 | 入站群消息 (`src/octop_gateway/channel.py:789`) | `GroupContextManager.accepts/prepare/mark_replied` | passive → triggered → replied | [专页](group-conversation-policy.md) |
| `WF-03` | 流式事件与投递 | processor yield 事件 (`src/octop_gateway/channel.py:869`) | `_process_inbound` → `_deliver_event` → `_rate_limited_send` | buffering → flushed → delivered | [专页](streaming-and-event-delivery.md) |
| `WF-04` | 主动推送与广播 | `ChannelManager.push_text` (`src/octop_gateway/manager.py:317`) | `resolve_push_subject` → `_send_*` | sparse subject → enriched → sent | [专页](proactive-push.md) |
| `WF-05` | 媒体生命周期 | 入站带 URL 内容 (`src/octop_gateway/channel.py:799`) | `fetch_remote_media` → `backend.save` → `load_media_bytes` | url → local_path → platform_id | [专页](media-lifecycle.md) |
| `WF-06` | 渠道生命周期与插件注册 | `add_channel` (`src/octop_gateway/manager.py:369`) | `_build_config` → `_instantiate_channel` → `_register_channel` | unregistered → running → stopped | [专页](channel-lifecycle.md) |
| `WF-07` | 凭据绑定与令牌刷新 | QR 登录 (`src/octop_gateway/channels/qq/login_qr.py:76`) | `_sign_token` / `_ensure_access_token` | pending → connected / expired | [专页](credential-binding.md) |

## 2. 流程 ↔ 接口 ↔ 错误码交叉索引

| 流程 | 主要对外入口（见 [API 参考](../contracts/api-reference.md)） | 主要错误与降级（见 [错误码字典](../contracts/error-codes.md)） | 关联下游契约 |
|---|---|---|---|
| `WF-01` | `ChannelManager.add_channel`、`BaseChannel.handle_inbound` | `ChannelCredentialsError`、`QueueFull` 丢弃、worker 异常隔离 | 全部十个平台 |
| `WF-02` | `GroupContextConfig.from_dict` | 非 owner 静默丢弃、`capability_degraded` | QQ、Discord、飞书 |
| `WF-03` | `MessageEvent.*` 工厂方法 | `ERROR` 终态、`delivery_failed`、5 秒清理超时 | 全部平台 |
| `WF-04` | `push_text` / `push_content` / `push_to_all` / `run_in_session` | `Channel not found`、`session_key must not be empty` | 全部平台 |
| `WF-05` | `MediaBackend` 实现、`load_media_bytes` | `RuntimeError` 缺后端、`ValueError` 无字节源 | [媒体后端](../integrations/downstream/media-backend.md) |
| `WF-06` | `register_channel_kind`、`probe_channel` | 未知 kind、凭据缺失、重复 ID | 注册中心 |
| `WF-07` | `QQBotQRLogin`、`WeixinQRLogin` | 二维码过期、token 过期码 | QQ、微信 iLink、元宝 |

## 3. 领域模型导航

| 模型 | 作用 | 文档 |
|---|---|---|
| `InboundMessage` / `ContentPart` | 入站统一消息与五类内容块 | [消息模型](domain-models/message-model.md) |
| `MessageEvent` / `MessageEventType` | 出站十类事件与工厂方法 | [事件与主题模型](domain-models/event-and-subject.md) |
| `ChannelSubject` / `GroupContext` | 路由句柄与短期群上下文 | [事件与主题模型](domain-models/event-and-subject.md) |
| `ChannelConfig` / 各平台 Config / `ChannelConstraints` | 配置层级与运行时约束 | [配置模型](domain-models/config-model.md) |

## 4. 共变耦合与修改清单

- 任一流程改动前先确认其 `source_paths`，再用 `Read` 复核源码字面实现；`status: draft` 页面的行号仅为线索。
- 改 `InboundMessage` 必须同时核对 `WF-01/WF-02/WF-05` 与全部 `parse_inbound`（[字段映射](../integrations/topology-and-mapping.md)）。
- 改出站事件语义必须同步 `WF-03/WF-04` 与 [API 参考](../contracts/api-reference.md) 的工厂方法清单。

全流程术语见 [领域术语映射](../overview/glossary.md)，架构归属见 [业务架构全景](../overview/business-architecture.md)。

群策略与消息模型的权威定义分别为 `src/octop_gateway/group_context.py:224`（`GroupContextManager`）与 `src/octop_gateway/models.py:168`（`InboundMessage`），二者变更会波及全部业务流程。
