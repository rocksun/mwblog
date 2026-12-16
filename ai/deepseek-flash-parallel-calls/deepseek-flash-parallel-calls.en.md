![Blue neon light trails against a dark background](https://cdn.thenewstack.io/media/2026/12/f18f1693-adrian-newell-yo_ezwlsofo-unsplash-1-1024x576.jpg)

**Developers running coding agents through DeepSeek’s API are getting a substantial performance** upgrade today without having to change a line of code.

DeepSeek released [DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) on Monday and says improvements to parallel tool calling have substantially reduced the time agents spend waiting for results without much change in token output since October.

On Terminal-Bench 4.1, the updated model scored 61.1%, up from 39.2% in October, according to DeepSeek’s evaluations using Anthropic’s Claude Code harness. That puts Flash within half a percentage point of OpenAI’s GPT-6.2 Sol, which scored 61.5% in DeepSeek’s comparison, behind Kimi K3.1 Pro at 68.2% and Anthropic’s Claude Opus 5.5 at 66.4%.

> With API pricing unchanged, developers running long-horizon agentic workloads could see substantial improvements in execution time…

With API pricing unchanged, developers running long-horizon agentic workloads could see substantial improvements in execution time, although DeepSeek has yet to disclose how much it costs to successfully complete a task with the new model compared with its predecessor.

## Where coding agents wait

When a build fails, an agent can pull the CI logs and search the codebase for a problematic dependency in the same turn instead of waiting for the logs to come back before issuing another request.

DeepSeek reports improvements in performance relative to wall-clock time on both DeepSWE v1.1 and Terminal-Bench 4.1, crediting parallel tool calling with “dramatically shortening end-to-end task completion time.”

## Harness decides the savings

[MiniMax recently tested the same model across eight agent harnesses](https://thenewstack.io/minimax-harness-token-benchmark/) and found that one configuration consumed nearly three times as many tokens as another for a difference of less than four percentage points in benchmark performance.

> When Flash requests multiple operations in a single turn, a harness that executes them sequentially saves on inference calls but does nothing to shorten the time those operations take to finish.

When Flash requests multiple operations in a single turn, a harness that executes them sequentially saves on inference calls but does nothing to shorten the time those operations take to finish.

An agent that starts running tests before it finishes applying a patch could spend several costly inference calls debugging a failure that would have disappeared once the patch was complete.

Flash scored 46.5% on Terminal-Bench Science 0.1, up from 11.3% in October, overtaking both MiniMax M4 and Kimi K3.1 Pro.

## Flash wins only SWE-sweep

Of the five benchmarks DeepSeek published, Flash won only SWE-sweep. Its score rose from 4.9% to 13.1%, beating GPT-6.2 Sol at 11.6% and Claude Opus 5.5 at 10.1%.

How much credit parallel tool calling deserves for those gains is difficult to determine. DeepSeek didn’t publish an ablation comparing the December checkpoint with parallel tool calling enabled and disabled, nor did it specify whether competing models ran under identical Claude Code configurations.

## What a task really costs

During off-peak hours, developers pay $0.15 per million uncached input tokens and $0.60 per million output tokens, dropping to just $0.003 per million for cached input. DeepSeek doubles all three rates during peak hours.

[Requesty recently found](https://thenewstack.io/claude-prompt-cache-costs/) that prompt cache expiration accounted for 23.1% of Claude spending across 30 days of traffic on its platform.

Fewer inference calls could lower costs by reducing how often Flash processes its conversation history, but an agent that retrieves several large files at once could rack up thousands of unnecessary input tokens if the first file contained everything it needed.

The bigger savings could come from completing more tasks on the first attempt. A [FrontierHarness benchmark of 22 configurations](https://thenewstack.io/coding-agent-harness-costs/) attributed nearly 65% of estimated inference spending to runs that failed verification or timed out.

> Given the improvement in Flash’s benchmark scores, developers could spend considerably less per successful task even if individual attempts consume more tokens.

Given the improvement in Flash’s benchmark scores, developers could spend considerably less per successful task even if individual attempts consume more tokens. DeepSeek hasn’t published a cost comparison between the two versions to confirm those savings.

DeepSeek automatically upgraded existing `deepseek-flash` API customers on Monday and released the model weights under an MIT license.

The post [DeepSeek’s cheapest AI model just beat GPT-6.2 Sol and Claude Opus 5.5 on a coding benchmark](https://thenewstack.io/deepseek-flash-parallel-calls/) appeared first on [The New Stack](https://thenewstack.io).