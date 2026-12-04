---
kind: downstream-contract
scope: yuanbao
status: draft
origin: generated
source_paths: [src/octop_gateway/channels/yuanbao/channel.py, src/octop_gateway/channels/yuanbao/config.py, src/octop_gateway/channels/yuanbao/constants.py, src/octop_gateway/channels/yuanbao/protocol.py, src/octop_gateway/channels/yuanbao/utils.py]
symbols: [YuanbaoChannel, YuanbaoConfig, _sign_token, _auth_bind, _request, _get_cos_upload_credentials, encode_request]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: []
---

# 下游出向接口契约：腾讯元宝（Yuanbao）

元宝渠道走 REST 取签令牌、自研二进制协议 WebSocket 收发消息、COS 上传媒体。命令字与错误码集中定义在 `src/octop_gateway/channels/yuanbao/constants.py`，编解码在 `protocol.py`，签名与 COS 签名在 `utils.py`。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点 |
|---|---|---|
| 封装文件 | `src/octop_gateway/channels/yuanbao/channel.py` | `src/octop_gateway/channels/yuanbao/channel.py:61-125` |
| 默认 REST 域 | `https://bot.yuanbao.tencent.com` | `src/octop_gateway/channels/yuanbao/constants.py:7` |
| 默认 WS | `wss://bot-wss.yuanbao.tencent.com/wss/connection` | `src/octop_gateway/channels/yuanbao/constants.py:8` |
| 签令牌路径 | `POST /api/v5/robotLogic/sign-token` | `src/octop_gateway/channels/yuanbao/constants.py:9` |
| 必填凭据 | `app_key`、`app_secret`；`probe_mode="sign_token"` 时只验签不建 WS | `src/octop_gateway/channels/yuanbao/config.py:61`、`:95-101`、`src/octop_gateway/manager.py:607-611` |
| 成功判定 | REST `code == 0`；WS 状态 `RET_SUCCESS=0` 或 `RET_ALREADY_AUTH=41101` | `src/octop_gateway/channels/yuanbao/channel.py:599-611`、`:640-646` |
| token 过期码 | `{41103, 41104, 41108}`，命中即清缓存重签 | `src/octop_gateway/channels/yuanbao/constants.py:40`、`src/octop_gateway/channels/yuanbao/channel.py:644-645` |
| 媒体上限 | 50 MiB | `src/octop_gateway/channels/yuanbao/constants.py:61` |

## 2. 本仓上游调用方反查表

| 封装方法 | 上游调用方 | 所属业务流 | 调用点锚点 |
|---|---|---|---|
| `_sign_token` | `_connect_once`、`probe_channel` | [WF-07 凭据绑定](../../business/credential-binding.md) | `src/octop_gateway/channels/yuanbao/channel.py:456-490`、`src/octop_gateway/manager.py:576-631` |
| `_auth_bind` | `_connect_once` | [WF-07 凭据绑定](../../business/credential-binding.md) | `src/octop_gateway/channels/yuanbao/channel.py:628-646` |
| `_send_msg_body` | `_send_text`、`_send_media` | [WF-03 流式投递](../../business/streaming-and-event-delivery.md) | `src/octop_gateway/channels/yuanbao/channel.py:149-173`、`:491-563` |
| `_get_cos_upload_credentials` / `_put_media_to_cos` | `_upload_media_to_yuanbao` | [WF-05 媒体生命周期](../../business/media-lifecycle.md) | `src/octop_gateway/channels/yuanbao/channel.py:344-455` |
| `_parse_yuanbao_message` | `_handle_binary_frame` | [WF-01 入站主干](../../business/inbound-message-pipeline.md) | `src/octop_gateway/channels/yuanbao/channel.py:706-743`、`:841-949` |

## 3. 封装方法总清单

| 序号 | 方法 | 下游目标 | 读写 | 幂等/重试 | 定义锚点 |
|---|---|---|---|---|---|
| 1 | `_sign_token` | `POST /api/v5/robotLogic/sign-token` | 读 | 提前 300 秒刷新 | `src/octop_gateway/channels/yuanbao/channel.py:564-626` |
| 2 | `_auth_bind` | WS `auth-bind`（module `conn_access`） | 写 | `41101` 视为成功 | `src/octop_gateway/channels/yuanbao/channel.py:628-646` |
| 3 | `_request` | WS 通用请求 | 写 | `_pending` future + 请求超时 | `src/octop_gateway/channels/yuanbao/channel.py:648-678` |
| 4 | `_get_cos_upload_credentials` | `POST /api/resource/genUploadInfo` | 读 | 返回临时密钥 | `src/octop_gateway/channels/yuanbao/channel.py:362-398` |
| 5 | `_put_media_to_cos` | COS PUT | 写 | 用 `_cos_sign` 签名 | `src/octop_gateway/channels/yuanbao/channel.py:399-455` |
| 6 | `_send_msg_body_once` | WS `send_group_message` / C2C | 写 | token 过期重连重试 | `src/octop_gateway/channels/yuanbao/channel.py:513-563` |

