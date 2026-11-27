---
layout: post
title: "What Offshoring Actually Costs"
date: 2026-11-27 19:00:00 +0100
author: Alex
description: "The rate difference between onshore and offshore engineers is visible. The coordination overhead, context gaps, and slower feedback loops are not. Here's what offshoring actually costs."
tags: [teams, process]
---

The pitch for offshoring is always about the rate. You're paying €120/hour for an engineer in Amsterdam; you can pay €30/hour for an engineer in Bangalore. The math looks obvious. At that ratio, you could have four engineers for the price of one.

This math is real. The savings are real. Offshoring works.

What the pitch leaves out is that software engineering is not a time-and-materials business where more bodies at lower rates produce proportionally more output. It's a collaboration-and-communication business where the cost of coordination is significant and scales with distance - geographic and cultural.

The economics only work if you account for both sides.

---

The coordination costs that don't show up in the hourly rate:

**Handoff time.** Work has to be specified in detail before it leaves the building. Code has to be reviewed and explained by someone who understands the context. Questions that a co-located developer would resolve in two minutes by spinning their chair around take a day to answer across timezones. Every ambiguity in a spec becomes a potentially costly wrong turn.

**Context transfer.** The knowledge about why the system is built the way it is - the decisions that aren't in the documentation because they were made in hallway conversations - doesn't travel well. Offshore teams working from specs will often implement the spec correctly and miss what the spec assumed you already knew.

**Review and correction cycles.** When work comes back wrong, the fix costs more than it would have locally. Not because the engineers are less capable - they're not - but because each cycle takes days instead of hours, and the person who knows what's wrong has limited bandwidth to explain it across a timezone gap.

**Management overhead.** Someone on your team has to own the offshore relationship. Write the specs, review the output, answer the questions, manage the relationship. That person typically isn't counted in the cost model, but they're doing real work that has real opportunity cost.

---

Where offshoring works:

The work that offshore teams do well is work that can be clearly specified, is relatively self-contained, and has unambiguous success criteria. Building to a detailed design document. Implementing a well-defined API. Writing tests for existing code. Migrating data according to a clear mapping.

This work exists in most engineering organizations. It's not glamorous and experienced engineers find it unstimulating, which is part of why offshoring it makes sense beyond just the cost. You can free your senior engineers for the work that requires judgment and keep costs down on the work that doesn't.

Where it doesn't work:

The work that requires close collaboration with the product, constant iteration, ambiguous requirements, and fast feedback loops. Most product development. Discovery work. Anything where the spec will change as soon as someone sees a first version.

This isn't a knock on offshore engineers thoug, the same work is hard to do well with a remote-first distributed team regardless of geography. It's about the structure of the collaboration, not the quality of the people.

---

The mistake most organizations make with offshoring is treating it as a general cost reduction strategy rather than a targeted one.

If you offshore your entire engineering function because the rate is lower, you're not reducing costs - you're moving costs from salaries to coordination overhead, context loss, rework, and slower iteration. The engineers are cheaper but the system is slower and the output will become lower quality.

If you offshore specific, well-defined workstreams while keeping core product development close to the product team, the economics can genuinely work. The key is being honest about which work falls into which category, and being rigorous about the specs and processes that make the offshore work successful.

---

The other thing worth naming: "offshore" covers a huge range. A distributed team with strong English skills, overlapping timezone hours, engineers who've worked with Western product organizations before, and a culture of proactive communication is a fundamentally different proposition from a team on the other side of the planet with a four-hour overlap window and a communication style that defaults to delivering what was specified without raising flags about what was ambiguous.

Neither is inherently better or worse. They require different operating models, different specs, different review processes.

The organizations that succeed with offshoring tend to be the ones that treat it as a capability to build, not a cost to arbitrage. They invest in the processes that make distributed work work - clear specs, fast review cycles, explicit communication norms, strong onboarding. That investment has a cost. The question is whether the rate differential justifies it.

For some organizations and some work, it clearly does. For others, the math never quite closes. Knowing which situation you're in before you sign the contract is the work.
