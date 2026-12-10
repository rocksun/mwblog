<!--
title: 知识库为什么会过时
cover: https://cdn.thenewstack.io/media/2026/12/dcedc552-img_0795-edit-1024x608.jpg
summary: ServiceNow推出开源的Craft Sharing Protocol（CSP），旨在解决企业中员工教给AI智能体的宝贵经验无法在同事间共享的痛点。CSP通过捕捉隐性知识并建立共享记忆，帮助企业打破知识孤岛，提升智能化工作效率。
-->

ServiceNow推出开源的Craft Sharing Protocol（CSP），旨在解决企业中员工教给AI智能体的宝贵经验无法在同事间共享的痛点。CSP通过捕捉隐性知识并建立共享记忆，帮助企业打破知识孤岛，提升智能化工作效率。

> 译自：[Why knowledge bases go stale](https://thenewstack.io/servicenow-craft-sharing-protocol/)
> 
> 作者：Frederic Lardinois

随着智能体的出现，人们越来越频繁地创建技能并使用智能体记忆来教导智能体如何工作。但一个员工教给智能体的大部分内容从未传达给同事。下次当其他人遇到相同问题时，他们不得不教自己的智能体同样的经验。

为了更轻松地捕获和分享人们教给智能体的内容，[ServiceNow](https://www.servicenow.com) 于周三[推出](https://www.servicenow.com/workflow/news/announcing-craft-sharing-protocol-csp.html)了开源的 [Craft Sharing Protocol](https://github.com/craftsharingprotocol) (CSP)，并获得了 29 个发布合作伙伴的支持，其中包括 Accenture、ClickHouse、Google Cloud、Replit、Scality 和 Writer 等公司。

[CSP](https://craftsharingprotocol.org) 的创意源自 ServiceNow 的[前沿部署工程团队](https://thenewstack.io/why-the-forward-deployed-engineer-is-techs-hottest-job/)及其研究团队，这两个团队均由该公司应用 AI 研究和前沿部署工程集团副总裁 [Miku Jha](https://www.linkedin.com/in/mikujha/) 领导。在此之前，Jha 曾担任 Google Cloud 应用 AI 与创新全球总监，并在 2025 年推出了 [Agent2Agent protocol](https://thenewstack.io/googles-agent2agent-protocol-helps-ai-agents-talk-to-each-other/)。

在接受 The New Stack 的独家采访时，Jha 描述了让团队着手解决的问题。“如何挖掘对于任何特定企业而言，存在于其最优秀人才脑海中的知识？”

## 知识库为什么会过时

通过与前沿部署工程师合作，团队意识到，即使是处理诸如密码重置这样基础任务的智能体，通常也依赖于公司的[知识库](https://thenewstack.io/agentic-knowledge-base-patterns/)。Jha 表示，几乎按定义来说，这些文章都是过时的。

她说：“由于我正忙着完成一些工作，没有人愿意承受更新知识文章的摩擦。”例如，当一个银行分支机构网络中断时，工程师们正忙着将其恢复上线。他们在过程中学到的东西很少被记录下来。

Jha 说：“如果我们能够消除捕获这种人类专有技术和[隐性知识](https://thenewstack.io/invisible-data-ai-agents/)的所有负担，并以结构化的方式将其提供给下一个人或下一个智能体，让他们能够受益并在此基础上继续构建，这将成为企业运作中最独特的差异化优势。”

## 如何捕获一个 craft

CSP 的核心本质是组织内部智能体的共享记忆，但围绕它构建的工具才使其真正引人注目。

此次发布的内容之一是针对 Anthropic Claude Code 的插件，它会监视用户向智能体传授某些内容的时刻。然后它会询问用户是否希望将该教训捕获为 “craft”（工艺/技巧）或更新现有的 craft。每个 craft 总是描述修复方案、背后的原因以及使用它的合理场景。如果该工作已经存在 [Agent Skill](https://thenewstack.io/agent-skills-anthropics-next-bid-to-define-ai-standards/)，也可以将其包含在 craft 内部。

在为 *The New Stack* 进行的演示中，一位美国营销人员教给 Claude 两条向英国企业买家发送电子邮件的规则，CSP 立即主动提出将其保存为 craft。随后，三个月后，在 ChatGPT 上从事不同活动的英国同事看到该 craft 自动弹出来，但他希望智能体特别关注英国的数据敏感性，于是 CSP 自动提出将此合并到 craft 中。

## 谁来对 craft 进行签名确认

随后，该教训被写入一个 Markdown 文件（因为当今万物皆为 Markdown 文件）。每个版本的 craft 都有其专属的指纹。除非有特定人员对其进行签名确认，否则不会创建、共享、导入或更改 craft。

当在其他人的会话中使用 craft 时，他们可以看到是谁签名确认了该 craft 以及该人员当时试图做什么。“它什么时候有用，它是怎么产生的，又是谁签署的？”Jha 说。

这些 craft 存储在组织自行选择的仓库中。例如，可以是 GitHub 或 S3 存储桶。

该公司表示，在共享 craft 之前，CSP 可以清除其中的人员姓名、登录凭据以及任何其他隐私信息。而且也不需要为 craft 建立中央注册表。

ServiceNow 开发这一规范已经有一段时间了，目前正在 GitHub 上发布 0.19 版本。除了 Claude Code 插件之外，此版本还包含一个命令行工具和一个将 craft 保存在 GitHub 仓库中的参考存储库。

Jha 表示，ServiceNow 还计划与 Google 更紧密地合作，将 CSP 与 Google 的 [Open Knowledge Format](https://cloud.google.com/blog/products/data-analytics/how-the-open-knowledge-format-can-improve-data-sharing)（一种用于将知识打包成可移植捆绑包供智能体使用的规范）以及 Google 正在构建的上下文管理协议进行绑定。

她将其视为一个飞轮效应：Craft 为上下文管理提供输入，而上下文管理又会产生新的 craft。

## 当 craft 开始堆积时会发生什么？

Jha 表示，ServiceNow 自己的前沿部署工程师已经创建了大约 195 个 Craft。

一个尚未解决的问题是，当 Craft 开始累积时会发生什么。当几位工程师分享解决同一个问题的略有不同的方法时会发生什么？或者当六个月前起作用的修复方案不断弹出，尽管已经没有人再使用它了？

Jha 说，无论谁运行 craft 存储库，都可以在 craft 被证明是错误或过时后将其拉取下来。但更难的部分可能是弄清楚该退役哪一个。

Jha 表示，她可以想象出一个仪表盘，用于显示人们实际使用的 craft，并且模型还可以标记出某人已经贡献了非常相似的修复方案。其中有多少应该纳入协议，多少应该由每个公司自行处理，仍然是一个开放的问题。

这也是让人类保持在回路中的一个原因。Jha 说，如果赋予智能体创建更多 craft 的目标，“它就会把各种随机的事情都生成为 craft。”

Jha 表示，团队尚未充分考虑的一件事是，当某些东西不起作用时该怎么做。到目前为止，重点一直是在某人找出解决方案后捕获修复方案。但是，当工程师尝试补丁却发现它没有解决问题时会发生什么？对于像 ServiceNow 这样在 124 个国家/地区设有办事处的公司来说，Jha 说，这也值得分享。“否则，每个人都必须自己去摸索。”