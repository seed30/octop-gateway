---
kind: domain-model
scope: config-model
status: draft
origin: generated
source_paths: [src/octop_gateway/channel.py, src/octop_gateway/manager.py, src/octop_gateway/constraints.py, src/octop_gateway/group_context.py, src/octop_gateway/channels/yuanbao/config.py]
symbols: [ChannelConfig, ChannelConstraints, GroupContextConfig, GroupContextPolicy, YuanbaoConfig]
upstream: [business/domain-models/index.md, contracts/configuration.md]
downstream: [business/channel-lifecycle.md, business/group-conversation-policy.md]
---

# 配置模型：`ChannelConfig` 体系与运行时约束

配置分三层：`ChannelConfig` 是所有平台 Config 的基类，`ChannelManager` 负责字典→Config 转换与全局约束下发，`ChannelConstraints` 与 `GroupContextConfig` 是运行时策略载体。所有平台 Config 均为 `@dataclass`，可通过 `from_dict` 从 JSON 配置构造。

## 1. `ChannelConfig` 基类字段

| 字段 | 类型 | 默认值 | 含义 | 锚点 |
|---|---|---|---|---|
| `channel_id` | `str \| None` | `None` | 显式注册键；空则由 manager 生成 `uuid4().hex` | `src/octop_gateway/channel.py:90` |
| `tenant_id` | `str \| None` | `None` | 多租户标识 | `src/octop_gateway/channel.py:91` |
| `show_thinking` | `bool` | `False` | 是否展示思考内容 | `src/octop_gateway/channel.py:92` |
| `show_tool_hints` | `bool` | `True` | 是否展示工具状态 | `src/octop_gateway/channel.py:93` |
| `group_context` | `GroupContextConfig` | 默认实例 | 群策略配置 | `src/octop_gateway/channel.py:94` |

类属性 `field_aliases`（默认 `{}`）与 `required_credentials`（默认 `()`）以类属性而非 dataclass 字段形式挂载，避免可变默认值陷阱（`src/octop_gateway/channel.py:152-156`）。

## 2. `from_dict` 解析契约

| 步骤 | 规则 | 锚点 |
|---|---|---|
| 清洗 | 字符串值 `strip()` | `src/octop_gateway/channel.py:125-129` |
| 白名单 | 仅保留 `fields(cls)` 声明的键，未知键静默忽略 | `src/octop_gateway/channel.py:128-129` |
| 嵌套 | `group_context` 为 dict 时递归 `GroupContextConfig.from_dict` | `src/octop_gateway/channel.py:130-132` |
| 别名 | `field_aliases` 中别名仅在正键缺省（falsy）且别名非空时生效 | `src/octop_gateway/channel.py:133-135` |
| 构造 | `cls(**out)` | `src/octop_gateway/channel.py:136` |

平台 Config 覆写示例：`DiscordConfig.from_dict` 把逗号分隔的 `allowed_channel_ids`/`allowed_user_ids` 解析为列表（`src/octop_gateway/channels/discord.py:60-71`）；`WeixinConfig.from_dict` 处理 `accounts` 列表（`src/octop_gateway/channels/weixin/channel.py:116-159`）；`YuanbaoConfig.__post_init__` 归一化 `api_domain`/`ws_url` 并同步兼容字段（`src/octop_gateway/channels/yuanbao/config.py:82-93`）。

## 3. 平台必填凭据与别名对照

| Config | 必填字段 | 别名 | 锚点 |
|---|---|---|---|
| `FeishuConfig` | `app_id`、`app_secret` | 无（类属性继承） | `src/octop_gateway/channels/feishu.py:66-85` |
| `DingTalkConfig` | `app_key`、`app_secret` | `client_id`→`app_key`、`client_secret`→`app_secret` | `src/octop_gateway/channels/dingtalk.py:63-64` |
| `QQConfig` | `app_id`、`secret` | `client_secret`→`secret` | `src/octop_gateway/channels/qq/channel.py:257-258` |
| `WeComConfig` | `bot_id`、`secret` | 无 | `src/octop_gateway/channels/wecom.py:47-66` |
| `TelegramConfig` | `bot_token` | 无 | `src/octop_gateway/channels/telegram/channel.py:58-101` |
| `DiscordConfig` | `bot_token` | `token`→`bot_token` | `src/octop_gateway/channels/discord.py:56-57` |
| `MQTTConfig` | `host` | 无 | `src/octop_gateway/channels/mqtt.py:63` |
| `XiaoyiConfig` | `ak`、`sk`、`agent_id` | 无 | `src/octop_gateway/channels/xiaoyi/channel.py:79` |
| `YuanbaoConfig` | `app_key`、`app_secret` | 多别名含 `api_base`→`api_domain` | `src/octop_gateway/channels/yuanbao/config.py:61-80` |
| `WeixinConfig` | 覆写 `missing_credentials` 校验 accounts | 无 | `src/octop_gateway/channels/weixin/channel.py:160-165` |

## 4. 运行时策略模型

`ChannelConstraints` 字段（全部有默认值）：`reply_timeout=0.0`、`send_rate_limit=None`、`typing_keepalive_interval=0.0`、`timeout_strategy="none"`、`placeholder_texts` 三条、`tool_hint_throttle=6.0`、`show_tool_hints=True`、`tool_hint_template`、`tool_end_template`、`show_thinking=False`、`thinking_template`（`src/octop_gateway/constraints.py:27-95`）。`placeholder_text` 属性随机选一条（`:90-95`）。

`GroupContextConfig` 字段与 `GroupContextPolicy` 对齐：`enabled`、`visibility`、`activation`、`history`、`history_limit`、`history_ttl_seconds`、`clear_after_reply`、`groups`、`owner_commands_only`、`owner_ids`、`owner_tools_only`（`src/octop_gateway/group_context.py:118-138`、`src/octop_gateway/group_context.py:102-115`）。`resolve(conversation_id)` 按「全局 → `*` 通配 → 具体群 ID」逐层覆盖（`src/octop_gateway/group_context.py:162-214`）。

## 5. 共变耦合与修改清单

1. 基类新增字段：同步 `from_dict`、各平台 Config 与 [渠道生命周期](../channel-lifecycle.md)、`tests/test_channel_config.py`。
2. 改别名映射：核对 `from_dict` 仅在正键 falsy 时生效的语义（`src/octop_gateway/channel.py:133-135`），避免覆盖显式配置。
3. 改约束默认值：同步各渠道 `_default_constraints`（如 `src/octop_gateway/channels/mqtt.py:95-100`）、`manager.set_constraints`（`src/octop_gateway/manager.py:223-243`）与 [运行时基础设施](../../architecture/runtime-infrastructure.md)。
4. 改群策略键：同步 `from_dict`/`_policy_from_mapping`/`_overlay` 三处（`src/octop_gateway/group_context.py:140-214`）与 [配置手册](../../contracts/configuration.md)。

环境变量与示例配置见 [配置项全集](../../contracts/configuration.md)。
