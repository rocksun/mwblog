![As AI agents accelerate data exploration and analysis, enterprises face growing challenges around query costs, performance and trust. In this episode of The New Stack Podcast, recorded at AWS re:Invent 2026 in Las Vegas, Nick Lucchesi speaks with Barry McCardel, CEO and co-founder of Hex, about rebuilding its analytics platform for the agentic AI era and leveraging DuckDB as a foundational technology.](https://cdn.thenewstack.io/media/2026/12/8b66bce9-thumbnail-37-1024x576.jpg)

**Public benchmarks have become the default shorthand** for judging open-weight models, but for engineers building production systems, they answer only part of the question. A benchmark captures how a model performs at its best, on a fixed set of tasks. In production, a model has to work repeatedly, and the result depends on factors no leaderboard shows: the information fed to the model, the accuracy that follows, and whether the system completes the task accurately at all.

That gap between benchmark and production was the starting point for a recent episode of *The New Stack* podcast, in which [Ryan Hanrui Wang](https://linkedin.com/in/ryan-hanrui-wang-34458217a), SVP of Applied AI at [Nebius](https://nebius.com/), argued that model selection should be treated as a measurement problem in its own right, spanning accuracy, performance and economics.

VIDEO

Wang told the podcast that accuracy is definitely the starting point, adding: “Teams typically begin with a closed-source model to establish a baseline, then test a range of open-source models of different sizes, from around 500 billion parameters up to a trillion or more.”

The question is not whether the open model matches the closed model exactly, but whether the gap is small enough to close later. “Maybe similar accuracy, or even a little bit lower, because we can also do some post-training to improve and recover the accuracy,” he said. “In general, it shouldn’t be a huge gap.”

The second measure is performance. Interactive workloads need a minimum number of tokens per second per user, and not every inference provider can meet that bar. Wang said this is where providers and users work together: traffic patterns, input and output lengths, and cache hit rates all shape how an inference system should be configured for a specific workload.

The third measure is economics, and Wang urged caution. The unit economics of open models are usually quoted per token, and per token, open models are almost always cheaper. But the real number that matters, he said, is the cost per task.

A weaker model may loop on a hard problem, repeating itself without reaching a correct answer, consuming far more tokens than a stronger model that gets there in one pass. “Although the per-token price is lower, the overall per-task price may not be much lower,” he said. “The engineering team should evaluate not only on the token level, but also on the task level.”

Wang framed the central tension in inference serving as a trade-off between interactivity, measured in tokens per second per user, and overall throughput per GPU or per megawatt. He suggested a GPU is like a restaurant. With a single customer and ten servers, the service is excellent, and the customer is delighted, but the restaurant earns almost nothing. At rush hour, every table is full, and dishes take longer to arrive, but the restaurant serves far more customers overall.

In production, the interactivity target acts as a hard constraint. If a workload needs 200 tokens per second per user, anything slower feels sluggish, regardless of throughput. Within that constraint, teams apply system-level optimizations to increase throughput.

Two techniques dominate. The first is wide expert parallelism, in which the experts of a mixture-of-experts model are split across GPUs. The second is prefill/decode disaggregation. When a model generates a response, Wang explained, it first has to comprehend the context, reading and preparing its memory, and only then respond token by token.

The computation patterns of those two phases are very different: prefill is compute-heavy, decode is memory-bound. Splitting them across separate compute pools lets each run with the configuration that suits it, rather than forcing a single setup to serve both. “Having those two setups can help us to maximize the throughput,” he said.

---

#### More Nebius in *The New Stack*:

---

Speculative decoding, by contrast, helps at the other end of the curve, where individual users need 500 or even 1,000 tokens per second. It works by using a smaller model to draft tokens cheaply and a larger model to verify them. Wang said this matters most for genuinely real-time systems such as cybersecurity and live chat. Agent workloads are more forgiving, he noted, because an agent can run in the background while the user does something else.

Quantization and sparsity, meanwhile, he said, benefit the whole spectrum of interactivity. He described work on Nvidia next-generation Vera Rubin hardware, whose 2:4 sparse tensor cores double throughput when two of every four weights are pruned to zero, and an algorithm his team is developing, SparseQuant, which combines that sparsity with four-bit weights.

For agentic systems, where a single task can involve many model and tool calls, the efficiency problem moves from the serving layer into the model itself. Wang described a customer building a design agent for apps and websites, with access to tens or even hundreds of tools. Different tools, or the same tools in different orders, can reach a similar outcome at very different costs: a template gets there in a few calls, building from scratch takes many more.

His team changed what the model is rewarded for. During reinforcement learning, the reward function scored not just whether the design was satisfactory, but how many tool calls it took to get there. Efficient trajectories earned higher rewards; verbose ones were penalized. The result, he said, was a reduction of more than 30% in tool calls compared with the baseline, without any loss in the quality of the final design.

Wang’s broader argument was that many teams over-provision intelligence. He sketched a scale on which the top closed-source models score 10, while the actual intelligence a given task requires is often around six. Open-source models span roughly one to eight.

That measurement, he said, means designing benchmarks and evals, running A/B tests, and watching real-time business metrics such as customer retention to confirm that a smaller model is good enough. Only then should teams walk down the capability ladder, from the best open model to smaller ones, stopping when quality starts to dent user satisfaction.

Throughout the conversation, it was made clear that none of these decisions can be made from a leaderboard. Benchmarks say what a model can do at its peak. Whether it is the right model depends on the task, the traffic, the latency budget, and, above all, the measured cost of getting the job done.

The post [Nebius says model selection should be treated as a measurement problem](https://thenewstack.io/open-model-inference-economics/) appeared first on [The New Stack](https://thenewstack.io).