![Dark abstract liquid wave distortion symbolizing missing business context and conflicting data definitions in AI analytics.](https://cdn.thenewstack.io/media/2026/12/5c6fba26-kovina-duric-otag6mk1ngi-unsplash-1024x683.jpg)

**Ask an analytics agent for last quarter’s net revenue in EMEA**, and watch what happens before it answers. It finds three candidates: a revenue column in the orders table, a net\_rev\_usd column in a finance mart, and a recognized\_revenue field synced from billing years ago. One region column counts the UK as EMEA; another doesn’t. The agent picks one, writes valid SQL, and returns a number. Ask a second agent the same question, and it may pick a different column and return a different number.

Neither agent had a way to know which definition the business uses, because nothing in the schema says so. For a decade, the analytics industry worked to shorten the path from question to query. Agents have largely finished that job and made it faster than ever to ask questions about their data, but in doing so they exposed the critical element that was never in the database.

Agentic analytics is the practice of letting AI agents do analytics work on enterprise data, wherever those agents are built. Instead of a person reading a dashboard, an agent finds trusted context, retrieves metrics, runs iterative analysis, and takes action on the result in an auditable workflow.

That definition gap gets bigger with agentic analytics. You don’t just ask an agent a question. You hand it the investigation. It finds the data, tests explanations, and picks each next step based on what it learns, until it can give an answer or take an approved action.

> “Context is where agents most often fall short, and a bigger model can’t fix it.”

Ask an agent why EMEA net revenue fell last quarter, and it might compare segments, check pricing changes and dig into refunds, pulling from sales, finance and billing data along the way. If it picks the wrong revenue column at the start, the whole investigation builds on that mistake, and the agent responds confidently with the wrong answer.

That changes what the data underneath has to provide. Agents need trusted context, execution that can follow an investigation nobody planned, and limits on access, spend, and actions that hold through the end. Most companies are using multiple agent platforms, so context needs to live with the data, not inside each agent. Context is where agents most often fall short, and a bigger model can’t fix it.

## Analytics was built for people

To do traditional analytics work, you need a person with organizational context who asks one question at a time and interprets the result. Agents work differently. They discover data, retrieve metrics, run iterative query loops, call tools, and try to complete a task from start to finish. When you ask an agent one question, it can turn into dozens of queries in seconds.

Without machine-readable context, this increased query volume turns small inconsistencies into big ones. Definitions drift between teams. Costs spike with unpredictable query loops. Agents run under a borrowed user’s identity, so nobody can say afterward which agent touched what.

## Where agents actually get stuck

A recent [**MIT Technology Review Insights**](https://www.snowflake.com/en/lp/raising-the-quality-of-insights-in-agentic-analytics/) report surveyed 400 senior data and technology executives on why analytics agents produce low-quality insights. The top answer was a lack of business context and definitions (55%). Only 48% of agent-generated insights lead to actions that improve the business, up from 37% a year ago. That still means most agent output doesn’t help at all.

The results suggest that teams are looking in the wrong place for a solution. When agent output is poor, the instinct is often to try a larger model, a longer prompt, or another retrieval step to increase its reasoning power. However, none of those tactics help when the problem is missing context or a definition that was never written down. A model can guess that net\_rev\_usd means net revenue, but it cannot understand more nuanced organizational policies like knowing that finance excludes refunds issued within 30 days.

## Why semantic layers only get you partway

To address missing context, most teams start with a semantic layer, which is a real step forward. In the MIT survey, 45% of organizations named [adding a semantic layer](https://thenewstack.io/semantic-layers-enterprise-ai/) as a top priority for improving agent insights.

> “A semantic layer tells agents how to compute key company metrics. However, it often lacks more nuanced concepts such as which definition is official when two teams each maintain their own.”

A semantic layer tells agents how to [compute key company metrics](https://thenewstack.io/anjan-kundavaram-fivetran-interview/) like net revenue. However, it often lacks more nuanced concepts such as:

* Which definition is official when two teams each maintain their own
* Who owns each definition and who approves changes to them
* How business concepts relate, such as customers having many accounts and accounts having subscriptions that can churn
* Historical logs of what a term meant last quarter, before someone changed it

Those gaps were tolerable when a person reviewed the agent’s output and used their business knowledge to catch discrepancies. Each tool an agent uses also tends to keep its own copy of the business logic. When one team builds net revenue in one tool and another team builds it again in a second tool, the two versions drift apart over time. A faster model can’t fix that, because the agents are still working from two different definitions of “revenue.”

## What a business ontology adds

A business ontology is a governed model of what a business’s terms mean, and it can help companies close gaps their semantic layer alone can’t solve. In the EMEA example from earlier, the ontology is what tells the agent which of the three revenue columns finance considers official and whether the UK counts as EMEA. Each definition has a named owner, a change history, and links to the tables, views, and metrics that implement it.

Knowledge graphs and master data management have been around for decades, and many companies still rely on them. But they usually sit alongside or outside the systems now answering questions, so those systems rarely consult them.

Agents are different. Before answering a question, they look up what each term means—for example, which column holds net revenue or whether the UK counts as EMEA—and their answers get worse when that definition is missing.

With a business ontology, a net revenue entry states the official definition in plain language, names finance as the owner, marks the definition as approved, and points to the metric and column that implement it. Every agent asking about net revenue then works from [the same source of](https://thenewstack.io/what-it-takes-to-scale-ai-agents-in-production/) truth, ensuring it gets the same answer consistently instead of choosing among three similar columns.

For teams deploying agents across the business, they should be thinking about their context solution in three parts. The ontology records what a term officially means, the semantic layer records how to calculate it, and everything else is unwritten operational knowledge that can be inferred from query logs, usage patterns, and dashboard definitions. When they conflict, the approved definition should win.

In agentic analytics workflows, context is paramount. An agent first gathers trusted context, analyzes it, and then acts by writing a result back to the system that owns the process. If agents aren’t working from the same trusted information, their answers will be inconsistent and can lead to ill-informed business decisions. Governance wraps all three steps, and if the first one goes wrong, every later step inherits the error.

## Where to start

Though it might seem overwhelming at first, you don’t need a multi-year modeling project to start getting your context in order. A few steps go a long way:

* **Start with the terms people argue about the most.** Your query logs already show where the same word maps to different columns or filters. Revenue, active customer, churn, and region are usually near the top.
* **Give every definition an owner and a status.** Agents should consume only approved definitions.
* **Keep context with the data, not inside each tool.** If each agent carries its own copy of your definitions, you’ll spend your time reconciling them. Open standards like Apache Ossie (incubating) make it easier to share one version across systems.
* **Treat definition changes like schema changes.** When an auditor asks what net revenue meant in Q2 and who approved it, the answer should be easy to find.
* **Test against known answers.** Run agents against questions with exactly one right answer whenever a definition changes.

## The next question in AI governance will be simple: Who owns the meaning?

> “The companies that cannot answer it will not have autonomous analytics. They will have automated ambiguity, producing faster answers to questions the business never agreed on.”

The companies that get real value from analytics agents will be the ones that govern meaning before they automate action. Within two years, “who owns this definition?” will be a standard question in AI procurement reviews and audits, alongside “who owns this data?” The companies that cannot answer it will not have autonomous analytics. They will have automated ambiguity, producing faster answers to questions the business never agreed on.

The post [AI agents can write the query. They still don’t know what “revenue” means.](https://thenewstack.io/agentic-analytics-business-ontology/) appeared first on [The New Stack](https://thenewstack.io).