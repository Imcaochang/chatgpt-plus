# ChatGPT Plus 包含 API 额度吗？Codex 用量耗尽后该充哪里

**ChatGPT 订阅与 OpenAI API 平台分开计费，买 Plus 不含 API 额度，付费订阅也不会自动给 API 余额充值。** 符合条件的付费 Pro 档位若提供可领取的月度 API 赠金，也需按官方规则另行绑定自有 API 组织手动领取，且不会增加 ChatGPT 或 Codex 用量。如果你用 ChatGPT 账号登录 Codex，先查该账号的用量；如果你在程序里用 OpenAI API Key 调接口，查对应 API 组织的账单。同一个邮箱也有两套计费记录。

依据 [OpenAI 计费说明](https://help.openai.com/zh-hans-cn/articles/9039756-managing-billing-for-chatgpt-and-the-api-platform) 和 [Codex 登录方式](https://learn.chatgpt.com/docs/auth)，核对于 2026-12-14。以下以个人账户为例。

## 先用十秒确认，当前 Codex 登录了什么

使用官方 Codex CLI 时，在实际跑任务的终端执行：

```sh
codex login status
```

这个命令用来查看当前登录方式。若电脑和云端各装了一份，分别在对应环境检查。使用桌面端或 IDE 扩展时，打开个人资料菜单确认当前账户或 API Key 状态。无需把输出、密钥或登录文件发给别人。

| 看到的情况 | 去哪里查 | 先核对什么 |
| --- | --- | --- |
| Codex 通过 ChatGPT 登录 | ChatGPT「设置 → 用量」或 Codex「用量与账单」 | 当前账号、剩余用量、下次重置时间 |
| 使用自己的 OpenAI API Key | [API 控制台](https://platform.openai.com/) 的组织账单与用量页 | 正在使用的组织、项目和实际报错 |
| 兑换过 OpenAI 礼品卡 | ChatGPT 网页「设置 → 账单」 | 钱包美元余额、结账时实际抵扣的金额 |
| 刚付了 Plus 或 Pro 月费 | ChatGPT「设置 → 账单」 | 套餐名与续费日期，再去「用量」看配额 |

## 钱包有 40 美元，为什么 Codex 仍然提示额度不足？

举个例子。你兑换礼品卡后看到钱包多了 40 美元，回到 Codex 却仍显示已达限额。先看收据上写的是礼品卡兑换、订阅费，还是购买使用额度。

1. **只兑换了礼品卡**。钱包里增加的是可用于合资格交易的美元余额。购买使用额度需要另行结账，只有页面列出钱包抵扣金额时才能确认这笔钱会被使用。钱包也不能给 API 充值。[钱包适用范围](https://help.openai.com/zh-hans-cn/articles/20001508-using-your-chatgpt-balance)
2. **已购买使用额度**。在付款的个人账号里查同一时段的使用记录。符合条件的 Codex 和 ChatGPT 工作任务可能共用额度。假设原来欠 8 点，买入 100 点，随后工作任务用去 12 点，剩余就是 80 点。这里的点数是算例，与美元没有固定的一比一关系。[额度扣减顺序和负余额](https://help.openai.com/zh-hans-cn/articles/12642688-using-credits-for-flexible-usage-in-chatgpt-personal-plans)
3. **收据只有套餐月费**。先确认套餐已生效，再看触发的是哪个限额。某个聊天模型暂不可用时，给 Codex 加购额度未必有用。

如果购买记录和用量仍对不上，保留购买时间、收据编号和用量记录，向 [OpenAI 支持](https://help.openai.com/) 私下核实。先别再买一笔试到账。

## 只想做完今天的任务，怎么控制支出？

能等到重置就先等。赶交付时，检查当前功能是否支持加购，再核对确认页上的额度数量和实付金额。只想买一次，检查自动充值是否关闭。关闭自动充值后，继续执行任务仍可能消耗已经买好的额度。

如果连续几周都要加购，用[月费差额表](./chatgpt-pro-pricing.md)算一次再决定是否升档。需要核对收款方时看[账单和收据查询](./chatgpt-invoice.md)。

[返回订阅指南](../README.md)
