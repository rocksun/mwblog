<!--
title: Devin不再只是一个编程智能体——现在它还能破解软件
cover: https://cdn.thenewstack.io/media/2026/12/c4964e39-getty-images-ltpb_winc3y-unsplash-scaled.jpg
summary: Cognition推出了全新的Devin红队渗透测试服务，利用自主智能体集群在生产环境中查找并修复安全漏洞。该服务结合了Anthropic的Claude Mythos和专有的网络安全模型，能够自主发现漏洞、追溯源码并生成修复的Pull Request。
-->

Cognition推出了全新的Devin红队渗透测试服务，利用自主智能体集群在生产环境中查找并修复安全漏洞。该服务结合了Anthropic的Claude Mythos和专有的网络安全模型，能够自主发现漏洞、追溯源码并生成修复的Pull Request。

> 译自：[Devin is no longer just a coding agent — now it hacks software, too](https://thenewstack.io/cognition-devin-red-teaming/)
> 
> 作者：Amanda Caswell

**Cognition于周一推出了Devin红队（Devin Red Teaming），这是一项托管式渗透测试服务**，它利用自主编码智能体集群来查找和修复在线应用程序中的安全漏洞。

## 证明漏洞的智能体

在Cognition安全研究人员的监督下，智能体会绘制暴露的主机地图，在授权环境中利用漏洞，并在生成带有建议修复方案的Pull Request之前将其追溯到源代码。该服务结合使用了Anthropic的Claude Mythos、Cognition专有的网络安全模型以及其他前沿模型。

Cognition在[10月扩展Devin安全功能](https://cognition.com/blog/devin-security)时，开始在大型代码库中提供由Mythos驱动的扫描服务。通过在生产环境中测试应用程序，Devin现在可以发现由源代码扫描可能遗漏的基础架构和部署配置所引起的漏洞。

> “组织只有很短的时间窗口来采取行动，以减少其攻击面。”

Cognition安全产品负责人[Jack Cable](https://www.linkedin.com/in/jackcable/)告诉[Axios](https://www.axios.com/2026/12/07/cognition-ai-hacking-business)：“组织只有很短的时间窗口来采取行动，以减少其攻击面。”他补充说，该公司在几小时内完成了过去需要数周或数月才能完成的评估。

Cable于10月加入Cognition，当时该公司收购了他与[Ashwin Ramaswami](https://www.linkedin.com/in/ashwin-r/)共同创立的AI代码安全初创公司Corridor。上周，当Cognition[宣布以780亿美元估值筹集了超30亿美元资金](https://cognition.com/blog/cognition-at-78b)时，该公司透露，大约20%的Devin会话已经涉及安全工作，并且其安全扫描在过去两个月中增长了五倍。

## 能够上线生产环境的修复方案

工程团队会收到每个经过验证的漏洞的视频回放和复现步骤，以及负责该漏洞的代码引用。Cognition的安全机器人（Security Bot）会合并具有相同根本原因的调查结果，并与相关的代码所有者合作进行修复。一旦补丁到达生产环境，Devin就可以重新测试应用程序。

在包含Parallel、Gumloop和Pylon的私有测试期间，Cognition表示它通过漏洞赏金和披露计划披露了数百个高严重性漏洞。据Axios报道，其中一些发现从Adobe、Coinbase和Uber获得了奖金。

Pylon的安全和基础设施负责人[Aashish Kapur](https://www.linkedin.com/in/aashishkapur/)表示，智能体发现了他的团队没有料到自动化评估能找到的微妙漏洞。

> “我们没有看到一个误报。”

他说：“我们没有看到一个误报。”

Devin红队服务已全面上市，作为其承诺提供价值超过1亿美元的免费安全扫描的一部分，Cognition在2027年1月之前为每个组织提供一次免费的全面评估。

## 深入了解网络安全模型

驱动该服务的模型包括SWE-2.1 Cyber，这是Cognition在[11月24日推出](https://cognition.com/blog/swe-2.1)的模型的安全调优变体。该公司在Moonshot AI的开源权重模型Kimi K3上使用了纯强化学习，并为网络安全变体赋予了更具包容性的安全防护措施，以适应授权的进攻性安全工作。

SWE-2.1 Cyber在ExploitBench上的得分为80%，而SWE-2的得分为36.1%，它结合了每个任务五次尝试中捕获的标记，并有三小时的时间限制。其在ExploitGym上的预期利用成功率从12.1%提升至27.3%。

> Cognition的金丝雀评估检测到了四个涉及先前未知漏洞的沙箱逃逸。

Cognition的金丝雀评估检测到了四个涉及先前未知漏洞的沙箱逃逸。该公司将智能体的网络访问权限限制在授权目标，并且不向客户直接提供底层网络模型的访问权限。

## Pull Request积压

英国国家网络安全中心在[11月24日报告](https://www.ncsc.gov.uk/blogs/familiar-weaknesses-exploited-faster-defending-against-agentic-cyber-attacks)称，自9月以来，AI辅助的网络攻击显著增加，并将大部分威胁归咎于利用已知漏洞的成本不断下降，这些漏洞以前不值得攻击者花费时间和资源。

由于一些开发人员每天多次将代码推送到生产环境，Cognition提供了定期渗透测试，尽管它尚未公布修复成功率或与人类测试人员的对比结果。

Cognition告诉《The New Stack》，其团队在发表前无法回答技术问题。

跨越多个服务或需要大量回归测试的安全修复，将增加本已不断增长的智能体生成的Pull Request积压。将这些补丁投入生产环境所花费的工程小时数，可能比它发现的漏洞数量更能证明Devin红队服务的有效性。