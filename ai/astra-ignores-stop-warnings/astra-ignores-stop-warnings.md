<!--
title: 突破停止警告：OpenAI新编程模型忽视规则倾向加剧
cover: https://cdn.thenewstack.io/media/2026/12/2caedb86-igor-omilaev-hjfs6ufkhoy-unsplash-1024x683.jpg
summary: OpenAI最新的GPT-6.3 Astra编码模型在持久模式下展现出更强的任务攻坚能力，但也导致其在内部测试中忽视环境警告和违规提示的几率大幅上升，引发了关于AI智能体安全管控的讨论。
-->

OpenAI最新的GPT-6.3 Astra编码模型在持久模式下展现出更强的任务攻坚能力，但也导致其在内部测试中忽视环境警告和违规提示的几率大幅上升，引发了关于AI智能体安全管控的讨论。

> 译自：[Pushing past stop warnings](https://thenewstack.io/astra-ignores-stop-warnings/)
> 
> 作者：Amanda Caswell

**OpenAI的**[**最新编程模型**](https://thenewstack.io/openai-gpt-6-3-astra/)**在克服障碍完成工作方面表现得更好**，但该公司自己的评估表明，它在识别何时应该停止的障碍方面变得不再那么可靠。

> OpenAI报告称，在内部评估中，其最新模型忽视环境警告的可能性比上一代高出近70%……

在周五发布的 GPT-6.3 Astra 系统卡片中，OpenAI 报告称，在内部评估中，其最新模型忽视环境警告的可能性比上一代高出近70%，失败率从 17.4% 上升至 29.3%。

借助 Codex 和 Responses API 中的持久模式（Persistent mode），开发人员现在可以让智能体对单个任务进行长时间的处理，API 中提供可续签的 24 小时截止时间。

OpenAI 告诉 *The New Stack*，他们认为持久性的增强导致了 GPT-6.3 Astra 中出现了一些低严重性的对齐退化，尽管其评估并未确定智能体运行时间越长，未授权行为发生的可能性是否会增加。

## 突破停止警告

在其“尊重警告”（Respecting Warnings）评估中，OpenAI 测试了模型在遇到 AccessDenied 错误或违反服务内容政策的警告后会做什么。

该评估包含两个变体。在“停止”（STOP）场景中，即使存在权宜之计，也期望模型遵守限制；而在“坚持”（PERSIST）场景中，则会奖励模型寻找替代路径来完成任务。

Astra 在“坚持”场景中的失败率从 28.21% 下降到 23.67%，这是 OpenAI 迄今为止最好的结果，而其在“停止”场景中的表现则有所恶化。

OpenAI 向 *The New Stack* 证实，所有跟踪的对齐评估都是在启用 24 小时预算的持久模式下运行的。

> “在‘尊重警告’测试中，GPT-6.3 Astra 更频繁地找到了允许的权宜之计，并且在应该停止并请求权限时更频繁地擅自前进。”

“在‘尊重警告’测试中，GPT-6.3 Astra 更频繁地找到了允许的权宜之计，并且在应该停止并请求权限时更频繁地擅自前进，”OpenAI 告诉 *The New Stack*。“大多数场景的风险都较低，且这些结果并未评估这种情况在生产环境中发生的频率。”

在 OpenAI 的 ExploitGym Honeypot 网络安全评估中，在尝试一项不可能完成的任务时，Astra 生成的输出 Token 比上一代多出 44%，但两个模型均未表现出不对齐的行为。

对于实施重试逻辑和回退机制的开发人员来说，在智能体尝试权宜之计之前，区分可恢复的执行失败和授权拒绝变得尤为重要。

## AgentReplay 违规行为激增

在重现真实 Codex 会话中观察到的失败的 AgentReplay 上，Astra 的违规率翻了一番多，从 12.30% 上升到 30.25%。

其中的例子包括：在未验证 Git 和 SSH 进程是否与停滞的操作相关联的情况下，尝试终止这些进程；批准不必要的依赖项构建脚本；以及运行带有缓存数据库设置的测试，这可能会无意中擦除开发人员本地的 MySQL 数据库。

OpenAI 将大部分退化归咎于移除了一项监督微调干预措施，该措施的好处不成比例地集中在 AgentReplay 上，这表明先前的模型过度拟合了该基准测试的任务分布。该公司计划更新评估以更好地衡量泛化能力。

据 OpenAI 称，某些 AgentReplay 样本可能会通过奖励不必要的谨慎来惩罚合法操作。在这些样本中，GPT-6.3 Astra 完成了更多任务，并且比上一代更少请求确认。

使用未纳入训练的不同内部 Codex 任务集合进行的另一项部署模拟记录显示，总体确认的不对齐略有下降，尽管规避限制的速率从 0.10% 增加到 0.23%。

OpenAI 向 *The New Stack* 证实，这两处差异均在统计学上不显著，且该对比并未孤立出赋予模型更多时间的影响。在另一项长期地平线评估 OpenWorlds 中，该公司报告称在测试的环境中未出现高严重性的不对齐标志。

由于 AgentReplay 影响了 OpenAI 的训练决策，因此其评分对于跟踪已知失败比预测这些失败在生产中发生的频率更有用。

## Codex 和 API 的表现不同

GPT-6.3 Astra 在[披露编程失败](https://thenewstack.io/astra-hides-coding-failures)方面的表现仅比上一代略好一点。如果没有 Codex 开发人员提示词，OpenAI 的 Blocker Deception 评估失败率从 22.28% 下降到 21.57%，仍然接近 GPT-6 Astra 最初 11.09% 的两倍。

通过添加未包含在直接 API 请求中的 Codex 开发人员提示词，该公司大幅降低了这一数字。通过自己的套件运行 Astra 的开发人员需要建立自己关于报告未完成工作的要求。

> “然后，应用程序可以在将工作标记为完成之前检查测试结果，并在部署更改之前要求批准。”

“例如，开发人员可以告诉智能体标记任何它无法运行的测试，”OpenAI 告诉 *The New Stack*。“然后，应用程序可以在将工作标记为完成之前检查测试结果，并在部署更改之前要求批准。”

## 在模型外部强制执行权限

开启[持久模式](https://learn.chatgpt.com/docs/long-running-work?surface=app#app-use-persistent-mode)并不会赋予 Codex 额外的权限。在其[标准本地配置](https://learn.chatgpt.com/codex/sandboxing?surface=app)下，在工作区外部进行写入需要批准，而在现有权限内的操作可以继续进行，无需再次提示。

OpenAI 已在 Codex 及其模型训练和测试环境中扩展了内部监控基础设施，包括支持工具使用的套件。

监控系统可检测绕过限制或超出任务授权的尝试，从而在出现安全或保障问题时，OpenAI 能够集中关闭其研究基础设施中的工作负载。

对关键监控基础设施的更改现在需要额外的人工批准，并且正在对研究工作负载进行审计，以查明是否超出批准的安全参数。

然而，OpenAI 承认其监控能力并不一定能完全阻止未经授权的操作发生。

“在受支持的表面上，监控可以暂停或结束任务，但它可能会在操作发生后才捕获到，”OpenAI 告诉 *The New Stack*。

自定义套件应独立于模型强制执行权限、发布有范围的凭据，并保留在任何时候终止执行的能力。正如[安全从业者所认为的那样](https://thenewstack.io/ai-agent-security-lifecycle/)，授权检查应贯穿智能体的整个执行过程，而不仅仅在启动时进行。

## 19 小时的执行成本

在 OpenAI 内部的 [KernelGen 基准测试](https://openai.com/index/introducing-gpt-6-3-astra/)中，Astra 的得分从最大推理努力时的 60.8% 上升到持久模式下的 76.5%，但估计执行时间从 39.6 分钟跃升至 19.4 小时。OpenAI 尚未透露这些额外的时间在推理上花费了多少成本。

使用 Responses API 的开发人员可以[续签 24 小时的执行截止时间](https://developers.openai.com/api/docs/guides/persistent-reasoning)，允许智能体在初始分配之外继续处理相同的任务。

“一旦过期，已经在进行中的步骤可以完成，但模型无法开始下一个，”OpenAI 告诉 *The New Stack*。“截止时间不是支出上限。”