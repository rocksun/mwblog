![Glowing neon line spiking upward across a dark digital grid, symbolizing surging AI infrastructure costs.](https://cdn.thenewstack.io/media/2026/12/5c2709fd-rodion-kutsaiev-pj9yttuo9ce-unsplash-1024x576.jpg)

Fifty-six percent of CEOs say AI still hasn’t moved the needle on revenue or cost, according to [PwC’s 29th Global CEO Survey](https://www.google.com/url?q=https://www.pwc.com/gx/en/1/issues/c-suite-insights/ceo-survey.html&sa=D&source=editors&ust=1797570520799646&usg=AOvVaw1CtZz9xnQiRRPEKbNvj6Zf), released January 19, 2026. Only twelve percent say it’s delivered both. It’s a blunt signal that most organizations still can’t answer a basic question: what did this cost, and was it worth it?

Here’s a version of that question you’ve probably lived through. Finance pings you because an AI line item tripled overnight. You pull up the dashboards: requests, jobs, GPU utilization, all present and accounted for. None of it tells you which pipeline, which workload, which agent did it. The signal was there the whole time, sitting somewhere inside the pipeline. It just never reached the report anyone downstream reads.

## AI costs don’t fit the billing categories built for VMs and storage

A normal cloud bill lists virtual machines, storage, and compute hours. AI workloads bill differently, and three areas often go unattributed:

* **[Tokens and inference requests](https://thenewstack.io/finops-ai-token-economics/):** These swing widely by call, and a bad retry loop can multiply them without producing anything useful.
* **GPU consumption:** Reserved capacity, idle time, and shared accelerators often land as one infrastructure charge instead of being split out by pipeline.
* **Everything around the model:** Embedding generation, retrieval, orchestration, and data prep can run in a different system from the model call you’re trying to cost.

Here’s how the first of those gaps plays out. Picture a hosted model shared by five product teams. One team’s agent gets stuck repeating a failed tool call, and request volume climbs well past normal before anyone has tagging in place to catch it. The provider logs every request, but its report can’t say which application, agent, or deployment is responsible.

Ninety-eight percent of respondents now manage AI spending in some form, according to the [FinOps Foundation’s State of FinOps 2026 report](https://www.google.com/url?q=https://data.finops.org/&sa=D&source=editors&ust=1797570520800201&usg=AOvVaw1etlSMJsIM3v1xXDHUgUNF), up from just 31% two years ago. That’s how fast AI cost tracking has spread. But whether anyone’s solved the underlying attribution problem is a separate question, and for most teams, the answer is no.

For the engineer running that pipeline, cost monitoring starts somewhere boring: preserving context. Which request belongs to which job. Which job belongs to which service. Which service has a name attached to it when something goes wrong.

## Cutting AI costs and knowing who’s driving them are different problems

Say that same engineer spots a batch job burning through twice the compute it needs. Easy fix: trim the configuration, and the bill drops. Except four other teams share that cluster, and fixing the waste doesn’t tell you which team’s workload created it in the first place.

Data cost optimization asks which resources or jobs are wasteful, leaning on idle GPU time, query efficiency, retry rates, the stuff you’d expect. Cost attribution asks something else: which workload, which owner, generated this specific expense. That answer comes from job IDs, request counts, usage windows, and an allocation rule somebody documented in advance. [FinOps practitioners](https://www.google.com/url?q=https://www.acceldata.io/finops&sa=D&source=editors&ust=1797570520800507&usg=AOvVaw3WTrDLFbqhg0R3wUyUWQNm) need both kinds of evidence, but it’s engineers, through how they instrument and design resources, who determine how accurate either one ends up being.

> “You can shrink your total GPU bill and still have no idea what one specific feature costs per inference, or per successful outcome.”

You can shrink your total GPU bill and still have no idea what one specific feature costs per inference, or per successful outcome.

## Engineering sees the cost problem before finance can explain it

The engineer in this story can usually tell you exactly which release spiked model calls, or which job hogged a GPU all weekend. Traces, logs, scheduler records, model gateway metrics – the evidence is all sitting right there.

A defensible cost entry needs more than a job ID.

Here’s where it falls apart. An orchestration run has its own ID. A warehouse query has a different one. A model request has a third. Nobody designed these to line up, so when you try to join them, you can’t, and a pipeline’s true cost turns into a reconstruction project days after anyone could have done anything about it.

Fixing that means instrumenting four things, in this order:

1. **A stable workload identifier** that carries through orchestration, data processing, and every model call.
2. **An owner and an environment**, so a dev experiment isn’t mistaken for production traffic.
3. **The billable units** (GPU time, warehouse credits, tokens, and request counts) tied to the exact usage window they came from. [OpenTelemetry’s GenAI semantic conventions](https://thenewstack.io/ai-observability-through-interoperability/) standardize token and model-call attributes, and FOCUS, the FinOps Foundation’s [open billing specification](https://thenewstack.io/tokenomics-foundation/), normalizes billing data across providers.
4. **A documented rule for splitting shared or pooled capacity**, instead of defaulting to an even split because nobody wanted to think it through. OpenCost handles that for shared Kubernetes and GPU costs.

Steps 1 and 2 can be as simple as attributes on every span your service emits:

```

Python
resource = Resource.create({
    "service.name": "support-agent",
    "app.workload.id": "wl-support-agent-0142",
    "app.owner": "support-platform-team",
})

```

Get all four right, and someone can trace a dollar figure back to the workload, the owner, the usage, and the method that produced it.

This isn’t just a finance problem dressed up as an engineering one. If a new agent design doubles model calls per completed task, the engineer who shipped it needs that number to know if the extra work was worth it, long before finance ever asks.

The FinOps Foundation’s 2026 research lists granular AI cost monitoring and pre-deployment architecture costing among what practitioners are asking for.

> “The real test doesn’t change: can you trace a charge on the report back to the execution record that created it? If you can’t, another dashboard isn’t going to fix that for you.”

The real test doesn’t change: can you trace a charge on the report back to the execution record that created it? If you can’t, another dashboard isn’t going to fix that for you.

## Catch runaway spend while it’s running

A retry storm doesn’t check the calendar for when your billing cycle ends. An agent can hammer the same model or tool over and over, each individual call looking perfectly normal, so by the time the combined charge shows up, the whole thing is long over.

So what’s worth alerting on? Token volume per workload, requests per completed task, and spend against a per-workload threshold. If any one of them climbs out of line, that’s your retry storm showing up early. But an alert only tells you something’s wrong. Stopping it still takes a limit or spend cap someone set up in advance.

> “A retry storm doesn’t check the calendar for when your billing cycle ends.”

Cost per request isn’t always the number that matters. Take an agent that keeps retrying until it finishes: cost per successful outcome can expose waste a lower average token price would hide completely. A good alert, then, just gives you somewhere to start: which run changed, how its usage drifted from normal, and roughly what that drift is going to cost.

## Building chargeback and showback finance can trust

Chargeback and showback sound like finance paperwork, but whether anyone trusts the numbers comes down to decisions made way earlier, when services get instrumented and workloads get scheduled, long before month end.

Three steps, in order, make those numbers hold up:

1. **Start with showback.** Publish attributed costs (workload, owner, time period, billable units, and allocation method) without moving any actual budget yet. Let teams push back on missing tags, disputed ownership, or obvious double-counting before any of it hardens into a chargeback entry.
2. **Attribute at run time.** Once that’s settled, attribute consumption the moment a workload runs, capturing identifiers and usage at execution time even if the final rate shows up later. Write down whether shared GPUs or clusters get billed by measured usage, reserved capacity, or some other rule you can defend.
3. **Forecast from engineering signals.** Use the numbers engineers already watch, such as workload volume, tokens per completed task, and GPU hours per run, instead of building a separate finance model off last month’s invoice and hoping it holds.

## A fragmented data estate makes AI costs harder to control

[Research Acceldata ran with GLG](https://www.google.com/url?q=https://www.acceldata.io/newsroom/acceldata-launches-autonomous-data-ai-platform-for-agentic-ai-era&sa=D&source=editors&ust=1797570520802020&usg=AOvVaw3lUf2jYpDCZ-5jQEPL6uo0) among C-level executives at Fortune 1000 and Global 2000 companies found that 75% are running four or more data platforms in production at once. For an engineer, that usually means reconciling a cloud GPU bill, a warehouse usage report, on-premises metering, and model API charges, all for the same pipeline.

Picture that pipeline stretched across hybrid infrastructure. Each stage records something different, and engineering has to preserve something different at each one.

|  |  |  |
| --- | --- | --- |
| **Stage** | **What the system records** | **What engineering must preserve** |
| On-premises extraction | Server capacity, storage, and shared overhead | Run identity, plus a rule for splitting the shared cost |
| Cloud transformation | Query time and warehouse credits | A clean job-to-pipeline map and usage windows that line up |
| Model inference | Requests and tokens | Which calling service, agent, or sub-agent owns each one |

Different billing cycles, units, and tags mean that even accurate provider reports don’t add up to one end-to-end number. A shared workload ID helps join the records, but you also need consistent timestamps, pricing assumptions, and a rule for splitting shared expenses, or costs get dropped, double-counted, or pinned on the wrong team.

Capacity planning suffers too: without a trustworthy cost per run, next quarter’s compute budget becomes a guess based on totals that were never meant to be compared.

## The bill finance sees should match the pipeline engineering runs

Change an agent’s retry policy, or tweak a pipeline’s compute configuration, and you’ve changed its economics in the same move, whether you meant to or not. Those calls get a lot easier to judge once you can compare a deployment against real cost per run, per inference, per completed task. That’s what cost observability buys you: the link between execution and expense, kept intact instead of reconstructed after the fact.

> “That’s what cost observability buys you: the link between execution and expense, kept intact instead of reconstructed after the fact.”

Finance needs one thing: a number someone can explain, which workload ate the resources, who owns it, how the charge got calculated. Catch those answers while the pipeline is still running, and a team can act on an overrun before it compounds. Miss that window, and everyone ends up reconciling invoices long after the money’s gone.

That engineer pulled into the finance thread at the start of this piece had the answer somewhere in the pipeline the whole time. The only thing missing was timing. Solve that timing problem at enough companies, and the next CEO survey might finally tell a different story.

The post [Cost observability is the missing link between your AI pipeline and your CFO](https://thenewstack.io/ai-cost-observability-cfo/) appeared first on [The New Stack](https://thenewstack.io).