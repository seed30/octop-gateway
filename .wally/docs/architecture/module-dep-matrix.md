---
kind: component
scope: module-dep-matrix
status: draft
origin: generated
source_paths: [src/octop_gateway/manager.py, src/octop_gateway/channel.py, src/octop_gateway/models.py, src/octop_gateway/channels/__init__.py, src/octop_gateway/channels/feishu.py, src/octop_gateway/channels/qq/channel.py, src/octop_gateway/media.py]
symbols: [ChannelManager, BaseChannel, BUILTIN_CHANNELS, _LazyBuiltinDict, register_channel_kind]
upstream: [architecture/index.md]
downstream: [operations/pitfalls-and-adr.md, integrations/index.md]
---

# 仓内模块依赖矩阵与影响面图谱

本仓为**单仓模式**：不存在跨仓 `repo_deps`，`repoDeps` 为空数组。依赖边全部落在 `src/octop_gateway` 内部与外部平台 SDK 之间；核心层对 `channels/*` 的引用仅通过 `channels/__init__.py` 的延迟注册表发生。

## 1. 模块依赖矩阵（行 → 列）

| 调用方模块 \ 被依赖 | `models.py` | `channel.py` | `manager.py` | `constraints.py` | `group_context.py` | `media.py` | `utils.py` | `push_routing.py` | `channels/*` |
|---|---|---|---|---|---|---|---|---|---|
| `models.py` | — | 无 | 无 | 无 | 无 | 无 | 无 | 无 | 无 |
| `channel.py` | ✅ `src/octop_gateway/channel.py:35-46` | — | 无 | ✅ `:26-32` | ✅ `:33` | ✅ `:34` | ✅ `:48` | ✅ `:47` | 无（仅 `manager` 侧间接） |
| `manager.py` | ✅ `src/octop_gateway/manager.py:13` | ✅ `:11` | — | 无 | 经 channel 间接 | ✅ `:12` | 无 | 无 | ✅ 局部延迟导入 `:501-503` |
| `constraints.py` | 无 | 无 | 无 | — | 无 | 无 | 无 | 无 | 无 |
| `group_context.py` | ✅ `src/octop_gateway/group_context.py:20` | 无 | 无 | 无 | — | 无 | 无 | 无 | 无 |
| `utils.py` | ✅ `src/octop_gateway/utils.py:10-19` | 无 | 无 | 无 | 无 | 无 | — | 无 | 无 |
| `push_routing.py` | 无 | 无 | 无 | 无 | 无 | 无 | 无 | — | 无 |
| `media.py` | 无 | 无 | 无 | 无 | 无 | — | 无 | 无 | 无 |
| `channels/*` | ✅ 全部适配器 | ✅ 全部适配器 | 无 | ✅ 多数适配器 | ✅ 群适配器 | ✅ 需媒体适配器 | ✅ 多数适配器 | ✅ WeCom/QQ | 无（适配器互不导入） |

**环检测结果**：无静态循环导入。`manager.py` 对 `channels` 的导入放在函数体内（`src/octop_gateway/manager.py:501-503`、`:539-541`、`:592-594`）以规避 SDK 加载开销；`channels/__init__.py` 用 `_LazyBuiltinDict` 延迟加载全部平台类（`src/octop_gateway/channels/__init__.py:72-126`）。

## 2. 高扇入底座（修改即全局影响）

