![Abstract 3D render of orange and coral tiles stacked in shifting layers, evoking modular container image layers](https://cdn.thenewstack.io/media/2026/12/35016755-osarugue-igbinoba-kzrjuttxvpa-unsplash-1024x576.jpg)

**Developers rely on container images** from third-party software publishers throughout the application development lifecycle. Teams need access to trusted container images with visibility into security findings early in development to reduce the risk of security issues disrupting their build and deployment pipelines. Premium container images give teams additional options to meet their security and operational requirements.

Today, premium container content is distributed across multiple registries, requiring teams to manage separate registry credentials, vendor billing relationships, and security assessments. Technical evaluation, procurement, security approval, and distribution happen separately, extending the time from purchase to pull from days for smaller teams to weeks or months for enterprises. Platform teams also maintain custom synchronization tools, such as AWS Lambda functions and manual pull-and-mirror workflows, to bring third-party images into their private Amazon Elastic Container Registry (Amazon ECR) registries.

## **One registry for both free and premium content**

Amazon ECR Public now supports premium repositories, enabling software publishers to sell and distribute premium container content through the same registry they use for free public content. Premium repositories support AWS container customers, from enterprises to small teams and individual developers**.** With premium repositories, developers, platform engineers, security engineers, and DevSecOps engineers can discover, evaluate, purchase, and pull premium container images directly from the Amazon ECR Public Gallery. Teams can use their existing container tools and workflows, manage access through AWS Identity and Access Management (IAM) policies, and keep premium images in sync with their private registries using Amazon ECR pull-through cache. Amazon ECR Public scans premium images with Amazon Inspector and makes findings available in the gallery before and after purchase.

![](https://cdn.thenewstack.io/media/2026/12/88d1a558-screenshot-2026-12-10-at-12.26.13-1024x463.png)





*Click to image to enlarge.*

> “Teams want security that lives inside the tools they already run, and for most of our customers that means AWS, where their containers are stored, deployed, and managed. Until now, getting Echo’s continuously patched, drop-in images into Amazon ECR meant connecting from our registry into theirs. With Amazon ECR Public, they pull Echo straight from the registry they already use, making the secure choice also the easy, native, default one.”  
> —Nurit Bielorai, Head of Product at Echo

## **Simplify premium image operations**

Teams can discover, purchase, access, and update premium container images using their existing AWS billing and container workflows. Developers purchase premium products directly from the Amazon ECR Public Gallery and can pull images immediately after purchase. AWS Marketplace handles pricing, offers, and billing, while Amazon ECR handles entitlement checks on pull. With Amazon ECR pull-through cache, platform teams can automatically keep premium images in sync with their private Amazon ECR registries, eliminating the need for custom synchronization tools and manual image copying.

![](https://cdn.thenewstack.io/media/2026/12/7fb408ef-screenshot-2026-12-10-at-12.26.38-1024x469.png)





*Click to image to enlarge.*

![](https://cdn.thenewstack.io/media/2026/12/995a0449-screenshot-2026-12-10-at-12.26.54-1024x540.png)





*Click to image to enlarge.*

> “Teams running on AWS want to adopt hardened images as easily as the rest of their stack, without waiting on a lengthy procurement cycle. By offering premium Docker Hardened Images through Amazon ECR Public, we meet customers where they already build and deploy, so they can use the AWS account and tooling they already trust and skip the extra registry setup.”  
>   
> —Nate Bittinger, Vice President, Engineering at Docker

## **Rely on trusted registry infrastructure**

Amazon ECR Public distributes premium images through the same registry developers already use for free public content. Developers can pull and pin premium images using their existing container tools and pipelines. Amazon ECR Public checks entitlements on every pull and stops access when a contract ends. Teams use IAM policies to control which principals can pull premium images, consistent with the access model they use across AWS. Platform teams can manage free and premium content using a common set of registry controls.

> “ScaleOps is now available through premium repositories in Amazon ECR Public. Platform teams pull ScaleOps with the AWS identity, billing, and governance they already use, then autonomously orchestrate the CPU, memory, and GPU under every agent, model, and application they run, in production and in real time.”  
>   
> —Peter Irwin, VP of Partnerships & Alliances at AWS

## **Verify security posture before purchase**

Amazon ECR Public scans every premium image with Amazon Inspector and displays findings in the Amazon ECR Public Gallery. Developers and security teams can review an image’s security posture before purchase, then recheck regularly at no additional cost. Security teams can use these findings to evaluate, approve, and monitor premium images without running separate scans before approval.

*Note: The screenshots below contain sample data for illustrative purposes. This repository and related images do not belong to an actual publisher. To view live data for purchasable images, please visit any premium repository on gallery.ecr.aws.*

![](https://cdn.thenewstack.io/media/2026/12/bc4937c8-screenshot-2026-12-10-at-12.27.12-1024x467.png)





*Click to image to enlarge.*

![](https://cdn.thenewstack.io/media/2026/12/c9bd7b16-screenshot-2026-12-10-at-12.27.35-1024x645.png)





*Click to image to enlarge.*

> “Developers can now access the industry’s largest catalog of minimal, hardened, near-zero-CVE container images designed to secure the software supply chain across all major long-term support (LTS) Linux distributions. Through this integration with Amazon ECR Public premium repositories, customers can go from discovery to a secure, compliant build in minutes using their existing AWS workflow.”  
>   
> —George Manuelian, Co-Founder and Chief Strategy Officer at RapidFort

## **Sell and distribute premium images as a publisher**

Software publishers can now sell premium container images through the Amazon ECR Public Gallery. They distribute those images from the same registry they use for free public content, so their free and premium versions sit side by side in one gallery. AWS Marketplace handles pricing, offers, and billing, and Amazon ECR handles entitlement checks on pull.

> “We wanted to meet customers where they already use Chainguard. Developers already pull more than 50 free Chainguard Containers from the Amazon ECR Public Gallery, and now they can buy premium Chainguard Containers in the same place, billed through their existing AWS Marketplace relationship. Before purchasing access or pulling an image, teams can see what Amazon Inspector found for a specific image tag and when it was last scanned.”   
>   
> —Jackie Porter, Sr. Director, Product Management at Chainguard

## **How teams work with premium repositories**

### **Developers move from free to premium without leaving the registry**

Until today, developers could pull free container images from Amazon ECR Public every day. When they needed a premium version, they had to leave the registry to set up credentials and billing with each publisher, creating friction in the purchasing or upgrade process. With premium repositories, developers compare free and premium versions side by side in the Amazon ECR Public Gallery. They test the free version in their existing pipelines and upgrade when ready, with no separate registry credentials or billing relationships.

### **Security teams approve images without needing separate scans**

Platform and security teams decide which images every team uses. Before approving an image, security teams run their own scans. With premium repositories, security teams review Amazon Inspector findings directly in the gallery and approve premium images without separate assessments. Platform teams then use IAM policies to control which principals pull approved premium images across their organization.

Platform teams route container image pulls through private Amazon ECR registries. To bring in third-party images, they build custom sync tools, such as AWS Lambda functions and manual pull-and-mirror workflows. With premium repositories, platform teams purchase premium content from AWS Marketplace registered sellers. Amazon ECR pull-through cache keeps those images in sync with their private registries, so teams stop building and maintaining custom sync tools.

## **Get started**

Visit the Amazon ECR Public Gallery to browse premium container images, compare free and premium versions, and review Amazon Inspector findings. Purchase premium products directly from the gallery through AWS Marketplace and start pulling images using your existing container tools. Use IAM policies to manage access and Amazon ECR pull-through cache to keep premium images in sync with your private registries. [Browse premium content on the Amazon ECR Public Gallery today.](https://gallery.ecr.aws/)

The post [Amazon ECR Public: One registry for free and premium container content](https://thenewstack.io/ecr-public-premium-repositories/) appeared first on [The New Stack](https://thenewstack.io).