# ChatGPT 怎么充值？OpenAI 礼品卡、苹果余额和银行卡付款失败排查

给 ChatGPT 充值前，先看结账页由谁收款。**OpenAI 礼品卡兑换到 ChatGPT 钱包，苹果账户余额用于符合条件的 Apple 交易。** 如果你的 Plus 正由 Apple 续费，兑换 OpenAI 礼品卡不会抵扣这笔苹果账单，也不会把旧订阅自动转到网页。

核对于 2026-12-14。先确认 [OpenAI 服务地区](https://help.openai.com/zh-hans-cn/articles/7947663-chatgpt-and-openai-api-supported-countries-and-territories)。中国大陆目前未列入支持范围。以下说明适用于符合相应地区及账户条件的用户。

[订阅与老号续费教程](./README.md) · [Plus 和 Pro 价格](./docs/chatgpt-pro-pricing.md) · [公司报销凭证](./docs/chatgpt-invoice.md)

## 手里的钱能付哪一笔？

| 你手里有的付款方式或余额 | 能用在哪里 | 常见误判 |
| --- | --- | --- |
| 网页结账支持的银行卡 | 在 chatgpt.com 支付结账页列出的商品 | 卡面有 Visa 或 Mastercard 标志，仍需满足地区、发卡地及银行验证要求 |
| OpenAI 礼品卡 | 兑换至符合条件的 ChatGPT 钱包，再用于合资格的网页交易 | 兑换后还要完成订阅或购买额度，不能抵扣 Apple、Google Play 或 API 费用 |
| Apple 账户余额 | 由 Apple 结算且允许使用该余额的交易 | 无法替网页订阅续费。苹果订单在 Apple 账户中核查 |
| Google Play 付款方式 | 由 Google Play 结算的应用内购买 | 在浏览器登录同一个邮箱，不能把商店订阅改成网页扣款 |
| 第三方商家订单 | 以订单上写明的服务内容为准 | 商家收款记录、官方订阅状态和报销凭证要分别确认 |

[OpenAI 钱包用途说明](https://help.openai.com/zh-hans-cn/articles/20001508-using-your-chatgpt-balance) · [订阅由哪个平台管理](https://help.openai.com/zh-hans-cn/articles/20001043-how-do-i-avoid-being-charged-twice-if-i-subscribe-to-chatgpt-on-ios-android-and-the-web)

## OpenAI 官方礼品卡在国内能用吗？

目前仅限在美国境内购买和兑换，兑换者还须使用符合条件的美国账户并以美元计费。只看到美元标价并不足以判断资格。礼品卡转发到其他地区也不会改变限制。[OpenAI 礼品卡购买和兑换规则](https://help.openai.com/zh-hans-cn/articles/20001491-buying-and-redeeming-openai-gift-cards)

符合条件时，先确认账号和工作空间，再通过[官方兑换页](https://chatgpt.com/redeem)操作。兑换后资金不能转到其他账号。个人钱包和 Business 工作空间的余额也分开管理。

**例子：钱包里已经有 20 美元，为什么还是 Free？** 先查「设置 → 账单」中有没有新订阅。如果只有余额变化，还要选择套餐并核对结账明细。假设结账总额为 22 美元、页面实际抵扣 20 美元，则仍需支付 2 美元。这里只演示减法，实际金额看结账页。如果目标是让代码任务继续运行，先看 [Codex 用量、钱包和 API 余额的区别](./docs/codex-credits-vs-api.md)。

## 官网提示 Card declined，先问银行什么？

根据 [OpenAI 的拒付说明](https://help.openai.com/zh-hans-cn/articles/7232916-why-was-my-credit-card-declined)，同一条提示可能对应不同原因。先查订单和银行记录，再决定是否重试。

| 当前状态 | 建议动作 |
| --- | --- |
| 银行没有收到这次交易 | 核对服务地区和发卡地是否受支持、卡片有效期、账单地址及邮编。单凭页面报错无法判定银行拒付 |
| 银行看得到失败记录 | 询问这笔线上跨境交易或周期扣款是否被拦截、是否需要额外验证，再核对余额 |
| 出现 3D Secure 验证，但没有完成 | 在银行官方界面完成验证，期间保留结账页。验证弹窗未出现时，请发卡行核查 |
| 已入账或收到正式收据 | 暂停再次付款，按[扣款后仍是免费版的检查表](./docs/chatgpt-paid-still-free.md)确认账号和服务周期 |

可直接问发卡行：“我在［日期和时区］尝试支付［币种和金额］的订阅费，请问是否收到这笔授权？如果有，是线上支付、跨境支付、周期扣款还是身份验证环节没有通过？” 不要在消息里提供完整卡号、安全码或短信验证码。

## iPhone 续费失败，换成网页订阅会扣两次吗？

有这种可能。Apple 扣款失败后仍可能补扣。若决定继续用 Apple，就在原渠道恢复付款。若改用网页，先在 iPhone「设置 → 姓名 → 订阅」取消 ChatGPT，确认不再续费并等本期结束，再使用原 ChatGPT 账号开通。Google Play 订阅也应回原商店取消。仅卸载 App 不会取消订阅。

已经出现两笔扣款，请按[平台分别核查和申请退款](./docs/chatgpt-paid-still-free.md)。

如果手里只有木豹 AI 的商户订单，先按[木豹的开通说明](https://mubaoai.com/guide)核对商品和进度。需要报销时，按[企业采购清单](./docs/chatgpt-invoice.md)向收款方确认凭证。木豹 AI 由本仓库维护者运营。

## 免密充值要求复制一整段账号信息，安全吗？

不能只凭“免密”判断。完整会话数据可能包含仍然有效的登录令牌，不要把它提交给第三方。如果已经误发，打开 ChatGPT 安全设置，检查活跃会话并退出所有会话。发现陌生设备或扣款时，及时更改密码并联系官方支持。[查看和退出会话](https://help.openai.com/zh-hans-cn/articles/20001257-managing-active-sessions-in-chatgpt) · [处理可疑活动](https://help.openai.com/zh-hans-cn/articles/7242626-how-can-i-report-fraud-or-suspicious-activity)
