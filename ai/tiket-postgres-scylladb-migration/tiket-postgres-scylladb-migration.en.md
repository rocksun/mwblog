![Abstract red light trails converging under tension, symbolizing tiket.com migrating high-throughput workloads from Postgres to ScyllaDB.](https://cdn.thenewstack.io/media/2026/12/edbc2731-dmitrii-shirnin-eb0zhhenecq-unsplash-1024x683.jpg)

Behind all the hotels and flights that you book online, there’s a data layer processing billions of rows of dynamic and sensitive data – ideally, in real time. Write delays cause overbookings, and scaling downtime costs revenue. So you can imagine that tiket.com’s engineering team was under pressure when their Postgres-based system experienced periodic 4-hour write delays and 2 full outages within a week.

Tiket, Indonesia’s largest online travel agency, went quite far with Postgres. But after they hit a wall, the team started exploring different paths forward.

Their Engineering Manager, Abdurohman Abdurohman, recently shared their attempts at optimizing Postgres – some successful, some not – and how they ultimately relieved the write bottleneck by migrating to ScyllaDB.

You can watch or read the highlights from his Monster Scale Summit talk below.

Note: If you’re interested in extreme scale engineering, [here’s a free pass to Monster Scale Summit 2027](https://lp.scylladb.com/monster-scale-summit-2027?latest_sfdc_campaign=701jo000001vmto&campaign_status=Submitted&utm_campaign=smo%20new%20stack%202027-03-10%20monster%20scale%20summit&utm_medium=social%20media%20-%20organic&utm_source=the%20new%20stack&lead_source_type=the%20new%20stack). It’s intentionally virtual, so you can learn from engineers at Stripe, Airbnb, Perplexity, Pinterest, Supabase, Honeycomb, Disney+, and more – from wherever you like.

## Booking = billions of rows behind the scenes

Tiket runs on a heavily interconnected ecosystem where partners and suppliers continuously stream updates, including details like room availability and pricing. For example, a single hotel configures different prices and availability for each room and rate plan, for each day up to 365 days in advance (and sometimes more).

![Infographic describing high write throughput](https://cdn.thenewstack.io/media/2026/12/56f71bb6-image3-1024x576.png)

As the business grew, they integrated with more suppliers, and the volume of incoming messages increased exponentially. But processing still had to occur in real time to keep customers – and partners – satisfied. When a database write delay results in two separate travelers booking the last available room, finger-pointing and frustration follow.

> “When a database write delay results in two separate travelers booking the last available room, finger-pointing and frustration follow.”

Tiket’s Postgres instance reached its tipping point a couple of years ago, when it started processing millions of rows per minute and grew to over 2.7B rows. Write delays sometimes reached 4 hours. Then, Postgres went down twice in one week, with 15+ hours of total downtime causing significant revenue loss.

Abdurohman explained, “The root cause was a bloated table with an overwhelming number of dead tuples – over 3B rows. This happened because we had a very rapid update operation from the suppliers, combined with a clean-up script that removed over a million old rows per day. Together, these operations caused dead tuples to grow extremely fast – to the point where Postgres’s autovacuum could no longer keep up.”

## Exploring the Postgres write bottleneck

The team attempted a quick fix by scaling up the hardware. It sufficed for a while, but after the data kept growing, the same issue resurfaced. After a few more rounds of scaling up, they gave up. “It no longer made sense for us to scale it further because of the cost and machine limits, and because the write performance also didn’t increase proportionally as we scaled it,” Abdurohman noted.

Along with scaling, they also attempted optimizations such as query and index tuning, Postgres parameter tuning, denormalizing tables to reduce joins, and upgrading Postgres from version 9.6 to 12. Performance improved, but not as much as they had hoped.

Turning to the application layer, they implemented [Change Data Capture](https://thenewstack.io/the-new-economics-of-open-source-data-infrastructure/) (CDC) using Redis to filter out redundant data. They also added Kafka priority queueing (e.g., for short check-in lead times and top-selling hotels). Again, this helped, but not as much as they needed. “It was also costly because we needed a good-sized Redis to run such a process at that scale,” Abdurohman added.

![Workflow diagram showing an implementation of CDC using Redis to filter out redundant data.](https://cdn.thenewstack.io/media/2026/12/0699c5fe-image2-1024x431.png)

*Pre-migration write path. Updates pass through an integrator service to the core service, which writes to Postgres. A Redis-based CDC step filters redundant updates, and a Kafka-based priority queue orders the filtered results before they’re streamed back to the core service.*

Their final optimization attempt [was table partitioning](https://thenewstack.io/build-and-deploy-scalable-technical-architecture-a-bit-easier/): dividing the massive tables into smaller monthly chunks. Instead of deleting millions of individual rows, they could simply drop an entire past month’s partition. This helped prevent the table bloat that previously caused the downtime.

## Mapping out the path forward

“We still couldn’t completely solve the problem,” Abdurohman shared. “They [these optimizations] just gave us some breathing room for a while; we still couldn’t really ensure that the system was stable and scalable enough to support business growth in the long run. So after  deep consideration, we decided to [explore an alternative database](https://thenewstack.io/sprig-postgres-scylladb-migration/) that could fulfill our needs.”

Thinking that NoSQL would be a better fit for their workloads, they started evaluating options like Cassandra, DynamoDB, Aerospike, Elasticsearch, and Google Spanner. They were leaning towards Cassandra, but then stumbled on [a Discord engineering blog about their move from Cassandra to ScyllaDB](https://discord.com/blog/how-discord-stores-trillions-of-messages). That led them to think twice about Cassandra…and piqued their interest in ScyllaDB.

Per Abdurohman, “Choosing ScyllaDB was not an easy decision. It was a relatively new technology with a smaller community, and we weren’t sure whether it was here to stay. But in the end, when we reflected on our biggest challenge, ScyllaDB stood out as the better option. In many benchmarks, it consistently performed better across key metrics, especially performance. So we braced ourselves and decided to move forward with ScyllaDB.”

To get up and running, they shifted their data model for the “query-first” approach recommended for ScyllaDB (as well as Cassandra and other high-performance NoSQL options). Then it was time for some head-to-head performance testing, pushing both systems to their limits.

> “At first, the numbers felt too good to be true, so we reran the tests multiple times, and the results held. Everyone was shocked.”

Abdurohman said, “At first, the numbers felt too good to be true, so we reran the tests multiple times, and the results held. Everyone was shocked.”

Here are those initial performance test results:

* 257X higher write throughput
* 25X lower write latency
* 16X higher read throughput
* 14X lower read latency

![Chart showing ~257x higher write throughput.](https://cdn.thenewstack.io/media/2026/12/604536d3-image6-1024x576.png)

At that point, they fast-tracked the migration.

## From Postgres to ScyllaDB in production

To avoid disrupting tiket’s many customers and partners, the team used a [dual-write migration strategy](https://thenewstack.io/lessons-learned-from-real-world-nosql-database-migrations/).

After checking that the writes to ScyllaDB looked right, they used one script to backfill pre-existing Postgres data (that took ~20 hours), then another script to compare the results. “When we found a discrepancy, we checked the root cause,” Abdurohman explained. “If it was a code issue, we fixed it; if it was a data issue, we re-dumped the data for those particular hotels and then re-ran the comparison script, and so on, until the matching percentage was high enough, like over 99%.” Finally, they gradually shifted read traffic over to ScyllaDB.

Then came the moment of truth: how will it perform in the real production environment?

The production results weren’t as extreme as the ones from their initial performance tests. The performance experiments showed how each database performed under extreme load, while the production results reflected actual user traffic. Still, the team was quite pleased.

Abdurohman shared the following results, comparing the same traffic on both databases:

![Chart showing ~30x lower write latency.](https://cdn.thenewstack.io/media/2026/12/b850b691-image4-1024x576.png)

*Production write latency, Postgres vs ScyllaDB. Database write latency is measured from 09:00 to 21:00 on one day, with both databases receiving the same traffic. Write throughput (top) arrives in bursts around 13:00 to 15:00 and near 17:00. Postgres runs at about 100 to 150 ms in the morning, rises to 200 to 300 ms from about 13:00, peaks at 445 ms, and stays high even after traffic subsides. ScyllaDB runs at 7 to 9 ms for most of the window and briefly peaks at 29 ms. Abdurohman summarizes the gap as about 30X (300 ms vs 10 ms).*

![Chart showing ~12x lower production read latency.](https://cdn.thenewstack.io/media/2026/12/f0faa536-image7-1024x576.png)

*Production read latency, Postgres vs ScyllaDB. The read latency is shown over ~1 day of production traffic. Postgres averages 242 ms (max 270 ms). ScyllaDB averages 19.9 ms (max 27.8 ms), about 12X lower (mean). Reads were not a significant problem on Postgres (thanks to read replicas), but the team was happy to take this improvement as an unexpected bonus.*

![Chart showing ~200x lower production write delay.](https://cdn.thenewstack.io/media/2026/12/b4fd8458-image1-1024x576.png)

*Production write delay, Postgres vs ScyllaDB. Delay in storing supplier updates from 09:00 to 21:00 on one day (with both databases receiving the same traffic). The Postgres delay builds from about 13:00 and peaks at 1.51 hours, with a mean of 19.7 minutes over the window. ScyllaDB delay remains near zero except for a few short spikes. Abdurohman describes the result as a drop from above 1.5 hours to under 20 seconds, about 200X.*

“Slashing the write delay from above 1.5 hours to under 20 seconds – actually, the majority were even less than that – was the biggest payoff,” Abdurohman said. “This was causing a lot of customer problems. And indeed, after a couple of weeks, we saw the number of cases drop significantly.”

> “Slashing the write delay from above 1.5 hours to under 20 seconds was the biggest payoff.”

Abdurohman called ScyllaDB’s upsert behavior one of the biggest performance enablers for their workload. Suppliers send updates without knowing whether a row already exists. On Postgres, the team first read the existing row at the application layer to choose between insert and update – and that slowed writes while causing race conditions that impacted updates’ order. The team later switched to INSERT … ON CONFLICT DO UPDATE, which still reads the row first. ScyllaDB treats every write as an upsert and keeps a timestamp per column, retaining the latest value of each when the versions merge. That way, suppliers can send partial updates (e.g., price only, availability only, or restrictions only), and the system can write whatever arrives –  without having to read it first.

## Cost, scalability, and admin impact

Beyond performance, the database migration project helped the team lower cost, improve scalability, and reduce the admin burden.

The team managed to cut infrastructure costs by 60–70%. “ScyllaDB’s CPU usage was far more efficient, and it can maintain disk utilization consistently over 90% for most of the time without any impact,” Abdurohman explained. “On Postgres, we usually kept it under 70% to maintain its stability.”

![Table showing a breakdown of the cost savings from using ScyllaDB.](https://cdn.thenewstack.io/media/2026/12/55d47d6b-image5-1024x576.png)

With the new approach, they no longer needed workarounds like CDC with Redis, priority queueing, or other solutions. That saved costs while simplifying their process.

Scalability improved too. As Abdurohman put it, “Our system is now more scalable than ever, especially when it comes to increasing write capacity. We can simply add a node to the cluster whenever the business wants to increase system capacity, with ease and no downtime at all – it’s just business as usual now. That gives us peace of mind that we can support business growth for years to come. On top of that, ScyllaDB also provides a more proportional capacity increase as we scale out the cluster, resulting in a better cost-to-capacity ratio.”

The team members responsible for the database also appreciate the lower admin. Postgres required daily monitoring: CPU usage, latency, dead tuples, autovacuum, and so on. They often had to fine-tune or throttle the application speed to avoid overwhelming the database. “And when we wanted to scale it up, we had to do it at midnight because it required downtime and we had to bear some business losses – so it was a complete nightmare for us,” Abdurohman said.

He continued, “But when we migrated to ScyllaDB, we experienced a completely different level of peace of mind. Even in the early days after release, it worked smoothly out of the box, without requiring much manual tuning or tweaking. I think this was because of features like auto performance tuning, workload prioritization, and efficient compaction, which allowed it to adapt to the workload very well and keep performance stable.”

## Tips for future database travelers

Wrapping up, Abdurohman offered this advice to his peers embarking on their own database migrations:

“The migration was very successful, and the results were extremely positive across key metrics like performance, scalability, cost, and more. But what we want to highlight is that this impressive outcome came from choosing the right technology for the use case. So the starting point should never be picking the best technology in the market, but rather understanding the use case, the workload, the behavior, and the needs of the system first –  then finding a suitable solution or technology for that.”

The post [200X lower write delays: Why tiket.com replaced Postgres with ScyllaDB](https://thenewstack.io/tiket-postgres-scylladb-migration/) appeared first on [The New Stack](https://thenewstack.io).