---
kind: integration
scope: integrations-overview
status: draft
origin: generated
source_paths: [src/octop_gateway/channel.py, src/octop_gateway/channels/__init__.py, src/octop_gateway/manager.py, src/octop_gateway/media.py]
symbols: [BUILTIN_CHANNELS, resolve_push_subject, load_media_bytes, add_channel]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [integrations/topology-and-mapping.md, integrations/downstream/feishu.md, integrations/downstream/media-backend.md]
---

# 上下游集成与调用拓扑总览

本仓的「上游」是宿主 Agent（提供 `MessageProcessor`）与十种 IM 平台的入站事件；「下游」是十个 IM 平台 API、本地媒体后端以及 SQLite 去重存储。所有出站请求都经 `BaseChannel` 的公共节流层后由平台适配器组装私有字典，核心层不感知下游协议。

## 1. 双向拓扑

```mermaid
graph TB
    subgraph upstream ["上游"]
        Host["宿主 Agent (MessageProcessor)"]
        IM["IM 平台入站事件"]
    end
    subgraph gateway ["网关核心"]
        Mgr["ChannelManager"]
        Core["BaseChannel 节流层"]
    end
    subgraph downstream ["下游系统"]
        F["飞书 REST/WS"]
        D["钉钉 OAPI/Stream"]
        Q["QQ Gateway/REST"]
        WX["企业微信 WS / iLink HTTP"]
        Y["元宝 WS + COS"]
        OT["Telegram / Discord / MQTT / 小艺"]
        Media["MediaBackend + SQLite 去重"]
    end

    Host --> Mgr
    IM --> Mgr --> Core
    Core --> F & D & Q & WX & Y & OT
    Core --> Media
```

## 2. 下游系统总表（每系统独立契约页）

| 下游目标 | 集成形态 | 本仓封装文件 | 关键请求组装符号（`路径:行号`） | 返回解包关键字段 | 契约页 |
|---|---|---|---|---|---|
| 飞书 Feishu | WS 长连接 + REST | `src/octop_gateway/channels/feishu.py` | `_send_message` (`src/octop_gateway/channels/feishu.py:840`)、`_upload_image_to_feishu` (`:902`) | `code`、`data.image_key`、`data.file_key` | [飞书](downstream/feishu.md) |
| 钉钉 DingTalk | Stream SDK + OpenAPI | `src/octop_gateway/channels/dingtalk.py` | `_send_via_openapi` (`src/octop_gateway/channels/dingtalk.py:378`)、`_send_via_webhook` (`:344`) | `accessToken`、`processQueryKey`、`requestId`、`errcode` | [钉钉](downstream/dingtalk.md) |
| QQ Bot | Gateway WS + REST + QR | `src/octop_gateway/channels/qq/channel.py`、`src/octop_gateway/channels/qq/login_qr.py` | `_send_message` (`src/octop_gateway/channels/qq/channel.py:1485`)、`_ensure_access_token` (`:1646`) | `access_token`、`expires_in`、`msg_seq` | [QQ](downstream/qq.md) |
| 企业微信 WeCom | aibot SDK WS + response_url | `src/octop_gateway/channels/wecom.py` | `_send_text` (`src/octop_gateway/channels/wecom.py:158`)、`_send_media` (`:241`) | `media_id`、SDK stream 回执 | [企业微信](downstream/wecom.md) |
| 微信 iLink | HTTP 长轮询 + CDN | `src/octop_gateway/channels/weixin/api.py`、`src/octop_gateway/channels/weixin/channel.py` | `send_items` (`src/octop_gateway/channels/weixin/api.py:162`)、`get_updates` (`:140`) | `ret`、`errcode`、`errmsg`、`context_token` | [微信 iLink](downstream/weixin.md) |
| 元宝 Yuanbao | 二进制 WS + REST + COS | `src/octop_gateway/channels/yuanbao/channel.py`、`src/octop_gateway/channels/yuanbao/protocol.py` | `_sign_token` (`src/octop_gateway/channels/yuanbao/channel.py:564`)、`_request` (`:648`) | `data.token`、`data.bot_id`、`code` | [元宝](downstream/yuanbao.md) |
| Telegram | python-telegram-bot + Bot API | `src/octop_gateway/channels/telegram/channel.py` | `_send_text` (`src/octop_gateway/channels/telegram/channel.py:533`)、`_send_rich_table` (`:577`) | `BadRequest`、`NetworkError`、API 返回对象 | [Telegram](downstream/telegram.md) |
| Discord | discord.py Gateway + REST | `src/octop_gateway/channels/discord.py` | `_send_text` (`src/octop_gateway/channels/discord.py:323`)、`fetch_remote_media` (`:367`) | `discord.Message`、附件 `url`/`content_type` | [Discord](downstream/discord.md) |
| 小艺 Xiaoyi | 华为 OpenClaw 主备 WS | `src/octop_gateway/channels/xiaoyi/channel.py` | `_handle_a2a_request` (`src/octop_gateway/channels/xiaoyi/channel.py:370`)、`_build_artifact_msg` (`:510`) | `result.kind`、`artifact.parts` | [小艺](downstream/xiaoyi.md) |
| MQTT Broker | paho-mqtt 发布/订阅 | `src/octop_gateway/channels/mqtt.py` | `_send_text` (`src/octop_gateway/channels/mqtt.py:235`)、`_on_message` (`:198`) | topic / payload 文本 | [MQTT](downstream/mqtt.md) |
| MediaBackend（本地存储） | 文件系统 / 自定义后端 | `src/octop_gateway/media.py` | `save` (`src/octop_gateway/media.py:60`)、`read` (`:65`) | 字节 + mime | [媒体后端](downstream/media-backend.md) |

## 3. 上游来源反查表

| 上游触发 | 入口符号（`路径:行号`） | 归一化产物 | 关联业务流 |
|---|---|---|---|
| 宿主 Agent | `MessageProcessor` (`src/octop_gateway/channel.py:53`) | `MessageEvent` 流 → `_deliver_event` | [流式事件与投递](../business/streaming-and-event-delivery.md) |
| 平台 SDK 回调线程 | `BaseChannel.enqueue` (`src/octop_gateway/channel.py:1173`) | 队列 payload → `InboundMessage` | [入站消息主干](../business/inbound-message-pipeline.md) |
| 宿主主动推送 | `ChannelManager.push_text` (`src/octop_gateway/manager.py:317`) | `ChannelSubject` → `_send_text` | [主动推送](../business/proactive-push.md) |
| 宿主动态注册渠道 | `register_channel_kind` (`src/octop_gateway/channels/__init__.py:137`) | `BUILTIN_CHANNELS` 条目 | [渠道生命周期](../business/channel-lifecycle.md) |

## 4. 共变耦合与修改清单

- 修改任一平台请求字典：先读对应 [下游契约页](downstream/feishu.md) 的第 2/4 节调用方反查，再改适配器专属封装，最后跑 `tests/channels/` 同名测试。
- 修改公共出站节流：`src/octop_gateway/channel.py:364-393` 与 `:422-448`，需同步所有下游契约页的「一次获取一个槽」说明。
- 修改媒体字节解析：`src/octop_gateway/channel.py:521-579`，需同步 [媒体后端契约](downstream/media-backend.md) 和 [媒体生命周期](../business/media-lifecycle.md)。

逐字段的入向 DTO → 转换器 → 下游字典键映射见 [参数组装与字段映射](topology-and-mapping.md)。
