<!--
title: 苦涩的教训
cover: https://cdn.thenewstack.io/media/2026/12/d0a377ca-landscape-illustration-1024x576.jpg
summary: 微软等机构研究人员开源了实验性智能体框架Freehand，探讨AI智能体设计的苦涩教训。研究表明，随着模型能力增强，主流智能体框架中的繁重指令和工具反而成为限制其性能的枷锁。极简设计不仅能提升任务表现，还能大幅降低运行成本。
-->

微软等机构研究人员开源了实验性智能体框架Freehand，探讨AI智能体设计的苦涩教训。研究表明，随着模型能力增强，主流智能体框架中的繁重指令和工具反而成为限制其性能的枷锁。极简设计不仅能提升任务表现，还能大幅降低运行成本。

> 译自：[The bitter lesson](https://thenewstack.io/microsoft-freehand-agent-harness/)
> 
> 作者：Paul Sawers

谁来决定AI智能体如何处理任务：是构建智能体框架的人，还是模型本身？

这是来自微软和三所中国大学的研究人员团队通过 [Freehand](https://microsoft.github.io/FreeHand/) 试图回答的问题。Freehand 是一个实验性的开源智能体框架，赋予了 AI 模型对其运作方式更大的自主权。

而且，平心而论，开发者们已经注意到了这一点。自微软于 12 月 1 日悄悄发布代码以来，[Freehand 仓库](https://github.com/microsoft/FreeHand/)已经收获了超过 11,000 个 GitHub Star 和 900 多个 Fork。[根据 Star 追踪网站 MostStarred 的数据](https://moststarred.com/trending/week)，在截至 12 月 13 日的一周内，它是整个 GitHub 上增长第八快的仓库；[根据 GitHub 的仓库搜索结果](https://github.com/search?q=created%3A%3E2026-11-13&type=repositories&s=stars&o=desc)，它也跻身过去一个月创建的、获得 Star 最多的 5 个*新*仓库之列。

## 苦涩的教训

在 12 月初发表的[一篇论文](https://arxiv.org/pdf/2612.02442)中，题为《*Freehand: The Bitter Lesson Comes to Agent Harnesses*》（Freehand：苦涩的教训降临智能体框架），作者们认为，许多内置于 Claude Code 和 Codex 等流行智能体框架中的机制，正在日益损害它们旨在支持的模型的性能。

事实上，这个标题是在向强化学习先驱兼图灵奖得主 [Rich Sutton](https://www.researchgate.net/profile/Richard-Sutton-6) [2019 年一篇具有影响力的文章](https://bitterlesson.org/)致敬。Sutton 借鉴了七十年的 AI 研究成果，指出利用不断增长的计算能力的通用方法，最终会胜过那些依赖于显式编码到系统中的人类专业知识的方法——所谓的“苦涩的教训”是，研究人员为将知识构建到 AI 系统场所付出的苦心孤诣的工作，最终往往会变得多余。

Freehand 的研究人员认为，类似的模式正在智能体框架设计中上演。最基础的是，框架运行着一个循环：它向模型提供上下文，执行模型请求的操作，并将结果反馈回去，以便模型决定下一步做什么。

> “主流框架已经变得笨重。”

研究人员指出，围绕这个循环，“主流框架已经变得笨重。”例如，Codex 提供了数千字的行为主义指令和 20 多个可调用工具；Claude Code 具有类似的大型工具集，并在执行期间发出提醒；Gemini CLI 则规定了一系列的研究、规划和执行顺序。

引入这些机制是为了弥补早期 AI 模型局限性。研究人员认为，随着这些模型变得更有能力，旨在支持它们的机制反而有可能成为它们的绊脚石。

研究人员指出：“对于较弱的模型，这些预设拐杖；而对于前沿模型，它们则变成了笼子。”

剥离智能体框架已经有一些先例。例如 [DeepSeek 的开源智能体框架](https://thenewstack.io/deepseek-harness-open-source-plugins/)于 8 月首次亮相，它包含一个极简模式，仅向模型暴露两个工具：Bash Shell 和文本编辑器。

然后[还有 Pi](https://thenewstack.io/pi-agent-mcp-codemode/)，这是一个轻量级、可扩展的编码智能体，它允许模型按需发现模型上下文协议（MCP）工具，而不是预先加载它们的定义，以此来节省上下文空间。

事实上，Freehand 的作者强调 Pi 对他们自己的项目产生了影响。

他们写道：“在实践者的系统中，Pi 是一个关键的概念前身，它激发了极简主义方向，认为前沿模型在没有沉重提示词的情况下已经知道如何作为编码智能体行动，并提倡轻量级的 Shell 工具。”

通过 Freehand，研究人员本质上试图测试当模型只被赋予一个 Bash Shell、管理自身工作内存的能力以及资源消耗信息时会发生什么。

研究人员总结道：“随着模型变得更强大，最好的框架就是那个管得最少的框架。”

> “随着模型变得更强大，最好的框架就是那个管得最少的框架。”

## 将 Freehand投入使用

微软在宽松的 MIT 许可证下发布了 Freehand，开发者可以通过终端、浏览器或桌面应用程序将其用作独立的编码智能体。

Freehand 是微软研究院更广泛的 [AgentOpt 系列](https://github.com/microsoft/FreeHand/#agentopt-series)的一部分，该系列是一系列研究项目，旨在探讨如何改进 AI 智能体系统的不同组件，包括技能、训练环境和评估器。

桌面应用程序目前处于 Beta 测试阶段，除了文件浏览器、Git 控件和终端之外，还拥有熟悉的基于聊天的界面。在一个演示中，研究人员任务 OpenAI 的 GPT-6-astra 模型在名为 `textkit.py` 的 Python 文件中添加一个带有测试的 `word_count` 函数。模型检查现有代码，实现该函数，编写七个新测试并运行完整的测试套件，所有 12 个测试在 22 秒内全部通过。

开发者可以在桌面和终端界面之间切换而不会丢失会话，或者通过[智能体客户端协议（Agent Client Protocol）](https://agentclientprotocol.com/)通过兼容的代码编辑器访问 Freehand。

![Freehand's desktop coding agent in action.](https://cdn.thenewstack.io/media/2026/12/d8c0d71f-gifmain.gif)

*Freehand 的桌面编码智能体正在运行。*

然而，幕后发生的事情与大多数编码智能体有很大不同。Freehand 的默认系统提示词运行约 200 字，主要用于解释模型运行的环境。通过访问 Bash，模型可以设计自己的工具和脚本、确定命令运行的时长，并直接编辑其对话历史记录以丢弃不再需要的信息。

如果愿意，开发者可以启用自动上下文压缩，尽管默认情况下它是禁用的。当无法再容纳在模型的上下文窗口中时，Freehand 还保留了一个概括对话的备用机制。

研究人员发现，这种方法可能对成本产生显著影响。在跨五个基准测试（使用 OpenAI 的 GPT-6-astra 和 Anthropic 的 Claude Opus 5.5）中，Freehand 的平均得分为 63.2%，而这些模型各自的第一方框架 Codex 和 Claude Code 的平均得分为 58.4%。每个任务的平均成本为 3.41 美元，而第一方框架则为 6.48 美元——成本降低了约 47%。

在两项指标上，Freehand 也都领先于 OpenCode、Pi 和 DeepSeek Harness。执行时间的差异不太明显，Freehand 平均每个任务 31.7 分钟，而第一方框架平均为 33 分钟。

![Freehand benchmark results against rival agent harnesses.](https://cdn.thenewstack.io/media/2026/12/bad7688b-readme-header-benchmarks-1024x576.png)

*Freehand 与竞争对手智能体框架的基准测试结果。*

然而，这些结果有一个重要的限制条件。当研究人员使用能力较弱的模型（包括 Claude Sonnet 5.5 和 GPT-6 Sol）运行另一组测试时，这些模型在使用各自的第一方框架时表现更好。这表明考虑使用 Freehand 的开发者需要特别注意他们与其一起使用的模型。

## 赋予模型自由度

可以从 [Python Package Index (PyPI)](https://pypi.org/project/freehand-ai/) 通过 `pip install freehand-ai` 安装 Freehand，之后开发者可以使用他们首选的模型提供商进行身份验证，并从项目目录启动智能体。

Freehand 直接支持 OpenAI 和 Anthropic，以及通过 Amazon Bedrock、Microsoft Foundry、Google Vertex AI 和与 OpenAI 兼容的 API 提供模型。ChatGPT Plus 和 Pro 订阅者也可以使用其现有账户登录，开发者可以在会话中途在模型和提供商之间切换。

Freehand 支持 macOS 和 Linux，其终端和浏览器界面也可以通过适用于 Linux 的 Windows 子系统 (WSL2) 在 Windows 上访问。开发者可以直接从项目的 [GitHub Releases 页面](https://github.com/microsoft/FreeHand/releases)下载桌面应用程序，并为 Apple Silicon Mac 和 Linux 提供预览版安装程序。安装程序目前未签名，不过开发者也可以从源码构建应用程序。原生 Windows 支持正在开发中。

然而，Freehand 设计中更重要的一方面涉及安全性。微软将该项目指定为 Alpha 阶段软件，没有内置的沙箱或命令批准机制。

开发者在项目的 [README](https://github.com/microsoft/FreeHand/blob/main/README.md) 中警告说：“Alpha。Freehand 没有沙箱：模型的命令是在你的权限下运行的，没有任何东西会事先询问。”

这意味着智能体可以访问用户的文件、网络、凭据和环境变量。微软建议在处理不受信任的代码时，在容器或虚拟机内部运行 Freehand。该项目还表示不收集任何遥测数据，并且仅从用户明确信任的目录加载特定于项目的指令和技能。

这项研究还可能对开发者如何构建自己的智能体产生影响。在上周四的一篇[博客文章](https://devblogs.microsoft.com/agent-framework/freehand-with-maf/)中，微软高级软件工程师 [Eduard van Valkenburg](https://www.linkedin.com/in/eavanvalkenburg/) 演示了开发者如何使用 [Microsoft Agent Framework](https://github.com/microsoft/agent-framework) 的现有组件复制 Freehand 的核心设计，而无需对框架本身进行任何更改。他的 Python 示例还使用 Docker 来隔离命令执行。

为了测试这种方法，van Valkenburg 让 GitHub Copilot CLI 以及他受 Freehand 启发运行四个不同模型的智能体去修复 Agent Framework 代码库中的序列化漏洞。所有五次尝试都产生了相同的修复方案并通过了 48 项独立检查，不过通过实验框架运行四个模型的估计成本从 GPT-6-astra 的 0.79 美元到 Claude Haiku 5.5 的半美分不等。

> “突出的地方在于，一小部分现有的 Agent Framework 组件达到了相同的修复，并且模型选择成为了你可以从仪表盘上直接看到的成本杠杆。”

van Valkenburg 承认该漏洞相对简单，更复杂的任务可能需要能力更强的模型。但该实验说明了开发者如何构建自己的轻量级智能体，并根据单个任务的需求调整模型的选择。

van Valkenburg 写道：“突出的地方在于，一小部分现有的 Agent Framework 组件达到了相同的修复，并且模型选择成为了你可以从仪表盘上直接看到的成本杠杆。”