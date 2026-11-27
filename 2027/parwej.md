---
layout: talk
active: bob2027
title: "Re-architecting a Fulfillment Engine Around Events"
speaker: Rashid parwej
time: 17:50–18:35
type: Talk
language: english
head: 2027
---

Large-scale e-commerce fulfillment systems must process continuously changing data while maintaining high throughput, low latency, and reliability. As these systems grow, tightly coupled architectures introduce processing bottlenecks, operational complexity, and challenges in handling failures.

In this experience report, I share lessons from leading the event-driven re-architecture of Amazon's on-demand e-commerce data-fulfillment engine, working with a team of 10 software engineers.

The talk explores how we redesigned processing workflows around events, established clear service boundaries, and addressed distributed systems challenges such as idempotency, retries, duplicate events, eventual consistency, and failure recovery.

I will walk through key architectural decisions, trade-offs, production challenges, and the engineering practices that helped achieve an 85% reduction in raw-delta cycle time.

Rather than presenting an idealized architecture, this session focuses on real-world engineering decisions, what worked, what didn't, and practical patterns developers can apply when modernizing mission-critical systems.

Attendees will gain actionable insights into building scalable, resilient event-driven architectures while balancing performance, correctness, and operational simplicity.


### Rashid parwej

Rashid Parwej is a Senior Software Development Engineer (SDE III) at Amazon with over 11 years of experience designing and scaling distributed systems, cloud-native architectures, and high-throughput e-commerce platforms. Based in Seattle, he leads engineering initiatives involving teams of 10+ developers, focusing on event-driven architectures, data processing, system reliability, and performance optimization.

He has led the design and modernization of mission-critical systems at Amazon, delivering measurable improvements in processing efficiency, scalability, and operational resilience. His expertise spans AWS cloud technologies, asynchronous workflows, distributed data processing, and large-scale system design.

An IEEE Senior Member, Hiring and Security expert, Rashid has conducted over 300 technical interviews, mentored engineers, and organized large-scale engineering hackathons. He is passionate about sharing practical lessons from building production systems and helping developers design reliable, scalable software.