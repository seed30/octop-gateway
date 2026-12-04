---
kind: workflow
scope: WF-05
status: draft
origin: generated
source_paths: [src/octop_gateway/channel.py, src/octop_gateway/media.py, src/octop_gateway/models.py, src/octop_gateway/manager.py, src/octop_gateway/channels/weixin/media.py]
symbols: [_persist_media, load_media_bytes, fetch_remote_media, MediaBackend, _derive_storage_key]
upstream: [business/index.md, contracts/configuration.md]
downstream: [integrations/downstream/media-backend.md, integrations/downstream/feishu.md, integrations/downstream/yuanbao.md]
---

# `WF-05` · 媒体生命周期与字节解析

媒体分两段：入站 URL 被下载并持久化为 `MediaBackend` 键（回填 `part.local_path`）；出站时统一经 `load_media_bytes` 按 `data → local_path → url` 优先级解析字节，再由平台适配器上传到各自 CDN。核心层只认字节与 MIME，不知平台协议。

## 1. 符号级执行调用树

```text
[入站] _prepare_inbound (:782)
  ├─ should_persist_media(message) -> src/octop_gateway/group_context.py:275-302
  └─ _persist_media (:585) -> 逐 part _persist_media_part (:608)
       ├─ 跳过 TextContent / 已有 local_path / 无 url (:612-616)
       ├─ fetch_remote_media(url)（平台鉴权钩子） (:619)
       ├─ 修正 mime_type（图片按下载结果） (:622-625)
       ├─ key = f"{channel_type}/{channel_id}/{filename}" (:627)
       ├─ backend.save(data, key) (:628)
       └─ part.local_path = key；part.size = len(data) (:629-630)
[出站] _send_media（平台适配器） -> load_media_bytes (src/octop_gateway/channel.py:521)
  ├─ part.data -> base64.b64decode (:538-546)
  ├─ part.local_path -> backend.read (:548-559)
  └─ part.url -> fetch_remote_media + backend.save 缓存 (:561-579)
       └─ 平台私有上传（image_key / media_id / COS / discord.File ...）
```

## 2. 字节源优先级与规则表

| 优先级 | 字段 | 行为 | 失败条件 | 锚点 |
|---|---|---|---|---|
| 1 | `data` | base64 解码，零 I/O | 非法 base64 → `ValueError` | `src/octop_gateway/channel.py:538-546` |
| 2 | `local_path` | `backend.read(key)` | 无后端 → `RuntimeError`；缺键 → `FileNotFoundError` | `src/octop_gateway/channel.py:548-559` |
| 3 | `url` | `fetch_remote_media` + 缓存回写 | HTTP 失败由 `raise_for_status` 抛出 | `src/octop_gateway/channel.py:561-579` |

| 键生成场景 | 格式 | 锚点 |
|---|---|---|
| 入站持久化 | `{channel_type}/{channel_id}/{timestamp}_{index}_{filename}` | `src/octop_gateway/channel.py:626-630`、`:660-680` |
| 出站 URL 缓存 | `{channel_type}/_outbound/{ts}_{url_hash}{ext}` | `src/octop_gateway/channel.py:648-657` |
| 原文件名安全化 | 取 basename、替换控制字符、去首尾空格与点 | `src/octop_gateway/channel.py:641-646` |
| MIME→扩展名 | `_MIME_EXT_MAP`，未命中 `.bin` | `src/octop_gateway/channel.py:172-194` |

## 3. 平台上传策略矩阵

| 平台 | 入站下载鉴权 | 出站上传方式 | 平台引用 |
|---|---|---|---|
| 飞书 | `open.feishu.cn` URL 附 Bearer | multipart → `image_key`/`file_key` | `src/octop_gateway/channels/feishu.py:890-972` |
| 钉钉 | `downloadCode` → `downloadUrl` | OAPI → `mediaId` | `src/octop_gateway/channels/dingtalk.py:478-542` |
| QQ | QQBot OAuth | base64 `file_data` 或公网 URL 两步上传 | `src/octop_gateway/channels/qq/channel.py:542-628`、`:992-1069` |
| 微信 iLink | bot token | CDN `getuploadurl` + AES 解密 | `src/octop_gateway/channels/weixin/media.py:27-179` |
| 元宝 | Bearer + resource download | COS `genUploadInfo` + PUT | `src/octop_gateway/channels/yuanbao/channel.py:279-455` |
| Discord | HTTP 代理，25 MiB 上限 | `discord.File` | `src/octop_gateway/channels/discord.py:339-384` |
| Telegram | 公开 CDN | `send_photo`/document（50 MiB） | `src/octop_gateway/channels/telegram/channel.py:43-45`、`:683-719` |
| MQTT / 元宝 URL 协议 | 无 | 文本标记 | `src/octop_gateway/channels/mqtt.py:250-257` |

## 4. 幂等、失败与降级

| 边界 | 行为 | 锚点 |
|---|---|---|
| 入站下载失败 | 记 warning，不中断入站；`local_path` 不回填 | `src/octop_gateway/channel.py:637-639` |
| 出站缓存失败 | 记 debug，不中断发送 | `src/octop_gateway/channel.py:570-577` |
| 内联字节不可投递 | 必须发可视文本标记，禁止静默 `return` | `src/octop_gateway/channels/mqtt.py:250-257`、微信/企微/元宝同类实现 |
| 默认后端根 `/` | 键有渠道与实例命名空间，可安全共享 | `src/octop_gateway/manager.py:140-148` |
| `local_path` 语义 | 不透明后端键，`get_local_path` 默认 `None` | `src/octop_gateway/media.py:39-47` |

## 5. 共变耦合与修改清单

1. 改字节解析优先级：`src/octop_gateway/channel.py:521-579` → 同步 `ImageContent` 文档契约（`src/octop_gateway/models.py:38-63`）→ 跑 `tests/test_media.py`、`tests/test_media_integration.py`。
2. 改键格式：`_derive_storage_key`/`_resolve_media_filename`（`src/octop_gateway/channel.py:648-680`），旧键失效需迁移。
3. 改平台上传：只改对应适配器私有 helper，并核对 [下游契约](../integrations/index.md) 的返回解包表。
4. 改默认后端：同步 `ChannelManager.start`（`src/octop_gateway/manager.py:140-148`）与 [配置手册](../contracts/configuration.md)。

状态机视角见 [入站消息主干](inbound-message-pipeline.md)，存储契约见 [媒体后端](../integrations/downstream/media-backend.md)。
