# StudyFlow · 支付接入凭证

生成时间：2026-12-09（北京时间）
作品：StudyFlow 学习与专注助手（PAYATHON 2026 · Vibe Pay 赛道 · 桌面应用）

> **先说结论（重要）**：本作品已完成支付宝【电脑网站支付】的接入代码与全链路验证，
> **当前运行环境是本地模拟收银台（`PROVIDER=mock`），不产生真实扣款**。
> 我们没有真实商户 `app_id`、产品签约与公网域名，因此**不提供真实扣款流水**——这些必须由报名账号本人在
> 支付宝开放平台完成，不能伪造。

## 一、本目录里有什么

| 文件 | 内容 |
| --- | --- |
| `接入凭证.md` | 本文档 |
| `evidence.log` | 可复现的全链路运行日志（模拟收银台 + 真实模式签名链路） |
| `evidence.json` | 同一批证据的结构化结果 |
| `server-orders.json` | 常驻服务上的订单记录（含已支付订单） |
| `server-tests.log` | 收款服务 8 项自动化测试结果（8/8 通过） |
| `screenshots/` | Pro 页、等待支付、已解锁、模拟收银台截图 |

## 二、接入方式

- 产品：支付宝【电脑网站支付】
- 接口：`alipay.trade.page.pay`
- `product_code`：`FAST_INSTANT_TRADE_PAY`
- 网关：`https://openapi.alipay.com/gateway.do`
- 签名：`RSA2`（应用私钥仅存服务端）
- 异步通知：`notify_url` 验签 → 核对 `app_id` / `out_trade_no` / `total_amount` / `trade_status` → 应答纯 `success`
- 同步跳转：`return_url` 只做跳转，不作为支付结果
- 幂等：`out_trade_no` 唯一，重复通知不重复计费；金额不符直接拒绝

桌面端闭环：App 建单 → 浏览器收银台 → 支付 → 服务端异步通知 → App 每 3 秒轮询订单 → 确认 `paid` 后解锁 Pro（免费版每天 3 次 AI 问答）。

## 三、已跑通的证据

### 1. 模拟收银台全链路（2026-12-09 12:22，`evidence.log`）

| 步骤 | 结果 |
| --- | --- |
| 服务启动 | `PROVIDER=mock`，`/api/health` 200 |
| 创建订单 | `SFMXFMGOEI7F249211`，¥29.00，状态 `created` |
| 查询订单 | 200，`created` |
| 打开收银台 | 200，页面含「确认支付 ¥29.00」 |
| 伪造 token 通知 | 403，被拒绝 |
| 篡改金额（0.01） | 400，被拒绝 |
| 支付成功通知 | 302，订单转 `paid`，`paidAt=2026-12-09T04:22:29.518Z` |
| 重复通知 | 302，状态仍 `paid`，未重复计费 |
| 查询不存在订单 | 404 |

### 2. 常驻服务上的订单记录（`server-orders.json`）

```
订单号 SFMXFMGZJJ79259E8C｜套餐 pro｜金额 ¥29.00｜状态 paid
paidAt 2026-12-09T04:22:43.997Z｜来源 evidence
```

### 3. 真实支付宝模式（临时 RSA2 密钥对，2026-12-09 12:22）

用临时生成的 2048 位 RSA2 密钥对启动 `PROVIDER=alipay`，验证切换到真实模式时参数与签名正确：

```
网关   https://openapi.alipay.com/gateway.do
method alipay.trade.page.pay   app_id 2021000000000000（临时演示值）   sign_type RSA2
timestamp 2026-12-09 12:22:37（GMT+8，支付宝格式）
notify_url https://<你的域名>/api/alipay/notify
biz_content {"out_trade_no":"SFMXFMGUAZB14F7A03","total_amount":"9.00","subject":"StudyFlow Pro · 30 天","product_code":"FAST_INSTANT_TRADE_PAY","timeout_express":"30m"}
本地验签   RSA2 通过；product_code 正确；notify_url 正确
异步通知   有效签名 → 200 + 「success」；篡改金额 → 拒绝
订单状态   paid
```

## 四、代码位置（附件 `StudyFlow-1.5-submission.zip`）

| 位置 | 说明 |
| --- | --- |
| `pay-server/server.mjs` `buildAlipayRedirect()` | 组装 `alipay.trade.page.pay` 参数并 RSA2 签名 |
| `pay-server/server.mjs` `signParams()` / `verifyParams()` | RSA2 签名 / 验签（排除 sign、sign_type，按键排序） |
| `pay-server/server.mjs` `POST /api/alipay/notify` | 异步通知验签、金额核对、幂等、回 `success` |
| `pay-server/server.mjs` `POST /api/orders`、`GET /api/orders/:id` | 建单与订单查询（App 轮询） |
| `Sources/Core.swift` `PayClient` | 桌面端建单/查询/地址校验 |
| `Sources/StudyFlow.swift` `buy()` / `checkPurchase()` | 打开收银台、轮询、写入授权 |

## 五、自检结果

- 收款服务测试：`node --test test.mjs` → **8/8 通过**（时间戳、签名原文、RSA2 签验、全链路、错误 token、金额篡改、幂等、缺凭证拒绝启动）
- 客户端逻辑测试：`./checks.sh` → 排程/复习/旧存档兼容/宠物/统计/计时/Pro 授权 全部通过
- 构建：`./build.sh` 无警告；`codesign --verify --strict` 通过

## 六、表单「AI 接入支付凭证」怎么填

### 情况 A：可以上传文件/图片

上传本目录（或打包后的 `StudyFlow-payment-evidence.zip`），至少包含 `screenshots/` 四张图 + `evidence.log`。

### 情况 B：只能填文字

复制这段：

```
接入产品：支付宝电脑网站支付（alipay.trade.page.pay，product_code=FAST_INSTANT_TRADE_PAY，RSA2）。
接入状态：桌面端已完成接入，模拟收银台（PROVIDER=mock）跑通「下单→支付→回调→解锁」全链路，订单 SFMXFMGZJJ79259E8C（¥29.00，status=paid）。
真实模式：下单参数（app_id/biz_content/notify_url）与 RSA2 签名已用临时密钥验证通过，异步通知验签成功并正确回 success，篡改金额被拒绝。
待补：真实商户 app_id、网页应用收款签约、公网 HTTPS 域名与真实扣款记录（需本人账号完成，未伪造）。
```

### 情况 C：字段要求填写真实商户号 / APPID / 签约编号

- 如果你已有开放平台「网页应用」：填真实 `app_id`，签约产品选【网页应用收款】。
- 如果还没有：**留空并备注「沙箱/模拟环境，生产待签约」**，不要填别人的或编造的编号。
  真实资质只能在你本人支付宝账号下开通：<https://open.alipay.com>。

## 七、缺什么（必须你本人完成，我不能代办）

1. 开放平台创建「网页应用」→ 拿真实 `app_id`
2. 生成 RSA2 密钥对（应用私钥、公钥）并上传公钥、下载支付宝公钥
3. 签约【网页应用收款】产品
4. 部署服务到公网 HTTPS 域名（`PUBLIC_BASE_URL=https://你的域名`）
5. 用真实账号完成一笔小额支付，留下订单号与流水截图

完成以上后，把 `pay-server/.env` 改成 `PROVIDER=alipay` 并填入三项凭证即可真实收款，代码无需改动。
