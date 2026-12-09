<!--
title: 阿里开源Qwen4-35B模型同级智商最高，但极度消耗Token
cover: https://cdn.thenewstack.io/media/2026/12/f326198c-tri-wiranto-xswcikrtzre-unsplash-scaled.png
summary: 阿里巴巴发布了Qwen4系列首款开源模型Qwen4-35B-A3B。测试显示其在同尺寸开源模型中智能表现拔尖，但Token消耗量极大，对计算成本和本地部署带来一定压力。
-->

阿里巴巴发布了Qwen4系列首款开源模型Qwen4-35B-A3B。测试显示其在同尺寸开源模型中智能表现拔尖，但Token消耗量极大，对计算成本和本地部署带来一定压力。

> 译自：[Alibaba's open-weight Qwen4 model is the smartest in its size class, but burns way more tokens](https://thenewstack.io/alibaba-qwen4-open-weights/)
> 
> 作者：Paul Sawers

正如承诺的那样，阿里巴巴推出了 Qwen4 系列中的首个开源模型，专注于赋能智能体处理复杂的专业任务。

现在可通过 [Hugging Face 获取](https://huggingface.co/blog/qwen4) 的 Qwen4-35B-A3B 是一个采用 Apache 2.0 许可证的多模态混合专家（MoE）模型。阿里巴巴称，它能够匹配其体积大得多的 [Qwen3.8-Flash-Next](https://thenewstack.io/qwen38-flash-previews-qwen4/) 模型的性能，并且在量化后可以在单个 GPU 上运行。

该模型可以处理文本、图像和视频，并支持一百万 Token 的上下文窗口。

就在几周前，[阿里巴巴发布了 Qwen4-Max](https://thenewstack.io/qwen4-max-alibaba-open-weights/)（其专有的旗舰模型），并承诺开源 Qwen4 系列中较小模型的权重。

然而，尽管独立测试表明 Qwen4-35B-A3B 在同等规模的开源模型中树立了新的智能基准，但它对 Token 的消耗也非常巨大。

## 超越体量的表现

根据阿里巴巴的数据，Qwen4-35B-A3B 包含约 350 亿个主模型参数，在其处理的每个 Token 中激活 30 亿个，不过 Hugging Face 将后者的数据评估为大约 38 亿个。

与其较大的 Max 兄弟版本一样，该模型结合了专门用于 N-gram 嵌入的额外参数——在此例中约为 200 亿个。再加上用于多 Token 预测（MTP）的另外 2 亿个参数，总体参数量达到了约 570 亿个。

根据[阿里巴巴发布的基准测试结果](https://huggingface.co/Qwen/Qwen4-35B-A3B)，Qwen4-35B-A3B 在一系列评估中匹配或超越了该公司上一代稠密的 [Qwen3.8-27B 模型](https://thenewstack.io/qwen38-27b-local-inference/)，同时在几个基准测试中也超越了体积大得多的 Qwen3.8-Flash-Next。

在评估智能体软件工程能力的 DeepSWE v1.1 上，Qwen4-35B-A3B 得分为 61.8，而 Qwen3.8-Flash-Next 为 58.7，Qwen3.8-27B 为 42.2。在评估智能体业务自动化任务的 AutomationBench-AA 上，新模型的表现也优于这两者。

不过，Qwen3.8-Flash-Next 在其他几个基准测试中保持了优势，包括 Terminal-Bench 4.1 和 FrontierCode-AA 2.0。

![Qwen4-35B-A3B benchmark results](https://cdn.thenewstack.io/media/2026/12/bbcb270e-qwen-frontier-list-benchmarks-1024x499.png)

*Qwen4-35B-A3B 与 Qwen3.8-Flash-Next、Qwen3.8-27B 和 Inkling2 Mini 的对比。*

## 对 Token 的巨大胃口

Artificial Analysis 的独立[测试](https://artificialanalysis.ai/models/qwen4-35b-a3b)为该新模型的能力提供了进一步的证据，当配置为其最高推理设置时，授予 Qwen4-35B-A3B 在其智能指数（Intelligence Index）上 25 分的评分。这使其在 17 个主模型参数在 40 亿到 400 亿之间的受评估开源模型中名列第一，其得分是该组中位数 11 的两倍多。

然而，在 Artificial Analysis 的评估中，该模型生成了约 1.75 亿个输出 Token，比 9590 万的中位数高出约 82%，并且在其同类中被评为冗长程度最高的模型。

在将 Qwen4-35B-A3B 与业内一些领先的专有模型进行比较时，这种高 Token 消耗也很明显。按每个任务计算，它平均生成了 205,000 个输出 Token，其中包括 160,000 个推理 Token。这几乎是阿里巴巴旗舰模型 Qwen4-Max 输出 Token 的两倍，也是[OpenAI 的 GPT-6.2 Astra](https://thenewstack.io/astra-hides-coding-failures/)在最高推理设置下输出 Token 的五倍。

![Output Tokens per Intelligence Index Task](https://cdn.thenewstack.io/media/2026/12/50e89d01-outputtokensperintelligencetask-1024x548.png)

*Qwen4-35B-A3B 每个任务平均使用 205,000 个输出 Token，其中包括 160,000 个推理 Token。*

这种冗长性对在生产环境中部署智能体的开发者来说有着重要影响，因为生成更多 Token 会增加计算成本，并减少给定计算资源所能处理的任务数量。这对于在自己的硬件上运行模型的开发者来说尤其相关，因为他们需要直接承担计算成本。

Qwen4-35B-A3B 已经[通过 Vercel 的 AI Gateway 可用](https://vercel.com/ai-gateway/models/alibaba/qwen4-35b-a3b)，该公司强调了相比早期 Qwen 模型的几个效率改进。

在[一篇博客文章](https://vercel.com/changelog/qwen4-35b-a3b-now-available-on-ai-gateway)中，Vercel 的 [Jerilyn Zheng](https://www.linkedin.com/in/jerilynzheng/) 和 [Zachary Chen](https://www.linkedin.com/in/zypx/) 指出，该模型结合了线性和稀疏注意力机制，减少了与处理大量信息相关的计算和内存开销，他们称这“适合长文档、大型代码库和长时间运行的智能体回话。”

他们还强调了模型推理效率的改进。

“思考过程比早期的 Qwen 模型更简练，因此任务可以用更少的 Token 完成，”他们写道。

这似乎与之前的发现相矛盾，但 Vercel 描述的是相对于早期 Qwen 模型的改进。Artificial Analysis 的数据表明，无论阿里巴巴比前几代取得了什么进展，该新模型在最高推理设置下运行时，相对于其同类产品来说仍然特别冗长。

然而，对于通过 API 访问该模型的开发者来说，阿里巴巴的定价有助于抵消额外的 Token 使用量。每百万输入 Token 0.06 美元，每百万输出 Token 0.36 美元，Qwen4-35B-A3B 在 Artificial Analysis 的评估中平均每个任务成本为 0.55 美元。相比之下，阿里巴巴旗舰 Qwen4-Max 模型的成本为 3.27 美元。

然而，根据 Artificial Analysis 的数据，有些模型在智能指数上得分更高，同时每个任务的成本更低，包括 OpenAI 的 [GPT-6 Luna](https://thenewstack.io/openai-gpt-6-sol-luna-release/) 和[小米的 MiMo-V2.6-Pro](https://thenewstack.io/xiaomi-mimo-vs-6-open-source/)。

凭借每秒 218 Token 的输出速度，Qwen4-35B-A3B 每个任务估计需要 15.7 分钟，与同类模型的中位数保持一致。

![Qwen4-35B-A3B scores 25 on Artificial Analysis's Intelligence Index at $0.55 per task.](https://cdn.thenewstack.io/media/2026/12/57280f90-intelligence-index-vs.-cost-per-task-1024x672.png)

*Qwen4-35B-A3B 在 Artificial Analysis 的智能指数上得分为 25，平均每个任务成本为 0.55 美元。*

## 等待 Qwen4-27B

虽然首款开源 Qwen4 版本的到来兑现了阿里巴巴让该系列较小模型可供下载的承诺，但[社区中的一些人](https://x.com/harshvdev/status/2128722912555507869?a=5IvTS5BSmRURP7InvzM&s=20)[已经在展望](https://x.com/HenryAILab/status/2128763495172784515?a=0nbrx1--OXq3mevw64A&s=20)下一次发布，[Reddit 上的讨论](https://www.reddit.com/r/LocalLLaMA/comments/1ycjqla/qwen427b_might_be_out_soon/)指向了 [Hugging Face 的 Transformers 文档](https://huggingface.co/docs/transformers/main/en/model_doc/qwen4)中对 Qwen4-27B 模型的引用。

当然，这里有先例。阿里巴巴早在 8 月份就发布了 Qwen3.8-27B，为开发者提供了一个具有可调整推理能力、可在其自身硬件上部署的稠密多模态模型。

一个稠密的 27B 模型将为开发者提供 Qwen4-35B-A3B 的 MoE 架构之外的另一种选择，可能需要更少的内存来本地运行。然而，阿里巴巴尚未正式宣布此类模型。