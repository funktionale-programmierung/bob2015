---
layout: talk
active: bob2027
title: "Who Said the Agent Could Do That? Verifiable Agentic Authority in Haskell"
speaker: kevinhammond
time: 13:50–14:35
type: Talk
language: english
head: 2027
portrait: kevinhammond.webp
---

AI agents now make payments, call APIs with live credentials and handle other organisations' data. What they are allowed to do is usually decided by a prompt and some middleware. When something goes wrong, it is hard to say who authorised what, and impossible to replay the decision.

This talk shows how to treat agent authority as something you specify and check. An authority profile says what an agent may do: its spending limits, how its rights are revoked, and what evidence each action needs. A flow profile tracks data as it moves between organisations, using information-flow control. Every decision is made by a pure Haskell core, and every effect it depends on, including clocks, nonces, commit order and refusals, is recorded. That means any decision can be replayed exactly. And as an aside, we can apply the same rules to humans.

We will look at how the key rules ("never overspend", "revocation takes effect in time", "no authorisation is used twice") become QuickCheck properties and model-based tests, and how ΔQ tells us whether revocation is fast enough. I will also be honest about the gaps: nondeterministic agents, label creep, and the distance between noninterference on paper and real deployments.

The running example is paying an invoice, with the controls any finance team would recognise. This is an experience report on building our first demonstrator, which also feeds into the Agentic AI Foundation (AAIF) Identity & Trust working group.


### kevinhammond
X: [@ensurablesys](https://x.com/ensurablesys)

Kevin Hammond is CEO and co-founder of Ensurable Systems, an Edinburgh-based engineering company working on high-assurance distributed systems. He chairs the Intersect Technical Steering Committee for Cardano and takes part in the Agentic AI Foundation’s Identity & Trust working group. Before founding Ensurable he worked on Cardano core engineering at IOG. His career in functional programming goes back to the early days of Haskell, covering compiler development, parallel and real-time functional programming, and formal methods, including many years as a professor at the University of St Andrews.