![In this episode of The New Stack podcast, Paul Zerdilas Herrera of Nutanix discusses the complexities of Kubernetes management, the importance of staying close to upstream Kubernetes and the benefits of running containers and virtual machines (VMs) on shared infrastructure.](https://cdn.thenewstack.io/media/2026/12/396f9085-paul-zerdilas-herrera_-cloud-native-ai-architect-1024x576.png)

You’ve installed Kubernetes. Now comes everything else. On The New Stack’s podcast, we sat down with Nutanix’s Paul Zerdilas Herrera to dig into why teams struggle to maintain their Kubernetes clusters, the importance of ‘pure upstream,’ and why your containers and VMs should share infrastructure.

## The Kubernetes add-on trap

It’s easy to get Kubernetes up and running. Over time, however, teams “start adding things on top” of their Kubernetes cluster, like tools for “monitoring, for backups, for certificates, for GitOps, for security policies,” Zerdilas Herrera says.

VIDEO

What’s the problem with a few add-ons? Teams can quickly stack dozens of open-source tools on top of Kubernetes, leading to an update nightmare. Kubernetes itself gets refreshed three times each year, making the add-on update saga a recurring affair.

Over time, that previously healthy Kubernetes install starts to degrade. Why do teams fall into such an obvious trap? Because it’s trivial to find new tools to append to Kubernetes, Zerdilas Herrera argues.

The richness of the open-source world is therefore a real driver of companies discovering that they now need to test, validate, ensure compatibility with, and maintain a heterogeneous mix of software products that may not play nicely with one another atop their Kubernetes cluster.

## Should you go it alone?

Does all that mean no one should go it alone with Kubernetes and instead turn to a vendor to handle the complexity?

Zerdilas Herrera, after admitting he works for a company that offers Kubernetes services (Nutanix Kubernetes Platform), said the answer isn’t necessarily yes.

“If the platform you are building is the product,” he said, “and you have a dedicated team [with] a lot of experience,” then you might want to roll your own Kubernetes instance. Everyone else might be better served with some help.

How should you choose a vendor if you fall into the latter camp? Pay attention to whether or not you are signing up with a provider that is ‘pure upstream,’ or not. Sticking close to vanilla helps avoid vendor lock-in, of course, which matters in today’s high-velocity technology business.

## VMs and Kubernetes together

Finally, virtual machines. The rise of agents has boosted the venerable CPU, and it’s doing the same for VMs. Zerdilas Herrera reckons that companies should run VMs and Kubernetes on the same infra. Why? So that one team can manage the hardware for both – and as teams are already running Kubernetes on top of VMs, why separate them?

No matter where you are in your Kubernetes journey, Zerdilas Herrera has ideas for you. Hit play, and let’s have some fun!

The post [Deploying durable Kubernetes in the AI era](https://thenewstack.io/kubernetes-cluster-maintenance-nutanix/) appeared first on [The New Stack](https://thenewstack.io).