![Slack running on a MacBook.](https://cdn.thenewstack.io/media/2026/12/a5d333d6-stephen-phillips-hostreviews-co-uk-ae0ix-blcjc-unsplash-1024x683.jpg)

JetBrains has unveiled its latest effort to make [Air](https://www.jetbrains.com/air/) the hub for agentic software development across engineering teams, bringing AI agents into the place where much of the day-to-day coordination of software projects happens: Slack.

The Czech developer tools company, most renowned for its slate of integrated development environments (IDEs) such as IntelliJ IDEA, PyCharm and WebStorm, has opened an [early access program for Kite,](https://kite.jetbrains.media/) an AI agent that operates directly within Slack, drawing on a team’s conversations, code repositories, issue trackers and accumulated knowledge to undertake engineering tasks, both on request and autonomously.

In a [blog post](https://blog.jetbrains.com/air/2026/12/air-kite-agent/) published on Wednesday, Dmitry Savelev, head of marketing for [JetBrains’ AI coding agent Junie](https://thenewstack.io/jetbrains-junie-local-agent/), says that Kite can respond to predefined events, pursue tasks through to completion and assume responsibility for recurring duties, within parameters established by the team.

“You decide what Kite has access to and what it’s allowed to do,” he writes.

![Kite in Slack](https://cdn.thenewstack.io/media/2026/12/cf3c1bc8-slack-imgs-1024x640.png)

*Kite in Slack*

## Cutting agents some slack

Slack, it’s worth noting, has emerged as something of a focal point for companies looking to bring AI agents into the day-to-day operations of software development teams.

Just this week, Anthropic [brought Claude Tag out of beta](https://claude.com/resources/articles/claude-tag-generally-available-in-slack), enabling teams [to enlist Claude directly in Slack conversations](https://thenewstack.io/anthropic-claude-tag-slack/) and have it monitor channels for tasks it can undertake autonomously. And last month, [Vercel introduced Board](https://thenewstack.io/vercel-board-agent-swarms/), a system for coordinating swarms of agents that synchronizes with Slack, while Cognition’s Devin [also continues to embrace Slack](https://devin.ai/blog/introducing-devin-bots).

[Marc Benioff](https://www.linkedin.com/in/marcbenioff/), CEO of Salesforce, which [acquired Slack](https://investor.salesforce.com/news/news-details/2021/Salesforce-Completes-Acquisition-of-Slack/default.aspx) in a $27.7 billion deal five years ago, [took to X last month](https://x.com/Benioff/status/2123249365875904551) to express his enthusiasm for this development, pointing to how Cognition and others are using “Slack as trusted agent infrastructure.”

JetBrains, for its part, is embracing Slack as another entry point into its growing ecosystem of agentic development tools. And crucially, it represents another step beyond the IDE, giving JetBrains a way to serve entire software development teams regardless of which code editor their developers use.

## Let’s go fly a kite

By way of a brief recap, back in September JetBrains brought several of its agentic development initiatives together [under the Air banner](https://thenewstack.io/jetbrains-air-agents-ide/), encompassing tools for individual developers, team collaboration and enterprise governance. Kite builds on Air Teams, reusing the repositories, cloud environments and external services that teams have already configured.

JetBrains also quietly teased a Slack-based agent called [Air Mate](https://www.jetbrains.com/help/air/air-mate.html) at the September launch, which now seems to have evolved into Kite.

JetBrains CEO [Kirill Skrygan](https://www.linkedin.com/in/kirill-skrygan-7b86073a/) took to X on Wednesday to describe Kite as a “meta agent,” designed to coordinate other agents and accommodate the organizational structures of software engineering teams.

“You can have both a personal Kites and a team-related Kite inside your organization,” Skrygan [writes](https://x.com/kskrygan/status/2130683513053589816?s=20).

Indeed, this means that individuals can use Kite privately through Slack direct messages for their own tasks, while teams can set up shared instances with their own collective memory, instructions and access permissions.

Developers can tag Kite in a Slack thread to investigate a bug, for example, choosing Claude Code, Codex or Junie to carry out the work. Kite can inspect the code, implement a fix, open a pull request and address subsequent review feedback.

> “Autonomy is only useful when an agent understands the environment in which it works.”

Teams can also configure Kite to respond to specific events, such as CI failures, or perform recurring tasks without anyone having to tag it. JetBrains says Kite can even identify potential work from channel conversations and offer to take it on.

![Kite undertaking tasks directly from Slack](https://cdn.thenewstack.io/media/2026/12/1053c45d-thegiftouse.gif)

*Kite undertaking tasks directly from Slack*

Central to Kite is a shared memory that builds up automatically as team members interact with the agent, drawing on Slack conversations, issue trackers and code repositories. Knowledge acquired through one person’s interactions with Kite can inform its work for others on the team.

“Autonomy is only useful when an agent understands the environment in which it works,” Savelev writes.

When implementing a fix, for example, Kite can refer back to an earlier architectural discussion and link to the original conversation to explain its approach, while following channel-specific instructions on which branches to target and who should review changes.

> “When Kite works, it uses your product context, like information about goals, architecture, team processes, and who owns what.”

“When Kite works, it uses your product context, like information about goals, architecture, team processes, and who owns what,” Savelev adds.

Administrators can also configure which repositories and services Kite can access, alongside network restrictions and other parameters for its cloud execution environment. Teams can determine which actions require approval and restrict Kite from merging pull requests into the main branch.

![Configuring Kite's execution environment in JetBrains Air](https://cdn.thenewstack.io/media/2026/12/c0d3c341-image-6-1-1024x634.jpg)

*Configuring Kite’s execution environment in JetBrains Air*

JetBrains says it is already using Kite across more than 500 internal Slack channels, with employees having sent the agent 45,000 messages. Moreover, it says that Kite is responsible for 20% of merged pull requests in Kite’s own code repository, having carried out the work from start to finish.

## Life outside the IDE

Kite’s early access program is open to all JetBrains business customers, with usage billed through the AI credits system JetBrains [introduced in August 2025](https://blog.jetbrains.com/ai/2025/08/a-simpler-more-transparent-model-for-ai-quotas/), whereby one credit equates to $1 of AI usage. Administrators can impose monthly limits and track consumption by activity, including chats, scheduled tasks and monitoring.

![Tracking Kite's AI credit consumption in JetBrains Air](https://cdn.thenewstack.io/media/2026/12/f2f8cc13-image-7-1-1024x634.jpg)

*Tracking Kite’s AI credit consumption in JetBrains Air*

As *The New Stack* [has previously reported](https://thenewstack.io/ide-vs-desktop-agent/), the rise of coding agents has raised questions about the future of the IDE, and by extension the companies that have built their businesses around them.

Kite arrives at a particularly interesting juncture for JetBrains. The company [last week announced](https://thenewstack.io/jetbrains-ide-subscription-price-hikes/) another round of subscription price increases, while also [offering staff voluntary departures](https://blog.jetbrains.com/blog/2026/12/01/jetbrains-at-26-our-priorities/) as it reassesses its strategic priorities.

At the same time, JetBrains is investing in its own AI coding models, [most recently with the release of Mellum2.1 Instruct](https://thenewstack.io/jetbrains-mellum2-1-instruct-coding-model/), designed to reduce the computational costs associated with routine coding tasks.

With Kite, JetBrains is giving businesses another reason to spend money on its products outside the IDE.

Those looking to try Kite can [request early access](https://kite.jetbrains.media/), with the agent available through the [Slack Marketplace](https://slack.com/marketplace/A0BJYJRLZKQ-kite) and configured through JetBrains Air.

The post [Slack is becoming a home for AI coding agents. With Kite, JetBrains wants in.](https://thenewstack.io/jetbrains-kite-slack-agent/) appeared first on [The New Stack](https://thenewstack.io).