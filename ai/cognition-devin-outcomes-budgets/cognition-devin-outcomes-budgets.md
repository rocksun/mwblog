<!--
title: 智能体的崛起
cover: https://cdn.thenewstack.io/media/2026/12/51c1be9f-erone-stuff-fa3ilaetkic-unsplash-1024x614.png
summary: AI编程公司Cognition为其Devin Bots推出了Devin Outcomes功能，通过引入可衡量的工程目标（KPI）和层级预算控制，使AI智能体能够在设定范围内自主工作多周并优化成本，开启了结果工程的新时代。
-->

AI编程公司Cognition为其Devin Bots推出了Devin Outcomes功能，通过引入可衡量的工程目标（KPI）和层级预算控制，使AI智能体能够在设定范围内自主工作多周并优化成本，开启了结果工程的新时代。

> 译自：[Rise of the bots](https://thenewstack.io/cognition-devin-outcomes-budgets/)
> 
> 作者：Paul Sawers

如何让一个 AI 智能体自主工作数周，而又不会偏离目标或产生巨额费用？

这是 AI 编程公司 [Cognition](https://cognition.com/) 正在通过 [Devin Outcomes](https://docs.devin.ai/work-with-devin/bots/outcomes) 解决的问题，这是一项新功能，可为其 [Devin Bots](https://devin.ai/bots) 提供可衡量的努力目标以及在其中运作的预算。

## 智能体的崛起

简要回顾一下，Cognition 始于 2023 年底，是一家专注于推理的应用型 AI 研究实验室，[于 2024 年 3 月结束保密状态](https://cognition.com/blog/introducing-devin)并推出了 [Devin](https://devin.ai/)，这是一个能够规划、编写、测试和调试代码的自主编程智能体。本月早些时候，该公司[宣布获得](https://cognition.com/blog/cognition-at-78b)超过 30 亿美元的新一轮融资，估值高达 780 亿美元。

11 月，[该公司推出了 Devin Bots](https://devin.ai/blog/introducing-devin-bots)，这是一种具有自身记忆的持久型智能体，可以并行监督多个 Devin 编程会话、识别任务、委派工作并评估结果。工程师可以为 Bots 分配持续的职责，[例如保持 Android 应用程序与其 iOS 对应版本同步](https://thenewstack.io/cognition-devin-bots-management/)。

除此之外，Cognition 还一直在将 Devin 的职责范围扩展到更多专业领域，[上周推出了 Devin Red Teaming](https://thenewstack.io/cognition-devin-red-teaming/)，这是一项托管式渗透测试服务，利用智能体团队来识别和修复实时应用程序中的安全漏洞。

然而，在这些发展的同时，Cognition 一直在构建管理自主智能体所需的财务控制措施，最近[推出了分层预算](https://thenewstack.io/22842541cognition-devin-hierarchical-budgets/)，允许企业在部门、项目和单个工程师之间分配和监控 Devin 的支出。

随着 Devin Outcomes 的加入，Cognition 正在为单个 Bots 带来可衡量的工程目标和支出控制。

## 学习成果

Cognition 的联合创始人兼首席产品官 (CPO) [Walden Yan](https://www.linkedin.com/in/waldenyan/) 于周一在 X 上发文，解释了 Devin Outcomes 背后的基本原理，将其与公司如何使用关键绩效指标 (KPI) 来管理人类员工进行了类比。

Yan [写道](https://x.com/walden_yan/status/2132544255285723591)：“在许多组织中，追踪指标来衡量成功已经是标准做法。有了 Devin Outcomes，这真正开启了一个全新的水平。”Yan 将其称为“结果工程时代”。

Yan 所称的“结果工程时代”背后的整体理念是，工程师越来越多地关自己定义和量化他们想要实现的目标，而让智能体去弄清楚如何实现目标。

> “在许多组织中，追踪指标来衡量成功已经是标准做法。”

对于 Devin，这首先是通过 Bot 的聊天界面或通过专用的 Outcomes 页面用自然语言描述目标。这可能意味着将不稳定测试的发生率减半，或者将服务器延迟保持在某个阈值以下。Bot 会提出一个指标，在可能的情况下建立基准，并在建议目标和预算之前对工作进行范围界定。

每个 Bot 一次只能有一个开放的 Outcome，管理员可以批准固定预算或在每个计费周期重置的经常性津贴。虽然 Bot 可以在没有批准预算的情况下监控指标并规划其工作，但它在开展工作以改善该指标之前需要获得授权。

![Devin Outcomes：指标、目标和剩余预算。](https://cdn.thenewstack.io/media/2026/12/74b2ee4c-outcomes-overview-1024x769.png)

*Devin Outcomes：指标、目标和剩余预算。*

事实上，Cognition 表示它已经在内部应用了 Outcomes。Yan 给一个 Bot 指派了减少公司云开支的目标，为其分配了 450 个智能体计算单位 (ACU) 的预算，这是用于衡量 Devin 工作的基于消耗的单位。在一天之内，它在 Cognition 的 Datadog 账单上发现了价值 780 万美元的潜在年度节省，找出了未使用的指标和冗余日志记录。

基本上，这个想法是 Bots 可以为自己的投资进行辩护，在寻求资金之前评估追求改进的成本与可能的回报。

![为云成本优化批准预算。](https://cdn.thenewstack.io/media/2026/12/3dd71960-gif1.gif)

*分配预算以减少云支出。*

一旦获得批准，Bot 及其启动的每个 Devin session 都会从同一预算中扣除。Bot 可以为常规检查使用更便宜的模型，将 Devin 的 Ultra 模式保留用于要求更高的调查。随着资金耗尽，它会优先合并现有的拉取请求（pull requests），而不是开始新的实验。如果它耗尽了预算，它就会暂停，直到管理员批准额外支出或其经常性津贴在下一个计费周期开始时重置。

运行多个 Bots 的团队可以在组织图上集体查看它们各自的目标、支出和针对目标的进展情况。这使工程师能够评估哪些目标值得进一步投资。他们还可以通过 Bot 的聊天界面调整目标或请求定期进度报告。

除了 Datadog 的例子外，Cognition 表示其自己的 Bots 已将中位数持续集成 (CI) 构建时间从 13 分钟缩短至 4 分钟，将主分支上的 CI 通过率从 80% 提高到 96%，并将每个任务的 Devin 计算消耗减少了 28%。

![根据分配的目标追踪工程指标。](https://cdn.thenewstack.io/media/2026/12/e251dae2-gif2.gif)

*根据分配的目标追踪工程指标。*

Devin Outcomes 在 [Max 和 Teams 计划](https://devin.ai/pricing)中可用，该功能目前正面向企业客户进行私有测试版。

## 迈向自主代码库

Yan 预计 AI 智能体将在 2027 年开始承担整个代码库的责任，从内部工具和其他敏感度较低的软件开始。Yan 认为，对于工程师来说，这将需要把他们工作中看似主观的方面（例如改善用户体验）分解为可量化的组成部分，例如页面加载时间、布局偏移和完成操作所需的点击次数。

Yan 写道：“对于那些未来想要自动化大量工作的人来说，关键在于将他们的定性目标编译成可量化的指标系统。如果你能做到这一点，上限将是无限的。”

这些指标还可以为 Cognition 如何开发未来的 AI 模型提供参考。Yan 承认，当今的模型在更高级别的规划和决策方面存在困难，他将此部分归因于它们是在相对简短、结果易于验证的任务上进行训练的。Cognition 正在探索诸如正常运行时间或盈利能力等长期生产指标如何在训练期间充当奖励信号。

Yan 指出：“人们为他们的 Devin Bots 设置的指标将激发未来模型经过训练以实现的目标。”

> “对于那些未来想要自动化大量工作的人来说，关键在于将他们的定性目标编译成可量化的指标系统。”

其他障碍包括让智能体访问代码库之外的组织知识（例如客户反馈和内部产品讨论），同时又不损害企业访问控制。还有一个棘手的问题，即谁来审核这些智能体产生的所有代码。

Yan 写道：“归根结底，如果人类仍然需要审核每一行代码，那么自主智能体就没有太大用处。”

Yan 设想智能体通过自动化的性能回归测试、视频录像和架构图来证明其工作的正确性，最终开发出它们自己的验证机制并获得独立合并代码的权限。

目前，Cognition 的工程师仍然会审核致力于 Outcomes 的 Bots 生成的拉取请求。随着工程师将更多责任委派给智能体，他们需要考虑单个指标的改进是否能转化为对整个业务的有意义的改进。

Yan 写道：“并非每个指标都具有相同的重要性——用户保留率最终比任何单一延迟指标都更重要——但这没关系，因为 bots 可以为我们追踪‘微观’指标。”