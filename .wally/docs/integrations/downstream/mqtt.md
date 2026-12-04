---
kind: downstream-contract
scope: mqtt
status: draft
origin: generated
source_paths: [src/octop_gateway/channels/mqtt.py, src/octop_gateway/channel.py]
symbols: [MQTTConfig, MQTTChannel, _on_message, _send_text, _send_media, parse_inbound]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: []
---

# 下游出向接口契约：MQTT Broker

MQTT 渠道用 `paho-mqtt` 在后台网络线程订阅主题、发布文本。协议无原生媒体通道：带 URL 的媒体发成 `[label: url]` 文本，仅内联字节发成不可投递标记，绝不静默丢弃。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点 |
|---|---|---|
| 封装文件 | `src/octop_gateway/channels/mqtt.py` | `src/octop_gateway/channels/mqtt.py:26-66` |
| 必填凭据 | `host`；默认端口 8883，TLS 默认开启 | `src/octop_gateway/channels/mqtt.py:48-63` |
| 订阅/发布主题 | `devices/+/in` / `devices/{client_id}/out` | `src/octop_gateway/channels/mqtt.py:53-54` |
| QoS | 默认 2；`clean_session=True`；协议 MQTTv311 | `src/octop_gateway/channels/mqtt.py:55-56`、`:118-124` |
| TLS | `tls_ca_pem`（内联）或 `tls_ca_certs`（文件），可加客户端证书 | `src/octop_gateway/channels/mqtt.py:129-140` |
| 重连退避 | `min_delay=1`、`max_delay=10` | `src/octop_gateway/channels/mqtt.py:145` |
| 限流 | `send_rate_limit=(30, 60.0)` | `src/octop_gateway/channels/mqtt.py:95-100` |

## 2. 本仓上游调用方反查表

| 封装方法 | 上游调用方 | 所属业务流 | 调用点锚点 |
|---|---|---|---|
| `_on_message` | paho 网络线程回调 | [WF-01 入站主干](../../business/inbound-message-pipeline.md) | `src/octop_gateway/channels/mqtt.py:142-144`、`:198-233` |
| `_send_text` | `_send_content`、`_send_media` | [WF-03 流式投递](../../business/streaming-and-event-delivery.md) | `src/octop_gateway/channels/mqtt.py:243-257` |
| `_send_media` | `_send_content` | [WF-05 媒体生命周期](../../business/media-lifecycle.md) | `src/octop_gateway/channels/mqtt.py:250-257` |
| `parse_inbound` | `_prepare_inbound` | [WF-01 入站主干](../../business/inbound-message-pipeline.md) | `src/octop_gateway/channel.py:787` |

## 3. 封装方法总清单

| 序号 | 方法 | 下游目标 | 读写 | 幂等/重试 | 定义锚点 |
|---|---|---|---|---|---|
| 1 | `start` | broker connect + subscribe | 读 | SDK 重连 | `src/octop_gateway/channels/mqtt.py:102-159` |
| 2 | `_on_connect` | 订阅 `subscribe_topic` | 读 | 重连后重订阅 | `src/octop_gateway/channels/mqtt.py:171-185` |
| 3 | `_on_message` | 解析 JSON payload 并入队 | 读 | 异常只记日志 | `src/octop_gateway/channels/mqtt.py:198-233` |
| 4 | `_send_text` | `client.publish(topic, text, qos)` | 写 | 无回执校验 | `src/octop_gateway/channels/mqtt.py:235-241` |
| 5 | `_send_media` | 文本标记回退 | 写 | 不可静默返回 | `src/octop_gateway/channels/mqtt.py:250-257` |

## 4. 逐方法请求字典与响应解包

### 4.1 发布参数

`topic = config.publish_topic.format(client_id=subject.metadata.get("client_id") or subject.subject_id)`；`client.publish(topic, text, qos=config.qos)` 后记 debug 日志（含主题与字符数）（`src/octop_gateway/channels/mqtt.py:235-241`）。未连接或无文本时直接返回（`:236`）。

### 4.2 入站 native 字典

`_on_message` 解析 payload 后构造：`client_id`、`text`、`topic`、`raw_payload`（`src/octop_gateway/channels/mqtt.py:198-230`）。`parse_inbound` 从该字典生成 `InboundMessage`，`channel_subject.subject_id = client_id`、`chat_type="direct"`、`metadata` 同样携带四个键（`src/octop_gateway/channels/mqtt.py:259-286`）。

### 4.3 媒体降级字典

| 条件 | 发送文本 | 锚点 |
|---|---|---|
| `media.url` 非空 | `[Image: url]` / `[File: url]` 等（`_get_media_label`） | `src/octop_gateway/channels/mqtt.py:250-255` |
| 仅 `data` 或 `local_path` | `[Image (local file, not deliverable on MQTT)]` | `src/octop_gateway/channels/mqtt.py:253-257` |
| 两者皆无 | 不发任何内容（无可视载荷） | `src/octop_gateway/channels/mqtt.py:250-257` |

### 4.4 错误与降级翻译

| 条件 | 行为 | 锚点 |
|---|---|---|
| `host` 为空 | `start` 抛 `RuntimeError("MQTTChannel: host is required")` | `src/octop_gateway/channels/mqtt.py:104-105` |
| 主题缺失 | 抛 `RuntimeError` 要求 `subscribe_topic`/`publish_topic` | `src/octop_gateway/channels/mqtt.py:106-107` |
| 缺 `paho-mqtt` | `ImportError` 提示安装命令 | `src/octop_gateway/channels/mqtt.py:109-112` |
| 畸形消息 | `_on_message` 记异常但继续处理后续消息 | `src/octop_gateway/channels/mqtt.py:231-233` |

## 5. 共变耦合与修改清单

- 改主题模板：同步 `MQTTConfig` 默认值（`src/octop_gateway/channels/mqtt.py:53-54`）、`_send_text` 格式化（`:238-240`）与 `.env.example` 的 `MQTT_*` 键。
- 改 TLS 配置：同步 `start` 的 `ssl_context` 构造（`src/octop_gateway/channels/mqtt.py:129-140`）与 [配置手册](../../contracts/configuration.md)。
- 改 media 标记文本：同步 `_send_media`（`src/octop_gateway/channels/mqtt.py:250-257`）与 `tests/channels/test_mqtt.py`。

主题与凭据的环境变量清单见 [配置项全集](../../contracts/configuration.md)。
