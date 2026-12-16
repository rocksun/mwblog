![Fleet of robots](https://cdn.thenewstack.io/media/2026/12/259425d5-getty-images-0gfedlukaji-unsplash-1-1024x576.jpg)

**Factory is rolling out Workstreams, the successor to the one-shot Missions model it shipped in January.** The persistent, model-agnostic harness uses a goal-based orchestrator to coordinate fleets of coding agents across an engineering organization, letting them share memory and operate across multiple services and backends.

> “Most coding agents today are built around one developer working with one agent. That’s great for individual productivity, but it’s not how software gets built at a large enterprise.”

“Most coding agents today are built around one developer working with one agent. That’s great for individual productivity, but it’s not how software gets built at a large enterprise,” [Eno Reyes](https://www.linkedin.com/in/enoreyes/), CTO/cofounder of Factory tells *The New Stack*.

Some enterprises have tried to address this by [owning the harness layer themselves](https://thenewstack.io/enterprise-ai-agent-harness/) rather than the model. Factory is already using Workstreams to maintain its own software, including its mobile application and the [underlying agent harness](https://thenewstack.io/nvidia-droid-harness-nemotron/).

“Our mobile app has no human owner (100% of PRs have been created and reviewed by the fleet of agents in the single workstream), and our harness is entirely maintained by workstreams that propose fixes to it and merge them automatically when they pass the team’s checks,” Reyes tells *The New Stack.*

Workstreams is also in use at T-Mobile, while Factory’s broader customer base includes Adyen, RBC, Blackstone, and Nvidia.

## How the orchestrator coordinates agents

Rather than following a predetermined coordination structure, Factory’s orchestrator decides how to distribute assignments during execution.

> “A goal-based orchestrator designs the coordination as it goes, a bit like a CEO, and works out with the individual agents how to split and merge the work.”

“A goal-based orchestrator designs the coordination as it goes, a bit like a CEO, and works out with the individual agents how to split and merge the work,” Reyes tells *The New Stack.*

The architecture resembles the [coordinator-and-worker pattern adopted by rival tools](https://thenewstack.io/cursor-google-multiplayer-swarm/), in which one agent manages the broader objective while delegating assignments to other agents.

The orchestrator can distribute work directly among a handful of agents but relies on Git to coordinate larger fleets. Each agent retains ownership of a particular area for the duration of the workstream and resolves merge conflicts arising from its own PRs.

“Agents don’t inherit each other’s conversations. They compact their own context as they work and write plans, notes and findings to a shared folder that every agent reads, so when the work moves to a new agent or a different model, the context is already there,” Reyes tells *The New Stack.*

The company hasn’t detailed how active execution state transfers between agent runtimes or how agents reconcile contradictory information in shared memory.

One of the first applications built on Workstreams is a vulnerability remediation system that polls an organization’s existing security scanners every hour and assigns individual agents to investigate newly identified vulnerabilities.

Agents assess whether vulnerabilities affect production software, submit tested fixes for human approval and resume remediation if subsequent scans detect the vulnerability again.

“Normal automation fires blind and walks away,” Reyes tells *The New Stack*, referring to dependency-update bots that can overlook pinned versions and downstream build compatibility.

## Allocating tokens by outcome

More than 60% of Factory’s tokens are now allocated by outcome, up from zero in September. Administrators can set monthly usage limits across engineering teams and adjust budgets based on each team’s results.

“An interesting data point is that teams that were spending more on inference weren’t necessarily getting better results,” Reyes tells *The New Stack.*

The company’s recently published [Enterprise Intelligence Index](https://factory.com/enterprise-intelligence-index) found that starting at low reasoning effort and escalating only when tests failed consumed 26% to 47% fewer credits than running both attempts at a model’s best-scoring reasoning setting, reinforcing findings from other evaluations on the relationship between [reasoning effort and cost per task](https://thenewstack.io/astra-reasoning-effort-cost/).

Factory has not disclosed how much additional inference the orchestrator consumes as the fleet grows.

## Where Git coordination fails

Agents modifying separate files can introduce incompatible changes without triggering a merge conflict, particularly when their assignments involve interdependent services or shared dependencies.

> “With Workstreams, every fix goes through the same required checks as any change a person writes. If it fails a check or collides with another fix, it goes back to the agent that opened it until it’s green.”

“With Workstreams, every fix goes through the same required checks as any change a person writes. If it fails a check or collides with another fix, it goes back to the agent that opened it until it’s green,” Reyes tells *The New Stack.*

As Workstreams scales, its reliability will depend in part on an organization’s existing test infrastructure and how effectively the orchestrator manages dependencies between concurrent assignments. Factory has yet to publish performance data establishing the practical limits of the architecture.

The post [Factory’s mobile app has no human owner — a fleet of AI agents runs it instead](https://thenewstack.io/factory-workstreams-coding-agents/) appeared first on [The New Stack](https://thenewstack.io).