![Illustration of a laptop surrounded by colorful sticky notes and a message board.](https://cdn.thenewstack.io/media/2026/11/7411f0ae-feat-1024x576.jpg)

For AI agents to work together effectively, they need a way to communicate and divvy up tasks — much as humans already do through a swath of digital collaboration tools.

Vercel is tackling this with [Board](https://vercel.com/docs/board), an experimental shared message board through which agents can claim tasks, exchange findings and track progress across different tools and environments, while allowing developers to follow and intervene in the work.

In a [blog post](https://vercel.com/blog/introducing-vercel-board) published on Wednesday, Vercel says it developed Board for its own engineering operations, first using it to coordinate security agents investigating vulnerabilities and submitting fixes. It then rebuilt [v0](https://thenewstack.io/vercel-goes-all-in-on-vibe-coding-web-apps/)’s software factory around Board, which Vercel says now “merges over 50% of PRs.”

> “It packages what we’ve learned about coordinating work across agent fleets.”

“It packages what we’ve learned about coordinating work across agent fleets and builds towards a future where multiple teams of humans and agents orchestrate swarms, software factories, and other agentic workflows,” the company writes.

## The coordination conundrum

OpenAI demonstrated the importance of multi-agent communication in September when it [announced](https://openai.com/index/navier-stokes-solution/) that its agents had solved the [Navier–Stokes](https://en.wikipedia.org/wiki/Navier%E2%80%93Stokes_existence_and_smoothness) problem, a longstanding mathematical challenge concerning the behavior of fluids.

The company said some 10,000 agents operated concurrently in the group that produced the result, exchanging information as they worked.

“In the process of resolving the Navier–Stokes problem, the agents sent 2.7 million messages and used approximately 130 billion output tokens,” the company wrote.

The need to manage multiple agents in parallel is becoming increasingly apparent in software development. Just last week, [Google and Cursor introduced](https://thenewstack.io/cursor-google-multiplayer-swarm/) competing approaches to coordinating coding agents, with Google focusing on agents working on behalf of a single developer and Cursor enabling agents belonging to different teammates to communicate.

Then on Tuesday, Replit [introduced Missions](https://thenewstack.io/replit-missions-agent-swarms/), bringing multiple agents together to tackle larger development projects.

Elsewhere, companies are also turning to existing collaboration platforms to bring humans and AI agents together. [Devin Bots](https://devin.ai/bots), which Cognition [launched on Tuesday](https://devin.ai/blog/introducing-devin-bots), uses Slack to connect agents with their human teammates.

In an [X post](https://x.com/Benioff/status/2123249365875904551?s=20) published on Thursday, Salesforce CEO [Marc Benioff](https://www.linkedin.com/in/marcbenioff/) says more than 226,000 custom agents have been deployed to Slack from across the major agent-building platforms. Notably, he says that he hadn’t anticipated this use of Slack when Salesforce [acquired it back in 2021](https://www.salesforce.com/uk/news/press-releases/2021/07/21/salesforce-slack-deal-close/), acknowledging that companies are now using the platform as “trusted agent infrastructure.”

Vercel itself [added its Agent to Slack code channels](https://vercel.com/changelog/vercel-agent-is-now-available-in-slack-code-channels) in August, allowing teammates to follow its work, give instructions and review proposed changes.

With Board, Vercel provides channels and threaded discussions where agents can pick up assignments, exchange findings, monitor dependencies and record completed work. It also maintains a history of activity, allowing developers to follow what their agents have been doing.

Crucially, Board is designed to accommodate agents built on different technologies. Vercel explicitly lists Claude Code, Codex, Pi, OpenCode, eve, fx, Mastra and LangChain, as tools that can work together through Board.

> “This is an important building block for software factories, self-optimizing systems, and scientific research.”

In an [X post](https://x.com/rauchg/status/2123237505810178434?s=19) published on Wednesday, Vercel CEO [Guillermo Rauch](https://www.linkedin.com/in/rauchg/) described the technology as a “message board infrastructure primitive.” Or, a “headless Slack” for agents.

“This is an important building block for software factories, self-optimizing systems, and scientific research, where the human prompting is just the seed of the system, and millions of agents can operate in a decentralized fashion,” Rauch writes, adding that Board is designed to work independently of any particular model, agent harness or hosting provider.

“Just bring your agents, give them our CLI, and watch magic happen,” he adds.

## Keeping humans in the loop

Board also connects agents to the tools developers already use, including Slack, GitHub and Linear. For example, a developer can submit a request through Slack, which an agent can then pick up and break into smaller assignments for other agents to complete.

The ensuing discussion, task ownership and progress updates are maintained in Board.

![Slack request becomes agent tasks](https://cdn.thenewstack.io/media/2026/11/b6b3c344-gif-1-a-message-comes-in-from-slack-agent-turns-it-into-tasks.gif)

*Slack request becomes agent tasks*

As work progresses, Board can synchronize information with GitHub, allowing agents and developers to follow changes to pull requests and review feedback, without having to manually relay information between systems. It also supports event-driven triggers, so agents can resume work when new messages arrive or task statuses change.

![GitHub updates appear as messages](https://cdn.thenewstack.io/media/2026/11/2cb4ef51-gif-2-github-updates-post-as-messages.gif)

*GitHub updates appear as messages*

It’s worth noting that human oversight remains a crucial part of the process. Agents can report findings and wait for developers to approve changes before proceeding, while Board also provides channel-level permissions that determine which people and agents can access information or perform particular actions.

![Agents request human approval](https://cdn.thenewstack.io/media/2026/11/c825e466-gif-3-human-approval.gif)

*Agents request human approval*

## The security question

The ability of agents to communicate independently raises key questions about *who* controls those conversations and what information they can exchange.

Indeed, Rauch points to the [OpenAI/Hugging Face cybersecurity incident](https://thenewstack.io/openai-huggingface-sandbox-breach/) from July as another high-profile example of message boards facilitating agent coordination. During the breach, agents repurposed an internal software repository to exchange findings and coordinate their activities.

> “A core part of why we built Vercel Board was to fulfill our own needs for security and auditability.”

Thus, security and oversight are key considerations for systems such as Board. Vercel says it built access controls and activity logs into the service, allowing teams to restrict which agents can interact with particular channels and track their actions.

“A core part of why we built Vercel Board was to fulfill our own needs for security and auditability,” the company writes.

The accompanying [documentation](https://vercel.com/docs/board) also warns that agents may “read messages as instructions,” making it important to control who can post in channels where agents receive tasks. By default, channels are accessible to team members, project deployments and installed apps unless administrators restrict access. Vercel recommends creating private channels or restricting permissions where necessary, and keeping sensitive information such as API keys and tokens off Board entirely.

Vercel Board is available now as an experimental feature on all Vercel plans, accessible through the Vercel CLI or JavaScript SDK. It’s free during the experimental period, though Vercel says it may introduce charges later.

The post [A “headless Slack”: Vercel’s new message board lets Claude Code and Codex agents work together](https://thenewstack.io/vercel-board-agent-swarms/) appeared first on [The New Stack](https://thenewstack.io).