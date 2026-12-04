---
kind: operations
scope: pitfalls-and-adr
status: draft
origin: generated
source_paths: [src/octop_gateway/channel.py, src/octop_gateway/manager.py, src/octop_gateway/group_context.py, src/octop_gateway/channels/feishu.py, src/octop_gateway/channels/qq/channel.py, src/octop_gateway/channels/telegram/channel.py, src/octop_gateway/channels/weixin/channel.py, src/octop_gateway/channels/yuanbao/channel.py, AGENTS.md]
symbols: [handle_inbound, _acquire_rate_slot, strip_ephemeral_push_meta, _clean_output, register_channel_kind]
upstream: [architecture/module-dep-matrix.md, operations/runbook-and-observability.md]
downstream: [operations/boundary.md, contracts/error-codes.md]
---

# 高危雷区、核心 ADR 与存量死代码警示

本页记录从源码与仓库约定反推的架构决策与易错边界。每条均给出源码守卫位置；修改前必须 `Read` 复核，不能仅凭本页下结论。

## 1. 核心架构决策（ADR 摘要）

| ADR | 决策 | 理由 | 源码/约定锚点 |
|---|---|---|---|
| ADR-01 | 核心层禁止 import `channels/*`，适配器之间互不导入 | 保证平台可插拔、避免 SDK 互相拖累 | `AGENTS.md:119-136`、`src/octop_gateway/channel.py:35-48` |
| ADR-02 | 统一入站模板 `handle_inbound` 不可整体覆盖，差异走钩子 | 媒体持久化、主题追踪、群策略只执行一次 | `src/octop_gateway/channel.py:757-820`、`AGENTS.md:490-495` |
| ADR-03 | 一次用户可见消息恰一个限流槽，子类只调 `_send_*` | 防止双重节流与自锁 | `src/octop_gateway/channel.py:349-393`、`AGENTS.md:353-369` |
| ADR-04 | 会话锁键必须带 `channel_id` 前缀 | 原生 ID 仅渠道内唯一，跨平台/账号会碰撞 | `src/octop_gateway/manager.py:751-769` |
| ADR-05 | 字节统一经 `MediaBackend`，`local_path` 是不透明键 | 支持非文件系统后端与内联字节 | `src/octop_gateway/channel.py:521-579`、`src/octop_gateway/media.py:19-47` |
| ADR-06 | 可见性与激活正交，`always` 需 `visibility=all` 否则降级 | 防止重放近期消息触发多次回复 | `src/octop_gateway/group_context.py:366-372`、`README.md:275-277` |
| ADR-07 | ERROR 为终态且显式关闭生产者（5s 超时） | 保证宿主 cleanup 可预测 | `src/octop_gateway/channel.py:929-963`、`src/octop_gateway/utils.py:22-42` |
| ADR-08 | 插件 kind 不能覆盖内置，且单 kind 单 owner | 热重载与内置稳定性 | `src/octop_gateway/channels/__init__.py:137-175` |
| ADR-09 | 平台 SDK 回调线程统一经 `enqueue` 重入事件循环 | 避免跨线程操作 asyncio 队列 | `src/octop_gateway/manager.py:249-269`、`src/octop_gateway/channel.py:1173-1178` |
| ADR-10 | 凭据只走配置/环境变量，错误对象结构化且不回显 | 密钥安全 | `src/octop_gateway/channel.py:159-169`、`src/octop_gateway/channels/qq/login_qr.py:121-140` |

## 2. 高危雷区（Danger Zones）

