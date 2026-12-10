![Robot face](https://cdn.thenewstack.io/media/2026/12/31b75ce9-getty-images-zvbv2e79vb0-unsplash-1024x560.jpg)

**Revoking a compromised API key can take an entire fleet of AI agents offline when they share** credentials to access the same MCP server.

[Anthropic on Tuesday introduced support for Workload Authorization Grant (WAG)](https://claude.com/resources/articles/workload-authorization-grant), a proposed OAuth-based standard that allows autonomous agents to authenticate independently.

The mechanism allows administrators to revoke an individual agent’s access following [a security incident](https://thenewstack.io/ai-agents-credential-crisis/) without disrupting other workloads or requiring separate client registrations for each agent.

Engineers from Anthropic, OpenAI, Okta, Defakto, and Ping Identity co-authored the specification, which the Internet Engineering Task Force (IETF) is now considering for adoption as a working group document. The formal call for adoption opened on November 30 and closes on December 21.

## One identity per agent

“Authorization today often assumes a person is behind every request,” Anthropic writes.

> “Authorization today often assumes a person is behind every request.”

The [Enterprise-Managed Authorization extension to MCP, which reached stability in June](https://thenewstack.io/mcp-gets-its-missing-enterprise-authorization-layer/), allows enterprises to manage employees’ access to MCP servers through their identity providers. In November, [Anthropic introduced the ability for Claude to issue identity assertions](https://thenewstack.io/claude-plugin-identity-issuer/) for employees accessing approved workplace plugins.

WAG extends the workload identity federation practices used in Kubernetes, CI/CD pipelines, and cloud infrastructure to autonomous agents.

Once administrators establish trust between the workload identity provider and the authorization server, developers can provision new agents under existing access policies.

Defakto already supports WAG, while Okta is developing support. Identity provider integration could eliminate the need for individual MCP authorization servers to establish separate trust relationships with each agent platform.

Okta’s senior director of identity standards, [Aaron Parecki](https://www.linkedin.com/in/aaronparecki/), another co-author of the specification, supports adoption but acknowledges that the draft needs further work to accommodate deployments in which an enterprise identity provider issues the grants.

> “There are some unsolved parts of this in the current draft, so I look forward to working on that aspect.”

“There are some unsolved parts of this in the current draft, so I look forward to working on that aspect,” Parecki [wrote in a December 3 message to the IETF working group](https://mailarchive.ietf.org/arch/msg/wimse/FVa-43NE7co1MGfzcDSn-e-VOU0/).

## Inside the 45-second grant

[Anthropic states](https://platform.claude.com/docs/en/managed-agents/workload-authorization-grants) that when an agent needs to access an MCP server, the platform generates a signed JSON Web Token (JWT) containing identifiers for the agent, its workspace, and its organization.

The grant expires within 45 seconds of issuance and is exchanged for an access token scoped to the requested MCP server. When access needs to be renewed, the company signs a new grant instead of using a refresh token.

[Implementing WAG](https://platform.claude.com/docs/en/managed-agents/accept-workload-authorization-grants) requires authorization servers to support OAuth JWT bearer grants under RFC 7523 and verify the grant’s signature, issuer, audience, and validity period.

Anthropic warns that checking the issuer alone could give every agent within a customer’s organization access to the same resources. Developers can enforce more granular authorization policies using workspace or agent IDs.

## When token limits hit

Sessions running under the same agent with the same WAG credential share an access token, which inline agents and outcome evaluations also inherit.

Anthropic limits the number of grants it issues per organization each minute but does not disclose the threshold. Once that limit is reached, calls requiring new access tokens fail.

If authentication fails during an MCP server connection, the session emits an `mcp_authentication_failed_error` and the agent continues its turn without that server’s tools. Authentication failures during tool calls appear in the `agent.mcp_tool_result` event with `is_error` set to `true`.

> Developers who need a new token immediately can replace the credential, but WAG does not yet support MCP tunnels.

Anthropic’s retry delay following a rejected grant carries over to new sessions. Developers who need a new token immediately can replace the credential, but WAG does not yet support MCP tunnels.

## What the draft leaves unresolved

The November 2 revision of the [IETF Internet-Draft](https://datatracker.ietf.org/doc/html/draft-carleton-workload-authz-grant-02) leaves proof of possession and mandatory replay protection unresolved, though [Anthropic already instructs](https://platform.claude.com/docs/en/managed-agents/accept-workload-authorization-grants) authorization servers to reject grants with previously accepted JWT identifiers (`jti`).

In a [December 4 message to the IETF working group](https://mailarchive.ietf.org/arch/msg/wimse/LwLPCccmBcoIXvGf5PwPyHVUGk8/), contributor Mikhail Sergeev noted that preventing grant replay does not establish whether an operation was executed more than once, nor does cryptographic proof of possession necessarily identify which runtime initiated a signing operation.

WAG is [available in public beta through Claude Tag and private beta through Claude Managed Agents](https://claude.com/resources/articles/workload-authorization-grant), including hosted and self-hosted deployments. The two products currently use different token formats and require different validation procedures.

The post [Anthropic wants to kill shared API keys — and give AI agents their own identities](https://thenewstack.io/anthropic-agent-identity-wag/) appeared first on [The New Stack](https://thenewstack.io).