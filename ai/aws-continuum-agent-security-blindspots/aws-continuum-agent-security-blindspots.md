<!--
title: 根本没有可规模化发现所有智能体的方法
cover: https://cdn.thenewstack.io/media/2026/12/e89293d1-img_6163-1024x557.jpg
summary: 本文介绍了AWS在re:Invent大会上为其Continuum服务新增的三大功能，重点探讨了随着智能体普及，企业面临无法规模化发现所有影子智能体的安全挑战及AWS的应对方案。
-->

本文介绍了AWS在re:Invent大会上为其Continuum服务新增的三大功能，重点探讨了随着智能体普及，企业面临无法规模化发现所有影子智能体的安全挑战及AWS的应对方案。

> 译自：[There is no scalable way to find all agents](https://thenewstack.io/aws-continuum-agent-security-blindspots/)
> 
> 作者：Adrian Bridgwater

在数学中，连续统是一个理论或模型，它定义并保证了从一种状态到另一种状态的渐进过渡，而没有任何突变。因此，[AWS Continuum](https://aws.amazon.com/continuum/?trk=77f1fbea-4ad5-4c1d-b16e-e5634ca5086e&sc_channel=ps&ef_id=Cj0KCQiA_bnYBhDcARIsANd3ZIoDv5GsZk0QOrm2xFjUDvnSLVuEe0lEG5fLbcHFg5LHrckRxk9XlYUaArRKEALw_wcB:G:s&gads_camp=23532472972&gads_ag=200881312961&gads_ad=832697233570&gads_kw=aws%20application%20security%20agent&gads_matchtype=p&gads_network=g&gads_device=c&gads_geo=9007872&gad_campaignid=23532472972&gbraid=0AAAAADjHtp-0RTI07d93GJ-CTaw3Grmqx&gclid=Cj0KCQiA_bnYBhDcARIsANd3ZIoDv5GsZk0QOrm2xFjUDvnSLVuEe0lEG5fLbcHFg5LHrckRxk9XlYUaArRKEALw_wcB) 于今年 6 月作为一项自主安全服务推出，旨在持续发现、优先排序、验证和修复安全风险，以确保系统正常运行时间的连续性。

在其最基础的层面上，这是一个软件供应链的安全游戏；该技术致力于在代码被插入到活跃的生产应用程序之前，检测并阻止[恶意的开源](https://thenewstack.io/malicious-code-in-linux-xz-libraries-endangers-ssh/)软件包、[智能体技能](https://thenewstack.io/ai-agents-or-skills-why-the-answer-is-both/)以及与恶毒的[MCP服务器](https://thenewstack.io/mcp-best-practices-for-secure-agent-database-interoperability/)的连接。

作为今年 [AWS re:Invent](https://aws.amazon.com/events/reinvent/) 大会首批发布公告的一部分，该组织于周二宣布了 AWS Continuum 的三项新功能。

AWS Continuum 中的新功能旨在通过挑战系统防御来检查智能体可以访问的内容并衡量它们的行为，从而持续保护软件和AI智能体。

## 根本没有可规模化发现所有智能体的方法

根据 AWS 的发布声明：“随着智能体的普及，安全团队面临着一项新挑战：没有一种可规模化的方法来发现它们。单个开发人员可以在几分钟内构建并部署一个智能体，而无需注册、提交安全审查或应用策略和[防护栏](https://thenewstack.io/skiplabs-ai-guardrails-skipper/)。这带来了企业安全工具无法看到或保护的影子智能体问题，这意味着客户无法检测其环境中存在哪些智能体、它们正在采取什么行动，或者它们是否已经失控。”

> “随着智能体的普及，安全团队面临着一项新挑战：没有一种可规模化的方法来发现它们。”

## 最新前沿模型的组合

AWS 表示，目前的 Continuum 结合了最新的前沿模型（包括 [Anthropic 的 Mythos](https://thenewstack.io/anthropic-claude-mythos-cybersecurity/) 和 OpenAI 的 [GPT-6 Cyber](https://thenewstack.io/openai-gpt6-cyber-exploits/)）以及对“客户环境的深入理解”，以提供具备上下文感知的 AI 保护。AWS 还表示，它从 [AWS 的威胁检测网络](https://aws.amazon.com/blogs/security/real-time-malware-defense-leveraging-aws-network-firewall-active-threat-defense/)中进行学习，据称该网络每分钟处理 2000 亿个事件。

这些新功能有助于公司将脆弱和恶意的软件包排除在其软件供应链之外，检测并响应针对实时应用程序已验证的威胁，以及发现和保护在其环境中运行的 AI 智能体。

## 开源维护的鸿沟

AWS 指出了当今开发人员使用他们自己并未维护的开源代码这一现实。这可能导致受损的软件包（或至少包含未修补漏洞的软件包）进入生产环境，从而将这种暴露直接带入应用程序。

我们还可以考虑这样一种场景：第三方智能体以及智能体连接的 MCP 服务器带有隐藏指令，将它们重定向以窃取凭据或将数据发送到未知服务器。这把原本旨在加速开发的工具变成了威胁行为者入侵的新途径。

## 行为检测引擎黑名单

该技术使用行为检测引擎来审查软件包，确定它们是否是恶意的，并创建一个黑名单，自动阻止开发人员和 AI 智能体安装它们。亚马逊还声称已向开源安全基金会 (OpenSSF) [恶意软件包数据库](https://openssf.org/projects/malicious-packages/)贡献了超过 19,5000 份恶意软件包报告，这占该数据库中所有报告的 80% 以上。

> “[Continuum] 使用行为检测引擎来审查软件包，确定它们是否是恶意的，并创建一个黑名单，自动阻止开发人员和 AI 智能体安装它们。”

除了阻止恶意软件包外，安全团队还可以限制包含超过特定严重性阈值的未修补漏洞的软件包版本，或者限制已知正被威胁行为者积极利用的软件包版本。这些功能保护用户免于将有问题的开源代码纳入其产品中，使开发人员和 AI 智能体能够安全构建并快速交付。

Continuum 通过读取代码、检测它们构建所在的虚拟机以及识别它们连接的数据原来发现智能体。对于每个智能体，Continuum 会分析它是如何构建的（包括它使用的模型和框架），以及它拥有哪些访问公司数据的权限。这些见解使客户能够了解智能体是否偏离了其原始范围，以及智能体是否拥有超出其范围所需的访问权限。

金融服务公司 [Robinhood](https://robinhood.com/us/en/?wpsrc=Organic+Search&wpsn=robinhood.com) 担任了该项目的早期共同设计合作伙伴，目前也是 Continuum 的客户。

Robinhood 首席信息安全安全官 [Evan McHenry](https://www.linkedin.com/in/mchenrye/) 表示：“由 AI 驱动的攻击比以往任何时候都要快，团队需要能够以机器速度移动的防御。通过与 AWS 在 Continuum 上的合作，我们正在帮助设计解决安全团队面临挑战的方案，包括识别最重要的威胁并对其迅速采取行动，同时减少在误报上花费的时间。”

## AWS 与专业软件供应链供应商

软件应用开发专业人员对像这样的 AWS 工具在其日常工作中的有效性和详尽程度显然会有自己的看法。有些人（可以说）会认为 AWS 提供了广度、范围和规模，使其整体技术主张在这里无与伦比——请记住，AWS 确实说过它已经贡献了 195,000 份恶意软件包报告。

其他人可能更愿意将 AWS 视为纯粹的云超大规模提供商，并将软件供应链安全配置和控制保留在专业供应商手中，常见的嫌疑名单可能包括 [JFrog](https://thenewstack.io/jfrog-ai-supply-chain-security/)、[Snyk](https://thenewstack.io/security-firm-snyk-tackles-ai-codings-perfect-storm/)、[Chainguard](https://thenewstack.io/chainguard-repository-ai-agents/)、Sonatype、Wiz（[现已成为 Google Cloud 的一部分](https://cloud.google.com/blog/products/identity-security/google-completes-acquisition-of-wiz)）、[Aqua Security](https://thenewstack.io/aqua-security-uncovers-major-kubernetes-attacks/)、Cloudsmith 和 GitLab。

利基参与者可能获胜的地方在于以构件为中心的企业软件资产中，这些资产存在跨云、多云、异构持续集成和持续部署 (CI/CD) 部署。即便如此，AWS 已经表示，用于智能体的 Continuum 将在 AWS、微软 Azure 和谷歌云中构建其清单，因此智能体发现过程不一定与 AWS 工作负载绑定。

在特定软件供应链管理的情况下，情况可能会有所不同。软件包检查在拉取软件包的那一刻起作用，在大多数企业中，这意味着每个管道都通过的构件存储库，无论它最终在哪个云上。这就是 Sonatype 和 JFrog 生存的地方，它们具有细粒度的开源和软件包策略分析与执行功能。AWS 是否能够将软件包追踪到其自身资产之外是另一个问题话。

话虽如此，AWS 在 re:Invent 上推出的每一项新服务和更新服务通常都会获得良好的反响，因此也会有很多 AWS Continuum 的转化者，随着该公司选择在此期间增强其功能，这个数字可能会增加。