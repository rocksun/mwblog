![Colorful depiction of an android reading a book](https://cdn.thenewstack.io/media/2026/12/3e8f7f78-barsrsind-lykcfveunnk-unsplash-1-1024x576.jpg)

Engineering teams have spent much of the past year figuring out how to ship code faster with AI agents, but the documentation those same agents depend on hasn’t kept pace.

AI agents now account for 80% of traffic to documentation sites hosted by [Mintlify](https://mintlify.com), up from 12% a year ago. The knowledge platform, which powers documentation for 20,000 companies including Anthropic, Microsoft and Amazon, on Thursday announced the general availability of [Autopilot](https://mintlify.com/autopilot), an always-on agent that maintains documentation as software changes.

Mintlify measures that traffic using agent-traffic, its open source classifier, which identifies requests through user agents, verified IP ranges and Markdown requests. The classifier distinguishes coding agents such as Claude Code from chat assistants and excludes training crawlers, AI search crawlers and traditional search engines.

> “When docs fall behind the product, everything built on top of them slows down.”

“Engineering teams are shipping faster than ever with AI, but their docs can’t keep up. And the biggest readers of those docs are now AI agents, which act on whatever is written,” [Han Wang](https://www.linkedin.com/in/handotdev/), co-founder and CEO of Mintlify, says. “When docs fall behind the product, everything built on top of them slows down.”

## Writing docs for agents

The change in readership is influencing what engineering teams prioritize when writing documentation. While human developers benefit from explanations of architectural decisions and implementation trade-offs, agents need exhaustive reference material.

“Teams now write reference material for completeness, because agents want every parameter and step,” Wang tells *The New Stack*.

> “What matters to agents but barely registers for people is clean markdown, complete runnable examples, stable URLs, and above all freshness, since an agent follows an outdated step exactly.”

“What matters to agents but barely registers for people is clean markdown, complete runnable examples, stable URLs, and above all freshness, since an agent follows an outdated step exactly.”

“Teams have long tolerated stale docs and runbooks because the people reading them could usually spot the gaps; agents don’t,” says [Rachel Stephens](https://www.linkedin.com/in/rachelstephens/), research director at RedMonk. “They read internal and external knowledge alike and act on the information as written.”

## When sources of truth conflict

Built on Anthropic’s Claude models, Autopilot combines event-driven triggers with retrieval across codebases and connected tools, memory informed by reviewer feedback and a pull request-based review process.

Available on Mintlify’s paid plans, the generally available version expands its memory capabilities, delivers suggestions through Slack and email, and supports integrations with tools that expose a [Model Context Protocol](https://thenewstack.io/?p=22808334) server.

Source code alone doesn’t always contain the information necessary to document a change. An engineer might merge a pull request deprecating an API endpoint without specifying its sunset date, which instead resides in a Linear ticket. Autopilot retrieves that date and drafts revisions to the deprecation notice, migration guide, and every documentation page referencing the endpoint.

Determining which source takes precedence when information conflicts involves evaluating each source’s authorship and recency.

> “Autopilot weighs sources the way a person would. It knows who wrote each one and when, whether an engineer, someone in marketing or a founder, and uses that to work out what’s most likely true,”

“Autopilot weighs sources the way a person would. It knows who wrote each one and when, whether an engineer, someone in marketing or a founder, and uses that to work out what’s most likely true,” Wang tells *The New Stack.*

When Autopilot cannot resolve a conflict, it flags the discrepancy in the notification accompanying its pull request and leaves the decision to the documentation owner.

## Docs as supply chain risk

As coding agents rely on documentation to inform implementation decisions, the systems that generate that documentation become a potential entry point for [software supply chain](https://thenewstack.io/ai-supply-chain-security/) vulnerabilities. Malicious instructions embedded in an API reference, for example, could influence the code an agent generates across multiple downstream repositories.

Wang acknowledges the risk, explaining that Autopilot proposes every change through a pull request and never writes directly to a team’s main branch.

According to Wang, Autopilot only acts on authenticated Slack messages and pull request comments from members of the customer’s organization, treating other retrieved material as data rather than executable instructions. Each run takes place in an isolated sandbox, and integrations with connected tools are read-only.

## What merge rates miss

Over the past 30 days, documentation sites with more than 20 Autopilot pull requests merged 80% of them, according to Mintlify, with that figure rising to 88% for sites with more than 100.

Wang says merge rates improve over time for individual teams as Autopilot incorporates reviewer edits and adapts to their workflows.

Mintlify does not track how many pull requests are accepted without modification, however, and the company did not provide a separate factual accuracy metric. The reported merge rates therefore offer little insight into how much manual editing is required before AI-generated documentation is ready to publish.

The company estimates that Autopilot customers are on track to save millions of dollars annually. According to Wang, the company calculates those savings based on what it would cost an experienced technical writer to complete each merged pull request. The estimate does not reflect actual reductions in support or operating expenses.

Companies using Autopilot include Lovable, Cognite, and LaunchDarkly.

## Documentation as a potential release gate

Engineering teams can already trigger Autopilot from CI/CD pipelines or release scripts, bringing documentation updates into the same review process as code changes.

“Today it opens a pull request rather than blocking a release, but as agents become the main readers, we expect docs accuracy to be checked like tests,” Wang tells *The New Stack*.

The post [AI agents now drive 80% of documentation traffic — and it’s changing how developers write](https://thenewstack.io/mintlify-autopilot-docs-agents/) appeared first on [The New Stack](https://thenewstack.io).