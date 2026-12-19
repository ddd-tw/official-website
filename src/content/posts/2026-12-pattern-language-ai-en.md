---
title: "When Pattern Language Meets AI Agents: Notes from the DDD Taiwan × DevOps Taiwan Year-End Talk"
description: A write-up of the DDD Taiwan × DevOps Taiwan year-end livestream. We went from prompts to shifting left, each fix led to the next problem, and looking back the fixes added up to a pattern language. The full replay and five Shorts are at the end.
pubDate: 2026-12-20
lang: en
author: Kim Kao
tags: [pattern-language, ai-agent, devops, harness-engineering, modernization]
---

<figure class="post-figure">
  <img src="/posts/2026-12-pattern-language-ai/hero.jpg" alt="The four panelists laughing at once on the video call: Augustin Lu top left, Kim Kao top right holding up a drink bottle, Captain bottom left, Arthur Chang bottom right" loading="eager" />
  <figcaption>1:25:18 — I grabbed the bottle on the table to show how "different people look at the same thing at different times." It got a laugh.</figcaption>
</figure>

On the evening of December 18, DDD Taiwan and DevOps Taiwan got together for a rare year-end livestream. The screen was split into four tiles, with Arthur and me squeezed into the one labeled "DDDesign Taiwan." The topic was Pattern Language; what we actually talked about was what each of us had run into after a year of working with AI agents.

These are my notes as the host. The full replay and five Shorts are at the end, and every section links to the exact moment in the video so you can hear it in the speaker's own words (in Mandarin).

<div class="post-video">
  <iframe src="https://www.youtube-nocookie.com/embed/1JJ7Vgasv2E" title="When Pattern Language Meets AI Agents — DDD Taiwan × DevOps Taiwan year-end talk" loading="lazy" allow="accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
</div>

## The panel

<div class="post-people">
  <div class="post-person">
    <img src="/posts/2026-12-pattern-language-ai/augustin.jpg" alt="Augustin Lu" loading="lazy" />
    <p><strong>Augustin Lu</strong>Consultant who teaches software engineering at National Chengchi University. What he cares about is how we deal with AI once it's inside our systems.</p>
  </div>
  <div class="post-person">
    <img src="/posts/2026-12-pattern-language-ai/guozhao.jpg" alt="Arthur Chang" loading="lazy" />
    <p><strong>Arthur Chang</strong>Co-founder of DDD Taiwan, working on AI and architecture in financial services. Our in-house "client-side" voice for the night.</p>
  </div>
  <div class="post-person">
    <img src="/posts/2026-12-pattern-language-ai/jianzhang.jpg" alt="Captain, Cheng-Wei Chen" loading="lazy" />
    <p><strong>Captain (Cheng-Wei Chen)</strong>Long-time DevOps Taiwan volunteer and GitLab Hero, recently crossing over from software into data.</p>
  </div>
  <div class="post-person">
    <img src="/posts/2026-12-pattern-language-ai/kim.jpg" alt="Kim Kao" loading="lazy" />
    <p><strong>Kim Kao</strong>DDD Taiwan, and the host. Spent most of this year turning COBOL into Java with agents.</p>
  </div>
</div>

## First, what is a pattern?

Augustin opened by laying out the anatomy of a pattern: the context you are in, the problem you face, the forces pulling on that problem, your solution, and the price that solution always carries.

![The five parts of a pattern — context, problem, forces, solution, consequences — illustrated with AI proposing a robotic arm](/posts/2026-12-pattern-language-ai/anatomy-en.svg)

His example came from a factory. To move material down the line, a roller track and gravity will do. AI might hand you a robotic arm that costs two or three million. Does it achieve the goal? Yes. Does it make sense? Not at all.

