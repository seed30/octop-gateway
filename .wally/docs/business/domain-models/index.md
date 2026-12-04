---
kind: domain-model
scope: domain-models-index
status: draft
origin: generated
source_paths: [src/octop_gateway/models.py, src/octop_gateway/group_context.py, src/octop_gateway/channel.py, src/octop_gateway/constraints.py]
symbols: [InboundMessage, MessageEvent, ContentPart, ChannelSubject, GroupContext, ChannelConfig, ChannelConstraints]
upstream: [business/index.md, overview/glossary.md]
downstream: [business/domain-models/message-model.md, business/domain-models/event-and-subject.md, business/domain-models/config-model.md]
---

# 核心领域与数据模型总览

本仓无数据库表，领域模型全部是内存中的 Pydantic v2 模型与 dataclass。模型分四组：入站消息、出站事件、路由与群上下文、配置与约束；所有字段定义集中在 `src/octop_gateway/models.py`，策略与约束分别落在 `group_context.py` 与 `constraints.py`。

## 1. 模型关系图

```mermaid
erDiagram
    InboundMessage ||--o{ ContentPart : contains
    InboundMessage ||--o| ChannelSubject : targets
    InboundMessage ||--o| GroupContext : attaches
    GroupContext ||--o{ GroupContextMessage : buffers
    MessageEvent ||--o{ ContentPart : contains
    ChannelSubject ||--o| ChannelConfig : configured_by
    BaseChannel ||--o| ChannelConstraints : enforces
    BaseChannel ||--o{ ChannelSubject : tracks
```

## 2. 模型分组与权威定义

| 分组 | 核心模型 | 定义锚点 | 读写归属 | 详情 |
|---|---|---|---|---|
| 入站消息 | `InboundMessage`、`ContentType`、`TextContent`/`ImageContent`/`VideoContent`/`AudioContent`/`FileContent`、`ContentPart` | `src/octop_gateway/models.py:21-119`、`:168-201` | 各适配器 `parse_inbound` 写；processor 与 `merge_messages` 读 | [消息模型](message-model.md) |
| 出站事件 | `MessageEventType`、`MessageEvent` | `src/octop_gateway/models.py:127-139`、`:204-305` | processor 产出；`BaseChannel._process_inbound` 消费 | [事件与主题模型](event-and-subject.md) |
| 路由与群上下文 | `ChannelSubject`、`GroupContextMessage`、`GroupContext` | `src/octop_gateway/models.py:147-165`、`:313-334` | `_track_subject` 与 `GroupContextManager` 写 | [事件与主题模型](event-and-subject.md) |
| 配置与约束 | `ChannelConfig`、`GroupContextConfig`、`GroupContextPolicy`、`ChannelConstraints` | `src/octop_gateway/channel.py:61-156`、`src/octop_gateway/group_context.py:102-214`、`src/octop_gateway/constraints.py:27-120` | 宿主配置；manager 下发与热更新 | [配置模型](config-model.md) |

## 3. 持久化归属（Writer / Reader）

| 数据 | 是否持久化 | Writer | Reader | 生命周期 |
|---|---|---|---|---|
| `InboundMessage` | 否 | 平台适配器 `parse_inbound` | worker / processor | 单轮内存 |
| `ContentPart.local_path` | 是（指向后端键） | `_persist_media_part` | `load_media_bytes` | 随媒体后端 |
| `ChannelSubject` | 否（内存注册表） | `_track_subject` | `resolve_push_subject`、`list_subjects` | channel 实例存活期 |
| `GroupContext` 被动缓冲 | 否（内存 deque） | `GroupContextManager._append` | `prepare` 合并 | TTL 300s / 回复后清空 |
| 飞书去重记录 | 是（可选 SQLite） | `FeishuDedupStore` | `_is_duplicate` | 24h TTL |
| 媒体字节 | 是 | `MediaBackend.save` | `MediaBackend.read` | 由后端实现决定 |

## 4. 共变耦合与修改清单

- 模型字段新增必须给默认值，否则旧平台配置与历史单测会失败；同步 `from_dict`、merge 逻辑与全部 `parse_inbound`。
- 枚举字面量变更（如 `MessageEventType`）需要同步工厂方法、事件分发分支与测试。
- 配置键变更需同步平台 Config 的 `field_aliases`、`.env.example` 与 [配置手册](../../contracts/configuration.md)。
- 修改 `GroupContext` 语义需同步 `GroupContextManager.prepare` 与 [群会话策略](../group-conversation-policy.md)。

术语对照见 [领域术语映射](../../overview/glossary.md)，字段映射见 [参数组装表](../../integrations/topology-and-mapping.md)。
