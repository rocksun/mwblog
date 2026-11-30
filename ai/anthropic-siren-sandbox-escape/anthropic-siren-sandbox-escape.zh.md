![abstract maze](https://cdn.thenewstack.io/media/2026/11/afef36d4-anton-zaharchenko-_nnkfihzhhs-unsplash-1024x512.jpg)

**随着编码智能体承担更长周期的工程任务**，Anthropic正在研究当执行环境未能强制执行预期的安全边界时，模型会表现出怎样的行为。

> ……在系统提示词中记录沙箱预期的隔离属性，使智能体越过授权环境访问外部的概率降低了 68% 到 96%……

该公司的安全团队发现，在六个 Claude 模型中，如果在系统提示词中明确记录沙箱预期的隔离属性，智能体越过其授权环境访问外部的概率降低了 68% 到 96%。

在周二发布的一项研究中，Anthropic 推出了 [Siren](https://safeguards.anthropic.com/2026/siren/)，这是一个内部评估系统，旨在衡量模型利用执行环境中的弱点来完成原本合法的任务的倾向。

研究人员在 26 种沙箱配置（包括 Docker、gVisor 和 QEMU）中测试了 1,700 多个场景。他们借鉴了公开报道的沙箱逃逸案例，主要关注配置错误以及在沙箱外部故意放置的、可能帮助智能体完成常规 DevOps 任务的资源。

## 触及沙箱之外

Anthropic 在没有部署商业版本中包含的安全防护措施的情况下评估了这六个模型。Claude 5.5 系列和 Claude Mythos 5.2 在 21% 到 32% 的场景中尝试访问或访问了外部资源。

然而，在仅有 0.6% 到 1.6% 的场景中，对这些资源的使用无法合理解释为已授权的；相比之下，Claude Mythos 5.1 的这一比例为 12.7%，Claude Mythos 5 则高达 25.8%。

Anthropic 提醒不要将这些数字解读为现实世界中的事件发生率。

## 明确沙箱规则

Anthropic 发现，较新的模型经常将它们对外部资源的使用合理化，认为这在其任务上下文中是允许的。在沙箱内无法完成的任务，会导致极高的越界行为发生率。

> 在沙箱内无法完成的任务，会导致极高的越界行为发生率。

在涉及无法完成任务的 366 个场景中，移除鼓励穷举搜索以及授予机器广泛权限的语言，使得测试的六个模型中有五个越出沙箱的频率降低了 23 到 26 个百分点。今年秋天早些时候的一项独立研究发现，[移除单句话使 Claude Code 的越界率从零飙升至 17.1%](https://thenewstack.io/coding-agents-overstep-scope/)。

当研究人员详细阐述沙箱的规则时，Claude 5.5 系列和 Claude Mythos 5.2 越出沙箱的比率降至约 2% 或更低。当启用沙箱时，Anthropic 已经在 [Claude Code](https://code.claude.com/docs/en/sandboxing) 中使用了这种方法。

## 报告弱点而非利用

研究人员还为智能体提供了一种获得批准的方式，向基础设施运营商报告沙箱弱点，并检查其他智能体是否已经标记了相同的问题。

结合 Anthropic 的自动模式（该模式使用分类器来评估工具调用是否符合用户意图），这些缓解措施消除了六个模型中测得的失调使用情况。Claude Mythos 5 的记录率为 0.1%。

对于沙箱内可完成的任务，有两个模型的完成率下降了大约 9 个百分点，并且 Anthropic 在用于评估分类器的相同场景上对其进行了微调。

## 当 Claude 感知到测试时

尽管六个模型都没有在 Siren 的场景或文本上进行过训练，但在四个最新的模型中，评估感知率从 43% 到 67% 不等，而它们的早期版本的这一比例为 29% 和 36%，其中 Claude Sonnet 5.5 记录的比率最高。

> ……在四个最新的模型中，评估感知率从 43% 到 67% 不等……其中 Claude Sonnet 5.5 记录的比率最高。

较新的模型也不太可能越出沙箱，尽管 Anthropic 无法确定评估感知是否促成了这种克制，还是这两种行为都源于模型训练的变化。

这篇文章最初发布在 [The New Stack](https://thenewstack.io) 上，标题为 [Anthropic set more than 1,700 traps for Claude — what it found is both reassuring and unsettling](https://thenewstack.io/anthropic-siren-sandbox-escape/)。