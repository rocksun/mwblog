<!--
title: Anthropic、Nvidia与Reflection揭秘如何评估可信AI模型
cover: https://cdn.thenewstack.io/media/2026/12/289e4b88-martin-martz-7elyu7jeewo-unsplash-scaled.jpg
summary: 本文探讨了Anthropic、Nvidia和Reflection等AI巨头对可信AI模型的看法。专家指出，不能盲目信任模型本身，而应关注供应商关系、评估机制、开源权重及系统级安全，强调在AI时代仍需保持批判性思维与持续验证。
-->

本文探讨了Anthropic、Nvidia和Reflection等AI巨头对可信AI模型的看法。专家指出，不能盲目信任模型本身，而应关注供应商关系、评估机制、开源权重及系统级安全，强调在AI时代仍需保持批判性思维与持续验证。

> 译自：[What Anthropic, Nvidia, and Reflection look for in a trustworthy AI model](https://thenewstack.io/can-you-trust-an-ai-model/)
> 
> 作者：Steven J. Vaughan-Nichols

周一清晨，在 [AWS re:Invent](https://reinvent.awsevents.com/) 大会上，AI 高管们互相抛出一个问题：“[什么让一个模型变得可信？](https://livefromreinvent.virtual.awsevents.com/media/What%20makes%20a%20model%20trustworthy/1_brlgfpn6)”这是一个好问题，尤其是当来自 Anthropic 等供应商的安全护栏打断了客户正在进行的工作时。

Anthropic 企业业务现场 CTO Eric Burns 在开幕[演讲](https://builder.aws.com/content/3Mn65AGOp6A6AhRJersqL0fDw7R/everything-happening-in-the-showcase-theater-at-reinvent-2026#:~:text=9%3A00%20to,Ilkbahar%20from%20NVIDIA.)中表示，想要可信模型的客户实际上是在寻找“我可以信任的供应商关系或提供商”，但“你不应该信任模型。相反，你应该积累证据和数据点。”

Burns 的建议是：停止凭直觉构建，并将“评估（evals）作为你的北极星”。他还警告说，提示词（prompt）并不是安全边界。他说，告诉模型“请不要做这件事”，并不会让你得到一个行为可靠的系统。如果到现在我们还没有这样做，那我们现在就该开始了。

正如 Nvidia AI 云架构高级经理 [Aysen Ilkbahar](https://www.linkedin.com/in/aysen/) 所指出的，通用基准测试只能说明一部分问题。Ilkbahar 接着说，这些基准测试“实际上并未涵盖你特定的企业工作流”。1967 年大众甲壳虫的安全带与 2026 年洛克希德·马丁 F-35 战斗机的安全带有着天壤之别。

在 2025 年 6 月的一次 AWS Summit 小组讨论中，Burns 表示[构建可信的 AI 就像记录“飞行小时数”](https://aws.amazon.com/execleaders/apj/ai-workforce-has-arrived/)。也就是说，在搭载乘客之前，你必须证明飞机是安全的。这说起来容易做起来难。

Nvidia 和 [Reflection AI](https://reflection.ai/) 都为开源权重进行了辩护。Reflection 在模型竞赛中也有自己的开源筹码：它于 10 月在 Apache 2.0 许可证下发布了 [Beam 的权重](https://reflection.ai/blog/beam-is-available)，并在周一通过 Project Iris 发布了[安全评估和两个护栏](https://reflection.ai/project-iris/blog/iris-safety-release)。

Reflection 的工程负责人 [Chris Vanderschuere](http://linkedin.com/in/cvanderschuere) 将开源模型和闭源模型的区别比作租房与买房。如果你的需求不明确，你应该租房。如果该工作负载是你的业务核心，并且你想通过微调对其进行改造，你应该买房，但要做好随时找水管工的准备。

Vanderschuere 补充道：“我们这里从操作系统世界借用了一个概念，叫做林纳斯定律（Linus's law）。”该观点认为，只要有足够多的眼睛，所有软件漏洞都是浅显的。随着智能体运行时间的延长以及技术栈变得更加复杂，“你需要更多的人来监督它。”

自称是“台上唯一的闭源模型供应商”的 Burns 指出了客户评估专有模型的方法：模型卡、外部审计以及在更换模型时进行自动化重新评估。

Burns 补充说，对任何单一模型产生过度依赖都是错误的。为什么？因为“无论哪个前沿模型，都会在几周或几个月内被淘汰。”Vanderschuere 则提出了反驳。他认为稳定性也很重要，更换模型“应该是一个明确的选择，而不是被迫的选择。”

对 Burns 而言，信任关乎整个系统：业务、模型以及它们如何相互关联。Burns 说：“围绕不可信的模型构建可信的系统是可能的。围绕高度可信的模型构建不可信的系统同样也是可能的。”

Epic Games 首席执行官 Tim Sweeney 就遇到了这类供应商层面的问题。他在 [X 上发文](https://x.com/TimSweeneyEpic/status/2125513144353411115)称，Claude 阻止了他正在进行的一些集合论工作，并指责他进行了蒸馏（distillation，一种使用一个模型的输出训练另一个模型的技术）。他写道：“Anthropic 不能一直这样破坏客户的工作。”Sweeney 没有指明他使用的是哪个 Claude 模型，触发拦截的原因目前也尚不明确。

“Claude 并没有被训练去破坏工作，”Anthropic 传播团队成员 Edwin Arbus 在 [X 上发文](https://x.com/edwinarbus/status/2126507795642187855)回应有关 Claude 行为的报道时写道。Arbus 表示，Anthropic 在 Fable 5 发布的头两天在某些 LLM 研究请求上使用了隐藏的安全护栏，并于 6 月 10 日撤销了该方法。他说，这些护栏现在会阻止请求或将其路由到带有通知的另一个模型。Anthropic 还在 [Fable 5.2 发布时披露](https://assets.claude.com/27d60918d218125e7504bc7354c4b4626ec56b11.pdf#page=13)，它限制了可能会加速前沿 AI 发展的特定训练能力。

***另见：*** [***Anthropic 表示 Claude 可能会陷入死守其自创规则的困境***](https://thenewstack.io/claude-sabotage-ml-research/)***。***

当安全护栏打断了合法工作，而客户又无法分辨原因时，它就会削弱信任。模型是工具，业务实践是使用工具的手。

Burns 关于信任供应商的观点总结了其中的利害关系。他说，客户需要“有理由相信供应商将与你同行于安全之旅并与你共享价值观。”

[Boundless Network](https://www.boundlessnetwork.com/) 的创始产品经理 [Jacob Everly](https://www.linkedin.com/in/jacob-everly/) 在模型训练运行期间提出了对使用 Claude 的另一项抱怨。“如果你正在训练一个模型，你几乎完全无法使用 Claude 模型，”他在 [X 上写道](https://x.com/jacobeverly/status/2125007879220658193)。他说 Claude 拒绝常规任务，并以破坏运行的方式悄悄替换了数据。Anthropic 的[商业条款](https://www.anthropic.com/legal/commercial-terms)限制客户未经批准使用该服务构建竞争产品，包括训练竞争性 AI 模型。该公司还表示，[其反蒸馏分类器偶尔会误判或阻止良性请求](https://www.anthropic.com/news/distillation-defenses)。借助像 [AWS 全新 Ergo](https://thenewstack.io/aws-ergo-model/) 这样的开源权重模型，客户可以下载权重并在自己的基础设施上运行模型，但需遵守[其许可证](https://huggingface.co/Amazon-FMR/Ergo/blob/main/LICENSE.md)。

开源供应链公司 [ActiveState](https://www.activestate.com/) 的首席执行官 [Abby Kearns](https://www.linkedin.com/in/abbykearns) 从用户的角度来看待这个问题。

Kearns 告诉 *The New Stack*，可信度与其说取决于模型，不如说取决于你如何使用它。

是的，“AI 是有魔力的，”但她强调，“它是一个工具。”她说，善用它意味着“对我的使用方式进行深思熟虑。我赋予它的上下文是什么？我对它的输出有什么期望，我该如何验证这一点？”

她将这比作互联网早期，当时人们对在网上读到的内容深信不疑：“我们不应该仅仅因为一个对话框告诉我们某些东西，就否定所有的批判性思维。”

谈到 AI，Kearns 继续说道，“它们是算法……它们是基于奖励的，它们会给你某些东西的答案。至于它是否正确取决于你自己。你给它提供正确的上下文了吗？你问了正确的问题吗？你明白什么是好的表现吗？”为了得到准确和可靠的答案，她问道，你“懂得如何进行验证吗？你具备批判性思维能力吗？”最后她总结道，AI“不是一个神奇的 8 号球（Magic 8 Ball）。”

换句话说，模型本身并不可信。当然，它们很重要，但它们并不是信任的全部。你还需要了解你的真实需求。然后，仔细审视你的供应商，构建你自己的评估体系，在模型改变时重新运行它们，使用安全护栏，并使用第二个模型来检查第一个模型的错误。简而言之，信任但要核实，反复核实。

做到这一切，你将拥有一种利用 AI 为你谋取利益的可信方式。