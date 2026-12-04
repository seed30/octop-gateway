---
kind: component
scope: channel-adapters
status: draft
origin: generated
source_paths: [src/octop_gateway/channels/__init__.py, src/octop_gateway/channels/feishu.py, src/octop_gateway/channels/qq/channel.py, src/octop_gateway/channels/telegram/channel.py, src/octop_gateway/channels/weixin/channel.py, src/octop_gateway/channels/yuanbao/channel.py]
symbols: [BUILTIN_CHANNELS, ChannelKind, register_channel_kind, FeishuChannel, QQChannel, TelegramChannel, WeixinChannel, YuanbaoChannel]
upstream: [architecture/index.md, overview/system-architecture.md]
downstream: [integrations/index.md, integrations/topology-and-mapping.md]
---

# 渠道适配器：`BaseChannel` 的十种实现

适配器层唯一职责是把平台连接与原生载荷适配成核心层能消费的形状。`channels/__init__.py` 用 `_CHANNEL_MAP` + `_CLASS_NAMES` 延迟加载全部平台类，避免导入 `octop_gateway` 时拖入所有 SDK。

## 1. 适配器矩阵与传输机制

| 渠道 kind | 实现类与源码锚点 | 传输 / SDK | 入站钩子 | 出站媒体策略 | 专属下游契约 |
|---|---|---|---|---|---|
| `feishu` | `FeishuChannel` (`src/octop_gateway/channels/feishu.py:88`) | lark-oapi WS + REST (`src/octop_gateway/channels/feishu.py:47`) | `_on_message_event` (`:502`) | 原生 multipart 上传取 `image_key`/`file_key` | [飞书](../integrations/downstream/feishu.md) |
| `dingtalk` | `DingTalkChannel` (`src/octop_gateway/channels/dingtalk.py:67`) | dingtalk-stream + OpenAPI (`:34-35`) | `_handle_stream_message` (`:249`) | OAPI `media/upload` → `mediaId` | [钉钉](../integrations/downstream/dingtalk.md) |
| `qq` | `QQChannel` (`src/octop_gateway/channels/qq/channel.py:266`) | `websockets` Gateway + REST (`:158-193`) | `_handle_dispatch` (`:1377`) | C2C/group 两步上传；guild 仅公网 URL | [QQ](../integrations/downstream/qq.md) |
| `wecom` | `WeComChannel` (`src/octop_gateway/channels/wecom.py:67`) | `wecom-aibot-sdk` WS + `response_url` | `_on_message` (`:684`) | SDK `upload_media` → `media_id` | [企业微信](../integrations/downstream/wecom.md) |
| `weixin` | `WeixinChannel` (`src/octop_gateway/channels/weixin/channel.py:179`) | iLink HTTP 长轮询 | `_poll_loop` (`:909`) + `_preprocess_inbound` (`:818`) | CDN 上传 + AES 解密 | [微信 iLink](../integrations/downstream/weixin.md) |
| `yuanbao` | `YuanbaoChannel` (`src/octop_gateway/channels/yuanbao/channel.py:61`) | 自研二进制 WS + REST | `_handle_binary_frame` (`:706`) | COS 上传 → TIM 媒体元素 | [元宝](../integrations/downstream/yuanbao.md) |
| `xiaoyi` | `XiaoyiChannel` (`src/octop_gateway/channels/xiaoyi/channel.py:224`) | 华为 OpenClaw 主备 WS | `_handle_incoming_message` (`:337`) | A2A artifact 分块 | [小艺](../integrations/downstream/xiaoyi.md) |
| `mqtt` | `MQTTChannel` (`src/octop_gateway/channels/mqtt.py:66`) | paho-mqtt 网络线程 | `_on_message` (`:198`) | URL 文本标记 | [MQTT](../integrations/downstream/mqtt.md) |
| `telegram` | `TelegramChannel` (`src/octop_gateway/channels/telegram/channel.py:115`) | python-telegram-bot 长轮询 | `_handle_update` (`:273`) | `send_photo`/document 上传 | [Telegram](../integrations/downstream/telegram.md) |
| `discord` | `DiscordChannel` (`src/octop_gateway/channels/discord.py:72`) | discord.py Gateway + REST | `on_message` (`:226`) | `discord.File` 上传，25 MiB 上限 | [Discord](../integrations/downstream/discord.md) |

