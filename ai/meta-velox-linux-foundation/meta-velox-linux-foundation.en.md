A slew of technology companies are throwing their weight behind a new foundation that aims to create a vendor-neutral home for a popular open-source project designed to help developers build faster and more efficient data management systems.

[Velox](https://velox-lib.io/), as the project is called, is the handiwork of Meta, which developed the execution engine internally to improve the performance and interoperability of its data management systems before [open-sourcing it in 2022](https://engineering.fb.com/2023/03/09/open-source/velox-open-source-execution-engine/).

Now, Meta has [handed the project over](https://engineering.fb.com/2026/12/07/open-source/meta-is-contributing-velox-to-the-linux-foundation/) to the Linux Foundation, which [plans to establish a standalone Velox Foundation](https://www.linuxfoundation.org/press/linux-foundation-announces-intent-to-launch-velox-foundation) backed by Microsoft, Google, Nvidia, Uber, and IBM, among others. [Pedro Pedreira](https://www.linkedin.com/in/pedro-pedreira/), software lead at Meta who heads up the Velox project, took to LinkedIn on Monday to reflect on how the project’s success ultimately led to this moment.

“The best outcome for an open-source project is when it outgrows the company that created it,” Pedreira [writes](https://www.linkedin.com/feed/update/urn:li:activity:7535849497743085568/). “Today, Velox reached that moment.”

> “The best outcome for an open-source project is when it outgrows the company that created it.”

Central to Velox is the notion that different data management systems can share the same underlying processing components, allowing developers to adapt their systems to emerging computational demands without having to rebuild the same technology. And that’s why Pedreira believes the project stands to benefit from a broader pool of engineering expertise.

“In an AI era that demands modular, rapidly evolving data systems, giving Velox a neutral home ensures the community can drive shared innovation for decades to come,” Pedreira adds.

## AI agents change query demands

Written in C++, Velox is essentially a library of components that developers can incorporate into existing data systems to handle computationally intensive operations such as filtering, joining, sorting, and aggregating data. By processing data in batches, and exploiting modern processor architectures, Velox promises to improve query performance while reducing the amount of computing resources required.

One reason for bringing Velox under independent governance now is the proliferation of AI agents, which can autonomously interrogate enterprise data and issue multiple queries in pursuit of a single task. This has implications for both the performance, and operating costs, of the underlying data infrastructure.

[Mike Dolan](https://www.linkedin.com/in/michaelkdolan/), senior vice president of legal and strategic programs at the Linux Foundation, says that agentic workloads “look very different from human-driven analytics,” insofar as agents generate considerably more queries, often simultaneously, as they explore both structured and unstructured data. Dolan sees an advantage in having the companies confronting these technical challenges tackle them collectively.

“That puts a premium on engines that can scale elastically, keep per-query cost and latency low, and adopt new hardware acceleration and data formats without forcing teams to rewrite pipelines,” Dolan tells *The New Stack*. “Open source has no defined end state, and that is a strength in our opinion.”

## Finding common ground

The companies supporting the new foundation already have considerable commercial interests in Velox. Nvidia’s involvement includes [Velox-cuDF](https://github.com/velox-foundation/velox/blob/main/velox/experimental/cudf/README.md), a module that enables Velox users to [offload data processing tasks to GPUs](https://velox-lib.io/blog/extending-velox-with-cudf/). Elsewhere, Google uses the technology in its [Lightning Engine for Spark](https://cloud.google.com/blog/products/data-analytics/introducing-lightning-engine-for-apache-spark), while Microsoft incorporates it into the native execution engine in [Microsoft Fabric](https://thenewstack.io/microsoft-fabric-agent-context/).

As *The New Stack* [reported back in September](https://thenewstack.io/microsoft-fabric-agent-context/), Microsoft is increasingly positioning Fabric as the data underpinning enterprise AI agents, giving them access to everything from historical business metrics to live operational data.

In a statement accompanying the Velox Foundation announcement, [Arun Ulag](https://www.linkedin.com/in/arunulag/), Microsoft’s executive vice president for Azure Data, alluded to the merits of pooling engineering resources around technology that serves a common purpose across the industry.

> “Open source works best when the hardest problems are solved once and shared by everyone. Velox does that for data processing.”

“Open source works best when the hardest problems are solved once and shared by everyone,” Ulag notes. “Velox does that for data processing.”

For companies building commercial products on Velox, there is also the question of protecting their long-term engineering investments.

“While most of Velox’s component maintainers already work outside of Meta, the Linux Foundation’s neutral governance will ensure that technical strategy and architectural decisions happen entirely in the open,” Dolan says. “That neutrality provides the long-term assurance that the project will never be made proprietary, which is the final catalyst needed to enable deeper, broader engineering investments across the entire industry.”

Of course, the foundation will also have to accommodate the priorities of companies that compete with one another across cloud computing, data analytics, and AI infrastructure. Dolan argues that the different technical problems these companies encounter in their own businesses could ultimately benefit everyone using Velox.

> “Commercial interests can be a catalyst of open source innovation.”

“Commercial interests can be a catalyst of open source innovation,” Dolan says. “Each organization has distinct production demands that shape their development priorities. However, that variation can help broaden the project’s scope and accelerate shared advancements. At the same time, neutral governance ensures the technical roadmap stays community-driven rather than skewed toward any single vendor.”

While the Linux Foundation has already accepted Meta’s contribution of Velox, it has yet to specify a timeline for setting up the [Velox Foundation](https://github.com/velox-foundation/), which will also house other projects from the wider Velox ecosystem over time.

[Data Engineer Roadmap
Step by step guide to becoming a Data Engineer in 2026

Introduction
Learn the Basics
Data Generation
Data Storage
Relational Databases
NoSQL Databsases
Data Warehousing
Data Warehousing Architectures
Data Ingestion
Infrastructure as Code - IaC](https://roadmap.sh/data-engineer?utm_source=the+new+stack&utm_medium=referral&utm_campaign=roadmap-card&utm_content=meta-velox-linux-foundation)

[YOUTUBE.COM/THENEWSTACK

Tech moves fast, don't miss an episode. Subscribe to our YouTube
channel to stream all our podcasts, interviews, demos, and more.

SUBSCRIBE](https://youtube.com/thenewstack?sub_confirmation=1)

Group
Created with Sketch.

[![](https://thenewstack.io/wp-content/uploads/2026/02/bd93adde-cropped-9c2ecfc5-a-600x600.jpg)

Paul is an experienced technology journalist covering some of the biggest stories from Europe and beyond, most recently at TechCrunch where he covered startups, enterprise, Big Tech, infrastructure, open source, AI, regulation, and more. Based in London, these days Paul...

Read more from Paul Sawers](https://thenewstack.io/author/paul-sawers/)