---
kind: operations
scope: boundary
status: draft
origin: generated
source_paths: [src/octop_gateway/__init__.py, src/octop_gateway/channels/__init__.py, src/octop_gateway/manager.py, src/octop_gateway/channels/weixin/media.py, src/octop_gateway/channels/yuanbao/protocol.py, README.md]
symbols: [BUILTIN_CHANNELS, register_channel_kind, SUPPORTED_CHANNEL_KINDS, CDN_BASE_URL]
upstream: [INDEX.md, operations/deployment-and-runtime.md]
downstream: [operations/pitfalls-and-adr.md, integrations/index.md]
---

# 认知边界声明（快照、黑盒与动态局限）

本页明确本知识库的证据边界：基于的源码快照、仓库外不可见的实现、动态分发与语义搜索的局限。任何结论一旦超出这些边界，必须回退到源码 `Read` 核验。

## 1. 快照与基线

| 项目 | 值 | 说明 |
|---|---|---|
| 仓库 | `octop-gateway`（单仓） | `pyproject.toml:5-7` 定义包名 `octop-gateway`、版本 `1.0.4` |
| 分支 | `ai-infra/wally-init-20261204-c31659` | 本次生成所在分支 |
| HEAD SHA | `2533aed78c558eaf2f441a5308840aecf062d617` | 生成时工作树干净 |
| 模式 | `FULL` | 首次生成，无 `.wiki-meta.json` 基线 |
| 语言 | `zh-CN` | 用户提问语言；源码符号与字典键保持原样 |
| 源码规模 | `src/octop_gateway` 49 个 `.py`、约 16822 行 | 以 `wc -l` 统计 |

本知识库是 `status: draft` 的源码提取草稿，不是人工核验结论；`origin: human` 或 `status: verified` 页面一旦出现，后续重跑严禁覆盖。

## 2. 仓库外黑盒（本仓未包含实现）

| 黑盒 | 本仓可见部分 | 不可见部分 | 证据锚点 |
|---|---|---|---|
| 十个 IM 平台服务端 | 客户端封装、请求字典、返回解包 | 服务端校验、限流策略、账号权限模型 | 各 `src/octop_gateway/channels/*` |
| `octop-harness` Agent 运行时 | 示例中的 `ChatRequest.allowed_tools` 透传 | 回合级工具过滤的实际执行 | `README.md:308-314`、`examples/backends/octop_harness.py:139-144` |
| `octop-memory` / `octop-browser` / Octop | README 中的协作描述 | 外部仓库实现 | `README.md:342-350` |
| 微信 iLink CDN 媒体加密 | `_MAGIC_TABLE` 探测与 AES 解密客户端逻辑 | 服务端密钥分发与 CDN 内部 | `src/octop_gateway/channels/weixin/media.py:27-179` |
| 元宝二进制协议 | 自研编解码器与常量 | 服务端协议版本演进 | `src/octop_gateway/channels/yuanbao/protocol.py:114-527` |
| PyPI / TestPyPI | `Makefile publish` 上传流程 | 仓库权限与发布审计 | `Makefile:71-83` |

对以上黑盒，禁止推测字段名、错误码或跨仓调用边；文档中只写本仓字面可见的证据。

## 3. 动态分发与静态分析局限

| 局限 | 表现 | 缓解方式 |
|---|---|---|
| 延迟渠道注册 | `BUILTIN_CHANNELS` 是 `_LazyBuiltinDict`，静态 `Grep` 看不到实际类名加载时机 | 核对 `_CHANNEL_MAP`/`_CLASS_NAMES` 与 `_load_channel`（`src/octop_gateway/channels/__init__.py:12-69`、`:126`） |
| 插件 kind 运行时注入 | 宿主可 `register_channel_kind`，本仓静态目录不含插件实现 | 用 `registered_channel_kinds()` 查询运行态（`src/octop_gateway/channels/__init__.py:132-134`） |
| SDK 回调线程跳转 | 静态调用链在 `enqueue` 处断链 | 见 [调用链全景](../overview/callchain-panorama.md) 桥接表 |
| 动态 action/命令分发 | QQ、群 slash 命令按字符串查表 | 核对 `_OCTOP_COMMANDS`（`src/octop_gateway/group_context.py:27-64`）与 QQ `OP_*` 常量（`src/octop_gateway/channels/qq/channel.py:55-61`） |
| 弱命中语义搜索 | 近邻词相似不等于原词存在 | 所有结论必须 `Read` 源码字面核验 |
| 演化热度样本不足 | 本仓仅 2 条可见提交，无法支撑 180 天活跃度统计 | 活跃度标注以静态入度与高危程度为主 |

## 4. 源码目录覆盖对账

| 顶层/二级目录 | 归档位置 | 状态 |
|---|---|---|
| `src/octop_gateway/*.py`（8 个核心模块 + `__init__`/`py.typed`） | `architecture/index.md`、`architecture/core-engine.md`、`architecture/runtime-infrastructure.md` | 已映射 |
| `src/octop_gateway/channels/*.py`（单文件适配器） | `architecture/channel-adapters.md`、各 `integrations/downstream/*` | 已映射 |
| `src/octop_gateway/channels/qq/`、`telegram/`、`weixin/`、`xiaoyi/`、`yuanbao/` | 对应下游契约页与 `architecture/index.md` Tier 3 表 | 已映射 |
| `examples/`（含 `advanced/`、`backends/`） | `architecture/index.md`、`operations/dev-and-test.md` | 已映射 |
| `tests/`（含 `tests/channels/`） | `operations/dev-and-test.md` | 已映射 |
| `.github/workflows/`、`.githooks/`、`Makefile`、`pyproject.toml`、`uv.lock` | `operations/dev-and-test.md`、`operations/deployment-and-runtime.md` | 已映射 |
| `.wally/docs/apis/`、`sqls/`、`unittest/`、`integration_test/`、`devops/` | SOP 初始化权威文档，作为外部引用保留 | 外部引用，不计入 codewiki 管理页 |

未映射源码目录数量为 **0**。

## 5. 共变耦合与修改清单

1. 源码变更超出本快照：重新计算基线并走增量流程，勿直接信任本页。
2. 平台协议升级：只更新对应下游契约页，黑盒部分保持「未找到字面实现」而非猜测。
3. 新增外部系统：先在 `operations/boundary.md` 登记黑盒边界，再写下游契约。
4. 外部权威页（SOP 初始化文档）内容变更：由对应流程维护，不自动改写为 codewiki 模板。

路由入口见 [INDEX.md](../INDEX.md)，集成边界见 [集成总览](../integrations/index.md)。

运行时装配的权威入口是 `src/octop_gateway/manager.py:132-217`（`start`/`stop`），目录边界随其变更而更新。
