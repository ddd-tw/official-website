---
title: "Understand the Problem First"
description: No single method solves a complex problem. This post starts with a client who had been sold on "just move everything to Kubernetes," then covers what Cynefin, Impact Mapping, Wardley Mapping, Event Storming, Specification by Example, and the Rozanski & Woods viewpoints each answer, and how they hand off to each other.
pubDate: 2026-07-21
lang: en
author: Kim Kao
tags: [methodology, event-storming, impact-mapping, continuous-architecture]
---

A few years ago I met a retail client. Their previous vendor had already handed them the answer: "Move everything to Kubernetes and your problems go away." The real problem was a twenty-year-old system underneath that nobody fully understood anymore. **They knew the answer before they understood the problem.**

I didn't argue about Kubernetes with anyone. Instead I did two things: I used **Impact Mapping** to ask the decision-makers and functional leads, "Who would support the goal of month-over-month revenue growth? Whose behavior needs to change?" Then I ran a **two-day Event Storming workshop with forty to fifty people**, laying the entire business flow out on the wall. The answer surfaced on its own: the place to start was merchant management, which had nothing to do with Kubernetes.

This post is about **how these methods divide the work**. Each one answers a question at a different level.

## Each method answers one question

**Cynefin: what kind of situation are we in?**
Clear problems take best practices; complicated ones need expert analysis; complex ones can only be probed, sensed, and responded to. Picking tools before reading the situation is where most project disasters begin. Modernizing a twenty-year-old system almost always lands in the complex domain, so you need methods for exploring, and ready-made answers will not fit.

**Impact Mapping: why are we doing this, and who can help?**
Goal → actors → impacts → deliverables. Its greatest value is flipping "we need to build feature X" into "whose behavior must change for the goal to be met." The question in the story above came straight from here.

**Wardley Mapping: where are these components on the evolution axis?**
Draw the value chain against evolution and you can see what to build, what to buy, and what is commoditizing. With the map, people can discuss technology choices against where each component sits, and stop arguing from belief.

**Event Storming: what happens in this domain?**
Put everyone who knows a piece of the business in one room and lay out domain events on orange stickies. You come out with a process diagram, a shared language, early drafts of bounded contexts (the boundary within which one model and its terms apply), and moments when people say "so *that's* how your department understands this."

**Domain Storytelling: does this concrete case flow that way?**
Event Storming gives you the panorama; Domain Storytelling verifies the details one concrete story at a time. They complement each other.

**Specification by Example: are the rules clear?**
Turn requirement conversations into key examples (Example Mapping is its lightweight workshop form), and the examples become acceptance tests. Business rules get written down, so they no longer exist only in one person's memory.

**Rozanski & Woods Viewpoints & Perspectives: who is the architecture accountable to?**
Seven viewpoints and eight perspectives force you to face the fact that developers are not your only stakeholders. Security, performance, evolvability: you check the architecture against each perspective in turn. This is the foundation of continuous architecture. The architecture keeps changing along with the people, the organization and the technology, so one decision at the start is not enough.

**DDD, strategic and tactical: the code comes last.**
Bounded contexts, context mapping, aggregates. Note the position: it sits at the end of the combo, because the quality of your model depends on the understanding every earlier step feeds into it.

## These methods loop back

In practice these methods never run as a straight line. Questions unearthed in Event Storming send you back to Impact Mapping to refocus; an architectural perspective review forces another modeling workshop. Knowing when to hand off to the next method and when to go back is the part that takes the most practice.

Over the past year I've used this combo on large AI-driven modernization projects. The AI agents follow the same methods: global analysis first, then architecture mapping, then domain modeling. Each phase's output is the input for the next. AI did not make the methods obsolete. I now use them to set the order in which the agents work. AI makes execution faster, but understanding the problem first is still a person's job.

## Practice with the community

You can practice every method here in this community. The [annual conference](/en/events/) regularly runs Event Storming and Domain Storytelling workshops. The [knowledge base](/en/knowledge/) has an entry for every book mentioned above. On [GitHub](https://github.com/ddd-tw) there are two 320+ star Event Storming workshop repos you can follow along with.

See you in the community.
