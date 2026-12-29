<!--
title: Meta最便宜的AI模型降价30%，迎来全新升级
cover: https://cdn.thenewstack.io/media/2026/12/937e2f45-muse_ember_1.1_blogheader-1024x576.png
summary: Meta发布Muse Ember 1.1模型，降价30%并取消长提示词附加费。该模型适合作为子智能体处理海量数据，在多个基准测试中表现亮眼，长上下文处理能力大幅提升，性价比超越同类竞争对手。
-->

Meta发布Muse Ember 1.1模型，降价30%并取消长提示词附加费。该模型适合作为子智能体处理海量数据，在多个基准测试中表现亮眼，长上下文处理能力大幅提升，性价比超越同类竞争对手。

> 译自：[Ember as a subagent](https://thenewstack.io/muse-ember-price-cut/)
> 
> 作者：Frederic Lardinois

在[推出 Muse Ember](https://thenewstack.io/meta-muse-ember-launch/) 仅一个月后，Meta 于周二[发布](https://research.meta.ai/blog/muse-ember-1-1)了其最小 Muse 模型的更新版本。新版本在智能体编码基准测试中得分更高，价格便宜了 30%，并且不再对长提示词收取额外费用。

Muse Ember 1.1 现已在 [Muse Code](https://thenewstack.io/muse-code-sdk-pricing/) 和 [Meta Model API](https://dev.meta.ai/docs/muse-ember) 上线，同时也可通过 Google Cloud、Cloudflare、Oracle、OpenCode、OpenRouter、Vercel 和 Box 获取。

该模型在 12 月 15 日之前将免费使用，在此之后，输入 Token 的价格为每百万 0.07 美元，输出 Token 的价格为每百万 0.35 美元。

## Ember 作为子智能体

尽管这些较小的模型不断改进，但它们仍然落后于体量更大的同类模型。因此，就像 OpenAI 的 Luna 和 Anthropic 的 Haiku 等同类模型一样，这里的核心思路是将 Ember 用作子智能体。

Meta 在公告中写道：“像 Muse Wonder 这样较大的模型负责规划，而 Muse Ember 则负责处理海量工作。”

## 更便宜的长上下文

Meta 表示，它将 Ember 迁移到了“更高效的架构”上，并指出这使得它现在能够以低得多的成本处理更长的上下文窗口。根据其官方数据，在 25.6 万 Token 的上下文下，Ember 1.1 生成一个 Token 的成本现在大致相当于 Ember 1.0 在 4.8 万 Token 下的成本。

根据 Meta 的图表，在 Ember 1.0 上，处理具有 100 万 Token 上下文的新输入成本大约是 3.2 万 Token 时的 12 倍。而在 Ember 1.1 上，这一比例接近两倍。

遗憾的是，Meta 并未透露其底层具体做了哪些更改，但为了实现这些数据，团队可能选择更改模型的注意力机制和 KV 缓存（不同的注意力模式也意味着 Ember 1.1 基于一项全新的训练运行）。

## 基准测试

根据 Meta 的测试结果，Ember 1.1 在 [Artificial Analysis 智能指数](https://artificialanalysis.ai/evaluations/artificial-analysis-intelligence-index)上的得分为 41 分，高于 Ember 1.0 的 36 分，并领先于 Haiku 5.5（37 分）和 GPT-6 Luna（28 分）——这三者都在最大推理努力下运行。

在测试终端中智能体编码的 Terminal-Bench 4.1 上，Ember 1.1 得分为 54 分，高于之前的 41.9 分，而 Anthropic 的 Haiku 5.5 得分为 33.3 分。

至少根据其 GDP.pdf 和 OSWorld 的得分来看，它在深入分析长 PDF 和计算机使用方面也表现得更好。

![](https://cdn.thenewstack.io/media/2026/12/bdbc2864-muse_ember_1.1_table-783x1024.png)

Meta 的 Muse Ember 1.1 基准测试。图片来源：Meta。

Haiku 5.5 仍然能在其中一项基准测试中击败 Ember，那就是 FrontierCode，该测试评估仓库维护者是否会合并模型的代码。在这项测试中，Haiku 仍然以 34.9 分的成绩领先于 Ember 的 29.7 分。

Meta 表示，它已将 Ember 1.1 置于与其大型模型相同的安全测试框架中进行测试。在此测试中，Ember 在经过缓解后，得分低于该框架的高风险阈值。

## 中国开源权重竞争对手

Meta 的对比中没有包含这一级别的[中国开源权重模型](https://thenewstack.io/meta-muse-ember-launch/)，例如 DeepSeek V4.1 Flash、Z.ai 的 GLM-5.3-Flash 以及小米的 MiMo-V2.6-Flash。

所有这些模型在 Artificial Analysis 的指数上都落后于 Ember，但由于它们的权重是开源的，第三方云服务商通常以低于其制作者收费的价格出售它们，同时往往也能完成工作。

![](https://cdn.thenewstack.io/media/2026/12/7c0873db-muse_ember_1.1_intelligencevscost-1024x613.png)

Meta 的 Muse Ember 1.1 智能与成本对比。图片来源：Meta。

## 定价

正如各大实验室最近发布的许多模型一样，Meta 对 Ember 1.1 的宣传不仅在于其功能，还在于价格。

除了输入和输出 Token 降价 30% 之外，缓存输入读取的成本现在是第一代 Ember 的一半，并且该公司取消了对长提示词的附加费。Ember 1.0 对任何输入 Token 达到或超过 20 万的请求按每百万 Token 0.30 美元和 1.50 美元收费，是其标准费率的三倍。

Anthropic 的 [Claude Haiku 5.5](https://thenewstack.io/anthropic-claude-haiku-5-5/) 和 OpenAI 的 [GPT-6 Luna](https://developers.openai.com/docs/models/gpt-6-luna) 的收费均为每百万输入 Token 0.10 美元、输出 Token 0.50 美元，并且当提示词变长时，两者的价格都会上涨。当超过 10 万 Token 时，Haiku 的费率会增加五倍，而 Luna 的更高费率则在 272,000 Token 时开始生效。

Haiku、Luna 和 Ember 在发布时的标价相同，因此现在重要的是模型完成任务需要多少 Token，以及当提示词变长时账单会发生什么变化。至少从 Meta 的数据来看，Ember 1.1 在这两方面都占据优势。