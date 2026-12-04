---
kind: component
scope: runtime-infrastructure
status: draft
origin: generated
source_paths: [src/octop_gateway/constraints.py, src/octop_gateway/group_context.py, src/octop_gateway/push_routing.py, src/octop_gateway/utils.py, src/octop_gateway/media.py]
symbols: [ChannelConstraints, RateLimiter, ReplyTimeoutGuard, TypingKeepalive, GroupContextManager, Debouncer]
upstream: [architecture/index.md, core-engine.md]
downstream: [business/group-conversation-policy.md, contracts/configuration.md]
---

# 运行时基础设施：限流、超时、群策略与推送路由

四个横切模块为所有渠道提供同一套语义：`constraints.py` 控制出站节奏与超时兜底，`group_context.py` 决定群消息是否触发 Agent 轮次，`push_routing.py` 区分被动回复与主动推送元数据，`utils.py` 提供消息合并与事件流清理。

## 1. 组件定位与约束默认值

| 组件 | 核心类 / 函数 | 默认值 | 源码锚点 |
|---|---|---|---|
| 限流 | `RateLimiter(max_calls, window_seconds)` | 由各渠道 `_default_constraints` 提供 | `src/octop_gateway/constraints.py:128-177` |
| 回复超时 | `ReplyTimeoutGuard(timeout, on_timeout)` | `reply_timeout=0.0`（不启用）、`timeout_strategy="none"` | `src/octop_gateway/constraints.py:44-59`、`:185-233` |
| 占位文案 | `ChannelConstraints.placeholder_text` | 三条随机：`⏳ 思考中...` 等 | `src/octop_gateway/constraints.py:63-95` |
| typing 保活 | `TypingKeepalive(interval, send_typing)` | `typing_keepalive_interval=0.0`（关闭） | `src/octop_gateway/constraints.py:241-282` |
| 工具提示 | `tool_hint_message` | `show_tool_hints=True`、模板 `🔧 Calling tool: {tool_name}` | `src/octop_gateway/constraints.py:72-81`、`:98-110` |
| 群策略 | `GroupContextPolicy` | `enabled=False`、`visibility=auto`、`activation=mention`、`history=recent(10,300s)` | `src/octop_gateway/group_context.py:102-115` |
| 消息合并 | `merge_messages` | 拼接 content、最早时间戳、工具上限取交集 | `src/octop_gateway/utils.py:89-124` |
| 防抖 | `Debouncer(delay, callback)` | 每 key 独立定时器，最近一次覆盖 | `src/octop_gateway/utils.py:132-188` |

## 2. 限流与超时精确规则表

| 规则项 | 精确实现 | 源码锚点 |
|---|---|---|
| 滑动窗口 | `deque` 存 `time.monotonic()`；`now - ts >= window` 淘汰；满额时 `sleep(window - (now - oldest))` 后再淘汰 | `src/octop_gateway/constraints.py:146-165` |
| 槽位一次获取 | `reply_*`/`push_*` 各调 `_acquire_rate_slot()` 一次；子类内部只调 `_send_*` | `src/octop_gateway/channel.py:364-393`、`:422-448` |
| 超时提前量 | `sleep(timeout * 0.8)` 后触发 `on_timeout`；因此占位消息在硬截止前送出 | `src/octop_gateway/constraints.py:225-233` |
| 占位策略 | `timeout_strategy == "placeholder"` 时经 `_rate_limited_send` 发送随机占位文本；`"none"` 无动作 | `src/octop_gateway/channel.py:841-854` |
| typing 回调隔离 | 回调异常记日志但不终止 keepalive 任务；`stop()` 取消任务 | `src/octop_gateway/constraints.py:260-282` |
| 事件流清理 | `close_event_stream` 调 `aclose()`，`asyncio.timeout(5.0)` 防卡死 | `src/octop_gateway/utils.py:25-42` |

## 3. 群策略判定表（精确布尔条件）

