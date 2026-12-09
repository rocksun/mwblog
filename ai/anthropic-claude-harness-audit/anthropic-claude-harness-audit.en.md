**Anthropic wants developers to take a fresh look at the code** they’ve wrapped around Claude and test which workarounds still earn their keep. It’s already trimmed the instructions it gives its own coding agent.

With last week’s [Claude Code 2.1.335 update](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md#21335), Anthropic added a new command, `/claude-api harness-audit`. According to the changelog, it finds “agent harness code written for older models (loop limits, sub-agents, context management, injected reminders, session-start code)” in a developer’s agent and proposes fixes as a diff.

Claude Code has been through the same clear-out. In a blog post shared with *The New Stack* ahead of publication, [Lance Martin](http://linkedin.com/in/lance-martin-64a33b5), a member of technical staff at Anthropic, writes that for models like Opus 5 and Fable 5, Claude Code “removed over 80% of its system prompt, including many fixed rules, with no measurable loss on coding evaluations.”

Even if coincidental, the timing isn’t easy to ignore. Microsoft got there by a different route. [Freehand](https://microsoft.github.io/FreeHand/), a harness that does almost none of that, was published the day before Claude Code’s update. It runs via a single bash tool on a roughly 200-word prompt, with, as Microsoft’s researchers put it, “no workflows, behavioral rules, or runtime reminders.”

The same Microsoft researchers also say Freehand beat the first-party harnesses of Claude Code, Codex, and Gemini CLI in all 11 settings they ran across five benchmarks and three model families, by 5.1 points on average and at 49% lower cost.

## Fewer decisions but better scores

The [Freehand paper](https://arxiv.org/abs/2612.02442) — a preprint that hasn’t been peer-reviewed — essentially makes the case that harnesses make too many decisions on the model’s behalf, such as how to approach a task or when to compress its memory. With Freehand, however, the idea is to “give the model a shell, its own memory, and a meter,” with the meter being a one-line usage footer each turn, “and let it decide everything else.”

Claude Code, by comparison, is pretty much the opposite. In the default configuration the researchers tested, Claude Code started with a prefix of around 8,500 tokens and had 22 built-in tools enabled, against Freehand’s one. It also “injects recurring `<system-reminder>` blocks alongside tool outputs during execution,” meaning it keeps nudging the model with reminders as the work goes on.

One might expect all that extra help to pay off, but it doesn’t — at least not on paper. Running [Opus 5.5](https://thenewstack.io/claude-opus-5-5-release/) on Terminal-Bench 4, Freehand scored 61.9% at $3.38 per task. Claude Code scored 54.9% at $4.91 per task. OSWorld 2.1, a benchmark for testing AI agents using multi-app workflows, highlighted a starker cost gap: Freehand scored 80.1% to Claude Code’s 74.9%, at $2.09 per task rather than $7.49.

## Getting out of Claude’s way

Put harness-audit’s targets next to Microsoft’s paper, and it’s essentially an inventory of everything that the researchers left out of Freehand. Anthropic’s blog explains why: Harnesses added that kind of structure to “patch model limitations,” Martin writes, but as Claude gets more capable, much of it stops helping.

One old Claude Code rule, for example, told Claude to avoid code comments by default, which could be wrong for a codebase full of docstrings. Instead, its replacement tells Claude to match the surrounding code’s “comment density, naming, and idiom” instead.

Anthropic has its own numbers, too, albeit from what it calls a “toy support-desk benchmark” run on Opus 5.5. Telling Claude to look an order up again after every refund or escalation raised the cost per ticket by about 23% with no gain, while a reviewer checking every tool call pushed it up by about 89%.

Forcing Claude to hand fact-finding to a specialist sub-agent raised the cost per ticket by about 55% compared with making the specialist optional. Anthropic planted eight patterns one at a time and ran the matching audit after each. On average, cost per ticket fell by about 23% and accuracy rose around 0.8 percentage points, though Martin cautions, “We planted these patterns ourselves, so treat this as illustrative.”

> “The problem isn’t having sub-agents on hand; it’s forcing Claude to use them.”

On sub-agents, the changelog only says “sub-agents,” but Martin’s post draws a finer line. Claude now “delegates to sub-agents without being told,” he writes. Across several enterprise deployments, a single agent using skills “often outperformed a pre-defined team of specialist sub-agents.” The problem isn’t having sub-agents on hand; it’s forcing Claude to use them.

Some of Martin’s advice could almost have come from Microsoft’s Freehand paper. He recommends giving Claude “general tools with simple interfaces (e.g., shell or SQL)” and showing it how much time and how many tokens it has. That’s more or less what Freehand does.

Freehand’s result also comes with a big caveat. On Terminal-Bench 4, the first-party harness won with each of the three lower-tier models the researchers tested. Claude Code led Freehand by 6.7 percentage points, Codex by 5.7, and DeepSeek Harness by 5.1. Anthropic makes a similar point, describing a “Goldilocks” zone of harness structure that “changes from model to model.”

It’s not the first benchmark to show how important the harness is. Back in November, *The New Stack* reported on [FrontierHarness Eval](https://thenewstack.io/coding-agent-harness-costs/), which found that the same model could cost up to five times more to run depending on its paired harness. Just a few days beforehand, Hugging Face researcher Joël Niklaus’s leaderboard caught [DeepSeek Harness losing Terminal-Bench points](https://thenewstack.io/deepseek-harness-cleanup-benchmark/) for being a little too tidy when it shut down background processes that some tasks needed to keep running.

The new /claude-api harness-audit checks the code around the agent. The existing /claude-api prompt-audit checks prompts, tool descriptions, and skills. Developers can also check their [CLAUDE.md](http://claude.md) files with `/doctor prompt-audit` in Claude Code.

All that said, neither is proof. The audits propose changes, but that alone isn’t evidence they help. Anthropic suggests running evals on your own harness before and after applying a change, then comparing score and cost.

[Claude Code
Step-by-Step guide to becoming a Claude Code expert in 2026

Introduction
Ways to use Claude
Understand the Basics
Using Claude Code
Claude Workflow
Usage Best Practices
CLAUDE.md
Skills
Hooks
Manage Context](https://roadmap.sh/claude-code?utm_source=the+new+stack&utm_medium=referral&utm_campaign=roadmap-card&utm_content=anthropic-claude-harness-audit)

[YOUTUBE.COM/THENEWSTACK

Tech moves fast, don't miss an episode. Subscribe to our YouTube
channel to stream all our podcasts, interviews, demos, and more.

SUBSCRIBE](https://youtube.com/thenewstack?sub_confirmation=1)

Group
Created with Sketch.

[![](https://cdn.thenewstack.io/media/2026/11/58be0b1d-it-0bbpyv-1787329876.jpg)

Luke James is a tech journalist who has covered semiconductors, AI hardware, chip supply chains, and tech policy. His work has appeared in Engadget, Tom's Hardware, All About Circuits, and Laptop Mag, where he has written about the companies, tools,...

Read more from Luke James](https://thenewstack.io/author/luke-james/)