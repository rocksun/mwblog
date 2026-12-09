<!--
title: Vercel让Claude Code和Codex无需API密钥即可调用图像、提取和评分模型
cover: https://cdn.thenewstack.io/media/2026/12/8145750a-ghariza-mahavira-jtzen_b5r2u-unsplash-1-scaled.jpg
summary: Vercel为其MCP服务器引入了四个推理工具，允许Claude Code和Codex等智能体通过AI Gateway直接调用图像、提取和评分等AI模型，无需配置单独的API密钥。
-->

Vercel为其MCP服务器引入了四个推理工具，允许Claude Code和Codex等智能体通过AI Gateway直接调用图像、提取和评分等AI模型，无需配置单独的API密钥。

> 译自：[Vercel lets Claude Code and Codex call image, extraction, and scoring models without an API key](https://thenewstack.io/vercel-mcp-inference-tools/)
> 
> 作者：Amanda Caswell

**在 Claude Code、Codex 或其他受支持的编码智能体中工作的开发者现在可以通过** Vercel 的 AI Gateway 调用 AI 模型，而无需配置单独的 API 密钥或切换为其编码会话提供支持的模型。

周三，Vercel 在其 MCP 服务器中[引入了四个推理工具](https://vercel.com/changelog/vercel-mcp-can-now-run-ai-gateway-models)。这四个工具——generate\_ai\_gateway\_text、generate\_ai\_gateway\_image、generate\_ai\_gateway\_decision 和 generate\_ai\_gateway\_extraction——支持文本和图像生成、决策以及结构化数据提取，推理请求通过现有的 Vercel MCP 连接进行身份验证，并从团队的 AI Gateway 额度中扣费。

> ……该公司对 MCP 在其传统上不认为是其业务的应用中的使用量之大感到惊讶。

Vercel 首席技术官 [Malte Ubl](https://www.linkedin.com/in/malteubl/) 告诉 *The New Stack*，这个机会“主要不是关于其他 LLM”。他指出，相反，这是将专用模型引入编码工作流程，并表示该公司对 MCP 在其传统上不认为是其业务的应用中的使用量之大感到惊讶。

开发者以前可以通过自定义集成让编码智能体访问外部模型。现在，该公司通过[许多开发者已经用来将智能体连接到工具的协议](https://thenewstack.io/why-the-model-context-protocol-won/)提供该功能。

例如，Claude Code 可以调用图像生成模型来创建应用程序的视觉素材，并使用决策工具评估结果，而无需开发者集成任何一个模型的 API。

## 通过 MCP 调用模型

根据 Vercel 的[技术文档](https://vercel.com/docs/agent-resources/vercel-mcp/tools/ai-gateway)，文本生成工具接受对话和模型 ID，但不支持所调用模型的工具调用。

决策工具可以在单个推理请求中评估关于同一输入的多个问题，并返回布尔问题的概率、预定义选项的选择或对有序量表的评分。提取工具支持来自 PDF、图像和文本的带类型字段。

虽然 Ubl 没有透露成本或性能提升的具体数字，但决策工具支持基于置信度的回退。当评估低于指定阈值并触发第二个模型时，Vercel 会对两次推理请求进行计费。

## 限制、延迟与成本

文本生成调用在 100 秒后超时，默认输出限制为 8,000 个 Token，可扩展至 32,000 个（包含推理 Token）。

> Vercel 建议不要重试未更改的请求，因为原始调用可能已经产生了全部推理成本。

Vercel 建议不要重试未更改的请求，因为原始调用可能已经产生了全部推理成本。

## 智能体管理 AI Gateway

随着 Vercel [11 月 24 日更新](https://vercel.com/changelog/agents-can-now-manage-ai-gateway-through-vercel-mcp)，编码智能体获得了对 AI Gateway 的管理权限。具有适当团队权限的智能体可以配置路由策略并将支出限制管理到单个用户级别。

通过 MCP，团队还可以修改[虚拟模型](https://vercel.com/blog/ai-gateway-virtual-models)，以更改提供商或数据保留设置，而无需更新单独的编码底座配置。

## 通过 MCP 进行异步推理

在周三发布于 X 上的[帖子](https://x.com/rauchg/status/2128193805446746423)中，Vercel 首席执行官 [Guillermo Rauch](https://www.linkedin.com/in/rauchg/) 指出了该集成的更多应用，包括一旦 MCP 事件得到更广泛部署，就能“获得图像/视频生成的回调、调度批量 AI 推理”。

> “获得图像/视频生成的回调、调度批量 AI 推理。”

自从该公司 [10 月 30 日的 MCP 更新](https://vercel.com/changelog/vercel-mcp-now-supports-mcp-events)以来，智能体可以订阅部署事件，并在团队、项目和环境级别进行过滤。服务器管理过期的 webhook 订阅并交付签名的事件有效负载。

周三发布的版本并未将该机制扩展到推理完成回调或批量调度。