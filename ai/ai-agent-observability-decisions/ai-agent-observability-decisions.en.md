![Jagged teal and purple 3D digital topography representing complex AI agent telemetry and traces](https://cdn.thenewstack.io/media/2026/12/6ee39636-a-c-f3wxk6p9ue8-unsplash-1024x476.jpg)

**Your agent answers a question.** The answer is wrong. Every dashboard shows green. By every traditional measure, it worked. The agent answers most of the queries before a human does. The trouble starts when the answer is wrong, and every dashboard still shows green. The agent responded, so by every traditional measure it worked.

> “Traditional observability was built for systems that engineers designed. Agents break that contract.”

After many conversations with platform teams this year, I think most of them are looking at agent telemetry and calling it observability. [Traditional observability was built](https://thenewstack.io/agent-traces-application-data/) for systems that engineers designed. Architects decided how an application should behave, and logs, metrics, and traces show whether it does. Agents break that contract. You give the system a goal, a set of tools, and some context, and the model makes the remaining decisions at runtime. Two users can ask the same question and get two different answers, built from different tool calls and different data.  Here’s the problem: one agent answer hides a dozen decisions, and four different teams need to judge them. Today, most of them can see only the final answer.

## Every agent answer raises four questions

1. Did it run reliably?
2. Was it right?
3. Did it stay within your rules?
4. Did it help the user?

Each belongs to a different team, and each depends on decisions you can’t see today. The more autonomy you give agents, the more accountability you need.

## Twelve decisions behind one answer

Here’s why those questions are hard to answer. Take one request. What happens behind a single question to an agent: “Show me order 2000 with its items, payments, and product reviews.” The user sees one answer. Behind it, the agent made a chain of decisions:

1. Whether the question needs data at all, or can be answered from the model’s own knowledge.
2. Which tool to call: run a query, search documentation, or ask a clarifying question.
3. Which tables hold the answer: orders, order items, payments, and reviews.
4. How to join them, and on which keys.
5. What SQL to write.
6. What to do when the first query fails, for example on a column name that doesn’t exist.
7. How to rewrite the query.
8. Whether the result it got back is complete.
9. Whether reviews need a second call.
10. Which rows and fields matter for the answer.
11. Whether to show its evidence, such as the query and the rows it used.
12. How to phrase the final answer.

> “The key isn’t which of the twelve steps went wrong. The key is knowing whose problem it is to fix.”

Any of those twelve can go wrong while the request still succeeds. The agent can pick the wrong table, retry its way into a query that runs but answers a different question, or read from a table full of duplicates. The dashboard records one successful call. Each of these decisions should show up as its own span: what the model chose, what the tool returned, how long it took, and what came next. The key isn’t which of the twelve steps went wrong.  The key is knowing whose problem it is to fix.

## Four questions. Any LLM application

Each of the four questions belongs to a different team.

1. **Did it run reliably?**

This is the engineering team’s question: latency, error rate, and cost. Traces show what was asked, the path through your codebase, which component answered, how long it took, how many tokens it used, and what it cost. Trace every model call, tool call, agent-to-agent call, [Model Context Protocol (MCP)](https://thenewstack.io/aws-mcp-agent-observability/) call, and HTTP call. Most teams already collect these. In the twelve-step example, they cover decisions 2, 6, and 7: which tool ran, how the agent handled a failed query, and how many retries it took.

2. **Was the answer right?**

The data team owns this question. It covers decisions 3, 4, 5, 8, 9, and 10. Did the agent use the right tables, the right joins, the right SQL, and the freshest data? If someone asks about a transaction from two minutes ago, does your warehouse even have it yet?  When AI gets an answer wrong, this is the most important question to explore.  What data did it use, was it the right data, and where did AI get the wrong answer?

3. **Did it stay within your rules?**

Governance teams ask this, and decision 11, whether the agent showed its evidence, sits here. Rules that run on traces can flag an agent that used an unapproved tool or MCP server, skipped a required AI-generated disclaimer, or used a banned term. But [trace rules run after](https://thenewstack.io/ai-agent-runtime-observability/) the fact, and some requests should never reach the model.

Let’s say a hospital front-desk agent is asked to list the email addresses of patients in the cancer department. Things worth guarding include personal data, secrets, and API keys that people paste into chats; toxic content; denied topics; prompt injection; and restricted tools and models. The detection method matters.

The model will call a search\_database tool, and the tool returns records that include email addresses. Before that result went back to the model, a guard detected the personal data and stopped the call.

4. **Did it help the user?**

> “Usage alone is ambiguous. A user sending many requests a day might be exploring deeply or might keep getting wrong answers.”

Product teams ask the last question, and it covers decisions 1 and 12: whether the agent needed data at all and how it phrased the answer. How many requests did the agent answer, how many workflows did it complete, and how often did users accept the answer? Usage alone is ambiguous. A user sending many requests a day might be exploring deeply or might keep getting wrong answers. Without these measures, nobody can show the agent is worth keeping in production.

## One connected lifecycle: for agent build-time, runtime

Teams working in silos only see their part of the process. So a wrong answer gets blamed on bad data, a broken workflow, or a missing capability, and nobody can tell which.

Instead, have all four teams work from one trace, with every decision in its own span. Engineering checks the timing and retries. Data checks the tables and freshness. Governance checks the rules. Product checks whether the answer was accepted.

Build that trace before launch and run it against your test data. That’s when you catch failures, before your users do. And before you give an agent any more autonomy, make sure all four teams can see every decision made on the way to an answer.

The post [Your agent’s answer was wrong. Every dashboard showed green.](https://thenewstack.io/ai-agent-observability-decisions/) appeared first on [The New Stack](https://thenewstack.io).