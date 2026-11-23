<!--
title: 人人都拥有自己喜欢的智能体，但这正是问题所在
cover: https://cdn.thenewstack.io/media/2026/11/28469876-risky-ming-yx1cxjbf0ys-unsplash-1024x698.png
summary: 基于eBPF的可观测性初创公司groundcover推出了Investigations功能，旨在打破AI智能体各自为战的孤岛状态。通过构建共享工作空间，它允许工程师、groundcover的专用调查及审核智能体以及第三方编码智能体实时协作，共同排查生产环境故障，提供统一的信任证据链，实现人机高效联动。
-->

基于eBPF的可观测性初创公司groundcover推出了Investigations功能，旨在打破AI智能体各自为战的孤岛状态。通过构建共享工作空间，它允许工程师、groundcover的专用调查及审核智能体以及第三方编码智能体实时协作，共同排查生产环境故障，提供统一的信任证据链，实现人机高效联动。

> 译自：[Everyone has their favorite agent. That’s a problem](https://thenewstack.io/groundcover-ai-incident-investigations/)
> 
> 作者：Meredith Shubel

**groundcover 是一家基于 eBPF 的可观测性初创公司**，它推出了 Investigations 功能，为智能体和工程师提供了一个共同的场所，以便实时协作处理事件响应。

在这个共享的工作空间中，[groundcover](https://www.groundcover.com/) 的调查员和审核员智能体与值班工程师及其首选的编码智能体一起，共同调查生产环境故障，分析跨应用程序和基础设施的行为，以创建共享的证据记录。

该理念不是将完全控制权交予智能体，而是帮助工程师和智能体在故障调查中紧密合作。

> “大多数 AI SRE 工具要求工程师退居二线，让智能体接管。而我们构建 Investigations 的初衷，是为了让工程师能够亲自介入。”

groundcover 的首席执行官兼联合创始人 [Shahar Azulay](https://www.linkedin.com/in/shahar-azulay-54156bb4/) 告诉 *The New Stack*：“大多数 AI SRE 工具要求工程师退居二线，让智能体接管。而我们构建 [Investigations](https://www.groundcover.com/blog/introducing-groundcover-investigations) 的初衷，是为了让工程师能够亲自介入。”

## 人人都拥有自己喜欢的智能体，但这正是问题所在

AI 智能体正大量涌入日常的软件工程工作流中。正如 [Salesforce](https://www.salesforce.com/news/stories/connectivity-report-announcement-2026/) 已经报道的那样，组织平均使用 12 个智能体——这一数字预计将在两年内增长 67%。但其中有一半的智能体都在各自为战、形成数据孤岛。

这在事件响应中尤为突出。像 Claude Code 或 Codex 这样的独立智能体或许能够自行排查问题，但工程师该如何汇总它们的发现呢？他们往往做不到——或者说，这非常棘手。Azulay 表示，通常情况下，智能体得出的不同结论散落在各个聊天窗口和工单中。

正如他所描述的那样：“现在的每个工程师都有一个智能体，但每个智能体都在独自调查，最终发现都留在了聊天窗口里。”

## groundcover 希望如何让工程师与智能体协同工作

通过其 Investigations 功能，groundcover 旨在消除碎片化的事件响应，为每位工程师和智能体打造单一真实数据源。在这里，智能体可以主导协作式、以证据驱动的调查，针对生产数据测试假设、验证发现，并为每一个结论提供证据支持。而工程师则可以实时了解调查进展，并在认为合适时随时介入进行指导。

这一切都始于一个监控警报触发，工程师从 groundcover 或 Slack 中发起调查。groundcover 表示，当监控触发时自动开启调查的功能即将推出。

调查员智能体会构建一个包含问题的图表（例如：为什么美国地区的结账延迟在飙升？），然后提出多个假设来解释该问题。从那时起，它会转向生产遥测数据，查询 groundcover eBPF 传感器已经收集的链路追踪（traces）、日志（logs）、指标（metrics）和 Kubernetes 事件，对每个假设进行测试，并将发现记录为证据。

重要的是，Azulay 告诉 *The New Stack*，“调查员不能将自己的工作标记为正确。当它认为某个假设得到支持时，它会提交一份引用特定发现的提案，而另一个独立的智能体——审核员（moderator），则充当 LLM 裁判，检查该证据是否确实支持这一主张。没有发现，就没有结论。”

> “将执行工作的智能体与评估工作的智能体分离开来，能够让你在无需重走每一步的情况下，获得一个值得信赖的结论。”

考虑到智能得出结论的速度——以及[它们越权行事的风险](https://thenewstack.io/coding-agents-overstep-scope/)——Azulay 表示，这种假设与结论的分离对于得出值得信赖的结论至关重要：“将执行工作的智能体与评估工作的智能体分离开来，能够让你在无需重走每一步的情况下，获得一个值得信赖的结论。”

根据 groundcover 的说法，调查员智能体还会从每次调查中进行学习，以便了解哪些假设往往站得住脚，以及在类似问题再次出现时应该首先从哪里着手。

## 外部编码智能体同样受邀加入

虽然 groundcover 的调查员和审核员智能体主导调查，但这家初创公司意识到，大多数工程师已经带来了大量的第三方智能体，无论是用于商业智能、编码还是产品路线图规划等。这些智能体同样也受到 Investigations 的欢迎。

借助 groundcover 的 MCP 服务器，工程师可以将 Claude Code、Codex 和其他智能体连接到共享工作空间中，以读取和添加相同的调查内容。这建立在 groundcover 10 月份发布的功能基础之上，该功能允许外部编码智能体通过 MCP 查询其遥测数据，并将调查交接给 groundcover 自己的智能体。

对 Azulay 而言，这让每个智能体都能在自己最擅长的领域大放异彩。正如他告诉 *The New Stack* 的那样：

“编码智能体和 groundcover 的智能体擅长不同的事情。我们的智能体了解你的遥测数据以及如何快速查询它们。你的编码智能体了解你的代码。两者都没有看到全貌。”

因此，通过 Investigations 协同工作，不同的智能体可以根据手头的任务相互依赖。例如，如果某个假设指向代码问题，调查员智能体可能会引入 Claude Code 或 Codex 来进行检查。当工程师的编码智能体需要遥测数据时，groundcover 的智能体则会去获取这些数据。

> “我们的智能体了解你的遥测数据以及如何快速查询它们。你的编码智能体了解你的代码。两者都没有看到全貌。”

重要的是，每个智能体都在同一个调查树中发布它们的发现，从而防止工程师为了把 5 个不同的私人聊天会话中的线索串联起来而白白做无用功。

Azulay 说：“每个人都可以看到检查了什么、什么仍然悬而未决，以及为什么任何人会相信他们所相信的东西。每项贡献都有署名，因此你知道某个发现来自特定工程师在特定时间的 Claude 会话。”

并非完全如此。据 groundcover 高级产品经理 [Omer Mayer](http://linkedin.com/in/omer-mayer-579955129?originalSubdomain=il) 称，工程师可以“实时观看每个假设得到支持或被排除”——并且他们可以随时“介入并加以引导”。

换句话说，工程师可以立即看到 groundcover 智能体正在调查的内容。如果他们认为智能体偏离了方向，就可以轻松接管。

Azulay 向 *The New Stack* 提供了一个例子：假设一个结账延迟监控触发，自动化调查启动，生成了三个假设，其中之一是最近一次部署导致的慢查询。

但值班工程师知道调查员智能体不知道的事情：该部署在 10 分钟前就已经回滚了，且延迟并未恢复。很简单——他们可以停止该假设，这将关闭其下的所有内容，并告诉智能体不要再把时间和 Token 浪费在那里。

Azulay 补充道：“工程师还可能添加智能体不具备的上下文，比如‘支付团队今天上午更改了他们的重试策略’。这会开启一条仅从遥测数据中永远无法发现的新调查线索。”

同样重要的是，在智能体无法覆盖的地方，工程师拥有否决权。请记住，调查员智能体在没有得到审核员智能体首肯的情况下，禁止关闭任何内容。但 Azulay 表示，工程师不需要审核员的许可就可以引导调查。

Azulay 说：“审核员的存在是为了保持智能体的诚实，而不是为了拖慢负责处理事故的人员的后腿。”

## 更多的智能体正在组队

今年早些时候，更多的供应商采取行动，将单个智能体从孤立的工作流带入共享空间。

在编码方面，[Cognition、Microsoft 和 Augment Code 都推出了团队层面的编码智能体平台](https://thenewstack.io/coding-agents-team-infrastructure/)，推动编码智能体超越单开发者循环。

上个月，[Harness 收购了 Augment Code 的部分资产](https://thenewstack.io/harness-augment-cosmos-acquisition/)（包括 Cosmos），将 AI 编码智能体链接到其交付平台。通过这种方式，在 Cosmos 中编写代码的团队将能够在智能体工作时获得整个软件开发生命周期的上下文。

现在，groundcover 的 Investigations 将类似的共享空间原则带到了事件响应中。其他地方也在开展更多工作。[Slack Code 为编码智能体](https://thenewstack.io/slack-code-agent-channels/)提供了它们自己的临时频道，用于存放计划、差异对比和实时预览，Slack 产品副总裁 [Katie Steigman](http://linkedin.com/in/katiesteigman) 告诉 *The New Stack*，这已经用于事件响应。

其他公司也在构建用于协作式故障调查的工具，包括针对工程师和智能体的共享工作空间，以及通过 MCP 向编码智能体进行交接。

到目前为止，对话的焦点一直集中在智能体各自的实力以及它们能做的事情上。但随着智能体更深入地融入软件工程工作流，智能体与工程师的团队合作似乎才是让事件响应发挥最佳效果的关键所在。