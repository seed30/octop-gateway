---
kind: panorama
scope: system-architecture
status: draft
origin: generated
source_paths: [src/octop_gateway/__init__.py, src/octop_gateway/manager.py, src/octop_gateway/channel.py, src/octop_gateway/channels/__init__.py, src/octop_gateway/media.py]
symbols: [ChannelManager, BaseChannel, BUILTIN_CHANNELS, MediaBackend, start, handle_inbound]
upstream: [INDEX.md]
downstream: [architecture/index.md, integrations/index.md, business-architecture.md]
---

# 系统技术架构

`octop-gateway` 是一个**进程内 Python 库**（非 HTTP 服务）：宿主用 `ChannelManager` 装配若干 `BaseChannel` 适配器，适配器把十个 IM 平台的入站事件归一化为 `InboundMessage`，宿主提供的 `MessageProcessor` 产出 `MessageEvent` 流，再由共享出站栈投递回平台。核心规则是「核心层不导入任何 `channels/*`，适配器之间互不导入」。

## 1. 运行时分层与依赖拓扑

```mermaid
graph TB
    subgraph trigger ["接入与触发层"]
        SDK["平台 SDK / Webhook<br/>10 种渠道适配器"]
        Queue["ChannelManager 队列<br/>每渠道 N worker"]
    end
    subgraph orchestration ["编排与契约层"]
        Manager["ChannelManager<br/>manager.py"]
        Processor["MessageProcessor<br/>宿主的异步生成器"]
    end
    subgraph core ["核心引擎层"]
        Channel["BaseChannel<br/>入站模板 + 出站节流"]
        Group["GroupContextManager<br/>群策略与短期缓冲"]
        Constraints["ChannelConstraints<br/>限流/超时/typing"]
    end
    subgraph infra ["存储与底座层"]
        Media["MediaBackend<br/>字节存取"]
        Push["push_routing<br/>主动推送路由"]
    end

    SDK --> Queue --> Manager
    Manager --> Channel --> Processor
    Channel --> Group
    Channel --> Constraints
    Channel --> Media
    Manager --> Push --> Channel
```

| 架构层 | 包含文件 | 核心职责 | 越界禁令 |
|---|---|---|---|
| 接入与触发层 | `src/octop_gateway/channels/`（`discord.py`、`feishu.py`、`dingtalk.py`、`wecom.py`、`mqtt.py`、`qq/`、`telegram/`、`weixin/`、`xiaoyi/`、`yuanbao/`） | 平台连接、原生载荷解析、回调线程重入事件循环 | 禁止适配器互相 import；禁止把平台 SDK 对象透传到 processor |
| 编排层 | `src/octop_gateway/manager.py:66-1062` | 渠道注册、队列/worker、会话串行、主动推送广播 | 禁止在 manager 内拼装平台私有字典 |
| 核心引擎层 | `src/octop_gateway/channel.py:204-1178`、`src/octop_gateway/group_context.py:224-441`、`src/octop_gateway/constraints.py:28-282` | 入站模板、事件分发、媒体解析、限流超时与群策略 | 核心层不得 import 任何 `channels/*` 模块 |
| 模型与底座层 | `src/octop_gateway/models.py:21-334`、`src/octop_gateway/media.py:19-75`、`src/octop_gateway/push_routing.py:8-53`、`src/octop_gateway/utils.py:25-188` | 统一数据模型、可插拔字节存储、推送元数据清洗 | 禁止把 `local_path` 当真实文件路径直接打开 |

## 2. 核心业务主线速览

