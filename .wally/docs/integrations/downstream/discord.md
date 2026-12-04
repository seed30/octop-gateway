---
kind: downstream-contract
scope: discord
status: draft
origin: generated
source_paths: [src/octop_gateway/channels/discord.py, src/octop_gateway/channel.py]
symbols: [DiscordChannel, DiscordConfig, _send_text, _send_media, fetch_remote_media, split_discord_text]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: []
---

# 下游出向接口契约：Discord

Discord 渠道用 `discord.py` Gateway WebSocket 收消息、REST 发消息，支持 HTTP 代理、附件上传、typing 与长文本分块。默认 `allow_all_channels=True`，DM 始终要求 `allowed_user_ids`。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点 |
|---|---|---|
| 封装文件 | `src/octop_gateway/channels/discord.py` | `src/octop_gateway/channels/discord.py:38-72` |
| 必填凭据 | `bot_token`，别名 `token` | `src/octop_gateway/channels/discord.py:56-57` |
| 连接超时 | `_CONNECT_TIMEOUT = 30.0` 秒 | `src/octop_gateway/channels/discord.py:33` |
| 附件上限 | `_MAX_DOWNLOAD_BYTES = 25 MiB` | `src/octop_gateway/channels/discord.py:34` |
| 分块 | `split_discord_text(text, limit=2000)`，按 UTF-16 单元计长并闭合代码围栏 | `src/octop_gateway/channels/discord.py:387-443` |
| typing | `Channel.typing()`，保活 8 秒 | `src/octop_gateway/channels/discord.py:101-104`、`:359-365` |
| 成功判定 | SDK `target.send` 无异常 | `src/octop_gateway/channels/discord.py:323-357` |

## 2. 本仓上游调用方反查表

| 封装方法 | 上游调用方 | 所属业务流 | 调用点锚点 |
|---|---|---|---|
| `_send_text` | `_send_content`、`_deliver_event`、`_send_media` 回退 | [WF-03 流式投递](../../business/streaming-and-event-delivery.md) | `src/octop_gateway/channels/discord.py:332-338`、`:353-357` |
| `_send_media` | `_send_content` | [WF-05 媒体生命周期](../../business/media-lifecycle.md) | `src/octop_gateway/channels/discord.py:339-357` |
| `_target` | `_send_text`、`_send_media`、`_send_typing_indicator` | 出站路由 | `src/octop_gateway/channels/discord.py:311-321` |
| `fetch_remote_media` | `BaseChannel._persist_media` | [WF-05 媒体生命周期](../../business/media-lifecycle.md) | `src/octop_gateway/channels/discord.py:367-384` |
| `on_message` | discord.py 事件 | [WF-01 入站主干](../../business/inbound-message-pipeline.md) | `src/octop_gateway/channels/discord.py:226-255` |

## 3. 封装方法总清单

| 序号 | 方法 | 下游目标 | 读写 | 幂等/重试 | 定义锚点 |
|---|---|---|---|---|---|
| 1 | `_run_client` | Gateway 登录 | 读 | 断线由 SDK 处理 | `src/octop_gateway/channels/discord.py:171-188` |
| 2 | `_target` | `get_channel` / `fetch_channel` / `create_dm` | 读 | 缓存优先 | `src/octop_gateway/channels/discord.py:311-321` |
| 3 | `_send_text` | `target.send(chunk)` | 写 | 长文本按 2000 分块 | `src/octop_gateway/channels/discord.py:323-330` |
| 4 | `_send_media` | `target.send(file=discord.File)` | 写 | 失败回退文本标记 | `src/octop_gateway/channels/discord.py:339-357` |
| 5 | `fetch_remote_media` | HTTP GET 代理下载 | 读 | 流式读取并限 25 MiB | `src/octop_gateway/channels/discord.py:367-384` |

## 4. 逐方法请求字典与返回解包

### 4.1 文本发送与提及控制

`target.send(chunk, allowed_mentions=discord.AllowedMentions.none())`，按 `split_discord_text` 逐块发送（`src/octop_gateway/channels/discord.py:328-330`）。`parse_inbound` 接收时移除本机器人 `<@id>` 提及并设置 `metadata.bot_mentioned`（`src/octop_gateway/channels/discord.py:265-289`）。

### 4.2 媒体上传字典

`load_media_bytes(media)` 取 `(data, mime)` 后构造 `discord.File(io.BytesIO(data), filename=filename)`；文件名来自 `media.filename` 或 `alt_text`，清洗路径分隔符并回退 MIME 扩展名；`finally` 关闭 upload（`src/octop_gateway/channels/discord.py:342-352`）。异常统一回退 `[Attachment: url]` 或 `[Attachment upload failed]`（`:353-357`）。

### 4.3 入站附件解包

附件按 `content_type` 或 `mimetypes.guess_type` 判定类型，分别构造 `ImageContent`/`AudioContent`/`VideoContent`/`FileContent`，键为 `url`、`mime_type`、`size`（`src/octop_gateway/channels/discord.py:270-280`）。`metadata` 包含 `chat_id`、`channel_id_native`、`chat_type`、`sender_id`、`sender_name`、`message_id`、`bot_mentioned`，群消息附 `guild_id`、线程附 `parent_channel_id`（`:282-294`）。

### 4.4 下载与错误翻译

`fetch_remote_media` 处理 `//` 前缀 URL，使用 `config.http_proxy` 与 `_proxy_auth()`；按 64 KiB 分块读取，超过 25 MiB 抛 `ValueError("Discord attachment exceeds 25 MiB")`（`src/octop_gateway/channels/discord.py:367-384`）。未连接时 `_target` 抛 `RuntimeError(self.runtime_error)`（`:311-314`）。

## 5. 共变耦合与修改清单

- 改分块算法：同步 `split_discord_text`（`src/octop_gateway/channels/discord.py:387-443`）与 `tests/channels/test_discord.py`。
- 改允许列表：同步 `DiscordConfig.from_dict`（`src/octop_gateway/channels/discord.py:60-71`）与 `on_message` 的频道/用户判定（`:226-255`）。
- 改附件上限：同步 `_MAX_DOWNLOAD_BYTES`（`src/octop_gateway/channels/discord.py:34`）与媒体流程页。

其他平台媒体支持矩阵见 [媒体生命周期](../../business/media-lifecycle.md)。

公共节流与字节解析入口位于 `src/octop_gateway/channel.py:364-393`、`:521-579`，平台私有逻辑不得绕过该层。
