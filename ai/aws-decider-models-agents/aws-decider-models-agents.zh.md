![在本期于圣何塞 AGNTCon + MCPCon 录制的 The New Stack 播客中，Nick Lucchesi 与 AWS 高级 AI 开发者体验工程师 Mike Chambers 探讨了小型决策模型如何让 AI 智能体变得更快、更高效且更具成本效益。与通过多个处理步骤生成响应的大语言模型（LLM）不同，决策模型能够快速评估信息并返回基于概率的决策。](https://cdn.thenewstack.io/media/2026/11/65a3138e-for-thumbnail-20-1024x576.png)

**向 AI 智能体说声“早上好”**，它可能会在回礼之前先检索一遍自己的长期记忆。在系统的某个角落，某项服务会执行语义查找，以判断你的问候是否需要了解你的饮品偏好。就算你对咖啡极其讲究，为了这简单的几个字动用如此庞大的基础设施也显得有些小题大做。

这个请求需要比常规选项更强大的模型吗？检索到的这段记忆相关吗？工作流是否应该暂停以等待人工介入？

视频

正是这种低效与犹豫不决，让 AWS 高级 AI 开发者体验（DevEx）工程师 [Mike Chambers](https://www.linkedin.com/in/mikegchambers/) 看到了机会。上个月在加利福尼亚州圣何塞举办的 [2026 北美 AGNTCon + MCPCon 大会](https://events.linuxfoundation.org/agntcon-mcpcon-north-america/)上，Chambers 向 *The New Stack* 主编 Nick Lucchesi 解释了开发者如何利用[决策模型](https://aws.amazon.com/blogs/machine-learning/use-decision-models-with-amazon-bedrock-agentcore-evaluations/)来处理智能体内部不断累积的微小判断。

决策模型（也称为决断模型或“系统一”模型）是专门用于从固定选项集中进行选择或按尺度对输入进行评分的 AI 模型——它们返回经过校准的概率，而不会生成自由格式的文本。这类模型因 [TypeSafe AI 的 Jev](https://thenewstack.io/typesafe-jev-system-one/) 而普及，它们能够为软件和智能体工作流提供快速、低延迟且带有明确置信度评分的判断。（AWS 旗下的 Strands Labs 已于 10 月 1 日发布了自家的开源决策模型——拥有 20 亿参数的 [Strands Decider 2B](https://thenewstack.io/aws-strands-decider-model/)。）

## 懂语言的 if 语句

Chambers 将这种方法描述为“有点像在你的代码里内置了一个由智能体驱动的‘if’语句”。

开发者使用分类器已有多年历史。Chambers 告诉 *The New Stack*，这一代决策模型的有趣之处在于，通用预训练让你无需事先自己训练模型，就能直接将其应用于新的分类任务。你只需用自然语言提供上下文，针对它提出一个问题，就能得到一个数值评分，供你的应用程序用来选择代码分支。

在 Chambers 所描述的模型中，这个评分在单次前向传播中即可返回，完全不需要生成 Token 序列。这使得决策模型对于处于每个请求关键路径上的选择极具吸引力。例如，模型路由器可以利用该评分将常规提示词发送给较小的模型，而将更强大的模型留给更棘手的任务。潜在的成本节约既来自路由决策本身，也来自它所省去的下游工作。

## 当智能体可以跳过记忆检索

Chambers 利用开源的 [Strands 框架](https://strandsagents.com/)和 [Amazon Bedrock AgentCore Memory](https://aws.amazon.com/blogs/machine-learning/amazon-bedrock-agentcore-memory-building-context-aware-agents/) 尝试了这一想法。他将 Strands Decider 放在记忆查找之前，用于判断传入的消息是否需要从过往对话中提取信息。简单的问候可以直接放行，而依赖于用户先前所说内容的请求仍然会触发检索。

他还尝试在检索之后使用决策模型。记忆服务可能会返回查询的最优匹配项，但其中一些可能与手头的任务关系不大。决策模型可以在智能体将结果纳入发送给模型的上下文之前，对每条结果的相关性进行评分。前置决策可以省去一次服务调用，后置决策则能减少模型需要梳理的无关信息。

## 可预测的输出仍需经过测试

可预测 JSON 字段中的数字让决策模型很容易接入应用程序，但这个数字是否足够可靠以至于可以据此采取行动，还需要经过测试。“这个数字会准确吗？这需要通过你的测试去验证情况是否确实如此，”Chambers 说。

Chambers 将他的记忆实验称为“实验性质的”。采访还深入探讨了当风险升高时会发生什么。漏掉一项偏好可能只是意味着一次平庸的咖啡推荐；但如果智能体即将花钱，那就是另一回事了，Chambers 主张对于难以逆转的决策，应当在智能体循环之外设置检查机制并引入人工审批。

欢迎在 [*The New Stack* 的 YouTube 频道](https://www.youtube.com/c/TheNewStack)观看[完整采访](https://www.youtube.com/watch?v=AiC47db6eEA)，了解 Chambers 对记忆实验的详细演示，以及开发者下一步将把开源决策模型应用到从文档处理到机器人技术的哪些领域。

本文[《你的 AI 智能体需要用 LLM 来决定下一步做什么吗？》](https://thenewstack.io/aws-decider-models-agents/)首发于 [The New Stack](https://thenewstack.io)。