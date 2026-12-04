---
kind: domain-model
scope: message-model
status: draft
origin: generated
source_paths: [src/octop_gateway/models.py, src/octop_gateway/utils.py, src/octop_gateway/channel.py]
symbols: [InboundMessage, ContentType, TextContent, ImageContent, VideoContent, AudioContent, FileContent, ContentPart]
upstream: [business/domain-models/index.md, overview/glossary.md]
downstream: [integrations/topology-and-mapping.md, business/inbound-message-pipeline.md]
---

# 入站消息模型：`InboundMessage` 与 `ContentPart`

`InboundMessage` 是平台原生载荷归一化后的统一模型；`ContentPart` 是按 `type` 字段判别的五类内容联合。所有适配器必须返回完整 `InboundMessage`，宿主 processor 只依赖该模型，不感知平台 SDK 对象。

## 1. 实体字段字典

| 字段 | 类型 | 默认值 | 含义与约束 | 锚点 |
|---|---|---|---|---|
| `channel_id` | `str` | 必填 | 渠道实例 UUID，由 `BaseChannel.__init__` 生成 | `src/octop_gateway/models.py:177`、`src/octop_gateway/channel.py:233` |
| `channel_type` | `str` | `""` | 平台 kind，如 `qq`、`feishu` | `src/octop_gateway/models.py:178` |
| `tenant_id` | `str \| None` | `None` | 多租户标识 | `src/octop_gateway/models.py:179` |
| `channel_subject` | `ChannelSubject \| None` | `None` | 回复/会话目标；群消息为会话 ID | `src/octop_gateway/models.py:180` |
| `channel_session_id` | `str \| None` | `None` | 平台连接会话，断线重连后变化，非用户身份 | `src/octop_gateway/models.py:181` |
| `content` | `list[ContentPart]` | 必填 | 内容块列表 | `src/octop_gateway/models.py:182` |
| `group_context` | `GroupContext \| None` | `None` | 短期群上下文 | `src/octop_gateway/models.py:183` |
| `allowed_tools` | `list[str] \| None` | `None` | 单次工具上限；`None` 继承，`[]` 拒绝全部 | `src/octop_gateway/models.py:184-185` |
| `metadata` | `dict[str, Any]` | `{}` | 平台路由信息（群作者保留在 `sender_id`） | `src/octop_gateway/models.py:186` |
| `timestamp` | `float` | `time.time()` | 消息时间 | `src/octop_gateway/models.py:187` |
| `text`（property） | `str` | 派生 | 拼接所有 `TextContent.text`，换行连接 | `src/octop_gateway/models.py:189-196` |
| `has_media`（property） | `bool` | 派生 | 存在非 `TextContent` 块即为真 | `src/octop_gateway/models.py:198-201` |

## 2. 内容块判别联合字典

| `ContentType` | 类 | 独有字段 | 共享媒体字段 | 锚点 |
|---|---|---|---|---|
| `text` | `TextContent` | `text` | — | `src/octop_gateway/models.py:31-35` |
| `image` | `ImageContent` | `alt_text`、`width`、`height` | `url`、`size`、`mime_type`、`local_path`、`data` | `src/octop_gateway/models.py:38-63` |
| `video` | `VideoContent` | `duration`、`thumbnail_url` | 同上 | `src/octop_gateway/models.py:66-80` |
| `audio` | `AudioContent` | `duration` | 同上 | `src/octop_gateway/models.py:83-96` |
| `file` | `FileContent` | `filename` | 同上 | `src/octop_gateway/models.py:99-112` |

`ContentPart` 是带 `Field(discriminator="type")` 的 `Annotated` 联合，反序列化时按 `type` 字面量选择具体类（`src/octop_gateway/models.py:115-119`）。枚举值见 `ContentType` (`src/octop_gateway/models.py:21-28`)。

## 3. 字节源与媒体读取约定

媒体块可同时携带三种字节源，优先级为 `data`（base64）> `local_path`（MediaBackend 键）> `url`（远程）——权威实现在 `src/octop_gateway/channel.py:521-579`，字段文档在 `src/octop_gateway/models.py:38-52`。禁止直接 `open(local_path)` 或自行 `base64.b64decode(part.data)`；出站一律调 `load_media_bytes(part)`（`src/octop_gateway/channel.py:521`）。入站自动持久化由 `_persist_media_part` 回填 `local_path` 与 `size`（`src/octop_gateway/channel.py:608-639`）。

## 4. 合并与去重语义

`merge_messages` 对同会话多条消息：拼接 `content`；以首条 `metadata` 为基座，后续仅补缺键；取最早 `timestamp`；`allowed_tools` 若各条都非 `None` 则取交集并排序（`src/octop_gateway/utils.py:89-124`）。空列表抛 `ValueError("Cannot merge empty message list")`，单条原样返回。`has_text`/`has_media`/`extract_text`/`extract_media` 提供只读检查（`src/octop_gateway/utils.py:53-74`）。`GroupContextManager._merge_messages` 用 `message_id` 或 `sender_id+text+media` 做另一层去重（`src/octop_gateway/group_context.py:349-364`）。

## 5. 共变耦合与修改清单

- 新增字段：给默认值 → 同步全部 `parse_inbound`（参见 [字段映射表](../../integrations/topology-and-mapping.md)）→ 同步 `merge_messages` → 跑 `tests/test_models.py`、`tests/test_utils.py`。
- 改判别键 `type`：同步 `ContentType` 枚举与所有平台内容构造点，Pydantic 反序列化会受影响。
- 改字节源优先级：同步 `load_media_bytes`（`src/octop_gateway/channel.py:521-579`）与 [媒体生命周期](../media-lifecycle.md)。
- 改 `allowed_tools` 合并：同步 `merge_messages`（`src/octop_gateway/utils.py:103-123`）与 [群会话策略](../group-conversation-policy.md)。

术语别名见 [术语映射表](../../overview/glossary.md)。
