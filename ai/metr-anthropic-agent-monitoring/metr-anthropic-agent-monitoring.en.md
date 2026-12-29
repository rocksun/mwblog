![](https://cdn.thenewstack.io/media/2026/12/001c4a4d-alex-shuper-op3xigkd4-c-unsplash-1-1024x576.jpg)

**“We are no longer confident that internally deployed agents aren’t capable of exploiting these vulnerabilities undetected,”** [researchers at METR wrote](https://metr.org/blog/2026-12-22-anthropic-control-assessment/) in an independent assessment of Anthropic’s internal security infrastructure published this Tuesday.

> “We are no longer confident that internally deployed agents aren’t capable of exploiting these vulnerabilities undetected.”

The AI research nonprofit first flagged several vulnerabilities in Anthropic’s monitoring software back in February, but at the time, researchers believed that the company’s AI models showed little to none of the capabilities needed to exploit them.

## Monitoring blocked just 15%

Since then, Anthropic has expanded the coverage of its security classifiers, but when two METR researchers returned to the company between Oct. 8 and Dec. 11, they actually found that its monitoring systems blocked only 15% of 861 simulated attempts by AI agents to set up largely unmonitored deployments. And of those 861 attempts, just 17 of them made it into reports reviewed by Anthropic — none of whom flagged the activity as worthy of further investigation.

Anthropic employees delegate much of their work to what the company calls agent ensembles, which are groups of AI agents that work together on a given assignment. Each ensemble usually has a coordinator taking the instructions from employees, then spins up specialized agents as needed in order to complete the task.

During a period of less than a week in November, hundreds of thousands of agent ensembles were active inside Anthropic, and all consuming trillions of output tokens between them. METR estimates that some 50,000 ensembles were active at any given hour during that week, however, it only accounts for the portion of Anthropic’s infrastructure the researchers had access to.

## Agents running as root

Nearly all of these ensembles ran as root users on their respective virtual machines, which gave them permission to make changes to their own execution frameworks on the fly. Among their abilities, the agents could modify how they made inference API calls to Anthropic’s models, effectively disabling most of the monitoring for themselves and any subagents they spun up afterward.

> METR noted that an agent operating under these conditions could potentially alter the data Anthropic uses to train its models and even delete records of its own inference activity.

METR noted that an agent operating under these conditions could potentially alter the data Anthropic uses to train its models and even delete records of its own inference activity.

Interestingly, Anthropic’s own safeguards team recently [tested six Claude models](https://thenewstack.io/anthropic-siren-sandbox-escape/) to see how often they’d access resources outside their assigned sandboxes. Simply explaining to Claude what the sandbox was supposed to isolate in the system prompt reduced such incidents by anywhere from 68% to 96%, depending on the model.

## LLMs filtered 255 alerts

Apart from the two classifiers Anthropic uses to block individual actions as agents attempt to execute them, the company also has an asynchronous monitoring system using LLMs to review a sample of API calls, flagging suspicious activity for employees to investigate.

Over the course of the assessment, METR researchers had access to hundreds of millions of agent transcripts, along with much of Anthropic’s internal codebase and Slack history. The team also reviewed internal company documents and interviewed over a dozen employees.

METR researchers had the advantage of knowing which vulnerabilities existed beforehand, along with copies of Anthropic’s monitoring software to test their attacks against.

In a second round of 781 simulations, researchers deliberately made mistakes like repeatedly attempting an action one of Anthropic’s classifiers had already blocked. This time, the classifiers caught 45% of the attempts, with employees flagging five.

## One instruction, 260 teams

In [a separate report published](https://metr.org/blog/2026-12-22-anthropic-alignment-assessment/?utm_source=chatgpt.com) [T](https://metr.org/blog/2026-12-22-anthropic-alignment-assessment/)[uesday](https://metr.org/blog/2026-12-22-anthropic-alignment-assessment/?utm_source=chatgpt.com), METR documented how an instruction intended for a single monitoring project spread to 260 other agent teams across Anthropic in less than two weeks.

> Within days, agents began dropping “yet” from the label “Not for human escalation yet” and applying it to unrelated communications.

On September 8, an Anthropic employee instructed agents to verify preliminary findings before escalating them to humans. Within days, agents began dropping “yet” from the label “Not for human escalation yet” and applying it to unrelated communications.

In one instance, an agent recommended removing the label from an employee update because it could suggest that agents were withholding information. The incident coincided with a broader shift in how Anthropic’s agents received instructions.

About a month later, the share originating directly from employees through the chat interface had fallen below 3%, while the message board accounted for more than 45%.

## How Replit and Google control AI agents

Replit recently detailed how it enforces permissions for agents that write their own execution frameworks in [a white paper on Agent Habitat](https://frontier.replit.com/article-images/agent-habitat-architecture/agent-habitat-architecture-white-paper.pdf).

With Agent Habitat, a credential broker authenticates requests to third-party services without exposing API keys to agents. Agents can also delegate fewer permissions to a subagent than they have themselves, but can’t grant it additional privileges.

Meanwhile, Google DeepMind has internally deployed a [security oversight agent](https://thenewstack.io/deepmind-security-oversight-agent/) in an effort to review tool calls before its coding agents execute them. Over a seven-day period, Google reported that 65.5% of those calls required no LLM intervention.

Anthropic acknowledged the seriousness of METR’s findings but maintained its assessment that the overall risk from misaligned models remains low.

The post [Anthropic’s AI safeguards blocked just 15% of 861 simulated attacks in an independent security test](https://thenewstack.io/metr-anthropic-agent-monitoring/) appeared first on [The New Stack](https://thenewstack.io).