<!--
title: 两个数据库引擎，一个熟悉平台
cover: https://cdn.thenewstack.io/media/2026/11/d8d1a221-thumbnail-21-copy-1024x576.png
summary: 本文报道了EDB收购Altinity后的愿景，探讨如何将Postgres与ClickHouse两大数据库引擎整合到统一平台中，以应对智能体时代下日益增长的数据分析与治理需求。
-->

本文报道了EDB收购Altinity后的愿景，探讨如何将Postgres与ClickHouse两大数据库引擎整合到统一平台中，以应对智能体时代下日益增长的数据分析与治理需求。

> 译自：[Two database engines, one familiar platform](https://thenewstack.io/edb-altinity-postgres-clickhouse-kubecon/)
> 
> 作者：Chris J. Preimesberger

**一个智能体可以帮助开发者在一下午内构建一个仪表盘。** 但它背后的数据库仍然必须回答查询、实施访问规则，并且在明天依然稳定运行。这正是开发者乐于见到的那种“枯燥”任务，特别是当他们处于待命状态时。

[Robert Hodges](https://www.linkedin.com/in/berkeleybob2105/) 是 [Altinity](https://altinity.com/) 的前首席执行官，现任 [Enterprise Database (EDB)](https://www.enterprisedb.com/) 实时分析高级副总裁，他最近在盐湖城举行的 [KubeCon + CloudNativeCon](https://events.linuxfoundation.org/kubecon-cloudnativecon-north-america/) 上接受了 *The New Stack* 的 Frederic Lardinois 的采访。EDB 架构师 [Todd Willey](https://www.linkedin.com/in/toddwilley/) 也一同出席了采访。EDB 对 Altinity 的收购于 11 月份的八天前完成，这使得一家长期深耕 [Postgres](https://www.enterprisedb.com/products/pgdownload.do) 的公司与一家专注于 [ClickHouse](https://clickhouse.com/) 支持和云服务的专家汇聚在同一屋檐下。

视频

这种结合让开发者能够同时思考两项熟悉的工作。Postgres 可以处理使应用程序保持运行的事务。ClickHouse 则可以跨大量数据（包括应用程序生成的事件）回答分析性问题。

> “对它们（智能体）来说很枯燥，对我们来说很有趣。”

随着智能体开始直接查询这些系统，Willey 和 Hodges 看到了一种机会：在统一管理两者访问权限的同时，让每个引擎做其最擅长的工作。

“对它们（智能体）来说很枯燥，对我们来说很有趣，”Hodges 在谈到构建和维护仪表盘这一常见流程时告诉 TNS。

## 两个数据库引擎，一个熟悉平台

对 Willey 而言，在 Kubernetes 上运行 Postgres 的魅力，始于从产生想法到拥有一个用于测试数据库之间的时间。

“我基本上按需创建数据库，而不需要进行大量的前期规划，”Willey 说道。

[CloudNativePG](https://cloudnative-pg.io/) 是 Postgres 的 Kubernetes operator，它使团队能够将此功能作为服务提供，因此每个应用开发者都不必自己去摸索如何运维数据库。

在我们的采访中，Willey 讨论了该项目向 CNCF 孵化阶段的迈进，以及 [EDB 发布 Klio](https://www.hpcwire.com/bigdatawire/this-just-in/edb-introduces-klio-backup-and-recovery-for-postgres-on-kubernetes/) 的消息，Klio 是一个开源备份工具，旨在为 operator 实现近乎零的恢复点目标。其目标是最大限度地减少团队在恢复数据库时可能丢失的近期数据量。

Hodges 讲述了一个平行发展的故事：2019 年，在金融服务客户要求提供 Kubernetes 支持后，Altinity 开始构建其开源 ClickHouse operator。后来，Altinity 在其自己的云中使用了该 operator。对于开发者和平台团队而言，当工作负载在云之间迁移，或者敏感数据必须保留在客户网络内部时，这种共享的 Kubernetes 方法就显得尤为重要。

## 可预测升级背后的工作

智能体能够触达的数据库，其价值取决于围绕它的控制机制。Willey 还谈到了将多个引擎和访问方法纳入统一治理的重要性，以便团队能够知晓数据来自何处、谁被允许使用数据以及原因何在。

在 Hodges 看来，这对于用户而言是一个优势：他们可以要求智能体查询源数据并构建仪表盘，而无需首先成为 SQL 专家。不过，仍然需要有人来决定该智能体可以看到哪些数据。

两人还深入探讨了交付安全修复程序这项不够光鲜的工作。对于企业团队而言，快速发布补丁只是工作的一部分。他们*还*需要知道如何安全地推出更新，以及如果出现问题如何回滚。Hodges 表示，Altinity 花费数年时间投资于构建系统，当漏洞报告激增时，他们正是依靠这个系统渡过难关。

> “要做到快速行动，需要花费非常非常长的时间。”

“要做到快速行动，需要花费非常非常长的时间，”Hodges 说道，其中的讽刺意味不言而喻。

在 [*The New Stack* 的 YouTube 频道](https://www.youtube.com/@TheNewStack)上**观看完整采访**，了解 Altinity 是如何学会在 Kubernetes 上运行 ClickHouse 的，Willey 和 Hodges 希望跨两个数据库生态系统融合什么，以及为什么由智能体构建的应用程序的崛起使得可预测的数据库运维更有价值。