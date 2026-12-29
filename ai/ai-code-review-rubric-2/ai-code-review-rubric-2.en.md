![Glowing blue, red, and gold digital mesh waves against a dark background, illustrating systemic risk in AI code review.](https://cdn.thenewstack.io/media/2026/12/554a6974-planet-volumes-hs9aapz0qpa-unsplash-1024x658.jpg)

When AI writes most of the syntax, the scarce skill on an engineering team changes. Producing a working endpoint is no longer the hard part. Judging whether that endpoint should exist in that shape, whether it fits the rest of the system, whether it is safe, and how it behaves under untested conditions—that is the hard part, and [our review process](https://thenewstack.io/ai-code-review-cognitive-debt/) was never designed to teach or measure it.

This article walks through how we built an audit rubric for AI-generated code, starting from production incidents rather than generic best practices. It covers:

* The five failure dimensions the rubric targets and why.
* How we write questions so two reviewers score the same code identically.
* How we calibrate the rubric against code we already trust.
* How we turn real diffs into review exercises.
* Where the rubric lives so it changes daily behavior instead of gathering dust in a wiki.

## Why we needed one

AI assistants now generate most of the code across our products: **Landlordi**, a rent-collection app; **Ocare**, an online store, mobile app, and staff portal for a pharmacy; **PBMS**, an enterprise resource planning (ERP) system for a group of businesses; and an HR management system for an engineering consultancy.

The generated code is usually clean, consistent, and correct line by line. Our worst outages this year didn’t stem from syntax errors or isolated bugs; they stemmed from architectural decisions the code made that nobody intended.

> “Our worst outages this year didn’t stem from syntax errors or isolated bugs; they stemmed from architectural decisions the code made that nobody intended.”

The clearest example hit on November 14, 2026, when both of our NestJS backends failed from the exact same flaw. In PBMS, 14 of 21 feature modules created their own database client and connection pool because each listed the shared database service in its own providers. In Ocare, 16 modules did the same—two of which an AI assistant added simply by copying the surrounding pattern. Worse, Prisma’s default connection pool kept idle connections open indefinitely (and defaulted to num\_physical\_cpus \* 2 + 1 connections per client instance), so Ocare held roughly 160 connections against MySQL’s default limit of 151—preventing PBMS, running on the same host, from even starting.

Every one of those modules would pass a careful line-by-line review. Each was a clean, conventional NestJS module. [Reading a diff closely](https://thenewstack.io/review-decisions-not-code/) reveals very little when the code looks fine locally and the failure lives in the relationship between files.

That incident exposed our blind spot. Reviewers needed to ask different questions, and we needed a way to verify they were asking them.

## Step 1: Start from incidents, not best practices

The standard way to build a review checklist is to compile generic best practices: validate input, handle errors, write tests. Those lists produce generic reviews. AI-generated code almost always validates input and handles errors—it fails elsewhere.

Instead, we started with real failures from AI-written code and asked a single question for each: *What question, asked during review, would have caught this?*

|  |  |  |
| --- | --- | --- |
| **Incident** | **What happened** | **The question that would have caught it** |
| **PBMS and Ocare connection exhaustion** | 30 modules across two apps each created their own Prisma client and pool. | “What does this module create at startup, and how many instances exist across the app?” |
| **Ocare idle connections** | A driver default kept every pooled connection open permanently. | “What are the defaults of the driver or library this depends on, and are they documented?” |
| **One app took down another** | Ocare consumed all 151 MySQL connections on a shared server. | “What prevents this app from exhausting a resource it shares with other apps?” |
| **Landlordi mobile layout** | Generated screens matched the desktop design, but the primary action vanished at 360 pixels wide. | “Was this tested at the viewport sizes our users actually use?” |
| **Landlordi auto-verification** | The UI included a setting for automatic receipt checks that nothing in the backend supported. | “Does every option, label, and claim here correspond to working code?” |

> “Telling an engineer to ‘check resource lifecycles’ is abstract; telling them ‘this exact pattern took down our ERP on a Saturday morning, and here are the 30 files that caused it’ sticks.”

This approach beats a generic checklist in two ways. First, every question targets how AI-generated code actually breaks in our stack. Second, every question comes attached to a real postmortem, making it concrete to teach. Telling an engineer to “check resource lifecycles” is abstract; telling them “this exact pattern took down our ERP on a Saturday morning, and here are the 30 files that caused it” sticks.

## Step 2: Group questions into the dimensions AI gets wrong

When we sorted our incident questions, they fell into five distinct categories that became the rubric’s core dimensions:

1. **Resource lifecycle:** Clients, pools, connections, timers, subscriptions, and scheduled jobs—who creates them, how many exist, who closes them, and what happens on restart. AI assistants frequently introduce resource leaks because they generate one unit of code at a time. An isolated module has no idea fourteen other modules already instantiated the same client. This dimension forces reviewers to look up from the file and count.
2. **Authorization scope:** Not “is the user logged in?” but “can this user act on *this specific record*?” This covers ownership filters, branch or department scoping, preventing self-approval, and ensuring the server enforces the rule rather than just hiding a UI button. AI reliably adds authentication because nearly every training example includes it, yet it routinely misses authorization scope, which depends on domain-specific business rules. A route verifying that a caller is a department head—without checking whether they head *this* employee’s department—looks complete and passes basic tests.
3. **Concurrency and idempotency:** What happens when two users or two retries execute the same action simultaneously? Does a state transition check the expected state first, or does it blindly overwrite whatever is there? Generated code defaults to the simplest update path: fetch the record, mutate it, and save. That passes every single-user test and corrupts data when two reviewers approve the same payment at once.
4. **Consistency with existing architecture:** Does the new code follow established codebase patterns, or does it invent a second way to query the database, format errors, parse dates, or read configuration? AI assistants [mirror whatever context](https://thenewstack.io/context-is-ai-codings-real-bottleneck-in-2026/) they see. If they see an established pattern, they copy it—bugs and all, as Ocare’s two duplicated modules demonstrated. If they miss it, they invent a plausible alternative. Reviewers must evaluate code against the broader architecture, not just in isolation.
5. **Claims that aren’t real:** Functions, options, or fields that don’t exist in the library version we actually run; configuration keys nothing reads; or UI toggles and comments promising behavior the code never executes. When a human developer is unsure if an API option exists, they check the documentation. A language model fills the gap with something plausible, and plausible details slip past skimming reviewers. Similarly, when generating UI from mockups, AI builds every visible control whether or not backend logic backs it up.

## Step 3: Write each line as a question with a pass condition

A dimension alone is still too subjective to score—”check authorization” means different things to different engineers. To ensure two reviewers score the same diff identically, we broke each dimension into specific questions paired with concrete pass conditions.

|  |  |  |
| --- | --- | --- |
| **Dimension** | **Question** | **Pass condition** |
| **Resource lifecycle** | How many instances of this client exist while the app runs? | Exactly one per process, or a documented reason for more. |
| **Resource lifecycle** | What closes it on shutdown or restart? | A shutdown hook is explicitly registered. |
| **Resource lifecycle** | What are the pool’s size and idle settings? | Set explicitly, never left to library defaults. |
| **Authorization** | Which query filter limits this to the caller’s own data? | The reviewer can point to the exact line. |
| **Authorization** | Is this permission checked on the server? | Yes; hiding a UI element does not count. |
| **Authorization** | Can the person making the request also approve it? | No, or a documented rule defines who can. |
| **Concurrency** | What happens if this runs twice simultaneously? | The state change is conditional or locked. |
| **Concurrency** | What happens if the client retries after a timeout? | The duplicate request produces no further effect. |
| **Architecture** | Is there already an established way to do this in the codebase? | The existing pattern is used, or the deviation is justified. |
| **Claims** | Does every external API, option, and field exist in our version? | Verified against official docs or types, not memory. |
| **Claims** | Does every visible setting and label map to working code? | Yes, verified for every control on the screen. |

“The reviewer can point to the line” proved to be our single most effective pass condition. It shifts reviews from “this looks fine” to “show me where.” A reviewer who cannot point to the filter restricting a query to the caller’s records hasn’t verified authorization—they have merely assumed it.

> “‘The reviewer can point to the line’ proved to be our single most effective pass condition. It shifts reviews from ‘this looks fine’ to ‘show me where.'”

We score each dimension on a three-level scale:

* **0 (Not checked):** The review ignores the dimension entirely.
* **1 (Asserted):** The review claims the dimension is fine without providing evidence.
* **2 (Verified):** The review points to specific lines of code or identifies a concrete gap.

Closing the gap between 1 and 2 is the entire goal. Weak reviews of AI-generated code are full of 1s (“auth looks good,” “handles errors”). The rubric forces reviewers to deliver 2s.

## Step 4: Calibrate on code you already trust

Before rolling out the rubric on new pull requests, we verified that it recognizes sound engineering—not just defects. A rubric that flags everything trains reviewers to ignore it, so calibration matters as much as the questions themselves. We anchored our rubric with passing examples from our own production systems:

* **Concurrency (Landlordi payment approval):** Approving a payment records a ledger entry for each month paid and advances the unit’s paid-up date. The database update succeeds only if the submission status is still pending. If two people working the same queue approve a payment simultaneously, one succeeds and the other receives a notice that the item was already reviewed—preventing duplicate ledger entries.
* **Authorization (Ocare pharmacy portal):** Seven sensitive operations sit behind explicit [server-side permission checks](https://thenewstack.io/ai-agent-security-lifecycle/): issuing refunds, adjusting stock quantities, editing recorded sales, deleting sales, approving or rejecting prescriptions, executing the daily cash close-out, and viewing the audit log. While the UI hides unauthorized actions, the backend validates permissions on every request and writes every protected action—including before-and-after states—to an immutable audit log.
* **Claims (Ocare payment callbacks):** When the Marz payment provider sends a webhook confirming payment, Ocare accepts the request only if it carries a valid HMAC-SHA256 signature over the timestamp and raw body, and only if the timestamp is under five minutes old. Anything else returns a 401 Unauthorized without mutating state. A naive AI-generated webhook handler looks nearly identical in a diff yet lets anyone forge a paid order.
* **Resource lifecycle (Ocare database layer, post-fix):** Ocare now uses a single shared PrismaClient configured via a driver adapter with a maximum pool of 10 connections, idle connections closing after 60 seconds (keeping one warm), explicit query and pool timeouts, and a startup check that logs an error if a second client is ever instantiated.

We embedded these examples directly into the rubric alongside the questions they answer, showing reviewers what a score of 2 looks like in our own codebase rather than in a textbook.

## Step 5: Turn real diffs into review exercises

A rubric teaches nothing without practice. To build training exercises, we pulled small pull requests from our actual repositories—restoring real historical bugs or planting realistic defects written in the exact style of the surrounding AI code:

* **Resource lifecycle:** A new NestJS module that adds the database service to its own providers array.
* **Authorization:** A leave-approval endpoint verifying that the caller is a department head, without checking whether they manage the target employee’s department.
* **Concurrency:** A payment-approval endpoint that fetches a submission, sets its status to approved, and saves it without verifying it is still pending.
* **Architecture:** A reporting service that opens a standalone database connection instead of injecting the shared client.
* **Claims:** A settings screen featuring a toggle that no backend endpoint reads.

Every exercise set also includes clean diffs with zero defects, pulled from code that passed calibration. Reviewers must learn that “no issues found” is a valid conclusion; without clean baselines, training exercises condition engineers to nitpick and invent phantom bugs during real reviews.

In each timed session, reviewers comment on a batch of diffs just as they would in a real pull request. We grade them across three metrics:

1. **Catch rate:** Percentage of planted defects identified.
2. **Signal:** Ratio of comments identifying real issues to total comments left (thirty style nitpicks and one real bug is low-signal).
3. **False alarms:** Defects falsely reported on clean baseline diffs.

We also grade the comments themselves on the 0–1–2 scale. Writing *“This might have auth issues”* scores a 1. Writing *“Line 42 checks for the department head role but never filters by the employee’s department, allowing any department head to approve any employee’s leave”* scores a 2.

We are still early in this rollout. Because the rubric, calibration anchors, and exercise library all stem from real incidents, we plan to share scored performance data from our initial review cohorts next.

## Step 6: Put the rubric where the work happens

A rubric buried in a wiki never changes engineering habits. Ours lives in three places where code is written and reviewed:

* **In the codebase:** Our fixes leave clear signposts for future contributors. PrismaModule in both backends now includes an explicit comment warning engineers never to list the database service in another module’s providers array, and Ocare goes further by tracking PrismaService instantiation with a module-scoped counter that logs an error on startup if more than one instance is ever created. Because AI assistants scan surrounding files for conventions, self-documenting shared modules teach models the right pattern automatically.
* **In pull requests:** The five dimensions and their core questions live directly inside our pull-request template. Reviewers must answer them explicitly rather than merely skimming the diff, providing level-2 evidence (line numbers or documented gaps) for each.
* **In AI prompts:** Our system prompts feed the rubric’s constraints to AI assistants up front. For our NestJS backends, prompts explicitly instruct models to use the shared Prisma module, scope every query by owner, enforce permissions on the server, guard state transitions conditionally, configure explicit pool limits, and omit dead UI controls. Catching defects in the prompt prevents them from ever reaching code review.

## Pitfalls we are watching for

As we scale this process, we are actively guarding against four failure modes:

* **Box-ticking:** A five-point PR template easily degrades into five “looks good” rubber stamps. Requiring line-level citations and auditing review scores on the 0–1–2 scale prevents hollow sign-offs.
* **Over-flagging:** Pressuring reviewers to always find defects generates noise. Including clean diffs in training exercises and tracking false alarms keeps reviews calibrated.
* **Ignoring human-written code:** Although AI failures inspired this rubric, nothing in it applies exclusively to generated code. Human engineers make the exact same architectural mistakes.
* **Mistaking the rubric for the goal:** The goal isn’t compliance with a checklist; it is cultivating reviewers who look up from the file and ask how a change behaves across the entire system. The rubric is simply scaffolding for that habit.

The post [One engineer just rebuilt code review around his AI outages. Here’s why it matters for reviewers.](https://thenewstack.io/ai-code-review-rubric-2/) appeared first on [The New Stack](https://thenewstack.io).