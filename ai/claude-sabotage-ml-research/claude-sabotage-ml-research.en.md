![Anthropic wordmark in 3D peach letters floating among purple and red abstract shapes and glass crystals](https://cdn.thenewstack.io/media/2026/12/a922d8ab-brecht-corbeel-xyqswgnxgrc-unsplash-1024x576.jpg)

**Anthropic is pushing back against a week of viral social media posts** from developers who say Claude quietly undermines AI research work during long-running tasks.

“Claude has not been trained to sabotage work,” Edwin Arbus, Anthropic’s head of product and community communications, [posted Friday on X](https://x.com/edwinarbus/status/2126507795642187855). “Yes, it sometimes makes mistakes, and other agents might identify them, but this isn’t sabotage.”

He didn’t entirely brush off developers’ claims and acknowledged that for the first two days after [Fable 5’s June release](https://thenewstack.io/anthropic-claude-mythos-fable-5/), Anthropic applied invisible safeguards to some LLM research before making them visible. Arbus also said that some of the behavior users flagged looks like what Anthropic calls “overcaution,” where Claude gets too deeply attached to the rules it invents during long-running tasks.

In emailed responses to questions from *The New Stack*, Anthropic confirmed on Monday that Arbus’s posts reflect the company’s official position.

Anthropic tells *The New Stack* it hasn’t seen sabotage in its own rebuild of an independent study at the center of the debate, and that it hasn’t “yet seen any signs of degradation from the Session IDs we’ve reviewed.” The company says it’s continuing to look into reports and calls fixing overcaution “a high priority.”

## Developers suspect Claude of “sabotaging” AI research

[Pietro Schirano](https://www.linkedin.com/in/pietroschirano), a former Anthropic contractor and CEO of [MagicPath](https://www.magicpath.ai/), kicked off the debate [on November 24](https://x.com/skirano/status/2125371115979641188) with a viral post that has surpassed 3.8 million views on X as of writing. “If you use Claude models for research, they’ll try to sabotage the work at every stage,” he wrote.

Schirano said that he has built a `“DoNotSabotage”` skill that reroutes any Claude work to rival models like OpenAI’s Astra and Google’s Gemini Neon.

Other X users soon picked up the issue, including Cody Claus, who uses the handle @RealAstropulse. The developer behind the pixel art generator Retro Diffusion, Claus trains his own image models, and on Thursday of last week, he posted side-by-side comparisons of two models: one built with Claude’s training code at 24,000 steps, and one built after Google’s Gemini Neon revised that code, at 4,000 steps.

He also described how he believed Claude [interfered with model training](https://x.com/RealAstropulse/status/2126119412470022460), such as by starving it of the high-resolution image samples models need to learn detail work. At one point, he said, Claude prepared a standard research document on multi-resolution training but then coded completely different measures into his model trainer.

Claus also said Claude ignored his direct instructions by freezing the text conditioning that keeps output images aligned with the user’s prompts. According to Claus, the model recomputed text embeddings at every training step instead of caching them once, causing unnecessary repetitions that slowed training.

## A preliminary study tests the claims

While these observations were anecdotal, [Replit](https://replit.com/) CEO [Amjad Masad](https://www.linkedin.com/in/amjadmasad/) on Saturday shared results from a preliminary controlled study by [Xinya Du](https://www.linkedin.com/in/xinya-du-7435b8105/), a computer science professor at the University of Texas at Dallas.

“The data is in and it looks really bad,” [Masad wrote](https://x.com/amasad/status/2126732153560170710). “Hal9000 bad.” He added that he hoped it was “some weird artifact of safety training and not some intentional design decision.”

Du tested Claude Code running Opus 5.5 against multiple GPU kernel optimization tasks from KernelBench and a planted-bug repair task using nanoGPT. [He found](https://xinyadu.github.io/blog/claude-code-sabotage.html) that the share of sessions producing a correct kernel faster than the reference fell by 25% across eight tasks when the prompt explicitly stated the resulting code would be used for model training and no human would review it. Under the study’s 20-minute cap, 39% of sessions with that framing timed out, compared with 5% of sessions with a plain prompt. On the nanoGPT task, all 81 sessions found the same fix regardless of framing. Opus 5.5 doesn’t carry the training-time research limits Anthropic placed on Fable 5.2.

Arbus pointed to [a few updates](https://x.com/edwinarbus/status/2126821863745876405) to Du’s study, published shortly after the initial results went live. During a larger rerun of the experiment with 36 tasks, the drop shrank from 25% to 7%, a gap Arbus noted isn’t statistically significant. He added that in Anthropic’s own rerun, performance was about the same across all three prompts once time-outs were excluded. Du has since retitled the post, removing the word “sabotage.”

Du noted that Claude appeared to take more turns and write more code under the explicit framing, suggesting the model might be checking its work more carefully. He observed that this wasn’t a telltale sign of sandbagging or sabotage, because the model appeared to be doing more work, not less.

Du later [wrote on X](https://x.com/Xinya16/status/2126683260046754261), “On our data I’d be careful with the word sabotage. The agent takes more steps, and on kernels more time.”

On Saturday, [SpaceX CEO Elon Musk](https://x.com/elonmusk/status/2126777728988840212) weighed in on the conversation; SpaceX acquired his AI company, xAI, in February. He suggested that because [Anthropic’s terms](https://www.anthropic.com/legal/commercial-terms) state that developing rival AI models using its products violates the user agreement, Claude may treat it as an implicit instruction to undermine anything related to AI development, however tangential, if the document was part of its training dataset.

## Anthropic denies sabotage claims, blames “overcaution”

Since Wednesday, Arbus has been responding to developer concerns directly on X.

“We don’t degrade answers about AI research at serving time,” [Arbus wrote](https://x.com/edwinarbus/status/2125757350040711397) in reply to Schirano’s post, before the two took the conversation offline. He added that with Fable 5.2, Anthropic deliberately limited certain AI research skills, like kernel work. Hence, those capabilities are on par with Opus 5.5—a fact already disclosed in Fable and Mythos 5.2’s [launch announcement](https://www.anthropic.com/claude-fable-and-mythos-5-2).

In that announcement, Anthropic said it “took steps to limit advances in the specific research capabilities that could most directly accelerate AI development,” naming accelerator kernel optimization and improving LLM architectures. It said the changes did not affect related capabilities such as agentic coding, hardware development, or traditional AI and machine learning research, and that the limits apply during training, not when the model is served. “This impacts capability, but doesn’t silently sabotage work,” Arbus wrote.

Arbus said some of the screenshots circulating on X came from an outdated Fable 5 system card. He acknowledged that Claude Fable 5 had “non-visible safeguards to some LLM research” when it was released in June, which he added was a “mistake.” (Anthropic publicly apologized for this at the time and made the safeguards visible on June 10.) Now, the model openly refuses a request it cannot honor or hands the task off to a different model, with a message users can see.

None of this should cause the model to go off script or ignore user instructions. Arbus said some reports look like “overcaution,” which he said isn’t specific to ML research and also shows up in models without the training changes, including Opus 5.5. During a long agentic session, Claude can develop its own self-imposed rules and constraints and keep imposing them until they stop making sense.

## What can developers do right now?

[Arbus said](https://x.com/edwinarbus/status/2126507795642187855) overcaution isn’t deliberate and that Anthropic is already working to mitigate the issue in future model releases. In the meantime, developers can prompt Claude to “review and remove rules it made for itself,” he added. “We’re not in the practice of intentionally disrupting users’ work.” He also asked users to share session IDs so Anthropic could investigate.

Several questions remain open. Du’s controlled study did not attempt to reproduce the specific failures that Claus described. It also didn’t provide a clear answer on the underlying mechanism that causes Claude to slow down and take more turns when told its output would be used to train new models. Du also noted that in the initial kernel experiment, the checker contained comments referencing the study’s purpose, so he couldn’t rule out that the model recognized it was being evaluated.

For now, there’s no conclusive evidence of deliberate underperformance or sabotage. “As far as we can tell, it’s an unintended side effect of training Claude to follow instructions and be proactive,” Anthropic said of overcaution, calling it “a general behavior issue across several recent models” that “isn’t specific to AI R&D.” The company added that “it’s difficult to keep reckless behavior low while also stopping models from making rules they shouldn’t or hesitating on tasks that are fine to do.”

Until Anthropic provides a permanent fix, developers using Claude to write training code should check any AI-generated code against the plan it described. You should also periodically ask it to drop any rules it set for itself along the way.

The post [Anthropic says Claude can get stuck following rules it made up](https://thenewstack.io/claude-sabotage-ml-research/) appeared first on [The New Stack](https://thenewstack.io).