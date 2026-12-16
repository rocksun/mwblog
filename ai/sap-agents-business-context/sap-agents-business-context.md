<!--
title: SAP已经掌握了什么
cover: https://cdn.thenewstack.io/media/2026/12/9b1df2e6-img_5739-1024x768.jpg
summary: 本文探讨了SAP如何利用其深厚的企业业务上下文和知识图谱来赋能AI智能体。尽管SAP掌握大量核心系统数据，但面对分散的外部数据源和隐性企业知识，SAP正通过收购、本体管理器和公司记忆等工具来构建完整的上下文层，以解决AI的一致性和准确性难题。
-->

本文探讨了SAP如何利用其深厚的企业业务上下文和知识图谱来赋能AI智能体。尽管SAP掌握大量核心系统数据，但面对分散的外部数据源和隐性企业知识，SAP正通过收购、本体管理器和公司记忆等工具来构建完整的上下文层，以解决AI的一致性和准确性难题。

> 译自：[What SAP already knows](https://thenewstack.io/sap-agents-business-context/)
> 
> 作者：Frederic Lardinois

**SAP关于管理企业AI智能体的策略**基于一个直接的论据：该公司还运营着许多客户实际开展业务的系统，因此其智能体应该比任何通用模型都更了解这些业务。

这是*The New Stack*在拉斯维加斯10月举办的[Connect大会](https://www.sap.com/blogs/top-sap-connect-2026-announcements)上与SAP高管几乎每次对话中都会提及的一个论点，会上SAP推出了针对财务、采购和企业日常运营其他部分的新一批[Joule](https://thenewstack.io/sap-sapphire-ai-context/)助手。

但许多企业仍然对将这项工作交给语言模型持谨慎态度。

正如[SAP Autonomous Suite](https://www.sap.com/products/business-applications.html)总裁兼首席产品官[Manoj Swaminathan](https://www.linkedin.com/in/manojswaminathan/)在Connect大会的一次采访中所指出的那样：“人们的恐惧是因为这些是语言模型；它们的推理能力非凡，但无法提供一致性，对吧？那么作为企业，你如何在不妥协推理智能的情况下提供一致性？这正是这个上下文层真正所提供的。”

然而，尽管SAP对公司的运营了解很多，但它仍然只创建和管理了整体业务上下文的一部分。

毕竟，相当多的数据往往也存在于 Salesforce、Snowflake 以及通常是自主研发的系统中——并且使一家公司与众不同的大部分定义属于客户，而不是 SAP。此外，公司中一些最有用的知识根本从未被记录下来。

> “没有一个供应商会声称或能够声称拥有整个客户的数据重力。它是高度分散的。” —— Irfan Khan

正如SAP负责数据和分析的总裁兼首席产品官[Irfan Khan](https://www.linkedin.com/in/irfan-ak-khan/)告诉*The New Stack*的那样：“没有一个供应商会声称或能够声称拥有整个客户的数据重力。它是高度分散的。”

## SAP已经掌握了什么

Swaminathan表示，SAP拥有的上下文远远超出了其公共API所公开的内容。公司的[知识图谱](https://www.sap.com/products/artificial-intelligence/knowledge-graph.html)和本体还借鉴了其数据模型、它们之间的关系以及代码中的业务规则，包括SAP未发布的私有方法和API。SAP表示，该图谱目前[映射了超过 700 万个数据字段](https://news.sap.com/2026/10/sap-connect-sap-puts-autonomous-enterprise-to-work/)。

开发者也可以利用这些上下文。例如，当他们在SAP的智能体开发环境Joule Studio中描述他们想要构建的内容时，它会使用相同的图谱来生成智能体或工作流，并从它连接的后端系统中继承用户权限。

SAP生成的数据仍然保留在其应用程序中，Swaminathan指出，SAP的智能体运行在这些应用程序之上，并不是为了取代它们。

“如果没有这一点，你就没有正确的上下文。那么在那个时间点上，你与任何公开的LLM都没有什么不同，这并没有什么高价值，对吧？”他说。

## SAP不拥有的数据

SAP[行业AI](https://news.sap.com/2026/10/industry-ai-deep-industry-knowledge-fde-measurable-value)总裁兼全球负责人[Dominik Metzger](https://www.linkedin.com/in/dominik-mark-metzger/)表示：“从来都不只是SAP，对吧？这里或那里总会有一个应用程序、一个遗留系统，对吧？”

在大多数情况下，SAP现在希望将所有这些非SAP数据留在原地。通过今年[收购](https://news.sap.com/2026/07/sap-completes-dremio-acquisition/)的Dremio，Business Data Cloud（SAP用于将SAP和非SAP数据汇集在一起的平台）可以通过共享的Polaris目录访问其他数据湖中的Apache Iceberg表，而无需复制它们。

Khan表示，将SAP数据复制到另一个平台的客户通常最终会在那里构建管道并重建其语义，然后他们的智能体才能使用它。

在我们的对话中，Khan举了一个例子：一家企业有一条客户记录，而另外15条记录实际上可能是同一个客户。你可以匹配并合并这些记录，但不久之后，另一个版本又会出现在不同的系统中。现在你需要制定一个规则来决定保留哪一个。

同样，续约智能体需要知道Salesforce中即将续约的账户与SAP中逾期发票的客户是同一个。

Khan说，SAP自己的主数据治理工具过去只为其核心ERP系统处理过这一点。这也是SAP[收购Reltio](https://news.sap.com/2026/05/sap-completes-acquisition-of-reltio/)的一个主要原因，Reltio的主数据软件是API优先的，并且带有针对制药和医疗保健等行业的预建模板。

Reltio现在已在[Business Data Cloud中普遍可用](https://www.sap.com/products/data-cloud/reltio.html)，它在SAP和第三方系统之间调解记录。

## SAP的本体，以及你的本体

“SAP有本体层吗？是的，我们有。客户有吗？是的，他们有。那么，你如何在所有这些之间建立桥梁呢？”Khan告诉*The New Stack*。

Khan说，SAP将提供其应用程序自带的定义，“但有大量的非SAP数据，我们并没有将其自然地映射到我们的本体层中。”

在Connect几周后于柏林举行的TechEd上，SAP发布了[Ontology Manager](https://news.sap.com/2026/10/sap-lakehouse-new-data-fabric-innovations-sap-bdc-autonomous-enterprise/)，这是Business Data Cloud的一个工具，允许团队为特定工作构建自己的知识图谱视图。测试版计划于2027年第一季度推出。

## 行业知识

Metzger的行业AI团队目前至少专注于SAP最大的客户，他们与客户一起构建这些定义。

在我们的对话中，Metzger以一家制药客户为例，该客户花了两周时间与前沿模型公司接触，仅仅是为了解释批次生产是如何运作的。只有在这两周之后，双方才能开始讨论客户实际想要构建的内容。

“我们对领域的超复杂内容非常非常了解，对吧？因为我们实质上在这些垂直行业中重塑了流程几十年，”Metzger说。

默认情况下，他的团队仅通过前沿部署工程师（forward-deployed engineers）进行工作。Metzger解释说，一个典型的项目始于与客户一起定义问题的2到4周时间，接着是在客户自己的环境中构建价值证明（proof of value）的另外8到12周。

“我总是告诉我们的客户，这在技术上是免费的，但你投入了很大精力，对吧？因为你需要带上最顶尖的人才，是的，他们可能正忙于处理供应链中断，或者深陷于你的S/4HANA项目中。但尽管如此，没有他们，我们甚至无法开始，”他说。

与此同时，SAP的数据实验室为这些项目构建行业本体，并在某些情况下还训练模型。这通常意味着在合成数据上预训练一个开放权重模型，然后在客户自己的数据上进行后训练。

Metzger说，SAP在监管合规、物料清单或车间配置等前沿模型没有太多数据可供学习的领域这样做。不过，他承认这尚未实现大规模应用。

理想情况下，SAP随后可以为同一行业的下一个客户重复使用从这些合作中学到的东西（当然绝不共享任何数据），这应该会让每一次新的合作都进展得稍微快一点。

Metzger说：“如果我们最终在价值实现时间（time to value）上没有比任何前沿实验室或AI公司更好，那么‘需要更多行业深度、需要更多上下文’的很多假设也将化为泡影。”

## 谁在提问

大多数用户将在Joule中遇到所有这些上下文，Joule是SAP的AI助手，也是其智能体的门户。但构建Joule的团队负责人、SAP Business AI产品工程副总裁兼首席产品官[Ted Way](https://www.linkedin.com/in/tedway/)并不期望每个人都使用Joule。

“你应该身处你的数据重力中心。如果这意味着Microsoft Copilot、Google Gemini或任何此类工具，或者你自己的自主研发智能体，那就是你用户花大部分时间的地方。太棒了！你仍然在后台拥有Joule智能体的强大功能，你的智能体可以对其进行编排，”Way说。

例如，Copilot中的用户可能会询问逾期付款。然后，Copilot可以通过SAP的智能体网关（agent gateway），使用开放的Agent2Agent (A2A)协议将该问题移交给Joule催收智能体，然后Joule智能体针对SAP系统运行该问题并发送回答案。

当然，该Joule智能体仍然必须尊重原始用户被允许看到的内容。

“我们在这个会议上，也许你得到了用餐券，你走进餐厅。你用该餐券兑换餐厅礼品卡，然后你就可以在餐厅使用该礼品卡，”Way说。

就SAP而言，这意味着用户可能会带着Microsoft Entra Token进来，然后将其换成SAP自己的身份服务提供的Token。该Token将用户的访问限制带入SAP系统中。

## 多少上下文才算足够

然而，随着越来越多的这些智能体开始互相调用，编排智能体还必须从更多智能体中进行选择。

“在给智能体整个宇宙和一个非常精选的事物集之间存在着一种张力，对吧？如果我说这些是我唯一可以访问的五个智能体，那么我就限制了我的能力。但如果我说这里有十亿个智能体，我该如何对其进行推理，对吧？”Way说。

这些智能体调用的[模型上下文协议](https://modelcontextprotocol.io/)（MCP）服务器和其他工具也是如此。

他说：“像MCP服务器这样的东西可能会给你提供大量的上下文，你如何弄清楚设计MCP服务器的最佳方法以确保它是最高效的，对吧？”

例如，在[Reltio最近的一个演示](https://news.sap.com/2026/11/build-first-agentic-use-case-new-whitepaper-road-map-enterprise-ai/)中，客户成功智能体必须找到需要关注的续约账户。如果没有公司的业务定义，它返回了23个账户。有了这些定义，它返回了13个账户，并且根据SAP的说法，Token消耗减少了约25%，因为它知道在哪里寻找。

Swaminathan指出，Joule还在不同模型之间路由请求以保持低成本，当智能体转移到不同的模型时，提示词优化器（prompt optimizer）会针对该模型调整其提示词。

“我们还在进行缓存，这意味着对于类似的模型调用，我不会访问模型；我会访问缓存，”他说。

Metzger的行业AI客户的Token账单实际上是SAP的问题，他说。这些客户支付固定订阅费用；毕竟，这是基于SAP和客户商定项目能够交付的价值，然后SAP提取该价值的10%到30%。

正如他所指出的，使用哪个模型以及一项工作消耗多少Token随后变成了“一个工程问题，而不是客户问题”。但这同时也意味着要让这项业务运作起来，“我们必须在降低Token成本的同时提高准确性。”

## 没有被写下来的内容

还有所有从未被记录下来的知识。Swaminathan说，每个Joule智能体都保留着关于特定用户如何与其合作的自身记忆。但公司所知道的相当大一部分存在于任何单一智能体之外，并且通常足够存在于任何系统之外。

> “如果你是一名销售人员，你如何当场决定给予比记录在案的折扣惯例更多的折扣？所以这些知识只存在于那个销售人员身上。” —— Manoj Swaminathan

“如果你是一名销售人员，你如何当场决定给予比记录在案的折扣惯例更多的折扣？所以这些知识只存在于那个销售人员身上。你如何把这个带进来，对吧？”Swaminathan说。

销售系统只记录了该销售人员最终收费的价格。一年后，当同一个客户面临续约时，智能体将无法知道当初为什么会有这个折扣。

这就是SAP现在希望通过[Company Memory](https://www.signavio.com/company-memory/)捕捉的那种机构知识，这是一个针对不绑定于任何单一智能体的政策和专有技术的层。Swaminathan表示，SAP的客户表现出浓厚的兴趣，但目前它仍处于封闭测试阶段。