| 业务主线 | 关键入口（`路径:行号`） | 演进活跃度 | 主干链路 | 流程专页 |
|---|---|---|---|---|
| 入站消息归一化与分发 | `BaseChannel.handle_inbound` (`src/octop_gateway/channel.py:757`) | 🏛️ 稳定基石 | SDK 回调 → `enqueue` → worker → `handle_inbound` → processor | [入站消息主干流程](../business/inbound-message-pipeline.md) |
| 流式事件合并与投递 | `BaseChannel._process_inbound` (`src/octop_gateway/channel.py:822`) | ⚠️ 高危热点 | `DELTA` 缓冲 → `COMPLETED` 合并 → `_rate_limited_send` | [流式事件与投递](../business/streaming-and-event-delivery.md) |
| 群激活与被动上下文 | `GroupContextManager.prepare` (`src/octop_gateway/group_context.py:304`) | ⚠️ 高危热点 | `accepts` → `prepare` → `mark_replied` | [群会话策略](../business/group-conversation-policy.md) |
| 媒体入站持久化与出站上传 | `BaseChannel.load_media_bytes` (`src/octop_gateway/channel.py:521`) | 🏛️ 稳定基石 | `fetch_remote_media` → `backend.save` → `load_media_bytes` | [媒体生命周期](../business/media-lifecycle.md) |
| 主动推送 | `ChannelManager.push_text` (`src/octop_gateway/manager.py:317`) | 🏛️ 稳定基石 | manager → channel → `resolve_push_subject` → `_send_*` | [主动推送](../business/proactive-push.md) |

## 3. 进程启动装配与停机序列

```text
宿主 main()（examples/all_channels.py:24）
  ├─ [1. 构造] ChannelManager.__init__ (src/octop_gateway/manager.py:89) -> 读 workers_per_channel / queue_maxsize / media_backend / processor
  ├─ [2. 启动] ChannelManager.start (src/octop_gateway/manager.py:132)
  │    ├─ 默认 FileSystemMediaBackend("/") 并下发 set_media_backend (:143-148)
  │    ├─ 每渠道建 Queue + set_enqueue_callback (:154-160)
  │    ├─ 逐渠道 channel.start()，单渠道失败被隔离 (:162-169)
  │    └─ 每渠道拉起 workers_per_channel 个 worker task (:171-178)
  ├─ [3. 注册] add_channel (src/octop_gateway/manager.py:369) -> _build_config (:563) -> _instantiate_channel (:524) -> _register_channel (:633)
  └─ [4. 停机] ChannelManager.stop (src/octop_gateway/manager.py:186) -> 取消 worker/interrupt task -> channel.stop -> 清队列与锁
```

## 4. 跨切面工程机制速查表

| 机制维度 | 核心符号与源码锚点 | 全局实现规则 |
|---|---|---|
| 线程重入 | `BaseChannel.enqueue` (`src/octop_gateway/channel.py:1173`)、`ChannelManager.enqueue` (`src/octop_gateway/manager.py:249-269`) | SDK 回调线程通过 `call_soon_threadsafe` 投递；无事件循环时 `put_nowait` 兜底，队列满则丢弃并记日志 |
| 会话串行 | `ChannelManager._session_lock` (`src/octop_gateway/manager.py:766-769`) | 锁键 `channel_id:session_key`，防止跨平台/跨账号原生 ID 碰撞 |
| 节流与超时 | `RateLimiter.acquire` (`src/octop_gateway/constraints.py:146-165`)、`ReplyTimeoutGuard._countdown` (`src/octop_gateway/constraints.py:225-233`) | 滑动窗口阻塞式获取；超时在 `timeout*0.8` 时触发占位消息 |
| 群权限门禁 | `GroupContextManager.accepts` (`src/octop_gateway/group_context.py:244-252`) | 非 owner 的斜杠命令在批处理、宿主回调与媒体下载之前静默丢弃 |
| 推送元数据剥离 | `strip_ephemeral_push_meta` (`src/octop_gateway/push_routing.py:49-53`) | 主动推送移除 16 个回合级键，避免误走被动回复通道 |
| 错误隔离 | `ChannelManager._worker_loop` (`src/octop_gateway/manager.py:710-764`)、`BaseChannel._process_inbound` (`src/octop_gateway/channel.py:938-954`) | 单条消息异常不终止 worker；processor 异常统一回送英文兜底提示 |

详见 [组件技术架构总表](../architecture/index.md) 与 [上下游集成总览](../integrations/index.md)。

包导出清单由 `src/octop_gateway/__init__.py:15-88` 锁定，渠道注册表由 `src/octop_gateway/channels/__init__.py:126` 延迟装配；二者变更必须同步 [API 参考](../contracts/api-reference.md)。
