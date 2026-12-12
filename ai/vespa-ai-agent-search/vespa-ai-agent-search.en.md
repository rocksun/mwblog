![In this episode of The New Stack Podcast, Alex speaks with Jon Bratseth, CEO and co-founder of Vespa.ai, about the evolution of search and its critical role in powering agentic AI.](https://cdn.thenewstack.io/media/2026/12/e0d20bec-thumbnail-32-1024x576.jpg)

**Humans love a search box.** It’s simple to understand, easy to use, and reflects a user interface format popularized when we were wrangling digital information for people, not agents. Would you give your agent the same search interface and capabilities today, if you could?

If you can remember the halcyon days of Google search, you might think it a fine idea. But when we consider retrieval and ranking in an agentic context, giving modern tools the same search tools we once used to help complete homework will earn us a failing grade.

VIDEO

In practice, “trying to replicate Google consumer search” for agents does them a disservice, as they “can do a lot better than that,” Vespa CEO [Jon Bratseth](https://www.linkedin.com/in/jon-bratseth-6a6585/) tells us in the latest episode of *The New Stack* podcast.

From Bratseth’s perspective, agents can craft the types of detailed queries with proper setup that quants treat as “critical IP.” If quants are hiding their query magic, don’t you want your agent to be a wizard, too?

With the right tooling, you can “construct more complex data models reflecting your actual data,” Bratseth said. The gist is that you can tell an agent which *fields* (named parts of a particular record, like a name or a price) it can search, and what each contains. You can combine fields for more precise recall.

But what about vector search? Vector databases and vector search have been synonymous with AI for some time now; what role do they play in the agentic search game? It depends on what you are looking for.

Bratseth thinks that they have a role, but one with boundaries. “If you are indexing scientific papers,” the CEO said by way of an example, “you don’t want to, as we did in the naive vector database days, just chop it into small pieces and create a vector for each” before retrieval. Because similarity search can find close matches even from unrelated sources.

Bratseth wants to “index [the] entire paper as a single thing,” including its metadata, authors, publication date, abstract, and entire text, lexically indexed alongside “vectors for the abstract and lots of vectors for the content.”

With that holistic picture, you can then look at the “information together to figure out what you’re finally going to retrieve from your collection of papers.” Once you have a list of plausible papers, ranking comes into play; a title match might carry more weight than a match buried on page 347.

So how does an agent learn which fields it can search, and what data they correspond to? Vespa’s agent-ready schema lets a company describe its search fields in detail, while its schema-to-skill tool converts that information into a guide for agents to use while searching.

Should AI search like a human? Only if that human is already querying like a quant. Sit back, hit play, and learn how Vespa spun out of Yahoo and found itself incredibly well-positioned for the AI era.

The post [The Google-style search box is holding your agents back. Here’s what comes next.](https://thenewstack.io/vespa-ai-agent-search/) appeared first on [The New Stack](https://thenewstack.io).