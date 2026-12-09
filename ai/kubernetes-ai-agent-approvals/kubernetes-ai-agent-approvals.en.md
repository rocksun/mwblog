**The Kubernetes dashboard is green.** The customer record is gone. For a CTO running AI agents in production, the question that keeps sleep at bay is whether the platform can catch an agent before it makes an irreversible change. Once the record is gone, a second question takes over. Can the team reconstruct how the agent got there?

A demo can show that an agent works with predictable inputs and people watching. Production adds real customers, more agents, and tools that can change the state of the business. The dashboard can tell you the pod is alive. It says little about the wisdom of issuing a refund.

VIDEO

[Deepak Goel](https://www.linkedin.com/in/deepakgoel9/), chief technology officer for cloud native at [Nutanix](https://www.nutanix.com/), has stayed up nights thinking about these issues. He took up both questions with *The New Stack’s* Nick Lucchesi at [KubeCon + CloudNativeCon](https://events.linuxfoundation.org/kubecon-cloudnativecon-north-america/) last month in Salt Lake City.

When TNS asked Goel if the probabilistic outcomes associated with LLMs keep CTOs up at night, he offered this: “They do, frankly, for now. And they do not [keep CTOs up at night] because of the outcome, but because of the system dependency. Can we catch them at the right time, before they make a significant change in the system that is irreversible?”

## Put the approval where the action happens

When does the human come in? Goel would decide when to involve a person by looking at the consequences of the proposed action. Low-risk work can run automatically. Actions with more significant consequences can run under policies that define what’s permitted and leave evidence for review. An irreversible action, or one with substantial business impact, calls for human approval before execution, he told TNS.

“A model with a confidence score of 99% could still be making a decision that is not aligned with the business intent,” Goel said.

Kubernetes can govern which services an agent can reach. Goel describes an agent gateway or router that sits between the agent and the tools exposed through a [Model Context Protocol (MCP)](https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro) server. It can inspect the requested tool call and apply a policy to that specific action.

An agent might be allowed to look up a customer record while a request to delete it or issue a refund requires prior approval. That distinction matters when both actions are available through the same service.

## Follow the agent’s decision

If an agent changes the wrong record, Goel would start with the context the agent received. Which model did it call, and what did it return? Which tool did it invoke? The trail should give investigators enough evidence to follow the chain from the initial request to the action that changed the record.

“What was the context given to that agent, what models were called, what were the responses of those models, and what tools were invoked?” Goel asked.

Goel puts the application or agent team in charge of that investigation because it understands the workflow and can make sense of the model and tool responses. The platform team brings infrastructure logs, audit records, and other evidence. A useful postmortem needs both views. A successful API call confirms that a service accepted the request. The agent’s trace can help explain why it made the request in the first place.

Before extending a deployment to other teams, Goel wants a repeatable way to deploy and upgrade agents, observe their actions and recover from errors. He describes [Nutanix Kubernetes Platform’s](https://www.nutanix.com/products/kubernetes-management-platform) curated catalog as a way to reduce the work of integrating and validating infrastructure components. Teams still have to agree on what a successful run looks like and where someone needs to sign off.

Goel expects agents to have distinct identities and permissions, with gateways and policy enforcement becoming standard platform capabilities.

“They would have their own policy authorizations,” Goel says.

Watch the **full interview** on [*The New Stack’s* YouTube channel](https://www.youtube.com/@TheNewStack) for Goel’s take on when to require approval, who should lead an investigation, and what platform teams need in place before the next group asks to put an agent into production.

[YOUTUBE.COM/THENEWSTACK

Tech moves fast, don't miss an episode. Subscribe to our YouTube
channel to stream all our podcasts, interviews, demos, and more.

SUBSCRIBE](https://youtube.com/thenewstack?sub_confirmation=1)

Group
Created with Sketch.

[![](https://thenewstack.io/wp-content/uploads/2024/09/314a85cc-cropped-89f126f8-chrisp-600x600.png)

Chris J. Preimesberger, a contributing writer/editor at several publications since June 2021, is former editor in chief of eWEEK. He was responsible for the publication's coverage for a decade (2011-2021). In his 16 years and more than 5,000 articles at...

Read more from Chris J. Preimesberger](https://thenewstack.io/author/chris-j-preimesberger/)