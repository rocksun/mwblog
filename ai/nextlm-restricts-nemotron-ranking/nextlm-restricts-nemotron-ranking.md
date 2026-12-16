<!--
title: NextLM切换至更大的英伟达AI模型，结果性能却变差了
cover: https://cdn.thenewstack.io/media/2026/12/4d616639-je-design-ytrtsn23m8y-unsplash-1-1024x576.jpg
summary: NextLM在将潜在客户评分器切换为英伟达Nemotron 3.5 Super VL大模型时性能下降。为此，他们采用低成本基础评分器结合受限大模型的级联架构，成功将性能提升了16.1%，同时有效控制了推理成本。
-->

NextLM在将潜在客户评分器切换为英伟达Nemotron 3.5 Super VL大模型时性能下降。为此，他们采用低成本基础评分器结合受限大模型的级联架构，成功将性能提升了16.1%，同时有效控制了推理成本。

> 译自：[NextLM switched to a bigger Nvidia AI model](https://thenewstack.io/nextlm-restricts-nemotron-ranking/)
> 
> 作者：Amanda Caswell

**当 NextLM 尝试用英伟达的 [Nemotron 3.5 Super VL](https://thenewstack.io/nvidia-nemotron-4-models/) 替换其现有的潜在客户排名器时**，排名性能反而恶化了。这家初创公司并没有放弃这个更大的模型，而是将其使用范围限制在覆盖约 15% 潜在客户的审查区间内，并对其更改原始排名的能力施加了确定性约束。

> “经受住时间考验的模式是：一个廉价的全批次排名器，加上一个局限在决策边界的昂贵模型。”

NextLM 的联合创始人兼首席执行官 [Chris Anzalone](https://www.linkedin.com/in/chrisanz19/) 告诉 *The New Stack*：“经受住时间考验的模式是：一个廉价的全批次排名器，加上一个局限在决策边界的昂贵模型。”

由此产生的架构驱动了 [Savant 4.0](https://nextlm.ai/articles/nvidia-nemotron-super-vl-savant)，该版本于周四发布，是在获得英伟达 Nemotron 3.5 Super VL 早期访问权限的情况下开发的。

该公司表示，新版本在其潜在客户排名最高十分位数中捕获了最终买家的 28.55%，高于上一版本的 24.6%，实现了 16.1% 的相对提升。

NextLM 的基准测试针对的是潜在客户排名，因此在与其他[通用前沿模型](https://thenewstack.io/ai-factories-are-among-the-most-complex-systems-ever-built-nvidia-and-palantir-turn-nvidias-supply-chain-into-a-proving-ground-for-sovereign-ai/)进行比较时，其结果价值有限。开发者可能会从该公司的方法中发现更多价值，即如何确定更大模型何时应介入以及它对最终输出应拥有多少控制权。

## 级联是如何工作的

NextLM 现有的结构化排名器对企业内的每个潜在客户进行评分，使用确定性平局决胜机制和四舍五入来确立固定的最高十分位数工作负载。

Nemotron 使用带有标头（scalar head）的 rank-256 LoRA 来对原始排名中 5% 到 20% 位置之间的潜在客户进行评分。

> “能够改变谁获得销售人员关注的重新排序甚至更加严格：截断点前后 40 行，与该区间相交。直接的 Super 叠加层每个企业最多改变两个人。”

Anzalone 说：“能够改变谁获得销售人员关注的重新排序甚至更加严格：截断点前后 40 行，与该区间相交。直接的 Super 叠加层每个企业最多改变两个人。”

## 严格的重新排序窗口

当 Super 的分数差距为 0.05 或更小时，原始排名保持不变。在重新排序窗口内，现有排名器保留 75% 的混合分数。

## 归功于正确的模型

NextLM 在其实验搜索中包含了仅使用现有模型的消融实验，以避免将现有系统的重新适配所带来的改进归功于 Nemotron。

> “在整个封闭运行中，在相同级联之上的 Super 增加了两个捕获的阳性结果，并且没有移除任何结果。”

Anzalone 说：“在整个封闭运行中，在相同级联之上的 Super 增加了两个捕获的阳性结果，并且没有移除 any 结果。”

截至本文发表时，NextLM 尚未提供没有 Nemotron 的同等级联的性能得分，这使得这个更大模型对 16.1% 改进的实际贡献尚不明确。

该公司评估了保留企业（held-out businesses）的性能，对每个企业进行同等权重处理，并限制任何单个企业排名性能的下降幅度。

## 选择性推理的成本

Savant 4.0 的成本估计为每 1,000 个潜在客户 0.01 到 0.02 美元，高达 NextLM 运行 Savant 3.5 花费的四倍。Anzalone 将其中的 0.004 到 0.010 美元归因于 Nemotron。在 NextLM 的测试中，GPT-5.6 Sol 对相同数量的潜在客户进行评分花费了 1.70 美元，尽管这些数字尚未经过独立验证。

Anzalone 建议，在评估额外的推理是否值得付出成本之前，首先应衡量对现有管道进行更改所带来的收益。

他说：“在相同的搜索中保留一个仅包含现有模型的消融实验，这样重新适配就不会被归功于大模型。”