![](https://cdn.thenewstack.io/media/2026/12/dcedc552-img_0795-edit-1024x608.jpg)

With the advent of agents, people are increasingly creating skills and using agent memory to teach their agents how they work. But much of what one employee teaches an agent never reaches coworkers. The next time somebody runs into the same problem, they get to teach their own agent the same lesson.

To make it easier to capture and share what people teach their agents, [ServiceNow](https://www.servicenow.com) is [launching](https://www.servicenow.com/workflow/news/announcing-craft-sharing-protocol-csp.html) the open source [Craft Sharing Protocol](https://github.com/craftsharingprotocol) (CSP) on Wednesday, with backing from 29 launch partners, including the likes of Accenture, ClickHouse, Google Cloud, Replit, Scality, and Writer.

The idea for [CSP](https://craftsharingprotocol.org) came out of ServiceNow’s [forward-deployed engineering group](https://thenewstack.io/why-the-forward-deployed-engineer-is-techs-hottest-job/) and its research team, both led by [Miku Jha](https://www.linkedin.com/in/mikujha/), the company’s group vice president of applied AI research and forward-deployed engineering. Previously, Jha was the global director of applied AI and innovation at Google Cloud, where she launched the [Agent2Agent protocol](https://thenewstack.io/googles-agent2agent-protocol-helps-ai-agents-talk-to-each-other/) in 2025.

In an exclusive interview with The New Stack, Jha describes the problem that got the team started. “How do you tap into the knowledge that, for any given enterprise, lives in the minds of their best people?”

## Why knowledge bases go stale

Working with the forward-deployed engineers, the team realized that even an agent handling something as basic as a password reset typically relies on a company’s [knowledge base](https://thenewstack.io/agentic-knowledge-base-patterns/). Those articles, Jha says, are almost by definition stale.

“Nobody wants the friction of updating a knowledge article because I’m trying to get some stuff done,” she says. When a bank branch goes down, for example, the engineers are working on getting it back online. What they learned in the process seldom gets written down.

“If we can remove all the burden of capturing this human know-how, the [tacit knowledge](https://thenewstack.io/invisible-data-ai-agents/), and give it so that in a structured way, the next person or the next agent can benefit from it, but also build on top of it, that is going to be the enterprise’s most unique differentiator in how it works,” Jha says.

## How a craft gets captured

At the core of CSP is essentially a shared memory for agents inside an organization, but the tooling around it is what makes it interesting.

Part of the release is a plugin for Anthropic’s Claude Code that watches for moments when a user teaches the agent something. It then asks if they want to capture that lesson as a “craft” or update an existing one. Each craft always describes the fix, the reason behind it, and the situations where it makes sense to use it. If there is already an [Agent Skill](https://thenewstack.io/agent-skills-anthropics-next-bid-to-define-ai-standards/) for the job, that, too, can go inside the craft.

In a demo for *The New Stack*, a U.S. marketer taught Claude two rules for emailing enterprise buyers in the U.K., and CSP immediately offered to save them as a craft. Then, three months later, a U.K. colleague working on a different campaign in ChatGPT saw that craft pop up automatically but he wanted the agent to pay special attention to data sensitivity in the U.K., and CSP automatically offered to fold that into the craft.

## Who signs off on crafts

The lesson is then written to a Markdown file (because everything today is a Markdown file). Every version of a craft gets its own fingerprint. And a craft doesn’t get created, shared, imported, or changed unless a specific person signs off on it.

When a craft is used in someone else’s session, they can see who signed off on it and what that person was trying to do. “When was it useful, when did it actually come to be, and who signed it?” Jha says.

The crafts live in a repository of the organization’s choice. That could be GitHub or an S3 bucket, for example.

Before a craft gets shared, the company says, CSP can scrub it of people’s names, login credentials, and anything else that’s private. There’s no need for a central registry for crafts either.

ServiceNow has been working on this spec for a while now and is putting version 0.19 on GitHub. Besides the Claude Code plugin, the release also includes a command-line tool and a reference store that keeps crafts in a GitHub repo.

Jha says ServiceNow also plans to work more closely with Google on tying CSP to Google’s [Open Knowledge Format](https://cloud.google.com/blog/products/data-analytics/how-the-open-knowledge-format-can-improve-data-sharing), a spec for packaging knowledge into portable bundles for agents, and to the context-management protocols Google is building.

She sees it as a flywheel where Crafts feed into context management, and context management feeds new crafts.

## What happens when the crafts start piling up?

ServiceNow’s own forward-deployed engineers have already created about 195 Crafts, Jha says.

One question that remains open is what happens when Crafts start accumulating. And what happens when several engineers share slightly different ways of solving the same problem? Or when a fix that worked six months ago keeps popping up, even though nobody uses it anymore?

Whoever runs a craft store can pull a craft once it turns out to be wrong or outdated, Jha says. But the harder part may be figuring out which ones to retire.

Jha says she could imagine a dashboard that shows which crafts people actually use and a model could also flag that somebody has already contributed much the same fix. How much of that belongs in the protocol and how much of that each company will want to handle itself is still an open question.

That’s also one reason to keep a human in the loop. Give an agent the goal of creating more crafts, Jha says, and “it will generate every random thing as a craft.”

One thing Jha says the team hasn’t given much thought to yet is what to do when something doesn’t work. So far, the focus has been on capturing the fix once somebody figures it out. But what happens when an engineer tries a patch and discovers it doesn’t solve the problem? For a company like ServiceNow with offices in 124 countries, Jha says, that could be worth sharing, too. “Otherwise, everybody has to figure it out on their own.”

The post [ServiceNow launches an open protocol for sharing AI agent lessons](https://thenewstack.io/servicenow-craft-sharing-protocol/) appeared first on [The New Stack](https://thenewstack.io).