| 判定 | 条件 | 结果 | 源码锚点 |
|---|---|---|---|
| 是否群消息 | `metadata.chat_type == "group"` 或 `channel_subject.chat_type == "group"` | 否则所有保护跳过 | `src/octop_gateway/group_context.py:254-258` |
| 命令保护 | 群消息 && `owner_commands_only` && 文本匹配 `^\s*/([a-zA-Z][\w-]*)(?:\s[\s\S]*)?$` 且命令名在 34 个内置集合内 | `protects_command=True`，禁止与他人的消息合并 | `src/octop_gateway/group_context.py:26-64`、`:235-238`、`:271-273` |
| 准入 | 非 owner 命令 → `accepts=False`，在宿主回调与媒体下载前静默丢弃 | 记 `non_owner_blocked_in_group` 调试日志 | `src/octop_gateway/group_context.py:244-253`、`:260-268` |
| 工具保护 | 群消息 && `owner_tools_only` && 非 owner → `allowed_tools=[]` | 可继续聊天，工具被运行时拒绝；`enabled=false` 仍生效 | `src/octop_gateway/group_context.py:240-242`、`:310-315` |
| 激活降级 | `activation=always` 但 `visibility != all` | 降为 `mention` 并置 `capability_degraded=True` | `src/octop_gateway/group_context.py:366-372` |
| 被动缓冲 | 不触发且 `visibility != mention_only` 且 `history=recent` | 写入有界 deque，超 `history_limit` 弹头；TTL 过期清空 | `src/octop_gateway/group_context.py:325-328`、`:401-441` |
| 回复后清理 | `processing_succeeded=True` && `clear_after_reply=True` | `pop(conversation_id)` 一次性清空 | `src/octop_gateway/group_context.py:379-386` |

## 4. 推送元数据剥离清单

`EPHEMERAL_PUSH_META` 共 16 键：`msg_id`、`msg_idx`、`ref_msg_idx`、`reply_to_bot`、`reply_quote_text`、`reply_to_sender_id`、`message_id`、`source_message_id`、`reply_to_message_id`、`reply_to_text`、`reply_to_is_own_bot`、`_frame`、`_ws_client`、`response_url`、`context_token`、`webhook_url`（`src/octop_gateway/push_routing.py:8-27`，剥离入口 `:49-53`）。`alias_subject_fields` 在缺键时用 `subject_id` 回填路由字段（`:30-40`）；iLink 的持久 context token 另存 `weixin_context_token`（`:43-46`）。

## 5. 共变耦合与修改清单

- **改限流默认值**：同步各渠道 `_default_constraints`（如 `src/octop_gateway/channels/mqtt.py:95-100`）、`tests/test_constraints.py`、[配置手册](../contracts/configuration.md)。
- **改群命令清单**：`_OCTOP_COMMANDS` (`src/octop_gateway/group_context.py:27-64`) 必须与宿主 Octop 的 slash catalog 同步，并跑 `tests/test_group_context.py` 与 `tests/channels/test_qq_group_commands.py`。
- **改推送剥离键**：同步 `BaseChannel.resolve_push_subject` (`src/octop_gateway/channel.py:397-416`)、各渠道 `_enrich_push_metadata`（如 `src/octop_gateway/channels/wecom.py:153-156`）、`tests/test_push_routing.py` 与 [主动推送流程](../business/proactive-push.md)。
- **改消息合并**：`merge_messages` (`src/octop_gateway/utils.py:89-124`) 影响 `allowed_tools` 交集与元数据基座，必须同步 `tests/test_utils.py` 与 [群会话策略](../business/group-conversation-policy.md)。

完整配置键见 [配置项全集](../contracts/configuration.md)；机制失效排障见 [排障 Runbook](../operations/runbook-and-observability.md)。

存储边界的权威接口定义在 `src/octop_gateway/media.py:19`（`MediaBackend`），更换实现时须同步 [媒体后端契约](../integrations/downstream/media-backend.md)。
