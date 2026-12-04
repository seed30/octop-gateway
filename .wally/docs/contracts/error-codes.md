---
kind: error-dict
scope: error-codes
status: draft
origin: generated
source_paths: [src/octop_gateway/channel.py, src/octop_gateway/manager.py, src/octop_gateway/constraints.py, src/octop_gateway/utils.py, src/octop_gateway/channels/qq/channel.py, src/octop_gateway/channels/weixin/types.py, src/octop_gateway/channels/weixin/channel.py, src/octop_gateway/channels/yuanbao/constants.py, src/octop_gateway/channels/yuanbao/channel.py, src/octop_gateway/channels/dingtalk.py, src/octop_gateway/channels/discord.py]
symbols: [ChannelCredentialsError, WeixinAPIError, ValueError, RuntimeError, ERROR, capability_degraded]
upstream: [api-reference.md, overview/callchain-panorama.md]
downstream: [operations/runbook-and-observability.md, integrations/index.md]
---

# 错误码字典与降级字面量

本仓无统一错误码枚举；异常类型以 `ValueError`、`RuntimeError`、`ChannelCredentialsError`、`WeixinAPIError` 为主，下游码以平台字面量透传或翻译。本表覆盖源码中真实出现的错误字面量、降级标记与兜底返回值。

## 1. 本仓异常类型与触发条件

| 异常 / 错误字面量 | 触发条件 | 本仓处理 | 源码锚点 |
|---|---|---|---|
| `ChannelCredentialsError(kind, missing)` | Config 的 `missing_credentials()` 非空 | 由 manager 抛出；只含 `kind`/`missing`，不回显密钥 | `src/octop_gateway/channel.py:159-169`、`src/octop_gateway/manager.py:509-512` |
| `ValueError("channel_type is required...")` | `add_channel` 未给类型 | 直接抛给宿主 | `src/octop_gateway/manager.py:486-490` |
| `ValueError("No processor available...")` | 无默认且未显式传 processor | 直接抛 | `src/octop_gateway/manager.py:492-498` |
| `ValueError("Unknown channel_type '...'")` | 类型不在 `BUILTIN_CHANNELS` | 直接抛，消息含可用类型列表 | `src/octop_gateway/manager.py:505-506` |
| `ValueError("Channel already exists: ...")` | 重复 `channel_id` | 直接抛 | `src/octop_gateway/manager.py:635-637` |
| `ValueError("Channel not found: ...")` | `push_*`/`run_in_session`/`push_to_all` 渠道不存在 | 直接抛 | `src/octop_gateway/manager.py:324-326`、`:353-354`、`:830-832` |
| `ValueError("session_key must not be empty")` | `run_in_session` 空 key | 直接抛 | `src/octop_gateway/manager.py:355-357` |
| `ValueError("Failed to build config for ...")` | Config 工厂异常 | 包装原异常 | `src/octop_gateway/manager.py:570-574` |
| `ValueError("load_media_bytes called on TextContent")` | 对文本块取字节 | 直接抛 | `src/octop_gateway/channel.py:535-536` |
| `ValueError("ContentPart has no data/local_path/url")` | 三字节源全空 | 直接抛 | `src/octop_gateway/channel.py:562-564` |
| `RuntimeError("ContentPart.local_path is set but no MediaBackend...")` | 有后端键但未配置后端 | 直接抛，不静默回退 URL | `src/octop_gateway/channel.py:549-556` |
| `ValueError("Invalid base64 in ContentPart.data")` | base64 解码失败 | 附原始异常 | `src/octop_gateway/channel.py:542-545` |
| `ValueError("Cannot merge empty message list")` | 合并空列表 | 直接抛 | `src/octop_gateway/utils.py:95-96` |
| `ValueError("{name} must be a boolean")` | 群策略 bool 字段类型错误 | 配置解析期抛 | `src/octop_gateway/group_context.py:67-70` |
| `ValueError("owner_ids must be a list of non-empty sender IDs")` | owner_ids 非法 | 配置解析期抛 | `src/octop_gateway/group_context.py:73-76` |

