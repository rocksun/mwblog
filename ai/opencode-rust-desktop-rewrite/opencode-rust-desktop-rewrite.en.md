![Blur indicating speed and fast motion](https://cdn.thenewstack.io/media/2026/12/145c865c-getty-images-qpvue7pvgzi-unsplash-1-1024x576.jpg)

**OpenCode 2.6.0, released Thursday, replaces Electron with a native Rust desktop application built on Rune.** OpenCode claims performance improvements of up to 100x, memory usage as low as 40 MB on the CPU side, and 90 MB on the GPU side in Windows Task Manager, and installers up to 40% smaller.

> OpenCode claims performance improvements of up to 100x…

## Rust replaces Electron

The [rewrite](https://github.com/anomalyco/opencode/pull/70567) replaces OpenCode’s SolidJS web client with a Rust-based WebAssembly implementation that requires JavaScript Promise Integration (JSPI) and optionally supports WebGPU.

The desktop application incorporates Ghostty’s terminal engine and [virtualized code views](https://github.com/anomalyco/opencode/blob/dev/packages/desktop/README.md), and the move extends a pattern OpenCode developer [Dax Raad](https://thdxr.com/) has already pushed lower in the stack, having [rebuilt the Browse automation tool in Rust](https://thenewstack.io/opencode-browse-rust-rewrite/) and cut its per-connector memory use by around 97%.

> By removing Chromium from the startup process, OpenCode avoids loading a browser engine unless the integrated browser is enabled…

By removing Chromium from the startup process, OpenCode avoids loading a browser engine unless the integrated browser is enabled, in which case a separate 134 MB to 186 MB download runs in the background.

The release notes, however, don’t specify which operations are up to 100x faster or how those performance gains were measured.

## Where the tokens go

The company had previously let Claude sessions with a 1-million-token context window reach 850,000 tokens before automatically compacting them. That threshold has been lowered to 367,200 tokens, following [Anthropic’s decision to reduce Claude Code’s working context window to 400,000 tokens](https://thenewstack.io/claude-code-400k-autocompact/).

In the [pull request](https://github.com/anomalyco/opencode/pull/69198), a contributor analyzed 60 days of usage from one OpenCode user who worked primarily with Claude Opus 5.5. Only 252 of the 3,962 sessions surpassed 367,000 tokens, but they accounted for 74% of spending.

> The contributor calculated that earlier compaction could cut the cost of a 320-step session from $36.90 to $20.60, saving an estimated 17% across the 60 days analyzed.

The contributor calculated that earlier compaction could cut the cost of a 320-step session from $36.90 to $20.60, saving an estimated 17% across the 60 days analyzed.

Longer sessions will compact roughly 2.6 times as often, and the cost estimates don’t factor in agents having to reread files or recover lost context. Developers who want to keep the full context window can override the default using `limit.context`.

## Aligning with Codex limits

The harness now [matches Codex’s 500,000-token input limit](https://github.com/anomalyco/opencode/pull/70839) for GPT-6.1 and newer Sol and Terra models accessed through direct OpenAI API keys. Higher long-context pricing still kicks in above 272,000 tokens.

## Two levels of delegation

OpenCode has [raised the default subagent nesting depth from one to two](https://github.com/anomalyco/opencode/pull/70264), giving the built-in `general` agent permission to delegate work while keeping the restriction on `explore`. [Cross-session tools](https://github.com/anomalyco/opencode/pull/71503) are now enabled by default in local environments but remain unavailable in workspace sandboxes.

The terminal now [tracks spending by immediate child agents](https://github.com/anomalyco/opencode/pull/71264). OpenCode hasn’t quantified the cost of nested delegation, but Anthropic’s recent [harness audit](https://thenewstack.io/anthropic-claude-harness-audit) found that mandatory delegation to a specialist subagent increased costs per ticket by roughly 55% in some enterprise deployments.

The post [OpenCode ditches Electron for Rust and claims its desktop app is up to 100x faster](https://thenewstack.io/opencode-rust-desktop-rewrite/) appeared first on [The New Stack](https://thenewstack.io).