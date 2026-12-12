<!--
title: 免费与付费内容尽在一个仓库：Amazon ECR Public的全新变革
cover: https://cdn.thenewstack.io/media/2026/12/35016755-osarugue-igbinoba-kzrjuttxvpa-unsplash-1024x576.jpg
summary: Amazon ECR Public现已支持付费容器镜像仓库，允许开发者在同一个公共镜像仓库中发现、评估、购买和拉取免费与付费内容，并结合AWS Marketplace和Amazon Inspector简化采购与安全扫描流程。
-->

Amazon ECR Public现已支持付费容器镜像仓库，允许开发者在同一个公共镜像仓库中发现、评估、购买和拉取免费与付费内容，并结合AWS Marketplace和Amazon Inspector简化采购与安全扫描流程。

> 译自：[One registry for both free and premium content](https://thenewstack.io/ecr-public-premium-repositories/)
> 
> 作者：Sabari Sawant

**开发者在应用程序开发生命周期的整个过程中都依赖于第三方软件发布者的容器镜像**。团队需要访问受信任的容器镜像，并在开发早期就能洞察安全发现，以降低安全问题扰乱其构建和部署流水线的风险。付费容器镜像为团队提供了额外的选择，以满足其安全和运营需求。

如今，付费容器内容分布在多个注册表中，这需要团队管理单独的注册表凭据、供应商账单关系以及安全评估。技术评估、采购、安全批准和分发都是单独进行的，这使得从购买到拉取的时间，小型团队需要几天时间，而企业则需要几周或几个月。平台团队还维护着自定义同步工具（例如 AWS Lambda 函数和手动拉取并镜像工作流），以便将第三方镜像引入其私有的 Amazon Elastic Container Registry (Amazon ECR) 注册表中。

## **免费与付费内容尽在一个仓库**

Amazon Ecn Public 现在支持付费仓库，使软件 publishers（软件发布者）能够通过他们用于免费公共内容的同一个注册表来销售和分发付费容器内容。付费仓库支持 AWS 容器客户，从企业到小型团队和独立开发者**。**借助付费仓库，开发者、平台工程师、安全工程师和 DevSecOps 工程师可以直接从 Amazon ECR Public Gallery 发现、评估、购买和拉取付费容器镜像。团队可以使用他们现有的容器工具和工作流，通过 AWS 身份和访问管理 (IAM) 策略管理访问权限，并使用 Amazon ECR 镜像直通缓存（pull-through cache）与私有注册表保持付费镜像同步。Amazon ECR Public 使用 Amazon Inspector 扫描付费镜像，并在购买前后在图库中显示扫描结果。

![](https://cdn.thenewstack.io/media/2026/12/88d1a558-screenshot-2026-12-10-at-12.26.13-1024x463.png)





*点击图片放大。*

> “团队希望安全能够内置于他们已经在运行的工具中，对于我们的大多数客户来说，这意味着 AWS，他们的容器就是在这里存储、部署和管理的。直到现在，要将 Echo 持续修补的、即插即用的镜像引入 Amazon ECR，意味着需要从我们的注册表连接到他们的注册表。有了 Amazon ECR Public，他们可以直接从已经在使用的注册表中拉取 Echo，这使得安全的选择同时也是简单、原生、默认的选择。”  
> —Nurit Bielorai，Echo 产品负责人

## **简化付费镜像运营**

团队可以使用现有的 AWS 计费和容器工作流发现、购买、访问和更新付费容器镜像。开发者直接从 Amazon ECR Public Gallery 购买付费产品，并且可以在购买后立即拉取镜像。AWS Marketplace 负责处理定价、优惠和账单，而 Amazon ECR 则在拉取时处理授权检查。借助 Amazon ECR 镜像直通缓存，平台团队可以自动将付费镜像与私有的 Amazon ECR 注册表保持同步，从而消除了对自定义同步工具和手动镜像复制的需求。

![](https://cdn.thenewstack.io/media/2026/12/7fb408ef-screenshot-2026-12-10-at-12.26.38-1024x469.png)





*点击图片放大。*

![](https://cdn.thenewstack.io/media/2026/12/995a0449-screenshot-2026-12-10-at-12.26.54-1024x540.png)





*点击图片放大。*

> “在 AWS 上运行的团队希望像采用堆栈的其他部分一样轻松地采用加固镜像，而不必等待漫长的采购周期。通过通过 Amazon ECR Public 提供付费的 Docker 加固镜像，我们能够满足客户在他们已经构建和部署的地方的需求，因此他们可以使用他们已经信任的 AWS 账户和工具，并跳过额外的注册表设置。”  
>   
> —Nate Bittinger，Docker 工程副总裁

## **依赖受信任的注册表基础设施**

Amazon ECR Public 通过开发者用于免费公共内容的同一个注册表分发付费镜像。开发者可以使用他们现有的容器工具和流水线拉取和锁定付费镜像。Amazon ECR Public 在每次拉取时检查授权，并在合同到期时停止访问。团队使用 IAM 策略来控制哪些主体可以拉取付费镜像，这与他们在整个 AWS 中使用的访问模型保持一致。平台团队可以使用一组通用的注册表控件来管理免费和付费内容。

> “ScaleOps 现在可以通过 Amazon ECR Public 中的付费仓库获得。平台团队使用他们已经在使用的 AWS 身份、账单和治理来拉取 ScaleOps，然后自主地编排他们在生产中和实时运行的每个智能体、模型和应用程序底层的 CPU、内存和 GPU。”  
>   
> —Peter Irwin，AWS 伙伴关系与联盟副总裁

## **在购买前验证安全态势**

Amazon ECR Public 使用 Amazon Inspector 扫描每个付费镜像，并在 Amazon ECR Public Gallery 中显示扫描结果。开发者和安全团队可以在购买前审查镜像的安全态势，然后无需支付额外费用即可定期重新检查。安全团队可以使用这些 findings 来评估、批准和监控付费镜像，而无需在批准前运行单独的扫描。

*注：以下截图包含用于说明目的的示例数据。此仓库及相关镜像不属于实际发布者。要查看可购买镜像的实时数据，请访问 gallery.ecr.aws 上的任何付费仓库。*

![](https://cdn.thenewstack.io/media/2026/12/bc4937c8-screenshot-2026-12-10-at-12.27.12-1024x467.png)





*点击图片放大。*

![](https://cdn.thenewstack.io/media/2026/12/c9bd7b16-screenshot-2026-12-10-at-12.27.35-1024x645.png)





*点击图片放大。*

> “开发者现在可以访问业内最大的精简、加固、近乎零 CVE 的容器镜像目录，这些镜像旨在确保所有主要长期支持 (LTS) Linux 发行版的软件供应链安全。通过与 Amazon ECR Public 付费仓库的这种集成，客户可以使用他们现有的 AWS 工作流，在几分钟内完成从发现到安全、合规构建的过程。”  
>   
> —George Manuelian，RapidFort 联合创始人兼首席战略官

## **作为发布者销售和分发付费镜像**

软件发布者现在可以通过 Amazon ECR Public Gallery 销售付费容器镜像。他们通过用于免费公共内容的同一个注册表分发这些镜像，因此他们的免费版和付费版并排放在同一个图库中。AWS Marketplace 负责处理定价、优惠和账单，Amazon ECR 负责在拉取时进行授权检查。

> “我们希望在客户已经在使用的 Chainguard 的地方满足他们的需求。开发者已经从 Amazon ECR Public Gallery 拉取了 50 多个免费的 Chainguard 容器，现在他们可以在同一个地方购买付费的 Chainguard 容器，并通过他们现有的 AWS Marketplace 关系进行计费。在购买访问权限或拉取镜像之前，团队可以查看 Amazon Inspector 针对特定镜像 Token 发现的内容以及上次扫描的时间。”  
>   
> —Jackie Porter，Chainguard 产品管理高级总监

## **团队如何使用付费仓库**

### **开发者无需离开注册表即可从免费版过渡到付费版**

直到今天，开发者每天都可以从 Amazon ECR Public 拉取免费的容器镜像。当他们需要付费版本时，他们必须离开注册表来设置每个发布者的凭据和账单，这在购买或升级过程中造成了摩擦。有了付费仓库，开发者可以在 Amazon ECR Public Gallery 中并排比较免费版和付费版。他们可以在现有流水线中测试免费版本，并在准备就绪后进行升级，无需单独的注册表凭据或计费关系。

### **安全团队无需单独扫描即可批准镜像**

平台和安全团队决定每个团队使用哪些镜像。在批准镜像之前，安全团队会运行自己的扫描。有了付费仓库，安全团队可以直接在图库中审查 Amazon Inspector 的发现结果，并批准付费镜像，而无需进行单独的评估。然后，平台团队使用 IAM 策略来控制哪些主体在其组织中拉取经过批准的付费镜像。

平台团队通过私有的 Amazon ECR 注册表路由容器镜像拉取。为了引入第三方镜像，他们构建了自定义同步工具，例如 AWS Lambda 函数和手动拉取并镜像工作流。有了付费仓库，平台团队从 AWS Marketplace 注册卖家处购买付费内容。Amazon ECR 镜像直通缓存使这些镜像与他们的私有注册表保持同步，从而使团队停止构建和维护自定义同步工具。

## **开始使用**

访问 Amazon ECR Public Gallery 浏览付费容器镜像，比较免费版和付费版，并查看 Amazon Inspector 的发现结果。通过 AWS Marketplace 直接从图库购买付费产品，并使用现有的容器工具开始拉取镜像。使用 IAM 策略管理访问权限，并使用 Amazon ECR 镜像直通缓存使付费镜像与私有注册表保持同步。[立即在 Amazon ECR Public Gallery 上浏览付费内容。](https://gallery.ecr.aws/)