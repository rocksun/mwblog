![](https://cdn.thenewstack.io/media/2026/11/adad4c7e-runpod-billboard-768x1024.jpg)

[Runpod](https://www.runpod.io/) on Tuesday launched [Runpod Hybrid Cloud](https://www.runpod.io/hybrid-cloud), which brings the GPUs a company already owns or rents under Runpod’s orchestration layer. Developers deploy to those machines with the same tools they use on Runpod’s own cloud, with Runpod’s capacity only kicking in when needed.

Thanks to the global [GPU crunch](https://www.runpod.io/blog/the-gpu-supply-supercycle-is-here), AI teams now often run workloads across a variety of clouds and maybe a few racks of their own servers.

[Runpod](https://thenewstack.io/runpod-ai-infrastructure-reality/), which got its start offering up GPUs from its two [founders’ basements](https://www.runpod.io/blog/a-note-to-the-developers-who-built-runpod-with-us), wants to manage all of it.

![](https://cdn.thenewstack.io/media/2026/11/437c7550-runpod-hybrid-cloud-screenshot.png)

Runpod Hybrid Cloud. Credit: Runpod.

### A seller’s market

Runpod co-founder and CEO Zhen Lu tells *The New Stack* that we’re now in “more of a seller’s market for better or for worse.” The hyperscalers used to seem to have infinite compute, he notes. But now, providers decide how much you get and what you have to pay — and they don’t negotiate.

That, Lu says, has created a “very, very fragmented compute landscape” that most companies aren’t equipped to deal with. Teams that previously relied on a single hyperscaler now wonder, as he puts it, “why do I have suddenly 10 clouds and like 30 deployments?”

### Built in a basement

Runpod has lived with that kind of fragmentation since day one, Lu says, which puts it in a unique position to solve these issues for its customers.

Its first compute partners were other people with GPUs at home, so its software had to cope with consumer internet connections (and the “really, really crappy upload” that came with them) and whatever network setup a partner happened to have.

“So we ended up writing our own network layer, right?” Lu says. “We have our own overlay.”

Today, he stressed, Runpod treats even its [neocloud](https://thenewstack.io/?p=22816787) partners as bare-metal providers and doesn’t give them access to the operating system anymore. “What we found is that we’re way better at security than all of these people,” Lu says.

### How it works

Runpod Hybrid Cloud now brings that same layer to a customer’s own hardware. A host agent, installed with a single command, dials out to Runpod’s control plane over an encrypted overlay network, so there’s no need to open inbound ports.

Runpod verifies each machine and adds it to a pool that only that specific customer’s organization can see. Workloads run in standard containers and SSH still works. Customers can pull the agent whenever they want.

Runpod charges an annual fee for managing the hardware, which grows with the size of a customer’s fleet.

For now, Runpod engineers onboard each customer directly, and the list of early customers is short. Shared roles, budgets, and audit logs across owned and cloud capacity haven’t shipped yet.

Lu also pushes back on vendors that promise GPUs scattered across data centers can behave like one tightly networked cluster. “If you ultimately need a nine-node InfiniBand cluster, for example, then you should go try to procure a nine-node InfiniBand cluster,” he says.

### Not a neocloud

For a company that makes its money selling GPU hours, putting a customer’s own machines first is a bit of an odd move. When capacity is tight, Lu says, Runpod sometimes tells prospects to keep their existing hardware and run Runpod on top of it.

“Actually, we don’t care because we’re only doing the underlying capacity thing because we feel like developers need it,” he says.

Lu has “a lot of respect” for [CoreWeave](https://www.coreweave.com/), he says, but running a neocloud at that scale is “just not what I’m super interested in.”

The complaint Runpod hears a lot from customers and prospects, Lu says, is that their GPUs are “so freaking expensive, but they’re just sitting around doing nothing all the time.”

Indeed, [Cast AI’s analysis](https://cast.ai/reports/kubernetes-optimization-report/) of tens of thousands of Kubernetes clusters on AWS, Azure, and Google Cloud put average GPU utilization at just 5% earlier this year, while the [median on-demand price for an H100](https://getdeploying.com/gpu-price-index) is up about a third over the last 12 months. For companies that are already sitting on that much idle hardware, putting it to work may be an easier sell than signing up for yet another GPU reservation.

The post [Runpod can now manage the GPUs you already own](https://thenewstack.io/runpod-hybrid-cloud-gpus/) appeared first on [The New Stack](https://thenewstack.io).