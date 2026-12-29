<!--
title: 主流云厂商如何归属智能体操作
cover: https://cdn.thenewstack.io/media/2026/12/32c3c6dd-jonakoh-abstract-wave-1024x576.jpg
summary: 本文探讨了各大主流云厂商推出MCP服务器后，智能体操作审计与身份归属面临的挑战。由于各家日志记录机制各异，多云环境下的溯源变得复杂，文章最后介绍了通过云管理平台（CMP）统一管理智能体身份、权限和审计记录的解决方案。
-->

本文探讨了各大主流云厂商推出MCP服务器后，智能体操作审计与身份归属面临的挑战。由于各家日志记录机制各异，多云环境下的溯源变得复杂，文章最后介绍了通过云管理平台（CMP）统一管理智能体身份、权限和审计记录的解决方案。

> 译自：[How the major clouds attribute agent actions](https://thenewstack.io/mcp-server-security-checks/)
> 
> 作者：Mike Bombard

在我们的一位客户那里，仅通过安全审查获得一个只读的 [模型上下文协议 (MCP) 服务器](https://www.cloudbolt.io/videos/mcp-support-for-cloudbolt-cmp/?utm_source=thenewstack&utm_medium=img&utm_campaign=agent-governance&utm_content=mcp-video) 就花了大约六个月的时间。该服务器只能读取数据而不能更改任何内容，即便如此，还是花了那么长时间。

在智能体触及基础设施之前，安全团队需要知道它使用的是谁的身份、它可以访问什么、谁批准了更改以及记录最终保存在哪里。现在，随着每个主流云提供商都推出了自己的 MCP 服务器，这些问题变得越来越难以回答。

## **主流云厂商如何归属智能体操作**

在过去的一年里，每个主流提供商都推出了一个 MCP 服务器，允许智能体直接在其 API 上工作。Google 在 2025 年 12 月[推出了托管 MCP 服务器](https://cloud.google.com/blog/products/ai-machine-learning/announcing-official-mcp-support-for-google-services?hl=en)，AWS 在 2026 年 5 月实现了 [AWS MCP Server 的普遍可用](https://aws.amazon.com/blogs/aws/the-aws-mcp-server-is-now-generally-available/)，微软则在 8 月实现了 [Azure DevOps 远程 MCP Server 的普遍可用](https://learn.microsoft.com/en-us/azure/devops/release-notes/2026/sprint-278-update)。每个提供商都以自己的方式记录智能体活动。

AWS MCP Server 在调用者的 IAM 凭据上运行，并在 CloudTrail 中记录 API 调用。AWS 还添加了两个 IAM 上下文键 `aws:ViaAWSMCPService` 和 `aws:CalledViaAWSMCP`，以便[策略可以将通过 MCP 服务器传入的调用](https://aws.amazon.com/blogs/security/understanding-iam-for-managed-aws-mcp-servers)与直接调用区别对待。该标记涵盖了通过 MCP 传入的请求。正如[一项分析](https://dev.to/piiiico/aws-marked-the-agent-traffic-one-lambda-hop-later-the-mark-is-gone-2hp8)所演练的那样，如果智能体调用了一个 Lambda 函数，而该函数在其自身的执行角色下删除了一个对象，则该删除操作将带有该函数的身份。

Google 的服务器遵循 MCP 授权规范。[智能体使用](https://docs.cloud.google.com/mcp/overview)用户的 Google 凭据或为 AI 应用程序创建的身份进行身份验证；访问通过 IAM 进行控制，包括 MCP 工具用户角色，并且活动会显示在 Cloud Audit Logs 中，使用的是智能体所使用的身份。

Azure DevOps 远程 MCP Server [通过 Microsoft Entra ID 为人们登录](https://learn.microsoft.com/en-us/azure/devops/mcp-server/remote-mcp-server)，因此操作在个人的账户下运行。只读模式和工具集限制在每个客户端的配置中设置，微软表示即将推出智能体特定的身份。

每种方法都适合其自己的平台。然而，在混合环境中，一个智能体会话可以触及其中几个云以及本地的 VMware 或 OpenShift，并且每个日志都在不同的地方记录不同的身份。回答“谁请求了更改”意味着事后将这些记录拼凑在一起。

## 运维智能体及其所需的控制措施

进行该审查背后的客户最初有一个更简单的目标。他们的运维团队正在回答公司各地人员提出的相同问题，每周大约 10 到 13 个问题，他们希望有一个内部智能体来分担这些工作。为了构建它，他们需要一种方法让智能体安全地连接到他们的基础设施，并对它可以做的事情进行控制。在 CloudBolt 的[云管理平台 (CMP)](https://www.cloudbolt.io/cloudbolt-cmp/?utm_source=thenewstack&utm_medium=img&utm_campaign=agent-governance&utm_content=cmp-page) 中，这意味着智能体可以访问的 [MCP 服务器](https://www.cloudbolt.io/videos/mcp-support-for-cloudbolt-cmp/?utm_source=thenewstack&utm_medium=img&utm_campaign=agent-governance&utm_content=mcp-video)，并带有 OAuth，使其能够像使用它的任何人一样行事。今天，该智能体每月处理数百个会话。

第一个目标是访问权限。大公司中的大多数人永远不会里里外外地学习云管理平台，他们也不需要这样做。他们的日常工作已经花在了 Claude、ChatGPT 或 Copilot 上，因此平台应该可以从那里访问。

访问之后是控制。当智能体可以配置、调整大小或拆除基础设施时，它需要与人做这项工作时相同的身份、限制、审批和记录。无论是人请求的还是智能体请求的，对基础设施的大苏小调整都是相同的更改，因此它应该通过相同的规则。

## **CMP 如何回答安全团队的问题**

### **智能体使用谁的身份**

![An agent conversation and configuration form in a CloudBolt CMP demo.](https://cdn.thenewstack.io/media/2026/12/4dead6e0-image.png)

在 CMP 中，智能体通过 OAuth 连接到 MCP 服务器，并作为运行它的用户登录，通过与任何其他应用程序相同的单点登录。它继承了该用户的组、环境、权限和限制。你的云和虚拟机监控程序的凭据保留在 CMP 内部，因此智能体绝不会持有它们。当我将任务交给智能体时，是我决定应该发生这种情况，因此记录指向我。在身份提供商中禁用我，我打开的所有智能体都会停止工作。

### **它可以访问什么**

![An agent conversation and configuration form in a CloudBolt CMP demo.](https://cdn.thenewstack.io/media/2026/12/4dead6e0-image-1.png)

智能体不直接调用云 API。它直接从与门户相同的受治理目录中订购，因此它只能看到管理员为其用户组发布的跨 VMware、AWS、Azure 和 OpenShift 的蓝图。在[最近的演示](https://www.cloudbolt.io/videos/cloudbolt-mcp-demo-self-service-provisioning-through-ai-with-cloudbolt-mcp/?utm_source=thenewstack&utm_medium=img&utm_campaign=agent-governance&utm_content=demo-video)中，策略填写了网络、安全和成本设置，用户仅选择了操作系统、实例大小以及 1 到 14 天之间的生命周期。CMP 在运行时对照用户的权限和策略检查每个操作，因此结果不取决于提示词的措辞或发送它的模型。聪明的提示词无法说服系统进入用户无权访问的 VPC。要亲自测试这一点，请向智能体询问其用户组之外的内容。该请求应被拒绝并记录。

## **人工介入的环节**

每个 CMP 操作都有自己的 AI 设置。管理员可以向智能体开放诸如重启、快照和调整大小等常规操作，并将删除服务器的操作仅保留在门户中，这永远不会对智能体显示。审批、预算和配额也适用于智能体请求。在同一个演示中，一份每月 60 美元的订单被发送到 ServiceNow，工作流会自动批准 25 美元以下的任何订单，并将其余订单路由给人工。智能体请求与其他任何请求一样等待审批。

## **将会话追溯到个人**

CMP 按会话对智能体活动进行分组。智能体仪表板显示每个会话、它为其代理的用户、它调用的每个 MCP 工具以及它下的每个订单。智能体请求进入与门户请求相同的订单历史记录和作业记录，并且当构建新资源时，CMP 会针对原始请求将其写回配置管理数据库 (CMDB)。

我通过这种方式测试我自己的工作。我的智能体将更改推送到我的 CMP 开发实例，部署蓝图，在出现问题时拉取日志并在我介入之前解决问题。之后，一个会话显示了它代表我采取的每一步。

![CloudBolt CMP agent activity dashboard listing sessions in a table.](https://cdn.thenewstack.io/media/2026/12/4dead6e0-image-3.png)

![CloudBolt CMP agent activity detail showing a session timeline and events.](https://cdn.thenewstack.io/media/2026/12/4dead6e0-image-2.png)

这涵盖了通过 CMP 进行的工作。智能体直接通过 AWS、Google 或 Microsoft MCP 服务器完成的工作仍然落入每个提供商自己的日志中，而 CloudBolt 正在构建 CMP，以便将该工作置于相同的身份和记录之下。

## **在 CloudBolt CMP 中试用**

你可以[免费开始使用 CloudBolt CMP](https://www.cloudbolt.io/cmp-free/?utm_source=thenewstack&utm_medium=img&utm_campaign=agent-governance&utm_content=cmp-free)（包含 MCP 服务器），并在准备就绪时进行扩展。连接你已在使用的智能体，然后通过上面的问题运行它。如果你想在考虑到自己环境的情况下进行演练，请与 CloudBolt 团队[预约演示](https://www.cloudbolt.io/demo/?utm_source=thenewstack&utm_medium=img&utm_campaign=agent-governance&utm_content=book-demo)。