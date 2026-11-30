<!--
title: 过度思考的代价
cover: https://cdn.thenewstack.io/media/2026/11/1381c9a4-vecto-vecto-oysxhuljwhq-unsplash-1024x576.jpg
summary: JetBrains 推出了开源编码模型 Mellum2.1 Instruct，专为代码智能体的日常基础任务设计。相比思考型模型，它减少了约45%的 Token 消耗，在保证速度和效率的同时，避免了简单任务中过度思考带来的延迟与资源浪费。
-->

JetBrains 推出了开源编码模型 Mellum2.1 Instruct，专为代码智能体的日常基础任务设计。相比思考型模型，它减少了约45%的 Token 消耗，在保证速度和效率的同时，避免了简单任务中过度思考带来的延迟与资源浪费。

> 译自：[The cost of overthinking](https://thenewstack.io/jetbrains-mellum2-1-instruct-coding-model/)
> 
> 作者：Paul Sawers

[JetBrains](https://www.jetbrains.com/) 推出了其开源编码模型的一个新变体，旨在处理快速代码编辑、工具调用以及 AI 编码智能体在解决更大问题过程中执行的所有较小任务。

这个名为 [Mellum2.1 Instruct](https://huggingface.co/JetBrains/Mellum2.1-12B-A2.5B-Instruct) 的模型是 JetBrains 自研编码模型阵容中的最新成员。最初的 Mellum [于 2024 年首次亮相](https://blog.jetbrains.com/blog/2024/10/22/introducing-mellum-jetbrains-new-llm-built-for-developers/)，是一个专为 JetBrains IDE 中的低延迟代码补全而构建的专有模型。

今年 6 月，[JetBrains 推出了 Mellum2](https://thenewstack.io/jetbrains-mellum2-open-source-coding-model/)，这是一个功能更全面、拥有 120 亿参数的混合专家（MoE）模型，采用 Apache 2.0 许可证发布，提供推理（Thinking）和非推理（Instruct）两种变体。虽然 Mellum2 经过训练可以处理单独的编码任务和工具调用，但下一次迭代将更具体地关注智能体如何在整个代码库中运行。

这在[上个月发布的 Mellum2.1 Thinking](https://blog.jetbrains.com/ai/2026/10/mellum2-1-gets-to-work-a-fast-open-model-for-coding-agents/) 中得以实现，它保留了与 Mellum2 相同的底层架构，但增加了一个强化学习（RL）阶段，在此阶段中模型学会了浏览代码库、使用 Shell 和文件工具，并进行能够通过隐藏测试的修改。

通过 Mellum2.1 Instruct，JetBrains 现在将同样的库级别训练扩展到了其非推理模型，该模型无需显式思维链即可生成答案。与其 Thinking 兄弟模型一样，该公司使用了 Nvidia 的开源 [NeMo RL](https://docs.nvidia.com/nemo/rl/0.7.0/index.html) 和 [NeMo Megatron-Bridge](https://docs.nvidia.com/nemo/megatron-bridge/latest/) 库，在能够同时运行 10,000 个沙盒的基础设施上对模型进行了训练。

JetBrains 的测试表明，其结果是一个针对速度和 Token 效率进行了微调的更精简的编码模型，能够处理与其 Thinking 同类模型许多相同的智能体任务，同时 Token 消耗量大约减少了一半。

## 过度思考的代价

在周三发布的一篇[博客文章](https://blog.jetbrains.com/ai/2026/11/mellum2-1-instruct-is-out-bringing-faster-answers-for-coding-agents/)中，在 JetBrains 从事 Mellum 模型团队工作的 [Gleb Ingman](https://www.linkedin.com/in/gleb-ingman/) 指出，Mellum2.1 Instruct 是专门为“子智能体、工具循环和聊天”而构建的。

实际而言，这意味着虽然 Mellum2.1 Thinking 更适合诸如诊断单元测试为何失败等调查性任务，但编码智能体的许多日常工作涉及更直接的操作，例如修改几行代码或从代码库中检索信息。正是这类任务促成了 Mellum2.1 Instruct 的开发，它可以独立运行或处理由更强大模型委派给它的任务。

> “每一个额外的思维 Token 都会增加你的等待时间。”

Ingman 写道：“在这些情况下，推理增加了时间和计算资源，却没有提高质量。当模型在本地运行尤为如此——每一个额外的思维 Token 都会增加你的等待时间。”

事实上，在 Thinking 版本发布之后，Ingman 表示 JetBrains 收到了来自在本地运行模型的开发者的许多请求，他们希望有一种更简洁的替代方案，能够处理“中等难度任务”。

在其自己的基准测试中，JetBrains 将 Mellum2.1 Instruct 与之前的 [Mellum2 Instruct 模型](https://huggingface.co/JetBrains/Mellum2-12B-A2.5B-Instruct)、阿里巴巴的 [Qwen3.5 9B](https://huggingface.co/Qwen/Qwen3.5-9B) 以及 [Google 的 Gemma 4 E4B](https://huggingface.co/google/gemma-4-E4B-it) 进行了对比，并且禁用了两个竞争模型的推理功能。这六个基准测试涵盖了智能体编码、多语言代码生成、工具使用、指令遵循和数学问题求解。

Mellum2.1 Instruct 在 SWE-bench Verified 上的得分比其前代产品翻了一番，该基准测试衡量模型解决现实世界软件问题的能力，从 20.2% 跃升至 40.4%。它在 MultiPL-E 代码生成基准测试中也优于所有三个模型，并在评估多步工具使用的 ToolHop 上大致与 Qwen3.5 9B 持平。

![Mellum2.1 Instruct vs Thinking: Benchmark overview](https://cdn.thenewstack.io/media/2026/11/9435507b-benchmarkoverview-1024x768.webp)

*Mellum2.1 Instruct：对比基准性能*

值得注意的是，Qwen3.5 9B 在 SWE-bench Verified 上仍然领先，得分为 49.8%。然而，JetBrains 指出了 Mellum 的 MoE 架构，它在每个 Token 中仅激活其 120 亿参数中的 25 亿个。根据该公司早期的测试，这使得 Mellum2.1 生成 Token 的速度约为 Qwen3.5 9B 针对单个请求的 1.4 倍，在负载下为 1.8 倍。

然而，对于这个特定的版本而言，也许更相关的是 Mellum2.1 Instruct 在 Token 生成方面与它的 Thinking 兄弟模型的对比。在 JetBrains 的智能体编码测试中，新模型每个任务平均生成 5,600 个 Token，而 Thinking 模型为 10,100 个——减少了 45%。

当排除与工具调用相关的 Token 时，这一减幅上升到了 73%。

![Mellum2.1 Instruct vs Thinking: Tokens per task](https://cdn.thenewstack.io/media/2026/11/0acdb4c4-tokensgeneratedpertask-1024x768.webp)

*Mellum2.1 Instruct 与 Thinking：每个任务的 Token*

当然，这其中也有权衡。虽然这两个变体在 SWE-bench Verified 上的表现几乎不相上下，但在借鉴了竞技编程和数学竞赛的基准测试中，差距拉大了。

Ingman 写道：“在困难的算法和数学问题上，例如 LiveCodeBench 和 AIME 中的问题，思考是至关重要的，因此 Mellum2.1 Thinking 仍然是更好的选择。”

> “在困难的算法和数学问题上……思考是至关重要的，因此 Mellum2.1 Thinking 仍然是更好的选择。”

Mellum2.1 Instruct 在 Hugging Face 上以 Apache 2.0 许可证发布，包含用于在内存有限的硬件上本地运行模型的 GGUF 版本。JetBrains 还随该模型发布了多 Token 预测（MTP）头，据该公司称，它可以提前预测多个 Token，从而将生成速度加快最多 1.8 倍。

## 多智能体时代的模型

Mellum2.1 Instruct 的到来正值 JetBrains 越来越将其核心开发者工具聚焦于智能体编排。今年 9 月，该公司[推出了 Air 的改版](https://thenewstack.io/jetbrains-air-agents-ide/)，这是其用于与多个编码智能体协同工作的开发环境。JetBrains 还一直在扩展 Junie 的功能，这是其[去年推出的编码智能体](https://blog.jetbrains.com/junie/2025/01/meet-junie-your-coding-agent-by-jetbrains/)，并重新[强调了本地执行](https://thenewstack.io/jetbrains-junie-local-agent/)。

> 随着开发者将更多工作委派给智能体，而这些智能体又反过来将任务委派给其他智能体，根据手头工作的复杂性使用不同的模型显然有很大的空间。

随着开发者将更多工作委派给智能体，而这些智能体又反过来将任务委派给其他智能体，根据手头工作的复杂性使用不同的模型显然有很大的空间。因此，诸如 Mellum2.1 Instruct 这样 Token 效率更高的模型，可以帮助在此类系统中控制推理成本和延迟。

JetBrains 是否打算在其自身的智能体产品（如 Air 或 Junie）中部署 Mellum2.1 Instruct 仍不得而知。