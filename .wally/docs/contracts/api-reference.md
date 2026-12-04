---
kind: api-contract
scope: inbound-api
status: draft
origin: generated
source_paths: [src/octop_gateway/__init__.py, src/octop_gateway/manager.py, src/octop_gateway/channel.py, src/octop_gateway/models.py, src/octop_gateway/channels/__init__.py, src/octop_gateway/channels/qq/login_qr.py, src/octop_gateway/channels/weixin/login_qr.py]
symbols: [ChannelManager, BaseChannel, MessageEvent, register_channel_kind, QQBotQRLogin, WeixinQRLogin]
upstream: [INDEX.md]
downstream: [integrations/topology-and-mapping.md, contracts/error-codes.md]
---

# 入向接口契约全集（Public SDK Reference）

**形态声明**：本仓是 Python 库，源码中**没有 HTTP Server 路由、RPC Service、MCP Tool 或 CLI 子命令**。对外入向接口即包导出的公共 SDK API（`src/octop_gateway/__init__.py:15-88`），由宿主进程直接调用。所有端点名均为符号名而非 URL；禁止在文档中臆造 HTTP 路由。

## 1. 公共协议与包络规范

| 维度 | 精确实现规则 | 源码锚点 |
|---|---|---|
| 分发方式 | 宿主调用 `ChannelManager` 方法；平台事件经 `BaseChannel.enqueue` 进入异步队列 | `src/octop_gateway/manager.py:66-122`、`src/octop_gateway/channel.py:1173-1178` |
| 核心处理器签名 | `MessageProcessor = Callable[[InboundMessage], AsyncIterator[MessageEvent]]` | `src/octop_gateway/channel.py:52-53` |
| 统一入参 | `InboundMessage`（Pydantic 模型） | `src/octop_gateway/models.py:168-201` |
| 统一出参 | `AsyncIterator[MessageEvent]`（十类事件） | `src/octop_gateway/models.py:204-305` |
| 鉴权 | 无本仓鉴权；凭据通过各平台 Config 传入，缺失抛结构化 `ChannelCredentialsError` | `src/octop_gateway/channel.py:159-169` |
| 错误约定 | 参数错误 `ValueError`；凭据缺失 `ChannelCredentialsError`；下游失败多记日志且返回兜底 | `src/octop_gateway/manager.py:487-506`、`src/octop_gateway/channel.py:159-169` |

## 2. 全量入向接口路由总表

### 2.1 `ChannelManager`（`src/octop_gateway/manager.py`）

