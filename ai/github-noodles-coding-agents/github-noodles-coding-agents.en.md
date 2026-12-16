![A photo of a noodles restaurant.](https://cdn.thenewstack.io/media/2026/12/c1db49b1-oleg-ivanov-w58xev2ji5u-unsplash-1-1024x683.jpg)

GitHub has announced a new collaboration tool that promises to help software development teams and their AI coding agents plan projects, make decisions and coordinate their work from a shared environment.

[GitHub Noodles](https://docs.github.com/en/github-noodles/about-github-noodles), as it’s called, is a browser-based product that brings much of the preparatory work involved in building software — from defining requirements to developing prototypes — into GitHub itself, where it can be linked to the eventual code.

The announcement came as part of Tuesday’s online [GitHub Copilot Day](https://github.com/events/github-copilot-day/2026-12) event, where the Microsoft subsidiary made a number of product announcements, including updates to [Copilot Code Review](https://blog.github.com/changelog/2026-12-15-copilot-code-review-max-adaptive-security-scans-and-holiday-discount/), [Agent Merge](https://blog.github.com/changelog/2026-12-15-agent-merge-in-the-cloud-adds-review-fixes-and-easier-rollout-at-scale/), and [Copilot’s computer use capabilities](https://blog.github.com/changelog/2026-12-15-github-copilot-computer-use-available-on-linux-and-in-the-cloud-select-an-option/).

> “Think about noodles as a canvas for collaboration between humans and agents.”

Introducing Noodles, GitHub chief product officer [Mario Rodriguez](https://www.linkedin.com/in/mariorodriguez3/) pointed to the challenges of keeping developers and their agents abreast of project requirements and decisions when much of that information is scattered across documents, chat threads and meeting notes.

“Think about noodles as a canvas for collaboration between humans and agents,” Rodriguez said during the event.

Noodles is initially available as an invitation-only technical preview, with [GitHub opening a waitlist](https://github.com/github_noodles_waitlist).

## Collaboration in the agentic era

In truth, there has been a flurry of activity in this realm over the past few months, as companies wrestle with the practical challenges that arise when AI agents become active participants in team projects.

OpenAI, for instance, [introduced ChatGPT Space](https://chatgpt.com/features/space/), where coworkers and their respective AI agents can collaborate on shared documents and other resources. Slack, meanwhile, [rolled out Slack Code](https://thenewstack.io/slack-code-agent-channels/), which gives coding agents and their human counterparts dedicated channels in which to develop software.

Elsewhere, payments giant [Block developed Buzz](https://thenewstack.io/block-buzz-agent-workspace/), an open-source, self-hostable collaboration environment for humans and agents, while [Vercel introduced Board](https://thenewstack.io/vercel-board-agent-swarms/) — a messaging and task management system through which agents can coordinate their activities and claim assignments.

> “The unit of value as you enter this new loop is really completed software work.”

In the lead-up to the Noodles announcement, Rodriguez argues that the proliferation of coding agents warrants a rethink of how engineering teams measure productivity, questioning the value of metrics such as token consumption and story points.

“The unit of value as you enter this new loop is really completed software work,” Rodriguez says.

For GitHub, one of the prerequisites for completing that software work is ensuring that coding agents have access to the reasoning behind a team’s decisions.

In an accompanying [blog post](https://blog.github.com/changelog/2026-12-15-github-noodles-in-technical-preview/) published on Tuesday, GitHub says that the growing involvement of AI agents in software development is changing how teams need to document and communicate their plans.

“Now humans and agents build software side by side at machine speed,” the company writes. “That shift calls for a new medium of collaboration where people and agents share the full context of the work from the start.”

> “Now humans and agents build software side by side at machine speed.”

## Giving coding agents the bigger picture

GitHub’s new product is organized around individual notebooks, which it calls noodles, that teams can create for specific features, projects, or investigations.

Each noodle can contain Markdown documents, interactive HTML pages and digital whiteboards (which GitHub calls Doodles).

During the online demonstration, Rodriguez showed how Noodles could be used to document the architecture of a coffee-ordering application, complete with embedded Mermaid diagrams and records of decisions about the application and its intended behavior.

A team developing an achievements system for a video game, for example, could use a Doodle to map out how players earn rewards, create an interactive prototype of an achievement notification, and compile an implementation checklist linked to GitHub pull requests.

> “Decisions are a first-class primitive.”

Questions about the feature — such as whether achievements should be displayed on players’ profiles — can also be recorded individually, complete with an owner, deadline and supporting rationale.

“Decisions are a first-class primitive,” Rodriguez says. “Each call lives next to your plans and prototypes. It stays clear and settled when a new teammate or an agent joins.”

![Planning and tracking a software feature.](https://cdn.thenewstack.io/media/2026/12/6ee8dcc8-gif1.gif)

*Planning and tracking a software feature.*

Users can interact with Copilot through the Noodles web interface to refine requirements, edit documents, and generate prototypes. Rodriguez also demonstrated how users can edit notebooks directly inside the Copilot app, with changes synchronized between the two environments.

Noodles also integrates with local coding agents through a plugin incorporating a Model Context Protocol (MCP) server, tools, and skills, enabling agents to access project information, take on assignments, and report on their progress. This extends to third-party agents such as Anthropic’s Claude.

Returning to the gaming example, a developer could initiate an agent session directly from the achievements planning page and simply instruct Copilot to “implement next task.” The company says such handoffs pass a reference to the relevant noodle or page, enabling the agent to retrieve the supporting project context through GitHub’s remote MCP server.

![Delegating the next task to Copilot.](https://cdn.thenewstack.io/media/2026/12/0c3f8b4d-gif2.gif)

*Delegating the next task to Copilot.*

According to the [Noodles documentation](https://docs.github.com/en/github-noodles/about-github-noodles), agents are instructed to treat notebook content as reference material and seek human confirmation of the target repository and branches before pushing code or opening a pull request, even in Autopilot mode.

Both personal and organizational GitHub accounts are eligible for the preview, though Noodles’ integrated Copilot features require a paid Copilot subscription and consume GitHub AI Credits.

GitHub hasn’t indicated when it plans to make Noodles more widely available.

The post [GitHub cooks up Noodles, a shared workspace for developers and their coding agents](https://thenewstack.io/github-noodles-coding-agents/) appeared first on [The New Stack](https://thenewstack.io).