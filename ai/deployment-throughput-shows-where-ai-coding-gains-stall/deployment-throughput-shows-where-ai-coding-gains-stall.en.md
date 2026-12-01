![](https://cdn.thenewstack.io/media/2026/12/5d593ecf-beatriz-camaleao-0gioxx3xbwi-unsplash-1024x648.jpg)

Despite the introduction and evolution of AI assistants and agents, deployment rates remained flat through 2024 and 2025. However, in 2026, deployment rates started climbing, and haven’t stopped. But the increase isn’t evenly spread across organizations.

When I looked at data from [Octopus Deploy](https://octopus.com) for 2,406 organizations and tracked deployment volumes over a 36-month window, improvements fell into two distinct groups. The majority of organizations saw modest gains. The middle half of this group improved by 1.0× to 1.3×, which is in line with industry research on AI agents. A smaller group pulled well ahead, with its middle half increasing deployment volume by 2.8× to 5.9×.

The difference between these groups isn’t how they prompt or which model they use. It’s what happens after the code is written.

## Two improvement clusters

The clusters are based on deployments to any environment, whether that’s a production deployment, a static pre-production environment like test or staging, or an ephemeral environment that exists for a short time. All of these environments close one or more feedback loops that validate changes to the software, with production serving as the ultimate test of the new software version.

|  |  |  |  |
| --- | --- | --- | --- |
| **Cluster** | **Share** | **Median** | **Middle 50%** |
| Improvers | 95.8% | 1.1× | 1.0× – 1.3× |
| Accelerators | 2.1% | 3.5× | 2.8× – 5.9× |

The middle 50% column shows the range between the 25th and 75th percentiles. It describes the typical organization in each cluster without being stretched by the few that improved far less or far more.

In addition to the two improvement clusters, 2.1% of organizations had deployment rates that fell over the comparison period.

![](https://cdn.thenewstack.io/media/2026/12/c13775b0-image-1024x683.png)

### Improvers

The largest cluster is the group of improvers. Their median improvement over the comparison period was 1.1×, though at the lower end some saw little change. The improvers exhibit a performance level that matches levels attributed to AI agents in industry research and with 95.8% of organizations in this group, they can dominate the averages.

### Accelerators

The accelerators represent 2.1% of organizations. The middle half of accelerators increased their deployment volume by 2.8× to 5.9× their baseline, with a median of 3.5×. These organizations have achieved a significant improvement in throughput.

## The industry average

Studies of AI assistants and AI agents often provide modest gains. A recent [report from Harvard](https://fion.ac/jellyfish.pdf), based on data from Jellyfish, analyzed 445 million work events across coding activity, work item tracking, and work calendars. This meant they could investigate the relationship between coding activity (lines of code, commits, and pull requests) and the completion of work packages, including work items and work item collections (or “epics”).

Taking account of differences between organizations (like industry or culture), events that hit every organization in the same month (like new model releases), and the effect of company size, the change in activity, like code written or issues resolved, is measured for each month before and after a firm adopts AI, always compared with the month just before adoption. Firms adopt at different times, so those that haven’t adopted yet act as the comparison group for those that have.

AI assistants have no statistically significant effect on the output, let alone the outcome. AI agents did boost developer output, but these gains were lost downstream.

A [survey by Uplevel](https://uplevelteam.com/resources/ai-leadership-survey-2026) of 428 engineering leaders found that 39% primarily judge AI by speed, while only 29% focus on business outcomes. That flips at the top: just 11% of C-level respondents prioritize speed, while 37% prioritize business outcomes. Engineering leaders are watching the speedometer while the board is watching the destination. And while 96% are confident AI is behind the improvements they see, only 40% have used a controlled comparison to check.

This highlights how engineering leaders are focusing far too much on speed and not enough on business outcomes, leading to local optimization that fails to move the needle.

The DevOps movement proved that with an appropriate set of practices, the trade-off between speed and stability could be broken. The way coding agents are being introduced has returned us to the dichotomy. You can generate more code while doubling the time lost to rework. There’s no point casting aside stability in the pursuit of faster coding.

## You are not the industry average

When you see the modest gains in general across the industry, you might be tempted to give up and go back to hand-crafting every line of code. Before you do that, consider that the industry average describes no one in particular. When most organizations make only modest gains, they drag the mean and median toward them, and the small groups that pull far ahead disappear from view.

Clustering lets us break out of the averages and see that the curse of modest gains can be avoided. You can move from being an improver with 1.1× gains and become an accelerator with 3.5× gains. The data also show that larger gains are within reach, with the 75th percentile of accelerators closing in on a 6× improvement.

## The secret is end-to-end flow

So what do the accelerators have that everyone else is missing? It isn’t a better model or a more expensive license. Most organizations have access to the same AI tools. The difference is what happens after the code is written. When AI agents speed up implementation, the work piles up downstream: code reviews, testing, approvals, and deployment.

Uplevel found that 29% of engineering leaders now name reviewing AI-generated work as their biggest new source of friction. That burden steadily declines as organizations mature, as robust continuous integration and quality platforms reduce manual verification tasks.

That’s the secret. The organizations pulling ahead had already done the work that gives their wheels traction: automated testing, fast feedback, deployment automation, small batches, and teams trusted to ship their own changes. You won’t find monthly change approval boards, manual regression testing, or deployment gatekeepers among the accelerators. When the engine got more powerful, they had somewhere for that power to go.

For everyone else, more code means more spinning wheels. AI agents increase output; the output hits the same old bottlenecks, and the gains disappear downstream, exactly as the research describes.

There’s still plenty to learn from these groups. We need to know whether this throughput leaves unsustainable artifacts behind, like [technical debt and duplication](https://thenewstack.io/ai-coding-duplication-rose/), and how it affects wellbeing, product performance, and organizational goals. But the lesson for most organizations is already clear: stop focusing on the speed of individual stages of the software development process and start paying attention to end-to-end flow.

You can be satisfied as a modest improver right up until one of your competitors fits their tires and becomes an accelerator.

## Method: Improvers and accelerators chart

The chart shows how daily deployment volume changed for two groups of organizations. The groups were found by clustering each organization’s growth pattern since Nov 2025.

### Data

The data comes from Octopus Deploy’s telemetry from November 2023 to November 2026. Records were qualified by satisfying a 36-month window to eliminate increases attributable to other reasons, like new accounts onboarding to Octopus and rapidly increasing their deployment rate from zero to fully onboarded values. The analysis runs from November 2023 to October 2026, as November is still in progress. 2,406 organizations satisfied the data window requirements.

### Clustering

1. **Baseline:** each organization’s average daily deployments from November 2025 to October 2026 are divided by its own November 2025 figure. Every organization therefore starts at 1×. This lets us compare growth patterns without large organizations dominating the result.
2. **Log scale:** we take the logarithm of these multiples so that doubling and halving are equally spaced from 1×.
3. **K-means:** we grouped the resulting 12-month trajectories using k-means (random initialization, 10 runs, fixed random seed). We tried 4 to 8 clusters and chose the number with the highest silhouette score, measured on a sample of 2,000 organizations. Four clusters gave the best score, 0.837.
4. **Order:** clusters are numbered by their median Oct 2026 multiple, from lowest to highest.

### Reading the chart

* **X-axis:** Aug 2025 to Oct 2026. The three months before the baseline show that both groups were roughly flat before November 2025, so the growth starts after the baseline month.
* **Y-axis:** daily deployments as a multiple of the organization’s November 2025 figure. The dashed line at 1× marks the November 2025 level.
* **Solid line:** the median organization in the group for each month.
* **Shaded band:** the middle 50% of organizations in the group (the 25th to 75th percentile).
* **Legend:** the share of all 2,406 included organizations that belong to the group.

### Limitations

* **Survivorship:** requiring deployments every month excludes organizations that joined, churned, or paused. The results describe established, continuously active organizations.
* **Clusters shown:** the chart shows the two improving clusters. The two declining clusters (2.1% of organizations) are excluded.
* **The Accelerators are a small group:** with 51 organizations, a few of them can noticeably affect the group’s median.
* **Relative growth:** the multiples show growth relative to each organization’s own November 2025 level, not absolute volume. The accelerators started from a lower average number of daily deployments than improvers, but finished in October 2026 with a higher number.
* **Choices that affect the result:** the clusters depend on the November 2025 baseline, the window, and the range of clusters tested. Changing any of these can change the groups.

The post [Deployment throughput shows where AI coding gains stall](https://thenewstack.io/deployment-throughput-shows-where-ai-coding-gains-stall/) appeared first on [The New Stack](https://thenewstack.io).