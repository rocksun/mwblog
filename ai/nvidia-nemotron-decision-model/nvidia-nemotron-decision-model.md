<!--
title: 英伟达全新Nemotron决策模型为AI智能体提供双模运行选择
cover: https://cdn.thenewstack.io/media/2025/12/ac9a49ad-img_0477-edit-scaled-1024x576.jpg
summary: 英伟达发布了基于Mistral的开源轻量级决策模型Nemotron 3.5 Decision。该模型具备快慢双模推理能力，专为智能体的路由、安全筛查和任务分发设计，具有高效、低成本和支持企业定制的优势。
-->

英伟达发布了基于Mistral的开源轻量级决策模型Nemotron 3.5 Decision。该模型具备快慢双模推理能力，专为智能体的路由、安全筛查和任务分发设计，具有高效、低成本和支持企业定制的优势。

> 译自：[Routing, security, and triage](https://thenewstack.io/nvidia-nemotron-decision-model/)
> 
> 作者：Frederic Lardinois

英伟达周二推出了 [Nemotron 3.5 Decision](https://build.nvidia.com/nvidia/nemotron-3.5-decision-8b)，这是一个基于 Mistral 的全新开源决策模型，旨在做到体量小（8B）、速度快且准确。

决策模型仍然相当新颖，并且完全跳过了文本生成。开发者只需为其提供一些上下文（例如支持工单或提议的工具调用）、一个问题以及一个简短的可能答案列表，模型就会对其中每一个答案进行评分，通常只需消耗一个或两个 Token。

对于经常在每次运行中进行几十次此类小型调用的智能体来说，这比让完整的 LLM 对每次调用进行推理要快得多，成本也低得多。由于这些分数是概率，应用程序可以将模型不确定的调用传递给更大的模型或人类。

英伟达表示，在 9 月中旬至 10 月下旬期间，决策模型已经占了 [OpenRouter](https://openrouter.ai/rankings/decisions) 上所有请求的 21%。

虽然现在看起来每个人都在[推出决策模型](https://thenewstack.io/decision-models-system-one/)，但英伟达在这里做了一件有趣的事情：为该模型赋予了两种运行模式。一种是“快速”（fast）模式，可以读取一次问题的上下文，然后在同一轮传递中为多个问题提供答案；另一种是“准确”（accurate）模式，每个问题读取一次上下文。这需要更长的时间，但能提供更好的答案。

英伟达企业生成式 AI 软件高级总监 Joey Conway 告诉 *The New Stack*，公司的目标始终是“设法让事情尽可能开源，同时让事情尽可能安全和高效”。

Conway 推荐在延迟至关重要的场景（如网络安全）中使用快速模式。“如果你处于智能体循环内部并且正在考虑工具调用，那么花时间使用更聪明的准确模式可能是值得的，因为在智能体循环内部多花费 10、20 或 100 毫秒不会产生太大影响，”他说。

Nemotron 3.5 Decision 是一个稠密模型，拥有约 85 亿个参数和 128K-token 的上下文窗口。单个请求可以包含多达 512 个问题，每个问题最多有 256 个选项。

Conway 表示，在英伟达的 4 位 [NVFP4](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-NVFP4) 格式下，它需要大约 4 到 6 GB 的内存（[BF16 版本](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-BF16)需要大约 17 GB）。在这个体量下，开发者可以并排运行多个副本来让智能体完成数千个决策，或者像英伟达的 [DGX Spark](https://thenewstack.io/nvidia-dgx-spark-the-new-stack-developers-guide/) 一样在本地台式机上运行它。

与其他大多数 Nemotron 模型一样，英伟达不仅提供模型权重，还提供必要的检查点，供其他人借助 [NVIDIA NeMo AutoModel](https://docs.nvidia.com/nemo/automodel/recipes-e2e-examples/nemotron-3-5-decision) 和 [PyTorch](https://github.com/NVIDIA/model-distillation-finetuning-recipes) 中的开源配方，在他们自己的样本上对模型进行后训练。

DocuSign、Plurai 和 Writer 等公司已经使用基础模型在其数据上进行了后训练，并在某些任务上看到了两位数的准确率提升。

Conway 指出，由于决策模型体量较小，企业和研究人员将更容易根据自身需求对这些模型进行微调。

“因为这是一个体量较小的模型，并且拥有大量开源数据，它使更多的研究人员能够参与进来，并实现更多的迭代，”他说。“因此我认为这是这种方法的另一个令人兴奋的好处。此外，它还为企业提供了更多的控制权和灵活性。它提供了透明度，以便他们能够看到输入模型的数据并了解我们是如何训练它的。”

![](https://cdn.thenewstack.io/media/2026/12/39c02a9b-figure-3-post-training-results-docusign-plurai-writer-1024x576.png)

后训练后的 Nemotron 3.5 Decision。图片来源：英伟达。

## 路由、安全与分类 (Routing, security, and triage)

Conway 表示，这些模型的大部分早期采用都落在三个领域：筛选传入的提示词、将查询路由到正确的开源或闭源模型，以及挑选正确的工具或企业 API 来处理给定的任务。

对于路由，英伟达正在将该模型与 [NeMo Switchyard](https://github.com/NVIDIA-NeMo/Switchyard) 配套使用，这是其用于在开源和闭源模型混合中路由查询的开源库。Conway 说，在此之前，Switchyard 依靠算法、分类器模型或更大的 LLM 来进行这些调用。决策模型（尤其是针对公司最常见的负载进行过后训练的决策模型）可以在几十毫秒内路由查询。ServiceNow 已经在其 Arc 智能体中使用了这种组合。

Conway 说：“我们实际上认为，这将使企业更容易采用闭源和开源并存的范式，因为决策模型可以快速路由查询，从而使最终用户不一定会感觉到延迟。”

他还预计会有更多团队将决策模型用于 RAG 管道中的重新排序，在那里它们有时可以在速度上击败专用的重新排序器。

## 基于 Mistral 构建 (Built on Mistral)

“团队构建的基础模型是 Mistral 模型，”Conway 说。“通过这种方式，我们能够保留融入这些模型中的西方安全标准。”

根据模型卡，英伟达从 [Nemotron-Labs-Diffusion-8B](https://huggingface.co/nvidia/Nemotron-Labs-Diffusion-8B) 开发了 Nemotron 3.5 Decision，这是其在 5 月份发布的一个研究模型，可以在自回归、扩散和自猜测解码（self-speculative decoding）之间切换。模型卡将架构列为带有双向注意力的 [Ministral 3](https://huggingface.co/mistralai/Ministral-3-8B-Instruct-2512-BF16) 稠密 Transformer。

Mistral 是英伟达在 3 月份成立的 [Nemotron 联盟](https://thenewstack.io/nvidia-tier2-nemotron-coalition/)的成员。但 Conway 指出，Mistral（以及该联盟）对决策模型的贡献是非正式的，不过他预计该联盟未来会有更多正式贡献。

他说，大部分训练数据不是合成的就是开源的，模型卡显示训练集有超过 1900 万个样本。准备所有这些数据大约花了三个月时间，部分原因是团队在发布前检查了每个数据集的许可证。

Conway 表示，英伟达将这些开源模型视为“美国工业和网络安全的战略资产”（尽管该模型的基础来自巴黎）。

## 可用性与许可证 (Availability and license)

Nemotron 3.5 Decision 现已在 Hugging Face（提供 [BF16](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-BF16) 和 [NVFP4](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-NVFP4) 版本）和 [build.nvidia.com](https://build.nvidia.com/nvidia/nemotron-3.5-decision-8b) 以及 OpenRouter 和 Blackbox AI 上线。

开发者还可以通过 Amazon SageMaker JumpStart、Google Cloud 和 Microsoft Foundry 部署它，使用 Crusoe、DeepInfra 和 Lambda 等 GPU 云，或者使用 vLLM、SGLang 或 llama.cpp 在本地运行它。

英伟达正在以 [OpenMDW 1.1](https://openmdw.ai/license/1-1/) 发布该模型，这是其用于其他 Nemotron 3.5 模型的同款宽松许可证。它涵盖了权重以及相关的数据、文档和代码，并且对开发者如何处理模型的输出没有任何限制。

## 下一步计划 (What’s next)

Conway 表示，专家混合（MoE）版本短期内可能不会推出，因为该模型已经足够小了。相反，团队正在研究一种不同的架构。

“也许你可以将自回归模型和决策模型合并为一个，”Conway 说。“这样你就可以拥有两种推理模式，就像这种快速而简单的决策模型模式一样，只有一个输出 Token。它可能还可以自己决定是否需要在同一个模型内部进行更长时间的推理。”

英伟达已经在 Nemotron-Labs-Diffusion 上做过类似的事情，它在一个模型中处理三种解码模式。该模型尚未跃升至英伟达的 [Nemotron 4 家族](https://thenewstack.io/nvidia-nemotron-4-models/)，Conway 表示这将在下一步推出。