---
kind: config-dict
scope: configuration
status: draft
origin: generated
source_paths: [.env.example, src/octop_gateway/channels/feishu_dedup.py, src/octop_gateway/channel.py, src/octop_gateway/group_context.py, src/octop_gateway/constraints.py, examples/telegram_bot.py, examples/mqtt_bot.py, examples/xiaoyi_bot.py, examples/discord_bot.py, examples/advanced/feishu_advanced.py, examples/advanced/qq_advanced.py, examples/wecom_bot.py, examples/weixin_bot.py, examples/backends/octop_harness.py, tests/channels/test_dingtalk.py]
symbols: [ChannelConfig.from_dict, GroupContextConfig.from_dict, ChannelConstraints, _dedup_db_path, _max_msg_age_seconds]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [operations/deployment-and-runtime.md, business/domain-models/config-model.md]
---

# 配置项、环境变量与动态开关全集

本仓**没有** `Settings` 类或 `.env` 加载逻辑在核心库内：库本身只消费传入的 Config 对象，环境变量读取全部发生在示例、测试与飞书去重模块中。配置优先级为「显式构造参数 > Config 对象字段 > dict 经 `from_dict` 清洗/别名映射 > 代码默认值」。

## 1. 配置覆盖优先级链

`显式 channel_id/tenant_id/processor 参数` > `Config 对象字段` > `config dict（from_dict 清洗 + 别名）` > `全局约束 manager.set_constraints` > `代码默认值`（解析入口：`src/octop_gateway/manager.py:369-522`、`:548-553`、`src/octop_gateway/channel.py:96-136`）。

## 2. 进程环境变量全集（扫描 `os.getenv`/`os.environ`）

