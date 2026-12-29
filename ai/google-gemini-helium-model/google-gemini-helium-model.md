<!--
title: Gemini Helium在谷歌产品线中的定位
cover: https://cdn.thenewstack.io/media/2026/12/8d6e26c8-gemini-helium-1024x569.png
summary: 谷歌发布了全新中端AI模型Gemini Helium，它旨在替代五周前推出的Hydrogen。Helium在保持相同价格和上下文窗口的同时，大幅减少了Token消耗，提升了编程性能，并在成本上击败了众多竞争对手。
-->

谷歌发布了全新中端AI模型Gemini Helium，它旨在替代五周前推出的Hydrogen。Helium在保持相同价格和上下文窗口的同时，大幅减少了Token消耗，提升了编程性能，并在成本上击败了众多竞争对手。

> 译自：[Where Helium fits in Google’s lineup](https://thenewstack.io/google-gemini-helium-model/)
> 
> 作者：Frederic Lardinois

谷歌于周五[推出了 Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)，这是一款专为编程智能体和其他高容量工作构建的全新中端模型。

对于大多数使用场景而言，其定价和功能使其成为 Gemini Hydrogen 更明智的替代品——而该公司的 Hydrogen 模型[仅在五周前发布](https://thenewstack.io/gemini-4-hydrogen-orchestrator/)。

虽然 Hydrogen 将继续在 API 中提供，但 Helium 将在 Gemini App 中取代它，并面向 Google AI Pro 和 Ultra 订阅用户在 Google 搜索 AI 模式中提供。

不过，从定价来看，很显然谷歌认为这是一款 Hydrogen 的替代品。Helium 的定价为每百万输入 Token 1.50 美元，每百万输出 Token 7.50 美元，与 Hydrogen 相同。它还保留了 Hydrogen 的 100 万 Token 上下文窗口。

尽管价格相同，但谷歌的宣传点是，开发者支付的费用仍然会减少，因为新模型可以用更少的 Token 完成同样的工作。

该公司表示，在默认思考设置下，Helium 以减少 40% 以上的输出 Token 的代价，达到了 Hydrogen 最佳的智能得分。在谷歌自己的测试中，在其“中等”思考级别下，Helium 还将用于编程的使用预估成本降低了 20% 到 30%。

## Helium 在谷歌产品线中的定位

与大多数较小的模型一样，谷歌将其定位为子智能体（sub-agent），由像 [Gemini Neon](https://thenewstack.io/gemini-neon-antigravity-harness/) 这样更大的模型来处理规划，并由一组 Helium 子智能体来处理执行。

谷歌发言人告诉 *The New Stack*：“对于大多数使用场景，我们预计 Gemini Helium 从质量和成本的角度来看都将是更好的选择。”

一个值得注意的新功能是，Helium 重新引入了“极简”（minimal）思考级别。谷歌表示，这是开发者要求的，它适用于路由和标记等任务，在这些任务中，延迟往往比深度更重要——并且许多团队仍然在这些任务中运行谷歌较旧的 Flash 模型。

## 性能对比

与 Hydrogen 相比，谷歌自己的数据显示其在各个方面都有所提升。

在 Arena 的 WebDev 编程排行榜上，Helium 的得分为 1,755 分，而 Hydrogen 为 1,699 分。在测试模型对超长上下文推理能力的 GraphWalks 上，它从 58.5% 跃升至 86.8%。在谷歌内部的编程测试中，开发者取消或回滚 Helium 编辑的频率减少了 40%。

但这也是一个竞争非常激烈的模型层级。OpenAI 的 [GPT-6.2 Sol](https://thenewstack.io/gpt-6-2-sol-vs-claude-opus-5-5/) 和 Anthropic 的 [Claude Sonnet 5.5](https://thenewstack.io/claude-sonnet-cyber-safeguards/) 的定价均为每百万输入 Token 2 美元、每百万输出 Token 10 美元，因此谷歌的价格比两者低了 25%。不出所料，这三家公司现在都以相同的方式宣传这一层级：作为位于更昂贵模型之下的默认主力。

谷歌表示，在 Artificial Analysis 智能指数中，Helium 以 55 分的高分领跑同类产品（Hydrogen 为 50 分）。它还表示，该模型在 Arena 的智能体竞技场指数（Agent Arena Index）中，以大约每项任务中位数一半的成本，与更大的竞争对手不相上下。

按照这个价格，中国实验室目前也没有击败谷歌。Moonshot AI（月之暗面）的 [Kimi K3.1 Pro](https://thenewstack.io/trace-act-chinese-open-weight/) 是 Artificial Analysis 指数中得分最高的中国模型，也是最好的开源权重模型，其得分为 47 分，定价为 2 美元和 10 美元。阿里巴巴的 Qwen4-Max 和智谱的 GLM-5.4 在输入价格上接近 Helium，得分分别为 43 分和 42 分。

Helium 目前正在 Gemini API、Google AI Studio、Antigravity 和 Gemini for Business 中推出。

现在，要是谷歌能解释一下它是如何选择这些模型名称的就好了……