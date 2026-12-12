![](https://cdn.thenewstack.io/media/2026/12/f91967cc-anthropic-claude-logo-booth-at-awsreinvent-2026-las-vegas-scaled-e1796869340626-1024x614.jpg)

**Anthropic has started compiling Claude Code straight to machine code**, using a Bun compiler that isn’t in any stable release yet. [Version 2.1.339](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md#21339) of the coding agent, which was released as a preview Monday, “changed the binaries for every platform to be compiled ahead of time,” according to its changelog.

[Jarred Sumner](http://linkedin.com/in/jarred-sumner-a8772425), Bun’s creator and a member of Anthropic’s technical staff, tells *The New Stack* that in Anthropic’s testing, the new build used 47% less memory on macOS and started 50% faster on Linux. For now, though, it’s an early-access version that devs need to opt into. Most Claude Code users haven’t got it yet.

“Claude Code is now compiled with Bun’s ahead-of-time compiler,” Sumner says.

Bun, the JavaScript runtime Anthropic [acquired](https://www.anthropic.com/news/anthropic-acquires-bun-as-claude-code-reaches-usd1b-milestone) in December 2025, normally reads a program’s JS and compiles the busiest parts into machine code while it’s already running. The ahead-of-time (AOT) compiler [skips that warm-up routine entirely](https://bun.com/bun-aot-how) by compiling everything once, when Claude Code is built, so it reaches a dev’s machine as ready-made code and starts work straight away.

Bun’s [docs](https://bun.com/docs/compiler/aot) still label AOT compilation as “experimental,” however, and the latest v1.4.5 release doesn’t include it. Asked when it will, and when 2.1.339 will reach all Claude Code users, Sumner tells TNS, “We don’t have dates to share for either one.”

## From twice the size to “a little smaller”

We first saw the Bun compiler back in September, when Sumner [previewed it on X](https://x.com/jarredsumner/status/2104739495895781679), running an early build of Claude Code’s CLI with “24% faster startup, 48% lower memory, 46% lower CPU, and nearly 2x larger binary size.”

By October 23, he was [about to merge the work](https://x.com/jarredsumner/status/2113633043483443463) and begin testing it on Claude Code properly, aiming for, in his own words, two to three times less memory and CPU, and a slightly smaller binary.

**Monday’s release falls somewhere in between the two.** The startup gain on Linux is roughly double September’s figure, which came from a macOS prototype, while the memory savings are about where they were and a little shy of the 2x Sumner was aiming for. The binary is the biggest turnaround, having gone from almost twice the size to smaller than before.

“Bun’s ahead-of-time compiler makes Claude Code start faster, use less memory and use less CPU,” Sumner says. “The binary is a little smaller too.”

Each of the numbers Sumner gave *The New Stack* covers just one platform, though. Separately, Sumner posted cross-platform figures on X: 40% less memory, 40% less CPU, 20% faster startup and a 22% smaller binary.

They also come from Anthropic’s own tests, which haven’t been independently verified, but a quick test by *The New Stack* in a Linux environment corroborates the startup claim: Version 2.1.339 reached its welcome screen in 0.16 seconds, against 0.34 seconds for 2.1.337, the release before it. Once there, it used 104 MB of memory, down from 167 MB, and the binary shrank from 428 MB to 295 MB.

|  |  |  |  |
| --- | --- | --- | --- |
| **The test** | **Measure** | **2.1.337** | **2.1.339** |
| **Launch to welcome screen** | Time | 0.34 s | 0.16 s |
| **Launch to welcome screen** | CPU time | 0.35 s | 0.12 s |
| **Launch to welcome screen** | Memory once idle | 167 MB | 104 MB |
| **claude –help** | Time | 0.12 s | 0.04 s |
| **claude –help** | CPU time | 0.12 s | 0.04 s |
| **claude –help** | Peak memory | 98 MB | 70 MB |
| **claude -p “hi”****, signed out** | Time | 0.65 s | 0.29 s |
| **claude -p “hi”****, signed out** | CPU time | 0.60 s | 0.17 s |
| **claude -p “hi”****, signed out** | Peak memory | 229 MB | 130 MB |
| **Binary** | File size | 428 MB | 295 MB |

Bun’s docs offer an additional data point, albeit from an unnamed app: “In one large CLI application, cold start went from 1.67s to 0.69s and memory at startup dropped by 66 MB.”

## No Rust rewrite required

Bun’s AOT compiler turns type-checked TypeScript and JavaScript into ARM64 or x64 machine code, the native instructions for ARM chips such as Apple’s and for Intel and AMD processors. Cold start, which is the time a program takes to get going from launch when it’s not cached, is where you’ll see the biggest difference because Claude Code is launched afresh each time a new session is started in the terminal.

A fraction of a second saved on each one soon adds up over a working day. The memory savings are more difficult to spot, but they’ll be welcome all the same, given that Bun’s insatiable hunger for RAM has been a [running complaint among developers](https://thenewstack.io/bun-developers-complaints-anthropic/) ever since Anthropic bought it.

Another way to run a TypeScript tool as native code is to rewrite it in a different language. That’s what GitHub did back in September, when it [moved Copilot’s agent runtime from TypeScript to more than 800,000 lines of Rust](https://thenewstack.io/github-copilot-anthropic-rust-migration/).

A month later, Sumner introduced Bun’s compiler as an alternative: “Instead of you rewriting in Rust, we rewrote JavaScript’s compiler to emit native code ahead of time.” Claude Code stays in TypeScript while the compiler does all the heavy lifting.

In fairness, Bun’s team isn’t above a rewrite, having already ported the runtime from Zig to Rust. Sumner, for his part, says Anthropic is “excited for Claude Code to be among the first users of the next generation of server-side JavaScript.”

The new binaries “ignore `BUN_INSPECT` and most `BUN_OPTIONS` flags,” and need a stack limit of at least 540 KB on Linux and macOS. On Linux, the changelog adds, they may fail to start where vm.overcommit\_memory is set to 2 or ulimit -d is under 7 GB. These flags are env vars that developers can use to debug Bun or change how it runs, while the stack limit caps how much memory a program’s call stack can use. That means devs who rely on those variables or run Claude Code somewhere with tight limits could run into behavioral issues.

Sumner doesn’t anticipate any trouble, though, telling *The New Stack* that “a stack size of 540 KB is industry standard and we don’t expect it to cause issues.” If something does break, he wants developers to [file an issue in the Claude Code repo](https://github.com/anthropics/claude-code/issues).

Right now, the AOT binaries are in pre-release. If you rely on `BUN_OPTIONS` or run with a small stack and want to try it early, you can install `@anthropic-ai/claude-code@next`.

The post [Anthropic found a way to speed up Claude Code without a Rust rewrite](https://thenewstack.io/claude-code-bun-aot/) appeared first on [The New Stack](https://thenewstack.io).