Camille Fournier, author of *The Manager’s Path* and *Platform Engineering*, opened her Monster Scale Summit keynote earlier this year with a rule from the architect Eliel Saarinen:

“Always design a thing by considering it in its next larger context. A chair in a room, a room in a house, a house in an environment, an environment in a city plan.”

The same principle applies to systems.

“Systems don’t just work or not,” Fournier argued. “They work depending upon the context they are deployed within. We need to understand our context if we’re going to build and scale our systems effectively.”

You can watch or read the highlights below.

Note: If you’re interested in extreme scale engineering, [here’s a free pass to Monster Scale Summit 2027](https://lp.scylladb.com/monster-scale-summit-2027?latest_sfdc_campaign=701jo000001vmto&campaign_status=Submitted&utm_campaign=smo%20new%20stack%202027-03-10%20monster%20scale%20summit&utm_medium=social%20media%20-%20organic&utm_source=the%20new%20stack&lead_source_type=the%20new%20stack). It’s intentionally virtual, so you can learn from engineers at Stripe, Airbnb, Perplexity, Pinterest, Supabase, Honeycomb, Disney+, and more – from wherever you like.

## Three contexts to consider

Fournier presented three categories of context that engineers should consider as they aim to scale their systems – as well as the impact of their work:

* **System interactions:** This includes all the surrounding systems, processes, and human users that touch the codebase you’re working on. Your work optimizing “your” piece might not matter if adjacent systems can’t keep up or users don’t care.
* **Business and organizational context:** Understanding the real-world purpose that your system serves and how it relates to your company’s needs. Aligning your work with what matters to decision-makers is a better way to increase impact than starting a revolution for innovation’s sake.
* **Time (past and future):** Evaluate historical design assumptions against hardware evolution, and plan 6 to 12 months. Looking back might expose some outdated assumptions, while having a plan – even with milestones you might miss – pulls you out of reactive two-week thinking.

## Your optimization might not matter

Faced with a scaling challenge, engineers instinctively gravitate to inspecting their own work:  profiling hot paths, tuning thread pools, or shaving latency off a database query. Better numbers *feel* productive. But Fournier reminded us to consider the impact:

“If you optimize your system, but you have downstream systems that need to consume what you’re producing – and they simply can’t scale to consume any more if you produce it faster –  what does it matter?”

> “If you optimize your system, but you have downstream systems that need to consume what you’re producing – and they simply can’t scale to consume any more if you produce it faster – what does it matter?”

Fournier emphasized that understanding system interactions should go beyond technical tinkering. It’s just as important (often, more so) to sync with the humans on the other side of the screen. Engineers might spend weeks optimizing some query or widget that they feel is too slow. However, the responsiveness might be perfectly acceptable for the user. “Maybe they would much rather you spend your precious time adding new features to the system,” she thought.

Thinking back to the Saarinen analogy: before you focus on improving the chair’s specifics, you need to see how people really function in the room.

## Base projects on the business, not the buzz

Fournier said the “next larger context” for business software is what it does for the company: how it makes money, saves money, or helps the business optimize its operations. Suppose an engineer takes requirements without asking about the underlying *why*; it’s hard for them to make the right decisions for that project. Knowing that can also help you defend your project if defunding is ever threatened.

In infrastructure engineering and platform engineering, it’s easy to get distracted by the latest shiny object – what’s getting all the attention at conferences or on Hacker News. But to increase your impact, Fournier recommends looking at the common problems teams closer to the business are already solving for themselves. When you spot a proven solution that works in your company, assimilate it [into the core platform](https://thenewstack.io/mandatory-vs-optional-platforms/) and expand it so it’s more useful to others.

Echoing advice in her [*Platform Engineering*](https://www.oreilly.com/library/view/platform-engineering/9781098153632/) book, Fournier warns:  “You should be driving evolution, not revolution. You don’t need to be bringing the comet to hit your company and disrupt everything, kill all the dinosaurs and bring something new.”

> “You should be driving evolution, not revolution. You don’t need to be bringing the comet to hit your company and disrupt everything, kill all the dinosaurs and bring something new.”

She proposes an alternative: “Instead, make sure that it’s easy for people to prune off the old technologies that no longer drive value while adopting the new ones.” This approach gets leaders’ new ideas into production while letting laggards move when they’re ready.

## Question old assumptions

Old design assumptions deserve a second look, especially when the underlying technology evolves. One example: early in her own career, Fournier built a bespoke distributed in-memory cache for an interactive data mining system. As data grew, it could no longer fit on one server, so going distributed was the pragmatic path forward.

She reflected, “That was a fun project, and I’m very proud of the work that I did there, but I’m not going to pretend like a distributed system that I built in 2008 didn’t have some rough edges and challenges, and probably is pretty challenging to operate and modify over time.”

A few years after she left that team, a new engineer looked at the distributed system. They noticed scaling issues starting to surface – and also knew that SSDs had become cheaper, faster, and more readily available than when the system was built. By offloading some data and queries to SSDs, they eliminated the need for a large distributed system – simplifying operations while still meeting user needs.

## The comfort zone = the career danger zone

When asked what contexts are most often overlooked, Fournier said that all three contexts get missed because people play it safe: “Our comfort zone is: I want to solve this problem. I’ve got this bug. I’m just going through my Jira and reacting to the requests that are coming in, and not planning forward.”

That push is important at all career levels: “If you’re a very senior person, you’re probably good at this, but you want to go even bigger. You have to get out of the comfort zone of what you’ve been doing… and look for the next bigger thing that nobody’s really looking at yet.” She’s noticed that the most experienced developers, those who were already good coders to begin with, are thriving with AI: “The skills that you learn by building code for a long time and seeing how things fail can be [translated into AI](https://thenewstack.io/fastly-senior-devs-ship-2-5x-more-ai-code-than-juniors/), and it makes them that much faster.”

Will junior engineers in [today’s hiring environment](https://thenewstack.io/ai-agents-junior-engineers/) ever reach that point? Fournier is bullish on their potential. She suspects many AI natives have already generated more code than she has. They bring distinctly different experiences and perspectives, which is a good thing. “They might have wacky ideas of how to do things,” Fournier shared. “And they test whether you are being naive or you’re being stuck in your ways and not actually questioning your own assumptions.”

> “That next larger context is often a little bit ambiguous. Getting comfortable in that ambiguity is tough, but I think it’s really important for scaling your systems and for yourself.”

Fournier is more worried about another group: “I think that the interesting and challenging bit is actually engineers in the middle of their careers that are not adapting to AI and are not eager to just figure out how to make the most use of it for themselves.” Those who resist learning are in “the danger zone.” Her advice to those who aren’t yet AI-pilled: “You’ve got to occasionally get out of that comfort zone, test the limits, figure out how to use it to make your life easier.”

Parting thoughts from Fournier: “That next larger context is often a little bit ambiguous. Getting comfortable in that ambiguity is tough, but I think it’s really important for scaling your systems and for yourself.”

[YOUTUBE.COM/THENEWSTACK

Tech moves fast, don't miss an episode. Subscribe to our YouTube
channel to stream all our podcasts, interviews, demos, and more.

SUBSCRIBE](https://youtube.com/thenewstack?sub_confirmation=1)

Group
Created with Sketch.

[![](https://cdn.thenewstack.io/media/2020/01/14adf317-cynthiadunlop.jpeg)

Cynthia Dunlop has been writing about software development and testing for much longer than she cares to admit. She's currently senior director of content strategy at ScyllaDB.

Read more from Cynthia Dunlop](https://thenewstack.io/author/cynthiadunlop/)