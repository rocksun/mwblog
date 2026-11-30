<!--
title: 将指数界定为2.25
cover: https://cdn.thenewstack.io/media/2026/11/91f0c755-getty-images-anlxx3-ywe8-unsplash-1024x576.jpg
summary: OpenAI发布多篇论文与Lean形式化验证，宣称已解决困扰理论计算机科学家57年的矩阵乘法指数下界问题，将其精确锁定在2.25，有望对AI推理优化产生深远影响。
-->

OpenAI发布多篇论文与Lean形式化验证，宣称已解决困扰理论计算机科学家57年的矩阵乘法指数下界问题，将其精确锁定在2.25，有望对AI推理优化产生深远影响。

> 译自：[Bounding the exponent at 2.25](https://thenewstack.io/openai-matrix-multiplication-exponent/)
> 
> 作者：Amanda Caswell

**OpenAI 声称已经解决了自 1969 年以来一直困扰理论计算机科学界的一个问题。** 在周二于 GitHub 上发布的一篇预印本论文中，该公司给出了方阵乘法指数的下界，该下界与其在 10 月份报告的 2.25 的上界相匹配。

> OpenAI 声称已经解决了自 1969 年以来一直困扰理论计算机科学界的一个问题。

如果该证明成立，从事数值库和 AI 基础设施开发的工程师们将明确数学极限所在，并可以专注于通过其他途径来提升性能。

这篇论文是 OpenAI 周二发布的[九篇手稿](https://github.com/openai/math/blob/main/history.md)之一，其中七篇将张量的新几何理论应用于算术复杂性和组合学中的问题。

## 将指数界定为 2.25

1969 年，[Volker Strassen](https://en.wikipedia.org/wiki/Volker_Strassen) 证明了两个 n × n 矩阵可以用小于 3 的算术指数相乘，这促使研究人员去探究究竟能多接近 2。

在 OpenAI 于 [10 月 2 日的预印本](https://github.com/openai/math/tree/main/preprints/Matrix-Multiplication-Nine-Fourths-October-2-2026)中声称在复数域上达到了 2.25 的上界之前，先前的纪录大约是 2.371。

## 独立研究人员的评估

来自德国慕尼黑大学（LMU Munich）的研究人员 Mahmut Levent Doğan、Vladimir Lysikov、Keiya Sakabe 和 Michael Walter 本月早些时候发表了他们对[该证明的阐述](https://arxiv.org/abs/2611.09716)。

这些研究人员通过将 IBM 研究人员 Don Coppersmith 和 Shmuel Winograd 引入的张量值变体替换到 OpenAI 原初证明中使用的谱点，在任意域上得到了相同的上界。

> OpenAI 通过计算下界的方法来解决该问题，即确定几个独立列表中的条目是否互不相同。

在周二发布的这篇长达 111 页的手稿《矩阵乘法指数为四分之九》（"The matrix multiplication exponent is nine fourths"）中，OpenAI 通过计算下界的方法来解决该问题，即确定几个独立列表中的条目是否互不相同。

在一篇[关于张量几何的配套论文](https://github.com/openai/math/tree/main/preprints/Euclidean-geometry-in-the-asymptotic-spectrum-of-tensors-November-24-2026)中，OpenAI 为其论点开发了数学框架：将指数降到 2.25 以下将允许某些张量网络被压缩，从而违反区别问题的下界。

作者将形式算术电路中乘两个 n × n 矩阵的下界设定为 $\lceil n^{2.25}/2 \rceil$ 次非标量乘法或除法（即使线性运算是免费的，且对于任意 $n \ge 2$）。

## Lean 实际验证了什么

随着开发者在软件工程中探索 AI 辅助的[形式化验证](https://thenewstack.io/leanstral-formal-verification-code/)，OpenAI 在发布手稿的同时也发布了一个 Lean 形式化代码库。

慕尼黑大学的研究人员也在 11 月份发布了他们自己关于上界证明的 [Lean 形式化实现](https://github.com/qit-lmu/omega)。他们的实现根据渐近张量秩确立了界限，但并未将其论文中讨论的算术计算模型形式化。

OpenAI 文档中指出的一個局限性是，Lean 证明涵盖了使用无除法算术程序的任意域上的形式多项式恒等式。允许除法的电路的下界并未作为此次发布的一部分在 Lean 中进行形式化。

在 OpenAI 的 [Lean 源代码](https://github.com/openai/math/blob/main/lean/OAI/LinearAlgebra/SpectralBooks/ExactExponent.lean)中，方阵指数定理依赖于两个导入的定理，它们将形式算术模型连接到矩阵乘法指数。

OpenAI 提出了矩形矩阵乘法指数的精确公式，并将对偶指数设定为 0.5，这意味着用 $n \times n$ 矩阵乘以 $n \times \lceil n^t \rceil$ 矩阵对于介于 0 和 0.5 之间的 $t$ 值具有为 2 的算术指数。

10 月 7 日，OpenAI [撤回了三篇手稿并修订了其他 14 篇](https://github.com/openai/math/blob/main/history.md)。此前，在一篇关于代数几何的论文中发现了一个符号错误，该错误使两篇依赖论文中使用的结构失效。这三篇论文均不涉及矩阵乘法。

## 实践中的 GPU 性能

考虑到在 Transformer 工作负载中，激活矩阵维度随批次大小（batch size）和 Token 数量变化的剧烈程度，矩形矩阵乘法的结果非常值得仔细研究。

> 鉴于预填充（prefill）和自回归解码具有不同的计算需求，对于推理优化而言，矩形指数可能比 2.25 的方阵指数更有用。

鉴于预填充（prefill）和自回归解码具有不同的计算需求，对于推理优化而言，矩形指数可能比 2.25 的方阵指数更有用。

GPU 利用率也取决于具体实现。Nvidia 的 [GEMM 性能文档](https://docs.nvidia.com/deeplearning/performance/dl-performance-matrix-multiplication/index.html)解释了更大的分块（tiles）如何能够改善数据复用，同时留出更少的线程块来保持 GPU 处于忙碌状态。

任何关于降低训练或推理成本的说法，都必须等到研究人员能够针对生产环境的矩阵大小和精度，对照现有的 [CUDA 实现](https://thenewstack.io/nvidia-wants-more-programming-languages-to-support-cuda/)对新算法进行基准测试之后才能确定。