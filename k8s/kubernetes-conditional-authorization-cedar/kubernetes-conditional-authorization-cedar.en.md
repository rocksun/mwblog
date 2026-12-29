![In this episode of The New Stack Podcast, recorded at KubeCon + CloudNativeCon 2026 in Salt Lake City, Nick Lucchesi speaks with Lucas Käldström, a senior applied scientist on AWS’ open source Cedar team, about conditional authorization and its implications for securing Kubernetes workloads and AI agents.](https://cdn.thenewstack.io/media/2026/12/8ef8b732-thumbnail-30-1024x576.png)

**A Kubernetes role can let a deployment bot update an application.** That’s useful right up until someone asks a more specific question. Can the bot update the deployment only if the change leaves privileged containers out of it? The verb is still *update*. The security implications depend on what’s in the request.

[Kubernetes 1.38](https://kubernetes.io/releases/1.38/), released on Wednesday, introduces [conditional authorization](https://www.kubernetes.dev/resources/keps/5681/) as an alpha feature. It lets an authorizer attach conditions to a request that Kubernetes can check later, once it can see the proposed change. For the deployment bot, that could mean permission to update the application only if the update leaves out privileged containers.

*The New Stack’s* Nick Lucchesi put that question to [Lucas Käldström](https://www.linkedin.com/in/luxas/), a senior applied scientist on [AWS’ open source Cedar](https://aws.amazon.com/about-aws/whats-new/2023/05/cedar-open-source-language-access-control/) team, at [KubeCon + CloudNativeCon](https://events.linuxfoundation.org/kubecon-cloudnativecon-north-america/) last month in Salt Lake City. Käldström started working on Kubernetes authorization before AI agents made it urgent to know just how much a piece of software can do on someone’s behalf. A longstanding request for finer-grained permissions caught his attention.

“It totally nerd sniped me,” Käldström told TNS.

## Check what you know, then check the object

Kubernetes role-based access control (RBAC) can grant permission to update deployments. Teams can pair it with validating admission policies or webhooks to inspect the proposed object. That works, but engineers have to piece together what’s allowed from rules expressed in different places.

Käldström used Cedar, a policy language, to build a [proof-of-concept authorizer](https://github.com/upbound/kubernetes-cedar-authorizer). It can start with details Kubernetes already knows, such as who made the request, what they want to do, and which namespace they’re targeting. Partial evaluation lets the authorizer resolve what it can with that information and defer any checks that depend on the object. The remaining conditions are checked during validation, after admission plugins have had a chance to modify the object.

“We keep going and try to do as much as we can,” Käldström says.

For the deployment bot, that means the authorization decision can account for the workload Kubernetes would actually admit. The developer can express the permission in terms of the change they’re willing to allow.

## Find the permission nobody meant to grant

Cedar’s automated reasoning tools let engineers ask questions about how policies behave together. Käldström gives the example of an agent that can read internal data and write to an external destination. Reviewing either permission in isolation can miss what becomes possible when the same agent has both. A mathematical solver can search for cases where those permissions line up and give the team a concrete example to examine.

“I won’t think of every possible case when it gets complicated, right?” Käldström told *TNS*.

The review gets trickier when the agent invokes a tool on a [Model Context Protocol (MCP)](https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro) server that uses its own credentials to talk to GitHub. The team has to account for what the caller can do directly and what the server can do on the caller’s behalf. A permissions review that stops at the first hop can miss the access the second hop adds.

In a separate experiment, Käldström’s [Cedar Woodpecker proof of concept](https://github.com/luxas/cedar-woodpecker) explores how to model those paths and check whether the combined permissions cross a boundary the team intended to enforce. The name comes from his observation that a woodpecker looks for the soft spot in a tree. There’s little reward in pecking at the strongest part when an easier route is available.

Watch the **full interview** on [*The New Stack’s* YouTube channel](https://www.youtube.com/@TheNewStack) for Käldström’s walkthrough of conditional authorization and his explanation of what teams could check before giving an agent another tool. The question he wants developers to ask is what adding that tool does to the permissions of the system as a whole.

The post [Kubernetes 1.38 conditional authorization, explained with Cedar](https://thenewstack.io/kubernetes-conditional-authorization-cedar/) appeared first on [The New Stack](https://thenewstack.io).