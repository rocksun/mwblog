Early on Monday morning, at [AWS re:Invent](https://reinvent.awsevents.com/), AI executives asked each other, “[What makes a model trustworthy?](https://livefromreinvent.virtual.awsevents.com/media/What%20makes%20a%20model%20trustworthy/1_brlgfpn6)” It’s a good question, especially when a safeguard from a provider like Anthropic can interrupt the work a customer came to do.

Eric Burns, Anthropic’s field CTO for enterprise, opened [the session](https://builder.aws.com/content/3Mn65AGOp6A6AhRJersqL0fDw7R/everything-happening-in-the-showcase-theater-at-reinvent-2026#:~:text=9%3A00%20to,Ilkbahar%20from%20NVIDIA.) by saying customers who want a trustworthy model are really asking for “a vendor relationship or a provider that I can trust,” but “you shouldn’t trust the model. Instead, you should accumulate evidence and data points.”

Burns’ advice: Stop building on hunches and treat “evals as your north star.” He also warned that a prompt is not a security boundary. Telling a model “please don’t do this thing,” he said, won’t get you a system that reliably behaves. If we aren’t all doing that by now, we should be.

As Nvidia senior manager of AI cloud architecture [Aysen Ilkbahar](https://www.linkedin.com/in/aysen/) observed, generic benchmarks can tell you only so much. Those benchmarks, Ilkbahar continued, “don’t actually cover your specific enterprise workflows.” There’s a huge difference between a safety belt for a 1967 VW Bug and the safety harness for a 2026 Lockheed Martin F-35 fighter.

At an AWS Summit panel in June 2025, Burns said [building trustworthy AI is like logging “flight hours.”](https://aws.amazon.com/execleaders/apj/ai-workforce-has-arrived/) That is, before carrying passengers on board, you must show the plane is safe. That’s easier said than done.

Both Nvidia and [Reflection AI](https://reflection.ai/) made the case for open weights. Reflection has its own open horse in the model race: It released [Beam’s weights](https://reflection.ai/blog/beam-is-available) under an Apache 2.0 license in October and published [safety evaluations and two safeguards through Project Iris](https://reflection.ai/project-iris/blog/iris-safety-release) on Monday.

[Chris Vanderschuere](http://linkedin.com/in/cvanderschuere), Reflection’s head of engineering, framed the difference between open and closed models as renting versus owning a home. You should rent if your requirements are fuzzy. You should buy if the workload is core to your business and you want to remodel it through fine-tuning, but expect to call a plumber now and then.

Vanderschuere added, “We pulled an idea here from the world of operating systems. It’s called Linus’s law.” That’s the view that, given enough eyeballs, all software bugs become shallow. As agents run longer and the stack gets more complicated, “you need more eyeballs on it.”

Burns, the self-proclaimed “lone closed model vendor on the stage,” pointed to ways customers can assess proprietary models: model cards, outside audits, and automated re-evaluation whenever they swap models.

Burns added that getting too attached to any one model is a mistake. Why? Because “whatever is the frontier is going to be washed away in a matter of weeks or months.” Vanderschuere pushed back. Stability matters too, he said, and changing models “should be an explicit choice rather than one that you are forced to do.”

For Burns, trust is about the entire system: the business, the models, and how they’re interconnected. Burns said, “It’s possible to make trustworthy systems around untrustworthy models. It’s also possible to make untrustworthy systems around highly trustworthy ones.”

Epic Games CEO Tim Sweeney ran into the vendor side of that question. He [posted on X](https://x.com/TimSweeneyEpic/status/2125513144353411115) that Claude blocked some set theory work he was doing and accused him of distillation, a technique that trains one model on another model’s outputs. “Anthropic can’t keep sabotaging customers’ work like this,” he wrote. Sweeney didn’t specify which Claude model he was using, and what triggered the block remains unclear.

“Claude has not been trained to sabotage work,” Edwin Arbus, a member of Anthropic’s communications team, [wrote on X](https://x.com/edwinarbus/status/2126507795642187855) in response to reports about Claude’s behavior. Arbus said Anthropic used hidden safeguards on some LLM research requests during the first two days of Fable 5’s launch in June and reversed that approach on June 10. He said those safeguards now block requests or route them to another model with a notice. Anthropic also [disclosed at Fable 5.2’s launch](https://assets.claude.com/27d60918d218125e7504bc7354c4b4626ec56b11.pdf#page=13) that it had limited specific training capabilities that could accelerate frontier AI development.

***See also:*** [***Anthropic says Claude can get stuck following rules it made up***](https://thenewstack.io/claude-sabotage-ml-research/)***.***

A safeguard can undermine trust when it interrupts legitimate work, and the customer can’t tell why. The model is the tool; the business practice is the hand using the tool.

Burns’ point about trusting the vendor sums up the stakes. He said customers need “a basis for trusting that the vendor is going to be with you on the safety journey and shares your values.”

[Jacob Everly](https://www.linkedin.com/in/jacob-everly/), founding product manager at [Boundless Network](https://www.boundlessnetwork.com/), raised a different complaint about using Claude during a model training run. “If you are training a model you pretty much can’t use Claude models at all,” he [wrote on X](https://x.com/jacobeverly/status/2125007879220658193). He said Claude refused routine tasks and silently swapped data in ways that ruined runs. Anthropic’s [commercial terms](https://www.anthropic.com/legal/commercial-terms) restrict customers from using the service to build competing products, including training competing AI models, without approval. The company also says [its anti-distillation classifiers occasionally misidentify or block benign requests](https://www.anthropic.com/news/distillation-defenses). With an open-weight model such as [AWS’s brand-new Ergo](https://thenewstack.io/aws-ergo-model/), customers can download the weights and run the model on their own infrastructure, subject to [its license](https://huggingface.co/Amazon-FMR/Ergo/blob/main/LICENSE.md).

[Abby Kearns](https://www.linkedin.com/in/abbykearns), CEO of the open-source supply chain company [ActiveState](https://www.activestate.com/), comes at the question from the user’s side.

Kearns tells *The New Stack* that trustworthiness has less to do with the model than with how you use it.

Yes, “AI is magical,” but, she stressed, “It’s a tool.” She said using it well means being “very thoughtful about how I’m using it. What’s the context I give it? What am I expecting as an output from that, and how do I validate that?”

She compared it to the early internet, when people believed whatever they read online: “We shouldn’t just negate all critical thinking because the box tells us something.”

Of AI, Kearns continued, “They’re algorithms… they’re reward-based, and they’re going to give you an answer to something. And whether it’s right or not is up to you. Did you give it the right context? Did you ask the right question? Do you understand what good looks like?” To get accurate and reliable answers, she asked, do you “understand how to do verification? Do you have critical thinking skills?” Remember, she concluded, AI’s “not a Magic 8 Ball.”

In other words, models alone aren’t trustworthy. Sure, they’re important, but they’re not the be-all and end-all of trust. You also need to understand what you’re really asking. Then, look closely at your vendors, build your own evals, rerun them when the model changes, use guardrails, and use second models to check the first for mistakes. In short, trust but verify and verify again.

Do all that, and you’ll have a trustworthy way to use AI to your advantage.

[AI Engineer
Step by step guide to becoming an AI Engineer in 2026

Introduction
Working With LLMs
Context Engineering
AI Models
Embeddings & Vector Databases
Embedding Models
RAGs
AI Agents
AI Safety and Ethics
Evaluation & Observabiity](https://roadmap.sh/ai-engineer?utm_source=the+new+stack&utm_medium=referral&utm_campaign=roadmap-card&utm_content=can-you-trust-an-ai-model)

[YOUTUBE.COM/THENEWSTACK

Tech moves fast, don't miss an episode. Subscribe to our YouTube
channel to stream all our podcasts, interviews, demos, and more.

SUBSCRIBE](https://youtube.com/thenewstack?sub_confirmation=1)

Group
Created with Sketch.

[![](https://cdn.thenewstack.io/media/2023/03/cee63948-cropped-8a0b5c52-steven-vaughan-nichols.jpg)

Steven J. Vaughan-Nichols, aka sjvn, has been writing about technology and the business of technology since CP/M-80 was the cutting-edge PC operating system, 300bps was a fast internet connection, WordStar was the state-of-the-art word processor, and we liked it.

Read more from Steven J. Vaughan-Nichols](https://thenewstack.io/author/sjvn/)