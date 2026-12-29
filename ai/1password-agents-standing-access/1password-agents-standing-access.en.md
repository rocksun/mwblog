![](https://cdn.thenewstack.io/media/2026/12/1ca2a0fe-eva-wahyuni-jq1f2wl_lxa-unsplash-1024x768.jpg)

As the current chief product officer at [1Password](https://1password.com) and former longtime employee at Amazon and Amazon Web Services (AWS), [Aashish Tripathi](https://www.linkedin.com/in/aashish-tripathi-aa01931/) has built a career around working backwards from customers. But now it’s about usability not just for human customers but for their agent fleets too.

“As we think of how people are going to go into this agentic space, we want to think about it as meeting customers where they are. And so we are integrating with everybody,” he tells *The New Stack*.

This includes not only the [Enterprise Password Manager](https://1password.com/product/enterprise-password-manager) 1Password is best known for, but also recent expansions into other enterprise features, including [Device Trust](https://1password.com/product/device-trust), [SaaS Manager](https://1password.com/product/saas-manager), and [Privileged Access](https://1password.com/product/privileged-access). Plus, in this time of agentic AI and gigantic AI and cloud bills, the enterprise suite includes an AI spend calculator.

“It’s analogous to what you’re seeing with AI as well, right?” Tripathi says. “It used to be that these were developer tools, and now you have people across the organization using AI tools as well.”

With AI moving this fast, and breaches able to spread just as quickly across all those different users, Tripathi argues it’s time to move past standing access.

Read on for *The New Stack’s* conversation with Tripathi about the demand for just-in-time, task-scoped access.

*This interview has been edited for clarity and brevity.*

***The New Stack*****: 1Password is being extended to include agents, not just humans and other tools with passwords. What does just-in-time, task-scoped authentication look like when a developer spins up multiple agents or model context protocol (MCP) servers in a single afternoon?**

**Aashish Tripathi**: You provision access just in the time of when a task needs to be done, and so that is a very straightforward capability, but it’s really becoming the most interesting and, I would say, most powerful use case.

If you think about how traditionally things were done, if you have an individual and you think of an individual’s identity, once you verify my identity, there’s a level of standing privilege that I’m given to go do whatever I need to do. That was always how systems were designed, and even, in many cases, things still work today.

If you think about how developers work today, many of them are working on their laptops, they’re signing in, and they’re identifying them as ‘ok, Aashish is signed in, he’s working off his laptop,’ and then within their local systems, they’ve got *.env* files that have their credentials, and those credentials aren’t being rotated, and this is all happening in a way that worked for people.

But you can imagine in a world of AI, and the threat that creates, suddenly these surfaces become very exposed, and the idea that you are now running some type of AI application on your local laptop.

Now suddenly, all of your credentials are findable, and that’s where it moves from the idea of identity being the perimeter to the credential being the perimeter. Because suddenly, if you have standing privilege as an identity, then you really are going to expose yourself because if some agent finds a credential, it can start to go do all kinds of backend attacks, and if it can get one foot in the door, there are ways for it to then iterate and think about how to find the next step and the next step and the next step. If you look at all the attacks that are happening right now, a lot of them come from that kind of modus.

What 1Password allows you to do, it really allows you to give just-in-time access. Meaning that when a task needs to be done, that is when we give that credential access. It is not a standing privilege. It is not predicated on your identity; it is predicated on the task, and that is a very viable framework for the future that we’re headed into, where you’ve got to think about these things as being more task-oriented, time-bound, and then very easily revocable with nothing standing.

The first step you’ve got to discover all the credentials that you have across your laptop, across your environment, and across your agentic fleet. You have to figure out where those credentials are living today, because what has happened is we’ve seen a dramatic amount of credential sprawl because people didn’t have to think about standing privilege that much. They were thinking about identity as being the major thing that people use to say, OK, once you know it’s me, you’re fine. But that allowed for a lot of sloppiness.

The second step is about taking those credentials and putting them into the vault, and that is the core bread and butter of what we’re known for is that vault, the never-penetrated vault that we have.

The third is being able to audit and make sure that you understand where those credentials are being applied.

Then the fourth is the idea of being able to do it in a privileged and just-in-time way, so that you don’t continue to create or make the problem worse by creating other types of standing privileges.

**TNS: You’ve argued that the developer endpoint has become the new credential perimeter. Let’s talk about perimeter security, historically focusing on production infrastructure and identity providers. What changed on the developer machine and in local workflows to make that the primary attack vector?**

**AT**: I don’t think anything really changed. I think it’s that those local machines just became exposed. I don’t think most people understand the minute you install Claude on your desktop, you are more than likely giving it access to your local files, so anything that’s saved on your desktop is now searchable, readable, findable.

> “I don’t think anything really changed. I think it’s that those local machines just became exposed.”

In that world, if you think about how a lot of these models are designed and all these harnesses work, they’re going to search for things to try to complete the task you’re asking them to do.

For example, let’s say you’ve got a file somewhere that has your Gmail password on it, and you tell an agent like, *Hey, I want you to think about booking a flight for me*, it will think about how to do that, and will think about if it can get access to the Gmail account, see the historical patterns of this person’s travel, and use that as a basis for coming up with this next trip, and then it will find the credential it needs. If the credential is sitting there in an insecure way, it’ll find that. The change has been that these credentials were never quite secure, but they weren’t exposed in the way they are today.

**TNS: With that in mind, because there are just so many supply chain and developer tooling attacks of late, where do you think enterprises still have the biggest gap between how developers work and how they’re protecting that work?**

**AT**: The one that I think about most is around runtime access. The notion today is that you need access to something at runtime, and to solve for that, a lot of folks have designed systems with standing privilege, because it’s just easier than trying to give privilege at runtime. This is the biggest mentality shift that you’re going to start to see in most enterprises: How do you solve for scoping and really enable only runtime access?

From the 1Password perspective, we’ve got this zero-knowledge capability, integrations we’ve done with personal agents. With Meta for example, when you link your 1Password account to Meta Muse, Meta Muse then arrives at a destination where it knows you have your password stored within 1Password. It basically goes blind at that point, and then what happens is 1Password is able to fill that for you without the agent or anyone ever seeing that secret. Not only are we providing runtime access, but we’re doing it in a way that these models and these third parties are not able to see that secret as well.

**TNS: Non-human identity usage in your developer tools** jumps **500% year over year, with a 200% growth in human users. From an architectural standpoint, how does securing an autonomous AI coding agent differ from the traditional secure service account or CI token?**

**AT**: What the data really implies is a ratio. You’re seeing more and more humans who are building agents to do work on their behalf, which shows an increase in agentic use cases.

There’s a few different models here that people are using. The first is primarily the most basic, which is the human-in-the-loop model — I am tasking an agent to go do something, but every time it needs permission to do something, I’m still asking for biometric validation. It was the first way most people started using agentic use cases, and I think it’s still probably the most common.

Then there are what I would call the fully autonomous use cases. This is where you are talking removing humans from the loop, and you’re just going to allow for agents to complete a task end to end, which means that they’re going to have to make their own decisions, they’re going to have to make some determinations, and they’re going to need different access based on that.

There are different ways that you build for that. I would say the big one is that you need to have a privileged access model. So this is what a company like Apono that we acquired [just-in-time privileged access governance being folded into 1Password Unified Access] allows us to really start to take these longer workflows and divide them into tasks, and then allow for folks to design what permissions are provided for each task completion. And that’s really the way that you’re able to create the entire agentic workflow.

Then you have the other concept, which is going to become very common in enterprise in ’27, is the sandboxing capabilities that we’re building with a number of different partners right now.

> “It’s going to determine this for itself. It may think the fastest way to do it is to run directly through your neighbor’s house, right?”

You don’t want to just take a fully agentic workflow and deploy it right into production and then cross your fingers and hope everything works. You’re really going to want to do much more sandboxing. You’re going to want to see how the agents solve problems, because the biggest shift for folks is that we think if I tell an agent I need you to go to the store, we think it’s going to behave like us, and it’s going to come out of the house, make a right, make a left, and then park in the parking lot. It’s going to determine this for itself. It may think the fastest way to do it is to run directly through your neighbor’s house, right?

And so, it’s really this notion that because we don’t know how they’re going to complete the task, you’re going to need to do more sandboxing, more testing to understand how these things are going to play out. And so, providing those type of capabilities for our clients is going to become very, very important.

**TNS: You spent a decade building and scaling developer products at Amazon and AWS. What specific product principles from your AWS days do you think you bring to 1Password?**

**AT:** [Amazon has these leadership principles](https://www.aboutamazon.co.uk/who-we-are/leadership-principles), and when you start to read them, you realize they all live in conflict with each other. So you have to dive deep, but then you also have bias for action, right? And those two things at times — which one am I doing?

And one is just this idea of when you spend that much time at a place like Amazon, you learn to understand that the leadership principles are built that way because there is always going to be healthy conflict in how anything operates.

Obviously, developers want to go fast. But the thing a lot of developers tell us is that they understand that they’re playing with live ammo, they’re playing with customer data, they’re playing with the integrity of the companies that they work for, and so a single mistake can be catastrophic.

In this moment, we are starting to see more of an understanding that you have to be very smart about how you build and how you use the security apparatus around you. Our thinking is: we know that historically these things could be cumbersome. This is why we’re working with all these partners to make these integrations as seamless as possible, so that it becomes part of the day-to-day, that it integrates nicely with the way that developers are working.

I think the mindset shift within developers is also very clear, and many are starting to recognize that you’ve got to build this way because the threat vectors have just gone through the roof. Knowing how to build and understanding that you have to balance for conflict is something that I’ve spent years doing, and it always starts with working backwards from customers. If you build good things for customers, they’re going to find use in them, and some of these other issues will resolve themselves.

**TNS: Looking ahead to 2027, what is the biggest identity or access challenge you think companies are overlooking as AI agents move from helping developers write code to taking more action from the development life cycle?**

**AT**: I would say people are not overlooking it. It’s a collective learning that’s happening, and so I think there are two or three big themes you’re going to see in 2027. You’re going to see sandboxing become even more prevalent in how people deploy fully agentic workflows. You’re going to see much more discussion about runtime access, and you’re going to see a lot more conversation about credential management and how the discovery and the and the management of that is happening.

Those are probably the three ones that you’re going to see, and of course, 20 more that will emerge in the next two months that nobody’s talking about today.

**TNS: Do you have a specific measurement you think teams should be paying more attention to as they prove their value? A different metric to look at in 2027?**

**AT**: What you’re going to hear a lot is about outcomes. The productivity conversation has really been prevalent in 2026. Everyone’s been talking about productivity, and it’s been about how many lines of code, commits, et cetera, et cetera. I think what you’re going to see in ’27 is more about what outcomes this productivity is driving. And I think it’s going to be more of that return on investment conversation. And the ROI is so dependent on outcomes.

We’re going to start to really talk more and more about what are you able to enable customers to do, or what does this actually do to drive this outcome or that outcome. For outcomes, you’re going to have to allow for more and more access, and then in order to do that, you’re going to have to do that in a safe way. And so, I do think it all comes back to this idea of access and access in a safe way.

The post [Your AI agent finished the job. Why does it still have access?](https://thenewstack.io/1password-agents-standing-access/) appeared first on [The New Stack](https://thenewstack.io).