![In this episode of The New Stack Podcast, recorded at KubeCon + CloudNativeCon North America 2026 in Salt Lake City, Mark, senior director of product marketing for VMware Cloud Foundation (VCF) at Broadcom, discusses the benefits of running virtual machines, containers and AI workloads on a unified private cloud platform.](https://cdn.thenewstack.io/media/2026/11/53dcd10c-thumbnail-21-1024x576.png)

**A developer who needs two containers** to test a change or modification has a different problem from a platform engineer running an application across several Kubernetes clusters.

Both need infrastructure, preferably before the ticket asking for it becomes old enough to have a birthday. [Broadcom’s](https://www.broadcom.com/) pitch for [VMware Cloud Foundation](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-5-2-and-earlier/5-2/getting-started-with-vcf-5-2/natively-integrated-stack.html) is that the same private cloud can serve both teams, along with the people who still need virtual machines.

VIDEO

In an interview recorded recently at [KubeCon + CloudNativeCon 2026](https://events.linuxfoundation.org/kubecon-cloudnativecon-north-america/) in Salt Lake City, *The New Stack’s* Nick Lucchesi asked [Mark Chuang](https://www.linkedin.com/in/chuangmark/), senior director of product marketing for VMware Cloud Foundation at Broadcom, what developers and operators notice when they mix a cocktail of VMs, containers, and AI workloads onto one platform.

> “They get a public cloud-like experience when it comes to self-service.”

“They get a public cloud-like experience when it comes to self-service,” Chuang told TNS, starting with the experience of asking for resources. “Platform teams still set the policies that govern those resources.”

This indeed matters when an AI application depends on services running in both containers and VMs. Operators can apply common security policies, manage the lifecycle of those workloads, and decide where they run. Developers can use self-service to get the infrastructure they need and continue working with their existing CI/CD tools, Chuang said.

## How much orchestration do you need?

Chuang describes direct container deployment as an option for lightweight edge applications or quick developer checks. Kubernetes makes sense when an application needs automated orchestration across clusters. For a team testing a small change, spinning up a couple of containers directly can save setup work. For a platform team, both approaches fit into the same operating environment.

Lucchesi also asks what Broadcom means when it says a partner application has been validated for [vSphere Kubernetes Service (VKS)](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-service-administration-and-development/9-1/managing-vsphere-kubernetes-service/installing-and-upgrading-the-tkg-service/using-the-tkg-serivce.html). Chuang explains that Broadcom provides test environments and automated tools, while the software vendors define the tests appropriate to their applications.

> “We’re just trying to lighten some of the load that’s on the plate of our customers.”

The checks can cover initial deployment, recovery from failure, security, and even a clean uninstall. Broadcom reviews the results, and partners use them to produce reference architectures and technical guidance.

“We’re just trying to lighten some of the load that’s on the plate of our customers,” Chuang said.

What if an update breaks a partner application anyway? Chuang says customers can contact either Broadcom or the software vendor. If they call Broadcom, its support team starts by trying to determine whether the problem came from the platform or the application update. That’s a practical detail for a developer who knows exactly when something stopped working and has several plausible explanations.

Broadcom also packages frequently used tools such as Prometheus, Argo CD and Harbor as VKS add-ons. Chuang says the company looks at usage and customer feedback when deciding what to include. Handling installation and updates through VKS takes work off teams that would otherwise have to maintain those integrations themselves.

The conversation touches on a change Chuang has noticed among customers. Some are increasingly willing to accept a curated set of tools if it gets them to a working environment faster.

> “Is it a storage issue? Is it a network issue? Is it a CPU contention issue?”

TNS also asked Chuang which job a private cloud might take off an operator’s hands a year from now. Chuang’s answer starts with a familiar complaint about a slow application.

“Is it a storage issue? Is it a network issue? Is it a CPU contention issue?” Chuang asked, rhetorically. A year from now, Chuang expects AI to do more of the diagnostic work across those layers.

**Watch the full interview** on [*The New Stack’s* YouTube channel](https://www.youtube.com/@TheNewStack) for his take on what that could look like, what partner validation actually buys a developer, and why the quickest path to testing a container sometimes starts with a smaller deployment.

The post [A year from now, VMware wants AI troubleshooting your private cloud](https://thenewstack.io/vmware-private-cloud-kubernetes/) appeared first on [The New Stack](https://thenewstack.io).