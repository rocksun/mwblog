![Abstract 3D ribbon of repeating ridges in green, purple, and orange on black, evoking patterns in log data](https://cdn.thenewstack.io/media/2026/12/a1271119-nemo-lqn2cdnzmb0-unsplash-1024x576.jpg)

**Better skills and runbooks won’t stop an agent** from spending the opening turns of an investigation relearning what’s in your logs, at your expense, and each additional turn costs more than the last.

The larger and more varied the dataset, the more there is to relearn. Authored context like skills and runbooks can explain what the data means, but your teams have to write and maintain it, and it quickly falls behind current patterns in your data.

> Agent memory doesn’t solve this on its own: what an agent remembers about the data will become stale as the data evolves.

These orientation turns (turns spent working out what’s in the data rather than answering the question) repeat on every investigation, because what an agent learns usually ends with the session. Agent memory doesn’t solve this on its own: what an agent remembers about the data will become stale as the data evolves.

> The cost climbs with each turn because most agent loops resend the whole conversation, so you pay for every early query again on every turn.

The cost climbs with each turn because most agent loops resend the whole conversation, so you pay for every early query again on every turn. Prompt caching makes turns more cost-effective, but the context still grows, and so do latency and crowding.

Derived context can help orient agents to your data faster, resulting in fewer orientation turns and less token burn. It does this by automatically surfacing patterns in your data and presenting them directly to the agent. Because it’s derived at ingest, it requires less maintenance and stays current as data evolves. An agent can see what’s common as soon as an investigation begins, and if the history is kept, it can also see what’s rare and what just changed.

## Derive context at ingest time from your data

An unstructured log message is usually a fixed message with variables filled in. Template mining strips out the variables, such as IDs, timestamps, and IP addresses, and keeps the fixed text as a template, collapsing millions of log lines into a much shorter list you can count. For example, a week of our own platform logs resolves more than [37 million rows to 87 patterns in a single column](https://hydrolix.io/blog/reducing-agent-token-bill-for-investigations/).

The technique is more than two decades old: [an early clustering tool for log files](https://ristov.github.io/publications/slct-ipom03-web.pdf) mined templates this way in 2003, and the [Drain algorithm](https://pinjiahe.github.io/files/pdf/research/ICWS17.pdf) refined the approach in 2017. The approach was designed to make sense of large volumes of log data and spot anomalies. Today, it gives agents valuable context and saves tokens that would otherwise be wasted on orientation turns.

If you run agentic workflows on a platform that already mines patterns, watch for three shortcuts. Patterns built from a sample miss rare templates. Patterns computed only at query time have to be rebuilt for every investigation. And patterns kept for only a few hours can’t show what changed over weeks or months.

Ideally, patterns should be built on full-fidelity data over time, with persistence in the data store. That’s the approach Hydrolix takes with its [Agent Data Layer](https://hydrolix.io/solutions/agent-data-layer/): the platform keeps every row queryable long term, and mines templates as data is written.

If your platform doesn’t mine patterns, or you’re taking a DIY approach, you can run a template miner such as [Drain3](https://github.com/logpai/Drain3), an open-source streaming implementation of Drain, in your pipeline. Give it masking rules (regular expressions for IDs, IP addresses, and other values that vary) so those values aren’t mistaken for new templates.

Write each template’s count per time window, along with when it first and last appeared, to a separate table (the inventory) stored alongside your logs. Template mining only applies to free-text fields like the message field, so for already-structured logs, add a simple field profiler. It writes a second set of rows describing each field, including its type, distinct count, null rate, and when it was first and last seen.

As your log volume grows, the inventory stays small compared to the underlying raw data as long as variables are masked well, making it much more efficient for both agents and humans to query. It acts as a guidepost for quickly identifying patterns, and an agent can use it to determine which slice of raw data it needs to investigate further without needing many orientation turns just to detect a pattern in the first place.

In a [Hydrolix test](https://hydrolix.io/blog/reducing-agent-token-bill-for-investigations/) that isolated exactly that difference, the agent with the pattern already surfaced named it in its first reply and finished on its second turn. In contrast, the agent without it didn’t reach that pattern until turn six. Both answered correctly in every run, and the agent with the pattern used 41 percent fewer tokens at the median, with the same savings on two vendors’ models.

> In the raw logs, a template that fires a dozen times a month is buried under millions of log lines…

Those 87 templates from our own logs are few enough for an agent to read in a single pass, and as a history of templates builds over time, an agent can also see which templates are rare or new. In the raw logs, a template that fires a dozen times a month is buried under millions of log lines, and against a window of only a few hours, it may not appear at all.

## Check how much your agents spend on orientation

If you’re wondering whether your agents are burning too many turns relearning your data with each investigation, you can start with a quick check: count the turns across several recent investigations. One long investigation might just be a hard question, but if routine questions regularly take many turns, orientation is a likely cause, especially if you’re not already deriving context.

If you have a chance to dig deeper into your investigations, you can read the transcripts and mark the orientation turns. This takes a bit more work, and you’ll need to determine which turns were spent working out the data (orientation) versus actually advancing the question closer to an answer. If you’re spending too many turns on orientation, derived context can help. And if you’re using a platform that already includes pattern mining, watch for common shortcuts: patterns that come from a sample, are computed only at query time, or are kept for too short a period to surface interesting patterns and anomalies.

[***Hydrolix***](https://hydrolix.io/) ***is the data layer for operational intelligence at internet scale, powering CDN, security, and AI workloads.***

The post [How much are you paying your agents to relearn your logs?](https://thenewstack.io/agent-log-template-mining/) appeared first on [The New Stack](https://thenewstack.io).