![](https://cdn.thenewstack.io/media/2026/11/acd32442-aws_reinvent_2026_005-1024x683.jpg)

AWS’s [Kiro Crew](https://kiro.dev/crew/) already lets developers give work to a group of AI coding agents. But until now, it’s only ever been a single-player tool — and what one developer’s crew learned stayed with that individual developer.

On Monday, the first day of AWS’s annual [re:Invent](https://aws.amazon.com/events/reinvent/) conference in Las Vegas, AWS launched shared Kiro Crew, which let an entire team (of humans) work with the same agent crew.

Each shared crew gets its own identity, its own permissions, and its own budget for inference, and when a developer corrects it, that knowledge becomes part of a shared memory and set of skills that everyone on the team can then use.

In addition to launching shared crews, AWS also made two related features generally available on Monday. Kiro’s memory now syncs across all of its apps, and a set of new enterprise controls let administrators create policies for every agent in their organization and forward usage data to their existing observability tools.

![](https://cdn.thenewstack.io/media/2026/11/57142490-kiro_crews_shared-1024x513.png)





Credit: AWS.

AWS originally [open-sourced Kiro Crew](https://github.com/kirodotdev/KiroCrew) on Aug. 4, about a year after it first launched [Kiro](https://thenewstack.io/kiro-is-awss-specs-centric-answer-to-windsurf-and-cursor/), its spec-driven development environment.

Kiro Crew actually started as MeshClaw, a side project by three Amazon engineers, and AWS says more than 39,000 Amazon employees had adopted it before the public release. In early November, the company added [Kiro bots](https://thenewstack.io/kiro-bots-agent-memory/), which are long-running agents with their own memory that manage their own worker sessions.

More recently, it added a [conductor mode](https://kiro.dev/changelog/crew/0-13/) that splits a one-off request across parallel agent sessions.

## From sessions to bots

David Yanacek, a senior principal engineer for agentic AI at AWS, says developers used to act like the executive officer (XO) on a naval ship, managing each agent session by hand, often in a stack of tmux windows.

“Now people were starting to act as more of a commanding officer, where they have all of these XOs,” he tells *The New Stack*. “The bots are sort of the XOs, the executive officers, and they are managing the sub sessions.”

## Why single-player agents stall

“What we found is, people were doing this as a team, but then they were maybe stepping on each other’s toes,” Yanacek says of how Kiro Crew spread inside Amazon. “They weren’t taking advantage of the things that they had already learned automatically in their own local instance of it.”

A bot that keeps a team’s CI/CD pipeline unblocked, for example, by retrying or patching flaky integration tests, can only run as long as the credentials of the developer who set it up stay valid.

Keeping that pipeline moving has “always been a struggle” throughout his more than 20-year career, Yanacek says. With a shared crew, teams “don’t have to agree upon ahead of time, ‘Hey, which of us is going to have it running tonight?'”

## How shared crews work

At its core, a shared crew is a Kiro Crew instance that runs under a machine identity instead of an individual developer’s account. Its pull requests show up under the crew’s name in GitHub, and any team member can chat with it and assign work to it.

It also keeps a record of who asked for what, so teams can “trace back to why it did the things that it did,” Yanacek says.

New teammates can’t widen the crew’s access, AWS says, repository approval rules still apply, and a human still makes the final call on merges.

Teams can give a crew ongoing jobs (think reviewing all incoming pull requests or triaging customer feature requests) and those jobs then run on a schedule — or whenever an event, such as a newly opened pull request, triggers them.

“Whenever you steer it or tell it you want it to do something or whenever it does anything, it’s remembering and growing its skills there too,” Yanacek says of the crew’s shared memory.

Joining a shared crew works the same way as connecting to a remote crew today, through a picker in the top-left corner of the Kiro Crew app. Teammates can see when someone else is typing, Google Docs-style, so they don’t end up giving the crew the same instruction twice.

“It’s actually a fairly simple evolution of things from a user experience standpoint,” Yanacek says. “You don’t have to learn a whole new thing.”

## Memory and governance

Kiro Crew used to keep its own memory, and the IDE and CLI kept theirs on a single machine.

AWS says memories now follow developers no matter whether they are working in the IDE, the CLI, the web or mobile apps, or Kiro Crew. Developers can also pull in their existing Claude Code and Codex memories.

It’s worth noting that personal memories in Kiro Crew always stay separate from a shared crew’s team memory.

For enterprises, AWS is launching the Kiro Governance Language. Administrators use it to define, in code, which models, tools, and [Model Context Protocol](https://thenewstack.io/one-year-of-mcp-looking-back-and-forward/) (MCP) servers agents are allowed to use in Kiro’s IDE, CLI, and web app, as well as in Kiro Crew, either org-wide or for individual teams and users. AWS [previewed those controls](https://kiro.dev/changelog/general/enterprise-management-preview/) earlier this month.

Usage and cost data can be streamed in the [OpenTelemetry](https://opentelemetry.io/) format, stripped of any prompts, model responses, or code, to tools like Grafana Cloud and Jellyfish, which many teams already use.

Yanacek, who has worked on one of AWS’s own central platform teams, says those teams will get the most out of that data.

“Using these traces, you can really have your ear to the ground as a central team to say, well, where are the agents getting tripped up in using this tool, because then I can smooth out those rough edges,” he says.

Yanacek says administrators who want to take a more conservative approach can also ban Kiro’s YOLO mode, which skips approvals entirely, or require developers to use Kiro’s [automatic approver](https://kiro.dev/blog/introducing-approve-for-me/).

## A workspace, not a chat room

It’s worth noting that plenty of vendors are already putting their agents into team chat channels and new projects like [Block’s Buzz](https://thenewstack.io/block-buzz-agent-workspace) are looking into what dedicated chat tools for agent/human communication could look like.

Yanacek agrees that agents need to be reachable wherever developers are, including mobile apps, Slack, and GitHub pull requests, but he doesn’t think that’s where the productivity gains come from.

“But I find the real productivity boost I get is from having just a workspace, a surface that lets me visualize and interact with the output of the agent,” he says.

The IDE, he says, now “might just be like a view if you really need to zoom in on something.”

## Reviews are still the bottleneck

Individual developers can get big speedups by running agents in parallel, but “for teams to get that speed up, they have to step back and think about really how they operate as a team,” Yanacek says.

With a shared crew, for example, a team can standardize how its agents work by setting up a review bot that checks every developer’s agent-written code and sends its feedback back to the coding agent, which keeps iterating until the reviewer is satisfied. Review bots deliberately run as separate agents with their own context and memory, Yanacek says, to keep them impartial.

AWS calls this practice [“frontier engineering”](https://kiro.dev/topics/frontier-engineering/) and has published a 10-principle manifesto about it. Human code review remains the bottleneck for most teams, and Yanacek says the most successful ones are deliberate about where a person actually needs to look.

When he does end up reviewing something himself, he says that, unless he’s being lazy, he also updates the team’s skills, steering files, or the review bot’s configuration.

“You review every piece of feedback and steering you give to the agent as a defect, not of the agent, but of the configuration we’ve fed the agent,” he says.

For the architectural rules that matter most, like which layers of a codebase are allowed to talk to each other, he recommends turning them into linting rules.

“It’s a deterministic check that will not let it continue, and then accompanied by the steering that says never change those deterministic rules unless a human approves,” he says.

Without that discipline, he warns, teams risk ending up with “unmaintainable slop.”

The post [AWS’s Kiro Crew goes multiplayer with shared AI agent crews](https://thenewstack.io/aws-kiro-crew-shared-teams/) appeared first on [The New Stack](https://thenewstack.io).