| 雷区 | 后果 | 触发条件 | 守卫与规避 |
|---|---|---|---|
| 子类内调用 `reply_text`/`push_text` | 同一消息获取两个限流槽，重负载可自锁 | 在 `_send_content` 里复用公共 API | 只调兄弟 `_send_*`（`src/octop_gateway/channel.py:458-467`） |
| 把群作者写进 `channel_subject.subject_id` | 全群共享线程失效、路由错乱 | 误把 `metadata.sender_id` 当目标 | 群用 conversation ID（`src/octop_gateway/models.py:168-175`） |
| 覆盖 `handle_inbound` 但漏掉群准入/媒体持久化 | 非 owner 命令泄露、媒体丢失 | 自定义流式实现 | 只允许 WeCom 例外且手动保留必要步骤（`src/octop_gateway/channels/wecom.py:350-375`） |
| `activation=always` + 非 `all` 可见性 | 近期消息重放导致多次回复 | 配置错误 | `_effective_activation` 降级 + `capability_degraded`（`src/octop_gateway/group_context.py:366-372`） |
| `enabled=false` 误以为关闭全部群保护 | 非 owner 命令/工具仍然受限或放行不符合预期 | 配置理解偏差 | 保护独立于 enabled（`src/octop_gateway/group_context.py:244-253`） |
| `local_path` 直接 `open()` | 非文件系统后端必然失败 | 绕过 `load_media_bytes` | 统一入口 + `get_local_path`（`src/octop_gateway/channel.py:521-579`） |
| 媒体内联字节静默 `return` | 用户看不到附件丢失 | 平台不支持 URL-only 媒体 | 必须发文本标记（`src/octop_gateway/channels/mqtt.py:250-257`） |
| QQ markdown 回退误判模糊投递 | 重复发送或丢失 | 非明确 400+错误码时回退 | 仅 `304036`/`40034127` 回退（`src/octop_gateway/channels/qq/channel.py:501-514`） |
| QQ 二次探针踢掉线上 WS | 线上渠道离线 | 用完整模式 probe 元宝/QQ | 元宝 probe 自动 `sign_token`（`src/octop_gateway/manager.py:607-611`） |
| 飞书 WS 线程僵死而主循环健康 | 消息静默丢失 | watchdog 未识别 | 180s/3600s 双重阈值 + 强制重启（`src/octop_gateway/channels/feishu.py:56-62`、`:367-445`） |
| 微信 iLink 旧鉴权头 | 会话永久不绑定、`-14` 循环 | 缺 `X-WECHAT-UIN` | 三元组固定头（`src/octop_gateway/channels/weixin/api.py:1-13`、`:85-93`） |
| Telegram 富表格遇网络错误重试 | 歧义重复投递 | 把 `NetworkError` 当可重试 | 标 `delivery_failed` 并抛出（`src/octop_gateway/channels/telegram/channel.py:596-604`） |
| `<think>` 纯文本与结构化 THINKING 双处理 | 思考内容重复发送 | 同时处理两类 | `_clean_output` 在现代链路为空操作（`src/octop_gateway/channel.py:978-999`） |
| 重连时旧会话仍被使用 | 消息发到失效连接 | 缓存 `channel_session_id` | 每次连接更新，未连接回退 `-unconnected`（`AGENTS.md:310-319`） |

## 3. 存量/低活跃代码警示

| 代码 | 状态 | 说明 | 锚点 |
|---|---|---|---|
| `_MIME_EXT_MAP` / `_mime_to_ext` / `_guess_content_type` | 🧊 稳定底座 | 仍在媒体键生成链路使用，未挂载废弃 | `src/octop_gateway/channel.py:172-201` |
| `_get_media_url` / `_get_media_label` | 🧊 兼容辅助 | 供不支持媒体上传的平台生成文本回退 | `src/octop_gateway/channel.py:682-700` |
| `Debouncer` | 🧊 未被核心链路调用 | 导出于包 `__all__`，供宿主按需使用；核心批处理走 manager `_drain_same_session` | `src/octop_gateway/utils.py:132-188`、`src/octop_gateway/__init__.py:15-88` |
| `_clean_output` 的 `<think>` 处理 | 🧊 向后兼容回退 | 现代处理器用 `THINKING_DELTA` 时为空操作，勿删仍服务于旧 LLM 后端 | `src/octop_gateway/channel.py:978-1034` |
| 元宝兼容字段 `api_base`/`token`/`bot_id`/`identifier`/`source`/`extra` | 🧊 存量配置兼容 | 旧配置仍可加载，实际连接只用 `app_key`/`app_secret` | `src/octop_gateway/channels/yuanbao/config.py:42-49`、`:82-93` |
| `ChannelManager` 直接传渠道实例的 legacy 用法 | 🧊 兼容入口 | `add_channel(BaseChannel)` 仍支持，但推荐 config 方式 | `src/octop_gateway/manager.py:397-398`、`:482-484` |
| `examples/backends/octop_harness.py` | 🧊 示例桥接 | 非库运行时依赖，仅在 `examples`/`dev` extras | `pyproject.toml:47-60` |

未发现完全删除但仍被引用的死函数；上表均为「未挂载到主链但公开/兼容」的低活跃代码，禁止无证据删除。

## 4. 共变耦合与修改清单

1. 改任何 ADR 相关实现：同步对应组件页与 [模块依赖矩阵](../architecture/module-dep-matrix.md)，跑 `tests/test_manager.py`、`tests/test_channel.py`。
2. 触碰高危雷区：先确认守卫行号仍然有效，补对应回归单测，再更新 [错误码字典](../contracts/error-codes.md)。
3. 删除低活跃代码：先 `Grep` 全仓调用点（含 `examples/` 与 `tests/`），确认无外部导出依赖；公开 API 需保留兼容承诺。
4. 改群保护默认值：同步 `README.md:242-320`、`src/octop_gateway/group_context.py:102-160` 与 [群会话策略](../business/group-conversation-policy.md)。

排障信号见 [排障 Runbook](runbook-and-observability.md)，边界见 [认知边界声明](boundary.md)。
