---
kind: downstream-contract
scope: telegram
status: draft
origin: generated
source_paths: [src/octop_gateway/channels/telegram/channel.py, src/octop_gateway/channels/telegram/delivery.py, src/octop_gateway/channels/telegram/format_html.py, src/octop_gateway/channels/telegram/interaction.py, src/octop_gateway/channels/telegram/policy.py, src/octop_gateway/format_tables.py]
symbols: [TelegramChannel, TelegramConfig, RequestScheduler, Interactions, _send_text, _send_rich_table, register_callback]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: []
---

# 下游出向接口契约：Telegram Bot API

Telegram 渠道用 `python-telegram-bot` 长轮询接收更新，出站经 Bot API 发送。表格优先用 `sendRichMessage` 原生富消息，被明确拒绝后才降级为对齐代码块；网络错误不重试，防止歧义重复投递。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点 |
|---|---|---|
| 封装文件 | `src/octop_gateway/channels/telegram/channel.py` | `src/octop_gateway/channels/telegram/channel.py:58-115` |
| 必填凭据 | `bot_token`；可选 `http_proxy`、`show_typing` | `src/octop_gateway/channels/telegram/channel.py:58-101` |
| 长度限制 | 单消息 4096，发送分块 4000，媒体 50 MiB | `src/octop_gateway/channels/telegram/channel.py:43-45` |
| typing | `show_typing=True` 时 `sendChatAction(typing)`，保活 4 秒 | `src/octop_gateway/channels/telegram/channel.py:160-168`、`:515-531` |
| 请求节流 | `RequestScheduler.acquire(chat)` 按 chat 限流 | `src/octop_gateway/channels/telegram/delivery.py:18-61` |
| 成功判定 | Bot API 返回对象；格式化 `BadRequest` 可降级，网络错误不重试 | `src/octop_gateway/channels/telegram/channel.py:549-575` |

## 2. 本仓上游调用方反查表

| 封装方法 | 上游调用方 | 所属业务流 | 调用点锚点 |
|---|---|---|---|
| `_send_text` | `_deliver_event`、`_send_content` | [WF-03 流式投递](../../business/streaming-and-event-delivery.md) | `src/octop_gateway/channels/telegram/channel.py:614-682` |
| `_send_rich_table` | `_send_text` | [WF-03 流式投递](../../business/streaming-and-event-delivery.md) | `src/octop_gateway/channels/telegram/channel.py:540-541` |
| `_send_media` | `_send_content` | [WF-05 媒体生命周期](../../business/media-lifecycle.md) | `src/octop_gateway/channels/telegram/channel.py:683-719` |
| `register_callback` / `send_buttons` | 宿主代码 | [WF-04 主动推送](../../business/proactive-push.md) | `src/octop_gateway/channels/telegram/channel.py:772-827` |
| `_process_inbound` / `_stream_events` | `BaseChannel` 模板钩子 | [WF-03 流式投递](../../business/streaming-and-event-delivery.md) | `src/octop_gateway/channels/telegram/channel.py:909-1003` |

## 3. 封装方法总清单

| 序号 | 方法 | 下游 API | 读写 | 幂等/重试 | 定义锚点 |
|---|---|---|---|---|---|
| 1 | `_send_text` | `sendMessage` / `editMessageText` | 写 | 格式化错误降级纯文本 | `src/octop_gateway/channels/telegram/channel.py:533-575` |
| 2 | `_send_rich_table` | `sendRichMessage` / `editMessageText` | 写 | 明确拒绝才降级 | `src/octop_gateway/channels/telegram/channel.py:577-612` |
| 3 | `_send_media` | `sendPhoto` / `sendDocument` / `sendAudio` | 写 | 网络错误不重试 | `src/octop_gateway/channels/telegram/channel.py:700-718` |
| 4 | `send_typing` | `sendChatAction` | 写 | 失败仅 debug 日志 | `src/octop_gateway/channels/telegram/channel.py:515-531` |
| 5 | `register_callback` / `_handle_callback` | `answerCallbackQuery` | 写 | 用户/话题校验 | `src/octop_gateway/channels/telegram/channel.py:772-827`、`:828-892` |

## 4. 逐方法请求字典与响应解包

### 4.1 `_send_text` 选项字典

