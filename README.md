# ChatGPT Plus / Pro 充值教程：怎么开通、续费和确认到账

想给自己的账号开通或续费 ChatGPT，先确认所在地区是否支持，再看原订阅由谁扣款。已经付过钱但还显示 Free 的，先核对原订单和登录账号，别在另一个平台重复下单。

> 本仓库由[木豹 AI](https://mubaoai.com/) 运营，提供中文订阅指南并介绍自家第三方服务，与 OpenAI 官方无隶属关系。文档核对日期为 2026-12-14。历史订单只代表当时的个人体验。

## 你现在卡在哪一步？

| 你想解决的问题 | 先看什么 |
| --- | --- |
| [ChatGPT Pro 多少钱，100、200、500 美元怎么选？](./docs/chatgpt-pro-pricing.md) | 用过去一个月的加购费算升档差价，再核对模型权限和 iPhone 升级入口 |
| [怎么充值 ChatGPT，礼品卡能付月费吗？](./chatgpt-recharge-guide.md) | 分清网页、Apple、Google Play 的扣款渠道和礼品卡限制 |
| [Plus 已扣款还是 Free，能再买一次吗？](./docs/chatgpt-paid-still-free.md) | 查收据、恢复购买、处理重复订阅 |
| [买了 Plus 还要给 Codex 或 API 充值吗？](./docs/codex-credits-vs-api.md) | 检查登录方式，分清钱包、用量与 API 账单 |
| [公司报销去哪下载发票？能改抬头吗？](./docs/chatgpt-invoice.md) | 按收款方找凭证，付款前确认票种和开票主体 |

## 第一次开通和老号续费分别怎么做？

1. **查地区。** 先看 [OpenAI 支持的国家和地区](https://help.openai.com/zh-hans-cn/articles/7947663-chatgpt-and-openai-api-supported-countries-and-territories)。截至核对日，中国大陆未列入支持范围。在未支持的地区访问或提供访问可能导致账号暂停或封禁。第三方收款方式无法改变服务地区要求。
2. **查原订阅。** 老用户先到网页账单、Apple 订阅或 Google Play 订阅中检查下次续费日。只换手机，登录原 ChatGPT 账号即可。切换扣款平台时，先在原渠道取消并等当前周期结束。[如何避免重复收费](https://help.openai.com/zh-hans-cn/articles/20001043-how-do-i-avoid-being-charged-twice-if-i-subscribe-to-chatgpt-on-ios-android-and-the-web)
3. **确认商品。** 符合条件的新用户可以登录原账号，打开 [ChatGPT 官方定价页](https://chatgpt.com/pricing/) 选择套餐。核对结账页的币种、实付金额、下次续费日期和收款方。选了加购额度或兑换礼品卡，账号不会因此自动升级到 Plus。
4. **验证到账。** 在个人工作空间的「设置 → 账户」核对邮箱，在「设置 → 账单」看套餐，再回原付款渠道核对订单。不要只凭能否选择某个模型判断会员是否生效。

## 用支付宝、微信或对公转账前，怎样核对第三方订单？

在[木豹 AI 查看当前套餐](https://mubaoai.com/buy?ch=github)时，先看商品标注的是订阅月费还是其他服务，再核对支付方式和售后规则。下图为历史页面，当前报价以实际订单为准。比较报价时，请把第三方服务费用与 OpenAI 公布的月费分开看。

![木豹 AI 历史套餐页面，供核对商品名称](images/2026-09-14/plus-plan.png)

- **付款前**，确认套餐、期限、是否自动续费、未到账由谁处理。对公付款先问清收款主体和票种，参见[采购询价模板](./docs/chatgpt-invoice.md)。
- **核验账号时**，不要向第三方粘贴完整的登录会话 JSON、Cookie、令牌或验证码。如果某一步要求提交这类信息，请停止。即使没有提供密码，有效的[会话令牌也可能授予账户访问权限](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)。
- **付款后**，可参照[木豹开通图文说明](https://mubaoai.com/guide)核对进度，再检查 ChatGPT 账号中的实际套餐。只有商户付款成功的截图，无法确认订阅已经记到正确账号。

![历史订单确认页，可对照套餐名称和金额](images/2026-09-14/order-confirmation.png)

## 付款被拒，下一步做什么？

先确认银行有没有入账记录。只有拒付提示时，按[付款失败排查步骤](./chatgpt-recharge-guide.md)核对地区、账单地址和银行验证。已有收据时，先做[账号与订阅核对](./docs/chatgpt-paid-still-free.md)，避免把未到账当成付款失败。

## 历史复测记录

以下保留维护者当时的使用记录。套餐名称、开放情况和渠道状态可能已变化。[查看当前套餐对比](./docs/chatgpt-pro-pricing.md)。

![维护者此前的 Pro 使用记录](images/2026-09-14/pro-usage-record.png)

- **2026 年 12 月 6 日（实测可用）**：复测确认木豹 AI 的 ChatGPT Plus / Pro 自助充值依旧稳定可用，老号续费正常。当日新增[礼品卡与充值指南](./chatgpt-recharge-guide.md)。
- **2026 年 9 月 29 日（实测可用）**：OpenAI 正式重新开放 **Pro 200** 新订阅（月费仍为 200 美元），同时新增 **Pro 500**；实测木豹 AI 支持 500 美元档位订阅，渠道依旧可用。
- **2026 年 9 月 21 日（实测可用）**：Pro 200 套餐面向部分用户灰度恢复开放，实测有权限的账号可通过木豹 AI 继续开通。
- **2026 年 9 月 10 日**：GPT 负责人 [Tibo](https://x.com/thsottiaux/status/2098113585683808624) 宣布暂停 $200 Pro 新订阅以缓解系统压力（现有用户不受影响）；当时实测 Pro 100 可正常开通，Pro 200 暂时无法新购。
- **2026 年 9 月 8 日（实测可用）**：GPT-6 Astra 发布并向部分账号灰度推送，复测充值方案依旧可用。
- **2026 年 7 月 9 日（实测可用）**：GPT-5.6 Sol、Terra、Luna 发布后复测，方案仍可用。
- **2026 年 6 月 25—30 日（实测正常）**：6 月 25 日 OpenAI 少量用户订阅被系统误取消，实测木豹 AI 订阅的会员全部正常。
- **2026 年 6 月 11 日（实测可用）**：ChatGPT 调整土耳其区 iOS 定价，复测方案依旧可用。
