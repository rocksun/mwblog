<!--
title: 编码智能体等待的地方
cover: https://cdn.thenewstack.io/media/2026/12/f18f1693-adrian-newell-yo_ezwlsofo-unsplash-1-1024x576.jpg
summary: DeepSeek发布了DeepSeek-V4.1-Flash-1214模型，通过改进并行工具调用显著减少了智能体等待时间，在多个基准测试中表现优异，开发者无需改动代码即可享受性能提升。
-->

DeepSeek发布了DeepSeek-V4.1-Flash-1214模型，通过改进并行工具调用显著减少了智能体等待时间，在多个基准测试中表现优异，开发者无需改动代码即可享受性能提升。

> 译自：[Where coding agents wait](https://thenewstack.io/deepseek-flash-parallel-calls/)
> 
> 作者：Amanda Caswell

**通过 DeepSeek 的 API 运行编码智能体的开发者今天迎来了一次重大的性能提升**，而且无需修改一行代码。

DeepSeek 于周一发布了 [DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214)，并表示自 10 月以来，对并行工具调用的改进在没有显著改变 Token 输出的情况下，大幅减少了智能体等待结果的时间。

根据 DeepSeek 使用 Anthropic 的 Claude Code 测试工具进行的评估，在 Terminal-Bench 4.1 上，更新后的模型得分为 61.1%，高于 10 月份的 39.2%。这使得 Flash 的表现仅比 OpenAI 的 GPT-6.2 Sol（在 DeepSeek 的对比中得分为 61.5%）低半个百分点，落后于 Kimi K3.1 Pro 的 68.2% 和 Anthropic 的 Claude Opus 5.5 的 66.4%。

> 在 API 定价保持不变的情况下，运行长期智能体工作负载的开发者可能会看到执行时间的大幅缩短……

在 API 定价保持不变的情况下，运行长期智能体工作负载的开发者可能会看到执行时间的大幅缩短，尽管 DeepSeek 尚未披露与前代模型相比，使用新模型成功完成一项任务的成本是多少。

## 编码智能体等待的地方

当构建失败时，智能体可以在同一轮次中拉取 CI 日志并在代码库中搜索有问题的依赖项，而不必等待日志返回后再发出另一个请求。

DeepSeek 报告称，在 DeepSWE v1.1 和 Terminal-Bench 4.1 上，相对于实际墙钟时间的性能均有所提升，并将这归功于并行工具调用“极大地缩短了端到端任务完成时间”。

## 测试工具决定节省效果

[MiniMax 最近在八个智能体测试工具中测试了同一模型](https://thenewstack.io/minimax-harness-token-benchmark/)，发现其中一个配置消耗的 Token 数量几乎是另一个配置的三倍，而基准测试性能的差异却不到四个百分点。

> 当 Flash 在单个轮次中请求多个操作时，以串行方式执行它们的测试工具节省了推理调用，但对缩短这些操作完成所需的时间毫无帮助。

当 Flash 在单个轮次中请求多个操作时，以串行方式执行它们的测试工具节省了推理调用，但对缩短这些操作完成所需的时间毫无帮助。

一个在应用补丁完成之前就开始运行测试的智能体，可能会花费几次昂贵的推理调用来调试一个在补丁完成后就会消失的故障。

Flash 在 Terminal-Bench Science 0.1 上的得分为 46.5%，高于 10 月份的 11.3%，超越了 MiniMax M4 和 Kimi K3.1 Pro。

## Flash 仅在 SWE-sweep 中胜出

在 DeepSeek 发布的五个基准测试中，Flash 仅在 SWE-sweep 中胜出。其得分从 4.9% 上升至 13.1%，击败了得分 11.6% 的 GPT-6.2 Sol 和得分 10.1% 的 Claude Opus 5.5。

这些收益中有多少应归功于并行工具调用很难确定。DeepSeek 没有发布启用和禁用并行工具调用的 12 月检查点对比消融实验，也没有指明竞争模型是否在相同的 Claude Code 配置下运行。

## 任务的真实成本

在非高峰时段，开发者每百万未缓存输入 Token 支付 0.15 美元，每百万输出 Token 支付 0.60 美元，而缓存输入的费用则降至每百万仅 0.003 美元。DeepSeek 在高峰时段将这三项费率均翻倍。

[Requesty 最近发现](https://thenewstack.io/claude-prompt-cache-costs/)，在其平台 30 天的流量中，提示词缓存过期占 Claude 花费的 23.1%。

更少的推理调用可以通过减少 Flash 处理其对话历史记录的频率来降低成本，但是如果第一个文件包含了它所需的一切，一个同时检索几个大文件的智能体可能会产生数千个不必要的输入 Token。

更大的节省可能来自于在第一次尝试时完成更多任务。一项包含 22 种配置的 [FrontierHarness 基准测试](https://thenewstack.io/coding-agent-harness-costs/)将近 65% 的估计推理花费归因于未通过验证或超时的运行。

> 鉴于 Flash 基准测试得分的提高，即使单次尝试消耗更多 Token，开发者在每个成功任务上的花费也可能会大大减少。

鉴于 Flash 基准测试得分的提高，即使单次尝试消耗更多 Token，开发者在每个成功任务上的花费也可能会大大减少。DeepSeek 尚未发布两个版本之间的成本对比来证实这些节省。

DeepSeek 于周一自动升级了现有的 `deepseek-flash` API 客户，并以 MIT 许可证发布了模型权重。