| 环境变量 | 类型 | 代码默认值 | 必填 | 控制行为 | 读取锚点 |
|---|---|---|---|---|---|
| `OPENAI_API_KEY` | `str` | `""` | 示例必填 | 示例 Agent 后端密钥 | `.env.example:4`、`examples/backends/octop_harness.py:142` |
| `OPENAI_BASE_URL` | `str` | `https://api.openai.com/v1` | 否 | 示例模型服务地址 | `.env.example:5`、`examples/backends/octop_harness.py:143` |
| `OPENAI_MODEL_NAME` | `str` | `gpt-4o-mini` | 否 | 示例模型名 | `.env.example:6`、`examples/backends/octop_harness.py:144` |
| `HARNESS_AGENT_ROOT` | `str` | `~/.octop-harness/<agent>` | 否 | 示例 Agent 根目录 | `examples/backends/octop_harness.py:139` |
| `XIAOYI_AK` / `XIAOYI_SK` / `XIAOYI_AGENT_ID` | `str` | 无 | 示例必填 | 小艺 AK/SK 签名与 agent ID | `.env.example:11-13`、`examples/xiaoyi_bot.py:30-32` |
| `XIAOYI_SHOW_THINKING` / `XIAOYI_SHOW_TOOL_HINTS` | `bool`（字符串转） | `false` / `true` | 否 | 思考与工具提示开关 | `.env.example:15-16`、`examples/xiaoyi_bot.py:33-34` |
| `MQTT_HOST` / `MQTT_PORT` | `str` / `int` | 示例 EMQX 地址 / `8883` | 示例必填 host | Broker 地址与端口 | `.env.example:21-22`、`examples/mqtt_bot.py:61-62` |
| `MQTT_USERNAME` / `MQTT_PASSWORD` | `str` | `""` | 否 | Broker 凭据 | `.env.example:23-24`、`examples/mqtt_bot.py:63-64` |
| `MQTT_SUBSCRIBE_TOPIC` / `MQTT_PUBLISH_TOPIC` | `str` | `devices/+/in` / `devices/{client_id}/out` | 否 | 订阅/发布主题 | `.env.example:25-26`、`examples/mqtt_bot.py:65-66` |
| `MQTT_TLS_ENABLED` / `MQTT_TLS_CA_FILE` | `bool` / `str` | `true` / `""` | 否 | TLS 开关与 CA 文件 | `.env.example:27-29`、`examples/mqtt_bot.py:43`、`:67` |
| `MQTT_SHOW_THINKING` / `MQTT_SHOW_TOOL_HINTS` | `bool` | `false` / `true` | 否 | 思考与工具提示 | `.env.example:30-31`、`examples/mqtt_bot.py:69-70` |
| `TELEGRAM_BOT_TOKEN` | `str` | 无 | 示例必填 | Bot token | `.env.example:36`、`examples/telegram_bot.py:30` |
| `TELEGRAM_HTTP_PROXY` | `str` | `""` | 否 | HTTP 代理 | `.env.example:37`、`examples/telegram_bot.py:31` |
| `TELEGRAM_SHOW_TYPING` / `SHOW_THINKING` / `SHOW_TOOL_HINTS` | `bool` | `true` / `false` / `true` | 否 | typing 与展示开关 | `.env.example:38-40`、`examples/telegram_bot.py:32-34` |
| `FEISHU_APP_ID` / `FEISHU_APP_SECRET` | `str` | 无 | 示例必填 | 飞书凭据 | `.env.example:45-46`、`examples/advanced/feishu_advanced.py:39-40` |
| `QQ_APP_ID` / `QQ_TOKEN` / `QQ_SECRET` | `str` | 无 | 示例必填 | QQ Bot 凭据 | `.env.example:47-49`、`examples/advanced/qq_advanced.py:39-41` |
| `DINGTALK_APP_KEY` / `DINGTALK_APP_SECRET` | `str` | `""`（测试中） | 示例/集成测试必填 | 钉钉凭据 | `.env.example:50-51`、`tests/channels/test_dingtalk.py:40-41` |
| `WECOM_BOT_ID` / `WECOM_SECRET` | `str` | 无 | 示例必填 | 企业微信凭据 | `.env.example:52-53`、`examples/wecom_bot.py:35-36` |
| `WEIXIN_ACCOUNT_ID` / `WEIXIN_TOKEN` | `str` | 无 | 示例必填 | iLink 账号凭据 | `.env.example:54-55`、`examples/weixin_bot.py:38-39` |
| `WEIXIN_BASE_URL` | `str` | `https://ilinkai.weixin.qq.com` | 否 | iLink API 基址 | `examples/weixin_bot.py:40` |
| `DISCORD_BOT_TOKEN` | `str` | 无 | 示例必填 | Discord token | `examples/discord_bot.py:20` |
| `DISCORD_ALLOW_ALL_CHANNELS` | `bool` | `true` | 否 | 是否放开所有 guild 频道 | `examples/discord_bot.py:21` |
| `DISCORD_ALLOWED_CHANNEL_IDS` / `DISCORD_ALLOWED_USER_IDS` | `str`（逗号分隔） | `""` | 否 | 频道/用户白名单 | `examples/discord_bot.py:22-23` |
| `DISCORD_HTTP_PROXY` / `DISCORD_HTTP_PROXY_AUTH` | `str` | `""` | 否 | 代理与代理认证 | `examples/discord_bot.py:24-25` |
| `OCTOP_FEISHU_DEDUP_DB` | `str` | `""` | 否 | 飞书 SQLite 去重库路径；空则仅内存去重 | `src/octop_gateway/channels/feishu_dedup.py:35` |
| `OCTOP_FEISHU_MAX_MSG_AGE_SECONDS` | `float` | `180.0` | 否 | 飞书消息最大年龄，超时视为陈旧丢弃 | `src/octop_gateway/channels/feishu_dedup.py:20`、`:44` |

## 3. 核心运行时策略开关（代码与 Config）