## 2. 下游错误码与翻译表

| 下游 | 码 / 字面量 | 语义 | 本仓翻译 / 兜底 | 锚点 |
|---|---|---|---|---|
| 飞书 | `code != 0` | REST 失败 | 记日志返回原 dict，不抛 | `src/octop_gateway/channels/feishu.py:870-877` |
| 飞书 | `{"code": -1, "msg": "http_error"}` | 网络/JSON 异常 | 由 `_send_message`/`_reply_message` 返回 | `src/octop_gateway/channels/feishu.py:882-884`、`:836-838` |
| 钉钉 | `errcode != 0` | webhook 失败 | 记 `errmsg`，不抛 | `src/octop_gateway/channels/dingtalk.py:368-374` |
| 钉钉 | 无 `processQueryKey`/`requestId` | OpenAPI 发送失败 | 记错误日志 | `src/octop_gateway/channels/dingtalk.py:402-407` |
| QQ | HTTP 401 且含 `40011027`/`11244`/`accesstoken` | access_token 失效 | 清缓存、刷新、重试一次 | `src/octop_gateway/channels/qq/channel.py:1612-1644` |
| QQ | HTTP 400 且 `code in (304036, 40034127)` | 不支持 markdown | 缓存目标，回退纯文本 `msg_type=0` | `src/octop_gateway/channels/qq/channel.py:501-514` |
| QQ | 非 200/201/202/204 | 发送失败 | 抛 `RuntimeError` 含状态码与响应片段 | `src/octop_gateway/channels/qq/channel.py:1519-1529` |
| 微信 iLink | `ret != 0` 或 `errcode != 0` | API 失败 | 抛 `WeixinAPIError(ret, errcode, errmsg)` | `src/octop_gateway/channels/weixin/api.py:119-124` |
| 微信 iLink | `-14` | 会话过期 | 账号暂停 300 秒 | `src/octop_gateway/channels/weixin/channel.py:67-72`、`:899-908` |
| 微信 iLink | `-2` | 鉴权失败 | 同上 | `src/octop_gateway/channels/weixin/channel.py:68` |
| 元宝 | `41101` | 已鉴权（视为成功） | `_auth_bind` 通过 | `src/octop_gateway/channels/yuanbao/constants.py:39`、`src/octop_gateway/channels/yuanbao/channel.py:642-643` |
| 元宝 | `41103`/`41104`/`41108` | token 过期 | 清 `_token_cache` 并重连 | `src/octop_gateway/channels/yuanbao/constants.py:40`、`src/octop_gateway/channels/yuanbao/channel.py:644-645` |
| 元宝 | `code != 0`（sign-token / download） | 下游失败 | 抛 `RuntimeError` 含 `code`/`msg` | `src/octop_gateway/channels/yuanbao/channel.py:599-601`、`:335` |
| Discord | `Discord attachment exceeds 25 MiB` | 附件超限 | `ValueError` | `src/octop_gateway/channels/discord.py:377-383` |
| Discord | `RuntimeError(self.runtime_error)` | 未连接 | 由 `_target` 抛 | `src/octop_gateway/channels/discord.py:311-314` |
| 企业微信 | `WeCom response_url failed: HTTP ...` | webhook 失败 | 抛 `RuntimeError` | `src/octop_gateway/channels/wecom.py:198-205` |
| 企业微信 | `no ws_client available for proactive send` | 无主动发送通道 | 抛 `RuntimeError` | `src/octop_gateway/channels/wecom.py:208-218` |
| 钉钉 | `group session webhooks do not support uploaded media` | 群媒体不支持 | 抛 `RuntimeError` 阻止误发 | `src/octop_gateway/channels/dingtalk.py:452-453` |

## 3. 事件与降级字面量表

