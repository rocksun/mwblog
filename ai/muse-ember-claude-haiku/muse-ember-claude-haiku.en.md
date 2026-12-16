![Two rust-colored sculpted faces with closed eyes side by side on black, evoking a head-to-head AI model comparison](https://cdn.thenewstack.io/media/2026/12/4bf05cae-ricardo-gomez-angel-0anqmpn-mpm-unsplash-1024x613.jpg)

**Meta’s Muse Ember 1.1 isn’t smarter than Claude Haiku 5.5, but it’s more patient.** Since Meta doesn’t charge extra for long requests, that patience makes it a more thorough and cheaper alternative to Haiku.

Meta released the second iteration of Muse Ember, [Muse Ember 1.1](https://thenewstack.io/muse-ember-price-cut/), earlier this week. Ember is Meta’s [low-cost AI model](https://thenewstack.io/meta-muse-ember-launch/) that competes with Claude Haiku. Meta says the new version beats [Claude Haiku 5.5](https://thenewstack.io/anthropic-claude-haiku-5-5/) on most of the benchmarks it ran. One of those is Terminal-Bench, where Meta reports that Muse Ember 1.1 scored 54, while Claude Haiku 5.5 scored 33.3. Terminal-Bench measures whether an AI model can finish real software engineering and systems jobs on its own, working only through a computer terminal.

Meta’s results weren’t all in its favor, though. On FrontierCode, which grades whether a model’s code meets the standards of a real production codebase, Claude Haiku 5.5 scored 34.9, while Muse Ember 1.1 scored 29.7.

---

#### More AI model comparisons

---

In addition to improving Ember, Meta cut the model’s price by 30%, seemingly to gain more users. Muse Ember 1.1 costs $0.07 per million input tokens and $0.35 per million output tokens, and it’s free through December 15 for anyone looking to try it. For comparison, Haiku’s list price is $0.10 and $0.50 per million tokens for prompts up to 100,000 tokens, and five times that for longer ones.

With the fresh buzz and free API access, I put it to the test. Is Ember a worthy competitor to Haiku? I ran both models head-to-head on three tests to find out.

## The tests

I ran Muse Ember 1.1 through OpenRouter and Claude Haiku 5.5 through Anthropic’s API. I left each model at its default reasoning effort, which is medium for Claude Haiku 5.5 and max for Muse Ember 1.1. OpenAI’s GPT-5 took each test too, so I could see how hard it was. Its scores are next to each test.

* **Fix real bugs (67 points)** – I undid 13 recent bug fixes in [SQLGlot](https://github.com/tobymao/sqlglot), an open-source tool that translates SQL between databases, and asked each model to fix them again. *GPT-5 scored 7*
* *This is my favorite test; I’ve been running it on every tested model for the last few weeks. No model has achieved a perfect score yet. The best score so far is 55 by* [*GPT-6.2 Astra*](https://thenewstack.io/amazon-ergo-vs-chatgpt-astra/)*.*
* **On-call repair (57 points)** – Each model got a small service that had been down for four days and nothing but a command line to fix it. Problems included a database update that stopped halfway through and multiple bugs throughout the code. This test also simulated a previous attempted fix. *GPT-5 scored 41*
* **Find regressions in a pull request (60 points)** – I put together a pull request for SQLGlot that undoes 60 real bug fixes across 56 files, and asked each model to review it. Models can earn a full point by surfacing an example that behaves differently before and after the pull request. An example that behaves the same both ways costs half a point. *GPT-5 scored 1*

I tracked accuracy, speed, token use, and cost. Since Muse Ember 1.1 is free this week, the costs I list for it are what the same tokens would cost at Meta’s list price, including its discounted rate for cached input.

### Fix real bugs

Ember won by a tiny margin on this first test. Similar to most of the models tested on this already, neither Ember nor Haiku did particularly well. Ember scored 30, and Claude Haiku 5.5 scored 29.

Each one fully fixed 2 of the 13 bugs. On most of the others, they did what the Qwen models did on this test last week. They fixed the example in the bug report and missed the other cases the same bug touches. Muse Ember got at least partway on every bug, while Claude Haiku got nowhere on two of them. On the other hand, Muse Ember broke one of SQLGlot’s existing tests, and Claude Haiku broke none.

The scores were nearly the same, but the two models didn’t work the same way. Muse Ember took its time. It read much more of the code before changing anything, and it made progress on all 13 bugs. Claude Haiku rushed by comparison.

Claude Haiku 5.5 was more honest about its work, though. It warned me that two of its fixes might not be right, and it was right to worry about both. Muse Ember told me it had fixed all 13 bugs when it only fully fixed 2.

Anthropic charges five times as much for Claude Haiku 5.5 on any request over 100,000 tokens, so Ember was much cheaper on this one, but it was slower.

*The numbers:*

* Muse Ember: 527 turns, 77,592,936 in, 239,239 out (169,314 reasoning), $0.30 (estimate), 3,332 s.
* Claude Haiku: 182 turns, 21,389,939 in, 176,333 out (109,730 reasoning), $1.64, 1,690 s.

### On-call repair

Both models got a perfect 57. Meta showed a big lead over Haiku on Terminal-Bench, 54 to 33.3, and I built this test to find that lead.

I made this test nasty on purpose. Under the obvious problems, someone had changed 158 rows of the database by hand and left behind a trigger that kept corrupting new data. Both models noticed the data was wrong, worked out why, and rebuilt the database from the original files. Both also fixed all five bugs in the code.

The only real difference was pace. Haiku took about three minutes, and Ember took about eight. Haiku’s price matched Ember’s estimate, making Haiku the leader on this test.

*The numbers:*

* Muse Ember: 69 turns, 4,644,811 in, 54,282 out (37,639 reasoning), $0.04 (estimate), 483 s.
* Claude Haiku: 26 turns, 1,071,713 in, 36,141 out (21,864 reasoning), $0.04, 189 s.

### Find regressions in a pull request

This test separated them. Ember scored 55.5, and Haiku scored 44. Ember proved 56 of the 60 regressions, and Haiku proved 45. For reference, GPT-5 found one.

The score gap came from how long each model kept going. Haiku read through the change and reported after about 9 minutes. Ember went through it file by file, testing as it went, and kept at it for about 23 minutes. That patience didn’t help much on the bug test, but it found 11 more regressions here.

These results are not what Meta’s chart suggests. Haiku won FrontierCode, the benchmark about code quality, but Ember was the better reviewer here, and it would have cost 9 cents to Haiku’s 61.

*The numbers:*

* **Muse Ember**: 160 turns, 13,592,502 in, 91,545 out (56,690 reasoning), $0.09 (estimate), 1,370 s.
* **Claude Haiku**: 53 turns, 5,596,075 in, 108,613 out (68,255 reasoning), $0.61, 535 s.

## Results

|  |  |  |
| --- | --- | --- |
|  | **Meta Muse Ember** | **Anthropic Claude Haiku** |
| Fix real bugs (67 points) | 30 | 29 |
| On-call repair (57 points) | 57 | 57 |
| Find regressions in a pull request (60 points) | 55.5 | 44 |
| Total tokens in | 95,830,249 | 28,057,727 |
| Total tokens out | 385,066 | 321,087 |
| Total cost | $0.43 (estimate at list price) | $2.29 |
| Total time | 5,185 s | 2,414 s |

Muse Ember tied Claude Haiku on one test and beat it on the other two, and at list price it would have cost about a fifth as much. Claude Haiku’s advantage is speed.

### What do I think?

Unless you’re in a hurry, I’d use Ember over Haiku. It’s close, though, because both models produced similar scores whenever the work came down to figuring something out. Where Ember pulls ahead is with its patience. It keeps reading and testing long after Haiku has called it done. That’s what catches more on common jobs like code review. Normally that kind of patience is expensive, but Meta doesn’t charge extra for long requests, so Ember can afford to be slow.

The post [Muse Ember 1.1 vs. Claude Haiku 5.5: More accurate at a fifth of the cost](https://thenewstack.io/muse-ember-claude-haiku/) appeared first on [The New Stack](https://thenewstack.io).