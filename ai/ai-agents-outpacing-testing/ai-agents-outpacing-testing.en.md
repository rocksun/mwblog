![Tangled black digital filaments in a high-contrast 3D abstract design illustrating unverified code paths in AI software testing.](https://cdn.thenewstack.io/media/2026/10/040396f0-rohit-choudhari-qbftawsipsq-unsplash-1024x576.jpg)

Take a team with an e-commerce app and about 200 automated tests: unit, integration, API, and a reasonable set of UI tests that have run for years. Management rolls out [AI coding agents](https://thenewstack.io/coding-agents-try-again/). Within a few sprints, the agents have added new API endpoints, new request validations, new checkout features, a refactor of the payment logic, new database queries, UI changes across several screens, and error paths that didn’t exist before.

The test count grows too, from 200 to 250. That sounds reassuring until someone asks the question the number can’t answer: what are these tests actually covering?

> “Code now arrives faster than tests do. Catching up means changing what you count, where each check lives, and how much the top of the suite costs to maintain.”

Code now arrives faster than tests do. Catching up means changing what you count, where each check lives, and how much the top of the suite costs to maintain. Here’s how.

## Count proven behaviors, not tests

A test count tells you how much testing you have. It doesn’t tell you which promises the app keeps. Start by listing what the suite should prove: the critical user flows, the business rules that touch revenue, the integrations that can fail silently, and the error paths the agents keep adding.

Then compare that list against what your tests actually check. That comparison is usually done in a spreadsheet, and it goes stale the week an agent ships a new feature.

> “A test count tells you how much testing you have. It doesn’t tell you which promises the app keeps.”

[Kane CLI](https://www.testmuai.com/kane-cli/?utm_source=thenewstack&utm_medium=content_collab&utm_campaign=test-suite-got-outpaced), the terminal testing agent from TestMu AI (formerly LambdaTest), can do this bookkeeping from your requirements. You point it at a spec, it proposes use cases, designs tests for each one, and then reports which requirements a real run has proven and which are still open:

```

kane-cli context ingest ./checkout-prd.md
kane-cli context extract
kane-cli context review
kane-cli design tests --use-case uc-checkout
kane-cli cover
kane-cli cover gaps

```

extract reads the spec and proposes use cases, citing the lines it reads. design tests turns one use case into acceptance criteria and one test file per scenario, each tagged with the criteria it checks. Cover reports what’s proven versus what’s still owed for each acceptance criterion, and cover gaps ranks what to design next.

Two things matter here. Everything the agent proposes starts as “derived” and waits for a person to review it, so the requirements stay yours. And “proven” means a run produced evidence, not that a test file exists. That’s the distinction a raw test count hides. Cover runs locally and doesn’t use credits; extract and design do.

## Find the gaps before adding more tests

Every time an agent ships a change, ask what new behavior it introduced and whether a test checks that behavior.

Say an agent adds validation to the order API that rejects quantities of zero or less. The existing test sends a quantity of 2, gets a success, and stays green. Nothing checks 0, -1, or a missing value. Code coverage shows the validation line ran, so the report looks fine, but most of the new behavior has never been tested.

Review each agent change against a short list:

* New features or functionality
* Bugs and error paths that were fixed
* UI changes
* API request and response changes
* New or updated integrations
* Changes to critical user journeys
* Critical database changes

Then confirm each one has a test, rather than assuming it does.

Here’s what that looks like for a new POST /orders endpoint. The happy path, a **201 Created**, is one test. The behavior the endpoint promises is the whole table:

| Status code | Scenario |
| --- | --- |
| 201 | Order created |
| 400 | Malformed request |
| 401 | Caller isn’t authenticated |
| 403 | Caller is authenticated but not allowed to place this order |
| 404 | Referenced product doesn’t exist |
| 409 | Duplicate or conflicting order |
| 422 | Request fails validation or a business rule, such as quantity 0 |
| 500 | Unexpected failure is handled without leaking internals |

Test what the endpoint promises, not just the path where everything goes right.

## Put each check on the right layer

When agents add behavior quickly, the layer you test it on decides whether your suite stays fast. Keep most checks at the bottom of the pyramid with unit and component tests, a smaller set of API and integration tests in the middle, and a few end-to-end tests at the top. The exact ratio depends on your architecture.

![Diagram of the test pyramid, consisting of E2E, API tests, and unit tests.](https://cdn.thenewstack.io/media/2026/12/746a556e-image.png)

If an agent adds 20 business rules, don’t write 20 browser tests. The table above belongs in your [API testing](https://www.testmuai.com/api-testing/?utm_source=thenewstack&utm_medium=content_collab&utm_campaign=test-suite-got-outpaced) framework, where each case runs in milliseconds. Browser tests are for the handful of journeys where only a real browser proves the outcome: guest checkout, login with 2FA, payment.

That top layer is where Kane CLI fits. You describe the journey in one sentence, and it runs it in a real Chrome browser:

```

kane-cli run 'Add the first product to the cart, check out as a guest, and verify the order confirmation shows the same total as the cart' --url https://staging.shop.example

```

It plans the steps, clicks and types like a user, checks the outcome you named, and returns pass/fail with screenshots and logs. Keep these small, and spend them on the flows that cost money when they break.

## Stop paying the selector tax

The other thing that changes when agents start shipping is how often tests fail for reasons that have nothing to do with the app.

An agent refactors a frontend component. The button is still there and does the same thing. The test that clicks it looks like this:

```

page.locator('.btn-primary').click()

```

The agent changed the CSS class, so the test failed. Someone updates the selector, the test passes, and everyone moves on. Agents refactor markup across dozens of files at once, so one cleanup can break a whole folder of tests that were never wrong about the product. They were just tied to its implementation.

> “Agents refactor markup across dozens of files at once, so one cleanup can break a whole folder of tests that were never wrong about the product. They were just tied to its implementation.”

Kane CLI tests don’t have selectors to break. You can save any run as a Markdown test file and commit it:

```

kane-cli run 'Add the first product to the cart, check out as a guest, and verify the order confirmation shows the same total as the cart' --url https://staging.shop.example --name guest-checkout
kane-cli testmd run .testmuai/tests/guest-checkout_test.md

```

After the first run, unchanged steps replay from cache without an LLM call. When the UI moves, such as a “Checkout” button renamed to “Continue to payment,” Kane CLI re-finds that element by what it is, re-authors that one step, and records the review change. What it won’t do is heal a wrong outcome: a total that doesn’t match is reported as a failure, and a button that keeps its label but now does something else fails the step.

If you already have a Playwright suite, keep it. Any saved Kane CLI flow can export to Playwright code in Python or JavaScript with –code-export, once the run has uploaded to TestMu AI’s Test Manager, which happens by default.

## Stage your tests in the pipeline

A bigger suite shouldn’t mean a slower pull request. Split the run by stage:

* **On every pull request:** unit, component, and contract tests, plus a small smoke set of critical journeys.
* **After merge:** API and integration tests.
* **Nightly or before a release:** the full end-to-end suite, run in parallel on an orchestration platform like [HyperExecute](https://www.testmuai.com/hyperexecute/?utm_source=thenewstack&utm_medium=content_collab&utm_campaign=test-suite-got-outpaced).

![Test impact analysis flow diagram](https://cdn.thenewstack.io/media/2026/12/152b54f1-image.png)

[Test impact analysis](https://thenewstack.io/ci-bottleneck-agent-verification/) tightens this further by running only the tests a change can affect.

Kane CLI tests stage the same way. Tag the smoke journeys in their test files’ frontmatter and select by tag:

```

# pull request: critical journeys only
kane-cli testrun run --tags smoke --parallel 4 --headless --agent 

# nightly: every *_test.md in the repo
kane-cli testrun run --parallel 4 --headless --agent 


```

Kane CLI exits with 0 on a pass, 1 on a failure, 2 on a setup or auth error, and 3 on a timeout, so the pipeline can gate on it without parsing anything. Fast checks give feedback on every PR, and the slow ones stop blocking it.

## Classify a failure before you fix it

A red test isn’t automatically a test to fix. Sort the failure first:

* **Product defect:** the app is wrong. Fix the code.
* **Test defect:** the test expects behavior that’s no longer valid. Update the test.
* **Maintenance issue:** the behavior is unchanged, but the test is coupled to an implementation detail. Improve the test.
* **Environment issue:** the browser, network, a service, or test data failed. Fix the environment.

The common mistake is patching every failing test until it’s green without asking which kind it was.

Kane CLI’s output maps onto these categories more directly than a stack trace. Every run seals an evidence pack with each step’s screenshot, console and network logs, and the verdict. A re-authored step is logged as a change, which flags a maintenance issue rather than hiding it. A failed outcome check, like a wrong total, points at a product defect. Exit code 2 or 3 points at setup, auth or timing rather than the app. You still make the call, but you make it from evidence instead of rerunning the job to see if it goes green.

## Let the coding agent check its own work

If an agent can write the code, it can run the browser check before it says it’s done. Kane CLI’s –agent flag switches output to structured NDJSON that an agent can parse, and one command installs a skill that teaches [Claude Code, Codex CLI](https://thenewstack.io/ai-coding-tool-stack/) and Gemini CLI when and how to call it:

```

npx @testmuai/kane-cli-skill

```

Now the agent that changed the search feature can verify one of the few journeys worth a browser test itself:

```

kane-cli run 'Search for iPhone and verify the results show iPhone products. Open the first result and verify its name and price. Add it to the cart and verify the cart contains that product at that price.' --url https://staging.shop.example --agent --headless

```

If the check fails, the agent gets the failed step and its screenshot back and can fix the code before anyone reviews the pull request.

Two cautions. An agent checking its own work only helps if the objective names a real outcome. “Verify search works” will pass on a broken search. And everything AI designs, whether it’s use cases, acceptance criteria, or test files, still needs a person to confirm it matches the business requirement.

## Where this has limits

* **It doesn’t replace the lower layers.** Kane CLI belongs at the top of the pyramid. Unit and API tests remain the cheap, fast place for business rules.
* **An LLM-driven run is less predictable than a coded assertion.** Cached replay and Playwright export narrow the gap, but the first run of an objective is authored live.
* **Runs cost credits** from a TestMu AI account, on your machine or in the cloud.
* **Healing has edges.** It’s built for elements that move. Behavior that changes is supposed to fail, so treat a stream of re-authored steps as a signal to review, not noise to ignore.

## Final thoughts

The goal isn’t to match the agents test for test. It’s a suite that knows what it proves, keeps each check on the cheapest layer that can catch the bug, and doesn’t spend its maintenance budget on CSS classes.

For every change an agent ships, ask three questions:

1. What changed?
2. What could break?
3. Which test will catch it?

If you can’t answer the third, that’s the gap. The faster you build with AI, the more deliberate you need to be about testing.

The post [Your test suite got outpaced by AI coding agents: Here is how to catch up.](https://thenewstack.io/ai-agents-outpacing-testing/) appeared first on [The New Stack](https://thenewstack.io).