| 字面量 | 语义 | 触发点 | 后续行为 | 锚点 |
|---|---|---|---|---|
| `MessageEventType.ERROR` (`error`) | 失败终态 | processor yield 或异常兜底 | 立即 `break` + `close_event_stream`（5s 超时） | `src/octop_gateway/models.py:138`、`src/octop_gateway/channel.py:929-934`、`:955-963` |
| `An unexpected error occurred.` | ERROR 缺省文本 | `_deliver_event` 且 `event.error` 为空 | 发文本 | `src/octop_gateway/channel.py:1066-1068` |
| `An error occurred while processing your message.` | processor 异常兜底 | `_process_inbound` 捕获异常 | 冲刷 delta 后发送 | `src/octop_gateway/channel.py:951-954` |
| `capability_degraded=True` | 群激活降级 | `activation=always` 但 `visibility != all` | 降为 `mention`，避免重复回复 | `src/octop_gateway/group_context.py:366-372` |
| `allowed_tools=[]` | 工具权限拒绝 | 群 `owner_tools_only` 且非 owner | 宿主运行时过滤工具 | `src/octop_gateway/group_context.py:310-315` |
| `delivery_failed=True` | 投递失败标记（Telegram 内部状态） | `NetworkError` | 阻止后续重复投递 | `src/octop_gateway/channels/telegram/channel.py:537-539`、`:568-575` |
| `[Attachment upload failed]` / `[Image (local file, not deliverable on MQTT)]` | 媒体不可投递标记 | 内联字节但平台不支持 | 发可视文本，不静默丢 | `src/octop_gateway/channels/discord.py:353-357`、`src/octop_gateway/channels/mqtt.py:253-257` |
| `⏳ 思考中...` 等三条 | 超时占位 | `reply_timeout*0.8` 到期 | 随机选一发送 | `src/octop_gateway/constraints.py:63-95`、`src/octop_gateway/channel.py:848-849` |
| `non_owner_blocked_in_group` | 非 owner 命令拦截日志 | `accepts=False` | 静默丢弃，不进 processor | `src/octop_gateway/group_context.py:249-252` |

## 4. 静默丢弃与日志边界

| 场景 | 是否抛错 | 日志级别 | 锚点 |
|---|---|---|---|
| 队列不存在/队满 | 否 | `warning`/`error` | `src/octop_gateway/manager.py:255-269` |
| 单渠道 start/stop 失败 | 否 | `exception` | `src/octop_gateway/manager.py:162-169`、`:206-213` |
| worker 单条消息异常 | 否 | `exception` | `src/octop_gateway/manager.py:762-764` |
| 媒体入站持久化失败 | 否 | `warning` | `src/octop_gateway/channel.py:637-639` |
| 出站媒体缓存失败 | 否 | `debug` | `src/octop_gateway/channel.py:570-577` |
| 事件流清理失败/超时 | 否 | `exception`/`warning` | `src/octop_gateway/utils.py:36-42` |
| typing 回调异常 | 否 | `exception` | `src/octop_gateway/constraints.py:280-282` |

## 5. 共变耦合与修改清单

1. 新增本仓异常：同步抛出点、[API 参考](api-reference.md) 错误分支与 `tests/test_manager.py`。
2. 改下游码翻译：只改对应适配器的封装方法，并同步该 [下游契约页](../integrations/index.md) 的错误翻译表与 `tests/channels/` 同名测试。
3. 改 ERROR 终态语义：同步 `MessageEventType`（`src/octop_gateway/models.py:127-139`）、`close_event_stream`（`src/octop_gateway/utils.py:25-42`）与 [流式事件流程](../business/streaming-and-event-delivery.md)。
4. 改占位文案：同步 `ChannelConstraints.placeholder_texts`（`src/octop_gateway/constraints.py:63-69`）与 [配置手册](configuration.md)。

排障决策树见 [排障 Runbook](../operations/runbook-and-observability.md)。

微信 iLink 的异常类型定义于 `src/octop_gateway/channels/weixin/types.py:105-117`（`WeixinAPIError`），改码需同步其调用方。