| 方法 | 签名要点 | 执行模式 | 错误分支 | 锚点 |
|---|---|---|---|---|
| `__init__` | `channels=None, workers_per_channel=4, queue_maxsize=1000, media_backend=None, constraints=None, processor=None, on_pre_lock=None, control_message_predicate=None, interrupt_message_predicate=None` | 同步构造 | — | `src/octop_gateway/manager.py:89-122` |
| `start` | `async start() -> None` | 异步，启动全部渠道与 worker | 单渠道失败仅记日志 | `src/octop_gateway/manager.py:132-184` |
| `stop` | `async stop() -> None` | 异步，取消任务并停机 | 单渠道失败仅记日志 | `src/octop_gateway/manager.py:186-217` |
| `set_pre_lock_handler` | `(handler: PreLockHandler \| None) -> None` | 同步 | — | `src/octop_gateway/manager.py:124-126` |
| `set_constraints` | `(**kwargs) -> None`，按字段 `setattr` 到所有渠道 | 同步热更新 | 未知键忽略 | `src/octop_gateway/manager.py:223-243` |
| `enqueue` | `(channel_id: str, payload: Any) -> None` | 线程安全同步 | 无队列/队满记日志丢弃 | `src/octop_gateway/manager.py:249-269` |
| `push_text` | `async (channel_id, subject, text) -> None` | 异步 | 渠道不存在抛 `ValueError` | `src/octop_gateway/manager.py:317-327` |
| `push_content` | `async (channel_id, subject, parts) -> None` | 异步 | 同上 | `src/octop_gateway/manager.py:329-339` |
| `run_in_session` | `async (channel_id, session_key, operation) -> T` | 异步，持会话锁 | 渠道不存在或空 key 抛 `ValueError` | `src/octop_gateway/manager.py:341-359` |
| `get_channel` | `(channel_id) -> BaseChannel \| None` | 同步 | — | `src/octop_gateway/manager.py:365-367` |
| `add_channel` | `async (channel_type_or_instance=None, config=None, *, channel_type=None, tenant_id=None, processor=None, channel_id=None, **kwargs) -> str` | 异步注册 | 未知 kind、缺 processor、凭据缺失、重复 ID | `src/octop_gateway/manager.py:369-522` |
| `probe_channel` | `async (channel_type, config, *, tenant_id=None, channel_id=None, processor=None) -> None` | 异步探测后关闭 | 凭据/类型错误 | `src/octop_gateway/manager.py:576-631` |
| `remove_channel` | `async (channel_id) -> None` | 异步 | 不存在则 no-op | `src/octop_gateway/manager.py:682-699` |
| `channel_ids` | property -> `list[str]` | 同步 | — | `src/octop_gateway/manager.py:701-704` |
| `list_subjects` | `(channel_id) -> list[Any]` | 同步 | 不存在返回 `[]` | `src/octop_gateway/manager.py:817-822` |
| `list_all_users` | `() -> dict[str, list[Any]]` | 同步 | — | `src/octop_gateway/manager.py:824-826` |
| `push_to_all` | `async (channel_id, text) -> None` | 异步广播 | 单目标失败记 warning 继续 | `src/octop_gateway/manager.py:828-838` |
| `add_feishu_channel` | `async (config: FeishuConfig, *, processor=None, **kwargs) -> str` | 异步 | 转发 `add_channel` | `src/octop_gateway/manager.py:844-873` |
| `add_wecom_channel` | `async (config: WeComConfig, ...) -> str` | 异步 | 同上 | `src/octop_gateway/manager.py:875-902` |
| `add_qq_channel` | `async (config: QQConfig, ...) -> str` | 异步 | 同上 | `src/octop_gateway/manager.py:904-931` |
| `add_dingtalk_channel` | `async (config: DingTalkConfig, ...) -> str` | 异步 | 同上 | `src/octop_gateway/manager.py:933-960` |
| `add_weixin_channel` | `async (config: WeixinConfig, ...) -> str` | 异步 | 同上 | `src/octop_gateway/manager.py:962-989` |
| `add_yuanbao_channel` | `async (config: YuanbaoConfig, ...) -> str` | 异步 | 同上 | `src/octop_gateway/manager.py:991-1022` |
| `add_xiaoyi_channel` | `async (config: XiaoyiConfig, ...) -> str` | 异步 | 同上 | `src/octop_gateway/manager.py:1024-1032` |
| `add_mqtt_channel` | `async (config: MQTTConfig, ...) -> str` | 异步 | 同上 | `src/octop_gateway/manager.py:1034-1042` |
| `add_telegram_channel` | `async (config: TelegramConfig, ...) -> str` | 异步 | 同上 | `src/octop_gateway/manager.py:1044-1052` |
| `add_discord_channel` | `async (config: DiscordConfig, ...) -> str` | 异步 | 同上 | `src/octop_gateway/manager.py:1054-1062` |

### 2.2 `BaseChannel` 公共面与适配器契约

| 方法 | 作用 | 调用方 | 锚点 |
|---|---|---|---|
| `start` / `stop` | 连接生命周期（抽象） | manager | `src/octop_gateway/channel.py:329-335` |
| `handle_inbound` | 共享入站模板，适配器禁止整体覆盖 | manager worker | `src/octop_gateway/channel.py:757-771` |
| `reply_text` / `reply_content` / `reply_media` | 入站上下文回复，各取一个限流槽 | 出站事件分发 | `src/octop_gateway/channel.py:376-393` |
| `push_text` / `push_message` | 主动推送，各取一个槽并解析主题 | manager 推送 | `src/octop_gateway/channel.py:422-448` |
| `resolve_push_subject` | 合并路由元数据并剥离回合键 | 推送 | `src/octop_gateway/channel.py:397-416` |
| `parse_inbound` | 平台载荷 → `InboundMessage`（抽象） | worker / 模板 | `src/octop_gateway/channel.py:488-500` |
| `fetch_remote_media` / `load_media_bytes` | 远程下载 / 统一字节解析 | 媒体流程 | `src/octop_gateway/channel.py:506-579` |
| `list_subjects` / `get_subject` / `set_on_new_subject` | 主题注册表查询与新主题回调 | 宿主 | `src/octop_gateway/channel.py:706-716` |
| `set_media_backend` / `set_enqueue_callback` / `enqueue` | manager 装配钩子 | manager | `src/octop_gateway/channel.py:320-322`、`:1169-1178` |
| `health_metrics` | 无消息内容的健康计数器 | 宿主 `/health` 聚合 | `src/octop_gateway/channel.py:276-285` |
| `_send_text` / `_send_content` / `_send_media` | 平台原语（抽象），子类内部只能调兄弟方法 | 适配器实现 | `src/octop_gateway/channel.py:452-482` |

