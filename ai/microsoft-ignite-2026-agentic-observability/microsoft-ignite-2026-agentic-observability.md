<!--
title: 你的组织在AI时代的IQ是多少？
cover: https://cdn.thenewstack.io/media/2026/11/110a2c7f-microsoft-logo-ignite-26-1024x768.jpg
summary: 本文介绍了微软在Ignite 2026大会上推出的企业级AI治理与可观测性方案。随着智能体的大规模应用，微软通过Microsoft IQ、Agent 365及Perception等工具，帮助企业提升安全性、控制成本并实现全栈监控，确保AI投资与实际业务价值紧密相连。
-->

本文介绍了微软在Ignite 2026大会上推出的企业级AI治理与可观测性方案。随着智能体的大规模应用，微软通过Microsoft IQ、Agent 365及Perception等工具，帮助企业提升安全性、控制成本并实现全栈监控，确保AI投资与实际业务价值紧密相连。

> 译自：[What is your org’s IQ with AI?](https://thenewstack.io/microsoft-ignite-2026-agentic-observability/)
> 
> 作者：Jennifer Riggins

**最抢手的科技岗位**一直都是安全工程师和网站可靠性工程师（SRE）。这不仅仅是人员数量的问题，而是真正的结构性技能赤字。这些专业角色从来就没有足够有经验的人才。

雪上加霜的是，[智能体](https://thenewstack.io/ai-agents/)现在可以自主扫描代码、编写漏洞利用程序并发起攻击，将发现漏洞到利用漏洞的时间平均缩短到15分钟以内，同时漏洞数量还在呈指数级增长。因此，对[可观测性](https://thenewstack.io/observability/)的投资比以往任何时候都更加至关重要。

幸运的是，AI也带来了机遇。[对话式AI可以帮助提升](https://aiskillsnavigator.microsoft.com/en-us)其他科技工作者在质量和安全事件响应方面的艺术、科学和商业能力。与此同时，智能体AI在根本原因分析以及支持从被动事件管理向主动事件管理转变方面非常有效。

毫无疑问，我在[Microsoft Ignite 2026](https://ignite.microsoft.com/en-US/sessions)现场交谈的每个人都在思考这个问题。当然，他们更兴奋的是能够率先体验刚刚宣布的功能并获得一些[免费认证](https://learn.microsoft.com/en-us/training/topics/ignite/microsoft-ignite-2026-certification-registration)，但听到关于可观测性的消息似乎让他们感到最宽心。因为坦率地说，安全一直很重要，而且感觉比以往任何时候都更加紧迫，但许多开发人员并不想一直为此操心。

今年Ignite大会的核心主题之一是企业技术栈各个层面的可观测性。因为当AI和智能体在各个功能部门和组织中规模化扩展时，信任、可见性和安全性比以往任何时候都更加关键，这不仅关乎技术战略，更关乎业务战略。从将治理扩展到智能体的 Agent 365 控制平面和 Perception 智能体安全系统，再到业务分析和 FinOps，微软旨在通过基于组织独特 IQ 的全套产品来解决这一企业挑战。

值得注意的是，人类工程师仍然是这一企业安全战略的核心，因为人类的雄心、智慧和信任是本次大会的支柱。

## 你的组织在AI时代的IQ是多少？

当AI几乎可以实现任何目标时，真正独特的价值主张来自于你的数据及其驱动的决策。上下文至关重要。

作为统一平台在Ignite上发布，[Microsoft IQ](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/work-iq) 可防止企业为每个智能体单独重建业务上下文。IQ 将组织上下文打包为四个层：

* **Work IQ**：来自人们工作方式的信号，包括电子邮件、会议、聊天、文件以及 CRM 和 ERP 记录。
* **Fabric IQ**：来自 Azure、亚马逊云科技（AWS）和 Snowflake 等平台的业务指标、语义模型、规则和运营数据，全部汇入 OneLake。
* **Foundry IQ**：精选的机构知识、政策和索引文档。
* **Web IQ**：外部的、低延迟、Token 高效的实时网络基础，与专有数据隔离开来。

IQ 与 [Microsoft AI (MAI) 模型](https://thenewstack.io/microsoft-mai-code-2/)配对，提供独特的企业数据上下文和底层智能，然后由 [Agent 365 Enterprise](https://www.microsoft.com/en-gb/microsoft-365/microsoft-365-enterprise) 进行治理、路由和计量。

## 人类智能体不应该在智能体时间工作

AI的一个承诺是智能体将24/7、365天全天候工作，这样你的团队就不必如此了。而且，如果有人被叫醒，也不会是因为误报或轻而易举解决的小问题。现在，SRE和安全工程师比以往任何时候都更应该感受到他们的工作具有影响力.

微软的始终在线产品是 Agent 365，这是一个集中式的可观测性和控制平面，目前管理着微软以及 OpenAI、Anthropic、AWS、Databricks、Snowflake 和 Salesforce 等第三方平台上的超过5000万个 AI 智能体。

AT&T 是 Agent 365 的早期采用者，目前已接入 60,000 个智能体。Ignite 上演示的一个案例是无线销售智能体，它帮助人类销售人员向客户推荐合适的套餐。在后台，Agent 365 在[微软的身份验证平台 Entra](https://techcommunity.microsoft.com/blog/appsonazureblog/what-is-microsoft-entra-and-why-use-it/4262826) 中为该智能体赋予了唯一的身份，以便管理员可以像管理任何其他用户一样对其进行治理。

然后，每个工具、资源、人类用户和 AI 模型都会汇入一个智能体地图，该地图使用红线突出显示异常和错误，从而更容易排查到具体的智能体及其连接。Agent 365 中的行动中心（Action Center）随后将所有这些数据汇集在一起，在建议下一步行动之前对警报进行分组和优先级排序。这包括针对被遗忘的智能体的警报和可定制的清理功能。

“这个本体论非常重要，因为当你大规模运营智能体时，你需要既了解它们在做什么，又了解它们不应该做什么，将智能体的意图与其实际执行的结果相匹配，以便你能够在整个企业中采取适当的行动，”AT&T 首席技术官 [Jeremy Legg](https://www.linkedin.com/in/jeremylegg/) 在 Ignite 主旨演讲台上解释道。

“被遗忘的智能体可能会变成失控的智能体。把它们想象成数字员工。你如何监控它们在做什么，同时又知道它们保持着对你的系统、你的特权、你的访问层以及你的身份验证的访问级别？”他继续说道。“因此，你必须具备与这些智能体相关的可观测性，并且能够大规模采取自动化行动，以便你既能管理网络安全方面，又能管理成本。”

无论是独特的现象还是 2027 年趋势的征兆，[Agent 365 包含成本管理和业务分析功能](https://techcommunity.microsoft.com/blog/ai-finops-blog/introducing-microsoft-agent-365-business-analytics-turn-ai-investment-into-busin/4574149)，适用于微软和连接的非微软 AI 工作负载，这是将 AI 支出与实际业务用例挂钩的大胆尝试。Agent 365 业务分析目前包含在 [Frontier 租户管理的早期访问计划](https://www.microsoft.com/en-us/copilot/resources/frontier-it-admins)中。它将 6,000 多个业务用例的支出和使用情况与业务价值联系起来，跟踪辅助工时、美元价值、成功率和客户满意度等指标。这包括备受瞩目的 [Copilotforce](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/salesforce-admin-published-federated-connector) 公共预览版，它通过 Salesforce 模型上下文协议 (MCP) 将客户数据、操作和实时 CRM 上下文直接引入 Copilot。

“对于你们所有的 CTO 和 CIO 来说，这个功能是用来取悦你们的 CFO 的。你们被问过多少次关于 Token 成本的问题？”Legg 评论道。“你需要将可见性反馈给业务，以便不仅对成本透明，而且对你为公司产生的利益和收入也透明。你不想去猜这些数字。”

## AI 如何感知你的系统？

“我们的使命是将攻击者合法使用的相同技术交到防御者手中，”负责AI安全的总裁兼首席安全架构师 [Aleš Holeček](https://www.linkedin.com/in/ale%C5%A1-hole%C4%8Dek/) 在 Ignite 主旨演讲中介绍专为 AI 构建的微软网络安全堆栈时说道——其中包括 [Defender](https://www.microsoft.com/en-gb/microsoft-365/microsoft-defender-for-individuals)、Entra、[Purview](https://learn.microsoft.com/en-us/purview/purview) 和 [Sentinel](https://learn.microsoft.com/en-us/azure/sentinel/overview)，以及 500 个安全“连接器”。“但检测是不够的。遭受攻击时，你需要以机器的速度采取行动，这就是我们安全产品组合中的执行器所做的。”

结果如何？每天产生超过 165 万亿个信号。但当然，仅凭这一点只会增加 SRE 和安全工程师已经听到的无法采取行动的噪音。

现已正式全面推出的 [Microsoft Perception](https://www.microsoft.com/en-gb/security/business/microsoft-perception-agentic-system) 是全新的人工智能安全系统，它建立在微软和各个组织的威胁情报结合的基础之上，Holeček 解释说，该系统随后会启动红、蓝、绿智能体团队，模仿人类团队在“智能体可以推理并采取行动的实时、Token 高效的安全上下文中”做出响应。每天，我们都会评估此上下文的精确度和召回率，以便智能体能够对重要的事情采取行动。堆栈顶部是智能体、测试平台和模型。专门的智能体协同工作以提供保护和安全成果。

绿队是修复者。微软AI安全企业副总裁 David Weston 解释了工程师如何为智能体团队创建要遵循的剧本，从而实现对时间和成本控制的可见性。在 Ignite 上，他演示了他最喜欢的剧本，其中包括威胁情报智能体、侦察智能体以及检测、编写和评估姿态的网络应用渗透测试智能体。

“所有这些结合在一起，以一种非常简单的方式完成复杂的任务，”Weston 评论道。“我称[这]为前沿工程师收件箱（Frontier Engineer’s Inbox）。这是一个看板，你可以在其中管理智能体、查看哪些智能体需要人为干预或人类输入、委派任务并进行理解。同样重要的是，我们有 FinOps 仪表板，它显示了运行了哪些智能体、它们的成本是多少，以及最重要的是结果。所有这些都在 Agent 365 中进行传播。”

在预览版中，Perception 和 Agent 365 都为每个受管智能体（包括本地智能体）配备了动态智能体风险（Dynamic Agent Risk）。这个特定的智能体会将运行时、暴露面和潜在爆炸半径结合起来，实时重新计算每个智能体风险。它还将相关事件汇集到一个单一仪表板中。传统上，AI 安全警报与标准安全工作流是孤立的。不过，动态Agent风险将跨团队和微软套件的事件链接起来，使团队能够在他们已经工作的地方进行调查，并持续绘制影响和爆炸半径图。

随着安全和网站可靠性工程师面临前所未有的挑战，定制工作流并提高对其已经使用的工具的可见性至关重要——而不是强迫他们适应新工具来增加他们的认知负荷。2027年智能体可观测性的未来取决于使人类能够从噪音中听清指令，以管理整个企业堆栈中的风险。

## 从单一提示词到自主舰队

科技行业已迅速从提示词工程转向监督智能体舰队。随之而来的是，Copilot 已从问答（QnA）演变为将复杂的跨应用任务移交给 [Cowork](https://www.microsoft.com/en/copilot/features/cowork)。

这项 Copilot 功能是微软员工在 Ignite 上最兴奋的事情，它通过并行子智能体和切换模型执行多步骤委派。甚至连非开发人员的微软员工也在谈论使用 Cowork 启动 PowerPoint 演示文稿、仪表板和跟踪器；几个人告诉我，这是让拥有约 20,000 人的活动顺利运行的关键——尽管旧金山的天气非常疯狂。

当然，如果没有可见性，这些由公民开发者构建的应用和智能体就会成为又一个影子 IT 风险。通过将 Copilot Code 与 Copilot Managed Runtime、Entra 身份和 Agent 365 注册表绑定，每个应用和智能体都有一个人类所有者，并具有生命周期治理和审计跟踪功能。

此外，所有这些智能体任务都在后台持续运行，Autopilot 全天候 365 天为你的团队运行——拥有自己独特的 Entra 智能体 ID 以实施最低权限访问，以及一个中央行动中心来检查 Autopilot 的例程、标记异常行为并立即暂停。

幕后是 [Microsoft Foundry](https://azure.microsoft.com/en-gb/products/ai-foundry)，首席执行官萨蒂亚·纳德拉（Satya Nadella）称其为现代工程的生产工厂，随着我们从单独的软件工件转向能够持续生产、测试和精炼智能体的整个工厂，缩小了从试点到生产的差距。Foundry 位于 [Azure Kubernetes 服务 (AKS)](https://azure.microsoft.com/en-gb/products/kubernetes-service) 之上，提供强化、隔离的基础设施，让个人、团队和整个组织能够大规模运行模型和智能体，而不牺牲控制权。

因为主动工作需要在整个组织范围内进行主动防御。

## 错过了？今年 Ignite 的热门演示

当然，每个人都想亲眼看到这一切的实际运作。以下是 2026 年广播中最受欢迎的演示，我们认为 *The New Stack* 的读者会想观看：

依然感到 FOMO（害怕错过）？你现在可以[按需观看](https://ignite.microsoft.com/en-US/sessions)大部分活动——以及我们一些精彩搞笑的直播解说。你还可以注册，以便第一时间了解 [2027 Microsoft Build](https://build.microsoft.com/en-US/home) 的举办时间，这样就不会错过下一场活动。