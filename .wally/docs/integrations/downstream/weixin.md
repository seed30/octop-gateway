---
kind: downstream-contract
scope: weixin
status: draft
origin: generated
source_paths: [src/octop_gateway/channels/weixin/api.py, src/octop_gateway/channels/weixin/channel.py, src/octop_gateway/channels/weixin/types.py, src/octop_gateway/channels/weixin/media.py, src/octop_gateway/channels/weixin/login_qr.py, src/octop_gateway/push_routing.py]
symbols: [WeixinAPIClient, WeixinChannel, WeixinConfig, send_items, get_updates, send_typing, WeixinQRLogin]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: []
---

# 下游出向接口契约：微信 iLink（Weixin）

微信 iLink 渠道用 HTTP 长轮询拉取更新，通过 `ilink/bot/*` 端点收发消息。鉴权使用三元组 `AuthorizationType: ilink_bot_token`、`Authorization: Bearer <token>`、`X-WECHAT-UIN: base64(random uint32)`；缺少 UIN 头会导致会话永久绑定失败。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点 |
|---|---|---|
| 封装文件 | `src/octop_gateway/channels/weixin/api.py`、`src/octop_gateway/channels/weixin/channel.py` | `src/octop_gateway/channels/weixin/api.py:1-13` |
| 默认基址 | `https://ilinkai.weixin.qq.com` | `src/octop_gateway/channels/weixin/channel.py:43` |
| 端点 | `ilink/bot/getupdates`、`sendmessage`、`getuploadurl`、`getconfig`、`sendtyping` | `src/octop_gateway/channels/weixin/api.py:38-42` |
| 凭据 | `WeixinConfig.accounts[]` 中 `account_id` + `token`；`base_url` 可选 | `src/octop_gateway/channels/weixin/channel.py:89-115` |
| 公共头 | `Content-Type`、`AuthorizationType`、`Authorization`、`X-WECHAT-UIN`、`iLink-App-Id=bot`、`iLink-App-ClientVersion=131072` | `src/octop_gateway/channels/weixin/api.py:44-47`、`:85-93` |
| 成功判定 | HTTP 200 且 `ret == 0` 且 `errcode in (None, 0)` | `src/octop_gateway/channels/weixin/api.py:95-138` |
| 会话暂停 | `_SESSION_EXPIRED_CODE=-14`、`_AUTH_FAILED_CODE=-2`，暂停 300 秒 | `src/octop_gateway/channels/weixin/channel.py:67-72`、`:899-908` |
| 文本上限 | `WEIXIN_TEXT_LIMIT = 2000` | `src/octop_gateway/channels/weixin/text.py:6` |

## 2. 本仓上游调用方反查表

| 封装方法 | 上游调用方 | 所属业务流 | 调用点锚点 |
|---|---|---|---|
| `get_updates` | `_poll_loop` / `_get_updates` | [WF-01 入站主干](../../business/inbound-message-pipeline.md) | `src/octop_gateway/channels/weixin/channel.py:909-989` |
| `send_items` | `_post_text` / `_send_media` | [WF-03 流式投递](../../business/streaming-and-event-delivery.md) | `src/octop_gateway/channels/weixin/channel.py:355-424`、`:442-517` |
| `send_typing` | `_typing_once` | [限流与保活](../../architecture/runtime-infrastructure.md) | `src/octop_gateway/channels/weixin/channel.py:654-697` |
| `get_upload_url` | `_upload_media_part` | [WF-05 媒体生命周期](../../business/media-lifecycle.md) | `src/octop_gateway/channels/weixin/channel.py:518-593` |
| `WeixinQRLogin.wait_for_login` | 宿主配置流程 | [WF-07 凭据绑定](../../business/credential-binding.md) | `src/octop_gateway/channels/weixin/login_qr.py:147-147` |

## 3. 封装方法总清单

| 序号 | 方法 | 下游端点 | 读写 | 幂等/重试 | 定义锚点 |
|---|---|---|---|---|---|
| 1 | `get_updates` | `POST ilink/bot/getupdates` | 读 | 长轮询 `longpolling_timeout_ms`，默认 35000 | `src/octop_gateway/channels/weixin/api.py:140-153` |
| 2 | `send_message` | `POST ilink/bot/sendmessage` | 写 | 文本快捷封装 | `src/octop_gateway/channels/weixin/api.py:155-160` |
| 3 | `send_items` | 同上 | 写 | `client_id` 每次随机生成 | `src/octop_gateway/channels/weixin/api.py:162-180` |
| 4 | `get_upload_url` | `POST ilink/bot/getuploadurl` | 读 | 返回字典由调用方解包 | `src/octop_gateway/channels/weixin/api.py:182-185` |
| 5 | `get_config` | `POST ilink/bot/getconfig` | 读 | 返回 `GetConfigResponse` | `src/octop_gateway/channels/weixin/api.py:187-193` |
| 6 | `send_typing` | `POST ilink/bot/sendtyping` | 写 | 10 秒超时 | `src/octop_gateway/channels/weixin/api.py:195-230` |

