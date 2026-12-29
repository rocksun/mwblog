<!--
title: 编程性能的重大飞跃：Meta Muse Glimmer 1.5让本地运行Claude级模型成为现实
cover: https://cdn.thenewstack.io/media/2026/12/e01107de-muse_glimmer_1.5_blogheader-1024x576.png
summary: Meta发布全新开源30B大模型Muse Glimmer 1.5，其编程与智能体性能实现跨越式提升，在多项基准测试中比肩Claude Haiku 5.5与GPT-6 Luna。该模型采用Apache 2.0协议开源，支持在单张消费级GPU或32GB内存的Mac上高效本地运行，并带来百万级上下文窗口与极高的推理速度。
-->

Meta发布全新开源30B大模型Muse Glimmer 1.5，其编程与智能体性能实现跨越式提升，在多项基准测试中比肩Claude Haiku 5.5与GPT-6 Luna。该模型采用Apache 2.0协议开源，支持在单张消费级GPU或32GB内存的Mac上高效本地运行，并带来百万级上下文窗口与极高的推理速度。

> 译自：[A leap in coding performance](https://thenewstack.io/meta-muse-glimmer-1-5-local/)
> 
> 作者：Frederic Lardinois

周五，Meta 推出了 [Muse Glimmer 1.5](https://research.meta.ai/blog/muse-glimmer-1-5)，这是一款全新的 30B 密集型开源权重模型。它不仅轻松超越了同类别的近期中国模型，而且体积足够小，可以在单张高端消费级 GPU（如 RTX 4090）或 32GB 的 M4 和 M5 Mac 上运行。

不过，可能更引人注目的是，它的编程性能——至少在标准基准测试中——已经能够与 Claude Haiku 5.5 和 OpenAI 的 GPT-6 Luna 等模型相媲美。

与其前身一样，Glimmer 1.5 采用宽松的 Apache 2.0 许可证发布。开发者可以从 [Hugging Face](https://huggingface.co/meta-models?utm_source=chatgpt.com) 和 [Meta 的开发者门户](https://dev.meta.ai/)下载该模型的全精度版本以及两个 4-bit 量化版本。该模型原生支持多模态，能够处理图像和视频输入。

Meta 表示，这款新模型“在配备单张消费级 GPU 的 Mac 或 PC 上实现了同类最佳的智能体和编程性能”。在 Meta 提供的基准测试中，Glimmer 1.5 在 xhigh（超高）推理设置下，在几乎所有基准测试中都轻松击败了 Qwen4-35B-A3B 以及 Thinking Machines 推出的开源 26.4B 模型 Inkling 2 Mini。

## 编程性能的重大飞跃

这也是对四个月前发布的 Muse Glimmer 1.0 的巨大升级。

例如，Glimmer 1.0 在 DeepSWE 1.1 基准测试中的得分仅为令人遗憾的 4.4，而新模型的得分现在达到了 74.1。相比之下，Qwen4-35B-A3B 在这里的得分为 63.0，Inkling 2 Mini 为 48.2。在 FrontierCode-AA 2.0 上，Glimmer 1.5 的得分为 26.2，而 Glimmer 1.0 仅为 1.3。

值得一提的是，Meta 测试 Glimmer 1.0 时使用的是高（high）推理设置，而 Glimmer 1.5 使用的是超高（xhigh）设置。

![](https://cdn.thenewstack.io/media/2026/12/82e5d365-artificial-analysis-intelligence-index-vs.-output-tokens-1024x608.png)

AA 指数 vs. 输出 Token 数。图片来源：Meta。

在 [Artificial Analysis 的智能指数](https://artificialanalysis.ai/models?utm_source=chatgpt.com)上，Glimmer 1.5（在 xhigh 设置下）得分为 34，高于 Glimmer 1.0 的 6 分。这使其与亚马逊体量大得多的 Ergo 模型（38 分）和 Mistral 5 Flash（最大推理下 40 分）相差不远，并且与 Mistral 5 Nano（36 分）和 Claude Haiku 5.5（37 分，两者均在最大推理下）不相上下。

这里可能更有趣的是，Glimmer 1.5 完成 Artificial Analysis 基准测试套件大约使用了 8900 万个输出 Token，而 Qwen4-35B-A3B 约为 1.75 亿个，亚马逊的 Ergo 约为 1.72 亿个。

## Glimmer 对比 Claude Haiku

在 Terminal-Bench 4.1 上，Glimmer 1.5 实际上击败了 Claude Haiku 5.5（34.9 对 33.3）和 OpenAI 的 GPT-6 Luna（12.6），尽管这两个对比模型都处于其最高的推理设置下。

在 FrontierCode-AA 2.0 上，它也险胜 Luna（26.2 对 25.2），不过 Haiku 5.5 在这里仍保持着 34.9 的舒适领先优势。相比之下，OpenAI 最新的旗舰模型 GPT-6.3 Astra 在最大推理下的 Terminal-Bench 得分为 66.2，FrontierCode 得分为 48.4。

虽然 Meta 没有包含其参数量达 8160 亿（其中 420 亿激活参数）的 Muse Spark Open 模型的单独基准测试数据，但该模型在 AA 智能指数上仅得 25 分。在 Terminal-Bench 4.1 上，它仅得 8.1 分，而在 FrontierCode-AA 2.0 上得分为 7.6 分（两者均在 xhigh 推理下）。

![](https://cdn.thenewstack.io/media/2026/12/3de2bc4b-eval-table-913x1024.png)

Meta Muse Glimmer 1.5 基准测试。图片来源：Meta。

对于一个可以在本地运行的开源模型来说，能够与 Claude Haiku 5.5 和 GPT-6 Luna 这样的模型相抗衡，这绝对是一项巨大的成就。

## 在本地运行 Muse Glimmer 1.5

该模型发布时带有两个用于本地运行的量化检查点（INT4 和 NVFP4）。为了在该本地硬件上高效运行模型，Meta 还为 Apple Silicon、Nvidia 和 AMD GPU 推出了一个新的推理引擎（被称为 muse-inference）。

![](https://cdn.thenewstack.io/media/2026/12/337a3862-support-for-4-bit-quantized-deployment-1024x641.png)

Muse Glimmer 1.5 的运行位置。图片来源：Meta。

对于 Apple M5 Max 机器，Meta 预计该模型的推理速度约为每秒 50 个 Token。在 Nvidia RTX 5090 上，这个数字上升到大约每秒 250 个 Token。Meta 表示，即使输入达到 128,000 个 Token，该模型仍然能够在 5090 上保持每秒 160 到 180 个 Token 的生成速度。

为了实现这些速度，Meta 还发布了一组用于投机解码的小型 DFlash-2 草稿模型。这些较小的模型本质上预测接下来的几个 Token，然后较大的模型可以并行验证这些 Token。

这里可能最令人印象深刻的是，由于一些额外的优化（包括 4-bit 量化的 KV 缓存），Glimmer 1.5 能够在只有 32GB 内存的机器上处理一百万个 Token 的上下文窗口。

即使在拥有 24GB 内存的 RTX 4090 上，该模型仍然可以处理 512,000 个 Token 的上下文，或者如果你将视觉编码器卸载到 CPU 上，则可以处理完整的一百万个 Token。

Meta 表示，只需运行三条命令就可以开始使用新模型和推理引擎。

![](https://cdn.thenewstack.io/media/2026/12/db79c535-screenshot-2026-12-18-at-11.56.35-am-1024x214.png)

Muse Glimmer 1.5 终端命令。图片来源：Meta。

安装完成后，muse-inference 会启动一个本地 HTTP 服务器，开发者可以将他们现有的 AI 应用程序指向该服务器。它支持工具调用和多会话。

开发者还可以在 llama.cpp 和 ExecuTorch 中使用 Glimmer 1.5，使用 vLLM 和 SGLang 提供服务，并通过 TorchTitan 对其进行微调。

鉴于最近围绕 AI 安全性和开源权重模型的讨论，Meta 还指出：“美国的开源 AI 可以通过降低准入门槛、让开发者对部署拥有更多控制权以及对他们构建的模型进行更广泛的审查，来帮助企业家构建下一代企业。”

该公司表示，新模型经过后训练以“满足严格的安全标准”，并根据其[Meta 超智能扩展框架](https://research.meta.ai/blog/developing-capable-models-responsibly)进行了评估。