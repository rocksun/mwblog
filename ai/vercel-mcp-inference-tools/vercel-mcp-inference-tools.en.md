**Developers working in Claude Code, Codex, or other supported coding agents can now invoke AI models** through Vercel’s AI Gateway without configuring a separate API key or switching the model powering their coding session.

On Wednesday, Vercel [introduced four inference tools](https://vercel.com/changelog/vercel-mcp-can-now-run-ai-gateway-models) to its MCP server. The four tools — generate\_ai\_gateway\_text, generate\_ai\_gateway\_image, generate\_ai\_gateway\_decision and generate\_ai\_gateway\_extraction — support text and image generation, decision-making, and structured data extraction, with inference requests authenticated through an existing Vercel MCP connection and billed against the team’s AI Gateway credits.

> …the company has been surprised by how much MCP is being used for applications it had not traditionally considered part of its business.

Vercel CTO [Malte Ubl](https://www.linkedin.com/in/malteubl/) tells *The New Stack* that the opportunity is “primarily not about other LLMs.” He points instead to bringing specialized models into coding workflows and says the company has been surprised by how much MCP is being used for applications it had not traditionally considered part of its business.

Developers could previously give coding agents access to external models through custom integrations. The company now offers that capability through [the protocol many developers already use to connect agents to tools](https://thenewstack.io/why-the-model-context-protocol-won/).

Claude Code, for example, could call an image generation model to create an application’s visual assets and use the decision tool to evaluate the results without requiring a developer to integrate either model’s API.

## Calling models through MCP

According to Vercel’s [technical documentation](https://vercel.com/docs/agent-resources/vercel-mcp/tools/ai-gateway), the text generation tool accepts a conversation and a model ID but does not support tool calling by the invoked model.

The decision tool can evaluate multiple questions about the same input in a single inference request and returns probabilities for boolean questions, selections from predefined options, or scores against an ordered scale. The extraction tool supports typed fields from PDFs, images, and text.

While Ubl did not disclose cost or performance improvement figures, the decision tool supports confidence-based fallback. Vercel bills for both inference requests when an evaluation falls below the specified threshold and triggers a second model.

## Limits, latency, and cost

Text generation calls time out after 100 seconds and have a default output limit of 8,000 tokens, expandable to 32,000, inclusive of reasoning tokens.

> Vercel advises against retrying an unchanged request because the original call may have already incurred the full inference cost.

Vercel advises against retrying an unchanged request because the original call may have already incurred the full inference cost.

## Agents manage AI Gateway

Coding agents gained administrative access to AI Gateway with Vercel’s [November 24 update](https://vercel.com/changelog/agents-can-now-manage-ai-gateway-through-vercel-mcp). Agents with the appropriate team permissions can configure routing policies and manage spending limits down to the individual user level.

Through MCP, teams can also modify [virtual models](https://vercel.com/blog/ai-gateway-virtual-models) to change providers or data retention settings without updating individual coding harness configurations.

## Asynchronous inference through MCP

In a Wednesday [post on X](https://x.com/rauchg/status/2128193805446746423), Vercel CEO [Guillermo Rauch](https://www.linkedin.com/in/rauchg/) points to further applications for the integration, including “getting callbacks on image/video generation, scheduling batch AI inference” once MCP Events are more widely deployed.

> “getting callbacks on image/video generation, scheduling batch AI inference.”

Agents can subscribe to deployment events since the company’s [October 30 MCP update](https://vercel.com/changelog/vercel-mcp-now-supports-mcp-events), with filters at the team, project, and environment levels. The server manages expiring webhook subscriptions and delivers signed event payloads.

Wednesday’s release does not extend that mechanism to inference completion callbacks or batch scheduling.

[Claude Code
Step-by-Step guide to becoming a Claude Code expert in 2026

Introduction
Ways to use Claude
Understand the Basics
Using Claude Code
Claude Workflow
Usage Best Practices
CLAUDE.md
Skills
Hooks
Manage Context](https://roadmap.sh/claude-code?utm_source=the+new+stack&utm_medium=referral&utm_campaign=roadmap-card&utm_content=vercel-mcp-inference-tools)

[YOUTUBE.COM/THENEWSTACK

Tech moves fast, don't miss an episode. Subscribe to our YouTube
channel to stream all our podcasts, interviews, demos, and more.

SUBSCRIBE](https://youtube.com/thenewstack?sub_confirmation=1)

Group
Created with Sketch.

[![](https://thenewstack.io/wp-content/uploads/2026/06/c176528b-cropped-54a705ce-amandacaswellheadshot_4-600x600.jpeg)

Amanda Caswell is an AI journalist, certified prompt engineer, and technology commentator whose work and expertise have been featured on Fox News and CBS News. She covers artificial intelligence, developer tools, foundation models, and emerging technologies, with a particular focus...

Read more from Amanda Caswell](https://thenewstack.io/author/amanda-caswell/)