![Interlocking 3D pill-shaped blocks in purple, pink, and blue gradients, evoking coordinated AI ops agents across clouds](https://cdn.thenewstack.io/media/2026/12/5f9dc6a4-shubham-dhage-mjl0yidsi18-unsplash-1024x614.jpg)

**During my 14 years building developer platforms** and eCommerce services at eBay and Amazon, the most costly outages were rarely complex to resolve — they were hard to diagnose.

The network team observed packet loss, database engineers saw lock contention, and application teams faced timeouts. Ultimately, the root cause was often a configuration change made days earlier by an unrelated team. We didn’t lack monitoring tools; we lacked shared visibility into system dependencies and operational changes.

I thought about those bridge calls a lot as I followed re:Invent this year.

AWS recently [rebranded DevOps Agent to AWS Ops Agent](https://aws.amazon.com/ops-agent/) and [expanded its scope](https://devops.com/aws-extends-reach-of-devops-ai-agent-to-all-of-it-operations) across IT operations. What began as an automated incident responder now reviews pull requests for production risk, evaluates IAM policy impacts, links multi-team investigations via “Constellations,” and executes human-approved mitigation plans. Specialized domain agents for networking and FinOps operate within this same unified context.

During his [re:Invent keynote](https://www.youtube.com/watch?v=z8R2Bu9C7y8), Swami Sivasubramanian highlighted that proliferating isolated agents creates operational friction. AWS’s solution was to unify the underlying context across domain agents, establishing shared context as a fundamental cloud building block alongside compute and storage.

Microsoft and Google are heading in the same direction. Google coordinates multiple agents behind a single [Gemini Cloud Assist](https://cloud.google.com/blog/products/application-development/gemini-cloud-assist-at-next26) experience, while [Microsoft lets agents collaborate](https://techcommunity.microsoft.com/blog/appsonazureblog/-/4573607) over the open A2A protocol.

For enterprises running several clouds and dozens of tools, the question is who coordinates those agents. That responsibility can’t sit with any one cloud provider. Platform teams will have to own it.

## **From incident responder to lifecycle participant**

Early operational AI focused on summarizing alerts and drafting postmortems while leaving workflows unchanged. Today’s agents directly participate across the lifecycle – evaluating code changes in CI/CD pipelines, executing verified remediations, and monitoring post-deployment stability.

Each cloud draws the line between building and operating in a different place. AWS Ops Agent reviews code changes for production risk before they deploy. Microsoft leaves code with GitHub Copilot and starts Azure SRE Agent’s job at runtime. Google’s Cloud Assist reaches back to design, producing deployable Terraform through Application Design Center. The development and operations sides of the DevOps loop are distinct, and the vendors disagree on where the seam sits. Wherever it sits, context has to cross it. A production risk flagged at code review is only useful if the agent investigating the incident later can see it.

I find it helpful to think about three stages:

1. **Automated infrastructure.** Pipelines, scripts, and infrastructure as code make repeatable work consistent. Engineers still make every judgment call.
2. **AI-assisted infrastructure.** Models generate code, summarize incidents, and recommend fixes. Engineers are faster, but the model of work is unchanged and still fragmented across tools.
3. **Autonomous operations.** Agents hold a continuous picture of infrastructure state, dependencies, and policy. They coordinate across domains, act within defined limits, and verify outcomes. Engineers move from executing operational work to governing the systems that do it.

Most enterprises I talk to sit firmly in stage two. The announcements at re:Invent clearly signal that the industry is building for stage three.

## **The incident never belongs to one team**

Production incidents rarely respect organizational boundaries; a single outage frequently spans infrastructure code, network rules, IAM policies, and application changes owned by separate teams. Research shows that over 52% of cloud outages stem from root causes outside the surface service ([ICSE 2021](https://arxiv.org/abs/2103.03649)), and cross-team reassignments increase triage time by up to 10x ([ICSE-SEIP 2019](https://www.microsoft.com/en-us/research/?p=575580)).

Domain-specific agents inevitably stall at system boundaries without shared context – a real-time, authoritative topology of architecture, dependencies, state changes, and ownership. Connecting operational tools is insufficient without unifying system knowledge.

> Connecting the tools has not connected the knowledge.

Most organizations don’t have that map today. The knowledge exists, but it’s scattered across Git repositories, cloud consoles, CMDBs, runbooks, Slack threads, and the heads of a few senior engineers. Connecting the tools has not connected the knowledge.

## **Autonomy is earned per action**

Autonomy in production is not a binary switch but a risk-adjusted spectrum. Operations should be categorized by blast radius and reversibility:

1. **Recommend.** The agent explains what it would do and why.
2. **Prepare.** It stages the change, such as a pull request, a rollback plan, or a scaling action, for a human to approve.
3. **Execute with approval.** It acts once a named human signs off, and logs everything.
4. **Execute and verify.** For low-risk, well-understood actions, it acts within policy and proves the outcome.

StackGen’s [*State of Reliability 2026*](https://stackgen.com/state-of-reliability-2026/) study indicates that ~10% of disclosed incidents stem from AI actions, underscoring that explicit governance controls are essential prerequisites for safe production autonomy.

## **What platform teams can do now**

Platform teams should focus on the following core prerequisites:

1. **Standardize System Context.** Ensure resources, dependencies, and ownership are automatically mapped and accessible to agents.
2. **Implement Agent Identities.** Assign scoped, auditable least-privilege identities rather than shared credentials.
3. **Define Autonomy Boundaries.** Classify standard operational actions into approval tiers based on system impact.
4. **Automate Verification.** Require automated verification of system health before closing remediations.
5. **Structure Operational Memory.** Convert postmortems, runbooks, and architecture decisions into machine-readable assets.
6. **Plan past one provider.** Keep the coordination layer under your control, spanning every cloud and tool you run.

## **The operating model is the real product**

Every major infrastructure shift followed the same arc. Cloud, DevOps, and platform engineering each began as tooling and ended as a new operating model. The organizations that gained most redesigned how work flowed instead of bolting new tools onto old processes.

> The winners won’t be the teams with the most agents.

Agentic operations will follow that arc. The winners won’t be the teams with the most agents. They’ll be the teams that combine specialized intelligence, shared context, cross-platform coordination, and enforceable governance into one coherent way of running infrastructure.

At [StackGen](https://stackgen.com/), that is the bet behind what we call the Autonomous Operations Factory: an operating model in which governed AI agents build, operate, observe, and remediate infrastructure across the lifecycle, with humans setting the policy and the boundaries. AWS’s announcement strongly signals that the broader industry sees the same destination.

Picture one of those old bridge calls in that model. An agent finds the configuration change in minutes, shows who owns it and what depends on it, proposes the rollback, and waits for human approval. Ten years ago that was a research project. Today it’s an architecture decision.

The agents have arrived. Now the work is building the operating model they deserve.

The post [Ops agents have arrived. The operating model hasn’t.](https://thenewstack.io/multicloud-ai-ops-agents/) appeared first on [The New Stack](https://thenewstack.io).