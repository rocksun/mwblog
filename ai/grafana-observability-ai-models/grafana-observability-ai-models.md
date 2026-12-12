<!--
title: 开源权重模型与私有遥测：Grafana的新一代AI智能体监控方案
cover: https://cdn.thenewstack.io/media/2026/12/8c6ae365-igor-omilaev-hjfs6ufkhoy-unsplash-1024x683.jpg
summary: Grafana Labs发布了专为可观测性数据设计的开源权重模型 O11y-1 Flash 以及用于评估智能体表现的 Gavel-1 决策模型家族。这些本地化部署的模型不仅能在保障企业遥测数据隐私的前提下提升效率，还能有效监测并防止智能体在执行任务时默默出错。
-->

Grafana Labs发布了专为可观测性数据设计的开源权重模型 O11y-1 Flash 以及用于评估智能体表现的 Gavel-1 决策模型家族。这些本地化部署的模型不仅能在保障企业遥测数据隐私的前提下提升效率，还能有效监测并防止智能体在执行任务时默默出错。

> 译自：[Open-weight models, private telemetry](https://thenewstack.io/grafana-observability-ai-models/)
> 
> 作者：Frederic Lardinois

小型、专属的AI模型运行成本通常比通用前沿模型更低，特别是当公司需要模型一遍又一遍地执行同一项任务时。像 [Shopify](https://shopify.engineering/generative-discovery) 和 [Uber](https://www.uber.com/jp/en/blog/open-source-and-in-house-how-uber-optimizes-llm-training/) 这样的公司已经在针对产品搜索和推荐等任务对开源权重模型进行微调。

[Grafana Labs](https://grafana.com/)（流行可观测性平台 Grafana 背后的公司）也在做同样的事情。它还向任何希望在自己的基础设施上运行该模型的人开放了权重。

周四，Grafana 推出了 O11y-1 Flash，这是一个基于 Qwen3.8-27B 的新模型，用于处理可观测性数据；同时还推出了 Gavel-1 系列决策模型，该团队对其进行了微调，以检查智能体是否真的完成了用户要求它做的事情。

## 开源权重模型，私有遥测

在实践中，这意味着使用 [Grafana 开源版本](https://grafana.com/docs/grafana/latest/fundamentals/getting-started/)的公司可以自己运行 O11y-1 Flash，并使用 [Grafana MCP 服务器](https://grafana.com/docs/grafana/latest/ai-tools/mcp/)为其智能体提供对仪表盘和数据源的访问权限。这样，它就可以在保持遥测数据私有的同时，依然能够使用 AI 模型对其进行处理。

Grafana 在 Apache 2.0 许可证下发布了这些权重，因此团队也可以根据自己的需求调整模型。

Gavel-1 有三个变体。最大的 Gavel-1 是基于 Perplexity 的 [Decider 1.3](https://huggingface.co/collections/perplexity-ai/decider-v13) 微调而来的，目前在 [Grafana Cloud Agent Observability](https://grafana.com/docs/grafana-cloud/observe-and-act/agent-observability/) 中提供私有预览。

另外两个较小的模型是开源权重的，因此团队可以下载它们并在自己的基础设施上运行：Gavel-1 Flash，微调自 Perplexity 的 Decider Flash 1.3；以及 Gavel-1 Nano，微调自 d3-nano（来自 vLLM Semantic Router 项目的小型决策模型）。

正如该公司在公告中指出的那样：“团队希望智能体做更多的事情，他们也想知道这些智能体做了什么。……这两个模型解决了硬币的两面：一个将 AI 带入可观测性，另一个将可观测性带入 AI。”

正如 Grafana AI 高级总监 Mat Ryer 在公告中所指出的，用户应该能够决定他们的可观测性如何运行，“而其背后的 AI 是该决策的一部分。……在生产环境中运行我们自己的智能体教会了我们什么能赢得信任：一个了解工作的模型，以及一种对其进行检查的方法。”

## 训练和基准测试 O11y-1 Flash

Grafana 使用从 11,976 个示例中提取的 Qwen 模型进行了微调，这些示例是通过运行 Grafana Assistant 通过包含合成数据的内部评估任务生成的智能体回话。

这里的想法是教导模型像公司自己的智能体一样使用 Grafana。这意味着智能体可以构建仪表盘、调查事故，并查找和解释它访问的数据。

在该公司的 o11y-bench 1.1 基准测试中，Grafana 表示其微调后的模型在所有三次尝试中解决了 64 个仪表盘、调查和查询任务中的 52 个。基础 Qwen3.8-27B 模型的最佳结果是 41 个。相比之下，Claude Opus 5.5 在同一个[排行榜](https://o11ybench.ai/leaderboard/)上解决了 64 个任务中的 60 个。

## 微调较小的模型

Grafana Labs 的杰出工程师 Sean Porter 表示：“你并不一定需要一个更大的模型来精通某个特定的工作。”他指出，在该公司的基准测试中，O11y-1 Flash 的得分与一些参数量多出 20 到 100 倍的开源权重模型相当。

Porter 告诉《The New Stack》，他对考虑微调自己模型的团队的建议是“从评估开始，而不是从模型开始”。

他说：“一个好的演示是一回事，但把一个任务做对一次并不等于具备可靠性。我们刻意衡量了模型是否能在所有三次尝试中成功完成任务，并且使用的任务是它在训练期间没见过的。并非每个任务都有所改善，这也是很有用的信息。”

## 用 Gavel-1 评判 AI 智能体

虽然 O11y-1 Flash 专注于 Grafana，但 Gavel-1 系列有着更广泛的用途。毕竟，智能体很容易悄无声息地失败，或者满怀信心地解决错误的问题。

Grafana 表示，在其自己的 Assistant 中遇到了这种情况。正如其两位工程师[在 9 月份写的那样](https://medium.com/grafana-labs/judge-jev-can-a-typed-decision-model-grade-your-agent-7582942e94d5)，他们早期的评估器最终将过多的权重放在了最终答案上，以至于错过了智能体一路走来所犯的其他错误。例如，一个常见的失败是智能体完成了用户要求的大部分工作，但最后却差了一步而停了下来。

通过 Gavel-1，模型会阅读对话，然后评估智能体失败、部分成功或（希望如此）完全按照用户要求完成任务的概率。然后，组织的团队可以使用这些概率——决策模型总是提供概率，而不是书面的答案——来决定哪些对话需要进行额外的审查。

正如 Grafana 所指出的，使用商业 LLM 这样做很快就会变得昂贵，而且许多公司可能也不希望将每段对话都发送给第三方。

## Gavel-1 如何评分

在 Grafana 对 94 个任务中的 538 个会话进行的内部测试中，完整尺寸的 Gavel-1 得到了 88 分（满分 100 分）。团队以前使用的决策模型 Jev 1.14 得了 61 分，而 Claude Haiku 5.5 得了 66 分。

Grafana 表示，Gavel-1 在大约 0.4 秒内给出了裁决，而前一个模型的 API 则需要 4.5 秒，而且每个会话的成本约为前者的四分之一。

值得注意的是，Flash 和 Nano 开源权重版本确实仍然落后于全尺寸模型。Gavel-1 Flash 在同一次测试中得了 64 分，而 Gavel-1 Nano 得了 38 分，Grafana 的模型卡明确指出它“不是一个可靠的通过/失败裁判”。