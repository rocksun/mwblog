![Blue fiber-optic cables connected to a switch panel in a server rack](https://cdn.thenewstack.io/media/2026/12/17c378f9-getty-images-pamzgvziyje-unsplash-1024x683.jpg)

The arrival of agentic AI has shaken up every tier of the enterprise software industry. The impact is visible in developer tools, through our infrastructure and connectivity layers, and upwards to cloud hyperscalers and the way they now deliver their services. But whether it’s agentic copilots, CRM functions or security, the conversation keeps coming back to one single word: data.

In his role as Field CISO at [Hydrolix](https://hydrolix.io/solutions/security-data-layer/), [Matteo Rebeschini](https://www.linkedin.com/in/mrebeschini/) tells *The New Stack* that in 2027, whether agentic AI works in security operations will come down to the data agents can reach, more than the sophistication of the models behind them.

This is the birth of what he calls the security data layer.

“Agents are now the primary consumers of the security data layer, so they need to be able to access all repositories without humans having to ‘manually rehydrate’ any given source of data before the agent can get to it,” Rebeschini says. “We need to enable agents with the right access to the security data layer in terms of priority, efficiency and optimization, because agents are naturally more curious and more knowledge-greedy than human operatives, so we must champion those aspects and unshackle them,” he underlines.

> ***“We need to enable agents with the right access to the security data layer in terms of priority, efficiency and optimization, because agents are naturally more curious and more knowledge-greedy than human operatives, so we must champion those aspects and unshackle them.”***

## **Overcoming traditional infrastructure limitations**

As the modern security operations center (SOC) now evolves to serve the rise in agent activity at all levels, Rebeschini predicts the emergence of the security data layer as a foundational component that will underpin all enterprise technology operations. The security data layer’s mission depends upon removing data blind spots, getting past the retention and scale limits of legacy infrastructure and giving autonomous security operations enough data to run on.

“The security data layer must keep the full historical data trail searchable, and it should be managed with a view to the concurrency factor that must exist in the data pipe itself. This is because it needs to be accessed by multiple agents running hundreds (or thousands) of queries at any one time,” Rebeschini says.

## **This is the next evolution of SOAR**

Rebeschini has detailed his 2027 predictions for the security data layer to explain how the core mechanics of this technology proposition work. As this still-nascent notion of SecOps now cements itself and becomes an (arguably) accepted norm, he suggests that security teams will need to consider the weight of the shift happening here.

“This is the next evolution of SOAR (security orchestration, automation, and response),” Rebeschini says. This is because traditional SOAR is essentially reactive, meaning it works to automate a signal for a security analyst to act when a vulnerability is discovered.

> ***“We now need to automate a new approach to SOAR where we are not just reactive, but also positively introspective.”***

“Things have changed; we now need to automate a new approach to SOAR where we are not just reactive, but also positively introspective so that agents who have access to enterprise data and are told ‘go and look for something suspicious’ on a continual basis to see what kind of adversaries might be out there as we now move beyond traditional detection,” explains Rebeschini.

Rebeschini added that the foundational element here is that centralized security is still done the way it has always been done. We have always known that if we don’t have visibility into security logs, then operations can’t protect the business. That hasn’t changed. What has changed is who is asking the questions; we need to figure out how to use agents alongside humans in the whole process of detection.

## **It’s time to operationalize, prioritize & rationalize**

“We are right now working at the proof of concept (POC) level, with many companies looking to adopt agentic SecOps and the security data layer,” details Rebeschini. “As we look to operationalize this approach and move forward, we need to make sure that we are collecting from every relevant log source (meaning that we need to make sure there are no errors in which log sources are being ingested) and we also need to make sure that we are holding onto that log data long enough so that retention levels are appropriate. Equally, we need to make sure we are putting the right priority on each log source so that we know how important each element of the total stack is.”

This is a world of technology stacks where agents are running hundreds of queries across months of telemetry. But if several agents are doing that at once, how do we measure in a pilot or POC analysis whether any given set of added queries is improving investigations enough to justify the cost?

## **Beyond cost per query, focus on cost per correct answer**

“It’s more than just measuring cost per query; the team needs to focus on cost per correct answer and also factor in how long it took to get the result,” Rebeschini clarifies.

He explains that what his team is focused on at Hydrolix is making big data affordable from an analytics perspective using techniques like high compression to be able to hold onto data for longer. Now that we are moving to consider agents as the primary consumers of the data, we need to also make sure that agents have optimized access to the data layer, meaning they use the right model at the right time, and also use what Hydrolix is calling its Agent Gateway technology, which will allow it to assume that agents are the primary data consumers, and so make workloads more efficient, through techniques like data aggregation.

> ***“We need to know the difference between nothing was found because nothing happened versus nothing was found because nothing was there.”***

But how about scenarios when an agent reports that it found nothing? What should the SecOps team be able to see about the sources and time ranges it checked? How should the agent flag data it couldn’t access?

## **No news is not good news; no news is not enough news**

“Here we can say that when nothing is found, the security analyst should be able to see which sources were searched and see whether there is a data access problem, or see that data perhaps was deleted, or maybe discover that some of the fields in the logs were empty (perhaps through data corruption or some other reason), so we need to know the difference between nothing was found because nothing happened versus nothing was found because nothing was there.”

Thinking ahead then, if a DevOps and SecOps team keeps its current security tool loadout, but considers making just one single additional source of telemetry searchable at full fidelity for longer, how should it choose?

“The prioritization challenge here is something that every team encounters, but we also know there is no team out there that can ingest everything they need to,” qualifies Rebeschini. “Let’s say a team has an agreement with its SIEM vendor to ingest a given amount of data in any given day, so if they need to look at what their next log source should be… it’s a question of risk analysis so that the team moves to grasp the next most valuable source, which, from my own experience and what we see at Hydrolix, is very typically application logs because they are so front-line internal, user-facing, external customer-facing and therefore vulnerability-facing… but all agent-facing.”

This is also where the case for decoupling comes in. Right now, most security tools keep their own logs, each deciding how much data to keep, for how long and who gets to search it, and that call is usually tied to the vendor’s pricing. If that data is moved into its own shared layer, the decisions go back to the business. Then agents and analysts search the same full record and a team can switch security tools without losing its history.

## **The economics of autonomous investigations**

Taking stock of what is being proposed here (and if we accept the bulk of Rebeschini’s propositions), we can say that security architectures built for human analysts will have to change to cope with agents running investigations at machine speed, in parallel and at a cost the business can sustain.

We can also reasonably agree that an AI agent is only as good an investigator as the data it is allowed to see, however advanced the model behind it. If the security data layer does become foundational to the modern SOC, decoupling data infrastructure from security tools will enable greater visibility, longer retention and more effective AI-powered security operations.

So what should security teams do with this? First, start on the data foundation, before agents make calls on top of it. Teams that wait will likely carry today’s blind spots into automated decisions. An agent that says it found nothing, when the data was never there, isn’t giving an answer. And attackers aren’t going to wait while teams sort that out. For teams starting that work, Hydrolix sets out its approach in its [security data layer overview](https://hydrolix.io/solutions/security-data-layer/).

The post [The biggest barrier to agentic AI will be security data, not intelligence](https://thenewstack.io/agentic-ai-security-data/) appeared first on [The New Stack](https://thenewstack.io).