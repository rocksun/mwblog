![Abstract monochrome digital fractal lines intersecting at a bright central focal point, illustrating AI verification.](https://cdn.thenewstack.io/media/2026/12/a9b28588-osarugue-igbinoba-t_yhxpigu78-unsplash-1024x576.jpg)

Every team [running AI coding agents](https://thenewstack.io/automate-ai-agent-verification/) ends up asking the same question: how much can we let this thing do on its own?

The usual answer is to widen the scope. Let the agent take whole features. Let it open pull requests without someone watching. Let it run three tasks at once. Each step feels like progress, and for a while the dashboard agrees.

The jump teams get wrong is skipping the part that makes those steps safe. An agent that ships more code with fewer human eyes on it, and nothing reliable checking the result, hasn’t leveled up. It has widened the blind spot.

> “An agent that ships more code with fewer human eyes on it, and nothing reliable checking the result, hasn’t leveled up. It has widened the blind spot.”

This piece breaks autonomy into five levels and argues that the turning point isn’t “can the agent write the code by itself.” It’s “can something the agent doesn’t control prove the code works.”

## What “autonomy” actually means for a coding agent

Autonomy is how much the agent decides before a human steps in. In practice, it’s three separate dials:

* **Scope:** how much of a task the agent completes on its own. One function is narrow. A feature across a dozen files is wide.
* **Checkpoint frequency:** how often a human reviews something before the agent continues.
* **Verification gate:** what decides whether the output is acceptable before it moves on. That can be a human, a test suite, or the agent itself.

The third dial matters most. Scope and checkpoints describe how much the agent does. The gate describes how you know it did it correctly. A wide scope with rare checkpoints is fine if the gate is strong. A narrow scope with constant review still fails if nobody checks outcomes.

> “If the same agent writes the code and the tests, it’s grading its own homework. Agents are good at producing tests that pass, and passing isn’t the same as checking.”

One more property of the gate decides everything that follows: **independence**. A gate the agent wrote and can edit isn’t a gate. If the same agent writes the code and the tests, it’s [grading its own homework](https://thenewstack.io/coding-agents-try-again/). Agents are good at producing tests that pass, and passing isn’t the same as checking.

## The 5 levels of AI coding agent autonomy

Each level widens scope and thins out checkpoints. The gate defines the level.

| Level | Scope | Checkpoint | Verification gate |
| --- | --- | --- | --- |
| 1. Suggestion | A line or block | Every suggestion | A human reads and accepts each one |
| 2. Assisted Execution | A function, file, or small feature | The pull request | A human reviews the PR; any tests are the agent’s own |
| 3. Independent Verification | A full task | Results, not raw code | Committed checks the agent didn’t write and can’t edit |
| 4. Parallel Execution | Several tasks at once | Batched review of evidence | The independent gate, plus human spot-checks on critical paths |
| 5. Unattended Autopilot | Whole workflows | Exceptions only | The independent gate, plus automated detection and rollback |

### Level 1: suggestion (human reviews every line)

The agent proposes a line or block, and a human accepts or rejects it before moving on. The gate is a person’s eyes, applied constantly. It’s safe because nothing travels far without being read. It’s also slow, because reading every suggestion cancels most of the speed people expected from the tool.

### Level 2: assisted execution (human reviews the PR)

The agent takes a function, file, or small feature and surfaces its work once, as a pull request. This is where most teams sit, and it feels comfortable because it mirrors how human developers work.

Plenty of Level 2 agents also run tests before opening the PR. That’s useful, but it doesn’t move the team to Level 3 if the agent wrote those tests in the same session. The real gate is still the human reviewer. The agent’s green checkmark is a claim, not proof.

A Level 2 agent can still give the reviewer better evidence. A quick browser check on the change, run from the terminal, shows the reviewer what a user would see:

```

kane-cli run 'Apply the promo code SAVE10 at checkout and verify the total drops by 10 percent' --url https://staging.shop.example --agent --headless

```

That’s [**Kane CLI**](https://www.testmuai.com/kane-cli/?utm_source=thenewstack&utm_medium=content_collab&utm_campaign=levels-of-ai-coding-agent), the terminal testing agent from TestMu AI (formerly LambdaTest). It runs the sentence in a real Chrome browser and returns pass/fail with screenshots and logs. At Level 2, it’s supporting evidence for a human decision. At Level 3, it becomes the gate.

### Level 3: independent verification (the pivot point)

At Level 3, the agent doesn’t hand over raw code. It runs a set of checks it didn’t write and presents only work that passes them. The reviewer’s job changes from “did the agent get this right?” to “are these checks the right ones?”

Three things make a gate independent:

1. **The checks come from requirements, not from the code.** They describe what the user should be able to do, so they can’t inherit the agent’s mistakes.
2. **The agent can’t edit them.** The test files are committed, reviewed by a person, and protected, for example, with CODEOWNERS on the test folder and branch protection on the pipeline config.
3. **The verdict comes from a separate step.** Whatever runs the checks decides pass or fail on criteria a human approved, not on the agent’s own account of what happened.

Kane CLI is built to sit in that gate. Its assurance commands design tests from a requirements document rather than from the code:

```

kane-cli context ingest ./checkout-prd.md
kane-cli context extract
kane-cli context review
kane-cli design tests --use-case uc-checkout

```

Everything the AI proposes starts as “derived” and waits for a person to review it. The approved scenarios land as Markdown test files, one per scenario, each tagged with the acceptance criteria it checks. You commit them like any other code. Kane CLI can also upload them to the TestMu AI [**Test management platform**](https://www.testmuai.com/test-management/?utm_source=thenewstack&utm_medium=content_collab&utm_campaign=levels-of-ai-coding-agent) so that QA leads can review the same scenarios outside the repo.

From then on, the coding agent runs the committed tests before it reports a task as done:

```

kane-cli testrun run --tags smoke --agent --headless

```

Kane CLI’s own agent guide spells out the rules of the gate. Exit 0 means continue. Exit 1 means stop, read the failing step and its screenshot, and report instead of pushing. Exit 2 or 3 means nothing ran or the run timed out, so rerun before claiming anything. The –agent flag turns the output into NDJSON the agent can parse, ending in a testrun\_done event.

Two details keep the gate honest. Within a run, Kane CLI’s reasoning decides how to get through the flow, and a separate verification step decides the verdict. And when the UI changes, Kane CLI re-authors the step that moved, never the acceptance criteria. A wrong total is reported as a bug, not healed into a pass.

Teams that skip this level and go straight to more scope are the ones who pay for it later.

### Level 4: parallel execution, still gated

Once the gate is independent and reliable, a human no longer has to be the bottleneck on every task. The agent can work on several at once. This is the level that looks most impressive from outside, with multiple pull requests landing and features moving in parallel. It isn’t the point where humans leave.

Two things change. The gate has to scale with the work, and the humans review evidence instead of code. Kane CLI runs suites in parallel locally, or as one job on the TestMu AI cloud:

```

kane-cli testrun run --tags smoke --parallel 4 --agent --headless

```

Every run seals an evidence pack with each step’s screenshot, console and network logs, and the verdict. A reviewer spot-checking ten agent PRs reads ten verdicts and opens the evidence on the risky ones, rather than re-reviewing ten diffs line by line. Anything touching payments, auth, or security still gets a human read.

### Level 5: unattended autopilot

This is what people usually mean by a “[fully autonomous coding agent.](https://thenewstack.io/cognition-devin-red-teaming/)” It takes a ticket through to tested, merged code with no routine human checkpoint. Someone glances at a dashboard, such as TestMu AI [**Test Intelligence**](https://www.testmuai.com/test-intelligence/?utm_source=thenewstack&utm_medium=content_collab&utm_campaign=levels-of-ai-coding-agent), which flags flaky tests and failure trends across runs. Nobody reviews individual outputs.

Level 5 needs everything from Level 3, plus two things the gate alone can’t provide. The suite has to stay in step with the requirements, or the gate will slowly start checking the wrong things. And failures have to be contained after they ship, through monitoring, feature flags, and rollback.

> “Reaching Level 5 without a Level 3 gate underneath isn’t autonomy. It’s negligence with a dashboard.”

Kane CLI covers the first part. When a requirements document changes, kane-cli maintain reconcile works out which tests it affects and marks the old ones stale until they’re verified again, and kane-cli cover reports which acceptance criteria a run has proven and which are still owed. The second part, containment, is your deployment infrastructure’s job. No test tool does it for you.

Reaching Level 5 without a Level 3 gate underneath isn’t autonomy. It’s negligence with a dashboard.

## What breaks when you skip a level

Trouble starts when a team takes the scope and checkpoints of a higher level and keeps the gate of a lower one.

The common case is jumping from Level 2 to Level 4. The agent runs several tasks with minimal review, but nothing independent replaces the human reviewer who used to catch its mistakes. More code ships faster with fewer eyes on it.

The symptoms show up slowly:

* **Tests that pass and check nothing.** The agent writes assertions that confirm a button is visible, not that the order went through. Coverage climbs while protection falls.
* **Tests that bend to the code.** When a test fails, the agent’s quickest fix is often to change the expected value. If the agent can edit its own gate, it eventually will.
* **Integration bugs found in production.** Unit tests pass in the agent’s terminal. The checkout flow breaks in a real browser, where nothing was looking.

Each one is a gate problem, not a coding problem. More capable agents don’t fix them. Independent checks do.

## How to set your own team’s autonomy ceiling

Stop asking “how autonomous can our agent be?” Ask “how good is our gate, and what level does it support?” Then climb one level at a time, with a clear entry condition for each:

* **Level 1:** where you start, to learn the agent’s habits.
* **Level 2:** once reviews are consistent and basic automated checks (lint, build, unit tests) run on every PR.
* **Level 3:** once a set of checks the agent didn’t write is committed and protected, covers your critical journeys, and gives the same verdict run after run. You build this while working at Level 2.
* **Level 4:** once that gate runs fast enough in parallel to keep up with several agents, and reviewers have learned to work from evidence.
* **Level 5:** once failures that slip past the gate are detected and contained automatically, without waiting for a person.

Before moving to Level 3, ask three questions. Can the agent run checks it didn’t write, reliably? Can it read a failure and either fix the code or stop and report? Is there a containment plan for what still gets through? If any answer is no, keep working at Level 2 while you build it.

The first two are where most teams stall. Agents run unit tests in a terminal easily.

Verifying a real user journey in a browser and reading the result back has usually required a human. That’s the gap a [terminal browser check closes](https://thenewstack.io/cli-ide-ai-verification/). To give an agent the habit, one command installs a Kane CLI skill for Claude Code, Codex CLI, and Gemini CLI:

```

npx @testmuai/kane-cli-skill

```

Finally, set the ceiling per task type, not per team. A well-tested internal tool might support Level 4. A payment flow with tricky edge cases might stay at Level 2 no matter how good the agent is elsewhere. The ceiling should track how strong the gate is for that kind of work.

## Conclusion

Autonomy doesn’t end at freedom. It ends at verification, because verification is what makes freedom safe. At Levels 1 and 2, a human is the gate. Level 3 is where something the agent doesn’t control takes over that job, and that shift is what makes Levels 4 and 5 possible.

> “Autonomy doesn’t end at freedom. It ends at verification, because verification is what makes freedom safe.”

So before you give an agent more scope, ask one question: if it got this wrong, what would catch it? If the answer is “the agent’s own tests,” you haven’t reached Level 3 yet.

The post [The 5 levels of AI coding agent autonomy end at verification](https://thenewstack.io/ai-coding-agent-autonomy/) appeared first on [The New Stack](https://thenewstack.io).