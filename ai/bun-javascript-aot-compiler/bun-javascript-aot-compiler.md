<!--
title: 迈向原生代码之路
cover: https://cdn.thenewstack.io/media/2026/12/4cc797ae-bekeen-co-sfaxnu0hjz0-unsplash-1024x768.png
summary: Bun 1.5 正式发布，首次将 AOT 编译器引入稳定版。该版本基于 Claude Code 的优化经验，允许开发者将 JavaScript 和 TypeScript 直接编译为原生机器码，显著降低内存和 CPU 消耗，提升启动速度，以适应 AI 智能体时代对服务器端资源高效利用的需求。
-->

Bun 1.5 正式发布，首次将 AOT 编译器引入稳定版。该版本基于 Claude Code 的优化经验，允许开发者将 JavaScript 和 TypeScript 直接编译为原生机器码，显著降低内存和 CPU 消耗，提升启动速度，以适应 AI 智能体时代对服务器端资源高效利用的需求。

> 译自：[The road to native code](https://thenewstack.io/bun-javascript-aot-compiler/)
> 
> 作者：Paul Sawers

我们知道这一天终将到来，但去年被 Anthropic 收购的 [JavaScript 运行时](https://thenewstack.io/meet-bun-a-javascript-runtime-for-the-whole-dev-lifecycle/) [Bun](https://bun.com/)，终于推出了那个大幅减少 Claude Code 内存和 CPU 消耗的编译器。

Bun 1.5 [现已发布](https://bun.com/blog/bun-v1.5)，首次将提前编译（[AOT](https://bun.com/docs/compiler/aot)）引入稳定版本，并伴随推出了一系列新的开发者工具。简而言之，开发者现在可以直接在运行前将他们的 JavaScript 和 TypeScript 应用程序编译为原生机器码，从而使启动速度更快，资源消耗更少。

在此次发布之际，Bun 的创建者 [Jarred Sumner](https://www.linkedin.com/in/jarred-sumner-a8772425/) 提出观点：随着AI智能体在软件开发中的作用日益增加，资源效率对于 JavaScript 在服务器端的未来将变得愈发重要。

## 迈向原生代码之路

Bun 于 2022 年作为 Node.js 的更快速替代品出现，用于在浏览器之外运行 JavaScript。这个[开源项目](https://github.com/oven-sh/bun)在 2023 年底迎来了它的[第一个稳定版本](https://bun.com/blog/bun-v1.0)，将 JavaScript 运行时、包管理器、打包工具和测试运行器集成到一个工具包中，并随后被一些 AI 领域的巨头所采纳。

Anthropic 就是已经采用 Bun 的公司之一。在[去年 12 月](https://www.anthropic.com/news/anthropic-acquires-bun-as-claude-code-reaches-usd1b-milestone)收购 Bun 背后的公司时，Anthropic 就一直在使用 Bun 来驱动 Claude Code。这次收购使 Anthropic 能够直接投资于为其编码智能体提供支持的基础设施，同时保持 Bun 的开源属性。然而，自从收购以来，并非所有人都对这些发展感到满意——正如《The New Stack》[在 5 月所报道的那样](https://thenewstack.io/bun-developers-complaints-anthropic/)，一些开发者对内存泄漏以及大量未解决的问题积压表示了担忧。

与此同时，今年开发者工具中的一个[常见主题](https://thenewstack.io/github-copilot-anthropic-rust-migration/)是将现有代码库迁移到 Rust——Bun [本身也经历了这样的转变](https://bun.com/blog/bun-in-rust)，将其代码库从 Zig 迁移到了 Rust。

然而，Anthropic 找到了一种无需重写 Claude Code 就能收获原生代码部分性能优势的方法。Sumner 本月早些时候[确认](https://x.com/jarredsumner/status/2130400680649359760?s=20)，对 Claude Code 进行提前编译使其内存和 CPU 消耗各自减少了 40%，同时启动速度提升了 20%，二进制文件体积缩减了 22%。

正如《The New Stack》[当时所报道的那样](https://thenewstack.io/claude-code-bun-aot/)，新的 Claude Code 二进制文件仅作为预览版提供，而 AOT 编译器本身尚未进入 Bun 的稳定版本。Sumner 告诉《The New Stack》，Anthropic 暂未透露这两者的具体发布日期。

不到两周后，Bun 1.5 的到来将同一款编译器带给了更广泛的 JavaScript 开发者社区。

> “为了让服务器端的 JavaScript 在智能体编写所有代码时保持相关性，它需要消耗更少的内存、更少的 CPU，[并且]跨线程共享对象。”

周六在 X 上，Sumner 详细阐述了他认为 JavaScript 保持竞争力所需要的东西。

Sumner [写道](https://x.com/jarredsumner/status/2134196875335200919?s=20)：“为了让服务器端的 JavaScript 在智能体编写所有代码时保持相关性，它需要消耗更少的内存、更少的 CPU，[并且]跨线程共享对象。”

随着 Bun 1.5 的发布，Sumner 正在解决前两个需求，而对第三个需求的开发显然也已接近尾声。在 Reddit 上的另一篇[帖子](https://www.reddit.com/r/bun/comments/1yo843b/comment/19ucai3sa1k0y/)中，Sumner 暗示对带有共享对象的多线程 JavaScript 的支持最早可能在下周到来，进一步的 Node.js 兼容性改进也在筹备中。

Bun 1.5 还使其作为一体化 JavaScript 工具包的野心更加明显。凭借其新集成类型检查器（[Bun Check](https://bun.com/blog/bun-v1.5#bun-check)）、代码检查器（[Bun Lint](https://bun.com/docs/lint)）和格式化工具（[Bun Fmt](https://bun.com/blog/bun-v1.5#bun-fmt)），开发者可以执行更多的日常开发任务，而无需安装和维护单独的工具。Bun 的测试运行器现在还可以执行为 Vitest 编写的测试，从而可能消除了另一个外部依赖项。

## 超越 Claude Code

借助新的 [bun compile](https://bun.com/blog/bun-v1.5#bun-compile) 命令，开发者可以将现有的 JavaScript 和 TypeScript 应用程序（包括其 npm 依赖项）转换为编译为原生机器码的独立可执行文件。Bun 自 2023 年起就一直支持独立可执行文件，尽管这些文件依赖于其 JIT 编译器。

![将 TypeScript 应用程序编译并作为原生可执行文件运行。](https://cdn.thenewstack.io/media/2026/12/c1079a66-buncompile.png)

*将 TypeScript 应用程序编译并作为原生可执行文件运行。（图片来源：Bun）*

在标志着此次发布的[视频](https://www.youtube.com/watch?v=pDpmOVHI0ls)中，Sumner 称 Bun 1.5 是一个“重磅版本”，并解释了为什么传统上在浏览器中执行 JavaScript 的方式在服务器环境中变得不再那么合理。

Sumner 表示：“JavaScript 最初是为浏览器设计的，浏览器中充斥着生命周期短且不断变化的脚本，在代码旁边运行即时编译器是浏览器获得良好性能的唯一选择。但对于服务器来说，这其实毫无意义，因为它实在太昂贵了。即将运行的代码是提前就已经知道的。”

通过提前完成编译工作，开发者可以消除与在应用程序旁运行即时（JIT）编译器相关的绝大部分计算开销。

Sumner 补充道：“如果我们提前编译它会怎样？这就是 Go 和 Rust 等语言所做的事情，今天 JavaScript 也是如此。”

将这项工作转移到构建时，对于经常启动和停止的应用程序（如命令行工具和无服务器函数）尤其有利。这也与 AI 智能体高度相关，它们在完成单个任务的过程中可能会调用众多工具并启动生命周期短暂的执行环境。

对 Web 服务器也有好处。在 Bun 自己的测试中，使用 Express Web 框架构建的应用程序的启动速度比使用 Bun 的 JIT 编译器快 3.5 倍，同时在负载下的内存消耗减少了 39%。对于在云中运行数百或数千个 JavaScript 应用程序的公司来说，这种资源节省最终可以转化为更低的底层基础设施成本。

![使用 Express Web 框架的 Bun AOT 性能提升。](https://cdn.thenewstack.io/media/2026/12/c26e27e9-performance-metrics-infographic.png)

*使用 Express Web 框架的 Bun AOT 性能提升。（图片来源：Bun。）*

一些开发者已经开始运行他们自己的基准测试。花旗集团（Citi）的主任工程师 Albert Gao 使用 Hono Web 框架对新编译器进行了测试，报告称他的应用程序启动速度比 Node.js 26 快 13.5 倍，加载后的内存消耗减少了 83%。

甚至与 Bun 现有的字节码缓存机制相比，这位工程师报告称启动速度提升了三倍，内存消耗减少了 67%。

他在 [X 上写道](https://x.com/albertgao/status/2134171256614510805?s=20)：“由于基准测试高度依赖于工作负载，你的实际效果可能会有所不同。所以一定要针对你自己的代码进行测试。”

> “我们认为提前编译是服务器端 JavaScript 的未来。”

然而，也有权衡取舍。Bun 自身的基准测试表明，一旦 JIT 编译器有时间预热，AOT 编译的 Express 服务器每秒处理的请求数会减少 11%，而 Fastify 的相应数字则是 20%。还存在一些兼容性限制，包括 OpenTelemetry 的自动仪表化。

尽管如此，Sumner 坚信 AOT 编译可能会改变开发者在权衡服务器上使用哪种语言时的计算方式。

Sumner 说：“我们认为提前编译是服务器端 JavaScript 的未来。”