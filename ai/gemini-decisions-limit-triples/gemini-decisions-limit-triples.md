<!--
title: 谷歌将 Gemini Decisions API 速率限制提高三倍
cover: https://cdn.thenewstack.io/media/2026/10/30d2e7d0-google_logo-scaled.jpg
summary: 针对开发者对谷歌AI Studio速率限制过严的投诉，谷歌迅速作出反应，将Gemini Decisions API的付费层级速率限制提升了三倍，以优化开发者的使用体验。
-->

针对开发者对谷歌AI Studio速率限制过严的投诉，谷歌迅速作出反应，将Gemini Decisions API的付费层级速率限制提升了三倍，以优化开发者的使用体验。

> 译自：[Google triples Gemini Decisions API rate limits](https://thenewstack.io/gemini-decisions-limit-triples/)
> 
> 作者：Ritoban Mukherjee

**在一位X平台用户于周五晚间抱怨** Google AI Studio 上的 Tier 1 限流导致他原本只需 52 秒的评估套件运行时间拉长至 15 分钟后，谷歌将其 Gemini Decisions API 的速率限制提高了三倍。

周六，负责 Google AI Studio 和 Gemini API 的 [Logan Kilpatrick](https://www.linkedin.com/in/logankilpatrick/) [在 X 上发文](https://x.com/OfficialLoganK/status/2129753628911308925)称，他已要求团队“将所有速率限制提高三倍”。目前，谷歌的速率限制页面显示，Gemini Decision 1 所有付费层级的限制都有所提高，但这并不扩展到其他模型（如 [Gemini Neon](https://thenewstack.io/gemini-neon-antigravity-harness/) 和 [Carbon](https://thenewstack.io/gemini-4-carbon-swarm/)）或 [Antigravity](https://thenewstack.io/google-io-antigravity-codemender-ai-agentic/)。

## 开发者抱怨 API 限制

以下是我们如何迅速响应开发者投诉的过程：[Nesters Kovalkovs](https://www.linkedin.com/in/nestersk/) 是一位兼职 CRO 和构建定制 Shopify 解决方案的电商开发者，他在[周五晚间发文](https://x.com/nestersk/status/2129428019869520194)称，他通过 Google AI Studio 订阅获得了 Gemini API 额度，但如果不进行充值，就无法在 AI Studio 中使用它们。他充值了 5 亿美元（应为 5 美元），这使他进入了 Google AI Studio 的 Tier 1，从而对他的请求和 Token 使用量都进行了限制。

Kovalkovs 表示，由于限流，他的评估套件在 TypeSafe 的竞争决策模型 Jev 上只需 52 秒即可完成，但在 Gemini Decisions API 上却花了 15 分钟。他补充说，要想符合 Tier 2 的资格，他需要存入 250 美元并等待谷歌批准三天。Kilpatrick 在该讨论串中回复称，谷歌已经实现了即时层级升级且无需等待时间，并且 Tier 1 的 Decisions API 限制“应该非常高”。

这里值得一提的是，谷歌官方的速率限制页面声称，Tier 2 只需要支付 100 美元，并且自第一次成功付款起算三天，尽管其余问题仍然存在。

谷歌在 11 月 11 日推出 Decisions API 时，这个问题就已经很明显了。AI Studio 的使用层级与累积消费挂钩，按每百万输入 Token 0.10 美元计算，达到 Tier 2 所需的 100 美元可以购买大约 10 亿个决策 Token。这意味着仅支付 Decisions API 费用的开发者和团队可能会在很长一段时间内被限制在 Tier 1。谷歌允许 Tier 1 用户提交速率限制增加的例外请求，但一位开发者在谷歌的开发者论坛上报告说，一个请求[在 10 天内没有做出决定](https://discuss.ai.google.dev/t/rate-limit-increase-request-10-days-no-answer-no-owner/206653)。

谷歌已经一直在致力于解决方案。Kilpatrick 周五宣布，谷歌已在 Gemini API 中推出即时配额层级升级，并表示他的团队正在“冲刺”，以便在不到 10 分钟的时间内为符合条件的用户提供速率限制提升。

## 谷歌将 Decision 1 的速率限制提高三倍

“我要求团队将所有速率限制提高三倍，”Kilpatrick 周六在回应 Kovalkovs 的帖子时说道，并补充说更新后的限制“将在明天太平洋时间上午上线”。周一，《The New Stack》在一个示例 Google AI Studio 项目上验证了限制扩展。Decisions API 更新后的 API 限制如下：

| **使用层级** | **每分钟请求数** | **每分钟 Token 数** | **每日请求数** |
| --- | --- | --- | --- |
| 免费版 | 200（未变） | 50,000（未变） | 10,000（未变） |
| Tier 1 | 4,500（原为 1,500） | 300 万（原为 100 万） | 150,000（原为 50,000） |
| Tier 2 | 15,000（原为 5,000） | 1200 万（原为 400 万） | 无限制 |
| Tier 3 | 90,000（原为 15,000） | 6000 万（原为 1000 万） | 无限制 |

Decision 1 的 Tier 1 和 Tier 2 速率限制均已提高三倍，而 Tier 3 限制现在是以前数字的 6 倍。不过，免费层级的限制保持不变。

目前似乎只有 Decisions API 受到影响，截至撰写本文时，谷歌所有其他 AI 模型的速率限制保持不变，包括 Gemini 4 Neon、Carbon、Argon 和 Hydrogen。Antigravity 智能体的 API 配额也与以前保持一致。

需要注意的几个注意事项。Tier 1 用户在每 10 分钟的时间窗口内仍有 10 美元的消费限制，尽管将 Decisions API 的每分钟 300 万 Token 速率限制用到极致的开发者在此期间只会花费 3 美元。限制也适用于每个项目，而不是每个 API 密钥——这一部分保持不变。

虽然 AI Studio 更新后的 API 速率限制页面显示了增加的 Decision 1 限制，但 Gemini API 的官方[发行说明](https://ai.google.dev/gemini-api/docs/changelog)并未提及它们。《The New Stack》已联系谷歌的新闻团队寻求确认和置评，但截至发稿时该公司未做出回应。