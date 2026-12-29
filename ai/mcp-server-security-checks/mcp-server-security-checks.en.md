![Abstract blue dotted waves on a dark background](https://cdn.thenewstack.io/media/2026/12/32c3c6dd-jonakoh-abstract-wave-1024x576.jpg)

At one of our customers, getting a single read-only [Model Context Protocol (MCP) server](https://www.cloudbolt.io/videos/mcp-support-for-cloudbolt-cmp/?utm_source=thenewstack&utm_medium=img&utm_campaign=agent-governance&utm_content=mcp-video) through security review took about six months. The server could only read data, not change anything, and it still took that long.

Before an agent touches infrastructure, a security team needs to know whose identity it uses, what it can reach, who approves changes and where the record ends up. Those questions are getting harder to answer now that every major cloud provider ships an MCP server of its own.

## **How the major clouds attribute agent actions**

In the past year, each major provider shipped an MCP server that lets agents work directly against its APIs. Google [launched managed MCP servers](https://cloud.google.com/blog/products/ai-machine-learning/announcing-official-mcp-support-for-google-services?hl=en) in December 2025, AWS made the [AWS MCP Server generally available](https://aws.amazon.com/blogs/aws/the-aws-mcp-server-is-now-generally-available/) in May 2026, and Microsoft made the [Azure DevOps remote MCP Server generally available](https://learn.microsoft.com/en-us/azure/devops/release-notes/2026/sprint-278-update) in August. Each one records agent activity in its own way.

The AWS MCP Server runs on the caller’s IAM credentials and records API calls in CloudTrail. AWS also adds two IAM context keys, aws:ViaAWSMCPService and aws:CalledViaAWSMCP, so [policies can treat calls that came through the MCP server](https://aws.amazon.com/blogs/security/understanding-iam-for-managed-aws-mcp-servers) differently from direct ones. That marker covers the request that came in through MCP. If the agent invokes a Lambda function and the function deletes an object under its own execution role, the delete carries the function’s identity, as [one analysis](https://dev.to/piiiico/aws-marked-the-agent-traffic-one-lambda-hop-later-the-mark-is-gone-2hp8) walked through.

Google’s servers follow the MCP authorization spec. [Agents authenticate](https://docs.cloud.google.com/mcp/overview) with a user’s Google credentials or with an identity created for the AI application; access is controlled through IAM, including an MCP Tool User role, and activity shows up in Cloud Audit Logs under whichever identity the agent used.

The Azure DevOps remote MCP Server [signs people in through Microsoft Entra ID](https://learn.microsoft.com/en-us/azure/devops/mcp-server/remote-mcp-server), so actions run under the person’s account. Read-only mode and toolset limits are set in each client’s configuration, and Microsoft lists agent-specific identity as coming soon.

Each approach fits its own platform. In a hybrid environment, though, one agent session can touch several of these clouds plus VMware or OpenShift on-premises, and each log records a different identity in a different place. Answering who asked for a change means stitching those records together after the fact.

## An ops agent and the controls it needed

The customer behind that review started with a simpler goal. Their operations group was answering the same questions from people across the company, about 10 to 13 questions a week, and they wanted an internal agent to take those off their plate. To build it, they needed a way for the agent to connect to their infrastructure safely, with controls over what it could do. In CloudBolt’s [cloud management platform (CMP),](https://www.cloudbolt.io/cloudbolt-cmp/?utm_source=thenewstack&utm_medium=img&utm_campaign=agent-governance&utm_content=cmp-page) that meant an [MCP server](https://www.cloudbolt.io/videos/mcp-support-for-cloudbolt-cmp/?utm_source=thenewstack&utm_medium=img&utm_campaign=agent-governance&utm_content=mcp-video) the agent could reach, with OAuth so it acted as whichever person was using it. Today the agent handles hundreds of sessions a month.

The first goal was access. Most people in a big company will never learn a cloud management platform inside and out, and they shouldn’t need to. They already spend their day in Claude, ChatGPT or Copilot, so the platform should be reachable from there.

After access came control. When an agent can provision, resize or tear down infrastructure, it needs the same identity, limits, approvals and records you’d expect from a person doing that work. A resize is the same change to your infrastructure whether a person asked for it or an agent did, so it should go through the same rules.

## **How CMP answers the security team’s questions**

### **Whose identity the agent uses**

![An agent conversation and configuration form in a CloudBolt CMP demo.](https://cdn.thenewstack.io/media/2026/12/4dead6e0-image.png)

In CMP, an agent connects to the MCP server through OAuth and signs in as the user running it, through the same single sign-on as any other app. It picks up that user’s groups, environments, permissions and limits. The credentials for your clouds and hypervisors stay inside CMP, so the agent never holds them. When I hand a task to an agent, I’m the one who decided it should happen, so the record points at me. Disable me in the identity provider and every agent session I opened stops working.

### **What it can reach**

![An agent conversation and configuration form in a CloudBolt CMP demo.](https://cdn.thenewstack.io/media/2026/12/4dead6e0-image-1.png)

The agent doesn’t call cloud APIs directly. It directly orders from the same governed catalog as the portal, so it only sees the blueprints an administrator published for its user’s group, across VMware, AWS, Azure and OpenShift. In a [recent demo](https://www.cloudbolt.io/videos/cloudbolt-mcp-demo-self-service-provisioning-through-ai-with-cloudbolt-mcp/?utm_source=thenewstack&utm_medium=img&utm_campaign=agent-governance&utm_content=demo-video), policy filled in the network, security and cost settings, and the user picked only the operating system, the instance size and a lifetime between one and 14 days. CMP checks each action against the user’s permissions and policies when it runs, so the result doesn’t depend on how the prompt was worded or which model sent it. A clever prompt can’t talk its way into a VPC the user doesn’t have access to. To test this yourself, ask an agent for something outside its user’s group. The request should be denied and logged.

## **Where a person steps in**

Each CMP action has its own AI setting. An administrator can open routine actions like restart, snapshot and resize to agents, and keep deleting a server in the portal only, where it never shows up for an agent at all. Approvals, budgets and quotas apply to agent requests too. In the same demo, a $60-a-month order went to ServiceNow, where a workflow auto-approves anything under $25 and routes the rest to a person. The agent’s request waited for approval like any other request.

## **Tracing a session back to a person**

CMP groups agent activity by session. The agent dashboard shows each session, the user it acted for, every MCP tool it called and every order it placed. Agent requests go into the same order history and job records as portal requests, and when a new resource is built, CMP writes it back to the configuration management database (CMDB) against the original request.

I test my own work this way. My agent pushes changes to my CMP dev instance, deploys the blueprints, pulls the logs when something fails and fixes the problem before I get involved. Afterward, one session shows every step it took on my behalf.

![CloudBolt CMP agent activity dashboard listing sessions in a table.](https://cdn.thenewstack.io/media/2026/12/4dead6e0-image-3.png)

![CloudBolt CMP agent activity detail showing a session timeline and events.](https://cdn.thenewstack.io/media/2026/12/4dead6e0-image-2.png)

That covers work that goes through CMP. Work an agent does directly through the AWS, Google or Microsoft MCP servers still lands in each provider’s own logs, and CloudBolt is building CMP to bring that work under the same identity and record.

## **Try it in CloudBolt CMP**

You can start with [CloudBolt CMP for free](https://www.cloudbolt.io/cmp-free/?utm_source=thenewstack&utm_medium=img&utm_campaign=agent-governance&utm_content=cmp-free), MCP server included, and scale when you’re ready. Connect the agent you already use, then run it through the questions above. If you’d like to walk through it with your own environment in mind, [book a demo](https://www.cloudbolt.io/demo/?utm_source=thenewstack&utm_medium=img&utm_campaign=agent-governance&utm_content=book-demo) with the CloudBolt team.

The post [Every major cloud now has an MCP server, and each one logs agent actions differently](https://thenewstack.io/mcp-server-security-checks/) appeared first on [The New Stack](https://thenewstack.io).