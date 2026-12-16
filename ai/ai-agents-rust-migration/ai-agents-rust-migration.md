<!--
title: AI重写遗留代码并通过4339项测试，但工作远未结束
cover: https://cdn.thenewstack.io/media/2026/12/2c4a98c4-getty-images-fmx5m3lg8oi-unsplash-1024x576.jpg
summary: 自动软件开发公司Blitzy利用智能体将Linux的BlueZ从C重写为Rust，通过了4339项测试。文章探讨了AI大模型在遗留代码现代化迁移中的软件世界模型构建、功能对齐验证以及人工审核成为新瓶颈的行业现状。
-->

自动软件开发公司Blitzy利用智能体将Linux的BlueZ从C重写为Rust，通过了4339项测试。文章探讨了AI大模型在遗留代码现代化迁移中的软件世界模型构建、功能对齐验证以及人工审核成为新瓶颈的行业现状。

> 译自：[AI rewrote legacy code and passed 4,339 tests](https://thenewstack.io/ai-agents-rust-migration/)
> 
> 作者：Amanda Caswell

**当自主软件开发公司 Blitzy 将 Linux 蓝牙栈** BlueZ 从 C 语言重写为 Rust 时，4,339 项测试全部通过，没有出现一次失败，另有 27 项被标记为忽略。然而，该公司自己的[项目文档](https://github.com/Blitzy-Sandbox/blitzy-bluez/blob/blitzy-f8bb386e-3c8b-4390-9101-fe00403e916e/blitzy/documentation/Project%20Guide.md)估计还需要 120 小时的工程工作，包括硬件集成测试以及与原始 C 语言实现的性能基准测试。

随着智能体让从 C 和 C++ 大规模迁移到内存安全语言（如 Rust）变得更加可行，保存数十年来积累的业务逻辑和未文档化的依赖项仍然是一个挑战。

> “大多数不成文的规则实际上并非不成文。”

“大多数不成文的规则实际上并非不成文，”Blitzy 的现场 CTO [Neeraj Deshmukh](https://www.linkedin.com/in/neerajdeshmukh/) 告诉 *The New Stack*。“它们只是分布在代码和流程中——比如在决定什么在对账之前运行的批处理计划中、在配置文件中、在由 300 个程序共享的 copybook 或头文件中，以及在 2009 年解释为什么存在特定舍入步骤的提交中。”

## 构建软件世界模型

Blitzy 将组织的的代码库逆向工程为它所谓的持久软件世界模型，在引入 LLM 来解释底层业务逻辑之前，使用确定性静态分析来建立知识图谱的结构。来自不同系列的 模型相互交叉检查对方的发现，而本体论架构要求图谱中的每一个关系都必须引用支持它的仓库、提交、文件和代码行。

各个智能体不是根据语义相似性检索源文件，而是查询共享图谱以获取特定的依赖项和业务规则。根据 Deshmukh 的说法，格式错误的查询会失败，而不会返回推测性结果。

在 Blitzy [用 3 天时间将 dnsmasq 从 C 重写为 Rust](https://blitzy.com/blog/c-to-rust-in-3-days-blitzy-autonomously-rewrote-dnsmasq) 的过程中，逆向工程揭示了依赖于 C 返回码和全局 errno 变量的错误处理，这需要工程师决定如何在 Rust 中保留该行为。

在代码生成开始之前，工程师确定要保留哪些行为以及要修正哪些行为。主题专家还可以用无法从源代码中恢复的业务规则来补充图谱。

## 证明对齐，而不仅仅是通盘测试

“当编写代码的 AI 也编写测试时，通过测试可能只意味着代码与自身一致，”Deshmukh 告诉 *The New Stack*。“必须针对遗留系统的真实行为来证明功能对齐。”

> “必须针对遗留系统的真实行为来证明功能对齐。”

对于其 [zlib 的 Rust 实现](https://blitzy.com/blog/zip-with-blitzy-zlib)，Blitzy 移植了原始 C 库的 test/example.c 和 test/infcover.c 测试工具。重写的库禁止核心 Rust crate 中出现不安全代码，并将不安全操作限制在外部函数接口 (FFI) 边界 crate 中，提供了一个 C 兼容的共享库 libz.so，旨在与现有应用程序配合使用，而无需更改源代码。

Blitzy 允许工程师将智能体限制在仅兼容的迁移，将架构更改推迟到单独的项目中。Deshmukh 建议使用来自遗留系统的历史生产输入和输出进行差分测试，以评估重写后的实现。

## 自主验证停止的地方

Blitzy 的 BlueZ 重写实现了 51 个 D-Bus 接口，但与原始 C 实现的运行时兼容性仍未得到验证。尽管智能体生成了基准测试套件，但 Blitzy 的 CI 环境缺乏确定重写是否满足其延迟和吞吐量要求所需的蓝牙硬件。

[项目指南](https://github.com/Blitzy-Sandbox/blitzy-bluez/blob/blitzy-f8bb386e-3c8b-4390-9101-fe00403e916e/blitzy/documentation/Project%20Guide.md)还指出了受限于 FFI 边界模块的 272 个不安全的 Rust 块，这些模块仍然需要在目标硬件上进行人工安全审计。

> “在一个经过调优的系统中，你没有测量的回归就是那个会在凌晨 3 点把你吵醒的回归。”

“在一个经过调优的系统中，你没有测量的回归就是那个会在凌晨 3 点把你吵醒的回归，”Deshmukh 告诉 *The New Stack*。“在生产环境负载下，针对原始版本的基准测试需要在合并之前运行，而不是在上线之后。”

## 审批成为瓶颈

工程师在智能体开始生成代码之前批准 Blitzy 的行动计划，并保留合并拉取请求的责任。每次运行都会生成一份项目 guide，详述突出的工程工作和估计的完成时间。

“随着理解速度变快，审批变成了瓶颈，所以正确的做法是为审查配备人员和设计，而不是假装可以跳过它，”他说。