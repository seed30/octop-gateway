---
kind: panorama
scope: glossary
status: draft
origin: generated
source_paths: [src/octop_gateway/models.py, src/octop_gateway/channel.py, src/octop_gateway/group_context.py, src/octop_gateway/channels/__init__.py]
symbols: [InboundMessage, MessageEvent, MessageEventType, ContentPart, ChannelSubject, GroupContext, ChannelKind]
upstream: [INDEX.md]
downstream: [business/domain-models/index.md, contracts/api-reference.md]
---

# 领域术语与代码符号精确映射表

本表把「用户消息、机器人回复、群聊、会话、渠道」等自然语言需求词精确翻译为 `octop_gateway` 的类名与字段名；所有定义以源码行号为准，修改前必须 `Read` 复核。

## 1. 自然语言术语 ↔ 源码符号映射字典

| 需求常见叫法（别名/缩写） | 精确技术与业务定义 | 源码对应类 / 字段 / 枚举 | 权威定义位置（`路径:行号`） |
|---|---|---|---|
| 用户消息 / 入站消息 / 原始事件 | 平台原生载荷经 `parse_inbound` 归一化后的统一模型 | `InboundMessage` | `src/octop_gateway/models.py:168-201` |
| 机器人回复 / 出站事件 / 流式事件 |  processor 产出的异构事件流，含文本、思考、工具、终态 | `MessageEvent` / `MessageEventType` | `src/octop_gateway/models.py:204-305` / `src/octop_gateway/models.py:127-139` |
| 完整消息 / 分片 / 思考 /  flush / 结束 | 事件类型字面量，决定 channel 的缓冲与发送策略 | `MESSAGE`、`DELTA`、`THINKING`、`THINKING_DELTA`、`FLUSH`、`COMPLETED`、`ERROR` | `src/octop_gateway/models.py:127-139` |
| 内容块 / 富媒体 / 附件 | Pydantic 判别联合，按 `type` 字段区分五类内容 | `ContentPart` / `ContentType` | `src/octop_gateway/models.py:21-28` / `src/octop_gateway/models.py:116-119` |
| 文本 / 图片 / 视频 / 音频 / 文件 | 内容类型枚举值 | `TextContent`、`ImageContent`、`VideoContent`、`AudioContent`、`FileContent` | `src/octop_gateway/models.py:31` / `:38` / `:66` / `:83` / `:99` |
| 字节源优先级 | 内联 base64 > MediaBackend 键 > 远程 URL | `ImageContent.data` / `local_path` / `url` | `src/octop_gateway/models.py:38-63`、`src/octop_gateway/channel.py:521-579` |
| 回复目标 / 会话目标 / 路由句柄 | 主动推送与所有出站发送的统一目标对象，携带平台路由元数据 | `ChannelSubject` | `src/octop_gateway/models.py:313-334` |
| 用户身份（群内作者） | 群消息作者保留在 `metadata.sender_id`，不设 `InboundMessage.sender_id` | `InboundMessage.metadata` | `src/octop_gateway/models.py:168-186` |
| 连接会话 / 长连接会话 | 平台连接实例标识，断线重连后变化，**不是**用户身份 | `InboundMessage.channel_session_id` | `src/octop_gateway/models.py:181` |
| 渠道 / 平台 / 适配器 | 十种内置平台实现的类型枚举 | `ChannelKind`、`SUPPORTED_CHANNEL_KINDS`、`BUILTIN_CHANNELS` | `src/octop_gateway/channels/__init__.py:26-46`、`:126` |
| 处理器 / 机器人逻辑 | 用户提供的异步生成器，输入 `InboundMessage`、产出 `MessageEvent` | `MessageProcessor` | `src/octop_gateway/channel.py:52-53` |
| 群可见性 / 群激活 | 平台授予的可见范围与机器人自身的回复触发条件，二者正交 | `GroupVisibility` / `GroupActivation` | `src/octop_gateway/group_context.py:79-93` |
| 被动群上下文 / 历史缓冲 | 未触发回复的群消息短期缓存，不进入持久化会话 | `GroupContext` / `GroupContextMessage` | `src/octop_gateway/models.py:147-165` |
| 工具权限上限 | 单次调用的工具白名单；`None` 继承，`[]` 拒绝全部 | `InboundMessage.allowed_tools` | `src/octop_gateway/models.py:184-185` |
| 能力降级 | 请求 `always` 激活但未授予 `all` 可见性时安全降级为 `mention` 并置位 | `GroupContext.capability_degraded` | `src/octop_gateway/group_context.py:366-372` |
| 限流槽 / 节流 | 每次用户可见消息获取一个令牌，子类内部不得重复获取 | `BaseChannel._acquire_rate_slot` | `src/octop_gateway/channel.py:364-372` |

