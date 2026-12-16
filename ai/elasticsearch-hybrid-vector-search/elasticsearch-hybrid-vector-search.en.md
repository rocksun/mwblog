![3D orange cube assembling from scattered blocks, evoking a stitched-together AI search stack consolidated into one system](https://cdn.thenewstack.io/media/2026/12/2e27423b-a-c-2jqarv2swu4-unsplash-1024x762.jpg)

**Enterprises can spend too much time and money assembling** the infrastructure behind AI search. Preparing business data for retrieval is part of the work. But so is keeping the services that process, index, and search that data working together as the application moves from pilot to production.

A proof of concept might combine a vector database, a separate keyword search service, an embedding API, and custom code for splitting documents into passages, or chunks. That setup can carry a pilot. Once the catalog changes throughout the day or customers start searching from another region, the team has to scale two search services and keep them in sync.

An update that reaches the keyword index first can leave the same product searchable by its new name in one system and its old description in the other.

Every network hop can add latency and another point of failure. Maintaining raw text in one search system and its vector representations in another also means coordinating updates, access controls, retention, and deletion across both. Sending content to an external model service adds another processing boundary to review for security and governance.

> Every network hop can add latency and another point of failure.”

Those costs become more visible at production scale. IT leaders need to consider infrastructure, inference usage, data transfer, and staff time alongside search quality and response speed. The goal is to reduce the integration work between services while keeping control over how data is processed.

## Where does hybrid search help enterprises?

For users, that infrastructure’s value comes down to finding useful information quickly.

[E-commerce companies](https://www.elastic.co/search-labs/blog/ecommerce-search-governance-improve-retrieval) have to distinguish a shopper who knows exactly what to buy from one who wants ideas. Consider two shoppers looking for running shoes. One shopper types “black trail running shoes in men’s size 10.” The store can filter its catalog by color, size, and shoe type. The other shopper types “something with good grip for muddy trails.” Semantic search can surface shoes described as having deep lugs, even if the product description never mentions mud.

Inside a bank or a healthcare organization, employees may need to search across policy documents, support tickets, and email to answer one question. Some answers sit outside the text. A technician looking for a particular part might recognize it in a PDF diagram or a frame from a training video. Multimodal search makes those materials searchable alongside written instructions.

> A product identifier may require an exact match; a policy question may depend on meaning.

These applications need different kinds of matching. A product identifier may require an exact match; a policy question may depend on meaning. Combining lexical and semantic retrieval lets teams address both in one search workflow.

## Reduce the work between search components

For IT managers, the architectural challenge is determining how much of that workflow the platform can handle, and how much the team must build and operate itself.

A [vector database](https://www.elastic.co/what-is/vector-database) stores, indexes, and searches embeddings. An embedding model creates [vector embeddings](https://www.elastic.co/jina-search-models): lists of numbers that represent aspects of a piece of content’s meaning. [Vector search](https://www.elastic.co/what-is/vector-search) compares a query’s embedding with stored embeddings to find similar content.

Keyword, or lexical, search works differently: it matches terms in the indexed text. [Hybrid retrieval](https://www.elastic.co/docs/solutions/search/hybrid-search) combines lexical and vector results into one ranked list. Reranking is a further step that uses a model to reorder retrieved candidates by relevance to the query.

Bringing models closer to the data can reduce integration work, but teams still need to examine where inference runs. A single API or vendor relationship can simplify operations without necessarily keeping all processing inside one database or eliminating network dependencies.

---

#### *Go deeper:*

For a practical next step, read Elastic’s ebook, [*5 best practices for implementing a vector database for semantic search*](https://www.elastic.co/resources/search/ebook/5-best-practices-implementing-vector-database-semantic-search), which covers model selection, data preparation, indexing, and query tuning.

---

## Elastic takes a unified approach to solve AI data problems

Business data provides the context that makes AI useful for a particular organization. At [Elastic](https://www.elastic.co/enterprise-search), we help teams retrieve that context without running separate systems for every search method.

That starts with combining search capabilities and data management in Elasticsearch.

[Elasticsearch](https://www.elastic.co/elasticsearch) is a distributed search and analytics engine and a vector database. It can store text, structured fields, and embeddings in the same documents and combine keyword and vector retrieval in one request. An agent can use that request to find a policy by meaning and filter by its effective date before acting on it. Its inference [API](https://www.elastic.co/docs/explore-analyze/elastic-inference/inference-api) connects search and indexing workflows to embedding and reranking models.

Using Elasticsearch as a [unified vector database](https://www.elastic.co/elasticsearch/vector-database) means teams can keep searchable content, metadata, and vector representations together. In an [Elasticsearch Vector Database project on Elastic Cloud Serverless](https://www.elastic.co/docs/solutions/vector-database), teams supply their documents and queries. Elastic runs the infrastructure and tunes the vector index. Teams can also use managed inference to generate embeddings as they index and search their content.

## Technical deep dive: Hybrid search in Elasticsearch

### Chunking and embedding at ingest

A team can configure an inference endpoint for a supported Jina embedding model through [Elastic Inference Service (EIS)](https://www.elastic.co/docs/explore-analyze/elastic-inference/eis), then reference that endpoint in a [semantic\_text](https://www.elastic.co/docs/reference/elasticsearch/mapping-reference/semantic-text) field mapping. As documents come in, Elasticsearch automatically splits long text into chunks, sends each chunk to the model, and stores its embedding with the document.

At query time, the configured model generates a compatible query embedding so Elasticsearch can retrieve similar passages. The semantic\_text field also handles the underlying dense or sparse vector fields the model needs. Teams that want more control can manage dense embeddings explicitly in [dense\_vector](https://www.elastic.co/docs/reference/elasticsearch/mapping-reference/dense-vector) fields.

Hybrid retrieval can then combine semantic matches with keyword results, using methods such as [reciprocal rank fusion](https://www.elastic.co/docs/reference/elasticsearch/rest-apis/reciprocal-rank-fusion) to produce a single ranked list. A reranker can refine the candidate results. This reduces the application code needed to call separate search systems and combine their responses.

Elastic acquired Jina AI in October 2025. [Jina’s search models](https://www.elastic.co/jina-search-models) provide embedding and reranking capabilities, so customers don’t need to train their own models. Multimodal models such as [Jina v5 omni](https://www.elastic.co/docs/explore-analyze/machine-learning/nlp/ml-nlp-jina) can represent text, images, audio, video, and documents in a shared vector space.

The model, inference task, and field support depend on the deployment and version: semantic\_text accepts text, while the semantic field supports multimodal input in Elastic Stack 9.5 and later.

### Where inference runs

EIS provides managed inference without requiring teams to provision model-serving infrastructure. It is separate from the Elasticsearch cluster: Jina and ELSER requests on EIS are processed within Elastic’s inference infrastructure, [potentially in a different region](https://www.elastic.co/docs/explore-analyze/elastic-inference/eis-region-and-hosting) from the deployment.

Compatible models can also run on Elasticsearch machine learning nodes, and the inference API supports external providers. Teams should choose the model and hosting arrangement that meet their latency, residency, and governance requirements.

The economic benefit is reducing duplicated search infrastructure, synchronization work, and application overhead. As vector collections grow, memory also matters. Elasticsearch’s [Better Binary Quantization (BBQ)](https://www.elastic.co/docs/reference/elasticsearch/mapping-reference/bbq) compresses the vector representation used for search, reducing its memory footprint.

In a Serverless Vector Database project, every new index uses the [vectordb\_document mode](https://www.elastic.co/search-labs/blog/elasticsearch-vector-search-vectordb-document-mode/). One default halves the space needed for raw vectors by storing each value in 16 bits instead of 32. Another lets Elasticsearch merge index segments in parallel as new data comes in, so searches have fewer segments to check. Those are two tuning decisions the team gets to skip.

The post [The stitched-together AI search pilot is dead. Here’s what comes next.](https://thenewstack.io/elasticsearch-hybrid-vector-search/) appeared first on [The New Stack](https://thenewstack.io).