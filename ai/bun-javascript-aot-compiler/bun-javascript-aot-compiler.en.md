![Illustration of a laptop and a large projection screen displaying colorful lines of programming code against a dark blue background.](https://cdn.thenewstack.io/media/2026/12/4cc797ae-bekeen-co-sfaxnu0hjz0-unsplash-1024x768.png)

We knew it was likely coming, but [Bun](https://bun.com/), the [JavaScript runtime](https://thenewstack.io/meet-bun-a-javascript-runtime-for-the-whole-dev-lifecycle/) acquired by Anthropic last year, has shipped the compiler that substantially reduced Claude Code’s memory and CPU usage.

Bun 1.5 is [available now](https://bun.com/blog/bun-v1.5), bringing ahead-of-time ([AOT](https://bun.com/docs/compiler/aot)) compilation to a stable release for the first time, alongside a slew of new developer tools. The long and short of all this is that developers can now compile their JavaScript and TypeScript applications directly into native machine code before they run, making them faster to start and less resource-intensive.

The release comes as Bun creator [Jarred Sumner](https://www.linkedin.com/in/jarred-sumner-a8772425/) argues that the growing role of AI agents in software development will make resource efficiency increasingly important to JavaScript’s future on the server.

## The road to native code

Bun emerged in 2022 as a faster alternative to Node.js for running JavaScript outside the browser. The [open source project](https://github.com/oven-sh/bun) reached its [first stable release](https://bun.com/blog/bun-v1.0) in late 2023, combining a JavaScript runtime, package manager, bundler and test runner in a single toolkit, going on to find a home inside some of the biggest names in AI.

Among the companies that had already adopted Bun was Anthropic, which was using Bun to power Claude Code when it acquired the company behind the project [last December](https://www.anthropic.com/news/anthropic-acquires-bun-as-claude-code-reaches-usd1b-milestone). The acquisition would allow Anthropic to invest directly in the underlying infrastructure powering its coding agent, while keeping Bun open source. Not everyone has been enamored with developments since the acquisition, however — as *The New Stack* [reported in May](https://thenewstack.io/bun-developers-complaints-anthropic/), some developers have raised concerns about memory leaks and a backlog of unresolved issues.

Meanwhile, one of the [recurring themes](https://thenewstack.io/github-copilot-anthropic-rust-migration/) in developer tooling this year has been the migration of existing codebases to Rust — Bun [itself underwent such a transformation](https://bun.com/blog/bun-in-rust), moving its codebase from Zig to Rust.

Anthropic, however, has found a way to reap some of the performance benefits of native code without rewriting Claude Code. Sumner [confirmed](https://x.com/jarredsumner/status/2130400680649359760?s=20) earlier this month that compiling Claude Code ahead of time had reduced its memory and CPU usage by 40% apiece, while improving startup times by 20% and shrinking the binary by 22%.

As *The New Stack* [reported at the time](https://thenewstack.io/claude-code-bun-aot/), the new Claude Code binaries were only available as a preview, while the AOT compiler itself had yet to make its way into a stable Bun release. Sumner told *The New Stack* that Anthropic had no dates to share for either.

Less than two weeks later, the arrival of Bun 1.5 brings that same compiler to the wider JavaScript developer community.

> “For JavaScript on the server to stay relevant when agents write all the code, it needs to use less memory, use less CPU, [and] share objects across threads.”

Taking to X on Saturday, Sumner spelled out what he thinks JavaScript needs to remain competitive.

“For JavaScript on the server to stay relevant when agents write all the code, it needs to use less memory, use less CPU, [and] share objects across threads,” Sumner [writes](https://x.com/jarredsumner/status/2134196875335200919?s=20).

With Bun 1.5, Sumner is addressing the first two of those requirements, with work on the third apparently nearing completion. In a separate [post on Reddit](https://www.reddit.com/r/bun/comments/1yo843b/comment/19ucai3sa1k0y/), Sumner indicates that support for multithreaded JavaScript with shared objects could arrive as early as next week, with further Node.js compatibility improvements also in the pipeline.

Bun 1.5 also makes its ambitions as an all-in-one JavaScript toolkit more apparent. With its new integrated type checker ([Bun Check](https://bun.com/blog/bun-v1.5#bun-check)), linter ([Bun Lint](https://bun.com/docs/lint)), and formatter ([Bun Fmt](https://bun.com/blog/bun-v1.5#bun-fmt)), developers can perform more of their everyday development tasks without installing and maintaining separate tools. Bun’s test runner can also now execute tests written for Vitest, potentially removing another external dependency.

## Beyond Claude Code

With the new [bun compile](https://bun.com/blog/bun-v1.5#bun-compile) command, developers can turn their existing JavaScript and TypeScript applications, including their npm dependencies, into standalone executables compiled to native machine code. Bun has supported standalone executables since 2023, though these have relied on its JIT compiler.

![Compiling and running a TypeScript application as a native executable. ](https://cdn.thenewstack.io/media/2026/12/c1079a66-buncompile.png)

*Compiling and running a TypeScript application as a native executable. (Image: Bun)*

In a [video](https://www.youtube.com/watch?v=pDpmOVHI0ls) marking the launch, Sumner calls Bun 1.5 a “huge release,” explaining why the way JavaScript has traditionally been executed in browsers makes less sense in server environments.

“JavaScript was originally designed for browsers with short-lived and constantly changing scripts, running a just-in-time compiler alongside your code was the only option for browsers to have good performance,” Sumner says. “But for a server, this doesn’t really make sense because it’s just really expensive. The code that is about to be run is known ahead of time.”

By doing the compilation work in advance, developers can eliminate much of the computational overhead associated with running a just-in-time (JIT) compiler alongside their applications.

“So what if we compile it ahead of time?” Sumner adds. “This is what languages like Go and Rust do, and today so does JavaScript.”

Moving that work to build time is particularly beneficial for applications that are frequently started and stopped, such as command-line tools and serverless functions. And this is also pertinent to AI agents, which may invoke numerous tools and spin up short-lived execution environments in the course of completing a single task.

There are benefits for web servers, too. In Bun’s own tests, an application built with the Express web framework started 3.5 times faster than it did using Bun’s JIT compiler, while consuming 39% less memory under load. For companies running hundreds or thousands of JavaScript applications in the cloud, such resource savings could ultimately translate into lower infrastructure costs.

![Bun’s AOT performance gains using the Express web framework. ](https://cdn.thenewstack.io/media/2026/12/c26e27e9-performance-metrics-infographic.png)

*Bun’s AOT performance gains using the Express web framework. (Image: Bun.)*

Some developers have already been running their own benchmarks. Albert Gao, a lead engineer at Citi, put the new compiler through its paces using the Hono web framework, reporting that his application started 13.5 times faster than with Node.js 26 and consumed 83% less memory after loading.

Even compared with Bun’s existing bytecode caching mechanism, the engineer reported a threefold improvement in startup speed and a 67% reduction in memory usage.

“Your mileage will vary since benchmarks are highly workload-dependent. So definitely test it against your own code,” he [writes on X](https://x.com/albertgao/status/2134171256614510805?s=20).

> “We think ahead-of-time compilation is the future of server-side JavaScript.”

There are trade-offs, however. Bun’s own benchmarks show that once the JIT compiler has had time to warm up, the AOT-compiled Express server handles 11% fewer requests per second, while the equivalent figure for Fastify is 20%. There are also some compatibility limitations, including with OpenTelemetry’s automatic instrumentation.

Nonetheless, Sumner is betting that AOT compilation could change the calculus for developers weighing up which language to use on the server.

“We think ahead-of-time compilation is the future of server-side JavaScript,” Sumner says.

The post [Bun 1.5: the compiler behind Claude Code’s 40% memory cut opens to everyone](https://thenewstack.io/bun-javascript-aot-compiler/) appeared first on [The New Stack](https://thenewstack.io).