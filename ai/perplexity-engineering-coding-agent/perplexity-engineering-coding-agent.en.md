![Illustration containing two computer terminals.](https://cdn.thenewstack.io/media/2026/12/33ff8535-guilherme-zamarioli-youssef-mpgbv7mn4fu-unsplash-1024x879.png)

[Perplexity](https://www.perplexity.ai/) is the latest company to throw its hat in the AI coding agent ring with [Thursday’s launch](https://www.perplexity.ai/hub/blog/introducing-perplexity-for-engineering) of [Perplexity for Engineering](https://www.perplexity.ai/hub/solutions/engineering), a coding agent that allows developers to switch between AI models mid-task and run agents across multiple machines.

Founded in 2022, the San Francisco-based company is better known for its AI-powered search engine. But Perplexity has increasingly turned its attention to agentic AI, bringing its general-purpose Computer agent [to local Nvidia-powered machines](https://thenewstack.io/perplexity-portable-computer-nvidia/) and [Windows PCs](https://thenewstack.io/perplexity-portable-computer-windows/), with an [underlying agent harness](https://thenewstack.io/perplexity-agent-harness-security/) designed to separate reasoning from execution authority.

In September, Perplexity revealed how two engineers and hundreds of AI agents [had built](https://thenewstack.io/perplexity-cobbledb-ai-database/) its own database, CobbleDB, before [launching Teammates in November](https://thenewstack.io/perplexity-teammates-agent-orchestration/), allowing users to assign ongoing responsibilities to persistent AI agents.

Now, with Perplexity for Engineering, the company is bringing many of these capabilities together to compete directly with Anthropic’s Claude Code, OpenAI’s Codex, and Google’s Antigravity — using models from those very same companies.

And early benchmark results suggest it can hold its own against them.

![Perplexity for Engineering connects coding sessions across desktop, mobile and the web. ](https://cdn.thenewstack.io/media/2026/12/7309c09f-maingif.gif)

*Perplexity for Engineering connects coding sessions across desktop, mobile and the web.*

## One harness, multiple models and machines

Perplexity’s core proposition is that developers should be able to capitalize on advances in AI models without having to change their coding environment or abandon a session already in progress.

The new coding agent is built on Perplexity’s redesigned agent harness, incorporating a technique called Code Mode that the company introduced in its Agent API [earlier this month](https://www.perplexity.ai/en-GB/hub/blog/introducing-code-mode-in-the-agent-api). This allows AI models to execute batches of tool calls programmatically, reducing inference overhead.

By storing session history and project context independently of the underlying model, Perplexity enables developers to alternate between models from different providers or assign distinct responsibilities to each, such as generating and reviewing code.

> “Any coder who isn’t switching models is getting left behind.”

[Jesse Dwyer](https://www.linkedin.com/in/tinyideas/), Perplexity’s chief communications officer, points to the frequency with which new models are entering the market, noting that Google, Anthropic and OpenAI alone have released well over 100 models this year. Switching models mid-task within Perplexity does incur an additional inference cost, however, which increases with the amount of context accumulated during the session. It’s a small price worth paying, Dwyer argues.

“Any coder who isn’t switching models is getting left behind,” Dwyer tells *The New Stack*. “The trade-off is one turn [the first request to the new model]. The new model reads your history once at the uncached price, and the conversation and your code come with it.”

![Switching between AI models within a single coding session.](https://cdn.thenewstack.io/media/2026/12/42d3d879-gif-switch-frontier-models-mid-session-or-pair-two-models-where-one-writes-code-and-another-reviews-it.gif)

*Switching between AI models within a single coding session.*

Perplexity is also addressing the hardware constraints developers encounter when running several coding agents concurrently. Through a feature called Connected Devices, developers can distribute assignments across their own computers and remote servers, importing existing SSH configurations to connect their machines.

This means developers could have one agent running unit tests on a laptop, while another performs more computationally intensive tasks on a remote GPU server. Developers can also monitor progress and review code changes remotely via the web, Slack or Perplexity’s mobile apps.

![Connecting coding agents to local and remote development machines.](https://cdn.thenewstack.io/media/2026/12/76aae20e-gif-connected-devices-link-your-laptop-workstation-and-remote-linux-or-gpu-servers-to-the-mac-app-and-perplexity-cli.gif)

*Connecting coding agents to local and remote development machines.*

Meanwhile, Perplexity’s existing [Teammates](https://www.perplexity.ai/hub/products/teammates) agents can assume responsibilities that extend beyond individual coding sessions, such as monitoring a newly deployed feature and investigating issues as they arise, subject to human approval for consequential actions.

Perplexity also has some independent benchmark results to make the case for its multi-model approach. On the [Artificial Analysis Coding Agent Index](https://artificialanalysis.ai/agents/coding-agents?routers=true), which aggregates results from three benchmarks, Perplexity’s command-line interface (CLI) scored 60 using Google’s Gemini 4 Carbon to write code and Anthropic’s Claude Opus 5.5 to review it. That puts it ahead of both companies’ own coding tools, Antigravity and Claude Code, and joint first with GitHub Copilot Fusion.

However, as Artificial Analysis [notes](https://artificialanalysis.ai/articles/perplexity-cli-ties-github-copilot-fusion-to-lead-the-coding-agent-index), Perplexity incurred an average API cost of $10.92 per task, roughly 2.6 times that of Copilot Fusion ($4.13).

![Perplexity and GitHub Copilot Fusion lead the Artificial Analysis Coding Agent Index.](https://cdn.thenewstack.io/media/2026/12/20d33da2-ai-coding-agent-benchmarks-leaderboard-artificial-analysisad.png)

*Perplexity and GitHub Copilot Fusion lead the Artificial Analysis Coding Agent Index. (Credit: Artificial Analysis)*

Perplexity for Engineering is available to Pro and Max subscribers through its Mac app and CLI for macOS and Linux. Developers can also import existing conversations, skills and remote MCP servers from Claude Code and Codex.

## The case for model neutrality

Perplexity is entering an increasingly crowded market. Last week, Swiss privacy software company [Proton launched its own coding agent](https://thenewstack.io/proton-lumo-code-privacy/), Lumo Code, with an emphasis on protecting sensitive data. Microsoft Research, meanwhile, [recently introduced Freehand](https://thenewstack.io/microsoft-freehand-agent-harness/), an experimental open source agent harness that gives AI models greater control over how they execute tasks and manage their own context.

There are signs of consolidation, too. On Wednesday, Replit [announced it had acquired Cline](https://www.prnewswire.com/news-releases/replit-acquires-cline-to-accelerate-enterprise-ai-software-development-302968607.html), the company behind the eponymous open source coding agent, bolstering its ability to serve enterprise customers that want to run agents on their own infrastructure.

Perplexity, for its part, has considerable financial backing. On Monday, co-founder and CEO [Aravind Srinivas revealed on LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7538273805308391425/) that the company’s latest funding round valued it at $35 billion, with Nvidia among its big-name investors. While Srinivas doesn’t disclose how much the company has raised, he says enterprise customers now account for 48% of its revenue.

> “Perplexity’s advantage is neutrality.”

Part of Perplexity’s competitive proposition, Dwyer argues, stems from the commercial incentives of the major AI labs. For these companies, coding agents represent another avenue through which to monetize their own models, potentially limiting their incentive to integrate cheaper or more capable alternatives from rival providers.

“Perplexity’s advantage is neutrality,” Dwyer says. “We’ve been model agnostic since day one. Getting models from two labs to work on the same task takes more than a menu of models. Something has to decide which model is in charge and what it hands to the other one.”

In [research published](https://www.perplexity.ai/hub/blog/collaboration-beats-routing) earlier this week, Perplexity found that pairing [Google’s Gemini 4 Neon](https://thenewstack.io/gemini-neon-antigravity-harness/) with [DeepSeek-V4.1-Flash](https://thenewstack.io/deepseek-flash-parallel-calls/) produced comparable results to running Google’s model alone at roughly half the cost across three benchmarks, although most of those savings came from research tasks.

“A lab that earns on its own tokens has no reason to build that,” Dwyer adds.

Perplexity also has to contend with companies that have embraced a similar multi-model philosophy. Back in October, [GitHub launched Copilot Fusion](https://thenewstack.io/github-copilot-fusion/), which automates model selection and coordinates how different models contribute to coding tasks. As the Artificial Analysis results illustrate, GitHub has managed to achieve the same benchmark score at a substantially lower API cost, suggesting that model neutrality alone may offer Perplexity limited competitive differentiation.

> “A lab that earns on its own tokens has no reason to build that.”

Perplexity’s case also rests on its experience deploying coding agents across its own business. In a post on X, co-founder and chief strategy officer [Johnny Ho](https://www.linkedin.com/in/hjohnny/) says the number of pull requests merged at Perplexity has increased 3.7-fold over the past six months, with the number originating from employees outside engineering rising 2.6-fold. Over the past three months, he adds, incidents have fallen by 11%, while the code revert rate has dropped by more than 55%.

For Ho, the ability to build more software raises another challenge for engineers: identifying which problems are worth solving in the first place.

“Now that knowledge and execution are both abundant, what’s still scarce is our attention, our judgment, and our understanding of the world,” Ho [writes](https://x.com/randomjohnnyh/status/2133623956234265048).

The post [Perplexity’s new coding agent outscores Claude Code and Antigravity on a leading coding benchmark](https://thenewstack.io/perplexity-engineering-coding-agent/) appeared first on [The New Stack](https://thenewstack.io).