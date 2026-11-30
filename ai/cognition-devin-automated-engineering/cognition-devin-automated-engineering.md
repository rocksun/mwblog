<!--
title: 有些软件工程师甚至不再下载代码了：他们是怎么工作的？
cover: https://cdn.thenewstack.io/media/2026/11/b4387bc3-chris-yang-1tns_bvy9jk-unsplash-1-1024x576.jpg
summary: 随着AI智能体的发展，Cognition公司发现其新入职的工程师甚至不再下载代码或使用终端，而是完全依靠Devin进行软件开发。这种变革大幅提升了合并请求的效率，同时也对自动化运维、代码审查和企业组织架构带来了全新挑战。
-->

随着AI智能体的发展，Cognition公司发现其新入职的工程师甚至不再下载代码或使用终端，而是完全依靠Devin进行软件开发。这种变革大幅提升了合并请求的效率，同时也对自动化运维、代码审查和企业组织架构带来了全新挑战。

> 译自：[Some software engineers aren’t even downloading code anymore](https://thenewstack.io/cognition-devin-automated-engineering/)
> 
> 作者：Amanda Caswell

**加入 Cognition 的一些工程师不再设置本地开发环境**。相反，Devin 已经成为他们进行软件开发的主要界面。

在周二播客节目 *Invest Like the Best* 中，Cognition 联合创始人兼 CEO Scott Wu 与 Patrick O’Shaughnessy 对话，描述了随着编码智能体变得越来越强大，公司内部工程实践是如何发生变化的。

## 没有终端，没有下载

“对我来说，最有趣的一刻其实发生在大概四五个月前，当时我们开始意识到加入我们团队的新工程师甚至没有在他们的电脑上下载代码，”Wu 说。“就像他们没有打开终端，没有运行命令行或任何东西。”

> “加入我们团队的新工程师甚至没有在他们的电脑上下载代码……他们没有运行命令行或任何东西。”

Wu 表示，在大约一年的时间里，Cognition 的工程团队规模翻了一番，同时合并拉取请求（PR）的速率提高了 20 倍。尽管该公司一年前就已经广泛使用了 AI 编码工具，但这相当于每个工程师合并的 PR 数量大约增加了十倍。

Wu 估计，更具意义的是，Cognition 内部 Devin 的使用现在大约有 90% 是以某种形式自动化的。

## 当 Devin 自行运行

Wu 以事件响应为例说明了 Cognition 的自动化 Devin 工作流，在这一流程中，错误可以在值班工程师介入之前触发调查。

> “这不需要人类说，‘嘿，Devin，我需要你去处理这件事’来启动它。”

“这不需要人类说，‘嘿，Devin，我需要你去处理这件事’来启动它，”Wu 说。

尽管 Wu 没有具体说明 90% 这个数字代表的是会话次数、Token 消耗量还是其他指标，但随着推理需求变得越来越不依赖于单个开发人员的活动，自动化执行对计算资源配置和预算分配有着深远的影响。

Cognition 已经为 Devin 引入了[分层预算](https://thenewstack.io/22842541cognition-devin-hierarchical-budgets/)，使企业能够在各个组织层级进行支出控制。

## 每月 250,000 个拉取请求

Wu 表示，Cognition 的一家大型银行客户有望在 10 月份通过 Devin 合并 250,000 个 PR。直到几个月前，整个组织每月大约合并 400,000 个 PR。

据 Wu 称，该银行拥有大约 80,000 名工程人员，在采访时只有一小部分组织完全启用了 Devin。

另外，花旗集团 CEO Jane Fraser 在该行的[第三季度财报电话会议](https://earningsreport.io/app/event/US/C/2026/q3-40f1504b4123/transcript)上表示，有 14,000 名工程师在使用 Devin。

无论是 Cognition 的内部数据还是银行客户预计的 PR 数量，都没有考虑到单个变更的复杂性。Wu 没有提供关于变更失败率或[审查工作负载](https://thenewstack.io/harness-augment-cosmos-acquisition/)的相关数据，这些指标有助于确定软件开发生命周期（SDLC）的其他部分是否跟上了实施的步伐。

实施能力与审查能力之间的差异已经促使 CodeRabbit 等供应商扩展到[智能体变更管理](https://thenewstack.io/coderabbit-agentic-change-management-review/)领域。

Wu 认为，企业的采用还要求工程领导者重新审视他们的路线图和组织结构，以适应额外的实施能力。

## 观察智能体群

从单个后台智能体向智能体群（swarms）的转变是 Wu 特别关心的事，因为当多个智能体协同工作时，监控会变得更加困难。

Cognition 一直在通过其最近推出的[Devin Bots](https://thenewstack.io/cognition-devin-bots-management/)（管理其他智能体工作的持久智能体）来探索这种执行模型。

Wu 强调需要[尽早发现智能体的非预期行为](https://thenewstack.io/coding-agents-overstep-scope/)并限制智能体的访问权限，尤其是当工作流在没有工程师监督的情况下运行的时候。

## 工程技能上限没有改变

“门槛确实降低了很多，”Wu 说。“然而，我认为技能上限以及你需要的一些特定技能，仍然和过去一样没有变。”

> “我认为那些能把这一点做得很好的人一直都很有价值，而现在他们的价值可以说是原来的 10 倍。”

对 Wu 来说，写代码只是软件工程的一部分。即使智能体处理了实现过程，工程师仍然必须弄清楚不完整或模糊的规范实际上意味着什么，并做出可能影响企业数年的架构决策。

“我认为那些能把这一点做得很好的人一直都很有价值，而现在他们的价值可以说是原来的 10 倍，”Wu 说。