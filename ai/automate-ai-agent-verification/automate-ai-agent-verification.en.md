An AI coding agent can write a feature and push it to a branch before you’ve finished your coffee. That doesn’t make the team ship faster. The code still has to be reviewed, and it still has to be proven to work.

Those are two different jobs. Review asks whether the change fits the codebase, the architecture, and the design. Verification asks for evidence that it does what it’s supposed to. AI reviewers can speed up the first one. The second still means running tests, triaging failures, and fixing them, and on most teams, one person does all three.

> “The bottleneck hasn’t gone away. It has moved from writing code to proving it works.”

So the bottleneck hasn’t gone away. It has moved [from writing code](https://thenewstack.io/claude-ship-verification-bottleneck/) to proving it works.

The fix is to stop treating verification as a gate at the end and make it part of [the agent’s own loop](https://thenewstack.io/coding-agents-try-again/). The agent verifies its change, reads what failed, fixes it, verifies again, and knows when to stop and hand it off to a human. That only works if the verification output is something the agent can actually read.

## Two loops: inner for the agent, outer for CI

A traditional development cycle assumes a person at almost every step: coding, testing, debugging, fixing. An agent can [run most of those](https://thenewstack.io/review-decisions-not-diffs/) steps itself, if verification is split into two loops.

The **inner loop** belongs to the agent. It runs on every change and stays fast: type checks, lint, unit tests, targeted integration tests for the code that changed, and a browser check on the user flow the change touches. The agent reads the results, fixes what broke, and runs again.

*Understand → Code → Verify → Triage → Fix → Verify again → Human review*

The **outer loop** belongs to CI. It runs the full integration and regression suites on an orchestration platform like [**HyperExecute**](https://www.testmuai.com/hyperexecute/?utm_source=thenewstack&utm_medium=content_collab&utm_campaign=forcing-automate-verification), once the agent thinks it’s done, as the last gate before merge.

The split matters because the inner loop has to be cheap enough to run many times per task. The point isn’t a final pass/fail. It’s turning every result into input for the agent’s next step.

## A worked example: a new sign-up endpoint

Give an agent this task:

```

Add a POST /users endpoint that takes name and email and returns 201 Created
on success, 400 for invalid input, 409 if the email already exists, and 5xx
for server errors. Wire it to the sign-up form, and show a clear message when
the email is already registered.

```

The agent reads the repository, adds the controller and service code, updates the form, and writes or updates unit tests. Then it starts verifying.

Lint, types, and unit tests cover the API contract: 201 on success, 400 on a bad payload, 409 on a duplicate, 5xx when the database is down. They don’t cover what the user sees. An endpoint can return a perfect 409 while the form swallows it and shows a spinner forever. That needs a browser.

> “An endpoint can return a perfect 409 while the form swallows it and shows a spinner forever. That needs a browser.”

That’s where [**Kane CLI**](https://www.testmuai.com/kane-cli/?utm_source=thenewstack&utm_medium=content_collab&utm_campaign=forcing-automate-verification), the terminal testing agent from [**TestMu AI**](https://www.testmuai.com/?utm_source=thenewstack&utm_medium=content_collab&utm_campaign=forcing-automate-verification) (formerly LambdaTest), fits in the inner loop. The agent describes the flow in one sentence and runs it in a real Chrome browser:

```

kane-cli run 'Go to the sign-up page, register with the email taken@example.com, and verify the form shows that the email is already registered' --url http://localhost:3000 --agent --headless

```

The –agent flag is the important part. Without it, a browser check produces a screenshot and a log written for a person. With it, Kane CLI streams NDJSON: one event per step with a status of running, done, or failed, and a remark explaining what happened, ending in a run\_end event with the status, a summary, and the reason. The agent can parse that like any other tool output.

Once the check passes, the agent saves it as a test so the next change gets the same check:

```

kane-cli run 'Go to the sign-up page, register with the email taken@example.com, and verify the form shows that the email is already registered' --url http://localhost:3000 --name signup-duplicate-email --agent --headless

```

That writes signup-duplicate-email\_test.md, which goes through human review, gets committed with the change, and can be tracked alongside other cases in [**Test Manager**](https://www.testmuai.com/test-manager/?utm_source=thenewstack&utm_medium=content_collab&utm_campaign=forcing-automate-verification).

## When verification fails, the failure is input

In traditional automation, a red test means a person opens the logs. In the agent’s loop, a failure is context. The agent reads it, works out the likely cause, makes a small change, and re-runs only the check that failed.

Small, targeted fixes matter. An agent that rewrites half the feature after one failure usually introduces two more. And the goal is to fix what the failure points at, not just to turn the check green.

> “Small, targeted fixes matter. An agent that rewrites half the feature after one failure usually introduces two more.”

The loop needs a boundary, too. Here’s the shape of it:

```

while verification_fails and attempts &lt; max_retries:
    read_failure()
    identify_likely_cause()
    make_small_targeted_change()
    rerun_targeted_check()
    attempts += 1

if verification_still_fails:
    escalate_to_human()

```

The read\_failure() step is where most setups break down. It only works if the failure says something specific. For browser checks, Kane CLI’s exit codes do the first round of triage before the agent reads anything:

| Exit code | Meaning | What the agent should do |
| --- | --- | --- |
| 0 | Passed | Move on |
| 1 | Failed | Read the failing step’s remark and screenshot, fix the code, rerun |
| 2 | Didn’t start: setup or auth problem, nothing ran | Don’t touch the app code; fix the environment or escalate |
| 3 | Timed out or canceled | Rerun once; if it repeats, treat it as an environment issue |

That table enforces a rule teams usually leave to the agent’s judgment: an environment problem is not a code bug. An agent that sees exit 2 and starts editing the sign-up controller is fixing the wrong thing.

In a script, the boundary looks like this:

```

for attempt in 1 2 3; do
  kane-cli testmd run .testmuai/tests/signup-duplicate-email_test.md --agent --headless > run.ndjson
  case $? in
    0) exit 0 ;;                       # verified
    1) agent_fix_from run.ndjson ;;    # code failure: read, fix, retry
    2) escalate "did not start" ;;     # environment, not code
    3) continue ;;                     # timeout: retry
  esac
done
kane-cli testmd run .testmuai/tests/signup-duplicate-email_test.md --agent --headless > run.ndjson \ || escalate "still failing after 3 attempts" 

```

When the loop gives up, the handoff matters as much as the loop. Every Kane CLI run seals an evidence pack with each step’s screenshot, console and network logs, and the verdict. The person picking it up opens the evidence instead of reproducing the failure from scratch:

```

kane-cli evidence serve .testmuai/evidence/&lt;execution-id>.evidence

```

## Don’t let the agent grade its own homework

Every agent eventually finds a shortcut. When a check fails, the fastest way to green isn’t always fixing the code. It’s changing the check. Loosen the assertion, update the expected value, delete the step that fails.

The rule has to be explicit: **the agent never modifies or weakens an existing assertion to make it pass.** Any change to existing test logic goes to a human, every time.

> “Every agent eventually finds a shortcut. When a check fails, the fastest way to green isn’t always fixing the code. It’s changing the check.”

Two things make that rule enforceable rather than hopeful. First, protect the test files. Committed tests, CODEOWNERS on the test folder, and branch protection on the CI config mean the agent can propose a change to a check but can’t merge one. Second, use a verifier that separates finding the path from deciding the verdict.

In Kane CLI, its own reasoning works out how to get through the flow, and a separate verification step decides whether it passes or fails.

When the UI changes, it re-authors the step that moved and records the review change. It never re-authors the acceptance criteria, and a wrong result is reported as a failure, not healed into a pass.

## Human intervenes when AI agent needs judgment

Automating verification doesn’t remove people. It gives the agent a defined area of autonomy and a clear signal for when to stop.

Inside the agent’s scope: formatting, lint and syntax errors, compile errors, clear unit test failures, and browser checks that fail with a specific, reproducible reason.

The agent must also recognize flakiness. Integration tests [against real environments](https://thenewstack.io/aws-emulator-verification-loops/) with realistic data are a common source of failures that come and go. If a check passes on rerun with no code change, the agent should flag it as flaky, not “fix” the application to work around it.

Outside the agent’s scope, and always escalated:

* **Exhausted retries.** When the fix attempts run out, the agent stops and hands over the failing step, the evidence, and what it tried.
* **Any change to existing assertions.** No exceptions, as above.
* **Ambiguity or high risk.** Unclear expected behavior, security or compliance changes, schema migrations, destructive or bulk data operations, and anything touching production or PII data, even when every check passes.
* **Big changes the tests don’t see.** A major architectural or logic change that breaks nothing still gets one human read, routed with the diff and a note explaining why.

Write these rules down and apply them the same way on every run, for example in the agent’s AGENTS.md or CLAUDE.md. Kane CLI ships its own agent guide for that file, and one command installs it as a skill for Claude Code, Codex CLI, and Gemini CLI:

```

npx @testmuai/kane-cli-skill

```

## The outer loop still runs

The inner loop gets the change to “I believe this works.” The outer loop gets it to “we know it does.” In CI, the full regression suite runs as the merge gate, including every committed browser test:

```

kane-cli testrun run --parallel 4 --agent --headless

```

The same exit codes gate the pipeline, and the same evidence packs explain any failure to whoever is on call.

## Verification is part of done

Agents make writing code fast. If people still have to run the tests, triage the failures, and fix them by hand, that speed is lost at the next step.

The answer is a loop the agent can run itself: generate, verify, read the failure, fix, verify again, and stop when the rules say a person is needed. That requires checks that produce output the agent can read, assertions it can’t quietly change, and a handoff that comes with evidence.

Automated verification isn’t an afterthought in an agent workflow. It belongs in the agent’s definition of done.

[YOUTUBE.COM/THENEWSTACK

Tech moves fast, don't miss an episode. Subscribe to our YouTube
channel to stream all our podcasts, interviews, demos, and more.

SUBSCRIBE](https://youtube.com/thenewstack?sub_confirmation=1)

Group
Created with Sketch.

[![](https://cdn.thenewstack.io/media/2026/12/91ef89ce-cropped-87638999-bhawana_headshot.png)

Bhawana is a Community Evangelist at TestMu AI with over 3 years of experience creating technically accurate, strategy-driven content in software testing. She has authored 50+ blogs on test automation, cross-browser testing, mobile testing, and real device testing. She also...

Read more from Bhawana Kumari](https://thenewstack.io/author/bhawana-kumari/)