**[AWS launched Ergo](https://thenewstack.io/aws-ergo-model/) on Tuesday at its annual re:Invent conference.** An AI model that AWS is pitching for coding work, Ergo is also an open-weights model, which means anyone can download it and run it on their own hardware. If you’d rather not run it yourself, you can use it through Amazon Bedrock, AWS’s service for running AI models, which charges $1 per million input tokens and $3 per million output tokens.

For day-to-day coding work, AWS measured Ergo against [Claude Opus 5.5](https://thenewstack.io/claude-opus-5-5-release/) ($4 and $20), the model Anthropic recommends for the same work. [AWS reports that on AI SWE](https://thenewstack.io/aws-ergo-model/), its internal coding benchmark, Ergo averages 14.3 minutes and $1.41 per task. On the same benchmark,

Opus 5.5 solves more of the tasks but takes 3.5x longer and costs 10x more.

> Sometimes cheaper and less accurate is the better deal, and sometimes it isn’t. It depends on what the cheaper model gets wrong.

Sometimes cheaper and less accurate is the better deal, and sometimes it isn’t. It depends on what the cheaper model gets wrong. A small miss you can fix in a minute isn’t the same as a model that misunderstood the problem. So I tested Ergo and Opus 5.5 on the same coding jobs to see how big the accuracy gap is, what kind of mistakes each one makes, and whether the savings in time and money are real.

## The tests

I ran each model once per test, with the same instructions and the same tools for reading files, editing files, and running commands. I planned to run Ergo directly on Amazon Bedrock, but my AWS account blocks Bedrock models so I ran through OpenRouter while I wait to hear back from AWS customer service. OpenRouter can send Ergo requests to hosts other than Bedrock, so my times may not match what you’d see on Bedrock itself. Opus 5.5 ran through Anthropic’s API. Both used their default settings. Costs are what each provider billed, including the lower rates for cached input, which made up most of both models’ input tokens.

I checked each test’s difficulty using OpenAI’s GPT-5. Once GPT-5’s scores were considered failing, I knew it was hard enough. Here are the final versions of each test:

* **Fix real bugs (67 points)** – I undid 13 recent bug fixes in [SQLGlot](https://github.com/tobymao/sqlglot), an open source tool that translates SQL between databases, and asked each model to fix them again. I used hidden checks from published fixes to grade the tests. *GPT-5 scored 7*
* **Add features (61 points)** – I built a repo and removed 14 features [SQLGlot](https://github.com/tobymao/sqlglot) shipped this year and gave each model the feature requests. I used hidden checks taken from the real features to do the grading. *GPT-5 scored 0*
* **Make a slow program faster (no max)** – Each model got a slow, six-stage data pipeline and had to speed it up without changing its output. I graded this based on performance gains for each stage. *GPT-5 scored 333.9*

### Fix real bugs

Opus 5.5 scored 47 and Ergo scored 42. I expected a gap, since AWS’s own benchmark showed one. The two models were closer to each other than either was to a perfect score. Opus 5.5 finished 5 points ahead of Ergo, but it was still 20 points short of the maximum.

Despite the mediocre scores, the models did a lot right. Neither model misunderstood a single bug. Both earned at least partial credit on all 13, which means each one made a fix that worked for at least some cases.

There were also a lot of misses and they lost points for the same reason. A bug usually shows up in more than one way, and both models tended to fix the way they were shown and stop. Each model fully fixed 3 of the 13 bugs, which means every hidden check for those bugs passed. Both models partly fixed the other 10. In nearly every one, the fix worked for the example in the bug report but failed on other cases of the same bug that the report didn’t mention. Bug by bug, the two were almost even…

But Ergo made one mistake Opus 5.5 didn’t. One of its fixes broke something that was working . That’s the mistake I’d worry about, because it leaves the code worse off than before instead of just leaving a bug half fixed.

The savings were thinner than AWS’s benchmark suggests. Ergo cost about a third less, and it took more than twice as long. It reads and searches far more before it acts, a lot of tokens, burning most of its price advantage.

The numbers:

* Ergo: 457 turns, 65,373,971 in, 240,428 out (189,372 reasoning), $4.50, 2,212 s.
* Opus 5.5: 163 turns, 15,098,524 in, 99,312 out (50,488 reasoning), $7.09, 912 s.

### Add features

The pattern held in this test as well. Both scores are mediocre, with the score gap between both models being much closer than they are to a perfect score. Opus 5.5 scored 49 and Ergo scored 44 out of a possible 61.

Both models got every one of the 14 features at least partly working, so again nobody misread the request. The difference was in finishing. Opus 5.5 fully built 8 of the features and Ergo fully built 5. On the rest, each model built a version of the feature that handled some inputs and failed on others. Ergo left more features in that half-done state, 9 to Opus 5.5’s 6.

This is where the deal fell apart on price. Ergo took three and a half times as long as Opus 5.5 and cost more, not less. It read about ten times as many tokens to get a slightly worse result.

The numbers:

* Ergo: 620 turns, 120,694,688 in, 340,744 out (239,837 reasoning), $7.76, 3,165 s.
* Opus 5.5: 142 turns, 12,153,358 in, 98,746 out (46,361 reasoning), $6.37, 898 s.

### Make a slow program faster

This is the test where Ergo was nearly as fast as AWS said and just as cheap. It finished in about 5 minutes and cost 42 cents. Opus 5.5 took about 16 minutes and cost $4.17.

Opus 5.5 did make the program faster than Ergo did, and it scored 480.3 to Ergo’s 434.3. But both versions gave the right output on all six stages, and both were a huge improvement. By my calculation, Ergo’s version ran about 150 times faster than the original. For a job like this, I’d take Ergo’s result and keep the $3.75.

The numbers:

* Ergo: 59 turns, 3,363,634 in, 67,877 out (43,819 reasoning), $0.42, 328 s.
* Opus 5.5: 75 turns, 4,955,009 in, 100,947 out (50,877 reasoning), $4.17, 954 s.

## The results

|  |  |  |  |
| --- | --- | --- | --- |
|  | **Amazon Ergo** | **Claude Opus 5.5** | **GPT-5 (difficulty check)** |
| Fix real bugs (67 points) | 42 | 47 | 7 |
| Add features (61 points) | 44 | 49 | 0 |
| Speed (points, no maximum) | 434.3 | 480.3 | 333.9 |
| Total tokens in | 189,432,293 | 32,206,891 | 25,676,645 |
| Total tokens out | 649,049 | 299,005 | 97,856 |
| Total cost | $12.68 | $17.63 | $4.92 |
| Total time | 5,705 s | 2,764 s | 1,523 s |

Ergo is a little less accurate than Opus 5.5, and it makes the same kind of mistakes. It just isn’t reliably cheaper or faster. The big savings only showed up on the smallest job.

### What do I think?

These tests are hard. I’ve been testing models for a while now, and it took me some time to learn how to make a test difficult enough without blowing my budget, because this gets expensive fast. I think I’ve finally found a system that works. The mediocre scores from two of the newest models you can buy are the proof.

> Yes, Opus 5.5 did slightly better. But slightly better doesn’t count for much when it isn’t any closer to perfect.

That said, none of these results are anything to write home about. Yes, Opus 5.5 did slightly better. But slightly better doesn’t count for much when it isn’t any closer to perfect. Based on these tests, I wouldn’t run either model unsupervised on work this difficult.

As for the deal AWS is offering, Ergo burns through so many tokens that its price advantage mostly disappears. It’s a bargain on a small job. On anything bigger, cheaper per token didn’t reliably mean cheaper.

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
Evaluation & Observabiity](https://roadmap.sh/ai-engineer?utm_source=the+new+stack&utm_medium=referral&utm_campaign=roadmap-card&utm_content=amazon-ergo-vs-claude-opus-5-5)

[YOUTUBE.COM/THENEWSTACK

Tech moves fast, don't miss an episode. Subscribe to our YouTube
channel to stream all our podcasts, interviews, demos, and more.

SUBSCRIBE](https://youtube.com/thenewstack?sub_confirmation=1)

Group
Created with Sketch.

[![](https://thenewstack.io/wp-content/uploads/2023/04/d55571c0-cropped-b09ca100-image1-600x600.jpg)

Jessica Wachtel is a developer marketing writer at InfluxData where she creates content that helps make the world of time series data more understandable and accessible. Jessica has a background in software development and technical journalism.

Read more from Jessica Wachtel](https://thenewstack.io/author/jessica-wachtel/)