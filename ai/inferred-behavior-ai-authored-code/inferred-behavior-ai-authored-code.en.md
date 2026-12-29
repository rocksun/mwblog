![Colorful spheres linked by a web of blue lines on a dark background](https://cdn.thenewstack.io/media/2026/12/8558abf8-inferred-dependencies-boliviainteligente-scaled-e1797866630209-1024x576.jpg)

There are two ways for code to end up in your next commit, but we’re collectively fooling ourselves into thinking there’s only one.

You crack your knuckles, open up Claude Code, Codex, or Cursor, and get to work. Your thoughts become code as you guide the agent (and your agent guides more agents) to deliver the ultimate manifestation of your well-considered plan. The code looks like the product of your guiding touch, but that’s only partly accurate.

## Specified versus inferred behavior

People drive coding agents in different ways. Prompting is probably the most common style, in which you describe what you want and steer the agent through the conversation. Increasingly, people are driving their agents from some form of specification, such as requirements documents, agent instruction files, or tests written ahead of the code. However you drive your coding agent, the code you produce comes from two sources, not just your input.

For this article, a specified behavior is one that has been captured in a way that ensures it will be kept, and ideally proven to be kept.

* Specified behavior has been captured so it will be kept
* Inferred behavior is where the model fills a gap

That means asking for something in a prompt doesn’t make it specified. The agent will follow your instruction in that session, but nothing keeps it there afterward. The next time that part of the system changes or is regenerated, the model has to infer it again. This is true of the overrides you make in conversation, too.

## Ratify, override, or cede

You can ratify an inferred behavior by capturing it as a specification, override it by capturing a different behavior, or cede a behavior by removing its specification and letting the model infer it. Whether you ratify or override a behavior, you are shifting the decision from the model to yourself. The ownership comes from the decision, so it doesn’t matter whether you or the agent came up with it first.

![Diagram: Inferred behavior is decided by the model; specified behavior is decided by you. You can ratify or override inferred behavior, or cede specified behavior.](https://cdn.thenewstack.io/media/2026/12/f2cff568-image-1024x527.png)

When you’re working with a coding agent, you are likely to override a behavior if the inferred solution conflicts with your vision. But most of the time, the inferred behavior is invisible because it tackles parts of the system you haven’t yet considered. This might make inferred behavior a problem to manage, but it’s worth remembering that it’s one of the reasons coding agents are so useful.

## The joys and pains of inferred behavior

If you are deeply focused on solving a particular problem, many tangential decisions don’t fundamentally matter to what you’re building. Filling in the blanks with sensible defaults is one of the accelerations coding agents provide. That means the question is which behavior to leave inferred.

If you leave behavior inferred, regenerating a component or system with a new model might improve it. The new model might provide new inferred behavior that is more secure or more performant. But that also means you are likely to expose users to an unexpected change.

Hyrum’s law states that with a sufficient number of API users, all observable behaviors of your system will be depended on by somebody. That applies here, because coding agents create unpromised behavior in bulk. Users don’t care if the behavior was specified or inferred. If they depend on it and you change it, they will think you’ve broken the system.

In practice, this means that if you were to regenerate your application based on the specifications, the inferred parts might behave differently, potentially making your system unusable for some users.

The larger your user base and the higher the proportion of inferred behavior you have, the more likely you are to receive bug reports and complaints. For many applications, this may be particularly acute in the user interface, where sudden changes will make it frustrating to find familiar options.

Most organizations don’t routinely regenerate their entire application, but as systems are enhanced and maintained, pockets of inferred behavior can be silently updated alongside other changes.

## Managing inferred behavior

You can shrink the inferred surface of the application by ratifying the model’s inferences. You could set up the agent to log significant inferred choices, whether that’s the location of user interface elements, time zone handling, or validation rules. If a user will care about it, it ought to be ratified.

You can review the decision log and make a simple yes/no call to ratify the behaviors future software versions should keep. This is low-effort and high-impact compared to attempting ratification through code review.

## Make ratification stick

A ratification only counts if it’s written down where changes will hit it. Tacit approval leaves behavior inferred and subject to surprise changes later on. The strongest option is a test that pins the behavior, as any change that breaks it will fail. A line in a requirements document or agent instructions is the next best thing, as the agent will read it before making changes, though it may not always follow it. A code comment or decision record is the weakest option, as an agent can read straight past it while it’s busy with something else.

## Let better models propose, not impose

Capturing more behavior doesn’t mean you lose the benefit of better models in the future. Rather than leaving behavior inferred and hoping the next model makes better choices, you can point your coding agent at the specification and ask it to suggest improvements.

For example, if you have tests that specify how login works, you could ask, “Please review the specification and the implementation and suggest changes to the specification that would make the login more secure.” You review the proposed changes to the specification before anything is regenerated.

Each change you accept is captured as a specification immediately, so you get the uplift a newer model might have inferred, without surprising your users. This is still an override, but the model drafts the new behavior, and you make the decision.

## Cede what nobody needs

You might occasionally go the other way and cede behavior you no longer need to specify. Every specification constrains what the agent can change, so specifications you keep out of habit cost you flexibility without protecting anyone.

For example, a test that pins the exact format of an internal log might have mattered when you were debugging a problem, but if nothing depends on it now, removing it lets the model choose freely. Hyrum’s law still applies, so check that nobody depends on the behavior before you cede it, including tools like monitoring dashboards that may parse those logs.

## Who decided that?

So, back to that next commit. Some of it is behavior you specified, and the rest is the model’s sensible defaults. That’s part of the acceleration of coding agents, but the inferred behavior your users depend on needs to be brought into the specification. That way, every decision that matters has an owner, and your system’s behavior will remain stable until you intentionally change it.

The post [Hyrum’s law: When AI coding choices become dependencies](https://thenewstack.io/inferred-behavior-ai-authored-code/) appeared first on [The New Stack](https://thenewstack.io).