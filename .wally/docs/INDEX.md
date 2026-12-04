# octop-gateway · Agent 知识库总路由表（INDEX）

> **Agent 读取规程（必读）**：
> 1. **禁止一次性全量读取 `.wally/docs/`**。先查下方「任务意图路由表」或「源码路径反向索引」，只打开命中的 1–3 篇目标文档（可用 `Read(limit=15)` 先看顶部 YAML 头确认 `source_paths`、`symbols` 与 `status`）。
> 2. **弱命中与草稿核验纪律**：标记 `status: draft` 的文档为源码提取草稿；从文档拿到 `路径:行号`（`符号名`）、上下游字典结构与「共变耦合清单」后，执行修改前必须调用 `Read(path, offset, limit)` 复核源码字面实现（近邻词线索不等于原词覆盖）。
> 3. **人工精修保护**：标记 `origin: human` 或 `status: verified` 的页面为人工确认权威结论，后续重跑知识库严禁覆盖。基准提交：`ai-infra/wally-init-20261204-c31659` @ `2533aed`。

`octop-gateway` 是 Python 3.12+ 的多平台 IM 渠道桥接库：宿主提供单个 `MessageProcessor`，`ChannelManager` 用异步队列与 worker 池编排十个 `BaseChannel` 适配器，把平台原生事件归一化为 `InboundMessage`，再把 `MessageEvent` 流投递回平台。本仓无 HTTP 服务、无数据库、无 CLI；对外入口即公共 SDK API，运行期副作用仅为媒体字节与可选 SQLite 去重库。

---

## 1. 任务意图最短路由表（Agent Intent Router）

| Agent 当前待办任务类型 | 按序必读文档（1 → 2 → 3） |
|---|---|
| **上游加字段透传/组装给下游** | [参数组装与字段映射](integrations/topology-and-mapping.md) → 对应 `integrations/downstream/*.md` → [入向接口参考](contracts/api-reference.md) |
| **新增/修改对外接口或 SDK 方法** | [入向接口参考](contracts/api-reference.md) → [核心引擎](architecture/core-engine.md) → [错误码字典](contracts/error-codes.md) |
| **对接新平台 / 修改下游返回解析** | [集成总览](integrations/index.md) → 对应 `integrations/downstream/*.md` → [错误码字典](contracts/error-codes.md) |
| **修改业务校验规则 / 状态流转** | [业务总表](business/index.md) → 对应 `business/WF-*.md`（如 [群会话策略](business/group-conversation-policy.md)）→ [核心数据模型](business/domain-models/index.md) |
| **新增渠道 / 改异步队列与 worker** | [渠道适配器](architecture/channel-adapters.md) → [渠道生命周期](business/channel-lifecycle.md) → [构建与单测映射](operations/dev-and-test.md) |
| **定位报错 / 降级原因** | [错误码字典](contracts/error-codes.md) → [主干调用链全景](overview/callchain-panorama.md) → [排障 Runbook](operations/runbook-and-observability.md) |
| **跨模块重构 / 评估联动修改与跑单测** | [模块依赖矩阵](architecture/module-dep-matrix.md) → [高危雷区与 ADR](operations/pitfalls-and-adr.md) → [构建与单测映射](operations/dev-and-test.md) |
| **改配置 / 环境变量 / 开关** | [配置项全集](contracts/configuration.md) → [配置模型](business/domain-models/config-model.md) → [部署与运行时](operations/deployment-and-runtime.md) |

---

## 2. 源码目录/核心文件 → 文档反向索引（Source-to-Doc Reverse Index）

