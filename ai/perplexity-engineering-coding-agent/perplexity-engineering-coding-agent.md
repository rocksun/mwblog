<!--
title: 一套架构，多种模型与设备：Perplexity 推出全新编程智能体
cover: https://cdn.thenewstack.io/media/2026/12/33ff8535-guilherme-zamarioli-youssef-mpgbv7mn4fu-unsplash-1024x879.png
summary: Perplexity 推出了全新的编程智能体 Perplexity for Engineering，允许开发者在任务进行中无缝切换不同 AI 模型，并跨多台机器调度智能体。该工具在基准测试中表现亮眼，凭借其中立性与多模型协同架构直接对标 Anthropic、OpenAI 和谷歌的同类产品。
-->

Perplexity 推出了全新的编程智能体 Perplexity for Engineering，允许开发者在任务进行中无缝切换不同 AI 模型，并跨多台机器调度智能体。该工具在基准测试中表现亮眼，凭借其中立性与多模型协同架构直接对标 Anthropic、OpenAI 和谷歌的同类产品。

> 译自：[One harness, multiple models and machines](https://thenewstack.io/perplexity-engineering-coding-agent/)
> 
> 作者：Paul Sawers

随着[周四发布](https://www.perplexity.ai/hub/blog/introducing-perplexity-for-engineering)[Perplexity for Engineering](https://www.perplexity.ai/hub/solutions/engineering)，[Perplexity](https://www.perplexity.ai/www.perplexity.ai/) 成为最新一家进军 AI 编程智能体领域的公司。这是一个允许开发者在任务进行中随时切换 AI 模型并在多台机器上运行智能体的编程智能体。

这家成立于 2022 年、总部位于旧金山的公司以其 AI 驱动的搜索引擎而闻名。但 Perplexity 正将越来越多的注意力转向具身智能/智能体 AI，将其通用的 Computer 智能体[引入本地 Nvidia 驱动的机器](https://thenewstack.io/perplexity-portable-computer-nvidia/)和[Windows 电脑](https://thenewstack.io/perplexity-portable-computer-windows/)中，并配备了[底层的智能体架构（agent harness）](https://thenewstack.io/perplexity-agent-harness-security/)，旨在将推理与执行权限分离。

9 月，Perplexity 透露了两名工程师和数百个 AI 智能体如何在[推出 11 月的 Teammates 之前](https://thenewstack.io/perplexity-teammates-agent-orchestration/)[构建了](https://thenewstack.io/perplexity-cobbledb-ai-database/)自己的数据库 CobbleDB，允许用户将日常职责分配给持久化的 AI 智能体。

现在，通过 Perplexity for Engineering，该公司将许多这些功能融合在一起，直接与 Anthropic 的 Claude Code、OpenAI 的 Codex 以及谷歌的 Antigravity 展开竞争——并且使用的正是这些公司的模型。

早期的基准测试结果表明，它完全有能力与这些产品一较高下。

![Perplexity for Engineering 将桌面端、移动端和网页端的编程会话连接起来。](https://cdn.thenewstack.io/media/2026/12/7309c09f-maingif.gif)

*Perplexity for Engineering 将桌面端、移动端和网页端的编程会话连接起来。*

## 一套架构，多种模型与设备

Perplexity 的核心主张是，开发者应该能够利用 AI 模型的发展成果，而无需改变他们的编程环境或放弃已经进行的会话。

这个新的编程智能体建立在 Perplexity 重新设计的智能体架构之上，融合了一项名为“代码模式（Code Mode）”的技术，该公司[本月早些时候](https://www.perplexity.ai/en-GB/hub/blog/introducing-code-mode-in-the-agent-api)在其智能体 API 中引入了该技术。这允许 AI 模型以编程方式执行批量工具调用，从而减少推理开销。

通过将会话历史和项目上下文与底层模型分开存储，Perplexity 使开发者能够在不同供应商的模型之间交替，或为每个模型分配不同的职责，例如生成代码和审查代码。

> “任何不切换模型的程序员都将被时代抛弃。”

Perplexity 首席传播官 [Jesse Dwyer](https://www.linkedin.com/in/tinyideas/) 指出了新模型进入市场的频率，他指出仅谷歌、Anthropic 和 OpenAI 三家公司今年就已经发布了远超 100 个模型。然而，在 Perplexity 的任务中途切换模型确实会产生额外的推理成本，这会随着会话期间积累的上下文数量而增加。Dwyer 认为，这是一个完全值得付出的微小代价。

“任何不切换模型的程序员都将被时代抛弃，”Dwyer 告诉 *The New Stack*。“权衡只是一次转换[对新模型的第一次请求]。新模型会以未缓存的价格读取你的历史记录一次，对话和你的代码也会随之迁移。”

![在单个编程会话中在不同的 AI 模型之间切换。](https://cdn.thenewstack.io/media/2026/12/42d3d879-gif-switch-frontier-models-mid-session-or-pair-two-models-where-one-writes-code-and-another-reviews-it.gif)

*在单个编程会话中在不同的 AI 模型之间切换。*

Perplexity 还正在解决开发者在同时运行多个编程智能体时遇到的硬件限制。通过名为“已连接设备（Connected Devices）”的功能，开发者可以将任务分发到他们自己的计算机和远程服务器上，导入现有的 SSH 配置来连接他们的机器。

这意味着开发者可以配置一个智能体在笔记本电脑上运行单元测试，而另一个智能体在远程 GPU 服务器上执行计算密集型任务。开发者还可以通过网页、Slack 或 Perplexity 的移动应用远程监控进度并审查代码更改。

![将编程智能体连接到本地和远程开发机器。](https://cdn.thenewstack.io/media/2026/12/76aae20e-gif-connected-devices-link-your-laptop-workstation-and-remote-linux-or-gpu-servers-to-the-mac-app-and-perplexity-cli.gif)

*将编程智能体连接到本地和远程开发机器。*

与此同时，Perplexity 现有的 [Teammates](https://www.perplexity.ai/hub/products/teammates) 智能体可以承担超出单个编程会话范围的职责，例如监控新部署的功能并在问题出现时进行调查，前提是重大操作需要人类批准。

Perplexity 还拥有一些独立的基准测试结果，为其多模型方法提供了有力证明。在汇总了三个基准测试结果的[人工分析编码智能体指数（Artificial Analysis Coding Agent Index）](https://artificialanalysis.ai/agents/coding-agents?routers=true)上，Perplexity 的命令行界面（CLI）在使用谷歌的 Gemini 4 Carbon 编写代码、Anthropic 的 Claude Opus 5.5 进行审查时得分为 60。这使其领先于这两家公司自己的编程工具 Antigravity 和 Claude Code，并与 GitHub Copilot Fusion 并列第一。

然而，正如人工分析（Artificial Analysis）[所指出的](https://artificialanalysis.ai/articles/perplexity-cli-ties-github-copilot-fusion-to-lead-the-coding-agent-index)，Perplexity 平均每个任务的 API 成本为 10.92 美元，大约是 Copilot Fusion（4.13 美元）的 2.6 倍。

![Perplexity 和 GitHub Copilot Fusion 在人工分析编码智能体指数中领先。](https://cdn.thenewstack.io/media/2026/12/20d33da2-ai-coding-agent-benchmarks-leaderboard-artificial-analysisad.png)

*Perplexity 和 GitHub Copilot Fusion 在人工分析编码智能体指数中领先。（图片来源：Artificial Analysis）*

Perplexity for Engineering 面向 Pro 和 Max 订阅者通过其 Mac 应用以及适用于 macOS 和 Linux 的 CLI 提供。开发者还可以从 Claude Code 和 Codex 导入现有的对话、技能和远程 MCP 服务器。

## 模型中立性的理由

Perplexity 正在进入一个日益拥挤的市场。上周，瑞士隐私软件公司 [Proton 推出了自己的编程智能体](https://thenewstack.io/proton-lumo-code-privacy/) Lumo Code，重点是保护敏感数据。与此同时，微软研究院[最近推出了 Freehand](https://thenewstack.io/microsoft-freehand-agent-harness/)，这是一个实验性的开源智能体架构，赋予 AI 模型对其执行任务方式和管理自身上下文的更大控制权。

这也是出现整合迹象的时期。周三，Replit [宣布已收购 Cline](https://www.prnewswire.com/news-releases/replit-acquires-cline-to-accelerate-enterprise-ai-software-development-302968607.html)（同名开源编程智能体背后的公司），从而增强了其为希望在自己基础设施上运行智能体的企业客户服务的能力。

就 Perplexity 而言，它拥有相当可观的资金支持。周一周三，联合创始人兼 CEO [Aravind Srinivas 在 LinkedIn 上透露](https://www.linkedin.com/feed/update/urn:li:activity:7538273805308391425/)，该公司最新一轮融资对其估值达到 350 亿美元，Nvidia 也是其大牌投资者之一。虽然 Srinivas 没有透露公司筹集了多少资金，但他表示企业客户现在占其收入的 48%。

> “Perplexity 的优势在于中立性。”

Dwyer 认为，Perplexity 的部分竞争优势源于主要 AI 实验室的商业激励。对于这些公司来说，编程智能体代表了另一个将其自身模型变现的途径，这可能会限制它们整合来自竞争对手的更便宜或更强大替代品的动力。

“Perplexity 的优势在于中立性，”Dwyer 说。“我们从第一天起就保持模型无关性（model agnostic）。让来自两个实验室的模型在同一个任务上工作，需要的不仅仅是一个模型菜单。必须有东西来决定哪个模型负责，以及它将什么交接给另一个模型。”

在本周早些时候[发布的研究中](https://www.perplexity.ai/hub/blog/collaboration-beats-routing)，Perplexity 发现将[谷歌的 Gemini 4 Neon](https://thenewstack.io/gemini-neon-antigravity-harness/) 与 [DeepSeek-V4.1-Flash](https://thenewstack.io/deepseek-flash-parallel-calls/) 配对，在三个基准测试中产生了与单独运行谷歌模型相当的结果，成本大约降低了一半，尽管大部分节省来自研究任务。

“一个靠自己的 Token 赚钱的实验室没有理由去构建这个，”Dwyer 补充道。

Perplexity 还必须应对采取了类似多模型哲学的公司。早在 10 月份，[GitHub 就推出了 Copilot Fusion](https://thenewstack.io/github-copilot-fusion/)，它自动化了模型选择并协调了不同模型对编程任务的贡献。正如人工分析的结果所表明的那样，GitHub 已经设法以大幅降低的 API 成本实现了相同的基准分数，这表明单靠模型中立性可能为 Perplexity 提供有限的竞争差异化。

> “一个靠自己的 Token 赚钱的实验室没有理由去构建这个。”

Perplexity 的理由还取决于其在整个业务中部署编程智能体的经验。联合创始人兼首席战略官 [Johnny Ho](https://www.linkedin.com/in/hjohnny/) 在 X 上的一篇帖子中表示，过去六个月里，Perplexity 合并的拉取请求（pull request）数量增加了 3.7 倍，其中源自工程以外员工的数量增加了 2.6 倍。他补充说，在过去的三个月里，事故减少了 11%，而代码回滚率下降了 55% 以上。

对 Ho 来说，构建更多软件的能力给工程师带来了另一个挑战：首先确定哪些问题值得解决。

“现在知识和执行力都很丰富，依然稀缺的是我们的注意力、我们的判断力以及我们对世界的理解，”Ho [写道]