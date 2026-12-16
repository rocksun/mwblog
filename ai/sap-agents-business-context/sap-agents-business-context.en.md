![](https://cdn.thenewstack.io/media/2026/12/9b1df2e6-img_5739-1024x768.jpg)

**SAP’s pitch for managing a business’ AI agents** rests on a straightforward argument: The company also runs many of the systems where its customers’ business actually happens, so its agents should understand that business better than any general-purpose model ever could.

That’s an argument that came up in almost every conversation *The New Stack* had with SAP executives at the company’s recent [Connect conference](https://www.sap.com/blogs/top-sap-connect-2026-announcements) in Las Vegas in October, where, among other things, SAP launched a new batch of [Joule](https://thenewstack.io/sap-sapphire-ai-context/) assistants for finance, procurement and other parts of a business’ daily operations.

But many businesses are still wary of handing that work to a language model.

As [Manoj Swaminathan](https://www.linkedin.com/in/manojswaminathan/), the president and chief product officer for [SAP Autonomous Suite](https://www.sap.com/products/business-applications.html), noted in an interview at Connect, “The fear that people have is because these are language models; they are phenomenal with their reasoning ability, but they don’t give you consistency, right? So how can you, as part of the business, give the consistency without compromising on the reasoning intelligence? That’s what this context layer really provides.”

Yet, while SAP knows a lot about a company’s operations, it still only creates and manages a part of that overall business context.

Quite a lot of data, after all, also tends to sit in platforms like Salesforce, Snowflake, and often homegrown systems—and the definitions that make one company different from the next belong to the customer, not SAP. Also, some of the most useful knowledge in a company never gets written down at all.

> “Not one vendor will claim or can claim to own the entire customer’s data gravity. It’s highly distributed.” — Irfan Khan

As [Irfan Khan](https://www.linkedin.com/in/irfan-ak-khan/), SAP’s president and chief product officer for data and analytics, tells *The New Stack*, “Not one vendor will claim or can claim to own the entire customer’s data gravity. It’s highly distributed.”

## What SAP already knows

The context SAP does own goes well beyond what its public APIs expose, Swaminathan says. The company’s [Knowledge Graph](https://www.sap.com/products/artificial-intelligence/knowledge-graph.html) and ontology also draw on its data models, the relationships between them and the business rules in its code, including private methods and APIs SAP doesn’t publish. SAP says this graph currently [maps more than 7 million data fields](https://news.sap.com/2026/10/sap-connect-sap-puts-autonomous-enterprise-to-work/).

Developers can tap into that context, too. When they, for example, describe what they want to build in Joule Studio, SAP’s agent development environment, it uses the same graph to generate the agent or workflow, and it carries over the user permissions from the backend systems it connects to.

The data SAP generates still stays in its applications, and Swaminathan notes that SAP’s agents run on top of those applications and aren’t meant to replace them.

“Without that, you don’t have the right context. So then, you’re no different than any public LLM at that point of time, which is not of a high value, right?” he says.

## The data SAP doesn’t own

[Dominik Metzger](https://www.linkedin.com/in/dominik-mark-metzger/), president and global head of [Industry AI](https://news.sap.com/2026/10/industry-ai-deep-industry-knowledge-fde-measurable-value) at SAP, says, “It’s never just SAP, right? There’s always an app, a legacy system here, there, right?”

For the most part, SAP now wants to leave all of that non-SAP data right where it is. With Dremio, which [SAP acquired](https://news.sap.com/2026/07/sap-completes-dremio-acquisition/) this year, Business Data Cloud (SAP’s platform for pulling SAP and non-SAP data together) can reach Apache Iceberg tables in other data lakes through a shared Polaris catalog instead of copying them.

Khan says customers who copy SAP data into another platform usually end up building pipelines and rebuilding its semantics there before their agents can use it.

In our conversation, Khan uses the example of a business with one record for a customer and 15 others that actually might be the same customer. You can match and merge those, but before long, another version shows up in a different system. Now you need a rule for which one survives.

Similarly, a renewals agent needs to know that the account up for renewal in Salesforce is the same customer with an overdue invoice in SAP.

SAP’s own Master Data Governance tool only ever handled this for its core ERP system, Khan says. That’s a big reason SAP [bought Reltio](https://news.sap.com/2026/05/sap-completes-acquisition-of-reltio/), whose master data software is API-first and comes with prebuilt templates for industries like pharma and healthcare.

Reltio is now [generally available in Business Data Cloud](https://www.sap.com/products/data-cloud/reltio.html), where it reconciles records across SAP and third-party systems.

## SAP’s ontology, and yours

“Does SAP have an ontology layer? Yes, we do. Does the customer have one? Yes, they do. So then, how do you build the bridge between all of these?” Khan tells *The New Stack*.

SAP will supply the definitions that come with its applications, Khan says, “but there’s a whole load of non-SAP data, and we don’t have that naturally mapped into our ontology layer.”

At TechEd in Berlin, a few weeks after Connect, SAP announced [Ontology Manager](https://news.sap.com/2026/10/sap-lakehouse-new-data-fabric-innovations-sap-bdc-autonomous-enterprise/), a Business Data Cloud tool that will let teams build their own views of the Knowledge Graph for a specific job. A beta is scheduled for the first quarter of 2027.

## Industry knowledge

Metzger’s Industry AI team, which for now focuses at least on SAP’s largest customers, builds those definitions with them.

In our conversation, Metzger uses the example of a pharmaceutical customer that spent the first two weeks of an engagement with a frontier model company just explaining how batch production works. Only after those two weeks could the two sides even start talking about what the customer actually wanted to build.

“We know the domain and really, really complex stuff super well, right? Because we have essentially reinvented processes in these industry verticals for decades,” Metzger says.

By default, his team only works through forward-deployed engineers. A typical engagement, Metzger explains, starts with two to four weeks of defining the problem with the customer, followed by another eight to 12 weeks of building a proof of value in the customer’s own environment.

“I always tell our customers it’s technically free of charge, but you invest a lot, right? Because you need to bring your A-game people, and yes, they might be tied up in firefighting a supply chain disruption, or yes, they might be deep in your S/4HANA program. But still, without them, let’s not even get started,” he says.

SAP’s data labs, meanwhile, build the industry ontologies for these projects and, in some cases, also train the models. This usually means pretraining an open-weight model on synthetic data and then post-training it on the customer’s own data.

SAP does this, Metzger says, in areas where the frontier models don’t have much data to learn from, like regulatory compliance, bills of materials, or shop floor configurations. He acknowledges that this isn’t happening at scale yet, though.

Ideally, SAP can then reuse what it learned from these engagements for the next customer in the same industry (without ever sharing any data, of course), which should make every new engagement go a bit faster.

“If we ultimately are not better than a frontier lab or any AI company in time to value, a lot of the hypotheses of hey, it takes more industry depth, it takes more context, are also a little bit going out of the window,” Metzger says.

## Who’s asking

Most users will run into all of that context in Joule, SAP’s AI assistant and the front door to its agents. But [Ted Way](https://www.linkedin.com/in/tedway/), vice president and chief product officer for SAP Business AI Product Engineering, whose team builds Joule, doesn’t expect everyone to use Joule either.

“You should be where your center of gravity is. If it means a Microsoft Copilot, a Google Gemini, or anything like that, or your own homegrown agent, that’s where your users spend the majority of the day. Great! You still have the power of Joule agents in the background that your agent can orchestrate,” Way says.

A user in Copilot, for example, might ask about late payments. Copilot can then hand that question to a Joule collections agent through SAP’s agent gateway, using the open Agent2Agent (A2A) protocol, and the Joule agent then runs it against the SAP systems and sends the answer back.

That Joule agent still has to respect what the original user is allowed to see, of course.

“We’re at this conference and maybe you get a voucher for a meal, you go into the restaurant. You exchange that voucher for the restaurant gift card, and then you can use that gift card in the restaurant,” Way says.

In SAP’s case, that means a user might come in with a Microsoft Entra token, which then gets swapped for one from SAP’s own identity service. That token carries the user’s access restrictions into the SAP systems.

## How much context is enough

However, as more of these agents start calling each other, the orchestrating agent also has to choose from many more of them.

“There’s a tension between giving the agents the universe and a very, very curated set of things, right? If I only say these are the only five agents that you have access to, then I’m limiting what I can do. But if I say here’s a billion agents, how do I reason over that, right?” Way says.

The same goes for the [Model Context Protocol](https://modelcontextprotocol.io/) (MCP) servers and other tools these agents call.

“Something like an MCP server might give you a ton of context, and how do you figure out what’s the best way to design an MCP server to make sure that it’s the most efficient, right?” he says.

In a [recent demo from Reltio](https://news.sap.com/2026/11/build-first-agentic-use-case-new-whitepaper-road-map-enterprise-ai/), for example, a customer-success agent had to find the renewal accounts that needed attention. Without the company’s business definitions, it returned 23 accounts. With them, it returned 13 accounts and, according to SAP, used about 25% fewer tokens because it knew where to look.

Swaminathan notes that Joule also routes requests between different models to keep costs down, and when an agent moves to a different model, a prompt optimizer then adjusts its prompts for that model.

“We are also caching, so that means for a similar model call, I don’t hit the model; I hit the cache,” he says.

For Metzger’s Industry AI customers, the token bill is actually SAP’s problem, he says. Those customers pay a flat subscription; after all, that’s based on the value SAP and the customer agree a project can deliver, and SAP then takes 10% to 30% of that value.

Which model to use and how many tokens a job burns then becomes “an engineering problem, not a customer problem,” Metzger says. But that also means that for this business to work, as he notes, “we have to increase accuracy while reducing token cost.”

## What nobody wrote down

And then there’s all the knowledge that never gets written down. Every Joule agent keeps its own memory of how a given user works with it, Swaminathan says. But quite a lot of what a company knows sits outside of any one agent and, often enough, outside of any system at all.

> “If you are a salesperson, how do you determine on the spot to give more discounts than a documented discount practice? So that’s knowledge that’s only in that salesperson.” — Manoj Swaminathan

“If you are a salesperson, how do you determine on the spot to give more discounts than a documented discount practice? So that’s knowledge that’s only in that salesperson. How do you bring that into this, right?” Swaminathan says.

A sales system only records the price that salesperson ended up charging. A year later, when the same customer comes up for renewal, an agent would have no way of knowing why the discount was there in the first place.

That’s the kind of institutional knowledge SAP now wants to capture with [Company Memory](https://www.signavio.com/company-memory/), a layer for the policies and know-how that aren’t tied to any single agent. Swaminathan says SAP’s customers have shown strong interest, but for now, it’s still in closed beta.

The post [“It’s never just SAP”: what SAP’s own executives really think about AI agent context](https://thenewstack.io/sap-agents-business-context/) appeared first on [The New Stack](https://thenewstack.io).