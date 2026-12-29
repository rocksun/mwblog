<!--
title: 天下没有免费的午餐：追求极速的AI决策模型代价几何
cover: https://cdn.thenewstack.io/media/2026/12/45cef1fd-ayush-kumar-bb1c6n6eeck-unsplash-1024x640.png
summary: 谷歌与英伟达近日发布了最新的AI决策模型。谷歌的Gemini Decision 2在性能测试中并列第一，速度更快且推理能力强，但运行成本相对较高；而英伟达的Nemotron 3.5 Decision作为开源模型，速度极快且支持本地微调，但在通用决策评分上居于中游。开发者需在速度、成本和定制化需求之间权衡。
-->

谷歌与英伟达近日发布了最新的AI决策模型。谷歌的Gemini Decision 2在性能测试中并列第一，速度更快且推理能力强，但运行成本相对较高；而英伟达的Nemotron 3.5 Decision作为开源模型，速度极快且支持本地微调，但在通用决策评分上居于中游。开发者需在速度、成本和定制化需求之间权衡。

> 译自：[Speed comes at a price](https://thenewstack.io/gemini-decision-2-model-leaderboard/)
> 
> 作者：Paul Sawers

决策模型现在[大行其道](https://thenewstack.io/subquadratic-snap-jev-decision-model/)。传统的传统大语言模型（LLMs）旨在生成内容并通过复杂问题进行推理，而决策模型则关注一个更具体的任务：做出快速、离散的决策。它们为预定义的一组答案分配概率，帮助AI智能体确定使用哪个模型、调用哪个工具，或者提出的操作是否存在安全风险。

就在昨天，科技界的两大巨头推出了亮眼的新决策模型。正如 *The New Stack* [报道](https://thenewstack.io/nvidia-nemotron-decision-model/)的那样，Nvidia 推出了 [Nemotron 3.5 Decision](https://build.nvidia.com/nvidia/nemotron-3.5-decision-8b)，这是一个开源的 80 亿参数模型，开发者可以在本地运行并使用自己的数据进行微调。但 Google [也发布了自己的模型](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/)，这是对其[上个月推出的决策模型和 API](https://thenewstack.io/google-gemini-decisions-api/) 的后续更新。

这款被称为 Gemini Decision 2 的模型是一个原生多模态模型，它承诺以相同的价格提供比其前身更高的准确性和更低的延迟。不过，与 Nvidia 的 Nemotron 3.5 Decision 不同，Google 的模型是专有的，这意味着开发者依赖于 Google 托管的基础设施，无法访问底层模型权重。Google 也没有披露其参数量。

然而，独立AI基准测试机构 Artificial Analysis 的[早期结果](https://artificialanalysis.ai/evaluations/artificial-analysis-decision-index)表明，Google 在通用决策制定方面占上风。Gemini Decision 2 在其决策指数（Decision Index）上的得分为 79 分，高于其前身的 66 分，与 AI 模型开发者 [Fastino](https://fastino.ai/) 的 [GLiDE v1.3](https://artificialanalysis.ai/decision-models/glide-v1-3) 并列第一。与此同时，Nvidia 的新模型得分 66 分，处于排行榜中游。

该指数包含六项评估，涵盖了模型答案的正确性、其赋予答案的置信度以及决策的一致性。

![Gemini Decision 2 ties for first.](https://cdn.thenewstack.io/media/2026/12/9ff8235e-leaderboard-torn-compact-1024x479.png)

*Gemini Decision 2 并列第一。（图片来源：Artificial Analysis）*

## 速度有其代价

深入挖掘 Artificial Analysis 的调查结果，可以发现开发者需要做出的一些有趣的权衡。

在多个基准测试中，Gemini Decision 2 较其前身有了显著改进，包括文档分类与提取、函数调用、事实知识以及幻觉规避。在后者方面，即 [AA-Omniscience-Decision](https://artificialanalysis.ai/evaluations/aa-omniscience-decision)，Google 的新模型比其最接近的竞争对手领先 13 分。

> “这表明快速决策模型可以处理复杂的科学和推理任务。”

Google DeepMind 的首席科学家 [Felix Yu](https://www.linkedin.com/in/yuxinnan/) 在周二的一篇 LinkedIn 帖子中指出，此类基准测试结果表明，决策模型的作用不仅仅局限于路由和分类。

Yu [写道](https://www.linkedin.com/feed/update/urn:li:activity:7538723340895653889/)：“这表明快速决策模型可以处理复杂的科学和推理任务。”

对于从 Gemini Decision 1 升级的开发者来说，这也产生了一些影响。在 Artificial Analysis 的测试中，新模型的布里尔分数（Brier score，一种概率预测误差的度量）从 0.18 提高到 0.14，而其是/否概率现在跨越了整个 0-1 范围，而不是 0.01-0.99。Google [建议](https://docs.cloud.google.com/gemini/platform/models/capabilities/decisions)开发者在将新模型部署到生产环境之前，针对他们自己的标记数据重新校准其决策阈值。

根据 Artificial Analysis 的数据，Google 还将每个任务的处理时间从 211 毫秒缩短至 123 毫秒。这比 Fastino 的 GLiDE v1.3（351 毫秒）要快得多，尽管 Nvidia 的 Nemotron 3.5 Decision 速度更快，仅需 98 毫秒。

![Nvidia’s Nemotron outpaces Gemini Decision 2.](https://cdn.thenewstack.io/media/2026/12/a6c269b4-speed-torn-compact-1024x438.png)

*Nvidia 的 Nemotron 速度超过了 Gemini Decision 2。（图片来源：Artificial Analysis）*

然而，值得注意的是，Gemini Decision 2 是市场上价格较高的决策模型之一。虽然 Google 维持了每百万输入 Token 0.10 美元的定价，且输出免费，但 Artificial Analysis 计算运行一百万个基准测试任务的成本为 341 美元。这大约是与它共享头名的 GLiDE v1.3（142 美元）成本的 2.4 倍。

> 对于构建 AI 智能体在每次运行中做出数十甚至数百个决策的应用程序的开发者来说，这种成本差异可能会迅速累积。

这种差距很大程度上源于 Token 定价：GLiDE v1.3 和 Subquadratic 的 [SubQ Snap 1.3](https://subq.ai/subq-snap-1-3)（另一个高分决策模型）的每百万输入 Token 收费均为 0.04 美元。

对于构建 AI 智能体在每次运行中做出数十甚至数百个决策的应用程序的开发者来说，这种成本差异可能会迅速累积。

![Fastino matches Google at lower cost.](https://cdn.thenewstack.io/media/2026/12/12bb820b-cost-performance-torn-compact-1024x584.png)

*Fastino 以更低的成本匹敌 Google。（图片来源：Artificial Analysis）*

与此同时，根据 Artificial Analysis 的数据，Nvidia 的模型在参数少于 100 亿的开源权重决策模型中[并列第一](https://artificialanalysis.ai/articles/nvidia-nemotron-3-5-decision/)。它还为开发者提供了通过特定领域微调优化性能以及控制自己的推理基础架构的选项——这些考量超越了它在通用排行榜上的排名。

## 抉择，抉择，抉择……

最近一波决策模型的发布潮始于 9 月，当时 AI 初创公司 [TypeSafe 推出了 Jev](https://thenewstack.io/typesafe-jev-system-one/)，这是它们所谓的“系统一”（System One）模型中的第一个。几周之内，AI 领域的一些大公司纷纷效仿，[OpenAI 向开发者开放了 Decisions API](https://thenewstack.io/openai-decision-models-deployment/)，而微软则在 Foundry 中[推出了自己的决策模型](https://thenewstack.io/microsoft-decision-model-foundry/)。与此同时，亚马逊云科技（AWS）[已经推出了](https://thenewstack.io/aws-strands-decider-v2/)其开源 Strands Decider 模型的第二代。

在需求不断增长的迹象下，Google 迅速推出了第二代决策模型。事实上就在上周，在开发者投诉限流之后，[该公司将其 Gemini Decisions API 的速率限制提高了三倍](https://thenewstack.io/gemini-decisions-limit-triples/)。

Google 现在表示，自上个月推出 API 以来，其内部团队和外部开发人员已经通过该 API 共同做出了超过 300 亿次决策，不过该公司未透露该数字在内部和外部使用之间是如何分配的。

> “与生成式调用相比，校准后的概率为 YouTube 提供了更快、更准确的质量信号。”

在宣布新模型的[博客文章](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/)中，Google 重点介绍了 Decisions API 已经在使用的两个自有产品：YouTube 的推荐系统和 Google Shopping，它在其中帮助识别更可靠、价格更具竞争力的优惠。

该公司写道：“与生成式调用相比，校准后的概率为 YouTube 提供了更快、更准确的质量信号。”

除了此类面向消费者的应用之外，Google 还将决策模型整合到其自己的 AI 智能体架构中。

Yu 补充道：“它充当了 Gemini 系列智能体工作流程中的核心构建块，以提高速度并降低成本。”

Gemini Decision 2 可通过 Gemini API 和 Google AI Studio 获取，并为原型设计提供免费层，还可在 Google Cloud 上通过 Gemini for business 进行公开预览。它保留了其前身的 256K-Token 上下文窗口，并支持文本、图像、音频、视频和 PDF。