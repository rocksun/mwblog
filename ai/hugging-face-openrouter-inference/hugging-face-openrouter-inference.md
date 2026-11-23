<!--
title: “合作胜过竞争”：Hugging Face将模型推理流量交由OpenRouter处理
cover: https://cdn.thenewstack.io/media/2026/11/ba6a4f2b-aditya-sahu-lfqxdzlp-gm-unsplash-1024x724.jpg
summary: Hugging Face与OpenRouter宣布建立合作伙伴关系，通过整合OpenRouter的基础设施，为开发者提供更快速、更可靠的开源AI模型推理服务，实现流量智能路由与故障自动转移。
-->

Hugging Face与OpenRouter宣布建立合作伙伴关系，通过整合OpenRouter的基础设施，为开发者提供更快速、更可靠的开源AI模型推理服务，实现流量智能路由与故障自动转移。

> 译自：[Stripe, Nvidia and the bigger picture](https://thenewstack.io/hugging-face-openrouter-inference/)
> 
> 作者：Paul Sawers

Hugging Face 与 OpenRouter 宣布建立合作伙伴关系，承诺为开发者让 AI 模型推理变得更快、更可靠。

这两家公司于周一宣布了这一合作，Hugging Face 将使用 OpenRouter 的基础设施，根据定价、性能和可靠性将大语言模型请求路由到第三方提供商。

此前，Hugging Face 使用的是自己的路由系统（作为其 [2025年1月推出的推理提供商服务](https://huggingface.co/blog/inference-providers)的一部分），用于连接开发者和运行 AI 模型的公司。该服务最初发布时包含四个提供商：[Fal](https://fal.ai/)、[Replicate](https://replicate.com/)、[SambaNova](https://sambanova.ai/) 和 [Together AI](https://www.together.ai/)。该系统会选择一个提供商来处理每个请求，但如果该提供商遇到问题，请求就会失败。

现在有了 OpenRouter 的加入，请求可以自动传递给另一个提供商，这意味着开发者将遇到更少的失败请求。

Hugging Face 联合创始人兼 CEO [Clément Delangue](https://www.linkedin.com/in/clementdelangue/) 认为，这次合作是 AI 公司之间的合作如何让开发者更容易访问开放权重模型的一个例子，每家公司都专注于自身的优势。

> “太多人将 AI 视为一场零和博弈。开源通过做相反的事情正在赢得胜利：合作大于竞争！”

“太多人将 AI 视为一场零和博弈，”Delangue [在领英上写道](https://lnkd.in/p/e6v8cTpG)。“开源通过做相反的事情正在赢得胜利：合作大于竞争！”

他补充说：“Hugging Face 负责存储和协作。OpenRouter 负责推理。”

## Stripe、Nvidia 与宏观大局

此次宣布合作的不到一周前，[Stripe刚刚完成了对 OpenRouter 的收购](https://x.com/stripe/status/2120240651778355306)，这笔交易最初于 [8月宣布](https://thenewstack.io/stripe-acquires-openrouter-tokens/)，据报道价值超过 70 亿美元。

就 Hugging Face 而言，它也正在被 [AI 芯片巨头 Nvidia 以近 130 亿美元的价格收购](https://thenewstack.io/nvidia-acquires-hugging-face/)。然而，Nvidia 目前正陷入一场[丑闻](https://en.wikipedia.org/wiki/Jensen_Huang_spying_scandal)，涉及其前 CEO Jensen Huang，[他于上周在争议中辞职](https://nvidianews.nvidia.com/news/nvidia-announces-ceo-transition)。

无论如何，OpenRouter 的集成已经上线，初期涵盖来自 38 个 AI 实验室的 160 个模型。对于 Hugging Face 而言，此项安排意味着它可以为开发者提供对这些模型的更可靠访问，而无需维护自己的路由系统。

在实际操作中，这意味着用户可以继续在 Hugging Face 的模型页面上与 AI 模型直接对话，而新的界面功能则让他们能够按价格、速度和正常运行时间比较提供商，并检查性能指标以帮助他们选择提供商。

![Hugging Face model page showing the inference interface](https://cdn.thenewstack.io/media/2026/11/680efe1f-gif3-inferenceidget.gif)

*显示推理界面的 Hugging Face 模型页面*

这种集成也可以反向运作。OpenRouter 用户现在可以将其 AI 模型请求的记录发送到 [Hugging Face 存储桶](https://openrouter.ai/docs/guides/features/broadcast/hugging-face)，在那里他们可以检查提示词和响应、构建评估数据集并为微调准备模型。

从宏观角度来看，OpenRouter 获得了直达 Hugging Face 庞大开发者社区的直接途径，这可能会为其新主人 Stripe 带来更多的推理流量和收入。

展望未来，Hugging Face 表示计划让开发者将其 OpenRouter 账户直接连接到 Hugging Face，同时将集成扩展到涵盖更多 AI 任务。它尚未为这两项进展提供时间表。

在宣布合作的博客文章中，OpenRouter 的产品营销总监 [Sasha Blumenfeld](https://www.linkedin.com/in/alexandrablumenfeld/) 表示，此次合作建立在公司最初的使命之上，即简化对 AI 模型的访问。

> “我们构建 OpenRouter 的目的是让开发者通过一个 API 访问许多模型和提供商，为每项任务使用最佳模型，并指望它能做出响应。”

Blumenfeld [写道](https://openrouter.ai/blog/announcements/hugging-face-inference-providers/)：“我们构建 OpenRouter 的目的是让开发者通过一个 API 访问许多模型和提供商，为每项任务使用最佳模型，并指望它能做出响应。从今天开始，这延伸到了所有在 Hugging Face 上构建应用的开发者。”

## OpenRouter 如何选择提供商

此次集成建立在 [OpenRouter 于 10 月宣布](https://openrouter.ai/blog/announcements/how-we-rebuilt-provider-routing/)的近期路由重构基础之上，该重构改变了其基础设施用于确定推理请求发送位置的标准。

该系统不再主要依赖公布的价格，而是持续监控提供商的实际性能，在选择将每个请求发送到哪里之前权衡响应时间、成本和可用性。如果某个提供商变得过载或停止响应，OpenRouter 可以将流量转移到其他地方，并使用另一个提供商自动重试失败的请求。

![Routing options and automatic provider selection](https://cdn.thenewstack.io/media/2026/11/da670303-routing-dark-gif2.gif)

展示*路由选项和自动提供商选择*的概念演示

OpenRouter 表示，在其中一项测试中，这些更改使容量相关的错误减少了 46%，缩短了生成第一个 Token 的等待时间 16.9%，并将 Token 生成速度提高了 16.3%。然而，这是有代价的：每个请求的平均价格上涨了 6%，尽管这些数据具体与 OpenRouter 在 10 月份的路由重构有关。

快进到今天，使用 Hugging Face 的开发者现在可以选择优先考虑更低的成本还是更快的响应，或者交由 OpenRouter 来决定。该界面还显示了可用于运行每个模型的公司，以及它们各自的价格、速度和最近的可用性，允许开发者在发出请求之前比较他们的选项。

![Provider comparison showing pricing, speed and uptime](https://cdn.thenewstack.io/media/2026/11/8de55b96-providers-tab-dark-1024x777.png)

*显示定价、速度和正常运行时间的提供商比较*

开发者还可以在其账户设置中禁用单独的提供商，从而防止请求被发送给这些公司。组织可以在向其计费的所有请求中应用相同的限制。

![Enable or disable inference providers in Hugging Face.](https://cdn.thenewstack.io/media/2026/11/5f9ab9c4-providers-tab2-1024x550.png)

*在 Hugging Face 中启用或禁用推理提供商。*

这里有一个值得注意的问题：开发者不能再通过 Hugging Face 使用他们自己的第三方提供商 API 密钥来发送大语言模型请求。这些请求现在必须通过 Hugging Face 计费，尽管开发者仍然可以选择特定的提供商。

Hugging Face 表示，它将继续收取底层提供商的价格，而不增加加价。

值得注意的是，目前的集成仅适用于大语言模型。图像、视频和音频生成继续使用 Hugging Face 现有的基础设施。

## 开放权重的崛起

这一切的背景，当然是开放权重模型作为万亿美元前沿 AI 实验室产品的更具成本效益的替代品而迅速崛起。

早在 9 月份，*The New Stack* 就[报道](https://thenewstack.io/openrouter-us-region-routing/)称，在 8 月份，开放权重模型占 OpenRouter 美国 Token 消耗量的 60%，其中中国开发的模型占据了大部分流量。

同月，另一个里程碑出现了：[开放权重模型首次处理了](https://thenewstack.io/open-weight-anthropic-spend/) Vercel 的 AI 网关上的大部分 Token，在 8 月份占 56%，而 2025 年 12 月仅为 7%。然而，它们仅占估计支出的 14%，而仅 Anthropic 一家就占了 64%。

这种趋势也一直在延续。根据 [OpenRouter 10 月份的分析](https://openrouter.ai/blog/insights/open-weight-vs-closed-weight-models/)，截至 9 月底，开放权重模型占其 50 个最常用模型处理的 Token 的 71.7%，高于一年前的 26.8%。在此期间，开放权重模型的每周 Token 消费量增长了六十多倍。

Vercel 的 [10 月份 AI 网关报告](https://vercel.com/blog/ai-gateway-production-index-october-2026)描绘了类似的情况，开放权重模型在 9 月份占 Token 的 71.5%。它们在估计支出中的份额也上升到了 23%，尽管专有模型继续占据通过该平台流动的资金的大部分。

> “最好的开放权重模型在最难的基准测试中仍然落后于最好的专有模型。对于许多工作负载而言，这种权衡是值得的。”

在周一宣布与 OpenRouter 建立合作伙伴关系的[博客文章中](https://huggingface.co/blog/openrouter)，Hugging Face 争辩说，开发者并不总是需要能力最强的 AI 模型，特别是当更便宜的替代品可以充分处理他们的任务时。它指出，开放权重模型的平均成本大约是专有替代品的四分之一。

该公司写道：“最好的开放权重模型在最难的基准测试中仍然落后于最好的专有模型。对于许多工作负载而言，这种权衡是值得的。”

对于 Hugging Face 和 OpenRouter 而言，对开放权重模型的不断增长的需求创造了一个捕捉更多该需求的机会，开发者能够根据成本和性能在竞争提供商之间进行选择。