| 仓库源码路径（前缀或关键文件） | 架构模型 / 角色 | 首选关联文档 | 关联上下游/业务文档 |
|---|---|---|---|
| `src/octop_gateway/manager.py` | `Core Engine / 编排` | [核心引擎](architecture/core-engine.md) | [入站主干](business/inbound-message-pipeline.md)、[主动推送](business/proactive-push.md) |
| `src/octop_gateway/channel.py` | `Core Engine / 入站模板` | [核心引擎](architecture/core-engine.md) | [流式投递](business/streaming-and-event-delivery.md)、[媒体生命周期](business/media-lifecycle.md) |
| `src/octop_gateway/models.py` | `统一数据模型` | [消息模型](business/domain-models/message-model.md) | [事件与主题模型](business/domain-models/event-and-subject.md)、[术语表](overview/glossary.md) |
| `src/octop_gateway/constraints.py` | `横切约束` | [运行时基础设施](architecture/runtime-infrastructure.md) | [配置项全集](contracts/configuration.md) |
| `src/octop_gateway/group_context.py` | `业务策略` | [群会话策略](business/group-conversation-policy.md) | [配置模型](business/domain-models/config-model.md) |
| `src/octop_gateway/push_routing.py` | `推送路由` | [运行时基础设施](architecture/runtime-infrastructure.md) | [主动推送](business/proactive-push.md) |
| `src/octop_gateway/media.py` | `Data & Adapter` | [媒体后端契约](integrations/downstream/media-backend.md) | [媒体生命周期](business/media-lifecycle.md) |
| `src/octop_gateway/utils.py`、`format_tables.py` | `Tier 3 工具` | [组件总表](architecture/index.md) | [字段映射](integrations/topology-and-mapping.md) |
| `src/octop_gateway/channels/__init__.py` | `注册中心` | [渠道适配器](architecture/channel-adapters.md) | [渠道生命周期](business/channel-lifecycle.md) |
| `src/octop_gateway/channels/feishu.py`、`feishu_dedup.py` | `平台适配器` | [飞书契约](integrations/downstream/feishu.md) | [字段映射](integrations/topology-and-mapping.md) |
| `src/octop_gateway/channels/dingtalk.py` | `平台适配器` | [钉钉契约](integrations/downstream/dingtalk.md) | [凭据绑定](business/credential-binding.md) |
| `src/octop_gateway/channels/qq/` | `平台适配器（WS + 流 + QR）` | [QQ 契约](integrations/downstream/qq.md) | [流式投递](business/streaming-and-event-delivery.md) |
| `src/octop_gateway/channels/wecom.py` | `平台适配器（流式特例）` | [企业微信契约](integrations/downstream/wecom.md) | [流式投递](business/streaming-and-event-delivery.md) |
| `src/octop_gateway/channels/weixin/` | `平台适配器（长轮询 + CDN）` | [微信 iLink 契约](integrations/downstream/weixin.md) | [凭据绑定](business/credential-binding.md) |
| `src/octop_gateway/channels/yuanbao/` | `平台适配器（二进制协议 + COS）` | [元宝契约](integrations/downstream/yuanbao.md) | [媒体生命周期](business/media-lifecycle.md) |
| `src/octop_gateway/channels/telegram/` | `平台适配器` | [Telegram 契约](integrations/downstream/telegram.md) | [错误码字典](contracts/error-codes.md) |
| `src/octop_gateway/channels/discord.py`、`mqtt.py` | `平台适配器` | [Discord 契约](integrations/downstream/discord.md) / [MQTT 契约](integrations/downstream/mqtt.md) | [配置手册](contracts/configuration.md) |
| `src/octop_gateway/channels/xiaoyi/` | `平台适配器（A2A）` | [小艺契约](integrations/downstream/xiaoyi.md) | [流式投递](business/streaming-and-event-delivery.md) |
| `tests/`、`examples/`、`Makefile`、`pyproject.toml` | `验证与装配资产` | [构建与单测映射](operations/dev-and-test.md) | [部署与运行时](operations/deployment-and-runtime.md) |

---

## 3. 模块技术能力清单（Component Registry）

| 组件标识 | 框架模型 | 核心源码路径 | 核心入口符号（`路径:行号`） | 上游调用方 | 下游依赖 | 文档 |
|---|---|---|---|---|---|---|
| `core-engine` | `Core Engine` | `src/octop_gateway/channel.py`、`manager.py`、`models.py` | `handle_inbound` (`src/octop_gateway/channel.py:757`) | 平台 SDK / 宿主 | 平台 `_send_*` | [查看](architecture/core-engine.md) |
| `runtime-infra` | `Core Engine（横切）` | `constraints.py`、`group_context.py`、`push_routing.py`、`utils.py` | `RateLimiter.acquire` (`src/octop_gateway/constraints.py:146`) | `core-engine` | 内存状态 | [查看](architecture/runtime-infrastructure.md) |
| `channel-adapters` | `Adapter` | `src/octop_gateway/channels/` | `BUILTIN_CHANNELS` (`src/octop_gateway/channels/__init__.py:126`) | SDK 回调线程 | 十个 IM 平台 | [查看](architecture/channel-adapters.md) |
| `media-backend` | `Data & Adapter` | `src/octop_gateway/media.py` | `MediaBackend` (`src/octop_gateway/media.py:19`) | `core-engine` | 磁盘 / 对象存储 | [查看](integrations/downstream/media-backend.md) |

---

## 4. 业务流程与下游依赖速查

- **全景认知**：[系统技术架构](overview/system-architecture.md) · [业务架构全景](overview/business-architecture.md) · [主干调用链全景](overview/callchain-panorama.md) · [领域术语映射](overview/glossary.md)
- **上下游与契约**：[集成总览](integrations/index.md) · [参数组装映射](integrations/topology-and-mapping.md) · [入向接口参考](contracts/api-reference.md) · [错误码字典](contracts/error-codes.md) · [配置手册](contracts/configuration.md)
- **业务与数据**：[业务流程总表](business/index.md) · [核心领域与数据模型](business/domain-models/index.md)
- **验证、雷区与边界**：[构建与单测映射](operations/dev-and-test.md) · [部署与运行时](operations/deployment-and-runtime.md) · [排障 Runbook](operations/runbook-and-observability.md) · [高危雷区与 ADR](operations/pitfalls-and-adr.md) · [认知边界声明](operations/boundary.md)

### 外部权威页（SOP 初始化文档，仅链接不改写）

| 页面 | 用途 |
|---|---|
| [apis/index.md](apis/index.md) / [apis/_template.md](apis/_template.md) | SOP 入向 API 模板，非本仓实际接口；真实 SDK 接口见 [入向接口参考](contracts/api-reference.md) |
| [sqls/README.md](sqls/README.md) | 数据库文档模板；本仓无数据库 |
| [unittest/unittest.md](unittest/unittest.md) | 单测规范权威页；实际命令见 [构建与单测映射](operations/dev-and-test.md) |
| [integration_test/integration_test.md](integration_test/integration_test.md) | 集成测试规范权威页 |
| [devops/env.md](devops/env.md) / [devops/test-env-deploy.md](devops/test-env-deploy.md) | 环境与测试部署规范权威页 |
