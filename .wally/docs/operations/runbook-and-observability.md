---
kind: operations
scope: runbook-and-observability
status: draft
origin: generated
source_paths: [src/octop_gateway/channel.py, src/octop_gateway/manager.py, src/octop_gateway/constraints.py, src/octop_gateway/channels/feishu.py, src/octop_gateway/channels/weixin/channel.py, src/octop_gateway/channels/yuanbao/channel.py, src/octop_gateway/utils.py]
symbols: [health_metrics, note_reconnect, _ws_watchdog_loop, _remaining_pause_s, close_event_stream]
upstream: [contracts/error-codes.md, architecture/runtime-infrastructure.md]
downstream: [operations/pitfalls-and-adr.md, operations/boundary.md]
---

# 健康检查、日志信号与确定性故障定位

本仓没有内置 HTTP `/health` 端点；`BaseChannel.health_metrics()` 提供供宿主聚合的计数器，日志由 `logging.getLogger(__name__)` 输出。排障顺序：先看度量与日志级别，再按决策树定位到具体桥接点。

## 1. 可观测信号清单

| 信号 | 来源 | 含义 | 锚点 |
|---|---|---|---|
| `last_inbound_at` / `last_outbound_at` | `note_inbound` / `note_outbound` | 最近入站/出站时间 | `src/octop_gateway/channel.py:263-269`、`:276-285` |
| `reconnect_count` / `last_reconnect_at` | `note_reconnect` | 传输重连次数与时间 | `src/octop_gateway/channel.py:271-274` |
| `dropped_duplicate` / `dropped_stale` | 各适配器去重/陈旧判定 | 丢弃计数 | `src/octop_gateway/channel.py:260-261`、`:276-285` |
| `No queue for channel ... dropping payload` | manager | 渠道未注册却被入队 | `src/octop_gateway/manager.py:255-258` |
| `Queue full for channel ... dropping payload` | manager | 队列超过 `queue_maxsize` | `src/octop_gateway/manager.py:266-269`、`:294-296` |
| `Failed to start/stop channel` | manager | 单渠道生命周期失败，不阻断其他渠道 | `src/octop_gateway/manager.py:167-169`、`:211-213` |
| `Worker error` / `Interrupt worker error` | manager | 单条消息处理异常 | `src/octop_gateway/manager.py:762-764`、`:309-311` |
| `Error processing message` | channel | processor 异常，已回送兜底提示 | `src/octop_gateway/channel.py:938-954` |
| `non_owner_blocked_in_group` | group_context | 非 owner 命令被静默丢弃（debug） | `src/octop_gateway/group_context.py:249-252` |
| `RateLimiter: throttling %.2fs` | constraints | 出站被限流阻塞（debug） | `src/octop_gateway/constraints.py:158` |
| `Event stream cleanup timed out/failed` | utils | 生产者清理超时 5 秒或失败 | `src/octop_gateway/utils.py:36-42` |
| 飞书 WS watchdog 日志 | feishu | WS 停滞/重连/强制重启 | `src/octop_gateway/channels/feishu.py:367-445` |
| `non_owner_blocked_in_group` 外的平台日志 | 各适配器 | 凭据、下游返回、媒体失败 | 见 [错误码字典](../contracts/error-codes.md) |

## 2. 故障定位决策树

```mermaid
graph TB
    A["消息完全没有回复"] --> B{"health_metrics.last_inbound_at 是否更新?"}
    B -- 否 --> C["检查平台连接: reconnect_count / SDK 线程是否 enqueue"]
    B -- 是 --> D{"manager 是否出现 Queue full / No queue?"}
    D -- 是 --> E["调大 queue_maxsize 或检查 channel_id 注册"]
    D -- 否 --> F{"日志有 Worker error / Error processing message?"}
    F -- 是 --> G["查 processor 异常与 ERROR 终态"]
    F -- 否 --> H{"群消息?"}
    H -- 是 --> I["查 non_owner_blocked_in_group 与 group_context 策略"]
    H -- 否 --> J["查 _send_* 与下游返回码"]
```

## 3. 场景化排障表

