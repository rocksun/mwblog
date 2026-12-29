![Halftone collage of hands typing on a white keyboard against a yellow backdrop, evoking an SRE working through a flood of alerts](https://cdn.thenewstack.io/media/2026/12/7f38d1e5-screenshot-2026-12-16-at-17.09.50-1024x571.png)

**Companies want so-called *10x employees***; that is to say, workers who are empowered by AI to handle multiple times the work they managed before LLMs became critical enterprise workhorses.

Mostly.

For SREs, employers would be content if their reliability team focused on making systems more durable instead of spending time (and corporate budget!) chasing alerts.

> “Many enterprises struggle with the challenges that AI-augmented software development causes.”

“Many enterprises struggle with the challenges that AI-augmented software development causes,” Elastic vice president of product management [Guido Deinhammer](https://www.linkedin.com/in/guidodeinhammer/) tells *The New Stack*, arguing that faster code generation is leading to operating teams “struggling to keep systems running instead of working on continuous improvement.”

Call it the downside of the AI coding boom.

As [SRE time isn’t exactly cheap](https://www.levels.fyi/t/software-engineer/title/site-reliability-engineer?country=254), simply adding headcount likely isn’t in the cards for many companies. What companies need is a way to put AI up against the wave of alerts it’s driving, so their human staff can focus on strategy instead of getting caught up in the minutiae.

Elastic built something to solve that precise problem: an agent called Elastic nightshift AI SRE that helps SREs handle the noise so they can boost the signal. Deinhammer’s pitch is simple: let the Elastic nightshift agent remove the “toil of setting up alerting rules, investigating dozens of false positive alerts, and spending hours reacting in war rooms to track down complex problems” so that human SREs can “continuously uplevel the value they create for their business.”

Building an AI SRE is no small task. (Elastic didn’t start from scratch: the Elastic nightshift agent runs on the reinforcement learning engine of Deductive AI, a startup Elastic acquired in 2026.) You need to provide a knowledge graph that the agent can leverage, a map of your systems, so it doesn’t “spend time and tokens working out how things fit together before it ever gets to the actual problem,” Deinhammer argues. The Elastic nightshift agent also learns by rewarding successful paths in its decision tree so that it can zero in on the root cause of an issue more quickly in the future.

Elastic as a home for an AI SRE product therefore makes sense; its search capabilities and depth in handling observability data are well-known, precisely what you’d need to provide an agent with its needed context. (Elastic calls this its Context Engine, one of four engines in the product alongside Detection, Investigation, and Remediation.)

> Agents “tend to hallucinate and arrive at wrong conclusions for large and complex environments.”

Providing cogent context is not merely a cost question. Without a firm grounding in pertinent data, LLMs and agents “tend to hallucinate and arrive at wrong conclusions for large and complex environments,” Deinhammer says. That’s no good for the average consumer, and it’s doubly miserable for the SRE working late to fix an issue; you don’t want to get sent down a rabbit hole only to lose time with no progress.

It’s still early days for the Elastic nightshift product, which Elastic released in private preview on Oct. 8, though Deinhammer said that it’s seeing strong internal adoption. But most importantly, the Elastic nightshift agent fits into the trend we’re watching: using AI agents to combat the issues AI itself creates. This is perhaps most obvious in cybersecurity, where agent swarms fend off agent swarms. But even for the venerable, overworked SRE, applying AI to opportunities created by AI (too much code no one understands, agents breaking systems, etc.) is a viable path forward.

Good news for the token sellers! And I reckon that the Elastic nightshift agent and competing products are good news for the uptime industry. Humans can’t keep up with machine-speed communication, and we shouldn’t expect them to. As systems become more probabilistic, it’s time for a new toolset.

The post [Why Elastic gives its AI a self-learning map before it investigates an alert](https://thenewstack.io/elastic-ai-sre-alerts/) appeared first on [The New Stack](https://thenewstack.io).