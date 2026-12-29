![](https://cdn.thenewstack.io/media/2026/12/970aaec5-torn-paper-collage-with-a-cline-logo-1024x576.png)

This time last year, a lot of people spent their holiday break playing with Claude Code. The *Wall Street Journal* [reported](https://www.wsj.com/tech/ai/anthropic-claude-code-ai-7a46460e) in January that many coders had gone on a “Claude bender.” Helen Toner, the former OpenAI board member, [told *Axios*](https://www.axios.com/2026/01/07/anthropics-claude-code-vibe-coding) that the real catalyst for Claude Code’s breakout was the free time people had over the holidays to set it up and experiment.

Then they went back to work and kept using it. I heard a version of this story when I [interviewed Temporal CEO Samar Abbas](https://thenewstack.io/temporal-ai-adoption-durable-execution/) this summer. His CTO, Maxim Fateev, spent the holiday break with coding agents and, the company says, realized he could finish six-month projects in less than 30 days. Abbas said that was a stronger argument than any company directive.

Among businesses on Ramp that bought a coding agent in the past 12 months, [87% paid for Claude Code](https://amplifying.ai/research/coding-agents-2026). A year ago, in late 2025, the share was 43%.

After a year of growing bills, a lot of users are looking for alternatives. This month, researchers at UC Berkeley and Arena [published a study](https://arxiv.org/pdf/2612.05657) showing why users are shopping around. The researchers ran Claude Fable 5 through 63 difficult terminal tasks. It cost an average of $26.26 a run in Claude Code and $12.24 in Pi. They found no statistically detectable difference in how often the model succeeded.

In the closing weeks of 2026, there are plenty of alternatives to Claude Code. Many are cheaper or let you pick your own model.

OpenAI has Codex. Google has Antigravity. SpaceX has Grok Build (formerly called Cursor). And there’s a growing list of open source agents like Pi, OpenCode, Oh My Pi and Cline.

Trying different coding agents doesn’t mean giving up on Claude. Most of these agents can run Anthropic’s models, and the Berkeley researchers used the same Anthropic model in both tools, and found that Pi ran the model for less than half the cost.

## **You can leave Claude Code and keep Anthropic models**

A coding agent has two parts. The model does the thinking. The harness is the software around the model that reads the files, runs commands and decides what to send to the model. Claude Code is a harness, and there are plenty of other harnesses that work with Opus and Fable.

In August, Janakiram MSV [looked at three other benchmarks on *The New Stack*](https://thenewstack.io/agent-harness-token-costs/). In one of them, token use varied 70-fold between harnesses running the same model.

But there’s a catch. Those savings show up when you pay by the token. Anthropic [clamped down](https://www.theregister.com/software/2026/02/20/anthropic-clarifies-ban-on-third-party-tool-access-to-claude/5014546) in 2026 on using flat-rate Claude subscriptions in other companies’ tools. For instance, in OpenCode, [your Claude plan](https://opencode.ai/docs/providers) works only if OpenCode runs Claude Code underneath. Otherwise, you need an API key and pay for what you use (and that can get costly).

## **The top 7 Claude Code alternatives**

In June, Janakiram [compared Claude Code, Cursor, Codex and Antigravity](https://thenewstack.io/claude-code-vs-cursor-vs-codex-vs-antigravity-2026/) and found they had settled on much the same approach. They plan before they act, ask for approval, connect to outside tools and run agents in parallel. If you know your way around Claude Code, you already know most of what you need to get started with the others.

Seven coding agents to try instead of Claude Code.

Who each one is best for, and what it costs to get started.

| Alternative | Try it if | Cost to start |
| --- | --- | --- |
| [Codex](https://openai.com/codex/) | You already pay for ChatGPT | Limited on the free plan, full access at $20 a month |
| [Antigravity](https://antigravity.google/) | You want Google’s Gemini models | Free with a weekly quota, then $19.99 a month |
| [Grok Build](https://grok.com/product/build) | You like working in an editor, or you liked Cursor | Free with limits, then $8 a month |
| [OpenCode](https://opencode.ai/) | You want an open source agent that feels like Claude Code | Free models, or $10 a month |
| [Pi](https://pi.dev/) | You want a lightweight agent you can customize | Free, plus the cost of a model |
| [Oh My Pi](https://omp.sh/) | You like the idea of Pi but want more built in | Free, plus the cost of a model |
| [Cline](https://github.com/cline/cline) | You want an open source agent inside VS Code | Free, plus the cost of a model |

**Codex** is probably the easiest place to start. OpenAI put it inside the ChatGPT desktop app in July, so you may already have it.

**Antigravity** launched a few weeks before Claude Code’s big holiday, and its launch went largely unnoticed. But now, in December ‘26, it’s a serious contender, and its $19.99 plan includes access to Anthropic’s Opus and Sonnet along with Google’s latest models.

**Grok Build** is what SpaceX has called Cursor since Nov. 30. The $8 plan only runs Grok models. You need the $30 plan to use Claude, GPT or Gemini in it.

**OpenCode** is a popular open source option. It works in the terminal much like Claude Code does and connects to more than 75 model providers and supports models running on your own computer.

**Pi** gives you four tools to read, write and edit files and run shell commands. If you’ve spent the past year developing strong opinions about how a coding agent should work, Pi is a great choice.

**Oh My Pi** is a version of Pi with a lot more built in, including a debugger and helper agents. It even reads the CLAUDE.md instruction files you may have spent the past year putting together.

**Cline** asks for approval before it makes changes or runs commands, and it works inside your editor. [Replit bought it last week](https://www.unite.ai/replit-acquires-cline-to-expand-enterprise-ai-deployment-options/) and says it will stay open source.

## **One coding agent isn’t enough for a lot of developers**

Claude Code users are already shopping around. This week, [a Hacker News user](https://news.ycombinator.com/item?id=51002896) who had paid for Anthropic’s Max plan for a year asked where everyone had moved. The first 30 comments named more than a dozen tools and models. Google’s Antigravity and Gemini was mentioned the most.

A lot of users in the Hacker News post are mixing products. One person [pays $10 a month](https://news.ycombinator.com/item?id=51003111) for OpenCode’s plan. They say it isn’t as good as Claude, but it’s fine for simple jobs and they don’t get stuck on a limit. Another [moved about half their work](https://news.ycombinator.com/item?id=51003226) to OpenAI (I do this). A third set up OpenCode with several providers and likes that they “[can switch providers in a heartbeat](https://news.ycombinator.com/item?id=51003073).”

Companies are increasingly mixing products and models from different providers, too. Research firm Amplifying estimates that at least two in three companies that paid for Codex over the past year also paid for Claude Code. Some may have switched partway through. But among companies buying their first coding agent, Claude Code’s share fell from 88% in April to 70% in November.

In October, I wrote that [one-model loyalty is dead](https://thenewstack.io/musk-claude-model-triage/). I’m starting to think the same thing is happening with coding agents.

With Opus 5.6’s launch, Anthropic doubled usage limits through Jan. 3 for paying users. It did something similar last Christmas, and it’s a smart move to try for some holiday magic again this year. A little extra time with Claude Code helped turn a lot of curious people into regulars.

I got there later. This year I started building a World War II arcade shooter to learn how Claude Code worked, and [it’s in the App Store now](https://apps.apple.com/us/app/contrail-air-war/id6818262648). I have a few more things I want to build over the break, but this time, I’m trying some of these open source agents.

The post [Claude Code broke out last Christmas. Here are 7 other coding agents to try going into 2027](https://thenewstack.io/claude-code-antigravity-codex-open-source/) appeared first on [The New Stack](https://thenewstack.io).