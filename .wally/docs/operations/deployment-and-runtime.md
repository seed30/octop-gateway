---
kind: operations
scope: deployment-and-runtime
status: draft
origin: generated
source_paths: [pyproject.toml, Makefile, src/octop_gateway/manager.py, src/octop_gateway/media.py, src/octop_gateway/channel.py, examples/all_channels.py, .github/workflows/release.yml]
symbols: [ChannelManager.start, ChannelManager.stop, FileSystemMediaBackend, build, publish]
upstream: [operations/dev-and-test.md, contracts/configuration.md]
downstream: [operations/runbook-and-observability.md, operations/boundary.md]
---

# 构建产物、运行期目录与进程边界

`octop-gateway` 以 Python wheel/sdist 分发，由宿主进程导入运行；本仓不提供长期运行的服务进程、守护脚本或 HTTP 监听端口。运行期副作用集中在媒体文件与少量 SQLite 去重库，所有外部连接均由宿主配置的渠道创建。

## 1. 构建产物与版本

| 产物 | 生成命令 | 路径 | 内容 | 锚点 |
|---|---|---|---|---|
| wheel + sdist | `make build` | `dist/`（`uv build` 输出） | `src/octop_gateway` 包（hatchling targets.wheel） | `Makefile:55-69`、`pyproject.toml:1-4`、`:65-66` |
| 版本号 | `make version` | stdout | 从 `pyproject.toml` 正则提取，当前 `1.0.4` | `Makefile:141-143`、`pyproject.toml:7` |
| PyPI 发布 | `make publish` / `make publish-test` | 远端 | `twine upload dist/*`，需 `PYPI_TOKEN` | `Makefile:71-83` |
| 清理 | `make clean` | 本地 | 删除 `dist/`、`build/`、缓存与 egg-info | `Makefile:128-139` |

Python 要求 `>=3.12`，分类器声明 3.12/3.13（`pyproject.toml:11-24`）。运行时依赖含 `pydantic>=2.0`、`aiohttp>=3.9`、`cryptography>=42.0` 与十个平台 SDK（`pyproject.toml:29-45`）；`examples`/`dev` 为可选 extras（`:47-60`）。

## 2. 运行期磁盘目录契约

| 路径 | 来源 | 写入方 | 内容 | 锚点 |
|---|---|---|---|---|
| `/`（默认根） | `ChannelManager.start` 未传 `media_backend` 时安装 `FileSystemMediaBackend("/")` | `_persist_media_part` / `load_media_bytes` | `{channel_type}/{channel_id}/...` 与 `_outbound/` 键 | `src/octop_gateway/manager.py:140-148`、`src/octop_gateway/channel.py:626-657` |
| `/tmp/octop-gateway/media`（示例） | 宿主显式配置 | 示例 `all_channels.py` | 隔离的媒体根 | `examples/all_channels.py:25` |
| `OCTOP_FEISHU_DEDUP_DB` 指定路径 | 环境变量 | `FeishuDedupStore` | SQLite 去重库，24h TTL | `src/octop_gateway/channels/feishu_dedup.py:19`、`:35`、`:80-106` |
| `.env` | 宿主本地文件（git-ignored） | 开发者 | 凭据与示例配置，模板 `.env.example` | `AGENTS.md:175-189` |

`FileSystemMediaBackend.save` 以 `{root}/{key}` 创建父目录并写字节；`read` 缺键抛 `FileNotFoundError`（`src/octop_gateway/media.py:60-72`）。自定义后端必须实现 `save/read/exists`，`get_local_path` 可返回 `None`（`src/octop_gateway/media.py:19-47`）。

## 3. 进程启动与停机序列

```text
宿主进程（examples/all_channels.py:24 main）
  ├─ 构造 FileSystemMediaBackend("/tmp/octop-gateway/media") (:25)
  ├─ 构造 ChannelManager(processor=..., media_backend=...) 
  ├─ await manager.start() -> 默认后端兜底、建队列、逐渠道 start、拉 workers (src/octop_gateway/manager.py:132-184)
  ├─ await manager.add_<kind>_channel(config) -> 注册并启动渠道 (src/octop_gateway/manager.py:369-522)
  └─ await asyncio.Event().wait() 常驻
停机：
  manager.stop() -> 取消 workers/interrupt -> channel.stop() -> 清队列与锁 (src/octop_gateway/manager.py:186-217)
```

平台连接形态：飞书/钉钉/企业微信/Discord/QQ/小艺用长连接 WS 或 SDK Stream；微信 iLink 用 HTTP 长轮询；Telegram 用长轮询；MQTT 用 paho 网络线程；元宝用自研二进制 WS。线程回调必须经 `BaseChannel.enqueue` 重入事件循环（`src/octop_gateway/channel.py:1173-1178`）。

## 4. IPC / 网络边界与并发模型

| 边界 | 实现 | 约束 |
|---|---|---|
| SDK 线程 → asyncio loop | `call_soon_threadsafe` (`src/octop_gateway/manager.py:263`) | 不能在回调线程直接调 processor |
| worker 池 | 每渠道 `workers_per_channel` 个 task，命名 `gateway-worker-<id>-<i>` (`src/octop_gateway/manager.py:171-178`) | 默认 4 |
| 队列 | `asyncio.Queue(maxsize=1000)` (`src/octop_gateway/manager.py:155-157`) | 满则丢弃并记 error |
| 会话锁 | `_session_locks[f"{channel_id}:{session_key}"]` (`src/octop_gateway/manager.py:766-769`) | 同会话串行，跨会话并行 |
| 出站令牌 | `RateLimiter` 滑动窗口 (`src/octop_gateway/constraints.py:128-177`) | 一次用户可见消息一个槽 |
| 外部网络 | 平台 REST/WS/CDN/COS | 地址走配置或平台公共常量，凭据不入日志 |

## 5. 共变耦合与修改清单

1. 改包结构或依赖：同步 `pyproject.toml`、`uv.lock`、`Makefile` 与 [单测映射](dev-and-test.md)；新增运行依赖需先说明理由。
2. 改默认媒体根：同步 `src/octop_gateway/manager.py:140-148`、`src/octop_gateway/media.py:50-54` 与 [媒体后端契约](../integrations/downstream/media-backend.md)。
3. 改 worker/队列默认：同步 `ChannelManager.__init__`（`src/octop_gateway/manager.py:89-122`）、`tests/test_manager.py` 与本文第 4 节。
4. 改发布流程：同步 `.github/workflows/release.yml` 与 `Makefile:71-83`；发布属于共享状态变更，须由授权人执行。

外部黑盒与快照边界见 [认知边界声明](boundary.md)。
