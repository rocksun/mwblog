
<!--
title: 现已可在MacBook Air上运行
cover: https://cdn.thenewstack.io/media/2026/08/fbe505a6-joshua-woroniecki-lzh3hptjz9c-unsplash-1024x685.jpg
summary: Fermion Research推出了Neutrino-2，这是一款将264亿参数的推理模型压缩至4.8GB的版本。它在保持98.8%基准性能的同时，成功实现了在无风扇MacBook Air上的高效本地运行，并推出了配套的开源智能体接口Collider。
-->

Fermion Research推出了Neutrino-2，这是一款将264亿参数的推理模型压缩至4.8GB的版本。它在保持98.8%基准性能的同时，成功实现了在无风扇MacBook Air上的高效本地运行，并推出了配套的开源智能体接口Collider。

> 译自：[it now runs on a MacBook Air](https://thenewstack.io/fermion-neutrino-2-local/)
> 
> 作者：Amanda Caswell

![Open Macbook glowing with vivid blue, pink, purple and orange light against a dark background.](https://cdn.thenewstack.io/media/2026/08/fbe505a6-joshua-woroniecki-lzh3hptjz9c-unsplash-1024x685.jpg)

**周三，Fermion Research 发布了 Neutrino-2。** 该公司称，这是 Thinking Machines Lab 264亿参数推理模型 Inkling-2-Mini 的压缩版本，它将模型体积从 19.5GB 降至 4.8GB，同时在九个基准测试中保留了其平均分数的 98.8%。

> Neutrino-2 生成结构化输出的速度高达每秒 102.1 个 Token，而在数学问题上的平均速度为每秒 80.5 个 Token.

在配备 16GB 统一内存的无风扇 M5 MacBook Air 上进行的测试表明，[Neutrino-2](https://www.fermionresearch.com/research/neutrino-2/) 生成结构化输出的速度高达每秒 102.1 个 Token，而在数学问题上的平均速度为每秒 80.5 个 Token.

由于 Inkling-2-Mini 的[循环架构](https://thenewstack.io/zai-glm54-loop-transformer/)，这使量化变得复杂。该模型每个 Token 重复使用其 Transformer 层子集三次，这使得量化误差会在连续传递过程中累积。

据该公司称，现有的[社区量化](https://thenewstack.io/nvidia-nemotron-bolt-laptop/)在网络的很大一部分中保留了 4 位和 8 位精度。这导致检查点大小在 7GB 到 9GB 之间；然而，该公司透露的关于将其降至 4.8GB 同时仍保留首要循环的量化方案细节很少。
  
在涉及九个基准测试的数千个提示（确切地说是 11,689 个）的对决评估中，Fermion 的模型平均得分为 86.97%。与 Inkling-2-Mini 的 88.01% 相比，这是一个相当显著的差异。

## GPQA 下降七个百分点

此外，量化模型在三个基准测试中得分更高。其中包括 HumanEval+ 和伯克利函数调用排行榜（BFCL），尽管它在 HumanEval+ 上的领先优势仅多解决了一个问题。可以说是，最大的退步在 GPQA Diamond 上，其精度下降了近 7 个百分点，从 85.61% 降至 78.79%。

Fermion 的模型在 M5 MacBook Air 上实现了每秒 44.4 个 Token 的基准解码吞吐量，并且在允许推测解码的情况下，结构化输出的吞吐量增加到每秒 102.1 个 Token。

> 为了加速推理，Fermion 训练了一个 131MB 的推测解码头，它基于 Neutrino-2 自身生成的超过 1.65 亿个 Token 的推理轨迹、数学问题、代码编辑和工具调用。

为了加速推理，Fermion 训练了一个 131MB 的推测解码头，它基于 Neutrino-2 自身生成的超过 1.65 亿个 Token 的推理轨迹、数学问题、代码编辑和工具调用。利用模型的中间表示，草稿头预测了一系列 Token，Neutrino-2 可以通过自定义的 Metal 4 管道并行验证这些 Token，一次最多可验证 16 个。
  
在整个推理过程中，Neutrino-2 将其权重在内存中保持压缩状态。为此，Fermion 针对 Metal 4、ARM64 NEON 和 CUDA 编写了自定义内核，根据需要将权重直接解压到 SIMD 通道和 GPU 寄存器中。

## 压缩 KV 缓存

在其 131,072 个 Token 的完整上下文长度下，Neutrino-2 消耗了 6.3GB 的内存，其中包括用于 KV 缓存的 850MB，Fermion 使用名为 Fermion-KV 的新算法对其进行了压缩。

> 在 65K Token 的测试中，Fermion 发现从未经压缩的 FP16 缓存切换到 Fermion-KV，预填充吞吐量提高了 85%，解码吞吐量提高了 35%。

在 65K Token 的测试中，Fermion 发现从未经压缩的 FP16 缓存切换到 Fermion-KV，预填充吞吐量提高了 85%，解码吞吐量提高了 35%。

同样值得注意的是，Fermion 发布了一个名为 Collider 的开源智能体接口，它支持自定义 Python 工具和 [Model Context Protocol (MCP) 服务器](https://thenewstack.io/pi-agent-mcp-codemode/)。现有的[编码智能体](https://thenewstack.io/meta-muse-glimmer-1-5-local/)可以通过 Neutrino-2 的 OpenAI 兼容推理服务器进行连接。

然而，Fermion 的评估中缺少诸如 SWE-bench 之类的仓库级基准测试。尽管编码结果涵盖了 HumanEval+ 和 MBPP+ 上的独立编程问题，但其 BFCL 得分仅限于单轮函数调用。

## 百万美元的免费层

Collider 在 Apache 2.0 许可证下可用，而 Neutrino-2 则在 Fermion Community License 1.1 下发布，该许可证允许免费用于个人、教育和研究目的。

甚至是一家完成了 100 万美元种子轮融资的无收入初创公司也需要一个单独的[商业许可证](https://www.fermionresearch.com/deploy)。Fermion 在其公告中未透露定价。

如果公司向 Fermion 注册，并且年收入低于 100 万美元且融资额低于 100 万美元，则可以免费商业使用 Neutrino-2。

这篇文章最初发布于 [The New Stack](https://thenewstack.io)上的[一家初创公司将 26B 推理模型缩小到 4.8GB —— 现已可在 MacBook Air 上运行](https://thenewstack.io/fermion-neutrino-2-local/)。