`_send_options` 组装（`src/octop_gateway/channels/telegram/channel.py:501-513`）：

| 键 | 类型 | 条件 | 值来源 | 行号 |
|---|---|---|---|---|
| `disable_notification` | `bool` | 必填 | `config.disable_notification` | `src/octop_gateway/channels/telegram/channel.py:503` |
| `protect_content` | `bool` | 必填 | `config.protect_content` | `src/octop_gateway/channels/telegram/channel.py:504` |
| `message_thread_id` | `int` | metadata 含该键 | `subject.metadata["message_thread_id"]` | `src/octop_gateway/channels/telegram/channel.py:506-507` |
| `reply_parameters` | `ReplyParameters` | `config.reply_to_message` 且有源消息 ID | `ReplyParameters(message_id=int(source), allow_sending_without_reply=True)` | `src/octop_gateway/channels/telegram/channel.py:508-510` |
| `link_preview_options` | `LinkPreviewOptions` | `text=True` | `is_disabled=not config.link_preview` | `src/octop_gateway/channels/telegram/channel.py:511-512` |

发送时 `chat_id = int(metadata.chat_id or subject.subject_id)`，文本经 `markdown_to_telegram_html` 与 `split_telegram_html(limit=4000)` 后带 `parse_mode="HTML"` 发送（`src/octop_gateway/channels/telegram/channel.py:536-557`）。`BadRequest` 且判定为格式错误时降级纯文本；`NetworkError` 标记 `delivery_failed` 并抛出，不重试（`src/octop_gateway/channels/telegram/channel.py:558-575`）。

### 4.2 富消息表格字典

`data = {"chat_id": chat, "rich_message": {"markdown": text}}`；就地编辑时追加 `message_id` 与 `reply_markup=InlineKeyboardMarkup([])` 并走 `editMessageText`，否则合并 `_send_options` 走 `sendRichMessage`（`src/octop_gateway/channels/telegram/channel.py:579-597`）。仅 `BadRequest`、`EndPointNotFound`、`InvalidToken` 触发降级；`NetworkError` 不重试（`:596-604`）。

### 4.3 回调与交互

`Interactions.register` 保存 token → callback 映射，`invoke` 校验 `user` 与 `chat` 后调用（`src/octop_gateway/channels/telegram/interaction.py:32-71`）；`register_callback(..., settle=False)` 把键盘清理交给调用方，用于流式 Stop 控件（`src/octop_gateway/channels/telegram/channel.py:772-796`）。允许列表与提及裁剪由 `should_accept_message`、`strip_own_mention` 处理（`src/octop_gateway/channels/telegram/policy.py:42-125`）。

### 4.4 错误与降级翻译

| 条件 | 行为 | 锚点 |
|---|---|---|
| 格式化错误 | 纯文本重发，不视为投递失败 | `src/octop_gateway/channels/telegram/channel.py:558-567` |
| 明确 API 拒绝 | 富表格降级对齐代码块 | `src/octop_gateway/channels/telegram/channel.py:596-600` |
| `NetworkError` | 标 `delivery_failed=True` 并抛出，避免重复投递 | `src/octop_gateway/channels/telegram/channel.py:568-575` |
| 相册合并 | `_flush_album` 延迟 0.35 秒聚合同组媒体 | `src/octop_gateway/channels/telegram/channel.py:353-381` |

## 5. 共变耦合与修改清单

- 改发送选项：同步 `_send_options`（`src/octop_gateway/channels/telegram/channel.py:501-513`）与 `tests/channels/test_telegram.py`、`tests/channels/test_telegram_presentation.py`。
- 改富表格策略：同步 `has_gfm_table` / `convert_markdown_tables`（`src/octop_gateway/format_tables.py:80-129`）与 `tests/channels/test_telegram_formatting.py`。
- 改回调权限：同步 `src/octop_gateway/channels/telegram/interaction.py:32-71`、`src/octop_gateway/channels/telegram/policy.py:42-125` 与 `tests/channels/test_telegram_activation.py`。

Markdown 表格转换细节见 [参数组装与字段映射](../topology-and-mapping.md)。

HTML 转换与分块由 `src/octop_gateway/channels/telegram/format_html.py:109-177` 实现，改分块需同步 `tests/channels/test_telegram_formatting.py`。
