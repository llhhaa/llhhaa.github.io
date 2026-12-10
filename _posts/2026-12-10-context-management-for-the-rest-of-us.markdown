---
layout: post
title:  "Context management for the rest of us"
description: "Working effectively with AI, regardless of your background"
date:   2026-12-10
categories: artificial-intelligence
---

*Working effectively with AI, regardless of your background*

It’s a universally-shared experience of the AI moment that you’re thrown head-first into using the technology with basically no instructions (security and hallucination primers don’t count). Yes, even us software engineers - it was about a year ago that Claude Code first arrived on the scene and completely transformed the way we work, and it was pretty much dropped in our laps with a “have fun!”.

Some people take swimmingly to this kind of situation, and they become LinkedIn influencers and podcast guests. The rest of us have to get comfortable through hard, gradual experience. It’s true that people in tech have a leg up - our proximity to computers meant that AI was simultaneously more earth-shattering and more legible. But the shape of the experience is, I promise, roughly the same.

Over the past year, the most important lesson I’ve learned is that working effectively with AI means learning to **manage context**. “Context” is a technical term for “every input an LLM has received in a session”. Context is how an AI “learns” about things outside of its training data - like your workplace and whatever it is you’re working on. The better you can manage it, the better results you’ll get.

What follows is the primer I would have liked to get when I first got access to AI. It is not tech-centric; all it assumes is that you have access to a chatbot-style AI, and that you’re using it to do meaningful work. By the end, you’ll have a basic understanding of how AIs work, what context is, and have learned some context management strategies which will help you work more effectively with AI.

## Model, context, and tools: The anatomy of an agent

Any AI you use is, at its foundation, two things: a model and some context.

![AI = model + context](/assets/images/context-management-for-the-rest-of-us/figure-1.jpg)

*AI = model + context*
{: .caption}

The **model** is a set of rules about how to make associations between inputs. You can think of it like the engine of the AI - some are very powerful but are slow and expensive to run, while some are not so powerful but faster and cheaper. Once you become comfortable with using AI, learning to pick the right model for your work can be very helpful.

**Context** is all of the inputs we give the model. There is always at least some context whenever you use AI - even before you’ve typed anything, the model has received instructions on how to behave. Understanding what is - and isn’t - in an AI’s context is important to be aware of if you want to get good results.

When an AI responds to you, it looks at the *entire* context and decides what would come next. In a sense, a model doesn’t forget anything in its context. This is why AI is so powerful, but it also has some drawbacks:

1. The more context an AI has, the more computing power it needs to run.
1. The more context an AI has, the more likely it is to pay attention to the wrong thing.

One way of addressing these limitations is built into the model when it is created - its **context window**. This is simply the maximum context size a model can process at one time. If the context window is filled up, you have to either “compact” the context (this may not even be an option for you, depending on your AI), or start a new session and reset the context window.

![The possible size of the context is limited by the context window.](/assets/images/context-management-for-the-rest-of-us/figure-2.jpg)

*The possible size of the context is limited by the context window.*
{: .caption}

You could keep running an AI right up to 99.99% of its context window, but in practice, AI gradually performs worse as its context window fills up. This is one common source of hallucinations and other errors.

![A full context window can contribute to the AI making mistakes.](/assets/images/context-management-for-the-rest-of-us/figure-3.jpg)

*A full context window can contribute to the AI making mistakes.*
{: .caption}

Typically, just chatting with an AI doesn’t fill up its context window very quickly, because your prompts and its responses don’t take up a lot of space. But increasingly, we’re interacting with AI in more sophisticated ways, with inputs and outputs other than chat text, and these additional interactions can fill up the context window very quickly.

When we add these additional inputs and outputs to an AI, it becomes an **agent**. Agents are very impressive and can do many different kinds of work, but at their core, they are still a model and some context - just with additional tools for interacting with other systems.

![Agents are AIs with additional tools to interact with the world - which means more context.](/assets/images/context-management-for-the-rest-of-us/figure-4.jpg)

*Agents are AIs with additional tools to interact with the world - which means more context.*
{: .caption}

These tools make agents very capable, but they also enable them to make big mistakes. Understanding and managing context is even more important for agents, if we want to get the right results from them.

To recap:

- An AI is a **model** (the engine) that works on some **context** (inputs).
- AIs manage context in part through the **context window**, its limit on context size. The more of the context window we use, the worse an AI performs.
- Plain AI chatbots typically don’t use much context, but **agents** - AIs with lots of ways to receive inputs and produce outputs - can.

More powerful models can handle larger contexts - if we have access to them. But even the most powerful models still have limits. What’s more, as agents become more capable, we want to use more and more of that context to do more work. The need for context management doesn’t go away with more powerful models.

And, whereas most of us only have a few models to choose from, we have much more control over the context we supply to an agent. Managing context is essential to ensuring correct behavior and getting the most out of agents. How can we do that?

## Reset, focus, summarize

The goal with context management is to get the AI where it has the exact context it needs to accomplish its task, and no more. We can think of this as the AI’s “smart zone”:

![We want to get into the smart zone as soon as possible, and stay there as long as possible.](/assets/images/context-management-for-the-rest-of-us/figure-5.png)

*We want to get into the smart zone as soon as possible, and stay there as long as possible.*
{: .caption}

We can use three broad strategies to keep AI in that smart zone - resetting, focusing, and summarizing the context it works over.

### Reset

Every time you start a new session - a new chat, for example - an agent only knows what is in its context, and at the start of the session it is effectively a blank slate. It doesn’t know what you know; in fact, it doesn’t even remember previous sessions. **Context is ephemeral**: it only lasts as long as the session.

