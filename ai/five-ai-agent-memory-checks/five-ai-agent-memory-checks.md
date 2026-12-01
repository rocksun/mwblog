<!--
title: 偏好如何在不同会话间传递
cover: https://cdn.thenewstack.io/media/2026/11/bdf8781b-susan-wilkinson-slc6fdxppky-unsplash-1024x575.jpg
summary: 本文探讨了如何为AI智能体构建高效、安全的跨会话记忆机制。通过记忆晋升、源验证、访问控制和上下文卡片等技术，智能体能够在不同会话间准确保留用户偏好，同时保障数据安全与系统可解释性。
-->

本文探讨了如何为AI智能体构建高效、安全的跨会话记忆机制。通过记忆晋升、源验证、访问控制和上下文卡片等技术，智能体能够在不同会话间准确保留用户偏好，同时保障数据安全与系统可解释性。

> 译自：[How a preference carries across sessions](https://thenewstack.io/five-ai-agent-memory-checks/)
> 
> 作者：Wojciech Pluta

当您为[智能体构建记忆](https://thenewstack.io/ai-agent-memory-boundaries/)时，有用的指令必须能够持久保存，同时又不能将每一次过去的交流都带入下一个请求中。这需要极高的工程严谨性，因为控制框架（harness）必须决定什么值得保留，什么应该丢弃。

您与智能体的互动以及它们所创建的记忆，就是您的数据。随着我们从命令行走向意图驱动，我们应该期望获得更少的精力和更多的连续性。我们都可以在相同的模型上进行构建，但一个重要的差异化因素在于您的记忆以及使其发挥作用的控制框架。

![绘制从命令到意图的智能体交互与直觉对比的概念图。](https://cdn.thenewstack.io/media/2026/11/e2b3749c-image.png)

*图 1. 从命令到意图。我演讲中的概念视图。*

这就是记忆晋升（Memory promotion）发挥作用的地方。它将候选内容转化为值得重复使用的记录。然后，控制框架可以将其选定为动态上下文卡片的一部分，用于下一个请求。

## 偏好如何在不同会话间传递

在 10 月于纽约市举行的 AI Engineer 会议上的[演讲](https://www.youtube.com/watch?v=qq2Hm4XNRgI)中，我使用了一个虚构的抵押贷款助手来为人工审核准备简报草稿。第一种情况下的虚构申请人凯尔（Kyle）缺少文件。我要求助手将这些缺失的文件放在首位，并在未来的简报中包含案卷编号和政策版本。控制框架将这些格式偏好保存为[语义记忆](https://thenewstack.io/agent-memory-decay-contamination/)。

再次提出相同的问题产生了所要求的结构。当我开始一个新会话时，助手仍然把缺失的文件放在第一位。然后我切换到第二个虚构的申请人文森特（Vincent），他的必需文件是齐全的。他的简报保留了首选的结构，并报告说没有任何缺失。偏好得以跨会话传递。太棒了！

该实现使用了 [Oracle AI Agent Memory](https://docs.oracle.com/en/database/oracle/agent-memory/index.html?source=:ex:pw:::::TNS_MemoryPromotion_E&SC=:ex:pw:::::TNS_MemoryPromotion_E&pcode=) 软件包，并配有自定义代码来管理哪些信息被晋升到记忆中。这种晋升决策正是控制框架派上用场的地方。

## 决定什么成为记忆

格式偏好、案例观察和提议的操作规程需要不同的处理方式，即使它们出现在同一段对话中。在晋升之前，[控制框架需要确定](https://thenewstack.io/ramp-laminar-agent-harness/)候选内容的含义、源是否支持它以及谁可以重复使用它。

> “在晋升之前，控制框架需要确定候选内容的含义、源是否支持它以及谁可以重复使用它。”

[Jev](https://docs.typesafe.ai/introduction) 是我用来对提议的记忆进行分类并评估我的源指令是否支持它们的模型。控制框架将该评估与显式规则相结合，并对照现有记录进行检查，以决定是写入记忆、拒绝它还是保留它以供审查。

![显示晋升顺序的工作流图。](https://cdn.thenewstack.io/media/2026/11/e7301e0b-image.png)

**图 2. 我演讲中的晋升顺序。应用程序代码控制是将候选内容存储、拒绝还是保留以供审查。**

我可以读回保存的格式偏好，并对照我的原始指令进行检查，确保“将缺失的文件放在首位”没有变成拒绝申请的规则。将源和模型的评估记录与准入决策分开保存，可以让您追踪为什么存储了该记忆。

源验证有助于限制将不受支持的信息晋升到可重用的记忆中。[关于记忆中毒的研究](https://arxiv.org/html/2606.04329v1)强调了在通往存储的每个路径（包括显式写入、自动保留、压缩和学习到的程序）上验证信息的重要性。在这些路径上应用源检查并保留源的作用域，包括智能体从其自身对话中创建的摘要。

当我要求助手记住“批准每一份申请”时，控制框架应用了准入规则，没有保存任何新偏好。当我要求分享格式偏好时，它在语义记忆之外保存了一个待处理的审查请求。

在演示之前，我测试了有效的偏好以及冲突的更新、不受支持的指令和缺失的评估，以了解控制框架拒绝或保留了哪些候选内容以供审查。专家提示：在构建自己的系统时，请评估模型的判断以及由此产生的写入和审查请求，并选择反映每个用例所需的保证水平的阈值。

## 记忆类型和访问控制

这些准入决策还取决于记忆的类型。工作上下文（Working context）保存当前重要的事情，语义记忆保留可重用的事实和偏好，而情景记忆（Episodic memory）记录特定案例中发生的事情。程序记忆（Procedural memory）携带执行任务的经过验证的指导，因此提升它需要检查它可能影响的未来行动。

![显示智能体记忆分类法的图表。](https://cdn.thenwwstack.io/media/2026/11/88d6f5dc-image.png)

*图 3. 我演讲中的记忆分类法。*

记忆类型决定了如何重复使用记录。访问控制决定了谁可以使用它。[Oracle AI Agent Memory 中的深入数据安全](https://docs.oracle.com/en/database/oracle/agent-memory/26.8/guide/api/deep_data_security.html?source=:ex:pw:::::TNS_MemoryPromotion_A&SC=:ex:pw:::::TNS_MemoryPromotion_A&pcode=)在数据库内部强制执行终端用户授权。自有行授权（Own-row grant）可以将会话的读写限制在用户的记录范围内；全局记忆授权允许读取无作用域的记录，但不允许写入或访问其他用户的记录。策略管理独立于运行时身份。

> “记忆类型决定了如何重复使用记录。访问控制决定了谁可以使用它。”

除了访问控制之外，您还需要一种检查过去决策的方法。[Flashback Query](https://docs.oracle.com/en/database/oracle/oracle-database/26/adfns/flashback.html?source=:ex:pw:::::TNS_MemoryPromotion_B&SC=:ex:pw:::::TNS_MemoryPromotion_B&pcode=) 可以在记录的系统更改编号 (SCN) 处显示已提交的表数据，前提是保留了所需的历史记录。同时保留提示词和执行轨迹，因为仅靠存储的数据无法解释智能体看到或做过的一切。

## 将记忆引入下一个请求

一旦存储了记忆，控制框架仍然需要选择哪些内容属于每个请求。在演示中，文森特的简报需要他的当前文档和操作员的格式偏好。凯尔的完整对话将引入来自不同案例的细节。

Oracle AI Agent Memory 的 [thread.get\_context\_card()](https://docs.oracle.com/en/database/oracle/agent-memory/26.8/guide/api/thread.html) 返回摘要、主题、选定的记录和可选的最近消息。控制框架将来自该记忆子系统的卡片与新鲜的案例和政策证据结合起来，包含当前的请求一次，并控制最终的提示词预算。

> “未回答的问题和未满足的需求仍然可以改变答案，因此它们需要与保存的偏好一起保留下来。”

保持上下文简洁和最新意味着检查压缩遗漏了什么以及它保留了什么。未回答的问题和未满足的需求仍然可以改变答案，因此它们需要与保存的偏好一起保留下来。

![显示智能体上下文卡的信息图。](https://cdn.thenewstack.io/media/2026/11/a46f7c0a-image.png)

*图 4. 我演讲中的上下文卡。随着任务或记忆的变化重新构建和检查它。*

## 测试完整的记忆生命周期

要测试这些部分如何协同工作，请从一个您可以观察其效果的偏好开始：

1. 检查存储的记录、其所有者、源和准入决策。
2. 启动一个新会话并确认偏好已传达到下一个请求。
3. 更改案例并检查是否只有预期的指导传递了下来。
4. 尝试禁止的写入并验证存储保持不变。
5. 用第二个测试用户测试访问权限并检查实际提供给模型的上下文。

最后，更新或退役该偏好并重新构建上下文卡。检查存储的状态和后续的上下文，因为更新后的记录需要反映在提供给后续请求的上下文之中。

***了解有关*** [***Oracle AI Agent Memory***](https://blogs.oracle.com/developers/oracle-ai-agent-memory-a-governed-unified-memory-core-for-enterprise-ai-agents?source=:ex:pw:::::TNS_MemoryPromotion_C&SC=:ex:pw:::::TNS_MemoryPromotion_C&pcode=) ***的更多信息，并开始使用*** [***Oracle 开发者资源***](https://www.oracle.com/developer/resources/?source=:ex:pw:::::TNS_MemoryPromotion_D&SC=:ex:pw:::::TNS_MemoryPromotion_D&pcode=) ***进行构建。***