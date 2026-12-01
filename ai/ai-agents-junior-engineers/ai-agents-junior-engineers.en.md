![Abstract red geometric wireframe structure floating in a dark void, illustrating AI coding verification.](https://cdn.thenewstack.io/media/2026/12/6dcc238f-aakash-dhage-gxxn-6gq628-unsplash-1024x576.jpg)

**I’ve been on the same team for a year.** In that time, we’ve hired steadily and never once brought on a junior engineer.

AI agents now handle the small tasks that used to turn a junior into a senior, so we redesigned task allocation and onboarding around that shift — leaning on a verification harness instead of mentorship.

Then I ran a small experiment to measure whether that harness actually builds judgment, and the results surprised me.

## The rung that isn’t there anymore

Nobody on my team decided to [stop hiring juniors](https://thenewstack.io/ai-junior-developer-hiring/). It just stopped happening.

Every requisition we opened this year required someone who could land on day one, read an agent’s output, and know when it’s lying. That is at least a mid-level skill. The uncomfortable part isn’t the hiring, though; it’s the training.

I learned to smell bad code by writing a lot of it and having someone point out the flaws: fixing off-by-one errors, writing boilerplate, reviewing small pull requests (PRs). That work was boring, and it was the apprenticeship.

> “The real question isn’t how we mentor juniors anymore. It is where judgment comes from once the work that used to build it disappears.”

Agents do it now, which means the real question isn’t how we mentor juniors anymore. It is where judgment comes from once the work that used to build it disappears.

## How we reallocated the work

Task allocation is where the shift shows up first. The old model was a ladder: juniors took the small, safe, boring tasks, while seniors handled design and review. Agents ate the bottom rung whole. Boilerplate, first-draft functions, obvious bug fixes, and first-pass reviews now go to an agent before a human ever enters the loop.

So we reallocated our engineers upward. People on my team now spend their time writing specifications, deciding what the software should do, and judging what the agent returns. The remaining human work is almost entirely judgment-based—precisely the skill a junior hasn’t built yet. We didn’t design this allocation on a whiteboard; the tools pulled it into shape, and we only noticed afterward that [the entry-level lane](https://thenewstack.io/huang-ai-agents-engineers/) had quietly closed behind us.

## Onboarding without the gentle slope

Onboarding changed to match. A new hire used to ramp up on safe tasks, building a feel for the codebase one small PR at a time, with a senior engineer reading over their shoulder. That gentle slope is gone because there is no pile of boilerplate left to climb—the agent already wrote it. Onboarding now drops new hires straight into the deep end, reviewing and steering agent output in their first week, because that is the job we need done.

> “Our onboarding has quietly become a filter that assumes the very judgment it used to create.”

We redesigned onboarding around that reality rather than pretending otherwise. The first few days walk a new hire through reading a spec critically, spotting where an agent quietly guessed, and rejecting a plausible-looking diff—all on real tickets instead of toy exercises. It works well for someone who has already been burned a few times elsewhere, and it would be brutal for a true beginner. That is part of why beginners don’t get hired. Our onboarding has quietly become a filter that assumes the very judgment it used to create.

## Mentorship, minus the feedback loop

Mentorship is the piece I’m least happy about. The old mentorship loop was tight: a junior wrote code, a senior reviewed it, and the feedback landed on work the junior actually owned. That loop is [how engineering taste transfers](https://thenewstack.io/future-ai-driven-devsecops/).

When the agent writes the code, that loop thins out.

The agent quietly becomes the de facto mentor—the entity a newer engineer picks up patterns from—and it is a confident mentor that never once admits, “I’m guessing here.” Outsourcing mentorship to a tool worries me. The only mentorship move I’ve found that still works is low-tech: sit with someone and read an agent’s output out loud together, asking what the tool decided that nobody asked it to decide. It’s slow, it doesn’t scale, and I don’t have a better answer yet.

## We didn’t stand up a junior mentorship program

Faced with this gap, we didn’t stand up a junior mentorship program. The one concrete change we made relied on machinery, not people. Agents write code, and a second agent checks that code against a written spec we treat as the source of truth. If the code and the spec disagree, the check agent flags the discrepancy and blocks the merge. Earlier in the loop, the coding agent runs its own work in a throwaway environment and fixes whatever breaks, so by the time code reaches the spec check, the easy failures are gone, and the output looks clean.

This harness bought us a lot. It catches real drift between the spec and the code, blocks merges a tired human would have waved through, and helps us ship in weeks what used to take months. If you [let agents write most](https://thenewstack.io/anthropic-claude-code-verification/) of your code, a system like this stops being optional and becomes the baseline. However, it also rests on a bet worth stating out loud: that machinery can stand in for the judgment we used to grow slowly in people on small tasks.

I rebuilt a miniature version of our harness using three isolated agents and fed it the kind of request that routinely lands in a team chat:

“We need to dedupe our customer records by email before the nightly export.”

One agent wrote a spec from that single line. A second agent implemented the spec. A third checked the code against the spec, just like our production gate does. I kept a private criteria list of what I actually wanted: match emails case-insensitively, and when two records collide, keep the most recently updated one. I never shared that with the agents. I wanted to measure how they handled the gap between the one line I typed and the intent in my head.

## I was wrong about how it failed

I expected a vague one-liner to make the agent build something obviously, visibly broken—the way a confused junior might.

That isn’t what happened.

The spec came back clean and professional. It nailed both requirements I had silently wanted. However, it also made a pile of unrequested product decisions and stated every one with total authority: blank emails pass through as distinct, ties keep the first record, output stays in first-seen order, and mixed timestamp types are “out of scope.” Every one of those is a real product call, not an implementation detail. Whether two records without an email belong to the same customer is a question for the data owner, and the agent answered it in half a second with the same confident tone it used for my core requirements. A tired reviewer reads that spec and nods. It looks like competence.

The coding agent implemented the spec faithfully. The check agent compared the code to the spec, even noticed an ordering ambiguity, wrote, “I flag it so a human can confirm,” and then passed the build anyway:

```


VERDICT: PASS (code matches spec, merge allowed)


```

Green. Then I ran the merged function on data containing both a `datetime` object and an ISO string in the same email group—the exact kind of messy input real pipelines produce daily:

```



Case 2 (same email, mixed timestamp types) CRASHED: TypeError - '>' not supported between instances of 'str' and 'datetime.datetime'



```

The gate passed code that crashes on ordinary input. It didn’t fail because the code broke the spec; it failed because the spec—written by an agent from my careless one-liner—had quietly ruled the crash out of scope, and the gate’s only job is to verify code against the spec.

> “Nobody wrote that bug. The brief’s silence did.”

Nobody wrote that bug. The brief’s silence did.

## The gate answers the wrong question

Here is the architecture of the problem:

```



What I wanted (never written down)
        │
        ▼  [ The gap no gate checks ]
One-line brief: "dedupe customers by email"
        │
        ▼
[ Spec agent ] ──► Invents missing requirements
        │
        ▼
[ Code agent ] ──► Implements the spec
        │
        ▼
[ Check agent ] ──► Verifies code vs. spec only
        │
        ▼
Merge allowed



```

The check agent sits at the bottom, comparing code to spec, which is a useful verification step. Look at the top, though. Nothing checks the gap between what I wanted and the spec the agent invented. We treat the spec as our source of truth, yet that source of truth is just an agent’s guess at my intent. A green build means the code is faithful to that guess. It says nothing about whether the guess was right.

The gate is honest. It just answers a much smaller question than we think it does.

## It wasn’t a fluke!

One run proves nothing, so I handed the exact same one-liner to five separate agents and counted how many unstated decisions each invented:

**Unstated decisions invented per run (same one-line brief)**

* **Run 1:** 7
* **Run 2:** 9
* **Run 3:** 7
* **Run 4:** 9
* **Run 5:** 8

Every run invented between seven and nine requirements I never wrote—a median of eight—from a brief that specified a single goal. They all converged on the same sensible core, showing the agents aren’t careless. Yet on the single decision that causes a crash—mixed timestamps—they split. One of the five normalized the types so the comparison couldn’t throw an error; the other four waved it away or ignored it. The agent that got it right didn’t do so because anyone asked; it simply imagined a messier world than the others did. That imagination is the entire difference between a safe export and a 2 a.m. page. Same brief, four out of five primed to crash, and the gate would pass all five.

Luck decides which version you ship, operating in the space you didn’t think to fill.

## The fixes that don’t … fix it

The obvious move is to throw a second reviewer agent at the problem, which we partly do. It helps at the margins. However, an agent reviewing another agent’s work tends to share its blind spots, giving you more confidence rather than more coverage. Stacking models doesn’t close a gap that sits above all of them.

“Use a smarter model” is worse advice than it sounds, too. Research on ambiguous requirements shows this effect is strongest in the most capable models, because stronger models commit more readily to a confident, single answer rather than stopping to ask a clarifying question. Capability makes the silent guess more convincing, not less likely—the exact opposite of what you need when filling judgment gaps.

## Is the harness actually working?

Ask whether the harness works and you get two honest answers. At the job it was built for, it works well: it catches real drift between spec and code, blocks merges that would slip past a tired reviewer, and earns its keep every week. If you asked me to turn it off, I’d refuse.

As a replacement for human judgment, it fails, and it was never going to succeed. It certifies that code conforms to a spec, and the spec is exactly where judgment went missing. A green result tells you nothing about whether the spec was right. Whether the harness works depends entirely on what you ask of it: catch drift, yes; make a green merge safe to trust, no.

That gap is the whole story.

## What’s missing

What catches this isn’t a tool. It is the reflex to look at a clean spec and ask what it decided on your behalf, to notice that “out of scope” is doing heavy lifting, and to anticipate—before you ever type the one-liner—that mixed timestamps are coming because you’ve been burned by them before.

> “The gate can tell you the code matches the spec. It can’t tell you the spec was worth matching.”

That reflex is exactly what entry-level work used to build. Fix enough small bugs, and you learn where they hide. Agents do that work now, and they do it well enough that the gate stays green. Consequently, the signal a junior engineer used to learn from—something breaking right in front of them—never fires. My only safeguard is this: never trust an agent’s output, and read its spec harder than its code, because the spec is where it did its guessing.

The gate can tell you the code matches the spec. It can’t tell you the spec was worth matching. That remains a human’s job—and it’s the one we stopped hiring for.

The post [My team kept hiring for a year. We didn’t hire a single junior engineer.](https://thenewstack.io/ai-agents-junior-engineers/) appeared first on [The New Stack](https://thenewstack.io).