## 4. 逐方法请求字典与响应解包

### 4.1 `send_items` → `ilink/bot/sendmessage`

| 键 | 类型 | 值来源 | 行号 |
|---|---|---|---|
| `msg.from_user_id` | `str` | 固定空串 | `src/octop_gateway/channels/weixin/api.py:169` |
| `msg.to_user_id` | `str` | `to_user_id` 参数（来自 `subject.subject_id`） | `src/octop_gateway/channels/weixin/api.py:170` |
| `msg.client_id` | `str` | `hg-weixin-{uuid4().hex}` | `src/octop_gateway/channels/weixin/api.py:63-64`、`:172` |
| `msg.message_type` | `int` | 固定 `_MSG_TYPE_BOT = 2` | `src/octop_gateway/channels/weixin/api.py:51`、`:173` |
| `msg.message_state` | `int` | 固定 `_MSG_STATE_FINISH = 2` | `src/octop_gateway/channels/weixin/api.py:52`、`:174` |
| `msg.context_token` | `str \| None` | 传入 token，空则 `None` | `src/octop_gateway/channels/weixin/api.py:175` |
| `msg.item_list` | `list[dict]` | 文本项 `{"type": 1, "text_item": {"text": text}}` 或媒体项 | `src/octop_gateway/channels/weixin/api.py:155-159`、`:176` |
| `base_info.channel_version` | `str` | 固定 `"2.2.0"` | `src/octop_gateway/channels/weixin/api.py:44`、`:178` |

`send_message` 是仅传单个文本项的快捷封装（`src/octop_gateway/channels/weixin/api.py:155-160`）。

### 4.2 `get_updates` → `ilink/bot/getupdates`

字典键 `get_updates_buf`（同步游标）、`base_info.channel_version`、可选 `longpolling_timeout_ms`（`src/octop_gateway/channels/weixin/api.py:145-151`）。返回 `GetUpdatesResponse`，由 `src/octop_gateway/channels/weixin/types.py:77-86` 定义；异常码走 `WeixinAPIError(ret, errcode, errmsg)`（`src/octop_gateway/channels/weixin/types.py:105-117`）。

### 4.3 `send_typing` 与其他

`{"ilink_user_id", "typing_ticket", "status", "base_info"}`，`status` 取 `_TYPING_START=1`/`_TYPING_STOP=2`（`src/octop_gateway/channels/weixin/api.py:195-201`、`src/octop_gateway/channels/weixin/channel.py:75-76`）。`get_config` 字典键 `ilink_user_id`、`context_token`、`base_info`（`src/octop_gateway/channels/weixin/api.py:187-193`）。

### 4.4 错误与降级翻译

| 条件 | 行为 | 锚点 |
|---|---|---|
| HTTP 非 200 | 抛 `WeixinAPIError(ret=status, errcode=status, errmsg="HTTP ...")` | `src/octop_gateway/channels/weixin/api.py:107-109` |
| `errcode != 0` 或 `ret != 0` | 抛 `WeixinAPIError(ret, errcode, errmsg)` | `src/octop_gateway/channels/weixin/api.py:119-124` |
| `-14` 会话过期 / `-2` 鉴权失败 | 账号暂停 300 秒，避免忙轮询 | `src/octop_gateway/channels/weixin/channel.py:67-72`、`:899-908` |
| 媒体 CDN 下载 | 用 `_MAGIC_TABLE` 探测格式并 AES 解密，上限 100 MiB | `src/octop_gateway/channels/weixin/media.py:27-32` |
| 主动推送 | `context_token` 为回合级键，被 `strip_ephemeral_push_meta` 剥离，持久副本存 `weixin_context_token` | `src/octop_gateway/push_routing.py:43-53` |

## 5. 共变耦合与修改清单

- 改 `send_items` 字典：核对 `_post_text`/`_deliver_media` 全部调用点（`src/octop_gateway/channels/weixin/channel.py:355-517`）→ 更新 [字段映射表](../topology-and-mapping.md) → 跑 `tests/channels/test_weixin.py`。
- 改鉴权头：同步 `_headers`（`src/octop_gateway/channels/weixin/api.py:85-93`）与 `tests/channels/test_weixin.py`；缺 `X-WECHAT-UIN` 会重现会话超时。
- 改 QR 绑定：同步 `ALLOWED_QR_HOSTS` 白名单（`src/octop_gateway/channels/weixin/login_qr.py:33`）与 35 秒长轮询、480 秒总超时（`:28-29`）。

typing 保活参数见 [运行时基础设施](../../architecture/runtime-infrastructure.md)。
