<!--
title: 在不同轮次间复用代码
cover: https://cdn.thenewstack.io/media/2026/12/5fa34357-alexander-mils-wmyekb1-xq4-unsplash-1024x576.jpg
summary: 开源编程智能体 OpenCode 正在实验一项新功能，通过 Psychoscript 解释器让 AI 智能体在对话中跨轮次复用代码，从而减少重复编写相同辅助函数的情况。
-->

开源编程智能体 OpenCode 正在实验一项新功能，通过 Psychoscript 解释器让 AI 智能体在对话中跨轮次复用代码，从而减少重复编写相同辅助函数的情况。

> 译自：[Reusing code across turns](https://thenewstack.io/opencode-persistent-javascript-repl/)
> 
> 作者：Amanda Caswell

**一个正在攻克顽固 Bug 的 AI 编程智能体**在调试过程中可能会多次编写相同的 JavaScript 辅助函数。OpenCode 这款热门开源编程智能体背后的公司 Anomaly，目前正在试验一种方法：让智能体只编写一次该函数，并在整个对话过程中随时调用它。

这项实验建立在 Psychoscript 的基础之上，Psychoscript 是 Anomaly 于上个月底从 OpenCode 中独立出来并作为一个独立开源项目发布的 JavaScript 解释器。

> “最初当我们决定将 psychoscript 从 opencode 中剥离出来时，我们以为这只是一件好玩的事情。”

OpenCode 的共同创造者 [Dax Raad](https://thdxr.com/) [于周日在 X 上写道](https://x.com/thdxr/status/2132273623981285536)。

Raad [最近用 Rust 重写了 OpenCode 的浏览器工具，并放弃了 Node 运行时，转而使用嵌入式 JavaScript 引擎](https://thenewstack.io/opencode-browse-rust-rewrite/)。他在 [12 月 10 日的一篇帖子](https://x.com/thdxr/status/2131043007960928320)中解释说，Psychoscript 快照和恢复功能的改进使团队能够为 OpenCode 提供一个读取-求值-打印循环 (REPL)。

> “我们已经看到它用这个来编写一次辅助函数，然后继续在多个轮次中复用它。”

他写道，开发者可以要求 OpenCode 启用该实验性功能。

OpenAI 的 Codex CLI 已经提供了一个受功能控制的 JavaScript REPL，它可以在工具调用之间保持 Node.js 内核的运行。而 OpenCode 的字节码虚拟机可以序列化执行状态，并在独立的进程中将其恢复。

## 在不同轮次间复用代码

当 Anomaly 在 [10 月份详细介绍 OpenCode 2.0 的架构大修](https://thenewstack.io/opencode-2-shared-service/)时，其中一个新增功能是代码模式（Code Mode），它允许模型编写 JavaScript 来编排对现有工具的调用。在此之前，智能体为这些调用生成的代码生命周期非常有限。

每次模型需要重新生成一个 500 Token 的辅助函数时，复用它就可以节省将近 500 个输出 Token。原始定义保留在对话历史记录中，并且 OpenCode 已经支持通过代码模式过滤工具输出。

Anomaly 尚未公布数据显示实验性 REPL 是否降低了推理成本或提高了任务完成率。

## 沙盒化的 JavaScript interpreter

构建自身智能体工具包的开发者也可以[独立于 OpenCode 使用 Psychoscript](https://github.com/anomalyco/psychoscript)。该解释器将 JavaScript 编译成字节码，并在虚拟机内部执行，无法直接访问系统资源。

> 工具包开发者向解释器公开单个主机函数，使智能体能够在开发者授予的权限范围内将现有工具组合成新函数。

工具包开发者向解释器公开单个主机函数，使智能体能够在开发者授予的权限范围内将现有工具组合成新函数。

## 削减 Token 账单

[MiniMax 最近在八个智能体工具包上运行了相同的 230 个任务](https://thenewstack.io/minimax-harness-token-benchmark/)，发现其 M4 模型在 Claude Code 中消耗的 Token 几乎是在 pi 中的三倍（48.230 万对 1,735 万）。

由于 OpenCode 已经支持通过代码模式过滤工具输出，来自 REPL 的任何额外 Token 节省将部分取决于智能体复用其函数的频率。原始函数定义保留在对话历史记录中，且 Anomaly 尚未公布有关推理成本或任务完成率的数据。

## 升级会导致快照失效

[Psychoscript 的快照格式](https://github.com/anomalyco/psychoscript)将执行状态与解释器构建的哈希值绑定在一起。即使原始 JavaScript 保持有效，不兼容的运行时升级也会触发 `SnapshotError`。

1 [月 8 日的 GitHub Issue](https://github.com/anomalyco/opencode/issues/69260) 识别出了在恢复失败后可能会删除可恢复 REPL 状态的代码路径。