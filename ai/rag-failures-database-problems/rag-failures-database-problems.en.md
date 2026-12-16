![Distorted monochrome halftone graphic with fractured vertical stripes, representing stale or deleted records lingering in AI retrieval pipelines.](https://cdn.thenewstack.io/media/2026/12/cec485a5-yianni-mathioudakis-fgn2hohvtsa-unsplash-1024x640.jpg)

When a RAG assistant gives a [confident, wrong answer](https://thenewstack.io/rag-retrieval-scaling-architecture/), the first instinct is to blame the model. Teams swap in a bigger one, rewrite the prompt, or try a new embedding model. Sometimes that helps. More often, the answer was wrong because the system retrieved the wrong evidence, and it retrieved the wrong evidence because the underlying data was stale, out of sync, or visible to the wrong person.

I’ve spent 16 years running production databases, first as an Oracle DBA and later helping enterprises move mission-critical workloads to the cloud and to distributed SQL. When I look at a RAG pipeline, I see something very familiar. RAG takes a source of truth and produces a pile of derived copies: chunks, embeddings, metadata, summaries, and cached answers. Every database engineer knows what happens when derived copies drift from their source. We just stopped calling it a database problem because the copies live in a vector index.

> “Most retrieval-augmented generation failures in production are not model failures. They are the oldest problems in data engineering: freshness, deletes, permissions, and consistency.”

The security community has noticed too. The 2025 OWASP Top 10 for LLM Applications added a new category, LLM08: [Vector and Embedding Weaknesses](https://thenewstack.io/enterprise-rag-permission-assembly/), which covers unauthorized access and data leakage through embedding stores. That’s a database risk showing up on an AI list.

Here are the five failures I see most often, the database concept each one maps to, and what to do about it.

## Failure 1: Stale answers are replication lag

A policy document changes on Monday. The source system has the new version right away. The vector index still holds last quarter’s chunks because the re-embedding job runs weekly, failed silently on Tuesday, or only picks up new files and never updated ones. The assistant cites the old policy in the same fluent tone it uses for everything else, and nobody notices until a customer does.

Treat the vector index exactly like a read replica, because that’s what it is. A replica with unknown lag is a replica you can’t trust. So measure it, bound it, and alert on it.

1. Capture changes at the source with [change data capture](https://thenewstack.io/spark-4-2-ai-workloads/) (CDC) instead of a nightly crawl, so updates flow in within seconds or minutes.
2. Store the source row’s ID and last-modified timestamp next to every embedding.
3. Track “index lag” as a real metric: the gap between the newest change in the source and the newest change reflected in the index. Put it on a dashboard and page someone when it crosses your limit.
4. At query time, drop any chunk whose stored version is older than the current source version.

None of this is new. It’s how we’ve run replicas for decades. The only new part is remembering that an embedding is a replica too.

## Failure 2: Deleted data that keeps answering is broken referential integrity

A customer exercises their right to be forgotten, or legal deletes a document under a retention policy. The row disappears from the source database. Its embeddings don’t. They are still in the index, still semantically relevant and still ranking well. Your assistant is now quoting content that, legally, should no longer exist.

In a relational database, we would never let a child row outlive its parent. We’d use a foreign key with a cascading delete. Chunks need the same rule. Every chunk carries the primary key of the record it came from, and deleting the source must remove its chunks from the index within a defined time, the same way you’d define an SLA for any other downstream copy.

> “Most teams only test for what should come back. The expensive bugs live in what shouldn’t.”

Then test it. A good retrieval test suite includes forbidden evidence: queries whose correct answer is “nothing,” because the only matching documents were deleted or restricted. If those queries ever return a result, your delete pipeline is broken. Most teams only test for what should come back. The expensive bugs live in what shouldn’t.

## Failure 3: The permission leak is an authorization problem

The most serious RAG incident I hear about [isn’t a hallucination](https://thenewstack.io/rag-pipeline-hybrid-search/). It’s an assistant that retrieved a document the user was never allowed to see, because access control lived in the application UI and the retrieval layer knew nothing about it. An HR policy draft, a board deck, another customer’s ticket. The model didn’t make anything up. It faithfully summarized something it should never have been handed.

Databases solved this long ago, and the fix is to push authorization down into the query. Store access labels (tenant, department, clearance) with each chunk, and apply them in the same query that does the similarity search, using the identity of the person asking. If your database supports row-level security, use it so the engine enforces the rule rather than relying on every developer to remember to add a filter.

> “The model didn’t make anything up. It faithfully summarized something it should never have been handed.”

There’s a subtle trap here. Many vector indexes find the nearest neighbors first and apply filters afterward. If a user can see only 10% of the corpus, filtering the top 40 results may leave you with four, or none. The model then gets two weak chunks and fills the gaps with guesses. The pgvector docs describe exactly this “overfiltering” problem, and version 0.8.0 added iterative index scans that keep searching until enough rows pass the filter. Whatever engine you use, check how it handles filtered search, because that’s where recall and security meet.

```

-- Permission-aware retrieval in PostgreSQL with pgvector
SET hnsw.iterative_scan = relaxed_order;


SELECT chunk_id, content
FROM doc_chunks
WHERE tenant_id = $1
  AND access_level &lt;= $2
  AND is_current
ORDER BY embedding &lt;=> $3
LIMIT 8;

```

## Failure 4: Two systems with no transaction is a consistency problem

Many RAG stacks keep business data in one database and vectors in another. Every update becomes a write to two systems with no transaction across them. The source write succeeds, the index write times out, and now the two disagree with nothing in place to notice, let alone fix it. This is the classic dual-write problem, and it doesn’t go away just because one system stores vectors.

You have three honest options:

1. Keep vectors in the same database as the source data, so a single transaction covers both. This is the simplest option and often good enough at moderate scale.
2. Use the transactional outbox pattern. Write the business change and an “index this” event to an outbox table in the same transaction, then let a relay or a CDC tool such as Debezium apply the event to the vector store. The event exists only if the business write committed, and it can always be replayed.
3. Accept eventual consistency on purpose. Measure the gap, and run a reconciliation job that compares source and index on a schedule and repairs differences.

The option that doesn’t work is pretending two independent API calls are atomic. Pick a consistency model deliberately, write it down, and make it visible on a dashboard.

## Failure 5: The index nobody can rebuild is an untested backup

Embedding models get upgraded, and when they do, old and new vectors live in different spaces. Comparing a vector from one model with a vector from another produces a mathematically valid but semantically meaningless similarity score. Mix them in one index and retrieval quality quietly decays. Teams that can’t rebuild their index from source in a known amount of time end up stuck on an old model, or worse, unable to recover from a corrupted index.

This is a backup-and-restore problem. Treat the index as disposable and rebuildable, never as the system of record.

1. Record which model and version produced every vector, and refuse to mix versions in one index.
2. Keep the original chunk text next to the vector so you can re-embed without re-parsing every source document.
3. Migrate the way you’d migrate a database: build the new index alongside the old one, run your retrieval tests against both, then switch traffic and keep the old index for rollback.
4. Time a full rebuild regularly. A rebuild you’ve never timed is a restore you’ve never tested.

## What to do on Monday

You don’t need a new platform to fix most of this. You need to apply database discipline to the retrieval layer. Here’s the checklist I give teams:

1. Name the source of truth for every corpus, and treat the vector index as a derived replica.
2. Measure index lag as a real metric, with an alert.
3. Put the source primary key on every chunk, propagate deletes, and test that deleted content no longer comes back.
4. Enforce permissions inside the retrieval query, using the identity of the person asking.
5. Choose a consistency model on purpose: same database, transactional outbox, or measured eventual consistency.
6. Version your embeddings, keep the source text, and time a full rebuild.
7. Test retrieval separately from generation, including queries whose correct answer is “nothing.”

Models will keep getting better, and that’s good news. But a better model reading stale, leaked, or half-written evidence still gives you a wrong answer, just a more convincing one. The teams that get RAG into production, and keep it there, stop treating retrieval as a prompt problem and start treating it as what it is: a database problem.

The post [You deleted the document. Why is your RAG assistant still quoting it?](https://thenewstack.io/rag-failures-database-problems/) appeared first on [The New Stack](https://thenewstack.io).