### 2.3 包导出与扩展接口

| 符号 | 作用 | 锚点 |
|---|---|---|
| `register_channel_kind(kind, cls, plugin_id)` / `unregister_channel_kind` / `registered_channel_kinds` | 运行时插件渠道注册 | `src/octop_gateway/channels/__init__.py:132-175` |
| `SUPPORTED_CHANNEL_KINDS` / `ChannelKind` / `BUILTIN_CHANNELS` | 内置渠道枚举与注册表 | `src/octop_gateway/channels/__init__.py:26-46`、`:126` |
| `QQBotQRLogin.fetch_qr_code` / `poll` / `wait_for_login` / `cancel` | QQ Bot 扫码绑定 | `src/octop_gateway/channels/qq/login_qr.py:60-171` |
| `WeixinQRLogin.fetch_qr_code` / `wait_for_login` | 微信 iLink 扫码绑定 | `src/octop_gateway/channels/weixin/login_qr.py:79-147` |
| `MessageEvent` 十个工厂方法 | 构造各类出站事件 | `src/octop_gateway/models.py:212-305` |
| `ChannelConfig.from_dict` / `missing_credentials` | 配置构造与凭据校验 | `src/octop_gateway/channel.py:96-149` |

## 3. 关键入参/出参精确契约

### `ChannelManager.add_channel`

- 入口与编排链：`add_channel` (`src/octop_gateway/manager.py:369`) → `_build_config` (`:563`) → `_instantiate_channel` (`:524`) → `_register_channel` (`:633`)。
- 入参：`channel_type` 必填（字符串或 `BaseChannel` 实例），`config` 为 dict 或 Config 对象；`processor` 缺省用 manager 默认值；`channel_id`/`tenant_id` 显式参数优先于 config 字段。
- 出参：注册键 `channel_id: str`（`src/octop_gateway/manager.py:680`）。
- 错误：`ValueError`（渠道类型未知/无 processor/重复 ID，`:487-506`、`:635-637`）、`ChannelCredentialsError`（凭据缺失，`:509-512`）。

### `MessageEvent` 工厂方法族

| 工厂 | 产出 `type` | 关键入参 | 锚点 |
|---|---|---|---|
| `text` / `delta` / `thinking` / `thinking_delta` | 同名事件 | `text: str` + `**kwargs` | `src/octop_gateway/models.py:212-233`、`:255-279` |
| `typing` / `flush` / `completed` | 同名事件 | 无 | `src/octop_gateway/models.py:235-253`、`:297-300` |
| `tool_start` / `tool_end` | 同名事件 | `tool_name`，写入 `metadata.tool_name` | `src/octop_gateway/models.py:281-295` |
| `error_event` | `ERROR` | `message`，写入 `error` | `src/octop_gateway/models.py:302-305` |

## 4. 共变耦合与修改清单

- 新增公共导出：同步 `src/octop_gateway/__init__.py:15-88` → 本页第 2 节 → `tests/test_channel.py`。
- 改 `add_channel` 签名：同步十个 `add_*_channel` 便利方法（`src/octop_gateway/manager.py:844-1062`）→ [渠道生命周期](../business/channel-lifecycle.md) → `tests/test_channel_registration.py`。
- 改 `MessageEvent` 工厂：同步枚举（`src/octop_gateway/models.py:127-139`）、[流式事件流程](../business/streaming-and-event-delivery.md) 与 `tests/test_models.py`。
- 改扩展注册语义：同步 [模块依赖矩阵](../architecture/module-dep-matrix.md) 与 `tests/channels/test_channel_registration.py`。

错误分支全集见 [错误码字典](error-codes.md)，字段映射见 [参数组装表](../integrations/topology-and-mapping.md)。
