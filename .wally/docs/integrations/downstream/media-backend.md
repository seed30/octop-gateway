---
kind: downstream-contract
scope: media-backend
status: draft
origin: generated
source_paths: [src/octop_gateway/media.py, src/octop_gateway/channel.py, src/octop_gateway/manager.py]
symbols: [MediaBackend, FileSystemMediaBackend, load_media_bytes, _persist_media, set_media_backend]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: []
---

# 下游出向接口契约：媒体存储后端（MediaBackend）

`MediaBackend` 是本仓唯一的字节存储抽象，屏蔽本地文件系统与对象存储差异。所有入站媒体持久化与出站媒体读取都经由它；键 `local_path` 是不透明字符串，只有后端自己能解释。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点 |
|---|---|---|
| 抽象接口 | `MediaBackend.save/read/exists/get_local_path` | `src/octop_gateway/media.py:19-47` |
| 默认实现 | `FileSystemMediaBackend(root_path="/")`，文件落在 `{root}/{key}` | `src/octop_gateway/media.py:50-75` |
| 默认装配 | `ChannelManager.start` 未传后端时安装 `FileSystemMediaBackend("/")` | `src/octop_gateway/manager.py:140-148` |
| 键格式（入站） | `{channel_type}/{channel_id}/{timestamp}_{index}_{filename}` | `src/octop_gateway/channel.py:626-629`、`:660-680` |
| 键格式（出站缓存） | `{channel_type}/_outbound/{ts}_{url_hash}{ext}` | `src/octop_gateway/channel.py:648-657` |
| 错误判定 | `read` 缺键抛 `FileNotFoundError`；`local_path` 无后端抛 `RuntimeError` | `src/octop_gateway/media.py:65-69`、`src/octop_gateway/channel.py:549-556` |

## 2. 本仓上游调用方反查表

| 封装方法 | 上游调用方 | 所属业务流 | 调用点锚点 |
|---|---|---|---|
| `save` | `BaseChannel._persist_media_part` | [WF-05 媒体生命周期](../../business/media-lifecycle.md) | `src/octop_gateway/channel.py:608-639` |
| `read` | `BaseChannel.load_media_bytes` | [WF-05 媒体生命周期](../../business/media-lifecycle.md) | `src/octop_gateway/channel.py:548-559` |
| `get_local_path` | 需要真实文件路径的 SDK（宿主扩展） | 出站上传 | `src/octop_gateway/media.py:39-47` |
| `set_media_backend` | `ChannelManager.start` / `_register_channel` | [WF-06 渠道生命周期](../../business/channel-lifecycle.md) | `src/octop_gateway/manager.py:146-148`、`:644-646` |

## 3. 封装方法总清单

| 序号 | 方法 | 语义 | 幂等 | 定义锚点 |
|---|---|---|---|---|
| 1 | `save(data, key)` | 写字节到键 | 同键覆盖 | `src/octop_gateway/media.py:27-29`、`:60-63` |
| 2 | `read(key)` | 读回字节 | 只读 | `src/octop_gateway/media.py:31-33`、`:65-69` |
| 3 | `exists(key)` | 键存在性 | 只读 | `src/octop_gateway/media.py:35-37`、`:71-72` |
| 4 | `get_local_path(key)` | 解析真实路径，默认 `None` | 只读 | `src/octop_gateway/media.py:39-47`、`:74-75` |

## 4. 请求字典与返回解包：字节源优先级

### 4.1 `load_media_bytes` 三级解析

| 优先级 | 条件 | 行为 | 行号 |
|---|---|---|---|
| 1 | `part.data` 非空 | `base64.b64decode(...)` 零 I/O，mime 取 `part.mime_type` 或 `application/octet-stream` | `src/octop_gateway/channel.py:538-546` |
| 2 | `part.local_path` 非空 | `backend.read(local_path)`；无后端抛 `RuntimeError` | `src/octop_gateway/channel.py:548-559` |
| 3 | `part.url` 非空 | `fetch_remote_media(url)`；有后端则 `save` 回缓存并回填 `part.local_path` | `src/octop_gateway/channel.py:561-579` |

`TextContent` 直接抛 `ValueError("load_media_bytes called on TextContent")`；三字段全空抛 `ValueError("ContentPart has no data/local_path/url")`；base64 非法抛 `ValueError` 并附原始异常（`src/octop_gateway/channel.py:535-545`、`:562-564`）。远程缓存失败仅记 debug，不影响发送（`:570-577`）。

### 4.2 入站持久化字典

`_persist_media_part` 对非文本且有 URL 且无 `local_path` 的 part：下载字节 → 修正 `mime_type`（图片按下载结果）→ 生成文件名 → 键为 `{channel_type}/{channel_id}/{filename}` → `save` → 回填 `part.local_path` 与 `part.size`（`src/octop_gateway/channel.py:608-636`）。下载或保存异常仅记 warning，不中断入站（`src/octop_gateway/channel.py:637-639`）。

### 4.3 文件名与扩展名

`_safe_media_filename` 把反斜杠转斜杠取 basename、替换控制字符、去首尾空格与点（`src/octop_gateway/channel.py:641-646`）。`_MIME_EXT_MAP` 覆盖 PNG/JPEG/GIF/WebP/BMP/MP4/WebM/MP3/WAV/OGG/SILK/PDF，未命中回退 `.bin`（`src/octop_gateway/channel.py:172-194`）。

## 5. 共变耦合与修改清单

- 更换后端实现：实现四个抽象方法，并确认 `get_local_path` 语义；同步 `ChannelManager` 装配 (`src/octop_gateway/manager.py:140-148`) 与 `tests/test_media.py`。
- 改键格式：同步 `_derive_storage_key` / `_resolve_media_filename`（`src/octop_gateway/channel.py:648-680`），旧键将失效，需数据迁移。
- 改字节源优先级：同步 `ImageContent` 文档契约（`src/octop_gateway/models.py:38-63`）与 `tests/test_media_integration.py`。

平台侧上传流程见 [媒体生命周期](../../business/media-lifecycle.md)，错误翻译见 [错误码字典](../../contracts/error-codes.md)。
