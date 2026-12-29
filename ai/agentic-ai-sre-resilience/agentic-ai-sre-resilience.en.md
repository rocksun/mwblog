![Abstract dark radiating waves illustrating AI-driven site reliability engineering and incident response](https://cdn.thenewstack.io/media/2026/12/cf922faf-kovina-duric-lomwjaowndq-unsplash-1024x683.jpg)

Using artificial intelligence for site reliability engineering — [AI SRE](https://thenewstack.io/the-future-of-ai-in-sre-preventing-failures-not-fixing-them/) — is an obvious and increasingly popular use of the technology.

Machine learning can uncover anomalies in large data sets while generative AI can [drive autonomous agentic behavior](https://thenewstack.io/agentic-ai-powerful-but-fragile-what-you-need-to-know/). Combine the two, and voila! Site reliability engineers (SREs) can use AI agents to handle parts of their jobs.

Superficially, this argument makes sense — but there is more going on. Those same organizations looking to implement AI SRE tools are also using AI to generate the application code they’re rapidly deploying into production.

As a result, SREs (both human and AI) face greater challenges than ever before, as AI-generated software threatens the reliability they’re supposed to ensure.

And the problems are getting worse. The more AI-based and AI-generated applications are running in production, the more reliability issues crop up. In [New Relic’s 2026 State of AI Coding report](https://newrelic.com/resources/report/2026-state-of-ai-coding), 78% of organizations reported more incidents and 86% reported more firefighting among senior engineers.

And the more issues there are, the more the human SRE team must rely on their AI tools to respond.

> “In New Relic’s 2026 State of AI Coding report, 78% of organizations reported more incidents and 86% reported more firefighting among senior engineers.”

And the more tasks the AI SRE tools handle, the more work there is for human SREs, because they must validate and approve the recommendations and actions the automated tools introduce into the production environment.

Over time, this situation only gets worse — even though the SRE team has deployed AI SRE tools. Errors continue to mount, and customers continue to feel the impact, breaking the error budget — or, at the least, forcing an increase in the error budget to allow more uncaught issues in production.

Meanwhile, the AI SRE tools work around the clock with no fatigue, but the same can’t be said for the humans. Even as tooling vendors continue to improve their offerings, human SREs still become overwhelmed by the reviews and approvals those tools dump on their plates, leading to automation bias, fatigue, and increased human error.

In other words, putting human SREs into the AI SRE approval loop doesn’t solve the problem on its own. Without a way to verify what they’re approving, reliability can worsen over time.

> “Putting human SREs into the AI SRE approval loop doesn’t solve the problem on its own. Without a way to verify what they’re approving, reliability can worsen over time.”

To address these challenges of ‘human in the loop’ (HitL), organizations must rethink their approach to software reliability. Here are some pointers.

## Recognizing toil in HitL tasks

One of the most important decisions AI leaders must make is what processes to automate, when to augment human activities instead, and how to empower people to bring human strengths like insight and creativity to the tasks before them.

Organizations will fail with their AI efforts if they simply introduce autonomous behavior to automate existing processes. Instead, they must rethink those processes to better empower their human workers.

This fundamental human empowerment principle is especially important in IT operations, where human SREs are responsible for ensuring the reliability of AI-driven software.

Instead of plugging humans into otherwise automated processes — the HITL that leads to so much frustration and fatigue — empower your human SREs to do better work that requires human expertise, while automating the toil.

The Lean concept of toil entered management philosophy with *Muda*, or waste, in the Toyota Production System in Japan.

The term toil entered the management lexicon in the 2000s and, by 2016, appeared in Google’s [*Site Reliability Engineering*](https://books.google.com/books/about/Site_Reliability_Engineering.html?id=Ts8NEgAAQBAJ&redir_esc=y) book, which applied it to IT operations.

Toil refers to work that is [manual, repetitive, automatable, reactive](https://www.google.com/search?q=https://thenewstack.io/5-non-ai-reasons-why-you-still-have-to-il/), and devoid of enduring value for end-users. It refers to all sorts of busywork — work that may be necessary, but whose value isn’t meaningful to end-users or the human SREs themselves.

The HitL tasks that today’s AI SRE tools require of humans generally qualify as toil — and as such, the automation AI brings won’t provide strategic value to the organization.

> “The misapplication of AI to value-added activities while relegating the toil of HitL to humans is the root of the SRE toil problem.”

In fact, the misapplication of AI to value-added activities while relegating the toil of HitL to humans is the root of the SRE toil problem.

## Use AI to transform SRE processes, not just automate them

Foresight AI from Gremlin tackles SRE toil head-on by shifting automation away from resolving issues after they occur and toward identifying and resolving software failure conditions before they lead to production issues.

Foresight AI proactively and systematically finds the failure conditions that lead to outages — including dependency failures, zone outages, broken failovers, and resource exhaustion — and helps the human SRE team fix brewing problems before they become incidents.

Humans thus play important roles when working with Foresight AI to proactively resolve failure conditions before they lead to incidents — because Foresight AI *empowers humans to provide meaningful value* to the end-users they serve.

Even with Foresight AI, SRE teams are unlikely to prevent all production issues. There will still be a role for the firefighting SRE, reviewing and approving whatever the AI comes up with.

But Foresight AI can dramatically reduce the toil human SREs face in their day-to-day work.

AI SRE tools [automate the reactive part](https://thenewstack.io/the-agentic-revolution-a-new-vision-for-sres/) of problem resolution, while Foresight AI targets the proactive part, separating toil from the tasks humans are best suited to handle.

It empowers humans to resolve reliability issues before they lead to failures, providing meaningful value to users instead of spending time on the grunt work that bogs human SREs down.

> “The more important distinction is how organizations can use autonomous agentic AI to either burden humans with more toil or remove toil from their plates.”

Working with Foresight AI to identify and proactively resolve failure conditions is very different from leveraging AI SRE tools to identify and reactively resolve issues in production.

The difference, however, goes beyond prevention vs. cure. The more important distinction is how organizations can use autonomous agentic AI to either burden humans with more toil or remove toil from their plates, empowering them to deliver more meaningful value to their organizations and customers.

We expect to see more tools like Foresight AI hit the market, representing a new generation of AI-based tools that augment and empower human activities rather than replacing them with automation while loading more toil on humans’ plates.

[Click here to download the Analyst Guide](https://www.gremlin.com/whitepapers/faster-development-more-outages-the-hidden-cost-of-ai-driven-speed) that includes parts one and two of this series.

The post [Agentic AI resilience requires more than automating SRE firefighting](https://thenewstack.io/agentic-ai-sre-resilience/) appeared first on [The New Stack](https://thenewstack.io).