## 4. 逐方法请求字典与响应解包

### 4.1 `_sign_token` → `/api/v5/robotLogic/sign-token`

| 键 | 类型 | 值来源 | 行号 |
|---|---|---|---|
| `app_key` | `str` | `config.app_key` | `src/octop_gateway/channels/yuanbao/channel.py:573` |
| `nonce` | `str` | `secrets.token_hex(16)` | `src/octop_gateway/channels/yuanbao/channel.py:569` |
| `signature` | `str` | `_compute_signature(app_secret, nonce, timestamp, app_key)` | `src/octop_gateway/channels/yuanbao/channel.py:571` |
| `timestamp` | `str` | `datetime.now(_CST).isoformat(timespec="seconds")` | `src/octop_gateway/channels/yuanbao/channel.py:570` |

请求头：`Content-Type`、`X-AppVersion`、`X-OperationSystem`、`X-Instance-Id`、`X-Bot-Version`，可选 `X-Route-Env`（`src/octop_gateway/channels/yuanbao/channel.py:582-590`）。返回解包 `data.token`、`data.bot_id`、`data.source`、`data.duration`（默认 3600），缓存过期时间 `now + max(duration - 300, 60)`；缺 `token` 或 `bot_id` 抛错（`src/octop_gateway/channels/yuanbao/channel.py:603-626`）。

### 4.2 WS 请求信封

`_request` 生成 `request_id = msg_id or "{cmd}_{seq_no}"`，调用 `encode_request(cmd, module, request_id, seq_no, payload)` 后 `ws.send_bytes(packet)`，等待 `_pending[request_id]` future 至 `request_timeout`（默认 30 秒）（`src/octop_gateway/channels/yuanbao/channel.py:648-678`、`src/octop_gateway/channels/yuanbao/config.py:56`）。命令字包括 `auth-bind`、`ping`、`kickout`、`update-meta`、`inbound_message`、`send_group_message`、心跳类（`src/octop_gateway/channels/yuanbao/constants.py:14-23`）。

### 4.3 媒体上传字典

`_get_cos_upload_credentials` 向 `/api/resource/genUploadInfo` 发 JSON，解包下载/上传 URL 与临时凭证（`src/octop_gateway/channels/yuanbao/channel.py:362-398`）；`_put_media_to_cos` 用 `_cos_sign` 生成签名后 PUT 字节（`src/octop_gateway/channels/yuanbao/channel.py:399-455`、`src/octop_gateway/channels/yuanbao/utils.py:185-216`）。消息体由 `encode_text_body`、`build_image_msg_body`、`build_file_msg_body` 构造 TIM 元素（`src/octop_gateway/channels/yuanbao/protocol.py:192-249`）。

### 4.4 错误与降级翻译

| 条件 | 行为 | 锚点 |
|---|---|---|
| REST 非 JSON | 抛 `RuntimeError("Yuanbao sign-token returned non-JSON response")` | `src/octop_gateway/channels/yuanbao/channel.py:592-595` |
| `code != 0` | 抛 `RuntimeError` 携带 `code` 与 `msg` | `src/octop_gateway/channels/yuanbao/channel.py:599-601` |
| token 过期码 | 清 `_token_cache` 后重连重试 | `src/octop_gateway/channels/yuanbao/channel.py:644-645` |
| 媒体为空 / 超限 | `ValueError`，上限 50 MiB | `src/octop_gateway/channels/yuanbao/channel.py:344-349` |
| 内联字节不可投递 | 发文本标记 `[label (not deliverable on Yuanbao)]` | `src/octop_gateway/channels/yuanbao/channel.py:212-213` |

## 5. 共变耦合与修改清单

- 改 sign-token 字典或头：同步 `src/octop_gateway/channels/yuanbao/channel.py:569-590` 与 `src/octop_gateway/channels/yuanbao/utils.py:19-23`，跑 `tests/channels/test_yuanbao.py`。
- 改协议字段：同步 `src/octop_gateway/channels/yuanbao/protocol.py:114-249`、常量 `src/octop_gateway/channels/yuanbao/constants.py:14-61` 与单测桩。
- 改 COS 上传：同步 `_cos_sign`（`src/octop_gateway/channels/yuanbao/utils.py:185-216`）、`_MAX_MEDIA_SIZE_BYTES`（`src/octop_gateway/channels/yuanbao/constants.py:61`）与媒体流程页。

凭据别名兼容表见 [配置模型](../../business/domain-models/config-model.md)。
