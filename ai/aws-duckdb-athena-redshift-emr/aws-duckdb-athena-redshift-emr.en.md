![AWS re:Invent 2026. Credit: The New Stack.](https://cdn.thenewstack.io/media/2026/12/62cd75e9-img_6136-1-1024x565.jpg)

Amazon’s cloud computing subsidiary has announced a major overhaul of its analytics portfolio, betting that the rise of AI agents will fundamentally change how companies query their data.

On the second day of its annual [re:Invent](https://aws.amazon.com/events/reinvent/) conference in Las Vegas on Tuesday, Amazon Web Services (AWS) revealed plans to make [DuckDB](https://duckdb.org/), the open-source analytical database engine, the common engine underpinning its analytics services. This will start with [Amazon Athena](https://aws.amazon.com/athena/), before extending to [Amazon EMR](https://aws.amazon.com/emr/) and [Amazon Redshift](https://aws.amazon.com/redshift/) through 2027.

The announcement comes some three months after Amazon [announced](https://www.aboutamazon.com/news/company-news/aws-ducklabs) its acquisition of [DuckLabs](https://ducklabs.com/), the Dutch startup behind DuckDB.

## Agents become “heaviest users of data”

While AI agents promise to make enterprise data more accessible, their growing use has implications for the systems that process that data. Where a human analyst might work through a series of queries sequentially, agents can fire off dozens concurrently and expect near-instant responses.

Indeed, a number of data platforms are already reporting that agents are now eclipsing humans in terms of query volume. In September, MotherDuck, a cloud data warehouse company also built on DuckDB, [published an analysis of its own query traffic](https://motherduck.com/blog/agents-dont-query-like-humans-do/), revealing that agents were running 29 times as many queries as humans. The median interval between agent-generated queries was four seconds, compared with 60 seconds for humans, while individual agent queries typically scanned far fewer rows.

And in October, venture capital firm Andreessen Horowitz, an investor in Databricks, [published an essay](https://a16z.com/databricks-the-future-of-the-firm/) revealing that the data analytics giant was also fielding more queries from agents than humans.

In its announcement today, AWS makes precisely that point, arguing that “AI agents are becoming the heaviest users of data.” In turn, this means that the economics and architecture of existing analytics systems need rethinking.

> “Organizations want analytics that work for both agents and people, with a simple way to query data wherever it lives and without costs climbing as agent use grows.”

“Organizations want analytics that work for both agents and people, with a simple way to query data wherever it lives and without costs climbing as agent use grows,” the company explains. “But most analytics systems were built more than a decade ago, before agents existed.”

The challenge for enterprises, therefore, is to accommodate that demand without sending their analytics costs soaring, while making it easier for agents to query data across disparate systems.

!["Agents 🤎 DuckDB" at AWS re:Invent 2026](https://cdn.thenewstack.io/media/2026/12/33030807-img_6137-1024x768.jpg)

*“Agents 🤎 DuckDB” at AWS re:Invent 2026* (Credit: *The New Stack*)

## AWS gets its ducks in a row

The first service to get the DuckDB treatment is Amazon Athena, AWS’s serverless query service that lets users analyze data stored in Amazon S3 using SQL. Athena’s existing SQL engine draws on the open-source Presto and Trino projects, but with the DuckDB-powered version, available in preview from today, AWS is promising queries that run up to twice as fast as [Athena engine version 3](https://docs.aws.amazon.com/athena/latest/ug/engine-versions-reference-0003.html), and cost savings of up to 50% for queries involving 100 GB of data or more.

DuckDB will also be introduced alongside existing technologies such as Apache Spark and Hadoop in Amazon EMR, AWS’s managed big data processing service. And it will be integrated directly into Amazon Redshift, the company’s cloud data warehouse, which has its roots in PostgreSQL and uses a massively parallel processing architecture.

What these services have historically had in common is an emphasis on distributing computational work across multiple machines to handle large volumes of data. Advances in server hardware, AWS argues, mean that approach is increasingly unnecessary for many analytical queries.

> “An analytics engine designed for today’s hardware also better serves agents’ needs for rapid querying at low cost.”

“These systems were designed to split each query across many servers to handle larger datasets and the compute necessary to query them,” AWS adds. “Today, servers are much more powerful, so analytics that once required a complex distributed system can now run on a single server. An analytics engine designed for today’s hardware also better serves agents’ needs for rapid querying at low cost.”

## From Amsterdam to AWS

DuckDB’s roots can be traced back [to 2018](https://duckdb.org/history/), when researchers [Hannes Mühleisen](https://www.linkedin.com/in/hfmuehleisen/) and [Mark Raasveldt](https://www.linkedin.com/in/mark-raasveldt-256b9a70/) began developing the database at [CWI](https://www.cwi.nl/en/), a mathematics and computer science research institute in Amsterdam. The duo [spun out](https://www.cwi.nl/en/news/cwi-spin-off-company-duckdb-labs-provides-solutions-for-fast-database-analytics/) DuckDB Labs (since rebranded as DuckLabs) as a commercial entity in 2021, with the independent [DuckDB Foundation](https://duckdb.foundation/) established later that year to safeguard the open-source project and its intellectual property.

DuckDB was designed to run directly within an application on a single machine, meaning developers could run analytical SQL queries on their laptops without having to set up a separate database server. AWS is now extending that architecture with DuckDB Scales, a new plugin that allows Athena to automatically distribute larger queries across multiple servers, processing tens of terabytes of data in seconds, according to AWS.

Available in preview through Athena, the plugin will be open-sourced in 2027.

AWS, it’s worth noting, became a Gold supporter of the DuckDB Foundation earlier this year, a designation that requires a donation of at least €100,000 annually, before moving to acquire DuckLabs in August. The deal closed on August 31, with both founders continuing to lead DuckDB’s technical development and the database remaining open source under the MIT license and the stewardship of the DuckDB Foundation.

> “A company’s data is often spread across several systems, each with its own version of SQL, and every mismatch is another chance for an agent to stumble.”

Separately, there has been activity across the broader DuckDB ecosystem. Just a day before AWS announced its DuckLabs deal in August, [MotherDuck announced its own acquisition of Tower](https://thenewstack.io/motherduck-tower-acquisition-python/), a data infrastructure startup whose technology enables agents to build and execute data pipelines.

For developers and agents working across AWS’s analytics services, perhaps the biggest long-term benefit will be the ability to write a query once and execute it across multiple systems — potentially even testing it locally on a laptop before running it in the cloud.

“For agents, that changes how they work,” AWS explains. “A company’s data is often spread across several systems, each with its own version of SQL, and every mismatch is another chance for an agent to stumble.”

The post [AWS is rebuilding its analytics stack for AI agents. DuckDB is at the center of it.](https://thenewstack.io/aws-duckdb-athena-redshift-emr/) appeared first on [The New Stack](https://thenewstack.io).