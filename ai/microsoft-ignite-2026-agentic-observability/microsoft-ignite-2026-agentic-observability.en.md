![Microsoft logo on the keynote stage at Ignite 2026.](https://cdn.thenewstack.io/media/2026/11/110a2c7f-microsoft-logo-ignite-26-1024x768.jpg)

**The most in-demand tech jobs** have consistently been security and site reliability engineers. It’s not just about headcount, but a real structural skills deficit. There have simply never been enough experienced people for these specialized roles.

To make matters worse, [AI agents](https://thenewstack.io/ai-agents/) can now scan code, write exploits, and execute attacks autonomously, shrinking the gap between finding a flaw and exploiting it to well under 15 minutes on average, while vulnerabilities continue to grow exponentially. Investment in [observability](https://thenewstack.io/observability/) is more essential than ever.

Fortunately, AI also brings opportunity. [Conversational AI can help upskill](https://aiskillsnavigator.microsoft.com/en-us) other tech workers in the art, science, and business of quality and security incident response. At the same time, agentic AI is very effective in root cause analysis and supporting a shift from reactive to proactive incident management.

There’s no doubt this was on the minds of everyone I talked to on the floor of [Microsoft Ignite 2026](https://ignite.microsoft.com/en-US/sessions). Sure, they were more excited to be the first to play with the just-announced features and to earn some [free certifications](https://learn.microsoft.com/en-us/training/topics/ignite/microsoft-ignite-2026-certification-registration), but they seemed most relieved to hear the news about observability. Because frankly, security has always been important and feels more urgent than ever, but many developers haven’t wanted to worry about it all the time.

One of the key themes of this year’s Ignite was observability at every layer of the enterprise tech stack. Because when AI and agents scale across functions and organizations, now more than ever, trust, visibility, and security are key to not only technical but business strategy. From the Agent 365 control plane extending governance to agents and the Perception agentic security system, through business analytics and FinOps, Microsoft aims to solve this enterprise challenge with a full offering based on your organization’s unique IQ.

Notably, human engineers remain at the center of this enterprise security strategy, as human ambition, intelligence, and trust were the pillars of the event.

## What is your org’s IQ with AI?

When AI can achieve almost anything, the real unique value proposition comes from your data and the decisions it drives. Context is crucial.

Launched as a unified platform at Ignite, [Microsoft IQ](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/work-iq) prevents organizations from rebuilding business context separately for each agent. IQ packages organizational context into four layers:

* **Work IQ**: Signals from how people work, including emails, meetings, chats, files, and CRM and ERP records.
* **Fabric IQ**: Business metrics, semantic models, rules, and operational data from platforms like Azure, Amazon Web Services (AWS), and Snowflake all feed into OneLake.
* **Foundry IQ**: Curated institutional knowledge, policies, and indexed docs.
* **Web IQ**: External, low-latency, token-efficient live web grounding, isolated from proprietary data.

IQ pairs with [Microsoft AI (MAI) models](https://thenewstack.io/microsoft-mai-code-2/) to provide the unique enterprise data context and underlying intelligence that [Agent 365 Enterprise](https://www.microsoft.com/en-gb/microsoft-365/microsoft-365-enterprise) then governs, routes, and meters.

## Human agents shouldn’t work agentic hours

One promise of AI has been that agents will work 24/7, 365, so your teams don’t have to. And, if somebody’s woken up, it won’t be false alarms or low-hanging fruit. Now, more than ever, SREs and security engineers should feel their work is impactful.

Microsoft’s always-on offering is Agent 365, a centralized observability and control plane already managing more than 50 million AI agents across Microsoft and third-party platforms like OpenAI, Anthropic, AWS, Databricks, Snowflake, and Salesforce.

AT&T is an early adopter of Agent 365, with currently 60,000 agents onboarded. One demoed at Ignite is the wireless sales agent, which helps human sales agents recommend the right plan to customers. In the background, Agent 365 gives this agent a unique identity in [Microsoft’s authentication platform, Entra](https://techcommunity.microsoft.com/blog/appsonazureblog/what-is-microsoft-entra-and-why-use-it/4262826), so that admins can govern it like any other user.

Then, every tool, resource, human user, and AI model feeds into an agentic map, which uses red lines to highlight exceptions and errors, making it easier to troubleshoot down to the agent and its connections. The Action Center within Agent 365 then brings together all this data, grouping and prioritizing alerts before suggesting next steps. This includes alerts and customizable cleanup for forgotten agents.

“This ontology is incredibly important because when you’re operating agents at scale, you need to know both what they are doing and what they shouldn’t be doing, matching the intent of the agent against the actual results of what it’s performing, so that you can take the appropriate actions across the enterprise,” explains AT&T’s CTO [Jeremy Legg](https://www.linkedin.com/in/jeremylegg/) on the Ignite keynote stage.

“Forgotten agents can become rogue agents. Think of them as digital employees. How do you monitor what they’re doing, knowing that they maintain levels of access into your systems, your privileges, your access layers, your authentications?” he continues. “So you have to have the observability associated with those and be able to take automated actions at scale so that you can both manage the cybersecurity side of it, as well as your costs.”

Whether unique or a sign of a trend for 2027, [Agent 365 includes cost management and business analytics](https://techcommunity.microsoft.com/blog/ai-finops-blog/introducing-microsoft-agent-365-business-analytics-turn-ai-investment-into-busin/4574149) for both Microsoft and connected non-Microsoft AI workloads, in a bold effort toward tying AI spend to real business use cases. Agent 365 Business Analytics is currently included in the [Frontier tenant-managed early access program](https://www.microsoft.com/en-us/copilot/resources/frontier-it-admins). It connects spend and usage to business value across more than 6,000 business use cases, tracking metrics like assisted hours, dollar value, success rates, and customer satisfaction. This includes the much-talked-about public preview of [Copilotforce](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/salesforce-admin-published-federated-connector), which brings customer data, actions, and live CRM context via the Salesforce Model Context Protocol (MCP) right into Copilot.

“For all of you CTOs and CIOs out there, this feature is the one that you use to please your CFOs. How many times have you been asked about token costs?” Legg remarks. “You need to have visibility back to the business so that there’s transparency not only about what the costs are, but also the benefits and the revenue that you’re generating for the company. You don’t want to guess at those numbers.”

## How does AI perceive your systems?

“We are on a mission to put the same technology attackers responsibly are using into the hands of defenders,” [Aleš Holeček](https://www.linkedin.com/in/ale%C5%A1-hole%C4%8Dek/), president and chief security architect, says, introducing Microsoft’s cybersecurity stack built for AI — including [Defender](https://www.microsoft.com/en-gb/microsoft-365/microsoft-defender-for-individuals), Entra, [Purview](https://learn.microsoft.com/en-us/purview/purview), and [Sentinel](https://learn.microsoft.com/en-us/azure/sentinel/overview), alongside 500 security “connectors” — during the Ignite keynote. “But detection is not enough. When under attack, you need to act at machine speed, and that’s what the actuators in our security portfolio do.”

The result? More than 165 trillion signals every day. But of course, that alone would only add to the un-actionable cacophony SREs and security engineers already hear.

Now generally available, [Microsoft Perception](https://www.microsoft.com/en-gb/security/business/microsoft-perception-agentic-system) is the new agentic security system, built on a combination of Microsoft’s and an individual organization’s threat intelligence that, Holeček explains, then launches red, blue, and green agentic teams that mimic human teams to respond in a “real-time, token-efficient security context that agents can reason over and act on. Every day, we evaluate this context for precision and recall, so agents can act on what matters. At the top of the stack are the agents, the harness, and the models. Specialized agents work together to deliver protection and security outcomes.”

Green teams are the fixers. Microsoft corporate VP of AI security David Weston explains how engineers can create playbooks for teams of agents to follow, which allows visibility into time and cost control. At Ignite, he demoed his favorite playbook, which includes a threat intelligence agent, a recon agent, and a web app pen test agent that detects, authors, and postures.

“This all comes together to do sophisticated work in a really simple way,” Weston remarks. “I call [this] the Frontier Engineer’s Inbox. This is a kanban board where you can manage agents, see which ones require human-in-the-loop or human input, delegate tasks, and understand. And just as important, we have our FinOps dashboard, which shows which agents ran, what they cost, and, most importantly, the outcomes. And this is all propagated in Agent 365.”

In preview, both Perception and Agent 365 come with Dynamic Agent Risk for every managed agent, including local ones. This particular agent brings together runtime, exposure, and potential blast radius to recalculate risk per agent in real time. It also brings related incidents together in a single dashboard. Traditionally, AI security alerts are siloed from standard security workflows. Still, Dynamic Agent Risk links incidents across teams and the Microsoft suite, enabling investigation where teams already work and continuous mapping of impact and blast radius.

As security and site reliability engineers face more challenges than ever, it’s important to customize workflows and increase visibility into the tools they already use — not add to their cognitive load by forcing them to adapt to new tools. The future of agentic observability in 2027 depends on enabling humans to hear above the noise to manage risk across the enterprise stack.

## From single prompt to autonomous fleet

The tech industry has quickly moved from prompt engineering to overseeing agentic fleets. With that, Copilot has evolved from QnA to handing off complex, cross-app tasks to [Cowork](https://www.microsoft.com/en/copilot/features/cowork).

This Copilot feature, which Microsoft employees were most excited about at Ignite, performs multi-step delegation with parallel subagents and switch models. Even non-developer Softies talked about spinning up PowerPoint presentations, dashboards, and trackers with Cowork; several told me it was key to getting the about 20,000-person event up and running smoothly—despite crazy-for-San Francisco weather.

Of course, without visibility, these citizen developer-built apps and agents become just another shadow IT risk. By tying Copilot Code to Copilot Managed Runtime, Entra identities, and the Agent 265 registry, each app and agent has a human owner, with lifecycle governance and audit trails.

Plus, all these agentic tasks run continuously in the background with Autopilot running for your team 24/7 — with its own distinct Entra agent ID to enforce least-privilege access, a central Action Center to inspect Autopilot’s routines, flag irregular behavior, and pause immediately.

Behind the scenes sits [Microsoft Foundry](https://azure.microsoft.com/en-gb/products/ai-foundry), which CEO Satya Nadella calls a production factory for modern engineering, as we move from individual software artifacts to whole factories that continuously produce, test, and refine agents, closing the pilot-to-production gap. Foundry sits atop [Azure Kubernetes Service (AKS)](https://azure.microsoft.com/en-gb/products/kubernetes-service) for hardened, isolated infrastructure, letting individuals, teams, and whole organizations run models and agents at scale without sacrificing control.

Because proactive work demands proactive defense across your organization.

## ICYMI: Top demos from this year’s Ignite

Of course, everyone wants to see this all in action. Here are the most popular demos from the 2026 broadcast that we think *The New Stack* readers will want to watch:

Still got FOMO? You can watch much of the event — and a bit of our hilarious livestream commentary — [on demand now](https://ignite.microsoft.com/en-US/sessions). You can also sign up to be the first to know when the [2027 Microsoft Build](https://build.microsoft.com/en-US/home) is, so you don’t miss the next one.

The post [Microsoft takes on the challenge of governing AI agents at scale](https://thenewstack.io/microsoft-ignite-2026-agentic-observability/) appeared first on [The New Stack](https://thenewstack.io).