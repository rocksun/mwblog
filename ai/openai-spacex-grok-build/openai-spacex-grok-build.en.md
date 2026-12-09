More than three months after OpenAI [declared that it would withdraw direct access](https://thenewstack.io/openai-cuts-cursor-spacex/) to its models from Cursor following the AI coding company’s [$60 billion acquisition](https://cursor.com/blog/joining-spacex) by Elon Musk’s SpaceX, the two companies have reached an agreement that will see OpenAI’s latest models made available through the newly rebranded Grok Build.

Taking to X late on Wednesday, OpenAI [confirmed](https://x.com/OpenAI/status/2128275305320399293) that it had reached a new agreement with SpaceX, including the provision of its most powerful model, [Astra](https://thenewstack.io/astra-hides-coding-failures/).

> The announcement comes in the same week that SpaceX folded Cursor into its Grok Build brand, unifying its desktop and terminal-based AI coding products.

“Together, we’ve made important technical progress that will allow us to keep our models available in a tool developers use everyday,” the company writes.

What, exactly, that technical progress entails is unclear. In [announcing its decision](https://openai.com/index/our-decision-on-cursor-following-its-acquisition-by-spacex/) back in August, OpenAI pointed to previous contractual violations by Musk’s companies, including xAI’s use of OpenAI models for distillation. It’s possible that the two companies have developed technical safeguards to address those concerns, though neither has elaborated on the terms of the new agreement.

Initially, OpenAI had said it would withdraw access to its models starting on November 12, a deadline that was “temporarily extended” with no further update up until now. The latest announcement comes in the same week that SpaceX folded Cursor into its Grok Build brand, unifying its desktop and terminal-based AI coding products.

As *The New Stack* [reported on Tuesday](https://thenewstack.io/spacex-cursor-grok-build/), the company was sending mixed signals about its relationship with OpenAI. While explicitly touting support for models from Anthropic and Google, it conspicuously omitted OpenAI from its demonstrations of Grok Build’s model selection features, and removed references to the company from its dedicated model documentation.

![Third-party models in Grok Build.](https://cdn.thenewstack.io/media/2026/12/43383b39-modelcoice.gif)

*Third-party models in Grok Build – minus GPT.*

However, OpenAI *was* still mentioned in the accompanying changelog and on the Grok Build product page.

In its [own post on X](https://x.com/build/status/2128274521883054094) on Wednesday, Grok Build also confirmed support for the entire GPT-6 family of models, while posting an updated product demonstration showing GPT-6.2 SOL and GPT-6.2 Astra in the model picker.

“We are committed to supporting a variety of third-party models so you can choose what to use,” the company writes.

![GPT models are now showing up in Grok Build.](https://cdn.thenewstack.io/media/2026/12/c8bf7a3e-gptmodelsingrokbuild.gif)

*GPT models are now showing up in Grok Build.*

For developers, though, the renewed availability of OpenAI’s models comes with some financial considerations. And for OpenAI itself, the agreement raises questions about what a closer commercial relationship with SpaceX might entail.

## Model choice, but at a cost

It’s worth noting that SpaceX [overhauled Cursor’s pricing in October](https://thenewstack.io/x-subscription-cursor-pricing/), bundling the coding tool with its own Grok-brand of models, Grok Bot, and X Premium — all under a single subscription.

While the new plans include more usage of SpaceX’s own models, developers opting for third-party models must pay separately at standard API rates, even on the $200-per-month tier. Existing Cursor subscribers on legacy plans have been allowed to retain their included third-party model allowances for now.

And this distinction [wasn’t lost on developers](https://x.com/attmous/status/2128283697225044426?s=20) responding to Wednesday’s announcement, with [several questioning the value](https://x.com/ishuagra02/status/2128297264410218967?s=20) of the deal given the additional costs involved.

“This is amazing until I realized that Grok Build doesn’t include third party model usage in its paid plans like they once used to, so this is a nothingburger,” one user [writes on X](https://x.com/ishuagra02/status/2128296888713830563?a=lPr9rWTjMbZSUw5gDO4&s=20).

This sentiment was also echoed by [Theo Browne](https://www.linkedin.com/in/t3gg/), YouTuber and creator of [T3 Code](https://t3.codes/), who argues that the new pricing structure undermines Grok Build’s appeal relative to rival AI coding tools.

> “Hard to recommend when you can get more usage on better models using other tools.”

“Non-grok models are no longer included in Cursor (aka Grok Build) subscriptions,” Browne [writes](https://x.com/theo/status/2128310795385840058?s=20). “This means that OpenAI, Claude, and Gemini models require paying for credit to use. Hard to recommend when you can get more usage on better models using other tools.”

[Catalin Pit](https://www.linkedin.com/in/catalinpit/), a full-stack developer at open-source DocuSign alternative Documenso, also highlighted his experience after upgrading his subscription, suggesting that the changes could drive some longtime Cursor users away.

“My beautiful Cursor is gone,” Pit [writes on X](https://x.com/catalinmpit/status/2128179831758344249?a=lCOiiqjHcXAIGSnbEHo&s=20). “My usage reset when I upgraded to the annual plan. After only 1 hour, I’ve already used 11% of my limit for non-Grok models.”

“It’s time to say goodbye to Cursor,” he adds.

Back in August, Cursor co-founder and CEO Michael Truell [revealed](https://x.com/mntruell/status/2093532254006063557) that OpenAI models accounted for just 5% of Cursor’s user traffic. However, for a coding platform that has built much of its reputation on model choice, the absence of one of the leading AI labs would have been a notable competitive disadvantage.

## The compute question

Given the longstanding feud between Musk and OpenAI CEO Sam Altman, the new agreement has prompted speculation about what else might be involved, beyond OpenAI’s obvious interest in maintaining a presence in a popular AI coding tool.

As *The New Stack* [reported in August](https://thenewstack.io/anthropic-spacex-cursor-compute-openai/), Anthropic’s continued support for Cursor amid the fallout between OpenAI and SpaceX is particularly interesting, given its own commercial relationship with SpaceX, [which includes](https://thenewstack.io/anthropic-spacex-claude-limits/) a [$1.25 billion-per-month agreement](https://www.sec.gov/Archives/edgar/data/1181412/000162828026040364/spaceexplorationtechnologib.htm) for computing capacity.

> Whatever their differences, Musk and Altman may find that they have increasingly compelling commercial reasons to do business with each other.

Whether SpaceX’s position as a major compute supplier has similarly played a role in its rapprochement with OpenAI isn’t entirely clear. Neither company has disclosed any such arrangement, though the possibility has [already been floated](https://x.com/zephyr_z9/status/2128281853304188989) by numerous [observers on social media](https://x.com/MiaAI_lab/status/2128277713718849781).

Certainly, OpenAI’s appetite for compute shows little sign of abating, with the company [signing a six-year agreement last month](https://tensorwave.com/blog/tensorwave-to-provide-openai-with-457-megawatts-of-amd-powered-ai-infrastructure) for 457 megawatts of AMD-powered infrastructure from cloud provider TensorWave. SpaceX, meanwhile, is looking to expand its compute business considerably, having secured [regulatory approval last week](https://www.bbc.co.uk/news/articles/cwp836l8n1jgo) to deploy up to a million satellites for orbital data centers.

Musk also [said on Saturday](https://www.reuters.com/business/media-telecom/musk-says-google-is-interested-renting-more-computing-capacity-spacex-2026-11-28/) that Google was interested in renting more computing capacity from SpaceX, after the two companies had [already signed a deal for $920 million in monthly compute capacity](https://www.sec.gov/Archives/edgar/data/1181412/000162828026041150/spacexagreementfwp.htm) back in June.

Whatever their differences, Musk and Altman may find that they have increasingly compelling commercial reasons to do business with each other.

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
Evaluation & Observabiity](https://roadmap.sh/ai-engineer?utm_source=the+new+stack&utm_medium=referral&utm_campaign=roadmap-card&utm_content=openai-spacex-grok-build)

[YOUTUBE.COM/THENEWSTACK

Tech moves fast, don't miss an episode. Subscribe to our YouTube
channel to stream all our podcasts, interviews, demos, and more.

SUBSCRIBE](https://youtube.com/thenewstack?sub_confirmation=1)

Group
Created with Sketch.

[![](https://thenewstack.io/wp-content/uploads/2026/02/bd93adde-cropped-9c2ecfc5-a-600x600.jpg)

Paul is an experienced technology journalist covering some of the biggest stories from Europe and beyond, most recently at TechCrunch where he covered startups, enterprise, Big Tech, infrastructure, open source, AI, regulation, and more. Based in London, these days Paul...

Read more from Paul Sawers](https://thenewstack.io/author/paul-sawers/)