| 高扇入模块 | 被依赖方数量 | 关键入口 | 影响面 | 修改红线 |
|---|---|---|---|---|
| `models.py` | 9+（核心层全量 + 10 适配器） | `InboundMessage` (`src/octop_gateway/models.py:168`)、`MessageEvent` (`:204`)、`ContentPart` (`:116`) | 改字段会同时影响解析、合并、出站与所有单测 | 新增字段必须给默认值并同步 `merge_messages` (`src/octop_gateway/utils.py:89-124`) 与域名模型页 |
| `channel.py` | 10 适配器 + manager | `handle_inbound` (`src/octop_gateway/channel.py:757`)、`_process_inbound` (`:822`) | 改模板会波及全部平台投递 | 禁止在模板内新增平台私有分支；用 `_preprocess_inbound`/`_process_inbound` 钩子 |
| `channels/__init__.py` | manager + 宿主 | `BUILTIN_CHANNELS` (`src/octop_gateway/channels/__init__.py:126`)、`register_channel_kind` (`:137`) | 改 `_CHANNEL_MAP` 必须同步 `ChannelKind` (`:26`) 与 parity 单测 | 内置 kind 不可被插件覆盖 (`:151-152`) |
| `constraints.py` | channel + 多数适配器 | `ChannelConstraints` (`src/octop_gateway/constraints.py:28`)、`RateLimiter` (`:128`) | 限流/超时参数变化影响所有出站 | 子类内部不得重复获取限流槽 |
| `media.py` | channel + 上传型适配器 | `MediaBackend` (`src/octop_gateway/media.py:19`) | 键语义改变会让所有已存 `local_path` 失效 | `get_local_path` 默认 `None`，非文件后端不可用 |

## 3. 渠道适配器扇出拓扑

```mermaid
graph LR
    subgraph registry ["注册中心"]
        Map["_CHANNEL_MAP + _CLASS_NAMES"]
        Lazy["_LazyBuiltinDict"]
    end
    subgraph adapters ["10 种内置适配器"]
        F["feishu / feishu_dedup"]
        D["dingtalk"]
        Q["qq + stream + login_qr"]
        W["wecom / weixin / xiaoyi"]
        O["yuanbao / telegram / discord / mqtt"]
    end
    subgraph sdk ["外部 SDK / 协议"]
        S1["lark-oapi / dingtalk-stream"]
        S2["websockets / aiohttp / paho"]
        S3["discord.py / python-telegram-bot"]
    end
    Map --> Lazy --> F & D & Q & W & O
    F & D --> S1
    Q & W --> S2
    O --> S3
```

`register_channel_kind` 允许宿主在构造 `ChannelManager` 前注入自定义 `BaseChannel` 子类：同一 `plugin_id` 可重载，其他 owner 或内置 kind 冲突抛 `ValueError`（`src/octop_gateway/channels/__init__.py:137-159`）；`unregister_channel_kind` 只移除注册，不停机也不删持久化配置（`:161-175`）。

## 4. 共变耦合与修改清单

- **新增内置渠道**：改 `_CHANNEL_MAP` 与 `_CLASS_NAMES` (`src/octop_gateway/channels/__init__.py:12-59`) → 补 `ChannelKind` 枚举 (`:26-42`) → 在 `manager.py` 加便利方法与 `TYPE_CHECKING` 导入 (`src/octop_gateway/manager.py:15-25`、`:844-1062`) → 补 `tests/channels/test_<kind>.py` → 更新 [适配器总览](channel-adapters.md) 与 [组件总表](index.md)。
- **调整 `InboundMessage` 字段**：同步 `parse_inbound` 全量适配器、`merge_messages` (`src/octop_gateway/utils.py:89-124`)、[消息模型](../business/domain-models/message-model.md) 与 [术语表](../overview/glossary.md)。
- **调整出站节流**：同步 `BaseChannel._acquire_rate_slot` (`src/octop_gateway/channel.py:364-372`)、各 `_default_constraints`、[限流与群策略](runtime-infrastructure.md) 与 `tests/test_constraints.py`。
- **平台字典变更**：定位 [下游契约总览](../integrations/index.md) 对应页，核对请求字典键与单测桩后再改适配器；不得只改 `BaseAdapter` 层。

历史高危联动与死代码警示见 [高危雷区与历史陷阱](../operations/pitfalls-and-adr.md)。

飞书侧的高扇入入口位于 `src/octop_gateway/channels/feishu.py:502`（`_on_message_event`），修改事件解析必须同步该反查表与飞书下游契约。
