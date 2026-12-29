<!--
title: Claude与Gemini携手作战效果更佳
cover: https://cdn.thenewstack.io/media/2026/12/0703d08e-getty-images-itaxr436zou-unsplash-1024x576.jpg
summary: Letta最新研究表明，将Claude和Gemini结合组建智能体集群，在长周期工程任务中展现出比单一模型更优异的性能，实现了横向上下文扩展。
-->

Letta最新研究表明，将Claude和Gemini结合组建智能体集群，在长周期工程任务中展现出比单一模型更优异的性能，实现了横向上下文扩展。

> 译自：[Claude and Gemini worked better together](https://thenewstack.io/letta-multi-model-swarm/)
> 
> 作者：Amanda Caswell

在[周三发布的研究中](https://www.letta.com/blog/swarm-harness/)，Letta发现，将Anthropic的Claude Opus 5.5与Google的Gemini 4 Carbon相结合的智能体集群，在六小时内将vLLM解码速度提升了11.5%，相比之下，纯Claude集群为7.7%，纯Gemini集群为7.9%，而单个Opus 5.5智能体仅为3.7%。

这家专注于内存的AI初创公司正在探索跨[并发智能体](https://thenewstack.io/cursor-google-multiplayer-swarm/)分配上下文是否能提高长周期工程任务的性能。

> “许多人认为智能体集群是暴力扩大算力的一种方式。我们认为，集群最好被理解为横向上下文扩展。”

“许多人认为智能体集群是暴力扩大算力的一种方式。我们认为，集群最好被理解为横向上下文扩展，”Letta[在X上的一篇帖子中](https://x.com/Letta_AI/status/2133302534852993458)写道。

## 超越单一上下文窗口

Letta的实验框架为四个工作节点分配了独立的上下文窗口和Git分支，并具备跨智能体消息传递和共享内存库功能。

> 工作节点可以在彼此的发现之上进行构建，而无需继承失败实验的完整历史记录。

工作节点可以在彼此的发现之上进行构建，而无需继承失败实验的完整历史记录。该实现扩展了Letta在2月推出的[上下文库](https://www.letta.com/blog/context-repositories/)。

## 在一个框架中混合模型

每次基准测试运行都使用了一个配备DeepSeek V4.1 Flash的八GPU Nvidia B300节点。智能体可以修改vLLM的源代码，但不能修改模型权重或数值精度。

表现最好的集群由一个Opus 5.5协调员、两个Opus 5.5工作节点和两个Gemini 4 Carbon工作节点组成。Letta重放了SemiAnalysis的[AgentX基准测试](https://inferencex.semianalysis.com/infx/agentx)中的170个请求，以测量解码速度，同时检查相同的输出和延迟回归。

11月，vLLM的创建者在开发[Inferact的Agent V 2.0](https://inferact.ai/news/agent-v-connecting-people-and-agents-for-autonomous-inference)时，报告了结合这两个模型的类似好处。

> 该公司还在探索运行在不同框架中的工作节点。

该公司还在探索运行在不同框架中的工作节点，例如Claude Code和[Google Antigravity](https://thenewstack.io/google-antigravity-orchestration-terms/)，是否可以针对同一任务进行协作。

## 用集群扩展内存

Letta将集群架构应用于内存整合，使用其Letta Dream框架，将历史智能体轨迹的分析分发给多个工作节点。

在[FrontierMemory v1.2](https://www.frontiermemory.com/)上，Letta Dream配合Claude Fable 5.2达到了82.2%，配合Gemini 4 Neon达到了73.3%，配合Opus 5.5达到了66.7%。相比之下，Opus 5.5使用Claude Managed Agents得分为44.4%，两种Opus配置记录的下游任务成本均为0.49美元。

## 集群的经济学

由于每种配置仅进行了一次六小时的运行，且未公开Token消耗或推理成本，因此该研究尚未确定在并发工作节点之间分配相同的推理预算是否会优于单个智能体。