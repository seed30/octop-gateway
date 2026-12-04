---
kind: component
scope: architecture-index
status: draft
origin: generated
source_paths: [src/octop_gateway, src/octop_gateway/channels, examples, tests]
symbols: [ChannelManager, BaseChannel, BUILTIN_CHANNELS, register_channel_kind]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [architecture/module-dep-matrix.md, architecture/core-engine.md]
---

# 组件技术架构总表

本仓按运行时框架模型分为「核心引擎」「渠道适配器」「存储与传输底座」三类；无 HTTP Server、无 UI/CLI 子命令（仅有示例脚本与 Makefile 质量命令），故不设 API Service / UI-CLI 组件页。Tier 3 工具文件在末节完整归档，确保 `src/` 全部二级目录零遗漏。

## 1. 全量核心组件矩阵（Tier 1 & Tier 2）

| 组件标识 | 框架模型 | 源码路径 | 核心入口符号（`路径:行号`） | 技术能力与业务边界 | 直接上游 | 直接下游 | 详情文档 |
|---|---|---|---|---|---|---|---|
| `core-engine` | `Core Engine` | `src/octop_gateway/channel.py`、`src/octop_gateway/models.py`、`src/octop_gateway/manager.py` | `BaseChannel.handle_inbound` (`src/octop_gateway/channel.py:757`)、`ChannelManager._worker_loop` (`src/octop_gateway/manager.py:710`) | 入站模板、事件缓冲、会话串行、worker 池 | 平台适配器 / 宿主 | 平台 `_send_*` | [core-engine.md](core-engine.md) |
| `runtime-infra` | `Core Engine（横切）` | `src/octop_gateway/constraints.py`、`src/octop_gateway/group_context.py`、`src/octop_gateway/push_routing.py`、`src/octop_gateway/utils.py` | `RateLimiter.acquire` (`src/octop_gateway/constraints.py:146`)、`GroupContextManager.prepare` (`src/octop_gateway/group_context.py:304`) | 限流/超时/typing、群策略与短期缓冲、推送元数据剥离、消息合并 | `core-engine` | 内存状态 | [runtime-infrastructure.md](runtime-infrastructure.md) |
| `channel-adapters` | `DAO & Adapter（平台适配）` | `src/octop_gateway/channels/` | `BUILTIN_CHANNELS` (`src/octop_gateway/channels/__init__.py:126`)、`register_channel_kind` (`src/octop_gateway/channels/__init__.py:137`) | 十种平台连接、原生载荷解析、平台字典组装 | SDK 回调线程 | 十个外部 IM 平台 | [channel-adapters.md](channel-adapters.md) |
| `media-backend` | `Data & Adapter` | `src/octop_gateway/media.py` | `MediaBackend` (`src/octop_gateway/media.py:19`)、`FileSystemMediaBackend.save` (`src/octop_gateway/media.py:60`) | 可插拔字节存取；默认文件系统根 `/` | `core-engine` | 磁盘 / 对象存储 | [downstream/media-backend.md](../integrations/downstream/media-backend.md) |
| `examples` | `示例与装配（非运行组件）` | `examples/` | `all_channels.py` (`examples/all_channels.py:24`)、`octop_harness.py` (`examples/backends/octop_harness.py:139`) | 宿主装配样例、Agent 后端桥接 | 开发者 | 平台 SDK | [dev-and-test.md](../operations/dev-and-test.md) |
| `tests` | `验证资产` | `tests/` | `conftest.py` (`tests/conftest.py:1`)、`test_manager.py` (`tests/test_manager.py:1`) | 模拟平台边界的单元/集成测试 | CI / 开发者 | mock | [dev-and-test.md](../operations/dev-and-test.md) |

## 2. 轻量辅助模块归档表（Tier 3 Utilities — 零遗漏兜底）

