<!--
title: OpenClaw 逐渐成熟……并成为 Meta 的灵感源泉
cover: https://cdn.thenewstack.io/media/2026/11/524a3468-enterpfeat-1024x538.jpg
summary: 本文回顾了开源个人智能体项目 OpenClaw 诞生一周年以来的爆发式增长。从最初的 WhatsApp 转发工具演变为备受瞩目的独立基金会项目，OpenClaw 不仅成功进军企业市场，还深深启发了 Meta 等科技巨头的同类产品。未来，该项目将继续优化易用性并探索多人群协作。
-->

本文回顾了开源个人智能体项目 OpenClaw 诞生一周年以来的爆发式增长。从最初的 WhatsApp 转发工具演变为备受瞩目的独立基金会项目，OpenClaw 不仅成功进军企业市场，还深深启发了 Meta 等科技巨头的同类产品。未来，该项目将继续优化易用性并探索多人群协作。

> 译自：[OpenClaw grows up… and becomes Meta’s muse](https://thenewstack.io/openclaw-vincent-koc-interview/)
> 
> 作者：Paul Sawers

对于 [OpenClaw](https://openclaw.ai/) 来说，过去这 12 个月是旋风般的一年。作为一个开源的个人智能体，它被广泛用于从管理日程和电子邮件到预订航班和餐厅等各种场景。

在 [2025年11月24日](https://github.com/openclaw/openclaw/commit/f6dd362)——刚好是去年的今天，奥地利软件开发者 [Peter Steinberger](https://www.linkedin.com/in/steipete/) 提交了 Warelay 的第一次代码。这是一个小型 WhatsApp 中继，旨在让用户通过 WhatsApp 在计算机上触发操作。在 Anthropic 的法律团队“礼貌地”请 Steinberger 重新考虑这个名字之前，它曾短暂地被称为 Clawd（这个名字结合了 Claude 及其龙虾吉祥物）。在以 Moltbot 的名义短暂存在了一段时间后，该项目最终在 2026 年 1 月底[确定名为 OpenClaw](https://openclaw.ai/blog/introducing-openclaw)。

OpenClaw 已经成为 AI 领域备受关注的开源项目之一。这种热潮最终促使 OpenAI 在 2 月[聘用了 Steinberger](https://steipete.me/posts/2026/openclaw)，随后该项目转入了一个由 OpenAI 本身、GitHub 和 Nvidia 等公司支持的独立基金会。

与此同时，该基金会也加大了对企业市场的进军力度，而 [OpenClaw 2.0 的到来](https://openclaws.io/blog/openclaw-2-0-release/)则重点致力于让项目的安装和使用变得更加简单。

在一周年纪念日到来之前，《The New Stack》采访了 [Vincent Koc](https://www.linkedin.com/in/koconder/)，共同探讨了 OpenClaw 的方方面面，包括该项目如何走向成熟、其日益增长的企业雄心，以及它如何影响科技界一些最大牌公司的项目。

作为在 MIT 许可证下发布的开源项目，任何人都可以或多或少地按自己的意愿使用 OpenClaw——包括在其周围构建自己的产品和服务。然而，它的影响也延伸到了更广阔的智能体 AI 领域，正如 9 月份 [Meta 推出的 Muse](https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/) 所证明的那样，该产品被描述为“世界上第一个为所有人构建的个人 AI 智能体”。

![Meta's Muse in action](https://cdn.thenewstack.io/media/2026/11/448c4de9-muzee_11s_20s_under2mb.gif)

*Meta 的 Muse 运行中*

与 OpenClaw 类似，Muse 旨在代表用户跨应用操作、保留个人上下文，并通过浏览器执行任务。但当 Muse 在 9 月份上市时，[Vibecode](https://www.vibecodeapp.com/) 的联合创始人兼 CEO [Ansh Nanda](https://x.com/anshnanda) 指出，两者的相似之处远不止于此，他称其为“字面意义上的普通人版 Openclaw”，并补充说“它实际上就是 openclaw”。

为了支持这一断言，Nanda 分享了一张截图，其中 Muse 将其自身的系统文件与 OpenClaw 的 GitHub 仓库进行了对比。它报告了一组相同的工作空间文件名——包括 `SOUL.md`、`MEMORY.md`、`USER.md`、`IDENTITY.md`、`TOOLS.md`、`HEARTBEAT.md`、`AGENTS.md` 和 `BOOTSTRAP.md`——并表示其 `SOUL.md` 的部分内容与 OpenClaw 的高度吻合。

前 GitHub CEO、现负责 Meta AI 产品和应用研究单元的 [Nat Friedman](https://x.com/natfriedman) 并没有回避这种影响。他表示，公司是“从头开始”开发 Muse 的，但补充道：“……作为一款产品，它确实受够了 openclaw 的深度启发。”

事实上，Friedman 表示，Meta 的目标是让类似 OpenClaw 的体验变得足够安全且简单，以服务于更广泛的受众。当被追问 Muse *为什么*会采用如此接近的确切文件名时，Friedman [回答说](https://x.com/natfriedman/status/2102105056925597731?a=3YaRfsXEQR0YtYOIucM&s=20)：“我们认为 Peter [Steinberger] 把这些事情做得完全正确！”

当然，Meta 并不是唯一受到 OpenClaw 影响的公司。在某些方面，随着越来越多的公司推出自己的智能体，今年早些时候围绕该项目的狂热炒作已经转移到了其他地方。

> “从我们的角度来看，我认为炒作消退、聚光灯从我们身上移开是一件好事，这样我们就可以专注于真正构建一个好产品，而不必让每个人都患上‘龙虾热’。”

“时代精神中总会有炒作，也总会有每个人都趋之若鹜的新闪亮物件，”Koc 告诉《The New Stack》。“从我们的角度来看，我认为炒作消退、聚光灯从我们身上移开是一件好事，这样我们就可以专注于真正构建一个好产品，而不必让每个人都患上‘龙虾热’。”

## 迷上 OpenClaw

Koc 本人在大多数注意力到来之前就接触到了 OpenClaw。当时，他在 AI 评估与可观测性公司 [Comet](https://www.comet.com/site/) 工作，并开始注意到该项目在 2025 年底前后在网上反复出现。

出于好奇，他安装了它，尽管遇到了很多漏洞，但在接下来的四五天里，他几乎一直在使用它。吸引他注意的是它能够根据指令更改自己的代码，而且这种交互感觉与他一直在使用的 AI 聊天机器人有着天壤之别。

> “这就像你在 WhatsApp 或 iMessage 上和朋友聊天一样。感觉非常个人化。”

“当时有 ChatGPT 和 Claude，但它们感觉有些生硬——感觉我仍然在和一个智能体对话，”Koc 解释说。“而有了这个 [OpenClaw]，它只是一个连续的聊天线程，就像你在 WhatsApp 或 iMessage 上和朋友聊天一样。感觉非常个人化。”

Koc 很快开始亲自贡献代码，最初专注于安全漏洞，以此来引起 Steinberger 的注意。这使他成为了一名安全维护者，随后他的职责扩展到了项目的更广泛架构。当两人讨论 Koc 全职从事 OpenClaw 工作时，他说自己已经成为了该项目的第二大代码贡献者。

然而，在 2 月份 OpenAI 聘用 Steinberger 时，该项目的未来成为了一个更为紧迫的问题。“是的，我完全能看出 OpenClaw 如何能成为一家大公司，”他在当时写道。“不，这对我来说其实并不兴奋。我骨子里是个构建者。”

相反，Steinberger 表示该项目将在基金会的主导下保持开源和独立，OpenAI 将对其进行赞助，并使他能够继续从事该工作。该基金会于 [7 月正式成立](https://thenewstack.io/openclaw-foundation-nonprofit-status/)，迎来了它的第一支全职团队，其中包括担任首席架构师的 Koc。Koc 表示，尽管一个更大的团队已经承担了基金会的日常工作，但 Steinberger 仍然深度参与该项目的工程方向。

“他是这个项目的创始人，从第一天起就在这里，”Koc 说。“他的愿景和参与至关重要，但除此之外，我们拥有一个庞大的团队，负责从企业关系到市场营销和活动的方方面面。”

现在参与进来的公司名单远远不止 OpenAI。除了 GitHub 和 Nvidia 等赞助商外，OpenClaw 还拥有来自微软、腾讯、Atlassian 等公司的维护者。Koc 表示，基金会正在与亚洲和欧洲的实验室以及科技公司进行合作。

Koc 表示，这些公司参与进来的动机各不相同，但 OpenClaw 的独立性最终是吸引力的很大一部分。

“不同的公司出于不同的原因加入，”Koc 说。“我认为这些公司的个人看到了潜力，看到了我们是独立的，我们是开源的，而且我们不是风险投资支持的。因此，这就创造了一个非常有趣的事情，他们可以把我们看作另一个 Linux 或 Mozilla——一个能活得更久的东西。”

> “这就创造了一个非常有趣的事情，他们可以把我们看作另一个 Linux 或 Mozilla——一个能活得更久的东西。”

微软提供了一个最清晰的例子，展示了这种参与可以带来什么。6 月份，它[推出了 Scout](https://thenewstack.io/microsoft-scout-openclaw-runtime/)，这是一个由 OpenClaw 驱动的面向 Microsoft 365 的全天候个人智能体。微软企业副总裁 [Omar Shahine](https://www.linkedin.com/in/omarshahine/) 当时表示，公司已经添加了使其实用于企业环境所需的身份、凭据、访问和安全控制。

![Microsoft Scout has since been rebranded as Autopilot](https://cdn.thenewstack.io/media/2026/11/741a0cf6-autopilot_13s_22s_under2mb-1024x576.gif)

*微软 Scout 后来被更名为 Autopilot*

微软还将策略一致性工作直接贡献给 OpenClaw 上游，使组织能够针对其安全和合规要求检查部署，并产生可供审计的结果。

Nvidia [通过 NemoClaw 采取了类似的方法](https://thenewstack.io/nemoclaw-openclaw-with-guardrails/)，它在 OpenClaw 的基础上构建，同时[通过公司的 OpenShell 运行时添加了自己的安全](https://thenewstack.io/nvidia-nemoclaw-openclaw-security/)、隐私和策略控制。

作为微软重组后的 Copilot 产品线的一部分，Scout 在 [9 月被更名为 Autopilot](https://thenewstack.io/copilot-agents-identity-runtime/)，但与 OpenClaw 的联系依然存在。随着微软和 Nvidia 都在围绕 OpenClaw 构建产品，基金会本身也将其注意力转向了使该项目更适合大型组织。

## 爪子瞄准企业市场

随着 OpenClaw 自身坚定地向企业市场推进，越来越多的企业参与了进来。9 月，基金会[推出了 OpenClaw Enterprise](https://thenewstack.io/openclaw-enterprise-kubernetes-agents/)，这是一个[开源的](https://github.com/openclaw/openclaw-enterprise)、可自行托管的、厂商中立的平台，旨在为企业提供集中部署、管理和隔离持久智能体的方法。

该[项目仍然是](https://docs-enterprise.openclaw.org/)“1.0 版本之前”，目前主要用于内部试点，但其使命很明确：赋予 IT 团队控制权，决定谁可以部署智能体、这些智能体可以访问什么以及如何对其活动进行审计。OpenClaw [控制平面](https://github.com/openclaw/openclaw-enterprise/blob/main/docs/guides/concepts.md#control-plane)增加了多租户、权限和安全边界，同时允许企业选择自己的模型、框架和基础设施。

这项工作的一部分还包括减少默认安装的内容。OpenClaw [将包括](https://docs.openclaw.ai/reference/release-performance-sweep) Slack、WhatsApp、Matrix 和 Amazon Bedrock 在内的集成移出了其核心依赖路径，这意味着它们的依赖项只有在实际安装这些功能时才会到达。

“我们把代码分成了插件，”Koc 说。“如果你不用某个东西，它就不会被安装。”

基金会还与科技公司合作扫描和审计 [OpenClaw 技能](https://docs.openclaw.ai/tools/skills)。6 月，Koc 与来自 OpenClaw 和 Nvidia 的研究人员[发表了一项研究](https://openclaw.ai/publications/clawhub-security-signals.pdf)，涵盖了数万个公开的技能版本，对比了 VirusTotal、OpenClaw 自身的静态分析以及 Nvidia 的 SkillSpector 的结果。

这三种方法经常识别出不同的风险。只有 0.69% 的技能被所有三者标记，而在被标记的技能中，81.9% 仅被其中一个发现。随后，OpenClaw [通过 ClawScan 将这些信号结合起来](https://openclaw.ai/blog/openclaw-nvidia-skill-security)，连同出处、元数据和审核历史记录一起，并向外部研究人员发布了底层数据集。

“没有一种方法能让所有事情都绝对安全，”Koc 说。“安全将是一个不断演变的事物——没有一刀切的方案。”

Koc 还表示，这类工作开始改变与大型组织的对话。他将最初对 OpenClaw 的反应与早期企业对 ChatGPT 和 Claude 的反应进行了对比，当时安全顾虑促使一些公司直接拔掉了插头。

“企业里的每个人都说：‘把它关掉。这太危险了，’”Koc 说。“我觉得现在这里也有这方面的因素。”

但他暗示，随着企业更好地理解 OpenClaw 的工作原理以及涉及的安全风险，这种反应正在缓和。他还表示，它正被财富 100 强企业、其他大型企业和政府所使用，包括跨团队和项目，在某些情况下，甚至由单个员工运行他们自己的实例。

更大规模的部署也提出了一系列新问题。例如，如果员工最终拥有独立的个人和工作智能体，OpenClaw 将必须确定这些智能体如何通信、它们可以共享什么信息，以及它们如何在不跨越组织边界的情况下协调诸如日程安排之类的事情。

> “我个人不想看到这样一个世界：我们拥有所有这些不同的智能体，但它们都无法协作或协同工作。”

更广泛地说，Koc 正在思考当越来越多的公司构建自己的智能体时会发生什么。

“我个人不想看到这样一个世界：我们拥有所有这些不同的智能体，但它们都无法协作或协同工作，以至于你必须买入某个生态系统才能让事情运转起来，”Koc 说。

## OpenClaw 的下一步是什么

于 8 月底发布的 OpenClaw 2.0 的很大一部分内容最终都是关于[消除摩擦](https://openclaw.ai/blog/openclaw-2-accidentally)。该版本的发布最初是为了简化安装和重构浏览器体验，随后扩展为涵盖内存、技能、原生应用、插件、安全性和项目其他部分的更广泛改造。

这种推进自此一直在继续。OpenClaw [引入了更简单的原生安装程序](https://openclaw.ai/blog/macos-installer-windows-local-ai)和引导体验，Koc 表示，最终目标是尽可能接近一键式体验——安装 OpenClaw、配置它、在适当时设置本地模型，并在不需要人们花时间配置服务器或依赖项的情况下准备好使用。

Koc 本人也愿意在自己的生活中将 OpenClaw 推向比许多用户可能感到舒适的边界更远的地方。在某些情况下，他赋予它访问其电子邮件、手机、计算机和其他个人数据的权限，并承认这样做带有*一定*的风险，但他认为如果他要帮助构建产品，他就需要亲自体验这一点。

“我知道这附带一些风险，但我觉得如果我走在前沿并创造这样一款产品，我需要比其他人更多地拥抱未知，”Koc 说。“这需要包含我亲自‘吃自己的狗粮’并了解它是如何运作的因素。”

所有这一切都引发了一个显而易见的问题，特别是考虑到与 Meta 个人 AI 智能体的对比：这最终是否会导致 OpenClaw 最终变成同一种打磨精良的消费级产品？

“可能不会像 Muse 那样，但我们正在研究如何尽可能简化体验，”Koc 说。“作为一个开源项目，一个不想处理基础设施但仍能让你按自己想要的方式运行它的项目，它能做到最大程度的简化。”

因此，虽然 OpenClaw 与 Muse 等产品之间存在明显的相似之处，但它们最终是不同的命题。Meta 可以管理底层基础设施并向用户隐藏大部分复杂性；而 OpenClaw 试图在让事情变得更简单的同时，保留选择其运行位置、使用哪些模型以及用户保留多少控制权的权力。

除了易用性之外，“多人模式”也正成为下一步工作的重要组成部分。[OpenClaw 多人模式](https://openclaw.ai/blog/shattering-silos-with-openclaw-multiplayer)允许多人使用和引导同一个智能体，同时保持相同的上下文，这个想法源于基金会自身对共享智能体会话的实验。据称，基金会里大约有 50 人已经在同一个共享环境中使用它。

“我们正试图重塑我们作为团队的工作方式，并改善我们与智能体合作的方式，然后无论它最终变成什么样，都是我们最终交付给社区的东西，”Koc 说。

至于 OpenClaw 3.0 会是什么样子，Koc 表示团队仍在研究中。但同样的原则似乎将塑造它：他暗示，它的方向很大程度上将由 OpenClaw 自身的开发者在使用该项目时遇到的问题来决定。

“无论是什么在拖慢我们的速度，无论是什么让构建 OpenClaw 变得更加困难，这正是我们接下来要解决的问题，并且我们会将其回馈给社区，”Koc 说。