This can feel like a big drawback to working with AI, because it means you have to provide what the AI needs to do its work, every single session. But it’s also an opportunity: you have a “reset button” that gives you a lot of control over what an agent knows. Any time context gets too full, or an agent starts making mistakes, you can hit that button and start fresh.

![Starting work in a new session can often lead to better results.](/assets/images/context-management-for-the-rest-of-us/figure-6.jpg)

*Starting work in a new session can often lead to better results.*
{: .caption}

This reset button underlays a lot of the following context management strategies. And as we’ll see, there are ways we can quickly and effectively provide fresh sessions with the necessary context.

### Focus

Earlier, I mentioned that AI always works over its entire context every time you give it instructions, and that too much context means the AI will start to perform worse. This has another implication: that the *wrong* context can also degrade performance.

![A session that already contains one mistake is likely to contain more.](/assets/images/context-management-for-the-rest-of-us/figure-7.jpg)

*A session that already contains one mistake is likely to contain more.*
{: .caption}

When a session includes mistakes made by the AI, these mistakes can pollute the context and influence the model into making more mistakes. More subtly, unrelated context “distracts” the AI and uses up the context budget for the task you’re working on, even if it doesn’t contain mistakes.

Many AI products don’t give you a way to see how much context you’ve used in a session, but the guidelines below don’t require you to know the exact amount.

When mistakes or distractions start to pile up, we can use the new session reset button to keep the AI focused. Here are some guidelines on when to press it:

- **Identify the goal of a session.** If it’s been achieved, start a new session.
- **Don’t spend too long in a session.** As a rule of thumb, no more than a half-hour of consistent interaction or 40-50 instructions. You’ll get a feel for it.
- **Avoid extended tangents.** If you find yourself getting pulled into one, ask the AI to make a summary that you can paste into a new, dedicated session.
- **Mistakes are a red flag.** Wrap up the session as soon as possible and start a new one.

When you do start that new session, you’ll have that blank slate, all of the previous context wiped away. Fortunately, AI works primarily in text, and is good not just at ingesting it, but producing it. We can lean on that to bootstrap our new session.

### Summarize

We can’t take context with us, but that doesn’t mean it’s entirely lost. We just need to condense it into something small enough to hand to the next session. This can take a lot of different forms, but what follows are the most common and widely-usable.

#### Handoffs

Handoffs are nothing more than AI-authored summaries of a session. They’re the first thing you should reach for whenever it’s time to end a session, but you want to resume the work in a subsequent one. Try this the next time you finish a session:

> Write the results of this session to a handoff document that I can provide to the next session that picks up this work.

Depending on what tools your agent has access to, you could additionally instruct it to create a file on a shared drive, a file for you to download, or, if nothing else, text to copy and paste. Experiment with the kinds of artifacts your AI can create and find what works best for you.

#### Plans

A more targeted type of handoff is a **plan**: steps for an agent to work through. You can write plans yourself, but you can also have agents do research on a task and write the plan for you. Helpfully, plans imply a goal, which as we’ve seen helps keep your sessions focused. Try prompts like these to create a plan:

> Analyze &lt;inputs&gt; and create a plan to &lt;goal&gt;. Write the plan to a handoff document for other sessions to pick up. Save it to &lt;file_path&gt;.

And in your next session:

> I’ve developed a plan to &lt;goal&gt;, located at &lt;file_path&gt;. Review and begin step 1.

When a session is done working on a plan step, have it update the plan with its results, then proceed to the next step in a new session.

#### Skills

**Skills** are simply prepackaged instructions and save you a bit of typing. You often invoke them with a leading slash, like `/handoff`. For example, here is my `/handoff` skill:

> Write a handoff document, or amend an existing handoff, summarizing the current conversation so a fresh agent can continue the work. Redact sensitive information and personally identifiable information. Save the handoff as a text file to &lt;filepath&gt;.

Skills also make it easy to give the best version of an instruction every time. I wouldn’t want to type all of that out myself multiple times a day, whereas typing `/handoff` takes a fraction of a second. Agents can also call skills themselves based on context - I can say something like “write a handoff”, and the agent will know to invoke the skill and follow its instructions.

## Finding the smart zone, again and again

Chat interfaces can be seductive. It’s tempting to work up gradually to a task in the session, bouncing ideas off the AI until the shape of the task is clear. It’s also tempting to just keep going with a task, especially when it feels like things are going well.

Neither of these instincts are wrong, but indulging them without any structure means spending a lot of time outside the AI’s smart zone. Rather, each is its own session: one for defining the task, another for tackling it (and perhaps another, and another). **Resetting** gives you a clean slate, **focusing** quickly ramps you into the smart zone, and **summarizing** sets you up for focusing in the next session.

When you use these strategies across multiple sessions, the results build on one another:

![Effective context management creates a virtuous cycle in your work with AI.](/assets/images/context-management-for-the-rest-of-us/figure-8.png)

*Effective context management creates a virtuous cycle in your work with AI.*
{: .caption}

With time and experience, you’ll develop your own sense of what context management strategies work for you, and when an AI is, or isn’t, working well.

A final parting word: a particularly sinister effect of AI’s chat interface is that it tends to replace interactions with people. Why ask your coworker about a recent meeting when AI can summarize the transcript from your shared drive? Because the experience of using AI is so personal and particular, it’s especially difficult to remember to talk to your colleagues about how you’re using it. Make it a point to do so - it won’t just help you be better at using AI, it’ll bolster the human connections that give your work its meaning.
