<!--
title: 从航天器到工厂车间：InfluxDB 3 Cloud 轻松驾驭最困难的时间序列工作负载
cover: https://cdn.thenewstack.io/media/2026/09/5f390729-andrej-lisakov-ahnrhzknx4k-unsplash-scaled.jpg
summary: 本文介绍了 InfluxDB 3 Cloud 的最新特性及其在航天、制造等高强度场景下的应用。它通过高吞吐、无限基数和低成本对象存储，帮助工程团队在处理海量时间序列数据时保持高查询性能，同时摆脱沉重的数据库运维负担。
-->

本文介绍了 InfluxDB 3 Cloud 的最新特性及其在航天、制造等高强度场景下的应用。它通过高吞吐、无限基数和低成本对象存储，帮助工程团队在处理海量时间序列数据时保持高查询性能，同时摆脱沉重的数据库运维负担。

> 译自：[From spacecraft to factory floors: InfluxDB 3 Cloud handles the hardest time series workloads](https://thenewstack.io/influxdb-3-cloud-azure/)
> 
> 作者：Carly Page

**航天器在着陆的那一刻，可能会传输整次飞行累积的传感器数据**。而工厂则会每毫秒产生新的读数，且永不停歇。

两者都是时间序列工作负载，但它们对底层基础设施提出了截然不同的要求。

[InfluxData](https://www.influxdata.com/) 的产品经理 [Ritwika Ghosh](https://www.linkedin.com/in/ritwika-ghosh) 在公司庞大的客户群体中看到了这种多样性。每日数据量从几吉字节到数太字节不等。一些客户大致知道每小时会摄入多少数据，而另一些客户则必须应对不可预测的流量高峰。

挑战不仅限于摄入这些数据。随着部署规模扩展到更多的设备、传感器和系统，工程师需要在不牺牲查询性能或推高存储成本的情况下，保持对单个资产的可观测性。当这些数据反映物理世界的状况时，速度和精确度就至关重要。在航空航天、制造和机器人领域，尽早发现设备故障的迹象可能意味着计划内维修与设备停机之间的区别。

> “当您每天摄入数太字节的数据并需要实时做出决策时，管理数据库本身就成了一项工程挑战。”Ghosh 告诉 *The New Stack*，“我们希望团队专注于他们可以用这些数据构建什么，而不是支持它所需的底层基础设施。”

[InfluxData](https://www.influxdata.com/) 正在通过最新发布的 [InfluxDB 3 Cloud](https://www.influxdata.com/products/influxdb3-cloud/) 来应对这些挑战，这是一个专为给数据库带来最大压力的工作负载而构建的高性能时间序列数据库。它每秒可以摄入数百万个数据点，并在 10 毫秒内返回最新数据。无限基数（Cardinality）让团队能够在部署规模增长到数十亿个唯一序列时跟踪任何单一设备，而低成本的对象存储则让数年的历史数据保持在可承受的预算之内。

[现已全面上市](https://www.influxdata.com/blog/influxdb3-cloud-ga-azure-aws/?utm_source=vendor&utm_medium=referral&utm_campaign=Trial-Cloud-3.0&utm_content=the-new-stack-sponsored-article)，它将 [InfluxDB 3 Enterprise](https://www.influxdata.com/products/influxdb3-enterprise/) 的功能集带到了 AWS 以及首次登陆的 Microsoft Azure 上的完全托管、单租户服务中。

![](https://cdn.thenewstack.io/media/2026/12/3fe7f617-image-1024x600.png)


## **在大规模下保持细粒度的可观测性**

想象一下，一家车队运营商在一年中最忙碌的时期到来之前，将数百辆新车投入路面。每辆车都会通过数百个传感器生成遥感勘测（Telemetry）数据，数据库需要处理不断增长的数据量、分辨率和基数。InfluxDB 3 的高速摄入和无限基数使工程师能够适应这种增长，而不会牺牲对单个车辆、组件或传感器的可观测性。

正在调查车辆故障的运营商可以将最新的传感器读数与多年的运行历史进行查询，以精确定位问题发生的时间。低成本的对象存储使得以高分辨率保留这些历史数据成为可能，从而保留了否则可能会因数据聚合而丢失的细节。

团队也不必等待运营商发现问题。InfluxDB 3 的处理引擎允许开发人员直接在数据库内运行 Python 代码，以分析传入的读数、检测异常并自动触发警报。它还处理常规的时间序列管理任务，包括降采样（Downsampling）。由于逻辑在写入数据的地点运行，因此无需部署单独的处理服务，也无需通过管道传输数据。

## **将数据库管理从工程师的工作中解放出来**

对于运行自管理[时间序列数据库](https://thenewstack.io/what-are-time-series-databases-and-why-do-you-need-them/ "time series database")的工程师来说，基础设施的决策很早就开始了。

“在您开始编写数据之前，您需要弄清楚要配置多少容量、如何全天候监控它、如何设置日志记录以及如何管理访问权限，”Ghosh 说，“而这还远在您开始做您真正想做的工作之前。”

有了 InfluxDB 3 Cloud，工程师可以在几分钟内开始使用具有专有计算和存储的实例。他们选择实例大小、扩展模式和备份计划，而 InfluxData 则负责零停机 Infrastructure 维护、修补和升级。随着工作负载需求的变化，实例会在客户定义的限制内自动向上或向下扩展，从而使团队能够控制成本和性能。

InfluxDB 3 Cloud 控制台为工程师提供了对实例性能的可观测性，其中包含跟踪 CPU、内存、摄入率和查询活动的仪表板。团队还可以监控实例级别的资源消耗和成本，包括存储、API 请求和 vCPU 小时数。

对于没有专职数据库基础设施团队的组织来说，这意味着花在保持数据库运行上的工程时间减少了。对于那些已经拥有的组织来说，它可以释放资源来构建使用这些数据的应用程序。

## **在云中保持控制权**

将数据库基础设施的责任交由第三方，并不意味着交出关于该数据库如何运行的每个决策。

客户可以设置备份计划，并使用数据库级角色来控制每个团队或应用程序可以访问哪些数据。他们还可以通过 [AWS Key Management Service 或 Azure Key Vault](https://docs.influxdata.com/influxdb3/cloud/reference/cloud-providers/) 引入自己的加密密钥。InfluxData 根据请求设置客户管理的密钥。

![](https://cdn.thenewstack.io/media/2026/12/469a2673-image-1024x676.png)

对 Ghosh 来说，开发托管数据库服务面临的一个挑战是决定客户希望看到多少底层基础设施。

> “工程师希望控制影响性能、security 和成本的决策，但不一定希望承担底层每个基础设施的责任。”Ghosh 说，“这就是我们希望通过 InfluxDB 3 Cloud 实现的平衡。”

Ghosh 认为 InfluxDB 3 Cloud 特别适合管理高摄入率、高分辨率数据和大量并发用户的组织，这些组织具有企业级的 security 和可靠性要求。

## **将 InfluxDB 3 引入 Azure**

据 Ghosh 称，对 Azure 的支持在很大程度上是由与美国以外客户的对话推动的。一些组织对可以使用哪些云提供商或区域有公司规定的限制，这限制了他们的部署选项。

InfluxDB 3 Cloud 在 AWS 和 Azure 上提供相同的 Enterprise 功能和云控制台。每个实例都在一个提供商的一个区域中运行，因此团队可以根据他们已经使用的云、数据源头及其消费位置来选择位置。

![](https://cdn.thenewstack.io/media/2026/12/91abd83a-image-1024x576.png)

例如，对于在欧洲拥有多家工厂的制造商，Ghosh 建议尽可能靠近数据源运行数据库，同时还要考虑消费它的应用程序的地理位置。

两个云提供商都提供私有连接，InfluxData 应客户要求启用它。

## **用您自己的数据进行测试**

InfluxData 提供 InfluxDB 3 Cloud 的 30 天免费试用，无需信用卡或购买承诺。该试用版在美洲区域的 AWS 上运行；对其他区域或 Azure 感兴趣的团队可以[联系 InfluxData 的销售团队](https://www.influxdata.com/contact-sales-3-cloud/?utm_source=chatgpt.com)安排试用或讨论概念验证。

Ghosh 在成为产品经理之前曾担任从业者，他建议工程师从他们自己的数据开始。

> “基准测试可以告诉你数据库在一组特定条件下的运行速度，但重要的是它在你的条件下的表现。”

“我总是鼓励工程师使用他们自己的数据以及他们实际会在生产中运行的查询进行测试，”Ghosh 说，“基准测试可以告诉你数据库在一组特定条件下的运行速度，但重要的是它在你的条件下的表现。”

这可能意味着在数百万条记录中寻找单个异常的传感器读数，或者跨更大的数据集运行分析查询。

对于权衡运行自己的时间序列数据库的成本与全托管服务的团队来说，试用也是评估配置、监控和管理部署需要多少工作量的一个机会。

![](https://cdn.thenewstack.io/media/2026/12/3fe7f617-image-1-1024x582.png)

数据库返回查询的速度只是其价值的一个衡量标准。保持数据库运行需要多少工程时间是另一个衡量标准。