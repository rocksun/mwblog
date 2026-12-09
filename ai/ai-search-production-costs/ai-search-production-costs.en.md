**For an enterprise moving AI search from pilot to production, retrieval quality is only part of the decision.** While a standalone vector database may return good results quickly when a team tests it on a few thousand vectors, an IT director has to answer a critical question the pilot leaves open before rolling it out to customers: When the collection grows to millions or billions of vectors and customers expect the same response time on the busiest day of the week, will the application still be worth the cost to run?

## Where the costs show up in production

Consider an application that already has a keyword search service. Adding a vector database lets a customer find a catalog item even when the description they enter uses different words.

> Each time a product changes, both search services need the update.

The team now has two services to run alongside the catalog database. Each time a product changes, both search services need the update.

### Memory

Embeddings are lists of numbers that represent content. With millions of vectors, keeping them and the index used to search them in memory can get expensive. Teams can use quantization to store a smaller representation of each vector for search. They should test whether the smaller representation still finds the documents the application needs.

### Compute

Vector search uses compute to compare a query vector with candidate vectors in the index. During a pilot, a few users may run those searches one at a time. When many customers search at once, the team needs enough capacity to finish those comparisons within its response-time target.

### Storage

The catalog database still holds the product records. A keyword index may keep a copy of each description, while the vector database stores the embeddings and any text or metadata it needs for retrieval. To estimate the storage bill, teams can measure what each index actually holds and count the replicas they expect to run. If updates travel between regions or providers, there may also be a charge for moving the data.

### Cost per query

An IT manager can limit infrastructure spending by capping capacity, but users may see slower responses when traffic picks up. Paying for more capacity can keep queries moving during a spike. It can also raise the cost per query if that capacity sits idle the rest of the day.

> If the first search misses the information the user needs, the application may pay for another search and model call, or it may give the user an incomplete answer.

The search bill is only part of the cost of answering a question. An application may pay to turn the question into an embedding, then send the retrieved passages to a model that writes an answer. Longer passages use more input tokens. If the first search misses the information the user needs, the application may pay for another search and model call, or it may give the user an incomplete answer.

## How unified keyword and vector search can reduce overhead

You need a solution that serves as a [vector database](https://www.elastic.co/elasticsearch/vector-database) and supports keyword and hybrid search on the same platform, storing text, metadata, and embeddings in the same index.

Keyword and vector search can help with different parts of the same request. An exact part number calls for keyword matching. A description that uses different words from a product catalog can benefit from vector search. [Hybrid search](https://www.elastic.co/what-is/hybrid-search) combines results from both methods into a single ranked list.

Meet [Elasticsearch](https://www.elastic.co/elasticsearch). It can run both searches in a single request. One way it combines them is through [reciprocal rank fusion](https://www.elastic.co/docs/solutions/search/hybrid-search), which uses each document’s position in the separate lists to decide where it should appear in the combined results.

For teams running separate keyword and vector services, consolidating retrieval in Elasticsearch can remove a second search service and the work of keeping two search indexes aligned. Teams still need to bring source-data changes into the remaining index and generate or update embeddings. Total savings depend on the services replaced, the index configuration, and the workload.

## What to measure before production

Before moving a pilot into production, compare the search architectures using the same documents, query mix, and expected peak traffic. Include queries that require exact matches and queries that describe the same concept in different words.

> Set retrieval-quality and response-time targets before comparing costs.

Set retrieval-quality and response-time targets before comparing costs. Then measure memory, storage, compute, and the staff time needed to operate each setup. If the application passes search results to a model, track how much text it sends and how often it calls the model. Also test how quickly changes to source data become searchable.

For the setups that meet those targets, divide the cost of running each over the test period by the number of queries it served. Compare that figure alongside the time the team spends maintaining each setup. An IT director can then see what a second search service costs and whether it improves results enough to justify the expense.

***To take the next step, read*** [***”Five best practices for implementing a vector database for semantic search***](https://www.elastic.co/resources/search/ebook/5-best-practices-implementing-vector-database-semantic-search?utm_source=other-tns&utm_medium=publisher-direct&utm_campaign=tns-vdb-ebook-cee-gc&utm_id=701Vv00000bcFiIIAU)***,” by Elastic.***

[YOUTUBE.COM/THENEWSTACK

Tech moves fast, don't miss an episode. Subscribe to our YouTube
channel to stream all our podcasts, interviews, demos, and more.

SUBSCRIBE](https://youtube.com/thenewstack?sub_confirmation=1)

Group
Created with Sketch.

[![](https://cdn.thenewstack.io/media/2026/12/a471d40f-rmu_a0r0_400x400.png)

Dustin Coates is a product leader, author, and technologist specializing in artificial intelligence, search, and information retrieval. As a Principal Product Manager at Elastic, he focuses on advancing search relevance and intelligent search experiences. Previously, he held product management roles...

Read more from Dustin Coates](https://thenewstack.io/author/dustin-coates/)