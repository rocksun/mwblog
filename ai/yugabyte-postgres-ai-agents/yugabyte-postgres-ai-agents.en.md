![pattern of empty containers](https://cdn.thenewstack.io/media/2026/10/891fb9c6-resource-database-kpe8qijxbjc-unsplash-1-1024x576.jpg)

**Nobody builds a weekend AI project** expecting to spend the following year migrating its database. But if that project turns out to be particularly useful, that’s a very real possibility.

Imagine a developer building an AI agent to help their company’s customer support team. It starts out as a relatively modest undertaking: a small Postgres database, a handful of integrations, and an agent that can answer some of the more repetitive customer queries.

The customer support team finds the agent useful enough to put it to work, and developers elsewhere in the company start building their own versions. Soon, the engineering team has hundreds of agents to support, some of which are now handling day-to-day business operations.

The problem is that the database that made the experiment so easy to get off the ground isn’t necessarily the one the company wants underpinning its operations.

This is a familiar headache for developers. You start with something inexpensive and easy to provision, graduate to a more robust managed database when the application goes into production, and potentially move again when the business demands greater resilience or global scale.

AI-assisted development could compress that entire journey into a much shorter timeframe.

Yugabyte is addressing this by bringing together its serverless Postgres offering, YugabyteDB AMP; its distributed SQL database, YugabyteDB; and its agentic context engine, Meko, on a common foundation.

The idea is that a project’s success shouldn’t be rewarded with a replatforming exercise.

## **The economics of experimentation**

One interesting thing about agentic workloads is how little some of them actually do.

An agent might spend several minutes working through a task before sitting idle for hours. Others might be spun up for a particular experiment and never used again. Provisioning dedicated database capacity for every one of them could get expensive remarkably quickly.

[YugabyteDB AMP](https://www.yugabyte.com/amp/) was designed with those usage patterns in mind. It separates compute from storage, allowing isolated PostgreSQL databases to be provisioned in seconds and their compute resources to scale to zero when they’re not needed.

An AMP database can start with just 0.1 vCPU, and developers don’t necessarily have to provision it themselves: coding agents can do so via the Model Context Protocol (MCP) or an API. Yugabyte announced a [free tier](https://cloud.yugabyte.com/signup) at its [Distributed SQL Summit](https://info.yugabyte.com/distributed-sql-summit-salt-lake-city-2026-on-demand), allowing developers to try AMP without pressure.

The developer might also want the agent to retain information from one testing session to the next. Yugabyte recently released an open source version of [Meko](https://mekodata.ai/) under the Apache 2.0 license for precisely this sort of use case. It can run locally on a developer’s laptop, storing what the agent learns during testing so that information is available the next time the developer fires it up.

At this stage, the developer doesn’t need to know whether their agent will ever make it beyond their laptop. Nor should they have to design their database architecture around that eventuality.

## **When one agent becomes hundreds**

Getting an agent up and running is one thing; rolling it out across an entire organization presents a different set of engineering challenges.

The customer support team, for instance, might need separate deployments for each market in which the company operates. Other departments could be developing agents that work with entirely different datasets, with their own security and infrastructure requirements.

The database scaling problem here isn’t necessarily that any one database has become particularly large. It’s that there are suddenly a lot of them.

YugabyteDB AMP allows hundreds of isolated Postgres databases to run on shared infrastructure. Rather than provisioning capacity for each database individually, platform teams can organize them into pools with their own resource quotas and management policies.

If one of the databases is running a particularly CPU-intensive query, platform teams can cap its resource usage to protect other workloads in the pool. AMP also uses zero-copy thin cloning for database branching, saving developers from having to make a separate copy of the data whenever they want to test something.

And, as [*The New Stack* has previously explored](https://thenewstack.io/yugabytedb-agentic-postgres-scaling/), Yugabyte has built its own agents to handle much of the operational work associated with running these database fleets, from provisioning and migration to performance tuning.

As more agents are deployed across the company, keeping what they’ve learned confined to individual instances becomes increasingly impractical.

While the open source version of Meko can run on a developer’s laptop, Meko Cloud allows teams to share knowledge across their agents. Yugabyte uses Meko to underpin its own database management agents, too, recording not only the actions they take but also the reasoning behind them.

That becomes particularly important when the databases they operate on are no longer feeding disposable experiments.

## **When downtime starts costing money**

Fast-forward a few months, and the company is relying on its customer support agents to handle inquiries around the clock, interact with other business systems, and process transactions across multiple markets. Taking those agents offline would now mean disrupting day-to-day operations.

The engineering team might now have to contend with data residency laws in several countries, a much higher volume of writes, and the prospect of a cloud region going down during peak business hours. None of these were likely to have been priorities when the developer first built the agent.

Traditionally, this is where an engineering team might evaluate an entirely different database architecture.

What’s interesting about AMP is that its underlying storage layer is already distributed. Applications connect to what looks like a single Postgres database, while YugabyteDB handles replication and distribution underneath.

The point at which a single writer can no longer handle the workload would ordinarily be a headache for the engineering team. Yugabyte says that AMP users can move to the distributed, multi-writer version of YugabyteDB without touching their application code or migrating their data, since the underlying database engine is the same.

A company doesn’t necessarily have to outgrow its database to find itself shopping for a new one. An acquisition might leave the engineering team managing infrastructure across two cloud providers, for example, while overseas expansion could require customer data to be stored locally.

## **You don’t know which agents will matter**

Much of the difficulty in architecting for agentic AI today is that nobody really knows which of their experiments will stick.

Most won’t become mission-critical. Some will prove useful for a particular task and little else. A few might end up doing work that an organization can’t afford to interrupt.

With AMP, Meko, and YugabyteDB, Yugabyte is looking to give developers a relatively inexpensive starting point without limiting what they can do with an application later on or requiring a migration due to downstream performance or capacity constraints.

After all, much of the appeal of AI-assisted development is how quickly developers can get an idea off the ground. It would be a shame if getting that same application into production caused months of database engineering work.

The post [From AI experiment to enterprise infrastructure: Rethinking the database](https://thenewstack.io/yugabyte-postgres-ai-agents/) appeared first on [The New Stack](https://thenewstack.io).