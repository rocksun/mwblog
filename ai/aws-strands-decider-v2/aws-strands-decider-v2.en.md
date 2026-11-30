![](https://cdn.thenewstack.io/media/2026/05/2f95a795-img_3509-1024x768.jpg)

AWS on Monday launched [Strands Decider v2](https://github.com/strands-labs), a family of five open decision models.

The release comes only seven weeks after Strands Labs, the experimental arm of AWS’s open source Strands Agents SDK, [launched the first Strands Decider](https://thenewstack.io/aws-strands-decider-model/) model. That was a 2-billion-parameter model built on Alibaba’s Qwen3.5.

The new version is based on Google’s Gemma 4 and comes in a range of sizes from the outset, starting at 2 billion parameters, all the way up to a 31-billion-parameter dense model (with a 4B model and a 26B-A4B mixture-of-experts model in the middle), all of which are available under the Apache 2.0 license.

![](https://cdn.thenewstack.io/media/2026/11/bf6f9316-image-7.png)

Credit: AWS.

Like similar [decision models](https://thenewstack.io/decision-models-system-one/), the idea behind Strands Decider is that it doesn’t generate text. Instead, it takes a state, like a support ticket or an agent trace, along with a question and a fixed set of possible answers, and then returns a probability for each answer.

AWS VP and Distinguished Engineer Marc Brooker, who started the project, tells *The New Stack*, “We chose better training data or larger training sets, the usual kind of ML model generation journey, and came out with a set of models with significantly better accuracy and significantly better calibration, which are the things that really matter to customers in this space.”

### Benchmarks

And indeed, the models clearly outperform v1. AWS says the 31B model averages 82.1 across six public text benchmarks, ahead of every rival it tested, including Google’s Gemini Decision 1 at 79.4. But it also trails some of its competitors on three of the six benchmarks — and Gemini still posts the lowest calibration error.

The 31B v2 model posts the top score on JevBench, the benchmark built around TypeSafe’s Jev, at 93.1 compared to Gemini’s 92.2. But it loses to Perplexity Decider v1.3 on PubMedQA and When2Call, and to vLLM Semantic Router’s open d3-ultra on a test based on New Yorker cartoon captions.

![](https://cdn.thenewstack.io/media/2026/11/a6a58d29-image-5.png)

Credit: AWS.

The smaller models hold up, too.

The 26B-A4B mixture-of-experts model averages 79.9, just ahead of Gemini Decision 1, and the E4B model jumps from 62.7 in v1 to 74.4. On image and video tasks, which AWS didn’t report for v1, the 31B model scores 90.1 on Mind2Web Multimodal and 70.2 on Video-MME, slightly behind Perplexity’s model on both.

The calibration error, which measures how closely a model’s confidence matches how often it’s right, drops to 0.027 for the new 31B model, down from 0.062 for v1. In this benchmark, only Gemini Decision 1 does better, at 0.025, while Jev 1.14 and Microsoft-Decision-1 come in at 0.062 and 0.066 respectively.

“I think with V1 we were benchmark leading for about eight hours,” Brooker says. He thinks the benchmarks are getting “a little bit saturated” and mostly help customers decide whether a 4B model is good enough for their workload.

![](https://cdn.thenewstack.io/media/2026/11/09e70d48-image-6.png)

Credit: AWS.

### Gemma 4 and bidirectional attention

It’s worth noting that AWS opted for a different architecture with Strands Decider 2.

Most LLMs today use causal attention, so each token only sees the tokens before it. Models need that to generate text, but since a decision model never generates text, the Strands team let every token in the state attend to the whole state in both directions. This means questions can then reuse that encoded state, so asking 20 questions about one agent trace costs little more than asking a single question.

As for why that works better, “I have some theories, but I would say that I’m not entirely sure,” Brooker says. The team tested both approaches across a diverse set of datasets, and “one outperformed the other, and I think that is the shape of the majority of ML research.”

Brooker says Gemma’s somewhat more traditional architecture may have contributed to the results.

### Using Strands Decider at Amazon

Inside Amazon, the company says, engineers on an internal ticketing system swapped Claude Sonnet 4.6 for the v1 E4B model to label tickets. Average time per call fell from 4,215 milliseconds to 897 milliseconds, and AWS estimates the cost dropped from about $22,200 to about $500 per million tickets at list prices. (The team hasn’t published accuracy figures.)

AWS also says v2 cut costs by routing requests between Claude Haiku 5.5 and Sonnet 5.5, which moves spending away from Anthropic models that AWS sells through Amazon Bedrock.

Brooker is most excited about hybrid workflows. “What’s really nice about these kinds of models is they’re just a cool tool for us to build workflows that are mostly deterministic and then have a decider model step, or mostly agentic, but on the easy routes, we can use decider models to drive down cost and latency,” he says.

Oddly enough, though, Strands Decider isn’t available on AWS’s Bedrock inference service yet. But then, the company’s annual re:Invent conference is happening a week from now and we will surely hear more about Bedrock there.

The post [AWS launches 5 new open decision models for AI agents](https://thenewstack.io/aws-strands-decider-v2/) appeared first on [The New Stack](https://thenewstack.io).