![Tangled wires with a purple background](https://cdn.thenewstack.io/media/2026/12/5db329e1-alex-shuper-qsunqxc4age-unsplash-1024x576.jpg)

**AI coding agents can run into a peculiar problem when debugging Ruby applications.** If the agent’s shell tool waits for a command to finish before returning control, hitting a breakpoint can leave both the agent and the debugger waiting indefinitely.

> “A program started by an agent or a script has no one to type at a stop.”

“A program started by an agent or a script has no one to type at a stop,” [Koichi Sasada](https://www.linkedin.com/in/koichi-sasada-96399a9/), the author of Ruby’s debugger, [writes on GitHub](https://github.com/ruby/debug/pull/1230).

## Batch mode for AI agents

On Friday, the Ruby team [released Ruby 4.1](https://www.ruby-lang.org/en/news/2026/12/25/ruby-4-1-0-released/), which ships with a new batch mode for its command-line debugger, rdbg, designed specifically with [AI coding agents](https://thenewstack.io/beyond-the-stack-trace/) in mind. Agents can now set breakpoints at startup and specify which commands to run at each stop in a single shell invocation.

An agent tracing a calculation through a loop, for instance, can [set a logpoint](https://github.com/ruby/debug#batch-mode-especially-for-ai-agents) using `--break 'lib/cart.rb:32 log: total={total}'.` Each time Ruby executes line 32, rdbg prints the running total alongside the filename and line number, without the agent having to interrupt execution or make any changes to the source code.

## Debugging Rake by accident

Sasada writes on GitHub that in one of his tests, a coding agent accomplished finding a bug on its first run with only six tool calls. Interestingly, all Sasada had told the agent to do was use `rdbg` and `check rdbg` `--help`, which is where it had learned how to set a logpoint.

That said, things got even more complex when Sasada further requested a different agent to debug a failing rake test. Because Rake runs tests in a child process, the agent ended up actually debugging Rake itself and all of its breakpoints persisted in a pending state.  
  
It took the agent three failed attempts and 14 tool calls in total to discover the the bug. It did so by running the test file directly under `rdbg`. Sasada has since included instructions for how to do this within the help text of the debugger.  
  
And yet, there’s also a potential issue with how coding agents [verify their fixes](https://thenewstack.io/runtime-verification-coding-agents/). Once `rdbg --`batch runs out of commands at a breakpoint, it stops the program, meaning a plain Ruby script can then return an exit code of zero, and can do that even if it never got around to executing the code in question.

Incidentally, you don’t need to upgrade to Ruby 4.1 to use [batch mode](https://github.com/ruby/debug/tree/v1.12.0#batch-mode-especially-for-ai-agents). The feature shipped separately on December 16 with [version 1.12.0 of the debug gem](https://rubygems.org/gems/debug/versions/1.12.0). It supports Ruby 2.7 and up.

## Ractor-local garbage collection

Ruby 4.1 also addresses a performance bottleneck with Ractors, which previously had to pause execution across an entire process each time Ruby’s garbage collector ran.

By introducing the [Ractor-local garbage collection](https://bugs.ruby-lang.org/issues/22227?), each Ractor can now recover memory from its own heap independently of the others.

In a [benchmark published alongside the release](https://www.ruby-lang.org/en/news/2026/12/25/ruby-4-1-0-released/), the team saw  that parsing 320,000 JSON documents across 16 workers took just 0.96 seconds on Ruby 4.1. That number is down from 8.27 seconds on Ruby 4.0 – a calculation that is based on the median of five runs.

> While a single Ractor ran marginally slower on Ruby 4.1, Ractors outperformed forked processes at both eight and 16 workers.

While a single Ractor ran marginally slower on Ruby 4.1, Ractors outperformed forked processes at both eight and 16 workers. They remain experimental, although, the most recent  release drops the warning which was previously displayed when calling Ractor.new

Memory usage on [Railsbench](https://railsatscale.com/2026-12-19-ruby-4-1-is-the-most-memory-efficient-version-of-ruby/) fell 16% from Ruby 4.0 to 96 MB, the lowest recorded since Ruby 3.2, largely due to a more compact representation of Ruby’s instruction sequences.

## ZJIT reaches production parity

ZJIT still trailed YJIT by about 3% on average across the 16 benchmarks that most closely resemble real-world applications. Shopify is where ZJIT already manages storefront traffic in all but one region, engineers discovered the performance gap between the two compilers was noticeably finer.

> To get a better understanding of how the two compared, the engineers at Shopify ran them together, side by side on the same machine

To get a better understanding of how the two compared, the engineers at Shopify ran them together, side by side on the same machine. Each one had its own pod and the engineers fed both about 1.71 million live storefront requests over [12 hours in staging](https://railsatscale.com/2026-12-22-is-zjit-as-fast-as-yjit-yet/).

On average, ZJIT took 0.49% longer to process a single  request. But even when engineers put both pods on the exact same build of ZJIT for three and a half hours, the same pod was still 0.36% slower.

Shopify’s Takashi Kokubun says he’d consider the two compilers “roughly at parity” once they’d warmed up.

The post [An AI coding agent was asked to debug a failing Ruby test — it debugged the wrong program instead](https://thenewstack.io/ruby-ai-agent-debugger/) appeared first on [The New Stack](https://thenewstack.io).