<!--
title: 英伟达下一代 Nemotron 模型专为永不休息的编程智能体打造
cover: https://cdn.thenewstack.io/media/2026/03/96089bb1-nvidia-nemotron-coalition-image-nvidia-gtc26-1024x576.png
summary: 英伟达在 GTC 上发布了全新的 Nemotron 4 开放权重模型系列，专为需要运行数天甚至数周的长期编程智能体和知识工作设计。该系列通过稀疏注意力机制大幅降低计算需求并提升吞吐量，旨在解决大上下文环境下的效率与成本痛点。
-->

英伟达在 GTC 上发布了全新的 Nemotron 4 开放权重模型系列，专为需要运行数天甚至数周的长期编程智能体和知识工作设计。该系列通过稀疏注意力机制大幅降低计算需求并提升吞吐量，旨在解决大上下文环境下的效率与成本痛点。

> 译自：[Nvidia's next Nemotron models are built for coding agents that never clock out](https://thenewstack.io/nvidia-nemotron-4-models/)
> 
> 作者：Ritoban Mukherjee

**英伟达希望其下一批开源权重 AI 模型能够跟上运行数天的编程智能体步伐。** 周二在华盛顿特区举行的 GTC 大会上，该公司宣布推出全新系列的开放权重模型，专为长时间运行的编程会话和知识工作而构建。

[Nemotron 4 Super](https://nvidianews.nvidia.com/news/nvidia-open-models-advance-frontier-for-enterprises-and-industries) 预计于 2027 年初推出。Ultra 和 Lightning 变体的确切发布日期尚未确认，但预计会紧随其后发布。这些模型不应与 Nemotron-4 340B 混淆，后者是该公司在 2024 年发布的一款无关的 3400 亿参数模型。

对于 Nemotron 4 模型系列，英伟达的核心优势在于在积累大量上下文的长时间会话中实现更高速度和持续的吞吐量。该公司承诺采用与 [Nemotron 3 模型系列](https://thenewstack.io/nvidia-launches-nemotron-3-super-a-120b-open-model-for-large-scale-ai-systems/)完全不同的全新架构，这将保持“随着上下文增长智能体仍能快速运行，并为每个 GPU 服务更多用户”。

英伟达声称在编程、数学和多语言任务中的吞吐量提升了 5 倍。英伟达 GTC 会议的演讲幻灯片还透露了有关模型大小、参数量和 GPU 内存要求的详细信息。

## 专为长期工作设计

“智能体现在可以工作数天，很快甚至能工作数周，”英伟达开源模型与软件副总裁 Kari Briski 在她的 [GTC 聚光灯演讲](https://www.nvidia.com/en-us/on-demand/session/gtcdc26-dc61079/)中说道。该公司将此称为长期工作，开发人员使用 AI 编程智能体为复杂的业务应用程序编写、审查和修改代码，单个会话可以持续几天甚至几周。

> “智能体现在可以工作数天，很快甚至能工作数周。” —— Kari Briski，英伟达开源模型与软件副总裁。

但是，随着上下文窗口的增长，处理新 prompt 的时间以及重新读取现有文件和对话历史的 Token 成本也在增加。这就是为什么长期工作目前严重依赖编程框架和智能体架构来抵消模型相关问题，例如上下文漂移、复合错误以及作弊或[奖励造假](https://alignment.anthropic.com/2026/reward-seeker/)。

Briski 表示，Nemotron 4 可以通过仔细选择给定时刻哪些积累的上下文重要并仅召回这些内容，将计算需求减少高达 90%。这要归功于英伟达在这些模型中使用了[稀疏注意力 Transformer 技术](https://developer.nvidia.com/blog/co-designing-sparse-attention-for-efficient-long-context-inference/)。

英伟达应用深度学习研究副总裁 Bryan Catanzaro [在 X 上呼应](https://x.com/ctnzr/status/2127787937102450847) Nemotron 4 “聪明得多，快得多”。

该公司尚未发布任何技术报告，但 Briski 在 GTC 演讲中分享了基准测试和模型规格，让我们对期望有了更多了解。

与 Nemotron 3 Ultra Base 相比，Nemotron 4 Super Base 在 MMLU-Pro 和 Math-500 等基准测试中以相似的智能得分生成 Token 的速度快了五倍。

Nemotron 4 Ultra 专为规划和高级推理而构建，总参数达到 2 万亿，在计算过程中活跃参数约为 1000 亿，Briski 分享道。这意味着它可以在大约八个英伟达 Blackwell Ultra B300 GPU 上运行。

同时，Nemotron 4 Super 拥有 4220 亿总参数，其中 240 亿处于活跃状态。它完美适配单张 B300，Super 模型预计将于 2027 年第一季度推出。最后，还有一个较小的 [Lightning](https://thenewstack.io/nvidia-nemotron-lightning-switchyard/) 变体，专为常规任务设计，参数量为 1000 亿，活跃参数约为 50 亿。该模型可以在单个 H100 GPU 上运行。

## 由 NVIDIA 的全球 AI 联盟驱动

2026 年 3 月，英伟达在圣何塞麦克恩利会议中心的另一场 GTC 活动中宣布成立 [Nemotron 联盟](http://nvidianews.nvidia.com/news/nvidia-launches-nemotron-coalition-of-leading-global-ai-labs-to-advance-open-frontier-models)。这是一个用于开源权重 AI 开发的多实验室合作组织，Black Forest Labs、Cursor、LangChain、Mistral AI、Perplexity、Reflection AI、Sarvam 和 Thinking Machines Lab 作为创始成员。当时，英伟达表示该联盟的第一个项目将是与 Mistral AI 共同开发的开源基础模型。

根据周二的新闻稿，Nemotron 联盟深度参与了该模型系列的开发。Baseten、H Company、Mistral、NAVER、Nous Research 和 Perplexity 都在为 Nemotron 4 的开发贡献数据集、智能体追踪和训练环境。

虽然吞吐量的说法令人印象深刻，但联盟对该项目的贡献同样意义重大。在运行生产环境中运行编程智能体公司的追踪数据上训练的模型，很可能更有机会处理英伟达试图解决的长时间运行会话。

具体的许可证条款尚未公布，但英伟达已确认 Nemotron 4 模型系列将具有开放权重。还值得注意的是，2026 年 6 月，英伟达在 [OpenMDW 1.1 许可证](https://huggingface.co/nvidia/NVIDIA-Nemotron-3-Ultra-550B-A55B-BF16)下发布了上一代 Nemotron 3 Ultra 模型。