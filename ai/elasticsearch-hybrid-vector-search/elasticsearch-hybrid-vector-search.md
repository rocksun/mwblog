<!--
title: 混合搜索究竟在哪些地方能帮到企业？
cover: https://cdn.thenewstack.io/media/2026/12/2e27423b-a-c-2jqarv2swu4-unsplash-1024x762.jpg
summary: 本文探讨了企业在构建AI搜索时面临的碎片化基础设施痛点，并分析了混合搜索如何通过结合关键词检索与向量搜索，降低集成复杂度，提升多模态检索效率，从而帮助企业实现降本增效。
-->

本文探讨了企业在构建AI搜索时面临的碎片化基础设施痛点，并分析了混合搜索如何通过结合关键词检索与向量搜索，降低集成复杂度，提升多模态检索效率，从而帮助企业实现降本增效。

> 译自：[Where does hybrid search help enterprises?](https://thenewstack.io/elasticsearch-hybrid-vector-search/)
> 
> 作者：Dustin Coates

**企业在构建AI搜索背后的基础设施时，往往会花费过多的时间和资金**。为检索准备业务数据只是工作的一部分。而当应用程序从试点走向生产环境时，保持处理、索引和搜索这些数据的服务协同工作同样至关重要。

概念验证（PoC）可能会将向量数据库、独立的关键词搜索服务、嵌入API以及用于将文档分割成段落（或分块）的自定义代码结合起来。这种架构可以支撑试点阶段。然而，一旦产品目录全天候发生变化，或者客户开始从其他地区进行搜索，团队就必须扩展两个搜索服务并保持它们的同步。

如果更新先到达关键词索引，就会导致同一个产品在一个系统中通过新名称可以被搜索到，而在另一个系统中则只能通过旧描述找到。

每一次网络跳数都会增加延迟并引入一个新的故障点。在一个搜索系统中维护原始文本，而在另一个系统中维护其向量表示，还意味着要在两个系统中协调更新、访问控制、保留和删除。将内容发送到外部模型服务则增加了一个需要进行安全和治理审查的处理边界。

> 每一次网络跳数都会增加延迟并引入一个新的故障点。”

这些成本在生产规模下会变得更加明显。IT领导者除了需要关注搜索质量和响应速度外，还必须权衡基础设施、推理使用、数据传输和员工工时。其目标是减少服务之间的集成工作，同时保持对数据处理方式的控制。

## 混合搜索究竟在哪些地方能帮到企业？

对用户而言，这种基础设施的价值归根结底在于快速找到有用的信息。

[电商公司](https://www.elastic.co/search-labs/blog/ecommerce-search-governance-improve-retrieval)必须区分“明确知道自己要买什么”的购物者和“寻求灵感”的购物者。假设有两个购物者都在寻找跑鞋。一个购物者输入“男士10码黑色越野跑鞋”。商店可以按颜色、尺码和鞋类类型过滤其商品目录。而另一个购物者输入“找一双在泥泞小路上抓地力好的鞋子”。语义搜索可以浮现出那些被描述为具有深鞋底纹路的鞋子，即使产品描述中从未提到过“泥土”一词。

在银行或医疗机构内部，员工可能需要跨越政策文档、支持工单和电子邮件来搜索以回答一个问题。有些答案存在于文本之外。寻找特定零件的技术人员可能会在PDF图表或培训视频的画面中认出它。多模态搜索使得这些材料能够与书面说明一起被搜索到。

> 产品标识符可能需要精确匹配；而政策问题则可能取决于语义。

这些应用需要不同类型的匹配。产品标识符可能需要精确匹配；而政策问题则可能取决于语义。将词汇检索和语义检索结合起来，可以让团队在单个搜索工作流中同时满足这两种需求。

## 减少搜索组件之间的工作量

对于IT管理者而言，架构上的挑战在于确定平台能够处理多少工作流，以及团队必须自行构建和运营多少工作流。

[向量数据库](https://www.elastic.co/what-is/vector-database)负责存储、索引和搜索嵌入（embeddings）。嵌入模型会创建[向量嵌入](https://www.elastic.co/jina-search-models)：即表示内容某方面语义的一系列数字。[向量搜索](https://www.elastic.co/what-is/vector-search)将查询的嵌入与存储的嵌入进行比较，以寻找相似的内容。

关键词（或词汇）搜索的工作方式则不同：它匹配索引文本中的词汇。[混合检索](https://www.elastic.co/docs/solutions/search/hybrid-search)将词汇结果和向量结果合并为一个排序列表。重排（Reranking）则是进一步的步骤，它利用模型根据查询的相关性对检索到的候选结果进行重新排序。

将模型拉近数据可以减少集成工作，但团队仍需审查推理运行的位置。单一的API或供应商关系可以简化运营，但不一定能将所有处理保留在单个数据库内部或消除对网络的依赖。

---

#### *深入了解：*

作为实用的下一步，请阅读Elastic的电子书：[*实现语义向量数据库的5大最佳实践*](https://www.elastic.co/resources/search/ebook/5-best-practices-implementing-vector-database-semantic-search)，其中涵盖了模型选择、数据准备、索引和查询调优。

---

## Elastic采取统一方法解决AI数据问题

业务数据为AI赋能特定组织提供了所需的上下文。在[Elastic](https://www.elastic.co/enterprise-search)，我们帮助团队检索这些上下文，而无需为每种搜索方法运行独立的系统。

这一切始于将搜索功能和数据管理结合在Elasticsearch中。

[Elasticsearch](https://www.elastic.co/elasticsearch)是一个分布式搜索与分析引擎以及向量数据库。它可以在相同的文档中存储文本、结构化字段和嵌入，并在单个请求中结合关键词检索和向量检索。智能体可以利用该请求通过语义查找政策，并按其生效日期进行过滤，然后再采取行动。其推理[API](https://www.elastic.co/docs/explore-analyze/elastic-inference/inference-api)将搜索和索引工作流连接到嵌入模型和重排模型。

将Elasticsearch用作[统一的向量数据库](https://www.elastic.co/elasticsearch/vector-database)意味着团队可以保持可搜索的内容、元数据和向量表示的统一。在[Elastic Cloud Serverless上的Elasticsearch向量数据库项目](https://www.elastic.co/docs/solutions/vector-database)中，团队只需提供文档和查询，Elastic便会负责运行基础设施并调优向量索引。团队还可以在索引和搜索内容时使用托管推理来生成嵌入。

## 技术深度解析：Elasticsearch中的混合搜索

### 入库时的分块与嵌入

团队可以通过[Elastic推理服务（EIS）](https://www.elastic.co/docs/explore-analyze/elastic-inference/eis)为受支持的Jina嵌入模型配置推理端点，然后在[semantic\_text](https://www.elastic.co/docs/reference/elasticsearch/mapping-reference/semantic-text)字段映射中引用该端点。随着文档的流入，Elasticsearch会自动将长文本分割成块，将每个块发送给模型，并将其实际的向量嵌入与文档一起存储。

在查询时，配置好的模型会生成一个兼容的查询向量，以便Elasticsearch检索出相似的段落。semantic\_text字段还处理模型所需的底层稠密或稀疏向量字段。希望获得更多控制权的团队可以在[dense\_vector](https://www.elastic.co/docs/reference/elasticsearch/mapping-reference/dense-vector)字段中显式管理稠密嵌入。

随后，混合检索可以将语义匹配与关键词结果结合起来，使用诸如[倒数排名融合（RRF）](https://www.elastic.co/docs/reference/elasticsearch/rest-apis/reciprocal-rank-fusion)等方法生成单一的排序列表。重排器可以进一步精炼候选结果。这减少了调用独立搜索系统并合并其响应所需的应用程序代码。

Elastic于2025年10月收购了Jina AI。[Jina的搜索模型](https://www.elastic.co/jina-search-models)提供了嵌入和重排功能，因此客户无需训练自己的模型。诸如[Jina v5 omni](https://www.elastic.co/docs/explore-analyze/machine-learning/nlp/ml-nlp-jina)等多模态模型可以在共享的向量空间中表示文本、图像、音频、视频和文档。

模型、推理任务和字段支持取决于部署和版本：semantic\_text接受文本，而semantic字段在Elastic Stack 9.5及更高版本中支持多模态输入。

### 推理运行的位置

EIS提供了托管推理，无需团队自行配置模型服务基础设施。它与Elasticsearch集群是分离的：EIS上的Jina和ELSER请求在Elastic的推理基础设施中处理，[可能与部署处于不同的区域](https://www.elastic.co/docs/explore-analyze/elastic-inference/eis-region-and-hosting)。

兼容的模型也可以在Elasticsearch机器学习节点上运行，且推理API支持外部提供商。团队应选择满足其延迟、数据驻留和治理要求的模型及托管安排。

经济效益在于减少了重复的搜索基础设施、同步工作和应用程序开销。随着向量集合的增长，内存也至关重要。Elasticsearch的[更好二值量化（BBQ）](https://www.elastic.co/docs/reference/elasticsearch/mapping-reference/bbq)压缩了用于搜索的向量表示，从而减少了其内存占用。

在一个无服务器向量数据库（Serverless Vector Database）项目中，每个新索引都使用[vectordb\_document模式](https://www.elastic.co/search-labs/blog/elasticsearch-vector-search-vectordb-document-mode/)。其中一个默认设置通过用16位而不是32位存储每个值，将原始向量所需的空间减半。另一个设置允许Elasticsearch随着新数据的涌入并行合并索引段，从而使搜索需要检查的段更少。这是团队可以省去的两个调优决策。