| 配置域 | 键 | 默认值 | 允许值 | 生效时机与副作用 | 锚点 |
|---|---|---|---|---|---|
| `ChannelConfig` | `show_thinking` | `False` | `bool` | 构造时写入 constraints | `src/octop_gateway/channel.py:92`、`:245-247` |
| `ChannelConfig` | `show_tool_hints` | `True` | `bool` | 构造时写入 constraints | `src/octop_gateway/channel.py:93`、`:246-247` |
| `ChannelConstraints` | `reply_timeout` | `0.0` | 秒；`0` 关闭 | 触发占位守卫 | `src/octop_gateway/constraints.py:44` |
| `ChannelConstraints` | `send_rate_limit` | `None` | `(max_calls, window_seconds)` | 构造 RateLimiter | `src/octop_gateway/constraints.py:47`、`src/octop_gateway/channel.py:248-251` |
| `ChannelConstraints` | `timeout_strategy` | `"none"` | `"none" \| "placeholder"` | 决定超时是否发占位 | `src/octop_gateway/constraints.py:59` |
| `ChannelConstraints` | `typing_keepalive_interval` | `0.0` | 秒；`0` 关闭 | 启动 TypingKeepalive | `src/octop_gateway/constraints.py:50`、`src/octop_gateway/channel.py:857-863` |
| `ChannelConstraints` | `placeholder_texts` | 三条中文 | `list[str]` | 超时随机选一条 | `src/octop_gateway/constraints.py:63-69` |
| `GroupContextConfig` | `enabled` | `False` | `bool` | 关闭激活/上下文，但权限保护仍生效 | `src/octop_gateway/group_context.py:128`、`:318-320` |
| `GroupContextConfig` | `visibility` | `"auto"` | `auto\|all\|mention_recent\|mention_only` | 与 activation 正交 | `src/octop_gateway/group_context.py:79-85` |
| `GroupContextConfig` | `activation` | `"mention"` | `mention\|always` | `always` 需 `visibility=all`，否则降级 | `src/octop_gateway/group_context.py:88-92`、`:366-372` |
| `GroupContextConfig` | `history_limit` / `history_ttl_seconds` | `10` / `300.0` | 非负 | 被动缓冲上限与过期 | `src/octop_gateway/group_context.py:132-133`、`:427-441` |
| `GroupContextConfig` | `owner_commands_only` / `owner_tools_only` | `True` / `False` | `bool` | 命令静默丢弃 / 工具白名单清空 | `src/octop_gateway/group_context.py:136-138`、`:244-253` |
| `GroupContextConfig` | `owner_ids` | `[]` | 非空 sender ID 列表 | 空则拒绝所有群命令 | `src/octop_gateway/group_context.py:137`、`:266-268` |

## 4. 下游端点与凭据安全规则

| 下游 | 地址/模型配置来源 | 凭据存储与脱敏 | 未配置时行为 | 锚点 |
|---|---|---|---|---|
| 飞书 | 硬编码 `https://open.feishu.cn/open-apis`（平台公共地址） | Config 字段；错误不回显 secret | `missing_credentials` 抛 `ChannelCredentialsError` | `src/octop_gateway/channels/feishu.py:47`、`:66-85` |
| 钉钉 | 公共 API 基址常量 | Config 字段 | 同上 | `src/octop_gateway/channels/dingtalk.py:34-35`、`:63-64` |
| QQ | 公共 REST 与 Gateway 地址；`sandbox` 开关 | Config 字段；QR 密钥仅内存 | 同上 | `src/octop_gateway/channels/qq/channel.py:158-160`、`:257-258` |
| 元宝 | `api_domain`/`ws_url` 可配置，默认公共地址 | Config 字段；日志脱敏 `_redact_account` | 同上 | `src/octop_gateway/channels/yuanbao/config.py:36-40`、`:82-93` |
| 微信 iLink | `base_url` 可配置，默认公共地址 | 每账号 token；QR 主机白名单 | 同上 | `src/octop_gateway/channels/weixin/channel.py:43`、`:89-115` |
| MediaBackend | `root_path` 构造参数 | 无凭据；默认根 `/` | manager 自动装默认后端 | `src/octop_gateway/media.py:50-54`、`src/octop_gateway/manager.py:140-148` |

**安全铁律**：`.env` 已被 `.gitignore` 排除；密钥不明文落库、不回显、不写日志；管理平台地址一律走配置项或平台公共常量，禁止硬编码内部域名。

## 5. 共变耦合与修改清单

1. 新增环境变量：同步 `.env.example`、对应示例读取点与本表；不得在核心库内新增 `getenv` 依赖。
2. 改配置默认值：同步 Config dataclass、[配置模型](../business/domain-models/config-model.md)、[渠道生命周期](../business/channel-lifecycle.md) 与 `tests/test_channel_config.py`。
3. 改群策略键：同步 `from_dict`/`_policy_from_mapping`/`_overlay`（`src/octop_gateway/group_context.py:140-214`）、[群会话策略](../business/group-conversation-policy.md) 与 README 示例 JSON。
4. 改飞书去重：同步 `src/octop_gateway/channels/feishu_dedup.py:35-44` 与 [飞书契约](../integrations/downstream/feishu.md)。

运行时装配细节见 [部署与运行时](../operations/deployment-and-runtime.md)。
