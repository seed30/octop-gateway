---
kind: workflow
scope: WF-02
status: draft
origin: generated
source_paths: [src/octop_gateway/group_context.py, src/octop_gateway/models.py, src/octop_gateway/channel.py, src/octop_gateway/manager.py]
symbols: [GroupContextManager, GroupContextConfig, GroupContextPolicy, accepts, prepare, mark_replied, should_persist_media]
upstream: [business/index.md, contracts/configuration.md]
downstream: [integrations/downstream/qq.md, integrations/downstream/discord.md, business/domain-models/event-and-subject.md]
---

# `WF-02` · 群会话策略与被动上下文

`group_context.py` 把「平台让机器人看到多少消息」（visibility）与「机器人何时回复」（activation）拆成正交两轴，并为未触发回复的群消息保留有界短期上下文。该流程是权限高危区：非 owner 命令在进入宿主回调、媒体下载与 processor 之前被静默丢弃。

## 1. 符号级执行调用树

```text
[入站群消息] ChannelManager._put_to_queue (:271)
  ├─ channel.parse_inbound(payload) (:277)
  └─ group_context_manager.accepts(message) (:281) -> false 直接 return
[worker] _worker_loop (:710)
  ├─ accepts 二次校验 (:729)
  └─ get_debounce_key / should_batch_inbound (:731-737)
       └─ protects_command / protects_tools 命中则不合并他人消息 (src/octop_gateway/channel.py:1145-1155)
[模板] _prepare_inbound (:782)
  ├─ group_context.accepts(message) (:789)
  ├─ should_persist_media(message) (:799)
  └─ group_context.prepare(message) (:802)
       ├─ accepts 再校验 (:306)
       ├─ owner_tools_only && 非 owner -> allowed_tools=[] (:310-315)
       ├─ _expire 按 TTL 淘汰 (:322)
       ├─ _effective_activation → ALWAYS/mention + capability_degraded (:323)
       ├─ [不触发] _append 被动缓冲 → return None (:325-328)
       └─ [触发] 合并平台上下文 + 本地缓冲 → GroupContext (:330-347)
[成功] _finalize_inbound -> mark_replied (:817-820) -> 一次性清空缓冲 (:379-386)
```

## 2. 精确规则与阈值表

| 规则 | 精确条件 | 结果 | 锚点 |
|---|---|---|---|
| 群判定 | `metadata.chat_type == "group"` 或 `channel_subject.chat_type == "group"` | 决定是否启用全部保护 | `src/octop_gateway/group_context.py:254-258` |
| 命令正则 | `^\s*/([a-zA-Z][\w-]*)(?:\s[\s\S]*)?$` | 仅匹配消息开头的完整斜杠命令；路径、URL、代码块不算 | `src/octop_gateway/group_context.py:26` |
| 内置命令集 | 34 个名字（含 `model`、`new`、`help`、`delete`、`stop`、`cron` 等） | 命中才触发 owner 校验 | `src/octop_gateway/group_context.py:27-64` |
| owner 判定 | `sender_id` 为非空字符串且不等于 `"unknown"` 且在 `owner_ids` | 否则命令被丢弃 | `src/octop_gateway/group_context.py:266-268` |
| 默认值 | `owner_commands_only=True`、`owner_ids=[]` | 未配置 owner 时所有群命令被拒 | `src/octop_gateway/group_context.py:113-114` |
| 历史缓冲 | `history_limit=10`、`history_ttl_seconds=300` | 超限弹头；TTL 过期整键清空 | `src/octop_gateway/group_context.py:110-111`、`:430-441` |
| 激活降级 | `activation=always` 且 `visibility != all` | 降为 `mention`，`capability_degraded=True` | `src/octop_gateway/group_context.py:366-372` |
| 媒体是否下载 | 当前轮媒体总保留；被动媒体仅 `visibility != mention_only && history==recent && limit>0` | 避免为会被丢弃的消息下载 | `src/octop_gateway/group_context.py:275-302` |
| `enabled=false` | 仅关闭激活/上下文处理 | 命令与工具保护仍生效 | `src/octop_gateway/group_context.py:316-320`、`:244-253` |

## 3. 策略状态机

```mermaid
stateDiagram-v2
    [*] --> Visible: 平台投递群消息
    Visible --> Blocked: 非 owner 命令
    Visible --> PassiveBuffer: 未提及且 history=recent
    Visible --> Triggered: mentioned 或 activation=always
    PassiveBuffer --> Triggered: 后续触发消息合并缓冲
    Triggered --> Replied: processor 成功
    Triggered --> Failed: ERROR/异常
    Replied --> Cleared: clear_after_reply
    Failed --> PassiveBuffer: 缓冲保留至 TTL
    Blocked --> [*]
```

- **不可违反**：可见性不等同于回复权；`activation=always` 必须搭配 `visibility=all`，否则降级（`src/octop_gateway/group_context.py:366-372`）。
- **不可违反**：`owner_tools_only` 的保护在 `enabled=false` 时仍执行，且非 owner 仍可普通聊天（`src/octop_gateway/group_context.py:310-315`）。

## 4. 配置覆盖与幂等

`GroupContextConfig.resolve` 先取全局策略，再覆盖通配键 `*`，最后覆盖具体 `conversation_id`（`src/octop_gateway/group_context.py:162-183`）；`_overlay` 逐字段合并（`:200-214`）。`from_dict` 对 `owner_ids` 去重去空，对 bool 字段强类型校验（`:67-76`、`:140-160`）。`_merge_messages` 以 `message_id` 或 `sender_id+text+media` 为去重键合并平台与本地上下文（`:349-364`）。权限降级时宿主应调 `clear(conversation_id)` 立即清缓冲（`:388-390`）。

## 5. 共变耦合与修改清单

1. 改命令集合：同步 `_OCTOP_COMMANDS`（`src/octop_gateway/group_context.py:27-64`）与宿主 slash catalog；跑 `tests/test_group_context.py`、`tests/channels/test_qq_group_commands.py`。
2. 改缓冲阈值：同步 `GroupContextPolicy` 默认值（`:102-115`）、`GroupContextConfig.from_dict` 解析（`:140-160`）与 [配置手册](../contracts/configuration.md)。
3. 改工具保护：同步 `InboundMessage.allowed_tools`（`src/octop_gateway/models.py:184-185`）、`merge_messages` 交集逻辑（`src/octop_gateway/utils.py:103-123`）与宿主运行时过滤。
4. 改群元数据：核对各 `parse_inbound` 的 `metadata.chat_type`、`sender_id`、`bot_mentioned` 写入点。

入站前置流程见 [入站消息主干](inbound-message-pipeline.md)，字段映射见 [参数组装表](../integrations/topology-and-mapping.md)。

入队时的群准入由 `src/octop_gateway/manager.py:271-296`（`_put_to_queue`）前置执行，修改判定顺序必须同步该调用点。