## 2. 易混概念严格辨析

| 概念 A | 概念 B | 关键差异与混用后果 | 对照源码锚点 |
|---|---|---|---|
| `channel_subject.subject_id`（DM 为用户 ID、群为会话 ID） | `metadata.sender_id`（群内作者） | 前者决定回复投递目标与串行化键；后者仅用于归属与权限判定。把作者写进 `subject_id` 会让全群共享线程失效 | `src/octop_gateway/models.py:168-175`、`src/octop_gateway/channel.py:1134-1143` |
| `channel_session_id`（连接会话） | `tenant_id`（租户） | 前者每次重连变化且不持久；后者用于多租户隔离。混用会导致跨账号会话错乱 | `src/octop_gateway/models.py:179-181`、`src/octop_gateway/manager.py:766-769` |
| `DELTA` 分片 | `MESSAGE` 完整消息 | 分片在 `delta_buffer` 累积直到 `COMPLETED`/`FLUSH` 才合并发送；`MESSAGE` 直接投递。误用会导致重复发送或丢失 | `src/octop_gateway/channel.py:869-934` |
| `show_thinking` 约束 | `<think>` 标签清洗 | 前者处理结构化 `THINKING_DELTA` 事件；后者是旧版纯文本回退，现代链路下为空操作 | `src/octop_gateway/channel.py:978-1034` |
| 主动推送 `push_*` | 被动回复 `reply_*` | 推送先 `resolve_push_subject` 剥离回合级元数据；回复直接携带入站 `subject.metadata` | `src/octop_gateway/channel.py:397-448`、`src/octop_gateway/push_routing.py:49-53` |
| `MediaBackend` 键 `local_path` | 文件系统真实路径 | `local_path` 是不透明后端键，只有 `get_local_path` 能解析为路径；直接 `open()` 在非文件后端必然失败 | `src/octop_gateway/media.py:19-47` |
| 内置渠道 `BUILTIN_CHANNELS` | 插件注册 `register_channel_kind` | 内置 kind 不可覆盖；插件仅同 owner 可重载；`SUPPORTED_CHANNEL_KINDS` 是内置快照 | `src/octop_gateway/channels/__init__.py:137-175` |

## 3. 代码命名与枚举惯例

- **常量前缀**：模块级私有常量用 `_` 前缀加全大写，如 `_API_BASE`、`_DEDUP_MAX_SIZE`、`_TOKEN_REFRESH_INTERVAL`（`src/octop_gateway/channels/feishu.py:47-84`）。
- **渠道注册单一来源**：`_CHANNEL_MAP` 为构造真源，`_CLASS_NAMES` 映射类名，`ChannelKind` 为规范枚举，parity 测试守卫漂移（`src/octop_gateway/channels/__init__.py:12-59`）。
- **事件类型字面量**：`MessageEventType` 为 `StrEnum`，全部小写蛇形，如 `thinking_delta`、`tool_start`（`src/octop_gateway/models.py:127-139`）。
- **群策略布尔常量**：`owner_commands_only` 默认 `True`、`owner_tools_only` 默认 `False`，且 `enabled=false` 时权限保护仍生效（`src/octop_gateway/group_context.py:102-115`、`src/octop_gateway/group_context.py:244-253`）。

## 4. 共变耦合与修改清单

1. 术语对应的源码符号变更：先改源码，再同步本表第 1 节的锚点行号，并复核 [消息模型](../business/domain-models/message-model.md) 与 [事件与主题模型](../business/domain-models/event-and-subject.md)。
2. 新增渠道 kind：同步 `_CHANNEL_MAP`/`ChannelKind`（`src/octop_gateway/channels/__init__.py:12-42`）与本表「渠道」词条，跑 `tests/channels/test_channel_registration.py`。
3. 改群策略枚举：同步 `GroupVisibility`/`GroupActivation`/`GroupHistoryMode`（`src/octop_gateway/group_context.py:79-99`）、[群会话策略](../business/group-conversation-policy.md) 与 [配置手册](../contracts/configuration.md)。
4. 改字节源优先级：同步 `load_media_bytes`（`src/octop_gateway/channel.py:521-579`）、本表「字节源优先级」词条与 [媒体生命周期](../business/media-lifecycle.md)。

完整字段字典见 [核心领域与数据模型](../business/domain-models/index.md)，调用侧契约见 [入向接口参考](../contracts/api-reference.md)。
