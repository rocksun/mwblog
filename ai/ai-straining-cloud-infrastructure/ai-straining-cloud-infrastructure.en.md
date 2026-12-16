![Abstract black and white geometric wireframe fracturing under pressure, illustrating AI strain on cloud infrastructure.](https://cdn.thenewstack.io/media/2026/12/29418486-yianni-mathioudakis-jyic0sfjswk-unsplash-1024x550.jpg)

Over the past month, *The New Stack* recorded podcast interviews at two conferences: AGNTCon + MCPCon in San Jose, California, and KubeCon + CloudNativeCon North America in Salt Lake City. A decade of cloud native work gave developers stable, mostly boring infrastructure. AI workloads are testing it in new ways: scarce GPUs, exploding telemetry, agents that need identities and data that companies suddenly want back on their own hardware.

We asked the people running and building that infrastructure where it’s under the most pressure. Here are 11 of their answers.

## Sajjan Gundapunnedi, senior engineering manager, Amazon EKS, AWS

“[Demand for GPU capacity](https://thenewstack.io/ai-cloud-taxonomy-2026/) or any accelerated capacity is outpacing supply everywhere. So the real question isn’t just how you get the capacity; it’s also how do you make the most of the ones you’ve got. … I don’t see the scarcity problem being solved. I think supply will always trail demand.”

> “The real question isn’t just how you get the capacity; it’s also how do you make the most of the ones you’ve got. I think supply will always trail demand.”

*Watch the full interview:* [*Getting a GPU is only the beginning. Ask AWS EKS.*](https://www.youtube.com/watch?v=9_P9h3iI3yM)

## Dan Garfield, VP of open source, Octopus Deploy

“The first casualty was GitHub. Suddenly, GitHub was going down all the time. Well, what was happening? Well, people were just checking in a lot more code. … It’s like this giant wave crashing over that service. Well, the wave keeps moving. What’s the next thing that gets impacted? It’s CI.”

*Watch the full interview:* [*AI is flooding the software pipeline. Octopus Deploy says CD is the next bottleneck*](https://www.youtube.com/watch?v=qc94J4nL4qE)

## Shahar Azulay, CEO and co-founder, groundcover

“Their telemetry was exploding, doubling every year because of the complexity, innovation and obscurity introduced by the cloud. … So they were paying for this data in their current observability vendor, which was basically over time renting their data back to them in greater, greater scales, and value started stagnating.”

*Watch the full interview:* [*Why groundcover’s CEO says agents are the power users of observability*](https://www.youtube.com/watch?v=HiJVR8n1CYE)

## Robert Hodges, senior vice president of real-time analytics, EDB

“Companies are now very, very paranoid about their data getting into the training sets of, you know, of OpenAI, for example. And so what they want to do, they want to bring the data home. That means that the database needs to run at home as well, inside the network.”

*Watch the full interview:* [*“The data layer is very sticky”: EDB on why AI agents still need trusted databases*](https://www.youtube.com/watch?v=G0eW8LSplkc)

## Bianca Lewis, executive director, OpenSearch Software Foundation

“Total cost of ownership is not how much it’s a cost to me to run the platform or pay the vendor anymore. It’s also if I don’t have [sovereignty of my data](https://thenewstack.io/enterprise-ai-agent-governance/) infrastructure, how much it would cost me to re-architecture everything. And those costs are staggering when they’re broken down.”

*Watch the full interview:* [*“We are not querying like humans anymore”: OpenSearch’s Bianca Lewis on why AI agents fail*](https://www.youtube.com/watch?v=GC58GOJk1Qc)

## Jeu George, co-founder and CEO, Orkes

“When do AI agents and LLM models become useful? When they have data. Data for enterprises stay inside companies’ cloud infrastructures. They want to keep it safe and secure.”

*Watch the full interview:* [*How Orkes ParticleDB turns an impressive demo into a remarkable application*](https://www.youtube.com/watch?v=JLpOzs1zFjE)

## Sean O’Dell, developer experience, Dynatrace

“Are we going to go build something to [run AI workloads on](https://thenewstack.io/5-tech-predictions-for-2026-from-ai-inference-to-kubernetes/) beyond Kubernetes? Maybe eventually, but without Kubernetes, I don’t think we would have seen the proliferation of AI.”

> “Are we going to go build something to run AI workloads on beyond Kubernetes? Maybe eventually, but without Kubernetes, I don’t think we would have seen the proliferation of AI.”

*Watch the full interview:* [*Dynatrace unveils its AI observability playbook at KubeCon*](https://www.youtube.com/watch?v=k_f4tvbZPiM)

## Manik Surtani, co-founder and CTO, Agentic AI Foundation

“The stack isn’t really well defined. It’s not like the cloud stack and CNCF or what have you, where it’s very, very clearly defined as to what pieces you need to run something like that, cloud infrastructure, right? It’s not the case here. And the reason why is because it’s a really, really young space.”

*Watch the full interview:* [*“Be ready for change”: AAIF’s CTO on why the agent stack won’t settle*](https://www.youtube.com/watch?v=KY7oz7qOpXI)

## Boris Kurktchiev, field CTO, Teleport

“What you end up having is thinking that, oh, I have an Entra or I have a centralized directory, and that means that I have identity. But in reality, I have 300 tools that have their own understanding of an identity and how other things will access it.”

*Watch the full interview:* [*“Sandboxing AI agents isn’t enough”: Teleport’s Boris Kurktchiev on securing autonomous AI*](https://www.youtube.com/watch?v=kBrNFSAWmKE)

## Mike Chambers, senior AI developer experience engineer, AWS

“Do I actually want my agent to then, or the agentic harness code to then, go away to my long-term memory and say, he’s just said hello. Is there some really important memory we should have for hello? Probably not, right? And so it’s wasting cycles.”

*Watch the full interview:* [*Does your AI agent need an LLM to decide what to do next?*](https://www.youtube.com/watch?v=AiC47db6eEA)

## Todd Willey, chief architect, EDB

“It used to be desktops under people’s desks running server software. Now it’s going to be my agents running it in the cloud.”

*Watch the full interview:* [*“The data layer is very sticky”: EDB on why AI agents still need trusted databases*](https://www.youtube.com/watch?v=G0eW8LSplkc)

Watch all of our recent interviews on *The New Stack*‘s YouTube channel, and subscribe so you don’t miss the next ones.

The post [“Supply will always trail demand”: 11 leaders on AI’s pressure on cloud infrastructure](https://thenewstack.io/ai-straining-cloud-infrastructure/) appeared first on [The New Stack](https://thenewstack.io).