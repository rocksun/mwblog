![Running neon robot](https://cdn.thenewstack.io/media/2026/11/dd1dad7f-rizal-ramadhany-yc1ui68rkne-unsplash-1024x819.jpg)

**过去一年中，AI性能取得的一些最大进展来自于**对控制框架（harness）的改进，而不是模型本身。但 Vercel 首席执行官 [Guillermo Rauch](https://www.linkedin.com/in/rauchg/) 认为，随着模型变得更加强大，开发者花费数月时间精细调整的一些实现细节将变得不再那么显眼，而用于执行智能体的基础设施将变得更加重要。

> “随着 AI 变得越来越聪明，实现细节逐渐模糊：权限、代码差异、命令、工具调用……控制框架本身也在淡出。”

“随着 AI 变得越来越聪明，实现细节逐渐模糊：权限、代码差异、命令、工具调用，”Rauch 在 [X 平台上的一篇帖子](https://x.com/rauchg/status/2125650675665432995)中写道。“控制框架本身也在淡出。”

Rauch 并不期望控制框架完全消失。他认为其角色正在向执行智能体和保持其状态转变。

Vercel 在周三发布的 [Workflow SDK 5.8](https://vercel.com/changelog/workflows-speculative-execution) 中展示了这种架构的雏形，该版本引入了重新构建的执行引擎，大幅降低了运行持久化智能体相关的基础设施开销。

## 模型调用之间的延迟

推理速度仅占智能体总执行时间的一部分。大部分延迟会累积在处理模型调用之间工作的基础设施中。

Vercel 的新执行引擎通过对可重试的工作流步骤进行投机执行，解决了这一开销问题。

在其[基准测试](https://vercel.com/changelog/workflows-speculative-execution)中，Vercel 报告称，在 Workflow SDK 5.2 和 5.8 版本之间，p75 步骤到步骤的开销从 85 毫秒降至 7 毫秒。

> 涉及持久化 Token 流式传输和工具调用的五轮智能体循环仅产生 900 毫秒的基础设施开销……

涉及持久化 Token 流式传输和工具调用的五轮智能体循环仅产生 900 毫秒的基础设施开销，而上一版本则需要三秒钟。

当智能体并行运行多个任务时，性能提升尤为明显。在 Vercel 对 256 个并行步骤的基准测试中，执行开销从 13.5 秒降至 2.5 秒。函数花费在应用程序步骤代码之外的时间也缩短了近 14 倍。

所有这些改进都不需要切换模型、修改 Prompt 或赋予智能体额外的推理能力。

随着推理速度越来越快，持久化状态、调度执行以及恢复工作流的开销在智能体端到端延迟中将占有更大的比重。

## 投机执行及其局限性

Vercel 对投机执行的实现要求步骤具有幂等性。对于无法安全重复的操作，开发者可以通过将 `maxRetries = 0` 来禁用投机和重试。

> 即使模型在编排自身工作方面变得更好，它们仍然依赖底层基础设施来实现持久执行和故障恢复。

即使模型在编排自身工作方面变得更好，它们仍然依赖底层基础设施来实现持久执行和故障恢复。

## 一个 6 MB 的编程控制框架

Rauch 对智能体控制框架的愿景体现在 fx 的设计中。尽管支持子智能体、MCP、技能、会话、持久化执行、ACP、终端用户界面和网络传输，但 Rauch 表示该控制框架依然控制在 6 MB 以内。

Vercel 已将类似的架构方法应用到 [eve（一个将智能体视为目录的开源框架）](https://thenewstack.io/vercel-launches-eve-an-open-source-framework-that-treats-agents-as-directories/)中，该框架使用持久化工作流在中断之间保持状态。

其他基础设施提供商正在将智能体编排与维持执行所需的资源分离。OpenAI [在其 Agents SDK 中将智能体控制框架与计算环境分离](https://thenewstack.io/openai-agents-sdk-sandboxes/?)，而 Render [推出了能够无限期运行的 AI 沙盒](https://thenewstack.io/render-vercel-ai-sandboxes?)，并配有持久化工作流和持久化文件存储。

## 控制框架工程的下一步发展

当今的很大一部分控制框架工程都涉及绕过模型的局限性。随着模型在管理自身工作方面变得更好，开发者可能需要更少特定于应用程序的编排。

执行保证更难以被抽象掉。即使是能力极强的模型，也依赖于能够管理并发进程、保持状态以及从故障中恢复的基础设施。

Vercel 最新的基准测试印证了 Rauch 的预测：竞争优势将从让智能体变得更聪明，转向构建使它们更快、更可靠的基础设施。

这篇文章最早发布在 [The New Stack](https://thenewstack.io)，标题为 [Vercel’s CEO thinks the next big AI speedup won’t come from smarter models](https://thenewstack.io/vercel-workflow-sdk-harness/)。