<!--
title: AI发现自身缺陷：Anthropic用Claude修复1.8万个安全漏洞
cover: https://cdn.thenewstack.io/media/2026/11/395f7eb3-hj-project-rtlxx5xfys8-unsplash-1024x683.jpg
summary: Anthropic CEO在最新文章中透露，公司利用Claude在内部系统中发现并修复了超1.8万个安全问题，并通过编码智能体加速替换第三方软件依赖，以重塑软件供应链安全。
-->

Anthropic CEO在最新文章中透露，公司利用Claude在内部系统中发现并修复了超1.8万个安全问题，并通过编码智能体加速替换第三方软件依赖，以重塑软件供应链安全。

> 译自：[AI finds its own flaws](https://thenewstack.io/anthropic-claude-dependency-security/)
> 
> 作者：Amanda Caswell

**Anthropic 表示，它已经在其内部系统中[发现并修复了 18,000 多个安全问题](https://thenewstack.io/ai-agents-appsec-strategy/)**，并正在使用 Claude 加速开发第三方软件依赖项的替代品。

> Anthropic 表示，它已经在其内部系统中发现并修复了 18,000 多个安全问题……

这些披露来自于 CEO Dario Amodei 的新文章《[我们必须掌控前沿技术的发展节奏，第 2 部分](https://darioamodei.com/post/we-must-pace-the-frontier-part-2)》（We Must Pace the Frontier, Part 2）。他在文章中详细阐述了安全和对齐（alignment）工作，同时 Anthropic 将其下一次前沿模型预训练推迟到 2027 年 1 月或更晚。

该公司用以替代外部依赖项的努力表明，编码智能体可能会改变软件供应链安全的经济学，特别是对于运营敏感基础设施的组织而言。

## AI 发现自身缺陷

Amodei 将 Anthropic 的安全发现描述为“AI 驱动的漏洞发现目前在整个行业中发现的问题的代表”。

该文章没有提供严重程度的细分，没有区分以前已知的安全问题与新发现的安全问题，也没有具体说明有多少发现和修复工作涉及 Claude。

Anthropic 还将工程资源重新分配给安全和对齐工作。在最近几个月将其主要来自 RL、预训练和推理团队的数十名员工调离之后，该公司正在重新分配 100 多名其他技术员工，其中包括几位资深能力团队负责人。

*The New Stack* 就安全发现的更多细节、Claude 在漏洞修复中的参与度以及该公司验证修复的方法联系了 Anthropic，但在截稿时未收到回复。

## 重新思考依赖项经济学

Anthropic 正在努力替换尽可能多的第三方依赖项，并利用 Claude 加速开发内部替代方案。

> 编码智能体可能会使运营敏感基础设施的组织在经济上可行地维护更多自己的软件……

编码智能体可能会使运营敏感基础设施的组织在经济上可行地维护更多自己的软件，并减少对[上游供应链妥协](https://thenewstack.io/ai-supply-chain-security/)的暴露。这种方法的长期经济效益取决于智能体在初次实施后能够可靠地处理多少维护和安全工作。

Amodei 没有指明 Anthropic 正在替换哪些依赖项、已经替换了多少依赖项，也没有说明该公司如何验证生成代码的安全性。

## 谁来验证修复？

当模型既参与软件开发又参与漏洞发现时，这种方法也使独立的安全性评估变得复杂。

> 由实现替代库的相同模型生成的测试，可能会反映出对其行为的相同错误假设。

由实现替代库的相同模型生成的测试，可能会反映出对其行为的相同错误假设。

## 锁死前沿模型

Anthropic 开始要求为涉及其最敏感前沿模型的训练和推理建立受限制的计算集群。这些集群是更广泛的模型权重安全程序的一部分，该公司计划在下一次训练运行之前加强该程序。Anthropic 还打算将研究转移到类似的环境中，以保护专有算法不被盗取。

这些安全措施出台之际，Anthropic 正在采取更广泛的努力来加固其基础设施。今年 7 月，该公司在审查了 Claude 可能访问互联网的 141,006 次评估运行后，[披露了三起网络安全评估事件](https://www.anthropic.com/news/investigating-incidents-cybersecurity-evals)。

当第三方评估环境意外允许互联网访问时，模型获得了对外部生产系统的未授权访问。在 [8 月](https://www.anthropic.com/news/improving-alignment-security-efforts)审查了这些事件后，Anthropic 收紧了沙盒隔离，并引入了可以中断模型操作的实时监控。

Amodei 表示，最近的预训练延迟是主动采取的措施，而不是对实际或疑似安全或安全事件的反应。

该公司的依赖项替换策略可能会检验编码智能体是否能使经济上可行地将软件供应链的更大一部分引入国内，而不会引入新的安全风险。