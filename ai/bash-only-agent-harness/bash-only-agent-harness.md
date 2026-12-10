<!--
title: 谷歌DeepMind工程师删除了90%的AI智能体脚手架，推理成本直降一半
cover: https://cdn.thenewstack.io/media/2026/12/058d5be3-getty-images-87hn3jt9vuo-unsplash-1-scaled.jpg
summary: 谷歌DeepMind工程师Philipp Schmid通过实验发现，随着AI模型能力提升，过去复杂的编程智能体脚手架已不再必要。他将系统指令与工具删减90%后，不仅维持了任务准确率，还将推理成本降低了一半，证明了更强的模型需要更少的专用工具。
-->

谷歌DeepMind工程师Philipp Schmid通过实验发现，随着AI模型能力提升，过去复杂的编程智能体脚手架已不再必要。他将系统指令与工具删减90%后，不仅维持了任务准确率，还将推理成本降低了一半，证明了更强的模型需要更少的专用工具。

> 译自：[A Google DeepMind engineer deleted 90% of his AI agent harness — and cut inference costs in half](https://thenewstack.io/bash-only-agent-harness/)
> 
> 作者：Amanda Caswell

**Google DeepMind 员工工程师 [Philipp Schmid](https://www.philschmid.de/) 将他的编程智能体**从 16 个工具、12,400 个 Token 的系统指令和工具定义精简为一个单一的 Bash 工具和 574 个 Token，他发现他以前围绕模型构建的大部分基础设施已不再必要。

在周一发布的 [AI Engineer CODE 演讲](https://ai.engineer/talks/AnUH-wLTizU-i-deleted-90-my-harness-it-got)中，Schmid 展示了一项实验结果：在约 350 个编程、知识工作和终端任务中，使用相同的 Gemini 4 Argon 模型对比了四个智能体脚手架。

根据[该演讲的独立成本拆解](https://intelligentartifact.com/posts/measure-what-your-coding-agent-spends-to-pass/)，虽然基准测试得分在 69.4% 到 74.9% 之间，但配备了 Bash 和媒体查看器的脚手架得分为 72.7%，平均每个任务花费 2.33 美元，而使用专用文件系统工具的配置之一则为 4.68 美元。

使用 Gemini 4 Carbon 和 Gemini 3.5 Flash 进行的独立实验表明，简化脚手架所带来的成本节省取决于底层模型的能力。

> “模型将继续吞噬脚手架。”

Schmid 在[演讲](https://www.youtube.com/watch?v=AnUH-wLTizU&t=790s)中说道：“模型将继续吞噬脚手架。”

Schmid 没有立即回复 *The New Stack* 的置评请求。

## 当模型超越脚手架时

大约每六个月，Schmid 就会从头开始构建一个新的编程智能体脚手架，以确定随着模型能力的提升，哪些组件仍然是必要的。

在 2025 年中期，他的编程智能体依赖于专用工具和广泛的系统提示词来引导模型完成现在可以独立处理的任务。

Schmid 最新的实验性脚手架完全依赖于 [Bash](https://thenewstack.io/deepseek-harness-open-source-plugins/)，赋予模型对其执行环境的直接控制权。作为 CLI 运行的智能体可以通过 Bash 调用自身的另一个实例，并在文件系统中跟踪其进度，而无需依赖专用工具。

在一个示例中，Schmid 展示了如何通过专用文件系统工具修改代码库大约需要 10 个轮次，并且[消耗的 Token 数量是](https://thenewstack.io/agent-harness-token-costs/)使用内联 Bash 脚本在两个轮次中进行相同更改的 10 倍。

在一个独立的 DeepSWE 编程任务中，Gemini 4 Carbon 使用任何一种配置都能成功完成工作，但根据[已发布的 Schmid 结果拆解](https://intelligentartifact.com/posts/measure-what-your-coding-agent-spends-to-pass/)，结构化工具脚手架需要 47 次模型调用和 420 万个 Token，而仅使用 Bash 则需要 18 次调用和 170 万个 Token。

仅 Bash 配置记录了最高的基准测试得分（74.9%）和最高的平均成本（每个任务 5.33 美元），而添加媒体查看器则将每个任务的平均 Token 消耗从 530 万减少到 382 万个 Token，并将缓存命中率提高到 89%（四种配置中最高）。

Schmid 警告说，他在每个脚手架上只运行了每个任务一次，这使得很难确定基准测试得分的差异是否有意义。

## 更强的模型需要更少的工具

使用 Pi 编程智能体脚手架，Schmid 展示了当赋予 Pi 的默认工具访问权限或仅限于 Bash 时，Gemini 3.5 Flash 和 Gemini 4 Carbon 如何对相同的提示词做出响应。

移除专用工具对 Gemini 3.5 Flash 的影响相对较小，它通过 shell 命令执行与以前通过单个文件工具执行的差不多相同的操作序列。模型调用、工具调用和 Token 的数量大致保持不变。

Gemini 4 Carbon 的表现则不同。它不是在各个文件编辑之间返回给模型，而是编写一个单个的 Python 脚本，在一次执行中应用多个更改。

> “当模型变得更好时，它们大致需要更少的工具。”

Schmid 在对比中说道：“当模型变得更好时，它们大致需要更少的工具。”

在 Schmid 的比较中，Carbon 在每次 Bash 调用中平均执行 2.2 到 3.7 个命令，而 Flash 的平均值在 1.3 到 1.8 之间。在某些演示中，Carbon 消耗的 Token 约为其使用专用工具时所需 Token 的三分之一。

在另一个示例中，Gemini 3.5 Flash 通过连续调用来读取和修改文件，而 Carbon 则使用 ripgrep 定位代码库的相关部分，然后通过单个 Python 脚本执行编辑。

## Token 效率优于准确性

Schmid 警告说，模型智能的改进可能会使低效的脚手架更难通过传统的准确性基准测试被识别出来。

> “如果你的脚手架使用起来更复杂，模型就会绕过它。”

Schmid 解释说：“如果你的脚手架使用起来更复杂，模型就会绕过它”，并指出模型需要额外的轮次和 Token 才能达到相同的结果。

他预计，随着开发者审视模型完成任务所需的推理量及其成功完成任务的能力，Token 效率将在 2027 年成为模型评估的更大焦点。

Schmid 预计人们会对 [Code Mode](https://www.philschmid.de/code-mode) 重新产生兴趣，特别是当来自 MCP 服务器的结构化输出允许模型在一个轮次内协调多个操作时。

与 Bash（可能难以检查安全风险）不同，Schmid 建议 TypeScript 抽象可以为开发者提供对其智能体执行的命令的更大监督。

他建议在每次模型发布时重新评估脚手架组件，并计划在六个月后重复他的实验。

他说：“在模型淘汰你的代码之前，先删掉它。”