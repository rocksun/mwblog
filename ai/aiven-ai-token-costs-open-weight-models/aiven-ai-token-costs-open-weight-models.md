<!--
title: 哪些工作可以交给更便宜的模型？
cover: https://cdn.thenewstack.io/media/2026/10/e79e6aa7-imkara-visual-fdsrt1owhzi-unsplash-1024x576.jpg
summary: 本文介绍了Aiven公司如何通过将日常编码任务从昂贵的前沿模型转移到开源平价模型，成功将AI重度用户的支出降低了80%，同时提升了代币使用量和生产力，并探讨了任务复杂性与模型成本之间的平衡策略。
-->

本文介绍了Aiven公司如何通过将日常编码任务从昂贵的前沿模型转移到开源平价模型，成功将AI重度用户的支出降低了80%，同时提升了代币使用量和生产力，并探讨了任务复杂性与模型成本之间的平衡策略。

> 译自：[Which jobs could you give to a cheaper model?](https://thenewstack.io/aiven-ai-token-costs-open-weight-models/)
> 
> 作者：Matthew Panzarino

**你可能非常乐意付费**让前沿模型弄清楚测试为什么会失败。但为了最开始运行测试，你愿意付给同一个模型多少钱？

Aiven 拥有全天候运行的编码智能体，并为诸如读取文件和运行测试之类的日常工作支付前沿模型的价格。在 2026 年夏季，[其 AI 账单在短短几个月内翻了一倍多](https://aiven.io/blog/aiven-ai-gateway-limited-availability)，尽管每个 Token 的价格有所下降。

[欢迎加入我在 2027 年 1 月 13 日太平洋时间上午 8 点 / 东部时间上午 11 点](https://thenewstack.io/webinar/tokens-got-cheaper-your-ai-bill-didnt/?utm_source=tns&utm_medium=promoarticle&utm_campaign=Jan+Aiven+Webinar&utm_content=promo-article)举办的 *The New Stack* 一小时网络研讨会，我们将与 Aiven AI 基础设施副总裁 [Filip Yonov](https://linkedin.com/in/filipyonov?originalSubdomain=nl) 一起，深入探讨该公司如何在保持 Token 使用量增长的同时压低成本。

立即注册此网络研讨会

您已成功注册网络研讨会。

## **哪些工作可以交给更便宜的模型？**

如果你正在考虑对工程师在编码智能体上的花销设定上限，你会希望直接听取一个[尝试过使用限制](https://aiven.io/blog/guilt-free-inference-table-stakes)的团队分享他们在快速发展的工程环境中因此感受到的张力。

我将询问 Filip，Aiven 是如何将研究和规划工作保留在前沿模型上，同时将读取文件和运行测试等常规工作转移到开放权重（open-weight）模型上的。我们将探讨如何让这种分工适合你的团队，包括当一个看起来常规的任务迅速变得复杂时该怎么做。

## **第二个披萨带来的麻烦**

假设你的团队构建了一个订购披萨的应用，客户订购了一个大号意式辣香肠披萨。厨房收到了订单，但你的应用在等待确认时超时了，为了确保万无一失又重新发送了一遍。最有可能的结果是，客户收到了两个披萨，信用卡被扣了两次款，而你则需要负责退款。

所以你把这个 Bug 报告交给了一个使用更便宜模型的编码智能体，因为这应该是一个简单的修复。它编写了一个能够复现问题的测试，然后修改代码，以忽略同一客户在五分钟内发出的第二个相同订单。测试通过了。

现在假设两个朋友在她下单一分钟后顺道来访。她打开应用又点了一个意式辣香肠披萨。由于修复了 Bug，厨房再也看不到那个订单了。

因此，你为想要两个披萨的客户添加了一个测试。当该测试失败时，你是给更便宜的模型另一次机会，还是花钱请前沿模型弄清楚哪里出了问题？你如何做出这种决定？什么时候更适合[给前沿模型分配一个简单的任务](https://thenewstack.io/astra-reasoning-effort-cost/)，以免它做出目光短浅的决策？

在研讨会中，你将听到 Aiven 是如何做出这些路由决策的，以及其工程师如何通过 [Aiven AI Gateway](https://aiven.io/blog/introducing-aiven-ai-gateway) 访问不同的模型。

## **通过两项测试的修复方案的真实成本**

在获得开放权重模型访问权限的几周内，[Aiven 消费最多的 AI 用户花销减少了约 80%](https://aiven.io/blog/aiven-ai-gateway-limited-availability)。然而，在整个公司范围内，Token 的使用量却上升了。在同一时期，其工程师还完成了更多高价值的任务。

我们将探讨 Aiven 从追踪每个任务的成本中学到了什么，以及如何最大化价值与精力的平衡。对你的团队而言，这意味着累加你在使两项测试通过所需的每一次尝试上花费的资金。正如 *The New Stack* 的[生产环境 Token 优化指南](https://thenewstack.io/production-token-optimization-guide/)所阐释的那样，单次重试可能涉及向模型发送它已经看过的所有内容。

想想你的团队最近修复的一个 Bug。你会如何在最初的 Ticket 上测试一个较便宜的模型？这与获得一个你真正愿意发布的修复方案的成本相比如何？加入 Filip 和我的行列，一起学习了解。 [**注册加入我们 2027 年 1 月 13 日的直播**](https://thenewstack.io/webinar/tokens-got-cheaper-your-ai-bill-didnt/?utm_source=tns&utm_medium=promoarticle&utm_campaign=Jan+Aiven+Webinar&utm_content=promo-article)。