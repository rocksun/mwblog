<!--
title: 普通 Rust 在 Nvidia GPU 上击败手工调优的 CUDA，性能提升高达 18%（但有附加条件）
cover: https://cdn.thenewstack.io/media/2026/12/bfb7fb7c-dao-hi-u-mawuy34pakc-unsplash-1-1024x576.jpg
summary: 初创公司 VectorWare 的基准测试表明，通过使用 Rust 的可移植 SIMD API，未针对 GPU 定制的老牌 CPU 库 hyalite 在 Nvidia GPU 上的运行速度比手工调优的 CUDA 库快高达 18%，同时能效比也显著提升。
-->

初创公司 VectorWare 的基准测试表明，通过使用 Rust 的可移植 SIMD API，未针对 GPU 定制的老牌 CPU 库 hyalite 在 Nvidia GPU 上的运行速度比手工调优的 CUDA 库快高达 18%，同时能效比也显著提升。

> 译自：[Ordinary Rust beat hand-tuned CUDA by up to 18% on Nvidia GPUs](https://thenewstack.io/rust-beats-cuda-gpus/)
> 
> 作者：Amanda Caswell

**周三，VectorWare 发布了其首个在 Nvidia GPU 上运行普通 Rust 代码的性能基准测试。**

这家初创公司表示，在对 [hyalite](https://github.com/Psy-Fer/hyalite?)（一个最初为 CPU 编写的开源 Rust 库）进行两项修改后，其性能比高度优化的 CUDA 库高出多达 18%。

VectorWare 将 hyalite 与 [CUDASW++ 4.0](https://github.com/asbschmidt/CUDASW4) 进行了基准测试，后者是由德国美因茨约翰内斯·古腾堡大学的研究人员与 Nvidia 工程师合作开发的库。虽然 CUDASW++ 针对不同代次的 Nvidia GPU 有不同的定制实现，但 [VectorWare 在其测试的所有五款 GPU 型号上运行的是同一份 Rust 代码](https://www.vectorware.com/blog/beating-cuda-with-ordinary-rust)。

> 未经修改的 hyalite 版本在 Nvidia GPU 上的运行速度实际上比在 CPU 上还要慢……

该公司称，未经修改的 hyalite 版本在 Nvidia GPU 上的运行速度实际上比在 CPU 上还要慢。

## 单一体量的 Rust 构建版本胜出

hyalite 和 CUDASW++ 都实现了 Smith-Waterman 算法，研究人员利用该算法在大型蛋白质数据库中搜索相似序列。借助其 Hopper 架构，Nvidia 建立了一套名为 DPX 的硬件指令，用于加速 Smith-Waterman 等算法。

在 [2024 年发表于 BMC Bioinformatics 的一篇论文](https://link.springer.com/article/10.1186/s12859-024-05965-6)中，CUDASW++ 研究人员指出了他们将这些指令融入该库的方式。VectorWare 使用了论文中的相同数据集和搜索查询，将测试范围从每种型号的单个 GPU 扩大到几十个，以应对硬件性能的差异。

> ……团队发现 hyalite 的能效也有所改善，据报道，在相同的时钟频率下，在 H100、B200 和 A100 上，hyalite 的功耗比 CUDASW++ 低 6% 到 14%。

该公司的基准测试显示，在 Nvidia 的 H100 和 B200 上，hyalite 领先 CUDASW++ 16%，而在 L40S 上增幅为 6%，在 A100 上为 4%。最显著的改进出现在驱动 Nvidia DGX Spark 的 GB10 上，这表明 hyalite 的速度快了 18%。此外，团队发现 hyalite 的能效也有所改善，据报道，在相同的时钟频率下，在 H100、B200 和 A100 上，hyalite 的功耗比 CUDASW++ 低 6% 到 14%。

## 基准测试的局限性

这些数据来自 VectorWare 自身的测试，且仅涵盖核心数据库搜索。不过，最初的 CUDASW++ 研究人员还发布了其他结果，其中考虑了 CPU 与 GPU 之间传输数据的开销等操作。

VectorWare 尚未发布同等水平的端到端基准测试，这确实让人难以完全断定所报道的 18% 性能提升中有多少能够转化为完整的应用程序。

## 可移植 SIMD 解锁 GPU

hyalite 最初在 GPU 上运行较慢的部分原因与该库处理单指令多数据（SIMD）操作的方式有关，SIMD 允许处理器同时对多个值执行相同的计算。

根据 [hyalite 的 GitHub 仓库](https://github.com/Psy-Fer/hyalite)，该库支持 x86-64 和 Arm 处理器的 SIMD 指令，在不支持的架构上则退回到一次处理一个值的方式；这其中就包括 Nvidia GPU。

过去一年里，VectorWare 一直致力于将 Rust 标准库的特性（包括线程和异步编程）引入 GPU。它的实现将每个 Rust 线程分配给一组 32 个 Nvidia GPU 线程（称为 warp）。如果没有 SIMD，这 32 个通道大都处于闲置状态。

为了解决这个问题，VectorWare 将 hyalite 切换到了 Rust 的 [可移植 SIMD API](https://doc.rust-lang.org/std/simd/index.html)，这是一项目前仅限于 Rust 夜间构建版（nightly builds）的试验性功能。这家初创公司还采用了 CUDASW++ 同时比较多个蛋白质序列的方法，以保持更多 GPU 线程处于忙碌状态。

该公司表示，这两项改动都依赖于 Rust 的 `std::thread` 和 `std::simd` 模块，没有使用任何 GPU 专属指令或 `unsafe` 块。结合起来，它们还使 hyalite 在 CPU 上的速度提高了三倍以上。

## BLAKE3 哈希在 GPU 上实现三倍提升

VectorWare 在 [BLAKE3](https://github.com/BLAKE3-team/BLAKE3) 上报告了类似的结果。BLAKE3 是一种密码学哈希函数，其 Rust 实现同样依赖于 CPU 专用的 SIMD 指令。

仅仅切换到可移植 SIMD，就使 DGX Spark 的 GPU 上的哈希吞吐量达到了每秒 76.8 GB，而其 CPU 上则为每秒 31.3 GB。对线程如何分配工作以及访问内存的进一步改进，使 GPU 的吞吐量提升到了每秒 103.3 GB。

该公司表示，它正在致力于自动将 CPU 专用的 SIMD 指令转换为可移植 SIMD，从而减少手动重写可访问 Rust 库中该部分代码的需求。

## 对智能体的意义

VectorWare 认为，其方法可以使 AI 编程智能体更容易进行 GPU 编程，这些智能体已经具备增强 CPU 代码的能力。

> “AI 编程智能体非常适合这类工作，因为它们非常擅长编写 CPU 代码。”

该公司周三写道：“AI 编程智能体非常适合这类工作，因为它们非常擅长编写 CPU 代码。”

[GitHub 和 Anthropic 都曾使用各自的编程智能体](https://thenewstack.io/github-copilot-anthropic-rust-migration/)来进行大规模的 Rust 重构。不过，VectorWare 并没有透露它是否使用编程智能体来优化 hyalite 或 BLAKE3。

目前也没有太多迹象表明这些性能提升将如何转化为 AI 工作负载。尽管报告称在 Nvidia 的 H100 和 B200 上性能提升了 16%，但 VectorWare 尚未发布用于训练或运行 AI 模型的基准测试。这家初创公司表示，它计划在未来的文章中分享这些结果。