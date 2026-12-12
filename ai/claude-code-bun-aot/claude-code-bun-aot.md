<!--
title: 从体积翻倍到显著缩减：Claude Code借助Bun AOT实现极致性能飞跃
cover: https://cdn.thenewstack.io/media/2026/12/f91967cc-anthropic-claude-logo-booth-at-awsreinvent-2026-las-vegas-scaled-e1796869340626-1024x614.jpg
summary: Anthropic通过实验性的Bun提前(AOT)编译器将Claude Code直接编译为机器码。测试表明，新版本在启动速度、内存和CPU占用上均有显著改善，且无需将TypeScript代码重写为Rust。
-->

Anthropic通过实验性的Bun提前(AOT)编译器将Claude Code直接编译为机器码。测试表明，新版本在启动速度、内存和CPU占用上均有显著改善，且无需将TypeScript代码重写为Rust。

> 译自：[From twice the size to “a little smaller”](https://thenewstack.io/claude-code-bun-aot/)
> 
> 作者：Luke James

**Anthropic已经开始将 Claude Code 直接编译为机器码**，使用的是目前尚未在任何稳定版本中发布的 Bun 编译器。根据其更新日志，编码智能体的 [版本 2.1.339](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md#21339) 于周一作为预览版发布，“将每个平台的二进制文件更改为提前编译（ahead of time）”。

Bun 的创造者、Anthropic 技术团队成员 [Jarred Sumner](http://linkedin.com/in/jarred-sumner-a8772425) 告诉 *The New Stack*，在 Anthropic 的测试中，新构建的版本在 macOS 上减少了 47% 的内存占用，在 Linux 上启动速度加快了 50%。不过目前，这是一个需要开发者主动选择加入的抢先体验版本。大多数 Claude Code 用户暂时还未获取到它。

Sumner 表示：“Claude Code 现在使用 Bun 的提前（AOT）编译器进行编译。”

Anthropic 在 2025 年 12 月 [收购](https://www.anthropic.com/news/anthropic-acquires-bun-as-claude-code-reaches-usd1b-milestone) 的 JavaScript 运行时 Bun，通常会读取程序的 JS，并在程序运行时将最繁忙的部分编译为机器码。而提前（AOT）编译器通过在构建 Claude Code 时一次性编译所有内容，[完全跳过了预热例程](https://bun.com/bun-aot-how)，因此它作为现成的代码到达开发者的机器并立即开始工作。

不过，Bun 的 [文档](https://bun.com/docs/compiler/aot) 仍将 AOT 编译标记为“实验性”，且最新的 v1.4.5 版本中并未包含它。当被问及何时会包含该功能，以及 2.1.339 何时能推送给所有 Claude Code 用户时，Sumner 告诉 TNS：“我们目前没有具体日期可以分享。”

## 从体积翻倍到“显著缩减”

我们最早在 9 月份看到了 Bun 编译器，当时 Sumner [在 X 上进行了预览](https://x.com/jarredsumner/status/2104739495895781679)，运行了一个 Claude Code CLI 的早期构建版本，实现了“启动速度快 24%、内存低 48%、CPU 低 46%，二进制文件体积几乎增大了一倍”。

到 10 月 23 日，他[即将合并这项工作](https://x.com/jarredsumner/status/2113633043483443463)并开始对 Claude Code 进行正式测试，用他自己的话说，目标是实现两到三倍的内存和 CPU 减少，以及稍微小一点的二进制文件。

**周一发布的版本介于两者之间。** Linux 上的启动性能提升大约是 9 月份数据（来自 macOS 原型）的两倍，而内存节省大致保持在原有水平，略低于 Sumner 设定的 2 倍目标。二进制文件则是最大的转变，从几乎翻倍的大小变成了比以前更小。

Sumner 说：“Bun 的提前编译器使 Claude Code 启动更快、内存占用更少、CPU 消耗更低。二进制文件也变小了一些。”

不过，Sumner 提供给 *The New Stack* 的每一项数据都仅涵盖单一平台。另外，Sumner 在 X 上发布了跨平台数据：内存减少 40%、CPU 减少 40%、启动速度快 20%，二进制文件体积缩小 22%。

这些数据也来自 Anthropic 自己的测试，尚未经过独立验证，但 *The New Stack* 在 Linux 环境下的快速测试证实了启动时间的说法：版本 2.1.339 达到欢迎屏幕的时间为 0.16 秒，而其前一个版本 2.1.337 需要 0.34 秒。达到该界面时，其内存占用从 167 MB 下降到 104 MB，二进制文件体积从 428 MB 缩减至 295 MB。

|  |  |  |  |
| --- | --- | --- | --- |
| **测试项目** | **指标** | **2.1.337** | **2.1.339** |
| **启动至欢迎屏幕** | 时间 | 0.34 s | 0.16 s |
| **启动至欢迎屏幕** | CPU 时间 | 0.35 s | 0.12 s |
| **启动至欢迎屏幕** | 空闲时内存 | 167 MB | 104 MB |
| **claude –help** | 时间 | 0.12 s | 0.04 s |
| **claude –help** | CPU time | 0.12 s | 0.04 s |
| **claude –help** | 峰值内存 | 98 MB | 70 MB |
| **claude -p “hi”****, 已登出** | 时间 | 0.65 s | 0.29 s |
| **claude -p “hi”****, 已登出** | CPU 时间 | 0.60 s | 0.17 s |
| **claude -p “hi”****, 已登出** | 峰值内存 | 229 MB | 130 MB |
| **二进制文件** | 文件大小 | 428 MB | 295 MB |

Bun 的文档提供了另一个数据点，尽管来自一个未具名的应用：“在一个大型 CLI 应用中，冷启动时间从 1.67 秒缩短至 0.69 秒，启动时的内存下降了 66 MB。”

## 无需使用 Rust 重写

Bun 的 AOT 编译器将经过类型检查的 TypeScript 和 JavaScript 转化为 ARM64 或 x64 机器码——这是 Apple 的 ARM 芯片以及 Intel 和 AMD 处理器的原生指令。冷启动（即程序在未缓存情况下从启动到运行所需的时间）是你会看到最大差异的地方，因为每次在终端中启动新会话时，Claude Code 都是重新启动的。

在工作日里，每次节省的一小部分时间很快就会累积起来。内存的节省虽然更难察觉，但同样受欢迎，因为自从 Anthropic 收购 Bun 以来，Bun 对 RAM 的巨大消耗一直是[开发者中不断抱怨的问题](https://thenewstack.io/bun-developers-complaints-anthropic/)。

将 TypeScript 工具运行为原生代码的另一种方法是用其他语言重写它。这就是 GitHub 在 9 月份所做的事情，当时它[将 Copilot 的智能体运行时从 TypeScript 迁移到了超过 80 万行的 Rust 代码](https://thenewstack.io/github-copilot-anthropic-rust-migration/)。

一个月后，Sumner 推出了 Bun 编译器作为替代方案：“与其让你用 Rust 重写，不如我们重写 JavaScript 的编译器，提前生成原生代码。”Claude Code 保持在 TypeScript 中，而编译器则承担了所有重负载工作。

平心而论，Bun 团队并非没有做过重写，他们之前已经将运行时从 Zig 移植到了 Rust。Sumner 本人则表示，Anthropic “很高兴看到 Claude Code 成为新一代服务器端 JavaScript 的首批用户之一”。

新的二进制文件会“忽略 `BUN_INSPECT` 和大多数 `BUN_OPTIONS` 标志”，并且在 Linux 和 macOS 上需要至少 540 KB 的栈限制。更新日志补充道，在 Linux 上，如果 `vm.overcommit_memory` 设置为 2 或 `ulimit -d` 小于 7 GB，它们可能会启动失败。这些标志是开发者可以用来调试 Bun 或更改其运行方式的环境变量，而栈限制则限制了程序调用栈可以使用的内存量。这意味着依赖这些变量或在具有严格限制的环境中运行 Claude Code 的开发者可能会遇到行为问题。

不过，Sumner 并不预计会出现任何问题，他告诉 *The New Stack*，“540 KB 的栈大小是行业标准，我们预计不会引发问题。”如果真的出现故障，他希望开发者[在 Claude Code 仓库中提交 issue](https://github.com/anthropics/claude-code/issues)。

目前，AOT 二进制文件处于预览发布阶段。如果你依赖 `BUN_OPTIONS` 或在较小栈空间下运行并希望提前尝试，你可以安装 `@anthropic-ai/claude-code@next`。