<!--
title: Claude 5.6系列发布：Opus与Sonnet强势登顶基准测试
cover: https://cdn.thenewstack.io/media/2026/12/f91967cc-anthropic-claude-logo-booth-at-awsreinvent-2026-las-vegas-scaled-e1796869340626-1024x614.jpg
summary: Anthropic推出了全新的Claude Opus 5.6和Sonnet 5.6模型，在各项基准测试中大幅领先竞争对手，并同步推出了用于设计3D对象的Claude 3D Builds功能以及更强的安全防护措施。
-->

Anthropic推出了全新的Claude Opus 5.6和Sonnet 5.6模型，在各项基准测试中大幅领先竞争对手，并同步推出了用于设计3D对象的Claude 3D Builds功能以及更强的安全防护措施。

> 译自：[3D Builds](https://thenewstack.io/anthropic-opus-sonnet-5-6/)
> 
> 作者：Frederic Lardinois

**Anthropic于周一发布了 [Claude Opus 5.6 和 Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)**，这是其主流模型的最新版本。该公司将其描述为“用于日常编程和专业工作的更智能模型”。

如果Anthropic的新模型没有在大多数基准测试中领先，它们是不太可能发布的，因此这些新模型超越OpenAI和Google近期发布的模型并不令人意外。令人惊讶的是它们的领先幅度。

在 AA Intelligence Index (v5.1) 上，Opus 5.6 得到了 65 分——这是迄今为止所有模型中的最高分——而 Sonnet 5.6 得到了 59 分，这与开启超高推理模式的 [Gemini 4 Neon](https://thenewstack.io/gemini-neon-antigravity-harness/) 相同。相比之下，Anthropic 的 [Fable 5.2](https://thenewstack.io/anthropic-fable-coding-upgrade/)（仍然是Fable最近发布的版本）在启用最大推理模式时得分为 62。并且 Opus 5.6（甚至偶尔包括 Sonnet 5.6）现在在几乎所有主要基准测试中都击败了 Fable 5.2。

![](https://cdn.thenewstack.io/media/2026/12/e32a94dc-benchmarks-claude-opus-5.6-and-sonnet-5.6-1024x576.png)

Anthropic Claude Opus 5.6 和 Sonnet 5.6 基准测试。图片来源：Anthropic。

这里的主要变数是 GPT-Ada，目前 OpenAI 仅将其提供给一小部分特定组织。该模型看起来比 [GPT-6.3 Astra](https://thenewstack.io/openai-gpt-6-3-astra/) 有了重大飞跃，但到目前为止，我们还没有合适的基准测试来将其与 Anthropic 的新模型进行比较。

## 3D Builds

除了新模型，Anthropic 还推出了 Claude 3D Builds，这是一种用于设计 3D 对象的新型 Artifact，用户可以对其进行优化，然后导出到 3D 打印机等设备中。

它目前在 Pro、Max 和 Ultra 方案中处于测试阶段，我们将在后续文章中对其进行更多介绍。

## 定价

新模型的定价与以前保持一致：Opus 5.6 为每百万输入 Token 4 美元、每百万输出 Token 20 美元；Sonnet 5.6 为每百万输入/输出 Token 2/10 美元。

如果你使用的是 Pro、Max、Ultra、Team 或基于席位的企业方案，Anthropic 还将你的使用配额从现在起至太平洋时间 1 月 3 日下午 4 点翻倍，并提供了一次免费的额度重置，你可以在太平洋时间 12 月 24 日晚上 11:59 之前使用。

## Fable 5.2 怎么办？

在最近的发布中，Anthropic 总是指出它仍然[推荐 Fable 用于最复杂的工作](https://thenewstack.io/anthropic-fable-opus-cost/)。但随着这次发布，情况不再如此了。

正如 Anthropic 告诉 *The New Stack* 的那样，该公司确实期望大多数用户会发现 Opus 5.6 对于编程和专业工作来说是更好且更经济的模型，但该公司也认为 Fable 5.2 在处理开放式工作（基准测试可能无法捕捉的技能）时依然表现出色。

## Opus 5.6

从基准测试来看，Opus 5.6 确实是 Anthropic 迄今为止最好的编程模型。它在 FrontierCode 2.0 Main 上得分为 57.6%，在 Terminal-Bench 4.1 上得分为 73%，这两项测试都考验了模型的智能体编程能力。GPT-6.3 Astra 的得分分别为 44.1% 和 67.3%。

这种领先优势贯穿了绝大多数基准测试，但唯一的例外是 Zapier 的 [AutomationBench 1.5](https://zapier.com/blog/introducing-automationbench-1-5/)。在本月初 Zapier 发布新版本时，Gemini 4 Neon 以巨大优势（71%）夺得榜首，目前还没有其他模型能接近这一成绩。Opus 5.6 是该基准测试中第二好的模型，得分为 63%。

[Opus 5.5](https://thenewstack.io/claude-opus-5-5-release/) 在 AutomationBench 上的得分仅为 27%，因此尽管 Neon 保持领先，但新模型的成绩是其前身的两倍多。

除了编程之外，Opus 5.6 在 Harvey 的法律基准测试中也处于领先地位，Elo 得分为 2219（Astra 为 1996，Neon 为 1719），在 HealthBench Professional 上，其 76.7% 的得分也微弱领先于 Neon 的 75.1%。不过在 Terminal-Bench-Science 上，Opus 5.6 和 Astra 基本持平，分别为 79.3% 和 78.9%。

Anthropic 还表示，Opus 5.6 在构建模拟和可视化方面要好得多。[Unity](https://unity.com/) 作为早期测试人员之一，使用该模型构建了其蒙特利尔办公室的实时演示，并表示：“建筑物内部与外部几乎连每一块砖都吻合。”

## Sonnet 5.6

Sonnet 5.6 的每个 Token 费用是 Opus 的一半，现已成为 Claude 免费方案的默认模型。Anthropic 表示，对于处理收件箱和电子表格等重复性、大容量的工作，它也更加可靠。

在编程基准测试中，Sonnet 5.6 在 FrontierCode 2.0 上的得分为 52.1%，在 Terminal-Bench 4.1 上的得分为 67.9%。这使其领先于 GPT-6.3 Astra（44.1% 和 67.3%）以及 Gemini 4 Neon（46.2% 和 65.2%），尽管在 Terminal-Bench 上对 Astra 的领先优势仅为 0.6 个百分点。

> Sonnet 5.6 在这两个编程基准测试中的得分甚至超过了 Fable 5.2（Fable 的得分为 49.1% 和 65.8%），尽管它在 AA Intelligence Index 上仍落后于 Anthropic 的旗舰产品三分。

Anthropic 表示，Sonnet 5.6 在法律工作、医疗保健和业务工作流方面也击败了 Opus 5.5 和 Astra。在 AutomationBench 上，它的得分为 50%，而 Astra 为 45%。然而，Google上周推出且价格低于 Sonnet 的 [Gemini Helium](https://thenewstack.io/google-gemini-helium-model/) 在那里的得分为 52%。

Sonnet 5.6 在 AA Intelligence Index 上的得分为 59 分，比直到今天还是 Anthropic 最顶级 Opus 模型的 Opus 5.5 高出四分。

Astra 在该指数（61 对 59）、Terminal-Bench-Science（78.9% 对 74.9%）以及 RoboDojo 的机器人测试（75.5% 对 59.6%）上仍然击败了 Sonnet 5.6。

## 安全防护

这是 Anthropic 的风格，因此毫无意外，该公司在这次发布中依然专注于 AI 安全，并且该公司表示，这两个模型都配备了比前代更强的安全防护措施。除了现有的生物学和网络安全保护外，Anthropic 现在还增加了针对密码分析、有害图像的新保护措施，并且仅针对 Opus 5.6 增加了[大语言模型预训练研究保护](https://www.anthropic.com/news/expanding-safeguards-ai-research)——这是它事先宣布过并已经收到不少[批评](https://news.ycombinator.com/item?id=50984048)的功能。

[正如 Anthropic 的标准做法一样](https://thenewstack.io/claude-sonnet-cyber-safeguards/)，当触发这些安全防护时，Claude 通常会切换到能力较弱的模型。但在图像的情况下，它会直接拒绝请求。

Anthropic 表示，在其测试中，网络安全和生物学防护各自影响了不到 0.5% 的会话，而其他的则不到 0.1%。

该公司表示，它将采取谨慎的态度，一些无害的请求会被阻止，但它计划随着时间的推移缩小防护范围。

安全团队和生命科学组织也可以向 Anthropic 的[验证计划](https://thenewstack.io/anthropic-cyber-access-tiers/)申请以减少拦截。

![](https://cdn.thenewstack.io/media/2026/12/3cbdf3e3-opus-sonnet-5.6-safeguards-1024x949.png)

Opus 5.6 和 Sonnet 5.6 安全防护。图片来源：Anthropic。