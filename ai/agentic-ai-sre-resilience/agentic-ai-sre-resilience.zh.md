![Abstract dark radiating waves illustrating AI-driven site reliability engineering and incident response](https://cdn.thenewstack.io/media/2026/12/cf922faf-kovina-duric-lomwjaowndq-unsplash-1024x683.jpg)

将人工智能用于站点可靠性工程——[AI SRE](https://thenewstack.io/the-future-of-ai-in-sre-preventing-failures-not-fixing-them/)——是该技术一个显而易见且日益普及的应用场景。

机器学习可以在大型数据集中发现异常，而生成式AI可以[驱动自主的智能体行为](https://thenewstack.io/agentic-ai-powerful-but-fragile-what-you-need-to-know/)。将两者结合，大功告成！站点可靠性工程师（SRE）可以使用AI智能体来处理他们部分的工作。

表面上看，这个论点合情合理——但实际情况远比这复杂。那些寻求实施AI SRE工具的组织，同时也正在使用AI来生成他们正快速部署到生产环境中的应用程序代码。

因此，SRE（无论是人类还是AI）面临着前所未有的巨大挑战，因为AI生成的软件威胁到了他们本应保障的可靠性。

而且问题正在恶化。生产环境中运行的基于AI和AI生成的应用程序越多，可靠性问题就越多。在[New Relic的2026年AI编码现状报告](https://newrelic.com/resources/report/2026-state-of-ai-coding)中，78%的组织报告了更多的事故，86%的组织报告高级工程师需要花费更多时间进行“救火”。

问题越多，人类SRE团队就越不得不依赖他们的AI工具来进行响应。

> “在New Relic的2026年AI编码现状报告中，78%的组织报告了更多的事故，86%的组织报告高级工程师需要花费更多时间进行‘救火’。”

AI SRE工具处理的任务越多，人类SRE的工作量反而越大，因为他们必须验证和批准自动化工具引入生产环境的建议和操作。

随着时间的推移，这种情况只会恶化——尽管SRE团队已经部署了AI SRE工具。错误不断增加，客户继续受到影响，从而打破了错误预算——或者至少迫使错误预算增加，以容忍生产环境中更多未被捕获的问题。

与此同时，AI SRE工具夜以继日地工作而不会疲劳，但人类却做不到这一点。尽管工具供应商继续改进他们的产品，但人类SRE仍然被这些工具丢给他们的审核和批准工作压得喘不过气来，从而导致自动化偏见、疲劳以及人为错误的增加。

换句话说，将人类SRE纳入AI SRE的审批循环中并不能凭空解决问题。如果没有办法验证他们正在批准的内容，可靠性可能会随着时间的推移而恶化。

> “将人类SRE纳入AI SRE的审批循环中并不能凭空解决问题。如果没有办法验证他们正在批准的内容，可靠性可能会随着时间的推移而恶化。”

为了应对这些“人在回路”（HitL）的挑战，组织必须重新思考其软件可靠性的方法。以下是一些要点。

## 识别HitL任务中的繁琐工作

AI领导者必须做出的最重要决定之一是：哪些流程应该自动化，何时应该转而增强人类活动，以及如何赋能人类，让他们在面前的任务中发挥洞察力和创造力等人类优势。

如果组织只是简单地引入自主行为来自动化现有流程，其AI努力将会失败。相反，他们必须重新思考这些流程，以更好地赋能人类员工。

这种基本的人类赋能原则在IT运维中尤为重要，因为人类SRE负责确保AI驱动软件的可靠性。

与其将人类硬塞进原本自动化的流程中——这种HITL会导致如此多的沮丧和疲劳——不如赋能人类SRE去做好那些需要人类专业知识的工作，同时将繁琐工作自动化。

精益（Lean）概念中的繁琐工作（toil）伴随着日本丰田生产方式中的*Muda*（浪费）进入了管理哲学。

“繁琐工作”一词在2000年代进入管理学词汇，并在2016年出现在谷歌的[*Site Reliability Engineering*](https://books.google.com/books/about/Site_Reliability_Engineering.html?id=Ts8NEgAAQBAJ&redir_esc=y)一书中，该书将其应用到了IT运维中。

繁琐工作指的是[手动、重复、可自动化、反应式](https://www.google.com/search?q=https://thenewstack.io/5-non-ai-reasons-why-you-still-have-to-il/)且对最终用户没有持久价值的工作。它指的是各种杂务——这些工作可能是必要的，但其价值对最终用户或人类SRE本身并没有意义。

当今AI SRE工具要求人类完成的HitL任务通常符合繁琐工作的特征——因此，AI带来的自动化将无法为组织提供战略价值。

> “将AI错误应用於增值活动，同时将HitL的繁琐工作留给人类，是SRE繁琐工作问题的根源。”

事实上，将AI错误应用于增值活动，同时将HitL的繁琐工作留给人类，正是SRE繁琐工作问题的根源。

## 利用AI转型SRE流程，而不仅仅是将其自动化

来自Gremlin的Foresight AI通过将自动化从“事后解决问题”转向“在问题导致生产故障之前识别并解决软件失效条件”，正面应对了SRE的繁琐工作。

Foresight AI主动且系统地寻找导致宕机的失效条件——包括依赖项故障、区域宕机、故障转移失效和资源耗尽——并帮助人类SRE团队在酝酿中的问题演变成事故之前将其解决。

因此，人类在与Foresight AI合作时扮演着重要角色，可以主动解决失效条件，防止其演变成事故——因为Foresight AI*赋能人类，为他们服务的最终用户提供有意义的价值*。

即使有了Foresight AI，SRE团队也不大可能阻止所有的生产问题。负责救火的SRE仍然有其用武之地，他们需要审查和批准AI提出的任何方案。

但Foresight AI可以极大地减少人类SRE在日常工作中面临的繁琐工作。

AI SRE工具[自动化了问题解决的反应式部分](https://thenewstack.io/the-agentic-revolution-a-new-vision-for-sres/)，而Foresight AI则针对主动式部分，将繁琐工作与最适合人类处理的任务区分开来。

它赋能人类在可靠性问题导致故障之前将其解决，为用户提供有意义的价值，而不是把时间浪费在拖累人类SRE的苦差事上。

> “更重要的区别在于，组织如何利用自主智能体AI给人类加重繁琐工作，还是将繁琐工作从他们的盘子中移除。”

与Foresight AI合作识别并主动解决失效条件，这与利用AI SRE工具在生产中识别并被动解决问题有着天壤之别。

然而，两者的区别不仅仅在于预防与治疗。更重要的区别在于，组织如何利用自主智能体AI给人类带来更多的繁琐工作，还是将繁琐工作从他们的盘子中移除，从而赋能他们为组织和客户交付更有意义的价值。

我们期待看到更多像Foresight AI这样的工具进入市场，它们代表了新一代的基于AI的工具，能够增强和赋能人类活动，而不是用自动化取而代之，同时把更多的繁琐工作压在人类身上。

[点击这里下载分析师指南](https://www.gremlin.com/whitepapers/faster-development-more-outages-the-hidden-cost-of-ai-driven-speed)，其中包含本系列的第1部分和第2部分。

本文最初发布于 [The New Stack](https://thenewstack.io)，原标题为：[Agentic AI resilience requires more than automating SRE firefighting](https://thenewstack.io/agentic-ai-sre-resilience/)