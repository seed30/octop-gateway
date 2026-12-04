---
kind: workflow
scope: WF-06
status: draft
origin: generated
source_paths: [src/octop_gateway/manager.py, src/octop_gateway/channels/__init__.py, src/octop_gateway/channel.py, src/octop_gateway/models.py]
symbols: [ChannelManager, add_channel, register_channel_kind, probe_channel, _register_channel, remove_channel]
upstream: [business/index.md, contracts/api-reference.md]
downstream: [architecture/channel-adapters.md, contracts/configuration.md]
---

# `WF-06` · 渠道生命周期与插件注册

渠道从配置字典或 Config 对象开始，经类型校验、凭据校验、实例化、注册、启动与 worker 拉起进入运行态；停机或移除时反向清理。宿主还可在构造 `ChannelManager` 前通过 `register_channel_kind` 注入自定义适配器。

## 1. 符号级执行调用树

```text
[注册插件] register_channel_kind(kind, Cls, plugin_id=owner) -> src/octop_gateway/channels/__init__.py:137
  ├─ 内置 kind -> ValueError (:151-152)
  ├─ 非 BaseChannel 子类 -> TypeError (:153-154)
  └─ 其他 owner 占用 -> ValueError (:155-156)
[添加] manager.add_channel(...) -> src/octop_gateway/manager.py:369
  ├─ 解析 channel_type / processor（无 processor -> ValueError） (:479-498)
  ├─ BUILTIN_CHANNELS 查表 (:503-508)
  ├─ _build_config(dict -> Config.from_dict) (:563-574)
  ├─ missing_credentials -> ChannelCredentialsError (:509-512)
  ├─ _instantiate_channel (:524-561)
  └─ _register_channel (:633-680)
       ├─ 重复 channel_id -> ValueError (:635-637)
       ├─ 建 Queue + set_enqueue_callback (:640-642)
       ├─ 下发媒体后端与全局约束 (:644-652)
       └─ [已运行] channel.start 失败则回滚注册并 stop (:654-666) + 拉 worker (:667-672)
[探测] probe_channel (src/octop_gateway/manager.py:576-631)
  ├─ 元宝自动注入 probe_mode="sign_token" (:607-611)
  └─ start() 后 finally stop() (:628-631)
[移除/停机] remove_channel (:682-699) / stop (:186-217)
```

## 2. 配置解析与凭据规则表

| 规则 | 精确内容 | 锚点 |
|---|---|---|
| 配置来源优先级 | 显式 `channel_id`/`tenant_id` 参数 > `config.channel_id`/`config.tenant_id` > `uuid4().hex` | `src/octop_gateway/manager.py:548-553` |
| dict→Config | `_config_class_for` 从 `__init__` 的 `config` 类型注解解析；无注解则原样透传 | `src/octop_gateway/manager.py:36-63`、`:563-574` |
| 字符串清洗 | `from_dict` 对字符串 `strip()`；别名仅在正键缺省时生效；未知键忽略 | `src/octop_gateway/channel.py:96-136` |
| 凭据校验 | `missing_credentials()` 返回空的 `required_credentials` 列表即通过 | `src/octop_gateway/channel.py:138-149` |
| 微信特例 | `WeixinConfig.missing_credentials` 要求至少一个 account | `src/octop_gateway/channels/weixin/channel.py:160-165` |
| 元宝特例 | 仅校验 `app_key`/`app_secret`，兼容字段不参与 | `src/octop_gateway/channels/yuanbao/config.py:95-101` |
| 凭据错误 | `ChannelCredentialsError(kind, missing)` 只含结构化字段，不回显密钥 | `src/octop_gateway/channel.py:159-169` |

## 3. 状态机

```mermaid
stateDiagram-v2
    [*] --> Registered: add_channel 成功
    Registered --> Starting: 已运行且 channel.start
    Starting --> Running: worker 拉起
    Starting --> Registered: start 失败回滚
    Running --> Stopped: remove_channel / stop
    Registered --> Stopped: manager.stop
    Stopped --> [*]
```

- **不可违反**：`start` 失败不得留下「已注册但无 worker」的渠道，必须回滚 `_channels`/`_queues` 并 `stop`（`src/octop_gateway/manager.py:654-666`）。
- **不可违反**：插件 kind 不能覆盖内置 kind，且同 kind 只能由一个 owner 持有（`src/octop_gateway/channels/__init__.py:151-156`）。

## 4. 并发与故障隔离

| 边界 | 行为 | 锚点 |
|---|---|---|
| 多渠道启动 | 单渠道 `start()` 异常仅记日志，其余继续 | `src/octop_gateway/manager.py:162-169` |
| 多渠道停机 | 单渠道 `stop()` 异常仅记日志，继续清理 | `src/octop_gateway/manager.py:206-213` |
| 约束热更新 | `set_constraints(**kwargs)` 对已注册渠道逐字段 `setattr`，未知键忽略 | `src/octop_gateway/manager.py:223-243` |
| 插件卸载 | `unregister_channel_kind` 只删注册，不停实例、不删持久化配置 | `src/octop_gateway/channels/__init__.py:161-175` |
| 动态加载 | `_LazyBuiltinDict` 在首次访问时 importlib 加载，失败被 `suppress(Exception)` 吞掉 | `src/octop_gateway/channels/__init__.py:79-98` |

## 5. 共变耦合与修改清单

1. 新增内置渠道：`_CHANNEL_MAP`/`_CLASS_NAMES`（`src/octop_gateway/channels/__init__.py:12-59`）→ `ChannelKind`（`:26-42`）→ `manager.py` 便利方法与 `TYPE_CHECKING`（`src/octop_gateway/manager.py:15-25`、`:844-1062`）→ `tests/channels/test_channel_registration.py`。
2. 改配置解析：同步 `ChannelConfig.from_dict`（`src/octop_gateway/channel.py:96-136`）→ [配置模型](domain-models/config-model.md) → `tests/test_channel_config.py`。
3. 改注册/回滚：同步 `_register_channel`（`src/octop_gateway/manager.py:633-680`）与 `tests/test_manager.py`。
4. 改 probe：同步 `probe_channel`（`src/octop_gateway/manager.py:576-631`）与元宝 `probe_mode` 语义。

便利方法全集见 [API 参考](../contracts/api-reference.md)，插件边界见 [认知边界声明](../operations/boundary.md)。

配置字段的权威定义位于 `src/octop_gateway/models.py:177-186`（`InboundMessage` 的渠道标识与租户字段），新增配置字段须同步该模型。
