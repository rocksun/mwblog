<!--
title: 智能体成为数据“头号大户”
cover: https://cdn.thenewstack.io/media/2026/12/62cd75e9-img_6136-1-1024x565.jpg
summary: AWS宣布全面重构其分析产品组合，将开源数据库引擎DuckDB引入Athena等核心服务。随着AI智能体产生的查询请求远超人类并成为数据头号大户，现有的企业数据分析系统和架构正面临全面重塑与升级。
-->

AWS宣布全面重构其分析产品组合，将开源数据库引擎DuckDB引入Athena等核心服务。随着AI智能体产生的查询请求远超人类并成为数据头号大户，现有的企业数据分析系统和架构正面临全面重塑与升级。

> 译自：[Agents become “heaviest users of data”](https://thenewstack.io/aws-duckdb-athena-redshift-emr/)
> 
> 作者：Paul Sawers

亚马逊的云计算子公司宣布对其分析产品组合进行重大彻底改造，押注AI智能体的崛起将从根本上改变公司查询数据的方式。

周二，在拉斯维加斯举行的年度 [re:Invent](https://aws.amazon.com/events/reinvent/) 大会的第二天，Amazon Web Services (AWS) 透露了将其分析服务底层统一为开源分析数据库引擎 [DuckDB](https://duckdb.org/) 的计划。这将从 [Amazon Athena](https://aws.amazon.com/athena/) 开始，并在 2027 年前扩展到 [Amazon EMR](https://aws.amazon.com/emr/) 和 [Amazon Redshift](https://aws.amazon.com/redshift/)。

在此次公告发布约三个月前，亚马逊[宣布](https://www.aboutamazon.com/news/company-news/aws-ducklabs)收购了 DuckDB 背后的荷兰初创公司 [DuckLabs](https://ducklabs.com/)。

## 智能体成为“数据头号大户”

虽然 AI 智能体有望让企业数据更容易访问，但它们日益增长的使用量对处理这些数据的系统产生了影响。人类分析师可能会按顺序执行一系列查询，而智能体则可以并发发出数十个查询，并期望获得近乎即时的响应。

事实上，许多数据平台已经报告称，在查询量方面，智能体现在已经超越了人类。今年 9 月，同样建立在 DuckDB 上的云数据仓库公司 MotherDuck [发布了一份关于自身查询流量的分析](https://motherduck.com/blog/agents-dont-query-like-humans-do/)，显示智能体运行的查询数量是人类的 29 倍。智能体生成的查询之间的中位间隔为 4 秒，而人类则为 60 秒，同时单个智能体查询通常扫描的行数要少得多。

10 月份，作为 Databricks 投资者的风险投资公司 Andreessen Horowitz [发表了一篇文章](https://a16z.com/databricks-the-future-of-the-firm/)，透露这家数据分析巨头收到的来自智能体的查询也比人类多。

在今天的公告中，AWS 正是针这一点指出，“AI 智能体正在成为数据最重的用户（头号大户）。”反过来，这意味着现有分析系统的经济学和架构需要重新思考。

> “组织需要适合智能体和人类的分析，并提供一种简单的方法来查询任何位置的数据，而不会随着智能体使用的增长而导致成本攀升。”

该公司解释说：“组织需要适合智能体和人类的分析，并提供一种简单的方法来查询任何位置的数据，而不会随着智能体使用的增长而导致成本攀升。但大多数分析系统都是在十多年前、智能体诞生之前构建的。”

因此，企业面临的挑战是在不让分析成本飙升的情况下满足这种需求，同时让智能体更轻松地跨不同系统查询数据。

!["Agents 🤎 DuckDB" at AWS re:Invent 2026](https://cdn.thenewstack.io/media/2026/12/33030807-img_6137-1024x768.jpg)

*AWS re:Invent 2026 上的“智能体 🤎 DuckDB”*（来源：*The New Stack*）

## AWS 运筹帷幄

第一个采用 DuckDB 技术的服务是 Amazon Athena，这是 AWS 的无服务器查询 service，允许用户使用 SQL 分析存储在 Amazon S3 中的数据。Athena 现有的 SQL 引擎借鉴了开源的 Presto 和 Trino 项目，但通过由 DuckDB 驱动的版本（从今天开始提供预览版），AWS 承诺查询运行速度比 [Athena 引擎版本 3](https://docs.aws.amazon.com/athena/latest/ug/engine-versions-reference-0003.html) 快两倍，并且对于涉及 100 GB 或更多数据的查询，可节省高达 50% 的成本。

DuckDB 还将被引入 Amazon EMR（AWS 的托管大数据处理服务）中，与 Apache Spark 和 Hadoop 等现有技术并存。并且它将直接集成到 Amazon Redshift 中，这是该公司的云数据仓库，它源于 PostgreSQL 并使用大规模并行处理架构。

这些服务在历史上共同的特点是强调将计算工作分配到多台机器上以处理大量数据。AWS 认为，服务器硬件的进步意味着这种方法对于许多分析查询来说越来越没有必要。

> “为当今硬件设计的分析引擎也能更好地满足智能体以低成本进行快速查询的需求。”

AWS 补充说：“这些系统旨在将每个查询拆分到多个服务器上，以处理更大的数据集以及对其进行查询所需的计算。如今，服务器功能强大得多，因此曾经需要复杂分布式系统的分析现在可以在单台服务器上运行。为当今硬件设计的分析引擎也能更好地满足智能体以低成本进行快速查询的需求。”

## 从阿姆斯特丹到 AWS

DuckDB 的根源可以追溯到 [2018 年](https://duckdb.org/history/)，当时研究人员 [Hannes Mühleisen](https://www.linkedin.com/in/hfmuehleisen/) 和 [Mark Raasveldt](https://www.linkedin.com/in/mark-raasveldt-256b9a70/) 开始在阿姆斯特丹数学和计算机科学研究所 [CWI](https://www.cwi.nl/en/) 开发该数据库。2021 年，两人[分拆出](https://www.cwi.nl/en/news/cwi-spin-off-company-duckdb-labs-provides-solutions-for-fast-database-analytics/) DuckDB Labs（后来更名为 DuckLabs）作为商业实体，独立的 [DuckDB 基金会](https://duckdb.foundation/)于同年晚些时候成立，以保护开源项目及其知识产权。

DuckDB 旨在直接在单台机器上的应用程序内运行，这意味着开发人员可以在笔记本电脑上运行分析 SQL 查询，而无需设置单独的数据库 server。AWS 现在正在通过 DuckDB Scales 扩展该架构，这是一个新插件，允许 Athena 自动将更大的查询分配到多个服务器上，据 AWS 称，可在几秒钟内处理数十太字节的数据。

该插件通过 Athena 提供预览版，并将在 2027 年开源。

值得注意的是，AWS 今年早些时候成为 DuckDB 基金会的黄金支持者（该称号要求每年至少捐赠 10 万欧元），随后于 8 月收购了 DuckLabs。该交易于 8 月 31 日完成，两位创始人继续领导 DuckDB 的技术开发，并且该数据库在 MIT 许可证下并在 DuckDB 基金会的管理下保持开源。

> “公司的数据通常分布在几个系统中，每个系统都有自己的 SQL 版本，而每一个不匹配都是智能体绊倒的又一次机会。”

另外，更广泛的 DuckDB 生态系统也一直在活跃。就在 AWS 于 8 月宣布收购 DuckLabs 的前一天，[MotherDuck 宣布收购 Tower](https://thenewstack.io/motherduck-tower-acquisition-python/)，这是一家数据基础设施初创公司，其技术使智能体能够构建和执行数据管道。

对于在 AWS 分析服务中工作的开发人员和智能体来说，长远来看最大的好处可能是能够编写一次查询并在多个系统上执行它——甚至可能在云中运行之前在笔记本电脑上进行本地测试。

AWS 解释说：“对于智能体来说，这改变了它们的工作方式。公司的数据通常分布在几个系统中，每个系统都有自己的 SQL 版本，而每一个不匹配都是智能体绊倒的又一次机会。”