| 源码文件路径 | 核心导出函数 / 类 / 常量 | 调用方模块 | 具体职责 |
|---|---|---|---|
| `src/octop_gateway/__init__.py:15-88` | `__all__` 公共导出清单 | 宿主 | 聚合 `BaseChannel`、`ChannelManager`、模型与约束的公开 API |
| `src/octop_gateway/format_tables.py:80-129` | `convert_markdown_tables`、`convert_tables_to_plain`、`has_gfm_table` | QQ、Telegram | GFM 表格转对齐纯文本或富消息 |
| `src/octop_gateway/channels/feishu_dedup.py:19-147` | `DEDUP_TTL_SECONDS`、`FeishuDedupStore.already_seen` | Feishu | SQLite 持久化消息去重，跨进程共享 |
| `src/octop_gateway/channels/qq/stream.py:84-285` | `StreamFrame`、`StreamSession.offer`、`StreamSession.finish` | QQ channel | C2C 流式分片聚帧与节流发送 |
| `src/octop_gateway/channels/qq/stream_blocks.py:18-24` | Markdown 块级正则集合 | QQ stream | 在安全边界切分可见文本 |
| `src/octop_gateway/channels/qq/login_qr.py:60-171` | `QQBotQRLogin.fetch_qr_code`、`wait_for_login`、`_decrypt_secret` | 宿主 | QQ Bot 扫码绑定与一次性密钥解密 |
| `src/octop_gateway/channels/weixin/api.py:67-230` | `WeixinAPIClient.get_updates`、`send_items`、`send_typing` | Weixin channel | iLink Bot HTTP 调用与错误翻译 |
| `src/octop_gateway/channels/weixin/types.py:15-117` | `WeixinMessage`、`GetUpdatesResponse`、`WeixinAPIError` | Weixin channel | Pydantic 协议模型与异常类型 |
| `src/octop_gateway/channels/weixin/media.py:27-179` | `CDN_BASE_URL`、`_MAGIC_TABLE` | Weixin channel | iLink CDN 媒体探测与 AES 解密 |
| `src/octop_gateway/channels/weixin/login_qr.py:79-147` | `WeixinQRLogin.fetch_qr_code`、`wait_for_login` | 宿主 | iLink 扫码绑定，含主机白名单校验 |
| `src/octop_gateway/channels/weixin/text.py:6` | `WEIXIN_TEXT_LIMIT = 2000` | Weixin channel | 单条文本长度上限 |
| `src/octop_gateway/channels/telegram/delivery.py:18-61` | `RequestScheduler.acquire` | Telegram channel | 按 chat 级别的请求节流 |
| `src/octop_gateway/channels/telegram/format_html.py:16-177` | `_HTMLRuns`、`markdown_to_telegram_html`、`split_telegram_html` | Telegram channel | Markdown→HTML 转换与安全分块 |
| `src/octop_gateway/channels/telegram/interaction.py:14-72` | `Interactions.register`、`Interactions.invoke` | Telegram channel | 回调 token 注册与用户/话题校验 |
| `src/octop_gateway/channels/telegram/policy.py:10-125` | `parse_id_list`、`should_accept_message`、`strip_own_mention` | Telegram channel | 允许列表与提及裁剪策略 |
| `src/octop_gateway/channels/xiaoyi/auth.py:11-26` | `generate_signature`、`generate_auth_headers` | Xiaoyi channel | AK/SK 签名头生成 |
| `src/octop_gateway/channels/xiaoyi/constants.py:5-12` | `DEFAULT_WS_URL`、`RECONNECT_DELAYS`、`TEXT_CHUNK_LIMIT` | Xiaoyi channel | 主备地址与重连/分块常量 |
| `src/octop_gateway/channels/yuanbao/config.py:28-101` | `YuanbaoConfig`、`missing_credentials` | Yuanbao channel | 凭据、域名、WS 与探针配置 |
| `src/octop_gateway/channels/yuanbao/constants.py:7-61` | `SIGN_TOKEN_PATH`、`TOKEN_EXPIRED_CODES` | Yuanbao channel | REST 路径、命令字与协议常量 |
| `src/octop_gateway/channels/yuanbao/protocol.py:114-527` | `encode_request`、`decode_conn_msg`、`encode_auth_bind_payload` | Yuanbao channel | 自研二进制协议编解码 |
| `src/octop_gateway/channels/yuanbao/utils.py:19-239` | `_compute_signature`、`_normalize_http_origin`、`_cos_sign` | Yuanbao channel | 签名、URL 归一化、COS 签名与脱敏 |

## 3. 多态组件框架模型对照

| 框架模型 | 判定信号 | 本仓实例 | 深挖重点 |
|---|---|---|---|
| `Core Engine` | 拥有状态机、调度与不变量校验，不直接依赖平台 SDK | `src/octop_gateway/channel.py`、`src/octop_gateway/manager.py` | 入站模板、事件缓冲、会话锁、worker 池 |
| `DAO & Adapter` | 把外部协议或存储差异封装成统一接口 | `src/octop_gateway/channels/`、`src/octop_gateway/media.py` | 请求字典组装、返回解包、字节源优先级 |
| `Async/Cron Worker` | 后台循环 + 队列消费 | `_worker_loop`（`src/octop_gateway/manager.py:710`）、各渠道轮询守护 | 线程重入、退避、停机回收 |
| `示例装配` | 仅演示宿主如何组合组件，不参与库运行时 | `examples/all_channels.py:24` | 配置注入与媒体后端选择 |

本仓无 `API Service`（无 HTTP 路由/控制器）与 `UI-CLI`（无子命令解析），故不生成对应组件页；Makefile 目标只属于构建工具，已在 [构建与单测映射](../operations/dev-and-test.md) 归档。

## 4. 组件选取与维护约定

1. 修改消息语义先看 `core-engine.md`，不要直接跳到平台适配器。
2. 修改平台请求字段先看对应 `integrations/downstream/*.md` 的「上游调用方反查表」。
3. 新增工具函数优先复用 [Tier 3 归档表](index.md) 中已有实现，禁止重复造轮子。
4. 组件拆分以 2 层目录为上限；更深层级无法被 G1 门禁接受。

配套依赖图见 [模块依赖矩阵](module-dep-matrix.md)，能力边界见 [认知边界声明](../operations/boundary.md)。
