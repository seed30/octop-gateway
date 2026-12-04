---
kind: mapping
scope: topology-and-mapping
status: draft
origin: generated
source_paths: [src/octop_gateway/models.py, src/octop_gateway/channel.py, src/octop_gateway/push_routing.py, src/octop_gateway/manager.py, src/octop_gateway/channels/feishu.py, src/octop_gateway/channels/dingtalk.py, src/octop_gateway/channels/qq/channel.py, src/octop_gateway/channels/weixin/api.py, src/octop_gateway/channels/yuanbao/channel.py, src/octop_gateway/channels/wecom.py, src/octop_gateway/channels/mqtt.py]
symbols: [InboundMessage, ChannelSubject, resolve_push_subject, _send_text, _post_json]
upstream: [integrations/index.md, contracts/api-reference.md]
downstream: [integrations/downstream/feishu.md, integrations/downstream/dingtalk.md, integrations/downstream/qq.md, integrations/downstream/weixin.md, integrations/downstream/yuanbao.md]
---

# 参数组装与字段映射：入站 DTO → 转换器 → 下游字典键

本页把「宿主传入的 `ChannelSubject`/`ContentPart`」与「发往各下游平台的字典键」一一对照。所有字典键均为源码字面量，修改前必须 `Read` 对应行复核；渠道注册与动态装配的入口位于 `src/octop_gateway/manager.py:369-522`（`add_channel`），新增平台字段须先核对此处。

## 1. 统一中间模型 → 下游平台字段映射速查

| 统一字段（`src/octop_gateway/models.py`） | 飞书 | 钉钉 | QQ | 微信 iLink | 元宝 | MQTT |
|---|---|---|---|---|---|---|
| `ChannelSubject.subject_id` | `receive_id`（`src/octop_gateway/channels/feishu.py:860-865`） | `userIds[0]`（`src/octop_gateway/channels/dingtalk.py:394-399`） | URL 路径 `/v2/users/{openid}/messages`（`src/octop_gateway/channels/qq/channel.py:1568-1588`） | `msg.to_user_id`（`src/octop_gateway/channels/weixin/api.py:168-179`） | `to_account`（`src/octop_gateway/channels/yuanbao/protocol.py:250`） | topic 模板 `{client_id}`（`src/octop_gateway/channels/mqtt.py:238-240`） |
| 文本 `TextContent.text` | `content`（JSON 字符串，`src/octop_gateway/channels/feishu.py:861-865`） | `msgParam.content` / `markdown.text`（`src/octop_gateway/channels/dingtalk.py:387-399`） | `content` + `markdown.content`（`src/octop_gateway/channels/qq/channel.py:488-492`） | `item_list[].text_item.text`（`src/octop_gateway/channels/weixin/api.py:155-160`） | `encode_text_body`（`src/octop_gateway/channels/yuanbao/protocol.py:192`） | `publish(topic, text)`（`src/octop_gateway/channels/mqtt.py:240`） |
| 媒体 `ImageContent` | `image_key`（`src/octop_gateway/channels/feishu.py:902-931`） | `mediaId` → `photoURL`（`src/octop_gateway/channels/dingtalk.py:434-447`） | `file_data` base64 或公网 URL（`src/octop_gateway/channels/qq/channel.py:542-628`） | CDN `uploadurl` + `media` 引用（`src/octop_gateway/channels/weixin/channel.py:442-594`） | COS URL → `TIMImageElem`（`src/octop_gateway/channels/yuanbao/channel.py:174-238`） | 文本标记 `[Image: url]`（`src/octop_gateway/channels/mqtt.py:250-257`） |
| 路由元数据 | `receive_id_type` 由 `_resolve_receive_id_type` 推导（`src/octop_gateway/channels/feishu.py:1359`） | `conversation_type` 决定是否可发媒体（`src/octop_gateway/channels/dingtalk.py:452-453`） | `msg_id`/`msg_seq`（`src/octop_gateway/channels/qq/channel.py:1502-1513`） | `context_token`（`src/octop_gateway/channels/weixin/api.py:168-176`） | `msg_id`/`seq_no`（`src/octop_gateway/channels/yuanbao/channel.py:648-670`） | `metadata.client_id`（`src/octop_gateway/channels/mqtt.py:268-272`） |

## 2. 关键转换器与值来源规则