> "It used to be: I don't know what the answer is, you build something, and I say that's not my answer. Now it's flipped. I show you something, you say that's the answer, and only later do you find out it isn't."
>
> — Augustin Lu, [▶ 14:21](https://www.youtube.com/watch?v=1JJ7Vgasv2E&t=861s)

When prototypes cost nothing, it's easy to mistake what you can see for the answer, and over-invest very early. His conclusion: you can't avoid AI, but use just enough of it.

## A relay: every fix brings the next problem

I proposed a game. We'd walk through the evolution of AI coding in order, each person taking one pattern and naming what it gave us and what it cost. Looking back, the pieces lined up into a single chain.

![Eight patterns in a relay: just asking AI, prompts, context, bounded delegation, harness, risk models, ontology, and finally knowledge externalization and shifting left](/posts/2026-12-pattern-language-ai/relay-en.svg)

### Prompts: you have to type it every time

My first coding agent was my own company's product, Amazon Q Developer. I once asked it for the DDD Coffee Shop example, and what came back was identical to the code Arthur and I wrote for DDD Taiwan's first annual conference and open-sourced on GitHub, reference link included. That's when I realized that tossing it a one-liner wouldn't necessarily get me what I had in mind.

So everyone started writing prompts and spelling out expectations. It helped, and the price was typing it all again every time. [▶ 18:25](https://www.youtube.com/watch?v=1JJ7Vgasv2E&t=1105s)

### Context: say less, get more done

Arthur took the second leg. Context engineering lets the agent assemble its own picture from your code, your docs and its memory, and ask you when that's not enough. He compared it to the first person who commits a project's skeleton to the repo: hard work up front, but everyone after them, using whatever coding agent, benefits.

> "It lets me say less and get more done."
>
> — Arthur Chang, [▶ 25:00](https://www.youtube.com/watch?v=1JJ7Vgasv2E&t=1500s)

The price is contamination. If the docs aren't updated, the agent acts on old or wrong information. His habit now: before a commit, ask the agent to check whether the docs kept up; before a review, ask it to repeat the conventions you agreed on, and only approve once he's read them.

Captain added a sharp point: most AI tips going around are solo-practitioner tips. One person's context and a team's context are different things, and the tricks often stop working once you bring them to a team. [▶ 26:18](https://www.youtube.com/watch?v=1JJ7Vgasv2E&t=1578s) From the data world, he recognized the old data-governance problem: department A and department B use the same word with different definitions and versions, and keeping that shared dictionary up to date by hand is "painful enough that you just don't want to."

### Bounded delegation: too wide and you lose control, too narrow and you miss the design

Augustin then talked about the boundaries of delegation, giving it an off-the-cuff name: bounded delegation. At a DORA talk in Tokyo this year he heard the principle for automating at high throughput: automate the low-risk work, keep humans on the high-risk work. Teams with heavily automated review ended up with more PRs, because they deliberately keep each change small.

Small has a price too. Draw the boundary wide and you can't keep track of what the agent changed; squeeze it tight and cross-component design falls through the cracks. His answer came back to people:

> "Purpose, value and context: the whole team needs to know those three, not just the architecture review board. We used to update code. Now we update context."
>
> — Augustin Lu, [▶ 34:20](https://www.youtube.com/watch?v=1JJ7Vgasv2E&t=2060s)

### Harness: four times more test code than production code

This leg was my own story. Once PRs multiplied, the next question was who reviews them, and in the end everyone approved with their eyes closed, me included. So I had the agent write tests: unit, integration, end-to-end, plus a fourth layer of architecture tests using ArchUnit to check that the generated Java followed our design rules.

The catch: my agent is a Python program that calls an LLM, and its output is a pile of Java. The prompts and the agent changed constantly, so both the input side and the output side needed protecting, and test code grew to more than four times the production code. Only later did I learn this has a name: harness engineering. Context engineering helped, its difficulties pushed me toward harness, and that's where it clicked for me: this is how patterns are born. [▶ 39:00](https://www.youtube.com/watch?v=1JJ7Vgasv2E&t=2340s)

Arthur saw it the other way. As frontier models get stronger, the vendors themselves suggest switching some of your harness off, running without it, and adding pieces back only if results get worse.

> "Harness shouldn't be the more the better. It should be the less the better."
>
> — Arthur Chang, [▶ 43:21](https://www.youtube.com/watch?v=1JJ7Vgasv2E&t=2601s)

The old engineering "sixth sense," he said, has shifted to choosing model families, versions and effort levels, even assembling a fleet of models. I pushed back on the spot: that's politically correct on the client side, but a vendor can't say it. Taiwanese clients want a standard answer, and acceptance always has a bar to clear.

Captain picked it up from there. Every model version means adjusting the harness, so continuous improvement moved from the bottom of the backlog to the first thing you do every morning. He has also been deleting skills he was once proud of, because none of them are needed anymore.

### Risk models: spend your tests where they matter

I made the problem concrete. Five days ago, Model A with Harness A gave great results. Today you switch to A', keep the same harness, and everything that used to be right is wrong. A friend's online service went through exactly this: fine two days ago, and two days later the complaint calls wouldn't stop. [▶ 47:59](https://www.youtube.com/watch?v=1JJ7Vgasv2E&t=2879s)

Augustin's answer was risk. You can't run everything; even before AI, he knew companies whose automated suite took twenty hours, and another twenty if it failed. Tag the links between bugs, PR types and test cases, do impact analysis, and you'll know which tests are high-risk for what's about to ship. You can bootstrap risk levels from ISO quality characteristics, but you must then tie them to objective data such as revenue, user counts and change size, not to scores engineers fill in themselves. "Engineers only ever pick 5 or 3."

> "Gut feeling isn't bad. The problem is gut feeling can't be copied. Engineering has to be repeatable; engineering you can't reproduce is art. We don't do art. We're super boring, but we're reliable."
>
> — Augustin Lu, [▶ 56:03](https://www.youtube.com/watch?v=1JJ7Vgasv2E&t=3363s)

He added a very practical rule: when an agent writes tests, give it at least a fresh session. If the same session writes the code and the tests, it's the coach playing on the team. Its goal becomes passing, not quality, and the easiest way to pass is to delete the assertion.

### Ontology: a neutral reference

AI wrote the code, AI wrote the tests, and no human can tell whether either is right. It feels like you need a bible, something that stands on its own and proves itself. That's how my COBOL-to-Java project led me to ontology.

COBOL and Java aren't equivalent. Translate line by line and you get Java full of file handles and byte offsets that nobody wants to read. My approach is to first translate the old program's logic into natural language, then write it as an executable spec using Gherkin and Example Mapping, and only then generate Java. The LLM gets to name concepts and fill gaps; rules like "a transfer must be greater than zero and can't exceed the balance" have to be locked down. [▶ 1:03:21](https://www.youtube.com/watch?v=1JJ7Vgasv2E&t=3801s)

But I couldn't finish. Within one financial group, the bank says a customer is single, the life insurer says he has five kids, and the property insurer says he owns five cars. Which one is true? Ontology eventually got stuck on maintenance.

Arthur answered from the client side. Business units expect AI to work almost like faith: feed in the financial statements and insight comes out. Then the numbers never reconcile, because there's tacit knowledge nobody wrote down. What they ended up doing was using the banking reference architecture BIAN as a classifier: carve the data into domains such as KYC, lending and payments first, then let agents organize it into a knowledge graph, and have humans inspect the graph to validate the classification. [▶ 1:10:01](https://www.youtube.com/watch?v=1JJ7Vgasv2E&t=4201s)

### Externalizing knowledge and shifting left: everyone's turn

Captain connected this to an old story:

> "Back when we did automation, everyone thought automation was great. Then you get into it and realize automation is really a kind of standardization."
>
> — Captain, [▶ 1:17:47](https://www.youtube.com/watch?v=1JJ7Vgasv2E&t=4667s)

Where are the boundaries? What counts as success or failure? Who has a private playbook in their head for deploying to production? If nobody says it out loud, you can't automate it. AI replays this story, except that this time it's not just engineers but everyone who thinks for a living. We used to joke about digging the knowledge out of someone's head for a handover document before they left. Now you have to hand it over, and it has to become a system that keeps working.

Augustin advised managing expectations first, especially in domains without an industry common model to lean on. He also floated a bolder idea: let engineering own the 80 or 90 percent that won't change, and hand the rest to the people who actually know the domain, with simple tools they can evolve themselves, instead of filing service requests with IT every day.

I gave this phenomenon a name: the art of shifting left. Wherever you get stuck, move earlier. AIDLC brought every kind of shift-left out at once, but what I want to stress is not just bringing the business in early. It's the full function, every role, from day one, which has always been what the DDD community stands for. If moving from SDLC to AIDLC hurts, you were faking it before. [▶ 1:23:43](https://www.youtube.com/watch?v=1JJ7Vgasv2E&t=5023s)

Arthur observed that business units now share skills instead of prompts, even passing around Excel files that AI scripted for them. He sees it as a spectrum: at the low-code end, people who know the domain handle their own repetitive work; at the pro-code end, engineers build the company's foundation. Captain thought that's what a "software factory" should really be doing.

## Not a straight line

I asked Augustin to wrap up. He pointed out that the way we'd told every story that night was itself a textbook pattern: what unit, what problem, what impact, what solution, what it looks like. And the heart of a pattern language is the relationships between patterns.

![A web of relationships between requirements, context, bounded delegation, incremental PRs and architecture rules, each reinforcing or constraining the others](/posts/2026-12-pattern-language-ai/web-en.svg)

Requirements shape how big the context is; context decides the scope of delegation; that scope decides how small each PR can be. Make PRs too small and the result may break your architecture rules, sending you back to fix the context.

> "Each of these solves its own thing, but between them there are relationships. One may push another forward, one may hold another back. It isn't necessarily sequential; it can go back and forth."
>
> — Augustin Lu, [▶ 1:32:44](https://www.youtube.com/watch?v=1JJ7Vgasv2E&t=5564s)

He suggested writing these relationships down, in your team's CONTEXT.md or similar, so they become your own way of working. A phrase came to me: strung together, these patterns give us a kind of ordered flexibility. Engineering demands that 1+1 always equals 2, and yet we're steering something we can't quite steer.

## What you keep for yourself

To close, each of us left one thought.

Captain called it the best of times and the worst of times. When automation was in fashion we already saw it erode people's skills; it's worse now. Is AI lowering your cognitive load, or adding to it?

Arthur said technology and business can no longer be separated. With things moving this fast, business units can turn their own ideas into tools and share them on the spot. How we work, and how we're organized, will be reworked along with it.

Augustin said that underneath all the new terms are very basic engineering principles.

> "The point is: when you delegate something to someone else, have you thought about what you're keeping for yourself?"
>
> — Augustin Lu, [▶ 1:38:10](https://www.youtube.com/watch?v=1JJ7Vgasv2E&t=5890s)

## What DDD Taiwan wants to do next

Before we went live, Arthur and I talked for a long time about why fewer people share their work in Taiwan's communities lately. Our guess: people are afraid they can't offer a standard answer. You say one-two-three, someone else says four-five-six, and the argument starts.

But with AI moving this fast, who would dare call their answer the standard one? What you share is your best understanding at that moment, and next month you may have moved past it. So DDD Taiwan wants to hear more different takes, without rushing to decide who's right. Domain-Driven Design wasn't invented by one person either; Eric Evans has publicly thanked the communities around the world that pushed it forward.

Augustin's proposal was more concrete: get together, find patterns, take them home and try them, then come back to review and revise. That's something we want to keep doing with DevOps Taiwan.

## Shorts

<div class="post-shorts">
  <a href="https://www.youtube.com/shorts/4QRpq1JS-cg"><img src="/posts/2026-12-pattern-language-ai/short-cobol.jpg" alt="" loading="lazy" /><span>Translate COBOL straight into Java? That's not code for humans</span></a>
  <a href="https://www.youtube.com/shorts/n7XGKe0mzN0"><img src="/posts/2026-12-pattern-language-ai/short-skill.jpg" alt="" loading="lazy" /><span>Business teams are writing AI skills. Who still files a ticket?</span></a>
  <a href="https://www.youtube.com/shorts/7tvk59atcSs"><img src="/posts/2026-12-pattern-language-ai/short-regression.jpg" alt="" loading="lazy" /><span>Swap the model and every test fails? Regression testing in the AI era</span></a>
  <a href="https://www.youtube.com/shorts/irRgiKI-efA"><img src="/posts/2026-12-pattern-language-ai/short-shift-left.jpg" alt="" loading="lazy" /><span>The art of shifting left</span></a>
  <a href="https://www.youtube.com/shorts/J1yzhW2a4LA"><img src="/posts/2026-12-pattern-language-ai/short-ordered.jpg" alt="" loading="lazy" /><span>Ordered flexibility: how can 1+1 still equal 2?</span></a>
</div>

<p class="post-note">All videos are in Mandarin.</p>

## Further reading

A few threads from the talk deserved more room, so I wrote three follow-ups on my own site:

- [A Year of Turning COBOL into Java: How Harness Engineering Led Me to Ontology](https://kimkao.dev/writing/cobol-to-java-harness-to-ontology/)
- [The Art of Shifting Left: If AIDLC Hurts, You Were Faking It Before](https://kimkao.dev/writing/the-art-of-shifting-left/)
- [Ordered Flexibility: Steering Something We Can't Quite Steer](https://kimkao.dev/writing/ordered-flexibility/)

Thanks to Augustin, Arthur and Captain for spending a Friday night with us, and to everyone online who stayed until half past nine.
