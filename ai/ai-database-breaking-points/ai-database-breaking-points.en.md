**As more organizations roll out and rely on agentic workloads,** teams are seeing new demands across their cloud infrastructure. And databases are often a prime target — increased load, longer query times, and degraded performance.

So what should teams look for first before everything goes down? *The New Stack* recently spoke with [Tzach Livyatan](http://linkedin.com/in/tzach), VP of Product Strategy at [ScyllaDB](https://www.scylladb.com/), about where agentic processes are causing breaking points in databases.

Livyatan begins his answer by pointing out that “most failures have warning signs and incremental degradation that lead to a breaking point where infrastructure decisions need to be made.”

Over time, request volume goes up, potentially driving costs higher and increasing P99 latency  — the response time below which 99% of requests complete. Teams can find themselves needing to scale their DBs — and, as scaling adds to workloads and latency, further slowdowns.

## New sources of load

So, what’s driving increased database load in the new AI economy? From smallest to largest, here is what Livyatan sees across the ecosystem:

1. **Agent memory:** Many agents store their memory in low-latency databases. They query their memory as needed while processing commands. ScyllaDB can be used with Mem0 through its [Vector Search integration](https://www.scylladb.com/2026/07/07/agent-memory-at-monster-scale-with-mem0-and-scylladb-cloud/).
2. **Agent requests**: When you ask your agent a question,  it makes a series of calls to your databases. More complicated questions can require more calls. As more agents are deployed, query volume increases.
3. **Vibe-coded apps**: Development teams are increasing their throughput by using coding agents, meaning applications are being developed faster. With more and more applications coming online every day, the number of database calls increases dramatically.

Livyatan sees that third one — vibe-coded apps — as the largest driver of growth in database usage today. As more and more applications come online, more and more queries hit the database; P99 latency can go up as capacity gets stretched.

Consider an agent answering a customer question. It might retrieve relevant memories, look up account records, and save an intermediate result before deciding what to do next. A single user request can easily result in several database reads and writes. And if you run more agents simultaneously, the calls multiply.

The order of the agent calls also matters because when one lookup depends on another, the waiting time adds up. When an agent needs all the results from *all* parallel lookups, it still has to wait for the slowest response. That’s why a good average response time can still hide delays that hold up an entire task.

Other query types include text + semantic searches  — combining keyword and vector search, sometimes within a single database. LLM responses can still take seconds (depending on the model and workload), even as [real-time inference](https://developer.nvidia.com/tensorrt-llm) improves.

### **Feature store: online vs. offline**

A [feature store](https://docs.feast.dev/) manages the input data, or features, used to train ML models and make predictions. For example, [Tripadvisor](https://www.scylladb.com/2025/01/30/inside-tripadvisors-real-time-personalization-with-scylladb-aws/) holds your hotel preferences (foodie, adventurer, beach lover); [Medium](https://thenewstack.io/medium-scylladb-feature-store/) tracks the articles you read.

Livyatan describes two feature store usage patterns: online and offline. An online feature store is used to power inference on production sites: This data allows the AI models to provide the best possible suggestions to end users. To ensure fast responses, the database calls that serve features to the model must have extremely low latency. This is where a database like ScyllaDB comes in.

Offline stores are used for training new models. They often involve large, batched queries, so per-request latency is generally less critical than in online serving. IoT and self-driving car companies collect millions of rows of data, and retrain their models for better performance.

These workloads ask different things of storage: an online feature lookup might fetch a few values for one user, while a training job reads historical features across many users. Both need throughput, but online lookups have a much tighter response-time budget.

## Three breaking points

So, what actually breaks under AI load?  As Livyatan notes, it isn’t a sudden failure, but the three breaking points he sees the most are:

1. **Cost**: As agentic tooling increases DB queries, pay-per-request pricing can lead to massive database bills. DynamoDB charges users per request, and as [Yieldmo](https://developers.scylladb.com/stable/getting-started/dynamodb/users/yieldmo.html) faced rising costs and cross-cloud deployment challenges, they found savings by migrating to ScyllaDB.
2. **Tail latency:** As throughput starts to saturate the database, P99 latency can start to creep up, slowing agents and applications. “This is very hard to fix,” says Livyatan.
3. **Scaling under unpredictable load:** Planning is almost impossible: a new vibe-coded app or agentic product comes online and unexpectedly starts hammering the DB. An ad campaign goes viral. The DB starts to throttle, or teams begin performing dangerous scaling operations to keep everything going. Day-2 ops (scaling and backups) begin to eat into the team’s effort.

## Warning signs

As P99 starts climbing in step with your throughput, it’s time to start thinking about scaling. Are costs up because the database is overprovisioned? Or are the database charges per request? Is scaling causing slowdowns or downtime? Start by comparing request rates, P99 latency, timeouts, and retries over the same period.

Next, you can check whether the pressure is spread across the cluster or concentrated on one node or partition. A [hot partition](https://www.scylladb.com/2024/04/17/per-partition-query-rate-limiting/) — data receiving a disproportionate share of requests — can create a bottleneck even when other nodes have spare capacity. That points to a data-distribution problem that simply adding nodes may not solve.

## Why ScyllaDB holds up

Livyatan says that “AI tooling requires high throughput at low latency, and that’s what ScyllaDB does. Even today, it’s very hard to build a distributed database for real-time applications.” (ScyllaDB [development began in 2014](https://www.scylladb.com/company/the-scylla-story/).)

Livyatan adds: “ScyllaDB is a high-performance database designed for millions of queries at extremely low latencies.”

ScyllaDB’s [Workload Prioritization](https://docs.scylladb.com/manual/stable/features/workload-prioritization.html) lets teams assign relative resource shares to different workloads via service levels attached to database roles. An online feature lookup can receive a larger share than a background job reading training data would, and when the workloads are vying for the same resources, the latency-sensitive work will get more of the capacity.  But the situation doesn’t *create* extra capacity; it just controls how those competing workloads share the resources.

ScyllaDB’s [tablets](https://docs.scylladb.com/manual/stable/architecture/tablets.html) enable fast scaling by dividing tables into smaller units that can move independently between nodes. When a new node joins the cluster, existing nodes stream data to it, and the database rebalances tablets in the background.

Adding machines is only part of scaling; moving data onto them is what lets them share the work. ScyllaDB has demonstrated [scaling and rebalancing in minutes](https://www.scylladb.com/2026/05/27/scylladb-elastic-scaling-in-action-demo/), though the time depends on data volume, hardware, and workload—useful for planned load (the Super Bowl commercial) and for unexpected spikes. ScyllaDB [isolates background streaming](https://www.scylladb.com/2024/03/04/avi-kivity-and-dor-laor-chat/) from user queries to keep the database responsive while scaling.

If your AI workloads are growing, you need a real-time database for AI that can handle the strict latency demands and high loads that arise from AI tooling. Know your breaking point before a new app finds it.

***Learn how ScyllaDB can help you handle*** [***real-time AI demand***](https://www.scylladb.com/scale-real-time-ai/)***.***

[YOUTUBE.COM/THENEWSTACK

Tech moves fast, don't miss an episode. Subscribe to our YouTube
channel to stream all our podcasts, interviews, demos, and more.

SUBSCRIBE](https://youtube.com/thenewstack?sub_confirmation=1)

Group
Created with Sketch.

[![](https://cdn.thenewstack.io/media/2024/11/1c01c260-doug-sillars.jpg)

Doug is a lifelong learner and educator, having focused his career on improving developer knowledge and experiences.  A Google Developer Expert for the web, O’Reilly author, international keynote speaker, and a prolific blogger, he relishes in simplifying the complex. When...

Read more from Doug Sillars](https://thenewstack.io/author/doug-sillars/)