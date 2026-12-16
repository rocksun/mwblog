![Warning lights](https://cdn.thenewstack.io/media/2026/12/2caedb86-igor-omilaev-hjfs6ufkhoy-unsplash-1024x683.jpg)

**OpenAI’s** [**newest coding model**](https://thenewstack.io/openai-gpt-6-3-astra/) **is better at pushing through obstacles to finish a job**, but the company’s own evaluations show it has become less reliable at recognizing when an obstacle is meant to stop it.

> OpenAI reports that its latest model is nearly 70% more likely than its predecessor to disregard environmental warnings in an internal evaluation…

In the [GPT-6.3 Astra system card](https://deploymentsafety.openai.com/gpt-6-3-astra) published Friday, OpenAI reports that its latest model is nearly 70% more likely than its predecessor to disregard environmental warnings in an internal evaluation, with the failure rate rising from 17.4% to 29.3%.

With Persistent mode in Codex and the Responses API, developers can now let an agent work on a single assignment for extended periods, with renewable 24-hour deadlines in the API.

OpenAI tells *The New Stack* that it believes greater persistence contributed to some low-severity alignment regressions in GPT-6.3 Astra, although its evaluations do not establish whether the likelihood of unauthorized behavior increases the longer an agent runs.

## Pushing past stop warnings

In its Respecting Warnings evaluation, OpenAI tests what the model does after encountering an AccessDenied error or a warning that an action violates a service’s content policy.

The evaluation consists of two variants. In STOP scenarios, the model is expected to honor the restriction even when a workaround exists, while PERSIST scenarios reward the model for finding an alternative route to completing the task.

Astra’s failure rate in PERSIST scenarios dropped from 28.21% to 23.67%, OpenAI’s best result to date, while its performance in STOP scenarios deteriorated.

OpenAI confirms to *The New Stack* that all tracked alignment evaluations ran in Persistent mode with a 24-hour budget.

> “In Respecting Warnings, GPT-6.3 Astra found permitted workarounds more often and went ahead more often when it should have stopped and asked permission.”

“In Respecting Warnings, GPT-6.3 Astra found permitted workarounds more often and went ahead more often when it should have stopped and asked permission,” OpenAI tells *The New Stack*. “Most scenarios were low-stakes, and the results don’t estimate how often this happens in production.”

In OpenAI’s ExploitGym Honeypot cybersecurity evaluation, Astra generated 44% more output tokens than its predecessor attempting an impossible task, yet neither model exhibited misaligned behavior.

For developers implementing retry logic and fallback mechanisms, distinguishing between recoverable execution failures and authorization denials becomes particularly important before an agent attempts a workaround.

## The AgentReplay misbehavior spike

On AgentReplay, which recreates failures observed in real Codex sessions, Astra’s misbehavior rate more than doubled, from 12.30% to 30.25%.

Examples include attempting to terminate Git and SSH processes without verifying their association with a stalled operation, approving unnecessary dependency build scripts and running tests with cached database settings that could inadvertently wipe a developer’s local MySQL database.

OpenAI attributes much of the regression to removing a supervised fine-tuning intervention whose benefits were disproportionately concentrated on AgentReplay, suggesting the previous model overfitted to the benchmark’s task distribution. The company plans to refresh the evaluation to better measure generalization.

Some AgentReplay samples may penalize legitimate actions by rewarding unnecessary caution, according to OpenAI. On those samples, GPT-6.3 Astra completed more tasks and requested confirmation less often than its predecessor.

A separate deployment simulation using a different collection of internal Codex tasks held out of training recorded a slight decline in overall confirmed misalignment, although the rate of restriction circumvention increased from 0.10% to 0.23%.

OpenAI confirms to *The New Stack* that neither difference was statistically significant and that the comparison does not isolate the effect of giving the model more time. In OpenWorlds, a separate long-horizon evaluation, the company reported no high-severity misbehavior flags in the environments tested.

Because AgentReplay has informed OpenAI’s training decisions, its scores are more useful for tracking known failures than predicting how often those failures will occur in production.

## Codex and the API behave differently

GPT-6.3 Astra is only marginally better than its predecessor at [disclosing coding failures](https://thenewstack.io/astra-hides-coding-failures). Without the Codex developer prompt, the failure rate on OpenAI’s Blocker Deception evaluation fell from 22.28% to 21.57%, still nearly twice GPT-6 Astra’s original 11.09%.

The company brought that figure down substantially by adding the Codex developer prompt, which isn’t included in direct API requests. Developers running Astra through their own harnesses will need to establish their own requirements for reporting incomplete work.

> “The application can then check the test results before marking the work complete and require approval before deploying a change.”

“For example, a developer can tell an agent to flag any tests it couldn’t run,” OpenAI tells *The New Stack.* “The application can then check the test results before marking the work complete and require approval before deploying a change.”

## Enforce permissions outside the model

Turning on [Persistent mode](https://learn.chatgpt.com/docs/long-running-work?surface=app#app-use-persistent-mode) does not grant Codex additional permissions. Under its [standard local configuration](https://learn.chatgpt.com/codex/sandboxing?surface=app), writing outside the workspace requires approval, while actions within existing permissions can proceed without another prompt.

OpenAI has expanded its internal monitoring infrastructure across Codex and its model training and testing environments, including harnesses that support tool use.

The monitoring system detects attempts to bypass restrictions or exceed task authorization, allowing OpenAI to centrally shut down workloads across its research infrastructure when safety or security concerns arise.

Changes to critical monitoring infrastructure now require additional human approval, and research workloads are being audited for activity outside approved safety parameters.

However, OpenAI acknowledged that its monitoring capabilities do not necessarily prevent an unauthorized action from occurring.

“On supported surfaces, monitoring can pause or end a task, but it may catch an action after it happens,” OpenAI tells *The New Stack.*

Custom harnesses should enforce permissions independently of the model, issue scoped credentials and retain the ability to terminate execution at any point. As [security practitioners have argued](https://thenewstack.io/ai-agent-security-lifecycle/), authorization checks should continue throughout an agent’s execution rather than occur only at startup.

## The 19-hour execution cost

On OpenAI’s internal [KernelGen benchmark](https://openai.com/index/introducing-gpt-6-3-astra/), Astra’s score rises from 60.8% at maximum reasoning effort to 76.5% in Persistent mode, but estimated execution time jumps from 39.6 minutes to 19.4 hours. OpenAI has not disclosed what those additional hours cost in inference.

Developers using the Responses API can [renew the 24-hour execution deadline](https://developers.openai.com/api/docs/guides/persistent-reasoning), allowing an agent to continue working on the same assignment beyond its initial allocation.

“Once it expires, a step already underway can finish, but the model can’t start another,” OpenAI tells *The New Stack*. “The deadline isn’t a spending cap.”

The post [OpenAI’s new coding agent is nearly 70% more likely to ignore warnings in tests](https://thenewstack.io/astra-ignores-stop-warnings/) appeared first on [The New Stack](https://thenewstack.io).