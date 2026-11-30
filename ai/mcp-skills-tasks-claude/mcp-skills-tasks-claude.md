<!--
title: MCP两周年之际，Claude迎来MCP技能与更强的长任务支持
cover: https://cdn.thenewstack.io/media/2026/03/2777d715-img_2911-1024x768.jpg
summary: MCP迎来两周年之际，Anthropic宣布Claude全面支持基于MCP的技能、长效任务处理及文件上传等新功能，旨在助力智能体实现更高程度的自主协作。
-->

MCP迎来两周年之际，Anthropic宣布Claude全面支持基于MCP的技能、长效任务处理及文件上传等新功能，旨在助力智能体实现更高程度的自主协作。

> 译自：[As MCP turns two, Claude gets Skills over MCP and better support for long-running tasks](https://thenewstack.io/mcp-skills-tasks-claude/)
> 
> 作者：Frederic Lardinois

Anthropic于周二迎来了模型上下文协议（MCP）的[两周年纪念日](https://thenewstack.io/wp-admin/post.php?post=22844591&action=edit)，并为Claude带来了对MCP技能、长效任务以及通过MCP进行文件上传的支持。

[基于MCP的技能（Skills over MCP）](https://modelcontextprotocol.io/extensions/skills/overview)允许MCP服务器与其工具一起发布技能，现已推出公开测试版；而任务（Tasks）——[最初于10月作为测试版登陆Claude Code](https://code.claude.com/docs/en/mcp)——以及启发（Elicitation）现已全面可用。文件上传功能也将很快推出。

这三项功能都旨在帮助智能体更自主地工作更长时间，据协议维护者称这也是该项目在第二年的主要发展方向。Anthropic在公告中表示，这些功能让Claude可以将MCP服务器更像另一个智能体一样对待，从中学习并向其委派工作。

Anthropic的MCP首席维护者Den Delimarsky告诉The New Stack：“你拥有了长效任务、事件、文件上传与下载、基于MCP的技能，所有这些功能现在协同工作，开启了完全不同的应用场景。”

![](https://cdn.thenewstack.io/media/2026/11/32b12756-mcp-timeline-1024x913.png)

图片来源：MCP项目。

### 从早期采用到智能体

Anthropic于2024年11月[首次推出MCP](https://www.anthropic.com/news/model-context-protocol)时，该协议能否成功尚不确定，Anthropic的MCP联合创造者兼主要维护者David Soria Parra表示。他说，第一年主要关乎采用率。

Anthropic表示，MCP SDK现在的每月下载量超过7.0.0万次（高于[7月报告的4亿次](https://claude.com/blog/bringing-mcp-2026-07-28-to-claude)），并且现在有超过10,000个用于Claude的MCP连接器。[claude](https://claude.com/blog/bringing-mcp-2026-07-28-to-claude)

众所周知，MCP经历了令人印象深刻的采用曲线，到其一周年时，人们清楚地认识到不仅需要一个开放协议，而且它仍然有很多痛点，特别是对于在大规模生产中部署它的公司而言。

作为对这一情况的回应，MCP团队在今年早些时候发布了[2026-07-28版本的规范](https://blog.modelcontextprotocol.io/posts/2026-07-28/)，该规范[从协议中删除了会话](https://thenewstack.io/mcp-release-candidate-rewrite/)并使其无状态——因此，例如在标准负载均衡器后面运行变得容易得多。

与此同时，Claude Code也越来越受欢迎，很明显行业需要智能体，Soria Parra说。然而，MCP推出时并没有内置专为智能体构建的基本图元。但正如Soria Parra所指出的，这是MCP背后开发哲学的一部分。

Soria Parra告诉The New Stack：“MCP从不试图预测未来走向，而是试图在人们当前所处的位置与他们会合，这就是为什么我们从一开始就没有智能体图元，只有工具和资源。”

![](https://cdn.thenewstack.io/media/2026/11/f6ad4a03-agntcon-mcpcon-amsterdam-1024x683.jpg)

Anthropic的David Soria Parra在2026年欧洲AGNTCon+MCPCon大会上。图片来源：AAIF。

### 为自主智能体构建

然而，现在智能体无处不在，MCP社区对此做出了反应。

Delimarsky说：“在过去的一年中，我们看到世界从‘假定始终有人在键盘前’的期望，转变为‘智能体现在正在自主执行任务’的世界。”

例如，当MCP首次推出时，其授权流程仍然假定用户会在场并始终点击同意按钮。随着智能体被广泛使用，情况已不再如此。通过MCP团队与Okta等人共同合作开发的[企业托管授权扩展（Enterprise-Managed Authorization extension）](https://modelcontextprotocol.io/extensions/auth/enterprise-managed-authorization)，管理员现在可以为其所有用户一次性授权一个MCP服务器。

Delimarsky说，该团队目前还在开发工作负载授权授权（Workload Authorization Grant, WAG），这是一个针对需要自行访问第三方服务的智能体的标准。

他说，就像MCP的大多数近期新增功能一样，这项工作并不是由维护者决定他们想要构建什么开始的：“它实际上来自我们看到的不断变化的实际行业需求。”

### 长效任务与启发

在现已在Claude中全面提供的MCP功能中，包括[任务（Tasks）](https://modelcontextprotocol.io/extensions/tasks/overview)和[启发（Elicitation）](https://thenewstack.io/how-elicitation-in-mcp-brings-human-in-the-loop-to-ai-tools/)。任务允许MCP服务器在后台启动一个长效作业，并在完成后进行回报，而启发则允许服务器暂停并请求用户输入。

Soria Parra表示，开发者寻找处理这些长效操作的方法已经有一段时间了。“人们有效地使用MCP服务器不仅是为了提供作为单一操作的工具，而是有效地暴露功能齐全的智能体。”

![](https://cdn.thenewstack.io/media/2026/11/e9d742ce-screenshot-2026-11-24-at-9.43.06-am-1024x488.png)

图片来源：Anthropic。

这意味着Claude Code中的开发者可以例如要求MCP服务器调查失败的CI运行。另一端的智能体可能会对此工作几个小时，一旦完成，聊天会话就会重新弹出答案。

Soria Parra认为，这更接近人们相互合作的方式，因为他们通常会启动某项工作然后等待工作完成，“而不是总是坐在那里与某物交互”。

他说，相当多的公司已经在内部使用任务，在这些公司中他们控制自己的运行环境，他预计随着Claude对该功能的支持，使用量将会上升。Anthropic表示，例如ZoomInfo就使用任务来执行以前需要用户多次提示词的账户和联系人研究作业。

服务器主要会使用启发在执行收费或不易撤销的操作之前，通过表单或链接获得用户的批准。例如，Supabase现在在创建付费项目之前与用户确认费用，而GitHub则要求用户输入仓库名称，然后智能体才能将其删除。

这两项功能现已在Claude和Claude Code中面向Anthropic的Pro、Max和Ultra计划用户全面可用，并正在向Team和Enterprise用户推出。

### 基于MCP的技能

基于MCP的技能（Skills over MCP）在9月成为官方MCP扩展，它将[智能体技能格式（Agent Skills format）](https://thenewstack.io/agent-skills-anthropics-next-bid-to-define-ai-standards/)引入了MCP服务器。服务器现在不仅可以提供其工具，还可以提供如何最好地使用它们的指令。

由于这些技能驻留在服务器上，开发人员在更新工具时可以随时更新它们，而用户无需安装任何东西。Claude也只有在实际需要时才会将技能加载到其上下文中。

Soria Parra认为这是长期以来引入MCP的最令人兴奋的功能之一。

他说：“如果你是一个Figma MCP server，你可以——我不知道他们是否这样做，但你假设可以支持设计师的技能和工程师的技能。”

由于许多MCP服务器已经要求用户登录，它们现在还可以提供针对特定用户或组织高度个性化的技能。Soria Parra说，这是插件无法做到的事情。

他说：“你完全可以想象一个只为你生成技能的MCP服务器。”

![](https://cdn.thenewstack.io/media/2026/11/ae88878e-screenshot-2026-11-24-at-9.42.51-am-1024x577.png)

图片来源：Anthropic。

Shopify、HubSpot和Atlassian是最早通过其MCP服务器提供技能的公司之一。例如，Shopify的技能指导Claude构建和更新商家的在线商店。

Soria Parra指出，将技能添加到MCP服务器相当容易，但在像Claude Code这样的客户端中支持它们则稍微困难一些。

Soria Parra说：“技能是引导模型的文本，这带来安全和批准方面的隐患，而这些才是困难的部分。通过MCP读取文件并将其交给上下文是容易的部分。确保安全可靠地完成它则要困难得多。”

基于MCP的技能现在已在Claude和Claude Code中可用，并默认对Pro、Max和Ultra计划的用户启用。Team计划的管理员必须首先启用它，对Enterprise计划的支持即将推出。

值得注意的是，Anthropic并不是唯一一家致力于此的公司。该扩展也已经在Microsoft的Foundry中提供预览版。

### 文件 uploads 即将推出

文件上传仍然是这些新功能中最具实验性的。

在Claude和Claude Code中，它们将很快向Pro、Max和Ultra计划的用户（以及符合条件的Team和Enterprise计划）推出，并且起初它们只能与Intuit和Dropbox的MCP服务器协同工作。

MCP扩展本身也仍然是一个草案，Delimarsky和Google的Wil St. Charles[在本月早些时候首次发布](https://blog.modelcontextprotocol.io/posts/exploring-file-uploads-and-downloads-in-mcp/)。

Delimarsky说，以前向MCP服务器发送文件是可能的，但那是“有点取巧的（hacky）”，因为它涉及将文件编码为base64并将其嵌入到工具调用中。这对于他最喜欢的一些MCP服务器处理的大型音频和视频文件不起作用。

他说：“我无法依赖base64和加载1.2GB的文件。”

通过新的扩展，文件永远不会通过模型的上下文。相反，服务器提供上传目标（通常是预签名URL），然后客户端直接通过HTTPS将文件发送到那里。

Delimarsky说，该团队在现有HTTP惯例之上构建了这一点，因为它“除非绝对必要，否则尽量不重复造轮子”。该协议也没有对文件大小设置任何限制（尽管服务器可以设置自己的限制）。

他说：“我们本质上没有内置任何限制，因为我们不知道。”

### 扩展作为测试平台

这三项功能都是MCP的扩展，而不是核心协议的一部分。这也意味着它们并非Claude所独有，Anthropic指出支持它们的服务器也可以在任何其他兼容的客户端中工作。

Delimarsky说这完全是刻意设计的，他将这一想法归功于Soria Parra：“添加东西很容易，删除它们非常困难。”他说，由于现在有如此多的MCP客户端和服务器在生产环境中运行，从核心协议中删除功能并破坏这些服务器“已经不再可以接受”。

扩展为团队提供了一种首先与合作伙伴尝试新想法的方法。其中一些以后可能会成为核心协议的一部分，但其他一些，比如[MCP Apps](https://thenewstack.io/anthropic-extends-mcp-with-an-app-framework/)，将永远保持为扩展，因为并非每个客户端都能支持它们。

Soria Parra说：“你需要一个HTML渲染界面，所以终端被排除了。”

团队对未能普及的功能有一些经验。Soria Parra说他是抽样（sampling）的坚定支持者，例如，这允许MCP服务器使用客户端的模型进行推理。

他说：“事实证明，由于各种原因，人们真的不想要那样。”

7月的规范[弃用了抽样](https://modelcontextprotocol.io/seps/2577-deprecate-roots-sampling-and-logging)（尽管它将继续工作至少另外12个月），Soria Parra指出，提示词（prompts）这一另一个早期MCP功能也已基本不再使用。

MCP的普及也意味着维护者现在会收到大量关于新功能的提案。“每个人都想把他们微小的用例塞进来，并带着完全为此完美的提案前来，这是一个选择的过程，”Soria Parra说。

他相信，来自Anthropic、Microsoft、Google、OpenAI和Amazon的核心维护者一直擅长挑选主要运行环境随后会采用的功能。但他确实承认，该小组在敲定[事件扩展（Events extension）](https://modelcontextprotocol.io/seps/3415-events-extension)等方面“有点慢”，例如，该扩展允许MCP服务器在发生事情时通知智能体。

Delimarsky和Soria Parra都强调，所有这些工作都是在公开工作组中进行的。例如，文件上传小组由Delimarsky和两位Google工程师领导，来自Microsoft和Dropbox（将是Claude中该功能的启动合作伙伴之一）的其他人也参与其中。

Anthropic去年12月[将MCP捐赠给](https://thenewstack.io/anthropic-donates-the-mcp-protocol-to-the-agentic-ai-foundation/)Linux基金会的智能体AI基金会（Agentic AI Foundation, AAIF）。Soria Parra表示，自那时起，项目的指导方式几乎没有改变，但中立的治理有助于推广采用率。

该基金会的副总裁Angie Jones在声明中表示，她“看着来自竞争公司的独立开发者和工程师将实际问题带回项目并共同解决”。

### MCP的下一步

至于下一步，Soria Parra强调团队并不是在试图预测事情的发展方向。流式传输在名单上，语音和其他模态也是如此，但总体想法是保持“仔细观察行业正在做什么”，然后将其标准化。

团队可能还会为Anthropic所称的编程化工具调用（其他人通常称为“代码模式”，code mode）增加更好的支持，在这种模式下，智能体编写调用其工具的代码，而不必一次调用一个。Soria Parra指出，这个想法已经存在了一年半多，但直到现在才广为人知。

他说：“事情发展得很快，但与此同时它们也比你预期的要慢。”

Delimarsky预计现实世界的应用也会塑造新的扩展。例如，事件支持推送、轮询和webhook交付。“我们不知道这三者中哪一个会最受欢迎，”他说。

Soria Parra指出，虽然主要的运行环境继续投资于MCP，但它们对支持哪些功能很挑剔。除了Claude之外，其他客户端将以多快的速度采用这些新扩展还有待观察。