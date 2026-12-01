<!--
title: 谷歌在 OpenRouter 支出上超越 Anthropic
cover: https://cdn.thenewstack.io/media/2026/11/126ddd24-getty-images-mhz5eewnoms-unsplash-1024x607.jpg
summary: 谷歌在 OpenRouter 上的日均支出首次超越 Anthropic，主要得益于 Gemini 4 系列（如 Neon）在成本和多模型智能体架构上的优势。尽管面临模型快速更迭的挑战，但开发者正通过多模型组合提升效率。
-->

谷歌在 OpenRouter 上的日均支出首次超越 Anthropic，主要得益于 Gemini 4 系列（如 Neon）在成本和多模型智能体架构上的优势。尽管面临模型快速更迭的挑战，但开发者正通过多模型组合提升效率。

> 译自：[Google overtook Anthropic in OpenRouter spend](https://thenewstack.io/google-overtakes-anthropic-openrouter/)
> 
> 作者：Amanda Caswell

**周日，谷歌在 OpenRouter 上的每日支出首次超过了 Anthropic**，这是 2026 年以来的第一次。此前，谷歌发布了一系列 Gemini 模型，这些模型似乎正在改变开发者在各大前沿模型提供商之间分配推理工作负载的方式。

[OpenRouter 周一发布的数据](https://x.com/openrouter/status/2127441848339988867)显示，11 月 29 日，谷歌在平台的支出超越了所有模型开发者。自 10 月以来，谷歌在与 Anthropic 的合并支出中所占份额一直在攀升，随着 Gemini 4 Argon、Carbon、Hydrogen 和 Neon 的发布，这一份额进一步增长。

在此里程碑达成前的一周，OpenRouter 刚刚[报告](https://x.com/openrouter/status/2124925631012209137)称，每周在谷歌模型上的支出已经超过了 OpenAI，并将此归功于 Gemini 4 Neon 和 Carbon 受到的欢迎。

极具竞争力的推理成本、对 Gemini 能力重拾的信心，以及多模型智能体架构的采用，有助于解释谷歌份额增长的原因，特别是对于那些已经围绕 Claude 构建工作负载的开发者而言。

> “长期以来，许多开发者根本没有认真评估 Gemini，因为他们认为它在前沿领域已经不再具备竞争力。”

Foundation Capital 的合伙人 [Jaya Gupta](https://www.linkedin.com/in/jayagupta10/) 告诉 *The New Stack*：“长期以来，许多开发者根本没有认真评估 Gemini，因为他们认为它在前沿领域已经不再具备竞争力。最近的使用情况表明，这种假设正在被重新审视。”

## Neon 的成本低于 Claude

11 月 18 日发布的 Gemini 4 Neon 为工程团队提供了一种替代 Anthropic 前沿模型的方案，在某些编码智能体评估中，其成本大幅降低。

在[由 Artificial Analysis 进行的测试中](https://artificialanalysis.ai/articles/gemini-4-neon-intelligence-gain/)，在谷歌的 Antigravity CLI 中以高推理能力运行的 Neon 在编码智能体指数（Coding Agent Index）上得分为 59，领先于得分为 55 的 Gemini 4 Carbon、得分为 58 的 Claude Opus 5.5 以及 Claude Fable 5.2。

Neon 的平均成本为每任务 6.86 美元，而在最大推理能力下运行于 Claude Code 中的 [Claude Opus 5.5](https://thenewstack.io/claude-opus-5-5-lifecycle/) 为每任务 12.61 美元，高推理能力下的 Claude Fable 5.2 则为 15.47 美元。

成本差异为运行并发智能体的团队提供了评估 Gemini 的财务动力，尽管额外的验证和修正可能会抵消这些节省。

一位在 [ClaudeAI subreddit 上发帖的开发者](https://www.reddit.com/r/ClaudeAI/comments/1y63opq/claude_opus_55_vs_gemini_4_neon_for_coding/)描述了对 14 天智能体记录的分析，其中包括大约 410 次 Neon 轮次、350 次 Opus 轮次，以及涉及模型之间线程内切换的 9 个会话。

这位网名为 rollfaster 的开发者报告称，与 Opus 的每编码轮次 1.57 美元相比，Neon 的速度大约快 30%，平均每编码轮次成本为 0.67 美元。然而，Opus 进行了实质上更多的代码库搜索，检查了更完整的，并运行了更多的构建和测试。

> “我的直觉是 Neon 更具创造力且速度更快，而 Opus 则更加彻底且不会提前退出。”

该开发者写道：“我的直觉是 Neon 更具创造力且速度更快，而 Opus 则更加彻底且不会提前退出。”

这位开发者没有放弃 Neon 在成本和速度上的优势，而是开始尝试提示词钩子，要求在智能体完成任务之前进行更广泛的代码库搜索和验证。

Gupta 告诉 *The New Stack*：“更广泛地说，这是一个提醒，基准测试的作用是有限的。开发者最终信任的是在生产环境以及日常工作负载中真正起作用的东西。模型在基准测试排名中的位置，远不如对质量、可靠性和输出的第一手体验重要。”

## Gemini 在 Claude 工作流中找到了一席之地

谷歌在支出方面的增长，也可能反映了智能体架构的变化，这些变化使得该公司能够在不取代 Anthropic 作为团队主要模型提供商的情况下，捕获推理工作负载。

Gupta 告诉 *The New Stack*：“我确实认为这反映了向多模型和多模态智能体架构的持久转变。随着模型变得更加专业化，开发者越来越愿意将不同的任务路由到不同的系统，而不是在每个工作负载中都依赖单一提供商。”

分析了 Neon 和 Opus 记录的开发者描述了在 pi 智能体工具中使用这两个模型的情况。

该开发者写道：“我们一直使用 Gemini Neon 来启动会话和进行规划，然后切换到 Claude Opus 来进行繁重的编码工作（两者都在同一个工具 pi 中）。”

在开发者的测试中，Opus 捕捉到了 Neon 遗漏的实现问题，包括初始化顺序、键冲突和 UI 标签映射。Neon 在开放式研究、架构和原型设计方面表现更好。

## Gemini 审计 Claude 的输出

其他开发者则在指派 Gemini 来审查 Claude 的实现。在 [ClaudeCode subreddit 的一次讨论中](https://www.reddit.com/r/ClaudeCode/comments/1y86v51/neoncarbon_auditing_claude_and_finding_a_lot_of/)，一位贡献者描述了使用 Neon 和 Carbon 对 Claude Opus 5.5 的工作进行审计。

这位贡献者写道：“我让 Neon/Carbon 广泛审计 Opus 5.5 完成的工作，天哪，它不断地抓出问题并指出其夸大的成果。”

该用户报告在多个项目中发现了差异，包括应用程序开发和虚幻引擎 5（Unreal Engine 5）中的游戏开发。

Gupta 认为，对 Gemini 的兴趣可能会在 Neon 发布之后持续存在，原因有很多，其中包括代码生成之外的能力。

Gupta 告诉 *The New Stack*：“首先，许多开发者都在评论 Gemini 的写作质量，这是模型提供商最难改进和拉开差距的能力之一。其次，诸如使用 Gemini Neon 审计 Claude 输出之类的工作流，为团队在真实世界环境中测试 Gemini 创造了现实的理由。”

Gupta 补充道：“最后，一些开发者重新评估模型提供商的选择，不仅基于技术性能，还基于与他们构建和运营产品方式的契合度。”

## 模型更迭可能会逆转这一趋势

在 Neon 发布不到两周后，随着团队对模型进行评估，谷歌在支出上的增长仍可能只是推理预算的暂时重新分配。

[Vercel 的 11 月 AI Gateway 生产指数](https://vercel.com/blog/ai-gateway-production-index-november-2026)报告称，在 10 月份处理至少 1,000 万个 Token 的团队中，约有一半按 Token 流量更改了其主模型。在这些团队中，80% 转向了较新的模型，60% 切换了模型提供商。

Vercel 估计，模型的有效使用半衰期约为 6 周。一个典型的模型在发布后一个月内达到采用顶峰，但在接下来的四周内，使用它的 75% 的团队会停止使用。

谷歌以前也经历过这种模式。Vercel 的[ 9 月生产指数](https://vercel.com/blog/ai-gateway-production-index-september-2026)报告称，Gemini 3 Flash 在 5 月到 8 月期间失去了网关 Token 份额的 95%，其中超过四分之三丢失的流量流向了竞争对手 AI 实验室的模型。

Anthropic 继续领跑 Vercel AI Gateway 上的支出，约占 10 月份支出的 32%，而 OpenAI 接近 15%。截至 10 月，Anthropic 还占新付费团队初始提供商选择的 42.7%，而 OpenAI 为 24%，谷歌为 16.5%。在过去的 11 个月中，Anthropic 在该指标上有 9 个月处于领先地位。

OpenRouter 的公告并未透露 Anthropic 的绝对支出是否下降、谷歌的增长有多少归功于 Neon，或是现有客户是否为这一变化负责。该公司已被联系以获取评论。

Gupta 认为，如果开发者在自己的环境中继续看到良好的结果，谷歌可以将审计工作负载转化为主要的执行工作负载。

> “一旦开发者采用某个模型并亲身体验到强劲的结果，就会有一条通往更广泛部署的自然路径。”

Gupta 说：“一旦开发者采用某个模型并亲身体验到强劲的结果，就会有一条通往更广泛部署的自然路径。”

Anthropic 对 Claude Code 及其支持智能体生态系统的投资，使谷歌拥有了一个在代码库管理、工具执行和智能体编排方面具有成熟集成的竞争对手。Gemini 的表现可能证明更改模型路由是合理的，但更换一个成熟的开发环境需要承担更高的工程成本。

Gupta 说：“关键挑战与其说是模型质量，不如说是产品执行：谷歌在开发者体验、工具和基础设施层周围还有工作要做。如果它在那里的行动足够激进，我认为市场可能低估了这一机会的规模。”