![Abstract 3D eye made of scattered triangular shards in brown, red, and black, evoking AI agent search](https://cdn.thenewstack.io/media/2026/12/20e3334f-3d-render-1qvgo3_mrom-unsplash-1024x576.jpg)

**For most of search’s history, one question meant one query.** A person typed something, scanned the top ten results, and either clicked or tried again. We built, priced, and benchmarked search engines around that unit.

Agents don’t work that way. An agent can search, inspect the results, reformulate its query, and search again before returning a single answer. It often doesn’t even wait for one search to come back before starting the next. It fires several phrasings of the same question in parallel and keeps whichever lands best. Each search consumes resources, and a poor result triggers another round. So the infrastructure question has changed. It’s no longer “how fast is a query?” It’s how much retrieval a successful answer requires, how long it takes, and what the whole process costs.

> The number I’ve started asking teams for is cost per successful retrieval. … Almost nobody tracks it.

The number I’ve started asking teams for is **cost per successful retrieval**. You add up everything spent getting the agent to the evidence it needed: engine queries, the model turns and tokens burned on bad results, wall-clock time, and the infrastructure that keeps the data searchable. Then you divide by how many times the agent actually found that evidence. Almost nobody tracks it. Most teams still benchmark their search layer one query at a time, the way we always have.

## Where I’m coming from

I’ve spent about two decades inside search and big data systems, most of it consulting on Lucene-based search engines (Solr, Elasticsearch and OpenSearch) through [BigData Boutique](https://bigdataboutique.com). I’ve sized heaps, chased garbage collection pauses at 3 a.m., rebalanced shards, and argued with procurement about why a cluster that sits idle most of the night still needs all its nodes.

None of this is a complaint about those tools. They were designed for a specific workload, and they serve it extremely well. A person types a query and reads the results. Traffic follows business hours. You provision a cluster for peak and keep it running, because a person waiting on a search box won’t tolerate a cold start. For plenty of systems, that’s still the right design, and I still recommend it.

Agents broke the economic assumptions underneath it.

## One question, followed through

A support agent asked a single question: why did this customer’s webhook deliveries start failing after Tuesday’s deploy?

The agent doesn’t know yet how the answer is phrased in the data, so it hedges. Its first move is a burst of three hybrid queries sent at the same time, all scoped to the customer’s tenant and the past week. Each one pairs keywords with a plain-language description that gets embedded for the vector side:

* “webhook failures”, paired with “customer stopped receiving event notifications”.
* “webhook timeout 5xx”, paired with “outgoing delivery requests timing out”.
* “webhook” in the deploy notes, paired with “changes to event delivery”.

The keyword half of the first two queries matches almost nothing, because the customer’s tickets never use the word “webhook”. The vector half carries them instead, surfacing tickets about missing notifications, one of which quotes an error code. Because keyword and vector went out in the same request, there was no separate round to discover that. The deploy-notes query finds the change, but not what it touched.

Then a second burst. Another hybrid query pairs the exact error code with the symptom description. Alongside it, a graph query starts from the deploy and walks out two hops, to the services it changed and the incidents linked to those services. The graph result connects the deploy to a config change on the delivery service, and the hybrid result confirms that the timing matches. The agent reads two documents in full and answers.

> That’s not waste. It’s how agents cope with uncertainty, and the search layer has to be cheap enough to make it affordable.

That’s one question, two rounds, and five searches. Two things stand out in traces like this. First, the search engine’s share of wall-clock time is small next to the model’s. Parallel searches overlap, but the model still has to read every result. Second, most of the first round existed only because the agent didn’t know which phrasing would work. That’s not waste. It’s how agents cope with uncertainty, and the search layer has to be cheap enough to make it affordable.

This isn’t a fringe pattern. Anthropic’s [write-up of its multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system) describes a lead agent running three to five subagents in parallel, each making several tool calls at once. Anthropic had to write effort budgets into the prompts (“Simple fact-finding requires just 1 agent with 3-10 tool calls”) because early versions spawned 50 subagents for simple queries and kept searching after they already had enough. It reports that agents use about four times the tokens of a chat interaction, and multi-agent systems about 15 times.

## The three line items

When you break a question’s retrieval bill into parts, three line items show up:

1. **Work per query.** CPU, memory, and I/O for a single search. This is what most benchmarks measure.
2. **Queries per answered question.** Parallel phrasings, follow-ups, and retries. Relevance decides how many rounds it takes. Query flexibility decides how many requests each round needs. If keyword and vector can’t go out together in one hybrid query, every phrasing costs two.
3. **The number of places the data lives.** Agents rarely search one big shared index. They search one customer’s tickets, one user’s memory, one project’s documents. That means thousands of small, separately permissioned silos, most of them quiet most of the time.

The problem with legacy search tools isn’t that the first line item is too high. They’re built and priced on the assumption that the second is one, because a human reads the results and stops, and that the third is small, because you run a few big indexes on an always-on cluster. With agents, neither holds.

## What these economics ask of an engine

If the goal is a lower cost per successful retrieval, a few design choices follow.

**Don’t score what can’t win.** An agent asking for the top 10 out of a million matches doesn’t need a million scores. MaxScore with block-level upper bounds skips documents that provably can’t enter the top k while keeping the exact ranking. On the vector side, scoring compact quantized codes first (for example, RaBitQ inside IVF lists) and rescoring only the promising candidates against full vectors cuts the bytes touched per query. When every question fans out into a burst of searches, those savings multiply.

**Make hybrid one request.** Agents switch constantly between exact identifiers like error codes, SKUs, and function names, where BM25 wins, and fuzzy intent, where vectors win. If those live in two systems, every search fans out twice, and someone has to merge scores on different scales. Running both against one index and fusing them with reciprocal rank fusion avoids the scale problem, since it uses only ranks. Filters also need to apply *inside* the vector search, not after it, or a tenant filter can quietly leave you with three results instead of ten. One caveat: fusion weights aren’t learned for you. You tune them against a few dozen judged queries.

**Let agents follow relationships.** Some questions can’t be answered by text similarity, because the answer lives in how things connect: this deploy changed that service, which owns this incident. That’s why graph retrieval, often called GraphRAG, keeps showing up in agent stacks. Methods like HippoRAG seed a graph from a search hit and spread outward with personalized PageRank to pull in multi-hop evidence. The economic catch is where the graph lives. If it’s in a separate graph database, every graph step is another system, another round trip, and another copy of the data to keep in sync and permissioned. When the graph is stored next to the text and vectors it describes, a walk can start from a vector hit and apply the same tenant filters in one request.

**Plan for billions of vectors not fitting in RAM.** Agent memory and per-tenant corpora push vector counts up quickly. WarpSearch’s own [memory math](https://warpsearch.io/blog/the-next-generation-of-vector-search-wont-fit-in-ram) puts a billion 768-dimension float32 vectors in an uncompressed HNSW index at about 3.3 TB. One-bit codes for the same vectors take 96 GB, though that excludes centroids, metadata, and the full vectors you keep for rescoring.

Keeping 3.3 TB permanently hot is a standing bill whether or not anyone asks a question. The alternative is to prune before reading (by tenant, time range, and segment summaries), select a few clusters, score compact codes, and fetch full vectors only for candidates. Judge that trade-off on recall at a fixed target, measured both cold and warm.

**Make a quiet tenant cost almost nothing.** This is the line item I’ve seen hurt the most in consulting work. Every multi-tenant search deployment eventually hits the same fork. Give each tenant its own index, and you get clean isolation and easy deletes, but every small index carries fixed overhead in shards, heap, and cluster state.

> A few thousand tenants later, the cluster spends its effort managing itself.

A few thousand tenants later, the cluster spends its effort managing itself. Put everyone in a shared index, routed and filtered by tenant, and the overhead goes away. But noisy neighbors, relevance statistics skewed by other tenants’ data, and painful per-tenant deletes and reindexes take its place. Neither option was designed for ten thousand small corpora that each wake up a few times a day when an agent needs them. A cloud-native engine can change the math. If each tenant’s data is its own collection in object storage, with no compute attached while it’s idle, a quiet tenant costs only storage.

**Get close to the CPU.** This one invites a language war, so I’ll be careful. The JVM was a sensible trade for a generation of infrastructure. It offers a managed runtime, great tooling and a huge ecosystem, and it produces excellent machine code. Lucene already uses SIMD for vector math. Language alone doesn’t make anything faster. What C++ gives you is *control*: memory layout, allocation, buffer reuse, deciding when memory is reclaimed, and specializing a hot loop for the data it actually sees, then reading the machine code it produced. That control comes with responsibility for memory safety and debugging. The language makes certain choices possible. Profiling tells you which ones are worth making.

**Be cloud-native from the first line, not retrofitted.** Most search engines I’ve operated were designed around always-on nodes with local disks. Cloud-native means object storage holds the data, local disk acts as a cache, and serving compute is released when a collection goes quiet. Nobody sizes nodes, shards, or replicas. This is what makes the multi-tenant math work. It isn’t free: object storage adds request latency, and waking a cold collection takes time. Keeping a latency-sensitive collection warm is a legitimate choice, but its cost belongs in the comparison.

There’s also a newer reason this work is happening now. I argued in [Forbes](https://www.forbes.com/councils/forbestechcouncil/2026/11/20/the-next-software-revolution-after-ai-is-efficiency/) that AI makes efficiency work cheaper to pursue. Trying three implementations of a posting-list decoder used to take days of engineering. With AI-assisted experimentation, it can take hours. But be careful with the claims that follow. More experiments don’t automatically mean higher throughput, and higher throughput doesn’t automatically mean a lower bill. Each link has to be measured on its own.

## How we approached it with WarpSearch

We designed [WarpSearch](https://warpsearch.io/) around those three line items.

For work per query, the search core is C++. Lexical scoring prunes with MaxScore, and vector search uses IVF over RaBitQ codes by default, with exact rescoring.

For queries per question, keyword, vector, [hybrid](https://warpsearch.io/docs/hybrid-search), and [graph search](https://warpsearch.io/docs/graph) all run against the same collection. Hybrid queries are fused with RRF or weighted linear fusion. Graph queries can expand up to three hops with personalized PageRank, find paths, or take a read-only subset of Cipher. Seeds can come from a vector search, and tenant and permission filters apply to every node the walk reaches. Keyword, vector, and hybrid queries cost the same, so an agent’s choice of query type isn’t also a pricing decision.

For the number of places data lives, every collection is isolated and sits in object storage. A collection unloads after 15 minutes without requests and reloads in seconds on the next one, and an idle collection is billed only for its storage. At $0.08 per GB-month, a thousand quiet tenants with 100 MB each cost about $8 a month to keep searchable.

WarpSearch also speaks the Elasticsearch and OpenSearch APIs, though scoring and some features differ. It doesn’t host embedding or reranking models, and advanced graph search requires paid access.

On the engine itself, our [published benchmarks](https://warpsearch.io/benchmarks/), using server-side timings on a warm cache, show:

* BM25 over 1M MS MARCO passages: 4.4 ms p50.
* 1M × 768 vectors: recall 0.88 at 11 ms p99, or 0.96 at 17 ms with a wider probe.
* 10M × 1024 vectors: 9 ms p50 and 10 ms p99 at 8 queries a second.

Those cover only the first line item. By the argument of this article, they aren’t enough on their own. End-to-end latency per question, success rate, and searches per question are separate quantities, and they depend as much on your agent and data as on the engine. That’s why I’d rather hand you a method than a headline number. More on the engine internals is on the [WarpSearch blog](https://warpsearch.io/blog/), including [why we think AI-ready search starts with engine efficiency](https://warpsearch.io/blog/ai-ready-search-starts-with-a-more-efficient-engine).

The post [One question, many searches. It’s the economics of agentic retrieval.](https://thenewstack.io/ai-agent-search-economics/) appeared first on [The New Stack](https://thenewstack.io).