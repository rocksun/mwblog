![](https://cdn.thenewstack.io/media/2026/12/5e612391-alghozy-yx1cnb_mb1e-unsplash-1024x779.jpg)

**Anthropic [launched Claude Opus 5.6](https://thenewstack.io/anthropic-opus-sonnet-5-6/) on Monday, December 21st**, calling it a substantial improvement over [Claude Opus 5.5](https://thenewstack.io/claude-opus-5-5-release/). With what seems like months of AI advancement taking place in just a few weeks, I was excited to see what 90 days of development looks like.

Anthropic’s marketing specifically mentions the following areas when it refers to Opus 5.6’s “substantial improvement” over Opus 5.5.

* 5.6 is more careful and checks its work more often.
* 5.6 finds more problems but raises more false alarms.
* 5.6 is better at reading images and judging the position and size of what’s in them.
* 5.6 costs about the same as 5.5 per task, or less.

What better way to see how much better 5.6 is than 5.5 than to run [hands-on tests](https://thenewstack.io/claude-opus-5-5-vs-opus-5/) on both models?

## The tests

I ran each model once on each test at its default settings through Anthropic’s API. To make sure each test was hard enough, I first ran Claude Haiku 4.5 on it. Here’s the final, hardest version of each test.

* **Fix real bugs v2 (71 points)** – I undid 21 real bug fixes in [NetworkX](https://networkx.org/en/), an open-source Python library for working with graphs, and asked each model to fix them again, giving it only one example per bug. *Haiku 4.5 scored 33*
* **Code review (37.5 points)** – I re-created 25 known problems in [Rich](https://github.com/textualize/rich), an open-source Python library that formats text in the terminal. I asked each model to review the code and identify/ report the problems without fixing anything. Points were won by reporting real issues and lost by reporting fake ones. *Haiku 4.5 scored 0*
* **Design match (200 points)** – Each model got an unstyled web page and six screenshots of how it should look. Models had to write the CSS to match, without being able to open the page and see the result. *Haiku 4.5 scored 47.6*

### Fix real bugs v2

Opus 5.6 scored 54 and 5.5 scored 49. Opus 5.6 fully fixed 13 of the 21 bugs and 5.5 fully fixed 11. Though neither model fixed all the bugs, they didn’t break anything that was previously working either.

After running my original [Fix Real Bugs](https://thenewstack.io/amazon-ergo-vs-chatgpt-astra/) test on the last few comparisons, I went back to the drawing board and made a new and improved version for this comparison. Fix real bugs v2 tests the claim that 5.6 is more careful and checks its work more often than 5.5. That isn’t quite what I saw.

There are two ways a model can check its work. It can rerun the tests the project already has, or it can come up with new examples of its own to try. 5.5 mostly did the first, rerunning the existing tests 27 times. 5.6 reran them 17 times, but made up new examples to try its fixes on, which 5.5 did only once. The three bugs where 5.6 did that are the three where it outscored 5.5.

Unfortunately, though, all of 5.6’s extra checking didn’t catch everything. As with almost all other models I ran on Fix Real Bugs v1, the examples I gave seemed to cause the models to skip a full root-cause analysis and just fix what I said was broken. 5.6 was no different when it said it fixed all 21 bugs but only truly fixed 13.

As for cost, 5.6 achieved the higher score for less money in fewer turns and using fewer tokens.

**The numbers:**

* **5.6**: 28 turns, 2,855,352 in, 65,774 out (35,096 reasoning), $4.75, 890 seconds.
* **5.5**: 119 turns, 9,676,857 in, 47,839 out (21,301 reasoning), $5.50, 782 seconds.

### Code review

5.6’s score of 19.5 is 2x more than 5.5’s 9. 5.6 found 13 of the 25 problems I re-created, and 5.5 found six.

Code review tests the claim that 5.6 finds more problems but raises more false alarms. The results I got proved yes for finding more problems and no for raising more false alarms, but not at first glance.

5.5 reported eight problems and 5.6 reported 42.

Since I only re-created 25 problems, I assumed 5.6 reported false issues. To find out, I took the 27 reports that didn’t match anything I changed and tested each one against a version of Rich without my modifications. In 26 of them, the original code had the same problem 5.6 described. In one, for example, 5.6 said that asking Rich to trim some text down to two lines would give back three, and that’s what happened. For reference, 5.5 found one non-planted problem.

This means 5.6 found the 13 of the 25 issues I planted plus 26 more. In all my testing, that’s never happened before. Sadly, since it never happened before, I didn’t build “finding extra problems” into the scoring rubric (but I will moving forward). For a lower cost, 5.6 won this test by a landslide.

**The numbers:**

**5.6**: 22 turns, 2,258,010 in, 89,018 out (58,958 reasoning), $5.60, 840 seconds.

**5.5**: 161 turns, 15,495,534 in, 60,201 out (36,036 reasoning), $9.48, 659 seconds.

### Design match

Another win for 5.6, 198.2 vs 187.2.

This round I tested the claim that 5.6 is better at reading images and judging the position and size of what’s in them. Another marketing claim proven true by my results.

Since neither model could open the page to see what it built, they used the screenshots I provided to work out every size, gap, and color specification. I measured the finished pages against the design in 3,942 places. 5.6 was off in 35 of them, and 5.5 was off in 252.

One thing I didn’t expect was in 5.6’s final report. It pointed out that Chrome was installed on my machine, but said it didn’t open it because I’d told it to work from the screenshots. As for cost, once again 5.6 got the higher score for about a third of the price.

**The numbers:**

* **5.6**: 10 turns, 514,093 in, 40,526 out (25,725 reasoning), $1.42, 438 seconds.
* **5.5**: 70 turns, 5,089,553 in, 87,034 out (60,945 reasoning), $4.44, 984 seconds.

## Results

|  |  |  |  |
| --- | --- | --- | --- |
|  | **Claude Opus 5.6** | **Claude Opus 5.5** | **Claude Haiku 4.5** |
| **Fix real bugs (71 points)** | 54 | 49 | 33 |
| **Code review (37.5 points)** | 19.5 | 9 | 0 |
| **Design match (200 points)** | 198.2 | 187.2 | 47.6 |
| **Total score (308.5 points)** | 271.7 | 245.2 |  |
| **Turns** | 60 | 350 |  |
| **Tokens in** | 5,627,455 | 30,261,944 |  |
| **Tokens out** | 195,318 | 195,074 |  |
| **Cost** | $11.77 | $19.42 |  |
| **Time** | 2,168 s | 2,425 s |  |

5.6 won all three tests and cost about 40% less than 5.5 at the same list price. The savings came from taking about a sixth of the turns. Because 5.6 does more work in each turn, it took longer to complete two of the three tests, but that extra time went into more thorough work.

### What do I think?

5.6 is better and the marketing claims all held true in my tests. Anthropic took huge strides forward in 90 days. 5.6 beat 5.5 on every test I ran, and it did it for less money. Neither model got a perfect score on any test, so there’s still room to grow, but if you’re using 5.5, there’s definitely a benefit to migrating to 5.6.

The post [Claude Opus 5.6 vs. Opus 5.5: Anthropic said it’s substantially better, so we tested it](https://thenewstack.io/claude-opus-5-6-tested/) appeared first on [The New Stack](https://thenewstack.io).