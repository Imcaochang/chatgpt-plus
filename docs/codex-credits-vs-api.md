# ChatGPT Plus 包含 API 额度吗？2026 年 Codex 用量、钱包与 API 计费区别

**ChatGPT 订阅与 OpenAI API 平台是两套完全独立的计费系统：买 ChatGPT Plus 不包含任何 API 额度，付费订阅也不会自动往你的 API 余额里充钱。** 符合条件的付费 Pro（Pro 100 / 200 / 500）虽然提供可手动领取的月度 API 赠金，但需单独绑定自有 API 组织，且不能用来增加 ChatGPT 或 Codex 的订阅用量。

> **核对日期**：2026-12-14，依据 [OpenAI ChatGPT 与 API 计费管理说明](https://help.openai.com/zh-hans-cn/articles/9039756-managing-billing-for-chatgpt-and-the-api-platform) 与 [Codex 官方登录文档](https://learn.chatgpt.com/docs/auth)。以下以个人账户场景说明。

[返回主教程](../README.md) · [Pro 价格与选档](./chatgpt-pro-pricing.md) · [已扣款仍显示 Free](./chatgpt-paid-still-free.md) · [发票与企业采购](./chatgpt-invoice.md)

---

## 四种“余额与额度”对照表：别再充错地方

很多开发者卡在“明明充了钱，终端里 Codex 还是报额度不足”，90% 是把下面四个账户混为一谈：

| 账户/额度类型 | 归属系统 | 钱或额度用在哪里 | 最容易搞混的坑 |
| --- | --- | --- | --- |
| **Plus / Pro 套餐包含用量** | ChatGPT 个人订阅 | 网页/桌面/移动端聊天，以及**用 ChatGPT 账号登录**的 Codex 任务 | 不会变成 API 平台余额；达到限额后需等待重置或加购弹性额度 |
| **ChatGPT 弹性使用额度（Credits）** | ChatGPT 个人订阅加购 | 当 Plus / Pro 包含配额用尽后，继续运行合资格的 Codex 或工作任务 | 消耗顺序为先用套餐配额、再用已购额度；不等于 API 余额，一般不可退款 |
| **ChatGPT 钱包美元余额（Balance）** | `chatgpt.com` 网页钱包 | 兑换 OpenAI 礼品卡后的美元资金，用于结账支付网页订阅或购买弹性额度 | **钱包里有钱不等于已有额度**，必须另行结账购买额度或套餐；不能给 API 充值 |
| **OpenAI API 组织余额** | [API 平台](https://platform.openai.com/) | 通过 **OpenAI API Key** 调用接口（包括用 API Key 登录 Codex 或自建应用） | 哪怕用同一个邮箱注册，也和 ChatGPT 账单分开；Plus 不赠送 API 余额 |

> **补充说明（Pro 月度 API 赠金）**：付费活跃满 7 天等符合条件的 Pro 100 / 200 / 500 用户，可在同邮箱下绑定自己拥有的 API 组织领取对应月度 API 赠金（$100 / $200 / $500）；该赠金按账期清零不滚存，仅用于 API 平台付费调用，**不会**扩容你的 ChatGPT 登录版 Codex 限额。

---

## 10 秒自查：你的 Codex 现在到底走哪一套计费？

打开你实际跑任务的终端，运行下面这条命令：

```sh
codex login status
```

- 如果本地电脑和云端容器各装了一套 Codex CLI，必须在**各自报错的环境**里分别运行检查；
- 如果使用桌面客户端或 IDE 插件，打开个人资料菜单确认当前绑定的是 **ChatGPT 账号** 还是 **API Key**（切勿将密钥或登录凭证发给他人）。

查清登录方式后，按下面对照排查：

| 当前登录或付款状态 | 去哪里核查 | 重点核对什么 |
| --- | --- | --- |
| **Codex 通过 ChatGPT 账号登录** | ChatGPT「设置 → 用量」或 Codex「用量与账单」 | 登录邮箱是否正确、剩余包含用量、下次重置时间、弹性额度余额 |
| **Codex 或脚本使用 API Key** | [OpenAI API 控制台](https://platform.openai.com/) 的组织账单与用量页 | 当前 API Key 归属的组织/项目、预付费余额是否耗尽、具体错误码 |
| **刚兑换过 OpenAI 礼品卡** | ChatGPT 网页「设置 → 账单」 | 钱包美元余额是否已用于完成“购买弹性额度”或“订阅套餐”的结账 |
| **刚付完 Plus / Pro 月费** | ChatGPT「设置 → 账单」与「用量」 | 确认套餐名与续费日已生效，再核对触发的是 Codex 限额还是特定聊天模型限额 |

---

## 典型排查：钱包里有 40 美元，为什么 Codex 依然提示额度不足？

遇到这种情况，先打开收据确认这笔钱对应的是**礼品卡兑换**、**套餐月费**还是**已购买的弹性额度**：

1. **只兑换了礼品卡（钱还在钱包里）**：钱包增加的只是可抵扣的美元余额，Codex 不会自动去扣钱包里的现金。你必须进入用量页点击购买弹性额度并完成结账，结账页明确列出钱包抵扣金额后才会转为可用额度。[ChatGPT 钱包适用范围](https://help.openai.com/zh-hans-cn/articles/20001508-using-your-chatgpt-balance)
2. **已经买了弹性额度，但数量对不上**：检查同一账号同一时段的消费记录。合资格的 Codex 与 ChatGPT 工作任务可能共用弹性额度，且存在**负余额优先抵扣**规则。例如：此前超用欠 8 点，新买入 100 点，随后工作任务消耗 12 点，此时剩余即为 `100 - 8 - 12 = 80` 点（此处点数为规则算例，与美元无固定 1:1 换算）。详见 [个人套餐弹性额度与负余额规则](https://help.openai.com/zh-hans-cn/articles/12642688-using-credits-for-flexible-usage-in-chatgpt-personal-plans)。
3. **收据只有月费、没有额外额度**：确认套餐生效后，区分报错是“Codex 限额”还是“某个聊天模型暂不可用”。如果是聊天模型临时限流，给 Codex 加购弹性额度未必能解除该限制。

若收据、登录账号与用量记录仍然对不上，请保留购买时间、收据编号与用量截图，通过 [OpenAI 帮助中心](https://help.openai.com/) 私下提交核查，**先不要再买一笔试到账**。

---

## 赶项目临时缺额度，怎么花钱最省？

1. **非紧急任务优先等配额重置**：先在「设置 → 用量」看距离下次重置还剩几小时；
2. **偶尔赶交付买单次弹性额度**：确认当前任务支持弹性额度后按需购买，若只想买一次，务必检查**自动充值（Auto-reload）是否关闭**（注意：关闭自动充值后，继续跑任务仍会消耗已买好的存量额度）；
3. **连续几周都需要加购时重算升档**：套用 [Plus 与 Pro 月费差额算例](./chatgpt-pro-pricing.md) 算总账，别让零碎加购费反超 Pro 月费；
4. **国内无海外卡补充途径**：如果手头没有海外卡、临时需要给个人账号补充 Codex 弹性额度点数或评估升级 Pro，可在 [木豹 AI 套餐页](https://mubaoai.com/buy?ch=github) 对照当前提供的 Codex 额度点数与高阶套餐服务（木豹 AI 由本仓库维护方运营，实时报价以官网为准）。

---

## 常见后续疑问（FAQ）

- **关闭弹性额度自动充值（Auto-reload）后，已经买好的额度还能用吗？** 能继续用。关闭自动充值只停止后续自动扣款补单，不会清空已购存量额度。
- **用 ChatGPT 账号登录 Codex 时，API 平台里的预付费余额会被扣吗？** 不会。两套系统独立计费，只有当你切换为 API Key 登录或调用接口时才会消耗 API 组织余额。

延伸阅读：[Plus 与 Pro 选档指南](./chatgpt-pro-pricing.md) · [账单与发票下载](./chatgpt-invoice.md) · [返回主教程](../README.md)
