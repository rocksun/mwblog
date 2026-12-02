![In this episode of The New Stack Podcast, recorded at KubeCon + CloudNativeCon 2026 in Salt Lake City, Frederic Lardinois speaks with Robert Hodges, senior vice president of real-time analytics at EDB, and Todd Hodges, chief architect at EDB, about the company’s recent acquisition of Altinity and its vision for unifying PostgreSQL and ClickHouse capabilities.](https://cdn.thenewstack.io/media/2026/11/d8d1a221-thumbnail-21-copy-1024x576.png)

**An AI agent can help a developer build a dashboard in an afternoon.** The database behind it still has to answer the query, enforce access rules, and be there tomorrow. That’s the kind of boring task developers can get behind, especially when they’re on call.

[Robert Hodges](https://www.linkedin.com/in/berkeleybob2105/), former CEO of [Altinity](https://altinity.com/) and now [Enterprise Database’s (EDB)](https://www.enterprisedb.com/) senior vice president for real-time analytics, spoke with *The New Stack’s* Frederic Lardinois at the recent [KubeCon + CloudNativeCon](https://events.linuxfoundation.org/kubecon-cloudnativecon-north-america/) in Salt Lake City. EDB architect [Todd Willey](https://www.linkedin.com/in/toddwilley/) joined him. EDB’s acquisition of Altinity had closed eight days earlier in November, putting a longtime [Postgres](https://www.enterprisedb.com/products/pgdownload.do) company and a specialist in [ClickHouse](https://clickhouse.com/) support and cloud services under the same roof.

VIDEO

The pairing lets developers think about two familiar jobs together. Postgres can handle the transactions that keep an application running. ClickHouse can answer analytical questions across large volumes of data, including the events that the application generates.

> “Boring for them (agents), fun for us.”

As agents begin to query those systems directly, Willey and Hodges see an opportunity to govern access across both while letting each engine do the work it’s suited for.

“Boring for them (agents), fun for us,” Hodges told TNS about the common procedure of building and maintaining a dashboard.

## Two database engines, one familiar platform

For Willey, the attraction of running Postgres on Kubernetes starts with the time between having an idea and having a database to try it on.

“I’m creating databases kind of as needed without a lot of pre-planning upfront,” Willey said.

[CloudNativePG](https://cloudnative-pg.io/), the Kubernetes operator for Postgres, lets teams offer that capability as a service so every application developer doesn’t have to figure out how to operate a database.

In our interview, Willey discusses the project’s move to CNCF incubation and [EDB’s announcement of Klio](https://www.hpcwire.com/bigdatawire/this-just-in/edb-introduces-klio-backup-and-recovery-for-postgres-on-kubernetes/), an open-source backup tool designed to bring a near-zero recovery point objective to the operator. The goal is to minimize how much recent data a team might lose when it has to restore a database.

Hodges tells a parallel story: Altinity began building its open-source ClickHouse operator in 2019 after a financial services customer asked for Kubernetes support. Altinity later used the operator in its own cloud. For developers and platform teams, that shared Kubernetes approach becomes quite important when a workload moves between clouds — or when sensitive data must stay inside a customer’s network.

## The work behind a predictable upgrade

A database that agents can reach is only as useful as the controls around it. Willey also speaks on the importance of bringing multiple engines and access methods under common governance, so teams can tell where data came from, who is allowed to use it, and why.

Hodges sees an upside for users who can ask an agent to query source data and build a dashboard without first becoming SQL specialists. Someone still has to decide which data that agent can see.

The duo also get into the less glamorous work of delivering security fixes. For enterprise teams, a fast patch release is only one part of the job. They *also* need to know how to roll out the update safely and how to roll it back if something breaks. Hodges says Altinity spent years investing in the build system it leaned on when vulnerability reports surged.

> “To move fast takes a really, really long time.”

“To move fast takes a really, really long time,” Hodges said, with that irony not lost on him.

**Watch the full interview** on [*The New Stack’s* YouTube channel](https://www.youtube.com/@TheNewStack) to hear how Altinity learned to run ClickHouse on Kubernetes, what Willey and Hodges want to bring together across the two database ecosystems, and why the rise of agent-built applications makes predictable database operations more valuable.

The post [What EDB and Altinity want to make boring about AI databases](https://thenewstack.io/edb-altinity-postgres-clickhouse-kubecon/) appeared first on [The New Stack](https://thenewstack.io).