![在盐湖城举行的 2026 北美 KubeCon + CloudNativeCon 的本期 The New Stack 播客中，Matt Burns 与 Octopus Deploy 开源副总裁 Dan Garfield 就改善软件交付、演进 GitOps 实践以及管理日益增长的 AI 智能体影响进行了深入交流。](https://cdn.thenewstack.io/media/2026/11/b1ec37cf-thumbnail-22-1024x576.png)

**AI 编码智能体可以在下一次规划会议之前为产品经理提供一个可用的原型**。这太棒了！但总得有人来决定这些交互是否有意义、新功能是否解决了问题，或者——最重要的是——团队能否安全地将其发布。

视频

在 Octopus Deploy，这正在改变产品经理构思新功能的方式。该公司要求他们用原型代替书面需求文档，并不断完善功能的工作方式，其开源副总裁 [Dan Garfield](https://www.linkedin.com/in/dan-garfield) 说道。然后，开发人员可以将其推进到生产环境。

> “现在终极的差异化因素似乎是关怀、对细节的关注以及品味。”

Garfield 本月在盐湖城举行的 [KubeCon + CloudNativeCon](https://events.linuxfoundation.org/kubecon-cloudnativecon-north-america/) 上对 *The New Stack* 的 Matt Burns 表示：“现在终极的差异化因素似乎是关怀、对细节的关注以及品味。”他们的对话从一个能够捕获有风险的 Argo CD 配置的免费工具，延伸到了使用 AI 编写代码的开发人员所面临的更大问题。例如，当团队产生变更的速度快于验证和交付它们的速度时，会发生什么？

## Argo CD 的健康检查

作为 Argo CD 的维护者，Garfield 回忆起一位社区成员的实例突然删除了 100 个应用程序。他们恢复得很快，但弄清楚发生了什么需要进行一番挖掘。两个本身没问题的设置组合在一起，可能会让网络错误触发删除操作。

这正是 [Octo Doctor](https://octopus.com/docs/best-practices/self-hosted-octopus/disaster-recovery) 旨在捕获的那类意外。这是一个在 [ArgoCon](https://events.linuxfoundation.org/kubecon-cloudnativecon-north-america/co-located-events/argocon/) 上宣布的免费开源工具，它根据多年的维护和客户工作积累的确定性规则集来扫描 Argo CD 配置。其报告解释了某个设置的作用以及如何解决它。开发人员可以从命令行运行它，将其调用为 Claude 技能，或者将其添加到 CI 中以捕获有风险的拉取请求变更。

Garfield 告诉 *TNS*：“这是一个你可以使用 AI 运行的工具，但它会给你一个确定的输出。”

该指导意见留出了判断的空间。团队可能有充分的理由保留被标记的配置。该报告使开发人员能够在对可能出错的情况有更清晰了解的情况下权衡这一选择。理想情况下，他们能在 100 个应用程序替他们做出选择之前进行这种对话。

## 当瓶颈转移到交付环节

在 Garfield 的叙述中，随着团队打开并修改更多的拉取请求，更多的 AI 辅助编码会给源码控制和 CI 带来压力。一旦这些变更通过了 CI，开发人员仍然需要证据证明软件在类似于生产的环境中行为正确。[Octopus Deploy 的持续交付平台](https://octopus.com/devops/continuous-delivery/continuous-delivery-platforms/)与 Argo CD 协同工作，并处理诸如测试、审批以及从暂存环境提升到生产环境等步骤。

Garfield 描述了这些步骤如何协同工作。短暂存在的环境为某处运行测试提供了机会。暂存环境提供了另一个验证它的机会。渐进式发布可以将变更暴露给一小部分用户，让团队有机会在问题蔓延之前捕获并回退它。策略可以明确生产服务所需的检查和审批，因此即使变更量增加，开发人员也能拥有可重复的发布路径。

Garfield 对 GitOps 的思考中也有类似的并行之处。当他帮助编写其原则时，该小组指定了版本化的、不可变存储。这就留出了探索空间，看看 OCI 或版本化数据库如何在保持可审计历史记录的同时处理更重的并发使用。

Garfield 说：“为了应对规模和变更速率，我们将不得不继续演进一些东西。”

在 [*The New Stack* 的 YouTube 频道](https://www.youtube.com/@TheNewStack)上观看完整的采访，听 Garfield 解释 Argo 维护者如何使用 AI 对拉取请求进行分类和审查，为什么他仍然想要可预测的构建，以及一个人如何使用 Google Sheets 来做 GitOps。他们称之为“SheetOps”。

这篇文章最初发布在 [The New Stack](https://thenewstack.io)：[行动迅速，别弄坏 100 个应用：Dan Garfield 谈如何让 AI 驱动的编程步入正轨](https://thenewstack.io/ai-coding-delivery-bottleneck/)