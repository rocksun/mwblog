![The crowd leaving Nvidia's GTC 2025 event in San Jose, CA.](https://cdn.thenewstack.io/media/2025/12/ac9a49ad-img_0477-edit-scaled-1024x576.jpg)

Nvidia on Tuesday launched [Nemotron 3.5 Decision](https://build.nvidia.com/nvidia/nemotron-3.5-decision-8b), a new open decision model based on Mistral that aims to be small (at 8B), fast, and accurate.

Decision models are still fairly new and skip text generation altogether. Developers give them some context (a support ticket or a proposed tool call, for example), a question, and a short list of possible answers, and the model scores every one of those answers, usually in just a token or two.

For agents, which often make dozens of these small calls on every run, that’s a lot faster and cheaper than having a full LLM reason through each call. And since those scores are probabilities, an application can pass the calls the model isn’t sure about to a larger model or a human.

Nvidia says decision models already accounted for 21% of all requests on [OpenRouter](https://openrouter.ai/rankings/decisions) between mid-September and late October.

And while it feels like everybody is now [launching a decision model](https://thenewstack.io/decision-models-system-one/), Nvidia is doing something interesting here by giving the model two operating modes: there is a ‘fast’ mode that can read the context of a question once and then provide answers to several questions in the same pass, and an ‘accurate’ mode, which reads the context once per question. That takes longer, but provides better answers.

Joey Conway, Nvidia’s senior director of generative AI software for enterprise, tells *The New Stack* that the company’s goal is always to “try and find ways to make things as open as we can, and then also make things as secure and efficient as we can.”

Conway recommends the fast mode for scenarios where latency is critical, like cybersecurity. “If you’re inside an agentic loop and you’re thinking about tool calling, it’s probably worth doing the smarter, accurate mode because taking 10, 20, 100 milliseconds longer isn’t going to make a big difference inside an agentic loop,” he says.

Nemotron 3.5 Decision is a dense model with about 8.5 billion parameters and a 128K-token context window. A single request can include up to 512 questions with as many as 256 options each.

Conway says that in Nvidia’s 4-bit [NVFP4](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-NVFP4) format, it needs about 4 to 6 GB of memory (the [BF16 version](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-BF16) needs about 17 GB). At that size, developers can run several copies side by side to allow agents to work through thousands of decisions — or run it locally on a desktop machine like Nvidia’s [DGX Spark](https://thenewstack.io/nvidia-dgx-spark-the-new-stack-developers-guide/).

Like with most other Nemotron models, Nvidia is not just making the model weights available but also the necessary checkpoints for others to post-train the model on their own examples with the help of open recipes in [NVIDIA NeMo AutoModel](https://docs.nvidia.com/nemo/automodel/recipes-e2e-examples/nemotron-3-5-decision) and [PyTorch](https://github.com/NVIDIA/model-distillation-finetuning-recipes).

Companies like DocuSign, Plurai, and Writer have already used the base model to post-train it on their data and seen double-digit accuracy increases on some of their tasks.

Since decision models are small, Conway notes, it will be easier for businesses and researchers to tune these models to their needs.

“Because it’s a little bit smaller model, and having a lot of the open data, it enables more researchers to get involved and more iterations to happen,” he says. “And so I think that’s like another exciting benefit to this approach. Plus it gives enterprises a lot more control and flexibility. It gives them the transparency, so they can see the data that went into it and understand how we trained it.”

![](https://cdn.thenewstack.io/media/2026/12/39c02a9b-figure-3-post-training-results-docusign-plurai-writer-1024x576.png)

Nemotron 3.5 Decision after post-training. Credit: Nvidia.

## Routing, security, and triage

Conway says most of the early adoption for these models falls into three areas: screening incoming prompts, routing queries to the right open or closed model, and picking the right tool or enterprise API to work on a given task.

For routing, Nvidia is pairing the model with [NeMo Switchyard](https://github.com/NVIDIA-NeMo/Switchyard), its open source library for routing queries across a mix of open and closed models. Until now, Switchyard relied on algorithms, classifier models, or larger LLMs to make those calls, Conway says. A decision model, especially one post-trained on a company’s most common workloads, can route a query in tens of milliseconds. ServiceNow is already using that combination in its Arc agent.

“We actually think it’ll make it easier for companies to adopt that paradigm of closed and open because a decision model can be quick in routing queries, so the end user doesn’t necessarily feel a delay,” Conway says.

He also expects more teams to use decision models for re-ranking in RAG pipelines, where they can sometimes beat dedicated re-rankers on speed.

## Built on Mistral

“The base model the team built off of is a Mistral model,” Conway says. “And that way we’re able to keep some of, we’ll say, the Western safety and security standards that go into those models.”

According to the model card, Nvidia developed Nemotron 3.5 Decision from [Nemotron-Labs-Diffusion-8B](https://huggingface.co/nvidia/Nemotron-Labs-Diffusion-8B), a research model it released in May that can switch between autoregressive, diffusion, and self-speculative decoding. The card lists the architecture as a [Ministral 3](https://huggingface.co/mistralai/Ministral-3-8B-Instruct-2512-BF16) dense transformer with bidirectional attention.

Mistral is a member of the [Nemotron Coalition](https://thenewstack.io/nvidia-tier2-nemotron-coalition/), which Nvidia launched in March. But Conway notes Mistral’s (and the coalition’s) contribution to the decision model was informal, though he expects more formal contributions from the coalition going forward.

Most of the training data was either synthetic or open source, he says, and the model card puts the training set at more than 19 million examples. Getting all of it ready took about three months, in part because the team checks the licenses on every dataset before it ships.

Conway says Nvidia views these open models as “strategic assets for US industries and cybersecurity” (though the base for this model comes from Paris).

## Availability and license

Nemotron 3.5 Decision is available now on Hugging Face (in [BF16](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-BF16) and [NVFP4](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-NVFP4) versions) and [build.nvidia.com](https://build.nvidia.com/nvidia/nemotron-3.5-decision-8b), as well as on OpenRouter and Blackbox AI.

Developers can also deploy it through Amazon SageMaker JumpStart, Google Cloud, and Microsoft Foundry, use GPU clouds like Crusoe, DeepInfra, and Lambda, or run it locally with vLLM, SGLang, or llama.cpp.

Nvidia is releasing the model under [OpenMDW 1.1](https://openmdw.ai/license/1-1/), the same permissive license it uses for its other Nemotron 3.5 models. It covers the weights as well as the associated data, documentation, and code, and puts no restrictions on what developers do with the model’s outputs.

## What’s next

Conway says a mixture-of-experts (MoE) version probably won’t happen in the short term, since the model is already small enough. Instead, the team is looking at a different architecture.

“Maybe you could have an autoregressive and a decision model merged into one,” Conway says. “And so you could then have two modes of reasoning, like this mode of a decision model where it’s just quick and simple, like one output token. And it could maybe also decide itself that it needs to reason through something longer inside the same model.”

Nvidia has already done something similar with Nemotron-Labs-Diffusion, which handles three decoding modes in a single model. The decision model also hasn’t made the jump to Nvidia’s [Nemotron 4 family](https://thenewstack.io/nvidia-nemotron-4-models/) yet, which Conway says is coming next.

The post [Nvidia’s new Nemotron decision model gives AI agents two modes to choose from](https://thenewstack.io/nvidia-nemotron-decision-model/) appeared first on [The New Stack](https://thenewstack.io).