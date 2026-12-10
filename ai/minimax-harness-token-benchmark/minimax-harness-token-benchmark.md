<!--
title: 相同的AI模型消耗了近3倍的Token——而原因不在于模型本身
cover: https://cdn.thenewstack.io/media/2026/12/69668be2-getty-images-s4vtelcp9yg-unsplash-1-scaled.jpg
summary: MiniMax研究发现，相同的AI模型在不同智能体框架下运行，Token消耗量可相差近3倍，但基准测试性能差异却很小。这表明智能体框架的选择对大模型的使用成本有着决定性影响。
-->

MiniMax研究发现，相同的AI模型在不同智能体框架下运行，Token消耗量可相差近3倍，但基准测试性能差异却很小。这表明智能体框架的选择对大模型的使用成本有着决定性影响。

> 译自：[The same AI model used nearly 3x more tokens — and the model wasn't the reason](https://thenewstack.io/minimax-harness-token-benchmark/)
> 
> 作者：Amanda Caswell

同样的AI模型消耗了近3倍的Token——而原因不在于模型本身

MiniMax 发现，相同的AI模型根据其运行所在的智能体框架的不同，消耗的 Token 数量几乎可以达到三倍，而基准测试性能的差异却相对较小。

> ……该公司在从软件工程到深度检索的 230 个任务中，使用相同的 M4 模型检查点评估了八个智能体框架。

在[周三发布的的技术报告](https://x.com/MiniMax_AI/status/2130562277208420363)中，该公司在从软件工程到深度检索的 230 个任务中，使用相同的 M4 模型检查点评估了八个智能体框架。

## 框架决定 Token 开销

在每个框架都运行在其默认配置下的情况下，Claude Code 记录了最高的总分（58.18%），每个任务平均消耗 48.2300 万个原始 Token。

据该公司称，MiniMax Code 的得分为 57.59%，消耗了 20.6800 万个 Token，在基准测试性能没有统计学显著差异的情况下，消耗量减少了 57.1%。

在[周三发布的独立测试](https://news.sulat.com/2026/12/09/minimax-code)中，Sulat 的 [JP Caparas](https://www.linkedin.com/in/jpcaparas/) 发现，即使不改变框架，同一模型在同一任务的不同运行之间，Token 消耗量也有相当大的差异。

## 浏览器上下文，精简优化

在一次浏览器自动化实验中，MiniMax 通过批处理浏览器操作并将页面快照压缩为每个可操作元素一行，将 Token 消耗从 1590 万减少到 143 万，模型请求从 132 次减少到 26 次。

MiniMax 报告称，其浏览器优化在 210 个 WebArena Verified 任务中节省了 40% 的 Token，同时基准测试分数从 81.0 跃升至 82.9。该公司在 OSWorld 2.1 上看到了更大的节省，Token 消耗减少了 51%，得分为 69.2（高于 62.8）。

当 [MCP 目录](https://thenewstack.io/how-to-reduce-mcp-token-bloat/)超过 64 个工具时，MiniMax 使用 BM25 来搜索相关工具并在需要时加载其架构，这保留了缓存的提示词前缀。

由于 [MiniMax Code](https://github.com/MiniMax-AI/minimax-code) 默认启用了程序化工具调用，正在调查代码库的智能体可以在 QuickJS WebAssembly 沙箱内的单个 JavaScript 程序中运行多次文件搜索。智能体在将搜索结果发回模型之前会在本地对其进行过滤。

## 相同任务，Token 数量大幅波动

Caparas 在 MiniMax Code、Claude Code 和 opencode 上运行了 M4，每个框架在三个任务之一上消耗的 Token 最少。

在修复五个预设 Bug 时，Claude Code 的中位 Token 消耗量为 111,000 个，而 MiniMax Code 为 159,000 个，opencode 为 260,000 个。在代码库调查中，opencode 仅消耗了 38,000 个 Token，而 Claude Code 为 120,000 个，MiniMax Code 为 160,000 个。MiniMax Code 在构建基于浏览器的专注计时器时消耗的 Token 最少。

> “……我的结果既不能证实也不能否定它的数字。”

“我的任务太小，无法使用工具搜索、程序化工具调用或协调器，MiniMax 称节省正是来自于这些功能，”Caparas 告诉 *The New Stack*。“所以我的结果既不能证实也不能否定它的数字。”

Caparas 建议在得出关于框架效率的结论之前，将同一任务运行多次。“在我的运行中，同一个框架在同一个 Bug 修复上的 Token 数量从 93K 到 173K 不等，因此单次运行说明不了什么，”Caparas 告诉 *The New Stack*。

在对框架进行基准测试时，Caparas 建议使用测试来验证智能体是否完成了分配的工作，并根据 Token 类型计算推理成本。

> “opencode 的 32,000 个 Token 输出限制在它编写文件之前就被 M4 的思考过程耗尽了，因此一个默认设置就可以决定一次运行的成败。”

“opencode 的 32,000 个 Token 输出限制在它编写文件之前就被 M4 的思考过程耗尽了，因此一个默认设置就可以决定一次运行的成败，”Caparas 告诉 *The New Stack*。

Caparas 是 OpenAI、Firecrawl 和 Devin 的大使，他在其 Sulat 文章中披露了这一合作关系。

## 相比 Codex 的成本优势缩小

在八个框架中，开源的 pi 框架消耗的 Token 最少，每个任务 1735 万个，得分为 54.19%；而 OpenAI 的 Codex 得分为 56.90%，消耗了 2131 万个 Token。

MiniMax Code 比 Codex 少消耗 3% 的 Token，但在考虑了[提示词缓存](https://thenewstack.io/claude-prompt-cache-costs/)之后，与其相比，其估计的成本优势缩小至仅 0.4%，而与 Claude Code 相比则为 55.1%。