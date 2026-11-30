<!--
title: AWS发布5款面向AI智能体的全新开源决策模型
cover: https://cdn.thenewstack.io/media/2026/05/2f95a795-img_3509-1024x768.jpg
summary: AWS发布了五款全新的开源决策模型 Strands Decider v2，基于 Google Gemma 4 构建，采用双向注意力机制，不生成文本而是返回概率，旨在大幅降低智能体工作流的成本与延迟。
-->

AWS发布了五款全新的开源决策模型 Strands Decider v2，基于 Google Gemma 4 构建，采用双向注意力机制，不生成文本而是返回概率，旨在大幅降低智能体工作流的成本与延迟。

> 译自：[AWS launches 5 new open decision models for AI agents](https://thenewstack.io/aws-strands-decider-v2/)
> 
> 作者：Frederic Lardinois

AWS 于周一推出了 [Strands Decider v2](https://github.com/strands-labs)，这是一系列包含五个开源决策模型的家族。

此次发布距离 AWS 开源 Strands Agents SDK 的实验部门 Strands Labs [推出首个 Strands Decider](https://thenewstack.io/aws-strands-decider-model/) 模型仅仅过去七周。当时那是一个基于阿里巴巴 Qwen3.5 构建的 20 亿参数模型。

新版本基于 Google 的 Gemma 4，从一开始就提供多种尺寸，从 20 亿参数起步，一直到 31 亿参数的密集模型（中间包含一个 40 亿参数模型和一个 26B-A4B 混合专家模型），所有这些模型均在 Apache 2.0 许可证下提供。

![](https://cdn.thenewstack.io/media/2026/11/bf6f9316-image-7.png)

图片来源：AWS。

与类似的[决策模型](https://thenewstack.io/decision-models-system-one/)一样，Strands Decider 背后的理念是它不生成文本。相反，它接收一个状态（例如支持工单或智能体追踪）、一个问题以及一组固定的可能答案，然后返回每个答案的概率。

启动该项目的 AWS 副总裁兼杰出工程师 Marc Brooker 告诉 *The New Stack*：“我们选择了更好的训练数据或更大的训练集，这是机器学习模型生成的常规旅程，最终推出了一套在准确性和校准性上都明显更好的模型，而这正是该领域客户真正关心的。”

### 基准测试

事实的确如此，这些模型明显优于 v1 版本。AWS 表示，31B 模型在六个公共文本基准测试中的平均得分为 82.1，领先于其测试的所有竞争对手，包括得分为 79.4 的 Google Gemini Decision 1。但在六个基准测试中的三个上，它也落后于某些竞争对手，并且 Gemini 仍然保持着最低的校准误差。

31B v2 模型在围绕 TypeSafe 的 Jev 构建的基准测试 JevBench 上取得了 93.1 的最高分，而 Gemini 为 92.2。但在 PubMedQA 和 When2Call 上，它输给了 Perplexity Decider v1.3，在基于纽约客漫画标题的测试中，它输给了 vLLM Semantic Router 的开源 d3-ultra。

![](https://cdn.thenewstack.io/media/2026/11/a6a58d29-image-5.png)

图片来源：AWS。

较小的模型同样表现出色。

26B-A4B 混合专家模型的平均得分为 79.9，微弱领先于 Gemini Decision 1，而 E4B 模型则从 v1 的 62.7 跃升至 74.4。在图像和视频任务方面（AWS 未公布 v1 的相关数据），31B 模型在 Mind2Web Multimodal 上得分为 90.1，在 Video-Meme 上得分为 70.2，在这两项上均落后于 Perplexity 的模型。

校准误差用于衡量模型的置信度与其正确频率的匹配程度，新型 31B 模型的校准误差从 v1 的 0.062 降至 0.027。在此基准测试中，只有 Gemini Decision 1 表现更好，为 0.025，而 Jev 1.14 和 Microsoft-Decision-1 分别为 0.062 和 0.066。

“我认为在 V1 版本时，我们在基准测试上领先了大约八个小时，”Brooker 说。他认为基准测试正变得“有点饱和”，并且主要用于帮助客户确定 4B 模型是否足以应对其工作负载。

![](https://cdn.thenewstack.io/media/2026/11/09e70d48-image-6.png)

图片来源：AWS。

### Gemma 4 与双向注意力

值得注意的是，AWS 在 Strands Decider 2 中选择了不同的架构。

当今大多数大语言模型都使用因果注意力，因此每个 Token 只能看到它之前的 Token。模型生成文本需要这一点，但由于决策模型从不生成文本，Strands 团队让状态中的每个 Token 在双向都可以关注整个状态。这意味着问题随后可以重用该编码状态，因此对一个智能体追踪询问 20 个问题几乎不比询问单个问题贵多少。

至于为什么这种方法效果更好，“我有一些理论，但我会说我并不完全确定，”Brooker 说。该团队在各种数据集上测试了这两种方法，“一种的表现优于另一种，我认为这就是大多数机器学习研究的形态。”

Brooker 表示，Gemma 相对更传统的架构可能对这些结果有所贡献。

### 在亚马逊使用 Strands Decider

亚马逊表示，公司内部票务系统的工程师用 v1 E4B 模型替换了 Claude Sonnet 4.6 来标记工单。每次调用的平均时间从 4,215 毫秒下降到 897 毫秒，AWS 估计，按标价计算，每百万张工单的成本从约 22,200 美元下降到约 500 美元。（该团队尚未公布准确率数据。）

AWS 还表示，v2 通过在 Claude Haiku 5.5 和 Sonnet 5.5 之间路由请求来降低成本，这减少了对 AWS 通过 Amazon Bedrock 销售的 Anthropic 模型的支出。

Brooker 对混合工作流最感兴奋。“这类模型真正棒的地方在于，它们对我们来说是一个很酷的工具，可以构建大多是确定性的然后有一个决策模型步骤的工作流，或者大多是智能体化的，但在简单的路径上，我们可以使用决策模型来降低成本和延迟，”他说。

不过奇怪的是，Strands Decider 尚未在 AWS 的 Bedrock 推理服务上架。不过话又说回来，公司的年度 re:Invent 会议一周后就要举行，我们肯定会在那里听到更多关于 Bedrock 的消息。