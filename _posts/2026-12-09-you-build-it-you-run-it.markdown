---
layout: post
title: "You Build It, You Run It"
date: 2026-12-09 20:00:00 +0100
author: Alex
description: "My friend built an app with an agent and asked me to host it. Underneath is the oldest wish in software: I build, someone else carries the consequences. Agents will take over more and more of the ops work. They will never be accountable for any of it."
tags: [teams, process]
---

In [Vibes Don't Maintain](https://roll.bybacon.com/2026/10/14/vibes-dont-maintain.html) I told the story of a friend who built an app for his restaurant with an agent, and then asked me if I could host it for him and do ops.

I spent that post on what was missing from the app. I want to go back to the question itself, because there's something in it that has nothing to do with him, or with AI.

"I've built it. Can you run it?"

It's a reasonable thing to ask, from where he stood. It's also the oldest wish in software: I do the making, and someone else carries the consequences.

---

For a long time, the whole industry was organised around that wish.

One group built the software. A different group ran it. Development handed a finished package over a wall, and operations kept it alive. Each side had its own goals. Development was rewarded for shipping new things. Operations was rewarded for nothing going wrong.

Those two goals pull in opposite directions. Every new thing is a risk to stability, so operations learned to slow releases down. Every delay is a missed target, so development learned to push harder. And when something broke, the person who dealt with it hadn't written the code and couldn't fix it. They restarted it, wrote a ticket, and moved on.

The people who could have learned from the failure never saw it.

---

Werner Vogels, the CTO of Amazon, put the alternative into one line: "You build it, you run it."

The team that writes the software also operates it. Same people. In the same interview he said why: it brings developers into contact with the day-to-day operation of their software, and into day-to-day contact with the customer.

Underneath, that line is about one thing: accountability. If you fuck it up, you are responsible. Not the team down the hall, not whoever happens to be on shift. You.

A few years later the idea got a name: DevOps. It was never meant to be a tool or a department. It was meant to be the end of the wall - development and operations as one team with one goal, accountable for the whole thing.

Then the industry did what it does with good ideas and turned it into a job title. Plenty of companies now have a DevOps team. It sits between the developers and production, and things get handed to it. That's the wall, with a better name on it, and the accountability goes back over it with every handover.

So the wish is stubborn. It survived a movement that was founded to get rid of it.

---

"You run it" is easy to nod along to, so here is what it would have meant for my friend's app.

- He can deploy a change on a Tuesday afternoon without holding his breath, and undo it if it goes wrong.
- He knows the app is down before his staff tell him.
- There is a backup, and he has restored from it at least once to see that it works.
- Somebody updates the dependencies and applies the security patches, every month, forever.
- When it breaks, somebody who can fix it is reachable while the app is in use. For a restaurant that's Friday evening with a full house.
- After it's fixed, somebody finds out why it broke and changes the app so it doesn't happen again.
- He pays the hosting bill, and he is responsible for the names and phone numbers of his staff that are stored in it.

None of this is exotic. It's just the list of things that are true about software people rely on.

The last-but-one point is the one that matters most. When the builder is also the one who deals with the failure, things change that no process document can enforce. Error messages start saying what's wrong, because you'll be the one reading them in the middle of a dinner service. Logging shows up in the places that matter. The case that "can't happen" gets handled, because it happened to you once. The quick hack feels different when you're the one who will pay for it.

All the invisible parts of software - the parts I called seatbelts in that post - get built by people who expect to be in the car.

---

Now put an agent in the picture.

The easy argument goes: an agent builds, but it will never run anything, so the wall is back. I don't think that holds. Agents already read logs, watch a deployment, roll back a bad release and propose the fix. They will do more of this every year, and they will be good at it.

So let's give my friend that. An agent built his app, and an agent runs it.

It's the last Sunday in October and every shift in the schedule is off by an hour. Nothing crashed. There is no error in the log. The app is doing exactly what the code says. Whether what the code says is right is a question about what the app was supposed to do, and that was never written down. It lived in a chat session he can't find anymore.

An ops agent in that spot can restart things and roll back. It can't tell broken from intended, because nobody recorded what was intended.

That is not a weakness of agents. Put the best operator you know in that seat and they can't tell either. The operator on the far side of the wall was never stuck for lack of skill. They were stuck because what they needed to know didn't make it over. Human or agent makes no difference here.

So on the work itself, who does the ops - an agent, an operator, me - changes very little. The problem in that first post was never that nobody was around to restart a server. It was that he didn't know what he had built.

The difference is somewhere else, and it's the one thing the whole idea rests on. Accountability.

In a team, accountability has somewhere to live. People quit and leave the company, but someone always stays, and new people join. The accountability stays with the team, or it gets handed over. It outlasts every individual on it.

An agent is not that. It is not an Oompa Loompa sitting in your computer or in a data center forever, keeping an eye on your app. It's zeros and ones that get loaded into memory when they're needed and freed again when they're not. The session that built the app is gone. The one that looks at the bug next month has never seen it before.

It is as accountable for your app as a hard drive is for your data. Not at all. It gives zero f---s.

That is the real change with agentic coding. The accountability doesn't move to the agent. It disappears - unless a person picks it up.

And somebody has to. Somebody decides whether the kitchen goes back to paper for the evening. Somebody decides whether losing a day of data is acceptable. Somebody tells the staff. An agent can prepare every one of those decisions. It can't be the one who answers for them.

If you directed the agent that built it, you built it. If you direct the agent that runs it, you run it. In both sentences, "you" is a person.

---

This is what my friend's question was really about. He'd done the building, or thought he had, and wanted to hand off the running. But the running is where you find out what you built. Give that away and you never learn it.

And for me, taking it would have meant running something I hadn't built, with no record of why it was the way it was. That's the operator's job from the old days: restart it, write a ticket, hope.

---

There's one more thing wrong with the question. "I've built it" sounds like the big part is done and what's left is keeping the lights on.

For most software it's the other way round. The work starts when the app goes into operation. That's when real people use it in ways nobody described. That's when the first change requests come in, the data grows, and the things it depends on move underneath it. Most of what an app costs over its lifetime, and most of what anyone learns about it, comes after the first release.

My friend thought he was 90% done and the rest was hosting. He was at the start.

---

There's a simple test in here for any piece of software, whoever or whatever wrote it, and whoever or whatever keeps it up. Ask: when it breaks, whose problem is it?

If the answer is a name - a real person who knows what the system is supposed to do and has agreed to answer for it - you might have a product.

If the answer is "the agent built it", or "the agent will handle it", or "we'll find someone", or silence, you have a demo. Demos are fine. Just don't put something important on one.

---

Having the idea doesn't make you the owner. Neither does writing the prompt, or having your name on the repository.

You own what you're prepared to run.

If nobody is willing to run it, nobody really built it.
