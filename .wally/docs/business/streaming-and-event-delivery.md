---
kind: workflow
scope: WF-03
status: draft
origin: generated
source_paths: [src/octop_gateway/channel.py, src/octop_gateway/models.py, src/octop_gateway/constraints.py, src/octop_gateway/utils.py, src/octop_gateway/channels/wecom.py]
symbols: [_process_inbound, _deliver_event, _rate_limited_send, MessageEvent, MessageEventType, close_event_stream]
upstream: [business/index.md, contracts/api-reference.md]
downstream: [integrations/downstream/wecom.md, integrations/downstream/qq.md, integrations/downstream/telegram.md]
---

# `WF-03` · 流式事件与出站投递

宿主 processor 以异步生成器产出 `MessageEvent`，`BaseChannel._process_inbound` 按类型分流：文本分片先进缓冲、完整消息立即投递、思考内容受 `show_thinking` 约束、错误为终态。出站统一经 `_rate_limited_send` 获取一次限流槽后调用平台 `_send_*`。

## 1. 符号级执行调用树

```text
events = self._processor(message) -> src/octop_gateway/channel.py:868
  ├─ [建立守卫] reply_timeout>0 -> ReplyTimeoutGuard.start (:839-855)
  ├─ [建立保活] typing_keepalive_interval>0 -> TypingKeepalive.start (:857-863)
  ├─ DELTA -> delta_buffer.append (:870-874)
  ├─ THINKING -> _on_thinking -> show_thinking 时格式化发送 (:875-877)
  ├─ THINKING_DELTA -> thinking_buffer（仅 show_thinking） (:878-883)
  ├─ FLUSH -> 分别发送 thinking/delta 并清空 (:884-894)
  ├─ COMPLETED -> timeout.cancel → flush → succeeded=True → break (:895-911)
  ├─ MESSAGE -> timeout.cancel → flush → _deliver_event (:912-928)
  ├─ ERROR -> flush delta → _deliver_event → break (:929-934)
  └─ 其他 -> _deliver_event (:935-937)
[finally] timeout.cancel / keepalive.stop / close_event_stream (:955-963)
  └─ _deliver_event (:1043)
       ├─ COMPLETED/DELTA/THINKING_DELTA/FLUSH/THINKING -> return（已由主循环处理） (:1054-1064)
       ├─ ERROR -> _rate_limited_send(error_text) (:1066-1069)
       ├─ TYPING -> 平台钩子（默认 no-op） (:1071-1073)
       ├─ TOOL_START/END -> _on_tool_start/_on_tool_end (:1075-1081)
       └─ MESSAGE -> extract_text + extract_media -> reply_text/reply_media (:1083-1094)
```

## 2. 事件类型规则表

| 事件 | 缓冲 | 立即发送 | 取消超时守卫 | 源码锚点 |
|---|---|---|---|---|
| `MESSAGE` | 先冲刷已有缓冲 | 是 | 是 | `src/octop_gateway/channel.py:912-928` |
| `DELTA` | 是（`delta_buffer`） | 否 | 否 | `src/octop_gateway/channel.py:870-874` |
| `THINKING` | 否 | 受 `show_thinking` 控 | 否 | `src/octop_gateway/channel.py:875-877` |
| `THINKING_DELTA` | 是（独立 `thinking_buffer`） | 否 | 否 | `src/octop_gateway/channel.py:878-883` |
| `FLUSH` | 清空两个缓冲 | 是 | 否 | `src/octop_gateway/channel.py:884-894` |
| `COMPLETED` | 清空两个缓冲 | 是 | 是 | `src/octop_gateway/channel.py:895-911` |
| `ERROR` | 冲刷 delta | 是（错误文本） | 是 | `src/octop_gateway/channel.py:929-934` |
| `TYPING` | 否 | 平台钩子 | 否 | `src/octop_gateway/channel.py:1071-1073` |
| `TOOL_START`/`TOOL_END` | 否 | 受 `show_tool_hints` 控 | 否 | `src/octop_gateway/channel.py:1108-1128` |

## 3. 状态机与终态语义

```mermaid
stateDiagram-v2
    [*] --> Buffering: processor 开始
    Buffering --> Buffering: DELTA / THINKING_DELTA
    Buffering --> Sent: FLUSH / MESSAGE / COMPLETED
    Buffering --> Failed: ERROR
    Failed --> Closed: break + close_event_stream
    Sent --> Closed: COMPLETED
    Buffering --> TimeoutPlaceholder: reply_timeout*0.8
    TimeoutPlaceholder --> Buffering: 真实事件到达
```

- `ERROR` 是失败终态：消费端 `break` 且必须显式 `close_event_stream`，清理 5 秒超时（`src/octop_gateway/utils.py:22-42`）。持久失败历史需在 yield `ERROR` 前写完，之后不再保证有事件。
- `MessageEvent.error_event` 构造 `type=ERROR`、`error=message`（`src/octop_gateway/models.py:302-305`）；`_deliver_event` 取 `event.error` 或默认 `An unexpected error occurred.`（`src/octop_gateway/channel.py:1066-1069`）。

## 4. 限流、超时与错误隔离

| 边界 | 规则 | 锚点 |
|---|---|---|
| 一次一槽 | `_rate_limited_send` → `_clean_output` → `reply_text`；空文本短路不占槽 | `src/octop_gateway/channel.py:965-976` |
| 占位消息 | `timeout_strategy="placeholder"` 时发随机 `placeholder_text`；`"none"` 无动作 | `src/octop_gateway/channel.py:841-854`、`src/octop_gateway/constraints.py:90-95` |
| `<think>` 兼容 | `show_thinking=True` 套模板，否则剥离完整/未闭合标签 | `src/octop_gateway/channel.py:978-1034` |
| processor 异常 | 冲刷残余 delta + 通用英文提示，不暴露堆栈 | `src/octop_gateway/channel.py:938-954` |
| 流式渠道特例 | 仅 WeCom 覆盖 `handle_inbound`，用 `asyncio.wait` 做首字超时不取消生产者 | `src/octop_gateway/channels/wecom.py:350-431` |
| QQ 特例 | `_process_inbound` 覆盖为 C2C 流式帧，`StreamSession` 聚帧 | `src/octop_gateway/channels/qq/channel.py:635-879` |

## 5. 共变耦合与修改清单

1. 改事件枚举：同步 `MessageEventType`（`src/octop_gateway/models.py:127-139`）、所有工厂方法（`:212-305`）、`_deliver_event` 分支（`src/octop_gateway/channel.py:1043-1094`）与 `tests/test_models.py`。
2. 改缓冲策略：核对 `_process_inbound` 全部分支与 WeCom/QQ/Xiaoyi/Telegram 覆盖实现，跑 `tests/channels/test_error_delivery.py`、`tests/channels/test_typing_indicator.py`。
3. 改工具提示模板：同步 `ChannelConstraints` 模板（`src/octop_gateway/constraints.py:78-88`）与 `tool_hint_message`（`:98-110`）。
4. 改出站节流：同步 `_acquire_rate_slot`（`src/octop_gateway/channel.py:364-372`）与 [运行时基础设施](../architecture/runtime-infrastructure.md)。

工厂方法契约见 [API 参考](../contracts/api-reference.md)。
