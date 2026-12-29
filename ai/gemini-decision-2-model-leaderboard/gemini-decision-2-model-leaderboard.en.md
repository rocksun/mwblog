![Illustration of a robot playing chess.](https://cdn.thenewstack.io/media/2026/12/45cef1fd-ayush-kumar-bb1c6n6eeck-unsplash-1024x640.png)

Decision models are [all the rage](https://thenewstack.io/subquadratic-snap-jev-decision-model/). While traditional large language models (LLMs) are designed to generate content and reason through complex problems, decision models are concerned with a more specific task: making quick, discrete decisions. They assign probabilities to a predefined set of answers, helping AI agents determine which model to use, which tool to call, or whether a proposed action poses a security risk.

And yesterday, two titans of the technology world unveiled shiny new decision models. As *The New Stack* [reported](https://thenewstack.io/nvidia-nemotron-decision-model/), Nvidia launched [Nemotron 3.5 Decision](https://build.nvidia.com/nvidia/nemotron-3.5-decision-8b), an open 8-billion-parameter model that developers can run locally and fine-tune on their own data. But Google [also released one of its own](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/), a follow-up to the [decision model and API it introduced last month](https://thenewstack.io/google-gemini-decisions-api/).

Gemini Decision 2, as it’s called, is a native multimodal model that promises greater accuracy and lower latency than its predecessor at the same price. Unlike Nvidia’s Nemotron 3.5 Decision, though, Google’s model is proprietary, meaning developers are reliant on Google’s hosted infrastructure and don’t have access to the underlying model weights. Google has also not disclosed its parameter count.

However, [early results](https://artificialanalysis.ai/evaluations/artificial-analysis-decision-index) from independent AI benchmarking firm Artificial Analysis suggest Google has the upper hand in general-purpose decision-making. Gemini Decision 2 scored 79 on its Decision Index, up from its predecessor’s 66, tying AI model developer [Fastino](https://fastino.ai/)‘s [GLiDE v1.3](https://artificialanalysis.ai/decision-models/glide-v1-3) for first place. Nvidia’s new model, meanwhile, landed mid-table with a score of 66.

The index incorporates six evaluations, accounting for both the correctness of a model’s answers and the confidence it assigns to them, as well as the consistency of its decisions.

![Gemini Decision 2 ties for first.](https://cdn.thenewstack.io/media/2026/12/9ff8235e-leaderboard-torn-compact-1024x479.png)

*Gemini Decision 2 ties for first. (Credit: Artificial Analysis)*

## Speed comes at a price

Digging a little deeper into Artificial Analysis’s findings reveals some interesting trade-offs for developers.

Gemini Decision 2 registered substantial improvements over its predecessor across several benchmarks, including those pertaining to document classification and extraction, function calling, and factual knowledge and hallucination avoidance. On the latter, [AA-Omniscience-Decision](https://artificialanalysis.ai/evaluations/aa-omniscience-decision), Google’s new model sits 13 points ahead of its nearest competitors.

> “It shows that fast decision models can do complex science and reasoning tasks.”

In a LinkedIn post on Tuesday, [Felix Yu](https://www.linkedin.com/in/yuxinnan/), principal scientist at Google DeepMind, notes that such benchmark results point to a role for decision models beyond routing and classification.

“It shows that fast decision models can do complex science and reasoning tasks,” Yu [writes](https://www.linkedin.com/feed/update/urn:li:activity:7538723340895653889/).

There are also implications for developers upgrading from Gemini Decision 1. The new model’s Brier score (a measure of probabilistic prediction error) improved from 0.18 to 0.14 in Artificial Analysis’s testing, while its yes/no probabilities now span the full 0–1 range, rather than 0.01–0.99. Google [recommends](https://docs.cloud.google.com/gemini/platform/models/capabilities/decisions) that developers recalibrate their decision thresholds against their own labeled data before deploying the new model in production.

Google has also reduced its time per task from 211 milliseconds to 123 milliseconds, according to Artificial Analysis figures. That’s considerably faster than Fastino’s GLiDE v1.3 (351 milliseconds), though Nvidia’s Nemotron 3.5 Decision is faster still at 98 milliseconds.

![Nvidia’s Nemotron outpaces Gemini Decision 2.](https://cdn.thenewstack.io/media/2026/12/a6c269b4-speed-torn-compact-1024x438.png)

*Nvidia’s Nemotron outpaces Gemini Decision 2. (Credit: Artificial Analysis)*

It is worth noting, however, that Gemini Decision 2 sits among the more expensive decision models on the market. While Google has retained its pricing of $0.10 per million input tokens, with no charge for output, Artificial Analysis puts the cost of running one million benchmark tasks at $341. That’s around 2.4 times the cost of GLiDE v1.3 ($142), with which it shares the top spot.

> For developers building applications in which AI agents make dozens or even hundreds of decisions per run, such cost differences could quickly add up.

The disparity stems largely from token pricing: GLiDE v1.3 and Subquadratic’s [SubQ Snap 1.3](https://subq.ai/subq-snap-1-3), another high-scoring decision model, both charge $0.04 per million input tokens.

For developers building applications in which AI agents make dozens or even hundreds of decisions per run, such cost differences could quickly add up.

![Fastino matches Google at lower cost.](https://cdn.thenewstack.io/media/2026/12/12bb820b-cost-performance-torn-compact-1024x584.png)

*Fastino matches Google at lower cost. (Credit: Artificial Analysis)*

Nvidia’s model, meanwhile, [shares the top spot](https://artificialanalysis.ai/articles/nvidia-nemotron-3-5-decision/) among open-weight decision models with fewer than 10 billion parameters, according to Artificial Analysis. It also gives developers the option of optimizing performance through domain-specific fine-tuning and controlling their own inference infrastructure — considerations that extend beyond its position on a general-purpose leaderboard.

## Decisions, decisions, decisions…

The recent wave of decision model launches picked up in September, when AI startup [TypeSafe launched Jev](https://thenewstack.io/typesafe-jev-system-one/), the first of what it calls “System One” models. Within weeks, some of the biggest names in AI were following suit, with [OpenAI opening its Decisions API](https://thenewstack.io/openai-decision-models-deployment/) to developers and Microsoft [launching its own decision model](https://thenewstack.io/microsoft-decision-model-foundry/) in Foundry. Amazon Web Services (AWS), meanwhile, is [already on](https://thenewstack.io/aws-strands-decider-v2/) the second generation of its open Strands Decider models.

Google’s rapid release of a second-generation decision model comes amid signs of growing demand. Indeed, just last week, the [company tripled rate limits](https://thenewstack.io/gemini-decisions-limit-triples/) for its Gemini Decisions API following a developer complaint about throttling.

Google now says its own teams and external developers have collectively scored more than 30 billion decisions through the API since its launch last month, though it hasn’t disclosed how that figure breaks down between internal and external usage.

> “Calibrated probabilities give YouTube faster, more accurate quality signals than generative calls.”

In a [blog post](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/) announcing the new model, Google highlighted two of its own products where the Decisions API is already in use: YouTube’s recommendation system and Google Shopping, where it helps identify more reliable and competitively priced offers.

“Calibrated probabilities give YouTube faster, more accurate quality signals than generative calls,” the company writes.

And beyond such consumer-facing applications, Google is also incorporating decision models into its own AI agent architecture.

“It acts as a core building block in the Gemini family of agentic workflows to improve speed and cut costs,” Yu adds.

Gemini Decision 2 is available through the Gemini API and Google AI Studio, with a free tier for prototyping, and in public preview on Google Cloud through Gemini for business. It retains its predecessor’s 256K-token context window and support for text, images, audio, video and PDFs.

The post [Google’s Gemini Decision 2 model glides to joint first on AI leaderboard. Nvidia’s open rival lands mid-table.](https://thenewstack.io/gemini-decision-2-model-leaderboard/) appeared first on [The New Stack](https://thenewstack.io).