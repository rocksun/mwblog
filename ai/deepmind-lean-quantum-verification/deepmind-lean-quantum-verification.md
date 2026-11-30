<!--
title: 谷歌AI智能体将量子计算成本削减290倍，现可查验其工作成果
cover: https://cdn.thenewstack.io/media/2026/11/a4389c06-brecht-corbeel-2jyl5vvrheo-unsplash-1024x683.jpg
summary: 谷歌DeepMind开源了用于验证量子算法的Lean 4框架，此前其Gemini 4智能体通过多智能体协作与形式化验证，成功将量子计算的预估成本大幅削减了290倍。该开源库包含数学定义、规范和已验证的解决方案，但协调智能体工作的底层系统仍保持私有。
-->

谷歌DeepMind开源了用于验证量子算法的Lean 4框架，此前其Gemini 4智能体通过多智能体协作与形式化验证，成功将量子计算的预估成本大幅削减了290倍。该开源库包含数学定义、规范和已验证的解决方案，但协调智能体工作的底层系统仍保持私有。

> 译自：[Google’s AI agents cut quantum computing costs 290-fold](https://thenewstack.io/deepmind-lean-quantum-verification/)
> 
> 作者：Amanda Caswell

**Google DeepMind 已开源 Lean 4 框架**，该框架用于验证其 Gemini 4 智能体开发的量子算法，其中包括一个将估计计算成本降低 290 倍的算法。

[GitHub 仓库](https://github.com/google-deepmind/formal-quantum-computation)包含了数学定义、规范和经过验证的解决方案，但 Google 将协调智能体工作的系统保留在内部。

周一发布的这一成果紧随 Google 于 11 月 6 日在 arXiv 上发布的论文“[使用 AI 发现形式化验证的量子程序](https://arxiv.org/abs/2611.09822)”之后，该论文描述了它如何将多智能体算法发现与机器检查证明相结合。

> 智能体使用定理证明器来检查其量子程序是否满足对正确性和计算成本的预定义要求。

智能体使用定理证明器来检查其量子程序是否满足对正确性和计算成本的预定义要求。Google 最近采取了类似的方法，当时它使用 [Gemini 4 Carbon 在 Lean 中证明了 Signal 加密的属性](https://thenewstack.io/gemini-4-carbon-swarm/)。

## 深入 Lean 4 框架

Google 在 [Lean 4](https://lean-lang.org/) 上构建了该框架，扩展了 Mathlib 和 Physlib 库以支持量子编程并验证其计算成本；同一个定理证明器支撑着诸如 [Mistral 的 Leanstral](https://thenewstack.io/leanstral-formal-verification-code/) 等以代码为中心的项目。

QuantumComputation 包含核心量子编程工具和数学定义，而 QuantumComputationSpecs 定义了智能体被指派解决的问题以及其解决方案必须满足的要求。

该框架支持经典控制流和量子操作，使用量子霍尔逻辑来证明程序按预期运行。它还计算每个算法所需的资源，Google 通过将逻辑量子比特数乘以 T 门数来衡量计算成本。

开发者可以使用 Lean 的 Lake 构建系统来构建仓库。

```
lake exe cache getlake build
```

该公司将经过验证的算法保存在一个单独的 discoveries 分支中，并已在 Apache 2.0 下发布了该软件。Google 还计划扩展其成本模型，以说明经典计算和控制流。

## 智能体团队如何协同工作

独立的 Gemini 4 Carbon 智能体团队针对具有固定数学规范的优化问题进行了研究。智能体根据 Lean 的验证结果改进了他们的算法。

> 最具协作性的努力涉及一个非玻恩-奥本海默光化学模拟，有多达七个团队并行工作。

最具协作性的努力涉及一个非玻恩-奥本海默光化学模拟，有多达七个团队并行工作。

各团队维护了一个经过验证的结果共享维基，并实际上每四个小时开会一次，以比较他们的进展并建立在彼此的发现之上。

## 阻止智能体作弊通过证明

由于智能体可以修改其自身环境中的文件，因此存在它们可能削弱规范或引入假设只是为了让其证明通过的风险。因此，在干净的沙箱中针对固定规范检查提交内容，Lean comparator 标记对定义和定理的更改，并拒绝包含占位符或未经授权的公理的证明。

这种分离类似于 Anthropic 的 Claude Code 团队使用的方法，依靠[自动化检查而不是人工审查来评估 AI 编写的代码](https://thenewstack.io/anthropic-claude-code-verification/)。Google 已经发布了形式化验证库和解决方案，但没有发布协调 Gemini 智能体的基础设施。

## 算法节省了什么

最大的收益来自定点反正弦算法，估计资源成本下降了 290 倍。修改后的电路需要 100 个逻辑量子比特和 3,698 个 T 门，而原始实现中为 245 个量子比特和至少 440,576 个 T 门。经典测试产生了初步改进，形式化验证使得更复杂的电路设计能够将成本再降低 11%。

> 光化学模拟成本下降了大约八倍，而涉及细胞色素 P450 的模拟则带来了 2.5 倍的改进。

对于惯性约束聚变模拟，智能体将估计成本降低了 11.8 倍，并将逻辑量子比特需求从 5,650 个降低到 4,338 个。光化学模拟成本下降了大约八倍，而涉及细胞色素 P450 的模拟则带来了 2.5 倍的改进。

这些是经过形式化验证的资源估计，而不是来自量子硬件的性能测量；科学模拟仍然超出当前量子计算机的能力范围。

开发者可以使用仓库中固定的 Lean、Mathlib 和 Physlib 依赖项独立检查发布的证明，经过验证的算法在单独的分支中可用。重现发现过程则是另一回事，因为 Google 的智能体编排系统仍然是专有的。

该框架的资源模型也有局限性。正如 Google 的[研究公告](https://deepmind.google/blog/finding-faster-quantum-algorithms-with-agents-and-formal-verification/)中所指出的，它尚未完全说明经典计算和控制流，团队计划在未来的更新中解决这个问题。