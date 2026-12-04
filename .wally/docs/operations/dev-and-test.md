---
kind: operations
scope: dev-and-test
status: draft
origin: generated
source_paths: [Makefile, pyproject.toml, tests/conftest.py, tests/test_manager.py, tests/test_models.py, tests/channels/test_feishu.py, .github/workflows/ci.yml, .githooks/pre-commit]
symbols: [pytest, ruff, mypy, make_all]
upstream: [INDEX.md, architecture/module-dep-matrix.md]
downstream: [operations/deployment-and-runtime.md, contracts/configuration.md]
---

# 构建、运行与单测映射

本项目为 Python 3.12+ 库，构建用 hatchling，依赖用 uv/pip，质量门禁用 ruff + mypy strict + pytest。所有命令来自 `Makefile` 与 `pyproject.toml`，不以示例中的临时命令代替正式入口。

## 1. 环境与质量命令

| 命令 | 实际动作 | 源码锚点 |
|---|---|---|
| `make install` | `uv sync --extra dev` 或 `pip install -e ".[dev]"` | `Makefile:85-93` |
| `make install-hooks` | `git config core.hooksPath .githooks`，提交前跑 `make all` | `Makefile:104-111` |
| `make format` | `ruff check --fix src tests` + `ruff format src tests`（会改写文件） | `Makefile:82-85` |
| `make lint` | `ruff check src tests` + `ruff format --check src tests` | `Makefile:76-80` |
| `make typecheck` | `mypy src`（strict 配置） | `Makefile:87-90`、`pyproject.toml:99-121` |
| `make test` | `pytest -m "not integration"` | `Makefile:92-95` |
| `make test-integration` | `pytest -m integration`（需网络与凭据） | `Makefile:97-100` |
| `make all` | `format → lint → typecheck → test`（ship bar） | `Makefile:73-74` |
| `make build` | `uv build` 或 `python -m build` 产出 wheel + sdist 到 `dist/` | `Makefile:55-69` |
| 单测聚焦 | `uv run pytest tests/channels/test_feishu.py -k media -xvs` | `AGENTS.md:328` |

配置常量：`line-length=120`、`target-version=py312`、ruff 规则集 `E,F,W,I,N,UP,B,SIM,RUF`（`pyproject.toml:63-90`）；pytest `asyncio_mode="auto"`、`testpaths=["tests"]`、`integration` 标记（`pyproject.toml:123-131`）。

## 2. 源码模块 → 必跑单测映射

| 源码模块 | 必跑单测 | 验证重点 |
|---|---|---|
| `src/octop_gateway/models.py` | `tests/test_models.py` | 判别联合、十类事件工厂、属性派生 |
| `src/octop_gateway/channel.py` | `tests/test_channel.py`、`tests/test_send_local_media.py`、`tests/test_error_delivery.py` | 入站模板、字节解析、ERROR 终态 |
| `src/octop_gateway/manager.py` | `tests/test_manager.py`、`tests/test_channel_registration.py` | worker、会话锁、推送、注册回滚 |
| `src/octop_gateway/constraints.py` | `tests/test_constraints.py`、`tests/channels/test_typing_indicator.py` | 滑动窗口、占位超时、typing 保活 |
| `src/octop_gateway/group_context.py` | `tests/test_group_context.py`、`tests/channels/test_qq_group_commands.py` | owner 命令、工具保护、TTL 缓冲 |
| `src/octop_gateway/media.py` | `tests/test_media.py`、`tests/test_media_integration.py` | 后端读写、本地路径语义 |
| `src/octop_gateway/utils.py` | `tests/test_utils.py`、`tests/test_format_tables.py` | 合并、防抖、表格转换 |
| `src/octop_gateway/push_routing.py` | `tests/test_push_routing.py` | 16 个回合键剥离、主题回填 |
| `src/octop_gateway/channels/feishu.py` | `tests/channels/test_feishu.py` | REST 字典、WS 去重、媒体上传 |
| `src/octop_gateway/channels/qq/` | `tests/channels/test_qq.py`、`test_qq_stream.py`、`test_qq_stream_blocks.py`、`test_qq_group_commands.py`、`test_qq_reference.py` | 流帧、群命令、QR 绑定 |
| `src/octop_gateway/channels/telegram/` | `tests/channels/test_telegram.py`、`test_telegram_activation.py`、`test_telegram_formatting.py`、`test_telegram_integration.py`、`test_telegram_photo_mime.py`、`test_telegram_presentation.py` | 富表格、回调、MIME、展示 |
| `src/octop_gateway/channels/weixin/` | `tests/channels/test_weixin.py` | 长轮询、CDN 媒体、typing |
| `src/octop_gateway/channels/feishu_dedup.py` | `tests/channels/test_feishu.py` | SQLite 去重 TTL |
| 其余适配器 | `tests/channels/test_<kind>.py`（discord/dingtalk/wecom/mqtt/xiaoyi/yuanbao） | 解析、发送、去重 |
| `examples/backends/octop_harness.py` | `tests/test_octop_harness_backend.py` | 宿主桥接与配置透传 |

## 3. Mock 与隔离规范

- 平台 SDK 必须 mock：单测不连真实平台；`tests/conftest.py` 提供共享夹具与事件循环配置（`tests/conftest.py:1`）。
- 外部凭据用环境变量兜底测试值，如 `FEISHU_APP_ID` 默认 `cli_test_app_id`（`tests/channels/test_feishu.py:40-41`）、`QQ_APP_ID` 默认 `test_qq_app_id`（`tests/channels/test_qq.py:53-56`）。
- 集成测试用 `pytest.mark.integration` 标记，普通 `make test` 显式排除；空跑或全 skip 不算通过。
- 禁用对被测行为本身的 mock；断言应针对公开可观察行为（发出的事件、字典键、字节内容）。

## 4. CI 与提交门禁

| 阶段 | 入口 | 行为 |
|---|---|---|
| 本地提交 | `.githooks` pre-commit | 执行 `make all`；`format` 改写的文件自动重新暂存 |
| CI | `.github/workflows/ci.yml` | 运行 lint / typecheck / test（以 workflow 实际定义为准） |
| 发布 | `.github/workflows/release.yml`、`Makefile:publish` | `release/* → main` 自动发布 PyPI；需 `PYPI_TOKEN` |

跳过 hook 仅允许紧急情况 `SKIP_PRECOMMIT=1 git commit` 或 `--no-verify`，且不得用其掩盖红灯（`AGENTS.md:173`）。

## 5. 共变耦合与修改清单

1. 改源码模块：按第 2 节映射补跑对应单测，再跑 `make all`。
2. 改质量配置：同步 `pyproject.toml`、`Makefile` 与 CI workflow；`ruff format` 会改写源码，需先确认工作树干净。
3. 改测试夹具：同步 `tests/conftest.py` 与所有依赖该夹具的渠道测试。
4. 新增渠道：新增 `tests/channels/test_<kind>.py`，并把它加入第 2 节映射与 [适配器总览](../architecture/channel-adapters.md)。

被测模块的契约见 [API 参考](../contracts/api-reference.md)，运行期目录见 [部署与运行时](deployment-and-runtime.md)。
