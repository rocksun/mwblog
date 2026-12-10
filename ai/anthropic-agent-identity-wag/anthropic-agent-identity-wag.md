<!--
title: Anthropic想要消灭共享API密钥
cover: https://cdn.thenewstack.io/media/2026/12/31b75ce9-getty-images-zvbv2e79vb0-unsplash-1024x560.jpg
summary: Anthropic联合多方推出了工作负载授权许可（WAG）标准，旨在让自主AI智能体能够独立进行身份验证，从而取代传统的共享API密钥，实现更精细的安全管控和更快速的风险隔离。
-->

Anthropic联合多方推出了工作负载授权许可（WAG）标准，旨在让自主AI智能体能够独立进行身份验证，从而取代传统的共享API密钥，实现更精细的安全管控和更快速的风险隔离。

> 译自：[Anthropic wants to kill shared API keys](https://thenewstack.io/anthropic-agent-identity-wag/)
> 
> 作者：Amanda Caswell

**当一个由AI智能体组成的集群共享凭证来访问同一个MCP服务器时，撤销一个被泄露的API密钥可能会导致整个集群离线。**

[Anthropic于周二宣布支持工作负载授权许可（WAG）](https://claude.com/resources/articles/workload-authorization-grant)，这是一个提议中的基于OAuth的标准，允许自主智能体进行独立身份验证。

该机制允许管理员在发生[安全事件](https://thenewstack.io/ai-agents-credential-crisis/)后撤销单个智能体的访问权限，而不会中断其他工作负载，也不需要为每个智能体单独进行客户端注册。

来自Anthropic、OpenAI、Okta、Defakto和Ping Identity的工程师共同撰写了这一规范，互联网工程任务组（IETF）目前正在考虑将其作为工作组文档进行采纳。正式采纳呼吁于11月30日开启，并于12月21日关闭。

## 每个智能体拥有一个身份

Anthropic写道：“如今的授权通常假设每个请求背后都有一个人。”

> “如今的授权通常假设每个请求背后都有一个人。”

MCP的企业级托管授权扩展在6月份达到了稳定状态，它[允许企业通过其身份提供商来管理员工对MCP服务器的访问](https://thenewstack.io/mcp-gets-its-missing-enterprise-authorization-layer/)。11月，[Anthropic为Claude引入了为访问获批工作场所插件的员工发布身份断言的能力](https://thenewstack.io/claude-plugin-identity-issuer/)。

WAG将Kubernetes、CI/CD管道和云基础设施中使用的 workload identity federation（工作负载身份联盟）实践扩展到了自主智能体。

一旦管理员在工作负载身份提供商和授权 server 之间建立信任，开发人员就可以在现有的访问策略下配置新的智能体。

Defakto已经支持WAG，而Okta正在开发支持。身份提供商集成可以消除各个MCP授权服务器与每个智能体平台建立单独信任关系的需要。

Okta的身份标准高级总监、该规范的另一位共同作者[Aaron Parecki](https://www.linkedin.com/in/aaronparecki/)支持这一采纳，但他承认该草案还需要进一步工作，以适应企业身份提供商发布授权的部署。

> “当前草案中还有一些未解决的部分，所以我期待着致力于这方面的改进。”

Parecki[在12月3日给IETF工作组的一条消息中写道](https://mailarchive.ietf.org/arch/msg/wimse/FVa-43NE7co1MGfzcDSn-e-VOU0/)：“当前草案中还有一些未解决的部分，所以我期待着致力于这方面的改进。”

## 45秒授权详解

[Anthropic表示](https://platform.claude.com/docs/en/managed-agents/workload-authorization-grants)，当智能体需要访问MCP服务器时，平台会生成一个已签名的JSON Web Token (JWT)，其中包含该智能体、其工作区及其组织的标识符。

该授权在发布后45秒内过期，并被兑换为针对请求的MCP服务器范围的访问 Token。当需要续订访问权限时，公司会签署一个新的授权，而不是使用刷新 Token。

[实施WAG](https://platform.claude.com/docs/en/managed-agents/accept-workload-authorization-grants)要求授权服务器根据RFC 7523支持OAuth JWT bearer 授权，并验证授权的签名、发布者、受众和有效期。

Anthropic警告称，仅检查发布者可能会使客户组织内的每个智能体都能够访问相同的资源。开发人员可以使用工作区或智能体ID实施更精细的授权策略。

## 触及 Token 限制时

在具有相同WAG凭证的同一个智能体下运行的会话共享一个访问 Token，内联智能体和结果评估也会继承该 Token。

Anthropic限制了每个组织每分钟发布的授权数量，但未透露具体阈值。一旦达到该限制，需要新访问 Token的调用就会失败。

如果在MCP服务器连接期间身份验证失败，会话将发出 `mcp_authentication_failed_error`，并且智能体将继续其回合，而没有该服务器的工具。工具调用期间的身份验证失败将出现在 `agent.mcp_tool_result` 事件中，并将 `is_error` 设置为 `true`。

> 需要立即获取新 Token的开发人员可以更换凭证，但WAG尚不支持MCP隧道。

Anthropic在拒绝授权后的重试延迟会延续到新会话中。需要立即获取新 Token的开发人员可以更换凭证，但WAG尚不支持MCP隧道。

## 草案中尚未解决的问题

[IETF互联网草案](https://datatracker.ietf.org/doc/html/draft-carleton-workload-authz-grant-02)的11月2日版本仍未解决持有证明和强制重放保护问题，尽管[Anthropic已经指示](https://platform.claude.com/docs/en/managed-agents/accept-workload-authorization-grants)授权服务器拒绝带有先前已接受的JWT标识符（`jti`）的授权。

在[12月4日给IETF工作组的一条消息中](https://mailarchive.ietf.org/arch/msg/wimse/LwLPCccmBcoIXvGf5PwPyHVUGk8/)，贡献者Mikhail Sergeev指出，防止授权重放并不能确定某个操作是否被执行了多次，加密持有证明也未必能识别是哪个运行时启动了签名操作。

WAG[通过Claude Tag提供公开测试版，并通过Claude Managed Agents提供私有测试版](https://claude.com/resources/articles/workload-authorization-grant)，包括托管和自托管部署。这两个产品目前使用不同的 Token格式并需要不同的验证程序。