| 症状 | 首要检查 | 根因候选 | 修复动作 | 锚点 |
|---|---|---|---|---|
| 消息入队后无人处理 | worker task 是否存在、队列是否空 | manager 未 `start()`；渠道注册但 manager 未运行 | 先 `start()` 再 `add_channel` | `src/octop_gateway/manager.py:132-184`、`:654-672` |
| 同用户消息乱序 | `get_debounce_key` 与 `_session_locks` | 自定义渠道返回了变化 session key | 保证 `subject_id` 稳定 | `src/octop_gateway/channel.py:1134-1143` |
| 群消息被忽略但无报错 | `non_owner_blocked_in_group`（debug 级） | `owner_commands_only=True` 且 `owner_ids=[]` | 配置 owner 或显式设 `false` | `src/octop_gateway/group_context.py:244-253` |
| 回复迟迟不到 | `RateLimiter: throttling` / `reply_timeout` | 限流或首字超时占位 | 核对 `_default_constraints` 与 `set_constraints` | `src/octop_gateway/constraints.py:146-165` |
| 收到英文兜底错误 | `Error processing message` | processor 抛异常 | 查宿主 processor 并确认 `ERROR` 前后副作用 | `src/octop_gateway/channel.py:938-954` |
| 媒体发送失败但无提示 | `_send_media` 实现 | 内联字节被静默丢弃（违规） | 改为发文本标记 | `src/octop_gateway/channels/mqtt.py:250-257` |
| `local_path` 报 `RuntimeError` | 是否设置 `media_backend` | 后端未配置 | manager 传 `media_backend` 或 channel `set_media_backend` | `src/octop_gateway/channel.py:549-556` |
| 飞书 WS 假死 | `reconnect_count` 与 watchdog 日志 | 线程僵死/活动停滞 | watchdog 自动重启；核对 180s/3600s 阈值 | `src/octop_gateway/channels/feishu.py:56-62`、`:367-445` |
| 微信 iLink 会话超时 `-14` | `_remaining_pause_s` | 会话过期/鉴权失败 | 等待 300 秒暂停并重新绑定 | `src/octop_gateway/channels/weixin/channel.py:67-72`、`:899-908` |
| 元宝鉴权失败 | `code` 与 token 过期码 | `41103/41104/41108` | 清缓存重签并检查 sign-token 响应 | `src/octop_gateway/channels/yuanbao/channel.py:599-645` |
| 事件清理卡顿 | `Event stream cleanup timed out` | 生产者 `aclose` 超过 5 秒 | 在宿主 producer 的 `finally` 做有限清理 | `src/octop_gateway/utils.py:22-42` |

## 4. 日志与审计纪律

- 日志级别：生命周期/消息走 INFO，协议细节 DEBUG，异常走 `logger.exception`（`AGENTS.md:285`）。
- 禁止把凭据、token、secret 写进日志；元宝账号用 `_redact_account` 脱敏（`src/octop_gateway/channels/yuanbao/utils.py:239-243`）。
- `health_metrics` 只返回计数器，不含消息内容（`src/octop_gateway/channel.py:276-285`）。
- 平台返回体截断到前 100–500 字符记录（如 `src/octop_gateway/channels/feishu.py:1033-1034`、`src/octop_gateway/channels/qq/channel.py:1520-1527`）。

## 5. 共变耦合与修改清单

1. 改度量字段：同步 `health_metrics`/`note_*`（`src/octop_gateway/channel.py:263-285`）与宿主 `/health` 聚合。
2. 改日志策略：同步 `AGENTS.md:285`、各渠道 `logger` 调用与本文信号表。
3. 改 watchdog/暂停阈值：同步 `src/octop_gateway/channels/feishu.py:56-62`、`src/octop_gateway/channels/weixin/channel.py:72` 与 [配置手册](../contracts/configuration.md)。
4. 改错误兜底文案：同步 [错误码字典](../contracts/error-codes.md) 与 `tests/channels/test_error_delivery.py`。

历史高危陷阱与未挂载死代码见 [高危雷区与 ADR](pitfalls-and-adr.md)。
