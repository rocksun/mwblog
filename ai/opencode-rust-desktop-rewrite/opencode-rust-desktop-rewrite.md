<!--
title: Rust 取代 Electron
cover: https://cdn.thenewstack.io/media/2026/12/145c865c-getty-images-qpvue7pvgzi-unsplash-1-1024x576.jpg
summary: OpenCode 2.6.0 版本正式放弃 Electron，转而使用基于 Rune 构建的原生 Rust 桌面应用，宣称性能最高提升 100 倍且大幅降低内存占用。同时，新版本还调整了 Token 上下文窗口限制及子智能体嵌套深度以优化成本。
-->

OpenCode 2.6.0 版本正式放弃 Electron，转而使用基于 Rune 构建的原生 Rust 桌面应用，宣称性能最高提升 100 倍且大幅降低内存占用。同时，新版本还调整了 Token 上下文窗口限制及子智能体嵌套深度以优化成本。

> 译自：[Rust replaces Electron](https://thenewstack.io/opencode-rust-desktop-rewrite/)
> 
> 作者：Amanda Caswell

**于周四发布的 OpenCode 2.6.0 版本用基于 Rune 构建的原生 Rust 桌面应用程序取代了 Electron。** OpenCode 声称性能最高提升了 100 倍，在 Windows 任务管理器中 CPU 端的内存占用低至 40 MB，GPU 端低至 90 MB，安装程序体积更是缩小了多达 40%。

> OpenCode 声称性能最高提升了 100 倍……

## Rust 取代 Electron

这次[重构](https://github.com/anomalyco/opencode/pull/70567)用基于 Rust 的 WebAssembly 实现替换了 OpenCode 的 SolidJS Web 客户端，该实现需要 JavaScript Promise Integration (JSPI) 并可选支持 WebGPU。

该桌面应用程序融合了 Ghostty 的终端引擎和[虚拟化代码视图](https://github.com/anomalyco/opencode/blob/dev/packages/desktop/README.md)，此举延续了 OpenCode 开发者 [Dax Raad](https://thdxr.com/) 此前在底层架构上的推动模式——他曾[用 Rust 重构了 Browse 自动化工具](https://thenewstack.io/opencode-browse-rust-rewrite/)，并将其每个连接器的内存占用减少了约 97%。

> 通过在启动过程中移除 Chromium，OpenCode 避免了加载浏览器引擎……

通过在启动过程中移除 Chromium，OpenCode 避免了加载浏览器引擎，除非启用了集成浏览器（在这种情况下，后台会运行一个单独的 134 MB 至 186 MB 的下载）。

不过，发布说明并未具体说明哪些操作的速度快了高达 100 倍，也未说明这些性能提升是如何测量的。

## Token 的去向

该公司此前允许拥有 100 万 Token 上下文窗口的 Claude 会话在自动压缩前达到 850,000 个 Token。在[Anthropic 决定将 Claude Code 的工作上下文窗口缩减至 400,000 个 Token](https://thenewstack.io/claude-code-400k-autocompact/)之后，这一阈值已降至 367,200 个 Token。

在一项[Pull Request](https://github.com/anomalyco/opencode/pull/69198)中，一位贡献者分析了一位主要使用 Claude Opus 5.5 的 OpenCode 用户 60 天的使用情况。在 3,962 个会话中，只有 252 个会话超过了 367,000 个 Token，但它们占据了 74% 的开销。

> 该贡献者计算得出，更早的压缩可以将一个 320 步会话的成本从 36.90 美元降至 20.60 美元，在分析的 60 天内估计节省了 17% 的费用。

该贡献者计算得出，更早的压缩可以将一个 320 步会话的成本从 36.90 美元降至 20.60 美元，在分析的 60 天内估计节省了 17% 的费用。

较长的会话压缩频率将大约提高 2.6 倍，且成本估算并未将智能体不得不重新读取文件或恢复丢失上下文的情况计算在内。希望保留完整上下文窗口的开发者可以使用 `limit.context` 覆盖默认设置。

## 与 Codex 限制保持一致

对于通过直接 OpenAI API 密钥访问的 GPT-6.1 以及更新的 Sol 和 Terra 模型，该工具现在[匹配了 Codex 500,000 个 Token 的输入限制](https://github.com/anomalyco/opencode/pull/70839)。高于 272,000 个 Token 时，依然会触发更高的长上下文定价。

## 两层委托

OpenCode 已[将默认的子智能体嵌套深度从一层提高到两层](https://github.com/anomalyco/opencode/pull/70264)，赋予内置的 `general` 智能体委派工作的权限，同时保留对 `explore` 的限制。[跨会话工具](https://github.com/anomalyco/opencode/pull/71503)现在在本地环境中默认启用，但在工作区沙箱中仍然不可用。

终端现在可以[按直接子智能体追踪开销](https://github.com/anomalyco/opencode/pull/71264)。OpenCode 尚未量化嵌套委托的成本，但 Anthropic 最近的[工具审计](https://thenewstack.io/anthropic-claude-harness-audit)发现，在某些企业部署中，强制委托给专业子智能体会使每个工单的成本增加约 55%。