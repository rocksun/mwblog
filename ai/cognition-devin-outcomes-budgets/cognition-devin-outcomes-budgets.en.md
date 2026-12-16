![Robotic arms on a factory assembly line.](https://cdn.thenewstack.io/media/2026/12/51c1be9f-erone-stuff-fa3ilaetkic-unsplash-1024x614.png)

How do you let an AI agent work autonomously for weeks without it losing sight of its goal or running up a huge bill?

That’s a problem AI coding company [Cognition](https://cognition.com/) is looking to solve with [Devin Outcomes](https://docs.devin.ai/work-with-devin/bots/outcomes), a new feature that gives its [Devin Bots](https://devin.ai/bots) measurable goals to work toward and budgets within which to operate.

## Rise of the bots

By way of a brief recap, Cognition started in late 2023 as an applied AI research lab focused on reasoning, [emerging from stealth in March 2024](https://cognition.com/blog/introducing-devin) with [Devin](https://devin.ai/), an autonomous coding agent capable of planning, writing, testing and debugging code. Earlier this month, the company [announced it had raised](https://cognition.com/blog/cognition-at-78b) north of $3 billion in fresh funding, at a hefty $78 billion valuation.

In November, the [company introduced Devin Bots](https://devin.ai/blog/introducing-devin-bots), persistent agents with their own memory that can oversee multiple Devin coding sessions in parallel, identifying tasks, delegating work and evaluating the results. Engineers could assign Bots ongoing responsibilities, [such as keeping an Android app in sync](https://thenewstack.io/cognition-devin-bots-management/) with its iOS counterpart.

Elsewhere, Cognition has also been extending Devin’s remit into more specialized areas, [last week launching Devin Red Teaming](https://thenewstack.io/cognition-devin-red-teaming/), a managed penetration testing service that uses teams of agents to identify and fix security vulnerabilities in live applications.

Alongside these developments, though, Cognition has been building out the financial controls needed to manage autonomous agents, recently [introducing hierarchical budgets](https://thenewstack.io/22842541cognition-devin-hierarchical-budgets/) that allow enterprises to allocate and monitor Devin spending across departments, projects and individual engineers.

With Devin Outcomes now in the mix, Cognition is bringing measurable engineering objectives and spending controls to individual Bots.

## Learning outcomes

[Walden Yan](https://www.linkedin.com/in/waldenyan/), co-founder and chief product officer (CPO) at Cognition, took to X on Monday to explain the rationale behind Devin Outcomes, drawing parallels with how companies use key performance indicators (KPIs) to manage their human workforce.

“In many organizations, it is already standard practice to track metrics to measure success,” Yan [writes](https://x.com/walden_yan/status/2132544255285723591). “With Devin Outcomes, this really opens up a whole new level.”

The overarching idea behind what Yan calls “the age of outcome engineering” is that engineers increasingly concern themselves with defining and quantifying what they want to achieve, leaving agents to figure out how to get there.

> “In many organizations, it is already standard practice to track metrics to measure success.”

With Devin, this starts with describing an objective in natural language, either through a Bot’s chat interface or via a dedicated Outcomes page. This could mean halving the incidence of flaky tests or keeping server latency below a certain threshold. The Bot proposes a metric, establishes a baseline where possible, and scopes the work before suggesting a target and a budget.

Each Bot can have one open Outcome at a time, with administrators able to approve either a fixed budget or a recurring allowance that resets each billing cycle. While a Bot can monitor a metric and plan its work without an approved budget, it needs authorization before undertaking work to improve that metric.

![Devin Outcomes: Metrics, targets and remaining budgets.](https://cdn.thenewstack.io/media/2026/12/74b2ee4c-outcomes-overview-1024x769.png)

*Devin Outcomes: Metrics, targets and remaining budgets.*

Cognition, in fact, says it has already been putting Outcomes to work internally. Yan assigned a Bot the goal of reducing the company’s cloud expenditure, giving it a budget of 450 Agent Compute Units (ACUs), the consumption-based units used to measure Devin’s work. Within a day, it had identified $7.8 million in potential annual savings on Cognition’s Datadog bill, uncovering unused metrics and redundant logging.

The idea, basically, is that Bots can make their own case for investment, estimating the cost of pursuing an improvement against the likely returns before asking for funding.

![Approving a budget for cloud cost optimization.](https://cdn.thenewstack.io/media/2026/12/3dd71960-gif1.gif)

*Allocating a budget to reduce cloud spending.*

Once approved, the Bot and every Devin session it initiates draw from the same budget. The Bot can use cheaper models for routine checks, reserving Devin’s Ultra mode for more demanding investigations. As funds run low, it prioritizes getting existing pull requests merged over starting new experiments. If it exhausts its budget, it pauses until an administrator approves additional spending or its recurring allowance resets at the start of the next billing cycle.

Teams running multiple Bots can view them collectively on an organizational chart, alongside their respective objectives, spending and progress against targets. This allows engineers to assess which objectives warrant further investment. They can also adjust objectives or request periodic progress reports through the Bot’s chat interface.

Beyond the Datadog example, Cognition says its own Bots have reduced median continuous integration (CI) build times from 13 minutes to four, increased the CI pass rate on its main branch from 80% to 96%, and cut Devin’s compute consumption per task by 28%.

![Tracking engineering metrics against assigned targets.](https://cdn.thenewstack.io/media/2026/12/e251dae2-gif2.gif)

*Tracking engineering metrics against assigned targets.*

Devin Outcomes is available on the [Max and Teams plans](https://devin.ai/pricing), with the feature currently in private beta for enterprise customers.

## Towards autonomous codebases

Yan expects AI agents to begin assuming responsibility for entire codebases in 2027, starting with internal tools and other less sensitive software. For engineers, Yan argues, this will entail breaking down even seemingly subjective aspects of their jobs, such as improving the user experience, into measurable components such as page load times, layout shifts, and the number of clicks required to complete an action.

“The key for those who will want to automate large amounts of work in the future will be to compile their qualitative goals into a system of quantifiable metrics,” Yan writes. “If you can do this, the ceiling becomes limitless.”

Those metrics could also inform how Cognition develops its future AI models. Yan acknowledges that today’s models struggle with higher-level planning and decision-making, attributing this in part to their training on relatively short tasks with readily verifiable results. Cognition is exploring how longer-term production metrics, such as uptime or profitability, could serve as reward signals during training.

“The metrics people set for their Devin Bots will inspire the metrics that future models will be trained to achieve,” Yan notes.

> “The key for those who will want to automate large amounts of work in the future will be to compile their qualitative goals into a system of quantifiable metrics.”

Other obstacles include giving agents access to organizational knowledge beyond the codebase, such as customer feedback and internal product discussions, without compromising enterprise access controls. And then there’s the thorny question of who reviews all the code these agents produce.

“Ultimately an autonomous agent is not very useful if a human still needs to review every line of code,” Yan writes.

Yan envisages agents demonstrating the correctness of their work through automated performance regression tests, video recordings and architecture diagrams, eventually developing their own verification mechanisms and earning permission to merge code independently.

For now, Cognition’s engineers still review the pull requests generated by Bots working on Outcomes. And as engineers delegate more responsibility to agents, they’ll need to consider whether improvements in individual metrics translate into meaningful improvements for the business as a whole.

“Not every metric is of the same importance — user retention is ultimately more important than any one latency metric — but that is fine because bots can track the ‘micro’ metrics for us,” Yan writes.

The post [“The age of outcome engineering”: Cognition gives Devin Bots KPIs and budgets](https://thenewstack.io/cognition-devin-outcomes-budgets/) appeared first on [The New Stack](https://thenewstack.io).