## 2. 注册与插件扩展契约

```text
宿主 import octop_gateway
  └─ BUILTIN_CHANNELS = _LazyBuiltinDict() (src/octop_gateway/channels/__init__.py:126)
       ├─ __getitem__ 未命中时按 _CHANNEL_MAP 动态 importlib (:62-69, :89-98)
       └─ keys/values/items/_ensure_loaded 一次性加载全部 (:79-87)
宿主 register_channel_kind(kind, Cls, plugin_id=owner) (:137)
  ├─ 内置 kind 直接 ValueError (:151-152)
  ├─ 非 BaseChannel 子类 TypeError (:153-154)
  └─ 其他 owner 占用则 ValueError (:155-156)
ChannelManager.add_channel → BUILTIN_CHANNELS[channel_type] (src/octop_gateway/manager.py:503-508)
```

`registered_channel_kinds()` 返回内置与插件 kind 的并集，不触发 SDK 加载（`src/octop_gateway/channels/__init__.py:132-134`）；`SUPPORTED_CHANNEL_KINDS` 仅是内置快照（`:46`），由 parity 测试守卫与 `_CHANNEL_MAP` 一致。

## 3. 适配器实现铁律（源码强制）

1. **构造签名一致**：`__init__(processor, config, *, channel_id=None, tenant_id=None, debounce_seconds=0.0, constraints=None)`；`BaseChannel` 统一消费 `config.show_thinking` / `show_tool_hints`（`src/octop_gateway/channel.py:220-251`）。
2. **回调线程重入**：lark-oapi、wecom-sdk、discord.py、paho-mqtt 的回调必须走 `self.enqueue()`（`src/octop_gateway/channel.py:1173-1178`）；不可在回调线程直接调 processor。
3. **去重上限**：`OrderedDict` LRU 淘汰，QQ `_DEDUP_MAX_SIZE=1000`（`src/octop_gateway/channels/qq/channel.py:163`）、Feishu `_DEDUP_MAX_SIZE=2000`（`src/octop_gateway/channels/feishu.py:50`）、Xiaoyi 固定 1000（`src/octop_gateway/channels/xiaoyi/channel.py:413-421`）。
4. **会话标识**：`_connection_session` 在连接建立时赋值，未连接回退 `"{channel_id}-unconnected"`；QQ 由 `_resolve_session_from_event` 按事件解析（`src/octop_gateway/channels/qq/channel.py:1923`）。
5. **媒体失败可见**：内联字节不可投递时必须发文本标记，禁止静默 `return`（`src/octop_gateway/channels/mqtt.py:250-257`、`src/octop_gateway/channels/yuanbao/channel.py:212-213`）。
6. **覆盖边界**：默认只覆盖 `_process_inbound`（QQ 流、Xiaoyi、Weixin）或 `_preprocess_inbound`（Weixin）；仅 WeCom 覆盖 `handle_inbound` 实现流式首字超时（`src/octop_gateway/channels/wecom.py:350`）。

## 4. 共变耦合与修改清单

- **新增渠道**：`_CHANNEL_MAP` 与 `_CLASS_NAMES` (`src/octop_gateway/channels/__init__.py:12-59`) → `ChannelKind` (`:26-42`) → `manager.py` 的 `TYPE_CHECKING` 与便利方法 (`src/octop_gateway/manager.py:15-25`、`:844-1062`) → `tests/channels/test_<kind>.py` → [组件总表](index.md) 与 [集成总览](../integrations/index.md)。
- **改某平台字典键**：只改该适配器专属封装与对应 [下游契约页](../integrations/index.md)，并核对 `tests/channels/` 同名测试；不得借 `BaseChannel` 统一改。
- **改去重/会话策略**：同步 `_is_duplicate` 与各 `channel_session_id` 生成点，跑 `tests/channels/test_channel_registration.py` 与 `tests/test_channel.py`。

逐渠道请求字典与返回解包见 [上下游集成总览](../integrations/index.md)。