| 转换器 | 输入 | 输出字典键 | 精确规则 | 源码锚点 |
|---|---|---|---|---|
| `ChannelConfig.from_dict` | 宿主配置 dict | 平台 Config 字段 | 字符串 `strip()`；别名键仅在正键缺省时生效；未知键忽略 | `src/octop_gateway/channel.py:96-136` |
| `GroupContextConfig.from_dict` | `group_context` dict | 策略字段与 `groups` 覆盖 | `owner_ids` 去重去空；bool 字段强校验 | `src/octop_gateway/group_context.py:140-160` |
| `resolve_push_subject` | 稀疏 `ChannelSubject` | 完整路由 metadata | 合并已知主题 → 平台回填 → 剥离 16 个回合键 | `src/octop_gateway/channel.py:397-416`、`src/octop_gateway/push_routing.py:49-53` |
| `_resolve_send_routing` | `ChannelSubject` | `(msg_type, meta)` | C2C/group/channel/direct 四类，决定 QQ REST 端点 | `src/octop_gateway/channels/qq/channel.py:418-443`、`:1568-1590` |
| `_send_options` | `ChannelSubject` + TelegramConfig | `disable_notification`、`protect_content`、`message_thread_id`、`reply_parameters`、`link_preview_options` | 仅当 metadata 含对应键时写入 | `src/octop_gateway/channels/telegram/channel.py:501-513` |
| `_wechat_uin` | 随机数 | 请求头 `X-WECHAT-UIN` | `base64(struct.pack(">I", random.getrandbits(32)))` | `src/octop_gateway/channels/weixin/api.py:58-93` |
| `_compute_signature` | app_secret + nonce + timestamp + app_key | `payload.signature` | 用于元宝 sign-token 请求 | `src/octop_gateway/channels/yuanbao/channel.py:569-577`、`src/octop_gateway/channels/yuanbao/utils.py:19-23` |
| `merge_messages` | 多条 `InboundMessage` | 合并后 content/metadata/timestamp/allowed_tools | 文本按出现顺序拼接；元数据后者仅补缺键；工具权限取交集 | `src/octop_gateway/utils.py:89-124` |

## 3. 入站 DTO 组装链（平台 → 统一模型）

| 平台 | 解析函数 | `channel_subject.subject_id` 来源 | `metadata` 关键键 | 源码锚点 |
|---|---|---|---|---|
| 飞书 | `parse_inbound`（`src/octop_gateway/channels/feishu.py:1042`） | `open_id` 或 `chat_id` | `msg_id`、`chat_type`、`bot_mentioned`、`mentions` | `src/octop_gateway/channels/feishu.py:1042-1133` |
| 钉钉 | `parse_inbound`（`src/octop_gateway/channels/dingtalk.py:544`） | `senderStaffId` / `conversationId` | `sessionWebhook`、`conversationType`、`msgtype` | `src/octop_gateway/channels/dingtalk.py:544-612` |
| QQ | `parse_inbound`（`src/octop_gateway/channels/qq/channel.py:1070`） | `author.member_openid` / `group_openid` / `channel_id` | `msg_id`、`msg_type`、`group_openid`、`bot_mentioned` | `src/octop_gateway/channels/qq/channel.py:1070-1177` |
| 微信 iLink | `parse_inbound`（`src/octop_gateway/channels/weixin/channel.py:698`） | `from_user_id` | `context_token`、`message_id`、`chat_type` | `src/octop_gateway/channels/weixin/channel.py:698-787` |
| 元宝 | `_parse_yuanbao_message`（`src/octop_gateway/channels/yuanbao/channel.py:841`） | `from_account` | `msg_id`、`group_id`、`msg_type` | `src/octop_gateway/channels/yuanbao/channel.py:841-949` |
| Telegram | `parse_inbound`（`src/octop_gateway/channels/telegram/channel.py:720`） | `chat.id` | `chat_id`、`message_id`、`message_thread_id`、`sender_id` | `src/octop_gateway/channels/telegram/channel.py:720-765` |
| Discord | `parse_inbound`（`src/octop_gateway/channels/discord.py:257`） | 群为 `channel.id`，DM 为 `author.id` | `chat_id`、`sender_id`、`message_id`、`bot_mentioned` | `src/octop_gateway/channels/discord.py:257-309` |
| 小艺 | `parse_inbound`（`src/octop_gateway/channels/xiaoyi/channel.py:696`） | `session_id` | `session_id`、`task_id`、`message_id` | `src/octop_gateway/channels/xiaoyi/channel.py:696-725` |
| MQTT | `parse_inbound`（`src/octop_gateway/channels/mqtt.py:259`） | `client_id` | `client_id`、`topic`、`raw_payload` | `src/octop_gateway/channels/mqtt.py:259-286` |
| WeCom | `parse_inbound`（`src/octop_gateway/channels/wecom.py:554`） | `chat_id` | `_frame`、`_ws_client`、`response_url`、`chat_id` | `src/octop_gateway/channels/wecom.py:554-670` |

## 4. 共变耦合与修改清单

1. 统一模型新增字段：改 `src/octop_gateway/models.py:168-201` → 逐个核对上表全部 `parse_inbound` → 更新 `merge_messages`（`src/octop_gateway/utils.py:89-124`）→ 同步 [消息模型](../business/domain-models/message-model.md)。
2. 下游请求字典新增键：只改对应平台的 `_send_*` 或专用封装（如 `src/octop_gateway/channels/feishu.py:840-884`）→ 更新 [对应下游契约](downstream/feishu.md) → 跑 `tests/channels/` 同名测试。
3. 推送元数据规则变化：改 `src/octop_gateway/push_routing.py:8-53` → 同步 `resolve_push_subject`（`src/octop_gateway/channel.py:397-416`）与各 `_enrich_push_metadata` → 跑 `tests/test_push_routing.py`。
4. 新增平台：先登记 [集成总览](index.md) 与 [认知边界声明](../operations/boundary.md)，再补本表对应列与下游契约页。

全量下游字典见 [集成总览](index.md) 与 [错误码字典](../contracts/error-codes.md)。
