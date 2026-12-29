![Artistic drawing of cheetah](https://cdn.thenewstack.io/media/2026/12/f5e03689-getty-images-gqt9thjodyc-unsplash-1024x559.jpg)

**While investigating the reason why Perplexity’s web app was running slower in Safari**, one of the company’s coding agents exposed an open source scrolling component was causing the browser to recalculate styles across the entire page.

This happened every time a new chunk of an answer came in. The component, passing a new JavaScript object to React’s `dangerouslySetInnerHTML` on every render, caused React to rewrite an inline stylesheet even when the underlying CSS had not changed.

> …a fix that condensed the median time between frames in WebKit by 89%, from 119 milliseconds to 13 milliseconds, in a test involving a 30-turn conversation.

Perplexity patched the component to reuse the same object, which, along with several other changes to its React code, was a fix that condensed the median time between frames in WebKit by 89%, from 119 milliseconds to 13 milliseconds, in a test involving a 30-turn conversation.

The investigation was part of a quarter-long attempt by the company to improve the performance of its web and mobile apps with the help of [Teammates, its persistent coding agents](https://thenewstack.io/perplexity-teammates-agent-orchestration/). The company disclosed the information on Wednesday in [a blog post](https://www.perplexity.ai/hub/blog/how-perplexity-made-sessions-faster).

## Shipping more, reverting less

The company has been shipping substantially more code since adopting coding agents internally. Last week, co-founder and chief strategy officer [Johnny Ho](https://www.linkedin.com/in/hjohnny/) said the number of pull requests merged at Perplexity had grown 3.7-fold over the past six months, as [*The New Stack* reports](https://thenewstack.io/perplexity-engineering-coding-agent/). Meanwhile, the company’s code revert rate fell by more than 55% over the past three months.

## Agents that keep their notes

Among the [agents Perplexity detailed in a post on Teammates taking on everyday work](https://www.perplexity.ai/hub/blog/engineering-teammates-take-on-everyday-work), Perplexity uncovered an agent committed to investigating latency and memory consumption, with access to an organization’s existing observability tools and source code repositories.

> Within the company, each coding agent has its own workspace where it retains the code and testing environment it used to investigate previous performance issues.

Within the company, each coding agent has its own workspace where it retains the code and testing environment it used to investigate previous performance issues.

Once an engineer selects a performance metric, the agent builds a test harness to reproduce the slowdown and individually test fixes. It retains the harness and baseline measurements for weeks, allowing it to revisit earlier experiments as new code ships.

## A daily pull-request audit

Every weekday morning, Perplexity has one of its coding agents audit the previous day’s pull requests against production metrics to determine whether any recent merges have slowed down its web app.

> Every weekday morning, Perplexity has one of its coding agents audit the previous day’s pull requests against production metrics…

The agent compares session load times and browser responsiveness with figures from the same day a week earlier, using timestamps in Datadog to isolate delays on the client side.

Once it identifies a suspect pull request, the agent attempts to reproduce the regression in its test harness before submitting a patch along with benchmarks showing how much time the proposed fix saves. An engineer still reviews and merges each patch.

## The numbers, so far

Since early September, Perplexity says the median time it takes signed-in users to switch between sessions in its web app has fallen 37%, from 860 milliseconds to 545 milliseconds. Across all web sessions for signed-in users, median load times fell 15%, from 1.34 seconds to 1.14 seconds.

The post [Perplexity’s AI agents audit its code every morning — session switching is now 37% faster](https://thenewstack.io/perplexity-agents-faster-sessions/) appeared first on [The New Stack](https://thenewstack.io).