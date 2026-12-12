![Macro abstract photograph of layered bronze and white curves spiraling into a dark void, illustrating data filtering and AI search.](https://cdn.thenewstack.io/media/2026/09/17b59dc4-susan-wilkinson-qxjw5pjnik4-unsplash-1024x683.jpg)

To solve a problem, you need intelligence and information.

You could ask the most intelligent person in the world to work out your company’s sales strategy for the next quarter. Still, they wouldn’t get very far without knowing how sales have developed in different territories, which products are doing well, what your competitors are doing, and so on.

The same applies to AI models. No amount of intelligence will compensate for not knowing what happened in your company last week.

> “No amount of intelligence will compensate for not knowing what happened in your company last week.”

We’re making enormous progress on the intelligence part. The information part deserves a bit more attention. I talked about this recently on the [Vespa Voice podcast](https://vespa.ai/vespa-voice/?utm_source=thenewstack&utm_medium=referral&utm_campaign=agentic-retrieval&utm_content=vespa-voice-relevance-moat#relevance-is-your-moat).

## Where competitive advantage comes from

There’s still reasonably healthy competition among model providers to provide the most intelligence at the lowest possible cost. For many real-world tasks, the models are already plenty smart enough, and we all have access to them.

The information available to companies, on the other hand, remains unique. Each company knows things about its customers, products, and business that others don’t.

So your information is your moat? Only to the extent you can use it. Having accumulated 20 years of information about your business isn’t much use to an agent that can’t find what it’s looking for.

Your moat is your information and your ability to use it: relevance is your moat.

## What we mean by relevance

We usually use relevance in information retrieval to refer to how well we rank results. I use it in a somewhat broader sense. There are four things we need to get right:

* **Comprehensiveness:** Have all the information that could be relevant for a decision available for search.
* **Freshness:** Keep that information completely up to date in real time so that agents don’t take actions based on outdated information.
* **Recall accuracy:** Find the right information for a problem among everything we have available.
* **Ranking quality:** Rank the information that is most useful for the task at hand.

![Infographic showing the four ways the right information gets lost.](https://cdn.thenewstack.io/media/2026/12/a96c9952-image-1024x532.png)

*Figure 1. All four dimensions determine whether an application gets the information it needs.*

Say an agent is investigating a decline in sales in a particular territory. The explanation might be found in a change to a distribution agreement made last week.

If we only index sales reports, the agent won’t find it. If we index distribution agreements once a month, it won’t find the current one. If we can’t match the right distributor or territory, or if we rank the agreement below a bunch of historical sales analyses, the result may be much the same.

The agent may be perfectly capable of working out why sales have declined. We just haven’t given it the information it needs.

None of these four problems are easy to solve.

## Where the work in AI engineering will go

Initially, much of the attention in AI went to the models themselves. More recently, it has gone to the harness around the model: the tools we make available to it, how we prompt it, and how we orchestrate its work.

Some of the work we’re doing in the harness today will become unnecessary as the models get better. We already see this happening as models become more capable of figuring out how to [solve a task](https://thenewstack.io/agentic-ai-retrieval-problem/) on their own.

Information retrieval, however, cannot be eaten by the models in this way. In theory, you could have the model look at every piece of information you have stored in your company to determine how relevant it is for every task and subtask it needs to solve, but it would be way too expensive and slow. We need to locate candidate information quickly and cheaply determine whether it is likely to be relevant. This is what information retrieval is about.

I expect most of the engineering effort within companies that aren’t AI labs will go toward solving that problem even better.

Information retrieval didn’t appear with RAG or agents. We’ve been solving much the same problems in search, recommendation, and personalization systems for decades. Agents are just a new kind of user of these systems, and a rather interesting one.

## Agents are expert users of search

We’ve spent much of the last few decades making search systems that compensate for the fact that people aren’t very good at searching. We give them a box to type a few words into and try to work out what they meant.

Expert search is different. A financial analyst or legal researcher may want precise control over what matches and how results are ranked.

They combine exact matching, filters, grouping, and a ranking of their own choosing, which professional search tools have offered for decades. (I’ve [written about this before](https://blog.vespa.ai/your-agent-wants-to-search-like-a-2010-quant/?utm_source=thenewstack&utm_medium=referral&utm_campaign=agentic-retrieval&utm_content=bratseth-2010-quant).)

We’ve had the technology to do these things for a long time. Getting ordinary search users to use it has been harder.

With agents, we finally have search users who will actually bother to learn the query language.

It’s a little odd, then, that we typically give them a search tool that takes a string and returns the nearest neighbors to its embedding.

> “With agents, we finally have search users who will actually bother to learn the query language.”

A financial research agent may want to find a particular type of event involving a particular company within a date range, then find similar events involving other companies, and finally aggregate the results by industry.

Vector search is useful for this, but so are [lexical search](https://thenewstack.io/building-trust-agentic-rag/), precise positive and negative filters, grouping, aggregation, and more.

The same applies to ranking. An agent may want to prioritize recent information in one query and source quality in another. Why should we decide in advance that both queries will use the same ranking function?

We should give agents access to the various ways we can match, filter, rank, aggregate, and sort information, and let them work out which to use.

## Making schemas agent-ready

Expert users of search are good at searching for a reason. They know quite a bit about the data they’re searching.

Say we have a collection of news articles with a timestamp recording when we first became aware of a piece of information. Knowing that this field is a long integer doesn’t tell an agent much about how to use it.

If we explain that the field can restrict a search to what was known at a particular point in time, the agent can investigate historical events without introducing information that only became available later.

There are lots of little things like this that we know as developers of a search application. Are country codes represented by two or three letters? Are timestamps in seconds or milliseconds? Do prices include VAT? Which ranking functions are available and when should we use them?

We’ve recently introduced [agent-ready schemas](https://blog.vespa.ai/introducing-agent-ready-schemas/?utm_source=thenewstack&utm_medium=referral&utm_campaign=agentic-retrieval&utm_content=agent-ready-schemas) in Vespa. By adding descriptions to fields and rank profiles, we can automatically generate a skill that teaches agents how to search the information. The skill is available through an endpoint and stays up to date as the schema changes.

It turns out that agents are already good at working out how to search when we [give them this information](https://thenewstack.io/agent-ready-schemas-cost-strategy/).

In our evaluation of product discovery tasks, agents given the full schema skill answered every task correctly, compared with 85% without it, while issuing about a quarter as many queries and using 40% fewer tokens.

![Bar charts illustrating how schema knowledge makes agents cheaper and better.](https://cdn.thenewstack.io/media/2026/12/5f04e08d-image-1024x532.png)

*Figure 2. With the full schema skill, agents answered every task correctly using about a quarter of the queries and 40% fewer tokens per correct answer. Source:* [*Introducing agent-ready schemas*](https://blog.vespa.ai/introducing-agent-ready-schemas/?utm_source=thenewstack&utm_medium=referral&utm_campaign=agentic-retrieval&utm_content=agent-ready-schemas)*.*

Without the skill, agents can often discover much of what they need to know by querying the data and examining the results. It’s much cheaper just to tell them.

On [Stanford’s STaRK-Amazon](https://stark.stanford.edu/) dataset of approximately one million products, providing the agent with schema knowledge also improved relevance, measured by mean reciprocal rank, by 12% while more than halving token cost.

## Expert search at consumer search scale

From a systems engineering perspective, there has been a convenient distinction between consumer search and expert search.

Consumer search requires high throughput and low latency, but the queries are relatively simple. Expert search requires support for much more sophisticated queries, but there are fewer of them, and users are generally willing to wait longer.

Agents will be rather inconvenient users of search systems in this respect.

They can formulate queries as sophisticated as an expert’s and issue them much faster than a human can.

![Infographic illustrating agents' need for expert search at consumer scale.](https://cdn.thenewstack.io/media/2026/12/a875ec8e-image-1024x527.png)

*Figure 3. Agent search combines the requirements traditionally associated with consumer and expert search. Conceptual comparison.*

An agent working on a problem may issue dozens of queries. Some of these can be executed in parallel, but others depend on the results of previous queries. The latency of an individual query matters a lot when it’s one of many sequential operations.

> “We need to do expert search at consumer search scale.”

We need to do expert search at consumer search scale.

## Relevance at industrial scale

Searching a few thousand documents that never change isn’t a particularly difficult computing problem. Unfortunately, it doesn’t represent many of the problems we need to solve.

In most interesting applications, the information keeps changing while we’re searching it. We need to evaluate sophisticated ranking functions over millions of candidates without spending too much time or money on each query.

A popular way of building these systems is to put vectors in one database, maintain a lexical index somewhere else, keep structured information in another system, and send the results to yet another service to run a ranking model.

At some point, you find you’re spending a surprising amount of computing resources moving data around rather than computing anything useful with it.

Keeping the various copies of the data up to date is another problem. So is using information in one system to decide what to retrieve from another.

A more efficient approach is to [move the computation to the data rather than the data to the computation](https://blog.vespa.ai/Architecture-Inversion-Scale-By-Moving-Computation-Not-Data/?utm_source=thenewstack&utm_medium=referral&utm_campaign=agentic-retrieval&utm_content=architecture-inversion). We can perform matching, filtering, and initial ranking together on each data partition.

We also don’t need to spend the same amount of computation on every candidate. We may want to evaluate hundreds of thousands of candidates for a query, but we probably don’t want to run a machine-learned model on each one. We can use cheap ranking functions to evaluate many candidates and progressively more expensive ones on the candidates that look promising.

Then there’s the work involved in operating these systems. We need to evolve schemas, add and evaluate new relevance models, keep the software up to date, and support new use cases while keeping the system handling queries and writes without disruptions.

These are some of the reasons we’ve built Vespa the way we have. We’ve solved these problems for large-scale search and recommendation applications for many years. Agents will make them relevant to a much larger set of applications.

## Where to invest

One thing I’d look at when deciding where to spend engineering resources on AI today is how much of the work will still be useful a couple of model generations from now.

Some of the work we’re doing to get models to behave the way we want will probably have been wasted. The work we do to make our information available, keep it fresh, and improve our ability to recall and rank it won’t be.

> “Two companies using the same models can end up with very different outcomes because of their work in this area. Neither can replicate what the other has done simply by switching to a better model.”

As models get better at figuring out what information they need and how to find it, they’ll use the search capabilities we’ve built better.

Two companies using the same models can end up with very different outcomes because of their work in this area. Neither can replicate what the other has done simply by switching to a better model.

That’s a good place to invest.

The post [Relevance is your moat. Why limit AI agents to vector search?](https://thenewstack.io/relevance-is-your-moat/) appeared first on [The New Stack](https://thenewstack.io).