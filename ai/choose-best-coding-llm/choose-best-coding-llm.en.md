![Dark abstract 3D wireframe terrain with metallic peaks illustrating coding LLM evaluation.](https://cdn.thenewstack.io/media/2026/12/cadd9d3b-point-normal-jbjrg5om9ya-unsplash-1024x731.jpg)

The tests passed. Would you merge the code?

When [METR asked four open source maintainers](https://metr.org/notes/2026-03-10-many-swe-bench-passing-prs-would-not-be-merged-into-main/) to review 296 [AI-generated pull requests](https://thenewstack.io/scale-ai-code-reviews/), the answer was “no” for roughly half of the PRs. And that’s despite all the PRs passing the automated tests for SWE-bench Verified, a benchmark that measures how well coding agents resolve issues in real repositories. So what did the reviewers see that the tests missed?

Some changes didn’t quite fix the problem. Others broke something elsewhere in the codebase or fell short of the project’s quality standards.

> “Public benchmarks can narrow the field. Use your own repositories to measure how often each model produces code you’d merge and what it costs to get there.”

This lines up with what we at Sonar found in our [2027 State of Code Developer Survey](https://www.sonarsource.com/the-state-of-code/developer-survey-report/?_gl=1*kko807*_up*MQ..*_ga*MjAwMTIzOTkzOS4xNzk3MzkxNTQ4*_ga_9JZ0GZ5TC6*czE3OTczOTE1NDckbzEkZzAkdDE3OTczOTE1NDckajYwJGwwJGgw): 42% of developers and engineering managers are very or extremely concerned that well-written AI code makes bugs harder to spot, and 94% don’t fully trust that AI-generated code is functionally correct. Given those concerns, it’s surprising that only 23% say their organizations have well-defined, AI-specific guidelines or automated checks that set clear standards for AI-generated code. What isn’t surprising is that a little over half now spend more time reviewing code than creating it, up from 18% before adopting AI tools.

With so much time going into review, it’s worth asking what makes one coding model a better choice than another. How often would your team merge the first draft? When reviewers ask for changes, how many rounds does it take to get there? How much time do developers spend on revisions?

Public benchmarks can help narrow the field, but they can’t tell you how well a model [understands your codebase](https://thenewstack.io/context-is-ai-codings-real-bottleneck-in-2026/), follows your engineering standards, or how much work it takes to get its code ready to merge. That’s where it helps to evaluate models against the tasks your team performs every day.

## What does good performance look like for the task?

Building a feature, [refactoring an existing service](https://thenewstack.io/ai-agents-refactoring-benchmarks/), and reviewing a pull request ask different things of a model. The most useful measure of performance changes with the assignment.

For a new feature, measure how long it takes to get a first draft you could merge. Does it meet the specification, follow project conventions, and include tests? For a refactor, run the existing tests before and after the change. Look at whether the model reduces complexity or duplication while preserving behavior and keeping its edits within scope.

For debugging, use past bugs you can reproduce. Check whether the patch addresses the underlying cause and adds a regression test. If the task is to write tests, look beyond how many changed lines they cover. Do the tests fail when you introduce a known defect?

> “An overall acceptance rate won’t tell you whether a model that writes useful tests is also a good choice for refactoring.”

You can use known defects to evaluate code review, too. Track how many the model catches, how often it raises false alarms, and what share of its comments developers act on.

Keep the results separate by task. An overall acceptance rate won’t tell you whether a model that writes useful tests is also a good choice for refactoring.

## Criteria for comparing coding models

Once you know what success looks like for each task, there are seven criteria to consider when comparing coding models. Give the most weight to the ones your team can least afford to get wrong.

* Correctness: How often does the change pass existing tests on the first attempt? Does it handle edge cases?
* Security: What new issues do deterministic analysis, secrets scanning, and dependency checks flag? Record their severity as well as their frequency.
* Maintainability: How much complexity or duplication does the change introduce? How long do reviewers spend reworking it?
* Repository context: Does the model follow the project’s architecture and use existing interfaces correctly? Look at how often developers have to correct those choices.
* Latency: How long does it take to get a useful result at the model settings you plan to use? An inline suggestion and a long-running agent task have different time constraints.
* Governance: Can you control which versions developers use, where code and prompts go, and who has access? Can you audit that activity?
* Cost: How much do you spend, in tokens and money, per accepted change? Include retries and unsuccessful attempts in the total.

When comparing costs, keep in mind that the codebase itself can influence how many tokens an agent consumes.

In a [study from Sonar](https://www.sonarsource.com/blog/a-cleaner-codebase-results-in-less-token-usage/), our researchers compared six pairs of repositories containing the same applications but with different levels of code quality. Across roughly 540 runs using Claude Code and Sonnet 4.6, the agent consumed 7.2% fewer input tokens and 8.5% fewer output tokens on average in the better-structured codebases, with virtually no difference in task completion rates.

The savings varied considerably by task, but the finding illustrates why it’s important to test competing models against the same repositories. Otherwise, you may end up attributing differences in cost to the model when the codebase itself is contributing to them.

## How to run a repeatable pilot

Once you’ve decided what matters most to your team, the next step is to put a few models to the test. Here’s how to structure a pilot that gives you a fair comparison and can be repeated as models evolve.

1. **Define acceptance before you start.** Pick three to five tasks that represent the work you want the model to do. Decide whether you’ll count only changes that need no rework or also accept changes that pass continuous integration (CI) and one round of review. Record first-pass acceptance separately so you can see how much work happens after the initial response.
2. **Shortlist two or three models.** Check which model version, settings, test set, and agent produced each benchmark score. Look at how the benchmark defines success and when it was last updated. For the pilot, pin each candidate to an exact version rather than an alias that may point to a different model later. Check the license and data-handling terms for that version.
3. **Run the same tickets in your repositories.** Give each candidate the same prompts and tools. For each task, record time to the first usable result, review rounds, rework time, and cost per accepted change.
4. **Verify every change independently.** Run the same build, tests, static analysis, secrets scans, and dependency checks on every patch. Apply the same rules for blocking a merge. Compare the share of patches that pass CI on the first attempt with the share reviewers would accept as submitted.
5. **Decide when to repeat the pilot.** Document which models developers can use, which parts of the repository agents can change, and where a person must review the result. Revisit the comparison when a provider releases or retires a version, pricing changes, or more patches start failing your checks.

## Keep verification independent of the model

The most useful result of the pilot may be the difference between the changes that pass CI and the ones reviewers accept. As the METR study showed, a passing test suite can leave important questions about functionality and code quality unanswered.

> “The agent can propose a correction, but its own assessment of that correction shouldn’t decide whether the change ships.”

Give the agent the project’s standards and context before it starts editing. Run checks as it works so it can address findings early. After it makes a fix, verify the revised code against the same standards in CI. The agent can propose a correction, but its own assessment of that correction shouldn’t decide whether the change ships.

Keep those checks in place when you switch models. That way, when the next release tops a leaderboard, you can tell whether it gets more of your changes through review, reduces the time developers spend on revisions, or lowers the cost of an accepted change while meeting the same engineering standards.

The best model for your team may change. What it takes to earn your confidence in the code it produces shouldn’t.

The post [How to choose the best coding LLM for your team](https://thenewstack.io/choose-best-coding-llm/) appeared first on [The New Stack](https://thenewstack.io).