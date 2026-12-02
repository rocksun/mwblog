![Abstract 3D render of intertwined liquid metal strands reflecting red and blue light, representing AI data context.](https://cdn.thenewstack.io/media/2026/12/ca50c41a-point-normal-w_5207sju24-unsplash-1024x576.jpg)

**AI agents rarely fail because the data is malformed.** They fail because the same word means different things in different systems, and the agent combines them anyway. If you build or run data platforms, your next infrastructure problem isn’t structure; it’s meaning, and it needs the same rigor you gave schemas.

The failures enterprises describe [as they deploy agents](https://www.google.com/search?q=https://thenewstack.io/ai-agents-were-all-over-kubecon-production-is-another-story/) share a pattern. The data isn’t broken. The agent is confidently wrong.

## Schemas solved the last problem

For decades, the contract between data and software was structural. A field is an integer or a string. A column can’t be empty. A foreign key resolves or the write fails. Schemas, type systems, and validation rules did their job, and badly structured data got rejected at the door.

That contract assumed something quiet: someone in the loop knew what the data meant. The analyst knew that “revenue” in the finance warehouse was recognized revenue, while “revenue” in the CRM system was bookings. The engineer knew that “customer” in billing meant a paying account, while “customer” in support meant anyone who had ever filed a ticket. No schema encoded any of this. People carried it.

## Agents don’t carry it

An agent has no hallway knowledge. Give it two systems that both have a field called “customer,” and it will join them, reason over them, and return a clean, well-formatted answer. Every field is valid, and every type checks out. The answer is still wrong, because the two systems disagreed about what the word meant and nothing told the agent.

> “The old protection was a person standing between the data and the decision. As we remove that person, which is the point of agents, the meaning they carried has to go somewhere.”

This is a different failure from bad data. It’s bad meaning, and it’s harder to catch because the output looks right. In an agentic workflow, it also travels. The agent’s conclusion triggers the next action, and that action triggers the next. The error doesn’t sit in a dashboard where someone might squint at it.

The old protection was a person standing between the data and the decision. As we remove that person, which is the point of agents, the meaning they carried has to go somewhere. It has to become part of the system.

## Shared definitions are the next layer of infrastructure

Here is the point of view I keep coming back to: shared definitions are becoming a [layer of software infrastructure](https://thenewstack.io/semantic-layers-enterprise-ai/), as schemas, APIs (application programming interfaces), and observability did before.

Before an agent acts, the system should be able to answer three questions:

* **What does this term mean?** In this business, today.
* **Where does it apply?** And where does it not?
* **Who keeps it true?** A named owner, not a shared inbox.

A column type answers none of these. The answers have to be written down, versioned, and readable by a machine, not buried in a wiki or in someone’s head.

## Who owns what

This is where I expect teams to get tangled, so I’ll be direct about the split.

Business leaders own what terms mean. Finance decides what counts as revenue. Sales and support decide what a customer is. These are business decisions. Engineering shouldn’t guess at them or settle disputes between departments through a data model.

Engineering owns everything after that decision. That means keeping a definition consistent across the warehouse, the operational databases, the software-as-a-service applications, and the agent’s retrieval layer. It means making the definition machine-readable so an agent can look it up rather than infer it. And it means making the meaning travel with the data, so it doesn’t get lost at the boundary between systems.

> “If the business never settles a definition, engineering builds a well-made pipeline that faithfully distributes an argument. If engineering never enforces the definition, the business agrees on a glossary that nothing in production reads.”

Both failures are easy to picture. If the business never settles a definition, engineering builds a well-made pipeline that faithfully distributes an argument. If engineering never enforces the definition, the business agrees on a glossary that nothing in production reads.

## What changes in practice

Definitions get versions and owners, the same way services do. A change to what “active customer” means becomes a reviewed change with known downstream impact, not an edit someone makes in a spreadsheet.

Agents get a place to ask. MCP servers already give agents a standard way to interact with software directly. The same idea applies to meaning: an agent should be able to query what a term means before it acts, instead of guessing from column names.

Conflicts become visible. When two systems define the same word differently, that should surface as something to resolve, not something an agent quietly papers over.

None of this is glamorous. It looks a lot like the unglamorous work that made earlier layers reliable. It also matters now because [data readiness is already](https://thenewstack.io/four-data-infrastructure-shifts-defining-ai-success-in-2026/) a top obstacle: in a [2026 Precisely and Drexel LeBow survey](https://www.precisely.com/resource-center/analyst-report/2026-state-of-data-integrity-and-ai-readiness/), 43 percent of data leaders named data readiness as their biggest barrier to aligning AI with business goals.

## Meaning is part of the system now

Schemas worked because they moved an assumption into the system. Nobody had to remember that a field was an integer, because the database enforced it. Meaning is the next assumption to move.

For years, people filled that gap. They knew which “revenue” was bookings and which “customer” was a paying account, and they corrected for it without thinking. Agents remove that correction, and they do it at a speed no reviewer can match. What used to be tribal knowledge has to become something a machine can read, check, and trust.

> “What used to be tribal knowledge has to become something a machine can read, check, and trust.”

The work divides cleanly. The business decides what its terms mean. Engineering makes sure those meanings hold wherever the data goes. Neither can do the other’s part, and an agent will expose any gap between them.

We’re early, and the practices will keep changing. But the direction is clear enough to act on: definitions need owners, versions, and a place in the stack.

The post [Context is the new schema: Why shared meaning is an engineering problem now.](https://thenewstack.io/context-is-new-schema/) appeared first on [The New Stack](https://thenewstack.io).