**A spacecraft might deliver an entire flight’s worth of sensor data** the moment it lands. A factory generates new readings every millisecond and never stops.

Both are time series workloads, but they place very different demands on the underlying infrastructure.

[Ritwika Ghosh](https://www.linkedin.com/in/ritwika-ghosh), product manager at [InfluxData](https://www.influxdata.com/), sees this variation across the company’s customer base. Daily data volumes range from a few gigabytes to several terabytes. Some customers know roughly how much data they’ll ingest each hour, while others must account for unpredictable spikes.

The challenge extends beyond ingesting that data. As deployments scale across more devices, sensors, and systems, engineers need to maintain visibility into individual assets without sacrificing query performance or driving up storage costs. When that data reflects conditions in the physical world, speed and precision matter. Across aerospace, manufacturing, and robotics, detecting the earliest signs of equipment failure can mean the difference between a scheduled repair and a shutdown.

> “When you’re ingesting terabytes of data a day and need to make decisions in real-time, managing the database becomes an engineering challenge in itself.”

“When you’re ingesting terabytes of data a day and need to make decisions in real-time, managing the database becomes an engineering challenge in itself,” Ghosh told *The New Stac*k. “We want teams focused on what they can build with that data, not on the infrastructure required to support it.”

[InfluxData](https://www.influxdata.com/) is addressing these challenges with the latest release of [InfluxDB 3 Cloud](https://www.influxdata.com/products/influxdb3-cloud/), a high-performance time series database built for the workloads that stress a database most. It can ingest millions of data points per second and return recent data in under 10 milliseconds. Unlimited cardinality lets teams track any single device as deployments grow to billions of unique series, while low-cost object storage keeps years of history affordable.

[Now generally available](https://www.influxdata.com/blog/influxdb-3-cloud-ga-azure-aws/?utm_source=vendor&utm_medium=referral&utm_campaign=Trial-Cloud-3.0&utm_content=the-new-stack-sponsored-article), it brings the [InfluxDB 3 Enterprise](https://www.influxdata.com/products/influxdb3-enterprise/) feature set to a fully managed, single-tenant service on AWS and, for the first time, on Microsoft Azure.

![](https://cdn.thenewstack.io/media/2026/12/3fe7f617-image-1024x600.png)





*Click image to enlarge.*

## **Maintaining granular visibility at scale**

Consider a fleet operator putting several hundred additional vehicles on the road ahead of its busiest time of year. Each vehicle generates telemetry across hundreds of sensors, and the database needs to handle the growing volume, resolution, and cardinality of the data. InfluxDB 3’s high-speed ingest and unlimited cardinality allow engineers to accommodate that growth without sacrificing visibility into individual vehicles, components, or sensors.

An operator investigating a vehicle fault can query the latest sensor readings alongside years of operating history to pinpoint when a problem started. Low-cost object storage makes it affordable to retain that history at high resolution, preserving details that might otherwise be lost through data aggregation.

Teams also don’t have to wait for an operator to spot a problem. InfluxDB 3’s Processing Engine lets developers run Python code directly within the database to analyze incoming readings, detect anomalies, and automatically trigger alerts. It also handles routine time series management jobs, including downsampling. Because the logic runs where the data is written, there’s no separate processing service to deploy and no pipeline to move data through.

## **Taking database management off engineers’ plates**

For engineers running a self-managed [time series database](https://thenewstack.io/what-are-time-series-databases-and-why-do-you-need-them/ "time series database"), the infrastructure decisions start early.

“Before you even start writing data, you need to figure out how much capacity to provision, how to monitor it around the clock, how to set up logging and how to manage access,” Ghosh said. “And that’s before you get to the work you actually want to be doing.”

With InfluxDB 3 Cloud, engineers can start using an instance with dedicated compute and storage in minutes. They choose an instance size, a scaling mode, and a backup schedule, while InfluxData handles infrastructure maintenance, patching, and upgrades with zero downtime. Instances automatically scale up or down within customer-defined limits as workload demands change, giving teams control over both cost and performance.

The InfluxDB 3 Cloud console gives engineers visibility into instance performance, with dashboards that track CPU, memory, ingest rates, and query activity. Teams can also monitor resource consumption and costs at the instance level, including storage, API requests, and vCPU hours.

For organizations without a dedicated database infrastructure team, that means fewer engineering hours spent keeping the database running. For those that already have one, it frees up resources to build applications that use the data.

## **Keeping control in the cloud**

Handing responsibility for database infrastructure to a third party doesn’t mean handing over every decision about how that database operates.

Customers can set backup schedules and use database-level roles to control which data each team or application can access. They can also bring their own encryption keys through [AWS Key Management Service or Azure Key Vault](https://docs.influxdata.com/influxdb3/cloud/reference/cloud-providers/). InfluxData sets up customer-managed keys on request.

![](https://cdn.thenewstack.io/media/2026/12/469a2673-image-1024x676.png)





*Click image to enlarge.*

For Ghosh, one challenge in developing a managed database service is deciding how much of the underlying infrastructure customers want to see.

> “Engineers want control over the decisions that affect performance, security and cost, but they don’t necessarily want responsibility for every piece of infrastructure underneath.”

“Engineers want control over the decisions that affect performance, security and cost, but they don’t necessarily want responsibility for every piece of infrastructure underneath,” Ghosh said. “That’s the balance we wanted to strike with InfluxDB 3 Cloud.”

Ghosh sees InfluxDB 3 Cloud as particularly well suited to organizations managing high ingest rates, high-resolution data and large numbers of concurrent users, with enterprise-grade security and reliability requirements.

## **Bringing InfluxDB 3 to Azure**

Azure support was driven in large part by conversations with customers outside the United States, according to Ghosh. Some organizations had company-mandated restrictions on which cloud providers or regions they could use, limiting their deployment options.

InfluxDB 3 Cloud offers the same Enterprise features and cloud console on AWS and Azure. Each instance runs in one region on one provider, so teams can choose a location based on the cloud they already use, where their data originates, and where it’s consumed.

![](https://cdn.thenewstack.io/media/2026/12/91abd83a-image-1024x576.png)





*Click image to enlarge.*

For a manufacturer with several plants across Europe, for example, Ghosh recommends running the database as close to the data source as possible, while also considering the geographical location of the applications that consume it.

Both cloud providers offer private connectivity, with InfluxData enabling it at the customer’s request.

## **Putting your own data to the test**

InfluxData offers a 30-day free trial of InfluxDB 3 Cloud, with no credit card or purchase commitment. The trial runs on AWS in a US region; teams interested in another region or Azure can [contact InfluxData’s sales team](https://www.influxdata.com/contact-sales-3-cloud/?utm_source=chatgpt.com) to arrange a trial or discuss a proof of concept.

Ghosh, who worked as a practitioner before becoming a product manager, recommends that engineers start with their own data.

> “A benchmark can tell you how fast a database is under a particular set of conditions, but what matters is how it performs under yours.”

“I always encourage engineers to test with their own data and the queries they’d actually run in production,” Ghosh said. “A benchmark can tell you how fast a database is under a particular set of conditions, but what matters is how it performs under yours.”

That could mean looking for a single anomalous sensor reading among millions of records or running analytical queries across a larger dataset.

For teams weighing the cost of running their own time series database against a fully managed service, the trial is also a chance to assess how much work goes into configuring, monitoring, and managing a deployment.

![](https://cdn.thenewstack.io/media/2026/12/3fe7f617-image-1-1024x582.png)





*Click image to enlarge.*

How fast a database returns a query is only one measure of its value. How much engineering time it takes to keep that database running is another.

[**Try InfluxDB 3 Cloud for free.**](https://www.influxdata.com/influxdb3-cloud-signup/?utm_source=vendor&utm_medium=referral&utm_campaign=Trial-Cloud-3.0&utm_content=the-new-stack-sponsored-article)

[YOUTUBE.COM/THENEWSTACK

Tech moves fast, don't miss an episode. Subscribe to our YouTube
channel to stream all our podcasts, interviews, demos, and more.

SUBSCRIBE](https://youtube.com/thenewstack?sub_confirmation=1)

Group
Created with Sketch.

[![](https://thenewstack.io/wp-content/uploads/2026/05/1cf43e50-cropped-bc46c9c3-headshot-disrupt-600x600.png)

Carly Page is a technology journalist covering cybersecurity, digital policy, and emerging tech, with more than 15 years’ experience reporting on how systems break and who gets burned when they do. She previously served as senior cybersecurity reporter at TechCrunch,...

Read more from Carly Page](https://thenewstack.io/author/carly-page/)