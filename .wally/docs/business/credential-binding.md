---
kind: workflow
scope: WF-07
status: draft
origin: generated
source_paths: [src/octop_gateway/channels/qq/login_qr.py, src/octop_gateway/channels/weixin/login_qr.py, src/octop_gateway/channels/feishu.py, src/octop_gateway/channels/dingtalk.py, src/octop_gateway/channels/qq/channel.py, src/octop_gateway/channels/yuanbao/channel.py, src/octop_gateway/channel.py]
symbols: [QQBotQRLogin, WeixinQRLogin, _refresh_token, _ensure_access_token, _sign_token, ChannelCredentialsError]
upstream: [business/index.md, contracts/configuration.md]
downstream: [integrations/downstream/qq.md, integrations/downstream/weixin.md, integrations/downstream/yuanbao.md]
---

# `WF-07` · 凭据绑定与令牌刷新

三条凭据路径并存：扫码绑定（QQ Bot、微信 iLink 把二维码 URL 换成一次性凭据）、OAuth token 刷新（QQ、飞书、钉钉）、签名换 token（元宝）。所有凭据只从配置或环境变量进入，错误对象不回显密钥。

## 1. 符号级执行调用树

```text
[QQ 扫码] QQBotQRLogin.fetch_qr_code (src/octop_gateway/channels/qq/login_qr.py:76)
  └─ POST /lite/create_bind_task (:24-25) -> qrcode_url / task_id
     └─ wait_for_login(task_id, timeout_s=480) (:121)
          ├─ poll 每 2 秒 (:92-120)
          ├─ status==2 -> 解密 secret（一次性 key 内存持有） (:164-171)
          └─ status==3 -> 过期终止
[微信扫码] WeixinQRLogin.fetch_qr_code (src/octop_gateway/channels/weixin/login_qr.py:117)
  ├─ _validate_qr_base_url 仅允许 ilinkai.weixin.qq.com (:33, :100-116)
  └─ wait_for_login 35 秒长轮询，最多 3 次刷新，总超时 480 秒 (:28-29, :147)
[QQ token] QQChannel._ensure_access_token (src/octop_gateway/channels/qq/channel.py:1646)
  ├─ _token_still_fresh（提前 60 秒） (:1619-1625)
  └─ POST bots.qq.com/app/getAppAccessToken -> access_token/expires_in (:1661-1693)
[飞书 token] FeishuChannel._refresh_token (src/octop_gateway/channels/feishu.py:193)
  └─ POST /auth/v3/tenant_access_token/internal，缓存 5400 秒 (:53, :211-231)
[钉钉 token] DingTalkChannel._refresh_token (src/octop_gateway/channels/dingtalk.py:126)
  └─ POST /v1.0/oauth2/accessToken，缓存 min(expireIn-300, 5400) (:138-155)
[元宝 token] YuanbaoChannel._sign_token (src/octop_gateway/channels/yuanbao/channel.py:564)
  └─ POST /api/v5/robotLogic/sign-token -> token/bot_id/source/duration (:569-626)
```

## 2. 凭据字段与来源表

