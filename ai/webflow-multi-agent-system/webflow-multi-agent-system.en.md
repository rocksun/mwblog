![Intersecting neon orange and teal 3D ribbon waves on a dark purple background illustrating specialized AI agent routing and parallel workflows.](https://cdn.thenewstack.io/media/2026/12/1dfe79c9-allison-saeng-jkwhdrel5yo-unsplash-1024x717.jpg)

When one agent hands work to another, the task can get passed along, and a user decision can get left behind. It’s easy to miss because the receiving agent can follow its brief exactly and produce a result that looks right.

We ran into this in [Source by Webflow](https://webflow.com/source), a platform where marketing teams and AI agents build, manage, and optimize websites together. Source uses Views to show and work with your website’s data: a built-in CMS View lets teams browse and edit site content, and teams can create custom Views, like a campaign dashboard or an approval queue.

![Screenshot of the CMS View in Source.](https://cdn.thenewstack.io/media/2026/12/e60bf2aa-image-1024x671.png)

*Figure 1. The CMS View is built into Source.*

Say you ask Source to create a custom View: “show our assets by page, and keep the View as a draft.” The *Source lead agent*, the one you talk to, *hands the job off to View Builder, a specialized agent.  It calls View Builder as a tool and passes a brief. If the brief says “show assets by page” but drops “keep the View* as a draft*,” View Builder can group every asset correctly and still share the View before you’re ready. The work is right. The outcome isn’t.*

> “When one agent hands work to another, the task can get passed along, and a user decision can get left behind.”

That failure shows what a handoff needs. A specialized agent needs a brief that carries the user’s decisions, a task it can finish with its own tools, and a result we can verify through the same path users take. In this post, we use View Builder to show the [agents-as-tools pattern](https://developers.openai.com/api/docs/guides/agents/orchestration) in practice. We’ll cover how we built the handoff, what broke, and how we decide when another specialized agent is worth adding.

## Starting with one general-purpose Source agent

In the first version of Source, the Source lead agent handled the conversation and built the View. It had to find the data, pick a layout, generate the View, and check that it rendered correctly.

However, as the tool catalog grew, so did the context. So we made the seven View-building tools discoverable on demand, so the Source lead agent could load them when needed in one desktop configuration, which brought the initial context size down from about 28.7k tokens to 5.9k.

Tool discovery changed when and how the Source lead agent loaded the tools. However, once the agent started building a View, it still had to make every decision regarding the build. As the tool catalog grew, model accuracy declined. That pushed us to accelerate [building a specialized agent](https://thenewstack.io/in-2026-ai-is-merging-with-platform-engineering-are-you-ready/) for custom View creation.

## Source’s approach to specialized agents

One of our big bets with Source is [a multi-agent design](https://thenewstack.io/the-next-era-of-ai-from-single-user-to-team-collaboration/). Specialization gives each agent a focused context, so instructions and tools for unrelated jobs do not weigh it down. Specialized agents are also easier to test and evaluate on their own. They can use different models than the main agent, ones better suited to their use case.

In this design, the Source lead agent still owns the conversation. It briefs a specialized agent, which does the work with its own context and tools and returns a result. With a smaller set of tools, the Source lead agent can be more accurate.

A specialized agent can help in four situations:

* **Different permissions or context.** The work needs access the Source lead agent should not have.
* **Parallel work.** Independent investigations can run at the same time.
* **A smaller model.** A cheaper model can handle the job.
* **Independent shipping.** A team needs to ship the agent on its own for many reasons.

Specialized agents also come with a cost. Separate runs add model calls and can add latency. To make that cost worth paying, the Source lead agent must pass along everything the user decided. If it leaves out “exclude archived pages,” the specialized agent will make wrong choices. The View can render without errors and still show information the user did not intend.

> “If the Source lead agent has to keep relaying user decisions during the job, the handoffs can cost more than the separate context saves.”

Before we split work out, we ask two questions. **Can the specialized agent finish the job with the brief and its tools? Can we verify what comes back?** If the Source lead agent has to keep relaying user decisions during the job, the handoffs can cost more than the separate context saves.

## Shipping View Builder

When a user asks Source to “show our assets by page, and keep the View as a draft”,  the Source lead agent clarifies what “by page” means and passes along any previous user context. View Builder inspects the data, picks a layout, builds a draft View, and fixes any issues that validation catches. It ships as an extension, so Webflow can change how the agent builds Views without changing the Source lead agent.

Unfortunately, two things broke when we added View Builder to Source.

* **The Source lead agent kept building Views itself.** View Builder was available to the Source lead agent, but the Source lead agent’s instructions still sometimes tried to build the View itself. Better instructions and guardrails have helped solve this – also ensuring no View-building tools are available to the Source lead agent is important!
* **A failed build could turn into a website page.** If View Builder failed or was interrupted, the Source lead agent sometimes tried to complete the request another way, by building a page on the user’s website as a fallback. The user had asked for a View inside Source, not a website page. Source now blocks that fallback within the same turn. The Source lead agent can now retry View Builder or tell the user what went wrong.

We test the whole flow with evals. Each night we run an eval that sends a request to the Source lead agent in a test workspace seeded with fixture data. The eval follows the handoff to View Builder, checks that the View renders, and clicks the View’s controls to check that they work. We added this because our earlier evals tested the Source lead agent and View Builder separately, and a break in the handoff between them could pass both tests.

We also want to know whether delegation beats one agent with no specialized agents. We run both setups against the same requests and fixtures, with the same model where possible, and compare quality, latency, and cost across repeated runs.

## What the specialized agent needs to know

The Source lead agent delegates through one tool, `call_agent`. Each call names the specialized agent and gives it a brief. The Source lead agent can also share skills from its own run by passing their `skill://` addresses. The specialized agent reads the same skills directly, which keeps the brief small.

The specialized agent starts with its own instructions, tools, skills, the brief, and any skills shared in the call. It has no access to the conversation history. Before its first handoff in a turn, the Source lead agent reads a short platform skill that tells it what to carry forward: the goal, the user’s request and publishing intent, where to find the data, what the Source lead agent has already learned, any constraints or assumptions, and what to report back.

Take the user request “show our assets by page, and keep this View as a draft.” View Builder has to infer what “by page” means. Now give it a more specific brief: “Group assets under every published page that uses them, and flag assets whose page is unknown.” View Builder can check that result in the rendered View. Both calls use the same tools. The brief determines how much View Builder has to infer.

That gap matters more when publishing extensions. Today, View Builder gets its publishing instructions from the brief. If the user asks to keep a View as a draft and the brief drops that decision, View Builder can still publish the extension that contains it, making the View available to others in Source. Enforcing the user’s publishing choice at runtime is ongoing work.

A few rules govern what goes into a call and what happens when work resumes or fails.

* **Keep secrets out of the brief.** The prompt is recorded with the call, so the Source lead agent leaves out API keys and other tokens.
* **Resume by delegation ID.** The specialized agent can pick up where it left off with the context it already gathered. Access is checked again on each call. If the work involves editing an existing draft, the brief must name it. A delegation ID tracks this context.
* **Report partial work.** If a run fails, the specialized agent reports what it left behind and whether to retry. If the View already went live, the Source lead agent skips the rebuild.

![Animated flow diagram showing how a  request moves between user, Source lead agent, and View Builder.](https://cdn.thenewstack.io/media/2026/12/22d6a6f5-image2.gif)

*Figure 2. How a request moves between the user, the Source lead agent, and View Builder.*

The runtime dispatches each call and enforces the specialized [agent’s tool permissions](https://thenewstack.io/webflow-agent-code-review/). If one specialized agent needs help from another, the request goes back through the Source lead agent. Each new specialized agent gets one route through the Source lead agent, and the Source lead agent can choose among the specialized agents installed in that workspace. That matters because extensions are installed per workspace, so the agents available in one workspace may differ from those in another.

## How Source decides what a specialized agent can do

When you install the View Builder extension, Source reads its manifest. That file tells the Source lead agent how to route work to View Builder and what the agent is allowed to do. Each allowed action, such as writing a View draft, is a *capability*. The manifest declares network access separately. The View Builder extension doesn’t request it.

Here’s a shortened excerpt from View Builder’s manifest. The full manifest lists additional capabilities and includes the full tool descriptions.

```

{
  "manifestVersion": 2,
  "packageType": "extension",
  "id": "view-builder",
  "network": { "access": "none" },
  "contributes": {
    "agents": [{
      "id": "view-builder",
      "description": "Creates a new in-app Source View from the project's local files. Not for building the site's pages or routes",
      "delegationNotes": "It cannot see this chat: put the whole brief in the prompt. One call builds one View.",
      "capabilities": [
        "viewDraft.scaffold", "viewDraft.writeFiles", "viewDraft.validate",
        "viewDraft.publishNew", "viewDraft.openExisting", "viewDraft.publishUpdate"
      ],
      "tools": ["read", "list", "glob", "grep", "search_skills"],
      "skills": ["skills/build-source-view"]
    }]
  }
}

```

**Routing.** When a user asks Source to build or edit a View, the Source lead agent uses the description to decide whether to call View Builder. The delegationNotes help it write the brief for that job: where to find the data, whether the View should be read-only or editable, and which View to update. The agent runtime handles how the work runs.

**Permissions.** By the time View Builder gets that call, Source has already established what it can do. At install time, Source asks the user or administrator to approve the extension’s declared capabilities and checks the extension against a pinned digest before granting them. View Builder is allowed to use the read and search tools and scoped permissions to change Views. Its manifest declares no network access. If the manifest, prompt, or main skill changes, Source requires another review before updating the digest and admitting the extension.

**Writes and publishing.** A new View starts as a draft inside an extension in the current project. View Builder can write that draft, while project files such as dependency lockfiles and site routes stay outside its write scope. Source handles publishing the extension, which makes the View available to others using Source. If the project’s trust policy requires approval, Source holds the draft until someone approves it.

## How agents edit the same project in parallel

Two View Builder runs could be editing different drafts and still have to wait for each other. Our harness issues writes one at a time across the whole project, even when the runs were touching different files.

We moved that restriction to the file or draft being changed. Two runs can now edit separate drafts in parallel. If they both need to write to the same file, one waits for the other to finish. Every tool that changes project files has to protect the resource it writes to. Source’s runtime checks that each write tool it exposes to an agent has a rule for reserving the resource it changes. A test catches missing rules when we add new write tools.

![Infographic showing how two View Builder agent instances share a project.](https://cdn.thenewstack.io/media/2026/12/8ff25874-image-1024x627.png)

*Figure 3. How two View Builder agent instances share a project.*

Say two View Builder runs start on separate drafts and later need to edit the same View file. The first run writes its change while the second waits for the file reservation. When the second run gets its turn, it may still be working from a copy it read before the first write. If it replaces the whole file with that older copy, it can erase the first run’s change. The reservation controls who can write and when. The version each run is working from is a separate problem.

We tried requiring a fresh read before every whole-file replacement. That blocked legitimate writes, so we removed the requirement. With a targeted edit, the second run changes only the text it expects to find. Unrelated changes stay in place, and if the expected text has changed, the edit fails. Source can also reject a stale draft when it’s time to publish.

## How we made View Builder faster

Running View Builder on its own gave us a trace of the build. In one slow assets-by-page run, it repeated searches, read the construction guide a few sections at a time, checked component names it already had, and generated a long View file.

> “Before switching to a faster model or adding parallelism, we look at what the agent does in each round and which rounds it could optimize or skip.”

We updated its instructions to read the guide in one pass, limit searches before creating a draft, reuse component information from earlier tool calls, and keep the implementation small. Both runs used the same validation and publishing steps.

| **Same request and project** | **Before** | **After** |
| --- | --- | --- |
| Build time | About 14 min | 5.1 min |
| Model rounds | 48 | 16 |
| Output tokens | 59,670 | 19,284 |

Tracing and evals have been essential as we explore specialized agent designs. They give us a starting point and provide repeatable measurements. Before switching to a faster model or adding parallelism, we look at what the agent does in each round and which rounds it could optimize or skip.

## What’s next

View Builder is now one of several specialized agents in Source, and the questions we started with apply to each. What work can this agent own, what does it need to do that work, and how can we verify the result?

Our nightly evals already cover the full View Builder flow. Scoring the handoff separately will help us find out whether a failure came from routing, a missing user decision in the brief, or the build itself.

Our move from one agent to several specialized agents is not finished, but the pieces are in place. Our testing, tracing, and evals guide each change, and they now give users a faster and more reliable way to drive Source. We expect users to prompt Source with requests that take several agents and span multiple sessions. We also expect users to want to see what changed, decide what goes live, and undo it if needed.

Sign up for the [Source Research Preview](https://webflow.com/source#join) to try Source and help shape what we build next. Follow along with [Source Notes](https://webflow.com/blog/source-notes), our ongoing product update series, or watch us build live on [View Source](https://webflow.com/source/livestreams).

*This article was originally published on December 10, 2026, on [webflow.com](https://webflow.com/blog/multi-agent-system-in-source).*

The post [How Webflow built a multi-agent system in Source](https://thenewstack.io/webflow-multi-agent-system/) appeared first on [The New Stack](https://thenewstack.io).