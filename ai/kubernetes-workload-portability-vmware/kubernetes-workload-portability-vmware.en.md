![In this episode of The New Stack Podcast, recorded at KubeCon + CloudNativeCon in Salt Lake City, Dilpreet Bindra, senior director of engineering for VMware Cloud Foundation at Broadcom, discusses how industry-wide collaboration is helping make Kubernetes more enterprise-ready.](https://cdn.thenewstack.io/media/2026/11/770bd484-thumbnail-27-1024x576.png)

**A major airline wanted developers to have the same experience** deploying to [Amazon EKS](https://aws.amazon.com/pm/eks/) in the cloud and to [VMware’s vSphere Kubernetes Service (VKS)](https://www.vmware.com/products/cloud-infrastructure/vsphere-kubernetes-service) on-premises. It already had a CI/CD pipeline in [Harness](https://www.harness.io/). The sticking point was making the authentication workflow feel the same in both places. Kubernetes was already on both sides of the move. But the credentials still needed their own travel arrangements.

VIDEO

[Dilpreet Bindra](https://www.linkedin.com/in/dbindra), senior director of engineering for [VMware Cloud Foundation at Broadcom](https://www.vmware.com/products/cloud-infrastructure/vmware-cloud-foundation), told that story in an interview with *The New Stack’s* Nick Lucchesi at the recent [KubeCon + CloudNativeCon](https://events.linuxfoundation.org/kubecon-cloudnativecon-north-america/) in Salt Lake City. Broadcom worked with the airline and Harness to make the tooling behave consistently across the two environments. It’s a practical example of how much portability depends on the systems an application relies on before it even starts.

## Make workload validation reusable

Software vendors often certify their applications separately for different Kubernetes distributions. Bindra says Broadcom/VMware’s testing suggests that applications generally run across distributions, though specific differences can still trip them up.

“There are specific differences across each one of them that make that application portability challenging,” Dindra told TNS*.*

That’s the problem a [CNCF](https://www.cncf.io/) working group on Kubernetes workload conformance is trying to address. The aim is to establish a common basis for validating application behavior across environments. For software vendors, shared checks could reduce repeated certification work. For developers and platform teams, they could make it easier to judge what an application needs before adding a new deployment target, Bindra says.

Bindra sees a similar opportunity for virtual machines. [VMware’s VM Operator](https://techdocs.broadcom.com/us/en/vmware-cis/vsphere/vsphere-supervisor/8-0/vsphere-supervisor-services-and-workloads-8-0/deploying-and-managing-virtual-machines-in-vsphere-iaas-control-plane.html) gave developers a Kubernetes-style API for provisioning vSphere VMs, so they could describe a VM in YAML and manage its deployment through GitOps.

> “We just built a native VM API for Kubernetes.”

The VM API project grew out of that work and entered the CNCF Sandbox.

“We just built a native VM API for Kubernetes,” Bindra says.

A common API could give developers a familiar way to request and configure VMs across environments. Bindra imagines a team prototyping a VM-based workload in the cloud and moving it to production on-premises, or doing the reverse. The project’s goal is to make that workflow easier while letting developers use capabilities specific to the underlying infrastructure.

## Bring the data and the guardrails

The conversation then turns to what happens when the workload has data worth keeping. Bindra describes work in the [Velero 1.19 release candidate](https://velero.io/docs/v1.19/upgrade-to-1.19/) to back up changed blocks within files. Copying a smaller set of changes can shorten a backup and reduce its impact on a running application. He also discusses work on a Kubernetes-native interface for object storage, where a shared way to request storage can help teams work with different providers.

AI agents introduce another portability question: An agent’s runtime needs to account for the compute and network access appropriate to its task.

> “You want to focus the governance of that agent on the exact thing that that agent is supposed to achieve.”

Bindra discusses VMs and microVMs as possible foundations for isolation and describes how explicit workflow steps could give teams a way to check an agent’s behavior as it runs.

“You want to focus the governance of that agent on the exact thing that that agent is supposed to achieve,” Bindra told *TNS*.

Watch the **full interview** on [*The New Stack’s* YouTube channel](https://www.youtube.com/@TheNewStack) for Bindra’s account of working with an airline to align its pipelines, why he thinks a common VM API belongs in Kubernetes, and how VMware’s experience with VM backups informed its work on Velero. Lucchesi also asks what agent workflows might look like a year from now, when a portable workload may need to carry a well-defined set of checks along with it.

The post [Bridging the hybrid gap: How Broadcom and Kubernetes are tackling workload portability](https://thenewstack.io/kubernetes-workload-portability-vmware/) appeared first on [The New Stack](https://thenewstack.io).