| 平台 | 必填凭据 | 配置别名 | 环境变量（示例） | 源码锚点 |
|---|---|---|---|---|
| QQ | `app_id`、`secret` | `client_secret` → `secret` | `QQ_APP_ID`、`QQ_TOKEN`、`QQ_SECRET` | `src/octop_gateway/channels/qq/channel.py:257-258`、`.env.example:47-49` |
| 微信 iLink | 每账号 `account_id`、`token` | — | `WEIXIN_ACCOUNT_ID`、`WEIXIN_TOKEN`、`WEIXIN_BASE_URL` | `src/octop_gateway/channels/weixin/channel.py:89-115`、`.env.example:54-55` |
| 飞书 | `app_id`、`app_secret` | `client_id`/`client_secret` | `FEISHU_APP_ID`、`FEISHU_APP_SECRET` | `src/octop_gateway/channels/feishu.py:66-85`、`.env.example:45-46` |
| 钉钉 | `app_key`、`app_secret` | `client_id`/`client_secret` | `DINGTALK_APP_KEY`、`DINGTALK_APP_SECRET` | `src/octop_gateway/channels/dingtalk.py:63-64`、`.env.example:50-51` |
| 元宝 | `app_key`、`app_secret` | 多别名，兼容 `api_base`→`api_domain` | 由宿主配置注入 | `src/octop_gateway/channels/yuanbao/config.py:61-80` |
| 企业微信 | `bot_id`、`secret` | — | `WECOM_BOT_ID`、`WECOM_SECRET` | `src/octop_gateway/channels/wecom.py:47-66`、`.env.example:52-53` |
| Telegram | `bot_token` | — | `TELEGRAM_BOT_TOKEN` | `src/octop_gateway/channels/telegram/channel.py:101`、`.env.example:36` |
| Discord | `bot_token` | `token` → `bot_token` | `DISCORD_BOT_TOKEN` | `src/octop_gateway/channels/discord.py:56-57` |
| 小艺 | `ak`、`sk`、`agent_id` | — | `XIAOYI_AK/SK/AGENT_ID` | `src/octop_gateway/channels/xiaoyi/channel.py:79`、`.env.example:11-13` |
| MQTT | `host` | — | `MQTT_HOST/PORT/USERNAME/PASSWORD` | `src/octop_gateway/channels/mqtt.py:63`、`.env.example:21-26` |

## 3. 令牌状态机

```mermaid
stateDiagram-v2
    [*] --> Missing: 配置无凭据
    Missing --> Bound: 扫码/手工配置
    Bound --> Fresh: token 获取成功
    Fresh --> Expiring: 接近过期（QQ 提前 60s / 元宝提前 300s）
    Expiring --> Fresh: 刷新
    Fresh --> Rejected: 401 / token 过期码
    Rejected --> Fresh: 清缓存重试
    Fresh --> [*]: 渠道停止
```

## 4. 安全不变量与失败处理

| 不变量 | 实现 | 锚点 |
|---|---|---|
| 凭据不明文回显 | `ChannelCredentialsError` 仅带 `kind`/`missing` 字段名 | `src/octop_gateway/channel.py:159-169` |
| QQ 一次性密钥仅内存 | 解密 key 用完丢弃，配置持久化由调用方负责 | `src/octop_gateway/channels/qq/login_qr.py:121-140` |
| 微信 QR 主机白名单 | 仅 `ilinkai.weixin.qq.com` | `src/octop_gateway/channels/weixin/login_qr.py:33`、`:100-116` |
| 元宝探针不踢线上 | `probe_mode="sign_token"` 只验签不建 WS | `src/octop_gateway/manager.py:607-611` |
| token 过期码重试 | QQ 401 含指定码重试一次；元宝 `{41103,41104,41108}` 清缓存 | `src/octop_gateway/channels/qq/channel.py:1612-1644`、`src/octop_gateway/channels/yuanbao/channel.py:644-645` |
| 配置字符串清洗 | `from_dict` `strip()` 防止空格导致鉴权失败 | `src/octop_gateway/channel.py:125-136` |

## 5. 共变耦合与修改清单

1. 改扫码端点/状态：同步 `src/octop_gateway/channels/qq/login_qr.py:23-27` 与 `src/octop_gateway/channels/weixin/login_qr.py:23-29`，跑 `tests/channels/test_qq_reference.py`。
2. 改 token 缓存周期：同步飞书 `_TOKEN_REFRESH_INTERVAL`（`src/octop_gateway/channels/feishu.py:53`）、钉钉同名常量（`src/octop_gateway/channels/dingtalk.py:38`）、QQ 60 秒缓冲（`src/octop_gateway/channels/qq/channel.py:1625`）、元宝 300 秒缓冲（`src/octop_gateway/channels/yuanbao/constants.py:57`）。
3. 改凭据必填项：同步各 Config 的 `required_credentials` 与 [配置模型](domain-models/config-model.md)、`.env.example`。
4. 新增环境变量：同步 [配置项全集](../contracts/configuration.md) 与 README 示例。

令牌刷新失败排障见 [排障 Runbook](../operations/runbook-and-observability.md)。
