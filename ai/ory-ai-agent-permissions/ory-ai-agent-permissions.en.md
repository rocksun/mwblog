![](https://cdn.thenewstack.io/media/2026/12/d4a543d8-pawel-czerwinski-_vktnbqirou-unsplash-1024x683.jpg)

Nearly half of the technology and security executives surveyed for a [new study commissioned by identity management company Ory](https://www.ory.com/learn/the-ai-agent-axis-of-excessive-permissions) said their organizations give AI agents the same permissions as the employees they assist — or even broader ones.

But at the same time, more than half of those respondents said they lacked at least one of the basic security controls needed to track, audit, and stop those agents when necessary.

This new “AI agent axis of excessive permissions,” as Ory calls it, has come about as a result of what its research has identified as the intersection of broad agent authority and incomplete security controls.

## Five core identity and security capabilities

Drawing on best practice recommendations established by the National Institute of Standards and Technology ([NIST](https://www.nist.gov/)) and the Open Worldwide Application Security Project ([OWASP](https://owasp.org/)), Ory distilled five core identity and security capabilities essential to overseeing AI agents.

The company has specified that software engineering teams need to be able to identify which agent is acting; trace whose authority (which human user) it employs; understand why an agent action has been authorized; reconstruct what an agent does when needed; and have the ability to immediately stop an action or revoke an agent’s access.

![](https://cdn.thenewstack.io/media/2026/12/ca272d60-ory-graph-axis-of-agents-1024x439.avif)

Share of respondents answering yes when asked what they could do after an unexpected agent action. Credit: Ory.

For balance, let’s remember that Ory sells agent security products, which sit squarely in the gaps described here.

Chief customer and security officer at Ory, [Justin Dolly](https://www.linkedin.com/in/justindolly/), tells *The New Stack* that “nobody wants to stand in the way of AI and slow the pace of progress” right now.

“But, despite people’s reluctance to intervene, we have to realize that we’re now traveling at bullet-train speeds with security controls designed for commuter rail,” he says. “Engineering teams are giving agents far more latitude than they ordinarily would, often by handing over a human’s credentials. Then, whatever the agent does, the human did, according to the logs.”

> “Whatever the agent does, the human did, according to the logs.”

Dolly has likened agent security to the doors on a house, each with a deadbolt, but with one left wide open. “At machine speed, an agent can go through that open door a thousand times before you know it’s unlocked,” he said.

In Ory’s survey of 101 decision-makers, among respondents whose agents have human-level [permissions](https://thenewstack.io/enterprise-rag-permission-assembly/) or greater, 51% self-reported lacking at least one of the above-noted five capabilities, compared with 24% among those granting agents narrower permissions.

The company noted that while the research does not show that broader permissions cause these gaps, it does (in Ory’s view) “reveal a strong association” between the two.

## Stop right there!

Chief product officer at Ory, [Greg Vesper](https://www.linkedin.com/in/gregvesper/), tells *The New Stack* that more than half of organizations giving agents human-level access are “missing at least one core security control”, and the control he gravitates towards is being able to stop an agent immediately.

“If you block an agent at a gateway, the LLM never gets the message, so it keeps going until it figures out another way,” Vesper says. “But if you deny the action inside the agent runtime, we can close the loop with the LLM by telling it the action has been denied by policy. Then it literally stops trying. Instead of agent permissioning, think of it as regulating agent behavior.”

Ory’s numbers also suggest that feeling in control and being able to prove it are two very different things. Of the respondents who said they were confident their agents were under control, 52% couldn’t confirm that their organization actually had all five foundational capabilities in place

Other measures in this study tell us that over the past 12 months, 81% of respondents reported delaying or withholding at least one AI agent from production due to security or compliance concerns. Nearly one-third held back six or more, underscoring the extent to which security concerns are shaping the pace of agentic AI adoption.

While 72% of respondents report actively implementing a well-defined agent security strategy, 84% indicate that agent security is either a funded priority today or will become one within the next 12 months.

[Gather](https://www.gatherhq.com/) conducted the research for Ory from November 2–11, 2026, surveying 101 technology and security decision-makers at organizations with at least 201 employees. A total of 95% represented organizations headquartered in the U.S. or Canada.

> “Organizations that can confidently grant agents meaningful authority while maintaining demonstrable control over how that authority is exercised will be better positioned to innovate faster.”

## Automation loss has an opportunity cost

“The cost of insufficient agent security isn’t determined solely by the damage an agent might inflict. It’s also measured by the business value and opportunity cost of the agents that never make it into production,” said [Jeff Kukowski](https://www.linkedin.com/in/jeff-kukowski-00025/), chief executive officer at Ory. “The organizations that can confidently grant agents meaningful authority while maintaining demonstrable control over how that authority is exercised will be better positioned to innovate faster, compete more effectively, and realize the full potential of agentic AI.”

The takeaway for software developers here must surely be to treat agent identity, delegated authority, and runtime-level intervention as core architectural requirements, not security features to retrofit after autonomous code execution reaches production. Or, in simpler terms, treat agents like you would treat some people, with distinct identities and narrowed, scoped authority until trusted.

The post [Developers hand agents a human’s credentials. Then the logs say the human did it.](https://thenewstack.io/ory-ai-agent-permissions/) appeared first on [The New Stack](https://thenewstack.io).