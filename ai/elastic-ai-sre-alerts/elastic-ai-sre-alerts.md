<!--
title: 为什么Elastic在AI调查警报前为其配备自学习地图
cover: https://cdn.thenewstack.io/media/2026/12/7f38d1e5-screenshot-2026-12-16-at-17.09.50-1024x571.png
summary: 本文探讨了AI编码带来的警报泛滥问题，并介绍了Elastic如何通过为AI智能体提供自学习地图与知识图谱，帮助SRE团队高效过滤警报噪音、减少大模型幻觉，从而专注于系统可靠性建设。
-->

本文探讨了AI编码带来的警报泛滥问题，并介绍了Elastic如何通过为AI智能体提供自学习地图与知识图谱，帮助SRE团队高效过滤警报噪音、减少大模型幻觉，从而专注于系统可靠性建设。

> 译自：[Why Elastic gives its AI a self-learning map before it investigates an alert](https://thenewstack.io/elastic-ai-sre-alerts/)
> 
> 作者：Alex Wilhelm

**各大公司都想要所谓的*10倍员工***；也就是说，那些在AI赋能下，能够处理比大语言模型成为企业主力军之前数倍工作的员工。

差不多吧。

对于SRE（站点可靠性工程师）来说，如果他们的可靠性团队能够专注于增强系统的耐用性，而不是把时间（和公司预算！）浪费在追逐警报上，雇主们就会心满意足了。

> “许多企业都在艰难应对AI增强型软件开发所带来的挑战。”

Elastic产品管理副总裁 [Guido Deinhammer](https://www.linkedin.com/in/guidodeinhammer/) 在接受 *The New Stack* 采访时表示：“许多企业都在艰难应对AI增强型软件开发所带来的挑战，”他认为，更快的代码生成正导致运营团队“疲于维持系统运行，而无暇开展持续改进。”

这就是氛围编程（Vibe coding）带来的负面影响。

由于 [SRE的薪资并不便宜](https://www.levels.fyi/t/software-engineer/title/site-reliability-engineer?country=254)，简单地增加人手对许多公司来说可能并不现实。企业需要的是一种方法，让AI去对抗它所引发的警报浪潮，这样人类员工就可以专注于战略，而不必陷入琐碎的细节中。

Elastic构建了一个专门解决该问题的产品：一个名为 Elastic nightshift AI SRE 的智能体，它能帮助SRE处理噪音，从而提取出有效信号。Deinhammer的推广逻辑很简单：让 Elastic nightshift 智能体消除“设置警报规则、调查数十个误报警报、以及在作战室里花费数小时追踪复杂问题的繁琐工作”，以便让人类SRE能够“不断提升他们为企业创造的价值”。

构建一个AI SRE并非易事。（Elastic并非从零开始：Elastic nightshift 智能体运行在 Deductive AI 的强化学习引擎上，这是Elastic在2026年收购的一家初创公司。）Deinhammer认为，你需要提供一个智能体可以利用的知识图谱，一张系统地图，这样它就不会“在弄清楚事物如何组合在一起之前，花费时间和Token去处理实际问题”。Elastic nightshift 智能体还通过奖励决策树中的成功路径来进行学习，以便在未来更快地锁定问题的根本原因。

因此，Elastic作为AI SRE产品的发源地合乎情理；其搜索能力和处理可观测性数据的深厚功底广为人知，而这正是为智能体提供所需上下文所必需的。（Elastic称之为Context Engine上下文引擎，它是产品中四大引擎之一，与Detection检测、Investigation调查和Remediation修复引擎并列。）

> 智能体“在面对庞大且复杂的环境时，往往会产生幻觉并得出错误结论。”

提供令人信服的上下文不仅仅是一个成本问题。Deinhammer说，如果没有对相关数据的坚实基础，大语言模型和智能体“在面对庞大且复杂的环境时，往往会产生幻觉并得出错误结论”。这对普通消费者来说毫无益处，对于加班修复问题的SRE来说更是痛苦不堪；你绝对不想被引入歧途，结果浪费了时间却毫无进展。

Elastic nightshift 产品目前仍处于早期阶段，Elastic于10月8日发布了其私有预览版，不过Deinhammer表示，该产品正获得强烈的内部采用。但最重要的是，Elastic nightshift 智能体契合了我们正在关注的趋势：使用AI智能体来对抗AI自身创造的问题。这在网络安全领域或许最为明显，其中智能体蜂群（agent swarms）正抵御着智能体蜂群。但即使对于备受尊敬、工作过度的SRE来说，将AI应用于AI创造的机遇（没有人能看懂的过多代码、破坏系统的智能体等）也是一条可行的前进之路。

对于Token贩卖者来说是个好消息！我认为 Elastic nightshift 智能体和竞争产品对于正常运行时间（uptime）行业来说是个好消息。人类无法跟上机器速度的通信，我们也不应该指望他们能做到。随着系统变得越来越具概率性，是时候引入一套新工具了。