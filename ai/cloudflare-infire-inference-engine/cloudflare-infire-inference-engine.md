<!--
title: 跟上时代的代价
cover: https://cdn.thenewstack.io/media/2026/12/64053c31-masantocreative-9dmlprjnopc-unsplash-1024x603.png
summary: Cloudflare宣布将其自研的AI推理引擎Infire开源，并停止在生产环境中使用它。此举是因为跟进日新月异的AI模型架构消耗了大量工程资源，也反映出在智能体时代，企业权衡自研基础设施与聚焦核心业务的现实考量。
-->

Cloudflare宣布将其自研的AI推理引擎Infire开源，并停止在生产环境中使用它。此举是因为跟进日新月异的AI模型架构消耗了大量工程资源，也反映出在智能体时代，企业权衡自研基础设施与聚焦核心业务的现实考量。

> 译自：[The cost of keeping up](https://thenewstack.io/cloudflare-infire-inference-engine/)
> 
> 作者：Paul Sawers


当 Cloudflare 在 2025 年 8 月[透露](https://blog.cloudflare.com/cloudflares-most-efficient-ai-inference-engine/)其开发了自己的 AI 推理引擎 Infire 时，该公司旨在克服现有引擎（[如 vLLM](https://thenewstack.io/introduction-to-vllm-a-high-performance-a-serving-engine/)）的局限性，并更好地利用其全球边缘网络中的 GPU。

大约 15 个月后，Cloudflare 透露其正在将 Infire 开源，并且不打算在新的模型部署中使用它，理由是跟上快速演进的 AI 模型架构需要消耗大量的工程资源。

在周五发布的一篇[博客文章](https://blog.cloudflare.com/open-sourcing-infire/)中，Cloudflare 的系统工程师 [Sven Sauleau](https://sauleau.com/) 表示，该项目的大部分价值在于公司一路走来获得的的技术专长。

“当我们开始开发 Infire 时，我们对 GPU 和推理内部机制的经验有限，”Sauleau 写道。“构建它让我们对推理技术栈有了更深入的理解。”

> “当我们开始开发 Infire 时，我们对 GPU 和推理内部机制的经验有限。”

## 跟上时代的代价

简单回顾一下，推理引擎是负责在底层硬件上执行训练好的 AI 模型的软件。对于大语言模型（LLM）而言，这涉及将模型权重加载到 GPU 内存中、处理输入 Token、管理内存并调度并发请求以及生成输出 Token。引擎执行这些任务的效率决定了服务特定请求量所需的计算能力。

像 OpenAI 和 Anthropic 这样处于前沿的 AI 实验室有奢侈的条件与自己的模型同步开发推理基础设施，[OpenAI 甚至设计了自己的推理芯片](https://thenewstack.io/openai-jalapeno-inference-chip/)，而 Anthropic 最近也透露了建立[自己的芯片设计团队](https://www.reuters.com/business/anthropic-build-in-house-chip-design-team-claude-hire-engineers-2026-08-05/)的计划。

提供第三方模型即服务的公司必须适应各种架构，每种架构可能具有不同的计算和内存需求。Sauleau 以 Moonshot AI 最近发布的 [Kimi K3.1 Pro](https://huggingface.co/moonshotai/Kimi-K3.1-Pro) 为例，说明了模型代际之间可以发生多大的变化。

“与 Kimi K2.5 相比，它的参数量从 1T 增长到 2.8T，改变了注意力架构，并对权重和激活使用了不同的数据类型，”Sauleau 写道。

Cloudflare 之前一直在 Workers AI 中使用 vLLM，这是一个允许开发者通过 API 在 Cloudflare 基础设施上运行 AI 模型的服务。然而，在其[最初的 Infire 公告](https://blog.cloudflare.com/cloudflares-most-efficient-ai-inference-engine/)中，该公司认为 vLLM 更适合运行专用 AI 工作负载的集中式数据中心，并指出了工作负载波动、分布式基础设施以及在其他服务旁边安全运行推理所带来的挑战。

Infire 使用 Rust 编写，最初在 Workers AI 上为 Meta 的 [Llama 3.1 8B 模型](https://huggingface.co/meta-llama/Llama-3.1-8B)提供支持。随后，Cloudflare 将支持范围扩大到更大的模型，包括 Moonshot AI 的 [Kimi K2.7 Code](https://www.kimi.ai/resources/kimi-k2-7-code)。在 Cloudflare 使用配备八个 Nvidia H200 GPU 的服务器进行的基准测试中，在更高的并发级别下，Infire 的预填充吞吐量比 [SGLang](https://github.com/sgl-project/sglang) 0.5.18 高出多达 44%，解码吞吐量高出 14%。

然而，适应连续发布的模型占用了 Cloudflare 希望投入到其他研究中的工程时间。即使有智能体协助开发，工程师仍然必须审查、测试和监督这些更改。

> “如今，Infire 在支持较新模型和推理服务功能方面，已经落后于其他流行的推理引擎一代。”

“如今，Infire 在支持较新模型和推理服务功能方面，已经落后于其他流行的推理引擎一代，”Sauleau 指出。“但它作为研究项目达到了目的：我们了解了定制引擎能做什么。”

展望未来，Sauleau 表示 Cloudflare 打算在现有的开源推理引擎上进行构建，并在可能的情况下为这些项目贡献改进。

“在推理基础设施领域，事情已经发生了根本性的变化；新的模型、服务技术或不同的架构会定期发布，”Sauleau 写道。“像 SGLang 和 vLLM 这样的项目拥有庞大的贡献者社区。”

## 自建还是借力？

Cloudflare 并不是唯一一家重新评估维护自己的推理引擎的价值的公司。[去年 12 月](https://huggingface.co/docs/inference-endpoints/engines/tgi)，Hugging Face 将其文本生成推理（TGI）引擎置于维护模式，随后在 3 月将其 GitHub 仓库[归档](https://github.com/huggingface/text-generation-inference)。

在解释其决定时，Hugging Face 强调了 TGI 在将 Transformers 库中的模型架构引入优化推理引擎方面所起的开拓作用。

“这种方法现在已被下游推理引擎采用，我们为此做出贡献并建议今后使用，”Hugging Face [指出](https://huggingface.co/docs/text-generation-inference/en/index)，并提到了 vLLM 和 SGLang 等引擎。

与此同时，其他人仍在继续投资自己的引擎。今年 10 月，中国 AI 实验室[深度求索开源了 DeepInfer](https://thenewstack.io/deepseek-deepinfer-huawei-nvidia/)，这是支撑其商业 API 的推理引擎。开发自己的模型使深度求索能够更好地控制其推理软件需要适应的架构。

> “更便宜的推理显然很重要，但从 GPU 中榨取更多的 Token 并不总能改善人们对智能体的体验。”

Cloudflare 还对在智能体 AI 时代优化推理性能的相对价值提出了质疑。由于智能体在返回结果之前通常会进行多次模型和工具调用，因此 Token 生成速度的整体提升可能对整体用户体验产生有限的影响。

“更便宜的推理显然很重要，但从 GPU 中榨取更多的 Token 并不总能改善人们对智能体的体验，”Sauleau 写道。

对于 Cloudflare 而言，根据 Apache 2.0 许可证将 Infire 作为[参考实现](https://github.com/cloudflareresearch/infire)发布，而不是作为生产就绪的推理引擎，允许其他人在此研究的基础上进行构建，同时该公司可以将工程精力重定向到 AI 基础设施的其他方面。

“保持 Infire 与新模型同步占用了试验新想法的时间，”Sauleau 写道。